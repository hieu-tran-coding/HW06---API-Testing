# API 3 Test Cases — `PUT /api/admin/orders/:id/status` (`FR-18` / `FR-10` / `FR-12`)

- **Endpoint:** `PUT http://localhost:3000/api/admin/orders/:id/status`
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer <admin_token>`, `X-Student-Id: 23120044`
- **Specification Reference:** `api_specification.md` §6.2, `README.md` `FR-10`, `FR-12`, `FR-18` & `SEC-01`–`SEC-07`

---

## Step 1A: Domain Partitions (Equivalence Partitioning & Boundary Value Analysis)

| ID | Technique | Partition / Boundary | Input (`:id`, `status`) | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-DP-01` | EP (Valid) | Existing `pending` order `:id` & valid `status` | `:id = <valid_id>`, `{"status":"confirmed"}` | `200 OK`; order status updated to `"confirmed"` | VALID | Matches `api_specification.md` §6.2 and `FR-10`. |
| `TC-ORD-DP-02` | EP (Invalid) | Non-existent order `:id` | `:id = 999999`, `{"status":"confirmed"}` | `404 Not Found` | VALID | Valid negative partition for missing resource ID. |
| `TC-ORD-DP-03` | BVA (Zero) | Boundary `:id = 0` | `:id = 0`, `{"status":"confirmed"}` | `404 Not Found` (or `400 Bad Request` if ID validation enforced) | INCOMPLETE | Clarified `404` vs `400` expectation for boundary ID `0`. |
| `TC-ORD-DP-04` | BVA (Negative) | Negative `:id = -1` | `:id = -1`, `{"status":"confirmed"}` | `400 Bad Request` (invalid ID) or `404 Not Found` | INCOMPLETE | Clarified `400` vs `404` expectation for negative ID. |
| `TC-ORD-DP-05` | EP (Type) | Non-numeric `:id = "abc"` | `:id = "abc"`, `{"status":"confirmed"}` | `400 Bad Request` (invalid ID type) or `404 Not Found` (no `500` crash) | INCOMPLETE | Clarified `400` vs `404` expectation for non-numeric path param. |
| `TC-ORD-DP-06` | EP (Invalid) | Unknown `status` enum value | `:id = <valid_id>`, `{"status":"completed"}` | `400 Bad Request` (invalid status value) | VALID | Valid negative enum partition. |
| `TC-ORD-DP-07` | EP (Case) | Uppercase `status` (`"CONFIRMED"`) | `:id = <valid_id>`, `{"status":"CONFIRMED"}` | `400 Bad Request` (enum values are lowercase) | VALID | Valid case-sensitivity check against `FR-10` enum. |
| `TC-ORD-DP-08` | EP (Invalid) | Whitespace-padded `status` (`" confirmed "`) | `:id = <valid_id>`, `{"status":" confirmed "}` | `400 Bad Request` | VALID | Valid negative partition for untrimmed enum string. |
| `TC-ORD-DP-09` | BVA (Empty) | Empty `status` string (`""`) | `:id = <valid_id>`, `{"status":""}` | `400 Bad Request` (status is required) | VALID | Valid boundary case for empty required field. |
| `TC-ORD-DP-10` | BVA (Missing) | Missing `status` field (`{}`) | `:id = <valid_id>`, `{}` | `400 Bad Request` (status is required) | VALID | Valid boundary case for omitted required field. |
| `TC-ORD-DP-11` | EP (Type) | Non-string `status` (`123`) | `:id = <valid_id>`, `{"status":123}` | `400 Bad Request` (no `500` error) | INCOMPLETE | Partition name listed both `123` and `null`; narrowed to `123` to match payload. |
| `TC-ORD-DP-12` | EP (Extra Fields) | Extra non-status fields in body (`total_amount`, `user_id`) | `:id = <valid_id>`, `{"status":"confirmed","total_amount":0,"user_id":99}` | `200 OK`; only `status` changes, `total_amount` & `user_id` remain unchanged | VALID | Valid mass-assignment protection check on extra fields. |

---

## Step 1B: State Transitions (`FR-10` Order State Machine)

| ID | Technique | Transition | Precondition (Current Order State) & Input | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-ST-01` | State (Valid) | `pending → confirmed` | Order in `pending`; `{"status":"confirmed"}` | `200 OK`; state becomes `confirmed` | VALID | Matches `FR-10` forward transition. |
| `TC-ORD-ST-02` | State (Valid) | `confirmed → shipping` | Order in `confirmed`; `{"status":"shipping"}` | `200 OK`; state becomes `shipping` | VALID | Matches `FR-10` forward transition. |
| `TC-ORD-ST-03` | State (Valid) | `shipping → delivered` | Order in `shipping`; `{"status":"delivered"}` | `200 OK`; state becomes `delivered` | VALID | Matches `FR-10` completion transition. |
| `TC-ORD-ST-04` | State (Valid) | `pending → canceled` | Order in `pending`; `{"status":"canceled"}` | `200 OK`; state becomes `canceled` | VALID | Matches `FR-10` cancelation from `pending`. |
| `TC-ORD-ST-05` | State (Valid) | `confirmed → canceled` | Order in `confirmed`; `{"status":"canceled"}` | `200 OK`; state becomes `canceled` | VALID | Matches `FR-10` cancelation from `confirmed`. |
| `TC-ORD-ST-06` | State (Admin Rule) | `shipping → canceled` (Admin action per `FR-10`) | Order in `shipping`; Admin sends `{"status":"canceled"}` | `400 Bad Request` per `FR-10` state diagram (unless spec prose allowing Admin action at `shipping` is intended) | INCOMPLETE | Original had ambiguous `200 OK or 400`; pinned to `400` per `FR-10` state diagram and noted spec prose ambiguity. |
| `TC-ORD-ST-07` | State (Invalid Skip) | `pending → shipping` | Order in `pending`; `{"status":"shipping"}` | `400 Bad Request`; order remains `pending` | VALID | Valid invalid-skip transition test. |
| `TC-ORD-ST-08` | State (Invalid Skip) | `pending → delivered` | Order in `pending`; `{"status":"delivered"}` | `400 Bad Request`; order remains `pending` | VALID | Valid invalid-skip transition test. |
| `TC-ORD-ST-09` | State (Invalid Skip) | `confirmed → delivered` | Order in `confirmed`; `{"status":"delivered"}` | `400 Bad Request`; order remains `confirmed` | VALID | Valid invalid-skip transition test. |
| `TC-ORD-ST-10` | State (Backward) | `confirmed → pending` | Order in `confirmed`; `{"status":"pending"}` | `400 Bad Request`; order remains `confirmed` | VALID | Valid backward-transition rejection test. |
| `TC-ORD-ST-11` | State (Backward) | `shipping → confirmed` | Order in `shipping`; `{"status":"confirmed"}` | `400 Bad Request`; order remains `shipping` | VALID | Valid backward-transition rejection test. |
| `TC-ORD-ST-12` | Final State | `delivered → canceled` | Order in `delivered`; `{"status":"canceled"}` | `400 Bad Request`; terminal state `delivered` must not change | VALID | Directly tests `FR-10` final-state constraint. |
| `TC-ORD-ST-13` | Final State | `delivered → pending` | Order in `delivered`; `{"status":"pending"}` | `400 Bad Request`; terminal state `delivered` must not change | VALID | Directly tests `FR-10` final-state constraint. |
| `TC-ORD-ST-14` | Final State | `canceled → pending` | Order in `canceled`; `{"status":"pending"}` | `400 Bad Request`; terminal state `canceled` must not change | VALID | Directly tests `FR-10` final-state constraint. |
| `TC-ORD-ST-15` | Final State | `canceled → delivered` | Order in `canceled`; `{"status":"delivered"}` | `400 Bad Request`; terminal state `canceled` must not change | VALID | Directly tests `FR-10` final-state constraint (catches real SUT bug). |

---

## Step 1C: Security (`SEC-01`–`SEC-07` & `FR-12`)

| ID | Spec Ref | Security Threat / Check | Input Payload / Action | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-SEC-01` | `SEC-02` | Unauthenticated request (no JWT) | `PUT /api/admin/orders/:id/status` without `Authorization` header | `401 Unauthorized` | VALID | Directly tests `SEC-02` authentication check. |
| `TC-ORD-SEC-02` | `SEC-02` | Invalid / tampered JWT | `PUT /api/admin/orders/:id/status` with tampered Bearer token | `401` / `403` | VALID | Valid `SEC-02` invalid-token check. |
| `TC-ORD-SEC-03` | `SEC-03`, `FR-12` | Privilege escalation (`role: "user"` JWT) | Standard user calls `PUT /api/admin/orders/:id/status` with `{"status":"confirmed"}` | `403 Forbidden` (must verify `role === 'admin'`, not just JWT presence) | VALID | Directly tests `SEC-03` / `FR-12` (catches real SUT bug). |
| `TC-ORD-SEC-04` | `SEC-03`, `FR-12` | Standard user updating their own order via admin endpoint | User A creates order, then User A calls `PUT /api/admin/orders/<own_id>/status` | `403 Forbidden` | VALID | Good check ensuring order ownership does not bypass admin RBAC. |
| `TC-ORD-SEC-05` | `SEC-05` | SQL Injection in `:id` path parameter | `PUT /api/admin/orders/1 OR 1=1/status` with `{"status":"canceled"}` | `400` / `404`; must NOT mass-update other orders | VALID | Valid `SEC-05` SQLi check on `:id` path parameter. |
| `TC-ORD-SEC-06` | `SEC-05` | SQL Injection in `status` body field | `:id = <valid_id>`, `{"status":"confirmed'; DROP TABLE orders; --"}` | `400 Bad Request`; parameterized query keeps `orders` table intact | VALID | Valid `SEC-05` SQLi check on `status` body field. |
| `TC-ORD-SEC-07` | `SEC-04` (API Reflection) | XSS payload in `status` body field | `:id = <valid_id>`, `{"status":"<script>alert(1)</script>"}` | `400 Bad Request` with `Content-Type: application/json` and no raw HTML execution | INCOMPLETE | `SEC-04` is UI-level; clarified API-level `Content-Type` expectation. |

---

## Step 1D: Schema Validation

| ID | Technique | Target Response | Validation Checks | Expected Result | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-SV-01` | Schema | `200 OK` headers & JSON root | `Content-Type` includes `application/json`; root is JSON object | Passes JSON root & header check | VALID | Valid top-level JSON & header check. |
| `TC-ORD-SV-02` | Schema | `200 OK` confirmation fields | Response includes non-empty `message` string | Matches expected update response shape | INCOMPLETE | Removed ambiguous `and/or status`; pinned to `message` string. |
| `TC-ORD-SV-03` | Schema | Persisted order state consistency | Follow-up `GET /api/orders/:id` or `GET /api/admin/orders` shows `status` string equals new state and numeric `id`/`total_amount` | Persisted state & types intact | VALID | Valid persistence and type check. |
| `TC-ORD-SV-04` | Schema | `400 Bad Request` error schema | Invalid transition/status returns JSON object with string `error`, no `stack` | Valid `400` JSON error schema | INCOMPLETE | Pinned error key to `error` instead of `error`/`message`. |
| `TC-ORD-SV-05` | Schema | `403 Forbidden` error schema | Non-admin user call returns JSON object with string `error`, no `stack` | Valid `403` JSON error schema | INCOMPLETE | Pinned error key to `error` instead of `error`/`message`. |
| `TC-ORD-SV-06` | Schema | `404 Not Found` error schema | Non-existent `:id` returns JSON object with string `error`, no `stack` | Valid `404` JSON error schema | INCOMPLETE | Pinned error key to `error` instead of `error`/`message`. |

---

## Step 3: Extended Test Cases (Human-Added)

| ID | Category & Spec Ref | Test Case | Precondition & Input | Expected Status & Behavior | Why AI Missed It |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-ORD-EXT-01` | State Transition (`FR-10`) | **Same-state self-transition (`confirmed → confirmed`)** | Order in `confirmed`; Admin sends `{"status":"confirmed"}` | `400 Bad Request` (self-transition is not in `FR-10` state machine); order remains `confirmed` | **Model limitation:** AI covered forward, skip, backward, and terminal transitions, but missed same-state self-transitions. |
| `TC-ORD-EXT-02` | State Transition & Concurrency (`FR-10`) | **Simultaneous conflicting transitions (`shipping` vs `canceled`)** | Order in `confirmed`; fire `{"status":"shipping"}` and `{"status":"canceled"}` in parallel | Exactly one succeeds (`200 OK`); the other fails (`400 Bad Request`), and final DB state is consistent | **Prompt quality / Model limitation:** Single-request state transition prompts test sequential paths and miss concurrent transition race conditions. |
| `TC-ORD-EXT-03` | State Transition (`FR-10`) | **Cross-endpoint `shipping` cancel vs admin completion** | Order in `shipping` → User calls `PUT /api/orders/:id/cancel` → Admin calls `PUT /api/admin/orders/:id/status` (`delivered`) | User cancel returns `400 Bad Request`; order stays `shipping`; Admin transition to `delivered` succeeds (`200 OK`) | **Characteristic of API:** AI tested `PUT /api/admin/orders/:id/status` in isolation without verifying interaction with user-side `PUT /api/orders/:id/cancel`. |
| `TC-ORD-EXT-04` | Security (`SEC-02`, `SEC-03`, `FR-12`) | **JWT `alg: none` / forged admin role claim** | Standard `user` JWT → change header to `{"alg":"none","typ":"JWT"}`, set `role:"admin"`, strip signature (`<h>.<p>.`), call `PUT /api/admin/orders/:id/status` | `401 Unauthorized` or `403 Forbidden`; unsigned forged admin token must be rejected | **Model limitation:** AI wrote a generic tampered-JWT test (`SEC-02`) without specific `alg: none` signature-stripping vectors. |
| `TC-ORD-EXT-05` | Security & Robustness (`SEC-05`) | **Malformed JSON & prototype-pollution payload** | Send broken JSON `{"status":"confirmed",` (and separately `{"status":"confirmed","__proto__":{"role":"admin"}}`) | Malformed JSON returns `400 Bad Request` without stack trace; `__proto__` is ignored/safe | **Prompt quality:** Domain partition prompts focus on valid JSON syntax with invalid field values rather than parser-level or prototype-pollution inputs. |

---

**Summary:**
- **Step 1 (AI-Generated):** `12 (3A) + 15 (3B) + 7 (3C) + 6 (3D) = 40` test cases (target ≥ 35 met).
- **Step 2 (Human Audit):** `30 VALID`, `10 INCOMPLETE` (corrected), `0 INVALID`.
- **Step 3 (Extended):** `+5` human-added test cases (`TC-ORD-EXT-01`–`EXT-05`) → **45 total test cases**.
