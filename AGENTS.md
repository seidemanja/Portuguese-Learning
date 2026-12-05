# AGENTS.md

This project is a Brazilian Portuguese learning app, built incrementally
with the user across many sessions.

## Read SPECS.md first, and keep re-reading it

[SPECS.md](SPECS.md) holds the permanent, user-approved specs for this
project: the dialect/region, the pronoun and conjugation rules, the source
vocab/conjugation files, and (as they're added) the app's functional specs.

- Read SPECS.md in full before doing any non-trivial work in this project.
- Re-read it again periodically during long sessions, and always after a
  conversation summary/compaction event — condensing a long conversation
  can quietly drop or blur details that SPECS.md is meant to preserve
  exactly. Treat SPECS.md, not your memory of earlier turns, as authoritative.
- Items in SPECS.md marked **PERMANENT** must never be changed, reworded, or
  "improved" on your own judgment — only when the user explicitly says to
  change that specific permanent item. If a new instruction from the user
  seems to conflict with a PERMANENT item, point out the conflict and ask
  before proceeding.
- Any new rule, decision, or constraint the user gives about the app (not
  just one-off requests) gets appended to SPECS.md under "Additional
  specs", dated, in the same turn — don't let it live only in chat history.

## Hard rule: db query limits

Any `State.db.collection(<name>).limit(N).get()` call in `index.html` must
have `N` ≤ 1000 — the artifact platform enforces this cap, and exceeding
it has broken the app's entire startup load twice (see SPECS.md,
2026-12-05, "Standing rule: never call `.limit()` above 1000 on `db`
collection queries," for the full incident and why this is especially easy
to miss). Before publishing any change that touches a `.limit(` call or
adds a new bulk `.get()` load, grep the whole file for `\.limit\(` and
confirm every match is ≤ 1000.

## Parsed data

`data/vocab.json` and `data/conjugations.json` are the parsed, structured
versions of the source `.rtf` files, already written in the project's
tu-conjugation convention (see SPECS.md). The app reads these, not the
`.rtf` files directly. If the source `.rtf` files are ever edited, re-parse
and update these JSON files to match, and note the change in SPECS.md.

## Source content

The `.rtf` files in this folder (Vocab, Regular conjugations, Present
irregular, Preterite irregular, Imperfect irregulars, Future irregulars,
Present subjunctive, Present subjunctive irregulars, Prepositions,
Expressions) are the user's own curated study material and the sole source
of conjugation scope for the app. Do not expand conjugation coverage beyond
what's in these files without the user asking. Vocabulary may expand beyond
the Vocab file since the user said they're open to that.
