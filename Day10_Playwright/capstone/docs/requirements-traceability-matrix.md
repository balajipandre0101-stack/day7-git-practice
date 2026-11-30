# Requirements Traceability Matrix – Support Ticket Application

## 1. Purpose

This document maps application requirements to identified risks and existing automated test cases to ensure test coverage and traceability.

## 2. Requirements Traceability

| Requirement ID | Requirement | Risk ID | Test Case ID | Test Type | Automation Status |
|---|---|---|---|---|---|
| REQ01 | Users should be able to create tickets with valid details | R04 | TC01 | UI / Smoke | Implemented |
| REQ02 | The application should reject tickets with an empty title | R01 | TC02 | Negative UI | Implemented |
| REQ03 | The application should reject tickets with an empty description | R01 | TC03 | Negative UI | Implemented |
| REQ04 | The application should accept a title containing 100 characters | R01 | TC04 | Boundary UI | Implemented |
| REQ05 | The application should restrict titles to 100 characters | R01 | TC05 | Boundary UI | Implemented |
| REQ06 | Employees should not view another employee's ticket | R02 | TC11 | Access Control UI | Implemented |
| REQ07 | Employees should not change ticket status | R03 | TC15 | Authorization API | Implemented |
| REQ08 | Support staff should be able to change ticket status | R03 | TC16 | Authorization API | Implemented |
| REQ09 | The default ticket category should be Hardware | R04 | TC21 | UI | Implemented |
| REQ10 | The default ticket priority should be Medium | R04 | TC22 | UI | Implemented |
| REQ11 | Successful ticket submission should display a confirmation | R04 | TC23 | UI | Implemented |
| REQ12 | The ticket form should clear after successful submission | R04 | TC24 | UI | Implemented |
| REQ13 | Users should be able to filter tickets by High priority | R05 | TC25 | UI | Implemented |
| REQ14 | Users should be able to filter tickets by Low priority | R05 | TC26 | UI | Implemented |
| REQ15 | Users should be able to filter tickets by Open status | R05 | TC27 | UI | Implemented |
| REQ16 | Ticket count should update after filtering | R05 | TC28 | UI | Implemented |
| REQ17 | Users should be able to view ticket details | R06 | TC29 | UI | Implemented |
| REQ18 | Users should be able to add comments to closed tickets | R07 | TC30 | API | Implemented |
| REQ19 | Users should be able to close the ticket details modal | R06 | TC31 | UI | Implemented |

## 3. Coverage Summary

- Total requirements mapped: 19
- Requirements with existing automated test cases: 19
- UI test scenarios: 16
- API test scenarios: 3

## 4. Traceability Notes

- Each requirement is mapped to an existing automated test case.
- Automation status indicates that the test implementation exists.
- Final execution status must be confirmed through a fresh test run.
- Additional scenarios may be identified during risk and security reviews.

## 5. Conclusion

The traceability matrix provides a connection between application requirements, identified risks and automated test cases. It supports coverage analysis and helps identify missing test scenarios during capstone validation.
