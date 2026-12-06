# API 3 Bug Report — `PUT /api/admin/orders/:id/status` (`FR-18` / `FR-10` / `FR-12`)

- **Student ID:** `23120044`
- **SUT Endpoint:** `PUT http://localhost:3000/api/admin/orders/:id/status` (plus cross-endpoint `PUT /api/orders/:id/cancel` check)
- **Newman Execution Summary:** 51 requests, 53 assertions executed, **49 passed**, **4 failed** (duration: `4.7s`).

---

## Confirmed Bugs

### BUG-API3-01: Terminal state `canceled` can transition to `delivered` (`FR-10`)
- **Severity:** High (State Machine Violation / Business Logic)
- **Detected By:** `TC-ORD-ST-15`
- **GitHub Issue:** [#11](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/11)
- **Steps to Reproduce:**
  1. Create an order (`pending`) and transition it to `canceled` via `PUT /api/admin/orders/:id/status` (`{"status":"canceled"}`).
  2. Send `PUT /api/admin/orders/:id/status` with `{"status":"delivered"}`.
- **Expected:** Per `FR-10`, `canceled` is a final/terminal state and any transition out of `canceled` must return `400 Bad Request`.
- **Actual:** Returns `200 OK` and updates the canceled order to `delivered` because `server.js` explicitly allows `currentStatus === "canceled" && status === "delivered"`.

---

### BUG-API3-02: Missing admin role check — standard `user` JWT can update any order status (`SEC-03`, `FR-12`)
- **Severity:** Critical (Security / Broken Access Control)
- **Detected By:** `TC-ORD-SEC-03 & 04`
- **GitHub Issue:** [#12](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/12)
- **Steps to Reproduce:**
  1. Login as standard user `test@eshop.com` (`role: "user"`).
  2. Send `PUT /api/admin/orders/:id/status` with `{"status":"confirmed"}` and `Authorization: Bearer <userToken>`.
- **Expected:** Per `SEC-03` and `FR-12`, admin endpoints must verify `role === 'admin'` in the JWT and reject standard users with `403 Forbidden`.
- **Actual:** Returns `200 OK` and updates the order status, allowing any authenticated user to manipulate order states.

---

### BUG-API3-03: Standard user can cancel an order already in `shipping` state (`FR-10`)
- **Severity:** High (State Machine / Authorization Violation)
- **Detected By:** `TC-ORD-EXT-03b` *(Human-Extended)*
- **GitHub Issue:** [#13](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/13)
- **Steps to Reproduce:**
  1. Advance an order to `shipping` via `PUT /api/admin/orders/:id/status`.
  2. As the standard user owner, call `PUT /api/orders/:id/cancel`.
- **Expected:** Per `FR-10`, when an order is in `shipping`, users are not allowed to cancel it (`400 Bad Request`).
- **Actual:** Returns `200 OK` and cancels the `shipping` order because `/api/orders/:id/cancel` only blocks `delivered` and `canceled`.

---

### BUG-API3-04: Malformed JSON body leaks Express HTML error page & `SyntaxError` stack trace (`SEC-05`)
- **Severity:** Medium (Security / Information Disclosure)
- **Detected By:** `TC-ORD-EXT-05` *(Human-Extended)*
- **GitHub Issue:** [#14](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/14)
- **Steps to Reproduce:**
  1. Send `PUT /api/admin/orders/:id/status` with `Content-Type: application/json` and malformed body `{"status":"delivered",`.
- **Expected:** `400 Bad Request` with a generic JSON error (`{"error": "..."}`) and no stack trace.
- **Actual:** Returns `400 Bad Request` with `Content-Type: text/html; charset=utf-8` exposing `SyntaxError` and Express middleware stack details.
