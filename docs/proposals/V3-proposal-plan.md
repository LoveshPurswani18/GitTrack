# GitTrack v3 plan

The entry point for planning the v3 sprint. Features are agreed here first; only then do they
become tasks in `docs/TASKS.md` and changes to the PRD, design and architecture docs.

## Status

- v2 MVP is shipped and in daily use (production launch recorded in `docs/TASKS.md`).
- v3 is in planning. Started 10 Nov 2026.
- Feature list captured and first review round done on 10 Nov 2026. Each feature carries a
  status: **agreed** (direction settled, details may remain), **candidate**, **parked** or
  **explore only**.
- **Scope locked on 29 Nov 2026.** The decided plan is `docs/PLANS.md`. This file stays as the
  record of how it was decided; where it differs from `PLANS.md` or the list below, `PLANS.md`
  wins. The designs needed are in `docs/design/v3-design-brief.md`, and the demo is detailed in
  `docs/proposals/demo-mode.md`.

## Locked on 29 Nov 2026

| Item | Final state |
|---|---|
| F1 work orgs | Agreed, changed: settings screen with a main work organisation and external work organisations, no environment step. Needs F11. |
| F2 trend chart | Agreed. Recharts. |
| F3 date | Agreed. A single date, our own picker, dates outside the 364-day window not selectable. |
| F4 heatmap | Agreed. A layout per range (hourly, 7 days, month calendar, year grid) and phone usability. Needs designs and my references. |
| F5 demo | Agreed, now "Demo mode": demo account created by script, rich made-up sample data and profile, permanent banner, developer badge with icon links (GitHub, LinkedIn, email), kill switch and `disabled` flag, 24-hour sessions. |
| F6 change key | Agreed. Generated key shown once, scrypt hash, session version, logout in the profile menu, sign out everywhere. |
| F7 PWA | Agreed, in phases: install, offline badge and offline screen first; offline last-data next; native-feel bottom nav and back button after. A liquid-glass look is parked. |
| F8 notifications | Parked. |
| F9 companion | Agreed: Today view, open pull requests, template-based summary. Goals later. No LLM. |
| F10 sign in with GitHub | Parked until the app goes public. |
| F11 store and auth | Agreed: Postgres on Neon, Neon account created directly and variables pasted by hand (to confirm), `dev` branch for previews and local work. Two scripts for the owner key and the demo account; no account-creation route. |
| F12 profile README | Agreed as the last item, optional. |
| P performance | Its own phase: measure first, then overlap and tune, then a stored snapshot with incremental refresh. |
| Video | After v3 ships, in its own repository. |
| Branching | Pre-development on `docs/v3-plan`, one PR to `main`, then `develop` is created from `main`; subphase branches and PRs go through `develop`; a release PR goes `develop` to `main`. |
| Releases | `v3.0.0`: phases 4 to 7. `v3.1.0`: phase 8. `v3.2.0`: phase 9. |
| CI | Proposed as subphase 4.0. |
| Review config | A `.coderabbit.yaml` naming `develop` is restored in subphase 4.0. |

## Why v3

v2 is a stats page: I open it, read the numbers and leave. Daily use has shown three gaps.

- **It is not yet a daily companion.** It is awkward on the phone and only answers "how
  much", not "what happened on this day".
- **It cannot be shown to anyone else.** It is now on my resume, but unlocking it shows work
  and private repo names and PR titles, which a recruiter or visitor must not see.
- **Some v2 behaviour is wrong or rough.** Work for a client organization is counted as
  personal, the heatmap wastes space on short ranges and is hard to use on a phone, and
  changing the access key is a manual job.

## Goals

- Make GitTrack something I open every day on my phone, not only a stats page.
- Make it safe to demo to someone else without exposing any real repo data.
- Fix the v2 gaps found in daily use.
- Put the access gate on a store-backed footing that is secure enough for a public demo login.

## Non-goals

- Opening the app to other users (sign in with GitHub, accounts). Explored in F10, not built.
- A native or hybrid mobile app. The PWA (F7) covers the phone.
- Rebuilding GitHub. Companion features stay about my own activity.
- Push notifications (F8, parked on 10 Nov 2026).
- Showing real data, redacted or not, to a visitor. A demo shows fixture data only (F5).

## Feature candidates

Grouped by theme. Sizes are rough: small is about a day, medium a few days, large a week or
more. "Store" means the feature needs saved data, which the app does not have today.

### Theme A: data correctness

#### F1. Work repos from more than one organization

- **Problem**: a repo counts as work only when its owner equals `WORK_ORG`
  (`src/types/activity.ts`, `src/lib/config.ts`). I now work in a repo owned by a client's
  organization, and its commits and PRs show up as personal.
- **Agreed design**:
  - `WORK_ORG` stays a single value: the company I work for.
  - A new `EXTERNAL_ORGS` is a list of outside organizations (clients). Repos owned by any
    of them count as work.
  - Both become settings I can change in the app, so a new client does not need a redeploy.
- **Open questions**:
  - Build it in two steps? Step 1 reads `EXTERNAL_ORGS` from the environment (no store,
    could ship at once as `v2.1.0`). Step 2 moves both values into the settings screen once
    the store from F11 exists, with the env values as the fallback.
  - Does the UI tell company work from client work, or is it all one "Work" label?
- **Notes**: organization names are never written into code, tests, fixtures or docs.
  Fixtures get a made-up external owner (for example `client-org/work-repo-c`).
- **Store**: no for step 1, yes for step 2. **Size**: small, plus the settings screen.
  **Status**: agreed.

### Theme B: dashboard and insights

#### F2. Commit trend line chart

- **Problem**: the dashboard shows totals and a heatmap, but not how commits rise and fall
  across the selected range.
- **Agreed design**:
  - A new dashboard card with an interactive line chart of commits over time.
  - Built with a chart library, not hand-drawn.
  - It follows the same controls as every other card: the range (Today, a picked date, 1W,
    1M, 6M, 1Y), the All, Work and Personal filter, and the timezone.
- **Open questions**:
  - Which library. Recharts is the first one to check: it must support the React version in
    use, take colours from the design tokens in both themes, and not weigh down the page.
    A new dependency, so it is confirmed before install.
  - Today and a picked date plot commits per hour (matches F4). 6M and 1Y: plot days, or
    group into weeks?
  - What "interactive" covers: a hover and tap readout of the day's count is the baseline.
    Should tapping a point also jump to that date (F3)?
  - Where the card sits, and its design in `DESIGN.md`.
- **Notes**: per-day counts already exist in `src/lib/metrics/daily.ts`; per-hour counts are
  new and shared with F4.
- **Store**: no. **Size**: medium. **Status**: agreed.

#### F3. Pick a specific date

- **Problem**: the ranges are Today, 1W, 1M, 6M and 1Y. There is no way to ask "what did I do
  on 14 October?".
- **Agreed design**:
  - A single date only. No from and to range in this version.
  - Our own date picker component, built to the design system.
  - Dates outside the 364-day data window cannot be selected in the picker.
  - Picking a date shows that day's stats, projects, PRs, the hourly heatmap (F4) and the
    hourly chart (F2).
- **Open questions**:
  - What the comparison line on the stat cards says for one day (versus the day before?).
  - How the picked date sits next to the range control at 390px.
  - The picker needs full keyboard and screen-reader support; design and states in
    `DESIGN.md` first.
- **Notes**: extends `src/lib/controls.ts` and `src/lib/metrics/range.ts`; the date is read in
  the selected timezone, like every other day boundary.
- **Store**: no. **Size**: medium. **Status**: agreed.

#### F4. Heatmap rework

- **Problem**:
  - Short ranges leave most of the card empty; 1W shows a single column of cells.
  - On a phone the cells are too small to tap, so a day's detail is hard to read.
  - Spacing and alignment have gaps (to be listed from screenshots).
- **Agreed design**: the layout changes with the range.

  | Range | Heatmap shows |
  | --- | --- |
  | Today, or a picked date | commits by hour |
  | 1W | seven days |
  | 1M | a calendar-style month |
  | 6M and 1Y | the current grid |

  Plus: make it usable on a phone, and fix alignment, gaps and spacing across the card.
- **Open questions**:
  - The phone design for 6M and 1Y: sideways scroll at a tappable cell size, and a fixed
    detail line for the selected day instead of a hover tooltip?
  - The spacing and alignment list, from screenshots at both widths and themes.
  - New screens for each layout before any build.
- **Notes**: absorbs the v2 parking-lot item about the empty heatmap hint.
- **Store**: no. **Size**: large (mostly design). **Status**: agreed.

### Theme C: accounts, privacy and demo

#### F11. Store and auth foundation

F5, F6 and the settings half of F1 all rest on this, so it is planned as its own piece.

- **Problem**: the gate is one key, checked against a hash in an environment variable, with a
  signed cookie and no stored state. That cannot hold a second account, cannot change a key
  without a redeploy, cannot sign a device out, and cannot limit login attempts. A public
  demo login makes each of those matter more.
- **What it must provide**:
  - **A store** for accounts, settings and login attempt counts. GitHub activity itself
    stays fetched and cached, not stored.
  - **Two accounts with roles**: owner (me) and demo. The role is part of the signed session.
  - **Key storage**: keys are hashed, never encrypted and never stored readable. Today's
    plain SHA-256 is only safe because the key is long and random; a key that can be changed
    in the app needs a slow, salted password hash (scrypt or Argon2id).
  - **Session control**: a session version per account, so changing the key signs out every
    device.
  - **Login attempt limits**: per account and per address, on top of today's fixed delay.
  - **Demo isolation**: one place in the data layer decides the data source from the role.
    A demo session always gets fixture data and can never reach the live GitHub path, the
    token, the refresh action or any settings. Covered by tests.
  - **Fail closed**: if the store is unreachable nobody gets in, except through the owner's
    env key, which stays as the recovery path.
- **Options**:
  - **A. Extend the existing gate with a small key-value store.** Keeps the audited v2 gate
    and adds the pieces above. Small, no auth library, hashing with Node's built-in scrypt.
    The security is ours to get right, so it stays small and heavily tested.
  - **B. An auth library on a Postgres database.** Brings sign-up, reset and provider flows
    that two fixed accounts do not need, but is the right base if F10 is built.
- **Recommendation**: A for v3, shaped so that B can replace it if F10 becomes real.
- **Store**: yes. **Size**: large. **Status**: candidate, needs the decision above.

#### F5. Demo account

- **Problem**: the app is on my resume, but there is no safe way for a visitor to see it
  working.
- **Agreed design**:
  - A demo account whose username and key are published (for example in the repo README).
  - A demo session shows fixture data only. No real repo, organization, PR or count is ever
    shown, so there is no NDA exposure.
  - The gate has to stay secure with a public login in the wild; that is F11's job.
- **Open questions**:
  - What a demo visitor sees beyond the dashboard: a fixture profile page, a visible "Demo
    data" label, the settings screens hidden.
  - Whether the fixtures need to be richer to make a convincing demo (a full year, several
    repos, a believable streak).
  - Offline data on a device (F7) is kept per account, so a demo never sees owner data.
- **Dropped**: redacting real data and the per-repo "protected" switch (10 Nov 2026).
  Fixture data makes them unnecessary.
- **Store**: through F11. **Size**: small to medium once F11 exists. **Status**: agreed.

#### F6. Change the access key in the app

- **Problem**: changing the key means making a hash by hand, editing `AUTH_KEY_HASH` in Vercel
  and redeploying.
- **Idea**: a signed-in, owner-only "Change key" screen: current key, new key, apply, and
  every other device is signed out. The demo account cannot change its key.
- **Open questions**: rules for a new key (minimum length, since it may no longer be a
  generated one); all the mechanics come from F11.
- **Store**: through F11. **Size**: small once F11 exists. **Status**: candidate.

### Theme D: daily companion

#### F7. Installable app (PWA)

- **Problem**: on the phone the app is a browser tab. I want it on the home screen like the
  GitHub app.
- **Agreed design**:
  - Installable: web app manifest, icons, theme colours for both themes, standalone display.
  - Offline: show the last loaded data, with a clear "offline, last updated" note.
  - The unlock screen and the 30-day session stay as they are, subject to F11.
- **Notes**:
  - Offline needs a service worker even without push notifications: it is what serves the
    app when there is no network. So a service worker is in scope.
  - The saved data sits on the device. It is cleared on Lock and when the session ends, and
    kept separately per account.
  - Built after F11 so the lock and account rules are final.
- **Open questions**: a service worker library (a new dependency) or a small hand-written
  one; behaviour on iOS when the saved session has expired while offline.
- **Store**: no (device storage only). **Size**: medium. **Status**: agreed.

#### F8. Notifications

- **Status**: parked on 10 Nov 2026.
- **Why**: commit and PR notifications would only report my own activity back to me. The one
  useful case is a streak reminder, which does not justify building push delivery, a
  scheduled job and subscription storage. Revisit if more notification-worthy features
  appear.

#### F9. Daily companion features

- **Problem**: today the app is for looking back at numbers. The aim is something that is
  useful during the working day.
- **Idea**: not defined yet. Starting points to pick from:
  - A "today" view: what I committed, which PRs I opened, which are waiting on me.
  - My open PRs across repos with their state (draft, waiting for review, approved).
  - A daily or weekly summary, usable as a standup note.
  - Goals, such as commits per week or a streak target (already on the PRD's later list).
- **Open questions**: which of these I would really use daily; each becomes its own feature
  once chosen.
- **Store**: depends on the choice (goals need one). **Size**: unknown. **Status**: direction,
  not yet a feature.

### Theme E: explore only

#### F10. Sign in with GitHub for other users

- **Idea**: let other people sign in with their own GitHub account and see their own stats,
  replacing my hard-coded username and token.
- **What it would take**: a GitHub OAuth app, per-user tokens stored encrypted, a real
  database, per-user caching and rate limits, account deletion, and a privacy policy. It
  changes the project from a personal tool into a product.
- **Status**: explore only, not built in v3. F11 should not make it harder later.

## Carried over from v2

Open items from the `docs/TASKS.md` parking lot. To be marked in or out of v3 later.

| Item | In v3? |
| --- | --- |
| Change the access key from the site itself | Now F6 |
| Empty heatmap hint shown only for Today, 1W and 1M | Folded into F4 |
| Warm the cache so no visit waits for the live fetch | undecided |
| 1Y range versus the 364-day live data window | undecided (touches F3's date limits) |
| Replace vite-tsconfig-paths with `resolve.tsconfigPaths` | undecided |
| Upgrade ESLint 9 to 10 once eslint-config-next supports it | undecided |
| repo-watch alerts for GitTrack | undecided |
| Product video with Remotion (separate repo) | undecided |

The "Later" roadmap in `docs/TASKS.md` also lists: full authentication (F10), MCP read tools,
`/git-track` session logging with a database, branch tracking and goals (F9).

## Decisions needed

In the order they block work.

1. **Auth approach and store (F11).** Option A (extend the gate, small key-value store) or
   option B (auth library, Postgres), and which hosted store.
2. **F1 timing.** Ship the env version of `EXTERNAL_ORGS` now as `v2.1.0`, or wait and build
   it once as a setting.
3. **Chart library (F2).** Confirm the choice before it is installed.
4. **What "daily companion" means (F9).** Pick the concrete features, or leave F9 for later.
5. **Scope of v3.0.0.** Which features are in the first release and which become 3.1, 3.2.
6. **Review config.** `.coderabbit.yaml` still lists `v2` as a base branch; remove it once no
   PR targets `v2`.

## Decided

- 10 Nov 2026: `v2` is retired as a base branch. Feature branches come off `main` and PRs
  target `main`.
- 10 Nov 2026: v2 gets one retroactive tag, `v2.0.0`, on commit `5724515` (`main` on 30 Oct):
  the version in daily use and the point where v3 starts. The commits between the first deploy
  and that one are not given patch numbers.
- 10 Nov 2026: releases are tagged `vMAJOR.MINOR.PATCH` on `main` and v3 ships as `v3.0.0`.
  The rules are in `CLAUDE.md` under "Releases and changelog".
- 10 Nov 2026: `docs/CHANGELOG.md` records every release. 1.0.0 and 2.0.0 were written
  afterwards from the git history. `package.json` stays at `0.2.0` until the v3 release sets
  it to `3.0.0`.
- 10 Nov 2026: the "no database" rule ends with v3. A store comes in for accounts and
  settings; GitHub activity stays fetched and cached.
- 10 Nov 2026: a demo shows fixture data only. Redaction of real data is dropped.
- 10 Nov 2026: F8 notifications are parked.
- 10 Nov 2026: F1 uses one `WORK_ORG` plus a list of `EXTERNAL_ORGS`, both to become
  settings. F2 uses a chart library and follows the dashboard controls. F3 is a single date
  with our own picker. F4 changes layout by range. F7 shows the last loaded data offline.

## Sprint order

A proposal, not agreed. Dashboard work needs no store, so it does not wait on F11.

| Phase | Work | Needs |
| --- | --- | --- |
| 0. Decide and design | Decisions 1 to 3; `DESIGN.md` and screens for F2, F3, F4, settings, change key and the demo label | nothing |
| 1. Correctness | F1 step 1 (`EXTERNAL_ORGS` from the environment) | nothing |
| 2. Dashboard | F3 date picker, F4 heatmap rework, F2 trend chart | phase 0 design |
| 3. Foundation | F11 store and auth, then a settings area with F1 step 2 and F6 | decision 1 |
| 4. Demo | F5 demo account | phase 3 |
| 5. Phone | F7 installable app with offline data | phase 3 |

A possible release cut: `v2.1.0` for phase 1, `v3.0.0` for phase 2, `v3.1.0` for phases 3 and
4, `v3.2.0` for phase 5. If the demo for the resume is the most urgent need, phases 3 and 4
move ahead of phase 2.

## Docs to update when the plan settles

- `docs/PRD.md`: scope, metric definitions and success criteria for v3.
- `docs/DESIGN.md` and `docs/design/screens/`: any new screens, components or states.
- `docs/ARCHITECTURE.md`: data flow and folder changes, the store and the new gate.
- `docs/TASKS.md`: the v3 backlog, broken into tasks.
- `CLAUDE.md`: the rules v3 changes (the "no database" line, `WORK_ORG`, the gate rules).
