# 💰 HisaabKitab

A simple and clean **expense tracker web app** built with vanilla HTML, CSS, and JavaScript. Track your income, expenses, and overall balance — all stored locally in your browser.

## 🛠️ Tech Stack

[![My Skills](https://skillicons.dev/icons?i=js,html,css&perline=5)](https://skillicons.dev)

## ✨ Features

- 🔐 **User Authentication** — Register and log in with a username & password (stored in `localStorage`)
- 📊 **Financial Overview Dashboard** — See your current balance, total income, total expense, and transaction count at a glance
- ➕ **Add Transactions** — Log income or expenses with description, amount, date, and category
- 🗂️ **Categories** — Food & Dining, Shopping, Recharge & Bills, Petrol & Auto, Utilities, Salary, Entertainment, Other
- 🔄 **Reset Transactions** — Clear all transaction history for the logged-in user
- 🚪 **Logout** — Securely log out and return to the login screen
- 💾 **Persistent Storage** — All data saved locally using `localStorage`, no backend required

## 📁 Project Structure

```
HisaabKitab/
├── index.html       # Login page & main dashboard
├── register.html    # User registration page
├── style.css         # Styling
├── script.js          # App logic (auth, transactions, dashboard)
└── README.md
```

## 🚀 Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/akashm01github/expenseTracker.git
   ```
2. Navigate into the project folder
   ```bash
   cd hisaabkitab
   ```
3. Open `index.html` in your browser — that's it, no build steps or dependencies needed!

## 🖱️ Usage

1. **Register** a new account from the registration page
2. **Log in** with your credentials
3. Click **Add Transaction** to log an income or expense
4. View your **Financial Overview** update in real time
5. Use **Reset All Transaction** to clear your history if needed

## 📌 Notes

- Data is stored per-user in the browser's `localStorage`, so it stays saved between sessions (on the same browser/device)
