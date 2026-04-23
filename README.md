# ServicePro360 – API Test Collection

This repo contains a Postman collection I put together to test the core authentication and user-facing endpoints of the ServicePro360 backend. The goal was to validate that the auth flow works end-to-end—from registration all the way through to logout—and that protected routes behave correctly with and without a valid token.

---

## What's in the Collection

The collection covers 7 endpoints across three functional areas:

### Auth Flow
| Request | Method | Endpoint |
|---|---|---|
| signup | POST | `/auth/register` |
| verify | POST | `/auth/verify` |
| Login | POST | `/auth/login` |
| Logout | POST | `/auth/logout` |

### User
| Request | Method | Endpoint |
|---|---|---|
| me | GET | `/user/me` |

### App Features
| Request | Method | Endpoint |
|---|---|---|
| status | GET | `/subscription/status` |
| stats | GET | `/dashboard/stats` |

---

## How Auth is Handled

One thing worth calling out: the collection uses Bearer token authentication at the collection level, pulling from an environment variable called `{{accessToken}}`. The Login request automatically captures the token from the response and saves it—so once you log in, all subsequent requests in the same session are authenticated automatically. No manual copy-pasting tokens between requests.

The login test script handles a few different response shapes:
```js
const token =
  res.accessToken ||
  res.token ||
  res.data?.accessToken ||
  res.data?.token;
```
This makes it flexible enough to work even if the API response structure changes slightly.

---

## Test Assertions

Each request has at least one test assertion. Here's a quick summary of what's being checked:

- **signup** – Visualizes the raw response with status code for manual review
- **verify** – Asserts response is `201` or `202`
- **Login** – Asserts `201` or `202`; extracts and stores the access token
- **me** – Asserts `200`
- **status** – Asserts `200`
- **stats** – Asserts `200`
- **Logout** – Clears the `accessToken` env variable; checks for a success message in the response body

---

## Setup

### Prerequisites
- [Postman](https://www.postman.com/downloads/) (desktop or web)
- A running instance of the ServicePro360 API

### Importing the Collection

1. Open Postman
2. Click **Import** (top left)
3. Drag in `servicepro360_postman_collection.json` or browse to it
4. Done — the collection shows up in your sidebar

### Environment Variables

You'll need to set up a Postman environment with at least one variable:

| Variable | Description |
|---|---|
| `url` | Base URL of your API (e.g. `http://localhost:3000`) |
| `accessToken` | Auto-populated after login — you can leave this blank initially |

To create an environment: go to **Environments → Add**, add your `url`, and select it from the environment dropdown before running requests.

---

## Running the Collection

The requests are designed to be run in order — register first, verify the account, then log in. After that, the token is set and you can hit any of the authenticated endpoints (`/user/me`, `/subscription/status`, `/dashboard/stats`) in any order.

If you want to run the full flow in one shot, use the **Collection Runner** (the ▶ icon next to the collection name). It'll execute everything top to bottom.

---

## Notes

- The signup request uses a visualizer to render the response inline — useful for quickly scanning what the API returns without reading raw JSON
- The logout request clears the token from the environment automatically, which is a nice touch for keeping test sessions clean
- Error handling for missing tokens isn't explicitly tested here yet — that'd be a natural next step