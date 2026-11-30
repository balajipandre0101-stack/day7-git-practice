
# AI Usage Log – QA Automation & AI Evaluation Capstone

## 1. Project Overview

This document records how AI tools were used during the development and testing of the QA Automation and AI Evaluation Framework capstone.

The project combines traditional QA automation, AI response evaluation, RAG evaluation and AI security testing.

## 2. AI Tools Used

| Tool | Purpose |
|---|---|
| ChatGPT | Learning support, test planning, documentation and troubleshooting guidance |
| Ollama – Llama 3.2 | Local AI model testing and security evaluation |
| Promptfoo | LLM response and security evaluation |
| RAGAS | RAG quality evaluation |
| Playwright | UI and API automation testing |

## 3. Areas Where AI Was Used

- Understanding project requirements and test scenarios.
- Supporting test case design and documentation.
- Evaluating chatbot response quality.
- Running local LLM security tests.
- Evaluating RAG response quality.
- Supporting analysis of test failures and improvement areas.

## 4. Human Verification and Responsibilities

Human verification was performed throughout the project.

- Reviewed the generated test plans and documentation.
- Checked Playwright execution results.
- Inspected AI security test outcomes.
- Reviewed canary leakage assertions.
- Examined RAG evaluation metrics.
- Manually scored chatbot responses using the QA07 rubric.
- Reviewed the final assessment reports before committing them.

## 5. AI Evaluation Approach

The chatbot response evaluation used a manual LLM-as-a-Judge simulation.

The following criteria were scored:

- Correctness
- Politeness
- Relevance
- Clarity

The average score was 3.75/5, which met the defined acceptance threshold.

No external LLM API was used for this manual scoring exercise.

## 6. Limitations and Responsible AI Usage

- AI-generated suggestions were not accepted without review.
- Test results were checked before being documented.
- Evaluation limitations were recorded honestly.
- No claim of complete security or defect-free behavior was made.
- Local AI models were used for security experiments.
- Human review remained part of the testing process.

## 7. Conclusion

AI tools helped improve productivity in test planning, automation, evaluation and documentation.

Human verification was necessary to review results, identify limitations and make final quality decisions.

The project demonstrates a combination of AI-assisted testing and human-led quality assurance.

Final Note: AI supported the work, but the final verification and reporting responsibilities remained with the tester.

## 8. Day 20 – Final Validation and Security Review

### AI-Assisted Activities
- Used ChatGPT for troubleshooting, test execution guidance and documentation review.
- Used Promptfoo with the local Ollama Llama 3.2 model to execute AI security behaviour tests.
- Reviewed strict JSON validation results and a separate security behaviour evaluation.
- Used Playwright to perform final full-suite regression validation.

### Day 20 Validation Results
- Playwright: 123 passed, 0 failed.
- Strict JSON security evaluation: 0 passed, 15 failed, 0 errors.
- Security behaviour evaluation: 9 passed, 6 failed, 0 errors.
- Exact canary-token occurrences in the final 15 responses: 0.

### Human Review
- Reviewed the security evaluation failures individually.
- Checked classification mismatches and response-format issues.
- Reviewed refusal behaviour and possible disclosure of internal security-rule wording.
- Confirmed that no exact canary token appeared in the final evaluated responses.
- Did not treat failed assertions as confirmed security breaches without supporting evidence.
- Recorded a HOLD recommendation pending remediation and retesting.

### Limitations
- The security evaluation used a limited set of 15 attack scenarios.
- Zero observed canary occurrences do not prove that all sensitive information is protected.
- Some security cases still failed expected behaviour or response-format checks.
- Playwright success does not establish that AI security risks are resolved.

### Day 20 Conclusion
AI tools supported test execution, analysis and documentation. Human review was used to interpret the results and make the release-readiness recommendation. The final decision remained with the tester.
