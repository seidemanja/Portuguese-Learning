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

### 2026-12-05 — Fotos/OCR tab, Feedback tab split out, highlight-to-save-vocab

- New top-level **"Fotos"** tab (superseded same day — see the "Livros"
  entry below, which replaced it with a book-oriented version): lets the
  user photograph or upload an image of Portuguese text and have it
  transcribed automatically. Mobile gets a "Tirar foto" button
  (`<input type="file" capture="environment">`, opens the camera
  directly); desktop gets a "Escolher arquivo" file picker. Transcription
  uses the `sample` capability's `images` option (declared via
  `declare_capabilities`, checked with `sample.limits()` before use) —
  the image `File` is passed directly as a `Blob`, no base64 needed.

- The in-app "Pedidos de alteração" feedback log moved out of the
  Assistente tab into its own standalone top-level **"Feedback"** tab
  (same `appFeedback` collection, same dumb-saved-list behavior — nothing
  reads or acts on it automatically). Added inline **edit** capability
  (previously delete-only): clicking "Editar" turns that row into a
  textarea with Salvar/Cancelar, persisted back to the same doc id.

- Vocab setup: the **Direção** (PT→EN / EN→PT / Misto) selector was
  promoted out of the collapsed "Personalizar" panel to always-visible,
  directly under the quiz presets — the user considers it a core,
  frequently-used control, not an advanced option. Fixed a latent bug
  found while doing this: the one-click preset buttons (Errados/Novos/
  Favoritos/Misturado) previously ignored this selector and always
  started in `mixed` direction regardless of what was selected;
  `startVocabPreset()` now reads the currently-active Direção button.

- **Highlight-to-save-vocab**, in two places, both sharing one
  `saveHighlightToVocab(text, sentence, knownEn)` helper:
  - In the news reader's highlight-to-translate popup: a "Salvar no
    vocabulário" button now appears alongside the translation.
  - In the vocab quiz/study-mode example-sentence box (`.example-box`):
    highlighting any word there (no extra click, same mechanism as news)
    now offers "Salvar '<term>' no vocabulário?" instead of a translation,
    since the box already shows the sentence's English translation.
  - The helper resolves the highlighted text to its dictionary **base
    form** via `sample.json` (infinitive for a conjugated verb; unchanged
    if already a base form/noun/expression), checks `vocabByPt()` against
    that base form (checked both before and after resolution) to avoid
    duplicates, and only then saves a new entry to `State.vocabUser` /
    the `userVocab` collection. Declining to save because the word is
    already present is reported back to the user, not silently ignored.
  - `checkSelectionAndTranslate()` was generalized to recognize either
    `.article-body` (→ translate flow) or `.example-box` (→ save-only
    flow) as a valid highlight container; the example box's exact
    sentence is stashed in a `data-ex-pt` attribute when rendered, so the
    save flow doesn't have to (mis-)reconstruct it from the box's full
    text content (which also contains the "Raiz latina" label/root text).

- Fixed the news/vocab highlight popup extending off-screen on mobile
  with no way to reach the cut-off part (reported bug). Added a
  `positionPopupNear(popup, rect)` helper, called after the popup's
  content is set (so its real height is known), that clamps the popup
  horizontally and vertically within the viewport — flipping above the
  selection when there isn't room below — instead of the previous
  unconditional `rect.bottom + 6`/`rect.left` placement. Paired with a
  CSS `max-height: min(60vh, 320px); overflow-y: auto` cap added earlier
  so an unusually long popup scrolls internally rather than growing
  past either fix.

- Investigated the reported "vocab feedback takes over 1 second" item:
  an exact-spelling match is already instant (graded locally, no network
  round-trip, fire-and-forget persistence). The remaining ~1s only occurs
  when the answer needs AI grading (not an exact match) — that delay is
  the grading call itself, already on the fastest `modelTier:'quick'`;
  shrinking it further would mean weakening the strict-spelling grading
  rule above, which the user asked for explicitly. No further change
  made; flagged to the user as a tradeoff rather than a bug to fix.

### 2026-12-05 — "Livros" tab: multi-photo book capture with page sequencing

Replaced the same-day "Fotos" tab above — the user's actual need is
photographing physical book pages (one chapter at a time, across many
sessions) and having the app assemble them, in the right order, into one
continuous document per book, not one-off news-style articles.

- New top-level **"Livros"** tab, with its own subtabs "Meus livros"
  (list of saved books; tap one to read it) and "Adicionar páginas"
  (capture/upload flow). Replaces the "Fotos" tab entirely — the
  Notícias tab no longer has a photo-upload path.
- Data model: two collections, `books` (`{id, title, createdAt,
  updatedAt}`) and `bookPages` (`{id, bookId, pageNumber, order,
  text, addedAt}`), loaded in full client-side at startup like every
  other collection in this app (see the standing db-query rule just
  below). `order` is the single source of truth for a book's reading
  sequence; `pageNumber` is the page number printed on the physical page
  (as OCR-detected, editable), kept separately for display/sequencing
  logic but not itself the sort key.
- Capture: "Tirar foto" opens the camera one photo at a time (standard
  mobile behavior — a camera capture input can't multi-select); "Escolher
  arquivos" is a `<input type="file" multiple>` picker for selecting
  several page photos from the device at once. Either way, each photo
  goes through OCR via `sample.json` (not plain `sample`, since this call
  needs structured output): `{"pageNumber": integer or null, "text":
  "..."}`, prompted to only report a page number if clearly legible
  (never guess one).
- Auto-sequencing: each newly-OCR'd page is inserted into the in-memory
  staging list at the position its detected `pageNumber` implies relative
  to the other staged pages (first staged page with a higher number);
  a page with no detected number goes to the end. This only decides where
  *new* arrivals land — it never re-sorts pages the user has since moved,
  so manual fixes stick.
- Manual reorder: per the user's explicit request ("give me the option to
  edit the order in case u make a mistake"), each staged page has ▲/▼
  buttons to move it, an editable page-number field, an "Editar" button
  for the extracted text (OCR misreads happen), and a remove (✕) button —
  all before anything is written to the db. Nothing is persisted until
  "Salvar no livro" is pressed.
- Adding more pages to an existing book later (the user's explicit "I'm
  going to do 1 chapter at a time" workflow): the upload flow's book
  picker lists existing books alongside "+ Novo livro"; on save, the
  newly staged pages are merged into that book's existing pages using the
  same page-number insertion logic (`mergeBookPages()`), then the whole
  merged list is renumbered 0..n-1 into `order` and every page doc in the
  merged list is rewritten. This is simpler and safer than a partial
  update, and is cheap enough at the scale of one person's book chapters.
- Reading a book reuses the existing highlight-to-translate /
  highlight-to-save-vocab pipeline for free: the book's full text (pages
  joined in `order`) is rendered into a `.article-body` container, the
  same class the Notícias article view uses, so no separate selection
  handling was needed.

### 2026-12-05 — Standing rule: never call `.limit()` above 1000 on `db` collection queries

**Root cause of two separate "Não foi possível carregar seu progresso
salvo agora" outages this project has hit:** a `State.db.collection(...).
limit(N).get()` call in the startup `Promise.all` (in `loadAllProgress`)
with `N` over the platform's enforced per-query cap. The cap is **1000**
documents per query — confirmed both by the `db_query` MCP tool's own
parameter description ("Documents per page, 1 to 1000") and by
reproducing the bug directly: raising `bookPages`'s limit to 2000 made
the in-page call reject, which failed the whole `Promise.all` (every
other collection's data — vocab progress, saved articles, everything —
silently failed to load too) and surfaced this exact banner. Dropping it
back to 1000 fixed it immediately.

**The rule, going forward, with no exceptions:** every
`State.db.collection(<name>).limit(N).get()` call anywhere in this app's
code — present and future — **must have `N` ≤ 1000**. Before adding any
new collection to the startup bulk-load (`loadAllProgress`'s
`Promise.all`), or any other bulk `.get()` call:
1. Set its `limit()` to 1000 by default, same as every existing one
   (`progressVocab`, `userVocab`, `vocabExamples`, `bookPages`, etc.) —
   never reach for a bigger number "to be safe."
2. Because **all** collections are fetched together in one
   `Promise.all` at startup, **one** query exceeding the cap fails
   **every** collection's load, not just its own — so this mistake is
   disproportionately disruptive and easy to miss in review (the broken
   query looks fine in isolation; only the combined failure is visible,
   as a generic banner with no collection name in it).
3. If a single collection could plausibly need to hold more than 1000
   personal-use records (unlikely for this app's scale, but possible for
   `bookPages` if the user photographs a very long book), that is a sign
   it needs real pagination (`cursor`-based paging, as `db_query`
   supports) rather than a one-shot bulk load — raising the limit number
   is never the fix.
4. After adding or editing any `.limit(` call, grep the whole file for
   `\.limit\(` and manually confirm every match is ≤ 1000 before
   publishing — do not rely on only checking the one line just edited,
   since this bug class is invisible until the whole startup load is
   exercised live in the published app.

### 2026-12-05 — Book reader: PT/EN parallel text, synced highlighting, book-tagged vocab

The user is photographing pages of a physical Portuguese book ("Um Gato
de Rua Chamado Bob") into the Livros tab (see the entry above), and also
owns the English edition as an EPUB, and wants to study from both at
once: a highlighted Portuguese phrase should show the *actual* English
wording from that edition rather than a fresh AI translation, viewable
side-by-side or stacked with the English kept in sync, and terms saved
from the book tracked separately so they can be studied/filtered as
"vocab learned from this book."

**Copyright boundary (standing rule, not just for this book):** Claude
will not read a user's e-book file (EPUB, PDF, etc.) and extract/copy
substantial passages (e.g. a whole chapter) into the app's storage, even
for a book the user legitimately owns, even for personal study use, and
even at the user's explicit request. That would mean Claude itself
reproducing a continuous section of a commercially published creative
work. This is a hard line, not a per-book judgment call — treat it the
same way for any future book.
- The resolution, mirroring the **existing** pattern already in this
  project for news articles (user pastes text they copied themselves;
  Claude builds the paste box and never rewrites or copies the content
  in on its own): each book in Livros has its own "Texto em inglês
  (colado por você)" box. The user pastes in English text themselves,
  from their own copy, however they choose to get it out (their e-reader
  app, a text editor, etc.) — Claude does not open or read the source
  file to do this for them. Stored verbatim in `books/{id}.enText`
  (plain string field on the book doc, not a separate collection — there
  is no reliable way to align e-book text to the physical book's printed
  page numbers, so it is matched by AI content-lookup at highlight time,
  not by page).
- Default highlight behavior on a book's Portuguese text: if the book
  has `enText` saved, `sample.json` is asked to locate (not translate)
  the exact corresponding passage, copied character-for-character from
  that saved text — explicitly instructed not to paraphrase — so Claude
  is locating within text the user already supplied, not authoring a new
  translation each time. Falls back to a plain AI translation (same call
  as the news reader) only when the book has no `enText` yet, or no
  match is found.
- Three reader view modes on a book's detail page — **Português**
  (default; translate-or-lookup popup, same mechanism as Notícias),
  **Lado a lado** (PT left / EN right), **Empilhado** (PT top / EN
  bottom). In the two dual views, locating the matching English passage
  also wraps it in `<mark>` inside the English panel and scrolls it into
  view, so the two languages stay visibly in sync as the user highlights.
  Marking uses `background:var(--ink); color:var(--bg)` (inverted tone,
  not a color) per the project's grayscale-only design rule.
- Highlight-to-save-vocab from a book (same underlying
  `saveHighlightToVocab()` helper used by Notícias and the vocab example
  box) now accepts an `extra` fields object; a save from inside a book
  tags the new vocab item with `bookId`/`bookTitle`. These tagged items
  show up in two places: a "Vocabulário deste livro" list on the book's
  own Livros page (live-updated on save), and a new **Livro** filter
  (alongside the existing status filter) on the Progresso vocab list, so
  the user can isolate exactly what they've learned from one book.
- Detection order in `checkSelectionAndTranslate()`: a book's Portuguese
  panel (`.book-pt-body`) is checked *before* the generic `.article-body`
  match, even though it also carries the `article-body` class (for
  shared styling) — otherwise it would be caught by the news-article
  branch instead of the book-specific one. The English panel
  (`.book-en-body`) deliberately does **not** carry `article-body`, so
  highlighting it never triggers any translate/save flow — only the
  Portuguese side drives highlighting, per the user's request.

### 2026-12-05 — Book reader refinements (follow-up same day)

- **"Texto em inglês" box is append-only, not edit-in-place.** Earlier
  design pre-filled the textarea with the book's full saved `enText` and
  overwrote it wholesale on save; the user found this confusing (pasted
  text stayed visible after saving, when it should read as "already
  done"). Changed to: the textarea always starts empty (shows a status
  line with the currently-saved character count instead of the text
  itself), each save appends the textarea's trimmed content to the
  existing `enText` (joined with a blank line) rather than replacing it,
  and the textarea is cleared after a successful save. Matches the
  user's chapter-at-a-time workflow — each visit, paste just the new
  chapter, save, done.
- **Bug fixed: the EN-text save button could fail completely silently.**
  The original handler fired `State.db...set(...).catch(()=>{})` without
  `await` and with no try/catch around the whole handler; a database
  rejection (sync or async) aborted the function before reaching the
  success banner, so the user saw literally nothing happen, and the
  banner that *did* show was unconditional so it would have lied about
  success even if it had been reached. Confirmed via `db_query` that the
  book doc's `updatedAt`/`enText` genuinely never changed — not just a
  missed-the-banner UX issue. Fixed by awaiting the write inside a real
  try/catch spanning the whole handler, always surfacing either a
  success message (with character count) or the actual error text,
  disabling the button mid-save. Generalize this pattern if another
  silent-failure report comes in elsewhere: fire-and-forget persistence
  (used throughout this app for responsiveness) must never be the thing
  standing between an action and the user's only feedback about whether
  it worked — wrap the save itself in try/catch and show the result,
  even when the surrounding UI update stays optimistic.
- **Superseded same day:** dual views briefly stopped showing the
  translation popup at all (save-button-only), then the user reversed
  that — all three view modes (Português, Lado a lado, Empilhado) now
  show the same popup with the looked-up/translated text, uniformly.
  What stuck from that detour: the popup no longer restates the
  highlighted Portuguese text itself (just the English content + Salvar
  button — the user found repeating what they'd just highlighted
  pointless), it's positioned flush to the **left margin** of the
  viewport (`positionPopupInLeftMargin()`) instead of right over the
  selection (which `positionPopupNear()` was doing, overlapping the text
  in the wide book columns), and it uses a dedicated `.popup-light`
  style (white background, black text) instead of the app's normal
  dark popup — scoped to book highlights only via a CSS class added/
  removed per popup type, so the news/vocab-example popups are
  unaffected. `highlightInEnPanel()`'s sync-highlight in the dual views
  is unaffected by any of this — it was never tied to which popup style
  showed.
- **English-panel highlight now targets the precise highlighted words,
  not the whole sentence.** The lookup prompt (now factored into
  `lookupEnglishMatch()`, shared by both the single and dual-view paths)
  was changed from "find the corresponding English sentence or passage"
  to explicitly ask for the shortest matching span corresponding to just
  what was highlighted — reported bug: highlighting one Portuguese word
  was marking an entire English sentence.
- **One-time, explicitly scoped exception to the PERMANENT "no accent
  hues" design rule:** the English-panel sync-highlight `<mark>` uses a
  soft, low-contrast yellow background (`#f5e8a6`) with explicit black
  text (`color:#000`), replacing an earlier grayscale (inverted ink/bg)
  version. The user was told this conflicts with the PERMANENT rule
  before it was made, and explicitly approved it as a one-time exception
  for this specific element ("i give you permission to make this one
  exception to the accent hues/color scheme. but otherwise keep that
  rule," 2026-12-05) — the PERMANENT rule itself is unchanged and still
  applies everywhere else in the app; do not read this as license to
  introduce color elsewhere without the same explicit, per-instance ask.
- **Further book-reader refinements (same day, 2026-12-05):**
  - The left-margin popup (`positionPopupInLeftMargin()`) is now
    anchored to the actual left edge of the Portuguese text column
    (`#book-pt-panel`'s own bounding rect), not a fixed viewport offset
    — it sits flush against the real content border instead of leaving
    dead whitespace, while still clamping to the viewport edge as a
    fallback.
  - PT and EN text are now rendered as one `<p class="book-para"
    data-text="...">` element per paragraph (split on blank lines) in
    both panels (`paragraphsHtml()` / rewritten `renderBookReaderBody()`),
    instead of one flat text blob — needed so a specific paragraph can be
    found and measured. In "Lado a lado" (side-by-side) mode, each panel
    scrolls independently (`max-height:70vh; overflow-y:auto`), and
    highlighting a Portuguese paragraph scrolls the English panel so the
    matched English paragraph's top aligns with the highlighted
    Portuguese paragraph's top (`highlightInEnPanel()`'s
    `panel.scrollTop +=` adjustment).
  - The popup's translation is now **always freshly LLM-generated**
    ("make sure that popup translation is llm generated not the version
    of translation in english that i pasted in") — `handleBookHighlight()`
    runs the AI translation call and the pasted-text lookup
    (`lookupEnglishMatch()`) in parallel; the AI translation is shown in
    the popup, the lookup result is used only to drive the English-panel
    highlight, never shown in the popup itself.
  - Saving a book highlight to vocab now stores **both** translations as
    separate fields — `llmTranslation` (the AI-generated one shown in the
    popup) and `bookTranslation` (the pasted-English-text lookup match,
    may be empty if no match was found) — per: "store both the LLM
    generated translation as well as the corresponding english
    transaliton from the text i pasted in. both versions of translated
    text stored." `renderBookVocabList()` displays both, labeled "IA:"
    and "livro:", when present; falls back to the old single `en` field
    for entries saved before this change.
  - Second explicit, scoped exception to the PERMANENT "no accent hues"
    rule is **not** actually needed here — the "Salvar no vocabulário"
    button in `.popup-light` was changed to black text on light grey
    (`#eee`/`#000`), which the user explicitly asked for and approved
    ("the button that says 'Salvar no vocabulario' should be black text
    with a very light grey background. i give you permission to make
    that styling change but keep the overall rule about style you
    already had otherwise," 2026-12-05) — grey is within the grayscale
    rule already, so this is a style tweak, not a rule exception.
- **Book reader, third round of refinements (same day, 2026-12-05):**
  - Root cause found and fixed for "the English text looks cut off": the
    English panel had a fixed internal scrollbox (max-height + overflow),
    much shorter than a long, naturally-flowing Portuguese column (many
    OCR'd pages) — so the box simply ran out of its own height as the page
    scrolled, even though the full saved English text was intact in the
    database. Fix: neither panel scrolls internally anymore; both flow
    naturally with the page. In side-by-side view, alignment with a
    Portuguese highlight is done by nudging the English panel's own
    `margin-top` (not `scrollTop`) so the matched paragraph's top lines up
    with the highlighted paragraph's top — "only one side should need to
    move to stay aligned with the other and the english version can be the
    moveable one."
  - The app's main content width was widened (880px → 1100px) for more
    comfortable side-by-side reading, per "the view panes... got very
    narrow. i want them to be wider."
  - The solo "Português" view's text column (previously full card width) is
    now capped at 600px and centered — "a little bit wider than" one
    side-by-side column's width, not the full width — with the hint line
    above it constrained/centered to match, so they read as one visual
    block. Side-by-side view's width/layout is explicitly unchanged per
    "side by side view looks great. dont change that right now at all."
  - **Vocab-save rule (applies to news highlights too, not just book
    highlights — one shared function):** a highlighted **single word** that
    is a conjugated verb is saved as its infinitive; a single non-verb word,
    or **any multi-word phrase** (even one containing a verb), is always
    saved exactly as written, never reduced to just one verb inside it. Per:
    "save the infinitive of the verb if i highlighted a single word and its
    a verb. otherwise save the exact form of the text as written. implement
    the same thing on the noticias tab as well."
  - **"Empilhado" (stacked) view mode removed entirely** — "get rid of
    empilhado view tab entirely i dont like it." Only "Português" and "Lado
    a lado" remained until the next item added a third.
  - **Added a text-size control**: one number input (1–100%, default 100)
    next to the view-mode toggle, scaling both reading panes' font size
    together (persisted in the browser's local storage, not the database —
    it's a personal display preference, not study data).
  - **English panel's sync-highlight now clears when the Portuguese
    selection is cleared**, instead of staying lit indefinitely — "when i
    unhighlight the portuguese text, the corresponding text in english
    should also unhighlight."
  - **Popup positioning now differs by view mode, intentionally:** in solo
    "Português" view, the popup's top levels with the first line of the
    highlighted text (a margin-note look), per "align the popup translation
    text so the first line of text in the popup aligns to the first line of
    highlighted portuguese text... fixed to that alignment and not move
    down with me as i scroll" (it's `position:fixed` with no scroll
    listener, so this was already structurally true — only the vertical
    anchor point changed). Side-by-side/live-translate view keeps the
    popup's top a little below the bottom of the highlight instead (the
    fix from the round before this one, to avoid overlapping the text) —
    these are deliberately different behaviors per mode, not one replacing
    the other.
  - **New third view mode, "Tradução ao vivo"** (live translation): same
    side-by-side layout as "Lado a lado," but the right panel starts blank
    instead of showing pasted/saved English text. Highlighting Portuguese
    text replaces the right panel's content with that highlight's fresh
    LLM translation and its own "Salvar no vocabulário" button (styled to
    match the popup's grey button) — no saved English text or popup
    involved at all. The panel's `margin-top` is set fresh from zero each
    time (its content is fully replaced per highlight, unlike the
    side-by-side panel's persistent full text) so its top lines up with the
    highlighted paragraph's top, the same alignment idea as side-by-side.
    Deselecting resets it to a blank placeholder, same as the side-by-side
    panel's highlight clearing.
