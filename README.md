# WhatsApp AI Booking Assistant for Clinics

**n8n + WhatsApp Cloud API + Anthropic API.** Patients ask questions and book appointments in plain text on WhatsApp. Code does the booking, AI only answers questions.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic-API-191919?logo=anthropic&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google-Calendar%20%26%20Sheets-4285F4?logo=google&logoColor=white)
![Status](https://img.shields.io/badge/status-working%20demo-success)

![Cover](docs/screenshots/cover.png)

> **Working demo · Synthetic data.** Built for a fictional dental clinic. Workflow exports contain placeholders instead of IDs, credentials are not included.

---

I started from one rule: an assistant must never be able to promise an appointment that does not exist. So the model never writes a booking: its booking and handoff tools are disabled stubs, and it only answers from the clinic's own sheet and offers slots that code has checked against the calendar. The booking itself is written by plain code after an explicit confirmation. It costs a little flexibility in how patients phrase requests, and I think that is the right trade for a clinic.

## At a glance

| | |
|---|---|
| **Business outcome** | Patients get instant answers and book on WhatsApp around the clock; staff stop answering repetitive questions and double bookings cannot happen. |
| **Core business rules** | A booking is made only after an explicit confirmation within a 20-minute hold · busy or closed slots return up to three alternatives within clinic hours · service duration and keywords come from the clinic's own sheet · a patient can switch to a human at any time, and the bot stays silent until staff hand the chat back. |
| **Security by design** | Deterministic code owns every booking; the AI only answers from clinic data · each offer is bound to the sender and a unique offer key · inbound events are filtered by phone number ID and de-duplicated by message ID · outbound replies are validated · phone numbers are masked in logs. |
| **Quality evidence** | Nine end-to-end scenarios run against live WhatsApp, Google Calendar and Sheets (listed below), plus a dedicated error-logging workflow. |
| **Start reading here** | [`workflows/wf1-whatsapp-booking-conversation.json`](workflows/wf1-whatsapp-booking-conversation.json) (blocks 3 to 5: parsing, slots, booking write) → [`docs/SETUP.md`](docs/SETUP.md) |

---

## The problem

A clinic receives booking requests and questions on WhatsApp all day. Staff answer the same questions about prices and opening hours, check the calendar by hand, and double bookings slip through. A pure AI chatbot is risky here: it can "agree" to a time that is not actually free.

## The solution

A WhatsApp assistant where **booking is deterministic code and the AI is limited to answering questions**:

- A patient writes, for example, *"Book a cleaning on December 22 at 11:00"*.
- Code parses the date, time, service and name, checks **Google Calendar** availability, and if the slot is taken or the clinic is closed it offers **up to three free times**.
- The offer is held for **20 minutes**. The booking is written only after an explicit confirmation (*"Yes, I confirm, my name is ..."*).
- One **Calendar event** and one **Google Sheets row** share the same booking ID, so a repeated confirmation never creates a duplicate and a slot taken in the meantime is rejected.
- The **Anthropic API** answers questions about services, prices, hours and FAQ, using only the clinic's own sheet, with a short output limit.
- **Human handoff:** "I want to talk to a person" switches the chat to `human`; the assistant stays silent until staff switch it back to `bot`.

## Screenshots

| What it does | Booking dialog |
|---|---|
| ![](docs/screenshots/02_What_It_Does.png) | ![](docs/screenshots/03_Dialog.png) |
| **Code books, AI answers** | **Services managed in Google Sheets** |
| ![](docs/screenshots/04_Code_And_AI.png) | ![](docs/screenshots/05_Services.png) |
| **Human handoff** | **n8n workflow, 7 blocks** |
| ![](docs/screenshots/06_Handoff.png) | ![](docs/screenshots/07_Workflow.png) |

## Architecture

```mermaid
flowchart LR
    P[Patient on WhatsApp] -->|message| T[WhatsApp Trigger]
    subgraph n8n [n8n · WF1 Conversation]
      T --> E[1 · Entry & log]
      E --> H{2 · Handoff?}
      H -->|human| Q[Stay silent]
      H -->|bot| R[3 · Request parsing]
      R -->|booking| S[4 · Slots & offer]
      S --> Wr[5 · Booking write]
      R -->|question| A[6 · Answers · Anthropic API]
    end
    S <-->|FreeBusy| GC[(Google Calendar)]
    Wr --> GC
    Wr --> GS[(Google Sheets<br/>Bookings · Log)]
    E --> GS
    A <-->|Services · FAQ · Settings| GS
    S <--> DT[(n8n Data Table<br/>pending offers)]
    Wr & A & S -->|reply| WA[WhatsApp Cloud API]
    n8n -. errors .-> WF3[WF3 · Error logger] --> GS
```

### Decisions and trade-offs

| Decision | Why I chose it |
|---|---|
| **Code books, AI answers** | A booking never depends on a model guess. AI cost and risk stay small and predictable. |
| **Idempotent booking ID** shared by the Calendar event and the Sheets row | Retries and repeated confirmations do not create duplicates. |
| **Re-check the slot before writing** | A slot taken during the 20-minute hold is rejected with new alternatives. |
| **Clinic data lives in Google Sheets** (services, prices, durations, keywords, FAQ, hours) | Staff add a service as a new row and it becomes bookable without touching the workflow. |
| **Masked phone numbers in the Log** and a separate error workflow | Every inbound and outbound message is traceable without storing full numbers. |
| **Time stored in UTC and clinic local time** | Correct for reporting and for staff reading the sheet. |

## AI safety & data protection

| Risk | Control in this build |
|---|---|
| The model confirming a time that is not free | The model has no booking authority. Code checks Google Calendar FreeBusy, re-checks the slot before writing, and the booking must exist in both Calendar and Sheets before the patient gets a confirmation. |
| Hallucinated prices or medical advice | System prompt restricts answers to tool facts from the clinic sheet, forbids medical advice and forbids claiming any action the tools did not confirm; output is capped at three sentences. |
| Someone confirming another person's offer | The pending offer is stored with the sender, the business number and a unique key; the confirmation must match all three. |
| Duplicate webhook deliveries | Messages are de-duplicated by WhatsApp message ID; the shared booking ID makes repeated confirmations idempotent. |
| Personal data in logs | Only the last four digits of a phone number are stored in the Log sheet. |

## Tech stack

n8n · WhatsApp Cloud API (Meta) · Anthropic API · Google Calendar API · Google Sheets API · n8n Data Tables · JavaScript (n8n Code nodes)

## What's in this repository

```
workflows/
  wf1-whatsapp-booking-conversation.json   Main workflow, 7 blocks (placeholders instead of IDs)
  wf3-error-logger.json                    Error workflow, writes failures to the Log sheet
docs/
  SETUP.md                                 Import and configuration guide, test checklist
  screenshots/                             Portfolio slides (synthetic data)
```

## Tested scenarios

Questions about hours and prices · booking on a free slot · busy slot with three alternatives · closed day · confirmation without a name · confirmation with a name (one event, one row, same ID) · repeated confirmation (no duplicate) · expired offer · handoff to a person and back. Full checklist in [docs/SETUP.md](docs/SETUP.md).

## Scope of this build

Configured for one English-speaking clinic in one time zone on a Meta test number. More languages, clinics and a production Meta number are configuration steps, not code changes.

## Easy to extend

Staff alerts in Telegram, WhatsApp or a CRM · reminders 24 h and 2 h before the visit through approved WhatsApp templates · several clinics in one sheet · CRM sync · production Meta system-user token.

## My role

I designed the conversation logic and data model, built both n8n workflows, integrated WhatsApp Cloud API, Google Calendar, Google Sheets and the Anthropic API, and ran the live test scenarios.

I built it with Claude Code as my pair programmer. The requirements, business rules, design decisions and testing are mine.

---

*This repository is a portfolio showcase. See [LICENSE](LICENSE).*
