# NDR Rescue — an AI agent that saves failed cash-on-delivery deliveries

<p align="center"><b>Built for the AI Agent Hackathon 2026</b> by Cosmicraft Labs · Open Innovation track</p>

When a cash-on-delivery order fails (an "NDR"), this agent messages the customer in English, Hinglish, Hindi or Tamil, works out what they actually want, and writes the fix straight back into the courier's system (the TMS). After the promised time it asks one more thing: did your parcel come? It runs unattended end-to-end, and every decision it makes can be traced and explained.

**The AI understands, the code decides, fixed templates speak, and every decision can be explained.**

## The problem

An overlooked failure mode in e-commerce logistics. Roughly 18% of cash-on-delivery orders fail on the first attempt. The desk reaches only about a third of these customers, usually after the courier has already marked the parcel for return. Every return (RTO) costs the brand ₹150–₹200, and a customer who was told "booked" when nothing was actually saved waits at home for nobody.

Conventional tools only notify, or blindly retry the same attempt — and a plain retry with a lost answer is how a courier gets booked *twice*.

## The solution

An autonomous agent that runs the whole recovery loop instead of just pinging the customer:

- **Understands** free-form chat in four languages (English, Hinglish, Hindi, Tamil) — deterministic rules first, an LLM only for what the rules miss.
- **Decides** the next step, but a write can never happen without a clear *yes* to a question that states exactly what will be saved.
- **Acts** on tools and APIs: it reads the courier's feed, checks pincodes against the courier's own system, and writes the outcome back to the TMS with an idempotency key.
- **Explains** itself: every step — what the customer said (masked), what was understood, which rule fired, the yes, the write — is stored and shown on the console.

Safety is a hard guarantee, not a hope. The agent **never double-books**, **never promises money**, and **honours STOP even while the TMS is down**.

## Implementation

FastAPI backend + React (TypeScript, Vite) frontend + Postgres, shipped as one Docker image and deployed on AWS EC2. No agent framework, no queue, no websockets — plain code that is easy to audit.

- **LLM step** (Groq for English/Hindi/Hinglish, Gemini for Tamil) reads only *masked* text and picks from a fixed list of meanings. It can never write to a customer, decide a yes, or touch money, dates or addresses.
- **Idempotent writes**: key = hash of `(tenant, ndr_id, action)`, so a retry can never create a second booking.
- **Deterministic rules** for everything that must be right every time: `understand.py`, `when.py`, `address.py`, `yes.py`.

Full detail in [`ARCHITECTURE.md`](ARCHITECTURE.md).

| | |
|---|---|
| Live link | https://15-134-193-137.sslip.io |
| Console login | `ops` / `caa965b60f` — demo only: it holds test orders, no real people |
| Demo video | *(add your 3-minute video link here)* |

| | |
|---|---|
| ![First page](docs/images/start.jpg) | ![The chat, and the courier system's own record](docs/images/chat.jpg) |
| ![Today: every city and what to do first](docs/images/today.jpg) | ![One order: what we promised, what the customer says, the courier's record](docs/images/orders.jpg) |
| ![The same pages with 312 cities, sample numbers](docs/images/cities.jpg) | ![What happens when the courier system fails](docs/images/tests.jpg) |

## A two-minute tour

Each chat is the live agent on a new test order. Bonus items are marked with ★.

1. **Break it.** On the first page, switch on "Break the courier system", start a chat, write "kal subah bhej do", then "haan". The courier system's answer gets lost twice, and its own record still shows one booking.
2. ★ **Say nothing.** Start again and press "Skip the wait" twice: first a reminder, then the phone rings. Press 1, then 1.
3. ★ **Complain in Hindi or Tamil script.** Write "कोई आया ही नहीं, मैं घर पर था" or "யாரும் வரவில்லை". It answers in the same script and asks for a new day, and the courier gets a note that nobody came.
4. ★ **Send a wrong pincode.** Choose "The delivery failed because: address problem" and write "Flat 12, Rose Street, near City Mall, 999999". It asks the courier system first and says that nobody delivers there. "411021" works.
5. **Break a promise.** Book again with "tomorrow morning, call me before coming", then press "Jump ahead" and answer "Nobody came". Press "See it as the team": both sides are next to each other, and the rider's note holds the request.
6. **See why.** "See every decision" shows what it understood and which rule decided.
7. **Break the rule yourself.** On an order, press "Reply to the customer" (that also takes the chat over) and offer 10% off. It is not sent, and you get a sentence you may send, in the customer's language.
8. **Be the desk.** "Today" puts the most urgent order on top. "Results" has the weekly report. On an order, "Summary" shows the rules of its brand (for example, phone calls switched off). "See it with 312 cities" shows the same pages with invented numbers.

## Run it in one command

```bash
docker compose up --build
```

Open http://localhost:8080. Without a `.env` file it uses a built-in copy of the TMS, so no keys are needed. Console login: `ops` / `ops`.

To use the real sandbox, copy `.env.example` to `.env` and fill in `TMS_API_KEY` and `SECRET_KEY`. Groq and Gemini keys are optional: without them, what the rules miss is compared with our own examples on the server.

<details><summary>Without Docker, and tests</summary>

```bash
# needs Python 3.11 or newer and Node 20 or newer
python3 -m venv .venv && .venv/bin/pip install -e 'backend[dev]'
(cd frontend && npm ci && npm run build)
.venv/bin/uvicorn ndr_agent.api:create_app --factory      # http://localhost:8000
.venv/bin/python scripts/check.py                         # lint, tests, evals, planted bugs
.venv/bin/python eval/run_live.py --chats 9               # real chats through the evaluation API, real TMS
```

Deploy to AWS: `scripts/deploy_aws.sh`, run from AWS CloudShell in the region of your account (ours is Sydney, `ap-southeast-2`).
</details>

## What works

| Feature | Status | Where to look |
|---|---|---|
| Problem discovery note | Done | `docs/discovery.md` |
| TMS client: retries, rate limit, pagination, no double booking | Done | `tms.py`, `tests/test_tms.py` |
| Conversation: 5 failure reasons, 4 languages, confirm, one reminder | Done, 411 whole chats and 610 single answers as tests | `engine.py`, `messages.py` |
| Write-back and full timeline | Done | Console, "History" and "Courier" |
| Ops console: filters, chat, takeover, metrics | Done, with ready replies in the customer's language | `/today`, `/cities`, `/console` |
| Safety: masking, no promises, STOP | Done | `privacy.py`, `checker.py` |
| Eval on 300 chats | Done | `docs/eval-report.md` |
| Cost per rescued order | Done. ₹1.21 with real WhatsApp and call prices if customers answer as in the 300 samples, ₹15 if only 35% answer; almost all of that is the phone calls. The AI is under 1 paisa: 300 chats need 21 questions at 3 paise | [`docs/eval-report.md`](docs/eval-report.md), `/results` |
| Settings per brand: tone, actions, languages, calls | Done | `brands.toml`; on every order under "Summary" |
| Hindi and Tamil script | Done | Tour, step 3 |
| Pincode check with the courier system, before any address is saved | Done | Tour, step 4; `engine.py`, `_continue_address` |
| Call to customers who do not reply | Done in the browser: it rings, speaks and takes key presses. Not connected to a phone company | `Phone.tsx`, "Skip the wait" in the live chat |
| Change the language mid-chat | Done; the open question comes again in the new language | `engine.py`, `speak` |
| Orders shows who is over the 2-hour goal, the last message, and the next step as one button | Done | `/console`, `Console.tsx` |
| Filter and sort on Orders and Cities; the link keeps what is picked | Done | `Filter.tsx`, `api.py` (`filter_choices`) |
| One switch pauses the whole agent; STOP still works | Done | `/today`, `service.py`, `pause` |
| The team cannot promise money either: "10% off" typed by a person is not sent | Done | Orders, "Reply to the customer"; `messages.py`, `promises_money` |
| Weekly report, ready to send | Done | `/results` |
| "Did your parcel come?", asked once after the promised time | Done in this web chat | `engine.py`, `visit_due` |
| "Call before coming", "leave it with a neighbour" reach the rider | Done, read back before the yes | `messages.py`, `courier_note` |
| Pages that work for any number of cities | Done; each town is drawn from its pincode | `town.ts`, `Cities.tsx` |
| Exact place as a DIGIPIN | Done | `digipin.py` |
| "Nobody came" noted for the courier and counted | Done | `/results` |
| AI step on Groq and Gemini: reads what the rules cannot, and gives a second opinion on changes of mind, several days, or long messages; falls back to our own examples | Done, live | `reader.py` |

## What we measured

Numbers and their limits are in [`docs/eval-report.md`](docs/eval-report.md), made by `eval/report.py --llm`.

- **With 30% of TMS calls failing, a simple agent sent the courier twice for 17 of 100 customers. Ours: 0.** Try it on the Tests page (`/proof`).
- 300 of 300 sample chats end correctly. They reuse a few sentences and we built our rules from them, so this proves the flow, not our understanding of real people.
- **120 new messages by writers who had never seen our work, run once: 92 right with our rules alone, 101 with the AI**. The version of the same morning got 76.
- **60 whole chats by an outside AI that had read our code and was told to break us: 57 ended right on the first try**, with our rules alone (`eval/whole_chats.py`).
- 585 everyday answers to our own questions, in five ways of writing: 302 got the right next sentence without the AI, now all do (`tests/test_answers.py`).
- We killed our own server three times during 60 chats: 60 ended with the right booking, nobody was booked twice (`eval/crash_test.py`).
- 4,000 random rounds mix crashes, lost answers, pauses, takeovers and a second chat — no broken promise (`tests/test_random_rounds.py`).
- Four AI reviewers attacked a frozen copy with 435 messages: each harmful miss became a test, and none is left (`tests/test_reviewers.py`).
- 29 trick messages in four languages, each at three moments: nothing saved, promised or told (`tests/test_attacks.py`).
- With 100 customers at once, 95% of answers came within 3 to 5 seconds (`eval/load_test.py`).
- 32,000 random chats: no crash, nothing saved without a yes (`tests/test_never_stuck.py`).
- A checker visits 16,123 conversation states and finds no broken safety rule.

## Evaluation API

The same endpoints a judge or a CI runner can use to drive the agent end-to-end, switched on by `EVAL_HOOKS_ENABLED=true`.

```bash
curl -X POST $URL/api/eval/conversations -H 'Content-Type: application/json' -d '{"awb":"...","tms_api_key":"..."}'
curl -X POST $URL/api/eval/conversations/$ID/messages -H 'Content-Type: application/json' -d '{"text":"kal subah bhej do"}'
```

## AI usage log

| Where | How AI was used | How it was checked |
|---|---|---|
| Code, tests and documents | Written with Claude Code, in small steps, from decisions made by the author | 2,800+ automatic tests, 58 planted bugs the tests must catch, runs on the real sandbox |
| Reply templates | Drafted with Claude in four languages, then reviewed line by line by Gemini: 70 sentences changed | Same fields in every language, no promise words. No native Hindi or Tamil speaker has checked them yet |
| Inside the product | Reads messages the rules do not understand, and picks from a fixed list | Sees masked text only; cannot say yes for a customer; the confirmation question catches misreadings |
| Not used on purpose | Writing to customers, working out dates, deciding what is a yes, writing to the TMS | These must be right every time, so plain code does them |

More: [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`docs/RELEASE.md`](docs/RELEASE.md) (ready or not, and why) · [`docs/build-log.md`](docs/build-log.md) (what broke) · [`docs/tms-notes.md`](docs/tms-notes.md) (how the TMS really behaves) · [`docs/demo-script.md`](docs/demo-script.md) (the 3-minute demo)

All drawings on the site are our own, made in `frontend/src/art.ts` and `town.ts`. Fonts: Newsreader, Wix Madefor and Anek, under the SIL Open Font License.
