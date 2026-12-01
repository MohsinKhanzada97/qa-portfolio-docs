# Test Strategy (example)

A test strategy describes **how** a team approaches testing in general. The test plan describes **what** is tested in one release.

## 1. Principles
- Test early: review requirements before development starts.
- Risk-based: spend most effort on features where failure costs the most (payments, access control, data loss).
- Automate stable, repeated, high-value checks; keep exploratory testing manual.
- Every defect has steps, expected/actual result and evidence.

## 2. Levels of testing
| Level | Owner | Examples |
|---|---|---|
| Unit | Developers | Functions, components |
| API | QA + developers | Status codes, validation, auth (Postman) |
| UI / system | QA | End-to-end user flows |
| Acceptance | Product owner + QA | Demo of new features before release |

## 3. Test design techniques
- **Equivalence partitioning:** group inputs that behave the same, test one from each group.
- **Boundary value analysis:** test at the edges (min, max, just inside, just outside).
- **Decision tables:** combinations of conditions and the expected result.
- **State transition:** how an object moves between states (for example, a subscription: active, past due, cancelled).
- **Error guessing and exploratory testing:** experience-based checks for unusual cases.

## 4. Automation approach
- Tool: Playwright (JavaScript) with the Page Object Model; Postman for APIs.
- Automate: smoke, login, core purchase flow, regression for fixed bugs.
- Do not automate: one-off checks, rapidly changing UI, visual judgement.
- Run in CI on every push; keep tests independent and data-safe.
- Maintain: review failing and flaky tests every sprint, keep locators in page objects.

## 5. Test data
- Use test accounts and test payment cards only; never real customer data.
- Create data per test where possible; clean up or use unique values.

## 6. Defect management
- Log in the team tracker (for example Jira) with severity and priority (see `bug-reports/severity-vs-priority.md`).
- Retest every fix and run related regression.

## 7. Release criteria
No open critical/high defects, high-risk flows tested, regression passed, sign-off checklist completed (see `checklists/release-signoff.md`).
