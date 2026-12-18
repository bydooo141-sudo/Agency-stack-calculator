# Agency Marketing Stack Cost Calculator

A free, single-page web tool that adds up an agency's or small business's monthly marketing SaaS stack (funnels, email/CRM, booking, forms, SMS, courses) and compares it with **GoHighLevel Starter ($97/mo)** and **GoHighLevel Unlimited ($297/mo)** — showing exact monthly and annual savings, break-even, a detailed comparison table, CSV export and FAQ.

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in `index.html`)
- **Prices verified:** December 2026
- **Affiliate links:** GoHighLevel (40% lifetime recurring)
  - `https://www.gohighlevel.com/?fp_ref=byungdoo-e47b11`
  - `https://www.gohighlevel.com/pricing?fp_ref=byungdoo-e47b11`
  - All HighLevel links carry `rel="sponsored noopener"`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire calculator — self-contained HTML, CSS and JavaScript |
| `vercel.json` | Clean URLs, security headers and cache headers for Vercel |
| `robots.txt` | Allows all crawlers + sitemap URL |
| `sitemap.xml` | Single-URL sitemap |
| `README.md` | This file |

## What the calculator does

- Toggle 6 preset stack categories (ClickFunnels, ActiveCampaign/HubSpot, Calendly, Typeform, SimpleTexting, Circle/Kajabi) plus a custom "Other tool" line; every price is editable.
- Compares the total against GoHighLevel Starter ($97/mo, $970/yr) and Unlimited ($297/mo, $2,970/yr), with a monthly/annual billing switch (annual = 2 months free).
- Client sub-accounts input (1 by default): Starter includes 3 sub-accounts, so above 3 the recommendation switches to Unlimited.
- Outputs: best-fit recommendation, savings vs current stack in $/mo and $/yr, break-even card, bar chart, detailed comparison table, "What GoHighLevel replaces" table and CSV export.
- Saves the visitor's selections in `localStorage` (device only).
- SEO: meta/OG tags, `WebApplication` + `FAQPage` JSON-LD, FAQ section, sources with verification date.

## Deploy on Vercel

1. Import this repository at https://vercel.com/new
2. Framework preset: **Other** (no build command, output directory: root)
3. Deploy
4. If your Vercel URL is not `https://agency-stack-calculator.vercel.app/`, update the `Sitemap:` line in `robots.txt` and the `<loc>` in `sitemap.xml`.

## Verify the math

The calculation logic is exposed as `window.__agencyCalc` (`compute`, `buildCsv`, `TOOLS`, `HL_PLANS`, `buildDefaultState`). It was checked with `quickjs` (Python `quickjs` module) for these cases:

- default stack: $97 + $59 + $12 + $39 + $49 + $89 = **$345/mo** → Starter saves **$248/mo ($2,976/yr)**, Unlimited saves **$48/mo ($576/yr)**
- annual billing: Starter $970/yr = $80.83/mo, Unlimited $2,970/yr = $247.50/mo
- 4+ client accounts: Starter marked ineligible, Unlimited becomes the best fit
- custom price override, disabled tools, 0 tools, all prices 0
