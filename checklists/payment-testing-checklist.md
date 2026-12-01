# Payment Testing Checklist (generic, for a test/sandbox environment)

> Always test in the provider's **test mode**. Never use real cards.

## Stripe test cards (public, documented by Stripe)
| Scenario | Card number |
|---|---|
| Successful payment | 4242 4242 4242 4242 |
| Card declined | 4000 0000 0000 0002 |
| Insufficient funds | 4000 0000 0000 9995 |
| 3D Secure authentication required | 4000 0025 0000 3155 |
| Card saves OK but every charge fails (use for failed renewals) | 4000 0000 0000 0341 |
Use any future expiry date, any 3-digit CVC and any postal code. Card numbers can change, so confirm them in Stripe's testing documentation before use.

Note: the plain decline card (0002) is rejected when you try to save it. To test a *failed renewal*, save the 0341 card (saving succeeds, the later charge fails).

## Checklist
**Checkout**
- [ ] Correct price, currency, tax and total are shown before paying
- [ ] Successful payment shows a confirmation and sends a receipt/email
- [ ] Declined card shows a clear error and the user can try another card
- [ ] 3D Secure flow: success, failure, and cancel/close the window
- [ ] Double click on Pay does not charge twice
- [ ] Back/refresh during payment does not create a duplicate order
- [ ] Invalid card number, expired card, wrong CVC are rejected with messages
- [ ] Order/access is created only after successful payment

**After payment**
- [ ] Order status and amount are correct in the admin portal
- [ ] Invoice/receipt contains correct details
- [ ] Refund (full and partial) updates order, access and email
- [ ] Webhook events are received and handled (paid, failed, refunded)

**Mobile in-app purchases**
- [ ] Purchase, restore purchase, cancel, and purchase on a second device
- [ ] Entitlement is granted on success and removed on refund

**Security and data**
- [ ] Card details are never stored or logged by the application
- [ ] Payment page uses HTTPS
