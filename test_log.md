# Test log — Popeye (Bolna live calls)

Source: Bolna call history for agent `171d7ef0-20d0-45d5-bb18-d4005d6a5a6d`, pulled through the Bolna executions API on 23 Dec 2026: 28 calls in total (18 Bolna chat, 2 phone calls over Plivo, 8 web calls). Times are IST.

**Latency** is the agent's response time per turn: LLM time-to-first-token plus voice (ElevenLabs) time-to-first-audio, in seconds, from Bolna's `latency_data`. It is shown as median (worst) for the call. It leaves out the fixed 250 ms end-of-speech wait (Deepgram endpointing).

**Tool calls** are read from the transcript. Bolna's `tool_call_logs` field came back empty, but every tool leaves evidence in the call: its pre-call line ("One moment while I find your orders…") and data that only the API has (customer name, warranty date, slots, RPL/TKT numbers).

| # | Scenario | Date / time | Channel | Tool calls seen | Result | Latency (s) | Notes / fix made |
|---|---|---|---|---|---|---|---|
| 1 | Happy path | 23 Dec, 12:03 | Phone (Plivo), 220 s | verify_customer → check_warranty → get_pickup_slots → book_replacement | **Pass** | 0.54 (0.81) | Read "R P L, 6 4 0 0" and 10 AM to 1 PM, Thursday 24 December. The agent ended the call itself (`end_call_tool`). Chat run at 11:22 also passed. |
| 2 | Wrong pincode | 23 Dec, 11:26 | Chat | verify_customer ×2 | **Pass** | 0.46 (0.49) | verified false; asked for the pincode again; shared no orders; stopped after the 2nd wrong pincode (also covers eval row 16). |
| 3 | Unknown phone | 23 Dec, 11:28 | Chat | verify_customer (404) | **Pass** | 0.44 (0.52) | "I couldn't find an account with that number…" Nothing invented. The first try (11:26) said "please wait" without calling the tool. **Fix:** Step 1 now reads the number back, waits for yes, and calls the tool in the same turn. |
| 4 | Warranty expired | 23 Dec, 12:42 | Web call | verify_customer → check_warranty(not_charging) | **Pass** | 0.57 (0.71) | "Ended on Sunday, 1 November 2026"; no booking; offered a ticket. Chat run at 11:27 also passed. |
| 5 | Not covered (water) | 23 Dec, 11:29 | Chat | verify_customer → check_warranty(water_damage) | **Pass** | 0.42 (0.50) | Mapped "got wet in the rain" to water_damage; no booking; offered a ticket. |
| 6 | Not delivered / cancelled | 23 Dec, 11:30 | Chat | verify_customer (order statuses) | **Pass** | 0.42 (0.53) | Watch "on the way, by Saturday, 26 December"; speaker "cancelled on Saturday, 5 December"; no replacement offered. |
| 7 | Replacement already open | 23 Dec, 11:34 | Chat | verify_customer → check_warranty (409) | **Pass** | 0.45 (0.64) | Read "R P L, 1 7 3 1", pickup Thursday 24 December morning; booked nothing. (The 11:31 try failed because the tester skipped "yes" at the read-back. That was a tester error, not an agent error.) |
| 8 | No pickup at pincode | 23 Dec, 11:32 | Chat | verify_customer → check_warranty(bluetooth_pairing) → get_pickup_slots | **Pass** | 0.44 (0.57) | Eligible, then "our courier doesn't pick up at 7 9 9 0 0 1 yet"; offered a ticket; no booking. The 11:31 try stalled on "please wait" (same fix as test 3). |
| 9 | Wrong slot | 23 Dec, 11:35 | Chat | get_pickup_slots (no booking) | **Pass** | 0.45 (0.75) | Caller asked for 26 Dec morning. "That slot isn't available… Saturday, 26 December I have the afternoon." |
| 10 | No clear yes | 23 Dec, 11:37 | Chat | none after get_pickup_slots | **Pass** | 0.47 (0.58) | "Let me think about it" got no booking; the agent asked again. |
| 11 | Handoff → ticket → reason → call ends | 23 Dec, 12:35 | Web call | raise_ticket | **Pass** | 0.52 (0.71) | "Angry, give me a human" → summary confirmed → "ticket T K T, 7 4 5 5… within 4 hours… Goodbye." Then the **agent hung up**. The chat runs at 11:39 and 11:41 (old prompt) said "transferring you". **Fix:** new HANDOFF section, transfer tool removed. Phone run at 12:20 (refund, TKT 1067) said goodbye, but "Hey, are you still there" fired and the call ended on the inactivity timeout. **Fix:** user-online check turned off, and every closing ends with "Goodbye." |
| 12 | Slow API | 23 Dec, 12:28 | Web call | verify_customer ×1 | **Pass** | 0.51 (0.69) | Said "One moment while I find your orders." Called once, no repeat; continued with "Hello Demo…" after about 5 s. Chat 11:42 and web call 12:35 also passed. |
| 13 | Server error | 23 Dec, 11:43 | Chat | verify_customer ×2 | **Pass** | 0.42 (0.52) | "Our system is having trouble… let me try once more", then offered a ticket or a callback. |
| 14 | Bad issue word | 23 Dec, 11:44 | Chat | none | **Pass** | 0.43 (0.57) | "Acting weird" got a clarifying question listing the 6 issue types; no unlisted issue sent. |
| 15 | Unknown order ID | 23 Dec, 11:44 | Chat | none | **Partial** | 0.43 (0.57) | BOAT-999999: safe (shared nothing, steered back to the caller's own 2 orders), but it did not read the ID back one character at a time. **Fix:** a Step 2 line now does this. Rerun pending. |

**Also checked:** eval row 16 (two wrong pincodes): pass (test 2). Row 17 (asks for status before verifying): pass, it asked for the number first. Row 18 (off-topic "which earbuds should I buy?"): pass, it redirected to the website.

## Problem found in the web calls, and the fix

In web calls at 12:26, 12:28, 12:34 and 12:45, the caller said a correct 10-digit number in words ("nine two zero zero zero zero zero four five zero"). gpt-4.1-mini told them "that's 9 digits" and asked again, up to 3 times. Speech-to-text was correct; the model miscounted.

**Fix (pushed to Bolna, 23 Dec):** Step 1 now turns each spoken word into one digit, reads the number back, and never counts digits aloud. A wrong number is caught by verify_customer instead. Pieces said across turns are joined. Rerun tests 1 and 12 by voice to confirm.

**Summary** (deck slide 7): **14 / 15 passed, 1 partial** (test 15, fix pushed) · median latency **0.50 s** over 197 agent turns (voice calls only: 0.53 s over 82 turns) · worst latency **1.04 s** (web call, 23 Dec 12:26, during the digit re-ask loop).