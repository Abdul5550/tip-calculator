# Tip Calculator & Bill Splitter

A single-screen, live-updating tip calculator and bill splitter — frontend assessment submission.

## How to Run

No installation needed. It is a single HTML file with zero dependencies.

Option 1 — Just open it:
Download index.html and double-click it. Opens in any browser.

Option 2 — Local server:

    python3 -m http.server 8080
    open http://localhost:8080

## Live URL

https://YOUR_USERNAME.github.io/tip-calculator

(Replace YOUR_USERNAME with your GitHub username after enabling GitHub Pages below)

## Features

- Live calculation as you type — no Calculate button
- Tip presets (5 / 10 / 15 / 20 / 25%) plus custom percentage input
- Inline validation with graceful error messages
- Rounding policy: round up to nearest cent so the group never underpays
- Full keyboard navigation — Tab and Enter work as expected
- Reset button returns to clean state and focuses the bill input
- Responsive layout — works on 360px phone and 1440px desktop
- Dark mode via prefers-color-scheme
