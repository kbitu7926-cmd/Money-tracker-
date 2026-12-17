# MoneyWise — Pocket Money and Savings Tracker

A mobile-first, zero-backend personal finance tracker built for students to record pocket money received and daily expenses in Indian Rupees (₹), understand spending categories, and stay on track toward a dated savings goal.

**Live App:** https://kbitu7926-cmd.github.io/Pocket-money-tracker-/  
**Event:** IAIB 2026 — Screening Project (MoneyWise Problem Statement)

## Features Implemented

### Six Mandatory Features (F1–F6)
- **F1 — Add an Entry & Validation:** Log Date, Money In / Out, Category (`Pocket Money`, `Food & Snacks`, `Travel`, `Books`, `Entertainment`, `Other`), Amount (₹), and an optional Note. Strictly rejects blank required fields, amounts `<= 0`, and invalid dates with clear inline error messages.
- **F2 — Saved History & Persistence:** Displays all transactions sorted **newest first** and stores both entries and the savings goal in browser `localStorage` so data persists across refreshes and browser restarts with no login or server required.
- **F3 — Edit & Delete:** Every saved record includes **Edit** and **Delete** controls (with in-page confirmation). Dashboard totals, charts, goal progress, and alerts recalculate immediately.
- **F4 — Filter & Search:** Filter by Category, custom Date Range, a one-tap **This Week (Last 7 Days)** filter (today plus the 6 days before it), and live text search across notes and categories.
- **F5 — Goal & Dashboard:** Displays Total Received, Total Spent, Current Balance, a responsive Chart.js **Spending by Category** doughnut chart, and a **Savings Goal** form with live progress bar.
- **F6 — Smart Alerts:** Dynamic, date-aware alerts that update immediately as data changes—including **Daily Savings Pace** (₹/day needed to hit the dated goal), **Top Expense Category** share (%), and a date-based **Activity / Inactivity** check.

### Optional Bonus Features
- **No-Spend Streak:** Counts consecutive days up to today with ₹0 spent.
- **Savings Milestone Badges:** Unlockable visual badges at 25%, 50%, 75%, and 100% of the savings goal.
- **Rule-Based MoneyWise Coach:** Generates practical, personalized student savings tips locally from spending data with zero API keys.
- **One-Tap Sample Data:** Loads Kabir's fictional ₹2,000 headphones journey for instant testing.

## Screenshots

![Dashboard and Smart Alerts](./dashboard.jpg)
![Spending Chart and MoneyWise Coach](./chart.jpg)
![Filters and Saved History](./history.jpg)

## How to Run Locally
1. Download `index.html` from this repository.
2. Open `index.html` in any modern mobile or desktop browser—no server, account, or API key is required.

## Tools, Libraries, and AI Used
- **HTML5, CSS3, and Vanilla JavaScript** (single self-contained `index.html`)
- **Tailwind CSS** (`cdn.tailwindcss.com`, v3.4.17) for responsive mobile-first styling
- **Chart.js** (`cdn.jsdelivr.net`, v4.4.1) for interactive category spending charts
- **Browser `localStorage`** for offline-friendly client-side persistence
- **GitHub Pages** for free public hosting
- **Gemini & Google AI Studio** for planning, code generation, debugging, and documentation
