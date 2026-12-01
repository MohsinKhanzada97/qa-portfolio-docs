# QA Portfolio Docs

A collection of QA documents I use as templates and examples: test plan, test strategy, test cases, bug reports, and checklists for payments, subscriptions and role-based access.

> All examples are **generic**. They use public practice sites ([Sauce Demo](https://www.saucedemo.com)) and Stripe's public **test mode** cards. The vehicle rental cases are a generic example based on common rental features. They contain no data from any employer or real product. Written with Claude's help. I am reviewing and adapting it.

## Contents
| Folder | What is inside |
|---|---|
| `test-plan/` | Test plan and test strategy (Sauce Demo example) |
| `test-cases/` | 118 test cases in CSV (open in Excel / Google Sheets): login, inventory, cart, checkout (including out-of-stock cases), subscriptions/payments, role-based access, mobile in-app purchases, API, and a generic vehicle rental example; plus a guide to test design techniques. The `Automated` column shows which cases are covered by my Playwright framework |
| `bug-reports/` | Bug report template, severity vs priority guide, 3 sample bug reports |
| `checklists/` | Payment testing, subscription billing, mobile in-app purchases (iOS/Android), mobile app, API, web compatibility and accessibility, role-based access, release sign-off |
| `guides/` | Test data and environments, handling flaky tests, what to automate and what not |
| `templates/` | Exploratory testing charter, daily test status report, requirements traceability matrix |

**About the example files:** the API test cases are a generic template for a REST "users" API; adapt endpoints, fields and status codes to the API under test. The empty-cart case (TC-CART-007) depends on the shop's requirement, so check the requirement before treating it as a bug.

## How I use these
1. Read the requirement and write the test plan (scope, risks, entry/exit criteria).
2. Derive test cases using equivalence partitioning, boundary values and decision tables.
3. Run exploratory sessions with a charter, then log bugs with clear steps and evidence.
4. Use the checklists before release and record the QA sign-off.

## Related
- [playwright-saucedemo-framework](https://github.com/MohsinKhanzada97/playwright-saucedemo-framework): automation of the same application.
