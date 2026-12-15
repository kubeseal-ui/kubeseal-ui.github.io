---
title: Proposal adapters
description: The adapter contract, the GitHub adapter with a fine-grained PAT, and fail-closed configuration rules.
---

Git delivery in kubeseal-ui is platform-agnostic: fetch, branch, commit, and push go through a go-git
transport that works with any compatible remote. Only the review object (pull request, merge request) is host
specific, and that is the sole job of a proposal adapter.

## Contract

A proposal delivery does exactly this:

1. read the namespace mapping (repository, base branch, path template, auth reference, fixed mode)
2. push the change to a server-derived branch, `kubeseal-ui/<namespace>-<name>`
3. call the configured adapter with the pushed branch and commit
4. return `mode`, `branch`, `commit_sha`, `proposal_url`, and `argocd_sync_verified: false`

The branch name is deterministic, so retrying a delivery reconciles onto the same branch. An adapter failure
after the push returns `502 PROPOSAL_FAILED`; the branch is left in place and the retry with a fresh
`Idempotency-Key` tries the host call again.

Direct delivery never invokes an adapter, and a namespace cannot switch modes: policy fixes `direct` or
`proposal`.

## Configuration

The chart takes adapters as a list of maps and renders each one as a `name:type:token_file[:base_url]` entry
for `GITOPS_PROPOSAL_ADAPTERS`:

```yaml
api:
  gitops:
    enabled: true
    proposalAdapters:
      - name: github-pr
        type: github
        tokenFile: /var/run/secrets/git/proposal/token
        # baseUrl: https://github.example.com/api/v3   # GitHub Enterprise Server
    proposalCredentialSecretName: kubeseal-ui-proposal
    namespaces:
      - namespace: staging
        repository: org/platform-repo
        branch: main
        pathTemplate: clusters/{namespace}/{name}.yaml
        authRef: platform-repo
        mode: proposal
        proposalAdapter: github-pr
```

Fail-closed rules:

- a namespace that names an adapter which is not declared fails the render, and the API refuses to boot
- an unknown adapter `type` fails the render and the boot
- a malformed entry (missing name, type, or token file) or a duplicate name fails closed
- an empty adapter list is valid only while every mapped namespace is `direct`

## Create the token Secret

```bash
kubectl -n kubeseal-ui create secret generic kubeseal-ui-proposal \
  --from-file=token=./proposal-token
```

The file name must match the last path component of `tokenFile`. The chart mounts the directory read-only.

## GitHub adapter (`type: github`)

- Endpoint: `POST <base>/repos/<owner>/<repo>/pulls` with `Accept: application/vnd.github+json`,
  `X-GitHub-Api-Version: 2022-11-28`, and the token as a Bearer credential.
- Token: a fine-grained personal access token with **Pull requests read/write**, **Contents read**, and
  **Metadata read** on the target repository, stored in a Kubernetes Secret and mounted as a file. Read/write
  on Contents is harmless but unnecessary: the adapter only verifies that the proposal branch exists and opens
  the pull request, while the branch push itself uses the mapping's `authRef` credential, not this token. The
  file is read on every call, so rotating the Secret takes effect without a restart. Tokens never appear in
  configuration, logs, or responses.
- Base URL: empty means `https://api.github.com`; set `baseUrl` for GitHub Enterprise Server
  (`https://<host>/api/v3`).
- The repository identifier must be exactly `owner/repo`. Anything else fails before the host is called.
- Non-2xx responses fail the delivery. The delivery log records the status and a truncated host response; the
  token never appears in it.

## Adding a host adapter

1. Implement `ProposalProvider` in a package under `internal/gitops` in the API.
2. Read credentials from a mounted file per call rather than from configuration.
3. Add the type to the registry switch in `cmd/server/main.go` and fail closed on unknown types.
4. Add contract tests for request shape, success, host error, transport error, missing credential, and bad
   repository shape. The GitHub adapter tests in `internal/gitops/github_test.go` are the reference.

GitLab merge requests, Gitea/Forgejo, and Bitbucket adapters are not implemented yet. Generic direct delivery
does not depend on any of them.

## Troubleshooting

See [troubleshooting.md](troubleshooting.md) for the adapter failure modes: `read github token` (missing file),
`github token file is empty`, token scopes, GitHub Enterprise base URL, and the `owner/repo` shape.
