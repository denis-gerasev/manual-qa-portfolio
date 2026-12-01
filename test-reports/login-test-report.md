# Login test execution report

**Application:** [Practice Test Automation](https://practicetestautomation.com/practice-test-login/)  
**Test suite:** [Login and logout](../test-cases/login.md)  
**Execution date:** 2026-12-01  
**Environment:** Debian, Google Chrome 158.0.8127.88

## Scope

Manual functional testing of login and logout, including valid credentials, incorrect credentials and empty inputs.

## Execution results

| Status | Count |
| --- | ---: |
| Total | 5 |
| Passed | 5 |
| Failed | 0 |
| Blocked | 0 |
| Not run | 0 |

| Test case | Result |
| --- | --- |
| TC-LOGIN-001 — Valid credentials | Passed |
| TC-LOGIN-002 — Incorrect password | Passed |
| TC-LOGIN-003 — Empty fields | Passed |
| TC-LOGIN-004 — Incorrect username | Passed |
| TC-LOGIN-005 — Logout | Passed |

## Defects and observations

No failures against the defined expected results were reported. In TC-LOGIN-003, submitting both fields empty displayed `Your username is invalid!`. The test passed because login was rejected and an error was displayed. A required-field message might be clearer, but no requirement for specific wording was established.

## Conclusion

All five planned cases passed (100% pass rate) in the tested environment. Results apply only to the defined suite; other environments, security, session management and broader authentication scenarios were not assessed.
