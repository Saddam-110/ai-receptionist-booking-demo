# AI Receptionist with Live Appointment Booking

A reference setup for an AI voice receptionist that answers calls, qualifies the caller, checks real calendar availability and books the appointment **during the call**, then pushes a summary to your team.

Built with **Vapi / Retell / ElevenLabs Agents** + **Cal.com** + **n8n**. The same pattern runs in production on [TechsoulPRO](https://techsoulpro.com).

> This repo contains the agent prompt, tool definitions and the n8n post-call workflow. No API keys or customer data are included. Replace the placeholders with your own.

---

## The problem

Small businesses (clinics, home services, agencies) miss 20-40% of inbound calls: after hours, at lunch, or when the line is busy. Most of those callers don't leave a voicemail. They call the next business on the list.

## What the agent does

1. Answers every call 24/7 with a natural voice
2. Asks the right questions (name, need, urgency, preferred time)
3. Calls `check_availability` → reads open slots from Cal.com in real time
4. Offers 2-3 slots, confirms one, calls `book_appointment`
5. Transfers to a human if the caller asks, or the case is urgent
6. After the call, n8n logs the summary to Google Sheets / CRM and alerts the owner on Slack or WhatsApp

## Architecture

```mermaid
flowchart LR
    C[Caller] -->|phone call| T[Phone number / SIP trunk]
    T --> A[Voice agent<br/>Vapi · Retell · ElevenLabs]
    A -->|tool: check_availability| CAL[Cal.com API<br/>GET /v2/slots]
    A -->|tool: book_appointment| CALB[Cal.com API<br/>POST /v2/bookings]
    A -->|transfer| H[Human / office line]
    A -->|end-of-call webhook| N[n8n workflow]
    N --> S[Google Sheets / CRM]
    N --> M[Slack / WhatsApp alert]
```

## Repo contents

| Path | What it is |
|------|------------|
| `agent/system-prompt.md` | Receptionist prompt: persona, call flow, booking rules, guardrails |
| `agent/tools.json` | Tool definitions (`check_availability`, `book_appointment`) for the voice platform |
| `n8n/post-call-workflow.json` | Import into n8n: webhook → normalize → Google Sheets + Slack alert |
| `docs/setup.md` | Step-by-step setup and test checklist |

## Design decisions

- **Real availability, never guessed.** The agent is not allowed to promise a time it hasn't read from the calendar.
- **Confirm before booking.** Name, phone, date/time are read back to the caller first.
- **Short turns.** Prompts keep answers to 1-2 sentences so the agent doesn't talk over callers.
- **Fail safe.** If a tool errors, the agent takes a message and promises a callback instead of inventing an answer.
- **Client owns everything.** Phone number, voice account, calendar and n8n stay in the client's accounts.

## Typical cost (rough, per minute of call)

| Part | Approx. |
|------|---------|
| Voice platform (STT + LLM + TTS) | $0.07-0.12 |
| Phone number + minutes (US) | $0.01-0.02 |
| Cal.com, n8n self-hosted | $0 |

## Need this for your business?

I set this up end to end: agent, phone number, calendar, CRM and alerts, tested with real call scenarios before go-live.

- Website: [techsoulpro.com](https://techsoulpro.com)
- How it works: [techsoulpro.com/how-it-works](https://techsoulpro.com/how-it-works)

## License

MIT
