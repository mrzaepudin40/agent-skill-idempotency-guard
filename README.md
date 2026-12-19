# 🔁 Idempotency Guard

![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-blueviolet)
![Daily Drop #006](https://img.shields.io/badge/Daily%20Drop-%23006-orange)
![Validator Passing](https://img.shields.io/badge/Validator-Passing-brightgreen)
![License MIT](https://img.shields.io/badge/License-MIT-yellow)
![GitHub stars](https://img.shields.io/github/stars/mrzaepudin40/agent-skill-idempotency-guard?style=social)
![Last commit](https://img.shields.io/github/last-commit/mrzaepudin40/agent-skill-idempotency-guard)

> **A timeout is not a failure. It is an unknown — and unknowns are resolved
> by looking, not by redoing.**

An agent skill that makes repeated actions safe. Before creating, sending,
charging, publishing, or deleting anything, the agent classifies the action
by repeat-safety, gives the intent a stable dedupe key, checks whether the
result already exists, acts once, verifies by reading back — and, when an
attempt ends in an unknown outcome, recovers by searching for what already
happened instead of blindly retrying into a duplicate.

Part of the **Daily Agent Skill** series: one original, copy-ready
`SKILL.md` published every day.

## ✨ Why this skill

Agents repeat themselves: tools time out, sessions restart, schedulers fire
twice, users say "try again". The dangerous moment is never the first
attempt — it is the second one, made in ignorance of whether the first
already worked. That is how two emails get sent, two orders get created,
and two charges land.

Idempotency Guard turns "retry and hope" into a discipline:

- 🧭 **Classify first** — naturally idempotent, guardable, check-first, or
  one-shot; when unsure, it is one-shot until proven otherwise.
- 🔑 **Stable identity** — a dedupe key derived from the intent, identical
  across retries and restarts, recorded *before* acting.
- 🔍 **Check before acting** — search for the existing result and adopt it
  instead of creating a cleaner duplicate.
- ✅ **Verify by reading back** — a success response says "accepted"; a
  read-back says the world actually changed.
- 🧊 **Recover unknowns by looking** — freeze, search, wait out consistency
  windows, and escalate one-shot unknowns to a human with the record intact.

## 🗺️ Workflow

```mermaid
flowchart TD
    A[Mutating action requested] --> B{Classify repeat-safety}
    B -->|Naturally idempotent| C[Act, then verify final state]
    B -->|Guardable| D[Derive stable dedupe key from intent]
    B -->|Check-first| D
    B -->|One-shot| E[Single attempt only<br/>never auto-retry]
    D --> F[Record key + intent as 'attempting'<br/>in durable storage]
    F --> G{Result already exists?}
    G -->|Yes| H[Adopt existing ID<br/>report already-done]
    G -->|Check failed| I[Outcome still unknown<br/>retry the check, not the action]
    G -->|No, reliably| J[Act exactly once]
    J --> K{Trustworthy result?}
    K -->|Yes| L[Capture IDs immediately]
    L --> M[Verify by independent read-back]
    M --> N[Mark intent done with verified ID]
    K -->|Timeout / crash / ambiguous| O[Freeze intent as 'unknown']
    O --> P[Search for the result]
    P -->|Found| H
    P -->|Not found yet| Q[Wait out consistency window<br/>search again]
    Q -->|Still unknown| R{Class allows retry<br/>with same key?}
    R -->|Yes| J
    R -->|No| S[Escalate to human<br/>with frozen record]
    E --> K
```

## 🚀 Quick start

1. Copy [`SKILL.md`](SKILL.md) into your agent's skills directory (or paste
   it into the system prompt / project instructions).
2. Invoke it before any action that creates, sends, charges, publishes,
   books, invites, or deletes — and immediately after any timeout, crash,
   or ambiguous error on such an action.
3. Keep the intent ledger somewhere a restart cannot erase: a file, a
   database table, or the platform's own idempotency store.
4. Validate this package any time with:

```bash
python3 scripts/validate_skill.py
# OK: skill package is valid
```

## 📦 Output contract

Every guarded action reports in this shape, so a human (or the next agent)
can audit exactly what happened:

```
🔁 <action> → <class>
   key: <dedupe key or client reference>
   check: <absent | found existing <id> | check failed: reason>
   attempt: <not needed | 1 attempt | recovered after unknown>
   verified: <read-back evidence>
   outcome: done <id> | already-done <id> | unknown — escalated | not attempted
```

Batches add one line per intent plus a summary:
`done N · already-done N · unknown N · not attempted N`.

## ✅ Quality checklist

- [ ] Every mutating action classified before its first attempt
- [ ] Dedupe key derived from intent only — no timestamps or randomness
- [ ] Intent recorded durably *before* the call, IDs captured immediately after
- [ ] Existing results adopted, never duplicated "more cleanly"
- [ ] A failed check never treated as a negative check
- [ ] Unknown outcomes recovered by searching, never by blind retry
- [ ] One-shot unknowns escalated to a human with the frozen record
- [ ] Success claimed from the read-back, not the response
- [ ] Partial batches reported as partial, with per-intent states

## 📚 Example

See [`examples/example.md`](examples/example.md) for a complete worked
example: an invoice email that times out, is recovered by searching the
sent folder instead of resending, plus a resumed batch that skips finished
work instead of repeating it.

## 🗂️ Repository layout

```
.
├── SKILL.md                  # the skill itself (name + description frontmatter)
├── README.md                 # this file
├── LICENSE                   # MIT
├── examples/
│   └── example.md            # complete worked example
└── scripts/
    └── validate_skill.py     # package validator (no dependencies)
```

## 📄 License

[MIT](LICENSE) — copy it, adapt it, ship it. Attribution appreciated, not required.
