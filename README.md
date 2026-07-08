# unbiased.ai — site repo

Pure static site. No build step, no server, no dependencies. Every page is one self-contained HTML file.

## Layout

```
index.html                      # homepage
fable/index.html                # landing page: Fable refugees
api-pricing/index.html          # landing page: API pricing lookups
ai-gateway/index.html           # landing page: gateway category
openrouter-alternative/index.html
cheapest-llm-api/index.html
assets/receipts.js              # carousel data — real gateway runs, 2026-07-07
assets/prices.json              # verified list prices (source notes in assets/PRICES-NOTES.md)
```

Pages reference only `../assets/receipts.js`, Google Fonts, PostHog, and gtag — nothing else external.

## Deploying to unbiased.ai

Currently live on GitHub Pages: https://circuitandchisel.github.io/unbiased-home/

To serve at the apex domain, either:

1. **Keep GitHub Pages**: add a file named `CNAME` containing `unbiased.ai` to the repo root, then in DNS point `unbiased.ai` A records at GitHub Pages (185.199.108.153 / .109. / .110. / .111.) and `www` CNAME at `circuitandchisel.github.io`. Enable "Enforce HTTPS" in repo Settings → Pages.
2. **Any static host** (Cloudflare Pages, S3+CloudFront, nginx): copy the tree as-is. Directory-index serving (`/fable/` → `/fable/index.html`) is the only requirement.

Canonical URLs in the pages already point at `https://unbiased.ai/<slug>/`.

## Analytics (already wired)

- **GA4**: measurement ID `G-6V6GYFE5SE` (property "unbiased.ai", account "Unbiased") on all five landing pages. Kenny has Editor access for the AdWords link.
- **PostHog**: project Unbiased (501667). Waitlist submits fire `waitlist_signup` with `variant` = per-page id (`lp-fable`, `lp-api-pricing`, `lp-ai-gateway`, `lp-openrouter-alt`, `lp-cheap-api`).

## Data provenance

- `assets/receipts.js`: 10 real prompt pairs run through llm.atxp.ai on 2026-07-07 (GPT 5.5 vs DeepSeek V4 Pro), answers untouched, costs as metered.
- `assets/prices.json`: list prices checked 2026-07-07; sources in `assets/PRICES-NOTES.md`.
- Contest numbers on pages: Run №000 (07.02.26); ledger https://bougie-atxp.github.io/unbiased-contest/
