# Clinic Management System (CMS) - Release QA Suite

### Enterprise Release Quality Assurance & Test Artifacts Repository

[![QA Status](https://img.shields.io/badge/QA%20Status-In%20Progress-0052CC.svg)](#)
[![UI Tests](https://img.shields.io/badge/UI%20Tests-30%20Executed%20%7C%2080%25%20Pass-brightgreen.svg)](#)
[![API Tests](https://img.shields.io/badge/API%20Tests-15%20Executed%20%7C%2080%25%20Pass-brightgreen.svg)](#)
[![Open Defects](https://img.shields.io/badge/Open%20Defects-9%20UI%20%2B%203%20API%20Bugs-red.svg)](#)
[![UI Stand-In](https://img.shields.io/badge/UI%20Stand--In-Sauce%20Demo-EA4335.svg)](https://www.saucedemo.com/)
[![API Stand-In](https://img.shields.io/badge/API%20Stand--In-Restful%20Booker-6BA539.svg)](https://restful-booker.herokuapp.com/apidoc/index.html)

---

## Project Overview

- **Client Organization:** Ezitech / Local Healthcare Provider
- **Project:** Structured Release Quality Assurance & Risk-Based Testing
- **Lead SQA Engineer:** Muhammad Huzaifa Waheed
- **Supervising Body:** Ezitech Software House

Ezitech is developing a Clinic Management System (CMS) to digitize outpatient clinic services, medical supplies ordering, and patient billing. Because the actual clinic system is currently under active development and contains confidential patient records, this repository establishes an official **QA Validation Suite** utilizing **Sauce Demo** (UI stand-in) and **Restful Booker** (API stand-in).

This structured framework replaces ad-hoc testing with a repeatable, risk-governed release quality process—ensuring quality gates, executable test matrices, API validations, and regression verification are satisfied before production rollout.

---

## Repository Architecture

```text
cms-qa/
├── api-testing/                                                 # Postman API suite, evidence & verification report
│   ├── CMS_API_Test_Report_and_Evidence.pdf                     # 19-page API report with request/response evidence
│   ├── CMS Admissions & Billing API Suite.postman_collection.json # 15 automated CRUD, negative & security tests
│   ├── CMS - Restful Booker Env.postman_environment.json        # Sanitized Postman environment template
│   └── Evidence/                                                # Runner summaries, 15 test cases & 3 bug proofs
├── docs/                                                        # Quality Assurance documentation & deliverables
│   └── CMS_Release_Test_Strategy_and_Risk_Map.pdf               # Release risk assessment matrix & scope strategy
├── test-cases/                                                  # Executable test suite & defect evidence
│   ├── CMS_Release_Test_Suite.xlsx                              # 4-tab workbook (Dashboard, 30 Test Cases, RTM, Bug Log)
│   └── Evidence/                                                # Visual screenshots & DevTools proofs (BUG_001 - BUG_009)
├── .gitignore                                                   # Repository exclusion rules
└── README.md                                                    # Repository documentation & QA overview
```

---

## Release Test Strategy & Risk Assessment Map

The foundational risk strategy is documented in [`docs/CMS_Release_Test_Strategy_and_Risk_Map.pdf`](./docs/CMS_Release_Test_Strategy_and_Risk_Map.pdf). Core CMS workflows are mapped to analogous Sauce Demo user journeys and evaluated using the Risk Priority Number model (`Risk Score = Severity × Likelihood`):

|  Risk ID   | Targeted CMS Module               | UI Stand-In Flow (Sauce Demo) | Risk Score (S × L) |  Priority Rank  | Primary Failure Impact                                                                 |
| :--------: | :-------------------------------- | :---------------------------- | :----------------: | :-------------: | :------------------------------------------------------------------------------------- |
| **RSK-01** | **Patient Admission & Treatment** | Inventory Catalog & Cart      |   **5 × 3 = 15**   | `Critical (P1)` | **Patient Harm:** Quantity errors or duplicate medication orders during intake.        |
| **RSK-02** | **Medical Billing & Discharge**   | Multi-Step Checkout           |   **4 × 3 = 12**   |   `High (P2)`   | **Financial Loss:** Calculation or tax errors causing billing discrepancies.           |
| **RSK-03** | **Staff Authentication & Access** | Login Gateway                 |   **4 × 3 = 12**   |   `High (P2)`   | **Regulatory Liability:** Deactivated staff bypassing login to access patient records. |

---

## Executable Test Suite & Defect Analysis

All **30 structured test cases** (covering positive, negative, boundary, security, and fault-profile workflows) were executed live against Sauce Demo and documented in [`test-cases/CMS_Release_Test_Suite.xlsx`](./test-cases/CMS_Release_Test_Suite.xlsx).

|  Risk ID   | CMS High-Risk Module          | Total Cases | Passed | Failed | Pass Rate |
| :--------: | :---------------------------- | :---------: | :----: | :----: | :-------: |
| **RSK-01** | Patient Admission & Treatment |     12      |   8    |   4    |   66.7%   |
| **RSK-02** | Medical Billing & Discharge   |     10      |   8    |   2    |   80.0%   |
| **RSK-03** | Staff Authentication & Access |      8      |   8    |   0    |  100.0%   |
| **TOTAL**  | **All High-Risk Modules**     |   **30**    | **24** | **6**  | **80.0%** |

### Verified Defect Inventory (IEEE 829 Standard)

_(Note: `problem_user`, `performance_glitch_user`, and `error_user` are utilized as Sauce Demo fault-simulation profiles to evaluate UI regressions, latency handling, and runtime crash resilience.)_

|   Bug ID    |   Linked TC   |   Severity   | Priority | Defect Summary & Observed Impact                                                                                                                                                  | Status |                                        Visual Evidence                                         |
| :---------: | :-----------: | :----------: | :------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----: | :--------------------------------------------------------------------------------------------: |
| **BUG_001** | `TC_ADM_001`  |   **Low**    |    P4    | **Developer Syntax Exposure:** Raw code syntax (`Test.allTheThings()`, `carry.allTheThings()`) exposed in catalog copy alongside garment mismatch.                                | `OPEN` |      [`BUG_001.png`](./test-cases/Evidence/BUG_001_Developer_Syntax_In_Catalog_Copy.png)       |
| **BUG_002** | `TC_ADM_008`  |  **Medium**  |    P3    | **Stale UI Button State:** `Reset App State` clears the cart badge but leaves `Remove` buttons stuck on catalog items.                                                            | `OPEN` |     [`BUG_002.png`](./test-cases/Evidence/BUG_002_Reset_App_State_Stale_Remove_Button.png)     |
| **BUG_003** | `TC_ADM_010`  | **Critical** |    P1    | **Empty Cart Checkout Allowed:** System allows navigation to Checkout with 0 items instead of blocking a `$0.00` order.                                                           | `OPEN` |         [`BUG_003.png`](./test-cases/Evidence/BUG_003_Empty_Cart_Allows_Checkout.png)          |
| **BUG_004** | `TC_ADM_011`  |   **High**   |    P2    | **Broken Product Images (`problem_user`):** All 6 catalog items render the same incorrect placeholder dog image.                                                                  | `OPEN` |     [`BUG_004.png`](./test-cases/Evidence/BUG_004_Problem_User_Broken_Product_Images.png)      |
| **BUG_005** | `TC_ADM_011`  |   **High**   |    P2    | **Cart Control Failure (`problem_user`):** Added items remain stuck on `Remove`, while Bolt T-Shirt, Fleece Jacket, and Red T-Shirt ignore `Add to cart`.                         | `OPEN` |    [`BUG_005.png`](./test-cases/Evidence/BUG_005_Problem_User_Cart_Add_Remove_Failure.png)     |
| **BUG_006** | `TC_ADM_011`  |  **Medium**  |    P3    | **Catalog Sort Failure (`problem_user`):** Selecting sort options fails to apply and snaps back to `Name (A to Z)`.                                                               | `OPEN` |     [`BUG_006.png`](./test-cases/Evidence/BUG_006_Problem_User_Sort_Dropdown_Failure.png)      |
| **BUG_007** | `TC_ADM_012`  |  **Medium**  |    P3    | **Severe Login JS Freeze (`performance_glitch_user`):** DevTools trace measured `5,014.9 ms` UI freeze (`5,017 ms` Scripting / `0 ms` Loading).                                   | `OPEN` |       [`BUG_007.png`](./test-cases/Evidence/BUG_007_Performance_Glitch_Login_Delay.png)        |
| **BUG_008** | `TC_BILL_007` |   **High**   |    P2    | **Missing Input Sanitization:** Billing Step 1 accepts whitespace-only First Name (`'   '`) and invalid symbols (`@#$%`, `ABC!!`).                                                | `OPEN` | [`BUG_008.png`](./test-cases/Evidence/BUG_008_Billing_Form_Accepts_Whitespace_And_Symbols.png) |
| **BUG_009** | `TC_BILL_010` | **Critical** |    P1    | **Fatal JS Crash Blocking Checkout (`error_user`):** Typing in `Last Name` throws `Uncaught TypeError: Cannot read properties of undefined (reading 'value')`, blocking checkout. | `OPEN` |     [`BUG_009.png`](./test-cases/Evidence/BUG_009_Error_User_LastName_Input_JS_Crash.png)      |

---

## API Testing & Backend Verification

Automated backend verification for CMS Admissions & Billing workflows was performed using **Postman** against **Restful Booker** (`15` chained requests, `26` assertions; Collection Runner completed in `6s 131ms` at `309 ms` avg response time with `22/26` assertions passing). Full artifacts and evidence are stored in:
- **PDF Report:** [`CMS_API_Test_Report_and_Evidence.pdf`](./api-testing/CMS_API_Test_Report_and_Evidence.pdf)
- **Postman Collection:** [`CMS Admissions & Billing API Suite.postman_collection.json`](./api-testing/CMS%20Admissions%20%26%20Billing%20API%20Suite.postman_collection.json)
- **Environment Template:** [`CMS - Restful Booker Env.postman_environment.json`](./api-testing/CMS%20-%20Restful%20Booker%20Env.postman_environment.json) _(Sanitized: `token` & `bookingId` left empty)_
- **Runner Dashboards:** [`Collection_Runner_Summary.png`](./api-testing/Evidence/Collection_Runner_Summary.png) | [`Collection_Runner_Failed.png`](./api-testing/Evidence/Collection_Runner_Failed.png)

| API Test Scope | Test IDs | Total Cases | Passed | Failed | Pass Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Health & Authentication** | `API_01` – `API_03` | 3 | 2 | 1 | 66.7% |
| **Patient Admission Create & Read** | `API_04` – `API_09` | 6 | 4 | 2 | 66.7% |
| **Updates, Access Control (`403`) & Delete** | `API_10` – `API_15` | 6 | 6 | 0 | 100.0% |
| **TOTAL** | **`API_01` – `API_15`** | **15** | **12** | **3** | **80.0%** |

### Verified API Defects

| Bug ID | Linked Test | Severity | Priority | Defect Summary & Observed Impact | Status | Visual Evidence |
| :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **API_BUG_01** | `API_03` | **Medium** | P3 | **Improper Auth Status Code:** Invalid password login returns HTTP `200 OK` (`{"reason": "Bad credentials"}`) instead of `401 Unauthorized` (no token issued). | `OPEN` | [`API_BUG_01.png`](./api-testing/Evidence/Bugs/API_BUG_01_Invalid_Login_Returns_200.png) |
| **API_BUG_02** | `API_05` | **High** | P2 | **Unhandled Server Crash (`500`):** Omitting mandatory admission fields (`firstname`, `bookingdates`) crashes the server with `500 Internal Server Error` instead of returning `400 Bad Request`. | `OPEN` | [`API_BUG_02.png`](./api-testing/Evidence/Bugs/API_BUG_02_Missing_Fields_Returns_500_Crash.png) |
| **API_BUG_03** | `API_06` | **Critical** | P1 | **Negative Billing Accepted (`RSK-02`):** Endpoint accepts `totalprice: -500`, returns `200 OK`, and persists a negative financial record instead of rejecting with `400 Bad Request`. | `OPEN` | [`API_BUG_03.png`](./api-testing/Evidence/Bugs/API_BUG_03_Negative_Price_Accepted.png) |

_(Spec Observation: `GET /ping` and `DELETE /booking/:id` both return `201 Created` live vs. `Success 200` in `/apidoc`.)_

---

## QA Engineering Milestones & Deliverables

- [x] **Release Test Strategy & Risk Map:** CMS workflow mapping, RPN risk matrix, and explicit In-Scope / Out-of-Scope boundaries
- [x] **Executable Test Case Suite & Defect Execution:** 30 live-executed test cases (80.0% pass rate), bidirectional RTM, and 9 verified defects with visual evidence
- [x] **API Validation & Evidence Report:** 15 automated CRUD, validation, and security API tests via Postman on Restful Booker (80.0% pass rate, 3 backend defects logged)
- [ ] **Regression Suite & Release Quality Report:** Risk-based regression execution and final Ship / Do Not Ship quality verdict _(Upcoming)_

---

## Author

### Muhammad Huzaifa Waheed

SQA Engineer | Quality Assurance & Test Automation

#### Connect With Me

- **GitHub:** [huzaifawaheed2](https://github.com/huzaifawaheed2)
- **LinkedIn:** [Muhammad Huzaifa Waheed](https://www.linkedin.com/in/muhammad-huzaifa-waheed-70043338b)
- **Email:** [huzaifawaheed1258@gmail.com](mailto:huzaifawaheed1258@gmail.com)

---

## Acknowledgements

This repository contains the structured release quality engineering deliverables developed for the **Clinic Management System (CMS)** project in collaboration with **Ezitech Software House**.

⭐ If you found this repository useful, consider giving it a star!
