# MoneyWise 🪙 – Pocket Money and Savings Tracker

**IAIB 2026 · Problem Statement 01 · Financial Literacy**

Hi! I am **Niraj Singha**, a first-year student at Deshabandhu Bidyapith HS School. This is my project for IAIB 2026.

- **Live app:** https://codespheretech146-hash.github.io/moneywise-/
- **Video:** https://YOUR-VIDEO-LINK-HERE

## Why I made this

Pocket money finishes very fast, and most of the time I don't even know where it went. I think many students have the same problem. So I made **MoneyWise**, a simple app that shows where your money goes and helps you save for something you really want.

You don't need to login or sign-up. Just open it and start. All your data stays in your own browser.

## Meet Penny

Penny is a small coin friend who lives on the home screen. She gives advice using your own data, like "Try needs first!" or "You are a saving superstar!". If you can't read well or don't want to read, press **Listen** and she will say it out loud. She is happy when you save well and worried when you overspend.

Below Penny is the savings buddy. It can be a **jar**, a **piggy bank**, a **rocket** or a **plant**. It fills up and grows when you save more, and it shows confetti when you reach your goal.

## The 6 required features

**F1 – Add an entry**
You can add the date, money in or out, category, amount (₹) and a small note. The app stops you if a field is empty, the amount is zero or negative, or the date is in the future. For expenses you also choose if it was a *need* or a *want*.

**F2 – Saved history**
All records show newest first. They stay saved even after I refresh or close the browser, because the data is stored in the browser (localStorage).

**F3 – Edit and delete**
I can fix a wrong entry or delete it. After deleting there is an **Undo** button. The totals, charts, progress and alerts change immediately.

**F4 – Filter or search**
I can filter by category, money in or out, and date range. There is also a search box for notes.

**F5 – Goal and dashboard**
I set a goal name, a target amount and a target date. The dashboard shows total money received, total spent, current balance, a spending chart by category, a last-7-days chart and a progress bar.

**F6 – Smart alerts**
Alerts change when my data changes. For example:
- "Save ₹55 a day to reach your goal in 20 days."
- "Snacks are 45% of your spending."

There are also alerts for the last 7 days (today and the 6 days before), for days with no entries, and for the monthly budget.

## Extra features I added

- **Insights tab:** a money health score out of 100 with stars, level and XP, needs vs wants chart, 14-day spending graph, average spending per day, biggest expense, and a guess of the date I will reach my goal.
- **Badges:** 8 badges to collect, plus milestones at 25%, 50%, 75% and 100%.
- **Monthly budget** and **no-spend streak**.
- **Settings:** change the currency symbol, budget and alert limits.
- **Sound effects** (can be turned off with the bell button) and **dark mode**.
- **No fixed data:** the app starts empty. You type your own categories and it remembers them.
- Works on **phone and laptop**, with an Android-style bottom menu.

## Screenshots

| Home | Smart alerts and charts |
|---|---|
| ![Home screen with Penny and the savings jar](screenshots/home.jpg) | ![Smart alerts and spending chart](screenshots/alerts.jpg) |

| Add an entry | History |
|---|---|
| ![Add entry form](screenshots/add.jpg) | ![History with filters](screenshots/history.jpg) |

| Savings goal and settings | Insights |
|---|---|
| ![Goal and settings screen](screenshots/goal.jpg) | ![Money health score](screenshots/insights.jpg) |

## Tools I used

- **AI tool:** Claude (by Anthropic). It helped me write and fix the code.
- **Languages:** HTML, CSS and JavaScript in one single file. No framework and no chart library. The charts and animations are made with SVG and CSS.
- **Fonts:** Bricolage Grotesque and DM Sans (Google Fonts).
- **Browser features:** localStorage (to save data), Web Audio (sounds) and Speech Synthesis (Listen button).
- **Hosting:** YOUR-HOSTING-SERVICE

## Privacy

- Everything is saved only in your browser. Nothing goes to any server.
- I used only sample or fictional data. Please don't enter real personal details.
- There are no passwords or API keys in this repository.

## Files

```
index.html     the whole app
README.md      this file
screenshots/   pictures used above
```

## What I want to add next

- A parent mode with a PIN
- Weekly saving challenges
- An AI money coach that gives tips from a student's own spending
- Download records as a file

## By

Niraj Singha · Deshabandhu Bidyapith HS School · IAIB 2026
