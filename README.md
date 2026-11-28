# Clinic Management System (CMS) - Release QA Suite

### Enterprise Release Quality Assurance & Test Artifacts Repository

[![QA Status](https://img.shields.io/badge/QA%20Status-In%20Progress-0052CC.svg)](#)
[![UI Stand-In](https://img.shields.io/badge/UI%20Stand--In-Sauce%20Demo-EA4335.svg)](https://www.saucedemo.com/)
[![API Stand-In](https://img.shields.io/badge/API%20Stand--In-Restful%20Booker-6BA539.svg)](https://restful-booker.herokuapp.com/apidoc/index.html)
[![Methodology](https://img.shields.io/badge/Methodology-Risk--Based%20Testing-4285F4.svg)](#)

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
├── docs/                                                 # Quality Assurance documentation & deliverables
│   └── CMS_Release_Test_Strategy_and_Risk_Map.pdf        # Release risk assessment matrix & scope strategy
├── .gitignore                                            # Repository exclusion rules
└── README.md                                             # Repository documentation & QA tracking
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

## QA Engineering Milestones & Deliverables

- [x] **Release Test Strategy & Risk Map:** CMS workflow mapping, RPN risk matrix, and explicit In-Scope / Out-of-Scope boundaries
- [ ] **Executable Test Case Suite:** Structured test suite covering high-risk positive and critical edge-case workflows _(In Progress)_
- [ ] **API Validation & Evidence Report:** Positive and negative CRUD API validation via Postman on Restful Booker _(Upcoming)_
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
