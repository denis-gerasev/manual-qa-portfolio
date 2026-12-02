# Login test execution report

**Product:** [Practice Test Automation](https://practicetestautomation.com/practice-test-login/)  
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

TC-LOGIN-003 displayed "Your username is invalid!" when both fields were empty. This meets the expected result, although a required-field message might be clearer. No specific wording was required.

## Conclusion

All planned cases passed in the tested environment. Other environments, security, session management and broader authentication scenarios were not assessed.
