# GitTrack demo mode: proposal for review

**Approved as written on 29 Nov 2026** (login, persona and repositories, Refresh hidden for the demo, badge text, unlock-page helper line left to the design). Built in Phase 5 of `docs/PLANS.md`. The decided parts are in `docs/PLANS.md`, the design brief and the tasks; where they differ, `docs/PLANS.md` wins.

## 1. Purpose

A visitor from the resume, the portfolio or the GitHub repository can open the live site, sign in with a published demo login, and see GitTrack working with believable sample data, with no way to see any real repository, pull request, organisation or number. The demo is one of the project's two accounts; the other is the owner's.

## 2. What a visitor does

1. Opens the live site and the README's demo section (link and login).
2. Signs in on the normal unlock page with the demo username and key.
3. Lands on the dashboard with a permanent "Demo mode" banner, a year of sample activity, sample pull requests, a sample profile, and the developer badge in the bottom right.
4. Can change range, repo filter, timezone and (after Phase 7) pick a date, and look around. Cannot change settings, change the key, or refresh live data.
5. Signs out, or the session ends after 24 hours.

## 3. The demo login (proposed)

| Item | Proposal | Why |
|---|---|---|
| Live URL | `https://git-track-kohl.vercel.app` | The site's current public address (also in the old v1 README) |
| Username | `demo` | Short, obvious |
| Key | `demo-gittrack-view` | Readable, 18 characters, clearly unrelated to the owner key; it is public by design, so its strength is irrelevant |
| Role | `demo` | Decided in the plan: fixtures only |
| Session length | 24 hours | Shorter than the owner's 30 days |
| Created by | the script `pnpm auth:set-demo-key`, run by you | No sign-up route; no public way to create accounts |
| Kill switch | `DEMO_ENABLED` in Vercel (off turns demo login off and ends demo sessions at once) and a `disabled` flag on the account | If the demo is abused or you want it down |
| Abuse limits | Failed logins slow down per address (never a hard lockout) | Recruiters on one office network must not block each other |

## 4. What the demo role can and cannot do

| Can | Cannot (enforced on the server, not only hidden) |
|---|---|
| See the dashboard, profile and any later read-only views | Open Settings or change the key |
| Change range, repos, timezone and date | Refresh live data (there is none) |
| Switch theme, log out | Read any real GitHub data, the cache, the snapshot or the owner's settings |
| Open the developer badge | Reach any GitHub API call or token |

A test will fail the build if a demo session ever reaches the live client.

## 5. Sample data (in code, not in the database)

The data lives in `src/lib/github/fixtures/` and is created from relative dates, so it always looks current.

**Persona (proposed).** "Sam Rivera", `@samrivera-demo`, bio "Full-stack developer. Builds small tools and ships them.", location "Remote", company "Northwind Labs", joined Mar 2021, 312 followers, 41 following, 38 public repos. Avatar: the initial on the standard placeholder.

**Made-up repositories** (no real names anywhere):

| Repo | Kind | Notes |
|---|---|---|
| `northwind-labs/billing-service` | Work | Busiest repo, steady weekday commits, several PRs |
| `northwind-labs/web-dashboard` | Work | Frequent commits, feature-branch work, merged PRs |
| `northwind-labs/design-tokens` | Work | Small, occasional |
| `samrivera-demo/pixel-garden` | Personal | Evening and weekend commits |
| `samrivera-demo/notes-api` | Personal | Medium activity, some late-night commits |
| `samrivera-demo/tiny-router` | Personal | Burst of activity, then quiet |
| `samrivera-demo/weather-cli` | Personal | A few commits |
| `samrivera-demo/dotfiles` | Personal | Occasional |

**Activity shape (proposed):** about 360 days of history; roughly 70 percent of working days active; a current streak of 11 days and a longest of 27; quiet weeks, a release-week burst and a holiday gap so the heatmap shows variety; commits on feature branches (some never on a default branch); a few late-night commits near midnight so the timezone grouping is visible; about 30 pull requests, a mix of open, merged and closed, including one draft and one waiting for review, with realistic titles ("Add retry to invoice export", "Fix timezone drift in weekly report").

**Settings in the demo:** the work organisation is `northwind-labs` (made up). Work items carry the "Work" tag exactly as in the real app.

**Profile README (for the later README overlay):** a short fixture Markdown file (a heading, two lines about the persona, a list of "currently building" items). Not needed until that feature is built.

## 6. Banner and developer badge

- **Banner (proposed copy):** "Demo mode: sample data, not a real GitHub account." Always visible on every signed-in screen, not dismissible.
- **Dashboard caption:** "Sample data" in place of "Updated N min ago"; Refresh is hidden for the demo account.
- **Developer badge:** closed round button; opens once per browser session; icons for GitHub, LinkedIn and email with the link name shown as a label in the same row on hover or focus (no tooltip); the three destinations are held in code and are not written in these docs; no contact form. Text: label "Portfolio project", heading "Built by Lovesh Purswani", line "GitTrack shows my GitHub activity. This demo uses sample data. Want to talk about the project or work together? Reach me here."

## 7. README section (draft for the repository)

> ## Live demo
>
> Open [git-track-kohl.vercel.app](https://git-track-kohl.vercel.app) and sign in with:
>
> - **Username:** `demo`
> - **Key:** `demo-gittrack-view`
>
> The demo shows sample data for a made-up developer. It is read-only, and the real app, with the owner's own data, is behind a private login.

The README is written in Phase 5.4, after the demo account exists.

## 8. Safety checklist (what must be true before the demo goes live)

- No real repository, organisation, pull request title, commit message or personal detail appears in the fixtures, the banner, the badge or the README.
- The demo role never reaches the live GitHub client, the cache, the snapshot, settings or Refresh (test).
- Login errors, timing and delay are the same for any username; the login page does not reveal that a demo account exists.
- The demo key is unrelated to the owner key (no shared prefix, no derivation); every hash has its own salt.
- The kill switch works and is tested: with `DEMO_ENABLED` off, a demo login fails and an open demo session is rejected on the next request.
- Search engines are told not to index (already on the site).

## 9. Decisions (all approved as written, 29 Nov 2026)

1. Username `demo` and key `demo-gittrack-view`: approve or choose others.
2. The persona, company and repository names above: approve or change.
3. Refresh hidden for the demo (recommended) or visible and disabled with an explanation?
4. Badge text, and the three links (in your local `docs/temp/owner-links.md`; confirm the badge text).
5. Whether the unlock page gets a helper line for visitors (the design brief asks Claude Chat to propose one or recommend none).
