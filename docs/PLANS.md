# GitTrack v3: plan

The decided plan for v3. `docs/TASKS.md` gets its v3 tasks from this file, phase by phase and subphase by subphase. `docs/PRD.md` says what and why; `docs/proposals/V3-proposal-plan.md` is the record of how this was decided; `docs/design/v3-design-brief.md` lists the designs needed; `docs/proposals/demo-mode.md` details the demo.

- **Status:** approved on 29 Nov 2026. Scope is locked; the commit rhythm card is the one open candidate.
- **Versioning:** v3 ships as `v3.0.0` (phases 4 to 7), `v3.1.0` (phase 8) and `v3.2.0` (phase 9). Releases and the changelog follow `CLAUDE.md`.
- **Numbering:** v2 used phases 0 to 3. v3 continues at phase 4. A phase is a feature set; a subphase is one area inside it and gets one branch and one PR.

## 1. What v3 is for

1. Make GitTrack a daily companion on the phone: installable, useful offline, with a Today view and open pull requests.
2. Make it safe and easy to show to someone else: a demo account with believable sample data and no real data.
3. Fix the v2 gaps found in daily use: work from client organisations counted as personal, a heatmap that wastes space and cannot be used on a phone, a manual key change, and a 40 to 47 second refresh.

## 2. Scope

**In v3:** a database and an account system (owner and demo); settings for work organisations; change key and logout in the app; demo mode; faster data fetching with a stored snapshot; a date picker; a heatmap with a layout per range and phone usability; a commit trend chart; a commit rhythm card (optional, last in Phase 7); an installable app with an offline badge, offline last-data and a native-feel bottom nav; a Today view, open pull requests and a template-based summary; CI.

**Parked or backlog:** push notifications (no practical use yet); sign in with GitHub (only if the app goes public); the profile README in the app (last, optional); a native liquid-glass look; an LLM-written summary (it would send work activity to an outside service); goals (commits per week, streak target); a warm-up job (only if still needed after the snapshot).

**After v3 ships:** the product video with Remotion, in its own repository, using fixture data only.

**Not in v3:** other users, accounts for anyone but the owner and the demo, a contact form, email or password-reset flows.

## 3. How we work in v3

**Pre-development (now).** Designs, docs and this plan are prepared on `docs/v3-plan`. When they are ready, that branch goes to `main` in one PR. After it merges, `develop` is created from `main`. Nothing is built before that.

**Development flow from then on.**
- Subphase branches come off `develop`: `feat/<name>`, `fix/<name>`, `chore/<name>`, `docs/<name>`. One subphase, one branch, one PR into `develop`.
- A release PR goes `develop` to `main` (title style `FEAT: release GitTrack v3.0.0`), and `main` deploys to production. Tags and GitHub releases are made on `main` after that deploy is confirmed, by you.
- An urgent fix to production branches off `main`, merges to `main` and is tagged, then `main` is merged back into `develop`.
- `develop` always builds and passes its tests. A merge to `develop` does not deploy to production; Vercel builds a preview of it.
- Before a release PR merges, database migrations are applied to the production database (a release-checklist item).
- Every subphase starts in plan mode, and its plan is approved before any code is written; commits and PRs follow the rules in `CLAUDE.md`, and a CodeRabbit review runs before a PR is opened.
- CodeRabbit's GitHub reviews: restore `.coderabbit.yaml` with `develop` and the feature-branch patterns as base branches (subphase 4.0).
- Every user-visible change adds a line under `[Unreleased]` in `docs/CHANGELOG.md`.

**Stacked PRs (decided 30 Nov).** Every subphase is classified when its plan is approved: *stack* (small, not critical, and dependent on the previous subphase) or *solo* (any of: critical, meaning sign-in, keys, sessions, roles, demo-data isolation, or database schema and migrations; needs the owner's live check that the next subphase would build on; huge, roughly 600 or more hand-written changed lines, not counting images, the lockfile or generated files). A stack subphase may be built as a stack: it keeps its own branch and PR, its branch is created off the previous subphase's branch, and its PR targets that branch. A stack is at most 4 PRs deep. A solo subphase is a barrier: it gets its own thorough review and is merged into `develop` before the next subphase starts, and the next one starts from the updated `develop`. Independent subphases still branch off `develop` in parallel. Each PR keeps its own plan approval, local checks, CodeRabbit review and CI run, and carries a short stack map (order, base, what to review first). A stack is reviewed in one session and merged bottom to top into `develop` with merge commits (no squash), retargeting each next PR to `develop` after the one below it merges, and updating its branch from `develop` first if `develop` moved, so CI runs on the real combination. Never force-push to update a stack: a change to a lower branch is merged forward into the branches above it. When a subphase is planned, staff say whether it can stack.

**Staff never run live mode.** Anything that needs real GitHub data is a "(me)" task: a script or checklist that you run.

## 4. Decisions

| Area | Decision |
|---|---|
| Store | Postgres on Neon, free plan to start. The Neon account and project are created directly at Neon and managed there. The project has two branches: `production` (real data) and `dev` (fake data only), and **`dev` is the project's default branch**. The Neon-managed Vercel integration (link an existing Neon account) is connected later, when `develop` is first deployed, with `production` as its production branch. That integration always creates a preview branch for each preview deployment from the project's default branch, so previews copy `dev`, never real data (to verify at setup). Until then the connection strings live only in `.env.local` (the `dev` branch); nothing is added to Vercel before the first deploy of `develop`, and production gets its variable at the release. |
| ORM and migrations | Drizzle ORM with `drizzle-kit` migrations (SQL files committed), over the standard `pg` driver. The app uses Neon's pooled connection string; migrations use the direct one. The same driver runs against Neon, a local Postgres and CI. Neon has no ORM of its own; Prisma is not used. The dependencies (`drizzle-orm`, `pg`, dev: `drizzle-kit`) are approved when 4.1 starts. |
| Data placement | The database holds accounts, settings, login attempts and (from subphase 6.3) one activity snapshot for the owner. Demo sample data stays in code (`src/lib/github/fixtures/`), never in the database. |
| Work label | Decided when a page is built, from the repo owner and the current settings, so a settings change applies at once. (v2 decides it at fetch time and stores it.) |
| Accounts and roles | Two accounts: owner and demo. The role is read from the database row on every request, not stored in the cookie. |
| Keys | Random, generated by the app or a script, shown once. Stored as a salted scrypt hash (Node's async scrypt). The owner's first v3 login creates the owner account from the existing key and `AUTH_KEY_HASH`; after that the env value is not read. |
| Cookie and sessions | `v2.<account id>.<session version>.<expiry>.<signature>`, signed with `AUTH_COOKIE_SECRET` (stays in env). Layers stay: proxy (signature and expiry), server actions and data layer (`requireSession()`, which also checks the version in the database). Changing the key or "sign out everywhere" adds 1 to the version. Existing v2.0.x cookies stop working at the v3 release, so every device signs in once. |
| Guessing protection | Failed logins slow down per address and account and are stored in the database (address stored as a keyed hash). Never a hard lockout. |
| Account creation and recovery | No account-creation route and no email reset. The owner is created at the first login. Two scripts, run by you: `auth:set-owner-key` (create or replace the owner key) and `auth:set-demo-key` (create, rotate or disable the demo account). Both ask for the database URL with hidden input, show the database host and ask for a yes before writing, and print a new key once. |
| Demo | The demo role reads fixtures only and can never reach the live client, cache, snapshot, settings or Refresh (tested). Login is switched off with `DEMO_ENABLED` or the account's `disabled` flag. |
| Failure | If the database is unreachable, nobody signs in until it is back (fails closed). |
| Offline | The offline badge is on the site and the installed app. Last-data offline uses device storage (per account, cleared on logout) and a service worker. |
| Chart | Recharts (confirm compatibility with React 19.3 before installing). |
| Heatmap and dates | Layout per range with responsive, larger blocks; a day card on hover (desktop) and on tap or click (all devices) with a close control, showing commits, projects, and pull requests opened, merged, closed and open at the end of the day (all computed from data the app already has); a single date only; our own date picker. Dates outside the 364-day data window are not selectable. |
| Elevation | Cards carry a very light shadow in the light theme (`shadow-raised`) and floating layers carry `shadow-popover`; nothing else casts a shadow. Still no blur, gradients or glass. Decided 29 Nov (design notes section 0). |
| Pull request statuses | Draft (hollow dot), review requested, changes requested, approved, and closed (a muted filled dot, no red); the word always shows. |
| Trend chart | Per hour for Today or a date, per day for 1W and 1M, per week for 6M and 1Y. |
| Brand icons | Inline SVG, no dependency (the installed Lucide has none). GitHub: the Simple Icons path (CC0, checked against v16.39.0). LinkedIn: Simple Icons no longer includes it, so the Bootstrap Icons 1.13.2 mark (MIT, viewBox 0 0 16 16) with its licence notice kept in a code comment. |
| Contact on the badge | Three icon buttons: GitHub, LinkedIn, email. The link name shows as a label in the same row on hover or focus (no tooltip). No contact form. |
| Naming | Settings fields are "Main work organisation" and "External work organisations". |
| CI and supply-chain checks | Decided 30 Nov. CI uses GitHub's own actions plus corepack and, for the workflow linter, the zizmor action; the audit job is visible but not required and also runs weekly; Dependabot version updates cover only the Actions pins, into `develop` (no npm entry); Dependabot security updates are on and can open pull requests for npm and Actions into `main`, to be retargeted to `develop`; npm advisories come from Dependabot alerts and the weekly audit. Hardening (4.0b): a 7-day delay before new package versions are installed, `trustPolicy: no-downgrade`, no git or tarball sub-dependencies, registry signature checks, a dependency review job, zizmor, Socket and CodeQL. Later: type-aware lint and a coverage report without a threshold (4.5), an automated gate smoke test (4.2). No Prettier, for now. |
| Releases | `v3.0.0`: phases 4 to 7. `v3.1.0`: phase 8. `v3.2.0`: phase 9. |
| Summary text | Built from a template (no LLM). |

## 5. Phases and subphases

Each subphase lists its branch, what it delivers, what it depends on, when it is done, and what it needs from you ("Needs you"). The checkable tasks, including your steps, are in `docs/TASKS.md`.

### Phase 4: Foundation (store, accounts, settings)

**4.0 CI and repo hygiene** · `chore/ci`
- GitHub Actions workflow on every pull request, whatever its base branch (so stacked pull requests show their checks). A `checks` job: install with the frozen lockfile, lint, type check (`pnpm typecheck`), test, build with throwaway values (fixture data). A separate `audit` job: `pnpm audit --prod`, run on every pull request and once a week on a schedule so a failure notifies you (GitHub runs scheduled workflows only from the default branch, so the weekly run starts once the workflow is on `main`); it is shown on the pull request but is not a required check. Only GitHub's own actions, with pnpm enabled through corepack from `packageManager`. Minimal permissions, actions pinned to a commit SHA, no secrets, no GitHub token, no database URL in CI.
- `.github/dependabot.yml`: weekly pull requests into `develop` for the GitHub Actions version pins only. There is no npm entry: routine npm version bumps are not wanted, and Dependabot security updates (a repository setting, on since 30 Nov) can still open pull requests for npm and Actions; they do not follow `target-branch` or the cooldown, so they target `main`: retarget such a pull request to `develop`, or close it and fix on `develop`. npm advisories come from Dependabot alerts (GitHub's dependency graph reads `pnpm-lock.yaml`; checked 30 Nov) and the `audit` job.
- Restore `.coderabbit.yaml` naming `develop` and the feature-branch patterns (`^feat/.*`, `^fix/.*`, `^chore/.*`, `^docs/.*`, anchored because CodeRabbit matches without anchoring) as base branches, so stacked pull requests are reviewed too.
- Needs you: after the first CI run on the pull request, make the `checks` check required on the `develop` and `main` rulesets (both exist already), with "Require branches to be up to date before merging" turned on (a stacked pull request retargeted to `develop` would otherwise keep a green result from a run against its old base) and the check's source set to GitHub Actions. (`develop` done 30 Nov; `main` follows after the first release.)
- Done when: a PR to `develop` shows the checks, and a deliberately failing test blocks it.

**4.0b Supply-chain and code-security hardening** · `chore/security-hardening`
- `pnpm-workspace.yaml`: `minimumReleaseAge` set explicitly to 10080 (7 days; `minimumReleaseAgeExclude` is the escape hatch for an urgent patch), `trustPolicy: no-downgrade` (an install fails if a package lost provenance compared with its earlier releases), `blockExoticSubdeps: true`. The build-script allowlist stays minimal (only `unrs-resolver`). `packageManager` in `package.json` gets an integrity hash (`corepack use pnpm@12.14.0` writes `pnpm@12.14.0+sha512...`; redone on every pnpm upgrade). Each setting is checked against pnpm 12.14.0 before it is committed.
- `pnpm audit signatures` (registry signatures of the installed packages) runs in its own `signatures` job, which installs the packages (decided in 4.0b: a registry timeout then cannot break the required `checks`; the `audit` job installs nothing).
- A dependency review job (GitHub's own action, pinned by SHA): on pull requests, fails a pull request that adds a dependency with a known vulnerability of moderate severity or higher; not a required check; every dependency scope is checked (runtime, development and unknown; the action checks only runtime by default) and licences are not. GitHub's dependency graph reads `pnpm-lock.yaml` (checked 30 Nov: an SBOM of the lockfile's npm packages, a Dependabot alert from it, and the compare API returns the lockfile changes of the Next.js upgrade with its known vulnerabilities).
- A zizmor job that lints the workflow files and the Dependabot config (a third-party action, pinned by SHA, analysis only).
- Socket's GitHub app, which flags malicious package behaviour (install scripts, obfuscation, network access) when a pull request changes dependencies. Free for open source repositories per Socket's FAQ (checked 30 Nov); no code in the repository. Its documentation lists pnpm 5 to 11 and does not mention pnpm 12 (docs.socket.dev, updated 20 Nov), so check on the first pull request that changes a dependency that Socket reports on it; if it does not, do not rely on it.
- Needs you: turn on Dependabot alerts and security updates (done 30 Nov: alerts read `pnpm-lock.yaml`, and alert 1, `minimatch`, appeared the same day); enable CodeQL default setup and check that it runs on a pull request into `develop` (if it does not, a workflow file is added; configured 30 Nov, and on 8 Dec it had analysed only `main`, so `.github/workflows/codeql.yml` replaces it: turn default setup off); require SHA-pinned actions, allow only GitHub-owned actions plus the zizmor action, and keep approval for first-time contributors' workflows (a pull request can edit the workflow that checks it, so you read every change to `.github/`, `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml` and any `.npmrc` or `.pnpmfile.*` (they can undo the install rules) before merging; optionally add a CODEOWNERS file for those paths); enable the non-provider secret-scanning patterns; install the Socket app; decide which of the new jobs become required checks.
- Depends on: 4.0.
- Done when: every setting above is on and verified, an install of a dependency younger than 7 days is refused, and the pull request shows the new checks.

**4.1 Database and migrations** · `feat/database`
- Neon project, `src/lib/db/` (server-only), the Drizzle schema and generated SQL migrations with a migration script, tables `accounts`, `settings`, `login_attempts`; `DATABASE_URL` validated at start (fails closed); tests against a throwaway Postgres in CI.
- Needs you: create the Neon account and project with the `production` and `dev` branches (`dev` as default) and put the `dev` strings in `.env.local`; approve the dependencies. I give you the exact setup and configuration steps, including the later Vercel integration step, when this subphase starts.
- Done when: migrations run on `dev` and production, and the app reads and writes a settings row on `dev`.

**4.2 Accounts, roles and session version** · `feat/accounts`
- scrypt hashing and verification; the owner seeded from the existing key at the first login; the v2 cookie; `requireSession()` returning the account and role; `requireOwner()`; attempt limits; role routing stub for demo.
- An automated gate smoke test in CI (replacing the manual checks in `docs/ARCHITECTURE.md` section 13): build, start, then `curl` with no cookie, a forged, an expired and an other-secret cookie must get a redirect or 401 and no data.
- The unlock action reads form values with `String(formData.get(...))`, which turns a posted file into the text `[object File]` (found by a trial of `no-base-to-string`; the effect is a rejected login); handle the form values properly when the action is rewritten.
- Depends on: 4.1.
- Done when: a login with the existing key works and creates the owner row; bumping the session version rejects old cookies; tests cover wrong key, unknown user timing, disabled account, expired and tampered cookies.

**4.3 Settings: work organisations** · `feat/settings-orgs`
- Settings page; main work org and external orgs stored in the database with the env `WORK_ORG` as the first default; the work label decided at page build; validation of GitHub organisation names; a second made-up work org in fixtures.
- Depends on: 4.2 and the settings design.
- Done when: adding an external org relabels its repos as Work without a refetch.

**4.4 Change key, logout and sessions** · `feat/change-key`
- Change key flow (confirm, generate, show once, copy), "sign out everywhere", the profile menu with Log out replacing the Lock button, the two scripts and a short runbook.
- Depends on: 4.2 and the designs.
- Needs you: after the first database login, remove `AUTH_KEY_HASH` from Vercel.
- Done when: the old key stops working after a change and other devices are signed out.

**4.5 Strict lint and coverage** · `chore/lint-strict`
- Type-aware ESLint rules (for example `no-floating-promises` and `no-misused-promises`, which matter for async server actions) and the findings they raise fixed; a coverage report in CI from `@vitest/coverage-v8` with no threshold; `knip` for unused code and dependencies is optional. No Prettier.
- Coverage is counted for `src/lib` only (about 92% of statements). `src/proxy.ts` (the gate's first layer), the pages and layouts, and the UI components have no unit tests (about 45 files at 0% coverage) and are not counted, so the figure is not the whole app.
- Depends on: 4.0b. Built right after 4.0b, as the third PR of the first stack (decided 30 Nov). The dev dependencies are approved when this subphase starts.
- Done when: the new lint rules pass in CI and the coverage report appears on a pull request.

### Phase 5: Demo mode

**5.1 Demo data and data path** · `feat/demo-data`: the richer made-up data, profile and README fixtures (`docs/proposals/demo-mode.md`); the role-based data source; the isolation test. Depends on: 4.2.

**5.2 Demo account and banner** · `feat/demo-account`: `auth:set-demo-key`, `DEMO_ENABLED`, the `disabled` flag, 24-hour sessions, the permanent banner, Refresh hidden, settings and change key refused for demo, unlock-page states. Depends on: 5.1 and the designs.

**5.3 Developer badge** · `feat/developer-badge`: the badge for the demo role only, icons for GitHub, LinkedIn and email (your local `docs/temp/owner-links.md` is the source; the three destinations go into the code). Depends on: 5.2 and the designs.

**5.4 Demo README** · `docs/demo-readme`: the README demo section with the live link and login. Needs you: run `auth:set-demo-key` and approve the text. Done when: a visitor can follow the README to a working demo.

### Phase 6: Fetch performance

**6.1 Measure** · `feat/fetch-timings`: per-step timing logs (counts only, no names) and a measurement checklist. Needs you: run one live refresh and share the timing lines.

**6.2 Overlap and tune** · `feat/fetch-parallel`: run the independent steps together and tune the request concurrency using the measurements, with identical numbers before and after. Depends on: 6.1. Needs you: a live check that the numbers match.

**6.3 Snapshot and incremental refresh** · `feat/fetch-incremental`: store the owner's last result in the database; keep the settled part (older commits, closed pull requests) and refetch only the recent part and open pull requests; a periodic or manual full refresh as a safety net; retention of one snapshot; serve the snapshot while a refresh runs, so a deploy no longer means a slow first load. Depends on: 4.1, 6.2. Needs you: live verification.

**6.4 Warm-up job (only if still needed)** · `feat/fetch-warmup`.

### Phase 7: Dashboard (needs designs)

**7.1 Hourly counts, daily pull request stats and date model** · `feat/date-model`: per-hour metrics and per-day pull request statistics (opened, merged, closed, and open at the end of each day, from the existing pull request timestamps; no new GitHub fetch), all pure and tested, including a late-night IST commit; the `date` control and window bounds; the streak as of a given day and per-day commit counts for the date picker's dots. No UI. Can start early.

**7.2 Date picker** · `feat/date-picker`. Depends on: 7.1 and the design.

**7.3 Heatmap layouts and day card** · `feat/heatmap-layouts`: responsive larger blocks; hourly, 7-day, month calendar and year layouts; the day card on hover (desktop) and click or tap with a close control. Depends on: 7.1 and the design.

**7.4 Heatmap on phones** · `feat/heatmap-mobile`: tappable blocks, the month-paged or scrolling approach for 6M and 1Y chosen in the design, the day card as a tap-to-open card or sheet. Depends on: 7.3 and the design (including your references).

**7.5 Commit trend chart** · `feat/trend-chart`: Recharts card, filters, tooltip. Needs you: approve the dependency. Depends on: 7.1 and the design.

**7.6 Commit rhythm card (optional, last in the phase)** · `feat/commit-rhythm`: a card showing when commits happen, weekday by 4-hour slot across the selected range and timezone, with the large blocks and the day card from 7.3. Pure, tested metric from the existing commit times (no new GitHub data). Approved 29 Nov. Depends on: 7.1, 7.3 and the design. Moves to the backlog if time is short.

### Phase 8: PWA

**8.1 Installable** · `feat/pwa-install`: manifest, icons, theme colours, standalone display, responsive polish, the offline screen and the offline badge (site and app). Depends on: the design.

**8.2 Offline last-data** · `feat/pwa-offline`: service worker, device storage per account, cleared on logout, an "offline, last updated" state. Depends on: 8.1 and 4.4.

**8.3 Native feel** · `feat/pwa-nav`: the bottom nav bar and a back button, with safe areas. The Today and Pull requests items appear once 9.1 and 9.2 ship, and the desktop header gets the same four links (Dashboard, Today, Pull requests, Profile). Depends on: 8.1 and the design.

**8.4 Install guide (optional, last in the phase)** · `feat/pwa-install-guide`: an "Install as app" entry in Settings and a guide page that detects iOS or Android and shows the matching steps, with a manual switch because detection can be wrong; a direct install button where the browser offers one (Android); an "already installed" state; the same entry in the account menu (so the demo account finds it) and a Copy page link action for browsers that cannot install. The steps are checked against Apple's and Google's current documentation when it is built. Depends on: 8.1 and the design. Moves to the backlog if time is short.

### Phase 9: Companion

**9.1 Today view** · `feat/today`. **9.2 Open pull requests** · `feat/open-prs` (adds review-request and review-state queries: draft, review requested, changes requested, approved, and "waiting on me" from the review-requested search; do after Phase 6). **9.3 Summary text** · `feat/summary`: template-based, with a copy button.

### Suggested order

1. Pre-development PR to `main`; create `develop`.
2. 4.0, 4.0b and 4.5 as one stack of three; then 4.1, then 4.2.
3. While designs are produced: 6.1, 6.2 and 7.1 (no new UI).
4. 4.3, 4.4; then Phase 5; then 6.3.
5. 7.2 to 7.5 as the designs arrive; release `v3.0.0`.
6. Phase 8 (`v3.1.0`), then Phase 9 (`v3.2.0`).

## 6. Designs each subphase waits for

Settings, change key and the profile menu: 4.3, 4.4. Demo banner, badge and demo profile: 5.2, 5.3. Date picker, heatmap layouts, phone heatmap, chart, commit rhythm card: 7.2 to 7.6. PWA, bottom nav and install guide: 8.1, 8.3, 8.4. Today, open pull requests, summary: 9.x. Details: `docs/design/v3-design-brief.md`.

## 7. Dependencies to approve (when their subphase starts)

`drizzle-orm`, `pg` and `drizzle-kit` (4.1), `@vitest/coverage-v8` and optionally `knip` (4.5), Recharts (7.5), a service worker approach (8.2), a Markdown sanitizer (only if the profile README is built). Third-party tools and services in CI (zizmor, Socket; 4.0b) were approved on 30 Nov. Nothing else is added without your approval.

## 8. Risks

| Risk | Handling |
|---|---|
| The auth change locks you out | The first login seeds from the existing key; recovery scripts; `AUTH_KEY_HASH` stays until the first database login works |
| Real data in previews | `dev` is the Neon project's default branch, so the integration's preview branches copy `dev` (fake data), never `production`; verified at setup |
| Demo leaks real data | Role-based data source, a test, fixtures with made-up names only |
| Neon free-plan limits | Snapshot under 1 MB, one per account; old login attempts pruned; compute sleeps after 5 idle minutes (first request after idle is slower) |
| Incremental refresh misses rewritten history | A periodic or manual full refresh |
| Changes reach production only at release | Migrations before the release PR; preview builds of `develop`; CI on every PR |
| Existing cookies end at the v3 release | One sign-in per device; stated in the changelog |
| A poisoned npm package version reaches the app or CI | 7-day delay for new versions, trust policy, no install scripts except the one allowed, registry signature checks, a dependency review job and Socket on every dependency change (Socket to be verified: its documentation lists pnpm 5 to 11 and this repository uses pnpm 12), Dependabot alerts (4.0b). The advisory audit alone cannot see a version that is too new to have an advisory. |

## 9. Documents to update as v3 lands

`docs/ARCHITECTURE.md` (store, auth, snapshot, PWA), `docs/DESIGN.md` and `docs/design/screens/` (new designs), `docs/PRD.md` (scope and success criteria), `README.md` (demo), `docs/CHANGELOG.md` (every release), `CLAUDE.md` (branching, store, roles).
