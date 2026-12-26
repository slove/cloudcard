<p align="center"><strong>English</strong> | <a href="README.zh-CN.md">简体中文</a></p>

<h1 align="center">CloudCard 云卡</h1>

<p align="center">A self-hosted digital goods store with automatic delivery — sell license keys, membership codes and redeem codes from a single binary.</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.0.0-2563eb?style=flat-square" alt="Version v1.0.0">
  <img src="https://img.shields.io/badge/platform-linux%20amd64%20%7C%20arm64-6b7280?style=flat-square" alt="Platform Linux amd64 / arm64">
  <img src="https://img.shields.io/badge/license-proprietary-8a6d3b?style=flat-square" alt="License proprietary">
  <img src="https://img.shields.io/badge/demo-online-2ea44f?style=flat-square" alt="Demo online">
</p>

<p align="center">
  <a href="https://cloudcard.tulu.fan"><img src="https://img.shields.io/badge/Live%20Demo-cloudcard.tulu.fan-2563eb?style=for-the-badge" alt="Live Demo"></a>
  <a href="../../releases"><img src="https://img.shields.io/badge/Download-Free%20Edition-374151?style=for-the-badge" alt="Download"></a>
  <a href="https://cloudcard.tulu.fan/pricing"><img src="https://img.shields.io/badge/Pricing-Free%20%2F%20Pro%20%C2%A5268-374151?style=for-the-badge" alt="Pricing"></a>
</p>

CloudCard is a self-hosted auto-delivery store for digital goods. It ships as
one static binary with the web frontend embedded and SQLite storage built in —
no database server or runtime to install first. Buyers pay, the card secret is
delivered automatically, and they can retrieve it anytime with their order
number and email. Your data stays on your own server.

## Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/en/home-light.png" alt="Storefront, light theme" width="100%"><br><sub>Storefront — light</sub></td>
    <td align="center" width="50%"><img src="docs/screenshots/en/home-dark.png" alt="Storefront, dark theme" width="100%"><br><sub>Storefront — dark</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/en/admin-dashboard.png" alt="Admin dashboard" width="100%"><br><sub>Admin dashboard</sub></td>
    <td align="center"><img src="docs/screenshots/en/admin-license.png" alt="License activation" width="100%"><br><sub>License activation</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/en/pricing.png" alt="Pricing page" width="100%"><br><sub>Pricing</sub></td>
    <td align="center"><img src="docs/screenshots/en/home-mobile.png" alt="Storefront on mobile" width="230"><br><sub>Mobile</sub></td>
  </tr>
</table>

## Features

- **Storefront** — product list with categories and search; when you only sell
  one product, the homepage automatically becomes a single-product page with
  plan cards, so the store never looks empty. Product detail checkout, a
  payment-waiting page that polls for confirmation, a delivery page, and
  order lookup by order number + email.
- **Light / dark theme and mobile layout** — follows the system theme with a
  manual toggle that remembers your preference; single-column layout and a
  sticky buy bar on phones.
- **Merchant admin** — dashboard, products and plans, card inventory with
  bulk import and masked display, orders (re-deliver / refund marking),
  coupons, payment settings, site settings, API access, audit log, license activation.
- **Delivery correctness** — stock is reserved transactionally at checkout, so
  concurrent orders cannot oversell; payment callbacks are idempotent, so a
  repeated notification never delivers twice; card secrets are stored
  AES-GCM encrypted; unpaid orders release their reserved stock on timeout.
- **Delivery email** — configure SMTP (host/port/account/password/from,
  STARTTLS or SSL) under Site settings; card codes are emailed to buyers
  automatically in Chinese or English, with automatic retries and a test
  email button.
- **Account security** — hashed admin password, server-side sessions, login
  rate limiting. The release build has no default password: one is generated
  randomly on first start and printed to the log, or preset via
  `ADMIN_PASSWORD`.

## Free vs Pro

| | Free | Pro (¥268 one-time, ≈ $40) |
|---|---|---|
| Products | Up to 10 | Unlimited |
| Orders | Up to 300 / month | Unlimited |
| Payment channels | 1 channel | Multiple channels |
| Coupons | — | ✓ |
| Statistics | Basic overview | Product sales report + CSV order export |
| API / Webhook | — | ✓ |
| Footer branding | "Powered by CloudCard" shown | Removable |
| License | Free to use | Lifetime use, no subscription or renewals, up to 3 deployments |

Pro is a one-time purchase through Creem (¥268, billed in USD ≈ $40) —
lifetime use, no subscription and no renewals. After payment the license key
is emailed to you; enter it on the admin License page to activate. One
license can activate up to 3 deployments at the same time.

**[Buy Pro on Creem](https://www.creem.io/product/prod_2dng5JBQYOp2UpMNum9oc1)**

Details: [pricing page](https://cloudcard.tulu.fan/pricing).

## Quick start

### Option 1: Binary (recommended)

Download `cloudcard-linux-amd64` or `cloudcard-linux-arm64` for your
architecture from [Releases](../../releases), verify the checksum, and run:

```bash
sha256sum -c SHA256SUMS
chmod +x cloudcard-linux-amd64
mkdir -p /opt/cloudcard/data
ADMIN_PASSWORD='change-to-a-strong-password' \
SECRET_KEY='change-to-a-long-random-string-and-back-it-up' \
DATA_DIR=/opt/cloudcard/data \
PUBLIC_BASE_URL=https://shop.example.com \
./cloudcard-linux-amd64
# Open http://your-server:8080 — admin login at /admin/login
```

For production, run it under systemd behind Nginx/Caddy for HTTPS:

```ini
[Unit]
Description=CloudCard
After=network.target

[Service]
WorkingDirectory=/opt/cloudcard
Environment=ADDR=127.0.0.1:8080 DATA_DIR=/opt/cloudcard/data
Environment=ADMIN_PASSWORD=change-to-a-strong-password SECRET_KEY=change-to-a-long-random-string
Environment=PUBLIC_BASE_URL=https://shop.example.com
ExecStart=/opt/cloudcard/cloudcard-linux-amd64
Restart=always

[Install]
WantedBy=multi-user.target
```

### Option 2: Docker

Download this repo's `docker-compose.yml`, edit the password, secret key
and domain in it, then start with one command — the container downloads
the matching release binary and verifies its SHA256 automatically:

```bash
docker compose up -d
```

All data lives in `./data` (SQLite database and key file) — back up that
directory to back up the store. **If `SECRET_KEY` is lost, encrypted card
secrets cannot be decrypted. Back it up.**

### Configuration (environment variables)

| Variable | Default | Description |
|---|---|---|
| `ADDR` | `:8080` | Listen address |
| `DATA_DIR` | `./data` | Data directory (database, key file) |
| `ADMIN_USERNAME` | `admin` | Admin username, set on first init |
| `ADMIN_PASSWORD` | empty | Admin password on first init; empty = random, printed to log |
| `SECRET_KEY` | empty | Card encryption key; empty = key file generated in `DATA_DIR` |
| `PUBLIC_BASE_URL` | empty | Public site URL (payment callback URLs are built from it) |
| `LICENSE_MODE` | `creem` | License verification mode; activation reports a clear error if unconfigured |
| `TRONGRID_API_KEY` | empty | Optional TronGrid API key for USDT on-chain lookups (higher limits) |

## Live demo

- Storefront: https://cloudcard.tulu.fan — you can place an order with the
  demo payment flow; nothing is actually charged.
- Admin: account `demo` / password `demo123` — read-only browsing, card
  secrets and payment keys are masked, demo data resets every 6 hours.
- Pricing: https://cloudcard.tulu.fan/pricing

## Payments and licensing

Money from your sales goes through **your own** payment channels — it never
passes through CloudCard:

- **Alipay / WeChat Pay** — via an EPay-compatible aggregator gateway
  (individuals generally cannot open official Alipay/WeChat merchant accounts,
  so an aggregator is the usual route). Fill in the gateway URL, merchant PID
  and key under Admin → Payment settings and enable the channel. Set
  `PUBLIC_BASE_URL` so the gateway can reach the callback; delivery happens
  automatically once the callback signature verifies. CloudCard also polls
  the gateway for paid orders, so a lost callback still delivers, and
  buyers land back on the delivery page after paying.
- **USDT (TRC20)** — enter a receiving address, exchange rate and
  confirmation count under Admin → Payment settings. Each order gets an
  exact amount with a unique decimal tail; CloudCard watches the chain,
  matches payments by amount, and delivers once confirmed. Late payments
  on expired orders are delivered automatically too.
- If no channel is configured, checkout fails with a clear error and does
  not reserve stock.

Activating Pro:

1. [Buy Pro on Creem](https://www.creem.io/product/prod_2dng5JBQYOp2UpMNum9oc1); the license key is emailed to you after payment.
2. Sign in to the admin, open the License page, enter the key and activate.
   No domain binding — an optional deployment identifier just tells your
   deployments apart.
3. Free-edition limits are lifted immediately. One license activates up to
   3 deployments; to move servers, deactivate the old deployment first to
   free a slot, then activate the same key on the new server.

## FAQ

**How long does the buyout last?** Lifetime use. ¥268 once (≈ $40), no
subscription and no renewals — the license never expires.

**How many deployments can I activate?** Up to 3 at the same time with one
license. Moving servers? Deactivate the old deployment in its admin to free
a slot, then activate the same key on the new server.

**Is the free edition enough to start?** 10 products, 300 orders/month and
one payment channel — enough to validate a store. Upgrade later without
losing data.

**Where is my data?** Entirely on your server, in `DATA_DIR` (SQLite).
Backing up that directory backs up everything; copy it to migrate.

**Refunds?** Within 14 days of purchase, if the license has not been
activated. See the terms on the purchase page.

**How do buyers get their card?** Delivery is instant after payment — the
card is shown on the payment completion page, and buyers can retrieve it
any time on the order lookup page with their order number + email.

## License

This repository contains product documentation, screenshots and free-edition
binaries only; the source code is not public. Use of the software is governed
by [LICENSE](LICENSE); the official terms on the website prevail.

## API (Pro)

Generate a token under Admin → API (shown once, stored hashed, revocable),
then send `Authorization: Bearer <token>` (max 120 requests/minute):

- `GET /api/v1/products` — products, plans, stock and sales
- `GET /api/v1/orders?page=1&page_size=20&status=delivered` — orders (paginated)
- `GET /api/v1/orders/{order_no}` — one order, including delivered cards

Webhook: configure a callback URL and signing secret under Admin → API.
After a successful payment CloudCard POSTs an `order.paid` event (order +
card codes) with an `X-CloudCard-Signature` HMAC-SHA256 header and retries
on failure.
