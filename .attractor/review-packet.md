# Review Context Packet

## Acceptance criteria (review basis)

Ticket AI-5574: exquisite-harness: declare Node 24 in devEngines.runtime

- AC1: The root `package.json` declares `"devEngines": { "runtime": { "name": "node", "version": "24.x" } }` (no `onFail`) and `engines.node` `"24.x"`, the same string.
- AC2: Only the root `package.json` has `devEngines`. If another `package.json` has `engines.node` (none on 2026-11-16; re-check), set it to `"24.x"` too.
- AC3: In each CI file listed above, Node comes only from `actions/setup-node` v7 (v6.3 or later reads `devEngines.runtime`) with `node-version-file: 'package.json'`: no literal `node-version:`, no `.node-version` file, and no `pnpm/setup` `runtime:`. Keep the job's pnpm store cache and the repo's action-pinning style. (Envoy run: delivered as exact `diff` blocks in the commit message body and PR description per criterion 7, not as committed workflow edits.)
- AC4: Each job in the CI files above gets an `actions/setup-node` step before its first `pnpm` or `node` command. (Envoy run: delivered via the `diff` blocks per criterion 7.)
- AC5: Invariant: local dev stays on 24; CI moves from the runner's preinstalled Node (22.x today) to 24 on purpose; nothing else changes major. No build, deploy, or script path that read a changed or removed file or field breaks: before you change anything, check the Dockerfiles, `sst.config.ts`, CDK code and scripts for reads of `.node-version` or `engines.node`.
- AC6: Rollout step: list every place that runs `npm` or `npx` on a Node that does not come from `package.json` (Dockerfile base images, `docker-compose` files, git hooks, `package.json` scripts, shell scripts, CI jobs), with its Node major, in the PR description. npm 11 fails `npm install`, `npm run` and `npx` with `EBADDEVENGINES` when the major differs from `devEngines.runtime`, in pnpm repos too. If one differs from `24`, stop and ask the repo owner; the fix (for example, a Docker base image change) goes in a separate PR that merges first.
- AC7: Envoy run: do not change files under `.github/workflows/`. The Envoy GitHub App has no `workflows` permission, so GitHub refuses a push that changes them. Make all the other changes in the run, including composite actions under `.github/actions/`. For each workflow file that the criteria above change, put the exact change as a `diff` block in the commit message body and in the PR description. The reviewer pushes it to the PR branch before the merge. In an Envoy run, this replaces the workflow-file part of the criteria above.
- AC8: Verification: PR CI log shows that `actions/setup-node` resolved Node `24.x` from `package.json` (requires the reviewer to apply the workflow diff first; human-owned check).
- AC9: Verification: in a fresh checkout, `mise ls --current node` shows `24.x` from `package.json` (needs `idiomatic_version_file_enable_tools` to include `node`, which `ax doctor` sets after AI-5532; human-owned check).

Changed files in review scope (vs `origin/main`, pipeline artifacts filtered out):

- package.json

## Unified diff

```diff
diff --git a/package.json b/package.json
index 0f4a758..eaabafd 100644
--- a/package.json
+++ b/package.json
@@ -1,6 +1,6 @@
 {
   "name": "exquisite-harness",
-  "version": "0.22.1",
+  "version": "0.22.2",
   "private": true,
   "description": "Choose a harness, choose a provider, go.",
   "type": "module",
@@ -50,5 +50,11 @@
   "packageManager": "pnpm@11.1.1+sha512.d1fdf5f73c617b64fa1a56a81c3c8dfe0e966e33a6010aa256b517ae77be21d93e05affc0de1a83b0e4f29d569f68b446ae8f068cd7247c0bb3df0fb4d7bdf9a",
   "engines": {
     "node": "24.x"
+  },
+  "devEngines": {
+    "runtime": {
+      "name": "node",
+      "version": "24.x"
+    }
   }
 }
```
