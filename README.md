# Agency Marketing Stack Cost Calculator

A free, single-page-per-tool static site that helps agencies and small businesses price their marketing software — and compare it with **GoHighLevel Starter ($97/mo)** and **GoHighLevel Unlimited ($297/mo)**.

Five calculators, all linked from the top navigation of every page:

| Page | URL | What it does |
| --- | --- | --- |
| Agency Stack Calculator | `/` | Adds up an agency's monthly marketing SaaS stack (funnels, email/CRM, booking, forms, SMS, courses) and compares it with GoHighLevel Starter and Unlimited — savings, break-even, comparison table, CSV export and FAQ. |
| CRM Seat & Contact Scaling Cost Calculator | `/crm-seat-calculator` | Compares GoHighLevel, HubSpot Marketing Hub / Sales Hub, ActiveCampaign, Pipedrive and Mailchimp at a chosen seat count and contact list size — base plan, per-seat charges and contact tiers. |
| Agency Retainer & SaaS Reselling Margin Calculator | `/agency-margin-calculator` | Takes clients, average monthly retainer, delivery/team cost per client and tool setup (separate stack vs GoHighLevel Unlimited $297/mo or Founder SaaS Pro $497/mo) and shows monthly/annual net profit, margin % and the SaaS-mode reselling upside. |
| Business SMS & A2P Messaging Cost Calculator | `/sms-marketing-calculator` | Takes monthly SMS segments and contacts and compares SimpleTexting, SlickText, EZ Texting, Twilio (per-segment + carrier fees + A2P 10DLC) and GoHighLevel ($97 base + LC Phone pass-through usage). |
| Sales Funnel & Landing Page Builder Cost Calculator | `/funnel-builder-cost` | Takes funnels/pages, team seats, contacts and an email/CRM add-on and compares ClickFunnels, Leadpages, Unbounce, Kartra and GoHighLevel ($97 Starter / $297 Unlimited). |

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in each HTML file)
- **Prices verified:** December 2026
- **Affiliate links:** GoHighLevel (40% lifetime recurring)
  - `https://www.gohighlevel.com/?fp_ref=byungdoo-e47b11`
  - `https://www.gohighlevel.com/pricing?fp_ref=byungdoo-e47b11`
  - All HighLevel links carry `rel="sponsored noopener"`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The agency stack calculator — self-contained HTML, CSS and JavaScript |
| `crm-seat-calculator.html` | CRM Seat & Contact Scaling Cost Calculator (`/crm-seat-calculator`) |
| `agency-margin-calculator.html` | Agency Retainer & SaaS Reselling Margin Calculator (`/agency-margin-calculator`) |
| `sms-marketing-calculator.html` | Business SMS & A2P Messaging Cost Calculator (`/sms-marketing-calculator`) |
| `funnel-builder-cost.html` | Sales Funnel & Landing Page Builder Cost Calculator (`/funnel-builder-cost`) |
| `vercel.json` | Clean URLs (`cleanUrls: true`), security headers and cache headers for Vercel |
| `robots.txt` | Allows all crawlers + sitemap URL |
| `sitemap.xml` | Sitemap with all five calculator URLs (`lastmod 2026-12-19`) |
| `README.md` | This file |

All pages share the same CSS design system (light/dark via `prefers-color-scheme`, responsive 1120px layout, sticky input card), the same 5-link top navigation, `WebApplication` + `FAQPage` JSON-LD, a FAQ section, sources list and CSV export (`Blob` + `URL.createObjectURL`).

## What the calculators do

### Agency Stack Calculator (`/`)

- Toggle 6 preset stack categories (ClickFunnels, ActiveCampaign/HubSpot, Calendly, Typeform, SimpleTexting, Circle/Kajabi) plus a custom "Other tool" line; every price is editable.
- Compares the total against GoHighLevel Starter ($97/mo, $970/yr) and Unlimited ($297/mo, $2,970/yr), with a monthly/annual billing switch.
- Client sub-accounts input (1 by default): Starter includes 3 sub-accounts, so above 3 the recommendation switches to Unlimited.
- Outputs: best-fit recommendation, savings vs current stack, break-even card, bar chart, detailed comparison table, "What GoHighLevel replaces" table and CSV export.
- Data in `window.__agencyCalc` (`compute`, `buildCsv`, `TOOLS`, `HL_PLANS`, `buildDefaultState`).

### CRM Seat & Contact Scaling Cost Calculator (`/crm-seat-calculator`)

- Inputs: team seats (1–50), contact list size (500–100,000), billing (monthly / annual) and which HubSpot hub to compare (Marketing Hub / Sales Hub).
- Compares the cheapest fitting plan of **GoHighLevel** (Starter, $97/mo or $970/yr, unlimited contacts & users), **HubSpot Marketing Hub** / **Sales Hub**, **ActiveCampaign**, **Pipedrive** and **Mailchimp**.
- Outputs: lowest-price card, GoHighLevel flat-rate card, "next contact tier" card, bar chart, detailed breakdown table, "every plan at your size" table and CSV export.
- Data in `window.__crmCalc` (`compute`, `buildCsv`, `CONTACT_TIERS`, `GHL_PLANS`, `HUBSPOT`, `AC_PLANS`, `PIPEDRIVE_PLANS`, `MAILCHIMP_PLANS`).

### Agency Retainer & SaaS Reselling Margin Calculator (`/agency-margin-calculator`)

- Inputs: clients (1–100), average monthly retainer, delivery/team cost per client, tool setup (**separate stack** at a per-client tool cost vs **GoHighLevel Unlimited $297/mo** vs **GoHighLevel Founder (SaaS Pro) $497/mo**), SaaS resale price per client (default $97/mo) and GoHighLevel billing (monthly / annual).
- Model: revenue = clients × retainer (+ clients × resale price in SaaS mode); net profit = revenue − tool cost − delivery cost; margin = net profit ÷ revenue.
- Outputs: net profit /mo and /yr, profit margin % with a health tag, SaaS-mode reselling upside vs Unlimited (resale revenue − extra plan cost; break-even resale price per client), bar chart of monthly tool cost per setup, profit comparison table and CSV export.
- GoHighLevel December 2026 prices: Starter $97/mo ($970/yr); Unlimited $297/mo ($2,970/yr); Founder — formerly Agency Pro, called SaaS Pro before that — $497/mo ($4,970/yr) with SaaS mode and reselling with markup.
- Data in `window.__marginCalc` (`compute`, `buildCsv`, `dynSentence`, `GHL_PLANS`, `buildDefaultState`).

### Business SMS & A2P Messaging Cost Calculator (`/sms-marketing-calculator`)

- Inputs: monthly SMS segments (0–2,000,000), contacts (500–100,000 tier), sending number (local 10DLC / toll-free), billing (monthly / annual), carrier mix for pass-through fees and Twilio/GoHighLevel A2P 10DLC campaign type.
- **SimpleTexting**: credit tiers 500 $29 → 50,000 $899; overage 5.5¢ → 2¢; 20% off yearly; local number $10/mo; carrier ~$0.0025/msg (toll-free number free).
- **SlickText**: 500 $29 → 50,000 $939; annual = 10 × monthly; no overage (smallest fitting tier); local 10DLC number $10/mo (toll-free included); carrier $0.0042/SMS.
- **EZ Texting**: Launch $25 ($20 annual), Boost $75 ($60), Scale $125 ($100), Enterprise $3,000; plan picked by contact list size; each includes 500 monthly credits, extra credits $0.04 / $0.035 / $0.03 / $0.01; Launch $5/mo telecom fee; carrier fees included for 10-digit numbers.
- **Twilio**: $0.0083 per segment + carrier fees ($0.0035 AT&T → $0.0050 Verizon) + $1.15 local / $2.15 toll-free number + A2P 10DLC campaign fee ($1.50 low-volume, $2 sole proprietor, $10 standard; one-time registration $19.50 or $61).
- **GoHighLevel**: $97/mo ($970/yr) Starter + LC Phone usage $0.00747/segment (10% off Twilio list) + carrier fees + $1.15 local / $2.15 toll-free number + A2P pass-through.
- Outputs: lowest monthly cost card, GoHighLevel all-in card, effective cost per segment card, bar chart, detailed breakdown table and CSV export.
- Data in `window.__smsCalc` (`compute`, `buildCsv`, `CONTACT_TIERS`, `ST_PLANS`, `SLICK_PLANS`, `EZ_PLANS`, `CARRIERS`, `A2P`).

### Sales Funnel & Landing Page Builder Cost Calculator (`/funnel-builder-cost`)

- Inputs: funnels/pages needed (1–1,000), team seats (1–50), contact list size (500–100,000 tier), email/CRM add-on $/mo (default $59 — ActiveCampaign Plus list price; applied to Leadpages and Unbounce only) and billing (monthly / annual).
- **ClickFunnels**: Launch $97/$970 (1 workspace, 2 team members, 10K contacts, 50K emails), Scale $197/$1,970 (5 / 5 / 75K / 300K), Optimize $297/$2,970 (10 / 10 / 150K / 750K), Dominate $5,997/yr only (20 / 20 / 400K / 1.2M).
- **Leadpages**: Pro $29 (25 pages), Business $49 (50 pages), Grow $99, Optimize $199 (3 seats), Enterprise/Scale from $399 (10 seats); 20% off annually ($23 / $39 / $79 / $159 / $319); extra seats $20/mo each; no email/CRM.
- **Unbounce**: Starter $29/$22 (5 pages, 1 user), Build $99/$74 (1 user), Experiment $149/$112 (3 users), Optimize $249/$187 (5 users), Agency $349/mo billed annually (5+ users); hard user caps; no email/CRM.
- **Kartra**: Essentials $59/$52 (500 contacts, 5 pages, 10K emails, 5% transaction fee), Starter $119/$99 (2,500 contacts, 5 seats), Growth $229/$189 (12,500 contacts, 10 seats), Professional $549/$429 (25,000 contacts, 20 seats).
- **GoHighLevel**: Starter $97/mo ($970/yr) and Unlimited $297/mo ($2,970/yr) — unlimited funnels, pages, contacts and users, email and CRM included.
- Outputs: lowest cost card, GoHighLevel Starter card, cheapest page-only builder + add-on card, bar chart, detailed breakdown table, "every plan at your size" table and CSV export.
- Data in `window.__funnelCalc` (`compute`, `buildCsv`, `CONTACT_TIERS`, `CF_PLANS`, `LP_PLANS`, `UN_PLANS`, `KARTRA_PLANS`, `GHL_PLANS`).

All pages save the visitor's inputs in `localStorage` on their own device (`amc_*`, `smc_*`, `fbc_*`, `csc_*` keys).

## Deploy on Vercel

1. Import this repository at https://vercel.com/new
2. Framework preset: **Other** (no build command, output directory: root)
3. Deploy
4. If your Vercel URL is not `https://agency-stack-calculator.vercel.app/`, update the `Sitemap:` line in `robots.txt` and the `<loc>` values in `sitemap.xml`.

## Verify the math

The calculation logic is exposed on `window.__agencyCalc`, `window.__crmCalc`, `window.__marginCalc`, `window.__smsCalc` and `window.__funnelCalc`. It was checked with `quickjs` (Python `quickjs` module, with a small `Intl.NumberFormat` polyfill). Highlights:

- Stack calculator: default stack $97 + $59 + $12 + $39 + $49 + $89 = **$345/mo** → Starter saves **$248/mo ($2,976/yr)**, Unlimited saves **$48/mo ($576/yr)**; 4+ client accounts make Unlimited the best fit.
- CRM calculator: default (3 seats, 5,000 contacts) — lowest price and per-plan breakdowns verified for GoHighLevel, HubSpot, ActiveCampaign, Pipedrive and Mailchimp.
- Margin calculator (defaults: 10 clients × $1,500 retainer, $600 delivery/client, $85/client stack, $97 resale): separate stack tool cost $850/mo → net **$8,150/mo**; Unlimited $297/mo → net **$8,703/mo** (58.0% margin); Founder SaaS Pro $497/mo + $970/mo software resale → net **$9,473/mo** (59.3%). SaaS reselling upside vs Unlimited = $970 − $200 = **$770/mo** (break-even resale $20/client); annual billing → Unlimited $247.50/mo, Founder $414.17/mo, upside **$803.33/mo**.
- SMS calculator (defaults: 3,000 segments, 5,000 contacts, local number, monthly, blended carrier $0.0043, low-volume A2P $1.50): SimpleTexting **$126.50**, SlickText **$151.60** (3,500 credits), EZ Texting **$200.00** (Scale $125 + 2,500 extra credits × $0.03), Twilio **$40.45** (+ one-time $19.50 A2P), GoHighLevel **$134.96** ($97 + $35.31 LC Phone + $2.65 number/A2P). Annual: SimpleTexting $104.70, SlickText $130.10, EZ Texting $175.00, GoHighLevel $118.79.
- Funnel builder calculator (defaults: 10 pages, 3 seats, 5,000 contacts, $59 add-on, monthly): GoHighLevel Starter **$97** (lowest); Leadpages Pro **$128** ($29 + 2 extra seats × $20 + $59); ClickFunnels Scale **$197** (Launch caps at 2 team members); Unbounce Experiment **$208** ($149 + $59); Kartra Growth **$229**; GoHighLevel Unlimited **$297**. Annual: GoHighLevel Starter $80.83, Unlimited $247.50, ClickFunnels Scale $164.17, Leadpages Pro $122, Unbounce Experiment $171, Kartra Growth $189.
