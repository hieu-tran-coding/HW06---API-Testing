# HW06 – API Testing Submission

- **Student ID:** `23120044`
- **SUT:** EShop (`https://github.com/ttbhanh/eshop-sut`)
- **Public GitHub Repository:** `TBD (add link once pushed)`
- **Agent Skill Demo Video (YouTube):** `Optional / TBD`

## Selected APIs

| Pool | Feature | Endpoint |
| :--- | :--- | :--- |
| Pool A | FR-02: Login and account lockout | `POST /api/login` |
| Pool B | FR-08: Checkout | `POST /api/checkout` |
| Pool C | FR-18 / FR-10: Order management (admin) | `PUT /api/admin/orders/:id/status` |

---

## Test Summary Report

| Metric | Value |
| :--- | :--- |
| Number of APIs tested | 3 |
| AI-generated test cases | TBD |
| Student-added (extended) test cases | TBD |
| Total test cases executed | TBD |
| Passed | TBD |
| Failed | TBD |
| Genuine bugs found | TBD |

---

## Self-Assessment Table

> *Student fills in the Self-Assessed Grade column upon completion.*

| No. | Criteria | Grade | Self-Assessed Grade |
| :--- | :--- | :---: | :---: |
| 1 | API 1 (`POST /api/login`) — full pipeline (generate + audit + extend + execute + bugs) | 30 | TBD |
| 2 | API 2 (`POST /api/checkout`) — full pipeline (same criteria) | 30 | TBD |
| 3 | API 3 (`PUT /api/admin/orders/:id/status`) — full pipeline (same criteria) | 30 | TBD |
| 4 | Agent Skills (AI-driven test generator) | 10 | TBD |
| | **Total** | **100** | **TBD** |

---

## Folder Structure

- `agent-skill/` — Self-drawn AI test-generator diagram, pseudocode, and reusable Agent Skill files
- `ci-cd/` — CI/CD workflow configuration (GitHub Actions)
- `evidence/` — Postman console (`X-Student-Id: 23120044`), Newman, GitHub Issues, and CI/CD screenshots
- `openapi/` — *(Optional)* OpenAPI specification (`.yaml` / `.json`) + human audit
- `postman/` — Postman collection (`.json`), environment, data files, Newman HTML report, and feature list
- `reports/` — Main report, CI/CD report, Bug report, AI Audit Report, and AI Critique (Markdown + PDF)
- `test-cases/` — Excel test cases workbook (`.xlsx`) and per-API test design/audit/extension artifacts
- `git-commit-log.txt` — Exported Git commit history
