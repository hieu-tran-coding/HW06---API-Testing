# API 1 Bug Report — `POST /api/login` (`FR-02`)

- **Student ID:** `23120044`
- **SUT Endpoint:** `POST http://localhost:3000/api/login` (plus JWT role check on `GET /api/admin/users`)
- **Newman Execution Summary:** 60 requests, 64 assertions executed, **44 passed**, **20 failed** (duration: `1m 7.1s`).

---

## Confirmed Bugs

### BUG-API1-01: Failed-login counter increments by 2 instead of 1 (`FR-02`)
- **Severity:** High (Functional / Availability)
- **Detected By:** `TC-LOGIN-ST-03a`, `TC-LOGIN-ST-03b`, `TC-LOGIN-ST-03c`
- **GitHub Issue:** [#1](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/1)
- **Steps to Reproduce:**
  1. Start with a fresh/unlocked user (`test@eshop.com`, `login_attempts = 0`).
  2. Send 2 consecutive `POST /api/login` requests with wrong passwords.
  3. Send a 3rd `POST /api/login` request with the **valid** password (`Test1234!`).
- **Expected:** Per `FR-02`, each failed login increments the counter by **1**, and lockout triggers only after **≥ 3** consecutive failures, so the 3rd request with a valid password should return `200 OK`.
- **Actual:** The 3rd request returns `403 Forbidden` (`"Tài khoản đã bị khóa. Vui lòng thử lại sau."`) because `server.js` increments `login_attempts` by `+ 2` (`0 → 2 → 4 >= 3`), locking the account after only **2** failed attempts.

---

### BUG-API1-02: Account lockout duration is 180 seconds instead of 30 seconds (`FR-02`)
- **Severity:** Medium (Functional / Specification Mismatch)
- **Detected By:** `TC-LOGIN-ST-07`, `TC-LOGIN-ST-08a`, `TC-LOGIN-ST-08b`, `TC-LOGIN-EXT-02b` *(Human-Extended)*
- **GitHub Issue:** [#2](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/2)
- **Steps to Reproduce:**
  1. Trigger account lockout on `test@eshop.com` (or a fresh account) via failed logins.
  2. Wait **31 seconds** (exceeding the 30-second demo lockout specified in `FR-02`).
  3. Send `POST /api/login` with valid credentials (`TC-LOGIN-ST-07`) or 1 wrong password (`TC-LOGIN-EXT-02b`).
- **Expected:** After 30 seconds, the account unlocks automatically (`200 OK` for valid password; `401 Unauthorized` for wrong password).
- **Actual:** Both requests still return `403 Forbidden` because `server.js` sets `locked_until` to `Date.now() + 180000` (180 seconds / 3 minutes) instead of `30000` ms.

---

### BUG-API1-03: Sensitive `user` fields (`password`, `reset_token`) exposed in `POST /api/login` response (`SEC-01`)
- **Severity:** Critical (Security / Data Exposure)
- **Detected By:** `TC-LOGIN-SV-03`, `TC-LOGIN-SEC-04`
- **GitHub Issue:** [#3](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/3)
- **Steps to Reproduce:**
  1. Send `POST /api/login` with `{"email":"test@eshop.com","password":"Test1234!"}`.
  2. Inspect the `user` object in the `200 OK` JSON response.
- **Expected:** `user` object contains only safe public profile fields (`id`, `name`, `email`, `role`, etc.) and never exposes `password` or `reset_token`; passwords are hashed (`SEC-01`).
- **Actual:** `res.json({ message: "Login successful", token, user })` returns the entire database row, exposing the plaintext `password` and `reset_token` fields.

---

### BUG-API1-04: Standard `user` JWT can access Admin endpoint `GET /api/admin/users` (`SEC-03`, `FR-12`)
- **Severity:** Critical (Security / Broken Access Control)
- **Detected By:** `TC-LOGIN-SEC-07`
- **GitHub Issue:** [#4](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/4)
- **Steps to Reproduce:**
  1. Login as standard user `test@eshop.com` (`role: "user"`) via `POST /api/login`.
  2. Send `GET /api/admin/users` with `Authorization: Bearer <userToken>`.
- **Expected:** Per `SEC-03` and `FR-12`, admin endpoints must verify `role === 'admin'` in the JWT and return `403 Forbidden` for standard users.
- **Actual:** Returns `200 OK` with the full user list (`533B`), allowing any authenticated user to enumerate all accounts.

---

### BUG-API1-05: Missing `400 Bad Request` input validation on `POST /api/login`
- **Severity:** Medium (Validation / Robustness)
- **Detected By:** `TC-LOGIN-DP-05`, `TC-LOGIN-DP-06`, `TC-LOGIN-DP-07`, `TC-LOGIN-DP-08`, `TC-LOGIN-DP-11`, `TC-LOGIN-DP-12`, `TC-LOGIN-DP-14`, `TC-LOGIN-SV-04`
- **GitHub Issue:** [#5](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/5)
- **Steps to Reproduce:**
  1. Send `POST /api/login` with invalid email formats (`"testeshop.com"`, `"test@"`), empty strings (`""`), missing `email`/`password` keys, or non-string values (`12345`, `null`).
- **Expected:** `400 Bad Request` validation error without touching account lockout state.
- **Actual:** Returns `401 Unauthorized` for all invalid/missing inputs, and requests with a valid `email` + empty/missing `password` even increment `login_attempts`.

---

### BUG-API1-06: Malformed JSON body leaks Express HTML error page & `SyntaxError` stack trace (`SEC-05`)
- **Severity:** Medium (Security / Information Disclosure)
- **Detected By:** `TC-LOGIN-EXT-05` *(Human-Extended)*
- **GitHub Issue:** [#6](https://github.com/hieu-tran-coding/HW06---API-Testing/issues/6)
- **Steps to Reproduce:**
  1. Send `POST /api/login` with `Content-Type: application/json` and malformed body `{"email": "test@eshop.com",`.
- **Expected:** `400 Bad Request` with a generic JSON error (`{"error": "..."}`) and no stack trace or framework internals.
- **Actual:** Returns `400 Bad Request` with a `1.52kB` HTML page (`<!DOCTYPE html>...`) exposing `SyntaxError` and Express middleware stack details.
