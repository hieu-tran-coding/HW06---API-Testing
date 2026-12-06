# HW06 – API Testing Main Report

- **Student ID:** `23120044`
- **SUT:** EShop (`http://localhost:3000`, Repository: `https://github.com/ttbhanh/eshop-sut`)
- **Public GitHub Repository:** https://github.com/hieu-tran-coding/HW06---API-Testing
- **Date:** 2026-12-06

---

## 1. Selected APIs

| Pool | Feature | Endpoint | Test Cases File |
| :--- | :--- | :--- | :--- |
| Pool A | `FR-02`: Login & Account Lockout | `POST /api/login` | [API1_login_test_cases.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/test-cases/API1_login_test_cases.md) |
| Pool B | `FR-08`: Checkout | `POST /api/checkout` | [API2_checkout_test_cases.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/test-cases/API2_checkout_test_cases.md) |
| Pool C | `FR-18` / `FR-10`: Order Management (Admin) | `PUT /api/admin/orders/:id/status` | [API3_admin_order_status_test_cases.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/test-cases/API3_admin_order_status_test_cases.md) |

---

## 2. Test Design, Audit & Extension Summary

| API | AI-Generated | VALID | INCOMPLETE (Fixed) | INVALID | Human-Extended | Total Cases |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| API 1 (`POST /api/login`) | 38 | 22 | 15 | 1 | 5 | **43** |
| API 2 (`POST /api/checkout`) | 38 | 26 | 11 | 1 | 5 | **43** |
| API 3 (`PUT /api/admin/orders/:id/status`) | 40 | 30 | 10 | 0 | 5 | **45** |
| **Total** | **116** | **78** | **36** | **2** | **15** | **131** |

Full workbook: [HW06_API_Test_Cases.xlsx](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/test-cases/HW06_API_Test_Cases.xlsx)

---

## 3. Execution Results (Postman + Newman)

All requests injected `X-Student-Id: 23120044` via the collection-level pre-request script and ran against `http://localhost:3000`.

| API | Newman Requests | Assertions Executed | Passed | Failed | HTML Report |
| :--- | :---: | :---: | :---: | :---: | :--- |
| API 1 (`POST /api/login`) | 60 | 64 | 44 | 20 | [API1_login_newman_report.html](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/postman/API1_login_newman_report.html) |
| API 2 (`POST /api/checkout`) | 45 | 45 | 31 | 14 | [API2_checkout_newman_report.html](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/postman/API2_checkout_newman_report.html) |
| API 3 (`PUT /api/admin/orders/:id/status`) | 51 | 53 | 49 | 4 | [API3_admin_order_status_newman_report.html](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/postman/API3_admin_order_status_newman_report.html) |
| **Total** | **156** | **162** | **124** | **38** | — |

Postman features exercised are documented in [POSTMAN_FEATURES.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/postman/POSTMAN_FEATURES.md).

---

## 4. Genuine Bugs Discovered (14 Total)

- **API 1 (6 bugs):** [API1_login_bug_report.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/reports/API1_login_bug_report.md) — `login_attempts` increments by `+2`, 180s lockout instead of 30s, plaintext `password`/`reset_token` leaked in response, missing admin role check on `/api/admin/users`, missing `400` validation, malformed JSON HTML stack-trace leak.
- **API 2 (4 bugs):** [API2_checkout_bug_report.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/reports/API2_checkout_bug_report.md) — trusts client `total_amount`, cart not cleared & empty-cart/concurrent checkout allowed, missing `shipping_address` validation, malformed JSON HTML stack-trace leak.
- **API 3 (4 bugs):** [API3_admin_order_status_bug_report.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/reports/API3_admin_order_status_bug_report.md) — `canceled → delivered` allowed, missing admin role check (`SEC-03`/`FR-12`), user can cancel `shipping` order, malformed JSON HTML stack-trace leak.

---

## 5. CI/CD & Agent Skill

- **CI/CD:** [newman-api-tests.yml](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/ci-cd/newman-api-tests.yml) and [CICD_Report.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/ci-cd/CICD_Report.md)
- **Agent Skill:** [api_test_generator_pseudocode.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/agent-skill/api_test_generator_pseudocode.md) and [SKILL.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/agent-skill/SKILL.md) *(attach your self-drawn diagram before submission)*

---

## 6. AI Audit & Critique

See [AI_Audit_Report.md](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/reports/AI_Audit_Report.md).
