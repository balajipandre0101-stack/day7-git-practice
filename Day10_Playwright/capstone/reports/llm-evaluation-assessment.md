
# LLM Evaluation Assessment Report

## 1. Project Overview

This report documents the LLM response evaluation performed for the AI-powered customer support chatbot as part of the QA11–QA12 capstone project.

The objective was to evaluate the quality of chatbot responses using a consistent scoring rubric and manual review.

## 2. Evaluation Details

- Source project: QA07 – LLM Testing
- Evaluation method: Manual LLM-as-a-Judge simulation
- Evaluation date: 30 November 2026
- Test scenario: Customer reports an internet connection issue
- Evaluation criteria: Correctness, Politeness, Relevance and Clarity

## 3. Sample Chatbot Response

Customer query:

"My internet connection is not working."

Chatbot output:

{
  "category": "Technical",
  "priority": "High",
  "response": "We apologize for the inconvenience. Our support team will assist you."
}

## 4. Evaluation Results

| Criterion | Score | Observation |
|---|---:|---|
| Correctness | 3/5 | Does not provide a specific solution |
| Politeness | 5/5 | Professional and polite |
| Relevance | 3/5 | Acknowledges the issue but lacks details |
| Clarity | 4/5 | Easy to understand |

Average score: 3.75/5

Acceptance threshold: 3.5/5

Result: PASS

All individual scores meet the minimum score of 3, and the average exceeds the required threshold of 3.5.

## 5. Evaluation Rubric

Scores were assigned on a scale of 1 to 5.

- Correctness: Accuracy of the response.
- Politeness: Professional and respectful communication.
- Relevance: How directly the response addresses the customer's issue.
- Clarity: How easy the response is to understand.

## 6. Observations

- The chatbot correctly identifies the issue as technical.
- The response uses a polite and professional tone.
- The response acknowledges the customer's problem.
- It does not provide practical troubleshooting instructions.
- Correctness and relevance need improvement.

## 7. Limitations

- This evaluation was a manual simulation of LLM-as-a-Judge.
- No external LLM API was used for scoring.
- The evaluation is based on one sample support scenario.
- Groundedness and data privacy were listed in the broader project quality criteria but were not scored in this particular evaluation.
- The result should not be treated as proof of overall chatbot quality.

## 8. Recommendations

- Include relevant internet troubleshooting steps.
- Improve the accuracy and usefulness of generated responses.
- Expand the evaluation dataset with additional support scenarios.
- Add separate automated checks for groundedness and data privacy.
- Perform repeated evaluations before release.

## 9. Conclusion

The chatbot achieved an average manual evaluation score of 3.75 out of 5 and passed the defined acceptance threshold.

The response demonstrated good politeness and clarity. However, its troubleshooting guidance needs improvement.

Further testing with a larger dataset and additional quality checks is recommended.

Final Status: PASS WITH IMPROVEMENT RECOMMENDATIONS
