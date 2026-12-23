# Kaiva (Kaivo)

Zero-dependency voice companion app with two supported modes:

1. **Live Server Mode (`server.js`)** — Node.js `>=22.13` (`node:sqlite`), serves the embedded web app along with `/owner`, `/business`, `/privacy`, Smart AI chat (`/api/chat`), Gemini natural voice (`/api/tts`), anonymous k-anonymous insights (`/api/insight`), ads/affiliates (`/api/placements`, `/go/:id`), Google OAuth, and PayPal checkout + webhooks.
2. **Static Mode (`index.html`)** — Offline-capable single-page voice companion with browser speech recognition/synthesis, local timers, to-do list, calculator, `ads.json` partner placements, and PWA icons (`icon-192.png`, `icon-512.png`, `icon-maskable.png`, `favicon.png`).

## Quick Start (Live Server)

Requires **Node.js 22.13+** (for `node:sqlite`). No `npm install` needed.

```bash
node --experimental-sqlite server.js
```

Configure environment variables from [`.env.example`](.env.example) in your host (Railway / Render / VPS). **Never commit real keys to GitHub.**

| Feature | Required Env Vars |
| --- | --- |
| Owner Login (`/owner`) | `OWNER_EMAIL`, `ADMIN_PASSWORD` (10+ chars) |
| Owner 2FA (TOTP) | `OWNER_TOTP_SECRET` (optional, recommended) |
| Smart AI Chat (`/api/chat`) | `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL` |
| Natural Voice TTS (`/api/tts`) | `TTS_API_KEY` (or Google `AI_API_KEY`) |
| Business Google Login | `PUBLIC_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| PayPal Checkout | `PUBLIC_URL`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` |
| PayPal Webhook | `PAYPAL_WEBHOOK_ID` |

## Security Protections Included

- Strict `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `HSTS`, `COOP`, `CORP`, `Permissions-Policy` (`microphone=(self), geolocation=(self)`).
- Timing-safe password & TOTP comparison (`crypto.timingSafeEqual`).
- CSRF protection (`X-Requested-With: sahachar`) on mutation routes and signature verification on PayPal webhooks.
- PayPal webhook validates **both** amount and currency code, with fetch timeouts and atomic SQLite transactions for payment state and ad approvals.
- Host-header validation when `PUBLIC_URL` is unset (always set `PUBLIC_URL` in production).
- Strict HTTPS URL validation (`safeHttpsUrl`) rejecting non-HTTPS, embedded credentials, localhost, and private/metadata IP ranges.
- CSV formula injection neutralization in `toCsv()`.
- Rate limiting on public, login, checkout, AI, TTS, and download routes.
- K-anonymity threshold (`K_ANON >= 5`, default `20`) for anonymous trend reports.
