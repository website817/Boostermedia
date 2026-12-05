# HEZRON WIFI CONNECT

Status: backend, Daraja sandbox integration, payment portal (`public/portal.html`), admin API, MikroTik sync.
Still to build: marketing homepage, customer dashboard, admin UI.

## Payment flow (nothing is trusted from the browser)
1. Customer picks a package in the portal and enters a phone number (validated in the browser and again on the server).
2. `POST /api/payments/stk` stores a `pending` payment, calls Daraja OAuth and STK Push.
3. Safaricom calls `MPESA_CALLBACK_URL`. The handler locks the payment row, requires ResultCode 0, a receipt number
   and an amount equal to the stored price, then creates the hotspot session in the same transaction.
   Repeat callbacks find a non-pending row and do nothing; `sessions.payment_id` is UNIQUE as a second guard.
4. If the callback is late or lost, the status endpoint queries Daraja by CheckoutRequestID (after 15s), and a 60s
   job does the same. Only a definitive ResultCode changes state. Errors leave the payment pending.
5. The MikroTik polls `/api/router/sync` and creates the hotspot user; the portal logs the customer in once the
   router has confirmed the account.

## Sandbox facts
- STK prompts in sandbox do not reach real phones. Use the Daraja simulator test number and results.
- Sandbox passkey: Daraja portal > APIs > M-Pesa Express > Simulate. Put it in `MPESA_PASSKEY`.
- Callback needs a public https URL (Render, or ngrok locally).
- Sandbox often returns errors from the query API. Rely on the callback during testing.

## Run locally
    cp .env.example .env     # fill values
    npm install
    npm run migrate          # applies sql/001 and sql/002
    ADMIN_EMAIL=you@example.com ADMIN_PASSWORD='long-password' npm run seed-admin
    npm start                # http://localhost:3000/portal.html

## Render
New Web Service > connect repo > Build `npm install` > Start `npm start` > Health check path `/health`.
Environment tab: every variable in `.env.example`. Set `MPESA_CALLBACK_URL` to
`https://<service>.onrender.com/api/mpesa/callback/<random 24+ chars>` and use the same URL in nothing else
(it is sent with every STK request). Run `npm run migrate` once in the Render shell.
Free instances sleep and can miss callbacks; use a paid instance for live trading.

## MikroTik
Files: `mikrotik/hezron-setup.rsc` (whole router config + sync job) and `mikrotik/hotspot-login.html`.
1. Plug MikroTik ether1 into a free LAN port on the Airtel W154R PLUS.
2. Reset: `/system reset-configuration no-defaults=yes skip-backup=yes`, then reconnect with Winbox (MAC address).
3. Edit `hezron-setup.rsc`: replace the 3 tokens at the top. Uncomment the WiFi block that matches your model.
4. Edit `hotspot-login.html` (REPLACE-WITH-YOUR-RENDER-HOSTNAME).
5. Winbox > Files: upload both. Import the setup. Then copy `hotspot-login.html` over `hotspot/login.html`
   (Files list: drag it into the `hotspot` folder, replacing login.html).
6. Test: join HEZRON WIFI logged out, open http://neverssl.com. The portal should open.
Note: the sync uses `check-certificate=no`, so a man-in-the-middle on the Airtel side could read the router key.
Import a CA certificate and switch to `check-certificate=yes-without-crl` when you can.
Production Daraja: complete Safaricom go-live, then change MPESA_ENV, shortcode, keys and passkey.
