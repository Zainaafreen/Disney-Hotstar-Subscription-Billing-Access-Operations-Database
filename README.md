# Disney+ Hotstar Subscription Billing & Access Operations Database

**Role:** SQL Developer  |  **Runtime:** Google Colab  |  **Database:** SQLite  |  **Domain:** OTT Streaming (Media & Entertainment)

> Brand note: the project title keeps the legacy Disney+ Hotstar label for this data domain. Current India platform branding is JioHotstar.

## Project Overview

Subscription operations teams need billing, renewal, cancellation, refund, device and access-entitlement records to agree with each other. When they do not, customers are charged but cannot watch, are charged twice, or keep access they should not have.

This project builds a SQL-led control environment that:

- models the business in a normalized relational database,
- pulls data from an internal REST API and validates it,
- detects billing and access exceptions with transparent business rules,
- answers 13 business questions in SQL,
- proves transaction safety with COMMIT and ROLLBACK,
- defines a daily exception workflow, a scheduled report and safe engineering practices.

## Key Business Problem

The highest-impact case is **a customer who was charged successfully but has no usable access**. Usable access means an `ACTIVE` entitlement attached to an `ACTIVE` device. The database also finds duplicate renewal charges, wrong amounts, failed renewals, and access that was not removed after cancellation, expiry or refund.

## Tech Stack

Google Colab, Python, SQLite, SQL, Requests, JSON, Pandas, Matplotlib, Graphviz, a temporary internal API (provided by the setup cells).

## Database Design

**7 core tables**

| Table | Primary key | Purpose |
|---|---|---|
| `users` | `user_id` | Account identity, city, signup date, status |
| `plans` | `plan_id` | Plan name, billing cycle, price, device limit, tier |
| `subscriptions` | `subscription_id` | Links a user to a plan, with lifecycle status |
| `devices` | `device_id` | Registered devices per user |
| `payment_attempts` | `payment_id` | Billing attempts and renewal charges |
| `subscription_events` | `event_id` | Renewal, cancellation, refund and expiry history |
| `access_entitlements` | `subscription_id` + `device_id` (composite) | Device-level access state, the bridge between subscriptions and devices |

**3 system-managed tables:** `subscription_ledger`, `subscription_exceptions`, `api_ingestion_runs`.

**8 relationships:** users → subscriptions, plans → subscriptions, users → devices, subscriptions → payment_attempts, subscriptions → subscription_events, payment_attempts → subscription_events, subscriptions → access_entitlements, devices → access_entitlements.

Foreign keys are enforced with `PRAGMA foreign_keys = ON`. CHECK constraints control status and value fields, and 10 indexes support the common searches and joins.

## Dataset

Generated from a fixed seed (`20260814`), so every run gives the same results.

| Resource | Rows |
|---|---|
| users | 120 |
| plans | 5 |
| subscriptions | 180 |
| devices | 300 |
| payment_attempts | 1,250 |
| subscription_events | 520 |
| access_entitlements | 228 |

Controlled anomalies are built in so the exception rules have something to find.

## Internal API Activities

| Activity | Method | What it proves | Expected status |
|---|---|---|---|
| API-Q1 | GET | Filtered read (renewal, success, UPI, limit 5) | 200 |
| API-Q2 | POST | Create a billing attempt | 201 |
| API-Q3 | PUT | Replace a whole record | 200 |
| API-Q4 | PATCH | Update only selected fields | 200 |
| API-Q5 | GET → DELETE → GET | Delete and verify it is gone | 200, 200, 404 |

## Exception Rules

| Exception | Condition | Severity |
|---|---|---|
| `CHARGED_WITHOUT_ACTIVE_ACCESS` | Recent successful renewal but no ACTIVE entitlement on an ACTIVE device | CRITICAL |
| `DUPLICATE_RENEWAL_CHARGE` | More than one successful renewal on the same subscription and date | CRITICAL |
| `PAYMENT_AMOUNT_MISMATCH` | Successful amount differs from the plan price | HIGH |
| `FAILED_RENEWAL_OPEN` | Past-due subscription whose latest renewal attempt failed | HIGH |
| `CANCELLED_WITH_ACTIVE_ACCESS` | Cancelled subscription still has ACTIVE access | HIGH |
| `REFUND_ACCESS_NOT_REVOKED` | Completed refund but access is still ACTIVE | MEDIUM |
| `EXPIRED_WITH_ACTIVE_ACCESS` | Expired subscription still has ACTIVE access | MEDIUM |

## SQL Business Questions (Q1 to Q13)

| Group | Questions | Skills used |
|---|---|---|
| Foundations | Q1 to Q4 | JOIN, WHERE, ORDER BY, LIMIT, GROUP BY, HAVING, LEFT JOIN, anti-join, CASE |
| Functions, sets, subqueries, CTEs | Q5 to Q8 | INTERSECT, UPPER, SUBSTR, CAST, COALESCE, date arithmetic, scalar subquery, multiple CTEs |
| Window functions | Q9 to Q13 | RANK, DENSE_RANK, ROW_NUMBER, LAG, running total, 7-day moving average |

## Transactions, Automation and Engineering

- **T1** commits an approved +149.00 ledger adjustment, and the row stays.
- **T2** rolls back an unapproved -99.00 adjustment, and the row is gone.
- **AUTO-FLOW:** 7-step daily process (trigger, API call, validation, raw JSON, SQLite load, SQL report, logging).
- **AUTO-REPORT:** grouped open-exception report for scheduled runs.
- **AUTO-CRON:** `0 8,12,16 * * *`, `0 17 * * 1-5`, `0 0 * * *`, `0 2 * * 0`.
- **ENG-GIT** and **ENG-CHANGE:** 8-step Git collaboration and safe database-change workflows.

## Results

All 26 activities show **Passed** in the final progress dashboard. The notebook also includes charts for open exceptions by type, revenue by plan, July daily revenue with a 7-day moving average, and cancellations per day.

## How to Run

1. Open `Hotstar_SQL_Developer_Project.ipynb` in [Google Colab](https://colab.research.google.com/drive/1kJvcGZ-OUynsVJGdc4kR44IPCNP5t3k-?usp=sharing) (File → Upload notebook).
2. Click **Runtime → Run all**.
3. Wait for `SETUP COMPLETE`, then scroll to **8. Progress Check**. It should show 26 Passed.

No installation is needed. The setup cells create the dataset, the API and the database.

## Repository Structure

```
.
├── Hotstar_SQL_Developer_Project.ipynb   # full solution notebook
└── README.md
```

## Assumptions

- "Recent" charges are successful renewals on or after 2026-07-29. The review timestamp is 2026-08-01 06:00.
- Q3 and Q4 look only at ACTIVE subscriptions.
- Q6 risk bands: HIGH RISK = 2 or more critical exceptions, MEDIUM RISK = 2 or more open exceptions, otherwise NORMAL.

## Limitations

This runs inside Google Colab with SQLite and a temporary internal API. It does not include a production API, frontend, cloud deployment, persistent scheduler or advanced database administration. Colab cannot act as a permanent cron scheduler once the runtime stops, so the cron expressions are validated only.

## Author

**Zaina Afreen A P**: Full-Stack Developer and UI/UX Designer

- Portfolio: [zaina-afreen-portfolio.netlify.app](https://zaina-afreen-portfolio.netlify.app)
- GitHub: [github.com/Zainaafreen](https://github.com/Zainaafreen)
- LinkedIn: [linkedin.com/in/zaina-afreen-76892a265](https://www.linkedin.com/in/zaina-afreen-76892a265/)
