# AI Prompt Journal — Operation Secure Core Week 4 Class 1

Log of AI-assisted prompts, which tool was used, and how the output was applied during coursework.

---

## Entry 1 — 2026-08-20

**Project:** `broken-auth` (Week 3 — OAuth 2.0 auth server, Node/Express)

**Tool:** Claude

**Prompt:**
> Pasted a Kali terminal transcript covering: SQL injection attempts against `/search` (port 9000), an `nmap -sV` scan of 172.19.208.1 (ports 9000, 3001, 3002, 5432, 6379), OAuth 2.0 authorization-code exchange/replay attempts against `/oauth/token`, bearer-token checks against `/api/profile`, and a JWT-based `/validate` call sent twice with the same body but returning two different identities.
>
> Then asked: *"what defensive control would have prevented each attack I ran today? Map each attack to one OWASP control"*

**AI output (summary):**
Mapped each of the 6 test cases to an OWASP API Security Top 10 (2023) control:

| # | Attack | OWASP Control | Status |
|---|--------|----------------|--------|
| 1 | Raw Postgres error leaked to client | API8:2023 – Security Misconfiguration | Needs fix |
| 2 | Postgres/Redis reachable via `nmap` from the attack box | API8:2023 – Security Misconfiguration | Needs fix |
| 3 | Replayed an expired OAuth auth code | API2:2023 – Broken Authentication | ✅ Already enforced |
| 4 | Bad bearer token vs. real token on `/api/profile` | API2:2023 – Broken Authentication | ✅ Already enforced |
| 5 | `/validate` trusted `req.body.user_id` over the JWT `sub`, returned admin identity for a user-level token | **API1:2023 – Broken Object Level Authorization (BOLA)** | **Needs fix — priority** |

**How I used it / next steps:**
- [ ] Fix `/validate` to derive identity from the verified JWT `sub`, not `req.body.user_id`
- [ ] Parameterize the `/search` query on the Medusa side
- [ ] Return generic error messages to clients; keep DB errors in server logs only
- [ ] Restrict 5432/6379 to app-server-only access at the network level

---

## Entry 2 —

**Project:**

**Tool:**

**Prompt:**

**AI output (summary):**

**How I used it / next steps:**
