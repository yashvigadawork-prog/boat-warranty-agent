# Pitch deck content: boAt warranty replacement voice agent

Audience: boAt's head of customer support. 10 slides. Updated 23 Dec, 13:45 with real call results.
Fields marked **[ADD LINK]** are the only blanks left.

---

## 1. Title
**A working product, one call away**
boAt warranty replacement voice agent
Yashvi Gada · Section A

## 2. The problem
- Who calls: boAt customers with a faulty product.
- Why: they want a working product without a long wait.
- Today: warranty claims go through a web form. [1]
- Products: about ₹800 to ₹9,000 for most audio items. [2]
- How many: **10,000 replacement calls a month (estimate, boAt's number is not public).**
- Cost today: 10,000 × ₹95 = **₹9.5 lakh a month (estimate).** ₹95 is the middle of ₹60 to ₹130 per human call. [3]

## 3. Why voice AI, why now
- One call: verify, check warranty, pick a slot, book the free replacement.
- Answers at any hour, in English or Hindi.
- Cannot finish? It raises a ticket, reads the ticket number and gives a callback time. The caller chooses: a specialist calls back later, or "transfer now" (simulated in this demo).
- Already used in India: Meesho's AI bot takes about 60,000 Hindi and English calls a day. [4] Sony India uses a voice agent for service. [5]

## 4. Live demo
- Call it: **[ADD CALL LINK, confirm with exam team]**
- 60-second recording: **[ADD LINK]**
- Try: mobile 9200000301, pincode 560102, "my earbuds have no sound". (Test data, not real customers.)

## 5. Call flow (one diagram)
Happy path:
`Mobile + pincode → verify → which product, what is wrong → check warranty → pickup slots → read back → clear "yes" → book → read replacement number`

Three edge cases, as branches:
1. Wrong pincode → asks again → after two tries, shares nothing → asks: callback later or transfer now → raises a ticket.
2. Not covered or expired → says why → no booking → asks: callback later or transfer now → raises a ticket.
3. No pickup at the pincode → says it is covered → asks: callback later or transfer now → raises a ticket, reads the ticket number and callback time.

## 6. Under the hood
| Part | What we use |
|---|---|
| Speech to text | Deepgram nova-3 (English), Sarvam saaras:v3 (Hindi) |
| AI model | OpenAI gpt-5.4-mini |
| Text to speech | ElevenLabs Turbo v2.5 |
| Tools | verify customer, order status, warranty, pickup slots, book, raise ticket |
| API | Mock D2C API (test data) |
| Handoff | Simulated. The caller picks "callback later" or "transfer now". Either way a ticket is raised first (ticket number plus callback time). For "transfer", the agent says it is transferring and ends the call. No live transfer is built (no Transfer Call tool). In a pilot this connects to the real support line. |

## 7. Proof
Real voice calls on 23 Dec 2026, each checked in Bolna's Call History:
- **4 calls run** (3 web calls, 1 real phone call). **1 passed**, 2 failed, 1 partly passed.
- **12 of the 13 case-deck tests have not been run by voice yet.** We do not claim them.
- Reply delay (13:04 call): median **0.75 s**, worst **1.20 s**. Measured before we raised the pause wait from 0.4 s to 1.2 s, so expect about 0.8 s more per reply. Not re-measured.
- Tool calls: 0.54 to 0.63 s each.

| # | Test | Result |
|---|---|---|
| 1 | Happy path booking | Not run by voice yet |
| 2 | Wrong pincode | Not run by voice yet |
| 3 | Unknown number | Not run by voice yet |
| 4 | Warranty expired | Not run by voice yet |
| 5 | Water damage | Not run by voice yet |
| 6 | In transit, cancelled | Not run by voice yet |
| 7 | Replacement already open | Not run by voice yet |
| 8 | No pickup at pincode | **Pass** (13:04). First try at 12:48 failed. Ticket TKT-7150 raised once, ID read one character at a time, callback time given. Re-run needed after later changes. |
| 9 | Slot not listed | Not run by voice yet |
| 10 | No clear yes | Not run by voice yet |
| 11 | Refund or angry caller | Not run by voice yet |
| 12 | Slow system | Not run by voice yet |
| 13 | Server error | Not run by voice yet |

**What the real calls found, and what we changed**
| Found in a real call | Fix |
|---|---|
| Offered to book before checking pickup | Checks pickup first, then talks about booking |
| Asked "shall I raise a ticket?" three times | Asks once, as one choice: callback or transfer |
| Cut the caller off in the middle of a phone number | Waits 1.2 s of silence (was 0.4 s). Not re-tested |
| Sent an 8-digit phone number after "double zero" in Hindi. The system rejected it | Counts the digits before it calls the system. Not re-tested |
| Office background noise played into the call | Turned off. Not re-tested |

Full list: eval_set.md in the GitHub folder.

## 8. Business case
| Line | Number | Source |
|---|---|---|
| AI cost per minute | $0.06 | Bolna price screen, 23 Dec 2026 |
| Exchange rate | ₹90 per $ | estimate |
| Average call | 4 minutes | estimate (our test calls ran about 2 minutes) |
| **AI cost per call** | **₹21.60** | 4 × $0.06 × ₹90 |
| Human cost per call | ₹95 | middle of ₹60 to ₹130 [3] |
| Calls finished with no human | 60% | estimate |

Measured: a 2-minute web call cost $0.11 (about ₹10). A 2 min 23 s phone call cost $0.15.

Monthly, at 10,000 calls (estimate):
- Today: 10,000 × ₹95 = ₹9,50,000
- With agent: 10,000 × ₹21.60 + 4,000 passed to humans × ₹95 = ₹5,96,000
- Blended cost per call: **₹59.60**. Cost per call the agent finishes alone: ₹2,16,000 ÷ 6,000 = ₹36.
- **Saving: ₹3,54,000 a month (estimate).**
- Setup cost ₹3,00,000 (estimate) → **payback in under 1 month.**
- If only 40% finish with no human: saving ₹1,64,000, payback under 2 months.

## 9. Risks and guardrails
| Risk | How the agent prevents it |
|---|---|
| Wrong person hears order details | Mobile and pincode verified first. Nothing shared until then. |
| Books without consent | Reads back product, day and time. Books only on a clear yes. "Let me think" is not yes. |
| Invents a fact or promise | Says only what the system returns. A failed booking is "not confirmed". No refund or SMS promises. |

Also: swollen or smoking battery → warns the caller first, then raises a ticket. [6]
Also: the agent counts a phone number's digits before it calls the system, and the system rejects a bad number.
Known limits: the "transfer" in this demo is simulated (ticket first, then the agent says it is transferring and ends the call; a pilot connects the live line). Very soft or whispered speech may be missed. Hindi speech can be heard as English at the start of a call.

## 10. Pilot and ask
| Week | What happens |
|---|---|
| 1 | Connect real order and warranty data. 100 test calls. |
| 2 | 10% of warranty calls. Every failed call reviewed. |
| 3 | 25% of calls. Hindi quality check. |
| 4 | 50% of calls. Decide. |

- **Go/no-go number: at least 50% of calls finish with no human.**
- Stop rule: any order detail shared without verification, or any booking without a yes.
- **Ask:** a 4-week pilot, read and book access to warranty and pickup systems, and one support lead for reviews.

---

## Sources
1. https://support.boat-lifestyle.com/articles/popular-help-topics/warranty-faqs/6242d6758bf57c0729efaeb6
2. https://www.boat-lifestyle.com/ (sale prices seen 23 Dec 2026)
3. Vendor estimate: https://caller.digital/blog/cost-per-resolved-contact-chat-vs-voice-ai-india-2026
4. https://techcrunch.com/?p=2920859
5. Vendor case study: https://yellow.ai/case-study/sony-enables-round-the-clock-service-with-voice-automation/
6. https://fire.lacounty.gov/wp-content/uploads/2024/11/lacofd-Lithium-Battery-Fires-Safety-Tips_2024.pdf

---

## Paste this into Claude Design (with the 10 slides above)

```
Make a 10-slide pitch deck, 16:9, from the content below. Keep the slide order and all numbers exactly.
Audience: the head of customer support at boAt.
Style: white background, near-black text, one red accent. Large type, lots of space.
No logos, no stock photos, no invented numbers or quotes.
One idea per slide. Max 40 words a slide, except tables.
Slide 5 is one flow diagram: the happy path across the middle, three edge cases as branches.
Keep the word "estimate" wherever it appears. Show source numbers like [3] small, with the source list in a footer on the slide that uses it.
Leave the [ADD LINK] and [ADD CALL LINK] fields visible so I can fill them.
Keep the "Not run by voice yet" rows on slide 7. Do not change them to passes.

CONTENT:
(paste slides 1 to 10 and Sources here)
```
