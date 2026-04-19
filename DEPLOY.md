# 30X Agent Deployer — Cloud Deployment

**Stack**: Vercel (frontend) + Railway (Go backend) + Supabase (Postgres+pgvector) + Mac Mini (daemon).

---

## 0 · Prerequisites

- GitHub account, repo `bravohenry/multica` forked
- Domain `30x.company` on Cloudflare
- Accounts: [Supabase](https://supabase.com), [Railway](https://railway.app), [Vercel](https://vercel.com), [Resend](https://resend.com)

---

## 1 · Supabase (database)

1. **New Project** → `30x-agent-deployer`, region = Singapore (or nearest to audience)
2. Save the database password — you'll need the connection string
3. **Database → Extensions** → enable `vector`
4. **Project Settings → Database → Connection string → URI** → copy
   - Format: `postgresql://postgres:[PASSWORD]@db.[ref].supabase.co:5432/postgres`
5. Migrations run automatically on first Railway deploy (Dockerfile's `entrypoint.sh` runs `./migrate up`)

---

## 2 · Railway (Go backend)

1. **New Project → Deploy from GitHub repo** → pick `bravohenry/multica`
2. Branch = `deploy/cloud-railway-vercel-supabase`
3. Railway auto-detects the Dockerfile (also configured in `railway.json`)
4. **Variables** (add these in Railway dashboard):

| Variable | Value |
|---|---|
| `DATABASE_URL` | Supabase connection string from Step 1 |
| `PORT` | `8080` |
| `JWT_SECRET` | `openssl rand -hex 32` |
| `APP_ENV` | `production` |
| `FRONTEND_ORIGIN` | `https://agent-deployer.30x.company` (update after Vercel deploy) |
| `CORS_ALLOWED_ORIGINS` | Same as `FRONTEND_ORIGIN` |
| `MULTICA_APP_URL` | `https://agent-deployer.30x.company` |
| `COOKIE_DOMAIN` | `.30x.company` |
| `RESEND_API_KEY` | From Resend (Step 4) |
| `RESEND_FROM_EMAIL` | `noreply@30x.company` |

5. **Settings → Networking → Generate Domain** → Railway gives you `xxx.up.railway.app`
6. Verify: `curl https://xxx.up.railway.app/health`

---

## 3 · Vercel (frontend)

1. **Add New → Project** → import `bravohenry/multica`
2. Branch = `deploy/cloud-railway-vercel-supabase`
3. **Root Directory** → `apps/web` (critical)
4. **Framework Preset** → Next.js (auto-detected)
5. **Build & Development Settings**:
   - Install: `cd ../.. && pnpm install --frozen-lockfile`
   - Build: `cd ../.. && pnpm --filter @multica/web build`
   - Output Directory: `.next` (default)

6. **Environment Variables**:

| Variable | Value |
|---|---|
| `REMOTE_API_URL` | `https://xxx.up.railway.app` (from Step 2.5) |
| `NEXT_PUBLIC_WS_URL` | `wss://xxx.up.railway.app/ws` |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | optional, leave empty for now |

7. Deploy. Vercel gives you `xxx.vercel.app`
8. Go back to Railway, update `FRONTEND_ORIGIN` and `CORS_ALLOWED_ORIGINS` to the Vercel URL → redeploy

---

## 4 · Resend (email)

1. **Domains → Add Domain** → `30x.company`
2. Copy the DNS records (SPF, DKIM, DMARC)
3. Cloudflare DNS → add each record as **DNS only (gray cloud)**
4. Wait 2–5 min for verification
5. **API Keys → Create** → copy `re_xxxxx` into Railway's `RESEND_API_KEY`

---

## 5 · Custom domain (Cloudflare → Vercel)

1. Vercel project → **Domains** → add `agent-deployer.30x.company`
2. Vercel shows a CNAME target (e.g. `cname.vercel-dns.com`)
3. Cloudflare DNS:
   - Type: CNAME
   - Name: `agent-deployer`
   - Target: the CNAME Vercel gave
   - Proxy: **DNS only (gray cloud)** — Vercel handles its own SSL
4. Back in Railway, update `FRONTEND_ORIGIN` / `MULTICA_APP_URL` to use `https://agent-deployer.30x.company` → redeploy

---

## 6 · Mac Mini daemon

```bash
brew install multica-ai/tap/multica
multica setup self-host
# Server URL: https://xxx.up.railway.app   (Railway domain, not Vercel)
# Email login → daemon auto-starts
```

Dashboard → Settings → Runtimes → Mac Mini should appear.

---

## Verification end-to-end

1. Open `https://agent-deployer.30x.company` from phone on 4G
2. Sign in with email (check inbox for Resend magic code)
3. Create a workspace + agent (provider: Claude Code)
4. Create an issue → assign to the agent
5. On Mac Mini: `multica daemon logs` should show `task received`
6. Dashboard should stream thinking / tool_use / output in real time

---

## Notes

- Railway `$5/mo` Hobby plan is enough for Capstone scale
- Supabase Free is fine; **7-day inactivity pause** is a risk close to demo day — log in weekly
- WebSocket goes directly `frontend → Railway`, not proxied through Vercel (set via `NEXT_PUBLIC_WS_URL`)
- Keep `.env` files in `.gitignore` — never commit secrets
