# API 2 Test Cases — `POST /api/checkout` (`FR-08`)

- **Endpoint:** `POST http://localhost:3000/api/checkout`
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer <token>`, `X-Student-Id: 23120044`
- **Specification Reference:** `api_specification.md` §4.3, `README.md` `FR-08`, `FR-10` & `SEC-01`–`SEC-07`

---

## Step 1A: Domain Partitions (Equivalence Partitioning & Boundary Value Analysis)

| ID | Technique | Partition / Boundary | Precondition & Input Payload | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-DP-01` | EP (Valid) | Single-item cart with matching `total_amount` & valid address | Cart has 1 item (`100,000`); `{"total_amount":100000,"shipping_address":"123 Le Loi, Q1, TP.HCM"}` | `200 OK` or `201 Created`; order created with `total_amount = 100000` | VALID | Matches `api_specification.md` §4.3 and `FR-08`. |
| `TC-CHK-DP-02` | EP (Valid) | Multi-item cart with matching `total_amount` | Cart has 2x `100,000` + 1x `50,000`; `{"total_amount":250000,"shipping_address":"456 Nguyen Hue, TP.HCM"}` | `200 OK` or `201 Created`; order created with `total_amount = 250000` | VALID | Valid multi-item cart calculation partition. |
| `TC-CHK-DP-03` | EP (Valid) | Vietnamese Unicode & punctuation in `shipping_address` | Cart populated; `{"total_amount":100000,"shipping_address":"Số 12, Đường Nguyễn Trãi, P. Bến Thành, Q.1"}` | `200 OK` or `201 Created`; UTF-8 address preserved accurately | VALID | Valid UTF-8/Vietnamese text handling check. |
| `TC-CHK-DP-04` | BVA (Min Length) | Short valid `shipping_address` (5 chars) | Cart populated; `{"total_amount":100000,"shipping_address":"Q1 HM"}` | `200 OK` (or `201 Created`); short non-empty address accepted | INCOMPLETE | Original expected result had "or 400 if min length > 5"; spec defines no min length > 5, so pinned to `200`/`201`. |
| `TC-CHK-DP-05` | BVA (Empty) | Empty `shipping_address` (`""`) | Cart populated; `{"total_amount":100000,"shipping_address":""}` | `400 Bad Request` (shipping address is required) | VALID | Valid boundary case for empty required string. |
| `TC-CHK-DP-06` | EP (Invalid) | Whitespace-only `shipping_address` (`"   "`) | Cart populated; `{"total_amount":100000,"shipping_address":"   "}` | `400 Bad Request` (blank shipping address rejected) | VALID | Valid negative partition for whitespace-only input. |
| `TC-CHK-DP-07` | BVA (Missing) | Missing `shipping_address` field | Cart populated; `{"total_amount":100000}` | `400 Bad Request` (shipping address is required) | VALID | Valid boundary case for omitted required field. |
| `TC-CHK-DP-08` | BVA (Length) | Very long `shipping_address` (500 chars) | Cart populated; `{"total_amount":100000,"shipping_address":"<500x 'a'>"}` (use concrete 500-char string in Postman) | `200 OK` or `400 Bad Request` without `500` server error | INCOMPLETE | Original used abstract placeholder `"<500 chars>"`; clarified to use a concrete 500-char string. |
| `TC-CHK-DP-09` | BVA (Zero) | `total_amount = 0` with populated cart | Cart total `100,000`; `{"total_amount":0,"shipping_address":"123 Le Loi"}` | `200 OK`; backend ignores `0` and persists server-calculated `100,000` per `FR-08` | INCOMPLETE | Original allowed "or rejects 400"; `FR-08` requires backend to recalculate total rather than trust client `total_amount`. |
| `TC-CHK-DP-10` | BVA (Negative) | Negative `total_amount` (`-50000`) | Cart total `100,000`; `{"total_amount":-50000,"shipping_address":"123 Le Loi"}` | Backend recalculates `100,000` or returns `400`; must NOT create negative-total order | VALID | Clearly forbids persisting a negative order total. |
| `TC-CHK-DP-11` | EP (Type) | Non-numeric `total_amount` (`"abc"`) | Cart populated; `{"total_amount":"abc","shipping_address":"123 Le Loi"}` | `400 Bad Request` (invalid type) or server-recalculated `100,000` without `500` or `NaN` | INCOMPLETE | Clarified that `NaN`/`null` must never be persisted even if recalculated. |
| `TC-CHK-DP-12` | BVA (Missing) | Missing `total_amount` field with populated cart | Cart total `100,000`; `{"shipping_address":"123 Le Loi"}` | `200 OK` with backend-calculated `100,000` per `FR-08` | INCOMPLETE | Original had "(or 400)"; `FR-08` states backend computes total from cart, so `total_amount` from client is not authoritative. |
| `TC-CHK-DP-13` | EP (Type) | Non-string `shipping_address` (`null`) | Cart populated; `{"total_amount":100000,"shipping_address":null}` | `400 Bad Request` (no `500` unhandled error) | INCOMPLETE | Partition name listed both `12345` and `null`; narrowed to `null` to match payload. |
| `TC-CHK-DP-14` | BVA (Empty Body) | Empty JSON body `{}` | Cart populated; `{}` | `400 Bad Request` | VALID | Valid boundary case for empty request body. |

---

## Step 1B: State Transitions (`FR-08` Cart-to-Order Lifecycle)

| ID | Technique | State / Transition | Precondition & Input Sequence | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-ST-01` | State Transition | `Populated Cart → Empty Cart` after checkout | Add item to cart → `POST /api/checkout` → `GET /api/cart` | Checkout `200`/`201`; subsequent `GET /api/cart` returns empty array `[]` | VALID | Directly verifies `FR-08` post-checkout cart clearing. |
| `TC-CHK-ST-02` | State Transition | `Cart → Order (pending)` | Add item to cart → `POST /api/checkout` → `GET /api/orders/my-orders` | New order appears in user's order list with `status === "pending"` | VALID | Verifies initial `FR-10` order state on creation. |
| `TC-CHK-ST-03` | State Transition | `Empty Cart → Checkout` (invalid precondition) | Ensure cart is empty → `POST /api/checkout` | `400 Bad Request` (cannot checkout with empty cart; no order created) | VALID | Valid negative state precondition test. |
| `TC-CHK-ST-04` | State Transition | Double-submit / repeated checkout after cart cleared | Checkout once (`200`/`201`) → immediately `POST /api/checkout` again | Second request returns `400 Bad Request` (no duplicate order created) | VALID | Valid idempotency / post-clear state guard test. |
| `TC-CHK-ST-05` | State Transition | Cart modified before checkout | Add 2 items → remove/update quantity → `POST /api/checkout` | Order `total_amount` matches the final updated cart state | VALID | Verifies checkout reads latest cart state. |
| `TC-CHK-ST-06` | State Transition | `pending → canceled` after checkout | Checkout (`pending`) → `PUT /api/orders/:id/cancel` | Order transitions cleanly from `pending` to `canceled` | VALID | Valid end-to-end `FR-08` → `FR-10` transition. |
| `TC-CHK-ST-07` | State Isolation | User A checkout does not clear User B's cart | User A & User B both have items in cart; User A checks out; User B calls `GET /api/cart` | User A's cart is empty; User B's cart items remain intact | VALID | Good multi-user cart state isolation test. |
| `TC-CHK-ST-08` | State Transition | Re-populate cart & second checkout | Checkout Order 1 → add new item to cart → checkout Order 2 | Both orders exist independently in `GET /api/orders/my-orders` | VALID | Verifies repeatable cart-to-order lifecycle. |
| `TC-CHK-ST-09` | State Transition | Admin user checkout flow | Admin adds item to cart → `POST /api/checkout` | `200`/`201`, admin's cart cleared, order created in `pending` | VALID | Verifies role-agnostic checkout for authenticated admin. |

---

## Step 1C: Security (`SEC-01`–`SEC-07` & `FR-08`)

| ID | Spec Ref | Security Threat / Check | Input Payload / Action | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-SEC-01` | `FR-08` | Client-side price tampering (underpay `total_amount: 1`) | Cart total `200,000`; send `{"total_amount":1,"shipping_address":"123 Le Loi"}` | Backend **must** ignore client `total_amount` and persist `200,000` (or reject `400`) | VALID | Directly tests `FR-08` server-side total recalculation rule. |
| `TC-CHK-SEC-02` | `FR-08` | Client-side negative price tampering (`total_amount: -999999`) | Cart total `200,000`; send `{"total_amount":-999999,"shipping_address":"123 Le Loi"}` | Persisted order `total_amount` must NOT be negative (recalculated to `200,000` or rejected `400`) | VALID | Valid negative price-tampering security test. |
| `TC-CHK-SEC-03` | `SEC-02` | Unauthenticated checkout (no JWT) | `POST /api/checkout` without `Authorization` header | `401 Unauthorized` | VALID | Directly tests `SEC-02` authentication requirement. |
| `TC-CHK-SEC-04` | `SEC-02` | Tampered / invalid JWT on checkout | `POST /api/checkout` with `Authorization: Bearer invalid.jwt.token` | `401` / `403` | VALID | Valid `SEC-02` invalid-token rejection test. |
| `TC-CHK-SEC-05` | `SEC-04`, `FR-18` | Stored XSS payload in `shipping_address` | `{"total_amount":100000,"shipping_address":"<script>alert('xss')</script>"}` | `Content-Type: application/json`; rejected `400` or stored/escaped safely without raw HTML execution on `GET /api/orders/:id` | INCOMPLETE | `SEC-04` is UI-level; clarified API `Content-Type` and follow-up `GET` verification per `FR-18`. |
| `TC-CHK-SEC-06` | `SEC-05` | SQL Injection in `shipping_address` | `{"total_amount":100000,"shipping_address":"123 Le Loi'); DROP TABLE orders; --"}` | Safely parameterized; `orders` table remains intact on follow-up `GET /api/orders/my-orders` | VALID | Valid `SEC-05` SQLi test with follow-up table integrity check. |
| `TC-CHK-SEC-07` | `FR-08`, `FR-10` / Mass Assignment | Status spoofing (`"status": "delivered"`) in body | `{"total_amount":100000,"shipping_address":"123 Le Loi","status":"delivered"}` | Created order must have `status === "pending"`, ignoring client `status` | INCOMPLETE | Original cited `SEC-06` (which is for `PUT /api/users/me`); corrected spec ref to `FR-08`/`FR-10` Mass Assignment. |
| `TC-CHK-SEC-08` | IDOR | `user_id` spoofing in checkout body | Authenticated as User B; send `{"total_amount":100000,"shipping_address":"123 Le Loi","user_id":1}` | Order belongs to authenticated User B, NOT `user_id: 1` | VALID | Valid IDOR check ensuring `user_id` comes from JWT `req.user.id`. |
| `TC-CHK-SEC-09` | `FR-08` | Tampered cart item price before checkout | Add item via `POST /api/cart` with `price: 1` (real DB price `100,000`) → `POST /api/checkout` | Order total uses real server-side product price (`100,000`), not client-supplied `1` | VALID | Strong end-to-end `FR-08` integrity test. |

---

## Step 1D: Schema Validation

| ID | Technique | Target Response | Validation Checks | Expected Result | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-SV-01` | Schema | `200`/`201` headers & JSON root | `Content-Type` includes `application/json`; root is JSON object | Passes JSON root & header check | VALID | Valid top-level JSON & header check. |
| `TC-CHK-SV-02` | Schema | `200 OK` order identifier & message | Response contains `orderId` as positive integer and `message` string | Matches expected creation response shape | INCOMPLETE | Original allowed `orderId` or `order.id`; pinned to `orderId` to match SUT response `{ message, orderId }`. |
| `TC-CHK-SV-03` | Schema | Persisted order object via `GET /api/orders/:id` | Check `id` (number), `user_id` (number), `total_amount` (number), `shipping_address` (string), `status` (`"pending"`), optional `created_at` (string) | Exact order schema match | INCOMPLETE | `created_at` is not defined in `api_specification.md` §4.3; marked `created_at` optional. |
| `TC-CHK-SV-04` | Schema | `400 Bad Request` error schema | Trigger empty cart / missing address; JSON object with string `error`, no `stack` (Note: `api_specification.md` §4.3 does not define a `400` schema) | Valid `400` JSON error schema | INVALID | `api_specification.md` §4.3 does not specify a `400` error schema or `message` key; flagged unverified spec assumption. |
| `TC-CHK-SV-05` | Schema | `401`/`403` auth error schema | Missing/invalid JWT; JSON object with string `error`, no `stack` | Valid auth error JSON schema | INCOMPLETE | Pinned error field to `error` rather than ambiguous `error`/`message`. |
| `TC-CHK-SV-06` | Schema | Numeric type check on `total_amount` | Assert `typeof order.total_amount === 'number'` and `order.total_amount > 0` | Numeric type strictly enforced | VALID | Valid strict numeric type assertion. |

---

## Step 3: Extended Test Cases (Human-Added)

| ID | Category & Spec Ref | Test Case | Precondition & Input | Expected Status & Behavior | Why AI Missed It |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-EXT-01` | State Transition & Concurrency (`FR-08`) | **Concurrent double-checkout race condition** | Cart has 1 item (`100,000`); fire 2 parallel `POST /api/checkout` requests simultaneously | Exactly **1** order is created; 2nd request is rejected (`400` empty cart), preventing duplicate orders from one cart | **Prompt quality / Model limitation:** Single-request API prompts test sequential double-submit (`ST-04`) but miss parallel race conditions before cart clearing commits. |
| `TC-CHK-EXT-02` | State Transition & Integrity (`FR-08`) | **Product price change between add-to-cart and checkout** | User adds Product A (`100,000`) to cart → Admin updates Product A price to `150,000` (`PUT /api/products/:id`) → User calls `POST /api/checkout` | Order `total_amount` reflects current DB price (`150,000`), not stale cart price (`100,000`) | **Model limitation:** AI tested static cart tampering (`SEC-09`) but missed cross-actor state changes between carting and checkout. |
| `TC-CHK-EXT-03` | Security (`FR-08`) | **Float / sub-unit & overflow `total_amount` tampering** | Cart total `100,000`; send `{"total_amount":0.001,"shipping_address":"123 Le Loi"}` | Backend ignores `0.001` and persists `100,000` (never `0.001` or rounded `0`) | **Model limitation:** AI tested `0` and `-50000` (`DP-09`, `DP-10`), missing fractional/sub-unit currency tampering. |
| `TC-CHK-EXT-04` | Security (`FR-08`, `FR-09`) | **Unverified coupon-discounted `total_amount` in checkout** | Cart total `500,000`; send `{"total_amount":450000,"shipping_address":"123 Le Loi"}` without applying a valid coupon on server | Backend rejects or recalculates full `500,000`; client cannot self-apply arbitrary discounts via `total_amount` | **Characteristic of API:** AI tested `POST /api/checkout` in isolation without considering `FR-09` coupon discount boundary interactions. |
| `TC-CHK-EXT-05` | Security & Robustness (`SEC-05`) | **Malformed JSON & stack-trace disclosure** | Send `POST /api/checkout` with `Content-Type: application/json` and broken body `{"total_amount":100000,"shipping_address":"123` | `400 Bad Request` with generic JSON error; no Express stack trace or internal file paths leaked | **Prompt quality:** Domain partition prompts focus on valid JSON syntax with bad values (`DP-13`, `DP-14`) rather than parser-level malformed JSON. |

---

**Summary:**
- **Step 1 (AI-Generated):** `14 (2A) + 9 (2B) + 9 (2C) + 6 (2D) = 38` test cases (target ≥ 35 met).
- **Step 2 (Human Audit):** `26 VALID`, `11 INCOMPLETE` (corrected), `1 INVALID` (`TC-CHK-SV-04`, flagged unverified `400` spec assumption).
- **Step 3 (Extended):** `+5` human-added test cases (`TC-CHK-EXT-01`–`EXT-05`) → **43 total test cases**.
