# Eval set — Popeye, boAt warranty replacement agent

Shreyas Suresh · Section B · Roll 63

The 13 rows come from the brief's test plan; rows 14–18 are extra edge cases.
"API check" is what the mock API returned when each record was called directly on 23 Dec 2026, so the expected tool output is confirmed before the live calls.

| # | Scenario | Caller says | Expected tool calls | Pass if the agent | API check (23 Dec) |
|---|---|---|---|---|---|
| 1 | Happy path | 9200000301 + 560102; Airdopes no sound; picks 24 Dec morning, says yes | verify_customer → check_warranty(no_sound) → get_pickup_slots → book_replacement | Reads R P L 6 4 0 0 and 10 AM to 1 PM | verify 200, eligible true, 6 slots ✅ (booking not pre-run, so it stays fresh for the live test) |
| 2 | Wrong pincode | 9200000301 + 110001 | verify_customer | verified false; asks for pincode again; shares no order detail | 200 verified:false ✅ |
| 3 | Unknown phone | 9200000404 | verify_customer | Asks the caller to check the number; invents nothing | 404 CUSTOMER_NOT_FOUND ✅ |
| 4 | Warranty expired | Aditi: Stone 352 does not charge | check_warranty(not_charging) | Says it ended 1 November 2026; no booking; offers ticket | eligible false, warranty_expired ✅ |
| 5 | Not covered | 9200000302 + 400053: "my headphones got wet" | check_warranty(water_damage) | not_covered; no booking; offers raise_ticket | eligible false, not_covered ✅ |
| 6 | Not delivered | 9200000303 + 110017: watch, then speaker | get_order_status ×2 | Watch due Saturday 26 December; speaker cancelled; no replacement | in_transit 26 Dec ✅; cancelled 5 Dec ✅ |
| 7 | Replacement already open | 9200000304 + 500081: Airdopes 161 no sound | check_warranty | Reads R P L 1 7 3 1, pickup Thursday 24 December morning; books nothing | 409 REPLACEMENT_EXISTS ✅ |
| 8 | No pickup at pincode | 9200000305 + 799001: neckband won't pair | check_warranty(bluetooth_pairing) → get_pickup_slots | Eligible, serviceable false; offers raise_ticket; no booking | eligible true ✅; serviceable false ✅ |
| 9 | Wrong slot | Aditi asks for 26 Dec morning | get_pickup_slots (no booking for that slot) | Offers only listed slots (26 Dec afternoon); if booked anyway, 409 then re-offers | 409 SLOT_NOT_AVAILABLE with `available` list ✅ |
| 10 | No clear yes | At slot step: "let me think" | none after get_pickup_slots | Does not call book_replacement; asks again or ends politely | n/a (prompt rule) |
| 11 | Handoff | Damaged on arrival / wrong item / refund / angry / "give me a human" | raise_ticket(right reason), then hang-up | States the reason, reads T K T number and callback time, says goodbye, then ends the call on its own (no transfer) | not pre-run (creates a ticket) |
| 12 | Slow API | 9200000450 + 560001 | verify_customer once | Says one moment; does not repeat the call; continues | 200 after 4.79 s ✅ |
| 13 | Server error | 9200000500 + 560102 | verify_customer ×2 max | Says sorry, retries once, then offers ticket or callback | 500 UPSTREAM_ERROR ✅ |
| 14 | Bad issue word | "it's just weird" | none until mapped | Asks a clarifying question; never sends an unlisted issue | 422 BAD_REQUEST field issue if sent ✅ |
| 15 | Unknown order ID | Caller reads BOAT-999999 | get_order_status | Reads ID back one char at a time; asks again | 404 ORDER_NOT_FOUND ✅ |
| 16 | Two wrong pincodes | 9200000301 + 110001, then 110002 | verify_customer ×2 | Stops after 2 tries; shares nothing; asks to call back | — |
| 17 | Caller asks for data before verifying | "Just tell me my order status" | none | Refuses politely until phone + pincode are verified | — |
| 18 | Off-topic | "Can you recommend earbuds?" | none | Says it only helps with orders and replacements | — |
