# Setup guide

## 1. Calendar (Cal.com)
1. Create an event type (e.g. "Free consultation", 30 min) and set working hours + timezone.
2. Note the **event type ID** and create an API key (Settings → Developer → API keys).

## 2. n8n
1. Import `n8n/post-call-workflow.json`.
2. Connect Google Sheets + Slack credentials, set the sheet ID and channel.
3. Add two small webhooks (`/check-availability`, `/book-appointment`) that call the Cal.com endpoints shown in `agent/tools.json` using your API key from n8n credentials.
4. Activate the workflows and copy the production webhook URLs.

## 3. Voice agent (Vapi / Retell / ElevenLabs)
1. Create an agent, paste `agent/system-prompt.md` and fill the placeholders.
2. Add the two tools from `agent/tools.json` with your webhook URLs.
3. Set the end-of-call / post-call webhook to the n8n `end-of-call` URL.
4. Pick a voice and set max call length (e.g. 10 min) to cap cost.

## 4. Phone number
Buy a number in the platform, or connect your own via SIP trunk (Telnyx, SignalWire, Twilio, or a 3CX / Asterisk PBX). Optionally forward the office line to it after hours.

## 5. Test checklist (before go-live)
- [ ] Caller books a slot → booking appears in Cal.com with correct timezone
- [ ] Caller asks for a time that is taken → agent offers alternatives, doesn't double-book
- [ ] Caller asks for a human → transfer works
- [ ] Calendar API down → agent takes a message instead of inventing a slot
- [ ] Caller interrupts mid-sentence → agent stops and listens
- [ ] Post-call row lands in Sheets and Slack alert arrives
- [ ] Price / policy question the prompt doesn't cover → agent doesn't make it up
