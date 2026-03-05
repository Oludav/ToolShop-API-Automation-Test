# Practice Software Testing – API Test Automation

Postman test collection for the [Toolshop API](https://api.practicesoftwaretesting.com/api/documentation) covering the full user authentication flow.

---

## What's Tested

| # | Flow | Endpoint |
|---|------|----------|
| 1 | Register New User | `POST /users/register` |
| 2 | Login | `POST /users/login` |
| 3 | Change Password | `POST /users/change-password` |
| 4 | Forgot Password | `POST /users/forgot-password` |
| 5 | Logout | `GET /users/logout` |

Each request includes positive and negative test cases with validations for status codes, response time, response body, and security.

---

## Prerequisites

- [Postman](https://www.postman.com/downloads/)
- [Newman](https://www.npmjs.com/package/newman) — `npm install -g newman`

---

## How to Run

**In Postman:**
1. Import `ToolShop.postman_collection.json`
2. Import `ToolShop.postman_environment.json`
3. Select the environment, then click **Run collection**

**Via CLI (Newman):**
```bash
newman run PracticeSoftwareTesting.postman_collection.json \
  -e PracticeSoftwareTesting.postman_environment.json
```

---

## Notes

- A unique email is auto-generated on each run to avoid duplicate registration errors.
- The `access_token` from login is automatically passed to all authenticated requests.
- Run requests **in order** — each flow depends on the one before it.
