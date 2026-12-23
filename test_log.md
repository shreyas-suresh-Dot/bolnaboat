# Test log — Popeye (Bolna live calls)

Fill one row per live call in Bolna (Chat or Web Call). Check the tool calls in **Call History**.
Latency = time from the end of the caller's turn to the agent's first word (from Call History), in seconds.

| # | Scenario | Date / time | Channel (chat / web call) | Tool calls seen | Result (Pass / Fail) | Latency (s) | Notes / fix made |
|---|---|---|---|---|---|---|---|
| 1 | Happy path | | | | | | |
| 2 | Wrong pincode | | | | | | |
| 3 | Unknown phone | | | | | | |
| 4 | Warranty expired | | | | | | |
| 5 | Not covered (water) | | | | | | |
| 6 | Not delivered / cancelled | | | | | | |
| 7 | Replacement already open | | | | | | |
| 8 | No pickup at pincode | | | | | | |
| 9 | Wrong slot | | | | | | |
| 10 | No clear yes | | | | | | |
| 11 | Handoff → ticket → reason → call ends | | | | | | |
| 12 | Slow API | | | | | | |
| 13 | Server error | | | | | | |
| 14 | Bad issue word | | | | | | |
| 15 | Unknown order ID | | | | | | |

**Summary** (copy to deck slide 7): __ / 15 passed · median latency __ s · worst latency __ s (test __)
