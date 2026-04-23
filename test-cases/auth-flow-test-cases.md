# Test Cases – ServicePro360 Auth Flow

**Project:** ServicePro360  
**Tested By:** [Your Name]  
**Tool Used:** Postman  
**Status:** All Passed ✅

---

## TC-001 – User Registration

| Field | Details |
|---|---|
| **Endpoint** | POST `/auth/register` |
| **Test Objective** | Verify that a new user can register with valid credentials |
| **Preconditions** | Email must not already exist in the system |
| **Test Data** | `email: testuser@example.com`, `password: Test@12345` |
| **Expected Result** | API returns `201` or `200` with a success message |
| **Actual Result** | Returned `201` with success response |
| **Status** | ✅ Pass |

---

## TC-002 – Email Verification

| Field | Details |
|---|---|
| **Endpoint** | POST `/auth/verify` |
| **Test Objective** | Verify that a user can verify their account using the code sent to their email |
| **Preconditions** | User must be registered; verification code must be received |
| **Test Data** | `email: testuser@example.com`, `code: 990476` |
| **Expected Result** | API returns `201` or `202` confirming verification |
| **Actual Result** | Returned `201` with verified status |
| **Status** | ✅ Pass |

---

## TC-003 – User Login

| Field | Details |
|---|---|
| **Endpoint** | POST `/auth/login` |
| **Test Objective** | Verify that a verified user can log in and receive an access token |
| **Preconditions** | User must be registered and verified |
| **Test Data** | `email: testuser@example.com`, `password: Test@12345` |
| **Expected Result** | API returns `201` or `202` with a valid `accessToken` in the response body |
| **Actual Result** | Returned `201` with `accessToken` successfully extracted and stored |
| **Status** | ✅ Pass |

---

## TC-004 – Get Authenticated User Profile

| Field | Details |
|---|---|
| **Endpoint** | GET `/user/me` |
| **Test Objective** | Verify that an authenticated user can fetch their own profile data |
| **Preconditions** | User must be logged in; `accessToken` must be set in the environment |
| **Test Data** | Bearer token passed via Authorization header |
| **Expected Result** | API returns `200` with the logged-in user's profile information |
| **Actual Result** | Returned `200` with correct user data |
| **Status** | ✅ Pass |

---

## TC-005 – Subscription Status

| Field | Details |
|---|---|
| **Endpoint** | GET `/subscription/status` |
| **Test Objective** | Verify that the subscription status endpoint returns the correct data for an authenticated user |
| **Preconditions** | User must be logged in with a valid token |
| **Test Data** | Bearer token passed via Authorization header |
| **Expected Result** | API returns `200` with subscription details |
| **Actual Result** | Returned `200` with expected response |
| **Status** | ✅ Pass |

---

## TC-006 – Dashboard Stats

| Field | Details |
|---|---|
| **Endpoint** | GET `/dashboard/stats` |
| **Test Objective** | Verify that the dashboard stats endpoint returns valid data for an authenticated user |
| **Preconditions** | User must be logged in with a valid token |
| **Test Data** | Bearer token passed via Authorization header |
| **Expected Result** | API returns `200` with dashboard statistics |
| **Actual Result** | Returned `200` with expected response |
| **Status** | ✅ Pass |

---

## TC-007 – User Logout

| Field | Details |
|---|---|
| **Endpoint** | POST `/auth/logout` |
| **Test Objective** | Verify that a logged-in user can log out and the session token is invalidated |
| **Preconditions** | User must be logged in with a valid token |
| **Test Data** | Bearer token passed via Authorization header |
| **Expected Result** | API returns success response; `accessToken` cleared from environment |
| **Actual Result** | Returned success response; token successfully removed from environment |
| **Status** | ✅ Pass |

---

## Summary

| Total Test Cases | Passed | Failed | Blocked |
|---|---|---|---|
| 7 | 7 | 0 | 0 |

All endpoints responded as expected. Authentication flow works correctly
end-to-end — from registration through to logout.