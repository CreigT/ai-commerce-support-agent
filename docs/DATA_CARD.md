# Data Card — Customer Support Agent (Day 7)

## Inputs
- **Day 6 `orders-output.json` → `forSupport[]`** (paste, upload ≤ 500 KB, or built-in sample; bare array also accepted): `orderId`, `customerName`, `sku`, `qty`, `total`, `lineTotal`, `status`, `paymentStatus`, `shippingMethod`, `orderDate`.
- **Support ticket fields (user-entered):** selected order line, category (`where-is-my-order`, `damaged`, `wrong-item`, `return-refund`, `billing`, `other`), channel (`email`, `chat`, `social`, `phone`, `web-form`), priority (`low`, `normal`, `high`, `urgent`), tone (`warm`, `concise`, `formal`), customer message (≤ 2,000 chars), optional `amountRequested` (≤ order total), optional escalation toggle, optional hours-open / first-response hours.

## Outputs
- **`support-output.json`** — `{ module, generatedAt, sponsor, summary, tickets[], forRefund[], forKpi }`:
  - `tickets[]`: ticket metadata, SLA due time & `overdue` flag, status (`open` / `waiting` / `resolved`), `firstResponseHours`, customer message, `replyDraft` (marked `DRAFT — never auto-sent`), `riskyFlags[]`, escalation fields.
  - `forRefund[]`: `{ ticketId, orderId, sku, qty, amountRequested, reason }` for Day 8 Refund / Reputation Agent (`amountRequested ≤ order total`).
  - `forKpi`: `{ tickets, open, waiting, resolved, overdue, escalatedCount, avgFirstResponseHours }` for Day 9 Analytics / KPI Agent.
- **CSV export:** one row per ticket, formula-neutralized against `=`, `+`, `-`, `@`, tab, and CR.
- **Markdown export:** human-readable summary, ticket log, reply drafts, and `forRefund` table.

## Method
Deterministic template interpolation, regex/threshold policy scanning, and arithmetic SLA/KPI calculation. No AI model, no network requests, no randomness.

## Source
Built-in sample data comes from Day 6 `sample-orders-output.json` (synthetic orders and fictional customers). No scraped, purchased, or real personal data.

## Privacy
Customer names and support messages you enter stay strictly in your browser's `localStorage` (key `aic-support-agent-v1`, last 20 tickets) and in files you explicitly download. Nothing is transmitted over the network. Day 6's `forSupport` input already omits customer emails. Use **Clear saved** to erase all stored data.

## Known limits / bias
Single-browser storage (no multi-agent sync); English template strings; regex-based risky-promise scanning catches common policy violations but is not a substitute for human review; single currency (USD); no outbound messaging or payment processing. Not legal advice.

## License
MIT (see `LICENSE`). Support responses and refund approvals remain the user's responsibility.
