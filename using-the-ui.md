---
title: Using the UI
description: Reveal, stage, review, check, and deliver a secret change from the web interface.
---

This page walks the workflow in the browser. The capabilities behind each action are in
[Capabilities and roles](capabilities.md). The states that refuse an edit, and the error codes that explain
them, are in [Troubleshooting](troubleshooting.md).

## Editing a SealedSecret

1. Open a Git-managed SealedSecret whose Git and live states match. The mode switch above the list flips the
   document between **Keys** and the read-only **YAML** the cluster holds.
2. Key names are listed; values remain concealed.
3. Reveal a key only when needed. The browser receives only that key, and **Conceal** drops it again. A reveal
   is a look, not a change; it stages nothing.
4. Stage each change inside its own key row. **Change** an existing key (Replace or Delete), **Add a key** for
   a key the Secret does not have yet, **Remove** to stage a deletion directly, and **Discard** to undo. A
   value longer than one line, such as a private key, a kubeconfig, or a config file, needs the **lines**
   control beside the value field, which opens it into a box several lines tall. The one-line field is a
   password field, and HTML drops newlines from those, so a block pasted into it would arrive silently joined
   into a single line.
5. Press the button at the foot of the page once for everything staged together. It carries the name of the
   next press rather than the name of a stage, so there is nothing to work out about where you are.
   **Review change** sends the batch as a single request and names the keys and operations it covers, never
   values. **Apply & check** confirms the encrypted patch and runs the dry run against the branch in the same
   press; the server edits only the entries you staged and leaves the rest of the manifest untouched.
   **Deliver to Git**, or **Create proposal** where the namespace delivers by proposal, delivers through the
   namespace policy. **Edit**, on the workflow rail above and in the bar over the review or the check, drops
   the review and the check and returns you to the rows with everything staged still there. The button at the
   foot never steps back.
6. Review the encrypted Git diff beside the document. The panel names the file the check resolved and the
   branch, so the destination is on screen before the delivery press.
7. Check ArgoCD and SealedSecret reconciliation separately.

## Creating a SealedSecret

Creating a Secret runs the same review-and-deliver flow, from a manifest rather than a key list. The **Name**
field and the manifest's `metadata.name` are one value in two places, and whichever is written last holds:
typing in the field moves the line, and writing or pasting the line moves the field. They cannot disagree,
which matters because the server refuses a manifest whose name is not the one the request carries. **Scope**
selects Strict, Namespace, or Cluster; Cluster also requires `access:manage` in the global grant set. **Target
directory** offers the mapping's own template and the directories its `allowedPaths` permits, and an optional
**Further subdirectory** names a depth beneath the chosen directory. Once encrypted, only ciphertext is held:
the form folds to a summary row with **Edit** to reopen the manifest, and **Discard encrypted draft** clears
the name and target directory with it.

## What the browser holds

Every reveal, patch, and delivery attempt creates a security event without recording values. Plaintext is
non-cacheable and never stored in browser persistence. A revealed value is cleared when its key is edited,
when a delivery lands, after 30 seconds, on logout, or on navigation. Unrequested values never enter the
browser.
