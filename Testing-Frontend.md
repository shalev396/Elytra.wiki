# Testing (Frontend)

Playwright + Python E2E tests. Full details: [`client/tests/README.md`](https://github.com/shalev396/Elytra/blob/main/client/tests/README.md).

## Setup

```bash
cd client
npm run test:install
```

Creates `.venv`, installs deps, Playwright Chromium.

## Run

**Before each run** — start server and client:

```bash
# Terminal 1
cd server && npm run dev

# Terminal 2
cd client && npm run dev
```

**Run tests** (from `client/`):

```bash
npm run test         # Local (localhost:5173, localhost:3000/api)
npm run test:qa      # QA (set BASE_URL, API_BASE_URL)
```

## Categories

| Category      | What it tests                                                |
| ------------- | ------------------------------------------------------------ |
| Smoke         | Page loads, critical elements                                |
| Accessibility | axe-core, labels, heading hierarchy                          |
| Visual        | Screenshot baselines                                         |
| Responsive    | 7 viewports (320→2560)                                       |
| Security      | Protected-route redirects, token leakage                     |
| Flows         | Signup, login, forgot password, edit profile, export, delete |

## Flows (critical.py)

Signup, login, forgot password, edit profile, export data, delete account. Uses Mail.tm for temp email.
