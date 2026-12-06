---
name: eshop-api-test-generator
description: Step-by-step AI-driven API test generator for EShop (Domain Partitions, State Transitions, Security SEC-01..SEC-07, Schema Validation) with Human Audit and Extension gates.
---

# EShop API Test Generator Skill

## Workflow
1. **Inputs:** `eshop-sut/api_specification.md`, `eshop-sut/README.md`, target endpoint, and `student_id`.
2. **Step 1 — Guided Generation (target ≥ 35):**
   - Generate **1A Domain Partitions** (EP & BVA per parameter).
   - Generate **1B State Transitions** (valid, skip, backward, terminal, isolation).
   - Generate **1C Security** (`SEC-01`–`SEC-07`: SQLi, XSS, JWT tampering, RBAC, IDOR, mass assignment).
   - Generate **1D Schema Validation** (`Content-Type`, root keys, field types, error JSON).
3. **Step 2 — Human Audit Gate:** Label every case `VALID`, `INCOMPLETE`, or `INVALID` with reasoning and fix ambiguities.
4. **Step 3 — Human Extension Gate (≥ 5 cases):** Add missed concurrency/race, `alg: none` JWT, non-consecutive state, and malformed-JSON cases.
5. **Step 4 — Execution:** Export to Postman collection with `X-Student-Id: <student_id>` pre-request script and run via Newman.
