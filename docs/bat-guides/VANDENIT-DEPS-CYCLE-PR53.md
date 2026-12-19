# BAT test guide — VANDENIT-DEPS-CYCLE-PR53

- **Card:** https://trello.com/c/YKeixJ03
- **PR:** https://github.com/vandenit/vandenit-website/pull/54 (merge commit `486d274`)
- **Change class:** deps (single runtime dependency patch bump: `next` ^16.5.1 → ^16.5.2; `devDependencies.eslint-config-next` untouched at ^16.4.6; zero UI/content code changes)
- **What this change delivers:** the consolidated landing of Dependabot PR #53 ("Bump next from 16.5.1 to 16.5.2") at its exact target version. `pnpm-lock.yaml` was regenerated strictly with `corepack pnpm@9.15.0`: `next` resolves exactly 16.5.2 (dependabot-equivalent, specifier `^16.5.2`), the `next` subtree only (41 additions / 41 deletions) and all 31 `pnpm.overrides` entries byte-identical to main (diff-proven). Incidental transitive re-resolutions that Dependabot's own PR #53 lockfile carried (`@swc/helpers`, `baseline-browser-mapping`) are deliberately kept frozen at main's resolutions. Live `pnpm audit` is unchanged by the bump: 4 moderate findings before and after (css-what ×3, node-semver ReDoS), `high: 0, critical: 0`. No visible UI change is expected — the browser-visible consumer touched by this change is the Next.js framework itself (patch bump); everything else is lockfile-only, proven by the frozen `./verify` sensor.

## Verification evidence (worker, 2026-12-19)

- Fresh same-session untouched-main baseline `./verify full` on `ae87e585` (run `full-20261219-012110`): all 7 steps PASS.
- Candidate `./verify fast` (`fast-20261219-012323`) + `./verify full` (`full-20261219-012333`) on candidate `ceaeb7e`: all steps PASS, no escalations.
- Blind review round 1 APPROVED (0 defects).
- Post-merge `git pull --ff-only` then `./verify fast` (`fast-20261219-012840`) + `./verify full` (`full-20261219-012851`), both pinned to the merge sha `486d274`: all steps PASS.
- BAT deploy: DEPLOY_OK 2026-12-19 (build `486d274`), live at https://ubuntu-2204-jammy-amd64-base.tail6a7a90.ts.net:3011

## Live test steps (BAT deploy)

The site should behave exactly as the current main. Walk the core pages and watch for **0 console errors** on every page. The browser-visible consumer touched by this change is the Next.js framework itself (patch bump 16.5.1 → 16.5.2: rendering, hydration, image/font asset handling):

1. **Homepage `/`** — hero, header nav and footer render with correct styling (colors, spacing, fonts). Anchors: `data-testid="site-header"`, `data-testid="site-footer"` visible; 0 console errors.
2. **`/posts`** — blog heading "Building & Shipping with AI", featured card, tag filter chips and the post list render with the usual styled-components styling intact. Anchors: `posts-heading`, `featured-post-card`, `tag-filter-all`, and 3 × `post-list-card`; 0 console errors.
3. **`/posts/openlingo-dark-factory`** — article renders with title "How I Set Up a Dark Factory to Produce a First MVP of OpenLingo", author "Filip Van den Broeck" and the inline screenshot rendered centered inside the article (frontmatter + markdown pipeline intact). Anchors: `post-article`, `post-title`, `post-author` with exactly "Filip Van den Broeck", `post-content`; **0 console errors and no hydration mismatch**.
4. **`/skills/wiki-generator/README`** — skill doc renders with title, headings, lists, links and code blocks (react-markdown chain). Anchors: `skill-doc-article`, `skill-doc-title`, `skill-doc-content`; 0 console errors.
5. **`/how-i-work` and `/about`** — static pages render, engagement process section with numbered steps on `/how-i-work`, about header block on `/about`; anchors `engagement-process`, `about-header`; 0 console errors.
6. **Header nav sweep** — header nav links (Home, About, How I Work, Blog, Contact) route correctly; `/skills/wiki-generator` redirects to `/skills/wiki-generator/README` and lands 200.

## Fixture scenario

Not applicable — all content is in-repo (markdown files + skill docs); no fixture server is needed. The BAT pass executes steps 1–6 against the BAT deploy (DEPLOY_OK above) or a local production build (`pnpm build` + `PORT=<port> node .next/standalone/server.js` with `public/` + `.next/static` copied into the standalone dir).

## What to watch as regression risks of THIS change

- **Next.js framework patch bump 16.5.1 → 16.5.2** (the only runtime-visible change): hydration mismatches, missing/failed font or image assets on any step-1-6 page, styled-components CSS emission. If any page renders unstyled, content-less or shows hydration warnings, that is a BAT finding.
- Everything else in PR #54 is lockfile churn on already-overridden packages; `minimatch`/`cross-spawn`-style build chain packages were NOT re-resolved (kept frozen at main's resolutions) and are invisible in the browser — their proof lives in `./verify full` (typecheck + lint + production build + e2e smoke) and the recorded audit evidence.
- No app code, content, `.github/dependabot.yml`, deploy workflow, Dockerfile or frozen sensors are touched.

## BAT verdict instructions

- All 6 steps pass with 0 console errors, no hydration mismatch and styling identical to the previous BAT build → reply **`BAT OK`** on the Trello card.
- Any deviation → reply **`BAT: <findings>`** on the card; the factory loop re-opens the work in Implementation.
