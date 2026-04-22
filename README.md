# Household Expense Tracker 💸

A comprehensive, real-time shared dashboard designed to manage monthly household finances. This application helps track income, monitor categorical expenses, and seamlessly roll over recurring bills from month to month, ensuring you always stay on top of your net balance.

## 🎯 Purpose

Managing shared household expenses can be chaotic. This tool centralizes financial tracking, providing a clear, month-by-month breakdown of where your money is going. With interactive summaries and smart recurring entry management, it takes the spreadsheet-headache out of personal finance.

## ✨ Key Features

* **🔒 Secure Authentication:** Private, authenticated access powered by Firebase Email/Password Auth.
* **🔄 Smart Roll-Over:** Easily carry forward all "Recurring" expenses (like rent, subscriptions, and utilities) to the next month with a single click.
* **📊 Interactive Summaries:** Click on the "Total Income" or "Total Expenses" cards to view a detailed, dynamically generated breakdown by category.
* **📅 Month-by-Month Navigation:** Travel back in time to review past months or look ahead. Past months automatically default to a clean summary view.
* **📑 Tabbed Interface:** Cleanly separates "Recurring" bills from "One-Off" purchases for better visibility.
* **🕵️ Hidden Admin & Bulk Edit Mode:** A secret developer toggle to manage the database directly from the UI.

## 🛠️ Tech Stack

* **Frontend:** HTML5, Tailwind CSS (via CDN)
* **Logic:** Vanilla JavaScript (ES6 Modules)
* **Backend as a Service (BaaS):** Firebase V11 (Firestore Database, Firebase Authentication)
* **Design System:** Custom UI components and modals (no native browser alerts/prompts)

## 🚀 How to Run Locally

This application runs entirely in the browser. No Node.js environment or build steps are required.

1. Clone the repository:
   ```bash
   git clone [https://github.com/ccaannozturk/household-expense-tracker.git](https://github.com/ccaannozturk/household-expense-tracker.git)
