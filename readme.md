# Testing Log — 172.19.208.1 — 2026-08-20

## Environment
- **Target:** `172.19.208.1` (lab VM)
- **Attacker box:** Kali Linux — `nmap 7.99`, Burp Suite Community `2026.7.2`
- **Project:** Ihifix Cohort 2, Week 3 — `broken-auth` (OAuth 2.0 server) + Medusa backend

## Services Discovered

| Port | Service | Notes |
|---|---|---|
| 9000 | Node.js/Express (Medusa) | `/search` endpoint, Postgres-backed |
| 3001 | Node.js/Express | OAuth 2.0 token endpoint (`/oauth/token`, `/api/profile`) |
| 3002 | Node.js/Express | Login/validate service (`/login`, `/validate`) |
| 5432 | PostgreSQL | reachable directly from the attacker host |
| 6379 | Redis 7.4.10 | reachable directly from the attacker host |

## Tests Run

### 1. Port / Service Enumeration
- `nmap -sV -p 9000,3001,3002,5432,6379 172.19.208.1`
- Result: all 5 ports open and fingerprinted, including direct access to Postgres and Redis
- **Verdict: Finding** — data-tier services exposed beyond the app tier

### 2. OAuth Authorization Code Replay — `/oauth/token` (port 3001)
- Reused an already-consumed authorization code
- Result: `invalid_grant: authorization code has expired`
- **Verdict: Not vulnerable** — single-use/expiry enforced correctly
- Follow-up: fresh code exchange succeeded, returned access + refresh token

### 3. Bearer Token Validation — `/api/profile` (port 3001)
- Requested with an invalid token, then the real one
- Result: invalid token rejected (`invalid_token`); valid token returned `{"user":{"id":1,"name":"admin"}}`
- **Verdict: Not vulnerable** — signature/expiry check enforced correctly

### 4. Broken Object Level Authorization — `/validate` (port 3002)
- `POST /login` as `student` → JWT (`sub: 1`, `role: user`) → `POST /validate` with `{"user_id": 2}`
- Result: the same request returned two different identities across repeated calls, including `{"id":2,"role":"admin"}` for a user-1 token
- Root cause: endpoint reads `req.body.user_id` instead of the verified JWT `sub`
- **Verdict: Vulnerable — critical** (privilege escalation, user → admin)

## Findings Summary

| Finding | Severity | OWASP API Top 10 |
|---|---|---|
| BOLA on `/validate` | Critical | API1:2023 |
| Raw DB error disclosure | Medium | API8:2023 (Security Misconfiguration) |
| Postgres/Redis directly reachable | Medium | API8:2023 (Security Misconfiguration) |
| OAuth code replay protection | — | API2:2023 (control held) |
| Bearer token validation | — | API2:2023 (control held) |

## Next Steps
- [ ] Patch `/validate` to derive identity from the JWT `sub`, not the request body
- [ ] Parameterize the `/search` query
- [ ] Return generic errors to clients; keep details in server-side logs only
- [ ] Firewall 5432/6379 to app-server-only access
