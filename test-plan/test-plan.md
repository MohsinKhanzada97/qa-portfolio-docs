# Test Plan: Sauce Demo Web Shop (example)

| Item | Detail |
|---|---|
| Application | Sauce Demo (https://www.saucedemo.com), a public practice shop |
| Version | Live public site |
| Author | Muhammad Mohsin |
| Purpose | Example of a test plan for a small e-commerce flow |

## 1. Objective
Confirm that a customer can log in, browse products, manage a cart and complete checkout, and that invalid input is handled with clear messages.

## 2. Scope
**In scope**
- Login and logout (valid, invalid, locked-out user, empty fields)
- Product list: display, sorting
- Cart: add, remove, badge count
- Checkout: customer information, order summary, order completion

**Out of scope**
- Real payment processing (the site has no real payment)
- Performance and load testing
- Security penetration testing

## 3. Test types
Functional, negative/validation, regression (automated), cross-browser (Chromium, Firefox), basic usability.

## 4. Test approach
- Manual test cases for each feature (see `test-cases/`).
- Automated regression with Playwright for stable flows.
- One exploratory session per release using a charter (see `templates/`).

## 5. Test environment
| Item | Detail |
|---|---|
| Browsers | Chrome, Firefox (latest) |
| Devices | Desktop; one mobile viewport check |
| Test data | Public demo users, test checkout details |

## 6. Entry criteria
- Build is deployed and reachable
- Requirements/acceptance criteria are available
- Test data and accounts are ready

## 7. Exit criteria
- 100% of critical and high priority test cases executed
- No open critical or high severity defects
- Medium/low defects reviewed and accepted by the product owner
- QA sign-off recorded

## 8. Risks and mitigations
| Risk | Impact | Mitigation |
|---|---|---|
| Requirements change late | Rework of test cases | Review changes in sprint planning; update risk-based priorities |
| Shared/public test site is unstable | False failures | Retry once, confirm manually before logging a bug |
| Limited time before release | Reduced coverage | Run smoke and high-risk flows first (login, checkout) |

## 9. Deliverables
Test plan, test cases, bug reports, daily status report, release sign-off.

## 10. Roles
| Role | Responsibility |
|---|---|
| QA | Plan, design, execute tests, report bugs, sign off |
| Developer | Fix defects, support reproduction |
| Product owner | Clarify requirements, accept known issues |
