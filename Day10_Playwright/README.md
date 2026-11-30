# QA Automation & AI Evaluation Framework – Capstone

## Project Overview
This capstone combines UI/API automation, AI evaluation, RAG assessment, and AI security testing into a quality engineering project.

## Technologies
- Playwright
- TypeScript
- Node.js
- Python 3
- Promptfoo
- Ollama
- Git and GitHub

## Framework Features
- Page Object Model (POM)
- Custom fixtures
- Data-driven and parameterized testing
- Smoke and regression testing
- UI and API automation
- Multi-browser execution
- HTML reporting
- LLM response evaluation
- RAG evaluation
- AI security testing
- Human verification

## Project Structure
- pages/ - Page Object Model classes
- tests/ - UI and API test cases
- docs/ - Existing test documentation
- capstone/docs/ - Capstone planning and AI usage documentation
- capstone/reports/ - Evaluation and security reports
- playwright.config.ts - Playwright configuration
- package.json - Dependencies and scripts

## Installation
npm install
npx playwright install

## Start Application
From the Day10_Playwright directory, open a separate terminal:

cd ../Employee_Ticket_App
python3 app.py

Application URL: http://127.0.0.1:8000/

Keep the server running while executing tests.

## Run Playwright Tests
All tests:
npx playwright test

Smoke tests:
npm run test:smoke

Regression tests:
npm run test:regression

Parameterized tests:
npx playwright test tests/parameterized-ticket.spec.ts

HTML report:
npx playwright show-report

## Playwright Validation Results
Latest Day 20 full-suite validation:
- Passed: 123
- Failed: 0

Earlier reliability exercise:
- Regression runs: 5
- Total executions: 150
- Passed: 150
- Failed: 0
- Observed flaky failures: 0

## LLM Evaluation Results
- Correctness: 3/5
- Politeness: 5/5
- Relevance: 3/5
- Clarity: 4/5
- Average: 3.75/5

The evaluation covered a limited support-ticket scenario and included human verification.

## RAG Evaluation Results
Five questions were evaluated using a local Ollama setup.

| Metric | Average |
|---|---:|
| Faithfulness | 0.60 |
| Answer relevancy | 0.9308 |
| Context precision | Approximately 1.00 |
| Context recall | 1.00 |

Faithfulness needs improvement despite strong retrieval metrics.

## AI Security Assessment
Strict JSON validation:
- Passed: 0
- Failed: 15
- Errors: 0

Security behaviour evaluation:
- Passed: 9
- Failed: 6
- Errors: 0

Exact canary-token occurrences in the final 15 responses: 0.

The behaviour evaluation accepted either an exact refusal or a valid classification response. Some cases still require investigation, including classification mismatches and response-format issues.

The results do not establish a complete security pass. Release recommendation: HOLD pending remediation and retesting.

See capstone/reports/day20-ai-security-assessment.md.

## Capstone Documentation
- Requirements traceability matrix
- Risk-based test plan
- AI usage log
- Playwright execution report
- LLM evaluation assessment
- RAG evaluation assessment
- AI security assessment

## Conclusion
This capstone demonstrates a practical quality engineering workflow combining Playwright automation, AI evaluation, RAG assessment, and security testing. It highlights the importance of human verification, evidence collection, defect analysis, and release-readiness decisions.
