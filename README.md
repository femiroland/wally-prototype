# Wally

Username-first money app prototype. Send and receive naira or crypto with a **WallyTag** (for example `@femi`), swap naira and crypto directly on the platform, deposit crypto, send to external wallets, and spend with an NGN-only virtual card.

> **Prototype only.** Every balance, rate, transaction, deposit, withdrawal and card is simulated in the browser. No real money moves and there is no backend.

## Run locally

No build step. Open `index.html`, or serve the folder:

```bash
npm run dev   # http://localhost:3000
```

Demo login: any valid email with a 6+ character password. Demo transaction PIN: `1234`.
Data persists in `localStorage`; use **Profile → Reset demo data** to start over.

## Project structure

```
index.html          App shell
assets/styles.css   Design tokens, layout, animation
assets/app.js       State, views, flows (vanilla JS)
brand/              Logo mark, wordmark, favicon (SVG)
vercel.json         Static hosting config and security headers
```

## Deploy

### GitHub
```bash
git init
git add .
git commit -m "Wally prototype"
git branch -M main
git remote add origin https://github.com/<you>/wally.git
git push -u origin main
```

### Vercel
1. Go to vercel.com/new and import the GitHub repo.
2. Framework preset: **Other**. Leave build command and output directory empty (the site is static, served from the repo root).
3. Deploy. Every push to `main` redeploys.

Or with the CLI: `npx vercel --prod`.

## Notes
- Rates are fixed sample values with a 1% spread and 0.5% fee, shown before every swap.
- Fonts load from Google Fonts; the app falls back to system fonts offline.
