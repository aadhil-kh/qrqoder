# QRQoder - Issue Tracker

> **This repository is the official issue tracker for [QRQoder](https://apps.apple.com/app/id6824455141), a QR code generator for iPhone, iPad, Mac and Linux.**
> The app's source code is **not open source** and is not hosted here.

---

## About the App

**QRQoder** makes QR codes that look like your brand and still scan everywhere. Choose what the code does, style it and export it, all on your device. It supports **30+ code types**, a design editor that checks every code as you work, bulk generation from spreadsheets, and vector export, with no account and no tracking.

| Platform | Where to get it |
|---|---|
| iPhone, iPad and Mac | [App Store](https://apps.apple.com/app/id6824455141) (coming soon) |
| Linux | Flathub, as **QR Qoder** (coming soon) |

A Windows version on the Microsoft Store may follow.

[![Download on the App Store](https://devtpro.app/assets/media/app-store.svg)](https://apps.apple.com/app/id6824455141)

---

## Features

This list describes the App Store version. [On Linux](#on-linux) covers what differs there.

- **30+ Code Types**: Website, Text, Email, Phone, SMS, Wi-Fi, Contact (vCard), Calendar Event, Location, WhatsApp, Telegram, Signal, Zoom, Teams, Google Meet, one-time passwords (TOTP/HOTP), and payments such as SEPA transfers, Swiss QR-bills, UPI and Bitcoin
- **Input Checks**: Every form checks what you type and says what to fix before you share a code
- **Design Editor**: Body, eye-frame and eye-center shapes, solid colors and gradients, transparent backgrounds, your own logo or a built-in icon, and frames with your own call to action
- **Scan Guidance**: Contrast, error correction, logo size and data density are checked as you design, with clear advice when a code might not scan
- **Templates**: Built-in templates, plus your own to reuse a design
- **Library**: Saved codes stay fully editable, with favorites, search and filters
- **Bulk Generation (Pro)**: Turn a CSV, TSV or Excel spreadsheet into hundreds of codes in one run, with every row checked first
- **Export**: PNG and JPEG at any size; SVG and PDF vector files (Pro); save to Photos or Files, or share
- **7 Languages**: English, German, Spanish, French, Italian, Japanese and Portuguese (Brazil)
- **Private and Offline**: Codes are made on your device; no account, analytics, advertising or tracking

### On Linux

QR Qoder for Linux is its own desktop app, built on the same QR engine. Compared with the list above:

- **QR Reader**: Reads the codes in image files and whole folders, and exports what it finds as CSV or XLSX
- **Bulk Generation (Pro)**: From CSV, XLSX or ODS files
- **Export**: PNG, JPEG and BMP; SVG, PDF, images over 1024 pixels and printing (Pro)
- **Frames (Pro)**: Frames need Pro on Linux
- **Language**: English only for now
- **Not available yet**: SEPA transfers and Swiss QR-bills
- **Pro**: A one-time purchase from the developer, with a license key for each computer

---

## This Repository

This repo exists solely to track **bugs, feature requests, and user feedback** for QRQoder. The app is a closed-source, commercial product distributed via the App Store and, on Linux, Flathub.

| What belongs here | What does NOT belong here |
|---|---|
| Bug reports | Pull requests with code changes |
| Feature requests | Questions about cracking / bypassing purchases |
| Codes that don't scan, with the design that caused it | Requests for the source code |
| Crash reports / reproducible issues | Off-topic discussions |
| UI/UX and translation feedback | Your license key or purchase details (never post these publicly) |

---

## Filing an Issue

Before opening a new issue, please **search existing issues** to avoid duplicates.

### Bug Report

When reporting a bug, include:
- **App version**: on iPhone, iPad and Mac, the app and QR Engine versions in Settings; on Linux, the version in About QR Qoder
- **Device and system version** (e.g., iPhone 17 with iOS 26.1, or a Mac with macOS 26.1)
- **On Linux**: your distribution, desktop (e.g., GNOME or KDE Plasma), whether it runs on Wayland or X11, and how you installed the app
- **App language**, if the problem is in the wording
- **Steps to reproduce** the issue
- **Expected behavior** vs. **actual behavior**
- **Screenshots**, if applicable

If a code doesn't scan, say which code type and design you used and which scanner or phone you tried. **Don't post a code that contains a password, payment detail or other private information**: anyone who sees it can read it.

### Feature Request

When requesting a feature, include:
- A clear description of the feature
- The problem it solves or the use case it addresses
- Any examples or references that help illustrate the idea

### Email

You can also write to [me@aadhil.dev](mailto:me@aadhil.dev), or use **Send Feedback** in the app's Settings (**Support & feedback** in Preferences on Linux). Use email for anything about a license key or a purchase.

---

## Support & Links

| Resource | Link |
|---|---|
| App Store Listing | [QRQoder](https://apps.apple.com/app/id6824455141) (coming soon) |
| Flathub Listing | QR Qoder (coming soon) |
| Privacy Policy (iPhone, iPad and Mac) | [aadhil.dev/qrqoder-apple/privacy](https://aadhil.dev/qrqoder-apple/privacy) |
| Privacy Policy (Linux) | [aadhil.dev/qrqoder-linux/privacy](https://aadhil.dev/qrqoder-linux/privacy) |
| Report an Issue | [Open an Issue](../../issues/new/choose) |
| View All Issues | [Issue Tracker](../../issues) |

---

## License

The app is a proprietary, commercial product. This repository (the issue tracker) does not contain any source code and is provided solely for community feedback and support.
