# BAT Test Guide — VANDENIT-HERMES-PODCAST-BLOG

- **Trello card:** https://trello.com/c/i0Zpdi2B/177-vandenit-land-the-hermes-open-notebook-podcast-blog-post-from-stale-pr-29-card-driven-on-main
- **PR:** PR follows (the worker PR on vandenit/vandenit-website; link rides on the card once opened)
- **Change class:** content
- **What this delivers:** a fourth blog post, `content/posts/hermes-open-notebook-podcast-voice-cloning.mdx` ("How to Let Hermes Generate Podcasts with Your Own Chosen Voices Using Open Notebook", dated 2026-06-25, author Filip Van den Broeck), ported from PR #29 head and corrected against origin/main ground truth (author, date, tag `self-hosting`, no duplicate body H1, dead placeholder links removed). No app code, dependencies, Dockerfile or CI changes; the only frozen-file change is the e2e ground-truth count update in `tests/e2e/smoke.spec.ts` (3 → 4 posts + slug appended to `BLOG_SLUGS`).

## Live test steps (BAT deployment, after merge)

Run these against the deployed production build at the URL from the [ACTIE - BAT] mail.

1. **Open `/posts`.**
   - Expect: `posts-heading`, `featured-post-card`, `tag-filter-panel` and `tag-filter-all` visible.
   - Expect: **four** `post-list-card` tiles (previously three). The list renders newest-first, so with the new post's 2026-06-25 date it appears as the **last (bottom) card**, after openlingo-dark-factory (2026-11-02, the featured `posts[0]`), automated-wiki-generation (2026-09-08) and blind-coder (2026-07-21). Orientation rule: the card titled "How to Let Hermes Generate Podcasts with Your Own Chosen Voices Using Open Notebook" is visible in the list.
2. **Filter by the new tag.**
   - Click the `self-hosting` tag chip in `tag-filter-panel`.
   - Expect: a filtered view that keeps `featured-post-card` visible and lists only posts tagged `self-hosting` (the new post among them).
3. **Open the new post directly.**
   - Navigate to `/posts/hermes-open-notebook-podcast-voice-cloning`.
   - Expect: `post-article` visible; `post-title` shows "How to Let Hermes Generate Podcasts with Your Own Chosen Voices Using Open Notebook" exactly once (no duplicated title heading below it); `post-author` shows **Filip Van den Broeck**; `post-content` renders the full article (intro, stack table, Step 1–7 sections, Lessons Learned, Wrapping Up).
   - Expect: `site-header` and `site-footer` visible.
   - Expect: no dead links — the Note blockquote under "The Real Story" mentions *Hermes Web UI setup* and *Google Workspace integration* as **plain text**, not links.
4. **Sanity of related surfaces.**
   - Open `/` and the previously existing posts (e.g. `/posts/openlingo-dark-factory`): everything still renders, zero console errors in the browser console on each visited page.

## Pre-merge preview fallback (per-merge reality; used by the L3-M pass)

When there is no BAT deployment yet (this guide runs pre-merge through the local production build):

- `corepack pnpm install`, then `corepack pnpm run build` in the repo root of the PR worktree.
- Serve it: `npx next start -p <free port>` and health-check `/`.
- Then run the same numbered steps above against `http://127.0.0.1:<free port>` instead of the deployed URL.

## BAT verdict instructions

- If every numbered step matches its expectation, reply to the [ACTIE - BAT] mail thread (or comment on the card) with exactly: **BAT OK**.
- If anything mismatches, reply with: **BAT: <findings>** — describe screen, expectation, observed behavior, for every mismatch (e.g. "BAT: /posts shows 3 cards not 4; new post 404s").
