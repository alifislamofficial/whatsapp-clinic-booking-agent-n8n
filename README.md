# AI Clinic Booking Agent — WhatsApp + Stripe + Google Sheets

> A conversational AI receptionist that books, reschedules and cancels doctor appointments on WhatsApp, collects online payments through Stripe, and refunds automatically on cancellation. Built entirely in n8n.

![n8n](https://img.shields.io/badge/built%20with-n8n-ea4b71) ![LLM](https://img.shields.io/badge/LLM-Gemini-4285f4) ![Channel](https://img.shields.io/badge/channel-WhatsApp%20Cloud%20API-25d366) ![Payments](https://img.shields.io/badge/payments-Stripe-635bff)

---

## 1. TL;DR

| | |
|---|---|
| **Problem** | Small clinics lose bookings and staff time to phone calls, missed WhatsApp messages and manual payment chasing. |
| **Solution** | One WhatsApp number answers instantly, 24/7. Patients pick a patient profile, date and time slot, choose Stripe or cash, and get a payment link and receipt in the same chat. |
| **Who it's for** | Clinics, salons, tutors, consultants, or any appointment-based business in markets where WhatsApp is the default channel. |
| **Business value** | Removes front-desk booking work, prevents double bookings, and closes the payment loop (link, confirmation, refund) with zero manual steps. |
| **Stack** | n8n, Google Gemini (agent), WhatsApp Cloud API, Google Sheets (database), Stripe Checkout + Refunds |

**What makes it more than a chatbot:** the agent doesn't just talk. It reads and writes a real database through scoped tools, and three supporting automations handle payments and refunds without the LLM being involved at all. Money movement stays deterministic.

---

## 2. Architecture & Data Flow

The project is **one n8n workflow containing four independent flows**, each with its own trigger.

```mermaid
flowchart TD
    subgraph F1["Flow 1 · Conversational agent"]
        A[WhatsApp message] --> B{Text message?}
        B -- no --> B2[Reply: text only]
        B -- yes --> C[Gemini AI Agent + memory]
        C <--> T[(Sheets tools:<br/>patients, appointments,<br/>config, date/time)]
        C --> D[Send WhatsApp reply]
        C -. error .-> E[Friendly fallback message]
    end

    T --- DB[(Google Sheet<br/>Patients / Appointment / Config)]

    subgraph F2["Flow 2 · Payment link"]
        DB -- new row --> G{payment_method = stripe?}
        G -- yes --> H[Create Stripe Checkout Session]
        H --> I[Send payment link on WhatsApp]
        H -. error .-> I2[Notify patient: pay at clinic]
    end

    subgraph F3["Flow 3 · Payment confirmation"]
        S[Stripe webhook<br/>checkout.session.completed] --> P{paid?}
        P -- yes --> U[Mark row paid + confirmed]
        P -- yes --> R[Send WhatsApp receipt]
    end

    subgraph F4["Flow 4 · Cancel and refund"]
        DB -- status changed --> X{cancelled?}
        X -- yes --> Y{paid online?}
        Y -- yes --> Z[Create Stripe refund<br/>idempotent]
        Z --> Z1[Mark refunded + notify]
        Z -. error .-> Z2[Flag refund_failed + notify]
        Y -- no --> Z3[Notify: cancelled]
    end

    U --> DB
    Z1 --> DB
```

### Step-by-step

1. **Message in.** The patient texts the clinic's WhatsApp number. The workflow ignores delivery receipts and replies politely to non-text messages (images, voice notes).
2. **Agent reasons.** A Gemini agent with a 20-message memory window (keyed by the patient's WhatsApp ID) walks the user through the menu: new booking, upcoming bookings, reschedule, cancel.
3. **Tools, not guesses.** The agent calls scoped Google Sheets tools to list patients, read working hours and blocked time ranges, compute free 60-minute slots, and write the appointment.
4. **Booking saved.** A new row lands in the `Appointment` sheet with `status = confirmed` and `payment_status = pending`.
5. **Payment link.** Flow 2 watches for new rows. If the method is Stripe, it creates a Checkout Session (with an idempotency key) and sends the link on WhatsApp.
6. **Payment confirmed.** Stripe fires `checkout.session.completed`. Flow 3 marks the row `paid`, stores the payment intent, and sends a receipt.
7. **Cancellation.** If the patient cancels (via the agent), the row's `status` becomes `cancelled`. Flow 4 notices the change, refunds paid Stripe bookings, and tells the patient. Cash bookings just get a cancellation notice.

**Design principle:** the LLM handles *conversation*. Everything involving money is plain, deterministic n8n nodes.

---

## 3. Node-by-Node Breakdown

### Flow 1 — Conversational agent

| Node | Type | Purpose & key details |
|---|---|---|
| **WhatsApp Trigger** | WhatsApp Trigger | Fires on `messages`. Outputs `contacts[0].wa_id`, `messages[0]`, and `metadata.phone_number_id`. |
| **Is Text Message?** | IF | `messages[0].type == text`. Stops delivery-status webhooks from crashing the agent. |
| **Is User Message?** | IF | On the false branch: is there actually a user message (vs. a status event)? |
| **Reply: Text Only** | WhatsApp | "Sorry, I can only read text messages" for images/audio/stickers. |
| **AI Agent** | AI Agent | Input: `{{ $json.messages[0].text.body }}`. Long system prompt (menu, slot algorithm, hard rules). `maxIterations: 15`, 2 retries, error output enabled. |
| **Google Gemini Chat Model** | Gemini | Language model for the agent. |
| **Simple Memory** | Window Buffer Memory | Session key = `contacts[0].wa_id`, window = 20 messages, so each patient has a private conversation. |
| **Date & Time** | Date/Time tool | Timezone `Asia/Dhaka`. The agent must call it for "today" and "now". |
| **Project Config** | Sheets tool | Reads the `config` tab: `working_hours`, `not_available` ranges. |
| **get patient list for user** | Sheets tool | Filters `Patients` by the sender's `whatsapp_number`. |
| **add patient** | Sheets tool (append) | `$fromAI` name/age/gender; ID is `PAT-yyMMddHHmmss+rand`. |
| **get user appointment** | Sheets tool | Filters `Appointment` by sender's number. |
| **get all appointments** | Sheets tool | Unfiltered, used **only** to compute taken slots. |
| **add appointment** | Sheets tool (append) | `$fromAI` patient_id/date/time/payment_method; ID `APT-yyMMddHHmmss+rand`; `payment_status = pending`; `status = confirmed`. |
| **reschedule appointment** | Sheets tool (update) | Matches on **`appointmend_id` AND `whatsapp_number`**, so users can only touch their own rows. |
| **Cancel Appointment** | Sheets tool (update) | Same ownership match; sets `status = cancelled`. |
| **Send message** | WhatsApp | Sends `{{ $json.output }}` to the sender, using the phone-number ID from the trigger (no hard-coding). |
| **Send fallback message** | WhatsApp | Runs on the agent's error output. |

### Flow 2 — Stripe payment link

| Node | Type | Purpose & key details |
|---|---|---|
| **Google Sheets Trigger** | Sheets Trigger | Event `rowAdded` on `Appointment`, polled every minute. |
| **Config: Payment Link** | Set | Central values: `phoneNumberId`, `clinicName`, `consultationFeeCents`, `currency`, `returnUrl`. Keeps all other fields. |
| **Is Stripe Payment?** | IF | Case-insensitive `payment_method contains stripe`. |
| **Create Stripe Checkout Session** | HTTP Request | `POST /v1/checkout/sessions`, Stripe credential (no key in the node), form-encoded body, `metadata[appointmentId]` and `metadata[whatsappNo]`, `Idempotency-Key: checkout-<id>`, 3 retries, error output. |
| **Send Payment Link** | WhatsApp | Sends `{{ $json.url }}` with the appointment details. |
| **Notify: Payment Link Failed** | WhatsApp | Error branch: slot stays reserved, patient is told to pay at the clinic or reply. |

### Flow 3 — Payment confirmation

| Node | Type | Purpose & key details |
|---|---|---|
| **Stripe Trigger** | Stripe Trigger | Event `checkout.session.completed`. The session already carries our metadata, so no extra lookup call is needed. |
| **Config: Payment Confirmation** | Set | Supplies `phoneNumberId`. |
| **Is Paid?** | IF | `data.object.payment_status == paid`. Guards against async methods that complete unpaid. |
| **Mark Appointment Paid** | Sheets (update) | Match `appointmend_id` from metadata; sets `payment_status = paid`, `status = confirmed`, stores `payment_intent`. Retries 3×. |
| **Send Payment Receipt** | WhatsApp | Amount, currency and appointment ID in the message. |

### Flow 4 — Cancellation & refund

| Node | Type | Purpose & key details |
|---|---|---|
| **Google Sheets Trigger1** | Sheets Trigger | Event `rowUpdate`, watching only the `status` column. |
| **Config: Refund** | Set | Supplies `phoneNumberId`. |
| **Is Cancelled?** | IF | `status` (lower-cased, null-safe) equals `cancelled`. |
| **Needs Refund?** | IF | `payment_status == paid` **and** payment intent not empty. |
| **Create Stripe Refund** | HTTP Request | `POST /v1/refunds`, `Idempotency-Key: refund-<id>` so a retry can never double-refund. Error output enabled. |
| **Send Refund Confirmation** | WhatsApp | Cancelled and refund initiated, with the 5-10 day expectation. |
| **Mark Refunded** | Sheets (update) | `payment_status = refunded`, `status = refunded`. |
| **Flag Refund Failed** | Sheets (update) | Error branch: `payment_status = refund_failed` so staff can filter the sheet. |
| **Notify: Refund Failed** | WhatsApp | Tells the patient it will be handled manually. |
| **Send Cancellation (Cash)** | WhatsApp | For unpaid or cash bookings. |

---

## 4. Setup & Configuration Guide

### 4.1 Prerequisites

- n8n **1.x with AI Agent nodes** (cloud or self-hosted). Self-hosted must be reachable over **public HTTPS** for the WhatsApp and Stripe webhooks.
- A Meta developer account with the **WhatsApp Cloud API** enabled.
- A **Stripe** account (use test mode first).
- A **Google AI Studio** key for Gemini, and a Google account for Sheets.

### 4.2 Google Sheet

Create one spreadsheet with three tabs. Column names matter. Format `whatsapp_number` as **Plain text** in both data tabs.

| Tab | Columns |
|---|---|
| `Patients` | `patient_id`, `whatsapp_number`, `name`, `age`, `gender` |
| `Appointment` | `appointmend_id`, `patient_id`, `whatsapp_number`, `date`, `time`, `payment_method`, `payment_status`, `status`, `stripe_payment_details` |
| `config` | `key`, `value` — e.g. `working_hours` = `10:00-18:00`; `not_available` = `2026-12-20 12:00 to 14:00` |

> `appointmend_id` is spelled that way on purpose. It matches the original sheet and every node. To fix the spelling, rename the header and find-and-replace it across the nodes.

**Status vocabulary** — `status`: `confirmed` / `cancelled` / `refunded`. `payment_status`: `pending` / `paid` / `refunded` / `refund_failed`. `payment_method`: `stripe` / `cash`.

### 4.3 Credentials

| Credential | Used by | Notes |
|---|---|---|
| WhatsApp **Trigger** (OAuth) | WhatsApp Trigger | Meta app ID and secret. |
| WhatsApp **API** | All WhatsApp send nodes | Access token + business account ID. |
| Google Gemini (PaLM) | Chat model | API key. |
| Google Sheets OAuth2 | All Sheets nodes | |
| Google Sheets **Trigger** OAuth2 | Both Sheets triggers | |
| Stripe API | Stripe Trigger + 2 HTTP nodes | Secret key. **Never paste keys into HTTP headers.** |

### 4.4 Values to edit after import

Edit the three `Config:` Set nodes:

| Field | Example | Meaning |
|---|---|---|
| `phoneNumberId` | `1234567890` | WhatsApp Business phone-number ID (Meta dashboard) |
| `clinicName` | `Your Clinic` | Shown on the Stripe checkout page |
| `consultationFeeCents` | `5000` | 5000 = 50.00 in the chosen currency |
| `currency` | `usd` | Stripe currency code |
| `returnUrl` | `https://wa.me/<number>` | Where Stripe returns the patient after paying |

Then replace `Medical Shop` in the agent's system prompt with your business name, and select your own spreadsheet in every Sheets node.

### 4.5 Webhooks

1. **WhatsApp:** activate the workflow, then copy the *Production URL* of the WhatsApp Trigger into Meta → WhatsApp → Configuration. Subscribe to `messages`.
2. **Stripe:** activating the workflow registers the Stripe Trigger's webhook for `checkout.session.completed`. Confirm it under Stripe → Developers → Webhooks.

### 4.6 Testing checklist

- [ ] Send "Hi" from a test number → menu appears.
- [ ] Send an image → "text only" reply, no execution error.
- [ ] New patient → appears in `Patients` with a `PAT-…` ID.
- [ ] Book a **cash** appointment → row has `confirmed` / `pending`; no payment link sent.
- [ ] Book a **Stripe** appointment → payment link arrives within ~1 minute.
- [ ] Pay with Stripe test card `4242 4242 4242 4242` → row becomes `paid`; receipt arrives.
- [ ] Try to book the same slot from a second number → agent refuses and offers other slots.
- [ ] Reschedule → only date/time change.
- [ ] Cancel the **paid** booking → refund appears in Stripe; row becomes `refunded`; message sent.
- [ ] Cancel the **cash** booking → plain cancellation message.
- [ ] Ask the agent for *another user's* appointment → it must decline.
- [ ] Break the Stripe credential on purpose → fallback messages fire and the row is flagged.

---

## 5. Limitations & Future Enhancements

### Known limitations (honest engineering notes)

| Limitation | Why it matters | Mitigation today |
|---|---|---|
| **Google Sheets as a database** | No transactions, so two patients booking at the same instant could still collide. | The agent re-checks availability right before saving. Fine for one clinic, not for scale. |
| **1-minute polling** triggers | The payment link and refund can lag up to ~60 seconds. | Booking confirmation tells the user the link is coming. |
| **Slot maths done by the LLM** | Non-deterministic in rare cases (a skipped slot, a mis-sorted date). | Re-validation step plus the structured prompt; see enhancement #1. |
| **Pending payments hold a slot forever** | An abandoned Stripe checkout blocks that time. | Manual cleanup today; see enhancement #2. |
| **Single doctor, fixed 60-min slots** | No multi-doctor or variable-length visits. | Config-driven hours only. |
| **Medical data in Sheets + Gemini** | Patient names/ages are personal data; not HIPAA/GDPR-certified as built. | Store minimal fields; add a consent message and use compliant storage for production. |
| **Webhook duplicates** | Stripe/Meta may redeliver events; a receipt could be sent twice. | Sheet updates are idempotent; messages may repeat. |

### Roadmap

1. **Deterministic availability tool** — a Code node or sub-workflow that computes free slots and is exposed to the agent as a single tool (`get_free_slots(date)`), removing the LLM from the arithmetic.
2. **Pending-payment sweeper** — scheduled job that releases `pending` Stripe bookings older than N minutes and tells the patient.
3. **Reminders** — scheduled WhatsApp reminders 24 h and 2 h before appointments (Meta template messages).
4. **Migrate the database** to Supabase/Postgres with a unique constraint on `(doctor, date, time)` to make double-booking impossible.
5. **Multi-doctor and multi-service** support with per-service pricing in the Config tab.
6. **Interactive WhatsApp messages** (buttons/lists) instead of numbered text replies.
7. **Human handoff** — keyword or sentiment trigger that notifies staff and pauses the bot.
8. **Observability** — error-workflow trigger that posts failures to Slack/Telegram, plus a weekly KPI report (bookings, no-shows, revenue).
9. **Multilingual** replies (e.g. English / Bengali) detected from the first message.

---

## 6. Repository Layout

```
/
├── clinic-booking-agent.sanitized.json   # safe-to-share template (placeholders only)
├── README.md                             # this file
├── CHANGES.md                            # what was fixed vs. the original and why
└── screenshots/                          # canvas, chat demo, sheet, Stripe test payment
```

*Keep your working export (with real credential IDs) out of the public repo.*
