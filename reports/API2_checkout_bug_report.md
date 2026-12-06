# API 2 Bug Report — `POST /api/checkout` (`FR-08`)

- **Student ID:** `23120044`
- **SUT Endpoint:** `POST http://localhost:3000/api/checkout` (verified with `GET /api/cart` and `GET /api/orders/:id`)
- **Newman Execution Summary:** 45 requests, 45 assertions executed, **31 passed**, **14 failed** (duration: `4.1s`).

---

## Confirmed Bugs

### BUG-API2-01: Client-supplied `total_amount` trusted blindly without server-side recalculation (`FR-08`)
- **Severity:** Critical (Security / Business Logic Tampering)
- **Detected By:** `TC-CHK-DP-09b`, `TC-CHK-DP-10b`, `TC-CHK-SEC-01b`, `TC-CHK-EXT-03b` *(Human-Extended)*
- **GitHub Issue:** [#7](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/7)
- **Steps to Reproduce:**
  1. Login as `test@eshop.com` and add a `100,000` item to cart (`POST /api/cart`).
  2. Send `POST /api/checkout` with `{"total_amount": 1, "shipping_address": "123 Le Loi"}` (or `0`, `-50000`, `0.001`).
  3. Inspect the created order via `GET /api/orders/:id`.
- **Expected:** Per `FR-08`, the backend must recalculate the order total from the cart/product prices and reject or ignore client-supplied `total_amount`.
- **Actual:** `server.js` inserts `req.body.total_amount` directly into `orders`, persisting orders with `total_amount = 1`, `0`, `-50000`, or `0.001`.

---

### BUG-API2-02: Cart is not cleared after checkout, and empty-cart checkout is allowed (`FR-08`)
- **Severity:** High (Functional / State Transition)
- **Detected By:** `TC-CHK-ST-01b`, `TC-CHK-ST-03`, `TC-CHK-ST-04`, `TC-CHK-EXT-01` *(Human-Extended)*
- **GitHub Issue:** [#8](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/8)
- **Steps to Reproduce:**
  1. Populate cart via `POST /api/cart`, then call `POST /api/checkout`.
  2. Call `GET /api/cart`.
  3. Call `POST /api/checkout` again immediately (or with an empty cart / concurrent request).
- **Expected:** Per `FR-08`, checkout must clear the user's cart, and checkout with an empty cart (or a repeated/concurrent second checkout) must be rejected with `400 Bad Request`.
- **Actual:** `GET /api/cart` still contains the items after checkout, and repeated/empty-cart/concurrent checkouts all return `200 OK` and create duplicate orders.

---

### BUG-API2-03: Missing `400 Bad Request` validation on `shipping_address` and empty body `{}`
- **Severity:** Medium (Validation / Data Integrity)
- **Detected By:** `TC-CHK-DP-05`, `TC-CHK-DP-06`, `TC-CHK-DP-07`, `TC-CHK-DP-13`, `TC-CHK-DP-14`
- **GitHub Issue:** [#9](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/9)
- **Steps to Reproduce:**
  1. Send `POST /api/checkout` with `shipping_address: ""`, `"   "`, `null`, omitted `shipping_address`, or `{}`.
- **Expected:** `400 Bad Request` validation error rejecting missing/blank shipping addresses.
- **Actual:** Returns `200 OK` and creates orders with empty, whitespace, or `null` `shipping_address`.

---

### BUG-API2-04: Malformed JSON body leaks Express HTML error page & `SyntaxError` stack trace (`SEC-05`)
- **Severity:** Medium (Security / Information Disclosure)
- **Detected By:** `TC-CHK-EXT-05` *(Human-Extended)*
- **GitHub Issue:** [#10](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/10)
- **Steps to Reproduce:**
  1. Send `POST /api/checkout` with `Content-Type: application/json` and malformed body `{"total_amount":100000,"shipping_address":"123`.
- **Expected:** `400 Bad Request` with a generic JSON error (`{"error": "..."}`) and no stack trace.
- **Actual:** Returns `400 Bad Request` with `Content-Type: text/html; charset=utf-8` exposing `SyntaxError` and Express middleware stack details.
