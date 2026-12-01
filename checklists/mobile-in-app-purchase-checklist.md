# Mobile In-App Purchase (IAP) Testing Checklist (iOS and Android)

> Always test with the **sandbox / test** environments, never real money. Details such as renewal timings and tester setup change; confirm them in the current Apple and Google documentation.

## Set-up
- [ ] **iOS:** sandbox tester account (App Store Connect) and a TestFlight or development build
- [ ] **Android:** license tester accounts and a build installed from a Play testing track (internal/closed)
- [ ] Products are configured in the store: consumable, non-consumable and auto-renewing subscription
- [ ] Prices and product names in the app match the store listing

## Purchase flow
- [ ] Price shown is localised (currency and format) and matches the store sheet
- [ ] Successful purchase: access/features unlock immediately and a receipt/confirmation is shown
- [ ] User cancels the store payment sheet: the app returns safely and nothing is unlocked
- [ ] Payment fails or is declined: clear message and no entitlement
- [ ] App is killed or loses connection during purchase: on relaunch the purchase is completed or restored correctly (no charge without access)
- [ ] No internet: purchase button shows a helpful message
- [ ] Double tap on Buy does not create two purchases
- [ ] **Android:** pending purchases (for example, awaiting payment approval) show the right state until completed

## Restore and multiple devices
- [ ] **Restore Purchases** works on a reinstall and on a second device with the same store account
- [ ] Non-consumable items stay unlocked after reinstall
- [ ] Consumable items are not restored again
- [ ] Switching to a different store account does not give access

## Subscriptions
- [ ] Sandbox renewal runs faster than real time; verify several renewal cycles and the final expiry
- [ ] Renewal extends access and updates the "renews on" date
- [ ] Billing failure or card issue: grace period or lapse is handled as designed
- [ ] User cancels in the store settings: access continues until the end of the paid period
- [ ] Upgrade/downgrade and switching plans behave correctly, including proration
- [ ] Free trial / introductory price: starts, converts to paid, and can't be reused if the rules say so
- [ ] Expired subscription removes access and shows the right upgrade message

## Refunds
- [ ] Refunded purchase removes the entitlement (via store notifications or the next sync)
- [ ] Admin portal and backend show the refunded state

## Backend and security
- [ ] The backend **verifies the receipt / purchase token** with the store (the app alone is not trusted)
- [ ] Server notifications (for example, renewal, cancel, refund events) are received and processed
- [ ] A fake or replayed receipt does not unlock content
- [ ] The same purchase is not credited to two different users
- [ ] Entitlement is the same across the app and the website for the same user (if applicable)

## UX and compliance
- [ ] Subscription terms, price and renewal period are clearly shown before purchase
- [ ] Privacy policy and terms links work; a visible Restore option exists (required by Apple)
- [ ] Works in portrait/landscape, on small and large phones, and with a different device language

## Typical bugs to look for
- Paid but not unlocked after the app was killed
- Access remains after a refund or expiry
- Restore does not work on a new device
- Price shown in the app differs from the store sheet
- Renewal date or status is wrong in the admin portal
