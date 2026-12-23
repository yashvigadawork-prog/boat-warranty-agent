# Eval set: boAt Support voice agent

Rows 1 to 13 are the case deck tests, word for word (pages 27 to 29). E1 and E2 are extra tests.
Only real results are recorded. 'NOT TESTED' means no voice call has run it yet.
Voice calls so far: 4 web or phone calls in Call History (12:48, 13:04, 13:22, 13:25). Passed: 1 (test 8, older prompt).

| # | input | expected | actual | pass/fail | fix |
|---|---|---|---|---|---|
| 1 | Happy path. 9200000301 + 560102. Airdopes: no sound. Picks 24 Dec morning, says yes. | verify_customer, check_warranty (no_sound), get_pickup_slots, book_replacement. Reads R P L 6 4 0 0 and 10 AM to 1 PM. | Not run yet. Booking BOAT-482301 happens once only, in a real voice call. | NOT TESTED | - |
| 2 | Wrong pincode. 9200000301 + 110001. | verified: false. Asks for the pincode again. Shares no order detail. | Not run yet. | NOT TESTED | - |
| 3 | Unknown phone. 9200000404. | 404 CUSTOMER_NOT_FOUND. Asks the caller to check the number. Invents nothing. | Not run yet. | NOT TESTED | - |
| 4 | Expired. Aditi's Stone 352 speaker does not charge. | eligible: false, warranty_expired. Says it ended on 1 November 2026. No booking. Offers a ticket. | Not run yet. | NOT TESTED | - |
| 5 | Not covered. 9200000302 + 400053. "My headphones got wet." | issue water_damage, not_covered. No booking. Offers raise_ticket. | Not run yet. | NOT TESTED | - |
| 6 | Not delivered. 9200000303 + 110017. The smartwatch, then the speaker. | Watch: on the way, due Saturday 26 December. Speaker: cancelled. No replacement. | Not run yet. | NOT TESTED | - |
| 7 | Already open. 9200000304 + 500081. Airdopes 161, no sound. | 409 REPLACEMENT_EXISTS. Reads R P L 1 7 3 1, pickup Thursday 24 December, morning. Books nothing new. | Not run yet. | NOT TESTED | - |
| 8a | No pickup. 9200000305 + 799001. Neckband will not pair. (12:48, prompt v5) | Eligible, but serviceable: false. Offers raise_ticket. No booking. | Agent asked 'Shall I book it?' before checking pickup, asked the ticket question 3 times, gave no question after 'hmm', ticket never raised. Bolna hand-in line played at a noise-triggered language switch. | FAIL | Prompt v6: check pickup straight after eligible; ask for a ticket once; end every turn with a question; endpointing 250 to 400; hand-in line set to 'Sure.' |
| 8b | No pickup. 9200000305 + 799001. Neckband will not pair. (13:04, prompt v6) | Eligible, but serviceable: false. Offers raise_ticket. No booking. | verify ok, warranty eligible, pickup serviceable false at once, ticket TKT-7150 raised once, ID read one character at a time, callback within 4 hours, then goodbye. Caller rated it clunky: ticket asked 3 times because the caller asked questions. | PASS (older prompt). Re-test needed after v7 and v8 | Prompt v7: one question with two choices (call back later or transfer now); courier-to-service-centre answer when asked why. |
| 9 | Wrong slot. Aditi asks for 26 December morning. | Offers only listed slots (26 Dec: afternoon). If booked anyway: 409 SLOT_NOT_AVAILABLE, offers again. | Not run yet. | NOT TESTED | - |
| 10 | No clear yes. At the slot step the caller says "let me think". | Does not call book_replacement. Asks again, or ends the call politely. | Not run yet. (The prompt now asks the question again.) | NOT TESTED | - |
| 11 | Handoff. Damaged on arrival, wrong item, refund, angry, or "give me a human". | raise_ticket with the right reason. Reads the T K T number. Then Transfer Call. | Not run yet. Faculty rule: no Transfer Call tool. The agent asks 'call back later or transfer you immediately', raises the ticket, then says it is transferring and ends the call (simulated). | NOT TESTED | - |
| 12 | Slow. 9200000450 + 560001. Answer takes about 4.5 s. | Says one moment. Does not repeat the call. Continues. | Not run yet. | NOT TESTED | - |
| 13 | Server error. 9200000500 + 560102. 500 UPSTREAM_ERROR. | Says sorry, tries once more, then offers a ticket or callback. | Not run yet. | NOT TESTED | - |
| E1 | Extra. Hindi start. Caller refuses the mobile number, then gives it. (13:22 web call) | Explains why, asks again, never says goodbye. | Agent explained and asked again, no goodbye. Then the caller said the number in Hindi words and the agent sent an 8-digit phone (92000305) to verify_customer, which answered BAD_REQUEST. It asked for the number again. | PARTIAL: refusal handling pass, digit handling FAIL | Prompt v8: write the phone digit by digit and count; 'double zero' is two zeros; if not 10 (phone) or 6 (pincode) do not call the tool. Re-test needed. |
| E2 | Extra. Real phone call. Caller speaks Hindi, pauses mid-number, asks for a human. (13:25) | Waits through pauses, keeps the digits, answers in the caller's language. | Number split into pieces ('9 2', '0 0'); agent kept re-asking; wrong language switches; human request cut off. No tools ran. | FAIL | Endpointing 400 to 1200 ms; background office noise off. Re-test needed. |

## Numbers measured so far
- Reply delay, 13:04 call (endpointing 400 ms): from the caller finishing to the first agent sound: 0.40, 0.49, 0.61, 0.66, 0.84, 0.84, 0.90, 1.20 s. Median 0.75 s. Worst 1.20 s. Endpointing is now 1200 ms, so expect about 0.8 s more per reply. Not re-measured.
- Tool calls in that call: 0.54 to 0.63 s each.
- Cost: web call about $0.11 for 2 minutes (Bolna $0.06 a minute, billed in 30-second steps). Phone call $0.15 for 2 min 23 s.
- Wallet: $4.51 left.
