# AI-Driven API Test Generator — Pseudocode (`G9.5`)

> **Note (Section 11 Anti-AI-Cheat):** The architecture/workflow diagram (`diagram.png` or self-written Mermaid) **must be self-drawn by you**, not AI-generated. Add your self-drawn diagram to `submission/agent-skill/` before zipping.

## Pseudocode

```python
FUNCTION generate_api_tests(api_spec_path, req_spec_path, target_endpoint, student_id):
    # 1. Parse Specifications
    api_doc = parse_markdown(api_spec_path)
    req_doc = parse_markdown(req_spec_path)
    endpoint_meta = extract_endpoint(api_doc, target_endpoint)
    fr_rules = extract_functional_rules(req_doc, endpoint_meta.feature_id)
    sec_rules = extract_security_rules(req_doc, "SEC-01..SEC-07")

    # 2. Step-by-Step Guided Generation (4 Pillars)
    candidates = []
    candidates += ai_generate_domain_partitions(endpoint_meta, fr_rules)      # EP + BVA
    candidates += ai_generate_state_transitions(endpoint_meta, fr_rules)      # State Machine
    candidates += ai_generate_security_tests(endpoint_meta, sec_rules)        # Auth, RBAC, SQLi, XSS, IDOR
    candidates += ai_generate_schema_tests(endpoint_meta)                     # Headers, JSON types, error shape

    IF len(candidates) < 35:
        candidates += ai_expand_edge_partitions(endpoint_meta, 35 - len(candidates))

    # 3. Human-in-the-Loop Audit Gate
    audited_cases = []
    FOR tc IN candidates:
        status, reasoning, fixed_tc = human_audit(tc, api_doc, req_doc)
        # status in {"VALID", "INVALID", "INCOMPLETE"}
        IF status != "INVALID":
            audited_cases.append(fixed_tc)

    # 4. Human Extension Gate (>= 5 missed cases)
    extended_cases = human_extend_missed_cases(
        endpoint_meta, audited_cases,
        focus=["concurrency_race", "jwt_alg_none", "non_consecutive_state", "malformed_json"]
    )
    final_suite = audited_cases + extended_cases

    # 5. Export Artifacts (Markdown, Excel, Postman Collection)
    export_markdown(final_suite)
    export_excel(final_suite)
    collection = build_postman_collection(final_suite, pre_request_header=("X-Student-Id", student_id))

    # 6. Execute via Newman & Triage Bugs
    report = run_newman(collection, env="EShop_Local.postman_environment.json")
    bugs = triage_failures_against_spec(report.failures, req_doc)
    RETURN final_suite, report, bugs
```
