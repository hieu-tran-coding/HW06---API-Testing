# API 3 Test Cases — `PUT /api/admin/orders/:id/status` (`FR-18` / `FR-10` / `FR-12`)

- **Endpoint:** `PUT http://localhost:3000/api/admin/orders/:id/status`
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer <admin_token>`, `X-Student-Id: 23120044`
- **Specification Reference:** `api_specification.md` §6.2, `README.md` `FR-10`, `FR-12`, `FR-18` & `SEC-01`–`SEC-07`

---

## Step 1A: Domain Partitions (Equivalence Partitioning & Boundary Value Analysis)

| ID | Technique | Partition / Boundary | Input (`:id`, `status`) | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-DP-01` | EP (Valid) | Existing `pending` order `:id` & valid `status` | `:id = <valid_id>`, `{"status":"confirmed"}` | `200 OK`; order status updated to `"confirmed"` | PENDING | |
| `TC-ORD-DP-02` | EP (Invalid) | Non-existent order `:id` | `:id = 999999`, `{"status":"confirmed"}` | `404 Not Found` | PENDING | |
| `TC-ORD-DP-03` | BVA (Zero) | Boundary `:id = 0` | `:id = 0`, `{"status":"confirmed"}` | `400 Bad Request` or `404 Not Found` | PENDING | |
| `TC-ORD-DP-04` | BVA (Negative) | Negative `:id = -1` | `:id = -1`, `{"status":"confirmed"}` | `400 Bad Request` or `404 Not Found` | PENDING | |
| `TC-ORD-DP-05` | EP (Type) | Non-numeric `:id = "abc"` | `:id = "abc"`, `{"status":"confirmed"}` | `400 Bad Request` or `404 Not Found` (no `500` crash) | PENDING | |
| `TC-ORD-DP-06` | EP (Invalid) | Unknown `status` enum value | `:id = <valid_id>`, `{"status":"completed"}` | `400 Bad Request` (invalid status value) | PENDING | |
| `TC-ORD-DP-07` | EP (Case) | Uppercase `status` (`"CONFIRMED"`) | `:id = <valid_id>`, `{"status":"CONFIRMED"}` | `400 Bad Request` (enum values are lowercase) | PENDING | |
| `TC-ORD-DP-08` | EP (Invalid) | Whitespace-padded `status` (`" confirmed "`) | `:id = <valid_id>`, `{"status":" confirmed "}` | `400 Bad Request` | PENDING | |
| `TC-ORD-DP-09` | BVA (Empty) | Empty `status` string (`""`) | `:id = <valid_id>`, `{"status":""}` | `400 Bad Request` (status is required) | PENDING | |
| `TC-ORD-DP-10` | BVA (Missing) | Missing `status` field (`{}`) | `:id = <valid_id>`, `{}` | `400 Bad Request` (status is required) | PENDING | |
| `TC-ORD-DP-11` | EP (Type) | Non-string `status` (`123` / `null`) | `:id = <valid_id>`, `{"status":123}` | `400 Bad Request` (no `500` error) | PENDING | |
| `TC-ORD-DP-12` | EP (Extra Fields) | Extra non-status fields in body (`total_amount`, `user_id`) | `:id = <valid_id>`, `{"status":"confirmed","total_amount":0,"user_id":99}` | `200 OK`; only `status` changes, `total_amount` & `user_id` remain unchanged | PENDING | |

---

## Step 1B: State Transitions (`FR-10` Order State Machine)

| ID | Technique | Transition | Precondition (Current Order State) & Input | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-ST-01` | State (Valid) | `pending → confirmed` | Order in `pending`; `{"status":"confirmed"}` | `200 OK`; state becomes `confirmed` | PENDING | |
| `TC-ORD-ST-02` | State (Valid) | `confirmed → shipping` | Order in `confirmed`; `{"status":"shipping"}` | `200 OK`; state becomes `shipping` | PENDING | |
| `TC-ORD-ST-03` | State (Valid) | `shipping → delivered` | Order in `shipping`; `{"status":"delivered"}` | `200 OK`; state becomes `delivered` | PENDING | |
| `TC-ORD-ST-04` | State (Valid) | `pending → canceled` | Order in `pending`; `{"status":"canceled"}` | `200 OK`; state becomes `canceled` | PENDING | |
| `TC-ORD-ST-05` | State (Valid) | `confirmed → canceled` | Order in `confirmed`; `{"status":"canceled"}` | `200 OK`; state becomes `canceled` | PENDING | |
| `TC-ORD-ST-06` | State (Admin Rule) | `shipping → canceled` (Admin action per `FR-10`) | Order in `shipping`; Admin sends `{"status":"canceled"}` | `200 OK` (if Admin allowed per `FR-10` text) or `400` (if diagram restricts cancel to `pending`/`confirmed`) | PENDING | |
| `TC-ORD-ST-07` | State (Invalid Skip) | `pending → shipping` | Order in `pending`; `{"status":"shipping"}` | `400 Bad Request`; order remains `pending` | PENDING | |
| `TC-ORD-ST-08` | State (Invalid Skip) | `pending → delivered` | Order in `pending`; `{"status":"delivered"}` | `400 Bad Request`; order remains `pending` | PENDING | |
| `TC-ORD-ST-09` | State (Invalid Skip) | `confirmed → delivered` | Order in `confirmed`; `{"status":"delivered"}` | `400 Bad Request`; order remains `confirmed` | PENDING | |
| `TC-ORD-ST-10` | State (Backward) | `confirmed → pending` | Order in `confirmed`; `{"status":"pending"}` | `400 Bad Request`; order remains `confirmed` | PENDING | |
| `TC-ORD-ST-11` | State (Backward) | `shipping → confirmed` | Order in `shipping`; `{"status":"confirmed"}` | `400 Bad Request`; order remains `shipping` | PENDING | |
| `TC-ORD-ST-12` | Final State | `delivered → canceled` | Order in `delivered`; `{"status":"canceled"}` | `400 Bad Request`; terminal state `delivered` must not change | PENDING | |
| `TC-ORD-ST-13` | Final State | `delivered → pending` | Order in `delivered`; `{"status":"pending"}` | `400 Bad Request`; terminal state `delivered` must not change | PENDING | |
| `TC-ORD-ST-14` | Final State | `canceled → pending` | Order in `canceled`; `{"status":"pending"}` | `400 Bad Request`; terminal state `canceled` must not change | PENDING | |
| `TC-ORD-ST-15` | Final State | `canceled → delivered` | Order in `canceled`; `{"status":"delivered"}` | `400 Bad Request`; terminal state `canceled` must not change | PENDING | |

---

## Step 1C: Security (`SEC-01`–`SEC-07` & `FR-12`)

| ID | Spec Ref | Security Threat / Check | Input Payload / Action | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-SEC-01` | `SEC-02` | Unauthenticated request (no JWT) | `PUT /api/admin/orders/:id/status` without `Authorization` header | `401 Unauthorized` | PENDING | |
| `TC-ORD-SEC-02` | `SEC-02` | Invalid / tampered JWT | `PUT /api/admin/orders/:id/status` with tampered Bearer token | `401` / `403` | PENDING | |
| `TC-ORD-SEC-03` | `SEC-03`, `FR-12` | Privilege escalation (`role: "user"` JWT) | Standard user calls `PUT /api/admin/orders/:id/status` with `{"status":"confirmed"}` | `403 Forbidden` (must verify `role === 'admin'`, not just JWT presence) | PENDING | |
| `TC-ORD-SEC-04` | `SEC-03`, `FR-12` | Standard user updating their own order via admin endpoint | User A creates order, then User A calls `PUT /api/admin/orders/<own_id>/status` | `403 Forbidden` | PENDING | |
| `TC-ORD-SEC-05` | `SEC-05` | SQL Injection in `:id` path parameter | `PUT /api/admin/orders/1 OR 1=1/status` with `{"status":"canceled"}` | `400` / `404`; must NOT mass-update other orders | PENDING | |
| `TC-ORD-SEC-06` | `SEC-05` | SQL Injection in `status` body field | `:id = <valid_id>`, `{"status":"confirmed'; DROP TABLE orders; --"}` | `400 Bad Request`; parameterized query keeps `orders` table intact | PENDING | |
| `TC-ORD-SEC-07` | `SEC-04` | XSS payload in `status` body field | `:id = <valid_id>`, `{"status":"<script>alert(1)</script>"}` | `400 Bad Request` JSON response without raw `<script>` reflection | PENDING | |

---

## Step 1D: Schema Validation

| ID | Technique | Target Response | Validation Checks | Expected Result | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-SV-01` | Schema | `200 OK` headers & JSON root | `Content-Type` includes `application/json`; root is JSON object | Passes JSON root & header check | PENDING | |
| `TC-ORD-SV-02` | Schema | `200 OK` confirmation fields | Response includes non-empty `message` string (and/or `status` matching requested state) | Matches expected update response shape | PENDING | |
| `TC-ORD-SV-03` | Schema | Persisted order state consistency | Follow-up `GET /api/orders/:id` or `GET /api/admin/orders` shows `status` string equals new state and numeric `id`/`total_amount` | Persisted state & types intact | PENDING | |
| `TC-ORD-SV-04` | Schema | `400 Bad Request` error schema | Invalid transition/status returns JSON object with string `error`/`message`, no `stack` | Valid `400` JSON error schema | PENDING | |
| `TC-ORD-SV-05` | Schema | `403 Forbidden` error schema | Non-admin user call returns JSON object with string `error`/`message`, no `stack` | Valid `403` JSON error schema | PENDING | |
| `TC-ORD-SV-06` | Schema | `404 Not Found` error schema | Non-existent `:id` returns JSON object with string `error`/`message`, no `stack` | Valid `404` JSON error schema | PENDING | |

---

**Step 1 Summary:** `12 (3A) + 15 (3B) + 7 (3C) + 6 (3D) = 40` AI-generated candidate test cases (target ≥ 35 met).
