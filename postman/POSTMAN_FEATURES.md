# Postman & Newman Features Used — HW06 (`23120044`)

1. **Collections & Nested Folders:** Structured `EShop_HW06_Collection.json` into 3 top-level API folders (`API 1`, `API 2`, `API 3`), each organized into `Setup`, `Domain Partitions (A)`, `State Transitions (B)`, `Security (C)`, `Schema Validation (D)`, and `Extended (E)` sub-folders.
2. **Environments & Variables (`EShop_Local.postman_environment.json`):** Managed `baseUrl`, `studentId`, `userEmail`, `userPassword`, `adminEmail`, `adminPassword`, secret tokens (`userToken`, `adminToken`), and dynamic order IDs (`lastOrderId`, `ordId1`, `ordLife`, etc.) across chained requests.
3. **Collection-Level Pre-Request Script:** Automatically injects `X-Student-Id: {{studentId}}` (`23120044`) on every request and logs it to the Postman/Newman console (`console.log('X-Student-Id:', ...)`).
4. **Request-Level Pre-Request Scripts:** Used `CryptoJS` in `TC-ORD-EXT-04` and `TC-LOGIN-SEC-06` to dynamically construct tampered/unsigned (`alg: none`) JWTs.
5. **Test Scripts & Chai Assertions:** Validated HTTP status codes, `Content-Type` headers, JSON schemas, response times, state transitions, and absence of sensitive fields (`password`, `stack`).
6. **`pm.sendRequest()` Async Requests:** Used inside test scripts (e.g., `TC-CHK-EXT-01`) to fire concurrent requests and test race conditions.
7. **Data-Driven Testing (`data_driven_login.csv`):** Parameterized login boundary/partition test data for Postman Collection Runner / `newman run -d`.
8. **Newman CLI & `htmlextra` Reporter:** Executed automated runs against `http://localhost:3000` and exported HTML reports (`API1_login_newman_report.html`, `API2_checkout_newman_report.html`, `API3_admin_order_status_newman_report.html`).
