# Testing (Backend)

Postman API tests. Full details: [`postman/README.md`](https://github.com/shalev396/Elytra/blob/main/postman/README.md).

## Import

1. **Collection:** `postman/collections/Elytra API` (V3 folder)
2. **Environments:** `postman/environments/Elytra Local.environment.yaml`, `Elytra QA.environment.yaml`

## Run

From `server/`:

```bash
npm run test:local   # http://localhost:3000/api
npm run test:qa      # QA baseUrl from Elytra QA.environment.yaml
```

Set `baseUrl` in each environment (Local: `http://localhost:3000/api`, QA: `https://qa.yourdomain.com/api`).

## Collection Structure

| Section   | Requests | Content                                                        |
| --------- | -------- | -------------------------------------------------------------- |
| Setup     | 9        | Reset DB, create temp email (Mail.tm), signup, confirm, login  |
| Auth      | 27       | Login, Signup, Confirm, Token Refresh, Forgot/Reset Password   |
| User      | 12       | Get Me, Update Me, Send Test Email, Export Me, Delete Account  |
| Dashboard | 2        | GET /user/dashboard                                            |
| Flows     | 21       | Signup, Login+Refresh, Forgot Password, Export, Delete Account |

**Total:** 62 requests. Tokens are set automatically by Login/Setup flows.
