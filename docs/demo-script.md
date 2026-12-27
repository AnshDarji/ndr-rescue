# 3-minute demo — script and storyboard

Target: 2:45–3:00, one take, voice over while the screen records. Use the live link
https://15-134-193-137.sslip.io (console login `ops` / `caa965b60f`).

## 0:00–0:20 · The overlooked problem

Show the landing page. Say:

> "Cash-on-delivery orders fail all the time — about 18% of them. The support desk only reaches a third of these customers, usually after the courier has already sent the parcel back. And when a system just retries a failed booking, it can send a second van to a customer who never asked for one. That's the problem nobody solved: not 'notify the customer', but actually recover the delivery — correctly, once, and in their language."

## 0:20–0:40 · What this agent does

> "This is an AI agent that does the whole recovery loop. It reads the courier's feed, messages the customer in English, Hinglish, Hindi or Tamil, understands what they want, and writes the fix back into the courier's system. And it has one hard rule: it writes nothing without a clear yes. So it can never double-book, never promise money, and never ignore STOP."

## 0:40–2:15 · Live demo (the proof)

Show "Try it as a customer" → start a chat.

1. Type **"kal subah bhej do"**, then **"haan"**.
   > "It understood Hinglish, asked one clear question, and only booked after the yes. Watch the courier's own record — exactly one booking."

2. Toggle **"Break the courier system"**, repeat.
   > "Now the courier system loses its answer twice. The record still shows exactly one booking. That's the idempotency guarantee — a lost answer can never create a second van."

3. Type Hindi or Tamil script: **"कोई आया ही नहीं, मैं घर पर था"**.
   > "It replies in the same script and leaves a note for the courier that nobody came."

4. Click **"See every decision"**.
   > "Every step is stored and explained: what the customer said, what it understood, which rule decided, and what was written."

5. Open the console, find the order, press **"Reply to the customer"**, type **"10% off"**.
   > "A human can't promise money by accident either — it's blocked, and the console offers a safe sentence in the customer's language instead."

## 2:15–2:45 · Under the hood

Show a quick diagram or the ARCHITECTURE.md mermaid, then the Tests page (`/proof`).

> "The interesting part is the split. The AI understands — but plain code decides. A write, a yes, a date, an address, money: none of it is ever left to the model. The model only reads masked text and picks from a fixed list. Everything else is deterministic rules, so it's private, fast and testable."
>
> "And it's tested hard: 300 of 300 sample chats, zero double bookings with 30% of courier calls failing, the server killed three times mid-chat, four thousand random rounds of failures, and a safety checker over sixteen thousand states."

## 2:45–3:00 · Close

> "One rescue costs about ₹1.21 — and a return costs the brand ₹150. That's the difference. It's built for the AI Agent Hackathon 2026, open innovation: an agent that makes a real, overlooked problem disappear."

## Recording notes

- Record at 1080p, browser at full width; hide bookmarks/toolbar.
- Keep the console login visible only if you want to show the desk view — otherwise it's fine to stay on the customer side.
- If you flub a line, keep recording and cut in post; the timestamps above are the structure, not a hard script.
