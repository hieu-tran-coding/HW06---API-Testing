# API 1 Test Cases — `POST /api/login` (`FR-02`)

- **Endpoint:** `POST http://localhost:3000/api/login`
- **Headers:** `Content-Type: application/json`, `X-Student-Id: 23120044`
- **Specification Reference:** `api_specification.md` §1.2, `README.md` `FR-02` & `SEC-01`–`SEC-07`

---

## Step 1A: Domain Partitions (Equivalence Partitioning & Boundary Value Analysis)

| ID | Technique | Partition / Boundary | Input Payload (`email`, `password`) | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-DP-01` | EP (Valid) | Valid standard user credentials | `{"email":"test@eshop.com","password":"Test1234!"}` | `200 OK`; returns JWT `token` and `user` object (`role: "user"`) | PENDING | |
| `TC-LOGIN-DP-02` | EP (Valid) | Valid admin credentials | `{"email":"admin@eshop.com","password":"Admin123!"}` | `200 OK`; returns JWT `token` and `user` object (`role: "admin"`) | PENDING | |
| `TC-LOGIN-DP-03` | EP (Valid) | Email with uppercase characters (case-insensitivity) | `{"email":"TEST@ESHOP.COM","password":"Test1234!"}` | `200 OK` if email normalized case-insensitively, or consistent `401` if case-sensitive | PENDING | |
| `TC-LOGIN-DP-04` | EP (Valid) | Email with leading/trailing whitespace | `{"email":"  test@eshop.com  ","password":"Test1234!"}` | `200 OK` if trimmed, or `400`/`401` validation error | PENDING | |
| `TC-LOGIN-DP-05` | EP (Invalid) | Invalid email format (missing `@`) | `{"email":"testeshop.com","password":"Test1234!"}` | `400 Bad Request` (invalid email format) | PENDING | |
| `TC-LOGIN-DP-06` | EP (Invalid) | Invalid email format (missing domain/TLD) | `{"email":"test@","password":"Test1234!"}` | `400 Bad Request` (invalid email format) | PENDING | |
| `TC-LOGIN-DP-07` | BVA (Empty) | Empty `email` string (`""`) | `{"email":"","password":"Test1234!"}` | `400 Bad Request` (email is required) | PENDING | |
| `TC-LOGIN-DP-08` | BVA (Missing) | Missing `email` field | `{"password":"Test1234!"}` | `400 Bad Request` (email is required) | PENDING | |
| `TC-LOGIN-DP-09` | EP (Invalid) | Valid email format, unregistered/non-existent email | `{"email":"nonexistent@eshop.com","password":"Test1234!"}` | `401 Unauthorized` (generic invalid credentials message) | PENDING | |
| `TC-LOGIN-DP-10` | EP (Invalid) | Registered email with wrong password | `{"email":"test@eshop.com","password":"WrongPass1!"}` | `401 Unauthorized` (generic invalid credentials message) | PENDING | |
| `TC-LOGIN-DP-11` | BVA (Empty) | Empty `password` string (`""`) | `{"email":"test@eshop.com","password":""}` | `400 Bad Request` (password is required) | PENDING | |
| `TC-LOGIN-DP-12` | BVA (Missing) | Missing `password` field | `{"email":"test@eshop.com"}` | `400 Bad Request` (password is required) | PENDING | |
| `TC-LOGIN-DP-13` | BVA (Length) | Extremely long `email` and `password` (e.g., 500+ chars) | `{"email":"<255+ chars>@eshop.com","password":"<500 chars>"}` | `400 Bad Request` or `401 Unauthorized` without server crash (`500`) | PENDING | |
| `TC-LOGIN-DP-14` | EP (Type/Body) | Non-string types (`null`, number, object) or empty JSON `{}` | `{"email":12345,"password":null}` | `400 Bad Request` (validation error, no `500` unhandled exception) | PENDING | |

---

## Step 1B: State Transitions (`FR-02` Account Lockout Lifecycle)

| ID | Technique | State / Transition | Precondition & Input Sequence | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-ST-01` | State Transition | `Unlocked (0 fails) → Unlocked (1 fail)` | Fresh account `test@eshop.com`; send 1 wrong password | `401 Unauthorized`; failed counter = 1; account remains unlocked | PENDING | |
| `TC-LOGIN-ST-02` | State Transition | `Unlocked (1 fail) → Unlocked (2 fails)` | Account at 1 fail; send 2nd consecutive wrong password | `401 Unauthorized`; failed counter = 2; account remains unlocked | PENDING | |
| `TC-LOGIN-ST-03` | State Transition | `Unlocked (2 fails) → Unlocked (0 fails)` via valid login | Account at 2 consecutive fails; send valid password `"Test1234!"` | `200 OK`; login succeeds and failed counter resets to 0 | PENDING | |
| `TC-LOGIN-ST-04` | State Transition | `Unlocked (2 fails) → Locked (3 fails)` | Account at 2 consecutive fails; send 3rd consecutive wrong password | `401` or `423`/`429`; failed counter reaches 3 and account is locked for 30s | PENDING | |
| `TC-LOGIN-ST-05` | State Transition | `Locked → Locked` (valid password during 30s lock window) | Account locked (<30s elapsed); send **valid** password `"Test1234!"` | `423 Locked` / `429` / `403`; login rejected while within 30s lock window | PENDING | |
| `TC-LOGIN-ST-06` | State Transition | `Locked → Locked` (wrong password during 30s lock window) | Account locked (<30s elapsed); send wrong password | `423` / `429` / `403`; remains locked | PENDING | |
| `TC-LOGIN-ST-07` | State Transition | `Locked → Unlocked` after 30s expiry | Wait ≥ 31 seconds after lock; send valid password `"Test1234!"` | `200 OK`; account automatically unlocks and counter resets to 0 | PENDING | |
| `TC-LOGIN-ST-08` | State Transition | Post-unlock counter reset check | After `TC-LOGIN-ST-07` unlock, send 2 consecutive wrong passwords | `401 Unauthorized` on both, NOT locked on 1st/2nd fail (counter was reset to 0) | PENDING | |
| `TC-LOGIN-ST-09` | State Isolation | Lockout isolation across accounts | Lock `test@eshop.com` (3 fails), then immediately login as `admin@eshop.com` with valid password | `admin@eshop.com` returns `200 OK` (lockout is per-account, not global) | PENDING | |

---

## Step 1C: Security (`SEC-01`–`SEC-07` & `FR-02`)

| ID | Spec Ref | Security Threat / Check | Input Payload / Action | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-SEC-01` | `SEC-05` | SQL Injection in `email` (auth bypass) | `{"email":"' OR '1'='1' --","password":"anything"}` | `400`/`401`; must NOT bypass authentication or return `200 OK` | PENDING | |
| `TC-LOGIN-SEC-02` | `SEC-05` | SQL Injection in `password` (auth bypass) | `{"email":"test@eshop.com","password":"' OR 1=1 --"}` | `401 Unauthorized`; must NOT authenticate | PENDING | |
| `TC-LOGIN-SEC-03` | `SEC-05` | SQL Injection stacked/UNION probe | `{"email":"test@eshop.com'; DROP TABLE users; --","password":"Test1234!"}` | `400`/`401`; parameterized query prevents execution; `users` table intact | PENDING | |
| `TC-LOGIN-SEC-04` | `SEC-01` | Password/hash exposure in response | Valid login `test@eshop.com` / `Test1234!` | `200 OK`; `user` object must NOT expose `password` or `password_hash` | PENDING | |
| `TC-LOGIN-SEC-05` | `FR-02` | User enumeration / error info disclosure | Compare error response of wrong password (`test@eshop.com`) vs unregistered email (`nouser@eshop.com`) | Both return identical generic error message (no "email not found" vs "wrong password") | PENDING | |
| `TC-LOGIN-SEC-06` | `SEC-02` | JWT integrity & signature verification | Login to get `token`, tamper payload/signature, call `GET /api/users/me` | Protected endpoint rejects tampered JWT with `401`/`403` | PENDING | |
| `TC-LOGIN-SEC-07` | `SEC-03` | Role claim integrity on standard user login | Login as `test@eshop.com`, inspect JWT / `user.role`, call `GET /api/admin/users` | `role` is `"user"`; admin endpoint rejects with `403 Forbidden` | PENDING | |
| `TC-LOGIN-SEC-08` | `SEC-04` | XSS payload in `email` field | `{"email":"<script>alert(1)</script>@eshop.com","password":"Test1234!"}` | `400`/`401`; response does not reflect unescaped `<script>` HTML | PENDING | |
| `TC-LOGIN-SEC-09` | `SEC-06` | Privilege escalation / extra fields in login body | `{"email":"test@eshop.com","password":"Test1234!","role":"admin"}` | `200 OK`; extra `role` field ignored, returned `user.role` remains `"user"` | PENDING | |

---

## Step 1D: Schema Validation

| ID | Technique | Target Response | Validation Checks | Expected Result | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-LOGIN-SV-01` | Schema | `200 OK` headers & top-level keys | Check `Content-Type` header includes `application/json`; root is JSON object with `token` and `user` | Passes JSON type & required root keys check | PENDING | |
| `TC-LOGIN-SV-02` | Schema | `200 OK` `token` format | Assert `typeof token === 'string'`, non-empty, matches JWT 3-segment regex | Valid JWT format | PENDING | |
| `TC-LOGIN-SV-03` | Schema | `200 OK` `user` object schema | Assert `user` has `id` (number), `email` (string), `name` (string), `role` (`"user"` or `"admin"`), and no `password` key | Matches exact `user` schema | PENDING | |
| `TC-LOGIN-SV-04` | Schema | `400 Bad Request` error schema | Trigger missing/empty field; assert JSON object with string `error`/`message`, no `stack` trace | Valid `400` error JSON schema | PENDING | |
| `TC-LOGIN-SV-05` | Schema | `401 Unauthorized` error schema | Trigger wrong password; assert JSON object with string `error`/`message`, no SQL/stack details | Valid `401` error JSON schema | PENDING | |
| `TC-LOGIN-SV-06` | Schema | Lockout (`423`/`429`/`403`) error schema | Trigger 3x failed login lock; assert JSON `Content-Type` and clear string `error`/`message` | Valid lockout error JSON schema | PENDING | |

---

**Step 1 Summary:** `14 (1A) + 9 (1B) + 9 (1C) + 6 (1D) = 38` AI-generated candidate test cases (target ≥ 35 met).
