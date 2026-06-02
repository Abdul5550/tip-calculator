# ANSWERS.md

## 1. How to run

No installation needed — single HTML file, zero dependencies.

Double-click index.html to open in any browser. Or with Python:

    python3 -m http.server 8080
    open http://localhost:8080

## 2. Stack & design choices

Stack: Vanilla HTML/CSS/JS — no framework, no build step. For a single-screen calculator, a framework adds a build pipeline with zero benefit. One file, open in browser, done.

Visual decision 1 — Monospaced font for all number outputs.
All currency values use DM Mono. When numbers update live as the user types, a proportional font causes layout reflow — "Rs 5.00" is narrower than "Rs 150.00" and the surrounding text jumps. Monospace characters are fixed-width so the layout stays locked as digits change.

Visual decision 2 — Per-person amount as a dominant full-width dark card.
The per-person amount is the one number the user acts on. It gets a full-width inverted card at the top of the results section so it reads as the answer immediately. The supporting metrics (tip total, grand total) sit in two smaller cards beneath — clearly secondary. Equal-sized cards for all three would have forced the user to scan and decide which number matters.

## 3. Responsive & accessibility

Responsive: At 360px the layout collapses to a single column. At 1440px the form caps at 640px wide. Input font size stays at 15px minimum so iOS does not auto-zoom on focus.

Accessibility handled: Full keyboard navigation — Tab order follows reading order, Enter inside any input advances focus to the next field. Preset buttons have aria-pressed toggling so screen readers announce which tip rate is active. Error messages use role="alert" and aria-live="polite" so they are announced without a focus change.

Accessibility skipped: No prefers-reduced-motion alternative for the result fade-in animation. It is a 200ms opacity and translate — unlikely to cause discomfort — but a rigorous implementation would wrap it in @media (prefers-reduced-motion: no-preference).

## 4. AI usage

I used Claude to help build this app. I gave it the full assessment brief.

What I changed — specifically:

Claude's initial validation for the people field silently passed values like "2.5" in some edge cases. I replaced it with an explicit Number.isInteger() check combined with parseFloat(raw) !== people, which correctly flags decimals while accepting "2" and "2.0". This matters because the assessment explicitly calls out pasted garbage text as a test vector.

Claude also rendered all three result values as equal-sized cards. I changed the layout so the per-person amount gets a dominant full-width inverted card, with tip total and grand total as smaller secondary metrics beneath it.

## 5. Honest gap

The reset button clears fields instantly with no visual feedback. A user whose eyes are not on the inputs when they click it might wonder if it worked. With another day I would add a brief 150ms background flash on the inputs to confirm the clear. I would also test more thoroughly on Android — inputmode="decimal" is hinted but some Android keyboards still show alphabetic layouts on certain number fields.

## Rounding policy

Per-person amounts are rounded up to the nearest cent: Math.ceil(x * 100) / 100.

This ensures the group never collectively underpays. Each person pays at most Rs 0.01 more than their exact share, and the server is never shortchanged. The alternative of distributing the remainder across people is accurate but gives different people different amounts, which feels unfair and is harder to communicate.
