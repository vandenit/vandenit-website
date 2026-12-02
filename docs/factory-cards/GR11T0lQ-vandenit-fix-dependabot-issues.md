# Vandenit: fix dependabot issues

- **Trello-kaart:** https://trello.com/c/GR11T0lQ/165-vandenit-fix-dependabot-issues
- **Lijst:** To Refine
- **Labels:** vandenit-website
- **task_id:** VANDENIT-DEPENDABOT-FIXES
- **change_class:** deps

## Volledige analyse (origineel)

task_id: VANDENIT-DEPENDABOT-FIXES
change_class: deps
origin: Filip opened Trello card GR11T0lQ ("Vandenit: fix dependabot issues") to resolve the new Dependabot PR and security vulnerabilities accumulated in vandenit/vandenit-website since the prior VANDENIT-DEPENDABOT-CLEANUP (PR #41, merged commit 3cd7baa). Live GitHub and pnpm audit inspection shows one open Dependabot PR (#45: bump next from 16.4.5 to 16.4.6), one open high-severity GitHub Dependabot alert (#433: minimatch GHSA-cf2h-pxjq-68xw, caused by PR #41's minimatch@10 override resolving to 11.0.4), and three additional live pnpm audit advisories (minimatch moderate GHSA-c859-jr93-m5j4 and GHSA-hqmv-qgp3-jx75 patched in >=11.0.8; cross-spawn critical GHSA-ghv9-86vm-4v8m patched in >=7.1.0); this task consolidates all current Dependabot updates and fixable security advisories into one verified PR to main without regressing PR #41's overrides or the Next.js 16 content pipeline.

ACCEPTANCECRITERIA
AC-1: Every open Dependabot PR on vandenit/vandenit-website (currently PR #45 bumping next from 16.4.5 to 16.4.6, plus any additional app/dependabot PRs opened before pickup) is inventoried, its applicable dependency updates are incorporated into the consolidating PR, and the open Dependabot PRs are closed with a brief English comment referencing the consolidating PR while non-Dependabot PRs (specifically human PR #29 feature/hermes-podcast-blog) remain untouched. - Evidence: `gh pr list --repo vandenit/vandenit-website --author "app/dependabot" --state open --json number,title` returns `[]`, and `gh pr view 29 --repo vandenit/vandenit-website --json state` still reports `OPEN`, recorded in the PR evidence summary.
AC-2: All open fixable Dependabot security alerts and live pnpm audit advisories are resolved in package.json and pnpm-lock.yaml: minimatch@10 override resolves to >=11.0.8 (closing GitHub alert #433 GHSA-cf2h-pxjq-68xw plus moderate GHSA-c859-jr93-m5j4 and GHSA-hqmv-qgp3-jx75), cross-spawn resolves to >=7.1.0 (closing critical GHSA-ghv9-86vm-4v8m), and next resolves to >=16.4.6 (with eslint-config-next aligned/verified compatible). Any remaining advisory must be proven genuinely unpatchable upstream. - Evidence: `pnpm why next eslint-config-next minimatch cross-spawn` shows `next >= 16.4.6`, `minimatch` under `@typescript-eslint/typescript-estree` `>= 11.0.8`, and `cross-spawn >= 7.1.0`; `pnpm audit --json` reports 0 critical, 0 high, and 0 moderate fixable vulnerabilities; after merge to main, `gh api repos/vandenit/vandenit-website/dependabot/alerts?state=open` reports 0 open fixable alerts (alert #433 auto-resolved).
AC-3: Zero security-resolution regressions relative to merged PR #41 (commit 3cd7baa): all 30 existing entries in package.json `pnpm.overrides` remain present at equal or newer semver floors (only tightening minimatch@10 to >=11.0.8 and adding/updating overrides needed for AC-2), direct devDependency postcss remains >=8.5.23, and removed legacy packages from NEXT16-CONTENT-PIPELINE (contentlayer, tinacms) are not reintroduced. - Evidence: `git diff 3cd7baa..HEAD -- package.json` (or JSON key/version comparison script in PR evidence) confirms zero removed or downgraded `pnpm.overrides` keys and zero occurrences of `contentlayer` or `tinacms`.
AC-4: Manifest and lockfile remain strictly synchronized and compatible with the repo's pinned pnpm@9.15.0 toolchain (`packageManager` in package.json and `Dockerfile`), with `.pnpmrc` intact and `pnpm.overrides` actively applied rather than ignored by a newer global pnpm binary. - Evidence: running `corepack pnpm install --frozen-lockfile` (using pnpm@9.15.0) exits 0 with clean `git status` on `package.json` and `pnpm-lock.yaml`, and `pnpm why` confirms resolved versions in node_modules match `pnpm.overrides`.
AC-5: `.github/dependabot.yml` remains completely intact (schedule `interval: "daily"` and allow-list containing `next` and `gray-matter`), and deploy configuration (`Dockerfile`, `.github/workflows/dev-workflow.yml`) remains intact and compatible with production standalone builds. - Evidence: `git diff origin/main..HEAD -- .github/dependabot.yml .github/workflows/dev-workflow.yml Dockerfile` is empty.
AC-6: The application typechecks, lints, builds for production, and passes the full Playwright e2e smoke suite without regressions on the updated dependency tree. - Evidence: `./verify fast` and `./verify full` both exit 0 with PASS on `spec-guard`, `path-assertion-guard`, `secret-guard`, `typecheck`, `lint`, `production-build`, and `playwright-smoke` (with `.factory/spec.json` updated to this task's numbered ACs).
AC-7: All PR artifacts and follow-up documentation adhere to factory English-only rules, including an English PR title/body, English commits, English closing comments on superseded Dependabot PRs, and a concise English BAT guide at `docs/bat-guides/VANDENIT-DEPENDABOT-FIXES.md`. - Evidence: git diff contains `docs/bat-guides/VANDENIT-DEPENDABOT-FIXES.md`, and `gh pr view <pr-number> --repo vandenit/vandenit-website --json title,body` confirms English metadata and full inventory table of handled Dependabot PRs and advisories.

WIREFRAMES
N/A (no UI changes)

SENSOR-ADJUSTMENTS
None

REVIEW_PLAN
1. Diff scope check: inspect `git diff --stat origin/main..HEAD` to confirm only `package.json`, `pnpm-lock.yaml`, `.factory/spec.json`, `docs/bat-guides/VANDENIT-DEPENDABOT-FIXES.md` (and optional card archive under `docs/factory-cards/`) changed. Confirm zero edits to app code, content, `.github/dependabot.yml`, `.github/workflows/`, `Dockerfile`, or frozen sensor paths (`verify`, `scripts/verify/`, `playwright.config.ts`, `tests/e2e/`).
2. Regression check against PR #41 (`3cd7baa`): compare every key in `package.json` `pnpm.overrides` against `origin/main` to verify all 30 existing pins are preserved with equal or newer semver ranges, `minimatch@10` is upgraded to `^11.0.8` (or higher), `cross-spawn` is pinned to `^7.1.0` (or higher), `next` is `^16.4.6` (or higher), and neither `contentlayer` nor `tinacms` appears anywhere in the diff.
3. Toolchain & resolution check: confirm the lockfile was generated and verified under `pnpm@9.15.0` (so `pnpm.overrides` in `package.json` was honored, not ignored with a pnpm v10+/v11 warning), `pnpm install --frozen-lockfile` exits 0, `pnpm why next minimatch cross-spawn` shows patched versions, and `pnpm audit --json` reports 0 fixable critical/high/moderate advisories.
4. Sensor & GitHub state check: verify `.factory/evidence/` reports from `./verify fast` and `./verify full` both show overall PASS (all steps PASS, zero SKIPs on typecheck/lint/production-build/playwright-smoke). Verify via `gh pr list --repo vandenit/vandenit-website --author "app/dependabot" --state open` that zero Dependabot PRs remain open, PR #45 has an English closing comment linking the consolidating PR, and human PR #29 remains open and untouched. Confirm alert #433 (`GHSA-cf2h-pxjq-68xw`) is addressed by the lockfile resolution (`minimatch >= 11.0.8`) and note that GitHub auto-closes the alert once merged to `main`.
5. v27c test-premise predeclaration: No AC in this spec implies time-bound sibling absence (no sibling card, missing export, or absent directory is assumed at test time), so no sibling-absence self-simulation (`vi.mock` with `importOriginal` spread or Python fixture flags) is needed. All existing assertions in `tests/e2e/smoke.spec.ts` must remain completely untouched and unweakened.

CONSTRAINTS
- (a) i18n anti-patterns forbidden: no hardcoded language literals and all user-visible text must go through the i18n system (N/A for this task because no UI text or UI components may be changed).
- (b) e2e tests select via `data-testid`, never via user language (N/A here because `tests/e2e/` is frozen and MUST NOT be touched in this task).
- (c) Factory contract: spec -> worktree -> frozen `./verify` (`fast` and `full`) -> blind review -> PR -> Filip merge / auto-merge per card policy. `./verify`, `scripts/verify/`, `playwright.config.ts`, and `tests/e2e/` are frozen; if any dependency change requires a sensor modification, stop and escalate as a separate META-MR.
- (d) All agent-authored PR titles, PR bodies, commit messages, code comments, Dependabot PR closing comments, and Trello card comments MUST be in English.
- (e) Main (and `production`) is never pushed directly; every dependency change lands through a feature branch and Pull Request targeting `main`. Never touch or close non-Dependabot PRs (such as PR #29).
- (f) `.github/dependabot.yml` remains the single source of truth for update schedules (`interval: "daily"`) and the allow-list (`next`, `gray-matter`) and must not be modified.
- (g) Lockfile changes must strictly follow the repo's pnpm lockfile policy: `packageManager` is `pnpm@9.15.0` (matching `Dockerfile`), `.pnpmrc` stays intact, `pnpm-lock.yaml` stays strictly synchronized with `package.json`, and `pnpm install --frozen-lockfile` under `pnpm@9.15.0` must succeed cleanly. Watch out for global pnpm version skew: if the host `pnpm` prints `[WARN] The "pnpm" field in package.json is no longer read by pnpm`, use `corepack pnpm` (`pnpm@9.15.0`) so `pnpm.overrides` in `package.json` are actually read and locked into `pnpm-lock.yaml`.
- (h) Preserve the Next.js 16 lightweight content pipeline from `NEXT16-CONTENT-PIPELINE` (`lib/contentlayer.ts`, `gray-matter`, `react-markdown`), all 30 existing `pnpm.overrides` from PR #41 (`VANDENIT-DEPENDABOT-CLEANUP`), and the production-only deploy workflow in `.github/workflows/dev-workflow.yml`.

CONTEXT-FOR-PICKUP
- package.json
- .github/dependabot.yml
- .pnpmrc
- pnpm-lock.yaml (do not hand-edit; regenerate with pnpm@9.15.0)
- Dockerfile
- .github/workflows/dev-workflow.yml
- verify
- scripts/verify/guards.py
- scripts/verify/steps.py
- .factory/spec.json
- docs/factory-cards/b0j3rmgX-fix-all-vanden-it-website-depandabot-issues.md
- docs/bat-guides/VANDENIT-DEPENDABOT-CLEANUP.md
- tests/e2e/smoke.spec.ts

blocked_by: []
