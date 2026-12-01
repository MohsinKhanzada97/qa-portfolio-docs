# Test Data and Environments

## Creating test data
| Method | When to use |
|---|---|
| Manual (UI) | A few records for exploratory testing |
| API calls in test set-up | Fast, repeatable data for automation (create the user, then test) |
| Database seed scripts (SQL) | A known starting state for a test environment |
| Data generators (for example Faker libraries) | Realistic random names, emails, addresses |
| Fixed test accounts | Roles and permissions; keep them documented |

**Good habits:** unique values per run (timestamp in the email), independent tests (each creates what it needs), clean up or reset afterwards, never use real customer data.

## Large volumes of test data
- Bulk scripts that insert many rows (SQL or a script calling the API)
- CSV/Excel import features to load data quickly
- A masked (anonymised) copy of production data when real-looking volume is needed: personal data must be removed or scrambled first
- Check indexes, pagination and report speed with the larger data set

## Making the test environment match production
- Same versions of the application, database, operating system and third-party libraries
- Same configuration, kept in environment variables/config files, not hard-coded
- Same integrations in sandbox mode: payment provider test mode, email in a safe inbox, SMS/push in test mode
- Similar data shape and size (masked copy or generated data)
- Same security rules and roles
- Document unavoidable differences (smaller servers, mocked services) and consider them when judging results
- After release: a smoke test in production with a harmless account

## Managing environments
- Typical stages: development, test/QA, staging (closest to production), production
- Know which build is deployed (version number visible in the app or footer)
- Reset or refresh test data regularly; coordinate with developers before deployments to QA
- Keep a short environment note: URL, build, test accounts, known limits
