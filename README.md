# YATRA SHYAAM KE NAAM — Local Edition

A single-admin, browser-local financial ledger for the Yatra. No Docker, PostgreSQL, backend server, cloud database, or account service is used.

## Requirements
- Windows, macOS or Linux
- Node.js 20 or newer
- A modern browser (Chrome or Edge recommended)

## Run on Windows
1. Extract this ZIP to a normal folder, for example `C:\YatraShyaam`.
2. Open that folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run:
   ```powershell
   npm install
   npm run dev
   ```
5. Open the local address printed by Vite (normally `http://127.0.0.1:5173`).
6. On first launch, create your local admin username and password.

The app runs on your computer. Internet is only needed once to install npm packages; the UI itself does not require a server or cloud account. (The optional Google font import falls back to local system fonts when offline.)

## Data storage and limitations
- Ledger records and proof files are stored in the browser's **IndexedDB** on this computer and browser profile.
- The app does not transmit records to a server.
- This is intentionally a single-device, single-admin setup. It does not synchronize across devices or browsers.
- Browser storage is not encrypted by this application. The login screen is a local access barrier, not a replacement for Windows account security or full-disk encryption.
- Clearing browser site data, changing browser profiles, or resetting the computer can remove the ledger. Export a backup regularly and store it separately.
- Use **Settings → Export backup** to save a JSON backup containing entries, proof attachments and audit history. Restore using **Settings → Restore backup**.
- Export PDFs from **Reports** before sharing financial statements. Individual income entries have receipt PDF actions.
- Proof attachments accept PDF, JPG, PNG and WEBP. Browser storage quotas vary; keep files reasonably sized.

## Features
- Dashboard: total collection, expenses and remaining balance
- Income: cash, UPI, bank transfer and other methods
- Expenses: categories, vendor/payee, notes and proof attachments
- Contributor directory with contribution totals
- PDF collection, expense and complete statement reports
- Individual contribution receipt PDFs
- Activity log and void-not-delete record handling
- JSON backup and restore

## Financial recordkeeping notes
- A voided record is retained in the local ledger and excluded from totals; it is not physically erased.
- Editing an entry updates its current values. The audit log records that an update occurred, but does not preserve a full version-by-version snapshot of every previous field.
- PDFs currently use standard PDF fonts and display INR as a currency symbol when supported by the viewer; verify exported statements before distribution.
- This is a practical event ledger, not certified accounting software. Reconcile totals against actual cash and bank/UPI statements.

## Build
```bash
npm run build
```
