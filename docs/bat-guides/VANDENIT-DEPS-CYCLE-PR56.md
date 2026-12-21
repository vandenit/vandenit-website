# BAT test guide — VANDENIT-DEPS-CYCLE-PR56

- **Card:** https://trello.com/c/UjUGSfp4/222-vandenit-merge-fresh-dependabot-pr-56-next-1652-1653-card-driven-deps-cycle
- **PR:** consolidated batch PR for this card — opened after the blind review; the PR URL and merge commit are recorded on the Trello card and in the PR evidence comments
- **Change class:** deps (single runtime dependency patch bump: `next` ^16.5.2 → ^16.5.3; `devDependencies.eslint-config-next` untouched at ^16.4.6; zero UI/content code changes)
- **What this change delivers:** the consolidated landing of Dependabot PR #56 ("Bump next from 16.5.2 to 16.5.3") at its exact target version. `pnpm-lock.yaml` was regenerated strictly with `corepack pnpm@9.15.0`: `next` resolves exactly 16.5.3 (lockfile `specifier: ^16.5.3` / `version: 16.5.3(...)`) and all 31 `pnpm.overrides` entries are byte-identical to main (diff-proven). Besides the next-subtree re-resolution (next + its @next/* binaries), pnpm 9.15.0's resolution normalizer refreshed a few non-next snapshot edges while producing the new lockfile: `@swc/helpers` 0.5.15 → 0.5.24 under the `@react-aria/*` snapshots of `@headlessui/react@2.2.0` (next already declares `@swc/helpers` 0.5.24 in both 16.5.2 and 16.5.3), peer-dependency snapshot keys of three eslint tooling packages, and `deprecated:` metadata lines on `@ungap/structured-clone@1.3.0` and `eslint@9.17.0`. Live `pnpm audit` is unchanged by the bump: before-audit on 16.5.2 = 4 moderate advisories (css-what ×3, node-semver ReDoS) + 1 high advisory (parse5 "denial of service through incorrect low-surrogate pairing", vulnerable >=7.0.0 <8.1.1, patched >=8.1.1 — parse5@7.3.0 is pulled in solely via rehype-raw@7.0.0 > hast-util-raw@9.1.0 in the content pipeline, pre-existing at main's resolution and unchanged by this bump); after-audit on 16.5.3 = the identical advisory set (same 5 advisory IDs), zero new advisories. No visible UI change is expected — the browser-visible consumer touched by this change is the Next.js framework itself (patch bump); everything else is lockfile churn as documented above, proven by the frozen `./verify` sensor.

## Verification evidence (worker, 2026-12-21)

- Fresh same-session untouched-main baseline `./verify full` on `3e6879e` (origin/main at seed): overall **PASS**, all 7 steps PASS.
- Candidate `./verify fast` + `./verify full` on the committed candidate HEAD: overall **PASS**, all steps PASS, no escalations (`path_guard_triggered: false`, `assertions_weakened: 0`).
- Post-merge clauses (to be executed and recorded in the PR evidence comments AFTER the batch PR merges — not yet executed at candidate time): `git pull --ff-only` first, then `./verify fast` + `./verify full` pinned to the exact merge sha (run-ids cite the merge sha, never the pre-pull sha).
- Blind review: the round-1 stateless verdict on this guide returned CHANGES_REQUESTED on guide wording (fixed in this rewrite; round-1 verdict preserved in the PR evidence comments); the final APPROVED verdict is recorded in the PR evidence comments on the batch PR.
- Exact run-ids and step summaries are recorded in the PR evidence comments on the batch PR (evidence dirs are gitignored).

## Live test steps (BAT deploy)

The site should behave exactly as the current main. Walk the core pages and watch for **0 console errors** on every page. The browser-visible consumer touched by this change is the Next.js framework itself (patch bump 16.5.2 → 16.5.3: rendering, hydration, image/font asset handling):

1. **Homepage `/`** — hero, header nav and footer render with correct styling (colors, spacing, fonts). Anchors: `data-testid="site-header"`, `data-testid="site-footer"` visible; 0 console errors.
2. **`/posts`** — blog heading "Building & Shipping with AI", featured card, tag filter chips and the post list render with the usual styled-components styling intact. Anchors: `posts-heading`, `featured-post-card`, `tag-filter-all`, and 3 × `post-list-card`; 0 console errors.
3. **`/posts/openlingo-dark-factory`** — article renders with title "How I Set Up a Dark Factory to Produce a First MVP of OpenLingo", author "Filip Van den Broeck" and the inline screenshot rendered centered inside the article (frontmatter + markdown pipeline intact). Anchors: `post-article`, `post-title`, `post-author` with exactly "Filip Van den Broeck", `post-content`; **0 console errors and no hydration mismatch**.
4. **`/skills/wiki-generator/README`** — skill doc renders with title, headings, lists, links and code blocks (react-markdown chain). Anchors: `skill-doc-article`, `skill-doc-title`, `skill-doc-content`; 0 console errors.
5. **`/how-i-work` and `/about`** — static pages render, engagement process section with numbered steps on `/how-i-work`, about header block on `/about`; anchors `engagement-process`, `about-header`; 0 console errors.
6. **Header nav sweep** — header nav links (Home, About, How I Work, Blog, Contact) route correctly; `/skills/wiki-generator` redirects to `/skills/wiki-generator/README` and lands 200.

## Fixture scenario

Not applicable — all content is in-repo (markdown files + skill docs); no fixture server is needed. The BAT pass executes steps 1–6 against the BAT deploy (deployed automatically by the factory tick after the merge) or a local production build. The repo uses `output: 'standalone'` in next.config.js — after `next build`, serve the standalone server on a free port outside the verify pool: copy `public/` and `.next/static` into `.next/standalone/` and run `node .next/standalone/server.js` (the default `next start` is not the canonical serve path for this config).

## What to watch as regression risks of THIS change

- **Next.js framework patch bump 16.5.2 → 16.5.3** (the only runtime-visible change): hydration mismatches, missing/failed font or image assets on any step-1-6 page, styled-components CSS emission. If any page renders unstyled, content-less or shows hydration warnings, that is a BAT finding.
- Everything else in this batch is lockfile churn as documented under "What this change delivers" (next-subtree re-resolution + pnpm 9.15.0 snapshot/metadata normalization with all 31 `pnpm.overrides` byte-identical and an identical advisory set before/after); `minimatch`/`cross-spawn`-style build chain packages remain pinned by the overrides and are invisible in the browser — their proof lives in `./verify full` (typecheck + lint + production build + e2e smoke) and the recorded audit evidence.
- No app code, content, `.github/dependabot.yml`, deploy workflow, Dockerfile or frozen sensors are touched.

## BAT verdict instructions

- All 6 steps pass with 0 console errors, no hydration mismatch and styling identical to the previous BAT build → reply **`BAT OK`** on the Trello card.
- Any deviation → reply **`BAT: <findings>`** on the card; the factory loop re-opens the work in Implementation.
