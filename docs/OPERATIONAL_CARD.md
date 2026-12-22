# Operational Card — Customer Support Agent (Day 7)

**Module:** `ai-commerce-support-agent` · **Sponsor:** CREIGNIFICENT LLC · **Platform:** CREIGNIFICENT AI OS — Autonomous AI Commerce

## 1. Purpose
Turn Day 6 draft order lines (`orders-output.json` → `forSupport`) into structured support tickets with deterministic reply drafts, live risky-promise policy checks, SLA due-time / overdue tracking, and validated `forRefund` escalations for Day 8 — entirely in the browser with no API keys, no outbound messaging, and no automatic refunds.

## 2. Trust boundaries
- **Untrusted inputs:** pasted or uploaded JSON files (500 KB cap), manually entered order lines, customer messages (≤ 2,000 chars), edited reply drafts, and data restored from `localStorage`.
- **Trusted configuration:** the single `CONFIG` object at the top of the `<script>` in `index.html` (templates, SLA targets, risky-promise regexes, compensation ceiling, limits).
- **Network boundary:** none. CSP enforces `connect-src 'none'` and `form-action 'none'`. Nothing leaves the browser unless the user explicitly copies or downloads an export file.

## 3. Enforcement
- **No auto-send / no auto-refund:** reply drafts are hard-labeled `DRAFT — never auto-sent`. No email, webhook, CRM, or payment API exists in the code.
- **Amount ceiling:** `amountRequested` must be finite, `>= 0`, and `<= orderTotal`; invalid values block ticket creation and are clamped/rejected before reaching `forRefund`.
- **Risky-promise guardrails:** both customer message and reply draft (including live edits) are scanned against `CONFIG.riskyPromiseRules` and `CONFIG.maxPolicyCompensationUsd`; matches surface warning badges and are recorded in `ticket.riskyFlags`.
- **DOM safety:** zero `innerHTML`; all dynamic text is written via `textContent` or input/textarea `.value`.
- **Export safety:** CSV cells beginning with `=`, `+`, `-`, `@`, tab, or CR are prefixed with `'` to neutralize spreadsheet formula injection.
- **Resource bounds:** 500 KB max paste/file size, 100 max loaded order lines, 2,000-char max customer message, 20-ticket `localStorage` cap.

## 4. Non-goals
- Does not send emails, SMS, chat replies, or social DMs.
- Does not issue refunds, chargebacks, or store credits (hands off `forRefund[]` to Day 8).
- Does not connect to Zendesk, Freshdesk, Shopify, Stripe, or any LLM API.
- Does not provide legal, tax, or regulatory compliance advice.

## 5. Verification
1. Load sample Day 6 orders (`sample-orders-output.json`) and verify 4 `forSupport` lines populate the order picker.
2. Create tickets across categories (`where-is-my-order`, `damaged`, `wrong-item`, `return-refund`, `billing`, `other`) and tones (`warm`, `concise`, `formal`); confirm order facts interpolate cleanly into the reply draft.
3. Verify `amountRequested > orderTotal` and negative amounts are rejected.
4. Verify risky-promise phrases (unconditional refund, > $25 credit, guaranteed delivery date, legal/safety admission, waiving return rules) trigger warnings in both customer message and edited reply draft.
5. Verify SLA target hours (`urgent` 2h, `high` 4h, `normal` 24h, `low` 48h), `slaDueAt`, and `overdue` flag when past due; verify resolving a ticket clears `overdue` and records `firstResponseHours`.
6. Verify `forRefund` contains only escalated tickets with `amountRequested <= orderTotal`, and `forKpi` matches ticket counts and `avgFirstResponseHours`.
7. Verify XSS payloads in JSON and form inputs render as literal text (no script execution, no `innerHTML`).
8. Verify 2,000-char cap, 500 KB paste/file cap, 20-ticket `localStorage` cap, "Clear saved", CSV formula neutralization, and CSP compatibility.

## 6. Next step
**Day 8 — Refund / Reputation Agent** (`ai-commerce-refund-reputation-agent`): consumes `support-output.json` → `forRefund[{ticketId, orderId, sku, qty, amountRequested, reason}]`, evaluates refund eligibility and partial/full refund math against policy, drafts customer resolution notes and review-recovery follow-ups (never auto-issuing refunds), and feeds `forKpi` to Day 9.
