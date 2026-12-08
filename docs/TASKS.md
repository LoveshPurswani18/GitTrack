# GitTrack v2 — Tasks

The MVP backlog, in build order. One task = one `feat/<branch>` off `main` = one PR
into `main` (the tasks below were built off the retired `v2` branch). Work top to
bottom; a task starts only when the ones it depends on are merged.

How to run a task (CLAUDE.md, "Workflow"): plan mode → I approve the plan →
build on fixtures → lint, test, build → Playwright check for UI → coderabbit-review
→ atomic-commit → pr-draft → merge → tick the box here.

Lines marked **(me)** need real data or my accounts. Claude Code stops and asks
me to do them.

**v3 (Phase 4 onward):** the tasks come from `docs/PLANS.md`. Once `develop` exists, a subphase
branches off `develop` and its PR goes into `develop`; a release PR goes `develop` to `main`
(CLAUDE.md, "Workflow"). Every user-visible change adds a line under `[Unreleased]` in
`docs/CHANGELOG.md`.

---

## Phase 0 — Validation spike ✅ (13 Oct)

- [x] Spike script, run against live data, 9/9 checks pass (`spike/RESULTS.md`)
- [x] PRD updated: IST day grouping, REST commits as the single source of commit counts (default branch only; extended to all branches in 1.5)
- [x] Switched package manager from npm to pnpm (PR merged into v2, 18 Oct)

## Phase 1 — Foundation and data

### 1.1 Design tokens and app shell · `feat/shell`
- [x] Tokens from DESIGN.md §3 in `globals.css` (light, dark, `data-theme` override) + `@theme inline`
- [x] Geist and Geist Mono via `next/font`; tabular numbers utility
- [x] `layout.tsx`: `AppHeader` (logo, Dashboard/Profile nav, ThemeToggle, avatar placeholder), no-flash theme script
- [x] Favicon from `public/icon.svg`; page titles
- **Done when:** empty dashboard and profile routes render the header correctly in both themes at 390 and 1280 px; lint and build pass.

### 1.2 Types, config and fixtures · `feat/fixtures`
- [x] Install and configure Vitest; add the `pnpm test` script
- [x] `src/types/activity.ts` and `profile.ts` exactly as ARCHITECTURE.md §5
- [x] `src/lib/config.ts`: reads and validates env vars; `GITHUB_DATA` defaults to `fixtures`
- [x] `fixtures/activity.json` (relative dates), `activity-empty.json`, `profile.json`, as ARCHITECTURE.md §12
- [x] `fixtures.ts` resolves relative dates; `GITHUB_FIXTURE_STATE` for empty, rate_limit and token_error
- [x] `getActivity()` and `getProfile()` in `lib/github/index.ts`, fixtures path only for now
- **Done when:** a test proves fixture dates resolve relative to `now`, and that fixtures include a 01:00 IST commit, both work repos and all three PR states.

### 1.3 Metrics library · `feat/metrics`
- [x] `days`, `filter`, `range`, `daily`, `streaks`, `summary`, `projects`, `prs`, `heatmap` (ARCHITECTURE.md §9)
- [x] Unit tests for each; the required cases: 01:00 IST commit (IST vs UTC day), empty range, streak ending yesterday, streak broken today, Monday week boundary, closed-unmerged PR, scope filter
- **Done when:** `pnpm test` passes, metrics have no imports from `lib/github` or React, and no `Date.now()` is used inside them.

### 1.4 Live GitHub data layer · `feat/github-live`
- [x] `client.ts`: auth header, GraphQL + REST helpers, `Link` pagination, up to 6 parallel requests
- [x] `live.ts`: GraphQL contributions → repos, PRs, crossCheck, restrictedCount; REST commits per repo, filtered by `author.date` (ARCHITECTURE.md §6; default branch only, replaced by the all-branch fetch in 1.5)
- [x] `normalize.ts` + tests against made-up raw responses in `fixtures/raw/`
- [x] `errors.ts`: `token`, `rate_limit`, `network` kinds, plus tests
- [x] Caching: 15 min, tag `github` (check the installed Next.js caching API in the docs)
- [x] `import "server-only"` in every file in `lib/github`
- **Done when:** tests pass on fixtures and the build passes. Claude Code never runs live mode.
- [x] **(me)** Run `GITHUB_DATA=live pnpm dev` in my own terminal, load the page, and confirm the year total is within 4% of my profile and a few IST days match. (Checked 19 Oct on a temporary `/dev/live-check` page: PR counts, commits and the cache matched; the page stays until 3.6 and returns 404 in production.)

### 1.5 All-branch commits · `feat/all-branches`
Added 19 Oct: most work lives on feature branches, so counting the default branch only
hid it (PRD amendment, CLAUDE.md hard rule). Only the data layer changes; metrics and UI
are untouched.
- [x] Docs first: CLAUDE.md hard rule, PRD (commit definition, accuracy, risks), ARCHITECTURE §2, §5, §6, §12, §13
- [x] `Commit.onDefault` and `Activity.supersededCommits`; fixtures with feature-branch commits (some today)
- [x] `normalize.ts`: branch histories, PR commits, merge and de-duplicate (squash, rebase, true merge, co-authors) with tests
- [x] `live.ts`: user id, repo discovery, batched all-branch histories, REST follow-up for busy branches, PR commits; tests with fake fetch
- [x] `/dev/live-check`: per day, all branches vs default-branch-only vs GitHub; per repo counts; PRs opened today
- **Done when:** tests pass on fixtures and the build passes. Claude Code never runs live mode.
- [x] **(me)** Live checks (19 Oct: GitTrack's all-branch count matched `git log --all` exactly, 21 for the UTC day; work counts looked right; judged good for now), in your own terminal with `GITHUB_DATA=live pnpm dev` on `/dev/live-check`: (1) the default-branch-only column equals GitHub's own count on the days shown; (2) recent `v2` and `feat/*` commits appear on their days; (3) for 2 or 3 cloned repos, `git log --all --author=<me>` per day matches the all-branch column; (4) a squash-merged PR with a deleted branch shows its original days; (5) uncached load time is acceptable

## Phase 2 — Dashboard

### 2.1 UI primitives · `feat/ui-primitives`
- [x] `components/ui`: Button, SegmentedControl, TimezoneSelect, StatCard, Heatmap, ProjectList, PRBadge, WorkTag, Banner, Skeleton, ProfileCard (DESIGN.md §6), all props-driven, no data fetching
- [x] Selected segment changes colour only; focus rings; aria labels on icon buttons
- **Done when:** a `/dev/components` page (404 in production, kept through the build as a reference) shows every primitive in both themes, and it matches the design system.

### 2.2 Dashboard with controls and stats · `feat/dashboard`
- [x] `page.tsx` → `Dashboard` client component; skeleton until mounted (tz is browser-only)
- [x] `ControlBar`: range (Today/1W/1M/6M/1Y), repos (All/Personal/Work), TimezoneSelect, Refresh placeholder (no action until 3.1)
- [x] Control state in the URL (`range`, `repos`, `tz`) via `history.replaceState`; defaults `6m`, `all`, browser tz
- [x] `StatsRow`: Commits today, This week vs last week, Current streak + longest, Total for range
- **Done when:** switching controls updates every number with no network request; screenshots match `dashboard-desktop` and `dashboard-mobile` (stats and controls) in both themes.

### 2.3 Activity heatmap · `feat/heatmap`
- [x] `ActivityCard` with `Heatmap`: weeks as columns, Monday first, 5 levels, layouts per range (DESIGN.md §6.5)
- [x] Tooltip/label per cell: "N commits on <date>"; horizontal scroll on mobile
- [x] Make the per-cell labels reachable: the 2.1 `Heatmap` wrapper has `role="img"`, which hides the cells' `aria-label`s from screen readers. Change the wrapper role (for example `grid`) and make cells focusable with arrow-key movement (DESIGN.md §10)
- **Done when:** the 1Y view matches the design PNG, and the 01:00 IST fixture commit moves between days when the tz changes.

### 2.4 Commits by project · `feat/projects`
- [x] `ProjectsCard` with `ProjectList`: every repo with commits in range, count, share bar, Work tag
- **Done when:** counts add up to the Total stat, and the Work filter shows only work repos.

### 2.5 Pull requests · `feat/pull-requests`
- [x] `PullRequestsCard`: opened / open now / merged for the range; recent PR list with title, repo, PRBadge (open, merged, closed), Work tag, link out
- **Done when:** matches the design PNG, except the PR dot colours (open is GitHub green and merged is a different purple than in the PNG, by choice; see DESIGN.md §13 "Known differences"); the closed-unmerged fixture PR shows the closed badge.

## Phase 3 — Profile, states and launch

### 3.1 Refresh and states · `feat/states`
- [x] Refresh server action (revalidate `github` tag) + `RefreshButton` with "Refreshing…" state
- [x] "Updated N min ago" from `fetchedAt`
- [x] Loading, empty-range, rate-limit (with reset time) and token-error states (DESIGN.md §8), driven by `GITHUB_FIXTURE_STATE`
- [x] `error.tsx` fallback with Try again
- **Done when:** each state matches its `state-*.png` in both themes.

### 3.2 Profile page · `feat/profile`
- [x] `/profile`: `ProfileCard` from `getProfile()` (cached like activity), hides empty fields, links to github.com
- [x] Header avatar uses the profile avatar on both pages
- **Done when:** matches `profile-desktop` in both themes and works at 390 px.
- [x] **(me)** Check the profile page once in live mode.

### 3.3 Polish and accessibility pass · `feat/polish`
- [x] Keyboard pass: tab order, focus visible, TimezoneSelect usable by keyboard
- [x] Contrast spot-check, `prefers-reduced-motion`, no layout shift on load
- [x] Lighthouse on fixtures: performance and accessibility ≥ 90
- **Done when:** the DESIGN.md §12 checklist passes on every screen.

### 3.3a Many-branch repos · `feat/github-error-logging`
Added 29 Oct: live mode failed with "Could not reach GitHub" after I was added to a repo with 1,318 branches.
- [x] `[github]` server log for every failed request and every live fetch (call, status, time, cause; repo and user names masked)
- [x] Request timeout (30 s) and one retry on resets and 502/503/504
- [x] Two-step branch scan: list branch tip dates, fetch history only for active branches; 5,000-branch list cap logged, not thrown
- [x] Tests with fake fetch (retry, timeout, masking, 14-page repo, deleted branch, cap); ARCHITECTURE §6.4 and §8 and the PRD data sources updated
- [x] **(me)** Live check: the page loads with the many-branch repo (uncached load 41.6 s)
- **Done when:** live mode loads without errors and the many-branch repo is counted on every active branch.

### 3.4 Access key gate · `feat/access-gate`
Added 29 Oct. A single-user gate so the public URL shows nothing without my key: a visible username (my GitHub username, checked against `GITHUB_USERNAME`; public, so it adds no security and is there for the UX and for Apple Passwords autofill) plus a 20+ character random access key kept in Apple Passwords. No auth library, no JWT, no database. Same behaviour in development and production; it fails closed. Design: DESIGN.md §6.12, §6.13, §7.4 and the `unlock-*` screens; mechanics: ARCHITECTURE.md "Access gate".
- [x] `src/proxy.ts` (Node runtime; the app lives under `src/`) runs on every request except `_next/static` and `_next/image`. Without a valid session, page and data reads redirect to `/unlock` and everything else (server actions, API calls) gets a bare 401 with no body; only `/unlock` and a few public files (icon, favicon, `robots.txt`, the two logos) pass. Rules live in the pure, tested `decideAccess`
- [x] Route groups so the unlock page never renders the header or the avatar (the root layout used to fetch the profile on every route): the root layout keeps html, fonts, theme script and skip link; `(app)/` holds the header, Dashboard, Profile, the error page and `dev/`; `(gate)/unlock/` is logo only
- [x] `AUTH_KEY_HASH` (SHA-256 hex of the key) and `AUTH_COOKIE_SECRET` (32+ characters), read by `src/lib/auth/gate.ts` with `GITHUB_USERNAME`. A missing or malformed value makes the gate unavailable: every route shows "GitTrack is unavailable", no variable names on the page, the real reason in the server log only, no values
- [x] Unlock server action: username (exact match with `GITHUB_USERNAME`, capitals count) and key hash compared in constant time, both always computed; a wrong login waits ~1 s and gets one generic message; success sets `gt_session` (`v1.<expiry>.<HMAC-SHA256>`, httpOnly, Secure in production, SameSite=Strict, Path=/, 30 days)
- [x] Lock button in the header (DESIGN.md §6.12): deletes the cookie, then replaces the page with `/unlock` in a full load; a restored back/forward-cache page reloads at once (`BackForwardGuard`); every gated response is `Cache-Control: no-store`
- [x] Three layers: the proxy; `requireSession()` at the top of every server action (except `lock` and `unlock`) and in `getDashboardData` and `getProfileData`, so the data layer refuses on its own even if the proxy is skipped
- [x] Refresh needs a session and has a 60 s cooldown (in memory per instance, best effort); inside it the action quietly does nothing and the data on screen stays
- [x] Tests: cookie (valid, tampered, expired, other secret, malformed), credentials (right, wrong key, wrong username, wrong case, empty, oversize), gate config, `decideAccess` (allow-list, redirect vs 401, unavailable), `requireSession`, unlock action, Refresh cooldown and Lock
- [x] Playwright on fixtures (own server on port 3100, test-only values passed inline): locked → redirect → wrong login → unlock → dashboard with Lock → Lock → Back stays on `/unlock`; unavailable screen with a variable unset; screenshots compared with the PNGs (Unlock desktop light, wrong login light, Unlock mobile dark, unavailable light, the dashboard header on desktop light and mobile dark; the other theme and width combinations are the same components in the other theme); development mode (`pnpm dev`) run on a throwaway copy of the project: cookie not Secure, Lock, no header on `/unlock`; `curl` with no cookie, forged, expired and other-secret cookies
- [x] ARCHITECTURE.md §4 env rows, §10, §11 and a new "Access gate" section with the key rotation runbook
- [x] **(me)** Add the two placeholder lines to `.env.example` (Claude cannot edit `.env*`); make a separate dev key, hash and secret for `.env.local` (`docs/temp/key-gate-guide.md`, Part B) and unlock once locally; restart a dev server that was already running when this branch arrived (its hot reload showed the old header on the unavailable screen until restarted)
- [x] **(me)** Create the real key in Apple Passwords (website = the deployed URL, username = my GitHub username), make `AUTH_KEY_HASH` and `AUTH_COOKIE_SECRET` (`docs/temp/key-gate-guide.md`, Part A), and add both in Vercel for **Production and Preview** with the Secret type (write-only after saving); `GITHUB_TOKEN` stays Production only; redeploy
- [x] **(me)** After this PR merges into `v2`, open the `v2` Preview deployment and prove the gate on a real deployment: locked redirect, unlock, Lock, wrong login
- **Done when:** with no cookie, `curl` to `/`, `/profile`, an RSC request and the Refresh action returns a redirect or 401 and no activity data; the `/unlock` HTML contains no repo names, avatar or profile data; lint, test and build pass; the gate is proved on the Preview.

### 3.5 Pre-deploy audit · `chore/audit`
Whole-app audit before `v2` goes to `main`, all on one branch. Scaled to a single-user dashboard on a public domain behind the access key gate (3.4), with a write-capable classic token and work repo names. Findings are fixed in this branch or logged in the Parking lot with a reason. Claude Code runs everything on fixtures; **(me)** lines need live data or my accounts. Results go into `docs/temp/audit/result.md` (local only, git-ignored, not committed).

Severity, for `docs/temp/audit/result.md`: **High** = the token or work data is exposed, or the numbers are wrong. **Medium** = a hardening gap. **Low** = cleanup.

**Must pass to deploy**
- [x] **Secrets and token:** no `NEXT_PUBLIC_` secret; `server-only` in every `lib/github` and `lib/auth` file; GitHub calls only from server code; the token and the `AUTH_*` values absent from the `.next/static` client bundle, the server logs and the error pages; `.env*` ignored and never in git history. **(me)** Classic token kept by decision, recorded as an accepted risk in `docs/temp/audit/result.md`, with guardrails: dedicated to GitTrack, scopes exactly `repo`, `read:org` and `read:user`, an expiry date with a rotation reminder, stored only locally and in Vercel Production marked Sensitive, revoked at once if leaked (30 Oct: the classic token is accepted for production too, by decision)
- [x] **Company boundary:** search code, fixtures, tests, docs, `spike/`, `dev-test/` screenshots and git history for real work repo names, PR titles and commit messages; **(me)** supply the search terms from a file outside the repo (skipped by decision on 30 Oct: not required before launch)
- [x] **Exposure, verifying the gate:** on a production build with no cookie, `curl` the pages, an RSC request (with the `RSC: 1` header), the Refresh action (`Next-Action` header) and `/unlock`, and confirm no data comes back (3.4 did this on fixtures; repeat on the final build). Then, for an unlocked session, trim what `DashboardView` receives to the fields the UI uses (for example drop `sha`, `crossCheck` and `supersededCommits` unless something reads them) and record what remains (repo names, PR titles and links); **(me)** decide with WhatBuilds in mind whether work repo names and PR titles may appear behind the key at all (30 Oct: work repo names and PR titles behind the key are accepted by decision)
- [x] **Public surface:** `pnpm build && pnpm start` with the `AUTH_*` values passed inline; `/dev/components` and `/dev/live-check` return 404 (or delete `live-check`, see 3.6); security headers (frame, referrer, content-type, permissions) in `next.config.ts`, which has none today; `poweredByHeader: false`; a `robots.txt` that disallows everything, alongside `noindex`; error and state pages show no stack, token or raw API text; verify the Refresh cooldown
- [x] **Deploy readiness:** env var names in ARCHITECTURE §4 match what the code reads; `GITHUB_DATA=live` set for Production only; `GITHUB_TOKEN` not set for Preview; `AUTH_KEY_HASH` and `AUTH_COOKIE_SECRET` set for Production and Preview; revisit the `vercel.json` entries (`v2: true`, `feat/*` and `chore/*` false). **(me)** The first live check runs on production behind the gate, right after the merge (3.6) (30 Oct: variables set in Vercel, first live check done on production)
- [x] **Access gate verification:** a wrong, empty, tampered and expired cookie is refused; the cookie flags are right in the browser; the failure delay is there; a production build with the variables unset shows the unavailable screen and answers 503 to non-page requests; Lock clears the cookie and Back does not show the dashboard
- [x] **Vercel logs and env:** server-side error logs never include the token or raw GitHub responses; `GITHUB_TOKEN`, `AUTH_KEY_HASH` and `AUTH_COOKIE_SECRET` are set for Production only (the two `AUTH_*` values also for Preview, see above) and use the Secret type
- [x] **(me)** Branch protection: a GitHub ruleset on `main` and `v2` that blocks force pushes and branch deletion, before the `v2` → `main` merge (ruleset `protect-main-and-v2` active on both branches, checked 30 Oct)

**Verify and log**
- [x] **Dependencies:** `pnpm audit` (prod deps must be clean; the known dev-only `braces` advisory is recorded), unused deps, lockfile consistent, `engines`/`packageManager` match Vercel
- [x] **Metrics are solid:** every definition in PRD §Metric definitions maps to a pure function and a test (active day, both streaks, this week vs last, range total, per-project share, PR opened/open/merged); add any missing case (empty range, streak ending yesterday vs broken today, Monday week boundary, 01:00 IST commit in UTC vs IST); check that stat cards, heatmap, project list and range total always agree for every range, repo scope and timezone; metrics have no `Date.now()` and no React or `lib/github` imports; **(me)** repeat the 30-random-day and streak check on the final build, in step 3.6
- [x] **Data layer:** superseded commits, feature-branch-only commits, fork and duplicate sha are tested in `lib/github/normalize`, not in metrics; the branch scan, retry, timeout and log masking added in 3.3a keep their tests
- [x] **Resilience and cost:** each fixture state (empty, `rate_limit`, `token_error`, network) renders correctly; live fetch fails loudly rather than undercounting (the one logged exception is a repo cut at 5,000 branches); uncached load time and GitHub rate-limit use measured via `/dev/live-check` **(me)** (41.6 s uncached with the many-branch repo on 29 Oct); cache is 15 min and Refresh invalidates only the `github` tag
- [x] **Code health:** `pnpm lint`, `tsc --noEmit`, `pnpm test`, `pnpm build` clean; no `console.log`, dead code or stray TODOs (the `[github]` and `[gate]` server logs are deliberate); `coderabbit-review` over the full `main...v2` diff, plus `/security-review` as a second pass (CodeRabbit ran in slices because of its 150-file limit; coverage and results in `docs/temp/audit/result.md` §5)
- [x] **Design-system conformance:** repo-wide search for raw hex, `shadow`, blur, gradients and off-scale spacing outside `tokens.css`; mono used for numbers only; quick re-check that every screen and state, including Unlock, matches its PNG in both themes at 390 and 1280 px
- [x] **Repo and docs hygiene:** README describes v2, not the old Vite app; no leftover Vite files, `package-lock.json` or temp files in the `v2` → `main` diff; PRD, ARCHITECTURE and TASKS match what was built; `.coderabbit.yaml` decision from the Parking lot; the header comment in `src/app/(app)/dev/live-check/page.tsx` points at the right task
- [x] **Access gate verdict:** confirm 3.4 closes the exposure findings, and record in `docs/temp/audit/result.md` that full authentication is needed only if the app goes multi-user or public
- [x] Write the results (what was checked, what was found, what was fixed or accepted) into `docs/temp/audit/result.md`
- **Done when:** every box above is ticked or has an accepted-risk note in `docs/temp/audit/result.md`, the access gate verdict is recorded, and nothing found is rated high.

### 3.6 Deploy · merge `v2` → `main`
- [x] **(me)** Remove or revisit the `v2` and `feat/*` entries in `vercel.json` (`git.deploymentEnabled`), which control Vercel deploys while `main` still holds the old Vite app (decided 30 Oct: leave it as it is, so `v2` previews stay on and `feat/*` and `chore/*` stay off) (retired 27 Nov: `v2` and `feat/*` removed from `vercel.json`, previews now follow Vercel's default except `chore/*`)
- [x] **(me)** Vercel env vars: `GITHUB_TOKEN` (Production only), `GITHUB_USERNAME`, `WORK_ORG`, `GITHUB_DATA=live` (Production only), `AUTH_KEY_HASH` and `AUTH_COOKIE_SECRET` (Production and Preview, type Secret); framework preset Next.js
- [x] **(me)** Merge `v2` into `main`; confirm the production deploy succeeds (PR #22, 29 Oct; the cache fix followed in PR #24, 30 Oct)
- [x] **(me)** Production build log shows pnpm install (pnpm 12.x), Install Command empty, Node 24.x (pnpm 12.14.0, Install Command empty; Node 24.x is the project setting, not printed in the log)
- [x] **(me)** Launch checklist (Rebuild Guide step 8): unlock works on production; 30 random IST days + both streaks match my profile; cached load under 2 s; mobile check on my phone — All done 30 Oct: unlock works on production, cached loads are fast, the phone check is done, and the 30 random IST days and both streaks matched.
- [x] **(me)** Cache check after the `fix/remote-cache` deploy (found on the first production day: plain `use cache` missed on every request): reload and Profile to Dashboard are fast, and Vercel Logs show about one `[github] live activity ok` line per 15 minutes, not one per request — Done 30 Oct: reloads serve cached data, and Vercel Logs show a new fetch only after 15 minutes or on Refresh.
- [x] **(me)** Share the URL only after the gate is verified (3.4, 3.5) (gate verified on production, 30 Oct)
- [x] Keep `src/app/(app)/dev/live-check` (decided 30 Oct: it returns 404 in production and stays useful for live accuracy checks such as the 30 random IST days; remove it later only if it gets in the way)

## Pre-development (v3) · `docs/v3-plan`

Done on `docs/v3-plan` and merged to `main` in one PR. Nothing in Phase 4 onward starts before it merges.

- [x] v3 proposal, decided plan (`docs/PLANS.md`), design brief, demo proposal, `CLAUDE.md` updates, changelog
- [x] **(me)** Give `docs/design/v3-design-brief.md` and the heatmap reference image to Claude Chat; the screens and notes are in `docs/design/screens/v3/` (v2 screens moved to `docs/design/screens/v2/`)
- [x] Review the designs; the owner's decisions are recorded at the end of the v3 design notes (29 Nov)
- [x] Claude Chat fixes delivered and merged into `docs/design/screens/v3/` (assembled dashboards, compact phone controls, Settings entry, badge name, icons); the update folder is removed
- [ ] **(me)** Optional: ask Claude Chat to correct the owner's sample name in the mockup PNGs (they still show the earlier misspelling; the name comes from GitHub in the app)
- [x] **(me)** Decide the demo items (`docs/proposals/demo-mode.md` section 9): approved as written, 29 Nov
- [x] **(me)** Decide the optional commit rhythm card: approved, 29 Nov (subphase 7.6)
- [x] PRD: a v3 section (goals, definitions, success criteria); ARCHITECTURE: a pointer to the plan (each subphase updates the sections it changes)
- [x] Housekeeping: docs reviewed against the decisions, references fixed, redundant files removed
- [ ] Merge the v3 design notes into `docs/DESIGN.md` as each UI subphase starts (until then `DESIGN.md` points to the notes, and the notes win)
- [x] Commit the pre-development docs in atomic commits
- [x] **(me)** Push `docs/v3-plan` (about 65 MB of screens, so the push takes a while)
- [x] **(me)** Open the pre-development PR to `main`, merge it, and confirm the production deploy is unaffected (docs only) (PR #29)
- [x] **(me)** Create `develop` from `main` and protect it with a ruleset (no force pushes, no deletion) (rulesets `protect-develop` and `protect-main`: pull request, no deletion, no force push)
- **Done when:** `develop` exists and holds the v3 docs and designs.

## How v3 pull requests are stacked (decided 30 Nov)

The rule is in `docs/PLANS.md` section 3. Phase 4, tentatively (each subphase is confirmed when its plan is approved): 4.0, 4.0b and 4.5 are small, dependent chore work, so they are **one stack of three** (4.5 moved up to follow 4.0b). 4.0 merged on 30 Nov and 4.0b on 2 Dec, both with merge commits; 4.5 is the last PR of the stack and targets `develop`. 4.1 database, 4.2 accounts and 4.4 change key are **solo** (schema and migrations, sign-in and keys, your live checks). 4.3 settings depends on 4.2, so it starts after 4.2 merges. Phases 5 to 9 are classified when they are planned; the chain 6.1, 6.2, 6.3 is solo throughout, because each needs your live refresh before the next starts.

## Phase 4 — Foundation: store, accounts, settings

### 4.0 CI and repo hygiene · `chore/ci`
- [x] Check the facts the workflow needs first: the minimum build variables, that corepack can fetch `pnpm@12.14.0` on Node 24, the current first-party action releases and their commit SHAs, and whether Dependabot security updates follow `target-branch: develop`
- [x] `package.json`: a `typecheck` script (`next typegen && tsc --noEmit`; a plain `tsc --noEmit` fails on a clean tree because Next generates the global `LayoutProps` type)
- [x] `.github/workflows/ci.yml` on every pull request, whatever its base branch (so stacked pull requests show their checks): a `checks` job with `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build` with throwaway gate values (fixture data); only GitHub's own actions, pnpm through corepack; `permissions: contents: read`; every action pinned to a full commit SHA; `persist-credentials: false`; a timeout and a concurrency group; no secrets, no GitHub token, no database URL
- [x] A separate `audit` job (`pnpm audit --prod`): on every pull request and weekly on a schedule (the weekly run starts once the workflow is on `main`, because GitHub runs scheduled workflows only from the default branch); shown on the pull request, not a required check (decided 30 Nov)
- [x] `.github/dependabot.yml`: weekly; the GitHub Actions pins only, pull requests into `develop`. No npm entry: routine npm bumps are not wanted; Dependabot security updates are on and ignore `target-branch` and the cooldown, so their pull requests target `main` (retarget to `develop`, or close and fix on `develop`); npm advisories come from Dependabot alerts and the weekly `audit` job; a comment in the file says so (decided 30 Nov)
- [x] Restore `.coderabbit.yaml` with `develop` and the feature-branch patterns (`^feat/.*`, `^fix/.*`, `^chore/.*`, `^docs/.*`, anchored because CodeRabbit matches without anchoring) as base branches, so stacked pull requests are reviewed (validated with the CodeRabbit CLI)
- [x] **(me)** After the first CI run on the pull request, make `checks` required on the `develop` ruleset, with "Require branches to be up to date before merging" turned on (a retargeted stacked pull request would otherwise keep a green result from its old base) and the check's source set to GitHub Actions (done 30 Nov)
- [ ] **(me)** After the first release (v3.0.0), make `checks` required on the `main` ruleset with the same two settings
- [x] **(me)** Proof: a throwaway branch with a failing test shows the merge blocked (you open and delete it; it is part of the done criterion below) (done 30 Nov: PR #31 showed the merge blocked and was closed unmerged)
- [x] ARCHITECTURE (testing, section 13): describe the checks and what they do not do
- **Done when:** a PR to `develop` shows the checks, and a deliberately failing test blocks the merge.

### 4.0b Supply-chain and code-security hardening · `chore/security-hardening`
- [x] `pnpm-workspace.yaml`: `minimumReleaseAge: 10080` (7 days), `trustPolicy: no-downgrade`, `blockExoticSubdeps: true`; keep `allowBuilds` to `unrs-resolver` only; add an integrity hash to `packageManager` (`corepack use pnpm@12.14.0`, redone on every pnpm upgrade); check each setting against pnpm 12.14.0 and that the lockfile still installs
- [x] `pnpm audit signatures` in the separate `signatures` job, which installs the packages (a registry timeout cannot break the required `checks`; not a required check)
- [x] A dependency review job (`actions/dependency-review-action`, pinned): on pull requests, fails on a vulnerability of moderate severity or higher added by the pull request in any scope: runtime, development or unknown (licences not checked); GitHub's dependency graph reads this lockfile (checked 30 Nov)
- [x] A zizmor job on `.github/` (the workflow files and the Dependabot config; pinned action, analysis only)
- [x] ARCHITECTURE (testing): describe the new checks; CHANGELOG line under Security if the install rules change what the owner sees (none needed: nothing the app user sees changes)
- [x] **(me)** Turn on Dependabot alerts and Dependabot security updates in the repository settings (done 30 Nov: alerts read `pnpm-lock.yaml`; alert 1, `minimatch`, appeared the same day)
- [ ] **(me)** Enable CodeQL default setup (JavaScript and TypeScript) and check that it runs on a pull request into `develop`; if it does not, add a workflow file (default setup configured 30 Nov; checked 8 Dec: its only analysis is of `main`, and PR #32 into `develop` got no CodeQL check, so `.github/workflows/codeql.yml` was added; turn default setup off in the settings, then check the run on the pull request)
- [ ] **(me)** Settings: require actions pinned to a full commit SHA and allow only GitHub-owned actions plus the zizmor action; keep approval for workflows from first-time contributors; enable secret scanning non-provider patterns (all done 30 Nov except non-provider patterns, still disabled on 8 Dec)
- [ ] **(me)** Read every change to `.github/`, `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml` and any `.npmrc` or `.pnpmfile.*` before merging (a pull request can edit the workflow and the install rules that check it); for a Dependabot bump of an action, check that the tag points to the new SHA, and for zizmor also read the upstream diff of its `action.sh`, `action.yml` and lock file; retarget any Dependabot security pull request from `main` to `develop`, or close it and fix on `develop`; optional: a `CODEOWNERS` file for those paths
- [x] **(me)** Install the Socket GitHub app on the repository (free for open source; check its terms on the install page)
- [x] **(me)** On the first pull request that changes a dependency, check that Socket reports on it: its documentation lists pnpm 5 to 11 and not pnpm 12 (docs.socket.dev, updated 20 Nov), so it may not read this lockfile; if it stays silent, do not rely on it (8 Dec: Socket reported on PR #33's dependency change, so it reads this lockfile)
- [ ] **(me)** Decide which of the new jobs become required checks
- **Done when:** the settings are on and verified, installing a dependency younger than 7 days is refused, and the pull request shows the new checks.

### 4.1 Database and migrations · `feat/database`
- [ ] **(me)** Create the Neon account and project with branches `production` (real data) and `dev` (fake data only, set as the project's default branch); put the `dev` pooled and direct connection strings in `.env.local` (Claude gives the exact steps when this subphase starts)
- [ ] **(me)** Approve the dependencies: `drizzle-orm`, `pg`, and dev `drizzle-kit`
- [ ] `src/lib/db/` (server-only): client from `DATABASE_URL` (pooled), Drizzle schema, migration script using the direct URL; tables `accounts` (username, role, key hash with salt and parameters, session version, disabled, created), `settings`, `login_attempts` (address stored as a keyed hash)
- [ ] Generated SQL migrations committed; `pnpm db:generate` and `pnpm db:migrate` scripts
- [ ] `DATABASE_URL` validated in `config.ts`; missing or malformed fails closed
- [ ] Tests against a throwaway Postgres (a CI service container), including a migration from an empty database
- [ ] ARCHITECTURE: a section for the store (tables, connections, branches); **(me)** add the new variable names to `.env.example` (Claude cannot edit `.env*`)
- [ ] **(me)** Run the migration on `dev` and check the tables in the Neon console
- **Done when:** migrations apply on `dev` and the app reads and writes a settings row there.

### 4.2 Accounts, roles and session version · `feat/accounts`
- [ ] scrypt hash and verify (Node `crypto.scrypt`, a unique salt per key, constant-time compare), with tests
- [ ] The first v3 login with the existing key creates the owner row from `AUTH_KEY_HASH` and re-hashes the key with scrypt; once an owner exists the env value is not read
- [ ] Cookie `v2.<account id>.<session version>.<expiry>.<signature>`; the proxy checks signature and expiry; `requireSession()` also reads the account (version, disabled, role) and returns the account and role; `requireOwner()`
- [ ] Attempt limits: failures stored per address (keyed hash) and account, the delay grows, never a hard lockout; an unknown username gets the same message and timing (dummy scrypt)
- [ ] Fails closed when the database is unreachable
- [ ] The unlock action reads form values with `String(formData.get(...))`, which turns a posted file into the text `[object File]` (found by a trial of `no-base-to-string`; the effect is a rejected login); handle the form values properly when the action is rewritten
- [ ] Tests: wrong key, unknown-user timing, disabled account, expired and tampered cookie, an old v1 cookie refused, a version bump rejects old cookies
- [ ] An automated gate smoke test in CI, replacing the manual checks in ARCHITECTURE section 13: build, start, then `curl` with no cookie, a forged, an expired and an other-secret cookie must get a redirect or 401 and no data
- [ ] ARCHITECTURE section 14 rewritten for the new gate; CHANGELOG line (everyone signs in once after the release)
- [ ] **(me)** Check the login on `dev` with your existing key
- **Done when:** a login with the existing key works and creates the owner row, and bumping the session version rejects old cookies.

### 4.3 Settings: work organisations · `feat/settings-orgs`
- [ ] Settings route (owner only), from the design: the main work organisation and the external work organisations (add, remove)
- [ ] Settings stored in the database, with `WORK_ORG` as the first default
- [ ] Validate GitHub organisation names (letters, digits, single hyphens, up to 39 characters; no duplicates)
- [ ] Decide the Work label when a page is built, from the repo owner and the current settings (not at fetch time): update `normalize.ts`, the view types and tests; fixtures gain a second made-up work organisation
- [ ] ARCHITECTURE (sections 5, 6, 14), CHANGELOG
- [ ] **(me)** Enter your main work org and the external client org in Settings and check the Work labels
- **Done when:** adding an external org relabels its repos as Work without a refetch.

### 4.4 Change key, logout and sessions · `feat/change-key`
- [ ] Change key: confirm the current key, generate a long random key, show it once (not cached, not logged), save the scrypt hash and bump the session version in one statement, reissue this device's cookie
- [ ] "Sign out everywhere" (bump the session version)
- [ ] Profile menu with Log out replacing the Lock button; the Settings link for the owner only
- [ ] `pnpm auth:set-owner-key`: creates or replaces the owner key; asks for the database URL with hidden input, shows the database host and asks for a yes, prints the new key once
- [ ] A short runbook for a forgotten key (in ARCHITECTURE or an operations note)
- [ ] Tests, including that the old key stops working after a change
- [ ] **(me)** After your first successful database login on the deployed site, remove `AUTH_KEY_HASH` from Vercel
- **Done when:** the old key stops working after a change and other devices are signed out.

### 4.5 Strict lint and coverage · `chore/lint-strict`
- [x] **(me)** Approve the dev dependencies: `@vitest/coverage-v8`, and `knip` if you want it (approved 30 Nov)
- [x] Type-aware ESLint rules (`no-floating-promises`, `no-misused-promises` and similar); fix what they find
- [x] A coverage report in CI, with no threshold; ARCHITECTURE (testing) updated
- [ ] Optional: `knip` for unused code and dependencies
- **Done when:** the new lint rules pass in CI and the coverage report appears on a pull request. No Prettier (decided 30 Nov).

## Phase 5 — Demo mode

### 5.1 Demo data and data path · `feat/demo-data`
- [ ] Rich made-up fixtures from `docs/proposals/demo-mode.md`: the persona, eight repos, about 360 days of activity, about 30 pull requests in mixed states, a fixture profile and README
- [ ] The data layer picks its source from the role: the demo role reads fixtures only
- [ ] Isolation test: a demo session never calls the live client, the cache, the snapshot or settings (a fake client that throws)
- **Done when:** the isolation test passes and the demo dashboard looks believable in both themes.

### 5.2 Demo account and banner · `feat/demo-account`
- [ ] `pnpm auth:set-demo-key`: creates, rotates or disables the demo account, with the same prompts and safeguards as the owner script
- [ ] `DEMO_ENABLED` kill switch and the `disabled` flag, checked on every request; 24-hour demo sessions
- [ ] Demo banner and "Sample data" caption, Refresh hidden for the demo, from the design
- [ ] Settings, Change key and Refresh refuse the demo role on the server, with tests
- [ ] Unlock-page states: too many attempts; the demo turned off looks like a wrong key
- [ ] **(me)** Add `DEMO_ENABLED` in Vercel; run `auth:set-demo-key` against production when ready
- [ ] ARCHITECTURE, CHANGELOG
- **Done when:** with `DEMO_ENABLED` off a demo login fails and an open demo session is rejected on the next request.

### 5.3 Developer badge · `feat/developer-badge`
- [ ] Badge for the demo role only, from the design: icons for GitHub (Simple Icons path, CC0), LinkedIn (Bootstrap Icons path, MIT; keep the licence notice in a comment next to the SVG; Simple Icons no longer has LinkedIn) and email (Lucide Mail) (the destinations from your local `docs/temp/owner-links.md` go into the code); opens once per browser session, Escape closes, inert when closed, reduced motion respected
- [ ] Tests for the open and close behaviour and the role check
- **Done when:** it matches the design in both themes at 390 and 1280 px and works by keyboard.

### 5.4 Demo README · `docs/demo-readme`
- [ ] README demo section with the live link and the demo login (text from `docs/proposals/demo-mode.md` section 7)
- [ ] **(me)** Approve the text and follow it once from a private window
- **Done when:** a visitor can follow the README to a working demo.

## Phase 6 — Fetch performance

### 6.1 Measure · `feat/fetch-timings`
- [ ] Per-step timing logs in the live fetch (durations and counts only; no repo or user names)
- [ ] A short measurement checklist
- [ ] **(me)** Run one live refresh and share the timing lines (staff do not run live mode)
- **Done when:** we know which steps take most of the 40 to 47 seconds.

### 6.2 Overlap and tune · `feat/fetch-parallel`
- [ ] Run the independent steps together (the activity and pull request pages with the repo discovery; the pull request commits with the branch histories)
- [ ] Tune the request concurrency with the measurements, watching for rate-limit errors
- [ ] Identical output before and after (tests on the raw fixtures)
- [ ] **(me)** Live check: the counts match and the new time
- **Done when:** the numbers are unchanged and the measured time is lower.

### 6.3 Snapshot and incremental refresh · `feat/fetch-incremental`
- [ ] Snapshot table: the owner's last result, with when it was fetched
- [ ] Keep the settled part (older commits, closed pull requests); refetch the recent part and the open pull requests; merge with de-duplication by sha
- [ ] A full refresh as a safety net (periodic, plus a manual action for the owner)
- [ ] Serve the snapshot while a refresh runs, so the first load after a deploy is not slow
- [ ] Retention: one snapshot per owner; prune old login attempts
- [ ] Tests: rewritten history, deleted branches, squash and rebase merges across the boundary
- [ ] ARCHITECTURE sections 6 and 7, CHANGELOG
- [ ] **(me)** Live verification against the profile counts
- **Done when:** a refresh costs time in proportion to recent activity, and the first load after a deploy is fast.

### 6.4 Warm-up job (only if still needed) · `feat/fetch-warmup`
- [ ] Decide after 6.3 from the new timings; if needed, a secret-protected route called by a scheduled job

## Phase 7 — Dashboard

### 7.1 Hourly counts, daily pull request stats and date model · `feat/date-model`
- [ ] Per-hour commit counts in the selected timezone (pure, tested, including a late-night IST commit)
- [ ] Per-day pull request stats from the existing timestamps: opened, merged, closed without merging, open at the end of the day; the Repos filter applies; tests
- [ ] The `date` control in the URL and the window bounds (364 days; no future dates)
- [ ] The streak as of a given day, and per-day commit counts for the date picker's dots (pure, tested)
- **Done when:** the metrics are tested and nothing in the UI changes yet.

### 7.2 Date picker · `feat/date-picker`
- [ ] Our own picker from the design: a single date, a calendar popover (sheet on phones), unavailable dates disabled, keyboard and screen reader support
- [ ] A chosen date drives the stat cards, the heatmap, the chart, commits by project and pull requests
- **Done when:** it matches the design in both themes at both widths and works by keyboard.

### 7.3 Heatmap layouts and day card · `feat/heatmap-layouts`
- [ ] Responsive larger blocks; layouts for Today or a picked date (hourly), 1W, 1M (calendar) and 6M and 1Y
- [ ] The day card: preview on hover or focus (desktop), pinned on click or tap with a close control, content from 7.1
- [ ] Empty and loading states per layout; accessible names; DESIGN.md and ARCHITECTURE updated
- **Done when:** it matches the designs in both themes at 1280 px.

### 7.4 Heatmap on phones · `feat/heatmap-mobile`
- [ ] The phone approach from the design for 6M and 1Y (month-paged or scrolling), tappable blocks, the day card as a card or sheet
- [ ] **(me)** Check on your phone
- **Done when:** every day can be opened by touch at 390 px.

### 7.5 Commit trend chart · `feat/trend-chart`
- [ ] **(me)** Approve Recharts; confirm it works with React 19.3 before installing
- [ ] The chart card from the design: per hour, day or week by range; Personal and Work series; tooltip; a text alternative
- [ ] Loading, empty and one-point states
- **Done when:** it matches the design in both themes at both widths.

### 7.6 Commit rhythm card (optional, last in the phase) · `feat/commit-rhythm`
- [ ] Pure, tested metric: commits by weekday and 4-hour slot in the selected timezone and range (including a late-night IST case)
- [ ] The card from the design with the large blocks and the day card from 7.3; loading and empty states
- **Done when:** it matches the design in both themes at both widths. Moves to the backlog if it slips.

## Phase 8 — PWA

### 8.1 Installable · `feat/pwa-install`
- [ ] Web app manifest, icons (192, 512, maskable, Apple touch), theme and background colours, standalone display
- [ ] Responsive polish across the app
- [ ] The offline screen and the offline badge (site and app); the badge also reacts to failed loads
- [ ] **(me)** Install on your phone and check
- **Done when:** the app installs on iOS and the badge shows when the connection is lost.

### 8.2 Offline last-data · `feat/pwa-offline`
- [ ] **(me)** Approve the service worker approach
- [ ] Service worker and device storage of the last shown data, per account; cleared on logout; "Offline, last updated" state
- **Done when:** with no connection the app shows the last data with the badge, and logout removes it.

### 8.3 Native feel · `feat/pwa-nav`
- [ ] Bottom nav bar on phones (Dashboard, Today, Pull requests, Profile; Today and Pull requests appear once 9.1 and 9.2 exist), the same four links in the desktop header, and a back button, with safe areas
- **Done when:** it matches the design on a phone in the installed app.

### 8.4 Install guide (optional, last in the phase) · `feat/pwa-install-guide`
- [ ] Check the current install steps for iOS Safari and Android Chrome in Apple's and Google's documentation (the steps vary by version)
- [ ] "Install as app" entry in Settings and the guide page from the design: the device detected on the page, a visible switch between iPhone and iPad and Android, a direct install button where the browser offers one, an "already installed" state, a message for browsers that cannot install, the same entry in the account menu (for every account) and a Copy page link action
- [ ] Tests for the device detection and the standalone check
- [ ] **(me)** Try the guide on your iPhone and an Android device
- **Done when:** each guide matches the design and an installed app shows "Already installed". Moves to the backlog if it slips.

## Phase 9 — Companion

### 9.1 Today view · `feat/today`
- [ ] A Today screen: commits so far, projects, pull requests opened and merged, an hourly strip
- **Done when:** it matches the design and the empty state reads factually.

### 9.2 Open pull requests · `feat/open-prs`
- [ ] Review-request and review-state queries (adds fetch time, so after Phase 6); open pull requests with their state (draft, review requested, changes requested, approved) and the ones waiting on you (the review-requested search)
- [ ] **(me)** Live check
- **Done when:** both lists match GitHub.

### 9.3 Summary text · `feat/summary`
- [ ] Template-based summary for today or this week, with a copy button (no LLM)
- **Done when:** the copied text reads correctly for an active and an empty day.

## Release checklists (v3)

For each of `v3.0.0` (phases 4 to 7), `v3.1.0` (phase 8), `v3.2.0` (phase 9):
- [ ] The release PR `develop` to `main`, titled "FEAT: release GitTrack vX.Y.Z", carries the version bump and the changelog rename
- [ ] **(me)** Migrations applied on the production database before the release PR merges; `DATABASE_URL` set in Vercel Production (first release only); `DEMO_ENABLED` set
- [ ] **(me)** Merge, confirm the production deploy, tag and create the GitHub release, check the live site
- [ ] **(me)** After v3.0.0 is stable: the product video with Remotion (own repository, fixture data only)

## After the MVP

Not broken into tasks yet; see the PRD roadmap. The database and the owner and demo accounts are now
Phase 4 and 5. Still later, in order: MCP read tools → `/git-track` session logging → branch
tracking and goals → sign in with GitHub (only if the app goes public) → the profile README in the
app → notifications (no practical use yet).

## Parking lot

Ideas that come up during the build go here instead of into the current task.

- [x] Review `v2` PRs automatically: add a `.coderabbit.yaml` setting that includes `v2` as a base branch (CodeRabbit skips PRs that don't target `main` by default) (done in 3.5: `.coderabbit.yaml`) (retired 27 Nov: the file is deleted; PRs target `main`)
- [ ] Replace vite-tsconfig-paths with resolve.tsconfigPaths: true in vitest.config.mts (removes the plugin and the deprecated tsconfck warning)
- [ ] Upgrade ESLint 9 → 10 once eslint-config-next supports it
- [ ] repo-watch alerts for GitTrack: decision pending (see MacBook checklist)
- [ ] Product video with Remotion: after deploy, separate repo gittrack-video, fixture data only
- [ ] Warm the cache so no visit waits for the live fetch (about 27 s): the first load after each deploy, and after a full day with no visits, still pays it. Needs a protected endpoint a scheduled job can call, so only worth it if that first load becomes annoying
- [ ] Change the access key from the site itself (after the MVP is deployed): a signed-in "Change key" screen that asks for the current key, takes a new one and applies it, replacing the manual steps of making a hash, editing `AUTH_KEY_HASH` in Vercel and redeploying; optionally also rotate the cookie secret to sign every device out. The current design is env-only and has no write path, so this needs one of: a small store for the hash and a session version (for example Vercel Edge Config or KV, which departs from "no database"), or the Vercel REST API with a token to update the variables and trigger a redeploy (a new high-value secret). Decide that first; keep the env values as the fallback so the gate still fails closed
- [ ] 1Y range versus the live data window (found in the 3.5 CodeRabbit pass): live data covers 364 days but `rangeBounds("1y")` is 365 local days, so the oldest day of a 1Y view can undercount in live mode. Clip the 1Y bounds to `windowStart`, or test whether GitHub accepts a 365-day `contributionsCollection` (live run, mine) and widen `WINDOW_DAYS`
- [ ] Empty heatmap hint always reads "Try a longer range, like 6 months" (odd at 6M and 1Y); show it only for Today, 1W and 1M after checking DESIGN.md §8
- [ ] `src/proxy.ts` (the gate's first layer), the pages and layouts, and the UI components have no unit tests (about 45 files at 0% coverage; `src/lib` is about 92%)
- [ ] `minimatch` denial-of-service advisory (GHSA-g3hv-75wg-m249, Dependabot alert 1): dev tooling only, through `eslint-config-next`; the `audit` job checks production dependencies only and stays green. Update `eslint-config-next` once it ships a fix, then dismiss or confirm the alert
- [x] braces advisory GHSA-vfj7-8cjw-p6xm (dev-only, via eslint-config-next): run pnpm audit --fix once a patched version ships (29 Oct: `pnpm audit` no longer reports it)
- [x] Upgrade Next.js from 16.4.1 to 16.4.6: seven moderate advisories, and the build had stopped on Next's security check (PR #27, released as 2.0.1, 27 Nov)
- [x] Retire the `v2` branch config: `v2` and `feat/*` removed from `vercel.json`, `.coderabbit.yaml` deleted, stale lines in the docs updated (27 Nov)
