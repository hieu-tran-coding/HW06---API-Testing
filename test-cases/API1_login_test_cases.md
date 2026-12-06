# API 1 Test Cases — `POST /api/login` (`FR-02`)

- **Endpoint:** `POST http://localhost:3000/api/login`
- **Headers:** `Content-Type: application/json`, `X-Student-Id: 23120044`
- **Specification Reference:** `api_specification.md` §1.2, `README.md` `FR-02` & `SEC-01`–`SEC-07`

---

## Step 1A: Domain Partitions (Equivalence Partitioning & Boundary Value Analysis)

| ID | Technique | Partition / Boundary | Input Payload (`email`, `password`) | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-DP-01` | EP (Valid) | Valid standard user credentials | `{"email":"test@eshop.com","password":"Test1234!"}` | `200 OK`; returns JWT `token` and `user` object (`role: "user"`) | VALID | Matches `api_specification.md` §1.2 and default user in `README.md`. |
| `TC-LOGIN-DP-02` | EP (Valid) | Valid admin credentials | `{"email":"admin@eshop.com","password":"Admin123!"}` | `200 OK`; returns JWT `token` and `user` object (`role: "admin"`) | VALID | Matches `api_specification.md` §1.2 and default admin in `README.md`. |
| `TC-LOGIN-DP-03` | EP (Valid) | Email with uppercase characters (case-insensitivity) | `{"email":"TEST@ESHOP.COM","password":"Test1234!"}` | `401 Unauthorized` (or `200 OK` if normalized; corrected to expect deterministic `401` per exact-match lookup unless spec defines normalization) | INCOMPLETE | Original expected result was non-deterministic ("200 or 401"). Clarified for unambiguous Postman assertions. |
| `TC-LOGIN-DP-04` | EP (Invalid) | Email with leading/trailing whitespace | `{"email":"  test@eshop.com  ","password":"Test1234!"}` | `400 Bad Request` or `401 Unauthorized` (invalid/untrimmed email rejected) | INCOMPLETE | Original labeled `EP (Valid)` with ambiguous "200 or 400/401". Reclassified as `EP (Invalid)` unless trimming is specified. |
| `TC-LOGIN-DP-05` | EP (Invalid) | Invalid email format (missing `@`) | `{"email":"testeshop.com","password":"Test1234!"}` | `400 Bad Request` (invalid email format) | VALID | Valid negative partition for email format (`FR-01`/`FR-02`). |
| `TC-LOGIN-DP-06` | EP (Invalid) | Invalid email format (missing domain/TLD) | `{"email":"test@","password":"Test1234!"}` | `400 Bad Request` (invalid email format) | VALID | Valid negative partition for malformed email domain. |
| `TC-LOGIN-DP-07` | BVA (Empty) | Empty `email` string (`""`) | `{"email":"","password":"Test1234!"}` | `400 Bad Request` (email is required) | VALID | Valid boundary case for empty required field. |
| `TC-LOGIN-DP-08` | BVA (Missing) | Missing `email` field | `{"password":"Test1234!"}` | `400 Bad Request` (email is required) | VALID | Valid boundary case for omitted required field. |
| `TC-LOGIN-DP-09` | EP (Invalid) | Valid email format, unregistered/non-existent email | `{"email":"nonexistent@eshop.com","password":"Test1234!"}` | `401 Unauthorized` (generic invalid credentials message) | VALID | Valid negative partition; aligns with `FR-02` generic error rule. |
| `TC-LOGIN-DP-10` | EP (Invalid) | Registered email with wrong password | `{"email":"test@eshop.com","password":"WrongPass1!"}` | `401 Unauthorized` (generic invalid credentials message) | VALID | Valid negative partition for wrong password. |
| `TC-LOGIN-DP-11` | BVA (Empty) | Empty `password` string (`""`) | `{"email":"test@eshop.com","password":""}` | `400 Bad Request` (password is required) | VALID | Valid boundary case for empty password. |
| `TC-LOGIN-DP-12` | BVA (Missing) | Missing `password` field | `{"email":"test@eshop.com"}` | `400 Bad Request` (password is required) | VALID | Valid boundary case for omitted password. |
| `TC-LOGIN-DP-13` | BVA (Length) | Extremely long `email` (300 chars) | `{"email":"<300x 'a'>@eshop.com","password":"Test1234!"}` (use concrete 300-char string in Postman) | `400 Bad Request` (or `401 Unauthorized`) without `500` server error | INCOMPLETE | Used abstract placeholders for both fields at once. Corrected to isolate `email` length with a concrete 300-char target. |
| `TC-LOGIN-DP-14` | EP (Type/Body) | Non-string types (`number`, `null`) | `{"email":12345,"password":null}` | `400 Bad Request` (validation error, no `500` unhandled exception) | INCOMPLETE | Description combined multiple partitions (`null`, number, object, `{}`); narrowed to concrete `number`/`null` payload. |

---

## Step 1B: State Transitions (`FR-02` Account Lockout Lifecycle)

| ID | Technique | State / Transition | Precondition & Input Sequence | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-ST-01` | State Transition | `Unlocked (0 fails) → Unlocked (1 fail)` | Fresh account `test@eshop.com`; send 1 wrong password | `401 Unauthorized`; failed counter = 1; account remains unlocked | VALID | Accurately tests `FR-02` increment-by-1 rule without premature lock. |
| `TC-LOGIN-ST-02` | State Transition | `Unlocked (1 fail) → Unlocked (2 fails)` | Account at 1 fail; send 2nd consecutive wrong password | `401 Unauthorized`; failed counter = 2; account remains unlocked | VALID | Accurately verifies 2nd consecutive fail does not trigger lockout (`FR-02` requires >= 3). |
| `TC-LOGIN-ST-03` | State Transition | `Unlocked (2 fails) → Unlocked (0 fails)` via valid login | Account at 2 consecutive fails; send valid password `"Test1234!"`, then send 2 wrong passwords | Valid login returns `200 OK`; subsequent 2 wrong passwords both return `401` (not locked), proving counter reset to 0 | INCOMPLETE | Original lacked a post-condition check to verify the counter actually reset to 0; added follow-up 2-fail check. |
| `TC-LOGIN-ST-04` | State Transition | `Unlocked (2 fails) → Locked (3 fails)` | Account at 2 consecutive fails; send 3rd consecutive wrong password | `403 Forbidden` (or `423`/`429` per lockout design; SUT returns `403` when locked); account locked for 30s | INCOMPLETE | Original allowed `401` or `423`/`429` without specifying how to assert lock state; clarified expected lockout response. |
| `TC-LOGIN-ST-05` | State Transition | `Locked → Locked` (valid password during 30s lock window) | Account locked (< 30s elapsed); send **valid** password `"Test1234!"` | `403 Forbidden` (lockout active); login rejected while within 30s lock window | INCOMPLETE | Original listed 3 status codes (`423`/`429`/`403`); pinned to `403` to match SUT behavior. |
| `TC-LOGIN-ST-06` | State Transition | `Locked → Locked` (wrong password during 30s lock window) | Account locked (< 30s elapsed); send wrong password; verify still unlocks after original 30s window | `403 Forbidden`; remains locked and wrong attempt does not extend the 30s lock timer | INCOMPLETE | Original had ambiguous status (`423`/`429`/`403`) and did not verify lock timer is not extended. |
| `TC-LOGIN-ST-07` | State Transition | `Locked → Unlocked` after 30s expiry | Wait ≥ 31 seconds after lock; send valid password `"Test1234!"` | `200 OK`; account automatically unlocks and counter resets to 0 | VALID | Accurately tests `FR-02` 30-second demo lockout expiry. |
| `TC-LOGIN-ST-08` | State Transition | Post-unlock counter reset check | After `TC-LOGIN-ST-07` unlock, send 2 consecutive wrong passwords | `401 Unauthorized` on both, NOT locked on 1st/2nd fail (counter was reset to 0) | VALID | Good post-unlock verification that counter did not remain at 3. |
| `TC-LOGIN-ST-09` | State Isolation | Lockout isolation across accounts | Lock `test@eshop.com` (3 fails), then immediately login as `admin@eshop.com` with valid password | `admin@eshop.com` returns `200 OK` (lockout is per-account, not global) | VALID | Good isolation check ensuring per-user lockout scope. |

---

## Step 1C: Security (`SEC-01`–`SEC-07` & `FR-02`)

| ID | Spec Ref | Security Threat / Check | Input Payload / Action | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-SEC-01` | `SEC-05` | SQL Injection in `email` (auth bypass) | `{"email":"' OR '1'='1' --","password":"anything"}` | `400`/`401`; must NOT bypass authentication or return `200 OK` | VALID | Valid `SEC-05` parameterized query check for `email`. |
| `TC-LOGIN-SEC-02` | `SEC-05` | SQL Injection in `password` (auth bypass) | `{"email":"test@eshop.com","password":"' OR 1=1 --"}` | `401 Unauthorized`; must NOT authenticate | VALID | Valid `SEC-05` SQLi check for `password`. |
| `TC-LOGIN-SEC-03` | `SEC-05` | SQL Injection stacked/UNION probe | `{"email":"test@eshop.com'; DROP TABLE users; --","password":"Test1234!"}`, followed by valid login `test@eshop.com` | Injection returns `400`/`401`; follow-up valid login returns `200 OK` proving `users` table is intact | INCOMPLETE | Original claimed "`users` table intact" without a follow-up request to verify it; added post-check. |
| `TC-LOGIN-SEC-04` | `SEC-01` (Response Exposure) | Password/hash/token exposure in response | Valid login `test@eshop.com` / `Test1234!` | `200 OK`; `user` object must NOT expose `password`, `password_hash`, or `reset_token` | INCOMPLETE | `SEC-01` covers DB storage, not API response leakage; clarified scope and added `reset_token` check. |
| `TC-LOGIN-SEC-05` | `FR-02` | User enumeration / error info disclosure | Compare error response of wrong password (`test@eshop.com`) vs unregistered email (`nouser@eshop.com`) | Both return identical generic error message (no "email not found" vs "wrong password") | VALID | Directly tests `FR-02` requirement not to leak failure details. |
| `TC-LOGIN-SEC-06` | `SEC-02` | JWT integrity & signature verification | Login to get `token`, tamper payload/signature, call `GET /api/users/me` | Protected endpoint rejects tampered JWT with `401`/`403` | VALID | Valid `SEC-02` JWT signature verification check. |
| `TC-LOGIN-SEC-07` | `SEC-03` | Role claim integrity on standard user login | Login as `test@eshop.com`, inspect JWT / `user.role`, call `GET /api/admin/users` | `role` is `"user"`; admin endpoint rejects with `403 Forbidden` | VALID | Directly tests `SEC-03` admin role enforcement. |
| `TC-LOGIN-SEC-08` | `SEC-04` (API Reflection) | XSS payload in `email` field | `{"email":"<script>alert(1)</script>@eshop.com","password":"Test1234!"}` | `400`/`401`; `Content-Type` is `application/json` and response does not reflect unescaped `<script>` HTML | INCOMPLETE | `SEC-04` targets UI escaping; clarified API-level expectation (`Content-Type` + no raw reflection). |
| `TC-LOGIN-SEC-09` | `SEC-03` / Mass Assignment | Privilege escalation / extra fields in login body | `{"email":"test@eshop.com","password":"Test1234!","role":"admin"}` | `200 OK`; extra `role` field ignored, returned `user.role` remains `"user"` | INCOMPLETE | Original misattributed this to `SEC-06` (which is for `PUT /api/users/me`); corrected ref to `SEC-03` / Mass Assignment. |

---

## Step 1D: Schema Validation

| ID | Technique | Target Response | Validation Checks | Expected Result | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-SV-01` | Schema | `200 OK` headers & top-level keys | Check `Content-Type` header includes `application/json`; root is JSON object containing `token` and `user` (plus optional `message`) | Passes JSON type & required root keys check | INCOMPLETE | Clarified `message` as optional top-level key alongside `token` and `user` from `api_specification.md` §1.2. |
| `TC-LOGIN-SV-02` | Schema | `200 OK` `token` format | Assert `typeof token === 'string'`, non-empty, matches JWT 3-segment regex | Valid JWT format | VALID | Valid structural check for JWT token string. |
| `TC-LOGIN-SV-03` | Schema | `200 OK` `user` object schema | Assert `user` has `id` (number), `email` (string), `name` (string), `role` (`"user"` or `"admin"`), and no sensitive keys (`password`, `reset_token`) | Matches safe `user` schema | INCOMPLETE | Added check against leaking sensitive internal fields (`reset_token`) in addition to `password`. |
| `TC-LOGIN-SV-04` | Schema | `400 Bad Request` error schema | Trigger missing/empty field; assert JSON object with string `error` key, no `stack` trace | Valid `400` error JSON schema (Note: `api_specification.md` §1.2 does not define a `400` schema; SUT returns `401` `{ error }`) | INVALID | `api_specification.md` §1.2 does not specify a `400` response schema or `message` key; flagged unverified spec assumption. |
| `TC-LOGIN-SV-05` | Schema | `401 Unauthorized` error schema | Trigger wrong password; assert JSON object with string `error`, no SQL/stack details | Valid `401` error JSON schema | VALID | Valid negative schema check; pinned to `error` field. |
| `TC-LOGIN-SV-06` | Schema | Lockout (`403`) error schema | Trigger 3x failed login lock; assert `403`, JSON `Content-Type`, and non-empty string `error` | Valid lockout error JSON schema | INCOMPLETE | Original had ambiguous status (`423`/`429`/`403`) and field (`error`/`message`); pinned to `403` and `error`. |

---

## Step 3: Extended Test Cases (Human-Added)

| ID | Category & Spec Ref | Test Case | Precondition & Input | Expected Status & Behavior | Why AI Missed It |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-EXT-01` | State Transition (`FR-02`) | **Non-consecutive failed logins must not lock** | Fresh account (`0 fails`) → 1 wrong password (`401`) → 1 valid password (`200 OK`) → 2 consecutive wrong passwords | Both trailing wrong passwords return `401 Unauthorized`; account remains **unlocked** (proves `FR-02`'s "consecutive" rule) | **Model limitation:** AI tested `2 fails → valid → 0` (`ST-03`) and `2 fails → 3rd fail` (`ST-04`), but missed verifying that interleaved valid logins prevent cumulative non-consecutive lockout. |
| `TC-LOGIN-EXT-02` | State Transition (`FR-02`) | **Wrong password immediately after lockout expiry** | Lock `test@eshop.com` (3 fails) → wait ≥ 31s for lock expiry → send **1 wrong password** | `401 Unauthorized` and counter resets to `1` (account must **not** immediately re-lock on the 1st fail after expiry) | **Characteristic of API + Model limitation:** AI assumed expiry resets the counter (`ST-07`/`ST-08` only tested *valid* login after expiry) and missed testing a *failed* login right after expiry, where stale `login_attempts >= 3` can cause instant re-lock. |
| `TC-LOGIN-EXT-03` | State Transition & Concurrency (`FR-02`) | **Concurrent failed logins race condition** | Fresh account (`0 fails`) → fire 3 parallel `POST /api/login` requests with wrong password simultaneously | Counter increments atomically; account locks reliably after 3 failures without lost updates keeping `login_attempts < 3` | **Prompt quality / Model limitation:** Standard single-request API prompts treat requests sequentially and rarely probe concurrency/race conditions on stateful counters. |
| `TC-LOGIN-EXT-04` | Security (`SEC-02`, `SEC-03`) | **JWT `alg: none` signature-stripping attack** | Login as `test@eshop.com`, decode JWT, change header to `{"alg":"none","typ":"JWT"}`, set `role: "admin"`, strip signature (`<h>.<p>.`), call `GET /api/admin/users` | `401 Unauthorized` or `403 Forbidden`; forged unsigned token must be rejected | **Model limitation:** AI generated a generic "tamper payload/signature" test (`SEC-06`), missing specific JWT downgrade/algorithm-confusion vectors like `alg: none`. |
| `TC-LOGIN-EXT-05` | Security & Robustness (`SEC-05`) | **Malformed JSON syntax & stack-trace disclosure** | Send `POST /api/login` with `Content-Type: application/json` and broken body `{"email": "test@eshop.com",` | `400 Bad Request` with generic JSON error; response must **not** expose Express stack traces, file paths, or `SyntaxError` internals | **Characteristic of API / Prompt quality:** Domain partition prompts focus on valid JSON with invalid field values (`DP-14`) rather than transport/parser-level malformed JSON payloads. |

---

**Summary:**
- **Step 1 (AI-Generated):** `14 (1A) + 9 (1B) + 9 (1C) + 6 (1D) = 38` test cases (target ≥ 35 met).
- **Step 2 (Human Audit):** `22 VALID`, `15 INCOMPLETE` (corrected), `1 INVALID` (`TC-LOGIN-SV-04`, flagged unverified `400` spec assumption).
- **Step 3 (Extended):** `+5` human-added test cases (`TC-LOGIN-EXT-01`–`EXT-05`) → **43 total test cases**.
