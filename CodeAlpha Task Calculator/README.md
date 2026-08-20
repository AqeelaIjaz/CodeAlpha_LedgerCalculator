# Ledger — The Adding Machine 🧮

A retro, receipt-machine styled calculator built for the **CodeAlpha Frontend Development Internship — Task 2: Build a Calculator**.

🔗 **Live demo:** _add your GitHub Pages / Netlify link here after deploying_

---

## ✨ Features

- **All core arithmetic operations** — addition, subtraction, multiplication, division, and percentage (%)
- **Live calculation log ("paper tape")** — every calculation you run prints into a scrollable history panel, like a real adding machine receipt
- **Full keyboard support**:
  - `0–9` and `.` for input
  - `+ − × ÷` (or `+ - * /`) for operators
  - `Enter` or `=` to calculate
  - `Backspace` to delete the last digit
  - `Escape` to clear everything
  - `%` for percentage
- **Clear & Delete controls** — `AC` wipes everything, `DEL` removes the last entered digit
- **Real-time result display** as you type
- **Clean, receipt-inspired UI** with smooth hover and interaction transitions
- **Fully responsive** — works on desktop, tablet, and mobile

---

## 🗂 Project Structure

```
ledger-calculator/
└── index.html   # Everything — markup, styling, and logic in one file
```

Single self-contained file — no build tools, no frameworks, no installs. Just open it in a browser.

---

## 🧠 How it works

This is a **100% front-end** project — everything runs client-side in the browser with vanilla JavaScript:

- Button clicks and keyboard input both feed into the same input-handling logic, so the calculator behaves identically either way.
- Each completed calculation (expression + result) is appended to the on-screen "tape" so you can review your history — this resets on page reload since there's no backend or storage involved.
- Standard operator precedence is handled by evaluating the expression left to right through button/key presses (not by directly `eval`-ing arbitrary strings).

---

## 🚀 Getting Started

1. Clone or download this repo
2. Open `index.html` directly in your browser — that's it, no install step

---

## 📤 Submission Checklist (CodeAlpha)

- [ ] Push this file to a repo named `CodeAlpha_LedgerCalculator`
- [ ] Post your internship status on LinkedIn, tagging **@CodeAlpha**
- [ ] Record a short video walkthrough and share the GitHub repo link
- [ ] Submit via the CodeAlpha submission form

---

## 🛠 Built With

- HTML5
- CSS3 (Custom Properties, Flexbox, transitions)
- Vanilla JavaScript (ES6+) — no libraries or frameworks

---

## 💡 Ideas for extending this further

- Scientific mode (sin, cos, sqrt, exponents)
- Persist calculation history with `localStorage`
- Dark / light theme toggle
- Copy result to clipboard button
- Unit/currency conversion mode
