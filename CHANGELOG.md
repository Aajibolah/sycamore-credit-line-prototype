# Changelog

## 2026-12-11

- Smoothing pass on `index.html`: eased button hover/press states, fade-and-rise on view and page changes, scroll reset and amount-field focus when moving between phone screens, animated gauges and SLA bars, and phone height that fits shorter screens.
- Drawdown tracker timeline no longer rebuilds every tick, so the status dots now transition instead of flashing.
- Reduced-motion users get no animation or smooth scrolling.
- Added `README.md` and a GitHub Pages workflow (`.github/workflows/pages.yml`) so a push to `main` deploys.
- Created a standalone git repo for this folder.

## 2026-12-11 (mobile review)

- Phones (600px and under): dropped the device mock-up so the app uses the full screen and the page scrolls once; scenario picker now sits above the app.
- Each step on mobile scrolls the app into view and focuses the amount field.
- Fixed money figures touching the right edge on the review screen.
- All tap targets are at least 44px on touch devices.
- Fixed the page opening scrolled down and tab taps scrolling the page: the URL hash matched the section ids.
- Checked at 360x640 and 390x844 (no horizontal overflow, no script errors), plus desktop.

- Removed the "What the lender is doing right now" explainer from the owner view.

## 2026-12-11 (app feel and copy)

- Mobile: restored the app feel. The app now fills the screen under the tab bar, content scrolls inside it, the main button stays pinned at the bottom, and a Demo Clean/Flagged toggle sits at the top of the app.
- Renamed the officer heading to "Pending drawdowns".
- Copy pass across both views: shorter lede, setup steps, tracker steps, errors, officer checks and messages. "Inside/Outside policy" is now "Pass/Flagged".

- Removed the owner-view headline and intro text.

- Mobile: fixed the app sitting against the left edge (a max-width clamp shifted it), hid the in-app scrollbar, added space under the header, and stacked the demo toggle.
- Renamed the demo buttons to "Successful request" and "Flagged request".

- Setup card title is now "First time setup runs for 8 days".

- Mobile: fixed the setup card being unreachable (the app blocked scroll from reaching the page). Scrolling past the end of the app now continues down the page.

- Locked the theme to light; it no longer follows the device dark mode.

- Mobile: brought back the phone frame (bezel, notch, status bar), sized to fit the screen with the pinned button inside it; demo toggle labels stay on one line.
