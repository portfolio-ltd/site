---
name: "Alertbook"
tagline: "Your bank alerts, filed into a ledger — on your phone, privately."
platforms: [ios, android]
order: 4
icon: /apps/localspend/icon.png
accent: "#F0522B"
screenshots:
  - src: /apps/localspend/screenshot-1.png
    alt: "Your bank alerts, filed for you: Home with what is left to spend, the alert inbox and the month in three lines"
  - src: /apps/localspend/screenshot-2.png
    alt: "Ask it anything: a question answered with a computed figure and the payments behind it"
  - src: /apps/localspend/screenshot-3.png
    alt: "Know your daily rhythm: Insights with the last seven days as bars and budget health"
  - src: /apps/localspend/screenshot-4.png
    alt: "Never miss a bill: what is due in the next thirty days"
  - src: /apps/localspend/screenshot-5.png
    alt: "Private by design: bank alerts are filed, everything else is skipped, with no account and no server"
  - src: /apps/localspend/screenshot-6.png
    alt: "Lovely after dark: Home in dark mode"
techStack: [Flutter, Riverpod, Drift (SQLite), Apple Foundation Models and Gemini Nano (on-device), fl_chart]
supportEmail: hello@sagarchandagarwal.com
faq:
  - q: "Does Alertbook connect to my bank?"
    a: "No — and that's the point. It never asks for bank credentials or uses an account aggregator. Instead it reads the transaction alerts your bank already sends you (SMS on Android, bank alert emails on both platforms) and parses them entirely on your device."
  - q: "How does it work on iPhone?"
    a: "iOS doesn't let apps read SMS, so on iPhone and iPad Alertbook reads your bank alert emails instead: Gmail with read-only access, or iCloud, Yahoo, Zoho and other mailboxes with an app password. You can also share an alert from Messages or Mail, set up a Shortcuts automation, or add a spend by hand. On Android you get SMS auto-import too."
  - q: "Is the AI assistant private?"
    a: "Yes. Ask works out every answer from the ledger on your phone and shows the payments behind it. On phones that have their own on-device model (Apple Intelligence on recent iPhones, Gemini Nano on some Android phones) it uses that to understand a question worded any way. Nothing is downloaded by the app and nothing leaves the phone."
  - q: "Which banks and currencies are supported?"
    a: "Alertbook is built for India: it understands alerts from major banks (HDFC, SBI, ICICI, Axis, Kotak and more) and UPI apps (GPay, PhonePe, Paytm, BHIM), and tracks amounts in ₹ INR."
  - q: "Can I export or back up my data?"
    a: "Yes — export everything to CSV, or back up to a file you save anywhere (Drive, Files, email) and restore it on any phone. Automatic backups run on your device: daily, weekly or monthly on Android, and once a day when you open the app on iPhone."
  - q: "Is it free?"
    a: "Completely free. No ads, no in-app purchases, no subscription."
changelog:
  - version: "3.0.0"
    date: "2026-12-24"
    notes:
      - "A new Home: what's left to spend, your bank alerts and the month in three lines"
      - "Bills: what's due in the next 30 days, with a reminder the morning before"
      - "Ask, rebuilt: every answer is computed from your ledger, with the payments behind it"
      - "Home-screen widget, and a two-column layout on iPad"
      - "Import a bank statement (CSV) to fill in older months"
      - "More bank alerts recognised; separate payments with identical alerts are no longer merged"
  - version: "2.9.0"
    date: "2026-11-18"
    notes:
      - "LocalSpend is now Alertbook, with a new icon and a flatter, lighter design"
      - "Home leads with your bank alerts: how many were filed this month, and a tap to read new ones"
      - "A quicker start: four screens, with your own numbers on the last one"
      - "Bill and budget alerts you can switch on in Settings"
      - "More bank alerts recognised, and fewer false ones from shops and friends"
      - "Other mailboxes (iCloud, Yahoo, Zoho), receipt photos and split bills"
      - "Exports leave out hidden duplicates; iPad sharing fixed"
      - "Clear all data now removes every trace, including the Ask model"
  - version: "2.8.0"
    date: "2026-10-25"
    notes:
      - "Fresh light design, with a full monthly ledger grouped by day"
      - "Insights follow the month you pick: daily chart, six-month trend, category changes"
      - "Search, edit, delete and re-categorise any transaction"
      - "Duplicates and card-bill payments no longer inflate totals"
      - "Backups keep income, duplicates and exclusions exactly"
      - "Better merchant detection for HDFC UPI alerts; app lock works with PIN-only phones"
  - version: "2.7.1"
    date: "2026-08-09"
    notes:
      - "Fixed AI model download issues"
  - version: "2.7.0"
    date: "2026-08-06"
    notes:
      - "Improved SMS transaction parsing"
  - version: "2.5.0"
    date: "2026-08-01"
    notes:
      - "Redesigned minimal UI"
      - "Smarter duplicate detection across SMS and Gmail"
      - "Gmail HTML bank-alert parsing"
      - "Fixed credits being counted as spend"
  - version: "2.4.1"
    date: "2026-04-17"
    notes:
      - "Recurring payment detection and subscription tracking"
      - "Encrypted backups and CSV export improvements"
---

## What it is

Alertbook (formerly LocalSpend) is a privacy-first expense tracker built for India. Instead of asking you to type in every chai and auto ride, it builds your ledger automatically — parsing the transaction SMS and email alerts your bank already sends, entirely on your device. No bank logins, no server, no account, no analytics.

It categorises transactions against 670+ known merchants, watches your monthly budget, detects recurring payments and subscriptions, and can even answer questions about your spending with an AI that runs completely offline.

## How it works

1. **Connect your alerts.** Grant SMS access on Android, or connect the inbox your bank writes to: Gmail (read-only) or another mailbox, on either platform. Alertbook recognises alerts from major Indian banks, cards, and UPI apps.
2. **Watch the ledger build itself.** Transactions appear with merchant, amount, and category — auto-matched against a built-in merchant database. Correct one once and the rule sticks.
3. **Stay on budget.** Set a monthly limit and see exactly what's left per day. Insights compare the month with the one before, show your daily rhythm, top merchants and a six-month trend.
4. **Catch the leaks.** Recurring payments are detected and predicted; subscriptions (Netflix, Spotify, Prime…) are spotted from billing emails and listed with renewal dates.
5. **Ask anything.** "How much on food this month?" gets a figure worked out from your ledger, with the payments behind it. Nothing to download, and nothing leaves the phone.
6. **Keep it yours.** App lock, receipt photos, CSV export, and backups you can save anywhere and restore. Everything lives in a local database on your phone — clear it all from Settings any time.
