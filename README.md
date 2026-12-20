# 🧪 SauceDemo (Swag Labs) — Manual Testing Portfolio

![Test cases](https://img.shields.io/badge/test%20cases-39-blue)
![Pass rate](https://img.shields.io/badge/pass%20rate-92%25-brightgreen)
![Open bugs](https://img.shields.io/badge/open%20bugs-2-red)
![Status](https://img.shields.io/badge/status-not%20ready%20to%20ship-orange)

## About this project

This repository documents an end-to-end **manual functional testing** exercise of the public demo application [SauceDemo (Swag Labs)](https://www.saucedemo.com/). The work covers the full testing lifecycle — from application exploration and requirements analysis, through test planning, design and execution, to defect reporting and a final test summary.

The goal of this project is to demonstrate a structured testing process and a tester's mindset: every result is backed by evidence, every failure is tied to a requirement, and every claim in the final report can be traced back to a test case.

## Application under test

| | |
|---|---|
| **Application** | SauceDemo / Swag Labs — an e-commerce demo store |
| **URL** | https://www.saucedemo.com/ |
| **Type** | Web application (single-page flows, no real backend orders) |
| **Test accounts** | `standard_user` / `secret_sauce`, `locked_out_user` / `secret_sauce` (credentials published on the login page) |

## Scope

| In scope | Out of scope |
|---|---|
| Login page | Performance |
| Products page | Database |
| Side menu | Code review |
| Cart | |
| Checkout: Information & Overview | |
| Confirmation page | |
| Logout | |

## Testing process

| # | Step | Artifact | Purpose |
|---|---|---|---|
<<<<<<< HEAD
| 1 | Application exploration | [01-application exploration.xlsx](docs/01-Application exploration.xlsx) | Mapped pages, flows, buttons and starting states |
| 2 | Requirements analysis | [02-requirements analysis.xlsx](docs/02-requirements analysis.xlsx) | Proposed requirements with evidence and status |
| 3 | Test planning | [03-test planning.docx](docs/03-test planning.docx) | Objective, scope, priorities, approach, environment |
| 4 | Test design | [04-test design.xlsx](docs/04-test design.xlsx) | 39 test cases with preconditions, steps, expected results |
| 5 | Test execution | [05-test execution.xlsx](docs/05-test execution.xlsx) | Actual results, statuses, evidence + regression sheet |
| 6 | Defect reporting | [06-defect report.xlsx](docs/06-defect report.xlsx) | 2 reproducible defect reports with severity and priority |
| 7 | Final summary | [07-test summary-report.docx](docs/07-test summary report.docx) | Results, limitations and release recommendation |
=======
| 1 | Application exploration | [01-application-exploration.xlsx](docs/01-application exploration.xlsx) | Mapped pages, flows, buttons and starting states |
| 2 | Requirements analysis | [02-requirements-analysis.xlsx](docs/02-requirements analysis.xlsx) | Proposed requirements with evidence and status |
| 3 | Test planning | [03-test-planning.docx](docs/03-test planning.docx) | Objective, scope, priorities, approach, environment |
| 4 | Test design | [04-test-design.xlsx](docs/04-test design.xlsx) | 39 test cases with preconditions, steps, expected results |
| 5 | Test execution | [05-test-execution.xlsx](docs/05-test execution.xlsx) | Actual results, statuses, evidence + regression sheet |
| 6 | Defect reporting | [06-defect-report.xlsx](docs/06-defect report.xlsx) | 2 reproducible defect reports with severity and priority |
| 7 | Final summary | [07-test-summary-report.docx](docs/07-test summary report.docx) | Results, limitations and release recommendation |
>>>>>>> 0f684236db5503313c44fcaf78083bcc233ad630

## Results at a glance

| Metric | Value |
|---|---|
| Test cases executed | **39** |
| Passed | **36** |
| Failed | **3** (TC23, TC37, TC38) |
| Pass rate | **≈ 92%** |
| Defects raised | **2** — BUG-01 (High), BUG-02 (Medium), both **New** |
| Regression (11-case smoke set) | **Passed** — no new failures; the 3 fails are the known open bugs |

## Defect highlights

### BUG-01 — Checkout accepts invalid ZIP/postal codes (no format validation)
- **Severity:** High · **Priority:** High · **Status:** New · **Test case:** TC23
- **Expected:** An invalid postal code (e.g. `1@#2*6&`) must be rejected.
- **Actual:** Checkout continues to the Overview page; the invalid value is accepted silently and never displayed anywhere for verification.

![BUG-01 evidence](evidence/TC23.png)

### BUG-02 — Checkout completes with an empty cart (order placed with 0 items)
- **Severity:** High · **Priority:** Medium · **Status:** New · **Test cases:** TC37, TC38
- **Expected:** `Error: no items in cart` — the purchase must never complete.
- **Actual:** With an empty cart the user reaches Overview showing **Item total: $0 / Total: $0.00**, presses Finish, and receives *"Thank you for your order!"* — a fake order is created.

![BUG-02 evidence](evidence/TC38.png)

Full steps to reproduce, severity reasoning and screenshots: [06-defect-report.xlsx](docs/06-defect-report.xlsx).

## Regression

A regression smoke set of **11 cases** covering login, product add/remove, cart, checkout happy path (TC19) and both known defects was re-executed after the test cycle:

- **8 Pass** — core flows behave as recorded
- **3 Fail** — BUG-01 and BUG-02 still reproduce (open, not fixed)
- **Verdict: no new failures → regression passed**

## Tools & environment

| | |
|---|---|
| OS | Windows 10 |
| Browser | Google Chrome |
| Application URL | https://www.saucedemo.com/ |
| Tools | Microsoft Excel, Microsoft Word, Snipping tool |

## Limitations

- Manual testing only — no automation
- One browser and one OS — no cross-browser/device coverage
- No performance, security or accessibility testing
- The postal-code format rule was **tester-defined** (no official requirements document was provided)
- Screenshots cover key cases only; full evidence lives in the [evidence/](evidence/) folder

## Conclusion & recommendation

> **Do not ship until BUG-01 and BUG-02 are fixed and retested.**

The core user journey (login → browse → cart → checkout → confirmation) works and is covered by 36 passing test cases. However, an open **High-severity** defect allows invalid addresses into the order flow, and a second defect creates orders from an empty cart. Both must be fixed, retested, and followed by a full regression run before release.

## Repository structure

```
├── README.md
├── docs/
│   ├── 01-application-exploration.xlsx
│   ├── 02-requirements-analysis.xlsx
│   ├── 03-test-planning.docx
│   ├── 04-test-design.xlsx
│   ├── 05-test-execution.xlsx        (includes the Regression sheet)
│   ├── 06-defect-report.xlsx
│   └── 07-test-summary-report.docx
└── evidence/
    └── TC02.png … TC38.png           (test evidence screenshots)
```

> **Note:** Office files (.xlsx / .docx) are downloaded from GitHub, not previewed in the browser.

## Author

**<Your Name>**
GitHub: `<your-username>` · Email: `<your-email>`
Testing performed: December 2026
