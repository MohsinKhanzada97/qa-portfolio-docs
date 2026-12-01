# Mobile App Testing Checklist (Android and iOS)

**Install and launch**
- [ ] Install, update (over the older version) and uninstall work; data after an update is kept
- [ ] First launch, onboarding and permission requests (notifications, camera, location) explain why they are needed
- [ ] Denying a permission does not crash the app; the user can enable it later in settings

**Interruptions**
- [ ] Incoming call, SMS, alarm or notification while using the app
- [ ] App goes to background and returns; app is killed and reopened
- [ ] Low battery, low storage, battery saver mode

**Network**
- [ ] No internet, slow connection, switching between Wi-Fi and mobile data, airplane mode
- [ ] Clear message and retry; no data loss and no endless spinner

**Devices and display**
- [ ] Different screen sizes and OS versions (oldest supported, latest)
- [ ] Portrait and landscape, small phone, tablet if supported, large font and dark mode
- [ ] Keyboard does not hide input fields; Back button/gesture behaves correctly (Android)

**Functional**
- [ ] Login, logout, session expiry, password reset
- [ ] Forms: validation, keyboard type, autofill, copy/paste
- [ ] Push notifications: received, tapped (opens the right screen), disabled
- [ ] Deep links open the correct screen (also when the app is closed)
- [ ] Payments and in-app purchases (see the in-app purchase checklist)

**Store builds**
- [ ] Test the release build from TestFlight / Play testing track, not only the debug build
- [ ] App name, icon, version number and permissions are correct
- [ ] Privacy policy and terms links work

**Performance and stability**
- [ ] Start-up time, scrolling smoothness, memory/battery use feels normal
- [ ] No crashes or ANRs (app not responding) in the main flows

**Security**
- [ ] Data is not shown in screenshots/app switcher where it should be hidden
- [ ] Session is cleared on logout; sensitive data is not stored in plain text
