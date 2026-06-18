# AGENT.MD

## Purpose

This repository contains automation and agent guidance to resolve outstanding Ramp expenses for the current Ramp user by:

* Pulling all transactions that are not submitted or otherwise require action
* Detecting what is missing per transaction (receipt, memo, tracking category, attendee, trip)
* Inferring memo and coding patterns from prior completed transactions
* Locating receipts via email, vendor portals, or browser automation
* Uploading receipts and completing required fields in Ramp so expenses can be submitted

This file is written for use by an AI coding agent operating in this repo.

---

## Ground rules

* Do not commit secrets, access tokens, or browser storage state to git
* Prefer API based automation when possible; use browser automation only when the API cannot complete the step
* Keep a complete audit trail for every action taken: what was changed, when, and by which automation step
* Always support a dry run mode that performs reads and planning only

---

## Current outstanding snapshot

The agent must treat the list below as a starting snapshot only. The API response indicates additional transactions exist beyond this page and must be paginated.

The following transactions were observed with missing items. Each has a direct transaction link.

### Missing receipt (observed)

| Transaction UUID | Date (UTC) | Merchant | Amount | Spend allocation | Missing | Link |
|---|---|---:|---:|---|---|---|
| 7e7a872f-d13d-4daf-b1e0-b9478e82bf94 | 2025-11-09 | Microsoft Office / Azure | 2,293.89 | Dues & Subs - Holco | Receipt | https://app.ramp.com/business-overview/transactions/7e7a872f-d13d-4daf-b1e0-b9478e82bf94 |
| aaa7f3d1-5d97-4b30-ad69-9e5d32d06962 | 2025-11-08 | Adobe | 130.60 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/aaa7f3d1-5d97-4b30-ad69-9e5d32d06962 |
| 701a2ffe-5aee-4d1f-b912-108bcaea9a37 | 2025-11-07 | Freshworks | 5,796.00 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/701a2ffe-5aee-4d1f-b912-108bcaea9a37 |
| 9f4296c8-748e-4738-9d83-7b8ce7c2a4e3 | 2025-11-05 | Microsoft Office / Azure | 625.00 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/9f4296c8-748e-4738-9d83-7b8ce7c2a4e3 |
| bfad8f97-ad63-40c4-acdb-59fa15adc18a | 2025-11-02 | OpenAI | 65.33 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/bfad8f97-ad63-40c4-acdb-59fa15adc18a |
| c96327b0-336f-4a10-b3ba-dea697f1e204 | 2025-10-20 | Github | 4.36 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/c96327b0-336f-4a10-b3ba-dea697f1e204 |
| a4133402-0efb-49c0-9c3d-31af84609005 | 2025-10-20 | Cloudflare | 10.46 | Dues & Subs - Holco | Receipt | https://app.ramp.com/business-overview/transactions/a4133402-0efb-49c0-9c3d-31af84609005 |
| fb145f94-1370-41e6-ab75-2fb5cf385c99 | 2025-10-17 | Cloudflare | 4.84 | Dues & Subs - Holco | Receipt | https://app.ramp.com/business-overview/transactions/fb145f94-1370-41e6-ab75-2fb5cf385c99 |
| 073a661b-a7b9-47a1-9d89-8dcf9ced6657 | 2025-10-09 | Microsoft Office / Azure | 2,035.31 | Dues & Subs - Holco | Receipt | https://app.ramp.com/business-overview/transactions/073a661b-a7b9-47a1-9d89-8dcf9ced6657 |
| 434ba80d-557c-4912-861e-04b82e7db47a | 2025-10-08 | Adobe | 130.60 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/434ba80d-557c-4912-861e-04b82e7db47a |
| 13bf1e0b-4934-42be-bbd5-b1ef3c1410bc | 2025-10-08 | Anthropic | 106.64 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/13bf1e0b-4934-42be-bbd5-b1ef3c1410bc |
| be3c4186-a9cb-4dd1-91f9-9a8bcbcbb339 | 2025-10-02 | OpenAI | 65.33 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/be3c4186-a9cb-4dd1-91f9-9a8bcbcbb339 |
| 3bac61e5-bd3a-4fe6-ac8f-cc27acf47992 | 2025-09-27 | Microsoft Office / Azure | 2,110.40 | Dues & Subs - Holco | Receipt | https://app.ramp.com/business-overview/transactions/3bac61e5-bd3a-4fe6-ac8f-cc27acf47992 |
| 42227eee-5450-435f-aebf-c1f3e58dd7e0 | 2025-09-09 | Amazon | 564.29 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/42227eee-5450-435f-aebf-c1f3e58dd7e0 |
| 62a23463-071c-4d1b-a44b-87114c3caae8 | 2025-09-08 | Adobe | 130.60 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/62a23463-071c-4d1b-a44b-87114c3caae8 |
| 10cf4109-e79a-45bb-859f-0b6f1c921d7e | 2025-09-08 | Fedex | 67.58 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/10cf4109-e79a-45bb-859f-0b6f1c921d7e |
| 40e02455-9721-4022-ab96-8fe94d9627ca | 2025-09-02 | OpenAI | 65.33 | General Expenses | Receipt | https://app.ramp.com/business-overview/transactions/40e02455-9721-4022-ab96-8fe94d9627ca |

### Missing receipt and memo (observed)

| Transaction UUID | Date (UTC) | Merchant | Amount | Spend allocation | Missing | Link |
|---|---|---:|---:|---|---|---|
| 2d01a81a-a973-4cab-a38a-f73d57195f7d | 2025-08-19 | Adobe | 17.05 | General Expenses | Receipt, Memo | https://app.ramp.com/business-overview/transactions/2d01a81a-a973-4cab-a38a-f73d57195f7d |
| cdd61b09-339d-4af4-9620-23b1b7fdf60c | 2025-08-18 | American Airlines | 671.36 | General Expenses | Receipt, Memo | https://app.ramp.com/business-overview/transactions/cdd61b09-339d-4af4-9620-23b1b7fdf60c |

### Missing memo only (observed)

| Transaction UUID | Date (UTC) | Merchant | Amount | Spend allocation | Missing | Link |
|---|---|---:|---:|---|---|---|
| 3aac9865-51ef-4058-8c43-8e75768e4598 | 2025-08-13 | Delta Air Lines | 646.97 | General Expenses | Memo | https://app.ramp.com/business-overview/transactions/3aac9865-51ef-4058-8c43-8e75768e4598 |
| a1133ee8-c212-4dae-b46d-55bedcf0c1a8 | 2025-08-09 | Microsoft Office / Azure | 100.00 | General Expenses | Memo | https://app.ramp.com/business-overview/transactions/a1133ee8-c212-4dae-b46d-55bedcf0c1a8 |
| 6a2142df-6e7d-437f-8e8b-ce17bb52b8fd | 2025-08-09 | Microsoft Office / Azure | 7.68 | General Expenses | Memo | https://app.ramp.com/business-overview/transactions/6a2142df-6e7d-437f-8e8b-ce17bb52b8fd |

### Important note

The API response indicates `total_count: 182` and provides a `next_page_cursor`. The agent must paginate and then filter for only actionable items. This snapshot is not complete.

---

## What counts as “needs attention”

Treat a transaction as actionable if any of the following are true:

* `missing_receipt` is true
* `missing_memo` is true
* `missing_tracking_categories` is non empty
* `missing_attendee` is true
* `missing_trip` is true
* The transaction is in a non submitted state, if transaction status fields are available in the API response

If the API response does not include status fields, the agent must pull additional transaction details or rely on the Ramp UI per transaction link to confirm submit readiness.

---

## Target output artifacts

The agent must produce two files in `./data/`:

### 1) `outstanding_transactions.csv`

One row per actionable transaction with:

* `transaction_uuid`
* `transaction_time_utc`
* `merchant_name`
* `amount`
* `spend_allocation_name`
* `missing_receipt`
* `missing_memo`
* `missing_tracking_categories`
* `missing_attendee`
* `missing_trip`
* `reason_or_justification`
* `suggested_memos_json`
* `transaction_link`
* `priority`
* `receipt_search_terms`
* `receipt_status` (not_started, found, downloaded, uploaded, failed)
* `memo_status` (not_started, set, failed)
* `notes`

### 2) `merchant_patterns.csv`

Derived from prior completed transactions to standardize memos and codings per merchant:

* `merchant_key`
* `spend_allocation_name`
* `common_memo_template`
* `common_category`
* `common_department`
* `examples_json`

If the Ramp API does not provide category and department fields, the agent must either:
* infer only memo templates from `reason_or_justification` and prior memos, or
* read the Ramp UI transaction details via browser automation and extract coding data

---

## Priority model

Assign `priority` as:

* P0: missing tracking categories, missing receipt, and missing memo
* P1: missing receipt and missing memo
* P2: missing receipt only
* P3: missing memo only
* P4: everything else missing (attendee, trip) without receipt or memo missing

Within each priority tier, sort by amount descending.

---

## Receipt retrieval strategy

Use this order:

1) Email search via Microsoft Graph
2) Vendor billing portals
3) Ramp UI download or upload via browser automation

### Email search via Graph

The agent should locate receipts by searching email for:

* Merchant name variants: `Microsoft`, `Azure`, `Adobe`, `OpenAI`, `Anthropic`, `GitHub`, `Cloudflare`, `Amazon`, `FedEx`, `American Airlines`, `Delta`
* Keywords: `receipt`, `invoice`, `payment`, `charged`, `order`, `billing`
* Date window: transaction date minus 7 days through transaction date plus 7 days
* Amount string variants: exact amount and rounded variants

Receipts can appear as:
* PDF attachments
* HTML invoices
* Portal links that require sign in

The agent should download and store receipts to `./receipts/` using a deterministic filename:

`YYYY-MM-DD_merchant_amount_transaction-<uuid>.pdf`

### Vendor portal retrieval

Common portals to check:

* Microsoft: Microsoft 365 admin center billing, Azure cost management billing, Microsoft Store order history
* Adobe: Adobe Admin Console billing
* GitHub: GitHub organization billing invoices
* Cloudflare: Cloudflare billing
* OpenAI: OpenAI billing and invoices
* Anthropic: Anthropic billing portal
* Airlines: confirmation emails are usually sufficient; otherwise airline receipt pages
* Amazon: orders and invoices by order date

Portal retrieval can be either API based or automated browser based depending on access.

---

## Ramp completion strategy

Prefer API if supported for:
* Setting memo
* Uploading receipt
* Setting tracking categories
* Submitting expense

If the Ramp API does not support these for the current integration, use browser automation to:

* Open `transaction_link`
* Confirm missing items shown in the UI match the plan
* Upload receipt from local path
* Set memo using the best suggested memo or memo template
* Set required tracking categories
* Submit

---

## Browser automation guidance

Use Playwright as the default automation framework.

Key requirements:

* Store login state locally in a non committed file, for example `./.auth/ramp-storage-state.json`
* Avoid automating MFA on every run, rely on stored state, prompt for re auth only when needed
* Use stable selectors: role and label based selectors preferred over brittle CSS selectors
* Implement retries with exponential backoff for navigation and upload steps
* Capture screenshots on failure to `./artifacts/screenshots/`

---

## Repo structure to implement

Suggested structure:

* `./data/`
  * `outstanding_transactions.csv`
  * `merchant_patterns.csv`
* `./receipts/`
  * downloaded invoices and receipts
* `./scripts/`
  * `pull_ramp_transactions.py` or `.ts`
  * `build_outstanding_csv.py`
  * `build_merchant_patterns.py`
  * `graph_receipt_harvester.py`
  * `playwright_ramp_uploader.ts`
* `./artifacts/`
  * `screenshots/`
  * `logs/`

---

## Configuration and secrets

Store configuration in `.env` and keep it out of git.

Suggested environment variables:

* `RAMP_ENV` (prod)
* `RAMP_USER_SCOPE` (my_transactions)
* `GRAPH_TENANT_ID`
* `GRAPH_CLIENT_ID`
* `GRAPH_CLIENT_SECRET` or certificate path
* `GRAPH_MAILBOX_USER_PRINCIPAL_NAME`
* `RECEIPT_OUTPUT_DIR` (default `./receipts`)
* `AUTH_STATE_PATH` (default `./.auth/ramp-storage-state.json`)
* `DRY_RUN` (true or false)

If your org requires delegated Graph access, the agent must implement an interactive auth path for local runs.

---

## Operational workflow

### Step 1: Pull and build the worklist

* Paginate through all Ramp transactions available to the current user scope
* Filter to actionable items based on missing flags and non submitted status if available
* Write `./data/outstanding_transactions.csv`

### Step 2: Learn memo and coding patterns

* Pull historical completed transactions for the same merchants and spend allocations
* Build `./data/merchant_patterns.csv`
* For each outstanding item, compute a recommended memo and coding template

### Step 3: Retrieve receipts

* For each outstanding row with `missing_receipt = true`:
  * Search email via Graph and download receipts
  * If no receipt found, attempt vendor portal retrieval
  * If still not found, flag for manual review and do not attempt blind uploads

### Step 4: Apply updates in Ramp

* For each outstanding row:
  * Upload receipt if available and required
  * Set memo if required
  * Set tracking categories if required
  * Submit if all requirements are met

### Step 5: Produce run results

Write a run summary to `./artifacts/logs/` including:

* counts by priority
* receipts found and uploaded
* transactions completed
* failures and why

---

## Success criteria

The automation is successful when:

* every item in `outstanding_transactions.csv` has either:
  * been completed in Ramp, or
  * been moved to a clear exception state with a reason
* receipts are stored locally with deterministic filenames
* the agent can re run idempotently without duplicating uploads or overwriting correct data

---

## Open items for the agent to confirm

Because API capabilities differ by Ramp org configuration, the agent must confirm:

* whether Ramp API supports receipt upload and memo updates for the current connection
* whether transaction status can be read directly from the API response
* whether any tracking categories exist in this org and how they are represented in API and UI

If any of these are not available via API, implement Playwright based UI completion as the fallback.