# QA Automation & AI Evaluation Framework

## Project Overview
An end-to-end quality engineering capstone combining traditional test automation, AI evaluation, RAG assessment, and AI security testing.

## Project Objectives
- Automate UI and API tests using Playwright and TypeScript.
- Perform smoke and regression testing.
- Evaluate LLM response quality.
- Assess RAG quality using RAGAS.
- Perform AI security testing using Promptfoo and Ollama.
- Maintain reports and evidence with human verification.

## Technologies
- Playwright and TypeScript
- Node.js and Python
- Promptfoo
- Ollama (Llama 3.2)
- RAGAS
- Git and GitHub Actions

## Repository Structure
- `.github/workflows/` - CI workflow
- `Day10_Playwright/` - Playwright automation and capstone documents
- `Employee_Ticket_App/` - Ticket application
- `README.md` - Main project documentation

## Application Setup
Start the application in one terminal:

    cd ~/Desktop/day7-git-practice/Employee_Ticket_App
    python3 app.py

Application URL: http://127.0.0.1:8000/

## Playwright Setup and Execution
In another terminal:

    cd ~/Desktop/day7-git-practice/Day10_Playwright
    npm ci
    npx playwright install
    npx playwright test

View the HTML report:

    npx playwright show-report

## Latest Verified Local Test Result
- Total tests: 123
- Passed: 123
- Failed: 0

This is the recorded local result. It does not independently confirm a successful GitHub Actions run.

## AI Evaluation
The capstone includes:
- LLM evaluation for correctness, politeness, relevance, and clarity.
- RAG evaluation using faithfulness, answer relevancy, context precision, and context recall.
- AI security testing using Promptfoo and Ollama.
- Human review of test results and evaluation findings.

## Documentation and Reports
See `Day10_Playwright/capstone/docs/` and `Day10_Playwright/capstone/reports/` for the test plan, traceability matrix, AI usage log, and assessment reports.

## Known Limitations
- RAG evaluation uses five questions.
- LLM evaluation uses a limited support scenario and manual scoring.
- Security findings are limited to the configured test cases.
- Further testing with larger datasets and scenarios is recommended.

## Human Verification
AI tools supported testing and evaluation. Human verification was used to review results, interpret failures, assess risks, and document limitations. Evaluation scores alone do not prove that an application is defect-free or secure.

## Project Status
Capstone development and validation are in progress.
