# One pager: boAt warranty replacement voice agent

**Use case:** boAt customer calls support with a faulty product. The agent (Riya) verifies phone and pincode, checks the warranty, books a free replacement pickup after a clear yes, or raises a ticket. English and Hindi.

**How it works:** caller > speech to text (Deepgram nova-3 English, Sarvam saaras:v3 Hindi) > AI model (OpenAI gpt-5.4-mini) > text to speech (ElevenLabs Turbo v2.5) > tools (verify customer, order status, warranty, pickup slots, book replacement, raise ticket) > mock D2C API. Built on Bolna.

**Handoff:** simulated. The caller picks "specialist calls back later" or "transfer you immediately". A ticket is raised first (ticket number plus callback time). For "transfer" the agent says it is transferring and ends the call. There is no Transfer Call tool.

**Real results (23 Dec 2026, Bolna Call History)**
- 4 real voice calls (3 web, 1 phone). 1 passed (test 8, no pickup), 2 failed, 1 partly passed. The other 12 case-deck tests were NOT run by voice. See test_log/eval_set.md.
- Reply delay, 13:04 call: median 0.75 s, worst 1.20 s (measured before the pause wait was raised from 0.4 s to 1.2 s, so expect about 0.8 s more; not re-measured). Tool calls 0.54 to 0.63 s.
- Cost: web call about $0.11 for 2 minutes; phone call $0.15 for 2 min 23 s ($0.06 a minute, billed in 30-second steps).
- Fixes made after real calls (not re-tested): check pickup before talking booking; ask for a ticket once as one choice; wait 1.2 s of silence; count phone digits before calling the system; background noise off.

**Business case (all estimates, sources in deck/pitch_deck_content.md):** AI cost per call about Rs 21.60 (4 min x $0.06 x Rs 90) against about Rs 95 for a human call. At 10,000 calls a month with 60% finished without a human: about Rs 3.54 lakh saved a month, payback under 1 month.

**Folder:** prompt_english_v8.md (the live prompt; the Hindi lines are marked for translation inside Bolna), tools/ (tool JSON, key removed), test_log/ (eval set).
