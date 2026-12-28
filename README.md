# DentalAI Front Desk

An AI front desk for dental clinics. Five voice agents and an SMS chatbot answer calls, book appointments, send reminders and follow up on missed calls, all sharing one record per patient.

This repository holds the architecture documents, the clinic knowledge base and dashboard screenshots. It does not contain source code or workflow exports.

## Watch the full demo (1 hr 46 min)

[![Watch the full DentalAI Front Desk demo on YouTube](https://i.ytimg.com/vi/v5rJ1Gu8Odc/hqdefault.jpg)](https://youtu.be/v5rJ1Gu8Odc?si=qmFX1K7cERAoKSpb)

**[Dental Clinic AI System Architecture Demo (HIPAA)](https://youtu.be/v5rJ1Gu8Odc?si=qmFX1K7cERAoKSpb)** is the complete walkthrough of the system.

> All clinics, doctors, patients and phone numbers here are fictional. No real patient data was used.

![DentalAI dashboard overview](Images/Screenshot%202026-08-29%20182439.png)

## The five voice agents

| Agent | Direction | Job |
|---|---|---|
| **Riley** | Inbound | Answers new patients, takes their details and books them in |
| **Morgan** | Inbound | Recognises existing patients and handles rescheduling, cancellations and questions |
| **Jordan** | Outbound | Calls people who submit an ad or website form |
| **Ray** | Outbound | Reconnects with patients who haven't visited in a while and runs calling campaigns |
| **Casey** | Outbound | Calls before appointments to confirm, reschedule or cancel |

## How it works

```mermaid
flowchart TD
    P[Patient] -->|Calls| R{Known number?}
    R -->|No| Riley[Riley: new patient]
    R -->|Yes| Morgan[Morgan: existing patient]
    P -->|Texts| SMS[SMS chatbot]
    P -->|Submits ad form| G{Gatekeeper}
    CR[Scheduled scans and campaigns] --> G
    G -->|Allowed| Out[Jordan, Ray or Casey]
    G -->|Blocked| Skip[No contact]
    Riley --> S[(patient_state)]
    Morgan --> S
    SMS --> S
    Out --> S
    S --> C[Google Calendar bookings]
    S --> D[Dashboard]
```

- **One patient, one record.** Every agent and the chatbot read and write the same `patient_state` row, so patients don't have to repeat themselves.
- **A gatekeeper before every automated contact.** It blocks a call or text if the patient has opted out, is already in a conversation or was contacted too recently.
- **Missed-call recovery.** Unanswered, busy and dropped calls lead to a text that picks up where the call ended.
- **Emergency escalation.** Fixed rules, not the model's judgement, stop the conversation and pass the patient to the clinic.
- **Confirm before booking.** An agent never offers a slot and books it in the same turn.

## Tech stack

| Layer | Demo tool |
|---|---|
| Voice agents | Retell AI |
| Calls and SMS | Twilio |
| Workflows | n8n |
| Chatbot and call analysis | OpenAI GPT-4o / GPT-4.1 |
| Booking | Google Calendar API |
| Data | Google Sheets (Postgres planned for production) |
| Dashboard | Lovable |

## Documents

Start with the **Master Final Architecture**. It replaces several of the earlier documents, which describe a smaller version with three agents.

| Document | What it covers |
|---|---|
| [Master Final Architecture](DentalAI_Master_Final_Architecture.pdf) | The whole system: agents, data model, flows and edge cases |
| [Complete System Architecture](Complete_System_Architecture.pdf) | Earlier visual flows, flowcharts and state machines |
| [Master Implementation Plan](Master_Implementation_Plan%20%28Sanjo%29.pdf) | Earlier plan for system flow, edge cases and anti-spam logic |
| [Demo System](Dental_AI_Demo_System%20%28Sanjo%29.pdf) | The original demo proposal |
| [Missed Call Recovery Flow](Missed_Call_Recovery_Flow.pdf) | How failed calls are detected and followed up |
| [Google Sheets Architecture](Google_Sheets_Architecture.pdf) | Every sheet and column in the demo data layer |
| [HIPAA Compliance Plan](HIPAA_Compliance_Plan.pdf) | Safeguards planned for a production deployment |
| [Visual Architecture Board Plan](Visual_Architecture_Board_Plan.pdf) | Plan for the diagrams used in the video walkthrough |
| Demo Tech Stack Overview ([PDF](Demo_Tech_Stack_Overview.pdf), [Markdown](Demo_Tech_Stack_Overview.md)) | Tools used in the demo and why |
| Production Costs and Maintenance ([PDF](Production_Costs_Maintenance.pdf), [Markdown](Production_Costs_Maintenance.md)) | Estimated running costs, scaling and upkeep |
| [BrightSmile Knowledge Base](BrightSmile_Family_Dental_Knowledge_Base.md) | Fictional clinic details the agents answer from |
| [Tinglish Writing Guide](tinglish-writing-guide.md.pdf) | A general guide to natural Telugu-English writing, separate from the dental system |

The HIPAA document is a plan. The demo itself is not a certified or production-ready healthcare system.

## Dashboard screenshots

### Overview charts
![Call volume, resolution status and live activity](Images/Screenshot%202026-08-29%20182526.png)

### Agents
![Calls and booking rate for each agent](Images/Screenshot%202026-08-29%20182545.png)

### Call logs
![Filterable call log table](Images/Screenshot%202026-08-29%20182611.png)

### Missed call recovery
![Recovery funnel and incidents by scenario](Images/Screenshot%202026-08-29%20182639.png)

![Open incidents and callback queue](Images/Screenshot%202026-08-29%20182657.png)

### Campaigns
![Running and scheduled campaigns](Images/Screenshot%202026-08-29%20182711.png)

![Uploading a lead list for a new campaign](Images/Screenshot%202026-08-29%20182755.png)

### Appointments
![Appointment list with reminder status](Images/Screenshot%202026-08-29%20182837.png)

### Patients
![Patient records with an SMS conversation](Images/Screenshot%202026-08-29%20182857.png)

### Settings
![Clinic settings and agent roster](Images/Screenshot%202026-08-29%20182917.png)

## Author

Built by [Fhiroj Shaik](https://github.com/Fhiroj93) (MOFI AI).
