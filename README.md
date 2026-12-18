# Agency Marketing Stack Cost Calculator

A free, single-page web tool that adds up an agency's or small business's monthly marketing SaaS stack (funnels, email/CRM, booking, forms, SMS, courses) and compares it with **GoHighLevel Starter ($97/mo)** and **GoHighLevel Unlimited ($297/mo)** — showing exact monthly and annual savings, break-even, a detailed comparison table, CSV export and FAQ.

A second page, **CRM Seat & Contact Scaling Cost Calculator** (`/crm-seat-calculator`), compares the cost of five CRM/email platforms (GoHighLevel, HubSpot Marketing Hub / Sales Hub, ActiveCampaign, Pipedrive, Mailchimp) at a chosen seat count and contact list size — base plan, per-seat charges and contact tiers.

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in each HTML file)
- **Pages:** `/` (Agency Stack Calculator) and `/crm-seat-calculator` (CRM Seat & Contact Calculator) — linked to each other via the top nav
- **Prices verified:** December 2026
- **Affiliate links:** GoHighLevel (40% lifetime recurring)
  - `https://www.gohighlevel.com/?fp_ref=byungdoo-e47b11`
  - `https://www.gohighlevel.com/pricing?fp_ref=byungdoo-e47b11`
  - All HighLevel links carry `rel="sponsored noopener"`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The agency stack calculator — self-contained HTML, CSS and JavaScript |
| `crm-seat-calculator.html` | CRM Seat & Contact Scaling Cost Calculator (`/crm-seat-calculator`) — self-contained HTML, CSS and JavaScript |
| `vercel.json` | Clean URLs (`cleanUrls: true`), security headers and cache headers for Vercel |
| `robots.txt` | Allows all crawlers + sitemap URL |
| `sitemap.xml` | Sitemap with both calculator URLs |
| `README.md` | This file |

## What the calculator does

- Toggle 6 preset stack categories (ClickFunnels, ActiveCampaign/HubSpot, Calendly, Typeform, SimpleTexting, Circle/Kajabi) plus a custom "Other tool" line; every price is editable.
- Compares the total against GoHighLevel Starter ($97/mo, $970/yr) and Unlimited ($297/mo, $2,970/yr), with a monthly/annual billing switch (annual = 2 months free).
- Client sub-accounts input (1 by default): Starter includes 3 sub-accounts, so above 3 the recommendation switches to Unlimited.
- Outputs: best-fit recommendation, savings vs current stack in $/mo and $/yr, break-even card, bar chart, detailed comparison table, "What GoHighLevel replaces" table and CSV export.
- Saves the visitor's selections in `localStorage` (device only).
- SEO: meta/OG tags, `WebApplication` + `FAQPage` JSON-LD, FAQ section, sources with verification date.

## CRM Seat & Contact Scaling Cost Calculator (`/crm-seat-calculator`)

- Inputs: team seats (1–50), contact list size (500–100,000), billing (monthly / annual) and which HubSpot hub to compare (Marketing Hub / Sales Hub).
- Compares the cheapest fitting plan of **GoHighLevel** (Starter, $97/mo or $970/yr, unlimited contacts & users), **HubSpot Marketing Hub** (Starter $20/seat list with 1,000 contacts then $50/1,000; Professional $800–$890/mo + $45–$50/seat + $250/5,000 contacts; Enterprise $3,600/mo + $75/seat + $100/10,000 contacts) or **HubSpot Sales Hub** (Starter $20, Pro $90 annual / $100 monthly, Enterprise $150 per seat), **ActiveCampaign** (contact-tier price + included seats 1/1/3/5 and extra-seat steps), **Pipedrive** (per seat: $14/$39/$59/$79 annual, $24/$49/$79/$99 monthly, unlimited contacts) and **Mailchimp** (contact tiers: Essentials $13–$385, Standard $20–$800, Premium $350–$1,025; 3 / 5 / unlimited seats).
- Outputs: lowest-price card, GoHighLevel flat-rate card, "next contact tier" card (cheapest contact-priced plan when the list doubles), bar chart with base/seats/contacts split, detailed breakdown table, "every plan at your size" table and CSV export.
- All data is in `window.__crmCalc` (`compute`, `buildCsv`, `CONTACT_TIERS`, `GHL_PLANS`, `HUBSPOT`, `AC_PLANS`, `PIPEDRIVE_PLANS`, `MAILCHIMP_PLANS`). ActiveCampaign numbers were pulled from its live USD billing catalog on 2026-12-19; Mailchimp tiers from the pricing page's JSON-LD offers on 2026-12-19; HubSpot, GoHighLevel and Pipedrive from their pricing pages on 2026-12-19.
- Saves inputs in `localStorage` (`csc_*` keys, device only).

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
