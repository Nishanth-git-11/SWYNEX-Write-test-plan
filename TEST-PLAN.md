# Test Plan: Retail App QA (Simulated)

**Task 01 – Write test plan** · SWYNEX Software Testing QA Internship
**Data:** all inputs are synthetic practice data (`input/practice-data.csv`, 24 records, 5 fields). No real customer data, credentials or production systems are used.

## 1. Objective
Define the scope of testing for a simulated retail app (catalog, cart, checkout mock) and a risk-based set of test cases, so the highest-risk behaviour is tested first. The plan also records where the supplied test data is inconsistent, rather than silently correcting it.

## 2. Scope
| In scope | Out of scope |
|---|---|
| Features: **catalog**, **cart**, **checkout mock** | Real payment processing, real accounts, production systems |
| Input classes: *valid record*, *invalid identifier*, *missing required field* | Performance, load, security penetration and accessibility testing |
| Result classes: *success*, *validation error*, *access denied* | UI visual/layout checks, browser/device compatibility |
| Functional input validation and error handling | Integration with external services (only a mock checkout exists) |

## 3. Test approach
- **Technique:** black-box functional testing using equivalence classes (one class per input type) plus negative/boundary cases (empty value, malformed ID).
- **Risk-based prioritisation:** `risk_score = priority weight × feature weight`
  - Priority weight: high = 3, medium = 2, low = 1
  - Feature weight: checkout mock = 3 (money/order flow), cart = 2, catalog = 1
  - Tiers: **A-critical** (score ≥ 6), **B-standard** (3–5), **C-low** (≤ 2)
- **Execution order:** Tier A → B → C. Tier A cases are run on every build; B on each release candidate; C if time allows.
- **Oracle:** expected results come from the supplied data. A reference rule set (§5) is used to check that those expectations are consistent.

## 4. Risk-based test case summary (from the 24 supplied cases)
Full list with scores: `output/working-test-cases.csv`.

| Tier | Count | Cases |
|---|---|---|
| A-critical | 9 | CASE-0001, 0002, 0006, 0007, 0012, 0014, 0019, 0023, 0024 |
| B-standard | 10 | remaining cart/catalog/checkout cases of medium/high weight |
| C-low | 5 | low-priority catalog and cart cases, plus the medium-priority catalog case CASE-0018 |

| Feature | High | Medium | Low | Total |
|---|---|---|---|---|
| checkout mock | 3 | 2 | 6 | 11 |
| cart | 4 | 2 | 2 | 8 |
| catalog | 2 | 1 | 2 | 5 |
| **Total** | 9 | 5 | 10 | 24 |

Note that checkout has the most cases, but 6 of its 11 are low priority, so the weighting moves the attention to the 3 high-priority checkout cases.

## 5. Assumptions and decisions
| ID | Assumption / decision |
|---|---|
| A1 | The data dictionary gives no units or allowed-value lists, so allowed values are taken from the values observed in the file. |
| A2 | `case_id` is text in the format `CASE-####` and must be unique (dictionary: "preserve as text"). |
| A3 | No cell is empty in the supplied file. Missing values are never imputed; a missing value is treated as a test input, not repaired. |
| A4 | The original file is never modified. All changes go into `output/`. |
| A5 | Priority weights (3/2/1) are my own choice; a different weighting would change tiers. |
| A6 | Feature weights are my own choice: checkout is highest because errors there affect orders and payment. |
| A7 | Reference oracle: *valid record → success*; *invalid identifier → validation error*; *missing required field → validation error*. |
| A8 | *Access denied* needs an authorisation precondition (for example, user not logged in) that is **not present in the data**, so it is never inferred from the input type. |

## 6. Findings: test-data issues (not silently changed)
Comparing each recorded `expected_result` with the reference oracle:

| Status | Count | Meaning | Cases |
|---|---|---|---|
| CONSISTENT | 9 | Matches oracle | 0001, 0004, 0005, 0006, 0008, 0015, 0016, 0023, 0024 |
| CONFLICT | 6 | **Invalid identifier expected to succeed.** Most likely a data error or a missing business rule | 0003, 0011, 0012, 0013, 0020, 0022 |
| NEEDS_PRECONDITION | 7 | *Access denied* with no auth/role information recorded | 0002, 0007, 0009, 0010, 0014, 0017, 0019 |
| AMBIGUOUS | 2 | Valid record expected to give a validation error, with no reason given | 0018, 0021 |

**Decision:** the 15 non-consistent cases are kept as written in the working file and flagged `expectation_check`. They need clarification from the product owner before they can give a reliable pass/fail. CASE-0012 is also Tier A, so it is the most urgent to clarify.
**Questions to raise:** What is the intended behaviour for an invalid identifier? Which role or session state produces *access denied*? Why would a valid record fail validation in catalog?

## 7. Entry and exit criteria
- **Entry:** test data loaded and checked (24 records, unique IDs, no empty cells); the sandbox/mock app available; open data questions (§6) logged.
- **Exit:** all Tier A cases executed with evidence; no open high-severity defect; every non-consistent expectation either clarified or recorded as a known issue.

## 8. Environment and tools
Local only: Python 3 (standard library), `input/` CSV files, the mock checkout described by the data. No network, accounts or production systems.

## 9. Validation evidence
Run `python3 scripts/analyze_and_validate.py`. Results: `output/validation-results.csv`; log: `evidence/validation-log.txt`.

| ID | Test | Expected | Observed | Result |
|---|---|---|---|---|
| T01 | Normal input: CASE-0004 (valid catalog record) | success | success | PASS |
| T02 | Missing input: CASE-0023 with `input` emptied (synthetic) | validation error | validation error (empty field: input) | PASS |
| T03 | Constraint violation: `case_id` = `CASE-12` (synthetic) | validation error | validation error (ID format) | PASS |
| T04 | Expectation check: CASE-0003 (invalid ID expected success) | success | validation error | **FAIL**, recorded as a test-data defect |
| T05 | Duplicate `case_id` detection (synthetic pair) | duplicate flagged | duplicate flagged | PASS |

## 10. Limitations
- There is **no real application** to run, so "observed" results come from a small reference implementation of the validation rules (A7), not from a real app. T01–T03 therefore confirm that the rules and the checking script work; they do not prove the real app behaves this way. Once a build exists, the same cases should be re-run against it.
- The oracle, weights and tiers are my own assumptions (A5–A8) and should be reviewed.
- The data has only 3 input types and 3 result types, so coverage of real retail scenarios (quantities, prices, stock, payment) is limited.
- Fifteen of the 24 expected results cannot be confirmed until the questions in §6 are answered.
