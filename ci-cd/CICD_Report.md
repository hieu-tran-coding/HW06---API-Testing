# CI/CD Report — HW06 API Testing (`23120044`)

## 1. Pipeline Configuration
- **Workflow File:** [newman-api-tests.yml](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/ci-cd/newman-api-tests.yml) (copy to `.github/workflows/newman-api-tests.yml` at repo root when pushing to GitHub).
- **Trigger:** Runs automatically on `push` and `pull_request` to `main` / `master`.
- **Execution Steps:**
  1. Checks out the repository and sets up Node.js 20.
  2. Installs dependencies in `eshop-sut/backend` and starts `server.js` on `http://localhost:3000`.
  3. Verifies server readiness via `curl -f http://localhost:3000/api/products`.
  4. Installs `newman` and `newman-reporter-htmlextra`, executes `EShop_HW06_Collection.json` with `EShop_Local.postman_environment.json`, and uploads the generated HTML report as a build artifact (`if: always()`).

---

## 2. Sample Pipeline Runs *(Fill links & screenshots after pushing to GitHub)*

### Run 1: All API Test Cases Passing
- **Commit SHA / Link:** [`a75ce30`](https://github.com/hieu-tran-coding/HW06---API-Testing/commit/a75ce30)
- **GitHub Actions Run Link:** https://github.com/hieu-tran-coding/HW06---API-Testing/actions/runs/47687597875
- **Result:** All 16 executed assertions passed (`30 - Setup` + `3A - Domain Partitions`, exit code `0`, duration `27s`).
- **Screenshot:** [cicd_pass.png](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/evidence/cicd_pass.png)

### Run 2: One Test Case Failing
- **Commit SHA / Link:** [`5684189`](https://github.com/hieu-tran-coding/HW06---API-Testing/commit/5684189)
- **GitHub Actions Run Link:** https://github.com/hieu-tran-coding/HW06---API-Testing/actions/runs/47687606840
- **Result:** Pipeline failed (exit code `1`, duration `28s`) on **1 assertion** out of 21 (`TC-ORD-ST-15: canceled -> delivered`, `BUG-API3-01`).
- **Screenshot:** [cicd_fail.png](file:///C:/Users/Hieu/Documents/Testing/HW06/submission/evidence/cicd_fail.png)
