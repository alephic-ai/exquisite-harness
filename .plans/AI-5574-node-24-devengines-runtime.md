# Declare Node 24 in devEngines.runtime Implementation Plan

## Goal

Make the root `package.json` the single source of truth for Node 24:

- add `"devEngines": { "runtime": { "name": "node", "version": "24.x" } }`
  (no `onFail`) next to the existing `engines.node: "24.x"`;
- deliver the CI change, which makes every Node-running job get Node from
  `actions/setup-node@v7` with `node-version-file: 'package.json'`, as exact
  `diff` blocks in the commit message. The Envoy app can't push
  `.github/workflows/`.

Ticket: AI-5574 (rollout AI-5536, convention AI-5531).

## Scope Boundary

In scope:

- `package.json`: add `devEngines`, and bump `version` `0.22.1` → `0.22.2`.
  The bump is required: the version guard rejects a `package.json` change
  without one, see Assumption A7.
- Workflow diffs for `ci.yml`, `release.yml` and `version-guard.yml`. They go
  in the commit message body only and are never written to the committed tree.
- A list of places that run npm or npx (the result is "none"), in the commit
  message body.

Out of scope (do NOT do):

- Editing any file under `.github/workflows/`. A push that does is refused.
- Adding `cache: pnpm` or any cache. No job has a pnpm store cache today
  (A4), so "keep the cache" is a no-op.
- Adding setup-node to `release.yml`'s `homebrew` job. It runs no `node` or
  `pnpm` command and checks out `alephic-ai/homebrew-tap`, which has no
  `package.json` (A17).
- Changing `@types/node` (already `24.13.0`), the lockfile, `.prettierignore`,
  docs, `mise.toml`, Docker images, Lambda runtimes or Vercel settings.
- Running the `bump-node` skill. The installed skill has no "normalize mode",
  never adds `devEngines`, and its step 7 (`pnpm add -D @types/node@24`) would
  churn the lockfile (A18). Use the ticket's fallback and edit by hand.
- Opening a PR, cloning, or tagging. The runner does that, and releases are
  automatic on merge.

## Context for Implementer

- Repo rules are in `CLAUDE.md`:
  - versions are plain `X.Y.Z`;
  - a merge to main releases automatically;
  - `package.json` is release-affecting.
- Standards are in `~/.claude/skills/coding-best-practices/SKILL.md`. There
  is no `.agents/overrides/`. No source files are created, so no naming or
  placement decisions arise. `DESIGN.md` "File map" (line 535) lists `src/`
  only, so it needs no update.
- Add no committed test (`testing.md › Don't Test`). This is static config.
  The real contract (setup-node and npm reading `devEngines.runtime`) belongs
  to external tools, and only a real CI run shows it. A bun test reading
  `package.json` would pin config text. The red/green checks below are
  throwaway shell assertions.
- Reference for a version bump: `git show 6143613 -- package.json` changed
  `"0.22.0"` to `"0.22.1"`, with the body line "Bump version to 0.22.1 for
  the version guard".
- Reference for workflow step style, with major-tag pins
  (`.github/workflows/ci.yml:15-24`):

  ```yaml
        - name: Checkout
          uses: actions/checkout@v6

        - name: Install pnpm
          uses: pnpm/action-setup@v4

        - name: Install Bun
          uses: oven-sh/setup-bun@v2
          with:
            bun-version: latest
  ```

- The first Node or pnpm command in each job, where setup-node must come
  before:
  - `ci.yml` `test`: `pnpm install` at `:26-27`.
  - `release.yml` `release`: `node -p` at `:50-54`. It runs unconditionally,
    before the `steps.rel` gate, so the new step has no `if:`.
  - `version-guard.yml` `version-bump`: `node -e` in
    `scripts/check-version-guard.sh:14,41`, called at `:35-40`.
- `.attractor/` holds pipeline artifacts that `pnpm format:ci` flags. They
  aren't caused by this change. Stage `package.json` by path only.

## Load-Bearing Assumptions

- **A1 VERIFIED.** `actions/setup-node@v7` exists, and `v7` points at
  `v7.1.0` (`git ls-remote --tags https://github.com/actions/setup-node.git`).
- **A2 VERIFIED.** With `node-version-file: package.json`, setup-node v7 reads
  `volta.node`, then `devEngines.runtime` (the entry named `node`), then
  `engines.node`. Evidence: `src/util.ts@v7` lines about 24-44, and the
  v6.3.0 release notes. This repo has no `volta` field.
- **A3 VERIFIED.** setup-node v7 caches automatically only when
  `packageManager` is npm (`action.yml@v7`, `package-manager-cache`). Here it
  is `pnpm@11.1.1`, so placing setup-node before `pnpm/action-setup` can't
  fail by looking for pnpm.
- **A4 VERIFIED.** No job has a pnpm store cache: `ci.yml:18-27` and
  `release.yml:117-131` use `pnpm/action-setup@v4` with no `cache`, and
  there's no `actions/cache` step.
- **A5 VERIFIED.** pnpm 11.1.1 with `devEngines.runtime` and no `onFail`:
  `install --frozen-lockfile` exits 0, the lockfile stays byte-identical, and
  no runtime is downloaded (temp-copy probe).
- **A6 VERIFIED.** Formatting puts `devEngines` right after `engines`
  (`sort-package-json@3.7.1` `index.js:583-587`), and `prettier --check`
  passed on the edited copy.
- **A7 VERIFIED.** A `package.json` change needs a version bump
  (`scripts/release-affecting-files.sh:12`,
  `scripts/check-version-guard.sh:90-105`). On 2026-12-02,
  `gh release view eh-v0.22.2` printed "release not found", and the latest
  release is `eh-v0.22.1`. Task 1 Step 2 re-probes.
- **A8 VERIFIED.** Merging publishes `eh-v0.22.2` and rewrites the Homebrew
  formula (`release.yml:56-63,156-188`). This is the normal flow.
- **A9 VERIFIED.** Nothing reads `engines.node` or `.node-version`:
  - none of these exist: `.node-version`, `.nvmrc`, Dockerfile,
    `docker-compose`, `sst.config.*`, `cdk.json`, `mise.toml`,
    `.tool-versions`, `.github/actions/`, `.husky`, lefthook;
  - `src/` reads only `pkg.version` (`src/main.ts:38`, `src/update.ts:72`).
- **A10 VERIFIED.** Nothing runs npm or npx:
  - `package.json` scripts call bun, tsx, prettier, eslint, concurrently and
    tsc;
  - `install.sh` uses curl;
  - `scripts/*.sh` call node and git;
  - the workflows call pnpm, node, gh and curl;
  - `pnpm/action-setup@v4` runs its bundled `pnpm.cjs` through
    `process.execPath` in its own folder (`src/install-pnpm/run.ts:35@v4`);
  - grep finds no `npx`.
- **A11 VERIFIED.** npm 11.19.1 on Node v24.22.3 fails `npm run` with
  `EBADDEVENGINES` when `devEngines.runtime` is `22.x`, and runs when it is
  `24.x`.
- **A12 VERIFIED.** pnpm 11.1.1 never fails on a Node mismatch. Probed at
  `22.x` and `25.x` on Node 24: it warns or stays silent, and exits 0. So PR
  CI passes before the reviewer applies the diff.
- **A13 VERIFIED.** On Node v24.22.3, `pnpm test` passes 285 tests with 0
  failures. In `pnpm lint:ci`, eslint and tsc pass, and prettier fails only
  on `.attractor/**`.
- **A14 VERIFIED.** The Step 4 diff passes `git apply --check` on this
  checkout and passes `prettier --config prettier.config.js --check`, which
  also parses the YAML.
- **A15 VERIFIED.** The default commit cleanup strips the single space on
  blank diff context lines. The result still applies but isn't byte-exact.
  `--cleanup=verbatim` round-trips the block byte-identical (probe).
- **A16 UNVERIFIED.** The ticket says the runner preinstalls Node 22.x.
  Nothing depends on it. Closing probe: after the reviewer applies the diff,
  the PR CI "Install Node" step resolves `24.x`.
- **A17 VERIFIED.** The `homebrew` job (`release.yml:185-270`) runs only
  curl, sha256sum and git, and it checks out `homebrew-tap`, which has no
  `package.json`. Setup-node would fail there, so leave the job unchanged.
- **A18 VERIFIED.** `~/.claude/skills/bump-node/SKILL.md` has no normalize
  mode, never adds `devEngines`, and its step 7 re-adds `@types/node`. So
  edit by hand.
- **A19 UNVERIFIED (external).** mise reads `devEngines.runtime` only after
  AI-5532, and mise isn't installed here. No `mise.toml` is added (out of
  scope). The human runs `mise ls --current node`. Mark that `ac.json` item
  `blocked` if it can't be run.

## File Map

| Path | Change | What |
| --- | --- | --- |
| `package.json` | edit | Add a `devEngines` block after `engines`. Bump `version` to `0.22.2`. |

Not changed in the tree; delivered as `diff` blocks in the commit message only:

- `.github/workflows/ci.yml`
- `.github/workflows/release.yml`
- `.github/workflows/version-guard.yml`

## Tasks

### Task 1: Declare Node 24 in devEngines.runtime and hand over the CI diffs

**Step 1: Red check (expect FAIL).**

```bash
node -e 'const p=require("./package.json");const ok=p.devEngines?.runtime?.name==="node"&&p.devEngines.runtime.version==="24.x"&&!("onFail" in p.devEngines.runtime)&&p.engines.node===p.devEngines.runtime.version&&p.version==="0.22.2";console.log(ok?"PASS":"FAIL");process.exit(ok?0:1)'
```

It must print `FAIL`, because `devEngines` is missing.

**Step 2: Re-probe the version and the extra manifests.**

```bash
gh release view eh-v0.22.2   # must print "release not found"
find . -name package.json -not -path './node_modules/*'   # must print only ./package.json
```

- If `eh-v0.22.2` exists, use the next unreleased patch version everywhere
  this plan says `0.22.2`, including the Step 1 assertion.
- If another `package.json` appears with `engines.node`, set it to `"24.x"`,
  but do not add `devEngines` there.

**Step 3: Edit `package.json`.**

- Change `"version": "0.22.1"` to `"version": "0.22.2"`.
- Replace the tail of the file, which is currently:

  ```json
    "engines": {
      "node": "24.x"
    }
  }
  ```

  with:

  ```json
    "engines": {
      "node": "24.x"
    },
    "devEngines": {
      "runtime": {
        "name": "node",
        "version": "24.x"
      }
    }
  }
  ```

  Keep the file's 2-space indent, no trailing commas, and the final newline.

**Step 4: Generate the workflow diff in a scratch copy. Never edit `.github/` in the checkout.**

```bash
W=$(mktemp -d); cp -r .github "$W/"; git -C "$W" init -q && git -C "$W" add -A && git -C "$W" -c user.name=x -c user.email=x@x commit -qm base
```

In `$W/.github/workflows/`, insert this block (6-space indent, then a blank
line):

```yaml
      - name: Install Node
        uses: actions/setup-node@v7
        with:
          node-version-file: 'package.json'

```

Put it immediately before:

- `      - name: Install pnpm` in `ci.yml`;
- `      - name: Read package version` in `release.yml`;
- `      - name: Require a version bump for release-affecting changes` in
  `version-guard.yml`.

Then:

```bash
git -C "$W" diff > /tmp/ai-5574-workflows.patch
git apply --check /tmp/ai-5574-workflows.patch      # in the real checkout; prints nothing
pnpm exec prettier --config prettier.config.js --check "$W"/.github/workflows/*.yml
```

`--config` is required. Without it, files under `/tmp` get Prettier's
defaults (`singleQuote: false`) and `'package.json'` fails the check.

The patch must have exactly 3 hunks, each `@@ … +…,11 @@` adding 5 lines.
The expected hunk headers are `ci.yml @@ -15,6 +15,11 @@`,
`release.yml @@ -47,6 +47,11 @@` and `version-guard.yml @@ -32,6 +32,11 @@`.

**Step 5: Green check and gates, before committing.**

```bash
# re-run the Step 1 assertion; it must print PASS
git status --short -- .github                      # must print nothing
git add package.json && bash scripts/check-version-guard.sh --staged
# --staged expects: Version bumped: 0.22.1 -> 0.22.2 (no existing eh-v0.22.2 release)
```

Then run Verification commands 2-4.

**Step 6: Commit.**

- Write the message to `/tmp/ai-5574-msg.txt` using the template below,
  pasting `/tmp/ai-5574-workflows.patch` verbatim inside the fence.
- Then run:

  ```bash
  git add package.json && git commit --cleanup=verbatim -F /tmp/ai-5574-msg.txt
  ```

````text
chore: declare Node 24 in devEngines.runtime (AI-5574)

- Add devEngines.runtime { name: node, version: 24.x } (no onFail) beside
  engines.node 24.x, so actions/setup-node (v6.3+) and mise read one value
- Bump version to 0.22.2 for the version guard (package.json is
  release-affecting)

npm/npx on a Node not from package.json: none found. No Dockerfile,
docker-compose, git hooks, or CI job runs npm/npx; package.json scripts
use bun/tsx/prettier/eslint/concurrently/tsc; install.sh uses curl;
scripts/*.sh use node + git.

Workflow changes (Envoy cannot push .github/workflows/): reviewer, apply
this to the PR branch before merging (save the block as wf.patch, then
`git apply wf.patch`). The homebrew job runs no node/pnpm and is unchanged.

```diff
<contents of /tmp/ai-5574-workflows.patch>
```

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
````

**Step 7: Post-commit check.**

```bash
git log -1 --format=%B | sed -n '/^```diff$/,/^```$/p' | sed '1d;$d' | cmp - /tmp/ai-5574-workflows.patch
```

The command must print nothing, which means the diff round-trips exactly.
The PR description must carry the same npm/npx list and the same `diff`
block. If you write or hand over the PR body, copy them from the commit.

## Verification

Run these from the repo root after committing. Run `git fetch origin main`
first if `origin/main` is stale.

```bash
# 1. Prints PASS
node -e 'const p=require("./package.json");const ok=p.devEngines?.runtime?.name==="node"&&p.devEngines.runtime.version==="24.x"&&!("onFail" in p.devEngines.runtime)&&p.engines.node===p.devEngines.runtime.version&&p.version==="0.22.2";console.log(ok?"PASS":"FAIL");process.exit(ok?0:1)'
# 2. Exits 0; the lockfile is unchanged
pnpm exec prettier --check package.json && pnpm install --frozen-lockfile && git diff --exit-code pnpm-lock.yaml
# 3. eslint and tsc pass; prettier may warn ONLY about .attractor/** (pipeline artifacts, A13)
pnpm lint:ci; pnpm format:ci 2>&1 | grep '\[warn\] ' | grep -v '\.attractor/' | grep -v 'Code style issues'   # second command prints nothing
# 4. 0 failures
pnpm test
# 5. Prints "Version bumped: 0.22.1 -> 0.22.2 (no existing eh-v0.22.2 release)"
bash scripts/check-version-guard.sh
# 6. Only package.json; the second command prints nothing
git diff origin/main --stat -- . ':!.attractor' ':!.plans'; git diff origin/main -- .github
# 7. Prints nothing: the commit's diff block equals the generated patch
git log -1 --format=%B | sed -n '/^```diff$/,/^```$/p' | sed '1d;$d' | cmp - /tmp/ai-5574-workflows.patch
```

Human checks, outside this run:

- After the reviewer applies the diff, the PR CI "Install Node" step
  resolves `24.x` from `package.json` (A16).
- `mise ls --current node` shows `24.x` in a fresh checkout (A19).
