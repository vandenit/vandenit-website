# VANDENIT-DEPS-CYCLE-PR53: card-driven deps cycle for vandenit-website PR #53

Seeded by the merge-sweep 2026-12-19 ~02:15 CET per the standing deps cycle (cycle
precedents: PR #46 / card GR11T0lQ, PR #48 / card 9WhMTIwU, PR #51 / card 6b1b1612a835b9ee86301893).
Sweeps do NOT auto-merge dependabot PRs — this card is the sanctioned landing route.
The implementing worker commits this archive with its task. Comments in the PR / batch PR
in English; the factory VALIDATIE mail stays Dutch (fixed subject); Trello free text English.

## Problem

Dependabot PR #53 on vandenit/vandenit-website (opened 2026-12-18T21:03:23Z):
"Bump next from 16.5.1 to 16.5.2".

- diff scope exactly `package.json` + `pnpm-lock.yaml` (verified via `gh pr view --json files`)
- `mergeable: MERGEABLE`, `mergeStateStatus: BLOCKED` (required-review ruleset)
- `statusCheckRollup: []` — the empty rollup phenomenon (production-only CI trigger;
  the AC-5 zero-failing-checks proof style applies)
- base at seed time: `ae87e5850522b26e5b974ff28f4a76abbf8b317a` (= origin/main at seed)
- head: `5db6b25e92d8148ef8f4fe1f0cd8e93ef307f2bb`
- #53 is the ONLY open PR on the repo at seed time (stale #29 was reworked by Filip and
  merged 2026-12-09; nothing else open)

Main's last committed full-tier evidence bundles predate #53 (full-20261209-* era, around
the #52 cycle) — the worker's FIRST step is a fresh same-session untouched-main baseline
`./verify full`, with strict IDENTICAL_FAILING_SET attribution if any chronic red appears.
Treat `ae87e585` as "0 behind origin/main, sensor-green by construction of the #52 cycle"
until the fresh baseline proves it.

## Approach

One consolidated English batch PR off origin/main incorporating PR #53 at its exact target
version:

- `package.json`: `dependencies.next` `^16.5.1` -> `^16.5.2`; `devDependencies.eslint-config-next`
  untouched (dependabot bumped the runtime range only — verify nothing else moved in the
  manifest vs main, except the FACTORY_EXEMPT `.factory/spec.json` setpoint file)
- lockfile regen STRICTLY via `corepack pnpm@9.15.0` so all `pnpm.overrides` stay honored;
  diff the overrides block against main (byte-presence proof)
- strictly deps-only diff scope: batch PR changes exactly `package.json`, `pnpm-lock.yaml`
  plus the FACTORY_EXEMPT `.factory/spec.json` setpoint
- fresh untouched-main baseline `./verify full` BEFORE the batch (same session, mtime-newest
  run, parsed `overall_status`); pre-merge `./verify fast` in-loop + `./verify full`
  7-step final gate green on the candidate HEAD with a fresh evidence `report.json`
- merge proof: IF the merge is refused solely by REVIEW_REQUIRED (ruleset 6181027,
  enforce_admins disabled), the org-owner identity merges via `--admin` with an explicit
  English pre-merge audit comment (refusal text, policy, card verdict, sensor state) —
  the #46/#49/#52 precedent; otherwise plain `--merge`
- post-merge: `git pull --ff-only` FIRST, then `./verify fast` + `./verify full` both
  pinned to the exact merge sha (evidence run-ids cite the merge sha, never the pre-pull sha)
- close PR #53 superseded with an English comment citing the batch PR + merge sha
- AUTO-MERGED audit markers on PR AND card; the factory tick syncs card movements

## Acceptance criteria

- AC-1 inventory + exact version incorporation: the batch PR bumps `next` to exactly ^16.5.2
  matching #53's target; `eslint-config-next` untouched; no other manifest changes beyond
  the setpoint file.
- AC-2 deps-only diff scope: `git diff --name-only origin/main...HEAD` ⊆
  {`package.json`, `pnpm-lock.yaml`, `.factory/spec.json`}, with `.factory/spec.json`
  carrying only the FACTORY_EXEMPT setpoint swap (JSON parses, task_id assert).
- AC-3 corepack pnpm@9.15.0 lockfile/install/audit discipline: regen/install strictly via
  `corepack pnpm@9.15.0`; all `pnpm.overrides` honored (diff-proven); `pnpm audit`
  non-blocking findings listed, no new high/critical without attribution.
- AC-4 verified candidate: fresh untouched-main baseline `./verify full` (strict
  attribution for chronic reds: IDENTICAL_FAILING_SET against the baseline run, never
  wave-through), then `./verify fast` in-loop + `./verify full` 7-step final gate green on
  the candidate HEAD, fresh evidence `report.json` (mtime-newest, `overall_status` PASS).
- AC-5 merge proof: zero-failing-checks merge (empty PR check rollups attributed to the
  production-only CI trigger); REVIEW_REQUIRED-only refusals go through the owner `--admin`
  bypass with an explicit English pre-merge audit comment (ruleset 6181027 precedent).
- AC-6 post-merge `./verify fast` pinned to the merge sha (after `git pull --ff-only`).
- AC-7 post-merge `./verify full` pinned to the merge sha.
- AC-8 PR #53 closed superseded in English citing the batch PR + merge sha; AUTO-MERGED
  markers on PR AND card; factory card moved along by the tick sync.
