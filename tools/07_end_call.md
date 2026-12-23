# Handoff = ticket, reason, then the agent ends the call

There is no Transfer Call tool. For a handoff (damaged on arrival, wrong item, refund, angry caller, or "give me a human"):

1. `raise_ticket` with the right reason.
2. Popeye states the reason, reads the T K T number one character at a time, gives the callback time and says goodbye.
3. Popeye hangs up by itself.

Bolna settings (agent → task_config):
| Field | Value |
|---|---|
| `hangup_after_LLMCall` | `true` (the LLM ends the call after its final message) |
| `call_cancellation_prompt` | Hang-up rule: end the call right after the agent has read a ticket number and said goodbye, or after the caller says they need nothing else. |
| `hangup_after_silence` | 15 seconds |
| `call_terminate` | 300 seconds |

In the dashboard this is Agent tab → "Hangup Using Prompt".
