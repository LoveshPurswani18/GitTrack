# Install GitTrack · full-page visual guide (for DESIGN.md)

This replaces the earlier modal version. It is separate from the v3 set. Board: `InstallGuide` on the v3 canvas page (state switcher at the top). PNGs: `install-guide-<state>-<desktop|mobile>-<theme>.png`.
- Desktop PNGs show the page from the top.
- Mobile PNGs show the whole page, with the bottom nav at the end.
- `menu-entry` is cropped to one screen.

**No new tokens.**

## 1. Route and entry points

- **Route (proposal): `/install`.**
  - The demo account must reach this page, but the server blocks `/settings/*` for demo, so a top-level route avoids a special case.
  - `/settings/install` also works if you'd rather keep it under Settings and allow that one path for demo. Your call (question 1).
- **Settings:** a new "App" card at the end of Settings. One SettingRow:
  - Label "Install as app".
  - Description "Add GitTrack to your home screen or Dock so it opens like an app."
  - Secondary button "Install as app" (Download icon), which links to the page.
  - On phones the button goes full width under the text, as in every other row.
- **Account menu:** "Install as app" (Download icon), between Settings and the divider above Log out, in the desktop popover and the phone sheet. For demo: Profile · Install as app · Log out.
- **Back:**
  - Desktop: an in-page "‹ Settings" link above the title.
  - Phones: the header back control "‹ Settings" (the batch 4 pattern).
  - The demo account has no Settings, so for demo the label is "‹ Back" and it returns to the previous page (fallback: Dashboard).
- **Bottom nav:** Profile stays selected (Settings lives under Profile).
- **When installed:** the entries stay. The page itself shows the Installed state, so it's never a dead link.

## 2. Layout

The order below is the same on desktop and phone:

| Element | Spec |
|---|---|
| Page | AppHeader; `main` max 1024, padding 40/24/48 (24/16/40 on phones), 24px gap between blocks |
| Title | "Install GitTrack", `title` 24/32 600 |
| Intro | "Add GitTrack to your home screen or Dock so it opens like an app, full screen." (`text-secondary`) |
| Device switch | SegmentedControl "iPhone and iPad · Android · Computer". Desktop: auto width, 32px. Phone: full width, three equal parts, 40px tall (44px row). Selected = `accent-subtle` / `accent-text`, colour only |
| Detected line | CircleCheck 14 + "Detected: iPhone · Safari" (`caption`, `text-muted`), 8px under the switch |
| State block (optional) | Android direct-install card, info note, Firefox banner or Installed card |
| Steps heading | `heading` 16/24, for example "With Safari on iPhone and iPad", or "Or use Chrome's menu" under the direct-install card |
| Steps | An `<ol>` of step cards, 16px apart |
| Footer note | "You can find this again in Settings." (`caption`, `text-muted`) |

**Step card (level 1: `surface`, `border`, radius-md, `shadow-raised`):**
- **Desktop:** a two-column grid, `minmax(0,1fr) 320px`, 24px gap, padding 24, vertically centred.
  - Left: the number marker, then the text.
  - Right: the illustration, 320 × 200.
- **Phone:** one column, padding 16, 16px gap. The text comes first, then the illustration at full card width (about 326 × 204).
- **Number marker:** a 28px circle, `accent` fill, `on-accent` number in mono 13/600. It's decorative (`aria-hidden`), because the list numbers it.
- **Text:**
  - Step title: an `<h3>` at 16/24 600, saying the one action (for example "Tap Add").
  - Optional detail: 14/20 `text-secondary`, 4px under the title.
  - Each step is its own block, so text can't run into the next step (this fixes the collision in the old version).

**State blocks:**
- **Android direct install** (when the browser fired `beforeinstallprompt`):
  - A level 1 card: "Chrome can install GitTrack directly" / "It opens Chrome's own install dialog."
  - A single primary "Install app" button (Download icon, 44px; full width on phones). It calls `prompt()`.
  - The steps below are the fallback.
  - The same card can appear for Chrome or Edge on a computer when the prompt is offered. The board shows the computer steps only (question 3).
- **Info note** (iPhone, other browser): the neutral note pattern (`surface-hover` fill, Info icon, `text-secondary`, radius-md, 12/16 padding). It isn't a warning: the steps still work.
- **Firefox banner:** the warning Banner (amber border and title, TriangleAlert):
  - "Firefox can't install GitTrack" / "Open this page in Chrome, Edge or Safari to install it. You can keep using GitTrack here in Firefox."
  - A secondary "Copy page link" button (it copies `/install`).
  - Steps are hidden. The switch stays, so someone can read the steps for another device.
- **Installed** (running standalone):
  - The switch, detected line and steps are hidden.
  - A level 1 card: a 40px `accent-subtle` circle with CircleCheck in `accent-text`; "GitTrack is installed" / "You're using the installed app. Open it any time from your home screen, Dock or app list."
  - A text button, "Show steps for another device", brings the switch back.

## 3. Illustrations

The 14 SVGs are in `install-guide-illustrations.md` and `svg/`.
- **Drawn:** only a plain device outline (a phone, a browser window, or a Mac menu bar and Dock), plus the one control that matters.
- **Highlight:** a 2px `accent` ring around that control and an `accent` number marker with an `on-accent` number that matches the step.
- **Colours:** `surface` (device), `surface-hover` (panel background and placeholder content), `border` (outlines and lines), `text-muted` (icons and labels), `accent` and `on-accent` (highlight, marker, the GitTrack icon).
- **Not used:** shadows, gradients, screenshots or emoji.
- **Shared drawings:** some appear in more than one flow, always at the same step number:
  - The iOS share sheet, Add confirmation and home screen: steps 2–4 for both iPhone flows.
  - The Dock: step 3 for Chrome/Edge and for Safari.

## 4. Accessibility

- The steps are an ordered list, and each step's `<h3>` and detail text carry the full meaning.
- Illustrations are decorative: `aria-hidden="true"` and `focusable="false"`, with no `<title>`.
- **Device switch:**
  - `role="tablist"`. Each tab has `aria-selected` and `aria-controls` pointing at the steps section.
  - Roving tabindex: only the selected tab has `tabindex="0"`.
  - Left/Right arrows move and select; Home/End go to the first and last tab.
  - Changing the tab replaces the steps and announces the new heading (`aria-live="polite"` on the heading).
- The detected line is plain text; it isn't a live announcement.
- **Focus:**
  - After the Install app prompt is accepted, the page switches to Installed and moves focus to its heading.
  - The Copy page link button confirms with "Copied" for 1.5 s (the existing Copy pattern) and a polite announcement.
- Touch targets are at least 44px on phones: tabs, buttons, back control.
- Text pairs are all existing ones that already pass AA. Illustration contrast doesn't carry meaning.

## 5. Detection (for Claude Code)

The order:
1. Standalone check (`display-mode: standalone`, or `navigator.standalone` on iOS) → Installed.
2. iOS/iPadOS (including an iPad reporting "Macintosh" with `maxTouchPoints > 1`) → the iPhone and iPad tab.
   - CriOS / FxiOS / EdgiOS → the "other browser" copy.
3. Android → the Android tab. If `beforeinstallprompt` fired → show the direct-install card.
4. Desktop:
   - Chrome or Edge → Chrome steps (plus the card if the prompt fired).
   - Safari → Safari steps.
   - Firefox → the banner.

Detection only picks the starting tab; nothing is stored or sent.

## 6. Copy deck

Sentence case, plain facts. **[verify]** marks every claim to check against Apple's and Google's current help pages before building.

**iPhone and iPad · Safari** — heading "With Safari on iPhone and iPad"
1. **Tap the Share button.** It's in Safari's toolbar, at the bottom of the screen or next to the address bar. In some layouts it's inside the ⋯ menu. **[verify: Share inside ⋯ on newer iOS]**
2. **Tap Add to Home Screen.** Scroll down the list to find it.
3. **Tap Add.** You can rename it first. If you see Open as Web App, leave it on. **[verify: the "Open as Web App" toggle and its name]**
4. **Open GitTrack from the new icon.** Unlock it once. The installed app keeps its own sign-in, separate from Safari. **[verify: separate storage on iOS]**

**iPhone and iPad · other browser (Chrome)** — heading "With Chrome on iPhone and iPad"
- Note: "Chrome on iPhone can add GitTrack to your home screen from its Share button. If you don't see Add to Home Screen, open this page in Safari." **[verify: support in Chrome, Edge and Firefox on iOS]**
1. **Tap the Share button in the address bar.** **[verify: Share position in Chrome for iOS]**
2. **Tap Add to Home Screen.** You may need to tap More first. **[verify]**
3. **Tap Add.** You can rename it first.
4. **Open GitTrack from the new icon.** Unlock it once. The installed app keeps its own sign-in, separate from Safari. **[verify]**

**Android · Chrome** — heading "With Chrome on Android" (or "Or use Chrome's menu" under the direct-install card)
- Card: "Chrome can install GitTrack directly" / "It opens Chrome's own install dialog." · button "Install app".
1. **Tap the menu at the top right.** The three dots next to the address bar.
2. **Tap Add to home screen.** Some versions say Install app instead. **[verify: current menu label]**
3. **Tap Install.** If Chrome offers a choice between a shortcut and an app, choose Install. **[verify: dialog wording]**
4. **Open GitTrack from your home screen.** It's also in your app list.

**Computer · Chrome or Edge** — heading "With Chrome or Edge on a computer"
1. **Click the install icon in the address bar.** It's at the right end. If you don't see it, open the browser menu and look for Install. **[verify: icon position and menu path in Edge]**
2. **Click Install.**
3. **Open GitTrack from your Dock or taskbar.** It opens in its own window. On Windows it's also in the Start menu.

**Computer · Safari** — heading "With Safari on a Mac"
1. **Choose File, then Add to Dock.** In the menu bar at the top of the screen. Needs macOS Sonoma or later. **[verify: macOS version]**
2. **Click Add.** You can rename it first.
3. **Open GitTrack from the Dock.** It opens in its own window.

**Computer · Firefox**
- Banner: "Firefox can't install GitTrack" / "Open this page in Chrome, Edge or Safari to install it. You can keep using GitTrack here in Firefox." · button "Copy page link". **[verify: Firefox on Windows has been testing installable web apps]**

**Installed**
- "GitTrack is installed" / "You're using the installed app. Open it any time from your home screen, Dock or app list." · "Show steps for another device".

**Settings and menu**
- Settings card "App", row "Install as app" / "Add GitTrack to your home screen or Dock so it opens like an app." · button "Install as app".
- Menu item "Install as app".
- Footer: "You can find this again in Settings." For demo: "You can find this again in the account menu."

## 7. States delivered (1280 and 390, light and dark)

`iphone-safari` · `iphone-other` · `android-chrome-prompt` · `android-chrome-menu` · `computer-chrome` · `computer-safari` · `computer-firefox` · `installed` · `settings-entry` · `menu-entry`
