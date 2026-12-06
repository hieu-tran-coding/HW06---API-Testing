
```text
+-------------------------------------------------------------------+
|                             INPUTS                                |
|  [api_specification.md]  [README.md (FR + SEC-01..07)]            |
|  [target_endpoint]       [student_id]                             |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|  1. SPEC PARSER                                                   |
|  extract_endpoint() | extract_functional_rules() | SEC rules      |
+---------------------------------+---------------------------------+
                                  |
          +---------------+-------+-------+---------------+
          |               |               |               |
          v               v               v               v
   +-------------+ +-------------+ +-------------+ +-------------+
   | 2A. Domain  | | 2B. State   | | 2C. Security| | 2D. Schema  |
   | Partitions  | | Transitions | | (SEC-01..07)| | Validation  |
   | (EP + BVA)  | | (State Mach)| | SQLi/IDOR/..| | Types/Shape |
   +------+------+ +------+------+ +------+------+ +------+------+
          |               |               |               |
          +---------------+-------+-------+---------------+
                                  |
                                  v
                           [ candidates ] <---------------+
                                  |                       |
                                  v                       |
                          /---------------\   Yes         |
                         / len(candidates) \--------------+
                         \     < 35 ?      /  ai_expand_edge_partitions()
                          \---------------/
                                  | No
                                  v
+-------------------------------------------------------------------+
|  3. HUMAN AUDIT GATE  (Human-in-the-Loop)                         |
|  Review each case against spec -> label & act:                    |
|    * VALID      -> Keep                                           |
|    * INCOMPLETE -> Fix & Keep                                     |
|    * INVALID    -> Discard                                        |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|  4. HUMAN EXTENSION GATE  (Human-in-the-Loop, >= 5 cases)         |
|  Add missed cases: concurrency_race, jwt_alg_none,                |
|  non_consecutive_state, malformed_json  -->  [ final_suite ]      |
+---------------------------------+---------------------------------+
                                  |
          +-----------------------+-----------------------+
          |                       |                       |
          v                       v                       v
   +-------------+         +-------------+         +---------------+
   |  Markdown   |         |    Excel    |         | Postman Coll. |
   |  (.md)      |         |  (.xlsx)    |         | (+ Pre-req    |
   +-------------+         +-------------+         |  X-Student-Id)|
                                                   +-------+-------+
                                                           |
                                                           v
+-------------------------------------------------------------------+
|  6. EXECUTION & BUG TRIAGE                                        |
|  run_newman(EShop_Local env) --> triage_failures_against_spec()   |
|  Outputs: [Final Test Suite]  [Newman HTML Report]  [Bug Reports] |
+-------------------------------------------------------------------+
```
