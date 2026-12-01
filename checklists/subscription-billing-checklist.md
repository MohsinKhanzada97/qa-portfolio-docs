# Subscription Billing Checklist (generic)

State flow to test: **Trial -> Active -> Past due -> Cancelled / Expired**

**Sign up and billing**
- [ ] Monthly and annual plans show correct price and billing date
- [ ] First invoice is correct (tax, discounts, coupons)
- [ ] Trial period ends and the first charge happens on the right date

**Renewals**
- [ ] Successful renewal extends access and sends a receipt
- [ ] Failed renewal: status becomes Past due, user is notified, retries run on schedule
- [ ] After final failed retry: access is removed and status is Cancelled
- [ ] User updates the card in Past due: payment is retried and access restored

**Changes**
- [ ] Upgrade: prorated charge is correct, new features unlock immediately
- [ ] Downgrade: takes effect at the right time, no wrong refund
- [ ] Add/remove seats: billing adjusts correctly
- [ ] Switch monthly <-> annual: credit and charge are correct

**Cancellation**
- [ ] Cancel at period end: access continues until the end date
- [ ] Cancel immediately: access and refund behave as the policy says
- [ ] Reactivate a cancelled subscription

**Invoices and records**
- [ ] Invoice numbers, amounts, dates and currency are correct
- [ ] Admin portal matches the payment provider's dashboard

**Tip:** use the provider's test clock (for example Stripe test clocks) to simulate time passing instead of waiting.
