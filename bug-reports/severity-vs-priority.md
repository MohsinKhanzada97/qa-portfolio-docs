# Severity vs Priority

- **Severity** = how badly the defect affects the product (a technical/impact measure, set by QA).
- **Priority** = how soon it should be fixed (a business decision, set with the product owner).

| Severity | Meaning | Example |
|---|---|---|
| Critical | System unusable, data loss, money/security impact | Customers cannot complete payment |
| High | Major feature broken, no workaround | Login fails for some valid users |
| Medium | Feature partly broken, workaround exists | Sorting by name gives wrong order |
| Low | Cosmetic or minor | Typo, small misalignment |

Priority scale: **P1** fix now, **P2** this release, **P3** next release, **P4** when convenient.

| Case | Severity | Priority | Why |
|---|---|---|---|
| Typo in company name on the home page | Low | P2 | Harmless technically, but very visible to the brand |
| Crash in a rarely used admin report | High | P3 | Serious, but few users and a workaround |
| Payment fails for all customers | Critical | P1 | Revenue is blocked, fix immediately |
| Colour slightly off on a settings page | Low | P4 | Fix when convenient |

**If a developer disagrees:** show evidence (steps, screenshots, user or payment impact), agree on severity by impact, and let the product owner decide priority.
