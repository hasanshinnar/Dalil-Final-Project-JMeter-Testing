# Dalil Final Project — EduShop JMeter Performance Testing

## Execution Summary

Performance and concurrency test suite for the **EduShop** e-commerce API built with **Apache JMeter 5.6.3** ([`test-plan/EduShop_Performance.jmx`](test-plan/EduShop_Performance.jmx)).

### Test Scope & Workload Profile

| Thread Group | Default Threads | Ramp-Up | Duration | Scenario Covered |
| --- | --- | --- | --- | --- |
| **Setup** | 1 | 1 s | 1 loop | Registers test customers from `Data/customers.csv`, optionally registers oversell users, logs in as admin, and restocks products to `10000` (setting `oversellStock` to `5` when `oversell > 0`). |
| **Guest** | 18 (`-Jguests`) | 30 s | 300 s | Randomly browses categories (`GET /api/category` → `/api/product?categoryId=...`), searches products using `Data/keywords.csv`, and opens product details with a `2000 ms` SLA duration assertion. |
| **Shopper** | 9 (`-Jshoppers`) | 30 s | 300 s | Logs in per thread from `Data/customers.csv`, loops 3× browsing & adding products to cart (`POST /api/cart/items`), adds to wishlist (`POST /api/wishlist/{id}`), views cart, places order (`POST /api/order`), and views orders (`GET /api/order`). |
| **Admin** | 3 (`-Jadmins`) | 30 s | 300 s | Logs in as admin and polls the admin dashboard (`GET /api/admin/dashboard`). (`Admin List Orders` and `Admin Update Order Status` are currently disabled due to `BUG_PERF_01`). |
| **Oversell** | 0 (`-Joversell`) | 5 s | 1 loop | Disabled by default; synchronizes concurrent `POST /api/order` requests on a low-stock product via a `Synchronizing Timer` to validate oversell protection. |

## How to Run

### Prerequisites

- **Apache JMeter 5.6.3** (or compatible 5.x) installed and available on your `PATH` (or via `JMETER_HOME/bin/jmeter`).
- A running **EduShop** backend/API instance (default target: `http://localhost:4200`).
- **Before your first run**, open [`test-plan/EduShop_Performance.jmx`](test-plan/EduShop_Performance.jmx) in JMeter GUI (or update the XML) to verify the file paths in the `CSV Data Set Config` elements (`Data/customers.csv`, `Data/keywords.csv`) and `Simple Data Writer` match your local workspace directory, as they currently reference the original `Dalil-Final-Project-QA` folder path.

### 1. Run via JMeter CLI (Non-GUI Mode — Recommended)

Run from the repository root with default settings (`18` guests, `9` shoppers, `3` admins, `30 s` ramp-up, `300 s` duration):

```bash
jmeter -n -t test-plan/EduShop_Performance.jmx -l Report/Logs/results.jtl -e -o Report/html-report
```

> On Windows PowerShell, make sure `Report/html-report` does not already exist (or pass `-f` to overwrite an existing report/result file).

### 2. Override Target Environment & Load Parameters

All key parameters are exposed via JMeter `-J` properties:

```bash
jmeter -n -t test-plan/EduShop_Performance.jmx \
  -Jprotocol=http \
  -Jhost=localhost \
  -Jport=4200 \
  -Jguests=18 \
  -Jshoppers=9 \
  -Jadmins=3 \
  -Jrampup=30 \
  -Jduration=300 \
  -l Report/Logs/results.jtl -e -o Report/html-report
```

To enable the **Oversell** concurrency test (e.g., 10 synchronized threads competing for `oversellStock=5` units):

```bash
jmeter -n -t test-plan/EduShop_Performance.jmx \
  -Joversell=10 \
  -JoversellStock=5 \
  -JoversellRampup=5 \
  -l Report/Logs/oversell-results.jtl
```

### 3. Run via JMeter GUI (Debugging Only)

```bash
jmeter -t test-plan/EduShop_Performance.jmx
```

Use GUI mode only to inspect samplers, update CSV paths, or debug with `View Results Tree`. For load generation, always use CLI non-GUI mode (`-n`).

---

## Repository Structure

- [`test-plan/EduShop_Performance.jmx`](test-plan/EduShop_Performance.jmx) — Main JMeter performance & oversell test plan
- [`Data/customers.csv`](Data/customers.csv) — Seeded dataset of 60 customer accounts (`firstname,lastname,email,password`)
- [`Data/keywords.csv`](Data/keywords.csv) — Search keywords dataset (17 terms, including `missingitem2026`)
- [`Report/JMeter-Logs/EduShop_Performance.csv`](Report/JMeter-Logs/EduShop_Performance.csv) — Error log from initial performance run
- [`Report/Logs/EduShop_Performance2.csv`](Report/Logs/EduShop_Performance2.csv) — Error log from second run
- [`Report/BugReport.xlsx`](Report/BugReport.xlsx) — Performance & API/Front-End bug report

---

Developed as part of a course for [Dalil Information Technology](https://www.linkedin.com/company/dalil-information-technology-jo).

<img width="1128" height="191" alt="image" src="https://github.com/user-attachments/assets/0e1b05a0-3036-422a-9669-48575e4fb930" />
