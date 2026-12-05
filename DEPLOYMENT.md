# Deployment guide (Android phone, GitHub + Cloudflare)

You will: put the code on GitHub, create Cloudflare resources in the dashboard, add secrets to GitHub, and connect Cloudflare Pages. After that, every push deploys automatically.

**Tips for the phone:** use Chrome and switch on *Desktop site* (Chrome menu) for the Cloudflare dashboard and GitHub settings pages; long values (IDs, tokens) are easiest to copy and paste between tabs.

Wrangler does not run reliably on Android, so this setup never needs it: migrations and deploys run on GitHub's servers through GitHub Actions.

---
## 1. Accounts
1. Create a free **GitHub** account (github.com) and a free **Cloudflare** account (dash.cloudflare.com).
2. Create a **Safaricom Daraja** developer account (developer.safaricom.co.ke) and an app with the *Lipa na M-Pesa Sandbox* product. Note the Consumer Key, Consumer Secret and Passkey. Sandbox shortcode is `174379`.

## 2. Put the code on GitHub (Termux)
1. Install **Termux** from F-Droid (the Play Store version is outdated).
2. Download `hezron-panel.zip` to your phone. In Termux:
```
pkg update -y && pkg install -y git unzip
termux-setup-storage
cd ~ && unzip ~/storage/downloads/hezron-panel.zip
cd hezron-panel
git init -b main
git add -A && git commit -m "Initial commit"
```
3. On github.com create a **new empty private repository** named `hezron-panel` (no README).
4. Create a token: GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > *Generate*. Select only the `hezron-panel` repository, permission **Contents: Read and write** and **Workflows: Read and write**. Copy it.
5. Push (use the token as the password):
```
git remote add origin https://github.com/YOUR-USERNAME/hezron-panel.git
git push -u origin main
git checkout -b develop && git push -u origin develop
git checkout main
```
The first workflow run will fail until you finish steps 3 to 5. That is expected.

## 3. Create Cloudflare resources (dashboard)
In the dashboard create two of each, one for production and one for development:

| Resource | Production name | Dev name | Where |
|---|---|---|---|
| D1 database | `hezron-panel-db` | `hezron-panel-db-dev` | Storage & Databases > D1 |
| KV namespace | `hezron-panel-cache` | `hezron-panel-cache-dev` | Storage & Databases > KV |
| R2 bucket | `hezron-panel-uploads` | `hezron-panel-uploads-dev` | R2 Object Storage (needs a payment method on file; the free tier covers small use) |

Copy the two **D1 database IDs** and two **KV namespace IDs**. Also note your **Account ID** (Workers & Pages overview, right side) and your **workers.dev subdomain** (Workers & Pages > Account details).

## 4. Fill in `worker/wrangler.toml` (GitHub web editor)
Open the file on github.com, tap the pencil icon, replace every `REPLACE_ME...`:
- `REPLACE_ME_SUBDOMAIN` with your workers.dev subdomain (4 places)
- `REPLACE_ME_*_D1_ID` and `REPLACE_ME_*_KV_ID` with the IDs you copied
- `ADMIN_EMAIL` with the email you will register as the admin
- `ALLOWED_ORIGINS` with your site origins (Pages URL now, custom domain later)

Also edit `frontend/js/config.js` and replace `REPLACE_ME_SUBDOMAIN` the same way. Commit to `main`, then merge or repeat on `develop`.

## 5. Cloudflare API token
Cloudflare > My Profile > API Tokens > Create Token > *Custom token*. Permissions (all **Account** level, Edit): **Workers Scripts**, **Workers KV Storage**, **Workers R2 Storage**, **D1**. Scope it to your account. Copy the token.

## 6. GitHub secrets
Repo > Settings > Secrets and variables > Actions:
- **Repository secrets:** `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`

Repo > Settings > Environments > create **production** and **dev**. In each, add these *Environment secrets* (use different values per environment; dev uses Daraja sandbox values):

| Secret | Value |
|---|---|
| `JWT_SECRET` | long random string (40+ characters) |
| `MPESA_CONSUMER_KEY` / `MPESA_CONSUMER_SECRET` | from your Daraja app |
| `MPESA_SHORTCODE` | `174379` for sandbox, your paybill/till for live |
| `MPESA_PASSKEY` | Daraja passkey |
| `MPESA_CALLBACK_SECRET` | another long random string (it becomes part of the callback URL) |

## 7. First deploy
Repo > Actions > *Deploy Worker* > **Run workflow** (branch `main`, then `develop`). The workflow checks secrets, applies D1 migrations, deploys the Worker and uploads secrets. If any step fails the run stops and the log says why.
Check `https://hezron-panel-api.YOUR-SUBDOMAIN.workers.dev/api/health`.

After this, every push to `main` deploys production and every push to `develop` deploys the dev environment (only when files under `worker/` change).

## 8. Cloudflare Pages (frontend)
Workers & Pages > Create > **Pages** > *Connect to Git* > pick `hezron-panel`.
- Production branch: `main`
- Framework preset: **None**
- Build command: *(leave empty)*
- Build output directory: `frontend`

Save and deploy. Pages now rebuilds on every push. The `develop` branch gets its own preview URL `https://develop.<project>.pages.dev` automatically and `config.js` points it to the dev Worker. If your Pages project name is not `hezron-panel`, update `ALLOWED_ORIGINS` in `wrangler.toml` to match.

## 9. Custom domain and HTTPS
- **Site:** Pages project > Custom domains > Set up a domain. HTTPS certificates are issued automatically.
- **API (optional):** Worker `hezron-panel-api` > Settings > Domains & Routes > Add > Custom domain, e.g. `api.yourdomain.com`.
Then update `ALLOWED_ORIGINS`, `PUBLIC_API_URL` (in `wrangler.toml`) and `config.js` to the new URLs and push. The domain must be on Cloudflare DNS.

## 10. M-Pesa
- The Worker sends the callback URL itself: `PUBLIC_API_URL/api/mpesa/callback/<MPESA_CALLBACK_SECRET>`. Nothing to register for STK Push.
- Sandbox test: use the Daraja simulator phone number and PIN shown on the portal.
- Going live: complete Safaricom's *Go Live* process, then set production secrets (live shortcode, passkey, consumer keys) and make sure `MPESA_ENV = "production"`. If your shortcode is a Till, add `MPESA_TXN_TYPE = "CustomerBuyGoodsOnline"` and `MPESA_PARTYB` (the till number) under `[env.production.vars]`.

## 11. Become admin
Open your site and **register immediately** with the exact email you set as `ADMIN_EMAIL`. That account is the admin and sees the Admin page. Do this before sharing the site, because the first person to register that email gets admin rights. Then add services under Admin > Services.

## Updating the app
Edit a file on github.com (or `git push` from Termux). Cloudflare Pages and the Actions workflow deploy automatically. Day-to-day flow: push to `develop`, test on the preview URL, then merge `develop` into `main` (GitHub > Pull requests).

## Database changes
Never edit an applied migration. Add `worker/migrations/0002_something.sql`; the workflow applies new files in order before deploying.

## Troubleshooting
| Symptom | Fix |
|---|---|
| Workflow says secret missing | Add it under the right Environment (`production` or `dev`), not just repository secrets |
| "wrangler.toml still contains REPLACE_ME" | Finish step 4 |
| Authentication error in Actions | Token lacks D1, KV, R2 or Workers Scripts edit permission, or wrong Account ID |
| Login works but browser shows CORS/network error | `ALLOWED_ORIGINS` must contain your exact site origin (no trailing slash); `config.js` URL must match the Worker |
| STK prompt never arrives | Check phone format (0712345678), shortcode, passkey and `MPESA_ENV`; see Worker logs (Workers > your Worker > Logs) |
| Payment taken but wallet not credited | Open the wallet page: it re-checks with Safaricom automatically. Also confirm `PUBLIC_API_URL` is the public Worker URL |
| Bad deploy | Workers & Pages > your Worker > Deployments > *Rollback* |

## Security notes
- Secrets live only in GitHub Environments and Cloudflare; never commit them.
- Keep the repository private if it contains your real IDs.
- Rotate `JWT_SECRET` to sign everyone out; rotate `MPESA_CALLBACK_SECRET` if the callback URL leaks (redeploy so Daraja gets the new URL on the next top-up).
