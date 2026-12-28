# DentalAI Front Desk — Production Cost, Scaling & Maintenance Plan

*(Companion to Dental_AI_Demo_System.md — this covers real-money numbers, ops, and growth strategy)*

---

## 1. Monthly Cost Breakdown — At Start vs At Scale

Assumes **"At Start"** = 1 pilot clinic (~500 call min/month, ~800 SMS/month) and **"At Scale"** = ~20–25 clinics (~12,000 call min/month, ~18,000 SMS/month). All rates are current list pricing — always re-check provider pricing pages before quoting a client, these move.

| Component | Rate | At Start (1 clinic) | At Scale (~20 clinics) |
|---|---|---|---|
| **Retell AI** (voice engine + LLM + telephony) | $0.13–$0.31/min all-in; realistic mid-config ~$0.15–$0.20/min | ~$75–$100/mo | ~$1,800–$2,400/mo (drops toward $0.10–$0.12/min effective on Enterprise volume tiers → ~$1,200–$1,500/mo) |
| **Twilio SMS** | ~$0.008/segment + ~$0.003–$0.005 A2P carrier fee ≈ $0.012–$0.013/segment | ~$10/mo | ~$230–$250/mo |
| **Twilio phone numbers** | $1.15–$15/mo each | ~$2/mo | ~$30–$50/mo (1 per clinic) |
| **A2P 10DLC registration** | One-time brand ~$4–$44 + monthly campaign fee ~$1.50–$10 | ~$15 one-time + $2/mo | ~$50–$200/mo across campaigns |
| **OpenAI API** (GPT-4o/4.1 — call analysis + SMS agent) | Usage-based, varies by tokens/call | ~$20–$40/mo | ~$300–$600/mo |
| **AWS RDS (Postgres)** | t4g.micro single-AZ → t4g.medium Multi-AZ at scale | ~$20–$25/mo | ~$200–$300/mo |
| **AWS EC2 (n8n host)** | t3.small → t3.medium/ECS autoscaling | ~$15–$20/mo | ~$100–$150/mo |
| **AWS misc** (S3, Secrets Manager, CloudWatch, data transfer) | | ~$10–$15/mo | ~$60–$100/mo |
| **Google Workspace Business Standard** *(usually clinic's own cost, not yours)* | $14–$16.80/user/mo | n/a — clinic-owned | n/a — clinic-owned |
| **Lovable** (dashboard code-gen, demo/dev only) | ~$20–$50/mo workspace | ~$25/mo | Move off Lovable for production (see §4) |
| **Total infra cost** | | **~$180–$260/mo** | **~$2,700–$4,000/mo** |

**Per-clinic cost at scale:** roughly $110–$180/clinic/month — healthy margin if pricing clinics at $299–$499/month per the RoHo-style tiering model.

---

## 2. What Changes as You Scale — Strategy Shifts

| Trigger | What to Change |
|---|---|
| >5,000 min/month sustained | Move Retell from pay-as-you-go to **Enterprise tier** — negotiated per-minute rate, dedicated infra (removes shared-infra latency spikes), proper HIPAA BAA terms baked into contract. |
| Multiple clinics live simultaneously | RDS **single-AZ → Multi-AZ** — uptime now affects real patient bookings across many clinics at once, not one pilot. |
| Dashboard usage grows / heavy reporting queries | Add a **read replica** so analytics queries never compete with live booking writes. |
| n8n workflow volume grows | Move from single EC2 instance to **containerized n8n on ECS with autoscaling** — removes single point of failure, handles traffic spikes from multiple clinics' peak call hours. |
| High volume of availability checks | Add a **Redis cache layer** in front of Google Calendar API calls — Calendar API has per-project rate quotas; caching slot lookups avoids hitting them as clinic count grows. Request a quota increase from Google proactively once you know clinic count. |
| >$1,500/month Twilio spend | Request **committed-use volume discount** from Twilio sales — typically 10–20% off list. |
| Lovable dashboard going to real clinics | **Rebuild as a lightweight Next.js app** hosted on Vercel/AWS, connected via a proper API layer (see §4) — Lovable is a code-gen/prototyping tool, not meant to be your permanent production frontend host. |

---

## 3. Maintenance — Daily, Weekly, Monthly, Quarterly

### Daily (10–15 min, do first thing)
- **Dashboard**: check for any high-urgency/emergency flags overnight — confirm the clinic actually followed up.
- **n8n**: check error-alert inbox — any failed workflow executions (bad API response, timeout)? Resolve or escalate before it recurs.
- **Retell console**: scan for failed calls, unusual latency spikes, or calls that hit fallback/error branches.
- **Twilio console**: check for SMS delivery failures or carrier filtering warnings (common cause: A2P campaign flagged for spammy content).
- **Spot-check 2–3 random call transcripts** for tone/quality drift — catches subtle prompt issues before patients complain.

### Weekly
- Run the **automated eval/test-call suite** against each Retell agent — catches prompt drift before it reaches real calls.
- **AWS Cost Explorer** review — flag any cost anomaly (runaway loop, unexpected instance resize).
- **Postgres**: check slow query log and active connection count — early warning before it becomes an outage.
- **Google Calendar OAuth tokens**: verify refresh tokens are valid for every clinic (a silently expired token = that clinic's booking breaks).
- Confirm **n8n execution log pruning** is actually running (compliance requirement, not just tidiness).

### Monthly
- **Full audit log review** — who accessed what PHI, any access outside normal patterns.
- **BAA/vendor check** — has any vendor changed terms, pricing, or compliance posture? (Sign-up date isn't a "set and forget.")
- **A2P 10DLC campaign standing** — Twilio can suspend campaigns for complaint-rate violations; check before it happens to you.
- Cost optimization pass — reserved instances / savings plans once usage patterns stabilize.

### Quarterly
- **HIPAA Security Risk Assessment** — required under the Security Rule, not optional paperwork.
- **Backup restore test** — actually restore a backup to a test environment and confirm it works. An untested backup is not a backup.
- **Vendor BAA re-signature/review** across Retell, Twilio, OpenAI, AWS, Google.
- Light penetration/vulnerability scan of the AWS environment.

---

## 4. Lovable Dashboard → Production: How the Connection Actually Works

**Demo stage:** Lovable dashboard reads mock/demo data (Sheets or seeded Postgres) — fine as-is, no security concern since there's no real PHI.

**Production stage — do NOT connect the Lovable-generated frontend directly to raw Postgres.** A browser-facing app should never hold database credentials. Two supported paths:

**Option A — Thin API layer (recommended):**
```
Lovable-generated frontend (React/Next.js)
        │  fetch() with auth token (Cognito/Auth0)
        ▼
Your backend API (Node/FastAPI — same layer n8n already talks to)
        │  scoped, authenticated queries
        ▼
Postgres (RLS-enforced, clinic-scoped)
```
You write a handful of REST endpoints (`/api/calls`, `/api/appointments`, `/api/kpis`) that enforce clinic-scoping server-side — same identity-scoping principle as the voice/SMS agents. This is the safer, more controllable path and the one we recommend once real PHI is involved.

**Option B — PostgREST / auto-generated REST layer:**
Sits directly in front of Postgres, auto-generating REST endpoints while still enforcing RLS at the database level. Faster to ship, less custom code — but put it behind an API gateway with rate limiting and never expose it directly to the open internet without auth in front of it.

Either way: the Lovable **UI code** can carry over almost unchanged — you're only swapping its data source from demo Sheets/mock data to the real authenticated API. That's a data-layer swap, not a rebuild.
