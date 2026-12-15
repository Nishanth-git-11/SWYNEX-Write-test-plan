# SWYNEX-Write-test-plan

Task 01 – Write test plan (Retail app QA, simulated). **All data is synthetic.**

## Deliverables
| File | Purpose |
|---|---|
| `TEST-PLAN.md` | **The test plan** (scope, risk approach, cases, assumptions, findings, evidence, limitations) |
| `output/working-test-cases.csv` | Working output: the 24 cases plus `risk_score`, `risk_tier`, `oracle_result`, `expectation_check` |
| `output/validation-results.csv` | Completed `validation-template.csv` (T01–T05, expected / observed / pass_fail / evidence) |
| `evidence/validation-log.txt` | Log produced by the script |
| `evidence/script-run-output.png` | Readable image of the script output (rendered from the real run) |
| `scripts/analyze_and_validate.py` | Script that produces the two output CSVs and the log |
| `input/` | Original supplied files, unchanged |

## Workflow (original → output)
`input/practice-data.csv` → `scripts/analyze_and_validate.py` → `output/working-test-cases.csv`, `output/validation-results.csv`, `evidence/validation-log.txt`

## How to reproduce
1. Install Python 3 (tested on 3.12; standard library only).
2. From the repository root: `python3 scripts/analyze_and_validate.py`
3. Compare your output files and log with the ones in this repository.

## Tools
Python 3 and CSV files; no network or external services.

## Key assumptions and limitations
See `TEST-PLAN.md` §5, §6 and §10. In short: no real app exists, so observed results come from a reference rule set; weights and the oracle are my own choices; 15 of 24 expected results are flagged for clarification and were **not** altered.
