# Project plan and roadmap

**Story:** a delivery rescue agent that can prove it never books twice, never promises money and never ignores STOP, even while the systems around it fail.

## What the product does

A cash-on-delivery order fails (an "NDR"). The agent messages the customer in English, Hinglish, Hindi or Tamil, works out what they want, and writes the fix into the courier's system (the TMS). The desk sees every chat, why each decision was made, and can take over at any time.

## Phases

Each phase ends with the `phase-gate` skill.

1. **Discovery.** Problem, users, today's process, success metrics, scope and risks. `docs/discovery.md`.
2. **TMS integration.** Client with retries, rate limit, pagination and idempotent writes that can never double-book. `tms.py`.
3. **Conversation.** Five failure reasons, four languages, confirmation, one reminder, and write-back with a full timeline. `engine.py`, `messages.py`.
4. **Console.** Live list, filters, chat, takeover, metrics and a pause switch. `/today`, `/cities`, `/console`.
5. **Safety.** Masking, no promises, STOP, desk correction, brand rules. `privacy.py`, `checker.py`.
6. **Proof.** Reliability page, quality page, safety checker and evals. `docs/eval-report.md`.

## Acceptance checks

- Both evaluation endpoints work on the public HTTPS link.
- A lost TMS response still gives exactly one write.
- Restarting the server mid-chat loses nothing.
- No phone number or address reaches a model or a log.
- With failures switched on, 100 chats give zero double bookings.

## Cut order (if time is short)

1. Desk approval mode, 2. reliability page (keep its tests), 3. sorting by rupees, 4. incident note, 5. quality page (keep the report).

Never cut: evaluation API, single booking, STOP, masking, takeover, metrics, documents.

## Next

- Native-speaker review of the Hindi and Tamil templates.
- Real WhatsApp and a phone provider behind the call.
- Delivery results from the courier (the TMS does not report them today, so "rescued" currently means "agreed and booked").
