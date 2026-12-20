# StartupOS            

An internal operations dashboard for early-stage startups. It pulls GitHub activity and Google Sheets data into one place and fires Slack alerts when a metric crosses a threshold you set.

Built for small teams (2–10 people) who don't want to pay for a Zapier + Notion stack.

**Live demo:** https://startupos-beta.vercel.app                               
**Backend API:** https://startupos-tbh2.vercel.app                           
**Demo video:** https://www.loom.com/share/35b2b7760b214e45aed9c65ed6199d74

---
          
## What works today              
          
- **Auth:** register / login with JWT (7-day expiry) and bcrypt-hashed passwords
- **Multi-tenant workspaces:** each user creates and manages their own workspaces
- **GitHub integration:** live open-PR, open-issue and recent-commit counts for any repo (the three GitHub calls run in parallel)
- **Google Sheets integration:** reads rows from a sheet shared with a service account
- **Alert engine:** rules like "if open PRs > 10, post to Slack" with `greater_than` / `less_than` / `equals` operators and a 1-hour cooldown per alert
- **Slack notifications** through incoming webhooks
- **Weekly digest email** via Nodemailer, triggered manually (`POST /api/alerts/digest`)
- **React dashboard:** create and delete workspaces and alerts, run the engine manually

## What is not done yet

Being upfront about the gaps:

- **No automatic scheduling in production.** The `node-cron` jobs in `index.js` are commented out, because a long-lived cron process doesn't run on Vercel serverless. The engine and digest run only when you trigger them (`POST /api/alerts/run`, `POST /api/alerts/digest`). The plan is Vercel Cron hitting those endpoints. See the roadmap.
- **The GitHub webhook endpoint is a stub.** `POST /api/integrations/webhook/github` logs the event and returns 200. It does no signature verification and triggers no alerts, so alerting is currently **poll-based**, not event-driven.
- **No automated tests or CI.**
- **No rate limiting or `helmet`.**
- **Roles are stored but not enforced** (no `authorize()` middleware yet).
- `POST /run` and `POST /digest` are protected by login but evaluate **all** alerts, not only the caller's. They still need to be scoped per user.

---

## Tech stack              

| Layer | Tools |
|---|---|
| Backend | Node.js, Express 4, MongoDB (Mongoose 9) |
| Frontend | React 19, Vite, Tailwind CSS 3, React Router 7 |
| Auth | JWT + bcryptjs |
| External APIs | GitHub REST API, Google Sheets API v4 (service account) |
| Notifications | Slack incoming webhooks, Nodemailer (Gmail) |
| Hosting | Vercel (backend as serverless function, frontend as static SPA), MongoDB Atlas |

---

## Architecture                              

```
Request → Route → protect (JWT) middleware → Controller → Service → GitHub / Sheets / Slack / MongoDB
```

- **Controllers** stay thin: parse the request, call a service, send the response.
- **Services** (`githubService`, `sheetsService`, alert engine, digest) hold the logic, so the same code can be called from an HTTP route today and a scheduler later.
- **Models:** `User`, `Workspace`, `Alert`.
- **Serverless note:** the Express app is exported to Vercel via `vercel.json`. An `ensureDBConnected` middleware plus a module-level `isConnected` flag reuse the Mongo connection across warm invocations.

**Data model:** `User → owns → Workspace → has many → Alert`

**Alert flow:** load alerts and populate their workspace → fetch the metric from GitHub → compare using the operator → if true and the last fire was more than an hour ago → POST to the Slack webhook → save `lastFired`. Each alert is evaluated independently.

---

## API endpoints                                

All routes except `register`, `login` and the webhook require `Authorization: Bearer <token>`.

### Auth            
- `POST /api/auth/register`: create account
- `POST /api/auth/login`: get JWT
- `GET /api/auth/me`: current user

### Workspaces          
- `POST /api/workspaces`: create
- `GET /api/workspaces`: list yours
- `DELETE /api/workspaces/:id`: delete (owner only)

### Alerts          
- `POST /api/alerts`: create rule
- `GET /api/alerts`: list
- `DELETE /api/alerts/:id`: delete (returns 403 unless you own the alert's workspace)
- `POST /api/alerts/run`: run the alert engine now
- `POST /api/alerts/digest`: send the weekly digest now

### Integrations        
- `GET /api/integrations/github/:owner/:repo`: repo stats
- `GET /api/integrations/sheets/:sheetId`: sheet rows (currently reads `Sheet1!A1:D100`)
- `POST /api/integrations/webhook/github`: stub receiver, no auth, see "What is not done yet"

---

## Local setup                        

```bash
git clone https://github.com/unfitcoder101/startupos.git
cd startupos
npm install
```

Create `server/.env`:

```
PORT=5050
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
GITHUB_TOKEN=your_github_personal_access_token
GOOGLE_CREDENTIALS_JSON={"type":"service_account", ...}   # the whole key JSON on one line
EMAIL_USER=your_gmail_address
EMAIL_PASS=your_gmail_app_password
```

Share any Google Sheet you want to read with the service account's email (Viewer is enough).

Never commit `.env` or key files. `.env` and `google-credentials.json` are already in `.gitignore`.

Run the backend:

```bash
node index.js
```

Run the frontend:

```bash
cd client
npm install
npm run dev
```

The frontend expects the API at the URL configured in the client, and the backend CORS allows `http://localhost:5173` and the deployed frontend.

---

## Deployment            

Two separate Vercel projects from the same repo:

- **Backend:** root `vercel.json` builds `index.js` with `@vercel/node` and routes everything to it. Set the env vars above in the Vercel project settings.
- **Frontend:** root directory `client/`. `client/vercel.json` rewrites all paths to `/index.html` so reloading routes like `/dashboard` doesn't 404.

---

## Roadmap            

Done:
- [x] Auth, workspaces, alerts (CRUD with ownership checks on delete)
- [x] GitHub and Google Sheets integrations
- [x] Slack alert delivery with cooldown
- [x] Manual-trigger alert engine and weekly digest
- [x] React dashboard, deployed on Vercel + MongoDB Atlas

Next (reliability and scale):
- [ ] Scheduled runs via Vercel Cron (replaces the disabled `node-cron`)
- [ ] Scope `/run` and `/digest` to the calling user
- [ ] Real webhook handling: HMAC `X-Hub-Signature-256` verification, then evaluate matching alerts, with idempotency
- [ ] `express-rate-limit` + `helmet`
- [ ] Role enforcement (`authorize()` middleware)
- [ ] Indexes on `Workspace.owner` and `Alert.workspace`; cascade-delete alerts when a workspace is deleted
- [ ] Cache GitHub stats with a short TTL to stay under API rate limits
- [ ] Job queue (BullMQ + Redis) with bounded concurrency for the engine and digest
- [ ] Retry with backoff for Slack / GitHub calls
- [ ] Tests and GitHub Actions CI
- [ ] Frontend: handle 401 globally (redirect to login), show stats for every workspace, Sheet ID field in the workspace form

Later:
- [ ] TypeScript rewrite with interface-based integration services (GitHub, GitLab, ...)
- [ ] AI workflow suggestions, workflow builder, SMS / Discord alerts

---

## Author                            

Built by [Harshvardhan Kasliwal](https://github.com/unfitcoder101), MCA student at NIT Jamshedpur and founder of Elevana Global.

Open to remote backend / full-stack internships.
[X / Twitter](https://x.com/unfitcoder) · [LinkedIn](https://www.linkedin.com/in/harshvardhan-kasliwal-675207229/)
