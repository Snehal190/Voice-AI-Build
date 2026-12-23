# IndiGo flight rebooking voice agent

An outbound voice agent on Bolna. It calls a passenger whose flight is cancelled, verifies the booking, explains the cancellation, then rebooks one flight or raises a full refund.

Mesa School case study by Snehal Bandi. Mock API and mock data. Not affiliated with or endorsed by IndiGo.

**Bolna Agent ID:** `d9b4c67b-2e7c-4b3c-a2c6-223fda9fe6f0`

## Architecture

```mermaid
flowchart LR
  P[Passenger] <-->|phone or web call| V[Vobiz telephony / Bolna web call]
  V --> S[Speech to text<br/>Deepgram nova-3<br/>English and Hindi]
  S --> L[LLM<br/>gpt-4.1-mini<br/>temperature 0.2]
  L --> T[Text to speech<br/>ElevenLabs Turbo v2.5<br/>Tripti voice]
  T --> V
  L <-->|4 custom functions| A[Mesa Sandbox airline API]
```

## Call flow

```mermaid
flowchart TD
  A[Welcome: change to your flight] --> B[PNR + last name]
  B --> C{get_booking}
  C -->|not found, 1st time| B
  C -->|not found, 2nd time| H[Handover line, hang up]
  C -->|cancelled| D[get_alternative_flights]
  D --> E[Apology, reason, flights with free seats]
  E -->|picks one| F{Clear yes?}
  F -->|no or vague| E
  F -->|yes| G[rebook_flight: read back flight, date, time, seat]
  E -->|declines all| R{Yes to refund?}
  R -->|yes| S[refund_booking: read back amount and number]
  R -->|no| H
  G --> Z[Closing and hang up]
  S --> Z
```

## Files

| File | What it is |
|---|---|
| `prompt.md` | Agent prompt |
| `tools/` | The four Bolna custom functions. The class key is removed |
| `test_log.md` | Test results, including failures |
| `one_pager.md` | Latency, cost and business case |

## Setup

1. Create an agent in Bolna. Set English as default and add Hindi.
2. Paste `prompt.md` into the Canvas.
3. In Tools, choose Write manually and paste each file from `tools/`. Replace `YOUR_CLASS_KEY`.
4. Set the model to gpt-4.1-mini, temperature 0.2, 400 tokens.
5. Save, then test in Chat with the seed record SB7K2P, Sharma.

## Design choices

- **Consent before action.** `rebook_flight` and `refund_booking` run only after a clear yes. Never both for one booking.
- **Nothing shared before verification.** If the passenger is worried, the agent may say only that their flight is cancelled, with no flight, date, route or reason.
- **Handover is simulated.** On the mentor's instruction, the agent says the transfer line and hangs up. Bolna's Transfer Call tool is not used.

## Known limits

- The agent sometimes asks again for a last name that came in the same message as the PNR.
- Bolna is retiring gpt-4.1-mini on 31 December 2026, so the model must be changed and retested.
- The mock API does not save changes and does not block a rebooking followed by a refund. The prompt is the only guard.
- Tool waiting lines are in English, even on Hindi calls.
