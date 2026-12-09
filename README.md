# Troskovnik 1.0.0

Troskovnik is a local-first desktop application for tracking **income and expenses**, organizing them by category and account, planning monthly budgets, and producing  PDF reports.

It is built with **Rust**, **Tauri 2** and **SQLite**, with a **React 19 / TypeScript** interface. All financial data stays on the user's computer. There is no cloud account, no subscription and no remote server.

![Troskovnik 1.0.0](<Troskovnik 1.0.0/Screenshot_1.png>)

![Troskovnik 1.0.0](<Troskovnik 1.0.0/Screenshot_2.png>)

## What the application does

Troskovnik is designed for personal and small-business bookkeeping where data ownership and offline operation matter.

You can use it to:

- record income and expenses with date, category, account, payee and note;
- work with multiple currencies and historical exchange rates;
- keep separate wallets, bank accounts and cards;
- transfer money between accounts without affecting income or expenses;
- plan monthly budgets by category;
- define recurring transactions and confirm them with **Post now**;
- analyze spending on a dashboard;
- export a complete PDF report;
- export and import transactions as CSV;
- create and restore a full database backup;
- lock the application with a PIN;
- use the interface in 14 languages.

---

## Key principles

- **Local-first:** the database is a single SQLite file on your computer.
- **Portable:** the application can run from a folder next to `Troskovnik.exe`.
- **Offline:** no internet connection is required for normal use.
- **Transparent:** amounts, rates and conversions remain visible and editable.
- **Safe by default:** destructive actions require confirmation and create an automatic backup first.
- **Single instance:** two copies of the application cannot open the same database at the same time.

---

## Features

| Area | What it provides |
| --- | --- |
| Transactions | Income and expenses, date, category, account, payee, note, editing, duplication, deletion with undo, search, filters, sorting and pagination |
| Accounts | Cash, bank and card accounts; per-account balance; transfers between accounts that are excluded from income and expenses |
| Currencies | Unlimited currencies, base currency, dated exchange-rate history, automatic historical rate selection by transaction date, accurate base-currency changes |
| Categories | Separate income and expense categories, colors, icons, notes, archiving and deletion with transaction reassignment |
| Planning | Monthly budgets by category and recurring transactions with explicit **Post now** confirmation |
| Dashboard | KPI cards with previous-period comparison, trend chart, category breakdown, top payees, turnover by currency, savings rate and recent transactions |
| Reports | PDF report with optional sections: summary, category structure, periodic overview, transaction list and exchange-rate list; page numbers, header and footer |
| CSV | Export all transactions and import with automatic `;`/`,` detection, duplicate skipping and row-level error reporting |
| Demo data | Ten months of transactions, demo accounts, transfers, budgets and recurring rules; reloading replaces only demo data |
| Deleting data | **Delete all entries** removes transactions, transfers, accounts, budgets and recurring rules while preserving categories, currencies and rates; **Reset database** also restores settings |
| Backup | Full `.db` backup export and validated import with confirmation |
| Security | PIN with SHA-256 salt, failed-attempt lockout, automatic locking after inactivity, automatic backup before risky actions |
| Help | 16 topics with steps, search, category filters and visual screen previews |
| Languages | 14 languages for the interface, Help and PDF reports |
| Other | Dark and light themes, collapsible sidebar, responsive layout, onboarding, `Ctrl+N`, `Ctrl+K` command palette and `Ctrl+Enter` save |

---

## Requirements to run the prebuilt application

### Minimum

- **Windows 10 or Windows 11, 64-bit**
- **Microsoft Edge WebView2 Runtime**
- A writable folder for the application and its data
- Permission to run the signed executable

WebView2 is included with Windows 11 and is present on most Windows 10 computers through Microsoft Edge. If it is missing, install the **Evergreen WebView2 Runtime (x64)** from Microsoft.

The prebuilt portable version does **not** require:

- Node.js
- Rust
- a separate SQLite installation
- a database server
- an internet connection

---

## Getting started with the portable version

The release folder looks like this:

```text
dist-portable/
  Troskovnik.exe
  Troskovnik-CodeSigning.cer
  Instaliraj-Sertifikat.cmd
  UPUTSTVO-SERTIFIKAT.txt
  README.md
  data/
    troskovnik.db
    lang/
    backups/
```

### First launch

1. Copy the whole folder to a writable location, such as the Desktop, Documents, a USB drive or `C:\Troskovnik`.
2. Do not place it in `C:\Program Files` or another read-only location.
3. Run `Troskovnik.exe`.
4. Complete onboarding: choose language, base currency, optional PIN, and either an empty database or demo data.

On first launch the application creates `data/troskovnik.db` next to the executable.

### Moving to another computer

- To move **only the application**, copy `Troskovnik.exe`.
- To move **the application and all data**, close the application and copy the whole folder, including `data`.
- For a safe transfer, use **Settings → Backup → Create backup** and import the `.db` file on the other computer.

If the application folder is not writable, Troskovnik falls back to:

```text
%APPDATA%\com.troskovnik.desktop
```

In that case the installation is no longer fully portable.

---

## Data location

Default location:

```text
<folder containing Troskovnik.exe>\data\troskovnik.db
```

The application also supports the `TROSKOVNIK_DATA_DIR` environment variable to choose a custom data directory.

The current database path and backup options are visible in **Settings → Backup → Database location**.

### What is stored

The database contains:

- transactions;
- accounts and transfers;
- categories;
- currencies and exchange-rate history;
- budgets and recurring rules;
- settings, including theme, language and PIN hash.

The database is **not encrypted**. The PIN protects access to the application interface, not the file itself.

---

## Backup and restore

- **Create backup:** Settings → Backup → Create backup saves a consistent `.db` file.
- **Restore backup:** Settings → Backup → Import backup replaces the current database after validation and confirmation.
- Automatic backups are created before risky operations such as import, reset, demo generation and base-currency changes.
- The last ten automatic backups are kept in `data/backups`.
- Always keep an additional copy on another drive or USB device.

---

## CSV import and export

**Export:** Settings → Data → Export CSV saves all transactions as UTF-8 with a BOM and `;` separator.

**Import:** Import CSV automatically detects `;` or `,`, accepts decimal comma or dot, and skips duplicates.

Columns:

```text
date;kind;amount;currency;rate;amount_base;category;payee;note;account
```

If a row is invalid, the import is rolled back and an error with the row number is shown.

---

## How currencies are calculated

Each currency stores a **rate against the base currency**, with the date on which that rate applies.

Example:

```text
1 EUR = 117.20 RSD
```

1. When a transaction is saved, Troskovnik uses the rate valid on the **transaction date**.
2. If no rate exists for that exact date, the latest known rate before it is used.
3. If the transaction date is earlier than the first rate, the earliest known rate is used.
4. The selected rate is frozen on the transaction, so later rate changes do not alter historical amounts.
5. Changing the base currency recalculates saved rates and historical amounts by date, while original transaction amounts remain unchanged.
6. Exchange rates are entered manually; there is no automatic online rate download in the current version.

---

## Dashboard and reports

The dashboard summarizes the selected period with:

- total income, expenses and net result;
- comparison with the previous period;
- income/expense trend;
- expense and income breakdown by category;
- top payees;
- turnover by currency;
- savings rate and average monthly spending;
- recent transactions.

The PDF report can include:

- summary;
- category structure;
- periodic breakdown;
- transaction list;
- exchange-rate list.

PDF reports follow the selected language and use system TTF fonts, so Serbian Latin and Cyrillic characters are rendered correctly.

---

## Security and privacy

- The PIN is stored as a salted SHA-256 hash, never as plain text.
- After five wrong attempts, the application temporarily blocks further attempts.
- Automatic locking can be configured in Settings → Appearance.
- Risky operations create an automatic backup before changing data.
- The application prevents a second instance from opening the same database.
- No financial data is sent to the internet.
- The database is local and unencrypted; protect the computer and backup files appropriately.

---

## Languages

Supported languages:

```text
sr, sr-Cyrl, en, de, fr, es, ru, hr, hu, nb, nl, da, sl, sq
```

Language packs are stored in `data/lang/<code>/`:

```text
<code>_main.json   interface translation
<code>_help.json   Help translation
<code>_pdf.json    PDF translation
```

All 14 packs are embedded in the application and seeded automatically. Existing edited files are not overwritten. Language can be changed in **Settings → Language**.

---

## Windows SmartScreen and code signing

`Troskovnik.exe` is signed with a **self-signed** certificate.

To remove the “Unknown publisher” warning on another computer:

1. Run `Instaliraj-Sertifikat.cmd` for the current user, or
2. Manually install `Troskovnik-CodeSigning.cer` into **Trusted Root Certification Authorities** and **Trusted Publishers**.

SmartScreen may still show a warning because it relies on signer reputation. For reliable distribution without SmartScreen warnings, a **CA-issued code-signing certificate** (preferably EV) is required.


## Notes

- Initial exchange rates are only starting values; update them in **Currencies and rates**.
- Demo data can be loaded multiple times; the previous demo data is replaced automatically.
- **Delete all entries** keeps categories, currencies and rates.
- **Reset database** also restores settings and the default account.
- Use **Settings → Backup** regularly.
