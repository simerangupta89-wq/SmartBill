# SmartBill Offline

A local, single-device billing app built with React, TypeScript, Vite and jsPDF. No Supabase account, API key, server, or internet connection is required for core billing after dependencies are installed.

## Run on Windows
1. Install Node.js LTS.
2. Extract this folder.
3. Open the folder containing `package.json` in VS Code.
4. In Terminal run `npm install` (internet is needed once to download packages).
5. Run `npm run dev` and open the local URL shown by Vite.

## Features
- Shop profile stored locally
- Customer and product create/edit/delete
- Multi-item invoices and per-item GST rates
- Intra-state CGST/SGST and inter-state IGST calculation
- Discount, paid amount and balance due
- PDF invoice download
- Local invoice history
- Udhaar ledger and payment recording
- JSON backup and restore
- WhatsApp click-to-chat message (internet required; PDF must be attached manually)

## Important limitations
- Data is stored in this browser's local storage on this computer. It is not cloud-synced and is not shared across devices or browsers. Export backups regularly.
- This offline edition is designed for one shop profile per browser installation. It does not provide secure multi-shopkeeper authentication or cloud accounts.
- WhatsApp cannot deliver messages or attach PDFs automatically while fully offline. The WhatsApp action opens a prefilled chat when internet is available; attach the downloaded invoice PDF manually.
- GST settings and invoice format should be reviewed by an accountant for the shop's tax situation before issuing real tax invoices.
