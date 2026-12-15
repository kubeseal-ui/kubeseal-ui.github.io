---
title: Installation
description: "Install the chart: minimal install, decrypt mode, values that fail the render, image pinning, observability, and NetworkPolicy."
---

## Prerequisites

- Kubernetes 1.27+ (chart `kubeVersion: >=1.27.0-0`)
- A Sealed Secrets controller that serves `bitnami.com/v1alpha1` SealedSecrets. With decrypt enabled, its
  active key Secret must carry the label set in `api.controllerKeyLabel` (default
  `sealedsecrets.bitnami.com/sealed-secrets-key`).
- An OIDC provider (Authentik, Keycloak, Okta, Auth0, Google, Azure; any OpenID Connect provider)
- A Git repository the API can push to (any remote supported by go-git)
- cert-manager or another TLS source for the ingress (optional)

## Minimal install

```bash
helm repo add kubeseal-ui https://kubeseal-ui.github.io/charts
helm repo update
helm install kubeseal-ui kubeseal-ui/kubeseal-ui \
  --namespace kubeseal-ui --create-namespace \
  --set api.env.OIDC_ISSUER=https://auth.example.com \
  --set api.env.OIDC_CLIENT_ID=kubeseal-ui \
  --set api.enableDecrypt=false
```

Or from a checkout of the charts repo:

```bash
helm install kubeseal-ui . \
  --namespace kubeseal-ui --create-namespace \
  --set api.env.OIDC_ISSUER=https://auth.example.com \
  --set api.env.OIDC_CLIENT_ID=kubeseal-ui \
  --set api.enableDecrypt=false
```

`/readyz` stays red until OIDC issuer, client id, and `SESSION_SIGNING_KEY` are present; a pod without the
signing key mounts no `/api/v1` routes. OIDC also needs a client secret and redirect URL. None of these belong
in values; pass them through `api.extraEnv`, referencing Secrets you create or seal:

```yaml
api:
  extraEnv:
    - name: OIDC_CLIENT_SECRET
      valueFrom:
        secretKeyRef: { name: kubeseal-ui-oidc, key: client-secret }
    - name: SESSION_SIGNING_KEY
      valueFrom:
        secretKeyRef: { name: kubeseal-ui-oidc, key: session-signing-key }
```

The chart installs one API deployment (Go backend) and one UI deployment (nginx-served SPA), each with a
Service. Both containers run non-root with read-only root filesystems, dropped capabilities, and
RuntimeDefault seccomp. The UI image listens on port 80, which needs nodes that allow unprivileged low ports
(k3s does). Elsewhere, rebuild the frontend listener above 1024 and set `ui.service.port` to match.

## Authorization document

Capabilities come from OIDC group names that match built-in roles unless you mount a policy document. The
chart mounts an existing ConfigMap; it does not render one:

```yaml
api:
  policy:
    existingConfigMap: kubeseal-ui-policy
    mountPath: /etc/kubeseal-ui
    fileName: acl.yaml
```

The document must carry `version: 1` and an `authz` section, and the ConfigMap must hold it under a key
matching `fileName`. Its `git` section is accepted and ignored;
namespace mappings still come from `api.gitops.namespaces`. Mounting a document is a cutover, not an
addition: while one is loaded, an OIDC group named after a built-in role grants nothing unless a rule names
it. The API refuses to boot on a document it cannot parse, re-reads it on `SIGHUP`, and keeps the last valid
generation if a later reload fails (which then fails `/readyz`). The format is in
[capabilities.md](capabilities.md) and [capability-matrix.md](capability-matrix.md).

## Decrypt mode

`api.enableDecrypt` must be an explicit choice. Reveal requires it, and the conditional controller-key RBAC
renders only when it is true. Creating and editing SealedSecrets work without it.

```bash
--set api.enableDecrypt=true \
--set api.controllerNamespace=cluster
```

With decrypt enabled, the API gets a Role in the controller namespace allowing `get`/`list` on Secrets, which
is what reveal and patch need to read the controller's active key. Kubernetes RBAC cannot filter that by
label, so the API can read every Secret in the controller namespace. That is an accepted, visible risk, and
it exists only in decrypt-enabled mode. Without decrypt, no Secret permission is rendered at all.

## Values that fail the render

The chart refuses to render a configuration it cannot serve:

- `api.enableDecrypt` absent (it has no default)
- `api.gitops.enabled` with no namespace mappings or no credential Secret
- `api.gitops.worktreeDir` outside `api.worktree.mountPath`, the only writable directory
- a namespace `authRef` with no matching credential entry
- `https-token` credentials with no `tokenFile`
- an unknown credential mode
- a namespace `mode` other than `direct` or `proposal`
- a `proposal` namespace with no `proposalAdapter`, or one that names an adapter absent from
  `api.gitops.proposalAdapters`
- a `direct` namespace that declares `proposalAdapter`
- a proposal adapter with an unknown `type`, a missing `tokenFile`, or a duplicate `name`
- proposal adapters with no `proposalCredentialSecretName` or `credentialSecretName` to mount from
- two token files whose directories would be mounted from different Secrets
- `networkPolicy.enabled` with no `networkPolicy.egress` destination

The API also refuses to boot on a mapping that is missing a required field, or whose `pathTemplate` lacks
`{namespace}` or `{name}`.

## Image pinning

`api.image.tag` and `ui.image.tag` are empty by default, which resolves to `Chart.appVersion`. That value,
`0.1.0`, is a development marker with no published image. Pin real tags or digests for every environment:

```yaml
api:
  image:
    tag: sha-8618c2e
ui:
  image:
    tag: sha-2a736c7
```

API and UI release on independent cadences; pin them separately.

## Observability

```yaml
observability:
  serviceMonitor:
    enabled: true
    selector:
      release: prometheus
  prometheusRule:
    enabled: true
    selector:
      release: prometheus
  otlpEndpoint: http://otel-collector.observability.svc:4317
  traceSampleRatio: "0.25"
```

The API serves Prometheus text at `/metrics` on its main port; ServiceMonitor scrapes it. Traces and logs go
to the OTLP collector. Without an endpoint the SDK stays unmounted and `/metrics` returns 503. See
[observability.md](observability.md).

## NetworkPolicy

Disabled by default. When enabled, the chart requires explicit egress destinations because the Kubernetes API,
OIDC issuer, Git remotes, and proposal APIs are environment specific:

```yaml
networkPolicy:
  enabled: true
  api:
    ingress:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: ingress-nginx
  egress:
    cidrs:
      - 10.43.0.1/32
    namespaceSelectors: []
    otlp: []
```

DNS egress to `networkPolicy.dnsNamespace` (default `kube-system`) is always rendered.

## Ingress

The chart ships no ingress template yet; the UI Service is ClusterIP. Terminate TLS on your ingress
controller and route `/` to the UI Service and `/api` to the API Service, or front both with an
IngressRoute/Traefik configuration matching your cluster. The API's cookies are `Secure` and `HttpOnly`, so
the UI must be reached over HTTPS, and `CSRF_TRUSTED_ORIGINS` must contain the browser origin.

## Verify

```bash
helm lint . --set api.enableDecrypt=false
helm template test-release . --set api.enableDecrypt=false > /dev/null
bash scripts/validate.sh

kubectl -n kubeseal-ui get pods
curl https://kubeseal-ui.example.com/healthz     # via your ingress
curl https://kubeseal-ui.example.com/metrics    # 200 with observability, 503 without
```

## Upgrade

```bash
helm upgrade kubeseal-ui . -n kubeseal-ui -f values.yaml
```

The chart fails closed on an unservable configuration, so an upgrade with broken values leaves the previous
release running. Sessions are signed with `SESSION_SIGNING_KEY`; keep it stable across restarts or every user
is redirected to login.
