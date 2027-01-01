# Boss Expense

An Android app that notices your UPI and bank payments, asks you out loud what each one was for, and keeps the record.

## [Download the app](https://github.com/luckylucifer2005/boss-expense-app/raw/main/BossExpense.apk)

Version 1.3, for Android 8 or newer.

## Install

1. Open the link above on your Android phone and open the downloaded file.
2. If Android asks, allow your browser to install apps. You may see a warning because the app isn't from the Play Store.
3. Open **Boss Expense** and tap **Allow** next to each step on the setup screen. You can also do this later in **Settings**.

If Android says a setting is restricted, open the phone's Settings > Apps > Boss Expense > ⋮ > **Allow restricted settings**, then try again.

To update, install the newest version over the old one. Don't uninstall first, or your expenses will be lost. The app tells you when a new version is out.

Moving to a new phone? Use **Settings > Export CSV** on the old one and **Import CSV** on the new one.

## Small payments

Many banks now send only an email for payments up to ₹500. Turn on email alerts in your bank's app, and notifications in your mail app, so these are noticed too.

## Your data

- With notification access on, the app checks notifications from Google Pay, PhonePe, Paytm, BHIM, CRED, Amazon, Truecaller, Google Messages, Samsung Messages your default messages app, and the main bank apps for payments.
- It also checks notifications from Gmail, Outlook, Samsung Email and Yahoo Mail, because many banks no longer send an SMS for payments up to ₹500. It uses only mail whose sender name looks like a bank, and ignores the rest. It never opens your inbox.
- Expenses are kept on your phone. There is no server and no account.
- They leave your phone only if you connect a Google Sheet, export a file, or have Android's own backup switched on.
- Spoken answers are turned into text by your phone's speech service, which may send the audio to its provider, such as Google.
- About once a day, the app checks this page's repository for a newer version. It sends none of your data.
