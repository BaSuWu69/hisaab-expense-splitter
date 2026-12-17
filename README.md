# Hisaab: Expense Splitter

A small, offline-first web app (PWA) for splitting group expenses on trips, in hostels or among flatmates, and settling up with the fewest payments.

**Live demo:** https://basuwu69.github.io/hisaab-expense-splitter/

## Features

- **Groups and members:** keep separate groups such as a trip or a flat, each with its own members.
- **Three ways to split:** equally among selected people, by exact amounts, or by percentage. The form shows a live check that the split adds up.
- **Balances:** a bar for each person shows who is owed money and who owes.
- **Settle up:** works out the payments that clear every balance, with at most *n − 1* payments for *n* people. "Mark paid" records each payment.
- **Edit and delete** any expense. A copyable text summary is handy for WhatsApp.
- **Backups:** export to a JSON file and import it back.
- **Offline PWA:** installable on your phone, with a service worker that caches the app. Data stays on the device in `localStorage`.
- **Light and dark themes** that follow the system setting.

## How the maths works

- All money is stored as **integer paise**, so ₹100 split three ways becomes 3334 + 3333 + 3333 paise, with no floating-point drift. Leftover paise go one at a time to the first people in the split, so shares always add up to the exact total.
- **Balance** for each person = what they paid − their share of every expense.
- **Settlement** is greedy: repeatedly match the person who owes the most with the person owed the most, and transfer the smaller of the two amounts. Each step clears at least one person, so it takes at most *n − 1* payments.

## Run locally

Open `index.html` in a browser. The offline cache only switches on when the app is served over HTTPS, as it is on GitHub Pages.

```
index.html      the whole app (HTML, CSS, JS)
manifest.json   install info for the PWA
sw.js           offline cache
icons/          app icons
```
