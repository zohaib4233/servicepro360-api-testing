# Bug Reports – ServicePro360 API Testing

**Project:** ServicePro360  
**Tested By:** Zohaib Hassan  
**Tool Used:** Postman  
**Testing Period:** April 22,2026

---

## Summary

No bugs were found during this round of API testing. All 7 endpoints
across the authentication flow, user profile, subscription, and dashboard
modules returned expected status codes and response structures.

This document is maintained as part of the project's quality assurance
record. Any defects discovered in future testing cycles will be logged
below using the standard bug report template.

---

## Bug Report Template (For Future Use)

If a defect is found in future testing, it will be reported in the
following format:

| Field | Details |
|---|---|
| **Bug ID** | BUG-001 |
| **Endpoint** | e.g. POST `/auth/login` |
| **Severity** | Critical / High / Medium / Low |
| **Priority** | High / Medium / Low |
| **Summary** | One-line description of the issue |
| **Preconditions** | What needs to be true before reproducing |
| **Steps to Reproduce** | 1. Send request to... 2. With body... |
| **Expected Result** | What should happen |
| **Actual Result** | What actually happened |
| **Screenshot/Log** | Attach Postman response screenshot if available |
| **Status** | Open / In Progress / Resolved / Closed |

---

## Defect Log

*No defects reported for this testing cycle.*

| Bug ID | Endpoint | Severity | Summary | Status |
|---|---|---|---|---|
| — | — | — | — | — |

---

## Notes

- All APIs validated against expected HTTP status codes
- Token extraction and Bearer auth confirmed working across all
  protected endpoints
- Logout correctly clears the session token from the environment