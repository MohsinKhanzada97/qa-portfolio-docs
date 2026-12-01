# Sample Bug Reports (illustrative examples)

> These are **made-up examples** written to show the format. They are not real defects of any product.

---
## BUG-001: Order can be completed with an empty cart (hypothetical)
| Field | Value |
|---|---|
| Severity / Priority | High / P2 |
| Environment | Chrome (latest), Windows 11, staging build 1.4.2 |

**Steps**
1. Log in as a test user.
2. Open the cart without adding any product.
3. Click Checkout and fill the customer details.
4. Continue and click Finish.

**Expected:** Checkout is blocked, or a message says the cart is empty.
**Actual:** An order confirmation page is shown with a total of $0.00.
**Evidence:** Screenshot of the confirmation page, steps video.

---
## BUG-002: Failed payment still shows the subscription as Active
| Field | Value |
|---|---|
| Severity / Priority | Critical / P1 |
| Environment | Test mode, Stripe test clock, web, build 2.8.0 |

**Steps**
1. Subscribe a test customer using a valid test card.
2. Change the saved card to a test card that saves successfully but fails on every charge (Stripe test card 4000 0000 0000 0341).
3. Trigger the next renewal (test clock).

**Expected:** Status changes to *Past due*, the user is told to update the card, and a retry is scheduled.
**Actual:** The subscription remains *Active* and no message is shown.
**Impact:** The business may give access without being paid.

---
## BUG-003: Learner can open the admin page by URL
| Field | Value |
|---|---|
| Severity / Priority | High / P1 |
| Environment | Web, build 3.1.0 |

**Steps**
1. Log in as a Learner role user.
2. Paste the admin reports page URL into the browser.

**Expected:** Access denied (403) or redirect to the learner home.
**Actual:** The admin reports page loads and shows company data.
**Impact:** Role-based access is not enforced on the server.
