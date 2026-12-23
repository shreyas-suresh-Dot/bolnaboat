# Popeye — boAt warranty replacement voice agent (Bolna)

Mesa School · Voice AI final build · Shreyas Suresh · Section B · Roll 63

An inbound voice agent built on Bolna. It verifies the caller by phone and pincode, checks the warranty and books a free replacement pickup. When it can't, it raises a ticket, tells the caller the reason and ticket number, and ends the call.
Mock API and mock data for a case study. Not affiliated with or endorsed by boAt.

## Files
| File | What it is |
|---|---|
| [prompt.md](prompt.md) | System prompt and welcome message to paste into Bolna |
| [tools/](tools/) | The 6 custom tool JSONs (paste into Tools → Write manually) and the hang-up setup |
| [SUBMISSION.md](SUBMISSION.md) | Every submission field and its value |
| Pitch deck | https://claude.ai/artifact/QJBW9TDJUKADgSQAmAbC9e |
| [eval_set.md](eval_set.md) | 18 test cases (13 from the brief and 5 extra), with the mock API checked for each |
| [test_script.md](test_script.md) | Word-for-word caller script for each test call |
| [test_log.md](test_log.md) | Results of the live Bolna test calls |

## Call flow
Phone + pincode → `verify_customer` → which order, what's wrong → `check_warranty` → `get_pickup_slots` → caller picks a slot and says yes → `book_replacement` → read the RPL number.
For damaged on arrival, wrong item, refund, an angry caller or a request for a human: `raise_ticket` → state the reason and read the TKT number → Popeye ends the call.

## Set up in Bolna
1. Agent Studio → new agent "Popeye". Paste the welcome message and the prompt from `prompt.md`.
2. Tools → Write manually: paste each `tools/0X_*.json`, then save.
3. Hang-up: set it up as described in `tools/07_end_call.md` (no Transfer Call tool).
4. Test in Chat and Web Call, then fill in `test_log.md`.

The Bolna API key is not in this repo, and it never goes here.
