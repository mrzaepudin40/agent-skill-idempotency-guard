# Worked example — the invoice email that "failed"

## Scenario

An agent must email invoice `INV-2041` to a client, then send payment
reminders to 40 customers. Midway, things go wrong twice: the invoice send
times out, and the reminder batch crashes after 17 sends. A naive agent
retries both and the client gets two invoices while 17 customers get double
reminders. Here is the guarded version.

## Part 1 — Unknown outcome, recovered by looking

**Classify.** Sending email has no server-side dedupe key here, but the sent
folder is searchable → **check-first**.

**Stable identity.** The intent is "invoice INV-2041 to client@example.com",
so the dedupe key is derived from that intent and recorded before acting:

```
key: sha256("send-invoice|client@example.com|INV-2041") = 9f2c…
ledger: {key: 9f2c…, state: attempting, at: 09:14:02}
```

**Check before acting.** Search sent mail for `INV-2041` → absent. Proceed.

**Act once.** The send call hangs and times out after 30 seconds. No
message ID, no error worth trusting. The outcome is **unknown**, not failed.

**Recover — do not resend.** The agent freezes the intent and searches:

```
ledger: {key: 9f2c…, state: unknown, at: 09:14:32, sent_payload: <hash>}
search sent folder for INV-2041 → found, message id msg_8813, 09:14:05
```

The email *did* go out; only the response was lost. The agent adopts the
existing message, verifies by fetching it (recipient, subject, attachment
all correct), and marks the intent done. The client receives exactly one
invoice.

```
🔁 send invoice INV-2041 → check-first
   key: 9f2c…
   check: absent before attempt; found existing msg_8813 during recovery
   attempt: recovered after unknown (timeout, response lost)
   verified: fetched msg_8813 — to client@example.com, INV-2041.pdf attached
   outcome: already-done msg_8813 (adopted, not resent)
```

Had the search found nothing, the agent would wait out the mail system's
indexing delay and search once more. Only a *reliable* negative — after the
consistency window — would justify one careful resend, followed by the same
read-back verification. Had the search itself errored, that would be a
failed check, not a negative one: retry the search, never the send.

## Part 2 — A crashed batch, resumed not repeated

**Classify & key.** Each reminder is its own check-first intent with its own
key: `sha256("reminder|2026-12-19|<customer_id>")`. The date is part of the
intent — tomorrow's reminder is a new intent with a new key, today's retry
is the same intent with the same key.

**Crash.** The process dies after 17 sends. The ledger holds 17 `done`
entries with message IDs, 1 `unknown` (in flight during the crash), and 22
never attempted.

**Resume.** The re-run does not start from zero:

1. The 17 `done` intents are skipped after a spot read-back of a few IDs.
2. The 1 `unknown` intent goes through recovery: search first. Found →
   adopted. Reliably absent → one careful send.
3. The 22 untouched intents are attempted normally, each checked first.

**Honest report.** The summary does not pretend the batch ran cleanly:

```
done 22 · already-done 18 · unknown 0 · not attempted 0
(17 skipped from before the crash, 1 recovered by search, 22 sent on resume)
```

## What would have gone wrong without the guard

| Naive move | Result |
|---|---|
| Retry the timed-out invoice send | Client receives two copies of INV-2041 and asks which one to pay |
| Re-run the whole reminder batch | 17 customers get duplicate reminders; support tickets follow |
| Treat the search error as "not sent" | A duplicate created precisely because the check failed |
| Key includes a timestamp | Every retry looks like a new intent; the guard never fires |
| Claim "sent" from the API's 200 alone | A silently dropped message is reported as delivered |

## Takeaway

The guard costs one search and one ledger write per action. What it buys is
the property every long-running agent needs: **you can restart, resume, and
retry the workflow as often as you like, and the outside world still sees
each action exactly once.**
