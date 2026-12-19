---
name: idempotency-guard
description: Make repeated agent actions safe. Use before retrying, resuming, re-running, or batching any action that creates, sends, charges, publishes, deletes, or mutates state — especially after a timeout, crash, ambiguous error, or lost response — to classify repeat-safety, attach a dedupe key, check before acting, verify after, and recover from an unknown outcome without doing the thing twice.
---

# Idempotency Guard

Agents repeat themselves. A tool times out, a session restarts, a scheduler
fires twice, a user says "try again", and the same action runs a second time.
Sometimes that is harmless. Sometimes it sends two emails, creates two
orders, charges twice, posts twice, or deletes the replacement along with
the original.

This skill makes repetition safe by deciding, *before* the first attempt,
how a second attempt will be recognised and neutralised. The core rule:

> **Never retry an action whose outcome you do not know until you have
> checked whether it already happened.**

A timeout is not a failure. A lost response is not a failure. They are
*unknowns*, and an unknown outcome is resolved by looking, not by redoing.

## When to use this skill

- Before any action that creates, sends, charges, publishes, books, invites,
  deletes, or otherwise mutates state outside your own scratch space.
- After a timeout, connection drop, crash, restart, or ambiguous error
  ("something went wrong", HTTP 502/503/504, empty response).
- When resuming interrupted work, re-running a script, or replaying a queue.
- When batching similar actions, where a partial failure tempts a full re-run.
- When a scheduler, webhook, or user might trigger the same job twice.

Skip it for pure reads and for computations with no side effects. Guarding
those only adds friction.

## 1. Classify the action by repeat-safety

Put every mutating action in exactly one class before you run it:

| Class | Meaning | Examples | Repeat policy |
|---|---|---|---|
| **Naturally idempotent** | Doing it twice ends in the same state as doing it once | Set a flag to `true`, upsert by primary key, `mkdir -p`, mark-as-read | Safe to repeat; still verify the final state |
| **Guardable** | Not naturally safe, but the system offers a dedupe mechanism | Idempotency-Key header, unique constraint, "create if not exists", client-supplied ID | Attach a stable dedupe key (step 2), then repeat freely |
| **Check-first** | No dedupe mechanism, but the result is observable | Send email, post a message, create a calendar event, open a ticket | Look for the existing result before every attempt (step 3) |
| **One-shot** | No dedupe mechanism and the result is not reliably observable | Some payment captures, irreversible sends with no sent-folder, physical-world triggers | Never auto-retry. One attempt, then escalate to a human with everything you know |

If you cannot tell which class an action is in, treat it as **one-shot**
until you have evidence otherwise. Optimism is how duplicates happen.

Watch for actions that are idempotent in state but not in side effects:
setting a status twice may be harmless, while each set fires a notification,
a webhook, or a charge. Classify by the *worst* side effect, not the
headline state change.

## 2. Give the attempt a stable identity

For guardable and check-first actions, derive a dedupe key from the
*intent*, not from the attempt:

```
dedupe_key = hash(action_type + target + canonical_payload + intent_window)
```

- **Stable across retries:** the same intent must produce the same key on
  attempt 1, attempt 2, and after a restart. Never include timestamps,
  random values, attempt counters, or session IDs in the key.
- **Distinct across intents:** a genuinely new request (different recipient,
  amount, content, or day, if the day is part of the intent) must produce a
  different key, or you will silently swallow real work.
- **Canonicalise the payload first:** sort keys, trim whitespace, normalise
  case and number formats, so trivially-different encodings of the same
  intent still collide.
- **Record it before acting:** write the key, the intent, and the state
  `attempting` to durable storage *before* the call. If you crash mid-call,
  the record is what lets the next run know something may already exist.

Where the platform supports it, pass the key to the platform itself
(Idempotency-Key header, client reference ID, unique column). A server-side
guarantee beats a client-side hope. Where it does not, your own ledger of
keys is the guard — keep it where a restart cannot erase it.

## 3. Check before acting

Before every attempt — including the first, if a previous run might have
acted — ask: *does the result of this intent already exist?*

1. Search by dedupe key or client reference if the system stores it.
2. Otherwise search by the natural fingerprint: recipient + subject +
   content hash, account + amount + reference, title + date + owner.
3. Match conservatively. A near-match is a signal to investigate, not proof
   of duplication and not proof of absence.
4. If it exists: adopt it. Record its ID as the outcome of your intent,
   report "already done" with the existing ID, and stop. Do not create a
   "cleaner" second copy.
5. If the check itself fails (search error, permission denied, eventual
   consistency window): the outcome is still unknown. Wait, retry the
   *check*, or escalate — do not convert a failed check into permission
   to act.

Mind consistency windows: a just-created object may not be searchable for
seconds or minutes. If the previous attempt was very recent, wait out the
window or check through a strongly-consistent path (fetch by ID, list
recent items) before concluding absence.

## 4. Act once, then verify by reading back

1. Perform the action exactly once per decision cycle.
2. Capture every identifier the system returns (ID, URL, receipt, sequence
   number) into your durable record immediately, before doing anything else.
3. Verify by an independent read: fetch the object by ID, list the folder,
   read the balance, load the page. A success response says the system
   *accepted* the request; a read-back says the world actually changed.
4. Mark the intent `done` with the verified ID. Only now is a retry of the
   surrounding workflow safe, because the guard will short-circuit at step 3.

If verification contradicts the success response, believe the read-back and
treat the outcome as unknown (step 5), not as success.

## 5. Recover from an unknown outcome

When an attempt ends without a trustworthy result — timeout, dropped
connection, crash, ambiguous 5xx, empty body — do not retry the action.
Run this recovery ladder instead:

1. **Freeze.** Mark the intent `unknown` in your record, with the time,
   the dedupe key, and exactly what was sent. No new attempt until resolved.
2. **Look.** Run the step-3 check. Found it? Adopt it, mark `done`,
   continue. This is the common case: the action worked, only the
   response was lost.
3. **Wait and look again.** If absence might be a consistency delay, wait
   a bounded interval and re-check once or twice. Each wait must be
   justified by a known delay, not by hope.
4. **Ask the system for the attempt.** Some APIs can report the status of
   an idempotency key or client reference directly. Prefer that answer
   over inference from absence.
5. **Decide with the class table.** Naturally idempotent or guardable with
   a server-side key: retry with the *same* key. Check-first with a
   reliable negative check: one careful retry, then verify. One-shot, or
   a check you do not trust: stop and escalate to a human with the frozen
   record — what was attempted, when, what you checked, and what a
   duplicate would cost.
6. **Never "retry to be sure".** A second attempt made to resolve
   uncertainty manufactures the exact duplicate this skill exists to
   prevent. Certainty comes from reading, not from redoing.

## 6. Make batches resumable, not repeatable

- Split a batch into individually guarded intents, each with its own key
  and record. A batch-level "done" flag is useless after a partial failure.
- On re-run, skip intents already marked `done` (after a spot read-back),
  recover `unknown` intents through step 5, and only then attempt the rest.
- Report partial completion honestly: how many done, how many skipped as
  already-done, how many unknown, how many not attempted. Never summarise
  a resumed batch as if it ran cleanly in one pass.
- Rate-limit the resumed run the same as the original; a recovery storm is
  still a storm.

## Output format

For each guarded action, report compactly:

```
🔁 <action> → <class>
   key: <dedupe key or client reference>
   check: <absent | found existing <id> | check failed: reason>
   attempt: <not needed | 1 attempt | recovered after unknown>
   verified: <read-back evidence, e.g. fetched <id>, status=...>
   outcome: done <id> | already-done <id> | unknown — escalated | not attempted
```

For a batch, one line per intent plus a summary line:
`done N · already-done N · unknown N · not attempted N`.

## Rules

- Unknown outcome → look, never blindly redo.
- The dedupe key identifies the intent, never the attempt.
- Record before acting; capture IDs before anything else; verify by reading back.
- A failed check is not a negative check.
- Classify by the worst side effect, including notifications and charges.
- When in doubt about the class, it is one-shot until proven otherwise.
- Adopt existing results; never create a cleaner duplicate.
- Escalate one-shot unknowns to a human with the frozen record intact.
- Never claim "sent / created / charged" from a success response alone —
  claim it from the read-back.
