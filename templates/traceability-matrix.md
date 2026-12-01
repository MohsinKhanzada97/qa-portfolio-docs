# Requirements Traceability Matrix (RTM) - example

> Illustration only: the results below are sample values to show the format, not a record of a real test run.

Purpose: show that every requirement has test coverage, and that every defect can be traced back to a requirement.

| Req ID | Requirement | Test case IDs | Result | Linked bugs |
|---|---|---|---|---|
| REQ-01 | A registered user can log in with valid credentials | TC-LOGIN-001 | Pass (sample) | - |
| REQ-02 | A locked-out user cannot log in and sees a message | TC-LOGIN-002 | Pass (sample) | - |
| REQ-03 | Invalid or missing credentials show a clear error | TC-LOGIN-003, 004, 005 | Pass (sample) | - |
| REQ-04 | A user can add and remove products in the cart | TC-CART-001, 002, 003, 004 | Pass (sample) | - |
| REQ-05 | Checkout is blocked without required customer details | TC-CHK-002, 003, 004 | Pass (sample) | - |
| REQ-06 | A user can complete an order | TC-CHK-001, 005, 006 | Pass (sample) | - |
| REQ-07 | Checkout with an empty cart is not allowed | TC-CART-007 | Fail (sample) | BUG-001 |

## How to use it
1. List requirements (or user stories) with IDs.
2. Link each to the test cases that cover it. A requirement with no test case is a **coverage gap**.
3. Update results after each test run and link bugs.
4. Use it to answer "Are we ready to release?" and "What does this change affect?"

Note: the Fail row and BUG-001 are made-up illustrations of how a failed requirement is traced to a bug.
