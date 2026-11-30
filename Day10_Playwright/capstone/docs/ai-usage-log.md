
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
