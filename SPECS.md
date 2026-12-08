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

- **2026-12-05 (same day, later round): Livros navigation, vocab browsing,
  reading bookmarks, and a bug fix.**
  - **Nav tab renamed again:** "Feedback" → "Changes to make" → finally
    **"Mudanças a fazer"**, per "the changes to make tab - that tab header
    language should be in portuguese like the other tabs." The `<h1>`
    inside that view was updated to match.
  - **"Livros" tab moved to right after "Frases"** in the main nav order
    (was after "Notícias").
  - **Vocabulário tab: new "Ver lista completa" browsable view** — shows
    every saved vocab item (book-sourced and otherwise) without quizzing,
    with chip filters to narrow to "Todos" or one specific book. Separate
    from the existing quiz flow entirely.
  - **Livros list now shows a per-book vocab count** alongside the page
    count, so saved terms from a book are discoverable from the list too.
  - **Reading-position bookmarks**, stored on the book's own Firestore doc
    (not localStorage) as `lastHighlight` and `furthestHighlight`, each
    `{paraIndex, snippet, updatedAt}`:
    - `lastHighlight` always updates to the most recently highlighted
      paragraph.
    - `furthestHighlight` only ever advances forward (never retreats), so
      going back to review earlier text doesn't overwrite the "how far
      I've gotten" marker — per "maybe i went back up and highlighted
      something to review even though i had advanced further down... so i
      want to differentiate between the last text i highlighted and the
      furthest text... that i highlighted."
    - Two buttons, "Onde parei" and "Ponto mais avançado," jump-scroll to
      and briefly flash-highlight the corresponding paragraph. Styled grey
      like the Salvar button (`.save-vocab-light`).
  - **Those two buttons, plus the three view-mode buttons (Português/Lado a
    lado/Tradução ao vivo), are tucked into a collapsible menu** in the
    left margin: a small `☰` icon (same grey styling), minimized by
    default, expands to show the buttons on click. The top-level view-mode
    segmented control stays visible as before — the menu duplicates those
    same buttons for convenience, it doesn't replace them.
  - **Cross-mode/cross-tab scroll-position preservation:** switching
    between Português / Lado a lado / Tradução ao vivo (or changing the
    text-zoom %) keeps your scroll position aligned to the same paragraph
    across the switch, instead of resetting to the top — per "all tabs of
    the livros page should have associated alignment such that if im on
    the side by side view and scrolled to a certain point... and i move to
    the portuguese tab or the ao vivo tab, they open immediately scrolled
    down to the same corresponding text."
  - **New on-demand "Ver frase do livro" button**, next to the Salvar
    button on both the "Português" and "Tradução ao vivo" tabs: reveals
    the exact corresponding English sentence from the book's saved English
    text, only when clicked (never pre-fetched) — per "add a new button...
    that when clicked, displays the translation from the pasted text -
    just display the entire sentence that corresponds to the highlighted
    portuguese text. dont show that translation unless that button is
    clicked."
  - **Bug fixed: Livros tab appeared completely blank when opening a
    book.** Root cause: an earlier refactor this session (extracting
    `getBookPtText()`) removed the inline `pages` variable from
    `openBook()` but left a `${pages.length} página...` reference in its
    template literal — a `ReferenceError` thrown mid-template-evaluation,
    before `view.innerHTML` was ever assigned, while the book list was
    already hidden. Net effect: an empty screen with no visible error.
    Fixed by restoring a `pages` lookup (`Object.values(State.bookPages)
    .filter(p=>p.bookId===id)`) at the top of `openBook()`.

- **2026-12-05 (same day, later round still): book vocab list moved into a
  full-screen modal.** Previously "Vocabulário deste livro" was a static
  card at the bottom of the book page. Per "instead, add it to the menu on
  the left of the page (in the 3 line menu), and when selected, have a
  popup modal show in front of the book text, completely covering the
  book text... with an x in the top right to close it": it's now opened
  via a "Vocabulário deste livro" button inside the ☰ nav menu, and shows
  as a full-viewport opaque overlay (`.full-modal`, z-index above
  everything else in the reader) with a round ✕ close button fixed at the
  top right — the book text is not visible at all while it's open.
  (Investigated a report that a newly-saved term "didn't show up
  anywhere" — confirmed via direct database query that saves ARE
  persisting correctly to `userVocab`; the practical issue was just that
  the list lived at the bottom of a long page, easy to miss/not scroll to.
  This modal move addresses that.)

- **2026-12-06: batch of 10 items from the "Mudanças a fazer" / feedback
  log, all implemented in one pass.**
  - **"Mudanças a fazer" tab moved to the last position** in the main nav
    (was just before "Progresso").
  - **Vocab quiz defaults changed:** direction defaults to **EN → PT**
    (was "Misto"), and the "Personalizar" status filter defaults to
    **"Novo"** (was "Tudo"). Per "Have the default vocab quizzes be from
    English to Portuguese not mixed. And to default to novo / new words
    not all."
  - **Quiz pools no longer silently widen to the whole vocab list when an
    explicit category (Novo/Errado/Marcado, or "Personalizar" with a
    specific status) is empty** — they now show "Nada para revisar nessa
    categoria agora" instead. Only "Prática mista" (and "Tudo" in
    Personalizar) still mix in everything. Per "Do not repeat words in the
    vocab list until explicitly selecting that I want to review mistakes
    or starred entries. Or if I explicitly state that I want to review
    all."
  - **Delete/edit added for user-added vocab items** (not the curated
    source-file vocab list — that stays out of scope for in-app editing):
    in the vocab quiz's feedback screen, in "Ver lista completa," and in a
    book's vocabulary modal. Shared helpers `vocabRowHtml`/
    `wireVocabRowActions`/`deleteUserVocabItem`/`editUserVocabItem`. Per
    "add ability to delete an item from the list, and another ability to
    edit an item in the list... from the feedback section of the vocab
    quiz. Also add this ability to the place where I can just read
    through the vocab words."
  - **"Marcar como correto mesmo assim" is now a toggle, not a one-shot
    button** — clicking again undoes it, reverting the verdict and the
    correct/incorrect counts. Per "I need a way to undo that in case I
    click it by mistake."
  - **Example sentences (vocab study/quiz) now vary their tense/mood**,
    picked randomly per word from the tenses the app already covers
    (present, preterite, imperfect, futureSimple, conditional,
    presentSubjunctive, imperativeAffirmative, presentProgressive,
    presentPerfect, pastProgressive) rather than defaulting to simple
    present every time. Per "use more conjugation tenses. More diverse
    tenses."
  - **A wrong quiz answer's exact guessed text is shown once on that
    question's immediate feedback screen, but is no longer persisted** —
    `recordAttempt` strips `userAnswer` from the saved record for wrong,
    non-"não sei" attempts, so it can't resurface later in Progresso or in
    the assistant's context (only the fact that the term was gotten wrong
    is kept, via the existing correct/incorrect counters). Per "don't save
    that wrong response and don't show me the wrong response ever again —
    just log the term I got wrong."
  - **Book highlight save (single word) now stores both the infinitive and
    the conjugated form, each with its own translation**: `pt`/`en` stay
    the infinitive and its meaning (unchanged — still what the quiz
    tests), plus new `ptConjugated`/`enConjugated` fields holding the
    exact highlighted form and its own in-context meaning, shown as a
    secondary "Na frase: …" line wherever the word is listed. Previously
    the infinitive PT was paired with the conjugated form's EN meaning,
    a mismatch. Per "I would want the infinitive translation as well. And
    the conjugated original term. So, conjugated Portuguese term, and its
    infinitive... and the translation of the infinitive form and the
    translation of the conjugated form."
  - **New "Buscar palavra" feature in the Vocabulário tab**: type a word
    or phrase in either Portuguese or English, get a translation, and
    optionally save it to the vocabulary — for looking something up that
    hasn't been encountered highlighted yet. Per "Add ability to enter a
    word in Portuguese or English manually and get the translation of it,
    and then have the option of saving that vocab word."
  - **Best-effort mitigation for a mobile-only bug**: highlighting a
    single word in the Livros "Português" tab was reported to sometimes
    cascade into highlighting the entire page, suspected to be the
    translate popup (which appears right over the highlighted text in
    that view) getting caught up in the browser's native touch-selection
    handling. Added `user-select:none`/`touch-action:manipulation` to
    `#translate-popup` so it can't participate in text selection at all.
    Not independently verified on a real device — flagged to the user to
    confirm whether this resolves it or the bug persists.

- **2026-12-06 (same day, later round): vocab quiz start flow simplified.**
  - **"Palavras novas" is now the first preset button** in the Vocabulário
    tab (was listed second, after "Revisar erros") — per "palavras novas
    should be at the top of the vocab page because i use that the most."
  - **The "Começar" button is gone.** The "Mostrar" filter row inside
    "Personalizar" (still tucked away/collapsed at the bottom, unchanged
    in position — "the filters should be tucked away at the bottom where
    they are now") now starts the quiz immediately the moment you pick an
    option there, using whichever "Direção" is currently set above it —
    there's no separate select-then-submit step anymore. Per "no need to
    press comecar button to start the quiz... whatever settings are
    applied in the settings get applied when pressing [a preset] button
    with no more comecar button." The four named preset buttons
    (Palavras novas/Revisar erros/Marcados/Prática mista) are unchanged
    one-click shortcuts, now joined by "Mostrar" itself working the same
    way for the categories ("Aprendendo," "Dominado") that don't have a
    dedicated preset button.

- **2026-12-06 (same day, yet another round): Vocabulário tab setup
  redone as a single mode+filter+"Começar" flow — supersedes the
  "auto-start" round directly above it, which the user asked to revert.**
  - **Three mode-select buttons, stacked under the header** (none of them
    navigate or start anything by themselves — clicking one only records
    which mode "Começar" will launch, shown by a highlighted/selected
    look): **"Fazer teste"** (new, added above the others — a vocab quiz),
    **"Estudar vocabulário"** (unchanged meaning — browse word-by-word, no
    test), **"Ver lista"** (renamed from "Ver lista completa" — browse
    everything at once, no cards). "Fazer teste" is the default-selected
    mode on load (matches the learner's most-used prior flow, quizzing on
    new words).
  - **"Estudar vocabulário" no longer shows a dynamic "X de Y revisadas"
    count** in its subtitle — just a fixed description now. Per "dont
    list the numbers inside that box like 19 de 1312 revisadas, etc."
  - **The four old preset shortcut buttons (Palavras novas/Revisar
    erros/Marcados/Prática mista) are removed from the Vocabulário tab
    entirely** — gone, not hidden. (The Painel/dashboard's own,
    separate quick-start buttons with the same names are untouched; they
    weren't part of this request and still use the underlying
    `startVocabPreset()` function, which was kept for that reason.)
  - **"Direção" and "Mostrar" are both pure settings now — clicking an
    option in either just selects it, and does NOT start anything.** This
    reverses the "Mostrar" auto-start behavior from the round just above.
    Per "when clicking the mostrar options to change them, i dont want
    that to start a quiz. it should just be a setting."
  - **"Mostrar" reordered to Novo, Errado, Marcado, Tudo; "Aprendendo" and
    "Dominado" chips removed** (the quiz pool logic (`vocabPoolFor`)
    still supports those two categories internally — only their chips in
    this row are gone). Defaults unchanged: Direção = EN → PT, Mostrar =
    Novo.
  - **"Começar" is back, and is now the ONLY way to launch anything from
    this tab** — quiz, Estudar vocabulário, or Ver lista alike. It reads
    the selected mode button + the current Direção + the current Mostrar,
    and applies all three together — e.g. mode "Estudar vocabulário" +
    Mostrar "Novo" clicked → Começar starts Estudar vocabulário scoped to
    only new words. Per "this is the only way to start a vocab quiz or to
    start estudar vocabulario or to start ver lista and the filters
    applied in Direcao and mostrar are always applied... when clicking
    comecar."
  - **The word "Personalizar" is gone, and "Mostrar"/"Começar" are no
    longer tucked inside a collapsed section** — both are always visible
    on the page now, right below "Direção."
  - **"Buscar palavra" moved to the top-right of the page**, as a small
    pill-style outlined button (`.lookup-corner-btn`) — deliberately
    different in shape/weight from the mode-select buttons and chips, so
    it reads as a separate, unrelated action — but still built from the
    same grayscale CSS variables as everything else, per the user's
    explicit "keep the main styling the same."

- **2026-12-06 (same day, follow-up round): Painel (dashboard) shortcuts
  reworked to reuse each tab's own current settings, and Frases tab
  redone the same way the Vocabulário tab was redone above.**
  - **Painel: "Palavras dominadas" stat removed** from the top stats row.
  - **Painel's Vocabulário section gets a "Começar" button** that applies
    whatever mode/Direção/Mostrar is currently set on the Vocabulário tab
    itself (via a shared `runVocabStart()` function, now called both by
    the Vocabulário tab's own "Começar" and by this Painel button) — so
    the front page can launch a quiz/estudar/lista using the same
    settings already configured on the Vocabulário tab, no extra taps.
    The existing four named vocab preset shortcuts on Painel
    (Palavras novas/Revisar erros/Marcados/Prática mista) are unchanged.
  - **Painel's Frases section: preset shortcuts trimmed to just one**
    ("Tempos não praticados") — the "Prática mista" preset was removed
    (Misto is already selectable via the Frases tab's own "Foco" filter,
    making the dedicated button redundant) and the "Marcados" preset was
    also removed per explicit request. The old "Foco na área mais
    difícil" preset button is also gone — replaced by a plain,
    non-interactive text summary (not a button or filter) showing the
    single tense the user struggles with most and its error rate, e.g.
    "Seu ponto mais fraco em tempos verbais: Pretérito (42% de erro em 12
    tentativas)." Per "I want it to indicate somewhere on the page not as
    a button or filter what my weakpoints are... across tenses only."
  - **Painel's Frases section also gets a "Começar" button**, mirroring
    the Vocabulário one — launches sentence practice using whatever
    Direção/Foco/tense/verb/irregulars-only is currently set on the
    Frases tab (via a new shared `runSentenceStart()` function).
  - **Frases tab fully redone to match the Vocabulário tab's
    filter-then-Começar pattern:**
    - The old preset shortcut row (Prática mista/Marcados/etc.) and the
      collapsed "Personalizar" section are both gone from this tab.
      "Direção" and "Foco" (and the tense/verb pickers that appear
      depending on Foco) are always visible on the page now, never
      hidden behind a disclosure.
    - "Foco" options are now Misto, Tempo específico, Verbo específico —
      **"Mais difícil" and "Algo não praticado" are both removed**
      entirely as Foco options.
    - **New "Apenas verbos irregulares" checkbox**, not mutually
      exclusive with Foco — it's an independent filter that can combine
      with Misto or Tempo específico. It only appears when Foco is NOT
      "Verbo específico" (picking a specific verb already determines
      regularity, so the checkbox is hidden in that case). When checked,
      every generated sentence is forced to use an irregular verb
      (replacing the old 50%/40% probabilistic irregular-verb chance).
    - **"Começar" added at the bottom of the tab** — the only way to
      start sentence practice from this tab now, applying Direção + Foco
      (+ tense/verb + irregulars-only) together.
    - **New defaults: Direção = EN → PT, Foco = Misto** (previously
      Direção defaulted to Misto).

- **2026-12-06 (same day, third round): Painel trimmed further to just
  "Começar" per section, plus a new Livros section.**
  - **Painel's Vocabulário section: the four named preset shortcuts
    (Revisar erros/Palavras novas/Marcados/Prática mista) are removed.**
    Only the "Começar" button remains (still using the Vocabulário tab's
    own current mode/Direção/Mostrar settings via `runVocabStart()`).
  - **Painel's Frases section: the "Tempos não praticados" preset button
    is removed too.** Only the "Começar" button remains (still using the
    Frases tab's own current Direção/Foco/irregulars-only settings via
    `runSentenceStart()`). The plain-text weak-tense summary added in the
    prior round is untouched.
  - **New "Livros" header added to Painel**, below Frases, listing one
    button per saved book (by title). Clicking a book's button jumps
    straight into reading that book (same as opening it from the Livros
    tab's own list).
  - Note: `startVocabPreset(key)` and `startSentencePreset(key)` are kept
    in the code — they're no longer called from Painel, but are still
    used by each practice session's own "praticar de novo"/"again"
    button (`vocab-again`, `sentence-again`).

- **2026-12-06 (same day, fourth round): "Começar" buttons and selected
  filter chips on Vocabulário/Frases no longer invert to black
  background/white text.**
  - User dislikes the black-bg/white-text look (`var(--accent)`/
    `var(--accent-ink)`, which are literal black/white per the core
    grayscale rule) specifically for: all four "Começar" buttons
    (Vocabulário tab, Frases tab, and their two Painel shortcuts) and the
    selected state of the mode-select buttons (Fazer teste/Estudar
    vocabulário/Ver lista) and the Direção/Mostrar/Foco segmented filters
    on the Vocabulário and Frases tabs.
  - Replaced with a plain outline look, still strictly grayscale (stays
    within the PERMANENT "no accent hues" rule): selected/active state is
    `background:var(--surface-2)` + `color:var(--ink)` + `border-color:
    var(--ink)` (an outline rather than an inverted fill); the four
    "Começar" buttons are `background:var(--surface)` with a `2px solid
    var(--ink)` border.
  - Scoped narrowly to those specific buttons/IDs — every other place
    that still uses `--accent`/`--accent-ink` (other `.btn.primary`
    buttons like "Salvar"/"Enviar", the book reader's mode toggle, the
    progress page's vocab filter, subtabs, chat bubbles, book-list chips)
    is untouched, since the user didn't ask to change those.
  - The same outline look (not the black/white invert) was later also
    used, by extension, for the brand-new "Terminações" tab's mode/filter
    buttons and "Começar" (2026-12-07 entry below) — built that way from
    the start, not retrofitted, matching the user's stated taste.

- **2026-12-06 (same day, fifth round): reading position on Livros now
  survives switching to another tab and back.**
  - Bug: hiding the Livros view (`display:none`, same CSS toggle every
    tab uses) shrinks the page's scrollable height, so the browser clamps
    `window.scrollY` to 0 before the tab is even gone. Coming back to
    Livros therefore always landed at the top, losing the reading spot.
  - Fix: `switchView()` now captures `window.scrollY` just before leaving
    the Livros view, but only when a book is actually open for reading
    (not just sitting on the book list), and restores it (via
    `requestAnimationFrame` + `window.scrollTo`) right after switching
    back to Livros with that same book still open. No change to the
    book's content/markup — purely a scroll-position fix, per "I want it
    to be at the very same spot of the book that I left off, with no
    change on the page from before I left."

- **2026-12-06 (same day, sixth round): Assistente (the AI chat tab)
  answers very briefly by default.**
  - `buildGroundingContext()`'s instructions to the model now say,
    explicitly: keep every answer to a sentence or two (or a short list
    at most) by default, never pad with unrequested background/caveats/
    follow-up explanation, and only go longer when the learner's own
    message explicitly asks for more depth. Per "i just want very brief
    answers all the time. i can always follow up with more questions
    whenever i want there." Replaces the prior, weaker "keep answers
    reasonably concise unless the learner asks for more depth" line.

### 2026-12-07 — "Mudanças a fazer" batch (3 items) + new Terminações tab

- **Buscar palavra (manual lookup) now translates exactly the form you
  typed, and separately saves the infinitive.** Previously the AI call
  normalized straight to the dictionary base form, so looking up a
  conjugated word (e.g. "fui") showed the infinitive's meaning ("to go")
  instead of the typed form's own meaning ("I went"). Now the AI returns
  both a literal translation (preserving tense/person exactly as typed)
  — which is what's displayed — and the dictionary base form + its own
  meaning, shown as a secondary "Infinitivo: …" line only when it
  differs. Saving still always stores the infinitive (`pt`/`en`), with
  the literal form carried on `ptConjugated`/`enConjugated` (same fields
  `vocabConjugatedHtml()` already renders as "Na frase: …" elsewhere),
  per "it should translate exactly the conjugation typed in... when
  saving... it should save the infinitive."
- **New "Terminações" tab** (between Frases and Livros), for drilling the
  regular verb-ending patterns directly, separate from the Vocabulário/
  Frases practice:
  - **"Ver cartões"**: browses the 9 tenses that have a regular -ar/-er/-ir
    ending table (`State.conj.regularEndings`), one tense per card, each
    showing the full eu/tu/nós/eles-elas-vocês × ar/er/ir grid (or a
    single "Terminação" column for tenses like futureSimple/conditional/
    futureSubjunctive whose ending doesn't branch by conjugation group),
    with a "Próximo tempo →" button to advance (wraps back to the first
    tense after the last).
  - **"Fazer teste"**: a fill-in-the-blank quiz — each question shows the
    target tense's name, an AI-generated English example sentence, and
    its Portuguese translation with the one conjugated verb replaced by
    "____"; the learner types just that verb form. Graded by exact
    (accent-sensitive, case/punctuation-insensitive) string match against
    the AI-provided answer — no extra AI grading call needed since the
    answer is already known from generation. Results feed the same
    tense/verb progress tracking (`recordAttempt`/`toggleFlag`/
    `overrideLast`) as Frases, so Progresso and the weakest-tense/verb
    stats include this practice too.
  - **"Verbos" filter**: Sem irregulares / Irregulares / Misto — controls
    which verb the quiz question is built around (regular verb picked
    freely by the AI, a specific irregular verb from
    `State.conj.irregularVerbs`, or a random mix). Has no effect on Cards
    mode, since the ending tables are patterns, not tied to one verb.
    Per "filters for irregulars, or without irregulars, or mixed."
  - Same mode-select + filter + "Começar" structure as Vocabulário/
    Frases, built with the grayscale-outline selected-state look from the
    start (see 2026-12-06 fourth-round entry above), not the black/white
    invert.
- **The book reader's ☰ navigation menu now closes when you click
  anywhere outside it** (previously only its own toggle button closed
  it), via one page-level click listener set up once (not re-added every
  time a book is opened) that hides `#book-nav-panel` on any click outside
  `#book-nav-buttons`. Per "if I click off the menu into the main page, it
  should close."
- **That same ☰ menu panel now has a solid white background** (`#fff`,
  with a border/shadow card look) instead of being transparent — its
  buttons each already had their own background, but the panel itself
  didn't, so book text showed through the gaps between them. Matches the
  existing `.save-vocab-light`/`.popup-light` pattern in this same reading
  UI of deliberately-white floating elements that don't follow the dark
  theme, since they sit over book text that doesn't either.

### 2026-12-07 — Terminações defaults + Painel shortcut

- **Terminações default Verbos filter changed to "Sem irregulares"**
  (was "Misto").
- **Painel gets a "Terminações" section**, between Frases and Livros,
  with its own "Começar" shortcut — same pattern as the Vocabulário/
  Frases sections: reuses whatever mode (Ver cartões/Fazer teste) and
  Verbos filter are currently set on the Terminações tab itself, via the
  same shared `runEndingsStart()` the tab's own "Começar" calls.

### 2026-12-07 — Terminações cards: examples, plus a data-accuracy fix

- **Each Cards tense now shows an illustrative example sentence** (one
  per tense, gaúcho dialect, written directly — not AI-generated, so it's
  stable), right-aligned just under the tense-name header: the Portuguese
  sentence, with its English translation beneath it. Per "add in
  portuguese an example use of the tense in a sentence... along with the
  english translation beneath it."
- **Each Cards tense also now shows three fully-conjugated example
  words** — one fixed verb per conjugation group (falar/-ar, comer/-er,
  partir/-ir, chosen because none of the 9 regular tenses have any stem
  change or spelling quirk for them), each conjugated across all four
  persons, below the existing abstract ending table. Per "add three
  example words, one for each type of word ending... conjugated with
  each of the conjugations."
- **Fixed a pre-existing data bug** in `imperativeAffirmative` found
  while building the above: `data/conjugations.json` (and the matching
  embedded copy in `index.html`) had the singular (tu/você) ending stored
  at the "eu" array slot instead of the "tu" slot (e.g. `ar: ["e", null,
  null, "em"]` instead of `ar: [null, "e", null, "em"]`), contradicting
  both the personLabels convention every other tense follows and the
  source `Regular conjugations.rtf` itself ("-e (você), -em (vocês/
  eles/elas)" — only two forms, no eu/nós). This silently mislabeled
  "eu"/"tu" on the Terminações Cards view since that feature launched
  earlier today; fixed in both files per AGENTS.md's parsed-data note.
- **Terminações quiz feedback now shows the English sentence again**
  (it was only shown during the question, not after submitting), per
  "when showing feedback after submitting the answer, show the english
  translation of the sentence again."

### 2026-12-07 — Terminações cards: example sentence placement/sizing fix

- Moved the example sentence from right-aligned (floating in the header
  row) to directly beneath the tense-name header, left-aligned, and sized
  to match the conjugated-verb rows below (15px, same as
  `.answer-compare`) instead of the smaller `.small` (13px) text. Per
  "put that example sentence on each card right beneath the header...
  make the font the same as the conjugated verbs below."

### 2026-12-07 — Terminações cards: scroll to top on every card

- `renderEndingsCard()` now calls `window.scrollTo(0, 0)` every time it
  renders — the first card included — instead of leaving the page at
  whatever scroll position the previous "Próximo tempo" click happened to
  land on. Per "every time the cartoes page is loaded for a new card...
  make sure the page is scrolled to the top... right now when i open the
  cards it is scrolled to the bottom."

### 2026-12-07 — Terminações cards: fix stray dash on mobile + example sentences now follow Verbos filter

- **Mobile bug fixed**: the ending-table cells (e.g. "-amos") now have
  `white-space:nowrap`. Without it, a narrow mobile column could line-
  break right after the hyphen — a normal Unicode break opportunity —
  stranding a "-" alone on its own line that looked like an unrelated
  extra dash. Per "there are extra dashes... not corresponding to
  anything."
- **Cards example sentences now respect the Verbos filter**, which
  previously only affected the quiz. Each tense now has two hand-written
  example sentences — one built entirely from regular verbs, one built
  around a genuinely irregular one (ir/ser/ter/fazer, matched to what's
  actually irregular in that specific tense) — and the card shows the
  one matching the current filter ("Sem irregulares"/"Irregulares"), or
  picks randomly between the two each render when "Misto" is selected.
  Per "have them only have regular verbs used... if sem irregulares
  selected. if irregulars is selected, then use irregulars... if mixed
  is selected, use mixed example verbs." This also caught and fixed a
  few of the original "regular" example sentences that had accidentally
  slipped in an irregular verb (e.g. "seja"/"era"/"tivesse"/"direi")
  alongside the intended regular one.

## Additional specs

### 2026-12-07: Mudanças a fazer — case-insensitive grading, Cards prev/next, quiz review card
- Case-insensitivity: Vocabulário and Terminações quizzes were already case-insensitive
  (exact-match comparisons go through `normalize()`, which lowercases; the AI-grading
  fallback in Vocabulário's `submitVocabAnswer()` already instructs the model to ignore
  case). The one gap was Frases' AI-grading prompt in `submitSentenceAnswer()`, which
  didn't say so explicitly — added "Ignore letter case entirely in every judgment above
  — differences in uppercase/lowercase are never a mistake." to that prompt.
- Terminações Cards: added a "← Tempo anterior" button alongside "Próximo tempo →" so
  the learner can move either direction through the 9 tenses (both wrap around via
  modulo). Removed the old "Recomeçar" label since navigation is now continuous both ways.
- Terminações quiz feedback: the feedback screen (`renderEndingsFeedback()`) now also
  shows the full tense card (endings table, example sentence, example conjugated words)
  for the tense just quizzed, right below the answer comparison, so the learner can
  review it in place. Shared the card-building markup into a new `buildEndingsCardHtml()`
  helper used by both the Cards view and the quiz feedback view, so they stay in sync.

### 2026-12-07: Terminações quiz — auto-retry on occasional "invalid_json" error
- User reported seeing "Não foi possível gerar a frase agora (invalid_json)" sometimes
  when taking Terminações quizzes — an intermittent case of the model returning
  malformed JSON for the sentence-generation prompt in `nextEndingsQuestion()`.
- Fixed by retrying the generation once automatically (silently, no error screen) when
  the error code is specifically `invalid_json`; any other error, or a second
  `invalid_json` in a row, still shows the existing "Tentar de novo" error card.
- Note: Frases' sentence generation (`submitSentenceAnswer`'s sibling generator) has
  the same unguarded `State.sample.json` call and could hit the same intermittent
  error, but wasn't reported as a problem and wasn't touched here — scope was Terminações only, as reported.

### 2026-12-07: Terminações quiz — fixed PT/EN sentence mismatch bug
- User reported a quiz question where the shown "Inglês" translation didn't match the
  Portuguese sentence being quizzed — it blended in an unrelated old sentence (likely
  bleed from the "avoid repeating recent sentences" list passed into the generation
  prompt) with the real translation tacked on as a parenthetical.
- Tightened `nextEndingsQuestion()`'s generation prompt: the avoid-list is now described
  explicitly as OLD sentences from earlier questions, not to be reused, translated, or
  referenced; and "en" is now required to be ONLY the English translation of the one new
  sentence — no extra clauses, no parenthetical additions, nothing from the avoid-list.

### 2026-12-07: Terminações Cards — full irregular-verb coverage for the "Irregulares" filter
- When the Verbos filter is "Irregulares", each tense card now shows:
  1. The tense name with "(Irregulares)" in the header.
  2. The existing example sentence (unchanged, one per tense).
  3. EVERY irregular verb that has data for that tense (not just one representative) —
     e.g. the "present" card now lists all 28 irregular verbs' present-tense forms, the
     "futureSimple" card lists fazer/dizer/trazer/haver, etc. — under "Exemplos
     conjugados (irregulares)". Per "across all irregular cards it should cover each
     and every one of the irregulars across all the tenses." A tense with zero irregular
     coverage (imperativeAffirmative) shows a note instead.
  4. The regular -ar/-er/-ir endings table beneath, under a "Terminações regulares"
     subheader, for reference.
  "Sem irregulares" and "Misto" cards are unchanged (endings table + the 3 regular
  ar/er/ir example words, as before).
- Shared `buildEndingsCardHtml()` (used by both the Cards view and the quiz feedback
  review card) now returns `{headerSuffix, exampleHtml, bodyHtml}` instead of three
  separate html pieces, so both callers stay in sync automatically.
- Data bug fix: `haver`'s forms are a single impersonal string per tense (e.g. "há"),
  not a 4-person array like every other verb — the new irregular-verb listing renders
  it as a single "impessoal" row instead of iterating 4 person slots.
- Data bug fix: `fazer`, `dizer`, `trazer`, and `haver` had their future-tense forms
  keyed as `"future"` in `irregularVerbs[].forms`, instead of `"futureSimple"` (the key
  every other tense and `regularEndings` uses). This silently hid all four verbs from
  anything doing `v.forms['futureSimple']` (the quiz's tense/verb picker, and this new
  Cards feature) — fixed in both `data/conjugations.json` and the embedded copy in
  `index.html`. Verified afterward that all 28 irregular verbs now surface under at
  least one tense card.

### 2026-12-07: Terminações Cards — toggle between grouped and one-verb-per-card for irregulars
- User wanted the option to switch between seeing all irregular verbs for a tense on
  one card (the prior behavior) and seeing each irregular verb on its own separate
  card, and to be able to pick either on different occasions.
- Added a new "Cartões de irregulares" setup control (shown only when the Verbos
  filter is "Irregulares"): "Todos juntos" (unchanged grouped behavior) vs. "Um verbo
  por cartão" (new — each (tense, irregular verb) pair gets its own card; prev/next
  moves through all ~93 such pairs, covering every irregular verb across every tense
  it's attested in). Labeled "← Anterior"/"Próximo →" instead of "Tempo anterior/
  Próximo tempo" in this mode since moving next/prev may stay within the same tense.
- `buildEndingsCardHtml()` now takes an optional `verbId`: with it, builds a
  single-verb card; without it (irregular filter, no verbId), builds the grouped
  all-verbs card as before. Quiz feedback review is unaffected (still grouped).

### 2026-12-07: Terminações quiz — fix recurring PT/EN mismatch, verb variety, infinitive shown, tense/EN moved to feedback-only
- The PT/EN sentence mismatch bug recurred even after the earlier prompt-tightening fix.
  Root-caused more precisely: asking the model for "en" (English) BEFORE "ptBlank" in
  the JSON schema let it draft the English gloss before settling on the exact
  Portuguese sentence, and asking for "ptBlank" as a THIRD independent string (instead
  of deriving it from the sentence + answer) gave three chances for the fields to
  drift apart.
  Fixed by reordering the generation schema to: 1) "pt" (the full, unblanked
  Portuguese sentence), 2) "answer" (the conjugated verb, copied verbatim from "pt"),
  3) "en" (translate the sentence just written) — translation now always comes last,
  after the Portuguese is fixed. `ptBlank` is no longer requested from the model at
  all; it's built in code by locating `answer` inside `pt` and blanking it, so the
  blank can never disagree with the sentence or the answer.
- "Give more variety to the verbs being tested, and give me the infinitive form so
  it's mainly just testing me on the conjugation": added `ENDINGS_QUIZ_REGULAR_POOL`,
  a hand-verified list of 10 common, unambiguously regular verbs per -ar/-er/-ir group
  (excluding verbs with c/g/ç spelling adjustments like "ficar"/"chegar"/"conhecer",
  which the mechanical stem+ending generator doesn't model). `pickEndingsTenseAndVerb()`
  now ALWAYS names a specific verb — from this pool for "Sem irregulares", from
  `State.conj.irregularVerbs` for "Irregulares", a mix for "Misto" — instead of letting
  the model pick its own regular verb. The chosen infinitive is now shown directly on
  the quiz prompt card ("Infinitivo: comer").
- "Don't tell me the tense on the prompt card... don't give me the English translation
  at all... just on the feedback page": removed the tense label and the English
  sentence from the quiz prompt screen entirely — the prompt now shows only the
  infinitive and the blanked Portuguese sentence. Tense and English translation still
  appear on the feedback screen afterward (unchanged there).

### 2026-12-07: Terminações quiz — fixed near-always-"tu" person bias
- User reported the quiz was almost always testing "tu" and rarely eu/nós/eles.
  Root cause: the generation prompt never named a person, and the dialect-rule text
  talks about "tu" at length (to get its gaúcho conjugation right) — that likely
  primed the model to default to "tu" almost every time.
- Fixed by explicitly picking a random person (eu/tu/nós/eles-elas-vocês) in code and
  instructing the model to use that subject, instead of leaving the choice to it.
  `endingsValidPersonIndices()` restricts the pick to persons that actually have a
  form for the given tense+verb (e.g. imperativeAffirmative only allows tu/vocês,
  since eu/nós have no imperative form; impersonal verbs like "haver" skip person
  selection entirely).

## 2026-12-07 — Fixed vocab quiz "repeated terms" bug + 3 more Mudanças items

- **Root cause of the repeated-terms bug** (user: "when I have novo selected
  in the filter menu before starting a quiz, I expect to not see repeated
  terms ACROSS quizzes"): the end-of-session "Praticar de novo" button
  always restarted via `startVocabPreset('mixed')`, regardless of which
  status filter (novo/errei/aprendendo/etc.) the just-finished session
  actually used. So a "novo"-only session, once continued, silently started
  pulling from the full wrong+learning+new+mastered pool — surfacing words
  the learner had just seen (now "wrong"/"learning") as if they were
  repeats. `progressVocab` was checked directly (queried with limit:1000,
  got back only 625 real documents, well under the existing 1000-doc
  startup-load cap) — so the earlier truncation hypothesis was ruled out;
  the cap was never the problem.
  Fix: `VocabSession` now remembers `statusFilter` (set by
  `startVocabSession`'s new third argument, threaded through from
  `startVocabPreset`/`runVocabStart`), and "Praticar de novo" re-runs
  `startVocabPreset(VocabSession.statusFilter)` instead of a hardcoded
  `'mixed'` — so a continued session keeps the same filter the learner
  picked, and already-answered words correctly drop out of the "novo" pool.
- Terminações quizzes: re-added the English translation to the quiz prompt
  screen (reverting just that part of the earlier "hide tense/EN until
  feedback" change) per "In terminações page, add English translation back
  to the prompt for quizzes." The tense name stays hidden, since only the
  EN removal was asked to be reversed.
- Vocab quiz feedback: removed the "Raiz latina" (Latin root) block from the
  example box per "Get rid of the roots shown in vocab quiz feedback" —
  scoped to the quiz feedback page only; "Estudar vocabulário" (study mode)
  still shows the root. `renderExampleContent`/`fillVocabExampleBox` take a
  new `showRoot` flag for this.
- Vocab quiz feedback: "Editar palavra"/"Excluir palavra" are now always
  shown, not just for user-added words, per "In vocab quizzes, at some point
  I saw the ability to edit or delete the term, but most times its not
  there. Those abilities should always be there on the feedback page." A
  curated (source-file) word can't be rewritten in place, so edits/deletes
  on one are now recorded as a per-word override in a new `vocabOverrides`
  collection (id -> `{pt?, en?, deleted?}`), applied to `State.vocabStatic`
  on every load (`loadAllProgress`, with its own `.limit(1000)` query — the
  hard db-query-limit rule still applies). User-added words still go
  through the existing `userVocab` edit/delete path unchanged.
- Not implemented yet: the large "AI friend" conversational-assistant
  feature request (highlight-to-translate popup with save-to-vocab,
  auto-save from conversation, genuinely conversational rather than
  Q&A-only, spanning all tenses/conjugations) — flagged to the user as its
  own, separately-scoped initiative rather than silently attempted as part
  of this batch; still sitting in `appFeedback`, not cleared.

### 2026-12-08: Assistente tab — "AI friend" persona, persistent cross-session memory, highlight-to-save in chat

Implemented the "AI friend" item from "Mudanças a fazer" (the only one left
in `appFeedback`), upgrading the pre-existing Assistente chat rather than
building a new feature:

- **Persistent memory across sessions.** The chat's full transcript is now
  persisted one-doc-per-message to a new `assistantChat` collection
  (`State.assistantChat`, loaded in `loadAllProgress` with `.limit(1000)`)
  instead of living only in the in-memory `ChatSession.turns`, which used to
  reset on every reload. On load, `renderChatHistory()` replays every saved
  message into both the UI and `ChatSession.turns`. When building the actual
  API call, only the most recent 50 turns (`ChatSession.turns.slice(-50)`)
  are sent, with `buildGroundingContext()` telling the model this is a
  slice of a much longer, ongoing friendship — to keep API cost/context
  bounded while the stored history stays complete.
- **"Sobre mim" bio.** A new collapsed box on the Assistente tab lets the
  user maintain free-text background info about themselves, saved
  permanently to a new `assistantProfile/bio` doc (`State.assistantBio`,
  `saveAssistantBio()`) and always included in `buildGroundingContext()`.
  Seeded once via direct db write with the background the user gave in
  chat (name, spouse, in-laws, work, location, etc.) — that literal text
  lives only in the app's own `assistantProfile` collection, not duplicated
  here in SPECS.md.
- **Friend persona + correction-first, per the user's own stated rules**:
  `buildGroundingContext()` was rewritten so the assistant (1) always
  checks the learner's last message for a grammar/vocab mistake and opens
  with a short correction before anything else, if there is one; (2) makes
  its own statements/opinions and doesn't just ask questions — replies
  don't need to end in a question, and short/silent beats are fine; (3)
  speaks slowly and simply, mostly in Portuguese; (4) varies tenses/persons
  over time rather than defaulting to one safe tense, across the full
  conjugation scope in `data/conjugations.json`; (5) treats the
  conversation as ongoing across sessions, not a fresh intro each time.
- **Highlight-to-translate/save now works inside the chat.** Highlighting
  text inside an assistant chat bubble (`.chat-bubble.assistant`) now
  triggers the same `translateSelection()` popup used in the news reader
  (translate + "Salvar no vocabulário"), reusing the existing function
  rather than duplicating it; its prompt wording was generalized away from
  "reading a real news article" so it reads naturally for either context.
- **Auto-save from conversation.** After each assistant reply,
  `maybeSaveRequestedVocab(userText)` makes a small best-effort
  `State.sample.json(...)` (`modelTier:'quick'`) call asking only whether
  the learner's message explicitly asked to save a specific word/phrase;
  if so (and not already in their vocab), it's added to `userVocab`
  automatically and a short confirmation bubble is appended. This is
  separate from, and in addition to, the existing highlight-to-save flow.

### 2026-12-08: Vocab — starred/wrong words no longer count as "novo"; priority dropdown added

- **Bug fix**: starring a vocab word (flagging it, with no quiz attempts
  yet) still showed it as "novo" everywhere — the vocab quiz's "novo"
  pool, the Progresso dashboard counts, and the Progresso vocab list
  filter — because `computeStatus()` only looked at
  correctCount/incorrectCount and ignored `flagged` entirely. Per
  "anything that already has a star, or is already marked as errada,
  should be considered not novo right now since it means i already tried
  it": `computeStatus()` now returns `'learning'` (not `'new'`) for a
  flagged word with zero attempts. A `wrong`-status word already fell out
  of "novo" before this fix (any recorded attempt already excludes
  `'new'`), so that half of the request was already correct. Also fixed a
  related `toggleFlag()` bug where it computed the new `status` from the
  *pre-flip* flagged value, and changed every status-filter site
  (`vocabPoolFor`, `vocabCounts`, `renderProgressVocabList`, the
  dashboard's wrong/mastered lists) to call `computeStatus(doc)` fresh
  every time rather than trusting a possibly-stale cached `doc.status`
  field — so this fix applies immediately to already-starred words from
  before today, with no data migration needed.
- **Priority dropdown**: added a small `<select>` next to the star — in
  both the vocab quiz feedback card and the Progresso vocab list — with
  options "1: Core term", "2: Good to know", "3: Extra", per the user's
  exact wording. Stored as `priority` (1/2/3, or unset) on the same
  `progressVocab` doc the star/flag already lives on
  (`setVocabPriority()`), so it works for curated and user-added words
  alike with no new collection.
- **Priority filter, added same day**: a new "Prioridade" seg control
  (Tudo/Core term/Good to know/Extra) now sits on the Vocabulário tab's
  "Começar" setup, right under "Mostrar" — a pure setting like "Mostrar",
  it doesn't launch anything by itself. It applies (intersected with
  "Mostrar") to all three "Começar" modes (Fazer teste, Estudar
  vocabulário, Ver lista), to the Painel's "Começar" shortcut (which
  reuses the Vocabulário tab's settings), and is remembered on
  `VocabSession.priorityFilter` so "Praticar de novo" keeps the same
  priority filter, the same way it already kept "Mostrar". A matching
  "Qualquer prioridade/Core term/Good to know/Extra" filter row was also
  added to the Progresso page's vocab list, alongside its existing
  Tudo/Dominado/Aprendendo/Errado/Novo/Marcado filter. New shared helper:
  `filterByPriority(pool, priority)`.

### 2026-12-08: Vocab dedup + "=" cleanup; Assistente mobile sticky input

- **Vocab dedup**: per the user's request to remove duplicate vocab
  entries (same word appearing twice, singular/plural pairs, and
  conjugated/infinitive pairs keeping the infinitive), ran an offline
  analysis of the 1186-entry effective curated vocab list (`data/vocab.json`
  with `vocabOverrides` applied):
  - **89 curated-vocab entries deleted** via `vocabOverrides`
    `{deleted:true}` docs (no edit to `data/vocab.json` itself, consistent
    with the existing override-layer pattern) — 87 were same-spelling
    duplicate entries (merged down to the entry with the fuller English
    gloss), plus 2 were genuine plural duplicates (`aulas`→`aula`,
    `Regras`→`regra`).
  - **Conjugated-vs-infinitive check found no real duplicates to remove.**
    A generated-conjugation search (regular -ar/-er/-ir patterns from
    `data/conjugations.json` plus its irregular-verb list) turned up 43+
    matches, but every one was a coincidental homonym between a verb
    conjugation and an unrelated, independently-useful noun already in
    the list (e.g. `prova`/"test" vs `provar`/"to prove", `conta`/"bill"
    vs `contar`/"to tell", `passo`/"step" vs `passar`/"to pass") — none
    were the same word appearing twice. Nothing was deleted for this
    category.
  - **Flagged, not touched** (same spelling, but different words/senses,
    or a likely pre-existing translation slip — worth a manual look, not
    an auto-merge): `a`/`à` (different grammatical words), `atrás` (v346
    "behind" vs v1177 "before" — "atrás" normally means "behind", so
    v1177's gloss may be wrong), `avisar` (v50 "to inform/notify" vs v601
    "to see/catch sight of" — v601 looks like it may have been confused
    with `avistar`), `plano` (v606 "flat" vs v769 "plan" — true
    homonyms, not the same word), `prender` (v412 "to attach/fasten" vs
    v1159 "to arrest" — related but distinct enough to keep separate).
    `Qual`/`Quais`, `lugar`/`lugares`, `diverso`/`diversos`,
    `Andar`/`andares`, `Graça`/`Graças` were considered for the
    singular/plural pass and deliberately left alone (different senses
    per form, not simple singular/plural of the same meaning).
- **"=" cleanup**: deleted 6 `userVocab` entries (book
  highlight-saves) whose `en` field was an `"X" = "Y"` gloss pair rather
  than a plain definition, per "get rid of all terms and phrases from
  the list that have an '=' in the english definition." None of the
  curated `data/vocab.json`/`vocabOverrides` entries had `=` in `en`, so
  only `userVocab` was affected.
- **Assistente tab, mobile layout**: on screens ≤720px wide, `#chat-input-row`
  (the textarea + Enviar button) is now `position:fixed` to the bottom
  of the viewport (with `env(safe-area-inset-bottom)` padding), so it
  never needs scrolling into view. `#chat-messages` gets bottom padding
  so the fixed bar doesn't cover the last message, and the chat card's
  height grows to `calc(100dvh - 230px)` on mobile so the scrollable
  conversation area gets as much of the screen as possible. Desktop
  layout (card height, in-flow input row) is unchanged.
  **Superseded by the 2026-12-08 entry below** — the `position:fixed`
  input-bar approach was replaced with a full scroll-lock layout.

### 2026-12-08: Assistente page cleanup — intro paragraph removed, mobile scroll-lock, collapsible top nav

- **Removed the intro paragraph** that sat directly under the
  "Assistente" `<h1>` (the text explaining what the AI friend does) per
  the user's request to get rid of it. The "Sobre mim" `<details>` block
  right below it is unchanged.
- **Mobile layout reworked from a fixed input bar to a full scroll-lock**:
  on screens ≤720px wide, while the Assistente tab is open
  (`body.is-assistant`, toggled by `switchView()`), the whole page stops
  scrolling (`overflow:hidden` on `body`/`#app`/`main`) and only
  `#chat-messages` scrolls internally. This replaces the earlier
  `position:fixed`-input-bar approach above: now the `h1`, the "Sobre
  mim" details, and the bottom `.row` (Limpar conversa / Parar) stay
  `flex:none` at their natural height, and `#assistant-chat-card` is the
  one `flex:1;min-height:0` child that fills all remaining vertical
  space, with its own internal `#chat-messages` (flex:1;overflow-y:auto)
  / `#chat-input-row` (flex:none, in-flow at the bottom of the card)
  split. Desktop layout (card height `60vh`/`min-height:420px`) is
  unchanged on wider screens. This behavior is scoped to the Assistente
  tab only — switching to any other tab removes `body.is-assistant` and
  the rest of the app's normal page-scroll behavior is untouched.
- **Collapsible top nav on the Assistente page**: the Painel/Vocabulário/
  Frases/… tab bar (`nav.tabs#tabnav`) is hidden by default whenever the
  Assistente tab is active (desktop and mobile — not scoped to the
  mobile media query), replaced by a small arrow-icon toggle button
  (`#tabnav-toggle`, placed as a sibling of `nav.tabs` in `header.top`)
  that expands/collapses it (`nav.tabs.expanded`). `switchView()` resets
  the nav back to collapsed every time the Assistente view is entered
  (not just on first load), so it's always collapsed-by-default on
  arrival; the user can still expand it manually to switch tabs.

### 2026-12-08: Vocab quiz — in-session word lookup panel; EN-cutoff fix; feedback log cleared

- **New lookup panel during an active vocab quiz**, per "add ability to
  look up a term in english or portuguese in the same pane as the vocab
  quiz. keep that area small on desktop, like in the margin without moving
  anything on the rest of the page... on mobile, add a button... open the
  popup... close it when done and be right where i left off." A new
  `#vocab-quiz-lookup` widget (sibling of `#vocab-session`, shown/hidden in
  lockstep with it from `startVocabSession()`/`exitVocabSession()`) reuses
  the exact same translate-and-optionally-save lookup already built for
  Vocabulário's standalone "Buscar palavra" page — that logic was factored
  out into a shared `performWordLookup(term, resultBox)` helper (scoped to
  its `resultBox` param, not global ids, so both the full page and the quiz
  panel can exist independently) so there's one lookup implementation, not
  two.
  - **Desktop:** always-visible small `position:fixed` card pinned to the
    top-right margin (`.quiz-lookup-panel`, ~220px wide) the whole time a
    quiz is active — fixed positioning means it never reflows or resizes
    the quiz card underneath it.
  - **Mobile (≤720px):** the fixed panel is hidden by default; a small
    floating round button (`.quiz-lookup-toggle`, bottom-right) opens it as
    a full-screen overlay with its own ✕ close button. Closing just hides
    the overlay — the quiz session/state underneath was never touched, so
    the learner is exactly where they left off.
  - The panel/input/result are reset (`resetQuizLookup()`) each time a new
    quiz session starts, so a leftover lookup from a previous session never
    carries over.
- **Fixed "Mudanças a fazer" item: vocab quiz English prompt was cut off at
  the first "/"** — reported: "you are cutting off the English being shown
  in the quiz at the first slash. Show all the English text." Root cause:
  the quiz prompt/feedback/progress-list display code reused
  `acceptedAnswers(item.en)[0]` (meant for grading — splitting a multi-sense
  `en` field like "people / folks" into separate acceptable answers) to
  *display* the prompt too, silently showing only the first sense. Added a
  separate `fullEnText(text)` helper (strips parenthetical notes like
  `acceptedAnswers()` does, but keeps the full slash-joined text intact) and
  swapped it in everywhere the English field is *shown* to the user — the
  vocab quiz prompt, the feedback screen's "Palavra testada" line, and the
  Progresso vocab list's "correto: …" display — while `acceptedAnswers()`
  itself is unchanged and still used for grading.
- **Cleared both items from the `appFeedback` ("Mudanças a fazer") log**
  after confirming each was actually done: the "AI friend" assistant
  request (implemented earlier today — see the 2026-12-08 "Assistente
  tab" entry above) and the EN-cutoff bug fixed in this same round above.
  Per the project's standing feedback-log workflow (AGENTS.md): check each
  item against what's actually implemented, act on anything not yet done,
  then remove it from the db once confirmed — not a blind "clear the list."

### 2026-12-08 (same day, follow-up): vocab quiz lookup — collapsed-by-default button, click-off closes and clears

Reported: on desktop the lookup panel added above was always open and
overlapping quiz content on the right. Per "have it just be a button that
opens larger when clicked, and when click off of it, it minimizes again
and gets rid of the last word looked up":

- The widget (`#quiz-lookup-widget`, wrapping the toggle button and panel)
  is now collapsed to just a small pill button by default on **both**
  desktop and mobile — no longer an always-open panel on desktop. Clicking
  it expands the panel right where the button was (`position:absolute`
  inside the `position:fixed` widget), so it still never reflows the quiz
  card, and now never overlaps it either since it's collapsed until asked
  for. Mobile keeps the round floating-button look and the full-screen
  overlay once expanded, unchanged from before.
- **Closing (clicking outside the open widget, its own ✕, or collapsing
  it) now always clears the lookup** — a single `closeQuizLookup()` wipes
  the input and result and removes the `.open` class, called from a
  `document`-level click listener (`!widget.contains(e.target)`) as well
  as the close button, so a stale looked-up word is never left sitting
  there the next time it's reopened. `resetQuizLookup()` (called from
  `startVocabSession()`) is now just an alias for this same function.

### 2026-12-08 (same day, follow-up): progress writes made robust — localStorage outbox + retry

Investigated a report of a vocab word ("pretender") answered the day
before reappearing under "Novo" — confirmed via `db_get` on its
`progressVocab` doc that it had `version: 1` (its first-ever successful
write was from the live debugging session, not the day before), i.e. the
earlier attempt's write genuinely never reached the database. Root cause:
every progress write (`recordAttempt`, `toggleFlag`, `addNote`,
`overrideLast`, `setVocabPriority`, all funneled through `persistDoc`) is
deliberately fire-and-forget — the UI shows feedback instantly without
waiting on the network round-trip — so a write in flight when the tab/app
closes (or the network drops) is silently lost with no trace and no way
to recover it after the fact.

Per "make it robust," `persistDoc()` now has two layers of defense,
without giving up the instant-feedback UI behavior:
- **localStorage outbox.** Every write first mirrors synchronously into
  `localStorage` (`pp_pending_progress_writes`, a map of `"kind/id"` →
  the document being written) — a local, zero-network operation that
  completes even if the tab is killed a moment later. The entry is only
  removed once the real database write actually confirms.
- **Retry with backoff.** A failed write (`writeDocWithRetry`) retries up
  to 3 times (800ms/1600ms backoff) before giving up for that session —
  covers ordinary transient network blips without any extra code at the
  call sites.
- **Flush on next load.** `loadAllProgress()` now calls
  `flushPendingWrites()` after populating the caches from the server:
  anything still sitting in the outbox (meaning it never confirmed last
  time) is applied on top of the just-loaded cache — the pending copy
  wins over the server's stale one, since it's the most recent known
  state — and retried against the database again. This is what actually
  closes the "pretender" gap: a write lost to a closed tab now gets
  caught and resynced the next time the app opens, instead of vanishing
  permanently.
- Deliberately not changed: writes are still not awaited before showing
  quiz feedback (kept instant, per the original design) and there's no
  visible "still syncing" indicator in the UI — the fix is entirely
  background/best-effort. Flag if the user wants visible sync-status
  feedback added later.

### 2026-12-08 (same day, follow-up): worked the 5-item Mudanças a fazer backlog

- **Fixed "rodada: round" / English definitions cut off at a parenthesis.**
  `fullEnText()` (added in an earlier round to fix the same cutoff bug for
  "/") had been accidentally copy-adapted from `acceptedAnswers()` and kept
  stripping `"(...)"` notes — so a word like "Rodada" → "round (of cards)"
  displayed as just "round" in the quiz prompt, feedback, and Progresso
  list. `fullEnText()` now just trims the raw `en` text with no stripping;
  `acceptedAnswers()` (grading only — splits on "/", strips parens so each
  sense is an acceptable typed answer) is unchanged.
- **Vocab dedup, reconciled against the live database, not raw data.**
  Before writing anything, re-derived the *effective* curated vocab list
  (the embedded 1220-entry JSON with all existing `vocabOverrides`
  deletes/edits actually applied — 1071 live after that) and re-ran
  duplicate-group detection against that, instead of the raw file. This
  mattered: the overwhelming majority of near-duplicates found by a first
  pass against raw data turned out to already be resolved by prior
  `vocabOverrides` deletes (186 override docs already exist, most from a
  same-day bulk cleanup). Only a handful of genuine duplicates were still
  live, now fixed:
  - Curated-list same-meaning duplicates deleted via a new `vocabOverrides`
    `{deleted:true}` doc (keeping the no-article form): `v161` "Tanto/a"
    (dup of `v871` "tanto" — this is the exact "tanto" repeat reported),
    `v852` "o propósito" (dup of `v203` "Propósito" — the exact "the
    purpose" repeat reported), `v435` "A Apresentação" (dup of `v796`),
    `v426` "O destino" (dup of `v1165`), `v81` "A mudança" (dup of `v952`),
    `v63` "Um negócio" (dup of `v746`), `v436` "A reunião" (dup of `v954`).
  - Two `userVocab` entries the user had saved that duplicated an
    already-curated word were deleted outright (not an override — they're
    the user's own docs): `umxb862yhssodl` "o prazo" (dup of curated
    `v437` "Prazo"), `umxay8ktnrr0b3` "o quarto" (dup of curated `v1042`
    "quarto").
  - Deliberately left alone: pairs that share a written form but are
    genuinely different senses, not accidental duplicates — e.g. `dever`
    (should/ought vs. duty), `plano` (flat vs. plan), `prender` (to attach
    vs. to arrest), `partida` (match vs. departure), `pessoal` (personal
    vs. the team/folks), `marca` (brand vs. a mark), `fundo` (background
    vs. the back), `pelo` (by-the/through-the vs. fur). These are
    intentional polysemy, not the "listed it twice" problem reported.
- **Systemic de-dup defense in `vocabPoolFor()`.** Added
  `dedupeVocabPool()`, which collapses any remaining near-duplicate
  headwords (same word modulo a leading article or trailing gender slash —
  "o prazo" vs. "prazo", "Tanto/a" vs. "tanto") down to one entry before a
  quiz pool is built, keeping the first match. This is a standing
  guarantee going forward — per "do better at deduping and avoiding
  repeats" — not just the one-time data cleanup above; a future accidental
  re-add of an already-known word will no longer show the learner the
  same word twice in one quiz.
- **One-click back button from a new prompt to the previous feedback
  page**, per "add ability to go back to a previous feedback page. Just
  one click back only possible from one new prompt to the previous
  feedback page." `VocabSession.lastFeedbackArgs` remembers only the most
  recently *left* feedback screen (reset to null on a new session, and not
  overwritten while reviewing); the next prompt screen shows a small
  "Voltar" button next to "Sair" whenever that exists. Clicking it
  re-renders that exact feedback screen in a review mode where its
  "Continuar" button is relabeled "Voltar para a pergunta atual" and
  simply returns to the same next question without re-advancing
  `VocabSession.idx`/`correct` a second time — so going back and forward
  again can never double-count an answer.
- **"New terms count goes down then back up" — same root cause as the
  "pretender" issue above, already fixed by the outbox/retry/flush-on-load
  work in the entry directly above this one.** The dashboard's "novos"
  count is a live tally over `State.progressVocab`; before that fix, a
  fire-and-forget write lost to a closed tab meant the word's progress
  doc silently reverted to "new" on the next load, which is exactly a
  count that drops when answered and climbs back up later. No separate
  fix needed — flagged here so a future session doesn't re-diagnose it as
  a new bug.
