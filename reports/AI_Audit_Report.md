# AI Audit Report & AI Critique — HW06 (`23120044`)

## Declaration

> **"I use AI tools for the following tasks,"**

- Generating initial candidate API test cases step by step (Domain Partitions, State Transitions, Security, Schema Validation) from `api_specification.md` and `README.md`.
- Assisting with human-audit review, identifying ambiguous/incomplete test cases, and proposing extended security & state-transition test cases.
- Structuring Postman collection JSON, Newman test scripts, Excel workbook export, CI/CD workflow YAML, and Markdown report templates.

---

## Interaction Log

| # | AI Tool | Date & Time | Prompt Summary | AI Output & Human Review Action |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Antigravity (Gemini 4 Hydrogen) | 2026-12-06 18:31 | Review `API1_login_test_cases.md` against `HW06` PDF & specs and generate 5 more test cases. | Audited all 38 cases (`22 VALID`, `15 INCOMPLETE`, `1 INVALID`); added `TC-LOGIN-EXT-01..05`; student reviewed and applied edits. |
| 2 | Antigravity (Gemini 4 Hydrogen) | 2026-12-06 18:47 | Audit `API2_checkout_test_cases.md` and `API3_admin_order_status_test_cases.md` and generate 5 extended test cases each. | Audited 38 API 2 cases (`26 VALID`, `11 INCOMPLETE`, `1 INVALID`) + 40 API 3 cases (`30 VALID`, `10 INCOMPLETE`); added 5 extended cases per API. |
| 3 | Antigravity (Gemini 4 Hydrogen) | 2026-12-06 19:02 | Build Postman folders for API 2 & API 3, run Newman against `http://localhost:3000`, and draft bug reports. | Added API 2 & API 3 to `EShop_HW06_Collection.json`, ran Newman (API 2: 31/45 passed; API 3: 49/53 passed), and documented 8 bugs. |
| 4 | Antigravity (Gemini 4 Hydrogen) | 2026-12-06 19:23 | Generate Excel workbook, CI/CD workflow, Agent Skill pseudocode, and report templates. | Generated `HW06_API_Test_Cases.xlsx`, `newman-api-tests.yml`, `api_test_generator_pseudocode.md`, and report templates. |

---

## AI Critique (200–300 words, Mandatory)

> **Action Required (Student):** Write your own 200–300 word critique paragraph below answering:
> 1. Where did the AI get something wrong, biased, or incomplete?
> 2. Why did it fail to catch the issue?
> 3. What principle have you learned about collaborating with AI during this assignment?

`TBD — Replace this placeholder with your 200–300 word AI Critique before exporting to PDF.`
