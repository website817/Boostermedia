# Hezron Panel

A services-and-orders panel with wallet top-ups through **M-Pesa (Daraja STK Push)**, built entirely on GitHub and Cloudflare.

| Layer | Service | Folder |
|---|---|---|
| Frontend (static HTML/CSS/JS) | Cloudflare Pages | `frontend/` |
| API, auth, orders, M-Pesa, admin | Cloudflare Workers | `worker/` |
| Users, services, orders, transactions, payments, tickets | Cloudflare D1 | `worker/migrations/` |
| Cache, rate limits, site settings | Cloudflare KV | binding `CACHE` |
| Service images | Cloudflare R2 | binding `UPLOADS` |
| Source and automatic deploys | GitHub + GitHub Actions | `.github/workflows/` |

No Node.js-only APIs or packages are used in the Worker. It relies on Web Crypto, `fetch` and the D1/KV/R2 bindings.

## Features
- Register and log in (PBKDF2 password hashing, signed JWT sessions, login rate limiting)
- Browse services, order with wallet balance (atomic debit, automatic refunds on cancel)
- M-Pesa top-ups with STK Push, secret-path callback, idempotent crediting and a status-query fallback
- Orders, wallet history and support tickets for customers
- Admin: stats, services (with R2 image upload), orders, users and balance adjustments, ticket replies, site settings

## Project layout
```
frontend/   HTML pages, css/, js/ (config.js holds the API URLs)
worker/     src/{routes,controllers,middleware,services,utils}, migrations/, schema.sql, wrangler.toml
.github/    workflows/deploy-worker.yml
```

## Environments
| Branch | Worker | Frontend |
|---|---|---|
| `main` | `hezron-panel-api` (production) | Pages production |
| `develop` | `hezron-panel-api-dev` (sandbox M-Pesa) | Pages preview `develop.<project>.pages.dev` |

## Money
Amounts are stored as integer cents of KES (100 = KES 1.00). M-Pesa amounts are whole shillings.

## Deploy
Follow **DEPLOYMENT.md**. It is written for an Android phone and needs no computer.
