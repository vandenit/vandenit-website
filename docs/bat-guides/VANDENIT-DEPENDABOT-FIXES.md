# BAT test guide — VANDENIT-DEPENDABOT-FIXES

- **Card:** https://trello.com/c/GR11T0lQ/165-vandenit-fix-dependabot-issues
- **PR:** follows
- **Change class:** deps (consolidating dependency/security PR: `next` + `eslint-config-next` ^16.4.4 → ^16.4.6, `pnpm.overrides` minimatch@10 ^11.0.1 → ^11.0.8, cross-spawn override ^7.1.0 added; zero UI/content code changes)
- **What this change delivers:** the Dependabot backlog accumulated since PR #41 (VANDENIT-DEPENDABOT-CLEANUP, commit 3cd7baa) resolved in ONE PR. At pickup: 1 open Dependabot PR (#45: next 16.4.5 → 16.4.6, incorporated here), 1 open high GitHub alert (#433: minimatch GHSA-cf2h-pxjq-68xw — minimatch 11.0.4 resolves to 11.0.10 here) plus 2 moderate minimatch advisories (GHSA-c859-jr93-m5j4, GHSA-hqmv-qgp3-jx75) and 1 critical cross-spawn advisory (GHSA-ghv9-86vm-4v8m — cross-spawn 7.0.6 resolves to 7.1.2). Live `pnpm audit` goes from 2 moderate / 1 high / 1 critical fixable to 0 fixable. All 30 PR #41 override entries are preserved (0 removed, 0 downgraded); only minimatch@10 is raised and cross-spawn is added. No visible UI change is expected — the browser-visible risk is the Next.js framework patch bump; everything else is build/dev-time only, proven by the frozen `./verify` sensor and the manual browser pass below.

## Live test steps (BAT deploy)

The site should behave exactly as the current main. Walk the core pages and watch for **0 console errors** on every page. The browser-visible consumer touched by this change is the Next.js framework itself (patch bump 16.4.5 → 16.4.6: rendering, hydration, image/font asset handling); `minimatch` and `cross-spawn` are build/dev-time only (eslint chain):

1. **Homepage `/`** — hero, header nav and footer render with correct styling (colors, spacing, fonts). Anchors: `data-testid="site-header"`, `data-testid="site-footer"` visible; 0 console errors.
2. **`/posts`** — blog heading "Building & Shipping with AI", featured card, tag filter chips and the post list render with the usual styled-components styling intact. Anchors: `posts-heading`, `featured-post-card`, `tag-filter-all`, and 3 × `post-list-card`; 0 console errors.
3. **`/posts/openlingo-dark-factory`** — article renders with title "How I Set Up a Dark Factory to Produce a First MVP of OpenLingo", author "Filip Van den Broeck" and the inline screenshot rendered centered inside the article (frontmatter + markdown pipeline intact). Anchors: `post-article`, `post-title`, `post-author` with exactly "Filip Van den Broeck", `post-content`; **0 console errors and no hydration mismatch**.
4. **`/skills/wiki-generator/README`** — skill doc renders with title, headings, lists, links and code blocks (react-markdown chain). Anchors: `skill-doc-article`, `skill-doc-title`, `skill-doc-content`; 0 console errors.
5. **`/how-i-work` and `/about`** — static pages render, engagement process section with numbered steps on `/how-i-work`, about header block on `/about`; anchors `engagement-process`, `about-header`; 0 console errors.
6. **Header nav sweep** — header nav links (Home, About, How I Work, Blog, Contact) route correctly; `/skills/wiki-generator` redirects to `/skills/wiki-generator/README` and lands 200.

## Fixture scenario

Not applicable — all content is in-repo (markdown files + skill docs); no fixture server is needed. The L3-M run executes steps 1–6 against a local production build (`next build` + `PORT=<port> node .next/standalone/server.js` with `public/` + `.next/static` copied into the standalone dir).

## What to watch as regression risks of THIS change

- **Next.js framework patch bump 16.4.5 → 16.4.6** (the only runtime-visible change): hydration mismatches, missing/failed font or image assets on any step-1-6 page, styled-components CSS emission. If any page renders unstyled, content-less or shows hydration warnings, that is a BAT finding.
- **Markdown rendering** (react-markdown chain unchanged this PR, but re-verified on the new Next build): step 3 and 4.
- **minimatch 11.0.4 → 11.0.10 and cross-spawn 7.0.6 → 7.1.2**: build/dev-time only (eslint/typecheck chain) — invisible in the browser; their proof lives in `./verify full` (typecheck + lint + production build + e2e smoke) and the recorded `pnpm audit` evidence.
- Everything else in this PR is lockfile churn on already-overridden packages; no app code, content, `.github/dependabot.yml`, deploy workflow, Dockerfile or frozen sensors are touched.

## BAT verdict instructions

- All 6 steps pass with 0 console errors, no hydration mismatch and styling identical to the previous BAT build → reply **`BAT OK`** on the Trello card.
- Any deviation → reply **`BAT: <findings>`** on the card; the factory loop re-opens the work in Implementation.
