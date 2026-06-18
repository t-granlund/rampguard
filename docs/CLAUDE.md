# Ramp Agent — Claude Instructions

## Project Overview

Playwright + Python automation for managing Ramp corporate card expenses at Example Organization.
Goals: fill memos/categories, attach receipts, and submit all outstanding transactions.

## Key Commands

### TypeScript / Playwright (Ramp browser automation)
```bash
# Always use --transpile-only (tsconfig doesn't include dom lib)
npx ts-node --transpile-only ramp_discover_unknown.ts
npx ts-node --transpile-only ramp_phase2_receipts.ts
npx ts-node --transpile-only playwright_submit_expenses.ts
```

### Python (email/receipt sends via Microsoft Graph)
```bash
# Always use .venv/bin/python3, NOT system python3
.venv/bin/python3 scripts/inbox_receipt_harvester.py --dry-run    # preview
.venv/bin/python3 scripts/inbox_receipt_harvester.py --harvest-only  # download only
.venv/bin/python3 scripts/inbox_receipt_harvester.py              # harvest + send

.venv/bin/python3 scripts/send_vendor_invoices.py --dry-run
.venv/bin/python3 scripts/send_missing_receipts.py --dry-run
```

### Run discovery sweep (Playwright, ~10 min)
```bash
npx ts-node --transpile-only ramp_discover_unknown.ts
```

## Architecture

```
ramp_automation/
  tools/email_to_ramp.py    # RampEmailForwarder — sends PDFs to receipts@ramp.com
scripts/
  inbox_receipt_harvester.py  # Reads inbox, downloads PDFs, sends to Ramp
  send_vendor_invoices.py     # Sends known vendor PDFs to known TX IDs
  send_missing_receipts.py    # Older send script for GitHub/Adobe
receipts/
  github/                   # GitHub Enterprise + Personal invoices
  anthropic/                # Anthropic Claude API invoices
  openai/                   # OpenAI invoices
  Adobe Invoices/           # Adobe Creative Cloud invoices
  misc/                     # Freshworks + others
  sent/                     # Archive of sent receipts
artifacts/                  # JSON reports from discovery runs
.auth/ramp-storage-state.json  # Playwright Ramp session (expires periodically)
```

## Microsoft Graph / SP Credentials

**Two SP app registrations in `.env`:**

| Variable | App | Permissions |
|---|---|---|
| `AZURE_CLIENT_ID` (96b5cfbe) | Azure app | `Mail.Read` + `Mail.Send` ✅ USE THIS for inbox reads |
| `GRAPH_CLIENT_ID` (d7393b7f) | Email Brain | `Mail.Send` only (403 on Mail.Read) |

`inbox_receipt_harvester.py` uses `AZURE_CLIENT_ID` credentials for `Mail.Read`.
`RampEmailForwarder` uses `GRAPH_CLIENT_ID` credentials for `Mail.Send`.

Mailbox: `admin@example-example-organization.com`

## How receipts@ramp.com Auto-Matching Works

When sending a PDF to `receipts@ramp.com`, Ramp matches by:
1. **Transaction ID** (if included in email body) — most reliable
2. Merchant name
3. Amount (fuzzy)
4. Date

Always include the `transaction_id` UUID when known.

## Outstanding Transactions Status (as of 2026-03-03)

Discovered 14 transactions needing receipts. Discovery artifacts in `artifacts/discover_unknown_2026-03-03.json`.

| TX | Amount | Merchant | Status |
|---|---|---|---|
| b2b5bdb2 | $347.20 | GitHub Enterprise | receipt sent via harvester ✅ |
| fbe07e25 | $108.88 | Anthropic | receipt sent via harvester ✅ |
| c5cefee3 | $4.36 | GitHub Personal | receipt sent via harvester ✅ |
| 13bf1e0b | $106.64 | Anthropic | receipt sent via harvester ✅ |
| be3c4186 | $65.33 | OpenAI Aug 2025 | receipt sent (0009) via harvester ✅ |
| 40e02455 | $65.33 | OpenAI Sep 2025 | receipt sent (0010) via harvester ✅ |
| 2a9d212b | $65.33 | OpenAI Jul 2025 | receipt sent (0008) via harvester ✅ |
| 701a2ffe | $5,796.00 | Freshworks | wrong file sent (daily_metrics!) — RESEND NEEDED |
| 434ba80d | $130.60 | Adobe Oct 2025 | no receipt found — check inbox |
| 8b776e97 | $104.48 | Adobe Aug 2025 | no receipt found — check inbox |
| ccbc5919 | $104.48 | Adobe Jul 2025 | no receipt found — check inbox |
| 42227eee | $564.29 | Amazon | wrong receipts sent — check inbox |
| 10cf4109 | $67.58 | FedEx | no receipt — check inbox |
| cdd61b09 | $671.36 | American Airlines | no receipt — check inbox |

## Known Issues / Gotchas

- **daily_metrics_1155498.pdf**: Freshworks analytics report (NOT an invoice). Was erroneously sent 10+ times to Ramp. Skip it in all scripts.
- **Freshworks invoices**: `receipts/misc/invoice_FW514796.pdf` and `invoice_FW514797.pdf` are the real invoices (downloaded from inbox). Use `invoice_FW514796.pdf` for TX 701a2ffe.
- **Adobe Jul/Aug/Oct 2025**: Not in workspace. The `Invoice_7241007933_INVOICE*.pdf` series covers Nov 2025–Feb 2026 (already sent). Older invoices may be in inbox.
- **GitHub Enterprise Nov–Feb**: Already submitted/awaiting reviewer. Do NOT re-send with wrong TXs.
- **Ramp transaction access**: Tyler can only fill/submit his own card transactions via Playwright. Other employees' transactions show "couldn't find this" when navigating by URL.
- **Anthropic invoice numbering**: `Invoice-4A1D50D3-NNNN.pdf` where org=4A1D50D3, invoice#=NNNN. 0014 = Feb–Mar 2026.

## Workflow for New Sessions

1. Check `artifacts/` for latest discovery JSON
2. Re-run `ramp_discover_unknown.ts` if >1 day old
3. Check `receipts/` dirs for any un-sent PDFs
4. Use `inbox_receipt_harvester.py --harvest-only` to find new inbox receipts
5. Use `send_vendor_invoices.py` or targeted scripts to send specific TXs
6. Re-run discovery to verify all submitted
