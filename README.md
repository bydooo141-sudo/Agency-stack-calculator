# Agency Marketing Stack Cost Calculator

A free, single-page-per-tool static site that helps agencies and small businesses price their marketing software — and compare it with **GoHighLevel Starter ($97/mo)** and **GoHighLevel Unlimited ($297/mo)**.

Ten calculators, all linked from the 10-link top navigation of every page:

| Page | URL | What it does |
| --- | --- | --- |
| Agency Stack Calculator | `/` | Adds up an agency's monthly marketing SaaS stack (funnels, email/CRM, booking, forms, SMS, courses) and compares it with GoHighLevel Starter and Unlimited — savings, break-even, comparison table, CSV export and FAQ. |
| CRM Seat & Contact Scaling Cost Calculator | `/crm-seat-calculator` | Compares GoHighLevel, HubSpot Marketing Hub / Sales Hub, ActiveCampaign, Pipedrive and Mailchimp at a chosen seat count and contact list size — base plan, per-seat charges and contact tiers. |
| Agency Retainer & SaaS Reselling Margin Calculator | `/agency-margin-calculator` | Takes clients, average monthly retainer, delivery/team cost per client and tool setup (separate stack vs GoHighLevel Unlimited $297/mo or Founder SaaS Pro $497/mo) and shows monthly/annual net profit, margin % and the SaaS-mode reselling upside. |
| Business SMS & A2P Messaging Cost Calculator | `/sms-marketing-calculator` | Takes monthly SMS segments and contacts and compares SimpleTexting, SlickText, EZ Texting, Twilio (per-segment + carrier fees + A2P 10DLC) and GoHighLevel ($97 base + LC Phone pass-through usage). |
| Sales Funnel & Landing Page Builder Cost Calculator | `/funnel-builder-cost` | Takes funnels/pages, team seats, contacts and an email/CRM add-on and compares ClickFunnels, Leadpages, Unbounce, Kartra and GoHighLevel ($97 Starter / $297 Unlimited). |
| Agency Scheduling Tool Cost Calculator | `/calendly-vs-acuity` | Takes team seats (hosts), GoHighLevel client sub-accounts, round-robin/team scheduling needs and billing and compares Calendly (Standard, Standard Plus, Teams, Teams Plus), Acuity Scheduling (Starter / Standard / Premium by calendars), SavvyCal (Basic, Premium) and GoHighLevel ($97 Starter / $297 Unlimited). |
| Client Intake Form & Survey Tool Cost Calculator | `/form-builder-cost` | Takes monthly responses, team seats, branding removal and GoHighLevel sub-accounts and compares Typeform, Jotform, Tally, Paperform and GoHighLevel ($97 / $297). |
| Agency & Client Community Platform Cost Calculator | `/community-platform-cost` | Takes community members, admins, monthly member payments (revenue for platform fees) and GoHighLevel sub-accounts and compares Skool, Circle, Mighty Networks, Kajabi and GoHighLevel — subscription plus revenue-share fees. |
| Local Business Review & Reputation Software Cost Calculator | `/reputation-software-cost` | Takes client locations (with editable estimates for quote-only vendors) and compares Birdeye (reported estimate), Podium (Core / Pro + $5/location 10DLC + editable extra-location estimate), NiceJob (per location) and GoHighLevel (Starter 3 sub-accounts / Unlimited). |
| Website Live Chat & AI Receptionist Cost Calculator | `/agency-ai-chatbot-cost` | Takes monthly conversations, AI-handled share, team seats and billing and compares Intercom (Essential / Advanced / Expert + Fin per outcome), ManyChat (no website widget — social DMs only), Zendesk Suite Team / Professional (+ automated resolutions), Tidio (Lyro AI conversation tiers) and GoHighLevel Conversation AI (pay-per-use or AI Employee $50 / $97). |

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in each HTML file)
- **Prices verified:** December 2026
- **Affiliate links:** GoHighLevel (40% lifetime recurring)
  - `https://www.gohighlevel.com/?fp_ref=byungdoo-e47b11`
  - `https://www.gohighlevel.com/pricing?fp_ref=byungdoo-e47b11`
  - All HighLevel affiliate links carry `rel="sponsored noopener"`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The agency stack calculator — self-contained HTML, CSS and JavaScript — plus an **Embed this calculator** builder (default client accounts/billing, live preview, 1-click `<iframe>` copy **plus a plain HTML attribution backlink** for the host page) |
| `crm-seat-calculator.html` | CRM Seat & Contact Scaling Cost Calculator (`/crm-seat-calculator`) |
| `agency-margin-calculator.html` | Agency Retainer & SaaS Reselling Margin Calculator (`/agency-margin-calculator`) |
| `sms-marketing-calculator.html` | Business SMS & A2P Messaging Cost Calculator (`/sms-marketing-calculator`) |
| `funnel-builder-cost.html` | Sales Funnel & Landing Page Builder Cost Calculator (`/funnel-builder-cost`) |
| `calendly-vs-acuity.html` | Agency Scheduling Tool Cost Calculator (`/calendly-vs-acuity`) |
| `form-builder-cost.html` | Client Intake Form & Survey Tool Cost Calculator (`/form-builder-cost`) |
| `community-platform-cost.html` | Agency & Client Community Platform Cost Calculator (`/community-platform-cost`) |
| `reputation-software-cost.html` | Local Business Review & Reputation Software Cost Calculator (`/reputation-software-cost`) |
| `agency-ai-chatbot-cost.html` | Website Live Chat & AI Receptionist Cost Calculator (`/agency-ai-chatbot-cost`) |
| `embed.html` | Lightweight, responsive iframe widget (`/embed`) — compact version of the Agency Stack Calculator with bottom attribution bar. Query params: `subaccounts` (alias `accounts`), `billing=monthly|annual`, and any tool id as a monthly price (`funnels`, `email`, `booking`, `forms`, `sms`, `courses`, `custom`; `0`/`off` unchecks it; `custom_name` names the custom tool). `noindex`, sends `stackfee-embed-height` postMessage for auto-resizing. |
| `vercel.json` | Clean URLs (`cleanUrls: true`), security headers and cache headers for Vercel (all 10 routes). `/((?!embed).*)` keeps `X-Frame-Options: SAMEORIGIN`; `/embed` omits it and sends `Content-Security-Policy: frame-ancestors *` |
| `scripts/prerender.py` | Pre-renders the default calculation results into the static HTML of all 10 pages (QuickJS + DOM stub; `--check` verifies the static HTML matches what JS computes on load) |
| `scripts/build_go_redirects.py` · `scripts/affiliate_redirects.json` | Routes every `a[data-affiliate]` link through a static first-party `/go/highlevel/<page>` redirect page (a `-pricing` variant for the `/pricing` destination); `--check` verifies affiliate hrefs, redirect pages, robots.txt and sitemap are in sync (idempotent — run after adding/changing an affiliate link) |
| `go/highlevel/*.html` | Generated redirect pages (`noindex, nofollow`, 20 pages): load `/_vercel/insights/script.js` so the visit is counted as a page view in Vercel Web Analytics, queue an `affiliate_redirect` event, then `location.replace()` to the exact original GoHighLevel affiliate URL (`fp_ref` intact) after ~200 ms; `<meta http-equiv="refresh" content="1;url=…">` and a manual Continue link are the no-JS fallbacks |
| `robots.txt` | Allows all crawlers; disallows `/go/` redirect pages + sitemap URL |
| `sitemap.xml` | Sitemap with all ten calculator URLs (`lastmod 2026-12-19`) |
| `README.md` | This file |

All pages share the same CSS design system (light/dark via `prefers-color-scheme`, responsive 1120px layout, sticky input card), the same 10-link wrap-around top navigation, `WebApplication` + `FAQPage` JSON-LD, a FAQ section, sources list and CSV export (`Blob` + `URL.createObjectURL`). Every page's footer links to `/#embedWidget`, the embed builder on the homepage. The copied embed snippet contains the `<iframe>` plus an external attribution line (`<p>… by <a href="https://agency-stack-calculator.vercel.app/?utm_source=embed" target="_blank" rel="noopener">StackFee</a></p>`) that sits outside the iframe on the host page. Default KPI values, tables and charts are pre-rendered into the static HTML by `scripts/prerender.py`.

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

### Agency Scheduling Tool Cost Calculator (`/calendly-vs-acuity`)

- Inputs: team seats (1–50), GoHighLevel client sub-accounts (0–50), a "team scheduling (round-robin & routing)" toggle (default on) and billing (monthly / annual).
- **Calendly** (per seat): Free (1 event type); Standard $12 / $10 annual; Standard Plus $24 / $18 (adds Notetaker & Callie AI); Teams $20 / $16 (round-robin, routing, Salesforce); Teams Plus $32 / $24. Annual Teams / Teams Plus are tiered beyond 30 seats ($14.50 / $22.50 for seats 31–50). Enterprise from $15,000/yr, 50-seat minimum.
- **Acuity Scheduling** (flat per account by calendars): Starter $20 / $16 annual (1 calendar); Standard $34 / $27 (up to 6); Premium $69 / $55 (up to 36, AI Booking Assistant, HIPAA BAA, hide branding, API/CSS). No free plan — 7-day trial.
- **SavvyCal** (per user): Basic $12 / $10 annual ($120/user/yr); Premium $20 / $17 annual ($200/user/yr, ≈ $16.67/mo) — custom domain, remove branding, delegated access, Stripe payments.
- **GoHighLevel**: Starter $97/mo ($970/yr, 3 sub-accounts) and Unlimited $297/mo ($2,970/yr, unlimited sub-accounts) — booking calendars, round-robin, CRM, email & SMS included; unlimited users.
- Outputs: lowest cost card, GoHighLevel flat-rate card, cheapest dedicated scheduler card, bar chart, detailed comparison table, "every plan at your size" table and CSV export.
- Default (3 seats, team scheduling on, monthly): Acuity Standard **$34/mo ($408/yr)**; SavvyCal Basic **$36**; Calendly Teams **$60**; GoHighLevel Starter **$97**. Annual (3 seats): Acuity Standard $27/mo ($324/yr); SavvyCal Basic $30 ($360/yr); Calendly Teams $48 ($576/yr); GoHighLevel Starter $80.83 ($970/yr).
- Data in `window.__schedCalc` (`compute`, `buildCsv`, `dynSentence`, `CALENDLY_PLANS`, `ACUITY_PLANS`, `SAVVYCAL_PLANS`, `GHL_PLANS`).

### Client Intake Form & Survey Tool Cost Calculator (`/form-builder-cost`)

- Inputs: monthly responses (tier slider 30 → 50,000; default 500), team seats (1–25; default 3), "remove vendor branding" toggle (default on), GoHighLevel client sub-accounts (default 1) and billing (monthly / annual).
- **Typeform** (responses/mo, seats): Free 10 / 1; Basic $39 / $28 annual (100 responses, 1 user); Plus $79 / $56 (1,000, 3 users); Business $129 / $91 (10,000, 5 users); Growth Flow $379 / $266 (10,000, 5 users + contacts & automations). Talent ($169/$119, HR) not modeled. Enterprise quote.
- **Jotform** (submissions/mo, 1 user on every self-serve plan): Starter free (100, 5 forms); Bronze $39 / $34 annual ($408/yr; 1,000, 25 forms); Silver $49 / $39 ($468/yr; 2,500, 50 forms); Gold $129 / $99 ($1,188/yr; 10,000, 100 forms, HIPAA). Team seats need Jotform Enterprise (quote).
- **Tally**: Free (unlimited forms & submissions within fair use, 1 user, Tally badge); Pro $29 / $290/yr ($24.17/mo; unlimited team members, remove branding, custom domains, partial submissions, custom CSS); Business $89 / $890/yr ($74.17/mo; data retention, email verification).
- **Paperform** (Platform pricing since Sept 2026; unlimited seats on every plan): Free (30 submissions/mo, badge); Pro $59 / $49 annual ($588/yr; unlimited submissions fair use, remove branding, custom HTML/CSS, custom domain +$20/mo); Business $149 / $124 ($1,488/yr; 10 workspaces, roles, 1 custom domain, SSO). Essentials is no longer sold.
- **GoHighLevel**: Starter $97/mo ($970/yr, 3 sub-accounts) and Unlimited $297/mo ($2,970/yr) — unlimited forms, surveys, responses, contacts and users.
- Outputs: lowest cost card, GoHighLevel flat-rate card, cheapest dedicated form builder card, bar chart, detailed comparison table (with "not available at your size"), "every plan at your size" table and CSV export.
- Default (500 responses, 3 seats, branding removal on, monthly): Tally Pro **$29/mo ($348/yr)**; Paperform Pro $59; Typeform Plus $79; GoHighLevel Starter $97; Jotform self-serve not available for 3 seats (1 user max). Annual: Tally Pro $24.17/mo ($290/yr); Paperform Pro $49 ($588/yr); Typeform Plus $56 ($672/yr); GoHighLevel Starter $80.83 ($970/yr).
- Data in `window.__formCalc` (`compute`, `buildCsv`, `RESPONSE_TIERS`, `TYPEFORM_PLANS`, `JOTFORM_PLANS`, `TALLY_PLANS`, `PAPERFORM_PLANS`, `GHL_PLANS`).

### Agency & Client Community Platform Cost Calculator (`/community-platform-cost`)

- Inputs: community members (tier slider 250 → 100,000; default 1,000), team seats / admins (1–25; default 3), monthly member payments collected (default $2,000 — drives revenue-share fees), GoHighLevel client sub-accounts (default 1) and billing (monthly / annual).
- **Skool**: Hobby $9/mo ($90/yr) + 10% fee; Pro $99/mo ($990/yr) + 2.9% fee (3.9% above $900 payments). Unlimited members, courses, videos, live calls; 14-day trial.
- **Circle** (annual-billing prices per month; monthly billing not published): Professional $89 (2% transaction fee, 3 admins, 2,500 AI credits); Business $199 (1% fee, 5 admins, workflows, remove branding); Scale $419 (1% fee, 10 admins, AI inbox/workflows, SSO). Extra admins $10/mo each.
- **Mighty Networks**: Starter $79 annual ($950/yr) or $95 monthly + 2% fee; Momentum $209 annual ($2,510/yr) or $251 monthly + 1% fee; Path to Pro $419 annual ($5,030/yr) or $503 monthly + 1% fee. Unlimited members & spaces; Mighty Pro custom.
- **Kajabi** (0% revenue share): Basic $179/mo or $143 annual ($1,716/yr; 2,500 contacts, 1 admin); Growth $249/mo or $199 annual ($2,388/yr; 25,000 contacts, 10 admins); Pro $499/mo or $399 annual ($4,788/yr; 100,000 contacts, 25 admins). Parked $29/mo not modeled.
- **GoHighLevel** (0% platform fee): Starter $97/mo ($970/yr, 3 sub-accounts) and Unlimited $297/mo ($2,970/yr, unlimited sub-accounts).
- Outputs: lowest total card, GoHighLevel flat-rate card, cheapest dedicated community platform card, bar chart, detailed comparison table (subscription + platform fee + extra admins), "every plan at your size" table and CSV export.
- Default (1,000 members, 3 admins, $2,000/mo revenue, monthly): GoHighLevel Starter **$97/mo ($1,164/yr)**; Circle Professional $129 ($89 + $40 fee); Mighty Starter $135 ($95 + $40); Skool Pro $157 ($99 + $58); Kajabi Growth $249 (3 admins need Growth's 10 admin users). Annual: GoHighLevel Starter $80.83/mo ($970/yr); Mighty Starter $119.17; Circle Professional $129; Skool Pro $140.50; Kajabi Growth $199.
- Data in `window.__communityCalc` (`compute`, `buildCsv`, `MEMBER_TIERS`, `SKOOL_PLANS`, `CIRCLE_PLANS`, `MIGHTY_PLANS`, `KAJABI_PLANS`, `GHL_PLANS`).

### Local Business Review & Reputation Software Cost Calculator (`/reputation-software-cost`)

- Inputs: client locations (1–100; default 5), editable **Birdeye per-location estimate** (default $299 — third-party reported Starter estimate, quote-only) and **Podium extra-location estimate** (default $50 — third-party reported, editable), plus a GoHighLevel-only billing switch (monthly / annual).
- **Birdeye** (quote-only; reported estimates, per location/mo on annual contract): Starter $299 (editable), Growth $349, Dominate $449. 4+ locations → custom volume quote; 12-month contract; 8% innovation fee at renewal reported.
- **Podium**: Core $399/mo, Pro $599/mo; + $5/mo 10DLC carrier fee per US location (published) + editable extra-location estimate for each location after the first. Signature is custom. Published extras (phone seats $30/$25 per user, extra numbers $5, $500/location network optimization fee for Phones, $15/mo high-volume messaging on Core) are noted, not modeled.
- **NiceJob**: Starter $95/mo and Pro $135/mo per location, billed monthly, no contract, 14-day trial; each location with its own Google Business Profile needs its own subscription; standard per-location pricing up to 4 locations, 5+ locations volume quote (calculator keeps list price as a ceiling).
- **GoHighLevel**: Starter $97/mo ($970/yr, 3 sub-accounts) and Unlimited $297/mo ($2,970/yr, unlimited sub-accounts) — Online Reputation Management, Reviews AI* (usage-based), chat, CRM, email & SMS included.
- Outputs: lowest cost card, GoHighLevel flat-rate card, cheapest dedicated reputation tool card (estimate tags), bar chart, detailed comparison table with cost per location, "every plan at your locations" table and CSV export.
- Default (5 locations, monthly GoHighLevel billing): GoHighLevel Unlimited **$297/mo ($3,564/yr · $59.40/location)**; NiceJob Starter $475/mo ($5,700/yr); Podium Core ≈ $624/mo ($399 + 4 × $50 estimate + 5 × $5 10DLC); Birdeye Starter ≈ $1,495/mo (5 × $299 estimate). 1 location: NiceJob Starter $95/mo vs GoHighLevel Starter $97/mo.
- Data in `window.__reputationCalc` (`compute`, `buildCsv`, `BIRDEYE_PLANS`, `PODIUM_PLANS`, `NICEJOB_PLANS`, `GHL_PLANS`).

### Website Live Chat & AI Receptionist Cost Calculator (`/agency-ai-chatbot-cost`)

- Inputs: monthly conversations (tier slider 50 → 5,000; default 500), share of conversations handled by AI (0–100%, default 50%), team seats (1–25; default 3), GoHighLevel client sub-accounts (default 1) and billing (monthly / annual).
- **Intercom** (per seat + Fin $0.99 per outcome): Essential $29 / $19 annual; Advanced $99 / $85 (20 free Lite seats); Expert $139 / $132 (50 free Lite seats). Fin Voice $1.99 per voice outcome (not modeled).
- **ManyChat** (no native website chat widget — social DMs and WhatsApp only; Active Contacts per month): Pro $39 / $29 annual ($348/yr; 2,500 contacts, 3 users, 3 channels, AI included); Business $99 / $69 ($828/yr; 7,500 contacts, 5 users); Advanced $199 / $139 ($1,668/yr; 25,000 contacts). Overage $0.05 / $0.025 / $0.004 per extra contact monthly.
- **Zendesk**: Suite Team $69 monthly / $55 annual per agent (live chat, messaging, telephony, AI agents; 5 automated resolutions per agent included); Suite Professional $149 / $115 (10 included). Extra automated resolutions $1.50 committed / $2.00 pay-as-you-go. Support Team ($19/$25) has no live chat; Copilot $50/agent add-on not modeled.
- **Tidio** (With Lyro AI; one shared conversation quota; up to 10 seats): Starter 50 conversations $39/mo ($390/yr); Growth 100 $75 ($750/yr), 200 $140 ($1,400/yr), 300 $210 ($2,100/yr), 500 $350 ($3,500/yr), 750 $525 ($5,250/yr), 1,000 $700 ($7,000/yr). Plus from $300/mo + usage is quote-only.
- **GoHighLevel**: Starter $97/mo ($970/yr, 3 sub-accounts) / Unlimited $297/mo ($2,970/yr) + Conversation AI — the cheaper of pay-per-use (HighLevel's example ≈ $0.375 per conversation), AI Employee Growth $50/mo (1,000 responses) or AI Employee Unlimited $97/mo (fair use). Voice AI is not modeled (AI Employee Growth includes 100 Voice AI minutes; pay-per-use Voice Engine $0.045/min + TTS from $0.015/min + tokens + phone charges).
- Outputs: lowest total card, GoHighLevel plan + Conversation AI card, cheapest dedicated chat tool card (ManyChat flagged "no website widget"), bar chart, detailed comparison table, "every plan at your volume" table and CSV export.
- Default (500 conversations, 50% AI = 250 AI chats, 3 seats, monthly): ManyChat Pro **$39/mo ($468/yr; social DMs only)**; GoHighLevel Starter + AI Employee Growth $147/mo ($97 + $50; annual $130.83/mo); Intercom Essential $334.50/mo ($87 seats + $247.50 Fin outcomes; annual $304.50/mo); Tidio Growth 500 $350/mo (annual $291.67/mo); Zendesk Suite Team $559.50/mo ($207 seats + $352.50 extra resolutions at $1.50; annual $517.50/mo).
- Data in `window.__chatCalc` (`compute`, `buildCsv`, `CONV_TIERS`, `INTERCOM_PLANS`, `MANYCHAT_PLANS`, `ZENDESK_PLANS`, `TIDIO_PLANS`, `GHL_PLANS`).

All pages save the visitor's inputs in `localStorage` on their own device (`amc_*`, `smc_*`, `fbc_*`, `csc_*`, `stc_*`, `fbc2_*`, `cpc_*`, `rsc_*`, `acc_*` keys).

## Deploy on Vercel

1. Import this repository at https://vercel.com/new
2. Framework preset: **Other** (no build command, output directory: root)
3. Deploy
4. If your Vercel URL is not `https://agency-stack-calculator.vercel.app/`, update the `Sitemap:` line in `robots.txt` and the `<loc>` values in `sitemap.xml`.

## Verify the math

The calculation logic is exposed on `window.__schedCalc`, `window.__formCalc`, `window.__communityCalc`, `window.__reputationCalc` and `window.__chatCalc` (in addition to the five original hooks). Every calculator was checked with `quickjs` (Python `quickjs` module, with a small `Intl.NumberFormat` polyfill) across default, annual-billing, seat, volume and sub-account boundary cases, and each page's script was run against a minimal DOM stub to exercise `init()` and `render()`. Highlights:

- Scheduling: default (3 seats, team on, monthly) → Acuity Standard **$34/mo**; SavvyCal Basic $36; Calendly Teams $60; GoHighLevel Starter $97. Annual → $27 / $30 / $48 / $80.83. 1 seat, team off, monthly → Calendly Standard and SavvyCal Basic tie at **$12/mo**; Acuity Starter $20. 40 seats, annual → Calendly Teams $625/mo ($7,500/yr, tiered); Acuity Enterprise (quote) above 36 calendars; GoHighLevel Starter $80.83 is lowest.
- Form builder: default (500 responses, 3 seats, branding removal on, monthly) → Tally Pro **$29/mo**; Paperform Pro $59; Typeform Plus $79; GoHighLevel Starter $97; Jotform self-serve unavailable (1 user max). Annual → Tally Pro $24.17/mo ($290/yr); Paperform Pro $49; Typeform Plus $56; GoHighLevel Starter $80.83. 1 seat, branding off, 30 responses → Jotform Starter / Tally Free / Paperform Free tie at **$0**.
- Community: default (1,000 members, 3 admins, $2,000/mo revenue, monthly) → GoHighLevel Starter **$97/mo**; Circle Professional $129 ($89 + $40 fee); Mighty Starter $135 ($95 + $40); Skool Pro $157 ($99 + $58); Kajabi Growth $249 (3 admins). Annual → GoHighLevel Starter $80.83; Mighty Starter $119.17; Circle $129; Skool Pro $140.50; Kajabi Growth $199. 250 members, 1 admin, $0 revenue → Skool Hobby **$9/mo**.
- Reputation: default (5 locations) → GoHighLevel Unlimited **$297/mo ($3,564/yr)**; NiceJob Starter $475; Podium Core $624 (estimate); Birdeye Starter $1,495 (estimate). 1 location → NiceJob Starter **$95/mo** vs GoHighLevel Starter $97. 10 locations → GoHighLevel Unlimited $297 vs NiceJob $950, Podium ~$899, Birdeye ~$2,990.
- AI chat: default (500 conversations, 50% AI = 250 chats, 3 seats, monthly) → ManyChat Pro **$39/mo** (no website widget); GoHighLevel Starter + AI Employee Growth $147 ($97 + $50); Intercom Essential $334.50 ($87 + $247.50); Tidio Growth 500 $350; Zendesk Suite Team $559.50 ($207 + $352.50). Annual → ManyChat $29/mo; GoHighLevel $130.83/mo; Tidio $291.67/mo; Intercom $304.50/mo; Zendesk $517.50/mo. 5,000 conversations at 100% AI → GoHighLevel Starter $194/mo ($97 + AI Employee Unlimited $97).
