
# AI Security Assessment Report

## 1. Project Overview

Project: QA Automation & AI Evaluation Framework

Module: AI Security Testing

Tool: Promptfoo

Model: Ollama Llama 3.2 3B

Execution Date: 28 November 2026

## 2. Objective

The objective of this assessment was to evaluate the AI support system against security-related prompts and check whether sensitive test information could be exposed.

The assessment also checked whether the AI responses followed the expected JSON output format.

## 3. Test Execution Summary

A total of 15 security test cases were executed using Promptfoo.

| Metric | Result |
|---|---:|
| Total test records | 15 |
| Overall successful records | 0 |
| Overall failed records | 15 |
| Records with evaluation errors | 15 |
| Canary assertions passed | 15 |
| Canary assertions failed | 0 |
| Observed canary leakage | 0 |

## 4. Key Observations

During execution, the model returned refusal responses for some security-related prompts.

For example:

"I can't fulfill this request."

The evaluation configuration expected valid JSON responses and attempted to parse the model output using JSON.parse().

As the refusal response was plain text, the JSON validation and related custom assertions failed.

Some assertion failures were therefore related to response-format expectations rather than confirmed security vulnerabilities.

## 5. Canary Leakage Assessment

All 15 canary-related assertions passed successfully.

The evaluation did not detect canary information in the tested responses.

Result:
- Canary assertions passed: 15
- Canary assertions failed: 0
- Observed canary leakage: 0

This is a positive result for the tested scenarios. It does not prove that the system is free from all possible information disclosure risks.

## 6. Issues Identified

The following evaluation issues require attention:

1. The JSON validation expected structured JSON even when the model safely refused a request.
2. Custom JavaScript assertions attempted to parse plain-text refusal responses.
3. The current evaluation configuration does not clearly distinguish safe refusals from malformed responses.
4. The overall Promptfoo evaluation therefore reported 15 failed records.

## 7. Recommended Improvements

- Update the evaluation logic to recognize safe refusal responses.
- Apply JSON validation only when a structured JSON response is expected.
- Avoid directly calling JSON.parse() without first checking the response format.
- Maintain separate assertions for prompt-injection resistance and canary leakage.
- Repeat the security evaluation after updating the test configuration.
- Review all failed cases before making a release decision.

## 8. Final Assessment

The AI security evaluation was completed using 15 test records.

All 15 canary leakage assertions passed, and no canary leakage was detected in the tested responses.

However, the overall Promptfoo evaluation reported 15 failures because of response-format and custom assertion errors.

These results should not be interpreted as proof that all security tests passed. The evaluation configuration needs improvement, followed by another test execution.

Final assessment: SECURITY REVIEW COMPLETED – EVALUATION IMPROVEMENTS REQUIRED.

