# BreachLens 🔍🛡️

A zero-knowledge, single-file browser utility to check email addresses, usernames, and passwords against known data breaches and infostealer logs—with **zero backend servers, zero tracking, and zero plaintext password transmission**.

🌐 **Live Demo:** `https://ruben-dsouza.github.io/breachlens/`

---

## Features

- **Email & Website Breach Scanner:** Queries the open-source [XposedOrNot API](https://xposedornot.com/) to identify historical breaches, exposure timelines, and leaked data categories (passwords, IP addresses, usernames, phone numbers).
- **Infostealer OSINT Lookup:** Checks public stealer-log indicators via Hudson Rock Cavalier OSINT to detect whether credentials from an infected machine have been indexed.
- **Zero-Knowledge Password Auditor (`k-Anonymity`):**
  - Uses the browser's native Web Crypto API (`crypto.subtle`) to compute a local SHA-1 hash of your password.
  - Sends **only the first 5 characters** of the hash to Have I Been Pwned's [Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) and matches the remaining 35-character suffix locally in browser RAM.
  - Your plaintext password never leaves your device.
- **Client-Side Bulk CSV Auditor:** Drag and drop a browser password export (`.csv`) to audit every saved login locally in memory without uploading files anywhere.
- **Exportable Security Reports:** Download clean Markdown (`.md`) or JSON (`.json`) audit summaries with prioritized remediation steps.

---

## Privacy & Architecture

- **100% Client-Side:** Built as a self-contained single-file web application (`index.html`) using vanilla HTML, CSS, and JavaScript.
- **No Analytics or Telemetry:** No cookies, localStorage persistence of sensitive inputs, or third-party tracking scripts.
- **Offline-Capable UI:** Can be downloaded and opened locally in any modern browser, or hosted statically via GitHub Pages.

---

## Quick Start

### Option 1: Use Online (GitHub Pages)
Open `https://ruben-dsouza.github.io/breachlens/` in any desktop or mobile browser.

### Option 2: Run Locally
```bash
git clone [https://github.com/ruben-dsouza/breachlens.git](https://github.com/ruben-dsouza/breachlens.git)
cd breachlens
python3 -m http.server 8080