---
title: Capabilities and roles
description: What each capability allows, built-in roles, and the platform-admin boundary.
---

kubeseal-ui separates plaintext, platform, and Git-delivery permissions. Roles are convenience bundles only.
The API checks capabilities, never role names, so a custom role must list every capability it needs.

The per-operation and per-role reference is the [Capability matrix](capability-matrix.md). This page explains
the model behind it.

## Capabilities

| Capability | Allows |
|------------|--------|
| `metadata:read` | list and inspect encrypted namespaces and SealedSecrets |
| `secret:seal` | create new sealed secrets, and add, replace, or delete keys in an existing one |
| `secret:decrypt` | reveal exactly one existing value (requires `ENABLE_DECRYPT=true`) |
| `gitops:propose` | deliver through a proposal adapter (pull or merge request) |
| `gitops:push` | deliver directly to the mapped branch |
| `access:manage` | cluster-wide creation or editing, paired with `secret:seal` |

Capability resolution starts from the OIDC groups claim. How a group becomes capabilities depends on whether
the deployment mounts a policy document:

- **With `CONFIG_PATH` set**, the document maps group names to roles, built-in or custom, and a rule may scope
  its grant to particular namespaces or to any namespace. The API refuses to boot on a document it cannot
  parse rather than serving one the operator did not write, and re-reads it on `SIGHUP`. Mounting a document
  is a cutover, not an addition: while one is loaded, a group name that merely matches a built-in role grants
  nothing.
- **With no document**, a group grants a bundle only when it is named exactly after a built-in role. An
  unmatched group silently yields no capabilities.

Matching groups contribute a union of capabilities.

## Built-in roles

| Role | Capabilities |
|------|--------------|
| viewer | `metadata:read` |
| editor | `metadata:read`, `secret:seal` |
| secret-manager | `metadata:read`, `secret:seal`, `secret:decrypt` |
| release-proposer | `metadata:read`, `gitops:propose` |
| release-pusher | `metadata:read`, `gitops:push` |
| platform-admin | `metadata:read`, `secret:seal`, `access:manage` |

## Platform-admin boundary

Administrative authority does not implicitly grant access to every namespace's sensitive payload:

- platform-admin does **not** implicitly decrypt all secrets. `secret:decrypt` is a separate capability that
  must be granted explicitly.
- platform-admin does **not** implicitly push to Git. `gitops:push` and `gitops:propose` are separate.
- platform-admin gains cluster-wide **sealing** (with `secret:seal`), not team plaintext.

This is pinned by tests: administrators lack implicit sensitive access, and the UI renders capability-gated
actions only for users who hold the capability.

## Namespace boundaries

- A capability is necessary but not sufficient. Delivery mode is fixed by the namespace policy, and the
  namespace's Git mapping must exist and match the live resource.
- Direct namespaces cannot propose; proposal namespaces cannot push directly.
- A namespace policy may fix which mode applies. Users cannot downgrade a proposal namespace to direct push.

## Custom roles

Custom roles are complete capability lists for teams that need separation of duties, for example a role that
can prepare secrets (`secret:seal`) but neither decrypt nor deliver. Group rules map exact identity-provider
group names to one role. Duplicate group rules, unknown role references, and a built-in role redeclared with a
different bundle fail validation.

## Separation of duties

- Sealing and editing (`secret:seal`) are separate from sensitive read (`secret:decrypt`) and release
  (`gitops:push`, `gitops:propose`).
- Patching a key requires `secret:seal` only. The server never decrypts: `add` and `replace` seal just the
  value they introduce, `delete` drops one entry, and every other entry is carried through byte for byte.
  `secret:decrypt` is reveal-only.
- Release duties split further. `gitops:propose` (branch plus review object) and `gitops:push` (direct
  delivery) are independent capabilities, so a team can require review before delivery.

## Using the UI

The browser workflow, covering reveal, staging, review, check, delivery, and creating a Secret, is in
[Using the UI](using-the-ui.md).
