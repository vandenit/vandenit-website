# Vandenit: land the Hermes/Open Notebook podcast blog post (from stale PR #29) card-driven on main

- **Trello-kaart:** https://trello.com/c/i0Zpdi2B/177-vandenit-land-the-hermes-open-notebook-podcast-blog-post-from-stale-pr-29-card-driven-on-main
- **Lijst:** Implementation
- **Labels:** vandenit-website
- **task_id:** VANDENIT-HERMES-PODCAST-BLOG
- **change_class:** content

## Volledige analyse (origineel)

task_id: VANDENIT-HERMES-PODCAST-BLOG
change_class: content
blocked_by: []

FULL BAT-kickback rework spec (v18 archive source; the compact routing summary lives on the card after this export; archived md: docs/factory-cards/i0Zpdi2B-vandenit-land-the-hermes-open-notebook-podcast.md).

Human decision (Filip, card comment "BAT-BEVINDINGEN" 2026-12-09): "not ok: the blog item can be removed and this task can be closed". The landing work of attempt 1 (PR #47, merge 9663795) is superseded by this acceptance verdict: the blog post is removed from the site and the card closes out through the normal factory route. The original landing analysis (PR #29 port provenance, ground-truth corrections) stays in git history of this md file.

Chosen approach: work continues on the existing task branch VANDENIT-HERMES-PODCAST-BLOG (worktree .worktrees/VANDENIT-HERMES-PODCAST-BLOG), after syncing origin/main (81d94ad, which contains the PR #47 merge and the PR #49 next-16.5.0 deps cycle):

1. Delete content/posts/hermes-open-notebook-podcast-voice-cloning.mdx.
2. Revert tests/e2e/smoke.spec.ts to the pre-#47 ground truth: toHaveCount(3) and BLOG_SLUGS with only the three remaining slugs, assertions and data-testid selectors byte-identical (strength-preserving revert). This is the predeclared tests-only frozen-file escalation BY DESIGN (META-MR): any edit to an existing test file trips the path-assertion-guard, so the report will show ESCALATE_PATH_GUARD solely from this path.
3. Replace the per-task setpoint .factory/spec.json IN PLACE with this removal spec (legacy layout: this repo's T0-era verify engine resolves ONLY .factory/spec.json, which is the engine's FACTORY_EXEMPT path; it does not read .factory/specs/<TASK-ID>.json).
4. Rewrite docs/bat-guides/VANDENIT-HERMES-PODCAST-BLOG.md so the BAT steps test the post-removal site.
5. Nothing else: app/, components/, lib/, package.json, pnpm-lock.yaml, Dockerfile, CI stay untouched; PR #29 stays OPEN.

Route: corepack pnpm install --frozen-lockfile after the merge (post-#49 lockfile), ./verify fast + ./verify full with the setpoint on the committed candidate HEAD, L3-M manual browser pass executing the BAT guide on the production build, blind Orchestrator (Argon) review, PR with the full evidence bundle. Because the verify report carries the by-design ESCALATE_PATH_GUARD, the dispatch verdict auto_merge: true is overridden per v19 strict + factory RC-SS5.1: the merge stays human, so the card routes via the Dutch [ACTIE - VALIDATIE] mail + move to READY_FOR_FILIP (worker never merges).

AC pointers:
- AC-1 removal: content/posts/hermes-open-notebook-podcast-voice-cloning.mdx deleted; /posts serves 3 post-list-card tiles on the production build; /posts/hermes-open-notebook-podcast-voice-cloning no longer resolves (404); the three remaining posts (openlingo-dark-factory, blind-coder-sighted-reviewer, automated-wiki-generation-hermes-chatgpt) untouched; PR #29 stays OPEN.
- AC-2 e2e revert: tests/e2e/smoke.spec.ts exactly the inverse of the landing hunks (toHaveCount(4) -> (3); the hermes slug dropped from BLOG_SLUGS); every assertion and selector preserved.
- AC-3 setpoint + docs: .factory/spec.json carries this removal spec (task_id, change_class content, origin documents the BAT kickback); docs/bat-guides/VANDENIT-HERMES-PODCAST-BLOG.md rewritten for the removal state; the card md-archive updated to this rework; allowed diff = exactly those 4 paths + the deleted .mdx.
- AC-4 environment: corepack pnpm install --frozen-lockfile clean on the post-#49 tree (corepack pnpm 9.15.0), clean git status after install.
- AC-5 verify: ./verify fast + ./verify full on committed candidate HEAD with a fresh .factory/evidence/<run-id>/report.json pinned to HEAD; by-design escalation shape: spec-guard, secret-guard, typecheck, lint PASS and production-build + playwright-smoke PASS in the full tier, while path-assertion-guard escalates exclusively on the predeclared tests/e2e/smoke.spec.ts edit (sensor_changes exactly that one path; assertions_weakened == 2: the two modified lines ARE the predeclared BLOG_SLUGS removal and toHaveCount(4)->(3) change, each counted as one escalating event by this repo's assertion guard); guards.secret_guard_triggered false; overall ESCALATE_PATH_GUARD.
- AC-6 review + human route: blind Orchestrator (Argon) review APPROVED (0 verdict-blocking defects; L3-M findings pass recorded in evidence); PR with full evidence bundle; BAT-guide link comment; PATH-GUARD-ESCALATIE marker; Dutch VALIDATIE mail; card to READY_FOR_FILIP; Filip merges, then BAT-accepts and the card closes.

Constraints core: worker never pushes or merges to main; i18n through the site's established text conventions (no hardcoded language literals); e2e selectors via data-testid; all PR/commit/doc text in English (mails to Filip stay Dutch).
