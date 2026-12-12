# EduShop Performance Findings Report

> **Note:** Fill in the `[FILL FROM ...]` fields using the real numbers from your JMeter HTML dashboards (`reports/load/index.html` and `reports/stress-*/index.html`) after running the tests, then export/save this file as `docs/Performance_Findings.pdf` (3 pages max).

---

## 1. Summary

**Recommendation:** `[Go / No-Go]`

`[Write 2–3 simple sentences summarizing whether EduShop is ready for Black Friday, how many of the 6 Go/No-Go targets passed/failed, and the main issue(s) found (e.g., BUG-01, slow endpoints, or overselling).]`

---

## 2. Test Environment

All components ran on one laptop, so the numbers reflect this machine, not production hardware.

| Item | Value |
| --- | --- |
| **Machine** | `[Your OS, CPU, RAM — e.g., Windows 11, Intel Core i7, 16 GB RAM]` |
| **Tools** | Apache JMeter 5.6.3, Docker Desktop |
| **System under test** | EduShop via `docker compose up --build` (API, Angular frontend, PostgreSQL 16) |
| **Data** | Reset before every run (`docker compose down -v` then `docker compose up --build`); Setup group registered 60 customers from `Data/customers.csv` and restocked products to 10,000 (except 1 product kept at stock `5` for Oversell) |
| **CSV sharing settings** | Setup: `shareMode.currentThread` (each row registered once); Shopper: `shareMode.currentThreadGroup`, Recycle on EOF: `False` (so each virtual shopper uses a unique account and cart) |
| **User numbers** | Split 60/30/10: Load = 30 users (+10 Oversell). Stress = 30 -> 150 in steps of 30 (stopped at `[breaking point]` users) |

---

## 3. Results Against Go/No-Go Targets (Load Test)

| Metric | Target | Result | Status | Source |
| --- | --- | --- | --- | --- |
| **p95, each browse sampler** | `< 2,000 ms` | `[FILL: highest browse p95 ms]` | `[Pass / Fail]` | `reports/load`, Statistics |
| **p95, Checkout transaction** | `< 3,000 ms` | `[FILL: Checkout p95 ms]` | `[Pass / Fail]` | `reports/load`, Statistics |
| **Average, each browse sampler** | `<= 1,000 ms` | `[FILL: highest browse Avg ms]` | `[Pass / Fail]` | `reports/load`, Statistics |
| **Error rate** | `< 1%` | `[FILL: Total Error %]` | `[Pass / Fail]` | `reports/load`, Requests Summary |
| **APDEX (T = 500 ms, F = 1,500 ms)** | `>= 0.85` | `[FILL: Total APDEX]` | `[Pass / Fail]` | `reports/load`, APDEX table |
| **Data integrity (overselling)** | Stock never `< 0`, sold `<= 5` | `[FILL: Stock = ??, Sold = ??]` | `[Pass / Fail]` | pgAdmin / `GET /api/product/{id}` |

**Notes on errors:** `[Explain any errors in the "Top 5 Errors by sampler" table, even if the total error rate is under 1%. Note that BUG-01 (/api/admin/orders missing) prevented Admin order listing and status updates.]`

---

## 4. Stress Test: Breaking Point

The breaking point is **`[FILL]` users**, where `[error rate went above 5% / p95 doubled its target]`.

| Users (G / S / A) | p95, all requests | Error rate | Throughput | Result |
| --- | --- | --- | --- | --- |
| **30** (18 / 9 / 3) | `[FILL ms]` | `[FILL %]` | `[FILL req/s]` | `[Within targets / ...]` |
| **60** (36 / 18 / 6) | `[FILL ms]` | `[FILL %]` | `[FILL req/s]` | `[...]` |
| **90** (54 / 27 / 9) | `[FILL ms]` | `[FILL %]` | `[FILL req/s]` | `[...]` |
| **120** (72 / 36 / 12) | `[FILL ms]` | `[FILL %]` | `[FILL req/s]` | `[...]` |
| **150** (90 / 45 / 15) | `[FILL ms]` | `[FILL %]` | `[FILL req/s]` | `[...]` |

`[Insert screenshot: Active Threads Over Time vs Response Time Over Time from the breaking-point report]`

---

## 5. Overselling Test (`-Joversell=10`)

| Check | Expected | Actual |
| --- | --- | --- |
| Successful orders containing the product | 5 at most | `[FILL]` |
| Rejected orders ("out of stock") | 5 or more | `[FILL]` |
| Stock after the run | 0 | `[FILL]` |

`[If it failed (stock < 0 or > 5 orders), log it as BUG-02 (Critical, Database) in docs/Bug_List.xlsx and mention it here.]`

---

## 6. Top 5 Slowest Endpoints (Load Test)

| Endpoint | p95 | Likely Cause | Bug ID |
| --- | --- | --- | --- |
| `[FILL]` | `[FILL ms]` | `[FILL]` | `[BUG-XX or —]` |
| `[FILL]` | `[FILL ms]` | `[FILL]` | `[BUG-XX or —]` |
| `[FILL]` | `[FILL ms]` | `[FILL]` | `[BUG-XX or —]` |
| `[FILL]` | `[FILL ms]` | `[FILL]` | `[BUG-XX or —]` |
| `[FILL]` | `[FILL ms]` | `[FILL]` | `[BUG-XX or —]` |

---

## 7. Recommendations and Decision

1. `[Fix BUG-01: Implement /admin/orders and GET/PUT /api/admin/orders so admins can view and update orders.]`
2. `[Add any performance / overselling fixes based on Sections 3–6.]`

**Final performance decision:** **`[Go / No-Go]`**.
