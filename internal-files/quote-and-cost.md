# Cost — ScrapeFlow

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹29,000
- Total in paise for payment APIs: 2900000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,800 | 580000 |
| Implement the approved pilot workflow | ₹15,950 | 1595000 |
| Acceptance tests and defect corrections | ₹4,350 | 435000 |
| Deployment instructions and handover | ₹2,900 | 290000 |
| **Total** | **₹29,000** | **2900000** |

## Payment schedule
- Advance, on accepted quote: ₹14,500 (1450000 paise)
- Final, on the agreed review gate: ₹14,500 (1450000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
All-web scraping, authenticated scraping, anti-bot circumvention, instant prices. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| SF-01 per-site permission/terms/robots evidence and URL allowlist | Client operator | Open — blocker | M1; blocks capture |
| SF-02 selectors/page structure/broken-selector maintenance owner | Client operator | Open — blocker | M1; blocks capture |
| SF-03 daily schedule/time zone/manual capture/concurrency/timeouts | Client operator + Studio lead | Open — blocker | M1; blocks capture |
| SF-04 price/currency parsing/locale/rounding/cross-currency rule | Client operator | Open — blocker | M1; blocks price history |
| SF-05 threshold comparison/baseline/rule version/trigger reset | Client operator | Open — blocker | M2; blocks alerts |
| SF-06 notification provider/channel/template/destination/consent/dedup | Client operator + provider | Open — blocker | M1; blocks notification |
| SF-07 permitted target fixtures, acceptance signatory and retention | Client owner | Open — blocker | M2/M3; blocks acceptance |
| SF-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
