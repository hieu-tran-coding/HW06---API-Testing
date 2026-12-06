# API 2 Test Cases — `POST /api/checkout` (`FR-08`)

- **Endpoint:** `POST http://localhost:3000/api/checkout`
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer <token>`, `X-Student-Id: 23120044`
- **Specification Reference:** `api_specification.md` §4.3, `README.md` `FR-08`, `FR-10` & `SEC-01`–`SEC-07`

---

## Step 1A: Domain Partitions (Equivalence Partitioning & Boundary Value Analysis)

| ID | Technique | Partition / Boundary | Precondition & Input Payload | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-DP-01` | EP (Valid) | Single-item cart with matching `total_amount` & valid address | Cart has 1 item (`100,000`); `{"total_amount":100000,"shipping_address":"123 Le Loi, Q1, TP.HCM"}` | `200 OK` or `201 Created`; order created with `total_amount = 100000` | PENDING | |
| `TC-CHK-DP-02` | EP (Valid) | Multi-item cart with matching `total_amount` | Cart has 2x `100,000` + 1x `50,000`; `{"total_amount":250000,"shipping_address":"456 Nguyen Hue, TP.HCM"}` | `200 OK` or `201 Created`; order created with `total_amount = 250000` | PENDING | |
| `TC-CHK-DP-03` | EP (Valid) | Vietnamese Unicode & punctuation in `shipping_address` | Cart populated; `{"total_amount":100000,"shipping_address":"Số 12, Đường Nguyễn Trãi, P. Bến Thành, Q.1"}` | `200 OK` or `201 Created`; UTF-8 address preserved accurately | PENDING | |
| `TC-CHK-DP-04` | BVA (Min Length) | Short valid `shipping_address` (5 chars) | Cart populated; `{"total_amount":100000,"shipping_address":"Q1 HM"}` | `200 OK` or `201 Created` (or `400` if min length > 5) | PENDING | |
| `TC-CHK-DP-05` | BVA (Empty) | Empty `shipping_address` (`""`) | Cart populated; `{"total_amount":100000,"shipping_address":""}` | `400 Bad Request` (shipping address is required) | PENDING | |
| `TC-CHK-DP-06` | EP (Invalid) | Whitespace-only `shipping_address` (`"   "`) | Cart populated; `{"total_amount":100000,"shipping_address":"   "}` | `400 Bad Request` (blank shipping address rejected) | PENDING | |
| `TC-CHK-DP-07` | BVA (Missing) | Missing `shipping_address` field | Cart populated; `{"total_amount":100000}` | `400 Bad Request` (shipping address is required) | PENDING | |
| `TC-CHK-DP-08` | BVA (Length) | Very long `shipping_address` (500+ chars) | Cart populated; `{"total_amount":100000,"shipping_address":"<500 chars>"}` | `400 Bad Request` or `200`/`201` without `500` server error | PENDING | |
| `TC-CHK-DP-09` | BVA (Zero) | `total_amount = 0` with populated cart | Cart total `100,000`; `{"total_amount":0,"shipping_address":"123 Le Loi"}` | Backend ignores `0` and recalculates `100,000` (or rejects `400`); must NOT create a `0`-total order | PENDING | |
| `TC-CHK-DP-10` | BVA (Negative) | Negative `total_amount` (`-50000`) | Cart total `100,000`; `{"total_amount":-50000,"shipping_address":"123 Le Loi"}` | Backend recalculates `100,000` or returns `400`; must NOT create negative-total order | PENDING | |
| `TC-CHK-DP-11` | EP (Type) | Non-numeric `total_amount` (`"abc"`) | Cart populated; `{"total_amount":"abc","shipping_address":"123 Le Loi"}` | `400 Bad Request` or safely recalculated without `500` | PENDING | |
| `TC-CHK-DP-12` | BVA (Missing) | Missing `total_amount` field with populated cart | Cart total `100,000`; `{"shipping_address":"123 Le Loi"}` | `200`/`201` with backend-calculated `100,000` (or `400`) | PENDING | |
| `TC-CHK-DP-13` | EP (Type) | Non-string `shipping_address` (`12345` / `null`) | Cart populated; `{"total_amount":100000,"shipping_address":null}` | `400 Bad Request` (no `500` unhandled error) | PENDING | |
| `TC-CHK-DP-14` | BVA (Empty Body) | Empty JSON body `{}` | Cart populated; `{}` | `400 Bad Request` | PENDING | |

---

## Step 1B: State Transitions (`FR-08` Cart-to-Order Lifecycle)

| ID | Technique | State / Transition | Precondition & Input Sequence | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-ST-01` | State Transition | `Populated Cart → Empty Cart` after checkout | Add item to cart → `POST /api/checkout` → `GET /api/cart` | Checkout `200`/`201`; subsequent `GET /api/cart` returns empty array `[]` | PENDING | |
| `TC-CHK-ST-02` | State Transition | `Cart → Order (pending)` | Add item to cart → `POST /api/checkout` → `GET /api/orders/my-orders` | New order appears in user's order list with `status === "pending"` | PENDING | |
| `TC-CHK-ST-03` | State Transition | `Empty Cart → Checkout` (invalid precondition) | Ensure cart is empty → `POST /api/checkout` | `400 Bad Request` (cannot checkout with empty cart; no order created) | PENDING | |
| `TC-CHK-ST-04` | State Transition | Double-submit / repeated checkout after cart cleared | Checkout once (`200`/`201`) → immediately `POST /api/checkout` again | Second request returns `400 Bad Request` (no duplicate order created) | PENDING | |
| `TC-CHK-ST-05` | State Transition | Cart modified before checkout | Add 2 items → remove/update quantity → `POST /api/checkout` | Order `total_amount` matches the final updated cart state | PENDING | |
| `TC-CHK-ST-06` | State Transition | `pending → canceled` after checkout | Checkout (`pending`) → `PUT /api/orders/:id/cancel` | Order transitions cleanly from `pending` to `canceled` | PENDING | |
| `TC-CHK-ST-07` | State Isolation | User A checkout does not clear User B's cart | User A & User B both have items in cart; User A checks out; User B calls `GET /api/cart` | User A's cart is empty; User B's cart items remain intact | PENDING | |
| `TC-CHK-ST-08` | State Transition | Re-populate cart & second checkout | Checkout Order 1 → add new item to cart → checkout Order 2 | Both orders exist independently in `GET /api/orders/my-orders` | PENDING | |
| `TC-CHK-ST-09` | State Transition | Admin user checkout flow | Admin adds item to cart → `POST /api/checkout` | `200`/`201`, admin's cart cleared, order created in `pending` | PENDING | |

---

## Step 1C: Security (`SEC-01`–`SEC-07` & `FR-08`)

| ID | Spec Ref | Security Threat / Check | Input Payload / Action | Expected Status & Behavior | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-SEC-01` | `FR-08` | Client-side price tampering (underpay `total_amount: 1`) | Cart total `200,000`; send `{"total_amount":1,"shipping_address":"123 Le Loi"}` | Backend **must** ignore client `total_amount` and persist `200,000` (or reject `400`) | PENDING | |
| `TC-CHK-SEC-02` | `FR-08` | Client-side negative price tampering (`total_amount: -999999`) | Cart total `200,000`; send `{"total_amount":-999999,"shipping_address":"123 Le Loi"}` | Persisted order `total_amount` must NOT be negative (recalculated to `200,000` or rejected `400`) | PENDING | |
| `TC-CHK-SEC-03` | `SEC-02` | Unauthenticated checkout (no JWT) | `POST /api/checkout` without `Authorization` header | `401 Unauthorized` | PENDING | |
| `TC-CHK-SEC-04` | `SEC-02` | Tampered / invalid JWT on checkout | `POST /api/checkout` with `Authorization: Bearer invalid.jwt.token` | `401` / `403` | PENDING | |
| `TC-CHK-SEC-05` | `SEC-04` | Stored XSS payload in `shipping_address` | `{"total_amount":100000,"shipping_address":"<script>alert('xss')</script>"}` | Rejected `400` or stored/returned safely without HTML execution | PENDING | |
| `TC-CHK-SEC-06` | `SEC-05` | SQL Injection in `shipping_address` | `{"total_amount":100000,"shipping_address":"123 Le Loi'); DROP TABLE orders; --"}` | Safely parameterized; `orders` table remains intact on follow-up `GET /api/orders/my-orders` | PENDING | |
| `TC-CHK-SEC-07` | `SEC-06` / Mass Assignment | Status spoofing (`"status": "delivered"`) in body | `{"total_amount":100000,"shipping_address":"123 Le Loi","status":"delivered"}` | Created order must have `status === "pending"`, ignoring client `status` | PENDING | |
| `TC-CHK-SEC-08` | IDOR | `user_id` spoofing in checkout body | Authenticated as User B; send `{"total_amount":100000,"shipping_address":"123 Le Loi","user_id":1}` | Order belongs to authenticated User B, NOT `user_id: 1` | PENDING | |
| `TC-CHK-SEC-09` | `FR-08` | Tampered cart item price before checkout | Add item via `POST /api/cart` with `price: 1` (real DB price `100,000`) → `POST /api/checkout` | Order total uses real server-side product price (`100,000`), not client-supplied `1` | PENDING | |

---

## Step 1D: Schema Validation

| ID | Technique | Target Response | Validation Checks | Expected Result | Audit Status | Audit Reasoning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-SV-01` | Schema | `200`/`201` headers & JSON root | `Content-Type` includes `application/json`; root is JSON object | Passes JSON root & header check | PENDING | |
| `TC-CHK-SV-02` | Schema | `200`/`201` order identifier & message | Response contains `orderId` (or `order.id`) as positive integer and `message` string | Matches expected creation response shape | PENDING | |
| `TC-CHK-SV-03` | Schema | Persisted order object via `GET /api/orders/:id` | Check `id` (number), `user_id` (number), `total_amount` (number), `shipping_address` (string), `status` (`"pending"`), `created_at` (string) | Exact order schema match | PENDING | |
| `TC-CHK-SV-04` | Schema | `400 Bad Request` error schema | Trigger empty cart / missing address; JSON object with string `error`/`message`, no `stack` | Valid `400` JSON error schema | PENDING | |
| `TC-CHK-SV-05` | Schema | `401`/`403` auth error schema | Missing/invalid JWT; JSON object with string `error`/`message`, no `stack` | Valid auth error JSON schema | PENDING | |
| `TC-CHK-SV-06` | Schema | Numeric type check on `total_amount` | Assert `typeof order.total_amount === 'number'` and `order.total_amount > 0` | Numeric type strictly enforced | PENDING | |

---

**Step 1 Summary:** `14 (2A) + 9 (2B) + 9 (2C) + 6 (2D) = 38` AI-generated candidate test cases (target ≥ 35 met).
