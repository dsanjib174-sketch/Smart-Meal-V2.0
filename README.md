# Smart Meal V2.0 — development prototype

## Render deployment
1. Extract ZIP. Upload the contents of `smart-meal` (not the ZIP) to the root of your GitHub repository. Replace V1 files.
2. In Render, create or open a Node Web Service linked to the repository, branch main.
3. Root Directory: leave blank if package.json is at repository root; otherwise enter its actual parent folder.
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Environment variables:

| Key | Value |
|---|---|
| NODE_VERSION | 22.16.0 |
| DEMO_MODE | 1 |
| ADMIN_KEY | generate a unique strong secret |
| CLIENT_KEY | generate a different strong secret |
| STAFF_KEY | generate a different strong secret |
| CLIENT_NAME | Demo Client |

PORT is supplied by Render. No DATABASE_URL required. Save and choose Manual Deploy > Clear build cache & deploy. Open the service URL. Use a restricted test environment only; demo orders are not real payments. SQLite is ephemeral on Render free services; data may disappear on restart or deploy. Back up existing database before replacing code. Existing databases retain their existing menus; fresh databases start empty.

## Login
Select the role in the username dropdown and enter the matching environment secret. For local testing only, defaults are:
- Super Admin: admin / local-demo-admin
- Client Admin: client / local-demo-client
- Outlet Staff: staff / local-demo-staff
Never use these defaults on a publicly accessible deployment. The username is a role selector, not a separate user account. Client and staff are limited to the single CLIENT_NAME configured on the server; staff can access all outlets of that client. This is not full multi-tenant authentication.

## Local startup
Install Node 22.16 or newer compatible release. In PowerShell: `$env:DEMO_MODE='1'` then `npm start`. Open http://localhost:3000.

## First use
1. Sign in as Super Admin. Open Outlets, create an outlet with client name matching CLIENT_NAME (default Demo Client), brand, state, city, outlet name and unique code.
2. Open Menu & stock, choose outlet, enter food name, price in rupees, quantity, date and optional advance ordering. Publish. No sample menu is automatically created.
3. Sign out. Enter outlet code under guest ordering or open the guest ordering link from Outlets. Choose pickup date and quantities, confirm simulated payment. Copy collection token.
4. Sign in as staff. Kitchen > Start preparation > Mark ready. Counter > select outlet > paste token > Validate > Confirm handover. Duplicate collection is rejected.
5. Admin/client can initiate simulated full refund in Kitchen before collection. Overview provides period and location filters. No cash payment option.

## Limitations
Responsive browser application, not a native Android/iOS app. Payment/refund simulation only; no live gateway, wallet, actual QR generation/scanning, partial refunds, franchise hierarchy, individual accounts or production-grade security. Reports are basic and filters are not cascading. Existing V1 database is compatible but not automatically cleaned. Do not use for real customer transactions. Production requires proper authentication, tenant isolation, persistent database, payment provider and security testing.
