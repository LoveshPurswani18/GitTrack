# GitTrack

Personal dashboard for my GitHub commits and pull requests. Behind a login with two
accounts: me (owner) and a demo account that only ever sees sample data. My global
~/.claude/CLAUDE.md applies here in full (git boundaries, commit and PR formats,
verification, code review). This file only adds what is specific to this project.

## Docs — read the relevant one before starting a task
- docs/PRD.md — scope, metric definitions, success criteria. What and why.
- docs/DESIGN.md — tokens, components, layouts, states. Read before ANY UI work.
- docs/design/screens/v2/ and v3/ — final screens, light and dark (the v3 notes sit beside them). Match them.
- docs/ARCHITECTURE.md — data flow and folder structure (written after the spike).
- docs/TASKS.md — the backlog. Tick items off when done.
- docs/PLANS.md — the decided v3 plan: scope, decisions, phases and subphases. TASKS.md follows from it.
- docs/proposals/ — proposals (how v3 was decided, the demo proposal). Not binding; PLANS.md wins.
- docs/design/v3-design-brief.md — the new v3 screens and components to be designed.
- docs/CHANGELOG.md — what changed in each release. Update it with every user-visible change.
- spike/RESULTS.md — what the validation spike proved about the GitHub API.

## Stack
- Next.js (App Router), TypeScript strict, Tailwind v4, lucide-react, Geist fonts.
- Postgres on Neon (from v3) for accounts, settings, login attempts and, later, one activity
  snapshot. The server still fetches GitHub data and caches it. Demo sample data stays in code
  (`src/lib/github/fixtures/`), never in the database.
- Tests: Vitest for all metric logic.

## Commands
- `pnpm dev` — dev server on http://localhost:3000 (fixture data by default). The access gate
  is always on: `.env.local` needs `AUTH_KEY_HASH`, `AUTH_COOKIE_SECRET` and `GITHUB_USERNAME`
  (docs/ARCHITECTURE.md section 14), or every page shows "GitTrack is unavailable".
- `pnpm build` · `pnpm lint` · `pnpm test`

## Work data and the company boundary (CRITICAL)
The app shows my WhatBuilds activity at runtime, but you never touch WhatBuilds
data yourself. The global company boundary stands; this project does not relax it.
- Data comes from one switch: `GITHUB_DATA=fixtures` (default) or `GITHUB_DATA=live`.
- In your sessions, always use fixtures: `.env.local` stays on `fixtures`, and you
  never set or run `live`, never run scripts that call the GitHub API, and never
  run git or gh commands against any WhatBuilds repo.
- Fixtures live in `src/lib/github/fixtures/`, use made-up repo names
  (`work-repo-a`, `work-repo-b`) with `isWork: true`, and cover late-night IST
  commits, feature-branch-only commits (`onDefault: false`), empty ranges,
  rate-limit and token errors.
- Never write a real WhatBuilds repo name, PR title or commit message into code,
  tests, fixtures, docs or commit messages. Treat WORK_ORG as an env value only.
- When a step needs real data (the spike, accuracy checks), write the script or
  checklist, then stop and ask me to run it. I report back pass/fail results.

## Hard rules
- GITHUB_TOKEN is server-only. Never prefix a secret with NEXT_PUBLIC_.
- Never call GitHub from a client component; only from server code in src/lib/github.
- Timestamps stay in UTC; group into days only in the selected timezone.
- A commit counts if I authored it on any branch of a non-fork repo I can see, once per
  sha (changed 19 Oct: most of my work is on feature branches). Each commit carries
  `onDefault` (it is on the repo's default branch) so GitHub's own default-branch counts
  stay usable as a cross-check; the metrics ignore it.
- An active day has at least one commit. PRs alone don't count.
- Metric functions in src/lib/metrics are pure and unit-tested, including a
  late-night IST commit that falls on different days in UTC and Asia/Kolkata.
- Package manager is pnpm. Never run npm install or create a package-lock.json.
- Access gate: every server action calls `requireSession()` (`src/lib/auth/session.ts`) as its
  first line, except `unlock` and `lock`; every data read does too. The proxy is only the first
  layer. Signed-in pages live in `src/app/(app)/`, the unlock page in `src/app/(gate)/`; never add
  the header, avatar or any data fetch to the unlock page or the root layout. Never log or print
  a key, hash or secret.
- Database (from v3): `DATABASE_URL` is server-only, and only code in `src/lib/db/` talks to the
  database, never a client component. Keys are stored only as salted scrypt hashes. Never log or
  print a key, hash, salt or connection string. Migrations run against the direct (unpooled) URL.
- Roles (from v3): `requireSession()` returns the account and its role, read from the database.
  The demo role reads fixtures only and never reaches the live GitHub client, the cache, the
  snapshot, settings or Refresh; owner-only actions call `requireOwner()`. Demo data uses
  made-up names only.
- Never read or edit `.env*` files; the user keeps the real access key, hash and secret.

## UI rules
- Use only the design tokens (Tailwind classes generated from DESIGN.md section 3).
  No raw hex, off-scale px values, blur or gradients. Shadows follow DESIGN.md section 3.4:
  `shadow-raised` on cards (light theme only) and `shadow-popover` on floating layers, nothing else.
- Numbers use font-mono with tabular-nums. Mono is for numbers only.
- Build UI from src/components/ui, using the component names in DESIGN.md section 6.
- Selected segments change colour only: no underline, border or shadow.
- Every UI change must work in light and dark, at 390px and 1280px wide.
- Verify with the Playwright MCP against fixture data: screenshot both widths in
  both themes and compare with the matching PNG in docs/design/screens/v2/ or v3/. The gate applies to
  your runs too: start your own server on another port (for example 3100, never the user's
  :3000) with throwaway `AUTH_KEY_HASH`, `AUTH_COOKIE_SECRET` and `GITHUB_USERNAME` passed
  inline, unlock first, then screenshot.

## Workflow for this project
- Start every feature in plan mode and wait for my approval of the plan.
- After writing or revising a plan, post it in chat and wait; don't call ExitPlanMode until I say it's approved.
- Branches (once `develop` exists): one subphase per branch off `develop` (`feat/<name>`,
  `fix/<name>`, `chore/<name>`, `docs/<name>`); PRs target `develop`. A release PR goes
  `develop` to `main`. An urgent production fix branches off `main`, merges to `main`, is
  tagged, then `main` is merged back into `develop`. Until `develop` exists, the v3
  pre-development work is on `docs/v3-plan` and goes to `main` in one PR. The `v2` branch is
  retired; never branch from it or target it.
- Plans and tasks use phases and subphases: a phase is a feature set, a subphase is one area
  inside it with its own branch and PR. Follow `docs/PLANS.md` and `docs/TASKS.md`.
- Before proposing commits: `pnpm lint`, `pnpm test`, then the build (global rule).
- Commits: follow the global stopping rule and the `atomic-commit` skill.
- Reviews: `coderabbit-review` skill before I open a PR; `pr-draft` for the PR text.
- If the PRD or DESIGN.md seems unclear or wrong, ask; don't guess.
- When you make the same mistake twice, suggest a one-line rule to add here.

## Releases and changelog
- Versions are `vMAJOR.MINOR.PATCH`, as annotated tags on `main` only. Major: a planned sprint
  (v3 ships as `v3.0.0`). Minor: a feature added after that release. Patch: a fix or small change.
- Tag only after the release PR (`develop` to `main`) is merged and the production deploy is confirmed.
  Database migrations are applied to the production database before the release PR merges.
- I create and push tags and GitHub releases myself. You propose the exact commands and stop;
  never run `git tag` or `gh release create` on your own.
- Every tag also gets a GitHub release with the same name, its notes copied from that
  version's section of `docs/CHANGELOG.md`. The changelog is the source; the release is a copy.
- The `package.json` version matches the latest tag; bump it in the release PR.
- `docs/CHANGELOG.md` (Keep a Changelog format): every PR with a user-visible change adds a
  line under `[Unreleased]` in Added, Changed, Fixed, Removed or Security, written for the
  user, not as a commit list. In the release PR, rename `[Unreleased]` to the version and date
  and start a new empty `[Unreleased]`.
- History: `v1-react` is 1.0.0; `v2.0.0` is commit `5724515`.
