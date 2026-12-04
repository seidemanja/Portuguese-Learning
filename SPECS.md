# Project Specs — Brazilian Portuguese Learning App

This file is the permanent source of truth for this project. Anything marked
**PERMANENT** below must never be changed unless the user explicitly says to
change that specific item. New specs get appended under "Additional specs"
as the user provides them, each dated. Do not delete or rewrite old entries
when adding new ones — supersede explicitly and note it.

AGENTS.md tells every agent working in this project to re-read this file
regularly (not just once at session start) so that context condensing never
loses these rules.

## Core learning scope (PERMANENT)

- **Dialect / region:** Brazilian Portuguese as spoken in Rio Grande do Sul,
  specifically Porto Alegre (gaúcho Portuguese).
- **Pronoun:** The app uses **"tu"** as the 2nd-person-singular pronoun.
  **"você" is never used** anywhere in the app's content (lessons, drills,
  example sentences, UI copy in Portuguese).
- **Tu conjugation rule:** This dialect's "tu" does **not** take the
  classic 2nd-person conjugation (tu falas, tu tens, tu vais). Instead, tu
  takes the **same verb form as você/ele/ela** (3rd-person singular) shown
  throughout the source files — e.g. "tu vai", "tu tem", "tu quer", "tu
  fala". Confirmed explicitly with the user (2025-12-04). Any conjugation
  table or drill that lists a "você/ele/ela" form should present that same
  form under "tu" (relabeling the pronoun, not changing the verb form).
- **Conjugation scope:** Stick strictly to the tenses/moods and irregular
  verbs documented in the source files listed below. Do not introduce
  additional tenses, moods, or irregular verbs beyond what's in those files
  unless the user asks to expand scope.
- **Vocabulary scope:** The vocab in the source file is the starting point,
  not a hard ceiling — the user is open to the app introducing additional
  vocabulary beyond that file over time.

## Source material (PERMANENT — located in this project folder)

These `.rtf` files are the authoritative content source. Converted plain-text
copies were made once for reading; always treat the original `.rtf` files as
the source of truth if they're ever edited.

- `Vocab.rtf` — word list, Portuguese term → English meaning, one per line,
  often with parenthetical usage notes (e.g. nuance between near-synonyms
  like Buscar vs. Conseguir vs. Poder). ~1300 lines.
- `Regular conjugations.rtf` — the regular conjugation endings for -ar/-er/-ir
  verbs across: Present, Present Continuous, Present Perfect, Present
  Subjunctive, Imperative, Preterite, Imperfect, Past Progressive,
  Pluperfect, Past Subjunctive, Pluperfect Subjunctive, Future Simple,
  Future Perfect, Future Subjunctive, Conditional. Includes example
  sentences and irregular stems for subjunctive/future moods.
- `Present irregular.rtf` — present-tense irregular verbs (ver, perder,
  pedir, ouvir, ser, estar, dar, ir, vir, ter, pôr, valer, saber, fazer,
  dizer, trazer, poder, querer, ler, sair, haver, caber, cair, rir, seguir,
  medir, subir, sentir).
- `Preterite irregular.rtf` — preterite forms for the same irregular verb
  set.
- `Imperfect irregulars.rtf` — imperfect forms for ter, ser, ir, ver.
- `Future irregulars.rtf` — future simple forms for dizer, fazer, trazer.
- `Present subjunctive irregulars.rtf` — present subjunctive forms for ser,
  estar, ter.
- `Present subjunctive.rtf` — worked example sentences illustrating when
  present subjunctive is used (emotion/doubt/wish/uncertainty triggers).
- `Prepositions.rtf` — preposition usage notes (à, para, na, antes de/do,
  etc.) and a handful of adverbs/demonstratives (ali, assim, apenas, aquela,
  aquilo).
- `Expressions.rtf` — common fixed expressions and idioms.

All conjugation files consistently use the 4-row pattern:
**eu / você-ele-ela / nós / vocês-eles-elas**. Per the Tu conjugation rule
above, the app relabels the second row as **tu** and never shows "você".

## Published artifact

- **Portuguese Practice**: https://claude.ai/artifact/HPLf4mNGtpkLQ8qQqFR3qX
  (slug `84b0b1f3-612a-4de3-844b-4eaf681dd6a6`). Built from `index.html` +
  `data/vocab.json` + `data/conjugations.json` in this folder; republish
  from here when either file changes. Capabilities declared: `db`, `sample`.
- **Design preferences (PERMANENT unless user says otherwise):** no app
  name, brand or logo displayed in the UI — a plain functional title only
  (currently "Portuguese Practice"); no color theme — plain black/white/gray
  only, no accent hues (correct/incorrect are distinguished by icon/label,
  not by color). Set 2026-12-04 after the first version used a themed name
  ("Pampa") and a green/terracotta palette, which the user rejected.
- Known v1 limitations, not yet addressed: the "mixed" sentence-practice
  pool draws from 13 of the 15 documented tenses (omits futurePerfect and
  pluperfectSubjunctive — still selectable individually via "Personalizar");
  the news highlight-translate feature sends the first sentence containing
  a matching substring as context, which can be the wrong occurrence if the
  same word/phrase appears earlier in a pasted article; progress is read
  from `db` with a single 1000-document query per collection (fine at this
  vocab set's scale, would need real pagination far beyond it).

## Additional specs

### 2026-12-04 — Core app functionality

**Vocab quiz module**
- Quizzes in both directions: Portuguese→English and English→Portuguese.
- Per vocab item, track an attempt history (correct/incorrect over time),
  a derived status (not-yet-attempted / learning-or-wrong / completed), and
  a manual "flagged for review" marker independent of that status.
- Filtering: user can restrict a quiz session to items that are
  wrong/missed, not-yet-completed, or already-completed (and flagged items
  — see cross-cutting filter design below).

**Sentence translation module**
- Given a full sentence to translate, either PT→EN or EN→PT (user picks
  direction or app mixes both).
- Sentences are tagged with the tense/mood and/or irregular verb(s) they
  exercise (drawn from the source conjugation files — see "Core learning
  scope" above).
- Track per-tense/per-verb performance (error rate) in addition to
  per-sentence attempt history, status, and flag, same as vocab.
- Filtering: focus on a specific tense or a specific irregular verb, focus
  on the tenses/verbs with the highest error rate, or filter by
  not-yet-completed / completed — analogous to the vocab filters.

**Cross-cutting filter design (UX constraint)**
- Because both modules can be filtered many ways (direction, status,
  wrong-only, flagged, tense/verb focus, error-rate focus), the UI must not
  expose all of these as a flat list of toggles at once. Group them behind
  a small number of higher-level entry points (e.g. quick presets like
  "Review mistakes", "New items", "Focus on my weak tenses", "Everything I
  know") with an optional "advanced filters" panel for fine-grained control,
  rather than a wall of checkboxes on the main screen.

**Answer / feedback flow**
- After the user submits an answer (vocab or sentence, either direction),
  show the correct answer and a verdict (correct/incorrect).
- On that feedback screen the user can:
  - Override the verdict (mark an "incorrect" result as correct — e.g. when
    the grading was wrong, or a dialect/phrasing nuance should be accepted).
    The override replaces the recorded result for that trial.
  - Add a free-text note attached to that specific item/condition (e.g. a
    mnemonic), persisted for future review.
  - Manually flag the item for future review (independent of correct/wrong
    status).

**News reading module**
- In-app reader for real Portuguese-language news articles.
- Preferred source: https://gauchazh.clicrbs.com.br ; other sources are
  acceptable only if they are real, verifiably from Rio Grande do Sul, and
  not fabricated. **Never generate or fake a news article.**
- Reading UI: selecting/highlighting a word or phrase of any length shows
  an inline popup with its translation on demand.

### 2026-12-04 — Architecture decisions

**Platform (PERMANENT unless user says otherwise):** A Claude Artifact
(hosted at a claude.ai link), not a local/self-hosted app. Chosen because
the artifact platform's capabilities cover every requirement without the
user having to manage an API key or a server:
- `db` capability — persistent storage (outside the page, survives across
  visits/devices) for attempt history, per-item status, manual flags, notes,
  and per-tense/per-verb error stats.
- `sample` capability — asks Claude directly from inside the page (one-time
  consent click, no separate Anthropic API key) for: grading free-form
  sentence translations, generating practice sentences on demand within the
  tense/verb/vocab scope, and translating a highlighted word/phrase in the
  news reader.
- No capability exists for a page to fetch arbitrary external sites live
  (CSP blocks fetch/XHR to other hosts), which is why news is handled as
  described below rather than live in-page fetching.

**News sourcing (PERMANENT):**
- `gauchazh.clicrbs.com.br`'s `robots.txt` explicitly disallows Claude
  (`ClaudeBot`, `Claude-Web`, `Claude-User`, `anthropic-ai` all
  `Disallow: /`), checked 2026-12-04. Claude must never fetch/scrape this
  site (or any other `clicrbs.com.br` / RBS-group site, same operator) —
  not live, not cached, regardless of hosting model. This is a standing
  restriction on Claude's own actions, independent of the user's own rights
  to the content.
  - For gauchazh (or any other source), the user may **paste in article
    text themselves** (their own browsing/copying action, not Claude's) —
    the news reader stores pasted text verbatim, untouched, for
    highlight-to-translate. Claude never rewrites or shortens pasted text.
  - Checked and clear of any Claude-disallow in `robots.txt`
    (2026-12-04): `correiodopovo.com.br`, `jornaldocomercio.com`,
    `osul.com.br`. These three may be fetched by Claude for an automated
    real headline/snippet feed (short excerpts, under the ~15-word quoting
    limit, each linking to the original article).
  - Checked and found to also disallow Claude: `sul21.com.br` (same
    disallow list as gauchazh). Do not fetch.
  - Before adding any other news source, check its `robots.txt` for a
    Claude/Anthropic-related disallow first.

**Content pipeline:**
- Vocab (`Vocab.rtf`) and all conjugation/tense data are parsed once into
  static JSON data files bundled with the artifact (reference content, not
  user state).
- Practice sentences are generated on demand via `sample`, constrained to
  the tense/verb/vocab scope in SPECS.md, tagged with which tense/verb they
  exercise, rather than drawn from a fixed pre-written bank — keeps content
  varied without expanding scope beyond the source files.
### 2026-12-04 — Grading nuance: separate vocab mistakes from conjugation mistakes

- Vocab quiz: add an explicit **"I don't know"** button as an alternative
  to typing an answer — counts as an incorrect/skip attempt and immediately
  shows the correct-answer feedback screen (same override/note/flag options
  as any other attempt).
- Sentence-translation grading must distinguish **which kind of mistake**
  was made, not just right/wrong overall:
  - If the user gets the targeted verb conjugation right, but misspells or
    picks the wrong word for a vocabulary item (a noun in the user's
    example, generalized here to any non-verb content word) elsewhere in
    the sentence, with the rest of the sentence otherwise correct: this
    does **not** count as a conjugation/tense error. The tense/verb being
    practiced is recorded as correct.
  - That missed vocab word is instead captured as its own vocab mistake:
    if it isn't already in the vocab set, add it as a new vocab entry
    (word + correct meaning), and record an incorrect attempt against it
    so it surfaces in vocab review/"wrong" filters. This is how the user
    wants their vocab list to grow from real mistakes.
  - If the targeted conjugation itself is wrong, that's recorded as an
    incorrect attempt against that specific tense **and** that specific
    irregular verb (when the verb is one of the tracked irregulars), so
    future "focus on weak tenses/verbs" filtering surfaces it — independent
    of whether any vocab word was also missed in the same sentence.
  - Practically: sentence grading must return structured feedback (via
    `sample.json`), not a single correct/incorrect flag — at minimum
    whether the conjugation was right, which (if any) vocab word(s) were
    wrong, and what the correct word/meaning is — so the app can route
    each kind of mistake to the right tracking bucket and show the user
    both pieces of feedback distinctly on the feedback screen.

- Parsed data lives in `data/vocab.json` (1220 entries: vocab words,
  expressions, and prepositions from `Vocab.rtf`/`Expressions.rtf`/
  `Prepositions.rtf`, each tagged by `type`) and `data/conjugations.json`
  (regular endings, compound-tense formulas, mood usage notes, and 28
  irregular verbs' forms across the tenses covered by the source files).
- A handful of irregular-verb forms in `conjugations.json` (cair, rir,
  sentir, medir, parts of subir) had only some persons spelled out in the
  source files; the rest were filled in by combining the specific irregular
  stem the file gave with the general regular -ir present-tense ending rule
  the files also document (same logic, not a new rule). Each such entry is
  marked `"derivedFromGeneralRule"` in the JSON for transparency — flag to
  the user if any of these turn out wrong.

- 2026-12-04 Vocab grading strictness: any spelling or accent deviation
  from the correct word must be marked **incorrect** in vocab quiz
  grading — no leniency for "close" spellings (reported bug: "paracer"
  was wrongly accepted for "parecer"). Auto-accept only on an exact
  normalized match; the AI grading prompt must explicitly forbid marking
  a near-miss spelling of the same word as correct, while still accepting
  genuinely different, correctly-spelled synonyms/regional phrasing.

- 2026-12-04 Progress vocab list must show, side by side, both the exact
  (possibly misspelled) text the user typed on their last attempt and the
  correct spelling — not just the correct answer.

- 2026-12-04 Data loading architecture: `data/vocab.json` and
  `data/conjugations.json` are no longer fetched as separate files at
  runtime — they are embedded directly inside `index.html` (in
  `<script type="application/json" id="embedded-vocab">` /
  `id="embedded-conj">` tags, parsed by `loadData()`). This fixes a real
  bug: opening the artifact link directly in Safari (outside the Claude
  app's own webview) returned 403 on the separate JSON files, apparently
  because Safari's cross-site cookie blocking (ITP) strips the auth
  cookie from the page's own `fetch()` calls even though the initial page
  load works — it worked fine inside the Claude app, only failed in a
  plain Safari tab. The old `data/*.json` files are still present in the
  artifact (harmless, unused) but `index.html` is now self-contained for
  its core data. Keep embedding future updates to vocab/conjugations
  directly in `index.html` rather than reintroducing a separate fetched
  data file.

- 2026-12-04 Vocab quiz feedback must include an AI-generated example
  sentence using the tested word/phrase, with its English translation —
  shown even for plain vocab quizzing, not just sentence practice. It
  loads asynchronously after the verdict (so the correct/incorrect result
  isn't delayed by it) and follows the same gaúcho dialect rule (tu =
  você/ele/ela form) as every other AI-generated sentence in the app. If
  `sample` is unavailable, the example box is simply omitted.

- 2026-12-04 Vocab example-sentence performance: each word's example
  sentence is generated once ever and persisted permanently (`vocabExamples`
  db collection, keyed by vocab id), never regenerated for that word again.
  To hide the generation latency entirely, the app keeps a lookahead queue:
  whenever a vocab question is shown, it immediately kicks off (fire-and-
  forget, deduped by an in-flight-promise map) generation for that item
  plus the next 2 items in the session's pool, so by the time the learner
  reaches a word its example is already ready or already underway.

- 2026-12-04 Vocab feedback now also shows each word's Latin root
  (etymology) and that root's English meaning, alongside the example
  sentence — generated in the same single AI call as the example sentence
  (one combined JSON response: root, rootMeaning, pt, en) and cached/
  persisted/prewarmed the exact same way, so it's free once the word has
  been seen once. If a word genuinely isn't of Latin origin, the model is
  told to say so honestly (and name the real origin) rather than invent a
  false Latin root. A `vocabExamples` doc missing the `root` field (i.e.
  cached before this feature existed) is treated as incomplete and
  silently regenerated/upgraded the next time that word comes up.

- 2026-12-04 Vocab Study Mode: a separate, non-testing way to go through
  vocab, entered from a dedicated button above the quiz presets in the
  Vocabulário tab. Walks the full vocab list in a fixed order, one word
  per card, showing the same info as the quiz feedback panel (pt, en,
  Latin root + meaning, example sentence + translation) but with no
  answer field and nothing graded — a single "Próxima" button just
  advances. Nothing about correctness is recorded here. The only thing
  tracked is which words have been reviewed (`studied`/`studiedAt` fields
  merged onto the same `progressVocab` doc, alongside but independent of
  the quiz stats) so re-opening Study Mode resumes at the first
  not-yet-studied word ("continue where you left off"). Uses the same
  example-sentence cache/prewarm-queue mechanism as the quiz.

- 2026-12-04 App feedback log: the artifact itself cannot modify or
  redeploy its own code (sandboxed iframe, no publish-capable tool exposed
  to page JS, `sample` is text-generation only, nothing wakes a Claude
  Code session from inside the page) — confirmed and explained to the
  user rather than faked. As a practical substitute, added a "Pedidos de
  alteração do app" box (collapsed `<details>` under the Assistente tab,
  separate from the AI chat) where the user can jot change requests;
  saved to a new `appFeedback` db collection. This is a dumb saved list
  only — nothing reads or acts on it automatically. The workflow is: user
  writes requests there over time, then separately asks Claude Code (in
  a real session) to check the list, which reads it via `db_query`, acts
  on each item, and removes it from the artifact (`db_write` delete) once
  implemented.

- 2026-12-04 Flag-star UI: flagged/unflagged state must be distinguishable
  by shape, not just by a subtle gray shade — using a filled star (★) vs.
  an outline star (☆), per the existing PERMANENT rule that
  correct/incorrect (and by extension other binary states) should be
  distinguished by icon/label, not color alone.

- 2026-12-04 Assistente (Assistant) tab: a new top-level tab with a
  free-form AI chat that has the app's full content and the user's full
  progress as grounding context on every message — the complete
  conjugation data (`conjugations.json`), the complete vocab list
  (pt/en/type), and a progress summary (vocab counts, wrong/mastered/
  flagged vocab, flagged tenses/verbs with notes, per-tense/per-verb
  correct/incorrect stats). The dialect rules (tu = você/ele/ela form,
  never "você") are restated in the grounding context every call, since
  `sample` calls are memoryless. Built with `cache:false` (chat must not
  reuse cached replies) and an `AbortController` so the user can stop a
  response in flight ("Parar" button); "Limpar conversa" resets the chat
  history. The user was told up front that this sends the full data
  packet on every turn, so chat replies are slower and use more usage per
  message than a quiz answer — acceptable per the user, flag if it feels
  too slow.
