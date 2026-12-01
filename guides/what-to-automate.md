# What to Automate and What Not To

## Automate
- Repeated checks that run every release (smoke and regression)
- Stable, high-risk, high-value flows (login, checkout, core business journeys)
- Data-driven checks with many inputs
- API tests (fast and reliable)
- Cross-browser checks of the same flow
- Regression tests for bugs that were fixed

## Keep manual
- New or rapidly changing features
- Exploratory testing, usability and visual judgement
- One-off checks and rarely used paths
- Complex set-ups that cost more to automate than to test (for example some payment and in-app purchase flows)

## Quick decision table
| Question | Yes -> | No -> |
|---|---|---|
| Will it run many times? | Automate | Manual |
| Is the feature stable? | Automate | Wait or manual |
| Is the result clear (pass/fail)? | Automate | Manual |
| Is it high risk or high value? | Automate first | Lower priority |
| Is the set-up cheap and reliable? | Automate | Manual |

## Test pyramid
Many fast unit tests, a good number of API tests, and fewer UI end-to-end tests.

## Maintaining automation
- Page Object Model so a UI change is fixed in one place
- Keep tests small, independent and clearly named
- Run in CI on every push; review failures the same day
- Track results and remove or fix flaky tests
- Re-evaluate: add coverage for each new feature and fixed bug

## Measuring coverage
Use requirement coverage (traceability matrix), risk coverage (high-risk areas covered), and the share of regression cases automated. Code coverage is a helpful extra, not the goal.
