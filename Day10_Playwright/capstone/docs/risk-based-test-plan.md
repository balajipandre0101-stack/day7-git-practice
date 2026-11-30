cat > docs/risk-based-test-plan.md <<'EOF'
# Risk-Based Test Plan – Support Ticket Application

## 1. Project Overview

The project uses Playwright, TypeScript and Node.js to perform UI and API automation testing of the Support Ticket Application.

## 2. Test Objectives

- Validate ticket creation and submission.
- Verify input validation and boundary conditions.
- Test ticket filtering and ticket details.
- Verify role-based access control.
- Validate ticket status management and comments.
- Verify API responses and error handling.
- Identify reliability issues through repeated regression execution.

## 3. Test Scope

### In Scope
- UI functional testing
- API testing
- Positive and negative testing
- Boundary value testing
- Role-based access testing
- Parameterized testing
- Smoke and regression testing
- Cross-browser execution
- HTML test reporting

### Out of Scope
- Production environment testing
- Load and stress testing
- Real-world penetration testing
- Database performance testing

## 4. Risk Assessment

| Risk ID | Risk Description | Impact | Priority |
|---|---|---|---|
| R01 | Invalid ticket details may be accepted | High | High |
| R02 | Unauthorized employees may access other tickets | High | High |
| R03 | Unauthorized users may change ticket status | High | High |
| R04 | Ticket creation or submission may fail | High | High |
| R05 | Ticket filters may display incorrect results | Medium | Medium |
| R06 | Ticket details may not display correctly | Medium | Medium |
| R07 | Comments may not be saved correctly | Medium | Medium |
| R08 | UI tests may become flaky | Medium | Medium |
| R09 | API may return incorrect responses | High | High |

## 5. Test Scenario Traceability

| Test Case ID | Test Scenario | Related Risk | Test Type |
|---|---|---|---|
| TC01 | Create ticket with valid details | R04 | Smoke / UI |
| TC02 | Create ticket with empty title | R01 | Negative / UI |
| TC03 | Create ticket with empty description | R01 | Negative / UI |
| TC04 | Create ticket with 100-character title | R01 | Boundary / UI |
| TC05 | Verify title cannot exceed 100 characters | R01 | Boundary / UI |
| TC11 | Employee cannot view another employee ticket | R02 | Security / UI |
| TC15 | Employee cannot change ticket status | R03 | Security / API |
| TC16 | Support staff can change ticket status | R03 | Smoke / API |
| TC21 | Verify default ticket category | R04 | UI |
| TC22 | Verify default ticket priority | R04 | UI |
| TC23 | Verify successful submission message | R04 | UI |
| TC24 | Verify form clears after submission | R04 | UI |
| TC25 | Filter tickets by High priority | R05 | UI |
| TC26 | Filter tickets by Low priority | R05 | UI |
| TC27 | Filter tickets by Open status | R05 | UI |
| TC28 | Verify ticket count after filtering | R05 | UI |
| TC29 | Verify ticket details in modal | R06 | UI |
| TC30 | Add comment to a closed ticket | R07 | API |
| TC31 | Verify ticket details modal closes | R06 | UI |

## 6. Entry Criteria

- Application is available.
- Required dependencies are installed.
- Playwright browsers are installed.
- Test environment is accessible.
- Test scripts are available.

## 7. Exit Criteria

- Planned test cases have been executed.
- Critical defects are resolved or have an agreed action plan.
- Test execution results are reviewed.
- HTML report is generated.
- Test evidence is saved.

## 8. Known Limitations

- Current test coverage is based on the existing automated scenarios.
- API tests use fixed ticket IDs in some scenarios.
- Load and stress testing are not included.
- Security testing is limited to the implemented authorization scenarios.

## 9. Test Tools

- Playwright
- TypeScript
- Node.js
- HTML Reporter
- Git

## 10. Conclusion

This risk-based test plan identifies important functional, validation, authorization and reliability risks in the Support Ticket Application. Existing UI and API automation scenarios are mapped to the identified risks to support traceability and regression testing.
EOF
