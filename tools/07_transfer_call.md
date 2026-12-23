# Transfer Call (human handoff)

Add this in Bolna Agent Studio → **Tools** → **Transfer Call** (built-in tool, not a custom function).

| Field | Value |
|---|---|
| Transfer number | (your own number — set in Bolna, not stored in this repo) |
| When to use (description) | Use this ONLY after raise_ticket has returned a ticket ID and you have read it to the caller. Transfer when the product arrived damaged, the wrong item came, the caller wants a refund, the caller is angry, or asks for a human. |
| Pre-call message | I'm transferring you to a specialist now. Please stay on the line. |

Order is fixed: `raise_ticket` → read the T K T number and callback time → Transfer Call.
