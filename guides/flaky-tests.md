# Handling Flaky Tests

A **flaky test** passes and fails on the same code without any change.

## Common causes and fixes
| Cause | Sign | Fix |
|---|---|---|
| Timing / waiting | Fails when the page is slow | Use the tool's automatic waiting and web-first assertions (for example Playwright `expect(locator).toBeVisible()`), never fixed sleeps |
| Test data shared between tests | Fails when run in parallel or in a different order | Give each test its own data; make tests independent |
| Unstable locators | Fails after small UI changes | Use stable attributes (for example `data-test`) and keep locators in page objects |
| Environment/network | Random timeouts, DNS errors | Retry once on CI, check the environment health, avoid depending on slow third parties |
| Test order dependency | Passes alone, fails in a suite | Remove hidden dependencies; reset state before each test |
| Animations / pop-ups | Click is blocked | Wait for the element to be actionable, handle or disable the pop-up in the test |
| Real bug (race condition) | Fails only sometimes in the application | Reproduce manually, collect logs, report as a bug |

## Steps to investigate
1. Re-run the test several times and note how often it fails.
2. Read the trace, screenshot and video of a failed run.
3. Check whether it fails alone, in parallel, only on one browser or only on CI.
4. Find the cause (table above) and fix it.
5. If it cannot be fixed quickly: mark it as known flaky, move it out of the blocking run and create a ticket. Do not ignore it.

## Rules of thumb
- Retries are a safety net, not a fix.
- A test that people stop trusting is worse than no test.
- Review failing and flaky tests every sprint.
