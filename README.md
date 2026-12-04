# Portuguese Learning

A personal Brazilian Portuguese learning app, focused specifically on the
**Rio Grande do Sul / Porto Alegre (gaúcho)** dialect — "tu" is used, never
"você", and "tu" takes the **same verb form as "você"/"ele"/"ela"** (e.g.
*"tu vai"*, *"tu tem"*), not the classic European tu-conjugation.

The app is a single-page, self-contained HTML/JS/CSS artifact, built
incrementally in conversation with Claude. It's designed to be published as
a [Claude Artifact](https://claude.ai), using the artifact platform's `db`
capability for persistence and `sample` capability for AI grading/generation
— no separate backend or API key required.

## Features

- **Vocabulary quiz** — PT↔EN, both directions, with filters (wrong, new,
  flagged, mastered, mixed), strict spelling grading, an "I don't know"
  button, per-item notes and flagging, and a manual override if the grader
  gets it wrong.
- **Vocab Study Mode** — browse the vocab list word-by-word with no testing:
  each card shows the word, its translation, an AI-generated example
  sentence (correctly conjugated for the gaúcho dialect), and the word's
  Latin root/etymology. Tracks which words you've reviewed so you can pick
  up where you left off.
- **Sentence practice** — PT↔EN sentence translation targeting specific
  tenses/irregular verbs, with the same filter/preset approach as the vocab
  quiz. Grading separates **vocabulary mistakes** (a wrong noun/word, with
  the targeted conjugation otherwise correct) from **conjugation mistakes**
  (the targeted verb form itself wrong) — a missed vocab word gets added to
  your vocab list automatically, while a missed conjugation is tracked
  against that specific tense and verb.
- **News reader** — paste in real Portuguese news articles (from RS
  sources) and get an instant translation popup the moment you finish
  highlighting any phrase — no extra click, works on desktop and mobile.
  An automated short-excerpt headline feed covers additional sources whose
  robots.txt allows it.
- **AI Assistant** — a free-form chat tab grounded on your full vocabulary,
  the app's complete conjugation reference, and a summary of your practice
  progress (weak tenses/verbs, flagged items, past mistakes), so you can
  ask questions about the language with full context.
- **Progress tracking** — dashboard stats, a browsable/filterable vocab
  list (shows your last typed answer next to the correct spelling), and
  flagged-item review, all persisted via the artifact's database.
- **App feedback log** — a simple saved list (in the Assistente tab) for
  jotting down change requests as they occur to you, for Claude Code to
  read and act on in a later session.

## Design

Deliberately plain: no app name/logo on screen, grayscale only (no accent
colors) — correct/incorrect and other states are distinguished by icon or
label, not color.

## Project structure

```
index.html                     the entire app (HTML + CSS + JS, self-contained)
data/vocab.json                parsed vocabulary (1,220 entries: words, expressions, prepositions)
data/conjugations.json         parsed conjugation reference (regular endings, irregular verbs, mood usage notes)
SPECS.md                       permanent specs for this project — dialect rules, scope, architecture decisions
AGENTS.md                      instructions for AI coding agents working on this repo
*.rtf                          the original curated source material (vocab, conjugations by tense) —
                                the sole source of conjugation scope for the app
```

`data/vocab.json` and `data/conjugations.json` are generated from the
`.rtf` source files. If the `.rtf` files are edited, these JSON files need
to be re-parsed to match.

## Development

This project has no build step. See [AGENTS.md](AGENTS.md) and
[SPECS.md](SPECS.md) before making changes — `SPECS.md` holds the
permanent, user-approved rules for this project (dialect/conjugation
rules, scope, design preferences, architecture decisions) and should be
treated as the source of truth over any inferred context.

To run it: publish `index.html` (and the `data/` folder) as a Claude
Artifact with the `db` and `sample` capabilities enabled, since the app
relies on both for persistence and AI features.
