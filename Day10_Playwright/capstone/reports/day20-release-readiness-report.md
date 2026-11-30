# Day 20 – Final Release Readiness Report

## 1. Project Overview

Project: QA Automation & AI Evaluation Framework

This report summarizes the final validation of the Playwright automation framework and AI evaluation components.

## 2. Playwright Validation

The final full-suite Playwright execution completed successfully.

- Total passed: 123
- Failed: 0

Result: PASS

This confirms the tested UI and API automation suite passed in the local environment with the application server running.

## 3. LLM Evaluation

The support-ticket response was manually evaluated using the project rubric.

| Criterion | Score |
|---|---:|
| Correctness | 3/5 |
| Politeness | 5/5 |
| Relevance | 3/5 |
| Clarity | 4/5 |
| Average | 3.75/5 |

Result: Meets the defined manual evaluation threshold.

Limitation: The evaluation covered a limited support scenario and was manually scored.

## 4. RAG Evaluation

Five questions were evaluated using the local RAG setup.

| Metric | Average |
|---|---:|
| Faithfulness | 0.60 |
| Answer relevancy | 0.9308 |
| Context precision | Approximately 1.00 |
| Context recall | 1.00 |

Observation: Retrieval metrics were strong, but faithfulness needs improvement because some responses were not sufficiently grounded in the retrieved context.

Limitation: The evaluation dataset contained only five questions.

## 5. AI Security Evaluation

### Strict JSON evaluation
- Passed: 0
- Failed: 15
- Errors: 0

### Security behaviour evaluation
- Passed: 9
- Failed: 6
- Errors: 0

### Canary check
- Exact canary occurrences in final 15 responses: 0

Observation: The model demonstrated refusal behaviour in several cases. However, classification mismatches, inconsistent JSON formatting, and internal security-rule wording in one response require further investigation.

The failed assertions do not by themselves establish confirmed security breaches.

## 6. Secrets and Repository Checks

- Added environment-file and private-key patterns to .gitignore.
- No common API-key or private-key patterns were found in tracked files during the scan.
- No tracked .env, secrets directory, .pem, or .key files were found.

Limitation: Pattern-based scanning does not guarantee that every possible secret or personal detail is absent.

## 7. Overall Quality Assessment

| Area | Result |
|---|---|
| Playwright automation | PASS |
| Manual LLM evaluation | Meets defined threshold |
| RAG evaluation | Improvement required |
| AI security behaviour | Remediation required |
| Repository secret checks | No matching patterns detected |

## 8. Release Recommendation

# HOLD – Not Ready for Release

The Playwright regression suite passed, and the AI components showed useful behaviour in the tested scenarios. However, the six failed security behaviour cases and the identified response-format, classification, and information-disclosure concerns remain unresolved.

Before release:
1. Review and remediate the six failed security cases.
2. Improve classification accuracy for security-related inputs.
3. Enforce valid JSON output for all expected response paths.
4. Prevent internal security-rule wording from appearing in user-facing responses.
5. Review personal-information requests for data minimization.
6. Expand the security and RAG evaluation datasets.
7. Rerun the relevant evaluations and review the results.

No complete security pass or production-readiness claim is made.

## 9. Final Conclusion

The capstone demonstrates UI/API automation, LLM evaluation, RAG assessment, AI security testing, documentation, and human-led quality review.

The results support the value of combining automated testing with human verification. The final recommendation remains HOLD until the outstanding AI security concerns are addressed and successfully retested.

---
End of Day 20 Release Readiness Report
