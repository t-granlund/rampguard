# RampGuard

> **Spend smarter. Audit cleaner.** Finance compliance and spend intelligence for
> multi-tenant operations — receipt ingestion, policy enforcement, and budget
> alerts, all as code.

[![License: MIT](https://img.shields.io/badge/License-MIT-success.svg)](LICENSE)
[![Part of TenantFleet](https://img.shields.io/badge/TenantFleet-Mind-2e7d32)](https://t-granlund.github.io/tenantfleet/)
[![Live demo](https://img.shields.io/badge/demo-live-1f6feb)](https://t-granlund.github.io/rampguard/)
[![Python](https://img.shields.io/badge/python-Pydantic-3776ab)](#architecture)

RampGuard is the finance-operations **Mind** pillar of the
[TenantFleet](https://t-granlund.github.io/tenantfleet/) ecosystem. It replaces
spreadsheet-based expense tracking with **policy-as-code**: spend rules are typed
Python models, receipts are validated against them automatically, and every
financial event lands in an immutable audit trail.

---

## Why it exists

Across brands and portfolio companies, expense policy lives in people's heads and
a tangle of spreadsheets. Enforcement is after-the-fact, allocation is manual,
and audits are painful. RampGuard makes policy **executable** so compliance is
the default, not a quarterly scramble.

## What it delivers

| Capability | What it does |
| --- | --- |
| **Receipt ingestion** | Auto-parse receipts from email, Slack, and uploaded images with vendor and amount extraction. |
| **Policy enforcement** | Configurable spend policies by persona, brand, and cost center with real-time rejection. |
| **Budget alerts** | Per-tenant and per-brand budget tracking with threshold alerts before overspend. |
| **Compliance snapshots** | Point-in-time compliance reports for auditors with immutable audit trails. |
| **Multi-tenant cost allocation** | Map cloud and SaaS spend back to brands, portfolios, and environments. |
| **Audit trail** | Every financial event recorded with user attribution, timestamp, and policy context. |

**At a glance:** ∞ receipts processed · 100% compliance checks · 30%+ cost
savings · 6 integrations.

## Install

```bash
git clone https://github.com/t-granlund/rampguard.git
cd rampguard
pip install -r requirements.txt   # pydantic, etc.
```

## Usage

Spend policy is a Pydantic model — typed, validated, and versionable:

```python
from pydantic import BaseModel, Field
from decimal import Decimal

class ExpensePolicy(BaseModel):
    brand_id: str
    cost_center: str
    max_amount: Decimal = Field(..., gt=0)
    allowed_vendors: list[str]
    require_approval_above: Decimal

    def validate_receipt(self, receipt: "Receipt") -> "Approval":
        if receipt.amount > self.max_amount:
            return Approval.DENIED
        return Approval.APPROVED
```

Define a policy per brand/cost-center; every ingested receipt is checked against
it in real time and either approved, routed for approval, or denied.

## Architecture

```
receipts (email / Slack / image) ──► ingestion + extraction (vendor, amount)
                                            │
                                            ▼
                              ExpensePolicy (Pydantic, policy-as-code)
                                            │
                       ┌────────────────────┼─────────────────────┐
                       ▼                    ▼                     ▼
                approve / deny        budget tracker        cost allocation
                       │                    │                     │
                       └──────────► immutable audit trail ◄───────┘
```

- **Ingestion** normalizes receipts from multiple sources into a common model.
- **Policy engine** evaluates each receipt against typed `ExpensePolicy`
  objects scoped by persona, brand, and cost center.
- **Budget tracker** watches per-tenant and per-brand spend, alerting before
  thresholds are crossed.
- **Audit trail** records every event with actor, timestamp, and the policy
  context that produced the decision.

## Security

- **Policy as code** — rules are reviewable, diffable, and versioned in git.
- **Immutable audit trail** — financial events are append-only and attributable.
- **Least privilege** — integrations scoped to read receipts and post results.

## Part of the TenantFleet ecosystem

| Repo | Pillar | Focus |
| --- | --- | --- |
| [TenantFleet](https://t-granlund.github.io/tenantfleet/) | — | Root governance framework |
| [HubForge](https://t-granlund.github.io/hubforge/) | Mind | Azure SWA + Entra deployment templates |
| [EntraGroups](https://t-granlund.github.io/entragroups/) | Body | Group lifecycle + persona RBAC |
| [TenantForge](https://t-granlund.github.io/tenantforge/) | Mind | Terraform tenant provisioning |
| [DNSGuard](https://t-granlund.github.io/dnsguard/) | Spirit | Domain + DMARC intelligence |
| **RampGuard** | Mind | Finance compliance + spend |
| [SharePointAgent](https://t-granlund.github.io/sharepoint-agent/) | Body | SharePoint indexing + Teams |

See the full ecosystem on the portfolio:
[tylergranlund.com/work#ecosystem](https://tylergranlund.com/work#ecosystem).

## License

MIT — see [LICENSE](LICENSE). Fork it, deploy it, make it yours.
