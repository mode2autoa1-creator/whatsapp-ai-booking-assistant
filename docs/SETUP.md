# WhatsApp AI Booking Assistant · Setup guide

Working demo with synthetic data. Two n8n workflows, one Google Sheet, one Google Calendar, one WhatsApp Cloud API number.

## What you need
- n8n (self-hosted or cloud) with the Data Table feature
- Google Cloud service account with Sheets and Calendar access (share the sheet and the calendar with the service account email)
- Meta developer app with WhatsApp Cloud API (test number is enough for the demo)
- Anthropic API key for the answering model. The demo uses a small, fast Claude model with a 160-token output limit; the model is a setting in the Anthropic node and can be changed.

Export matches the published WF1 version of 19 Dec 2026 (75 nodes: 64 working nodes, 7 coloured block frames, 4 notes). The canvas is laid out in seven blocks: 1 Entry & log, 2 Human handoff, 3 Request parsing, 4 Slots & offer, 5 Booking write, 6 Answers, 7 Manual checks.

## 1. Google Sheet "Demo Clinic"
Six tabs and their columns:
- Settings: clinic settings (working hours, timezone, calendar id)
- Services: clinic_id, service, duration_min, price, description, keywords (optional synonyms, comma separated)
- FAQ: clinic_id, question, answer
- Bookings: booking_id, clinic_id, patient_phone, patient_name, service, start_time (UTC), start_local (clinic local time, e.g. 2026-12-26 10:30), status, reminder_24h_sent, reminder_2h_sent
- Handoff: patient_phone, clinic_id, status (dropdown: bot / human), reason, created_at
- Log: timestamp, patient_phone, direction, text, intent, clinic_id

The clinic edits Services and FAQ directly; the bot reads them on every message. A new row in Services is recognized for booking right away: the name and the keywords are matched against what the patient writes, and the duration comes from the same row. Patient numbers are stored masked (last four digits).

## 2. n8n
1. Create credentials: Google service account, WhatsApp API (send), WhatsApp OAuth (trigger), Anthropic.
2. Create a Data Table "Demo Booking Offers" with columns `offer` and `offer_key`.
3. Import `wf3-error-logger.json`, publish it.
4. Import `wf1-whatsapp-booking-conversation.json`, then replace the placeholders:
   - `<DEMO_CLINIC_SPREADSHEET_ID>` the sheet id
   - `<DEMO_CALENDAR_ID>` the calendar id
   - `<WA_PHONE_NUMBER_ID>` the Meta phone number id
   - `<TEST_SENDER_NUMBER>` the verified test recipient (digits only)
   Reconnect credentials on each node, point the Data Table nodes to your table.
5. In WF1 settings choose WF3 as the error workflow, then publish.

## 3. Meta
- Webhook: use the production URL of the WhatsApp Trigger, subscribe to `messages`.
- Token: a temporary token expires in about 24 hours. For anything longer than a demo create a System User token in Meta Business Settings (permissions `whatsapp_business_messaging`, `whatsapp_business_management`).
- Test number can message only verified recipients (up to five).

## 4. Modes
- `AI_TEST` (default in the demo): the assistant answers the verified sender and books through code.
- `ECHO`: fallback, the bot repeats messages. Switch in the node "Validate and route ECHO".
- Full production mode is a separate step and needs its own sign-off.

## 5. How the dialog works
- Booking is led by code, not by the model: date, time, service and name are parsed, free slots come from Google Calendar FreeBusy, and the booking is written only after an explicit confirmation ("Yes, I confirm, my name is ...") within 20 minutes.
- One booking gets one ID; Calendar and Bookings always carry the same ID, a repeated confirmation creates no duplicate.
- The model only answers questions about services, prices and FAQ.
- Handoff: when a patient asks for a person, status becomes `human` and the bot stays silent until staff set `bot` in the Handoff tab (dropdown).
- Errors: WF3 writes a short alert to the Log tab (intent `error`).

## 6. Test checklist
1. Question about opening hours: answer plus two Log rows.
2. Booking request on a free slot: offer with a 20 minute hold.
3. Request on a busy slot: three alternative times, no booking.
4. Request on a Sunday: closed, no slots.
5. Confirmation without a name: the bot asks for a name.
6. Confirmation with a name: one Calendar event and one Bookings row with the same ID, reply with a reference.
7. Repeat confirmation: no duplicate.
8. Confirmation after 20 minutes: rejected.
9. "I want to talk to a human": status `human`, bot silent; set `bot` and the bot answers again.

## 7. Extending to a real clinic
- Notify staff when a patient asks for a person: send a message to a staff WhatsApp number, a Telegram chat or a CRM task from the Handoff branch.
- Push bookings and the Log to a CRM.
- Reminders (24 hours and 2 hours before the visit) and a second clinic are prepared in the sheet columns but not built in this demo.
