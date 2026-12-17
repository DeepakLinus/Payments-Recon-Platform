# Payments-Recon-Platform
Daily three-way payments reconciliation and double-entry ledger on AWS (Glue, Athena, Step Functions, Terraform, dbt). Synthetic data.

# Payments Reconciliation & Ledger Platform

A daily three-way reconciliation pipeline on AWS that matches internal transactions, payment gateway settlements and bank statements, and records every movement in a double-entry ledger.

## Problem

Money moves through three systems that each tell a slightly different story: the company's own records, the payment gateway's settlement files and the bank's statement. Amounts differ because of fees and GST, settlements arrive late (T+1 / T+2), refunds and chargebacks reverse earlier entries, and timestamps straddle IST/UTC cutoffs. Finance needs to know every day what matched, what is pending and what is genuinely stuck.

**All data is synthetic**, produced by a generator with a configurable mismatch rate.

## Architecture

```
Postgres (internal txns) --+
Gateway settlement CSV ----+--> S3 landing --> S3 raw (immutable)
Bank statement (UTR) ------+                         |
                                            Glue PySpark (clean)
                                                     |
                                       Iceberg (Glue Catalog) + Athena
                                                     |
                                        dbt star schema + recon engine
                                                     |
                                   Step Functions (EventBridge schedule)
                                                     |
                                         SNS alert on unmatched txns
```

```mermaid
flowchart LR
    A["Internal transactions"] --> L
    B["Gateway settlement CSV<br/>(daily, SFTP)"] --> L
    C["Bank statement<br/>(UTR)"] --> L
    L["S3 landing"] --> R["S3 raw<br/>immutable"]
    R --> G["Glue PySpark<br/>clean + standardize"]
    G --> I[("Iceberg<br/>Glue Catalog")]
    I --> D["dbt on Athena<br/>star schema"]
    D --> M["Reconciliation<br/>1. exact txn ID<br/>2. amount + date + UTR<br/>3. fee-adjusted"]
    M --> F[("fct_recon_results<br/>+ double-entry ledger")]
    F --> N["SNS alert<br/>unmatched / aging"]
    EB["EventBridge"] --> SF["Step Functions"]
    SF -.->|"Glue, dbt, checks"| G
```

All infrastructure is managed with Terraform.

## Design decisions

- **Money is never a float:** integer paise / Decimal only.
- **Raw layer is immutable:** files are never overwritten, which gives an audit trail.
- **Idempotent file processing:** processing the same file twice gives the same result.
- **Layered matching:** exact transaction ID, then amount + date + UTR, then fee-adjusted match. Rule order is chosen to limit false matches.
- **Late settlement is not a mismatch:** items inside the SLA window are marked `pending`.
- **Double-entry ledger** with a daily check that total debits equal total credits.
- **Star schema** in dbt on Athena: `fct_transactions`, `fct_settlements`, `fct_bank_entries`, `fct_ledger_entries`, `fct_recon_results`, `dim_merchant`, `dim_date`, `dim_payment_method`.
- **PII masking** for card numbers and phone numbers.
- **Cost-aware infrastructure:** AWS Budget alert, `terraform destroy` when idle, no MWAA (Step Functions instead).

## Reconciliation statuses

`matched` · `amount_mismatch` · `missing_in_bank` · `missing_in_internal` · `duplicate` · `pending`

Unresolved items are grouped into aging buckets: 0–1, 2–3, 4–7 and 7+ days. A daily summary reports amount matched vs amount stuck, and SNS sends an email alert for unmatched transactions.

## Scenarios the pipeline is designed to handle

- Missing transactions on either side
- Amount mismatch due to gateway fees and GST
- Duplicate records
- Late settlements (T+1 / T+2)
- Refunds and chargebacks
- IST/UTC day-boundary cutoffs

## Tech stack

AWS (S3, Glue, Athena, Step Functions, EventBridge, SNS, IAM), Terraform, PySpark, Apache Iceberg, dbt-athena, pytest, GitHub Actions
