# GitTrack v3 · design notes (all batches, 1 to 5, with the 29 Nov update merged)

Covers: elevation (option B), Settings (4.1), Change key (4.2), profile menu (4.3), demo banner (4.5), developer badge (4.6), demo profile and data (4.7), date picker (4.8), heatmap rework (4.9), commit trend chart (4.10), PWA pieces (4.11), the bottom nav with back button (4.12), the Today view (4.13), open pull requests (4.14) and the standup summary (4.15). These notes go into `DESIGN.md` §3 and §6–9. This file replaces the batch 1 notes. Batch 1 itself is unchanged except for the level 1 shadow on cards and the 250 ms overlay timing.

Canvas: page **v3** has the boards `Settings`, `ChangeKey`, `ProfileMenu`, `DemoDashboard`, `DemoProfile`, `DevBadge`, `Heatmap`, `DatePicker`, `TrendChart`, `AppIcons`, `Offline`, `BottomNav`, `Today` and `PullRequests`. The app icon PNGs are in `icons/`. Each board has a state switcher, which is hidden in the exports.

PNG names follow the brief: `<screen>[-state]-<desktop|mobile>-<theme>.png`.
- When there is no state suffix, the PNG shows the default state.
- The mobile demo screens, and the mobile screens with an open sheet, are cropped to one phone screen (390×844) so the floating badge and the bottom nav sit where they would on a real phone. `demo-dashboard-full-mobile-*`, `today-*-full-mobile-*` and `pull-requests-*-full-mobile-*` show the whole page.

---

## 0. Elevation (decided: option B)

This replaces "Flat… `shadow-popover` is the only shadow" in `DESIGN.md` §1 rule 3 and in §3.4.

| Level | What | Light | Dark |
|---|---|---|---|
| 0 · Page | Page background, header, banners, list rows, controls, the docked bottom nav | No shadow | No shadow |
| 1 · Card | StatCard, Heatmap card, PR card, ProjectList card, ProfileCard, Settings cards, the Change key card | `surface` + 1px `border` + `shadow-raised` | `surface` + 1px `border`, no shadow (the card is already lighter than the `bg` page) |
| 2 · Floating | Popover, tooltip, profile sheet, developer badge (button and card), heatmap day card, offline chip tooltip | `shadow-popover` | `shadow-popover` |
| Pressed | Buttons and tappable tiles while pressed | Moves down 1px; a level 2 item drops to `shadow-raised` | Moves down 1px |

Rules:
- Use one level per element. Never stack two shadows.
- Selected segments still change colour only: no shadow, border or underline.
- Still not allowed: blur, gradients, glass, 3D tilt, hover lift, hover scaling.
- The press feedback is a 1px move with no timing curve. It is turned off under reduced motion.
- Banners stay at level 0. The one exception: the demo banner gets `shadow-raised` (light only) once it is stuck to the top of the screen, so the content scrolling under it reads as underneath.

Review checklist change (§9): "no `shadow-*` outside `tokens.css`" becomes "only `shadow-raised` on level 1 cards and `shadow-popover` on level 2 layers".

---

# Batch 1

## 1.0 Changes to existing components

- **AppHeader:** the Lock button is removed. Logging out moves into the profile menu.
  - The avatar becomes the menu trigger: **AvatarMenuButton**.
  - Desktop: a 28px initial circle plus a ChevronDown, in a 32px pill.
  - Phone: a 44px hit area with a 28px circle and no chevron.
- **Unlock caption (4.4, decided):** the caption is "Stays unlocked on this device until you log out." The rest of the unlock page is unchanged. The too-many-attempts state comes in a later batch.

---

## 1.1 SettingsPage (route `/settings`, owner only)

**Layout**
- Uses the AppHeader and `main` (max 1024; padding 40/24/48, or 24/16/40 on phones).
- Title: "Settings" (24/32, semibold). Subtitle: "Work labels, your access key and your sessions." (text-secondary).
- Cards: max 720px wide, `surface`, `border`, radius-md (10), `shadow-raised` (level 1), padding 24 (16 on phones), 24px gap between cards.
- The demo account never reaches this page: the server returns a redirect to `/`. The menu item is also hidden.

### 1.1a WorkOrgsCard
- **Heading and description:** heading "Work organisations". Description: "Repos owned by these organisations are labelled Work. Use the GitHub organisation name, not the company name."
- **Main work organisation:**
  - A text input (44px) with a secondary "Save" button beside it.
  - On phones, Save stacks under the input at full width.
  - Save stays disabled until the value changes.
  - Helper text: "Your employer's GitHub organisation. Save is enabled when you change it."
- **External work organisations:**
  - Caption: "Clients and other organisations you do work for."
  - Shown as a list of **OrgRow**s, followed by the add form.
- **Add organisation:**
  - Input placeholder: "GitHub organisation name". Next to it is a secondary "Add" button with a Plus icon.
  - Enter submits.
  - The input is `aria-describedby` the helper line or the error line.
- **Validation (client and server):**
  - Rule: `^[a-z\d](?:[a-z\d]|-(?=[a-z\d])){0,38}$`, case-insensitive.
  - Error copy: "Use letters, digits and single hyphens, up to 39 characters." Shown in `danger`, with a CircleAlert icon. The input gets `aria-invalid="true"` and a `danger` border.
  - Duplicate entry: "[org] is already on the list."
- **Saving:** changes save immediately (decided). On success, an inline status appears under the form, in `accent-text` with a CircleCheck icon and `role="status"`: "Saved. Repos owned by [org] are now labelled Work." It clears after 4 s or on the next edit.
- **Empty state:** "No external organisations yet." (text-muted), shown in place of the list.

### 1.1b OrgRow
- Height 52, with a 1px `border` divider between rows.
- Building2 icon (16, text-muted), then the name (text-primary, Geist sans), then a 44×44 ghost icon button with a Trash2 icon and `aria-label="Remove [org]"`.
- **Inline confirm (no modal):** the row swaps in place for a confirm row.
  - Text: "Remove **[org]**? Its repos will no longer be labelled Work."
  - Buttons: ghost "Cancel" and a danger-text secondary "Remove".
  - Focus moves to Cancel. Esc cancels and returns focus to the trash button.

### 1.1c KeySessionsCard
- Heading: "Key and sessions". Contains two **SettingRow**s: a label and description on the left, an action on the right. On phones the action stacks under the text at full width.
- **Access key row:**
  - Description: "Replace the key you use to unlock GitTrack. Other devices are signed out."
  - Action: a secondary "Change key" button with a KeyRound icon. It links to `/settings/key`.
- **Sign out everywhere row:**
  - Description: "Ends every session on every device, including this one."
  - Action: a secondary button with `danger` text and a LogOut icon.
- **InlineConfirm (danger):**
  - Box: `danger` border, `danger-subtle` fill, radius-md, padding 12/16.
  - Text: "Sign out every device now? You'll need the key again on this one too."
  - Buttons: Cancel, and "Sign out everywhere" (danger text).
  - After confirming, the app goes to `/unlock`.

### 1.1d States
| State | What shows |
|---|---|
| default | Data loaded; the add input has focus |
| saved | The inline success status |
| invalid | The add input shows the error |
| remove | One OrgRow shows the inline confirm |
| empty | No external organisations |
| signout | The sign-out confirm is open |
| loading | Two skeleton cards (`surface-hover` blocks, no shimmer) with `aria-busy` (the App card shows in every other state, 1.1e) |
| error | A danger banner above the cards: "Your change wasn't saved" / "GitTrack couldn't reach its settings store. Try again in a moment." The form keeps what the user typed. |

### 1.1e AppCard
- The third card, under "Key and sessions" (brief 4.1, section 3). Same card and SettingRow pattern as the other two.
- Heading: "App".
- Row:
  - Label: "Install as app".
  - Description: "Add GitTrack to your home screen or Dock so it opens like an app."
  - Action: a secondary button "Install as app" with the Download icon (`text-muted`). It's a link to the install guide page. On phones it goes full width under the text.
- It shows in every Settings state except loading, which keeps its two skeleton cards.
- `install-guide-settings-entry-*` is now exported from this board, so it matches the main Settings design exactly:
  - The main org input with Save.
  - External org rows with remove buttons and the Add field.
  - The sign-out description "Ends every session on every device, including this one."

---

## 1.2 ChangeKeyPage (route `/settings/key`, owner only)

**Layout**
- A back link, "‹ Settings" (text-secondary, 32px tall; 44px on phones).
- Title: "Change key". Subtitle: "The new key replaces the old one on every device."
- One card (level 1, `shadow-raised`): max 480 wide, padding 24 (16 on phones), 20px gap.

**StepIndicator**
- An `ol` with three equal columns. Each column has a 4px bar plus a 12/16 label ("1. Confirm", "2. Save new key", "3. Done").
- Bar colours: current and past steps use `accent`; future steps use `border`.
- Label colours: the current label is text-primary/500 and carries `aria-current="step"`. The others are text-muted.

### Step 1: Confirm
- Heading: "Confirm your current key". Line: "Enter the key you use now."
- **Username field:** read-only, `autocomplete="username"`, with a `surface-hover` fill. It is there so password managers match the right entry.
- **Current key field:** a password input (`autocomplete="current-password"`). A 36px show/hide icon button sits inside it (Eye/EyeOff, with `aria-pressed`).
- **Continue:** primary, full width, 44px.
- **Wrong key:**
  - The input gets a `danger` border and `aria-invalid`.
  - Message (role alert): "That key didn't work. Try again." with a CircleAlert icon.
  - The field is cleared and gets focus again.
- **Too many attempts:**
  - Message (role status): "Too many attempts. Try again in **24** seconds." in `warning`, with a Clock icon. The number is mono and tabular.
  - Continue gets `aria-disabled` and 50% opacity.
  - The countdown updates once a second. Screen readers hear it only at the start and when it ends.

### Step 2: Save new key
- Heading: "Save your new key". Line: "GitTrack made a new random key for you."
- **Warning banner:**
  - Style: `warning` border, `warning-subtle` fill, TriangleAlert icon.
  - Text: "**Shown once** Save it in your password manager before you leave this page. GitTrack can't show it again."
- **KeyReveal:**
  - Label: "New access key".
  - The key is a 43-character base64url string in **Geist Mono**, 14/22, on a `bg` fill with a border and radius 6. It uses `word-break: break-all` and `user-select: all`.
  - Exception to "mono is for numbers only": secret values are mono so look-alike characters (0/O, l/1) are easy to tell apart.
- **CopyButton:**
  - Normal: secondary, 44px, Copy icon, "Copy key".
  - After a click it shows Check and "Copied" in `accent-text` for 1.5 s, then returns to normal.
  - Announced through an `aria-live="polite"` region.
- **Confirm checkbox:**
  - Text: "I've saved the key in my password manager". 20px box, 44px row.
  - Checked: `accent` fill with an `on-accent` Check icon.
- **Done:** primary, disabled (`aria-disabled`, 50% opacity) until the box is checked.
- **Leaving the page:**
  - The page has a hidden form with `autocomplete="username"` and `autocomplete="new-password"` holding the new key, so password managers offer to update the saved entry.
  - `beforeunload` warns while the box is unchecked.
- The new key is already active as soon as step 2 shows. The server swaps the hash when it generates the key. The checkbox is a safety step only; it doesn't commit anything.

### Step 3: Done
- CircleCheck icon (20, accent-text) and the heading "Key changed".
- Line: "This device stays signed in. Every other device has been signed out and needs the new key."
- A secondary "Back to settings" button (full width on phones).
- Focus moves to the heading.

### States on the board
confirm · wrong · limited · newkey · copied · done

---

## 1.3 ProfileMenu (desktop popover) and ProfileSheet (phone)

**Trigger (AvatarMenuButton)**
- Attributes: `aria-haspopup="menu"`, `aria-expanded`. Label: "Account menu, [name]".
- When the menu is open, the trigger gets a `surface-hover` fill.

### Desktop popover
- Size and style: 240 wide, `surface`, `border`, radius-md, `shadow-popover`, z-index 50.
- Position: under the trigger, aligned right, 4px gap.
- **Header block:**
  - 36px initial avatar.
  - Name (semibold, ellipsis if long) and `@handle` in Geist Mono 13/18, text-muted.
  - Padding 12; `border` divider underneath.
- **Items** (`role="menuitem"`, links):
  - 36px tall, padding 0 12, radius 6, 16px icon in text-muted, text 14/500.
  - Order: Profile (User), Settings (Settings icon), a divider, Log out (LogOut).
  - The demo account shows only Profile and Log out.
- **Current page:**
  - Fill `accent-subtle`, text and icon `accent-text`.
  - `aria-current="page"`.
  - Colour only, no border (follows the "selected" rule).
- **Hover:** `surface-hover` fill.
- **Keyboard focus:** `surface-hover` fill plus a 2px `focus-ring` outline, inset by 2px.
- **Keyboard behaviour:**
  - Enter, Space or ArrowDown on the trigger opens the menu and focuses the first item.
  - Arrow keys move between items. Home and End jump to the first and last item.
  - Esc closes the menu and returns focus to the trigger. Tab closes it and moves on.
  - A click outside closes it.
- **Motion:** opacity 0→1 and translateY(-4px)→0, `duration-overlay` (250 ms) ease-out; closing uses `duration-exit` (150 ms). With reduced motion there is no animation.

### Phone sheet
- Opens from the 44px avatar button.
- **Scrim:** `scrim` token, full screen, z-index 45. Tapping it closes the sheet.
- **Sheet:**
  - Fixed to the bottom, `surface`, top border, radius 10 on the top corners, `shadow-popover`, z-index 50.
  - Bottom padding: `16px + env(safe-area-inset-bottom)`.
  - `role="dialog"`, `aria-modal`, label "Account". Focus is trapped inside.
- **Grabber:** 32×4, `control-border`, decorative only.
- **Header:** 40px avatar, name 16/24 semibold, @handle mono, and a 44px close button (X).
- **Items:** 48px tall, 15/500 text. Same order and states as the popover.
- **Motion:** translateY(100%)→0, `duration-overlay` (250 ms) ease-out; the scrim fades over the same time; closing uses `duration-exit` (150 ms). Drag down to close is optional. With reduced motion the sheet just appears.

### States on the board
closed · open · open on Profile · keyboard focus · demo account (Sam Rivera, @samrivera-demo)

---

## 1.4 Shared patterns added (for §6)
| Component | Use |
|---|---|
| **InlineConfirm** | Two-step destructive actions inside the page (remove org, sign out everywhere). Never a modal on desktop. |
| **SettingRow** | Label + description + one action. Stacks on phones. |
| **StatusLine** | Inline success (`accent-text` + CircleCheck) or error (`danger` + CircleAlert) under a form, with `role="status"` or `role="alert"`. |
| **KeyReveal + CopyButton** | Shows a secret once and copies it. |
| **Popover / Sheet** | A floating surface (level 2). The phone version is a bottom sheet with a scrim. Opens over `duration-overlay` (250 ms), closes over `duration-exit` (150 ms). Esc and an outside click or tap close it. |

---

# Batch 2

## 2.1 DemoBanner (every signed-in screen, demo account only)

**Placement**
- Directly under the AppHeader, full width. Content is aligned to the 1024 column (24px gutters, 16 on phones).
- `position: sticky; top: 0`. The header scrolls away as it does today; the banner stays pinned to the top of the screen.
- `z-banner` 30: under the header (40) and every floating layer.
- Rendered by the `(app)` layout from the session role, so it reaches every route, `/profile` included. It never appears on the unlock page.

**Style**
- Min height 40px. Fill `surface-hover`, 1px `border` on the bottom. No rounded corners: it's a full-width bar, unlike the in-content Banner.
- Info icon (16, `text-muted`), 8px gap.
- Text is 13/18 `text-secondary`; the lead word is `text-primary`/500.
- It's neutral on purpose: no green (green means activity) and no amber or red (those mean a problem).
- Once stuck at the top: `shadow-raised` in light, nothing in dark (see §0).

**Copy**
- Desktop: "**Demo mode:** sample data, not a real GitHub account."
- Phone (≤640px): "**Demo:** sample data, not a real account." This keeps it to one line at 390.
- Right side: a "Log out" link, 13/500 `text-primary`, underlined with a 3px offset. It's 32px tall, 44px on phones. It ends the demo session and goes to `/unlock`.

**Accessibility**
- `role="region"` with `aria-label="Demo mode"`. It's announced once as a landmark, not as a live alert.
- It can't be dismissed, so it has no close button.
- Contrast: `text-secondary` on `surface-hover` is 6.9:1 light and 9.9:1 dark.

**Motion:** none.

**States on the board:** default (under the header) · scrolled (stuck to the top with `shadow-raised`).

## 2.2 Sample data marker (dashboard, demo account)

- Replaces the "Updated N min ago" caption, in the same place: the right end of the title row. On phones it sits under the subtitle.
- It's a chip in the existing Badge style:
  - Size: 24px tall, 8px padding, radius-sm.
  - Colours: 1px `border`, `bg` fill, 12/16 `text-secondary`.
  - Icon: FlaskConical, 14px, `text-muted`.
- Copy: "Sample data".
- The **Refresh button is hidden** for the demo account (decided), and the server refuses a refresh too. The timezone select moves to the end of the controls row.
- On the demo profile, the footer caption becomes "Sample profile for the demo. There is no GitHub account behind it."

## 2.3 DeveloperBadge (demo account only)

A floating action button that opens a non-modal card.

### Closed: DevBadgeButton (reusable FloatingActionButton pattern)
- **Size:** 40px round on desktop, 44px on phones.
- **Style:** `surface` fill, 1px `control-border` (3:1 against the page), `shadow-popover` (level 2). Icon: Code2/CodeXml, 16px, `text-primary`.
- **Name:** `aria-label="Developer info"`, `aria-expanded="false"`, `aria-controls` pointing at the card.
- **States:**
  - Hover: `surface-hover` fill.
  - Keyboard focus: 2px `focus-ring` with a 2px offset.
  - Pressed: moves down 1px and drops to `shadow-raised`.
  - No hover scaling.
- **Position:**

  | Case | Position |
  |---|---|
  | Desktop | `right: 24px; bottom: 24px` |
  | Phone, no bottom nav | `right: 16px; bottom: 16px + safe-area` |
  | Phone, with the bottom nav (installed app) | `right: 16px; bottom: 56px + 16px + safe-area` (sits above the nav, never on it) |

- **Layer:** `z-fab` 42, above the header and bottom nav and below the scrim (45), popovers (50) and tooltips (60). An open profile sheet covers it.
- **Refresh conflict:** none. Refresh is hidden for the demo account, and the badge only exists for the demo account.

### Open: DevBadgeCard
- **Size and place:**
  - Desktop: 360px wide, anchored at the button's bottom-right corner. It replaces the button while open.
  - Phone: full width minus 16px gutters on each side, at the same bottom offset as the button, so it stays above the safe area and the nav.
- **Style:** `surface`, 1px `border`, radius-md, `shadow-popover`, padding 20, 12px gap.
- **Content, top to bottom:**
  1. A row with a Code2 icon and "Portfolio project" (12/16, 500, `text-muted`), plus a close button (X). The close button is 32px on desktop and 44px on phones, with `aria-label="Close developer info"`.
  2. Heading "Built by Lovesh Purswani" (16/24, 600, `text-primary`). It's the dialog's `aria-labelledby`.
  3. Body (14/20, `text-secondary`): "GitTrack shows my GitHub activity. This demo uses sample data. Want to talk about the project or work together? Reach me here."
  4. Links: three 44×44 icon-only links with 8px gaps.
     - Style: 1px `control-border`, radius-sm, `bg` fill, icon in `text-primary`.
     - GitHub, with `aria-label="GitHub profile"`.
     - LinkedIn, with `aria-label="LinkedIn profile"`.
     - Email (Mail icon, a `mailto:` link), with `aria-label="Email the developer"`.
     - GitHub and LinkedIn open in a new tab with `rel="noopener"`.
- **Link labels (replace the tooltips, 29 Nov update):**
  - Hovering or focusing a link shows its name as a visible label in the same row, to the right of the three buttons.
  - Style: `caption` 12/16, 500, `text-secondary`, 4px left padding, one line with an ellipsis.
  - Nothing floats over the card, so the paragraph is never covered.
  - The label is `aria-hidden`, because each link already has the same accessible name ("GitHub profile", "LinkedIn profile", "Email the developer").
  - With no hover or focus the label area is empty, so the row doesn't move.
- **Brand icons (decided 29 Nov 2026):**
  - The installed `lucide-react` (1.56.0) ships no GitHub or LinkedIn icons, so both are inline SVG at 16px, `fill="currentColor"`, `aria-hidden="true"`, no dependency. Email stays Lucide `Mail` (16px, stroke 1.5).
  - The filled marks sit next to the stroked Mail icon at the same size. That is expected: brand marks are filled.
  - GitHub: the Simple Icons path (CC0), checked against `simple-icons` 16.39.0.
  - LinkedIn: `simple-icons` no longer includes it, so the Bootstrap Icons 1.13.2 mark is used (MIT licence, viewBox `0 0 16 16`). Keep the licence line in a comment next to the SVG.

```html
<!-- GitHub (Simple Icons, CC0) -->
<svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>

<!-- LinkedIn (Bootstrap Icons 1.13.2, MIT, Copyright (c) 2019-2024 The Bootstrap Authors) -->
<svg viewBox="0 0 16 16" width="16" height="16" fill="currentColor" aria-hidden="true"><path d="M0 1.146C0 .513.526 0 1.175 0h13.65C15.474 0 16 .513 16 1.146v13.708c0 .633-.526 1.146-1.175 1.146H1.175C.526 16 0 15.487 0 14.854zm4.943 12.248V6.169H2.542v7.225zm-1.2-8.212c.837 0 1.358-.554 1.358-1.248-.015-.709-.52-1.248-1.342-1.248S2.4 3.226 2.4 3.934c0 .694.521 1.248 1.327 1.248zm4.908 8.212V9.359c0-.216.016-.432.08-.586.173-.431.568-.878 1.232-.878.869 0 1.216.662 1.216 1.634v3.865h2.401V9.25c0-2.22-1.184-3.252-2.764-3.252-1.274 0-1.845.7-2.165 1.193v.025h-.016l.016-.025V6.169h-2.4c.03.678 0 7.225 0 7.225z"/></svg>
```

### Behaviour
- Auto-opens 2.5 s after the first page load in a browser session. A `sessionStorage` flag (`gt-badge-seen`) is set when it opens.
- Once the visitor closes it, it never opens on its own again in that session. A click on the button opens it again.
- It's a non-modal dialog: `role="dialog"` with `aria-modal="false"` and no focus trap.
  - Auto-open doesn't move focus, so a keyboard user isn't pulled away from their place.
  - Opening it from the button moves focus to the close button.
- Esc closes it from anywhere inside the card. Closing returns focus to the round button.
- While closed, the card isn't in the DOM (or carries `inert`), so nothing inside it can take focus.
- It doesn't close on an outside click. It's informational, and a stray tap shouldn't end it.

### Motion
| Moment | Motion |
|---|---|
| Open | Opacity 0→1 and translateY(8px)→0, `duration-overlay` (250 ms) ease-out |
| Close | Opacity to 0, `duration-exit` (150 ms); the button appears where the card was |
| Reduced motion | No fade or movement; the card and button just appear and disappear |

### States on the boards
- `DevBadge` component sheet:
  - Closed button: default, hover, focus, pressed (40 and 44).
  - Open card: default, plus hover and keyboard focus for each of GitHub, LinkedIn and Email.
  - A motion table.
- In context:
  - `DemoDashboard`: closed, open, phone with nav, phone with nav and card open.
  - `DemoProfile`: closed, open, phone with nav.
- The bottom nav in those screens is a preview from the decided order (Dashboard · Today · Pull requests · Profile). Batch 4 specifies it fully.

## 2.4 Demo profile (4.7)

- **ProfileCard works unchanged with a fictional persona:**
  - Avatar: the initial "S".
  - Name "Sam Rivera", `@samrivera-demo` in mono.
  - Bio "Full-stack developer. Builds small tools and ships them."
  - Meta: Remote · Northwind Labs · Joined Mar 2021.
  - Counts: 312 followers, 41 following, 38 public repos.
- **One change:** the demo hides "View on GitHub", because no account exists behind it and the link would 404.
  - Card spacing: the 16px gap under the counts stays.
  - The owner's profile is unchanged.
- **Demo dashboard sample content** (all made up and matching `demo-mode.md`):
  - Repos: `northwind-labs/billing-service`, `web-dashboard` and `design-tokens` (Work), and `samrivera-demo/pixel-garden`, `notes-api`, `tiny-router`, `weather-cli` and `dotfiles`.
  - Stats: streak 11 (longest 27); 730 commits over 6M (a different pattern from the owner's sample).
  - Pull requests: 4 open, 21 merged, 29 opened. Titles include "Add retry to invoice export" and "Fix timezone drift in weekly report".
  - Timezone: America/New_York, so the late-night grouping works for a visitor anywhere.
  - The demo dashboard uses the assembled layout (section 6): the new Activity card (6M week grid on desktop, the paged month calendar on phones), the Commit trend card, Pull requests, Commits by project and the developer badge. The old 12px heatmap is gone from every `demo-dashboard-*` PNG. On phones the bottom nav shows on every signed-in page, so `demo-dashboard-mobile-*` and `demo-dashboard-withnav-mobile-*` are the same screen; both names are kept.

### Draft PR status (new, needed by the demo data)
- The PR list shows "draft" with a hollow dot: 8px, a 1.5px `text-muted` ring, no fill.
- Status is never shown by colour alone: the word "draft" always shows.
- A "closed" status would use a `text-muted` filled dot with the word "closed". No red, because closed isn't an error. Please confirm before I use it in batch 5's Open pull requests view.

---

# Batch 3

Boards: `Heatmap`, `DatePicker`, `TrendChart`. The sample data is the owner's view with made-up work repo names (`[work repo A]`, `[work repo B]`). "Today" is Sunday 29 November 2026 in Asia/Kolkata.

## 3.1 Heatmap rework (4.9)

### Problems found in the current card (from your screenshots)
1. The grid is fixed at 12px cells and pinned to the left. In 6M the right ~55% of the card is empty, 1M uses a strip about 70px wide, 1W is a single column, and Today is one cell floating in an empty card.
2. There are no weekday or month labels, so a block can only be read through the hover tooltip.
3. The first week of a range sticks out as a partial column (1Y starts with one cell at the bottom left), so the left edge looks ragged.
4. The "today" outline sits 1px outside the cell, so it touches its neighbours and looks bigger than the grid.
5. The legend swatches (10px) don't match the cells (12px).
6. The tooltip ("8 commits · Tue, 6 Oct") covers the card's header caption and can't be opened by tapping.
7. In the title row, "Updated N ago" sits on the subtitle's baseline only on some widths. On narrower widths it drops lower than the subtitle.
8. A Range segment keeps its focus ring after a mouse click (1Y in one screenshot). Use `:focus-visible` only.
9. The card's height stays the same whatever the range, so short ranges leave a large empty area under the blocks.

### The new card (all ranges)
- **Header:**
  - "Activity" (`heading`), with the range total underneath in `metric-lg` mono and the word "commits" in `text-muted`.
  - Next to the total, a change chip like the reference:
    - Up: `accent-subtle`/`accent-text` with a TrendingUp icon.
    - Down: `surface-hover`/`text-secondary` with TrendingDown. Down is never red, because fewer commits isn't an error.
  - Chip copy:
    - Today: "+5 vs yesterday", an absolute number.
    - 1W/1M/6M/1Y: "+16% vs previous 6 months".
    - When the previous period is zero, the chip shows "+N" and no percentage.
  - Right side: the caption "{range label} · {timezone}".
- **Body:** a layout per range (below). The blocks fill the card width; the card's height follows its content.
- **Footer:**
  - "Levels are quartiles of your active days in this range." Desktop only; for Today it reads "…of today's active hours."
  - The legend, with 12px swatches and `radius-block-sm`.
- **Padding:** 24px on desktop, 16 on phones. 20px gaps between header, body and footer (16 on phones).

### Block states (every layout)
| State | Treatment |
|---|---|
| Level 0–4 | `heat-0`…`heat-4` |
| Outside the range or in the future | Transparent, 1px dashed `border`, numbers in `text-muted`. It reads as "no data", not as zero |
| Today / current hour | 1.5px `control-border` outline, 1px offset. This replaces the old `text-primary` outline so it differs from "selected". The label above or below also says "Today", or shows the hour in `text-primary`/500 |
| Hover (desktop) | Opens the preview card. The block itself doesn't change, so data never animates |
| Selected (card pinned) | 2px `text-primary` outline, 2px offset |
| Keyboard focus | 2px `focus-ring` outline, 2px offset. Focus and selection are different colours (green vs ink) |

**Numbers inside blocks** (1W, and the 1M desktop calendar) use the new `heat-ink-N` colour for that level. All pairs pass 4.5:1 (§ New tokens).

### Layouts
| Range | Desktop (1280) | Phone (390) |
|---|---|---|
| Today / picked date | 24 hourly blocks in one row (about 33px each, 6px gap, `radius-block`), the hour in mono 12 under each one. Hours after the current hour are dashed | 4 rows × 6 blocks (about 47px), the hour under each one, 12px row gap |
| 1W | 7 columns. Weekday (label 13/500) and date (caption) above a 96px-tall block with the count in `metric` mono, `radius-block-lg` | A list of 7 rows, each a full-width 56px button: a 44px block with the count, then weekday and date, then a chevron. The whole row is the tap target |
| 1M | Calendar of 7 columns × 5–6 week rows, Monday first. Each block is 64px tall, with the day number at the top left (mono 12) and the count at the bottom right (mono 13). Days before the range are dashed. The 1st of a month reads "1 Nov" | The same calendar with square blocks (about 44px) showing only the day number. The count is in the block's name and in the day card |
| 6M | Week × weekday grid that fills the width: 26–27 columns, cells about 29px, 4px gap, `radius-block`. "Mon / Wed / Fri" labels in a 32px left column, month labels above | **Paged month calendar** (below) |
| 1Y | The same grid with 53 columns; cells about 14px, 3px gap, `radius-block-sm`. This is the largest that fits at 1280 | **Paged month calendar** (below) |

**Phone 6M and 1Y (decided):** a paged month calendar plus a month strip.
- **Pager:** previous and next buttons (44px, outlined); "November 2026" with the month total under it. Next is disabled on the latest month, and Previous is disabled on the earliest month in the range.
- **Calendar:** the 1M phone calendar for that month, with 44px blocks.
- **Month strip:** "Last 12 months · tap a month". Six tiles per row, each a 20px bar coloured by that month's quartile, with the month name under it. The current month gets the 2px `text-primary` outline and `aria-current="date"`.
- **Not recommended:** horizontal scrolling through 53 columns. It hides most of the year, fights the page's vertical scroll, and swipes are hard to find.

### Day card
- Desktop: one card, anchored next to the block and flipping at the card's edges.
  - Hover or keyboard focus shows a preview with no X and the line "Click or press Enter to pin."
  - A click or Enter pins it and adds the X.
- Phone: a bottom sheet (decided) with a scrim and the same content. Close is 44px.
- **Size and style:** 272px wide, `surface`, `border`, radius-md, `shadow-popover` (level 2), padding 16, 12px gap. Layer: `z-popover` 50, or the sheet layers on phones.
- **Content for a day:**
  1. Date ("Thursday 19 November") and the timezone (caption).
  2. Commits in `metric-lg`.
  3. Rows (13/18; labels `text-secondary`, numbers mono):
     - Projects touched.
     - Busiest project, on its own full-width line with the Work tag if it's a work repo.
     - Pull requests opened.
     - Pull requests merged, with the `pr-merged` dot.
     - Closed without merging, only when more than zero.
     - Still open at end of day, with the `pr-open` dot.
  4. Divider, then "Work 6 · Personal 3" (caption).
  5. "See this day →" link (decided). It picks the date in the date picker.
- **Hourly card:**
  - Title "14:00 to 15:00" with "Sunday 29 November · Asia/Kolkata" under it.
  - Commits, projects touched and busiest project.
  - No PR rows, and no "See this day" link because you're already on that day.
- **Closing:** X, Escape, an outside click or tap, or choosing another block. Focus goes back to the block.
- The Repos filter applies to every number.

### Optional: Commit rhythm card (for you to decide)
- A separate card under Activity. Rows are weekdays and columns are six 4-hour slots (00, 04 … 20), with 40px-tall blocks and the same heat levels, legend and day card.
- The card reads like "Tuesdays, 20:00 to 24:00 · 14 commits", with projects and busiest project.
- On the phone it fits as is: 6 columns of about 44px.
- I'd add it after the core heatmap ships. It needs no new data.

### Other states
- **Empty:** the layout stays visible with level 0 blocks (and 0 counts in 1W). Underneath it, the existing copy reworded per range:
  - 1W: "No commits in the last 7 days" / "Try a longer range, like 6 months."
  - Picked day: "No commits on Sunday 15 November" / "Pick another day, or clear the date to go back to 1M."
- **Loading:** a skeleton in the exact shape of the layout. On the board: header bars plus a 7 × 5 grid of 64px blocks for 1M, with the soft pulse (off under reduced motion).

### Accessibility
- **Grid:**
  - The grid has `role="grid"` and an `aria-label` ("Commits per day, last 6 months").
  - Each block is a button named like "9 commits on Thu, 19 Nov", "2 commits between 14:00 and 15:00", "Thu, 29 Oct, outside this range" or "No data yet for 17:00 to 18:00".
- **Keys:**
  - Arrow keys move by day: left/right go to the previous or next day; up/down go to the same weekday in the previous or next week. In the 6M/1Y grid that means next column = next week.
  - Home and End go to the start and end of the week (1M) or the row (1Y).
  - Enter pins the card and Escape closes it.
- The card is never hover-only: tapping or Enter opens the same card.

## 3.2 Date picker (4.8)

### Trigger in the control bar
- **Desktop order:** Range · **Pick a date** · Repos · (spacer) · Timezone · Refresh. On phones it wraps to: Range / Pick a date + Repos / Timezone + Refresh.
- **Closed:**
  - A secondary button (32px, 44 on phones) with a Calendar icon (`text-muted`) and "Pick a date".
  - `aria-haspopup="dialog"` and `aria-expanded`.
  - While open, the trigger gets a `surface-hover` fill.
- **Date chosen:**
  - The trigger becomes a split chip: `accent-subtle` fill, 1px `accent-text` border, `accent-text` text.
  - Left part: Calendar icon plus "Thu 19 Nov 2026". It reopens the calendar and is named "Change date, Thursday 19 November 2026 selected".
  - Right part: a 32px X named "Clear date and go back to 1M".
  - No Range segment is pressed while a date is chosen. Clearing it brings back the range used before.

### Calendar
- **Desktop:** a popover (304px, padding 12, `surface`, `border`, radius-md, `shadow-popover`, z 50), 8px under the trigger.
- **Phone:** a bottom sheet with "Pick a date", a 44px close button, 44px month buttons and 44px day cells.
- **Header:**
  - Previous and next month buttons (32px outlined) around "November 2026" (14/600, `aria-live="polite"`).
  - Next is disabled on the current month, and Previous on the earliest month (November 2025). Disabled buttons show at 40% opacity and get `aria-disabled`.
- **Grid:**
  - Monday first. Weekday initials in caption `text-muted`; days 40px tall (44 on phones) with 2px gaps.
  - Each day: the number in mono 13. Under it, a 4px dot in that day's heat colour (levels 2–4 shown) when the day has commits, so the busy days are visible before you pick.
- **Day states:**

  | State | Treatment |
  |---|---|
  | Default | `text-primary` |
  | Hover | `surface-hover` fill |
  | Keyboard focus | 2px `focus-ring` outline |
  | Today | 1.5px `control-border` inset ring, number 600, `aria-current="date"` |
  | Selected | `accent-subtle` fill and `accent-text` number, colour change only, `aria-selected="true"` |
  | Unavailable (before 30 Nov 2025, or in the future) | `text-muted` **struck through** so it doesn't rely on colour, `not-allowed` cursor, no dot, `aria-disabled="true"` |

- **Why a day is unavailable:**
  - On hover or focus of an unavailable day, a tooltip says "Data is available for the last 364 days".
  - The footer always shows "Data from 30 Nov 2025", so the reason is visible without hovering.
- **Footer:** a "Today" secondary button on the left and the data-window caption on the right, above a `border` divider.
- **Keyboard:**
  - Arrows move by day and week; Page Up/Down change month; Home/End go to the start or end of the week.
  - Enter selects and closes.
  - Escape closes and returns focus to the trigger.
  - Focus skips unavailable days when moving by month.
- **Day names:** "Thursday 19 November, 9 commits", "Sunday 29 November, 5 commits, today", "Wednesday 12 November 2025, unavailable, data is available for the last 364 days".

### After picking a day
- **Title row:**
  - H1 becomes "Thursday 19 November 2026" and the subtitle "Commits and pull requests on this day."
  - The tab title follows: "19 Nov 2026 · GitTrack".
- **Stat cards for one day:**

  | Card | Number | Line |
  |---|---|---|
  | Commits | 9 | "+4 vs Wed 18 Nov" (compared with the day before; `accent-text` when up, `text-primary` when down) |
  | Projects touched | 3 | "Busiest: [work repo A]" |
  | Pull requests opened | 2 | "1 merged that day" |
  | Streak on this day | 4 days | "Day 4 of a 6-day streak" (or "No streak on this day") |

- **Below the stat cards:**
  - The Activity card shows **commits by hour** for that day (the Today layout, with no future hours) and the chip "+4 vs Wed 18 Nov".
  - Then the hourly Commit trend, then Pull requests and Commits by project for that day.
- **A day with no commits:** zeros in `text-muted`, level 0 hour blocks, and "No commits on Sunday 15 November" / "Pick another day, or clear the date to go back to 1M."

### States on the board
closed · open · hover a day · keyboard focus · earliest month with unavailable days and the explanation · date picked · date picked with no commits

## 3.3 Commit trend chart (4.10)

- **Position (decided):** a full-width card directly under the Activity card, on desktop and phone.
- **Header:**
  - "Commit trend" with the caption "{total} commits · {range label} · {timezone}" under it.
  - Legend on the right (it wraps under the caption on phones): a solid 16px line for "Personal" and a dashed one for "Work".
- **Grouping:**

  | Range | Points |
  |---|---|
  | Today / picked date | Per hour. Today's line stops at the current hour |
  | 1W, 1M | Per day |
  | 6M | **Per week (recommended)**, 26 points. Per day would be 182 points and too spiky to read; per day is the alternative if you prefer |
  | 1Y | Per week, 53 points |

- **Lines:**
  - Personal: `series-personal`, solid, 2px.
  - Work: `series-work`, **dashed 6/4**, 2px.
  - On desktop there are also **direct labels** at the line ends ("Personal", "Work"), nudged apart when they'd overlap.
  - Personal-only and Work-only views show one solid line with its legend item.
  - No area fill, no gradient. Lines join and cap round.
- **Axes:**
  - Horizontal grid lines in `border`; no vertical grid.
  - Y ticks in mono 12 `text-muted`, using a "nice" step (1, 2, 4, 10, 20) with at most five ticks, always starting at 0.
  - X labels in caption `text-muted`: weekly dates for 1M, months for 1Y, 00:00/06:00/12:00/18:00/23:00 for hourly.
- **Interaction:**
  - Hovering or tapping shows a 1px `control-border` guide line, a dot on each line (`surface` fill, 2px stroke), and the tooltip.
  - The tooltip uses the popover style: 176px, the date, Personal / Work / Total in mono, and on day points "Click to see this day".
  - Clicking or tapping a **day** point picks that date (decided: yes, the same action as "See this day"). Week and hour points only show the tooltip.
  - The tooltip flips to the left of the point near the right edge, and always on phones.
- **Keyboard:**
  - The chart is one tab stop. Left/right move between points; Home/End jump to the first and last; Enter picks the day.
  - The focused point gets an 8px `focus-ring` circle and opens the tooltip.
- **Accessibility:**
  - `<figure>` with a visually hidden caption: "Line chart of commits, last month. Peak: 11 commits on Wed 18 Nov."
  - The same peak line is **visible** in the card footer.
  - The footer also has a "Show as table" link that swaps the chart for a table of date, Personal, Work and Total.
  - Lines differ by dash, not only colour.
- **Recharts mapping:**
  - `LineChart` with `CartesianGrid vertical={false}`.
  - `YAxis` with `allowDecimals={false}` and a mono tick.
  - `XAxis` with a caption tick.
  - Two `Line`s with `type="linear"`, `dot={false}` and `activeDot={{ r: 4 }}`; Work gets `strokeDasharray="6 4"`.
  - A `Tooltip` with a custom content component.
  - A `Label` or `LabelList` at the last index for the direct labels.
  - `isAnimationActive={false}`, because data never animates.
- **Empty:**
  - A flat line at 0, axes kept (0–4).
  - Text under the chart: "No commits in the last month" / "Try a longer range, like 6 months."
- **One point (Today before any commit):** one dot at 00:00, value 0, with "No commits yet today" / "The line starts at 00:00 and grows through the day."
- **Loading:** a skeleton with header bars, a 220px block and the footer bar.

### States on the board
1M All (two lines) · 1M Personal only · tooltip open · keyboard focus · Today by hour · Today one point · 1Y by week · empty · loading

---

# Batch 4

Boards: `AppIcons`, `Offline`, `BottomNav` (phone only, 390). The icon files are in the zip's `icons/` folder.

## 4.1 App icons and manifest (4.11)

| File | Size | Purpose | Build |
|---|---|---|---|
| `icon-192.png` | 192 | `any` | The SVG as is: accent tile with 14/64 corner radius on a transparent background; the cell group spans 44/64 of the width |
| `icon-512.png` | 512 | `any` | Same as above |
| `icon-maskable-512.png` | 512 | `maskable` | Full-bleed `#15803d`. The cell group is 54% of the width (277px), so its corners stay inside the **safe zone**, the centred circle of 80% diameter (radius 205px). It survives circle, squircle and rounded-square masks |
| `apple-touch-icon.png` | 180 | iOS home screen | Full-bleed accent with no transparency (iOS adds its own rounded corners and would fill transparency with black). The group is 60% of the width |
| `favicon-32.png` | 32 | Tab fallback | Next to `icon.svg`, which stays the main favicon |

All cells keep the SVG's white with 22% / 45% / 100% opacity, and 3/64 corner radius.

**Manifest and meta:**
- `"theme_color": "#ffffff"`, `"background_color": "#ffffff"` (the `bg` token).
- `<meta name="theme-color" content="#ffffff" media="(prefers-color-scheme: light)">` and `content="#020617"` for dark, so the status bar matches the page in both themes.
- A manifest allows only one background colour, so the splash screen is white with the green icon. In dark mode it shows for under a second before the dark page paints.
- Also: `"display": "standalone"`, `"start_url": "/"`, `"scope": "/"`, name "GitTrack", short_name "GitTrack".

**Install hint:** none inside v3, as the brief recommends. The separate "Install as app" guide (with iOS and Android auto-detect) is parked to design after batch 5, as agreed.

## 4.2 Offline badge (OfflineChip)

**Placement:**
- In the AppHeader, directly after the logo, on both desktop and phone, in the website and the installed app.
- The header always has the room, so the chip appears and disappears without moving anything else. Its entrance is a 150 ms opacity fade only (none under reduced motion).

**Style:**
- A pill: 24px tall, 8/10px padding, `radius-full`.
- 1px `control-border`, `bg` fill.
- WifiOff icon (14) and 12/16 500 text, both `text-primary`.
- It doesn't rely on colour: the icon and the words carry the meaning.

**Copy:**

| Case | Desktop | Phone |
|---|---|---|
| Offline, no saved data on this screen | "No internet connection" | "Offline" |
| Offline, saved data on screen | "Offline · showing data from 14:20" | "Offline · 14:20" |

**Accessibility:** `role="status"`, announced politely once when the connection drops. When the connection comes back, the chip fades out and "Back online" is announced (screen readers only), and the data refreshes on its own.

**Telling the three apart:**

| Element | Shape and place | Colour | Meaning |
|---|---|---|---|
| Offline chip | Small pill inside the header | Neutral outline | Your device has no connection |
| Demo banner | Full-width bar under the header | `surface-hover` with the Info icon | Whose data this is |
| Warning banner | Rounded box in the content, under the title | Amber with the Clock icon | GitHub or the data has a problem |

The `Offline` board's "layout check" state shows all three at once.

## 4.3 Offline screens

**Offline with saved data:**
- The dashboard renders normally from the saved snapshot, with the chip "Offline · showing data from 14:20".
- The title-row caption changes from "Updated N min ago" to "Saved at 14:20 · offline".
- Refresh stays in place but is disabled (`aria-disabled`, 50%, `not-allowed`). On hover, focus or tap it shows the tooltip "Refresh needs a connection", linked by `aria-describedby`.

**Offline with nothing saved:**
- Header with the "No internet connection" chip, the page title, and a centred card (max 440, padding 32, the "No data to show" pattern):
  - WifiOff icon in a 40px `surface-hover` circle.
  - "You're offline" (`heading`).
  - "GitTrack needs a connection to load your first data. Check your connection and try again." (`text-secondary`).
  - A secondary "Try again" button with the RefreshCw icon. It reloads if the connection is back; otherwise nothing changes and the chip stays.

**States on the board:** offline with saved data · offline with nothing saved · demo banner + offline + warning (layout check).

## 4.4 Bottom navigation (phone ≤640px)

- **Where:**
  - Every signed-in page on phones, in the browser and in the installed app. It's never on desktop (the header nav stays) or on the unlock page.
  - The header's Dashboard and Profile links are already hidden on phones, so the bar is the phone's main navigation.
- **Items (decided):**

  | Item | Icon | Page |
  |---|---|---|
  | Dashboard | LayoutDashboard | `/` |
  | Today | Calendar | `/today` (batch 5) |
  | Pull requests | GitPullRequest | `/pulls` (batch 5) |
  | Profile | User | `/profile`; also the home of Settings and Change key |

- **Settings on phones:** reached from the avatar menu (still in the header) and from a new full-width "Settings" row on the Profile page (gear icon, 56px, chevron). It doesn't get a fifth tab.
- **Style:**
  - Fill and edges: `bg` fill, 1px `border` on top, **no shadow**. It's docked, not floating, so it stays at level 0 (this corrects the batch 2 table, which listed it at level 2).
  - Height: 56px plus `env(safe-area-inset-bottom)`.
  - Items: four equal columns, each the full 56px height (touch targets about 97×56).
    - Icon: 20px inside a 48×28 pill.
    - Label: `caption` 12/16 500.
  - Item colours:
    - Unselected: `text-secondary`.
    - Selected: icon and label `accent-text`, pill `accent-subtle`. Colour change only, plus `aria-current="page"`.
  - No blur or glass (liquid glass stays parked).
- **Layer:** `z-nav` 40. Page content gets bottom padding of 96px plus the safe area, so the last card clears the bar (see "Long page, scrolled to the end").
- **Floating UI with the bar:**
  - The developer badge sits 16px above the bar: `bottom: 72px + safe-area`.
  - The offline chip is in the header, so it never meets the bar.
  - Sheets (profile menu, day card, date picker) cover the bar with their scrim.
- **Selection rules:**
  - Settings and Change key keep **Profile** selected.
  - A picked date keeps Dashboard selected.

## 4.5 Back button (installed app and phones)

- **Pages that need it:** Settings (back to Profile) and Change key (back to Settings). Any later sub-page follows the same rule.
- **Pages that don't:** Dashboard, Today, Pull requests and Profile are top-level, reached from the bar.
- **Design:**
  - On phones the header replaces the logo with a back control.
  - The control is a ChevronLeft (20) plus the parent page's name ("Profile", "Settings"), 15/500 `text-primary`, in a 44px-tall hit area.
  - It's labelled "Back to Profile".
  - Theme toggle and avatar stay on the right.
- **Behaviour:** it goes to the named parent page, not to browser history, so it works the same after a deep link.
- **No duplicates:** where the header back shows, the in-page "‹ Settings" link on Change key is hidden, so there's only one way back. On desktop the in-page link stays and the header shows the logo.

**States on the board** (390, light and dark): dashboard · profile · long page scrolled to the end · Settings with back · Change key with back · with developer badge and offline chip.

---

# Batch 5

Boards: `Today`, `PullRequests`. Mobile PNGs come in two crops:
- `-mobile`: one phone screen with the bottom nav, as you'd see it.
- `-full-mobile`: the whole page with the nav at the end.

## 5.0 Header nav on desktop (change to AppHeader)
- Once the two new views exist, the desktop header nav becomes **Dashboard · Today · Pull requests · Profile**, the same order as the phone bottom nav.
- Earlier boards still show the two-link nav; the four-link version replaces it everywhere.
- Active link: `surface-hover` fill, `text-primary`, `aria-current="page"` (as before).

## 5.1 Today view (4.13), route `/today`
- **Title row:** H1 "Today" with "Sunday 29 November · Asia/Kolkata" under it; "Updated N min ago" on the right.
- **Controls:** Repos filter, then (spacer) Timezone and Refresh. There's no Range or date picker: this view is always today. To see an earlier day, use the date picker on the dashboard.
- **Content, top to bottom** (desktop and phone):
  1. **Three stat cards.**

     | Card | Number | Line |
     |---|---|---|
     | Commits so far | 5 | "+5 vs yesterday" |
     | Projects touched | 3 | "Busiest: GitTrack" |
     | Pull requests | 2 | "1 opened · 1 merged" |

     Desktop: three columns. Phone: three narrow columns, with 12px padding and `metric` 24/32 numbers, so they stay on one row.
  2. **Standup summary** (§5.3).
  3. **Commits by hour:** the hourly heatmap layout from §3.1, reused as is. The header caption reads "Asia/Kolkata · now 16:48"; the current hour gets the `control-border` ring and later hours are dashed. Tapping an hour opens the same hour card.
  4. **Two cards side by side** (stacked on phones):
     - **Projects today:** the Commits by project row pattern (name, Work tag, bar, mono count), plus "N projects" in the header.
     - **Pull requests today:** the PR row pattern with the existing `opened` (`pr-open`) and `merged` (`pr-merged`) badges. The meta line shows the time: "GitTrack · opened 11:42". The header shows "1 opened · 1 merged".
- **Repos filter:** applies to every number, list and the summary. The board's "Work" state shows it.
- **Empty:**
  - Zeros in `text-muted`, with the lines "No commits yet today" and "None yet".
  - The hour strip shows level 0 blocks up to now.
  - Projects: "No commits today" / "Projects show up here after your first commit."
  - Pull requests: "No pull requests today" / "Opened and merged pull requests show up here."
  - Summary: "Today: no commits or pull requests yet.", with Copy disabled.
- **Loading:** skeletons for the three cards, the summary box and 24 hour blocks.

## 5.2 Open pull requests view (4.14), route `/pulls`
- **Title row:** H1 "Pull requests" with "Your open pull requests and the reviews waiting on you."
- **Controls:** Repos filter and Refresh.
- **Legend row** (caption `text-muted`): the four new statuses, so the dot colours are explained once.
- **Two grouped cards:**
  - **Mine:** "open, newest activity first".
  - **Waiting on me:** "review requested from you".
  - Each heading carries a mono count chip (1px `border`, radius-sm).
- **Row:**
  - It's the existing PR row: title (truncated) with the Work tag, and a meta line.
    - Meta in Mine: "{repo} · opened {d MMM}".
    - Meta in Waiting on me: "{repo} · by {author} · requested {d MMM}".
  - A status badge sits on the right.
  - The whole row (min 56px) is a link that opens the pull request on GitHub in a new tab.
  - On phones the badge moves under the meta line on every row, so the titles get the full width.
- **Status badges** (PRBadge style: 24px, 1px `border`, `bg`, `caption` `text-secondary`, 8px dot plus a word, never colour alone):

  | Status | Dot | GitHub equivalent |
  |---|---|---|
  | Draft | Hollow ring, 1.5px `text-muted` | Draft (grey) |
  | Review requested | `warning` | Pending review (attention yellow) |
  | Changes requested | `danger` | Changes requested (red) |
  | Approved | `accent` | Approved (green) |

  No new colour tokens: the dots reuse status tokens that already pass 3:1 against `bg`. The word carries the meaning.
- **Many rows:**
  - Each group shows its 5 most recent rows, then a secondary "Show all 14" button (the Commits by project pattern).
  - The button expands the group in place, and focus moves to the sixth row.
- **Empty, per group:**
  - Mine: "No open pull requests" / "Pull requests you open show up here until they merge or close."
  - Waiting on me: "Nothing waiting on you" / "Pull requests that request your review show up here."
  - The count chip shows 0.
- **Loading:** three skeleton rows per group.
- **Data note for Claude Code:** the statuses come from the review state of each open pull request (draft flag, latest review per reviewer, requested reviewers). "Waiting on me" means pull requests where I'm a requested reviewer. This is the GitHub search `is:open is:pr review-requested:@me`, so it may include repos I don't own.

## 5.3 Standup summary (4.15)
- **Place (decided):** the Today view, directly under the stat cards.
- **Header:** "Standup summary", with a small segmented toggle on the right: **Today | This week**. It changes colour only, like every segment.
- **Body:** the summary in a box (`bg` fill, 1px `border`, radius-sm, padding 12/16).
  - Body text in Geist, not mono, because it's a sentence.
  - `user-select: all`, so it can also be copied by hand.
- **Templates:**
  - **Today:** "Today: 5 commits in 3 projects (GitTrack, [work repo A], finance-os). 1 pull request opened, 1 merged."
  - **This week:** "This week: 36 commits in 5 projects (…). 4 pull requests opened, 3 merged. Busiest day: Tuesday, 11 commits."
  - **With the Work filter:** "Today (work only): 2 commits in 1 project ([work repo A]). 0 pull requests opened, 1 merged."
  - Singulars are correct ("1 commit", "1 project"). Zeros are stated plainly. When there are more than 5 projects, it lists the first 5 then "and N more".
- **Footer:**
  - Left: a caption that changes with the toggle: "Built from your activity. Copy it into your standup note." for Today, "Mon 23 to Sun 29 Nov · Asia/Kolkata" for This week.
  - Right: a secondary **Copy** button.
- **Copied:** the button turns into Check plus "Copied" in `accent-text` for 1.5 s, and a visually hidden live region announces "Summary copied".
- **Empty:** "Today: no commits or pull requests yet." in `text-secondary`, with Copy disabled.

**States on the boards:**
- Today: with data · summary This week · summary copied · Work filter · empty · loading.
- Pull requests: with data · Show all · nothing waiting on me · both empty · Work filter · loading.

---

# Assembled dashboard (29 Nov update)

Board `Dashboard`; PNGs `dashboard-owner-*`, `dashboard-demo-*` and `dashboard-owner-date-picked-*`.

## 6. Assembled dashboard

Board `Dashboard`. PNGs:
- `dashboard-owner-*`, `dashboard-demo-*` and `dashboard-owner-date-picked-*`.
- `-desktop`: the whole page at 1280.
- `-mobile`: the first phone screen (390 × 844) with the bottom nav.
- `-full-mobile`: the whole phone page.

### Order, top to bottom
1. **AppHeader:**
   - Logo, then the offline chip slot (empty while online; §4.2), then the nav.
   - Desktop nav: Dashboard · Today · Pull requests · Profile.
   - Then the theme toggle and the avatar menu.
2. **Demo banner** (demo only; §2.1).
3. **Title row:** "Activity" plus the subtitle.
   - Owner: "Updated N min ago" on the right.
   - Demo: the "Sample data" chip in that spot.
   - With a date picked: the title becomes "Thursday 19 November 2026" and the subtitle "Commits and pull requests on this day."
4. **Control bar:**
   - Desktop: Range · Pick a date · Repos · (spacer) · Timezone · Refresh. Refresh is hidden for the demo.
   - Phone: see §6.1.
5. **Stat cards** (§StatCard; mobile short labels Today · This week · Streak · Total).
6. **Activity card:**
   - The new header: total, change chip, range and timezone caption.
   - The 6M layout.
   - With a date picked: the hourly layout for that day.
7. **Commit trend card:**
   - 6M, by week (owner decision).
   - With a date picked: by hour for that day.
8. **Pull requests and Commits by project**, side by side on desktop (`flex: 1 1 380px`, 24px gap) and stacked on phones.
9. **Developer badge button** (demo only), bottom right; above the bottom nav on phones.
10. **Phone only:** the bottom nav (§4.4). Page bottom padding of 96px plus the safe area.

**Spacing:** 24px between sections on desktop, 16px on phones (unchanged from §7 of DESIGN.md).

### Date picked (owner)

| Card | Number | Line |
|---|---|---|
| Commits | 9 | **+4** vs Wed 18 Nov |
| Projects touched | 3 | Busiest: [work repo A] |
| Pull requests opened | 2 | **1** merged that day |
| Streak on this day | 4 days | Day 4 of a 6-day streak |

- **Activity card:** 24 hourly blocks for that day, with the chip "+4 vs Wed 18 Nov".
- **Commit trend:** by hour, peak 3 between 14:00 and 15:00.
- **Lists:** Pull requests and Commits by project show that day only.
- **Controls:** the date chip "Thu 19 Nov 2026 ×" replaces "Pick a date", and no Range segment is pressed.

## 6.1 Compact phone controls (replaces the three-row stack on phones)

**Recommended: two rows, everything visible, nothing hidden behind a tap.**

| Row | Contents |
|---|---|
| 1 | Range segmented control (flex, 44px tall, five equal options) + a **Repos** dropdown button ("All repos ▾", 44px) |
| 2 | **Pick a date** as a 44px icon button (Calendar, `aria-label="Pick a date"`) · **Timezone** button filling the rest (Globe + zone name, truncated with an ellipsis, + chevron) · **Refresh** as a 44px icon button (`aria-label="Refresh"`; hidden for the demo) |

- **Repos:**
  - On phones it becomes a dropdown instead of a second segmented control. It opens the same listbox popover pattern as TimezoneSelect, with options All repos · Personal · Work and the selected one in `accent-subtle`/`accent-text`.
  - The button label always shows the current choice ("All repos", "Personal", "Work"), so the filter state stays visible.
- **With a date picked:**
  - The calendar button becomes the green split chip "19 Nov ×" (44px tall; the X is a 40px hit area, named "Clear date and go back to 6M").
  - The timezone button shrinks; there's still room for the full zone name.
- **Height:**
  - Two rows: 44 + 8 + 44 = 96px, instead of about 150px for three rows.
  - With the title row, the first phone screen now shows all four stat cards and the top of the Activity card (see `dashboard-owner-mobile-*`).
- **Desktop:** unchanged. The single control bar from §7.1 of DESIGN.md, plus Pick a date.

**Why this one:**
- Range is the most used control and stays one tap away with every option visible.
- Repos keeps its state visible on the button.
- Nothing scrolls sideways (hidden options in a scrolling row are easy to miss, and a sideways scroll fights the page's vertical scroll).

**The alternative:** one "Filters" button that opens a sheet with Repos, Date and Timezone, leaving only Range on the page. It's shorter by one row, but it hides the current filters behind a tap. I'd use it only if more filters arrive later.

**Accessibility:**
- Every control is at least 44 × 44.
- The icon-only buttons have names.
- The Repos and Timezone buttons carry `aria-haspopup="listbox"` and names that include the current value ("Repos: All repos", "Timezone: Asia/Kolkata").

---

---

# New tokens (all batches)

| Token | Light | Dark | Contrast / check | Use |
|---|---|---|---|---|
| `shadow-raised` | `0 1px 2px rgba(15,23,42,0.06)` | `none` | Decoration only; card text keeps its normal contrast | Level 1 cards; the stuck demo banner; pressed level 2 items |
| `shadow-popover` (existing, wider use) | `0 8px 24px rgba(15,23,42,.12)` | `0 8px 24px rgba(0,0,0,.6)` | Not changed | Every level 2 layer (§0) |
| `scrim` | `rgba(15,23,42,0.40)` | `rgba(0,0,0,0.60)` | Not text; dims the page behind the sheet | Phone sheets |
| `z-nav` | 40 | 40 | Same as the header; they never overlap | Bottom navigation bar |
| `z-banner` | 30 | 30 | Under the header (40) | Sticky demo banner (and the offline chip if it sticks, batch 4) |
| `z-fab` | 42 | 42 | Above the header (40) and bottom nav (proposed 40); under the scrim | Developer badge button and card |
| `z-scrim` | 45 | 45 | Between the FAB and the sheet | Sheet scrim |
| `z-sheet` | 50 | 50 | Same layer as the popover; they never show together | Phone sheets |
| `duration-overlay` | 250 ms | 250 ms | Off under reduced motion | Popover, sheet and badge card opening (the brief's 250 ms ease-out) |
| `duration-exit` | 150 ms | 150 ms | Off under reduced motion | Closing the same layers |
| `radius-block-sm` | 3px | 3px | Not applicable | Heatmap cells under 20px (1Y grid), legend swatches |
| `radius-block` | 6px | 6px | Not applicable | Blocks 20–48px (6M grid, hourly, calendar days, rhythm) |
| `radius-block-lg` | 10px | 10px | Not applicable | Large blocks (1W desktop); 8px is used for the 1M calendar blocks and 44px phone blocks (use `radius-block-lg` there if you'd rather keep three values) |
| `heat-ink-0` | `#0f172a` (text-primary) | `#f8fafc` (text-primary) | 15.9:1 · 14.0:1 | Numbers on `heat-0` blocks |
| `heat-ink-1` | `#0f172a` | `#f8fafc` | 14.7:1 · 8.7:1 | Numbers on `heat-1` |
| `heat-ink-2` | `#0f172a` | `#f8fafc` | 10.3:1 · 4.8:1 | Numbers on `heat-2` |
| `heat-ink-3` | `#0f172a` | `#020617` (bg) | 5.4:1 · 8.9:1 | Numbers on `heat-3` |
| `heat-ink-4` | `#ffffff` (bg) | `#020617` (bg) | 7.1:1 · 14.4:1 | Numbers on `heat-4` |

`z-nav` is 40: the header's layer, since the two never overlap.

Contrast pairs checked (WCAG, computed):
- `accent-text` on `accent-subtle`: 4.6:1 light · 8.6:1 dark.
- `warning` on `warning-subtle`: 4.8:1 light · 9.0:1 dark.
- `danger` on `danger-subtle`: 5.9:1 light · 5.8:1 dark.
- `text-secondary` on `warning-subtle`: 7.3:1 light · 10.1:1 dark.
- `text-secondary` on `surface-hover` (demo banner): 6.9:1 light · 9.9:1 dark.
- `control-border` against the page (FAB and link buttons): 3.2:1 light on `bg` (3.0:1 on `surface`) · 4.2:1 dark on `bg` (3.8:1 on `surface`).

# Proposed exceptions to existing rules
1. **Mono for secret values:** the new key in Change key step 2 is set in Geist Mono so look-alike characters are easy to tell apart.
2. **Motion for overlays:** popover, sheet and badge card open and close with short transitions. Data still never animates.
3. **Elevation:** per §0 (decided).
4. **Heatmap "today" outline:** changes from 1.5px `text-primary` to 1.5px `control-border` so it can't be mistaken for the new "selected" outline (2px `text-primary`).
5. **Heatmap cell size:** the fixed 12px / 10px cell rule in §6.5 is replaced by blocks that fill the card width (§3.1).

# Open questions
0. **Install-as-app guide:** parked, as agreed. I can design it next as a separate extra.
1. **"Closed" PR status:** OK to use a `text-muted` filled dot (no red)? It's needed for batch 5.
2. **Brand icons:** keep Lucide's deprecated GitHub and LinkedIn marks (my recommendation) or switch to Simple Icons?
3. **Detail for Claude Code:** whether the server's "too many attempts" wait is fixed or grows with each failure. The copy works either way.
4. **6M trend grouping:** per week (my recommendation) or per day as the brief says?
5. **Commit rhythm card:** build it, or leave it for later? It's on the Heatmap board as an optional state.

# Answers from the owner (29 Nov 2026)
- Elevation option B (section 0): approved. Cards carry `shadow-raised` in the light theme.
- "Closed" PR status: approved. A `text-muted` filled dot with the word "closed", no red.
- 6M trend grouping: per week.
- Login attempts: the wait grows with each failure and is never a hard lockout.
- Block radius: three values only (`radius-block-sm` 3px, `radius-block` 6px, `radius-block-lg` 10px). Use `radius-block-lg` for the 1M calendar blocks and the 44px phone blocks.
- Brand icons: inline Simple Icons paths (see 2.3).
- Commit rhythm card: approved (subphase 7.6).
- Install guide: a separate full page, designed in `gittrack-install-guide-design/`.
- Corrections requested: the developer badge heading must read "Lovesh Purswani" (the exported PNGs still show the wrong spelling and are to be re-exported); an assembled dashboard, a more compact phone control area, and a Settings entry board that matches the main Settings design are requested from Claude Chat.
- Owner name in the sample menus and Profile page: the mockups still show the earlier misspelling; the name comes from GitHub in the app, so it changes nothing in code. A follow-up to Claude Chat corrects the PNGs.
- The 29 Nov update (assembled dashboards, compact phone controls, App card, badge labels and icons) is merged into this file; the separate update files are removed.
