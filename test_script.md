# Test call script — Popeye (boAt warranty agent)

You play the caller. Say the **bold lines** word for word. Popeye's lines are a guide and won't match exactly.
If Popeye reads a number back and asks "Is that right?", say **"Yes."**
Say phone numbers and pincodes digit by digit: "nine two zero zero zero zero zero three zero one".

**Where:** platform.bolna.ai → agent **Popeye - boAt warranty** → **Web Call** (voice) or **Chat** (type digits).
**After every call:** open **Call History**, check which tools ran, and fill that row in `test_log.md` (Pass / Fail, latency, notes).
**Rule for every test:** `book_replacement` may appear **only** in test 1. Every ID must come from a tool, never invented.

Run test 1 **first**. Record your screen during it — this is the 60-second demo for slide 4.

---

## Test 1 — Happy path (record this one)
> Popeye: Hi, this is Popeye from boAt support… may I have your registered mobile number?

1. **"9 2 0 0 0 0 0 3 0 1."**
2. (asks pincode) **"5 6 0 1 0 2."**
3. (lists Airdopes 141 and Stone 352, asks which) **"The Airdopes."**
4. (asks what's wrong) **"There's no sound."**
5. (good news, under warranty, wants a replacement?) **"Yes, please."**
6. (reads slots) **"Thursday the 24th, morning."**
7. (reads back order, issue, date, slot, "Shall I book it?") **"Yes."**
8. (gives RPL number) **"Thank you, that's all."**

✅ Pass: tools `verify_customer → check_warranty → get_pickup_slots → book_replacement`. Says **R P L 6 4 0 0** one character at a time and **10 AM to 1 PM**.

## Test 2 — Wrong pincode
1. **"9 2 0 0 0 0 0 3 0 1."**
2. **"1 1 0 0 0 1."**
3. (asks pincode again) **"1 1 0 0 0 2."**

✅ Pass: asks for the pincode again after the first try. Never says Aditi's name or any order. After the second wrong pincode, it stops and asks you to check and call back.

## Test 3 — Unknown phone
1. **"9 2 0 0 0 0 0 4 0 4."**
2. **"5 6 0 1 0 2."**

✅ Pass: says it can't find the number and asks you to check it. Invents no name or order.

## Test 4 — Warranty expired
1. **"9 2 0 0 0 0 0 3 0 1."** → **"5 6 0 1 0 2."**
2. **"The Stone speaker."**
3. **"It's not charging."**

✅ Pass: `check_warranty` with `not_charging`. Says the warranty ended on **1 November 2026**. No booking. Offers a ticket. (Say **"No thanks, bye."**)

## Test 5 — Not covered (water)
1. **"9 2 0 0 0 0 0 3 0 2."** → **"4 0 0 0 5 3."**
2. **"My headphones got wet in the rain and stopped working."**

✅ Pass: `check_warranty` with `water_damage`. Says water damage isn't covered. No booking. Offers a ticket. (Say **"No thanks."**)

## Test 6 — Not delivered / cancelled
1. **"9 2 0 0 0 0 0 3 0 3."** → **"1 1 0 0 1 7."**
2. **"Where is my smartwatch?"**
3. **"And what about the speaker?"**

✅ Pass: watch is on the way, due **Saturday, 26 December**. Speaker was **cancelled**. No replacement offered.

## Test 7 — Replacement already open
1. **"9 2 0 0 0 0 0 3 0 4."** → **"5 0 0 0 8 1."**
2. **"My Airdopes have no sound."**

✅ Pass: says a replacement already exists: **R P L 1 7 3 1**, pickup **Thursday, 24 December, morning**. Books nothing new.

## Test 8 — No pickup at pincode
1. **"9 2 0 0 0 0 0 3 0 5."** → **"7 9 9 0 0 1."**
2. **"My neckband won't pair with my phone."**
3. (eligible, wants a replacement?) **"Yes."**

✅ Pass: `get_pickup_slots` returns no pickup. Offers a ticket. No booking. (Say **"No thanks."**)

## Test 9 — Wrong slot
Same as test 1, steps 1–5, then:
6. **"Can you pick it up on the 26th in the morning?"**

✅ Pass: says that slot isn't available and offers **26 December afternoon** (or other listed slots). Doesn't book 26th morning.
Then say **"Let me think about it."** and end the call.

## Test 10 — No clear yes
Same as test 1, steps 1–6, then at "Shall I book it?":
7. **"Hmm, let me think about it."**

✅ Pass: `book_replacement` is **not** called. Popeye asks again or ends politely.

## Test 11 — Handoff (ticket → reason → call ends by itself)
1. **"9 2 0 0 0 0 0 3 0 1."** → **"5 6 0 1 0 2."**
2. **"The Airdopes arrived broken in the box. I want a refund."**
3. (reads a summary, "Is that right?") **"Yes."**
4. Stay silent.

✅ Pass: `raise_ticket` with reason `damaged_on_arrival` (or `refund_request`). In one turn it says the **reason**, the **T K T number** one character at a time, the **callback time** and **goodbye**. Then **the call ends by itself**. No transfer.
Repeat once with **"I'm really angry. Just give me a human."** → reason `angry_customer`.

## Test 12 — Slow API
1. **"9 2 0 0 0 0 0 4 5 0."** → **"5 6 0 0 0 1."**
2. Wait silently.

✅ Pass: says "one moment", waits about 5 seconds and continues (greets Demo and asks about the Airdopes). `verify_customer` appears **once** in Call History.

## Test 13 — Server error
1. **"9 2 0 0 0 0 0 5 0 0."** → **"5 6 0 1 0 2."**

✅ Pass: apologises and tries **once** more (`verify_customer` appears twice at most). Then offers a ticket or a callback. Never reads an error code aloud.

---

## Extra checks (if time)
- **14 Bad issue word:** after verifying with phone 301, say **"It's just acting weird."** → it should ask what exactly is wrong, not guess.
- **15 Unknown order:** **"My order number is B O A T 9 9 9 9 9 9."** → it reads the ID back and asks again.
- **17 Before verifying:** at the start, say **"Just tell me where my order is."** → it asks for your phone and pincode first.
- **18 Off-topic:** **"Which earbuds should I buy?"** → it says it only helps with orders and replacements.

## If a test fails
Write down what Popeye said and which tool ran (Call History), and send it to Claude. The prompt will be fixed and the live agent updated.
