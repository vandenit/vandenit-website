# BAT Test Guide — VANDENIT-HERMES-PODCAST-BLOG (rework: removal)

- **Trello card:** https://trello.com/c/i0Zpdi2B/177-vandenit-land-the-hermes-open-notebook-podcast-blog-post-from-stale-pr-29-card-driven-on-main
- **PR:** PR follows (the worker PR on vandenit/vandenit-website; the link rides on the card once opened)
- **Change class:** content (BAT-kickback rework)
- **What this delivers:** the REMOVAL of the fourth blog post, `content/posts/hermes-open-notebook-podcast-voice-cloning.mdx`, per Filip's BAT verdict of 2026-12-09: "not ok: the blog item can be removed and this task can be closed". After this change the blog is back to the three pre-landing posts (openlingo-dark-factory, blind-coder-sighted-reviewer, automated-wiki-generation-hermes-chatgpt), the e2e smoke test is reverted to `toHaveCount(3)` with the 3 remaining slugs in `BLOG_SLUGS`, and the removed post's URL no longer resolves. No app code, dependency, Dockerfile or CI changes; the only frozen-file change is the e2e ground-truth update in `tests/e2e/smoke.spec.ts` (4 → 3 posts + slug dropped from `BLOG_SLUGS`).

## Live test steps (BAT deployment, after merge)

Run these against the deployed production build at the URL from the [ACTIE - BAT] mail.

1. **Open `/posts`.**
   - Expect: `posts-heading`, `featured-post-card`, `tag-filter-panel` and `tag-filter-all` visible.
   - Expect: **three** `post-list-card` tiles — openlingo-dark-factory (2026-11-02, the featured `posts[0]`), automated-wiki-generation (2026-09-08) and blind-coder (2026-07-21). The card titled "How to Let Hermes Generate Podcasts with Your Own Chosen Voices Using Open Notebook" must NOT appear.
2. **Open the removed post's URL directly.**
   - Navigate to `/posts/hermes-open-notebook-podcast-voice-cloning`.
   - Expect: the page no longer resolves to the article (404 / the site's not-found page), NOT the old post content.
3. **Filter probe.**
   - Click the `ai` chip in `tag-filter-panel` (`tag-filter-ai`): all three remaining posts are tagged `ai`, so expect the three cards with `featured-post-card` still visible.
   - Note: the removed post was the only post tagged `self-hosting`, so `tag=self-hosting` no longer matches any post; the page must show its normal no-match/empty state with zero console errors — report what you see.
4. **Sanity of related surfaces.**
   - Open `/` and one remaining post (e.g. `/posts/openlingo-dark-factory`): everything still renders.
   - Expect: zero console errors and zero page errors on every visited page.

## Pre-merge preview fallback (per-merge reality; used by the L3-M pass)

When there is no BAT deployment yet (this guide runs pre-merge through the local production build):

- `corepack pnpm install --frozen-lockfile`, then `corepack pnpm run build` in the repo root of the PR worktree.
- Serve it: `npx next start -p <free port>` and health-check `/`.
- Then run the same numbered steps above against `http://127.0.0.1:<free port>` instead of the deployed URL.

## BAT verdict instructions

- If every numbered step matches its expectation, reply to the [ACTIE - BAT] mail thread (or comment on the card) with exactly: **BAT OK**.
- If anything mismatches, reply with: **BAT: <findings>** — describe screen, expectation, observed behavior, for every mismatch (e.g. "BAT: /posts shows 4 cards; the removed post still renders").
