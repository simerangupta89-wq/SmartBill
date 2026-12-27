# SmartBill Offline — Setup

## Requirements
- Windows 10/11, macOS, or Linux
- Node.js 20 LTS or later
- Internet for the initial `npm install`; core app use is local after dependencies are installed

## Start
1. Extract the ZIP.
2. Open the `smartbill-offline` folder (the folder containing `package.json`) in VS Code.
3. Open Terminal → New Terminal.
4. Run:
   ```powershell
   npm install
   npm run dev
   ```
5. Open the localhost URL printed by Vite (normally `http://localhost:5173`).

## First use
1. Open **Shop profile** and enter shop details.
2. Add customers in **Customers**.
3. Add inventory in **Products**.
4. Create a bill in **New bill**, select or enter a customer, add items, choose GST mode, discount and amount paid.
5. Click **Generate & download PDF invoice**.
6. Use **Invoices** to download a saved invoice again, or open WhatsApp click-to-chat. Attach the downloaded PDF manually.
7. Use **Backup** or **Export backup** regularly. Store the JSON backup somewhere safe.

## Data and privacy
All business records are saved in this browser's local storage. Clearing browser site data can erase the records. The app does not upload information to Supabase or any cloud service. It is a single-device/single-shop-profile edition, not a secure multi-user system.

## Troubleshooting
- `ENOENT package.json`: terminal is in the wrong folder. Run `cd .\smartbill-offline` (or open the folder that actually contains `package.json`).
- `npm is not recognized`: install Node.js LTS and reopen VS Code.
- Blank page: check the VS Code terminal for Vite errors and the browser console (F12 → Console).
- PDF issue: allow downloads/pop-ups for localhost and try again.

## Limitations
WhatsApp click-to-chat requires internet and manual PDF attachment. Automated WhatsApp Business delivery requires a Meta Business account and a server-side integration, so it is intentionally not included in this offline edition. For official GST invoicing, verify tax treatment and invoice requirements with a qualified accountant.
