# Emergency Contact Vault

React + Vite client, Node/Express API, PostgreSQL via Prisma, payments via **Bachs** (bachs.io).

## Run it
```bash
# API
cd server && cp .env.example .env      # fill SESSION_SECRET, CONTACT_ENCRYPTION_KEY, BACHS_*
npm install && npx prisma db push && npm run dev

# Client (proxies /api to :4000)
cd client && npm install && npm run dev

# Client demo build (no backend, simulated SMS + Bachs checkout)
npm run build:demo && node build-artifact.mjs
```

## Bachs payment flow (currently switched off)
Slot purchases are disabled: the site shows "Payments are not accepted at this time." Set `PAYMENTS_ENABLED=true` (plus the `BACHS_*` and `PRICE_*` values) to turn the flow below back on; the client then shows the packages again.

1. `POST /api/payments/checkout` creates a `PENDING` SlotPurchase, then `bachs.checkoutSessions.create({ pricing, reference, metadata, success_url })`; the buyer is sent to `checkout_url`.
2. Bachs sends a signed webhook to `POST /api/webhooks/bachs`. Create the endpoint in the Bachs dashboard/API and put its signing secret in `BACHS_WEBHOOK_SECRET`.
3. The webhook is verified with `bachs.webhooks.constructEvent(rawBody, headers, secret)`. On `collection.succeeded` (status `SUCCEEDED`/`OVERPAID`) the backend matches `data.reference`, checks currency and amount, then in one transaction marks the purchase `PAID` and adds the slots. Event ids are stored so replays do nothing.
4. The browser redirect never grants slots; the `#paid` page polls `GET /api/payments/latest`.

## Things to confirm
- Bachs prices in a currency + decimal amount (default `USD`, set `BACHS_CURRENCY`). Prices in `.env` are placeholders.
- `checkout.completed` is intentionally ignored; only a confirmed collection grants slots.
- Passing `req.headers` into `constructEvent` as a `Headers` object follows the SDK docs' fetch-style example; confirm against a real sandbox delivery (`docs.bachs.io/developer-portal/local-testing`).
- Not yet tested against a live Postgres/Prisma; run the flows once in your environment.

## Telegram verification (replaces SMS)
1. Create the bot with @BotFather, then put `TELEGRAM_BOT_TOKEN` and `TELEGRAM_BOT_USERNAME` in `server/.env`. If the token ever leaks, send `/revoke` to @BotFather.
2. `POST /api/auth/register` stores the pending sign-up and returns a `t.me/<bot>?start=<token>` link. Only the hash of the token is stored.
3. The user opens the link, presses Start, and taps "Share my phone number". The bot only sends a code if the shared contact is the user's own Telegram account **and** its number equals the number typed on the site.
4. The user types the code on the site, which creates the account and links the Telegram account to it (one Telegram account per vault).
5. Password reset sends its code to that linked Telegram account. Users must have started the bot, which sign-up guarantees.
- Local development uses long polling (`TELEGRAM_MODE=polling`). In production use `TELEGRAM_MODE=webhook`, a public https `API_URL`, and a `TELEGRAM_WEBHOOK_SECRET`.
- Run `npm test` in `server` for the bot-logic tests.
- After pulling this change run `npx prisma db push` (adds `User.telegramId` and the new `OtpCode` columns).

## Security hardening
- Password policy (10+ chars, common-password and phone-number checks) on sign-up and reset: `server/src/security.js`, mirrored in `client/src/passwordPolicy.js`.
- Per-account lockout: 5 wrong passwords locks for 15 minutes (login, retrieve, delete-account). Needs `npx prisma db push` (adds `failedLogins`, `lockedUntil`).
- Origin check on all state-changing API routes; tighter limits on forgot-password and contacts; no stack traces in production logs.
- Telegram alert on every sign-in.
- Tests: `npm test`. The cross-account access test runs only with `TEST_DATABASE_URL` set to a throwaway database.
- Still on you: rotate leaked secrets, serve over HTTPS, enable DB backups, keep `CONTACT_ENCRYPTION_KEY` backed up.

## Client structure
```
client/src/
  App.jsx            routing and shared state only
  main.jsx           loads the global styles and picks the real or demo API
  api/               api.js (real backend), mockApi.js (demo, runs in the browser)
  lib/               routes.js, format.js, passwordPolicy.js
  styles/            base (tokens, type), backdrop, buttons, layout, forms
  components/        one folder per component, each with its own .css
    Brand, Header, Footer, DemoBar, Toast, Modal, Field, Msg, Pips, ContactRow, NetworkBg, Icon
  pages/             one folder per page, each with its own .css where it needs one
    Home, Auth (Login, Register, Forgot), Dashboard, Retrieve, Paid, Privacy
```
Colours, fonts and radii are tokens at the top of `styles/base.css`. Run `npm run format` in `client` to format with Prettier.

## Deploy: Vercel (client) + Render (API) + Supabase (database)
1. **Database:** already on Supabase. Run `npx prisma db push` from `server` once with the Session pooler `DATABASE_URL`.
2. **API on Render** (Web Service, root directory `server`):
   - Build command: `npm install && npx prisma generate`
   - Start command: `npm start`
   - Environment: `NODE_VERSION=22`, `NODE_ENV=production`, `DATABASE_URL`, `SESSION_SECRET`, `CONTACT_ENCRYPTION_KEY`, `CLIENT_URL` (the Vercel URL), `API_URL` (the Render URL), `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME`, `TELEGRAM_MODE=webhook`, `TELEGRAM_WEBHOOK_SECRET`, `PAYMENTS_ENABLED=false`.
3. **Client on Vercel** (root directory `client`, framework Vite): put the Render URL in `client/vercel.json`. The rewrite sends `/api/*` to Render, so the browser only talks to the Vercel domain and the session cookie stays first-party.
4. Set `CLIENT_URL` on Render to the final Vercel URL (no trailing slash) and redeploy.

## SEO
- `client/index.html` holds the title, description, canonical link, Open Graph / Twitter tags and JSON-LD structured data.
- `client/public/` holds `robots.txt` (blocks `/api/`), `sitemap.xml`, the favicon set, `og-image.png` (1200x630) and `site.webmanifest`. Vite copies them to the site root on build.
- The live address `https://emergency-contact-vault.vercel.app` is written in `index.html`, `robots.txt` and `sitemap.xml`. If you move to a custom domain, replace it in those three files.
- Only the landing page is public. Pages behind sign-in and the modals use `#` routes, which search engines treat as the same page.
