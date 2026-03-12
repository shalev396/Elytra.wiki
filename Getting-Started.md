# Getting Started

## 1. Clone

```bash
git clone https://github.com/shalev396/Elytra.git
cd Elytra
```

Or use **Use this template** on GitHub.

## 2. Change URLs & Branding

See [Configuration](Configuration) for the full list. Key files:

- `client/src/data/app.ts` — baseUrl, contactEmail, etc.
- `postman/environments/Elytra QA.environment.yaml` — baseUrl
- `server/openapi.yaml` — servers domain
- `client/conftest.py` — QA URL comment (tests use env vars)

## 3. Environment Variables

```bash
cp server/.env.example server/.env.dev
```

Copy to `.env.qa` and `.env.prod` for other stages. Full list: [Configuration](Configuration). Cognito values come from AWS Console after first deploy.

## 4. Run Locally

**Backend** (port 3000):

```bash
cd server && npm install && npm run dev
```

**Frontend** (port 5173):

```bash
cd client && npm install && npm run dev
```

## 5. Deploy

```bash
cd server
npm run deploy:dev   # or deploy:qa, deploy:prod
```

## 6. CICD

Push to `dev` / `qa` / `main` triggers deploy. One-time setup: [CICD-Setup](CICD-Setup).
