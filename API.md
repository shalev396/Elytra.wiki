# API

Full spec: [`server/openapi.yaml`](https://github.com/shalev396/Elytra/blob/main/server/openapi.yaml) (OpenAPI 3.0). Use with [Swagger Editor](https://editor.swagger.io), Postman, or [OpenAPI Generator](https://openapi-generator.tech).

## Base URLs

- **Local:** `http://localhost:3000/api`
- **Deployed:** `https://{domain}/api`

## Tags

| Tag      | Description                                                                  |
| -------- | ---------------------------------------------------------------------------- |
| **Auth** | Signup, login, confirm, forgot/reset password, refresh token (public)        |
| **User** | Profile, update, dashboard, test email, delete account (requires Bearer JWT) |
| **Dev**  | Sync DB, reset (dev only; set `enableDevTools: true` in serverless)          |

## Auth

- Auth endpoints are public.
- User endpoints require `Authorization: Bearer <idToken>` (Cognito JWT).
