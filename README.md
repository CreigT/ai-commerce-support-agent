# Customer Support Agent — Day 7

**Autonomous AI Commerce · Customer Support module.** Simple, static, no keys. Drafts only — **replies are never auto-sent and no refunds are ever issued.**

Load the orders from the Day 6 Sales / Order Agent (`orders-output.json` → `forSupport`), then log **support tickets** per order: pick the order line, category (`where-is-my-order`, `damaged`, `wrong-item`, `return-refund`, `billing`, `other`), channel, priority (`low` / `normal` / `high` / `urgent`), customer message (≤ 2,000 chars), tone (`warm` / `concise` / `formal`), and optional refund amount requested (strictly validated `≤ order total`). The agent fills an editable **reply draft** from `CONFIG` templates with order facts, scans both customer message and reply draft for **risky promises** beyond policy, computes **SLA due times and live overdue flags**, tracks ticket status (`open` / `waiting` / `resolved`), and escalates qualifying tickets into `forRefund` for the Day 8 Refund / Reputation Agent — all in your browser. Then **copy** or **export** (`support-output.json` / CSV / Markdown).

**Sponsored by CREIGNIFICENT LLC** · Part of CREIGNIFICENT AI OS

- Live preview (any static host): https://raw.githack.com/CreigT/ai-commerce-support-agent/main/index.html
- Repo: https://github.com/CreigT/ai-commerce-support-agent

## How to use (60 seconds)
1. Open `index.html` (double-click, or deploy it).
2. Click **Load sample (Day 6 orders)** — or paste/upload your own `orders-output.json` (or `sample-orders-output.json` from this repo), or add an order line by hand.
3. Pick an order line, choose category, channel, priority, and tone, enter the customer's message (and an optional amount requested for return/damaged/billing escalations).
4. Review the generated **DRAFT — never auto-sent** reply and check any **risky-promise** warnings. Edit the draft if needed.
5. Click **Log support ticket**. Update ticket status (`open` / `waiting` / `resolved`), toggle escalation to `forRefund`, copy reply drafts, or download `support-output.json` / CSV / Markdown.

## How SLA, policy checks & escalations work
| Rule | Behavior |
|---|---|
| SLA targets | Configurable in `CONFIG.slaHours`: `urgent` 2h · `high` 4h · `normal` 24h · `low` 48h |
| Overdue flag | `status !== "resolved"` and current time > `slaDueAt` (optional hours-open offset for testing/backdating) |
| Risky-promise scan | Scans customer message **and** reply draft (including live edits) for unconditional refund guarantees, compensation over `CONFIG.maxPolicyCompensationUsd` ($25), guaranteed delivery dates, unauthorized discounts/waivers, or legal/medical/safety admissions |
| Escalation → `forRefund` | Auto-flagged for `return-refund`, `damaged`, `wrong-item`, or `amountRequested > 0` (or manual toggle); `amountRequested` strictly validated `0 ≤ amount ≤ order total` |
| First-response hours | Recorded when provided or automatically computed when a ticket is marked `resolved` |

Every adjustable setting (reply templates per category × tone, SLA hours, risky-promise regex rules, compensation policy limit, channels, categories, limits, ticket-ID prefix, sample data) is in the single `CONFIG` object at the top of the `<script>` in `index.html`.

## Planned: non-coder front door (wizard.html)

The current UI speaks developer language — JSON contracts, CONFIG blocks, export schemas. A separate **`wizard.html`** is planned as an additive layer that wraps the same engine in plain-English questions ("What did the customer say?", "Is something broken or missing?"), hiding the ticket schema underneath. **`index.html` stays frozen and untouched** — the wizard imports or mirrors `CONFIG` but never modifies the working build. Same engine, different front door, aimed at non-technical operators (daycare owners, solo sellers, service businesses).

## Inter-module contract
- **Input (Day 6):** `orders-output.json` → `forSupport[{orderId, customerName, sku, qty, total, lineTotal, status, paymentStatus, shippingMethod, orderDate}]`. A bare `forSupport` array also works.
- **Output (Day 7):** `support-output.json` (sample: [`sample-support-output.json`](sample-support-output.json)):
  - `module`, `generatedAt`, `sponsor`
  - `summary` — `{total, open, waiting, resolved, overdue, escalatedCount, avgFirstResponseHours, byCategory}`
  - `tickets[]` — `{ticketId, createdAt, slaTargetHours, slaDueAt, overdue, status, firstResponseHours, orderId, customerName, sku, qty, orderTotal, lineTotal, shippingMethod, orderDate, category, channel, priority, tone, customerMessage, replyDraft, draftStatus: "DRAFT — never auto-sent", riskyFlags[], escalateToRefund, amountRequested, escalationReason}`
  - `forRefund[{ticketId, orderId, sku, qty, amountRequested, reason}]` → **Day 8 Refund / Reputation Agent** (`amountRequested` strictly `≤ order total`)
  - `forKpi{tickets, open, waiting, resolved, overdue, escalatedCount, avgFirstResponseHours}` → **Day 9 Analytics / KPI Agent**

## Deploy to Vercel
Import this repo at https://vercel.com/new — Framework: **Other**, no build command, no output directory. `vercel.json` only adds security headers.

## SECURE
- Runs 100% client-side. No API keys, no secrets, no network calls (CSP `connect-src 'none'`, `form-action 'none'`).
- **Drafts only — never auto-sent:** every reply draft is labeled `DRAFT — never auto-sent`; there is no email, chat, webhook, or refund-issuing code path.
- **Risky-promise guardrails:** live regex + dollar-threshold scanning flags promises beyond `CONFIG` policy in both customer messages and edited reply drafts.
- **Amount validation:** `amountRequested` is rejected if negative, non-numeric, or greater than the order's `total`.
- **XSS-safe rendering:** all untrusted input (pasted/uploaded JSON, customer messages, reply drafts, restored storage) is rendered strictly with `textContent` or textarea `.value` — zero `innerHTML` usage.
- **Input & storage caps:** 500 KB max on paste and file upload; 2,000-char cap on customer messages; 20-ticket cap in `localStorage` (`aic-support-agent-v1`). "Clear saved" erases everything.
- **CSV safety:** CSV export neutralizes spreadsheet formula injection (`=`, `+`, `-`, `@`, tab, CR).
- Never commit keys. This module has none; if you add any later, use Vercel environment variables.

## VERIFY
- Open `index.html` → **Load sample (Day 6 orders)** → create a `return-refund` ticket for `SO-20261216-001` ($84.15) with `amountRequested` $43.98 → reply draft fills order facts, ticket auto-escalates to `forRefund`.
- Enter `amountRequested` $999.00 (> $84.15 order total) → rejected with clear error.
- Type `I guarantee an instant full refund and $100 compensation` in the draft → risky-promise warning badges appear immediately.
- Enter `<img src=x onerror=alert(1)>` in customer message → rendered as plain text (zero HTML injection).
- Test CSV export with `=CMD|'/C calc'!A0` → neutralized with leading `'`.
- Compare with `sample-support-output.json` (expected output shape).
- Full checklist: [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) §5. Automated: `tests/test_day7.mjs` (state folder).

## DOCUMENT
- [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) — purpose, trust boundaries, enforcement, non-goals, verification, next step
- [`docs/DATA_CARD.md`](docs/DATA_CARD.md) — fields, method, privacy, limits (also shown on the page)
- `sample-orders-output.json` — Day 6 input sample · `sample-support-output.json` — Day 7 output sample (input for Day 8)
- `og-card.png` — 1200×630 social image (OG/Twitter meta tags are in `index.html`; swap the absolute image URL for your own domain after deploying)

## Platform
| Day | Module | Repo |
|---|---|---|
| 1 | Storefront + Paywall | https://github.com/CreigT/ai-commerce-daily-storefront |
| 2 | Product Research Agent | https://github.com/CreigT/ai-commerce-product-research-agent |
| 3 | Product Creation / Content Agent | https://github.com/CreigT/ai-commerce-product-content-agent |
| 4 | Pricing Agent | https://github.com/CreigT/ai-commerce-pricing-agent |
| 5 | Inventory / Procurement Agent | https://github.com/CreigT/ai-commerce-inventory-agent |
| 6 | Sales / Order Agent | https://github.com/CreigT/ai-commerce-sales-order-agent |
| 7 | **Customer Support Agent** (this repo) | https://github.com/CreigT/ai-commerce-support-agent |
| 8–10 | Refund / Reputation · KPI · Scheduler | coming next |

MIT License · © 2026 CREIGNIFICENT LLC
