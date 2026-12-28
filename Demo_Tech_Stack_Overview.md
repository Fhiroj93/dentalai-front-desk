# DentalAI Front Desk — DEMO Tech Stack Overview
### What's actually built and running for this evaluation
**For: AI Center Labs**
**Built by: Fhiroj Shaik (MOFI AI)**

> This is the **demo-only** stack — lightweight, fast to build, zero real PHI, fully sufficient to prove every capability requested. The separate Production Costs & Maintenance doc covers what changes once this becomes a real, paid clinic deployment.

---

## 1. Demo Scope, In Plain Terms

Everything in this demo runs on **synthetic patient data**, real API keys, and lightweight infrastructure chosen to demonstrate the *logic and capability* — not to carry real patient load. Nothing here needs a BAA, because no real PHI ever touches it.

| | |
|---|---|
| Purpose | Prove out all 4 scenarios Sanjo requested + architecture explanation |
| Data | 100% fake patient names/numbers/appointments |
| Hosting | Lightweight VPS/cheap cloud — no AWS enterprise footprint needed yet |
| Cost to run this demo | ~$40–$70 total, one-time + light monthly, see §7 |

---

## 2. Demo Architecture

```
             Patient (test caller/texter — synthetic identity)
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
        Inbound Call   Inbound SMS   Ad-Form Trigger
              │             │             │
              ▼             ▼             ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │ n8n: Router    │ │ n8n: SMS Bot  │ │ n8n: Outbound │
    └──────┬───────┘ └──────┬───────┘ │   Trigger      │
           │                │         └──────┬───────┘
     ┌─────┴─────┐          │                │
     ▼           ▼          ▼                ▼
 ┌───────┐  ┌────────┐  ┌─────────────────────────┐
 │Agent 1 │  │Agent 2  │  │  Retell Agent 3 (Outbound)│
 │  New   │  │Existing │  └─────────────────────────┘
 │Patient │  │Patient  │
 └───┬───┘  └────┬────┘
     └─────┬──────┘
           ▼
   ┌────────────────────┐
   │  n8n: Appt Engine    │
   │  Google Calendar API  │
   └──────────┬──────────┘
              ▼
   ┌────────────────────┐
   │  Google Sheets        │   ← demo "database"
   │  patients · appts ·   │
   │  call logs            │
   └──────────┬──────────┘
              ▼
   ┌────────────────────┐
   │  Twilio SMS confirm   │
   └──────────┬──────────┘
              ▼
   ┌────────────────────┐
   │  Lovable Dashboard     │   ← reads from Sheets
   └────────────────────┘
```

**Key simplification vs. production:** Google Sheets replaces Postgres as the data layer for the demo — same n8n logic, same nodes, trivially swappable for a real DB later (this is exactly how our RoHo $99-tier system is built, and it maps 1:1 to the production Postgres schema when a client goes live).

---

## 3. The 3 Retell Agents (Demo Build)

| Agent | Maps to Sanjo's Ask | Demo Behavior |
|---|---|---|
| **Agent 1 — New Patient Inbound** | Scenario 1: New patient call | Answers, identifies reason, collects info, offers slots from Google Calendar, books, confirms via SMS |
| **Agent 2 — Existing Patient Inbound** | Scenario 2: Rescheduling | Greets by name (matched via Sheets lookup on phone number), pulls existing appointment, offers alternatives, reschedules, confirms |
| **Agent 3 — Outbound Qualifier** | Bonus capability (mirrors our Panacea/RoHo outbound agent) | Fires on a simulated ad-form submission, qualifies the lead, books a first appointment — shown as a recorded flow since it needs a triggering event rather than a live inbound call |

**Emergency escalation (Scenario 4)** is built as a hard rule inside Agent 1 and Agent 2's conversation flow — not a separate agent. Keyword/intent detection halts booking, gives a scripted non-diagnostic response, and transfers the call via Twilio — demoed live as part of the Agent 1/2 walkthrough.

---

## 4. SMS Chatbot (Demo Build)

Same OpenAI function-calling pattern as production, pointed at Google Calendar directly (no GHL dependency):

```
Twilio SMS in → n8n webhook → OpenAI Agent (function-calling)
   → check_availability / propose_slot / confirm_booking
   → Google Calendar API (write)
   → Google Sheets (log)
   → Twilio SMS reply
```
Demonstrates full booking-via-text capability end-to-end with a live conversation thread that remembers context across messages.

**Missed-call recovery** is intentionally not built for this demo (flagged in the main architecture doc as Phase 2) — explained verbally/in the walkthrough as an easy plug-in to this same SMS workflow once activated.

---

## 5. n8n Workflows Built for the Demo

| # | Workflow | Purpose |
|---|---|---|
| 1 | Inbound Call Router | Sheet lookup by phone number → existing vs new → correct Retell agent |
| 2 | Appointment Engine | Book / reschedule / cancel via Google Calendar API — 3 parallel paths, same pattern as our Cal.com engine from RoHo, swapped to Calendar API |
| 3 | SMS Chatbot | OpenAI Agent + Google Calendar tools, Twilio trigger |
| 4 | Outbound Qualifier Trigger | Simulated ad-form webhook → Retell outbound call → intro SMS |
| 5 | Call Analysis & Logging | Post-call GPT-4o analysis (urgency, sentiment, outcome) → Sheets → owner email summary |
| 6 | Emergency Escalation | Keyword/intent detection → halt booking → scripted response → Twilio warm transfer |
| 7 | Error Alerting | Any workflow failure → instant email with node + payload |

Every workflow here is the **same node-level logic** used in our production builds — the only swap for this demo is Google Sheets instead of Postgres, and no BAAs signed since no real PHI is involved.

---

## 6. Demo Tech Stack

| Layer | Tool | Why for the Demo Specifically |
|---|---|---|
| Voice AI | **Retell AI** | Fast to configure, realistic latency, same platform we'd use in production |
| Automation | **n8n** (self-hosted, lightweight VPS) | No need for AWS-grade hosting since no PHI — cheapest path to prove the logic |
| Data storage | **Google Sheets** | Fastest to build/demo, human-readable for walkthrough, maps directly to the production Postgres schema later |
| Calendar/Booking | **Google Calendar API** | Real, working booking engine — same as production, since most clinics already use Google Workspace |
| SMS/Voice | **Twilio** | Real SMS delivery and call transfer for the live demo |
| AI Model | **OpenAI GPT-4o / GPT-4.1** | Call analysis + SMS chatbot logic |
| Dashboard | **Lovable** | Fastest way to generate a polished, real-time-feeling analytics UI for demo purposes — pulls from Sheets |

**Note on Cal.com:** not used here — Google Calendar was chosen from the start for this demo since it mirrors the production decision (avoids a paid BAA add-on and matches what most US clinics already run).

---

## 7. Rough Demo Cost

| Item | Cost |
|---|---|
| Retell AI (demo call volume, a few hours of test calls) | ~$10–$20 (covered by free credits + small top-up) |
| Twilio (SMS + a phone number for the demo) | ~$5–$10 |
| OpenAI API (call analysis + SMS demo runs) | ~$5–$10 |
| n8n hosting (small VPS) | ~$5–$10/month |
| Lovable (one workspace, short-term) | ~$20–$25/month |
| Google Workspace / Calendar (test account) | Free tier sufficient for demo |
| **Total to build and run this demo** | **~$45–$75 total** |

Trivial compared to production spend — intentional, since the goal here is proving capability and architecture thinking, not running a real clinic yet.

---

## 8. What This Demo Deliberately Does Not Include (and why)

- **No AWS RDS/EC2** — no real PHI, so no need for HIPAA-eligible infrastructure yet.
- **No signed BAAs** — correctly not needed since no real patient data is processed.
- **No PMS integration (Open Dental, etc.)** — shown only as an architecture explanation, since real integration requires a live clinic's own on-prem eConnector setup.
- **No missed-call recovery workflow** — intentionally scoped out, explained as a Phase 2 plug-in.
- **No multi-clinic config table populated** — the schema/design is explained, but only one demo "clinic" is wired up live.

This keeps the demo tight, honest about what's proven versus what's designed, and easy to walk through in a short session — while every piece shown maps directly onto the production architecture already documented.
