# GitTrack v3: design brief for Claude Chat

Paste this whole file into Claude Chat. It lists every new screen, component and state that v3 needs. The existing design system is `docs/DESIGN.md`; the existing screens are in `docs/design/screens/`. Nothing here replaces them: v3 adds to them.

## 1. What GitTrack is

GitTrack is a personal dashboard of one developer's GitHub commits and pull requests: stat cards, an activity heatmap, commits by project, and pull requests, all grouped into days in a chosen timezone. It is a minimal developer tool: flat neutral surfaces, one green accent, numbers in mono. It is used daily on a laptop and on a phone (installed as a home-screen app), and it will also be shown to visitors (recruiters, other developers) in a demo mode with sample data.

## 2. Rules that apply to every new design

These come from `docs/DESIGN.md`. Read it first. In short:

- **Flat.** Solid `surface` with a 1px `border`. No card shadows, no blur, no gradients, no glass. `shadow-popover` is allowed only on things that float over content (popovers, tooltips, and the developer badge card).
- **Tokens only.** Use the colour, type, spacing, radius and size tokens from section 3 of `DESIGN.md`. Do not invent hex values. If a screen truly needs a new token (for example a z-index layer for the bottom nav bar), propose it with its light and dark value and its contrast.
- **Numbers first**, in Geist Mono with tabular numbers; labels in `text-muted`.
- **One accent** (green). Selected segments change colour only (no underline, border or shadow).
- **Voice:** sentence case, facts not encouragement, no emoji, no exclamation marks, GitHub's words (commits, pull requests, repos).
- **Icons:** Lucide, 16px, stroke 1.5. Icon-only buttons need an accessible name.
- **Both themes, both widths.** Every screen in light and dark, at 1280px (desktop) and 390px (phone). Touch targets are at least 44px on the phone.
- **Accessibility:** contrast of 4.5:1 for text, 3:1 for control borders and focus rings; the focus ring is 2px `focus-ring` with a 2px offset; status is never shown by colour alone; respect reduced motion.
- **Data never animates** (no count-ups, no drawing-in). Loading placeholders are the soft-pulse skeletons.
- **Work is labelled, not hidden:** work repos carry the "Work" tag.

Existing components to reuse (names from `DESIGN.md` section 6): Button, SegmentedControl, TimezoneSelect, StatCard, Heatmap, PRBadge and the Pull requests card, ProjectList, Work tag, Banner, Skeleton, ProfileCard, App header, Text input.

## 3. What to deliver

- A PNG for every screen, state and theme listed below, named like the existing files: `<screen>-<viewport>-<theme>.png`, for example `settings-desktop-light.png`, `settings-mobile-dark.png`. Mockups are 1280px and 390px wide. State screens may show the content area only, like the existing `state-*` files.
- A short markdown note per component with: its states, dimensions, tokens used, spacing, copy, accessibility behaviour and motion (so it can be pasted into `DESIGN.md` sections 6 to 9).
- A list of any new tokens proposed (name, light value, dark value, contrast, where used).
- Questions or choices for me wherever a decision is open. Where this brief says "propose", give one recommendation and at most one alternative.

## 4. Screens, components and states needed

Each item says: where it appears, what it must do, the states, and what is open. "Sample copy" is a starting point, not final.

### 4.1 Settings page (new, owner only)

- **Where:** a new route `/settings`, reached from the profile menu (4.3) and, on the phone, from the bottom nav or profile (4.12).
- **Sections, top to bottom:**
  1. **Work organisations.** One field for the *main work org* (GitHub organisation login, for example the company's GitHub name) and a list for *external work orgs* (clients and others; any number). Repos owned by any of these are labelled "Work". Each external org is a row with its name and a remove button; an "Add organisation" field and button below; no external orgs shows an empty line ("No external organisations yet").
  2. **Key and sessions.** Entry to "Change key" (4.2) and a "Sign out everywhere" action with a one-line explanation ("Ends every session on every device, including this one").
  3. **Install as app.** An entry that opens the install guide (4.17).
- **States:** loading; saved (inline confirmation, no modal); saving (button busy); validation error (not a valid GitHub login: letters, digits and single hyphens, up to 39 characters; already added; empty main org if required); server error (danger banner); the remove-confirmation for an org.
- **Sample copy:** "Work organisations" / "Repos owned by these organisations are labelled Work. Use the GitHub organisation name, not the company name." / "Main work organisation" / "External work organisations".
- **Open:** whether "Add" and "Remove" save immediately or need a Save button (recommend: save immediately, with an inline "Saved" line).

### 4.2 Change key flow (new, owner only)

A three-step flow reached from Settings:
1. **Confirm.** The owner re-enters the current key (the existing password-variant Text input with show/hide). Error state: "That key didn't work. Try again." Rate-limited state ("Too many attempts. Try again in N seconds.").
2. **New key shown once.** The app has generated a long random key (about 43 characters). Show it in a mono block with a Copy button (Copy to Check for 1.5 s, like the copy-username button), a warning banner ("This key is shown once. Save it in your password manager before you leave this page."), and a required checkbox or button "I've saved the key" that enables Done. The key block must be selectable and wrap on the phone without horizontal scroll.
3. **Done.** Confirmation that this device stays signed in and other devices are signed out.
- **Open:** whether this is a page, a modal, or a sheet on the phone (recommend: a page section, not a modal, so password managers behave).

### 4.3 Profile menu and logout (replaces the Lock button)

- The header's **Lock** button goes away. The avatar becomes a button that opens a menu (desktop popover, phone sheet or popover) with: Profile, Settings (owner only), the theme toggle stays in the header, and **Log out** at the bottom, separated by a divider. Demo accounts see Profile and Log out only.
- Specify the menu's trigger (avatar, with a chevron or not), open/hover/focus/selected states, keyboard behaviour (arrow keys, Escape), and the logout row (icon `LogOut`, label "Log out"). Logout still ends the session on this device and replaces the page with `/unlock` in a full page load.
- **Open:** where "Sign out everywhere" appears (menu, Settings, or both; recommend Settings only).

### 4.4 Unlock page additions

The existing unlock screen stays. Add or decide:
- A new error state: **too many attempts** ("Too many attempts. Try again in 30 seconds." with a disabled button and countdown text; no colour-only signalling).
- A state for the **demo being turned off** (the demo username with the demo switched off must show the same generic error as a wrong key).
- **Open:** an optional helper line under the form for visitors, such as "Looking around? Use the demo login from the README." Propose it with copy, or recommend leaving the page unchanged. The page must not name accounts or reveal that "demo" exists.
- The caption "Stays unlocked on this device for 30 days." stays for the owner; demo sessions are shorter (24 hours), so propose how the caption works without revealing which account is which (for example "Stays unlocked on this device for a limited time.").

### 4.5 Demo mode: banner

- **Where:** shown on every signed-in screen when the signed-in account is the demo account, and nowhere else.
- **Behaviour:** always visible, cannot be dismissed, does not push the page in a jarring way (propose: a slim bar directly under the header, full width, on every route, including `/profile`). Sticky or scrolling with the page (propose one).
- **Content:** a short label such as "Demo mode: sample data, not a real GitHub account." Optionally a "Log out" or "About this project" link (propose).
- **Style:** within the tokens and the Banner pattern; it must be clearly different from the warning and danger banners (which mean problems) and must not use green as if it meant activity. Propose a treatment (for example neutral `surface-hover` with a `border`, an `Info`-style Lucide icon).
- Light and dark, 1280 and 390.

### 4.6 Developer badge (new, demo account only)

A small floating badge that tells a demo visitor who built the app and how to reach the developer.

- **Reference:** the developer badge on the Bristo Cafe site (https://github.com/LoveshPurswani18/Bristo-Cafe-Site, `src/components/DeveloperBadge.jsx`). Its behaviour: a round icon button fixed at the bottom right; after about 2.5 seconds a card opens above it with a label ("Portfolio Project"), a heading ("Designed & Engineered by ..."), one sentence, and a "Get in touch" button; a close control returns it to the round button. Keep that behaviour. Redesign the look with GitTrack's tokens: no raw hex, no blur, no big shadow, no hover scaling. The open card is a floating panel, so `shadow-popover` is allowed on it.
- **Closed state:** a 44px (phone) or 40px (desktop) round button, icon from Lucide (for example `Code2` or `Braces`), accessible name "Developer info", with hover, focus and pressed states.
- **Open state:** a card (desktop: about 360px wide, anchored bottom right; phone: full width minus 16px gutters, above the safe area and above the bottom nav bar), containing: a small label ("Portfolio project"), a heading ("Built by [name]"), one or two sentences about the project and how to reach the developer, and a row of **icon-only links**: GitHub, LinkedIn, and email. Each link is a 44px button with an accessible name ("GitHub profile", "LinkedIn profile", "Email the developer") and a visible tooltip or label on hover and focus. The three destinations are the developer's GitHub, LinkedIn and email (the owner keeps them locally; the design needs no URLs). No contact form. A close button.
- **Behaviour:** opens automatically once per browser session (not on every page load); never reopens after the visitor closes it in that session; Escape closes it; when closed, nothing inside it can receive keyboard focus; the open state is a non-modal dialog (it does not trap focus); respects reduced motion (no slide or scale animation, just appear).
- **Placement conflicts to resolve:** on the phone it must not cover the bottom nav bar (4.12) or the Refresh button; propose its position with and without the nav bar.
- States to show: closed, open, hover and focus on each icon, reduced motion, light and dark, desktop and phone.
- **Sample copy:** "Portfolio project" / "Built by [name]" / "GitTrack shows my GitHub activity. This demo uses sample data. Want to talk about the project or work together? Reach me here."

### 4.7 Demo mode: profile and data

- The profile page for the demo account shows a made-up developer (name, `@login`, bio, location, company, joined date, counts). Specify nothing new for layout, but confirm the ProfileCard works with a persona whose company is fictional and show the demo profile screen (both widths, both themes) with sample content: "Sam Rivera", `@samrivera-demo`, "Full-stack developer. Builds small tools and ships them.", "Remote", "Joined Mar 2021", 312 followers, 41 following, 38 public repos.
- A **"Sample data" marker** on the dashboard: the "Updated N min ago" caption becomes "Sample data" for the demo account. Propose the wording and where it sits.
- Refresh is hidden or disabled for the demo account. Propose which (recommend: hidden, with "Sample data" in its place).

### 4.8 Date picker (new, dashboard control)

- **Where:** next to the Range control in the dashboard control bar. A single date only (no from-and-to range in v3).
- **Control:** propose how it sits in the control bar at 1280 and at 390 (the bar already holds Range, Repos, TimezoneSelect and Refresh and wraps on the phone). For example a "Pick a date" ghost or secondary button with a `Calendar` icon that becomes the selected date once chosen, with a way to clear it and return to a range.
- **Calendar:** a popover on desktop and a sheet (or full-width popover) on the phone. Month grid, Monday first (to match the heatmap), month and year heading with previous/next month buttons, today marked, the selected day in `accent-subtle` with `accent-text` (colour change only), a "Today" shortcut.
- **Disabled dates:** days outside the data window (the last 364 days) and future days are not selectable; show them clearly disabled without relying on colour alone, and explain why on focus or hover ("Data is available for the last 364 days"). Month navigation stops at the window edges.
- **Keyboard and screen readers:** a grid with arrow-key navigation, Page Up/Down for months, Home/End for week start/end, Enter to select, Escape to close, focus returned to the trigger; each day has an accessible name like "Tuesday 14 October, 6 commits".
- **After selection:** the page shows that day: the stat cards, the hourly heatmap (4.9), the hourly trend chart (4.10), commits by project and pull requests for that day. Specify the dashboard title row or control bar showing the chosen date ("Tuesday 14 October 2026") and how the stat cards' comparison line reads for one day.
- States: closed, open, hover, focus, selected, disabled, no data on the chosen day (the existing empty-state pattern, worded for a day), the unavailable-date explanation.

### 4.9 Heatmap rework (changes the existing Heatmap)

**Reference:** `docs/design/inspiration/heatmap-ui/1.webp` (attach it when pasting this brief). The owner likes: large, comfortable blocks; a small card that appears over a block with a few numbers; a clearly selected block; a clean card header with a total and a change chip. What does not carry over: it is a time-of-day by weekday matrix in blue; GitTrack keeps its own green heat tokens and flat rules.

**Problems to solve:** cells are 12px on every screen (10px on the phone), so short ranges leave the card mostly empty (1W is a single column), cells cannot be tapped on a phone, and the card has spacing and alignment gaps.

**Direction (the owner's, to refine):**

1. **Responsive blocks.** The grid fills the card and the cells grow to fit the width: large blocks for Today, a picked date, 1W and 1M; as large as fits for 6M and 1Y. Shape: square with a softer corner (a "squircle"). The current cell radius is a fixed 2px; propose a radius token for the new sizes.
2. **A layout per range**, all inside the existing Activity card, with the existing heat tokens and the same legend idea:

| Range | Layout to design |
|---|---|
| Today, or a picked date | Commits by hour: 24 hourly blocks across the card, labelled by hour in the selected timezone |
| 1W | Seven large day blocks, one per day, with weekday and date |
| 1M | A calendar-style month grid (weeks as rows, weekdays as columns, Monday first) with large blocks |
| 6M and 1Y | The week-by-weekday grid, as large as fits on desktop; a phone approach is described below |

3. **The day card.** The same card on every device, opened two ways:
   - **Desktop:** appears on hover or keyboard focus as a preview, anchored next to the block like the reference (flipping at the card edges); a click or Enter pins it open, with a close (X) control.
   - **Phone and touch:** a tap opens it (there is no hover); it has the same close (X) control. Propose whether it is an anchored card or a bottom sheet on the phone so it is always readable and never cut off.
   - It closes with the X, Escape, a tap outside, or by choosing another block. The selected block has a visible selection state that is different from the existing "today" outline (the "colour change only" rule is for segmented controls; heatmap blocks may use an outline; propose it).
   - **Content for a day** (no new GitHub data is needed; all of it comes from data the app already has): the date; **commits** (count); **projects touched** (count, and the busiest one, with the Work tag if it is a work repo); **pull requests opened** that day; **pull requests merged** that day; **pull requests closed without merging** (only if more than zero); **pull requests still open at the end of that day**; optionally a line "Work N · Personal M". Show zeros plainly. Reuse the PR status dots (`pr-open`, `pr-merged`) and mono numbers. For an hourly block the card reads "14:00 to 15:00" with commits and projects. The Repos filter applies to every number.
   - Optional: a "See this day" link that selects the date in the date picker (4.8). Propose whether it exists.
4. **Phones: 6M and 1Y.** 53 columns cannot be tapped on a 390px screen. Propose an approach and say what you would avoid. The owner's lean, to evaluate: a month-by-month calendar with large blocks (seven columns fit in about 46 to 50px each at 390px, which is tappable), paged by month, plus a compact overview of the whole range; the alternative is horizontal scrolling at larger blocks starting at the latest weeks. Recommend one.
5. **Approved extra, design it as its own card (last in the design order):** a "commit rhythm" card in the style of the reference: weekday by time-of-day blocks (for example 4-hour slots) showing when commits usually happen across the selected range and timezone, with the same hover and click card. Give it a title, a caption with the total and range, and the usual states.

**Also fix** spacing and alignment gaps in the current card (the owner will send screenshots; list any inconsistencies you find).

**States for each layout:** normal, empty (the existing empty copy reworded per layout), loading skeleton in the exact shape, selected, today, keyboard focus, card open and closed. Light and dark, desktop and phone.

**Accessibility:** the grid keeps an `aria-label` and each block a name ("6 commits on Tue, 14 Oct" or "3 commits between 14:00 and 15:00"); the card is reachable and dismissible by keyboard; the content is not available only on hover.

### 4.10 Commit trend chart card (new)

- **Where:** a new card on the dashboard. Propose its position in the stack (for example between the stat cards and the Activity card, or beside it on desktop).
- **What:** an interactive line chart of commits over time for the selected range, timezone and repos filter. Points: per hour for Today or a picked date; per day for 1W, 1M and 6M; per week for 1Y (propose the grouping so the chart stays readable). The chart library is Recharts, so design with its parts in mind (axes, grid lines, line, dots, tooltip, legend).
- **Series:** All, Personal and Work follow the existing Repos filter; also design the "All" view with two lines (Personal in `series-personal`, Work in `series-work`) and a single-line view for the other two. Use the existing series tokens; line style must not rely on colour alone (propose dash patterns or direct labels).
- **Interaction:** hover and tap show the value and date/hour in a tooltip (reuse the popover/tooltip style); keyboard users can move between points; tapping a point may select that date (propose whether this exists; it links to 4.8).
- **Chrome:** card header "Commit trend" with a caption "{total} commits · {range label} · {timezone}", y-axis ticks in mono, x-axis labels in `caption`, grid lines in `border`, no gradient fills and no area fill unless it uses a flat token.
- **States:** loading skeleton in the exact shape; empty (zero commits: a flat line at 0 with the factual empty line, no hidden axis); one data point (Today before any commit); many points; tooltip open; focus; light and dark; desktop and phone.
- **Accessibility:** a text summary or table alternative for screen readers ("Peak: 14 commits on Tue 14 Oct") and no information carried by colour alone.

### 4.11 PWA: install, offline badge, offline screen

- **App icon set:** from the existing logo (`public/icon.svg`: white cells on an accent tile): 192px and 512px icons, a maskable 512px icon with safe padding, and a 180px Apple touch icon. Provide as PNGs and describe the safe zone.
- **Theme and background colours** for the app's manifest in light and dark, from the tokens (propose the two values).
- **Offline badge:** a small indicator shown on both the website and the installed app when there is no connection. Specify its look and place (for example a chip in the header or a slim bar under it), its wording ("No internet connection"), and its variant when saved data is on screen ("Offline · showing data from 14:20"). It appears and disappears without moving the page layout in a jarring way; it is announced politely to screen readers (`role="status"`); it is not colour-only. Distinguish it from the demo banner (4.5) and the warning banner so the three can appear together without confusion.
- **Offline screen:** what shows when the app is opened offline with no saved data: a centred card in the existing "No data to show" pattern ("You're offline" / "GitTrack needs a connection to load your first data. Check your connection and try again." with a secondary "Try again" button).
- **Offline with saved data:** the dashboard as normal with the badge and the "Updated" caption showing when the data was saved; Refresh disabled with an explanation.
- **Install:** no custom install prompt is planned; propose whether any in-app hint is worthwhile (recommend none).
- States and themes: offline badge (both variants), offline screen, offline with saved data, desktop and phone, light and dark.

### 4.12 Bottom navigation bar and back button (phone, installed app)

- **Where:** the phone layout under 640px, mainly in the installed app. Not shown on desktop (the header nav stays). Not shown on the unlock screen.
- **Items:** Dashboard and Profile now; Today (4.13) is added when that view exists; Settings is reached through Profile on the phone unless you recommend a fourth item. Propose the final set and order, with Lucide icons and labels.
- **Style:** flat, `bg` fill with a 1px top `border`, safe-area padding for the iPhone home indicator, 56px bar height plus safe area, selected item in `accent-text` with `accent-subtle` (colour change only), 44px touch targets, labels in `caption`/`label`. No blur, no glass (a native liquid-glass look is explicitly out of scope for v3).
- **Back button:** an installed iOS app has no browser back button. Design a back control for sub-pages (for example the Settings and Change key pages) in the header, and say which pages need it.
- **Interactions with other floating UI:** where the developer badge (4.6) and the offline badge (4.11) sit relative to this bar.
- Light and dark, 390px, with the bar over the dashboard, the profile and a long page.

### 4.13 Today view (new)

- **What:** a screen (and bottom-nav item) answering "what did I do today?": commits so far in the selected timezone, the projects touched with counts, pull requests opened and merged today, and the commit times (an hourly strip).
- **Layout:** propose one: for example a title with the date, two or three stat cards, "Projects today" list, "Pull requests today" list, and an hourly strip that reuses the hourly heatmap (4.9).
- **States:** loading skeleton; empty ("No commits today" and "No pull requests today", factual, no encouragement); with data; Work items carry the Work tag; the Repos filter applies.

### 4.14 Open pull requests view (new)

- **What:** a list of my open pull requests across repos with their state: draft, waiting for review, changes requested, approved; and a second group for pull requests waiting on me (review requested from me).
- **Rows:** reuse the PRBadge and Pull requests card row pattern: title (truncated) with the Work tag, a meta line "{repo} · opened {d MMM}", and a status badge with a word, not just a colour. Define the new badge variants (draft, review requested, changes requested, approved) using existing tokens and GitHub's own status colours where they apply.
- **Layout:** two grouped lists on one screen ("Mine" and "Waiting on me"), each with a count in mono. Phone and desktop.
- **States:** loading; empty per group ("No open pull requests"); many rows ("Show all" pattern like Commits by project).

### 4.15 Standup summary (new, small)

- **What:** a card or section (propose where: Today view or dashboard) showing a plain-text summary built from a template, for example "Today: 6 commits in 3 projects, 1 pull request opened, 1 merged.", with a **Copy** button (copy to clipboard, button turns into a Check for 1.5 s) for pasting into a standup note. A weekly variant (propose a toggle: Today or This week).
- **States:** with data; empty; copied.

### 4.16 Shared components and states these screens need

Specify each once so the screens above can share it:
- **Popover and sheet pattern** (profile menu, date picker, heatmap day detail): desktop popover vs phone bottom sheet, with open/close motion (250ms ease-out, none under reduced motion), focus handling, Escape and outside-click closing, z-index layers.
- **Inline confirmation** (for "Saved", "Copied"): a small caption line or chip, announced with `role="status"`.
- **Row with remove action** (external work orgs): hover, focus, destructive-confirmation state (propose a two-step inline confirm instead of a modal).
- **Floating action button** (the developer badge's closed state) as a reusable pattern.
- **Tooltip and tag chips** that already exist should be reused; list anything you must change.
- **Z-index layers:** header 40, popover 50, tooltip 60 exist; propose the layer for the bottom nav bar, banners that stick, the developer badge and the offline chip, and sheets.

### 4.17 Install guide (new, low priority)

An "Install as app" option for people who want GitTrack on their home screen.

- **Where:** an "Install as app" entry in Settings (4.1) that opens a full page. Propose the route and whether the page is also reachable from the profile menu (4.3).
- **The page is dynamic by device.** It detects the device and shows the matching guide first, with a visible switch between **iPhone and iPad** and **Android**, because detection can be wrong (an iPad can look like a Mac). Also a short desktop note (the install icon in the Chrome or Edge address bar).
- **iPhone and iPad guide:** open the site in Safari, tap Share, choose Add to Home Screen, tap Add, then open GitTrack from the new icon. Explain that it then opens full screen like an app.
- **Android guide:** where the browser offers a direct install prompt, a primary "Install app" button; otherwise the steps: open the browser menu, choose Install app or Add to Home screen, confirm.
- **Steps:** numbered, short sentences, each with a simple flat illustration or annotated diagram (tokens only, no photos of real devices needed); one `h1`; copy in the product voice (facts, no emoji, no exclamation marks).
- **States:** the iPhone and iPad guide; the Android guide with the direct install button; the Android guide without it; "Already installed" (when the page is opened from the installed app); "Open this page in Safari (or Chrome) to install" for browsers that cannot install; a desktop note.
- Light and dark, 1280 and 390.
- **Decided:** the demo account sees this page too.
- **Open:** illustration style for the steps. The owner's lean: flat, simple diagrams drawn with the app's own tokens (a plain phone outline, the one control that matters highlighted in the accent colour, numbered markers), as inline SVGs that work in light and dark. Propose this or a stronger alternative and say why.

### 4.18 Later (do not design now; for context only)

- The profile README overlay (rendering the developer's GitHub profile README inside the app) will need Markdown typography styles. It is last priority and not part of the first v3 releases.
- A native "liquid glass" look for the bottom bar is parked.

## 5. Order I would design in

1. Settings, Change key, profile menu (4.1 to 4.3): they unblock the first build phases.
2. Demo banner, developer badge, demo profile and data marker (4.5 to 4.7).
3. Heatmap layouts, date picker, trend chart (4.8 to 4.10).
4. PWA pieces and the bottom nav bar (4.11, 4.12).
5. Today, open pull requests, summary (4.13 to 4.15).
6. Install guide (4.17), the lowest priority.

Where several screens share a component (4.16), settle the shared component first.

## 6. Inputs I will add

- Reference designs for the heatmap: `docs/design/inspiration/heatmap-ui/` (one image so far, `1.webp`; more may follow) and screenshots of the current heatmap.
- The GitHub, LinkedIn and email destinations for the developer badge (kept locally; icons only).
- `docs/proposals/demo-mode.md`: the demo account, the sample persona and the sample repositories, so the demo screens use believable made-up names.
