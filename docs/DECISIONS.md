# Decisions and history

Split out of `CLAUDE.md` on 2026-09-10 so that file could stay a lean entry point. `CLAUDE.md`
is the lean entry point; this file is the record of why things are the way they are.

## Recent history (why the code looks like this)

This codebase went through a large refactor across several sessions, in roughly this order — worth
knowing so you don't "fix" something that was a deliberate decision:

1. **`build.py` → `engine/` package split.** Was a single 1,409-line file. Also replaced regex
   frontmatter parsing with real YAML (PyYAML), which fixed several latent bugs: project
   `tech_stack` chips were always empty, protocol IDs from frontmatter were silently ignored, tags
   were being polluted with unrelated list-field items.
2. **Security/robustness pass.** SRI-pinned `marked.js`, escaped JSON-in-`<script>`, HTML-escaped
   vault-derived text before `innerHTML` insertion, least-privilege CI permissions, added the first
   test suite (previously zero coverage), `str()`-guarded frontmatter values PyYAML could infer as
   non-strings (e.g. an unquoted date).
3. **Tailwind CDN → compiled build.** The Play CDN script (`cdn.tailwindcss.com`) is explicitly
   documented by Tailwind as unsuitable for production. Migrated to the Tailwind CLI wired into
   `build.py`. In the process, found and fixed several color classes (`aurelia-cyan`, `aurelia-dim`,
   etc.) that had never actually been defined in any config and were silently rendering with no
   color at all.
4. **Pages scrapped: kept only Lobby + Garden.** Protocols/Portfolio/Transmissions/Services were
   removed at the user's request — templates deleted, scanning/rendering code removed, nav and
   homepage links removed, search index entries removed, `deploy.py`'s factory product updated to
   match (it used to promise features the stripped-down engine could no longer deliver).
5. **Search index payload trimmed.** The command-palette JSON embedded in every page was including
   each garden note's *entire body text*, making `index.html` ~1MB (95% of it that one JSON blob).
   Garden entries in the index now carry a 200-char snippet; `garden.html`'s own in-page deep search
   is unaffected since it uses a separate `data-search` HTML attribute per card, not this index.
6. **Audio growth capped going forward.** `assets/audio/` (NotebookLM exports) was ~714MB and
   growing; rewriting git history to fix it was ruled out at the time as too risky. Instead,
   `organize_assets()` began compressing large (>15MB) audio via ffmpeg on its way out of the drop
   zone, before it's ever committed — optional (falls back to a plain copy if ffmpeg isn't
   installed), never blocks the build. *Superseded by item 9: the history rewrite was eventually
   done deliberately, and the audio is gone entirely.*
7. **"Make the personal wiki actually work" pass.** Card-face link pills looked clickable but
   weren't (see docs/ARCHITECTURE.md, "Link system") — fixed at the extractor level. Added backlinks, uniform
   maturity badges, and a random-note discovery button.
8. **Vault frontmatter standardization.** `status/growing` was used zero times anywhere in the
   vault (maturity and lifecycle status shared one tag namespace, and most notes had no maturity
   signal at all), 16_NotebookLM had four incompatible filename schemes, one published daily log
   sat outside `10_GARDEN` entirely, and a Source card's status badge was derived by
   substring-matching `str(tags)`. Every `10_GARDEN` note was migrated to the canonical schema
   described in docs/ARCHITECTURE.md, "Content model" (frontmatter rewritten via targeted line replacement, not a
   full YAML round-trip, to keep the vault's existing formatting and diffs clean); 5 files were
   renamed/moved (with vault-wide wikilink text fixed up, since Obsidian's auto-relink only fires on
   an in-app rename); ~15 `topic/*` tags were de-typo'd/merged; and `tools/validate_vault_schema.py`
   was added to keep it from drifting again.
9. **Security/privacy audit and history purge (2026-08).** An architectural audit found that the
   documented privacy model was simply false: the repo is public, so *everything* in `vault/` was
   world-readable regardless of `publish:`. Exposed and since removed: the author's résumé (which
   an older `dist/`-committing deploy had actually **served live** from the Pages site), an
   academic transcript, IRB paperwork and unpublished capstone results, instructor assessments and
   submitted coursework, 11 textbook chapters and 3 trade ebooks (~396MB of documents in total).
   No credentials were ever exposed — that was checked across all history.

   Three `git filter-repo` passes plus deletion of a stale `gh-pages` branch (a legacy deploy
   target holding a second public copy of the vault, including Smart Connections embeddings)
   brought the repo from **1.09 GiB to 24.57 MiB** and `dist/` from **882MB to 5.7MB**, which also
   retired the looming GitHub Pages 1GB site-size ceiling. Each pass was rehearsed on a throwaway
   clone first — that rehearsal is what caught the résumé, which sat at a second path
   (`assets/docs/`) that the first path list missed. Worth internalizing: `git rev-list --objects`
   lists each blob **once** under a single name, so a file duplicated across paths looks like one
   file. Enumerate with `git log --all --name-only` instead. Recon before the rewrite confirmed no
   Wayback captures, no search indexing, and zero forks.

   The audit's *code* findings were deliberately **not** fixed in the same pass — see "Known gaps".
10. **Added the `deep-dive` type (2026-08).** A 7th garden note type for long-form explainers pasted
    in whole rather than filled in piecemeal — see docs/ARCHITECTURE.md, "Content model" for how its extractor and
    card differ from the other six. Required a new theme color role (`aurelia-insight`), the first
    added since the original six identity colors; every `THEME_CONFIG` entry, `theming.py`'s
    `_COLOR_KEYS`, `tailwind_build.py`'s `color_map`, and `gardentemplate.html`'s filter button/
    legend/graph-node-coloring all needed a matching addition, since nothing about the type→color
    mapping is generic — each of the previous six was hand-wired the same way. `tools/
    validate_vault_schema.py`'s `FOLDER_TYPE` picked up `"17_Deep_Dives": "deep-dive"` alongside it.
11. **Zettelkasten-improvements pass (2026-08).** Six additive suggestions for making the vault a
    better zettelkasten, implemented via a formal plan: a "Contrasts With" tension-link field on
    Concept/Discipline (`_extract_contrasts()` in `extractors.py`, rendered conditionally so it's a
    byte-identical no-op for every note without the field), `tools/vault_health.py` (pending-
    atomization, orphan, and maturity-promotion-candidate reports — advisory, never writes to the
    vault), a topic-tag-hygiene check folded into `validate_vault_schema.py`, and each Templater
    template in `92_Templates/` labeled with its zettelkasten role (fleeting/literature/permanent/
    structure/context) in its own contract comment. The maturity-promotion heuristic documented
    under docs/ARCHITECTURE.md, "Content model" came out of this pass. Raised extractor link/related-item caps at
    the same time after discovering nearly every card was silently truncating content far below
    actual vault usage (e.g. Concept's Related cap of 4 against notes with 8+ links).
12. **THE_STOA contrast/readability fix (2026-08).** An audit (prompted by the theme's backgrounds
    reading as eye-straining, closer to paper-white than intended) found `bg_layer_1` was literally
    the single brightest color in the theme — lighter than `bg_main` itself — driving body-text
    contrast to 15–16.5:1 (well past AAA) on the note-reader/card surfaces, the ones stared at
    longest. It also turned up a real, previously undetected AA *failure*: `text_muted` on
    `bg_layer_2` (blockquote text/background) at 4.24:1, despite the theme's own comments claiming
    every color was hand-checked. All three backgrounds, `text_main`/`text_muted`, and `border_main`
    were recalibrated (values and full before/after contrast math live in the `THE_STOA` block's own
    comments in `engine/config.py`); the seven role/identity colors needed no change. No other
    theme, and no file besides `engine/config.py`, was touched — `theming.py`/`tailwind_build.py`
    regenerate everything else from that one dict.
13. **Card maturity badge redesign + general card readability (2026-08).** The maturity badge
    (🌱/🌿/🌳) was a bare 10px emoji at 70% opacity with no visible text label — easy to miss while
    scanning the Garden grid, and the only place maturity is surfaced anywhere in the UI at all.
    `_maturity_badge()` gained a `color` parameter (see its Architecture entry above) and now
    renders an always-visible, labeled chip whose fill weight tracks maturity level, moved out of
    the cramped type-label row into its own slot under the card's icon. In the same pass: every
    9–10px field-label text size in `cards.py` was bumped up a notch, the card title went
    `text-lg` → `text-xl`, and the at-rest card border opacity went 40% → 60% so card edges (and,
    per the same audit, boundaries generally) read clearly while scanning rather than only on
    hover.
14. **`notebooklm` renamed to `gemini-notebook`, notes made collapsible (2026-08).** The product
    isn't called NotebookLM any more, so the type slug, vault folder (`16_NotebookLM` →
    `16_Gemini_Notebook`), the 3 note filenames that carried a "(NotebookLM)" suffix, every Python
    identifier (`process_notebooklm_media` → `process_gemini_notebook_media`,
    `extract_notebooklm_data` → `extract_gemini_notebook_data`), and every site-facing label
    (card badge, filter button, legend, graph node color key) were renamed to match. All 15 existing
    notes' frontmatter (`type:`, `type/*` and `source/*` tags) were migrated, and the 4 files with
    inbound wikilinks to the 3 renamed notes were fixed up (same "Obsidian doesn't auto-relink
    outside the app" caveat as item 8). `tools/migrate_notebooklm_placeholders.py`, a completed
    one-off migration from the 2026-08 template audit, was deleted rather than left to break on
    import. Separately, `TPL_Gemini_Notebook.md` was trimmed from 9 scaffolded Studio-output
    headers to the 3 ever actually used (Audio Overview, Mind Map, Flashcards) — the other 6 had
    only ever sat as unfilled placeholders (the exact bug class the template's own contract comment
    already warned about); the extractor and media-widget map still recognize all 9 if a header is
    added by hand. The actual new capability, `content.wrap_gemini_notebook_sections()`, is
    documented under docs/ARCHITECTURE.md, "Content model".
15. **About page + rebrand plumbing (2026-09).** A third published page, `about.html`, as a
    professional profile and portfolio piece — the site itself is the demo. Content lives in a
    repo-root `profile.json`, **not** in `vault/` (the vault is off-limits to sessions, and a CV is
    structured data, not a note), and is validated fail-loud by `engine/profile.py` (see its
    Architecture entry for the rules and why there's no `jsonschema` dependency). The old
    Portfolio page type did not come back: no card type, no extractor, nothing read from the vault.
    Content decisions worth knowing: only repos confirmed public via the GitHub API carry links
    (private ones are described without a URL); location is state-level; the contact email is
    the one already public in `user_config.json`; side jobs and employer-internal tooling were
    left out. In the same pass `user_config.json` gained the `site` block and `base.html` was
    made brand-config-driven (nav label, title, canonical, `dist/CNAME`), the skip link and
    `<main id="main-content">` landmark were added, and the author `role`/`bio_*` strings were
    rewritten to the new positioning. The Lobby's hero/manifesto and the terminal-flavored chrome
    copy were the next two passes (see the intro above and item 16).
16. **`TIMBERLINE` theme, de-branding, and the Garden/card voice pass (2026-09-05/06).** A fifth
    theme became the default: a light, editorial "Helvetica + Times" register — Cormorant Garamond
    display type with Times New Roman as the declared fallback, system Helvetica for body text and
    tracked-caps labels, ivory paper, hairlines instead of shadows, no scanline/grid/halo/custom
    cursor. Its colors are derived from Rocky Mountain Automation AI's live brand tokens (deep
    indigo `#24214c` primary, rust `#7a2a0a`, sand tints; the signal orange `#f04800` fails AA as
    text on paper at 3.4:1, so text roles use a darkened `#b93700` and the true orange appears
    nowhere — the sand tint is the decorative light source instead). Every text role was
    contrast-checked against all three surfaces (tightest pairing 4.63:1); `tests/test_theming.py`
    now enforces that with its own WCAG implementation. Expressing the register required making
    six more things theme-driven that had been hard-coded for CYBER_PRIME: body font, display
    weight/tracking/leading, label weight, and the glow-halo strength (`--aurelia-halo`, consumed
    by `.text-shadow-cyan` and the Lobby's drop-shadows via `calc(var(--aurelia-halo) * k)` so the
    other themes are byte-identical at the 50% default), plus a `font_reader_heading` token for
    headings inside the note reader. In the same pass the user-facing "Aurelia" branding was
    removed everywhere it was branding (see the intro), the Garden chrome and card labels were
    rewritten to plain English, and a Lobby bug was fixed on the way: the maturity bar animated to
    0% and stayed there because Motion's `cancel()` reverts an element to its *first* keyframe on
    the next frame, and the settle handler (which runs twice) called it after writing the real
    width — it uses `stop()` now. The Garden's filter strip clipping at narrow viewports is
    pre-existing and untouched.
17. **Vault wikilink cleanup (2026-09-09).** A read-only audit of the whole link graph found 983
    dangling link occurrences across 680 distinct targets — but most of the biggest offenders were
    not missing notes at all, they were **short forms of notes that already existed** under a
    parenthetical title. `[[System 1 vs System 2]]` (35 occurrences), `[[System 2]]` (13) and
    `[[System 1]]` (1) all meant `System 1 vs System 2 (Dual-Process Theory)`; `[[Dopamine]]` (11)
    meant `Dopamine (Reward Prediction Error)`; and so on for 15 more targets. 92 links were
    rewritten to `[[Full Title|original display text]]`, so nothing a reader sees changed. Seven
    notes were added for targets whose absence was self-evident — the three Authors already named
    on Source notes in the vault (Max Bennett, James Clear, William Golding), the three key texts
    cited from their own Authors' notes (*Thinking, Fast and Slow*, *How the Mind Works*,
    *The Adapted Mind*), and `Cortisol`, which at 18 inbound links across 12 notes was the single
    most-linked missing note. Four notes that were linked-to but `publish: false` were published;
    three dead media embeds (assets purged in item 9) and one accidentally-bracketed word were
    removed. Net: 983 → 853 dangling occurrences, 680 → 651 targets.

    Two findings from that pass are worth keeping, because both are traps:

    - **A near-match is not a match.** An automated matcher proposed five retargets that were all
      wrong and would each have destroyed a real distinction: `[[The Cognitive Neuroscience]]` is
      Gazzaniga's *handbook* sitting in a Key Texts list, not the Discipline note;
      `[[Blank Slate]]` is the *concept*, which `EPM.md` deliberately links beside
      `[[The Blank Slate]]` (the Pinker book) in one sentence; `[[Perceptrons]]` is Minsky &
      Papert, not `Perception`; `[[Waking Up App]]` is the meditation app, not the Harris book.
      Verify a proposed retarget in its surrounding prose before applying it in bulk.
    - **`make_id()` is case- and punctuation-insensitive**, so `[[hippocampus]]` and
      `[[Hippocampus]]` are one target, not two gaps. Lowercase mid-sentence links are usually
      legitimate placeholders for unwritten notes rather than typos.

    This pass is also why item 18's resolver reports **0 alias/suffix hits** against the current
    vault: the links it was built to catch had already been rewritten to full titles the day
    before. The resolver's value there is prospective, for links written from now on — the two
    mechanisms are complementary, not redundant.

18. **Garden as a study tool (2026-09-10).** Four phases, each browser-verified before the next:
    (1) a rendered-`garden.html` voice test (`tests/voice_fixtures.py`, `tests/test_garden.py`) and
    plain-English widget labels (`Audio overview`, `Flashcards`, …) replacing `NEURAL_AUDIO_STREAM`
    / `Q_NODE` / `TAP TO DECRYPT`; the wikilink resolver (`content.build_link_resolver`) and the
    two-pass restructure of `_scan_vault` it required, after a survey found 668 of 901 distinct
    wikilink targets dangling on the site — most of them short mentions of notes whose titles
    carry a parenthetical; the dead `full_search_text` card parameter removed; `isTypingTarget()`
    and the `#a11y-status` live region. (2) The study layer in `review.js` and the reader
    (recall-first cover, ratings, elaboration nudge, review queue and interleaved sessions, Read /
    Study mode, Lobby teaser, Progress export/import). (3) Flashcard decks rebuilt as semantic
    lists upgraded by `flashcards.js`. (4) The outline, the `?` shortcut sheet, and the phone graph
    list. Under a one-time override four vault notes were edited mechanically: `aliases:` on the
    two parenthetical-title concepts the resolver was built for, and two dead flashcard-CSV
    references removed. A literal NUL byte that had sat inside `applySort()`'s memo key since the
    graph landed was replaced with a space and a test now forbids control bytes in the template.

    The design plan that drove the work lived in a machine-local file and is retired; what was
    load-bearing in it is recorded here. The mechanics (SM-2 constants, the storage schema, the
    cover, the queue) are in `docs/ARCHITECTURE.md`, "Study layer"; this is the reasoning.

    - **Why a study layer at all.** Reading a note is recognition, the weakest learning signal.
      The evidence ranks practice testing and distributed practice highest and interleaving,
      elaborative interrogation and self-explanation as moderate; none of the five existed. The
      one earlier attempt at spaced review was removed on 2026-09-07 because it counted "opened
      the note" as "reviewed", which is the recognition trap again. So a rating only happens
      after an explicit recall attempt, never on open. Do not add a "mark as reviewed" shortcut.
    - **Two findings reshaped the order of work.** 74% of the wikilinks written in the Garden were
      dead on the site (668 of 901 distinct targets), so the resolver came first: the graph the
      study features lean on was far sparser than the vault's real linking. And the flashcard
      decks, the only retrieval-practice content, were an all-visible strip with no scoring or
      keyboard, so they were rebuilt rather than decorated.
    - **Decisions made with Travis.** Read mode is the default for first-time visitors (the
      public audience is a recruiter, not the author). Four vault notes were edited under a
      one-time override, mechanical edits only. Phases ran in sequence with a browser-verified
      checkpoint after each, and nothing was committed until asked.
    - **Fallbacks that were chosen, not accidents.** No recognisable answer block means no cover:
      a note must never be blocked from opening. Elaboration candidates of the same type as the
      current note are sorted to the bottom, not filtered out, so a note with few neighbours
      still gets a nudge rather than none. A v1 review log migrates lazily and only on the
      Garden; the Lobby's read-only count skips entries it has not migrated.
    - **Risks that shaped the code.** `updateGrid` runs per keystroke over every card, so the due
      markers read the log once per sweep into a `Set`, never per card. `openNote()` only moves
      focus when the modal was closed, so an auto-advancing review session moves focus to the
      new note's Reveal button itself, or keyboard users lose it to `<body>`. Every
      `localStorage` write is in a `try/catch` because Safari private mode throws. Import merges
      per note by the higher `last`, and says so in the UI.
    - **Verification recipe.** The JS has no test harness, so behaviour is checked with Playwright
      against a local server on `dist/` at 1440x900 and 390x844, one `build.py` at a time: first
      load is Read mode with no cover; in Study mode a concept's definition is hidden, then
      revealed; a Good rating writes `version: 2`; a seeded v1 blob migrates; a three-note
      session leaves `history.length` unchanged and focus on Reveal; the reader footer has no
      overflow at 375 px; the Lobby teaser appears only when something is due.
    - **Content calls left with Travis (as of 2026-09-10; his to make).** Fill `Contrasts With`
      on growing and evergreen concepts (the field is built and used in no note; a contrast edge
      is exactly the pair interleaving should juxtapose); atomize the most-linked dangling
      targets (`vault_health.py --report pending`); consider `publish: false` on daily logs with
      an empty summary, which dilute search, the grid and the graph; write each concept's Key
      Insight as the answer to "why does this matter, how would I explain it to a peer", which
      is what the recall cover tests against; and host media in object storage so dual-coding
      material can return.
19. **Gemini Notebook card repair (2026-09-10).** Both of that card's fields had rendered nothing
    since item 14 landed collapsible sections in `4ecc9d6`: `wrap_gemini_notebook_sections()`
    rewrites a note's `# Header` lines into `<details>`/`<summary>`, `extract_gemini_notebook_data()`
    anchors on a literal `#`, and `_scan_vault` ran the wrap *before* card generation — so all 15
    published notes read `"Synthesis data pending."` and `No Studio outputs yet` for a month while
    13 of them had a real overview sitting unused. Both fields fall back silently, which is why
    nothing failed and no test caught it. The fix is a `card_body` snapshot taken after
    `process_wikilinks()` but before the media and section passes; the reader still gets the
    wrapped body. **Don't collapse those two bodies back together** — `tests/test_pipeline.py`
    pins both halves, and the pipeline comment explains why the card also needs the raw
    `assets/...` lines.

    What the card says changed with it: Overview is now the blockquote under the header (a real
    section *is* the whole report, 20k–38k chars, so the old whole-section read truncated to a
    fragment of paragraph one), an unfilled Templater stub renders as "Overview not written yet"
    rather than implying a pending process, and a "what's inside" strip plus a `topic/*` chip row
    fill the card — Gemini is the only published type with no link field of its own, averaging
    under one outbound wikilink per note. The chips' `#cardGrid` listener **captures**; the card
    is an `<article onclick="openNote(...)">` whose inline handler otherwise wins the bubble and
    opens the note on top of the filter.

    Three traps worth keeping, each of which cost real time here:

    - **A citation URL can contain `assets/`.** These notes cite sources by URL and several of
      those carry the segment themselves (`https://assets.csom.umn.edu/assets/166364.pdf`), so an
      unanchored pattern reports live citations as missing files. `_ASSET_REF_RE` needs its
      lookbehind.
    - **`info` fails AA as small text in the dark themes** (3.97:1 CYBER_PRIME, 4.25:1 GRIZZ),
      while `tests/test_theming.py`'s original sweep only checked TIMBERLINE — an accent-coloured
      13px label ships a real failure with the suite green. A second test now covers
      `text_main`/`text_muted` across every theme.
    - **Reading a colour right after switching `data-theme` in JS returns the *previous* theme's
      value**, even after forcing layout, while `body`'s background updates immediately — so a
      loop over themes silently pairs each new background with the old text colour and produces
      confident nonsense. Compute per-theme contrast in Python from `THEME_CONFIG`; use the
      browser only for a spot-check after a real reload.

    In the same pass the false claim that purged media "render as dead players" was removed from
    this file (it was already untrue: `process_gemini_notebook_media()` drops the path and the
    section wrapper drops the emptied section — the built page has zero `<audio>` tags), and under
    a one-time override the 16 now-pointless media references were deleted from the 9 notes that
    named them, which is what silenced the standing `⚠️ 16 media widget(s) skipped` build warning.
    A Studio output now requires a resolving asset in all nine cases, replacing an "any content
    counts" fallback that promoted a section whose only remaining text was a citation URL.
20. **Toolkit detail window (2026-09-14).** Clicking a Lobby Toolkit card, or a new "More about
    {name}" button under the readout, opens a native `<dialog>` (`#toolkit-sheet` in
    `indextemplate.html`) with a longer "What it is" / "How I use it" explanation of that tool —
    `what_it_is` and `how_i_use_it`, two new optional fields on every `user_config.json`
    `tech_stack` entry, alongside the existing `name`/`type`/`icon`/`desc`. The dialog reuses
    `.shortcut-sheet`'s surface, border, radius, width and backdrop (`main.css`) rather than a new
    floating-panel pattern, and is modeled directly on `gardentemplate.html`'s own
    `#shortcut-sheet`: `showModal()` for the focus trap and Escape handling, a stored
    `document.activeElement` restored on close. It adds one thing that sheet lacks: a
    click-outside-to-close check (`e.target === sheet` and outside
    `sheet.getBoundingClientRect()`, so dragging the dialog's own scrollbar on a short screen doesn't
    close it). It is JS-only, like the ring itself — with no JS the
    server-rendered readout panel still shows the first non-draft entry's name and `desc`, just
    with no way to open the fuller explanation.

    A third new field, `draft`, lets an entry be staged without publishing it: `indextemplate.html`
    filters `config.tech_stack` through `toolkit = ... | rejectattr('draft') | list` once, at the
    top of the template, and both the server-rendered readout seed and the carousel's own JS data
    loop read `toolkit` instead of the raw config. `draft` affects rendering only — it is not
    access control, since the repo is public and a draft entry's copy is still visible in the
    source diff, just not on the built page. It shipped immediately for a new Mac mini M6 entry,
    ahead of the machine's expected arrival.

    The copy pass that produced every `what_it_is`/`how_i_use_it` (and renamed "Alienware i7" to
    "Alienware Aurora R16", "Mac Mini M1" to "Mac mini M1", and dropped "vault" from three
    descriptions the voice rule already banned it from) followed rules worth keeping for the next
    entry: no version numbers, prices, "latest" claims, or ownership claims likely to go stale (a
    tool or framework changing hands doesn't make last month's card wrong); no employer-internal
    tooling or side jobs (item 15); no client names, pricing, or internal details for Rocky Mountain
    Automation AI, which one card mentions in passing; and software copy names no specific machine, so
    a future hardware swap only ever touches the hardware cards.
21. **Engineering roadmap and its progress dashboard (2026-09-15).** A whole-repo audit (tests,
    CI/CD, engine, frontend, docs, and GitHub's live settings) produced ten priority-ordered work
    sessions plus a backlog. They live in `docs/roadmap.yaml`. `tools/roadmap.py` validates the
    file and renders it to `reports/roadmap.html`, and `tests/test_roadmap.py` validates the real
    file, so a broken hand edit fails pytest. Choices worth keeping:

    - **Not a page of the site.** The dashboard renders to the gitignored `reports/`, never
      `dist/`, so the published site keeps its three pages and in-flight engineering work never
      ships to visitors. The YAML is still public like everything else here, so it describes
      weaknesses no more precisely than the docs already do.
    - **YAML, validated strictly.** The file is edited by hand and by Claude sessions and needs
      comments and long prose, so YAML rather than JSON, with a validator that follows
      `engine/profile.py`'s fail-loud precedent. It rejects unknown keys, a `done` session with
      unticked tasks, a dependency cycle and a `fable` model, and its loader rejects a repeated
      key, which plain `yaml.safe_load` silently resolves to the last value.
    - **Order is priority.** There is no priority field to fall out of step, and ids never change,
      so a commit or a conversation can cite `S03` and mean one thing.
    - **The file is the source of truth, not GitHub Projects**, so a session records progress in
      the same change as the work, offline, and the history travels with the repo to the Mac.
      Mirroring it to Issues and a Project board is backlog item B13.
    - **Self-contained page.** No external requests. Its colours live in `roadmap.PALETTE`, where a
      test holds them to WCAG contrast, and the three status colours were validated together for
      colour-vision deficiency.
22. **The full check suite gates every deploy (2026-09-18, roadmap S01).** Until this session,
    `deploy.yml` built the site and nothing else: the test suite, pyflakes and the vault schema
    check ran only when someone remembered to run them by hand, and the dev root's own pre-push
    hook looked for a `verify.sh` this repo didn't have. This reverses CLAUDE.md's old "CI runs no
    tests" line. `verify.sh` runs pytest, pyflakes, the schema check, `tools/roadmap.py --check`
    and `build.py --no-sort` in order, stopping at the first failure; a CI workflow runs the same
    checks on every push and pull request, and `deploy` waits on it. First run (`6eb82e0`,
    2026-09-18) passed with 532 tests and 1 skip on Ubuntu, then build and deploy ran in order.
23. **Workflow hardening and GitHub's security features turned on (2026-09-18, roadmap S02).**
    Every deploy run carried Node.js 20 deprecation warnings, the five actions it used were pinned
    to movable tags rather than commit SHAs, no job had a timeout, and Dependabot alerts, security
    updates, private vulnerability reporting and code scanning were all off even though
    `SECURITY.md` pointed reporters at a private-reporting form that didn't exist yet. Approved
    2026-09-18: all three GitHub settings. Every action moved to its current major, pinned to a
    full commit SHA with the version in a comment; every job got `timeout-minutes` and
    `persist-credentials: false` on checkout; `.github/dependabot.yml` was added for Actions, pip
    and npm. Dependabot's first run proposed Tailwind 3 to 4; its check failed at the CSS compile,
    so that PR was closed and the upgrade left for a deliberate migration (backlog B07). CodeQL's
    one finding was a loose string assertion in a test, tightened the same session.
24. **Readied for the Mac mini (2026-09-19, roadmap S03).** The Mac mini replaced the Windows
    machine this repo was developed on in early October 2026, and several things only worked on
    Windows: the preview server started with the Windows-only `py` launcher, `.vscode/settings.json`
    pointed at a Windows virtual-environment path, local Python (3.14) and CI's Python (3.12)
    disagreed, and Python dependencies weren't hash-locked. Decided 2026-09-18: Python 3.14
    everywhere, recorded in `.python-version` (and Node 24, the active LTS, in `.nvmrc`), both read
    by CI and by every machine. `requirements.txt`/`requirements-dev.txt` became uv-generated from
    new `.in` files with sha256 hashes per platform, installed with `--require-hashes`;
    `tests/test_requirements_lock.py` guards drift. The preview server moved to `tools/preview.mjs`
    (Node, so it behaves the same on every OS). A `check-macos` CI job runs the full suite on macOS
    but is deliberately left out of `build`'s `needs`, so a Mac-only failure is visible without
    blocking a deploy. The load-bearing study-layer rationale, previously sitting only in a
    machine-local plan file, is item 18.
25. **Pull requests into a protected `main` (2026-09-23, roadmap S04).** Every change, notes
    included, now reaches `main` through a pull request, and merging deploys. Choices worth keeping:

    - **One ruleset, no bypass.** "Protect main" requires a pull request and the `check` job,
      pinned to the GitHub Actions app so nothing else can post a passing status, and blocks force
      pushes and deletion. Sessions push with Travis's account, so an admin bypass would let any
      session skip the checks. The escape hatch is disabling the ruleset in the repo settings,
      which is deliberate and visible.
    - **Only `check` is required.** `check-macos` stays optional for the reason in `deploy.yml`.
      Branches need not be up to date before merging: two green pull requests that break each
      other turn `main`'s own run red, and the deploy still waits for that run.
    - **Note-only commits go through pull requests too**, merged automatically once `check`
      passes. The schema check and the build are what validate a note, so a bypass for notes would
      skip exactly the checks that matter for them.
    - **Squash merges and automatic branch deletion** keep `main` at one commit per change, as it
      was before.
    - **Worktrees stay under `.claude/worktrees/`, with the hooks wired in.** The dev root's hooks
      use a relative `core.hooksPath` so they survive moving the dev root, and git resolves it from
      each worktree's own top level, so a nested worktree silently ran none of them (tested
      2026-09-23). A conditional include in `.git/config` gives linked worktrees a path that fits
      their depth and leaves the main checkout's value alone, so the dev root's `install.sh
      --check` still reads it as wired. Folders beside the repo were rejected: the dev vault's
      Obsidian index ignores anything under `.claude/` but would pick up a second copy of `vault/`.

26. **The build fails instead of deploying a degraded site (2026-10-01, roadmap S05).** Several
    problems used to print a warning, or nothing, and exit 0, so CI deployed the result. Choices:

    - **Warnings fail CI only** (Decision 6, made 2026-09-23). `build.py --strict` turns any
      warning into exit 1; the deploy job passes it, and `verify.sh` adds it when `GITHUB_ACTIONS`
      is `true`, so the `check` job blocks the merge as well. A local build stays forgiving: a
      half-finished note should not stop a preview of the rest of the site. A note with broken
      frontmatter therefore blocks the deploy until it is fixed.
    - **All warnings, through one function.** `engine/buildlog.warn()` both prints and records,
      so strict mode needs no list of which warnings count. The cost is a rule: a new warning
      written as a bare `print()` is invisible to CI.
    - **Strict fails at the end, not at the first warning**, so one CI run names every problem.
    - **Some things fail every build.** A missing or invalid `user_config.json` (it used to fall
      back to a stub and build a blank Lobby) and a `dist/` that cannot be wiped (it used to
      build on top of the leftovers). Neither has a forgiving reading.

27. **TIMBERLINE repainted to the TRM / Pine personal brand (2026-10-01).** The personal brand now
    stands apart from Rocky Mountain Automation AI (item 16's palette); Pine and the "TRM /" mark
    were chosen in a design-tool exploration (`brand/Brand Directions.dc.html`). Choices:

    - **The mapping, in brief.** Ink moves from slate `#1a2a33` to pine-black `#1c2622`; `primary`
      moves from RMAAI indigo `#24214c` to the same ink; `secondary`, `accent`, and `border_focus`
      all move to pine `#2f6b4f` (previously brand orange `#b93700` and steel `#2b5f80`
      respectively); `tertiary` moves from RMAAI rust `#7a2a0a` to brick `#9a2b2b`; `info` moves
      from indigo-slate `#3f4a8c` to steel `#2b5f80`; `insight` moves from pine `#2f6b4f` to
      pine-deep `#1f4a37`, since pine is now the signature color elsewhere. `highlight` (ochre
      `#8a5a12`) is unchanged. `elevation_2`/`elevation_3`'s shadow tint and `glow_accent`'s bloom
      follow ink and pine instead of slate and steel; `glow_primary`'s sand bloom is unchanged.
      Full before/after is in `engine/config.py`'s `THEME_CONFIG["TIMBERLINE"]` comment.
    - **The favicon follows.** The monogram tile moves from RMAAI indigo to pine `#2f6b4f` and
      drops its rounded corner, matching the brand's 0px radius everywhere else.
    - **The contrast floor moves, not the standard.** AA's 4.5:1 text floor is unchanged; the
      tightest pairing is now `highlight` on `bg_layer_2` at 4.71:1 (was `secondary` at 4.63:1),
      with pine on `bg_layer_2` close behind at 5.01:1. `tests/test_theming.py`'s assertions were
      left as-is and still pass; only its comment, which named the old brand-orange trap, changed.
    - **Accepted trade-off: card-type identity gets thinner.** Author and Discipline cards and
      every link/button now share pine, and Deep Dive is pulled to pine-deep to stay distinct --
      across the card grid, filter chips, and graph alike. The theme menu's Timberline swatch
      shows two identical dots as a visible symptom. Card type names still label every card, so
      nothing becomes ambiguous, but it's a real loss of at-a-glance color coding compared to the
      five distinct roles the old palette gave each card type. Tracked as backlog item B18: give
      card types their own color, separate from the link/button accent.
    - **`brand/` stays local, on purpose.** It's a design-tool export, gitignored whole since PR #6
      (`c1c3082`) because the repo is public; `brand/readme.md`'s own index lists a design
      exploration canvas that likewise never leaves this machine. `tests/test_brand.py` is the new
      drift guard between `brand/tokens/*.css` and `THEME_CONFIG["TIMBERLINE"]` -- it
      `pytest.skip`s at module level when `brand/` is absent, which is every CI run and every fresh
      clone, so it never gates a merge the way `tests/test_theming.py`'s checks do.
    - **`THE_PATRIOT` stays, site-only.** It was never part of the brand system and isn't removed;
      it just isn't one of the brand's themes.
    - **The site wins where it differs from the brand today.** `brand/readme.md` documents motion
      timings, a system monospace code font, and numbered section labels that the site doesn't
      currently use (TIMBERLINE sets code in Helvetica Neue, for one). None of that changed in this
      pass -- the site stays as it is until Travis decides otherwise.

28. **Post-deploy live check, deploy tags and releases, and a redeploy-a-tag rollback (roadmap
    S06, 2026-10-02).** Until this session, nothing looked at the site after `deploy-pages`
    reported success, there was no record of which commit was live, and there was no written way
    back to an earlier version.

    - **The commit stamp is CI-only and reproducibility-safe.** `engine/pipeline.py`'s
      `_build_commit_stamp()` reads `AURELIA_BUILD_COMMIT`/`AURELIA_BUILD_COMMIT_TIME` from the
      environment and renders them into every page as a `<meta name="build-commit">` /
      `<meta name="build-commit-time">` pair -- a `<meta>` tag rather than visible chrome, so
      there's no user-facing wording to run past the voice rule. Both env vars are set by CI from
      the commit's own identity (`git rev-parse HEAD`) and its own committer timestamp
      (`git show -s --format=%cI`), never wall-clock build time, so two CI runs of the same commit
      stamp identical bytes -- compatible with S09's byte-identical-build goal once that session
      exists. A local `python build.py` sets neither variable, so local output is byte-for-byte
      unchanged from before this existed.
    - **The live check is a composite action, not duplicated script.** `.github/actions/live-check`
      fetches the Lobby, Garden, About and a deliberately missing page, checks status codes and a
      stable content marker (`id="lobby-total-notes"` and similar -- not page text, which is
      vault-driven and changes on its own), and -- when given an `expected-commit` -- confirms the
      live Lobby's `build-commit` meta matches it. Three callers share it: `deploy.yml`'s
      `live-check` job (expects the commit `build` just built), `redeploy.yml`'s `live-check` job
      (expects the redeployed tag's commit), and `weekly-check.yml` (passes no expected commit --
      see below).
    - **Tag and release only after the live check passes, not after `deploy-pages` succeeds.**
      `deploy.yml`'s `release` job `needs: [build, live-check]`, because a successful artifact
      upload proves nothing about whether the site that comes back actually works. The tag name is
      deterministic from the commit alone (`deploy-<commit's own UTC timestamp>-<first 7 hex chars
      of its SHA>`), not wall-clock time, so a retry of the same commit reaches the same tag name;
      `gh release view` before `gh release create` turns that collision into a skip instead of an
      error. It is the only job in any of these workflows with `contents: write` -- every other
      job, including `live-check`, has either `contents: read` or `permissions: {}`.
    - **The redeploy workflow runs from `main`, not from the tag.** Checked 2026-10-02 via
      `gh api repos/trmckinzie/aurelia-os/environments/github-pages/deployment-branch-policies`:
      the `github-pages` environment's deployment branch policy only names branches (`None`,
      `gh-pages`, `main`), never a tag pattern, so a workflow run whose own ref is a tag would be
      refused at `deploy` regardless of what the workflow did. `redeploy.yml` is therefore
      dispatched from `main` (the only option a workflow with no `on: push: tags:` trigger offers),
      and only its `build` job's checkout switches to the requested tag, with a follow-up step that
      fails loudly if the checkout didn't actually land on that tag (`actions/checkout` silently
      falls back to the default branch on a `ref:` that doesn't resolve). The tag name arrives as a
      `workflow_dispatch` string input, so it's validated against a strict pattern
      (`^deploy-[0-9]{8}-[0-9]{6}-[0-9a-f]{7}$`) before it reaches `actions/checkout`'s `ref:`, and
      passed through `env:` rather than interpolated into any `run:` script. The rollback runbook
      is `docs/ROLLBACK.md`.
    - **The weekly scheduled run builds and live-checks; it does not deploy.** Decided 2026-10-02:
      a scheduled run exists to catch breakage with no push behind it -- a runner image update, a
      CDN outage, a dependency that only breaks once actually reinstalled despite the hash locks --
      and neither of those needs a fresh deploy to detect. `weekly-check.yml`'s `build` job proves
      `main` still builds clean (`--no-sort --strict`, nothing stamped or deployed); its
      `live-check` job proves the already-deployed site still answers, with no `expected-commit`
      since nothing fresh was built to compare against. The two jobs don't depend on each other, so
      breakage in one is reported without waiting on the other. Reconsider deploying from this
      workflow if a real incident is ever caught by the weekly run but not by the per-push one --
      no such case has happened yet.
    - **A rollback has not yet been rehearsed.** `docs/ROLLBACK.md` says so explicitly: rehearsing
      one replaces the live site, needs at least two deploy tags to exist (this pull request's own
      merge produces the first), and only runs with Travis's explicit go-ahead. The rehearsal and
      its outcome belong in the follow-up change that marks roadmap S06 done, not in this item.
    - **Workflow hardening now has a test, not just a convention.** `tests/test_workflow_hardening.py`
      checks every `.github/workflows/*.yml` and `.github/actions/*/action.yml` against roadmap
      S02's rules -- every external action pinned to a full commit SHA with a version comment,
      `permissions: {}` at the top level with every job declaring its own, every job timed out, and
      no `workflow_dispatch` input interpolated directly into a `run:` script -- so a new workflow
      file drifting from the policy fails CI instead of waiting for the next audit to notice.

29. **Public-site defects from the audit, and self-hosting (roadmap S07, 2026-10-02).**

    - **Fonts, marked.js and Motion are served from the site (decided in the roadmap as Decision
      7).** The footer says "No analytics or tracking.", and a request to Google Fonts or jsDelivr
      is a third party seeing every visit. The same five families and weights base.html asked
      Google for are shipped (Inter 400-800, Cormorant Garamond 500/600/700 and 500 italic,
      JetBrains Mono 400-800, Oswald 400/500/700, Courier Prime 400/700), as woff2 with every
      fontsource subset and its `unicode-range`, so a browser still downloads only the subsets a
      page's text needs. `marked` 18.0.9 and `motion` 13.1.1 are the versions the page loaded from
      the CDN; the npm files were checked byte-identical to the CDN ones. Maintainers checked
      before installing: the `@fontsource` packages are the Fontsource project's (fonts under SIL
      OFL), `marked` is markedjs, `motion` is the Motion team's. Their licences ship in
      `dist/assets/fonts/licenses/` and `dist/assets/vendor/`. This replaces the SRI hash on
      `marked.js`; the lockfile's integrity hashes now do that job at install time.
    - **Cache busting hashes what is served.** The old `asset_version` hashed source files, but
      `main.css` is compiled from the rendered HTML, so its served bytes were never what was
      hashed. See ARCHITECTURE.md, "Self-hosted assets and cache busting". The old docstring said
      Pages sends no Cache-Control header; it sends `max-age=600`.
    - **The 404 page uses absolute links; no other page does.** A relative link on a 404 served
      at `/aurelia-os/a/b/` resolves under `/aurelia-os/a/b/`. Absolute paths on every page would
      break `file://` use and previews at any other prefix, so only 404 pays that cost.
    - **The Ctrl+K palette is a native `<dialog>`**, like the shortcut and Toolkit sheets, so
      focus is trapped, Escape closes it, and focus returns to what opened it.
    - **The About page no longer states a theme count**, so adding a theme cannot make it wrong.
    - **Deliberately left:** the nav's brand dot and the Garden's status dot still use
      `animate-pulse` without `motion-safe:`. The audit named the Toolkit line only.

30. **Browser and accessibility tests, and they block the merge (roadmap S08, 2026-10-02).**
    This reverses the "no automated accessibility or browser tests" entry under Known gaps.
    Most of the site's behaviour is JavaScript that only a browser runs, and the S07 defects
    (the nested 404, a failing CDN) were the kind a Python test cannot see. Choices:

    - **Playwright and axe, dev-only (decided 2026-10-01).** `@playwright/test` 1.63.0 and
      `@axe-core/playwright` 4.13.0 (which brings `axe-core` 4.13.0), exact-pinned in
      `devDependencies`. Maintainers checked before installing on 2026-10-02: Playwright is
      Microsoft's (`microsoft/playwright`, npm publishers include Microsoft's release accounts),
      `@axe-core/playwright` is Deque's (`dequelabs/axe-core-npm`); neither repository is
      archived, and both versions were the current `latest` releases. Nothing from either reaches
      `dist/`: `engine/vendor.py` copies only fonts, marked and Motion, and
      `tests/test_browser_suite.py` pins that. Playwright downloads its own Chromium; only
      Chromium is tested.
    - **Blocking, everywhere (decided 2026-10-01).** `verify.sh` runs the suite after the
      build, so the `check` job runs it on every push and pull request, and a failure blocks the
      merge and the deploy. `check-macos` runs it too and stays out of `build`'s `needs`.
    - **The suite tests `dist/` and never builds it.** Two `build.py` runs at once wipe each
      other's `dist/`, so `verify.sh` builds and then runs Playwright, and
      `tests/browser/global-setup.mjs` refuses to start on a missing or wrongly built `dist/`.
      `verify.sh` now sets `GITHUB_REPOSITORY` to this repository when it is unset, so a local
      build links the 404 page under `/aurelia-os/` exactly as CI does.
    - **Served the way GitHub Pages serves it.** `tools/preview.mjs` takes an optional base path;
      the suite mounts `dist/` under `/aurelia-os/` on port 8792, with real 404 statuses,
      `404.html` for any missing path, the trailing-slash redirect, and `no-store`.
    - **What it covers.** Smoke (each page and a 404 two folders deep: styles, scripts and fonts
      loaded, no console error, no failed request); the reader and Study mode through reveal,
      rating, Change rating and a full review session against a seeded log; the palette, the
      shortcut and Toolkit sheets and the reader's keys, including Escape in the palette leaving
      the reader open and focus returning; axe at `wcag2a`, `wcag2aa`, `wcag21a` and `wcag21aa`
      on every page, every dialog, and the reader covered, revealed and rated in both modes, plus
      the colour-contrast rule in every optional theme. Every test also fails on any request to
      another origin, which keeps item 29's promise; `tests/browser/origin.spec.mjs` walks every
      state that loads something. Both gates were shown to fail against a deliberately broken
      `dist/` before this was merged.
    - **Exceptions are one rule on one selector, with a backlog id.** `AXE_EXCEPTIONS` in
      `tests/browser/fixtures.mjs`; no rule is disabled and no region excluded, and
      `tests/test_browser_suite.py` fails if an exception's backlog entry is missing or closed.
      There was one, Garden cards being `role="button"` around the pill buttons
      (`nested-interactive`, B19), removed 2026-10-09 when the card became a plain article with
      its title as the one control. The suite's first run also found two defects that are now
      fixed: the Lobby's Search key hint at 3.62:1 contrast (`.kbd` lost its 0.75 opacity), and
      no Garden card holding `tabindex="0"` on a plain visit, so Tab skipped the grid.
    - **A known limit.** axe reports contrast it cannot compute (text over a gradient or beside a
      pseudo-element, which includes every Garden card) as incomplete, and only violations fail.
      For that text, `tests/test_theming.py`'s token sweep is the check that counts.
    - **Animations off, no sleeps, no retries.** `reducedMotion: 'reduce'`, which the site
      honours everywhere it animates; web-first assertions only; one worker; `retries: 0`.
    - **Running and debugging it.** `bash verify.sh` runs everything. After a build with
      `GITHUB_REPOSITORY=trmckinzie/aurelia-os .venv/bin/python build.py --no-sort`, run
      `npx playwright test` (all), `npx playwright test tests/browser/study.spec.mjs` (one file),
      `-g "palette"` (by title), `--headed` or `--ui` to watch, and
      `npx playwright show-trace test-results/<test>/trace.zip` to step through a failure.
      Failures write a screenshot and a trace to `test-results/` (gitignored). On CI, a failed
      `check` or `check-macos` uploads `test-results/` and `playwright-report/` as the
      `browser-suite-failures-<os>` artifact on the run's summary page, kept 14 days; open
      `playwright-report/index.html` from it, or a trace as above. CI installs Chromium with
      `--with-deps` and does not cache it, as Playwright's docs advise.

31. **Reproducible builds, and tests for the engine's untested core (roadmap S09, 2026-10-03).**
    Two builds of the same commit were never checked to produce the same bytes, and several
    small, easy-to-break functions (escaping, the theme/Tailwind generators) had no unit coverage
    of their own, only indirect coverage through the pages that happen to call them.

    - **Sort the vault walk, and write every generated file with explicit LF line endings.**
      Directory iteration order and Python's text-mode newline translation are the two ways the
      same commit built on Windows and on CI could disagree byte for byte. `engine/pipeline.py`
      now sorts the vault walk, and rendered pages, the deep-search index, `theme-vars.css`,
      `tailwind.config.js`, and `deploy.py`'s cloned files all write with `newline="\n"`.
      `tests/test_reproducible_build.py` builds the real vault twice and diffs the output byte
      for byte.
    - **Two latent bugs, found while adding coverage.** `make_id()` stripped every occurrence of
      `.md` in a title, not just a trailing one; it now strips only the suffix.
      `generate_garden_card_html()` mutated the caller's `meta` dict to report the note's resolved
      type, which a second call over the same meta could see; it now returns the type instead.
    - **Adversarial unit tests** for `sanitize.escape_attr()` and `sanitize.sanitize_to_text()`,
      and for the theme CSS and Tailwind config generators (`theming.py`, `tailwind_build.py`),
      exercise them directly rather than only through a page that happens to call them.
    - **A smoke test for `deploy.py`'s factory clone**, built end to end, caught a dangling
      `og:image` tag: the clone shipped a social-preview reference to an image it never bundled.
      `engine/pipeline.py` now checks the file actually exists in `dist/` before emitting the tag,
      so a clone without a social-preview image simply omits it, rather than `deploy.py` bundling
      a placeholder.
    - **A project-scoped `roadmap-session` skill** (`.claude/skills/roadmap-session/`) documents
      this workflow — read the entry and its dependencies, implement, prove `done_when` with real
      tests, update the roadmap entry, run the full gate — for future sessions to follow.

32. **Six backlog questions decided (2026-10-01).** Travis answered six open backlog questions in
    one sitting. They are recorded here rather than in date order among items 27–31, because
    renumbering items is what left stale citations behind once already (item 34). Each also
    carries a `decided:` date in `docs/roadmap.yaml`, which `tools/roadmap.py` gained in the same
    pass (pull request #7) so a made decision stops showing as waiting on him.

    - **B04: keep every Garden note in `garden.html`.** Notes keep opening instantly; revisit when
      the compressed page passes 1 MB. It was about 580 KB at 259 notes, of which the note bodies
      were about 375 KB. Since 2026-10-09 every build prints that size and warns past the
      threshold, which `--strict` turns into a failed CI build (closed B04).
    - **B05: the repo stays public.** `publish:` remains a rendering switch, not access control,
      and anything that must stay private is kept out of the repo. Going private would recall
      nothing already pushed, and on GitHub's free plan it would give up Pages, the ruleset on
      `main`, CodeQL and secret scanning.
    - **B06: a media file publishes only when a published note references it**, for
      `vault/assets/` and the repo's own `assets/` media folders alike, with the build listing what
      it skipped. Built 2026-10-09: `resolve_asset()` records what the published notes resolve,
      and `publish_referenced_media()` copies exactly those files after the vault scan, listing
      the rest as not published. The one unreferenced deck today is the AI-usage one, tabled.
    - **B08: git stops tracking Obsidian plugin code** (pull request #10, under a one-time vault
      override). Obsidian installs and updates each plugin's `main.js`, `manifest.json` and
      `styles.css` itself; Calendar's and Templater's `data.json` stay tracked so their settings
      reach a fresh clone, and the turned-off Obsidian Git plugin is untracked whole.
      `docs/MOVING-MACHINES.md` covers reinstalling and restoring.
    - **B09: the Zotero leftovers are removed** (pull request #11, under a one-time vault
      override, with the diff approved first): the empty "Zotero Key" label from 11 Source notes,
      the placeholder-only Sources section from 7 Gemini Notebook notes, and the placeholder line
      from the Gemini Notebook template, whose Sources heading stays. Every Garden card built
      byte-identical afterwards.
    - **B11: two Toolkit cards corrected** (pull request #10). The ThinkPad T495 is no longer in
      use, so its card is gone; Next.js has been used for personal projects only, so its card reads
      "React framework for dashboards and web apps."

33. **Docs brought back in line with the code (roadmap S10, 2026-10-03).** The README described
    Gemini widgets that are actually dropped, left `docs/` and `.github/` out of its structure
    block, and kept a version history that stopped at 2026-09-10; CLAUDE.md and
    `docs/ARCHITECTURE.md` called `build.py` 15 lines long and left several engine modules out of
    the map.

    - **Counts that go stale were replaced with wording that cannot**, rather than re-typed.
    - **`tests/test_docs_paths.py`** asserts that every repo path CLAUDE.md, README.md and
      `docs/*.md` name in backticks exists, so a rename fails CI instead of waiting for an audit.
    - **One home for history.** This file is it; the README links here instead of keeping a table.
    - **Items 22–24 (S01–S03) and 31 (S09) were added**, since those sessions had shipped without
      an entry, and every later item was renumbered.
    - **The Cortex Operator's Manual refresh was dropped.** That published Artifact returned "not
      found" from the session's account, so it was flagged for Travis rather than guessed at.

34. **A documentation pass after the roadmap finished (2026-10-05).** Four read-only reviews
    checked every doc against the code once S01–S10 were done.

    - **Item 33's renumbering had not reached the code.** Comments in `engine/`, the workflows,
      the browser tests, `verify.sh`, `playwright.config.mjs` and `docs/ROLLBACK.md`, and two notes
      in `docs/roadmap.yaml`, still cited the old numbers. Each was checked against what the item
      now covers and corrected. New items go at the end of this list for that reason.
    - **`tests/test_docs_paths.py` failed in every git worktree.** In a linked worktree `.git` is a
      file, so a documented `.git/config` "did not exist" and `verify.sh` failed for every
      concurrent session. The test now resolves `.git/` paths through `git rev-parse
      --git-common-dir`.
    - **Statements the code had outgrown were corrected**: the README's "there are no tags" (S06
      tags and releases every deploy), CLAUDE.md's untested `deploy.py` and undiscussed Garden-size
      tradeoff, `docs/SECURITY-AUDIT.md`'s open question about malformed frontmatter (settled by
      item 26), and the `roadmap-session` skill's step for finding the next session, which now
      handles a roadmap with every session done.

35. **No inline event handlers anywhere; actions are delegated (2026-10-09, backlog B02, first
    half).** Every `onclick`, `onchange`, `oninput` and `onmouseenter` in the templates, the
    engine's card and wikilink markup, and the Garden's JS-built lists is gone. A control names
    its action in `data-action` (or `data-change` / `data-input`) and `assets/js/utils.js`
    dispatches one document-level listener per event type to a function the page registered
    with `registerActions()`. Note links carry `data-note`, and the Garden opens them from one
    listener; the card grid's one click handler decides chip, then link, then card, which
    replaced the capture-phase trick the inline card handler had forced. `_OPEN_NOTE_RE` and
    the two wikilink-button regexes now match `data-note`. Reason: a Content-Security-Policy
    without `'unsafe-inline'` refuses inline handlers, and they also meant note-derived text
    had to be interpolated into JS source to be acted on. The policy itself is the second
    half, with build-time hashes for the inline script blocks rather than the B01 module split.

36. **A Content-Security-Policy on every page, with build-time hashes (2026-10-09, backlog B02,
    second half).** GitHub Pages sends no headers, so the policy is the first element of `<head>`
    as a `<meta http-equiv>` tag. `engine/csp.py` fills it after the asset stamp with a sha256
    hash of each page's own inline `<script>` and `<style>` blocks, so `script-src` and
    `style-src` are `'self'` plus those hashes and never `'unsafe-inline'`, `'unsafe-eval'` or
    `'unsafe-hashes'`; `object-src`, `frame-src`, `base-uri` and `form-action` are `'none'`, and
    `img-src` admits `data:` for the favicon only. Hashing the blocks rather than moving the
    Garden's script into a file is what let B02 close without B01's module split. The
    templates' inline style attributes moved to `main.css` or are set through the CSSOM, which
    the policy allows; the build warns when a style attribute or handler reappears, and the
    browser suite reads the live policy and fails on any violation, since Chromium reports one
    as a console error. Known limit: a `<meta>` policy cannot carry `frame-ancestors` or a
    report endpoint; both need headers the host does not send.

37. **Second roadmap (2026-10-10).** The first `ROADMAP.md` Done line (B04, B06, B19, B02) was met
    on 2026-10-09, so a new one was written rather than working against a met target. Three
    sessions, in priority order: S11 narrows the theme switcher to TIMBERLINE and CYBER_PRIME as a
    light and a dark choice, Travis's own ask, with the three experimental themes kept in
    `THEME_CONFIG` (backlog B20 brings them back); S12 is the Tailwind v4 upgrade with the dev-only
    npm advisories, the one dated obligation (2026-11-30); S13 is the Garden script split with a
    JavaScript unit-test run, the largest engineering item left, no longer a security
    prerequisite since item 36. Also removed the same day: the Lobby's "Latest note" date, which
    came from the newest daily log and had read 2026-06-26 since the daily logs stopped, so it
    signalled staleness rather than activity. The stat and its tests went with it.

38. **The theme menu offers one light and one dark theme (roadmap S11, 2026-10-10).** Travis's
    ask: of the five themes, only TIMBERLINE and CYBER_PRIME are reachable from the nav, labelled
    "Light theme" and "Dark theme" under their names. The other three (THE_PATRIOT, THE_STOA,
    GRIZZ) are experimental and were kept rather than deleted: each `THEME_CONFIG` entry now
    carries a `switchable` flag, `theming.available_themes()` returns only the true ones, and
    `theme-vars.css` is still generated for all five, so they stay buildable and
    `tests/test_theming.py`'s Python contrast sweep still covers them. The light/dark label is read
    off each theme's `bg_main` luminance rather than typed, so it cannot be the wrong way round.
    `base.html`'s head script applies a saved `aurelia_theme` only when it is in the offered list;
    a visitor whose browser still names an experimental theme gets the default with no error, and
    the stale key is left in place rather than deleted, so returning a theme (backlog B20, where
    flipping its flag is the whole change) restores their choice. One cost, accepted: the browser
    suite's axe colour-contrast sweep reads the offered list from the page, so it now covers
    CYBER_PRIME only; the three experimental themes keep the Python check on `text_main` and
    `text_muted` until B20 brings them back under axe.

39. **The domain and Cloudflare come before further development (2026-10-10).** With S11 shipped,
    Travis decided the site gets its own domain and is served from Cloudflare before S12 and S13,
    so a new session S14 sits ahead of them in `docs/roadmap.yaml` (ids never change, file order
    is priority). It carries a decision for him first: Cloudflare Pages as the host, or Cloudflare
    DNS in front of GitHub Pages as a smaller first step. Buying the domain and creating the zone
    are his own steps; a session never handles a purchase or an account. The build has been ready
    for this since item 15: `site.domain` writes `dist/CNAME` and moves the 404 page's links to
    "/", and CLAUDE.md's note that the domain is not yet purchased comes out when S14 closes.

40. **The site moves to travisrmckinzie.com, with Cloudflare as DNS only (2026-10-11).** Roadmap
    S14, taken one checkpoint at a time. Travis chose `travisrmckinzie.com` alone (no second
    domain redirecting to it), bought it through Cloudflare Registrar (at cost, WHOIS privacy,
    the zone created with it), and chose option (b): Cloudflare holds the DNS in front of GitHub
    Pages, which keeps hosting, over (a) moving the hosting to Cloudflare. (b) kept every
    workflow, the live check and the rollback rehearsed in S06, and GitHub's own custom-domain
    redirect covers `www` and the github.io address; (a) remains possible as its own session,
    and is the way to real response headers (the Content-Security-Policy stays a meta tag).
    What was done by hand, each step checked with `dig` or `curl` before the next: GitHub domain
    verification (a TXT record at the account level, so no other account can claim the domain),
    the four A and four AAAA records GitHub publishes for Pages and a `www` CNAME, all "DNS only",
    since a proxied record blocks GitHub's certificate and would put Cloudflare in the path of
    every visit; then the Pages custom domain and Enforce HTTPS. The code change (PR #40) set
    `site.domain`, moved the browser suite's `BASE_PATH` to "/", added the domain to the About
    page's schema.org Person, and pointed the weekly live check at the domain, because the live
    check does not follow redirects; the deploy and redeploy checks already read deploy-pages'
    `page_url`. Order mattered: the domain was set on Pages and served over HTTPS before the code
    change merged, so the only gap was the 404 page's absolute links for a few minutes. Rollback
    gained a floor: a tag built before the domain has no `dist/CNAME`, so `redeploy.yml` refuses
    it (`docs/ROLLBACK.md`).

41. **Essays are planned as S15 to S18 (2026-10-12).** Travis's handoff of 2026-10-11 adds a
    fourth kind of published content: short human-written essays, each with a fixed disclosure
    note and an AI-generated study companion. `docs/ESSAYS.md` is the design; this item records
    his calls, taken one at a time, with the reason for each.
    - **Sequence: after S12, before S13.** The essay pages are then styled once, on Tailwind v4,
      and S12's 2026-11-30 deadline keeps its slack; S13 does not touch Essays. Essays are not
      held back for other work (the handoff mentioned a 2026-09-18 sequencing call that neither
      this repo nor the dev vault records).
    - **Vault path: `vault/` gains a top-level 30_ESSAYS folder**, a sibling of the Garden, over a
      Garden subfolder (which would blur finished essays with notes) or `00_Meta` (which publishes
      nothing today). **Drafts never enter the vault**: a committed draft is public whatever it
      renders, so any note there without `publish: true` fails every build.
    - **References: one sidecar file per essay**, in CSL field names, over frontmatter (Obsidian's
      Properties panel cannot edit nested records) and one shared file (a key rename would touch
      every essay, and "never cited" would weaken to "cited by no essay"). The engine formats APA 7
      from the records, the handoff's stated preference, so one record renders both styles.
    - **Citation syntax: Pandoc's `[@key]`**, over `[[@key]]` (Obsidian would treat it as a link
      to a missing note, and the wikilink pass would take it first) and plain author-year text
      (matching it is a guess, and a guess cannot fail a build reliably). The cost is converting
      each citation to its key at publish time.
    - **Audio: a Cloudflare R2 bucket on `media.travisrmckinzie.com`**, played with
      `preload="none"`, over YouTube-only, GitHub release attachments (which would mix with the
      deploy's own releases) and a podcast host's tracking player. Kept swappable at Travis's
      request: the allowed media origins are one list in `user_config.json`.
    - **YouTube: tap to load**, from `youtube-nocookie.com`, over a link only and a standard
      embed that loads about a megabyte of player script on every visit. No thumbnail, since
      fetching one is a request to Google.
    - **Garden: one-way links in the first version**: essays link out to Garden notes through the
      existing resolver. Essays in Garden backlinks are backlog B22, after S13, so the Garden's
      inline script is changed once, after it becomes testable modules.
    - **Analytics are separate (backlog B21).** Travis is not committed to the footer's "No
      analytics or tracking.": basic analytics are likely. Until B21 lands, the footer stays true,
      and when it lands the footer changes in the same change.

    Privacy checks for Essays fail every build rather than warning, because `verify.sh` builds
    with `--strict` only on GitHub, and a pushed branch is already public before CI runs.

42. **Tailwind CSS v4, configured in CSS, with `main.css` inside the utilities layer (roadmap S12,
    2026-10-14).** Tailwind 3.4.19 was the v3 line's last release, and every one of the seven
    `npm audit` advisories (braces, micromatch, fast-glob, chokidar, postcss-selector-parser) sat
    under it. Dependabot's own bump (PR #1, 2026-09-18) failed at the CSS compile because v4 no
    longer reads `tailwind.config.js`. Decided, one call at a time:
    - **CSS-first `@theme`, not the `@config` JavaScript bridge.** The bridge exists for large
      hand-written configs. Ours is forty generated lines, so `tailwind_build.py` now writes a
      gitignored `tailwind.input.css` instead: `@import "tailwindcss" source(none)`, an explicit
      `@source "./dist/**/*.html"`, an `@theme inline` block of `var(--aurelia-*)` tokens, then
      `@import "./assets/css/main.css" layer(utilities)`. The CLI is the separate `@tailwindcss/cli`
      package, run with `npx --no-install`. `source(none)` matters: v4's automatic source detection
      skips gitignored paths, and `dist/` is one, so without it the build would scan the vault and
      the templates and miss every class `cards.py` assembles.
    - **`main.css` goes into the `utilities` layer, after Tailwind's rules.** v4 puts all of its
      utilities in cascade layers, and unlayered CSS beats a layered rule whatever its
      specificity. Left unlayered, `main.css` would have overridden every utility it shares a
      property with, including through its zero-specificity `:where(.glass)` border rule, which
      exists so that a card's `border-aurelia-*` utility can beat it. Inside the same layer the
      ordinary cascade applies. One v3 detail does not survive: v3 appended responsive and other
      variant utilities *after* `main.css`, so `sm:w-auto` on the modal footer's buttons used to
      beat `.reader-icon-btn { width: 34px }` by order. On v4 the hand-written rule wins that tie,
      so the width moved into `:where(.reader-icon-btn)`. Pseudo-class variants (`hover:`,
      `focus:`) carry their own specificity and are unaffected; only media-query variants
      (`sm:`, `md:`, `motion-reduce:`) can meet this, and a computed-style diff of every element on
      every page, at four widths and both motion settings, found that one case. The same diff
      caught the mirror image: the Garden template's inline `<style>` has a `details > summary`
      rule that v3's `border-aurelia-border` beat on specificity, and left unlayered it beat the
      utility on v4, so both templates' inline blocks are now wrapped in `@layer utilities { }`.
      And it caught a namespace collision: `main.css` declared `--text-xs`, `--text-sm`,
      `--ease-in` and `--ease-out` on `:root` for its own type and motion scales, names that are
      v4 theme tokens read by `var()` at runtime, so the site's 13px `--text-xs` had replaced the
      `text-xs` utility's 12px. They are `--aurelia-text-*` and `--aurelia-ease-*` now.
      (`CLAUDE.md`, "Traps", carries both rules; `tests/test_tailwind_build.py` pins them.)
    - **Renamed or removed utilities, updated in the markup:** `flex-grow` to `grow` (removed in
      v4), `bg-gradient-to-*` to `bg-linear-to-*`, `focus:outline-none` to `focus:outline-hidden`
      (v4's `outline-none` is a real `outline-style: none`; `outline-hidden` is the v3 behaviour),
      and `backdrop-blur-sm` to `backdrop-blur-xs` (v4 shifted the size scale one step, so the old
      name now means 8px, not 4px). Bare `backdrop-blur`, `blur` and `shadow` still render as
      before. v4's default border colour is now `currentColor` rather than gray-200; a probe found
      no border drawn without a colour class on any page, so nothing changed. v4's preflight also
      makes form controls transparent and gives `[hidden]` an `!important`; the first changes
      nothing visible here (the read-aloud speed slider never painted its white box), and the
      second fixes a v3-era bug: flashcards.js sets `hidden` on the raw question list once its
      widget is built, and `.deck { display: flex }` had been overriding that, so every answer
      was readable in plain text below the widget. It is hidden now, as the markup intended.
    - **Accepted differences, not reproduced:** (1) `leading-*` now wins over a responsive
      `md:text-*` at every width, where v3 let the later text-size utility reset the line-height
      at `md` and up, so four paragraphs on the Lobby and About pages are up to 1.25px per line
      taller on desktop, which is what their markup asked for; (2) gradients and the `/opacity`
      modifier interpolate in oklab (`color-mix()`), with no visible change at these sizes; (3)
      the browser floor rises to Safari 16.4, Chrome 111 and Firefox 128, since v4 relies on
      `@property`, `color-mix()` and cascade layers; (4) v4 also stopped emitting dead CSS v3 had
      generated from the Garden script's `if (!grid)` and from class names in comments.
    - **Verified three ways** before the suites ran: every class selector in the v3 build's
      `main.css` has a v4 counterpart or a rename above; full-page screenshots of every page in
      both switchable themes, pixel-identical for the Garden and 404 pages and differing on the
      Lobby, About and modal only by the items above; and the computed-style diff. The browser
      and contrast suites pass unchanged. `npm audit` is at zero, dev dependencies included;
      Playwright and axe were not bumped, since nothing flagged them and Dependabot's grouped
      minor updates cover them. One package the v3 chain carried is still present: braces 3.0.3
      (GHSA-vfj7-8cjw-p6xm, no fixed release) remains through `@tailwindcss/cli`'s file watcher,
      a `--watch` dependency this build never exercises. npm's audit no longer reports it; the
      dev root's OSV-based pre-push gate (its ADR-008, 2026-10-14) does, and carries a dated
      exception for it in `osv-scanner.toml`.
    - **Node 20 is the floor** (`@tailwindcss/oxide`'s `engines`); `.nvmrc` pins 24 and the
      factory README says 20+. `@tailwindcss/cli` pulls in `@parcel/watcher`, whose install
      script builds from source only when no prebuilt binary matches; npm warns about it and
      runs nothing. The dev root's install-script policy, when it reaches this repo, will need an
      explicit allow or deny for that package.

43. **Essays as a content type, with the privacy checks that fail every build (roadmap S15,
    2026-10-14).** The first of the four Essays sessions (item 41, `docs/ESSAYS.md`). What it
    built, and the calls made along the way:
    - **A folder of its own, pruned from the Garden walk.** `engine/essays.py` reads
      `vault/30_ESSAYS/` (a sibling of the Garden, item 41) and `pipeline._scan_garden()` never
      descends into it, so an essay cannot become a Garden card; a `type: essay` note anywhere
      else in the vault stops the build. The folder does not exist yet: no essay enters the vault
      until S17, so every test and `verify.sh` build the fixture essay in `tests/fixtures/essays/`
      through `AURELIA_ESSAYS_DIR`, the same env-var pattern as `AURELIA_SKIP_DROPZONE`.
    - **The privacy checks raise, they never warn.** A draft, an unknown field (the allowlist
      refuses CSL's `abstract`, `annote` and `note` by construction), a Google Drive, Docs or
      Sheets, Gemini, NotebookLM or reMarkable host anywhere in an essay or its reference file,
      with or without a scheme, and any file other than `.md` and `.yaml` in the folder each raise
      `EssayError`, which `build.py` reports the way it reports a bad `user_config.json`. The
      reason is item 41's: `verify.sh` is strict only on GitHub, and a pushed branch is public
      before CI runs. The `garden-publication-reviewer` pass on the first cut found the holes
      that shaped the final shape: a `type: essay` note parked in `20_AURELIA` escaped every
      check because that folder is pruned before the walk reads it (now checked on its own, from
      the raw frontmatter text, so broken YAML cannot hide the type); the host list lacked the
      `googleusercontent.com` download hosts, `g.co` share links and `aistudio.google.com`, and
      its pattern missed a host pasted after an ellipsis; the folder's own symlink, a case
      variant of its name on CI's case-sensitive runner, and essays in subfolders were unchecked.
      The folder is flat by contract now, and a case-variant spelling is found the way the walk
      prunes it. One carve-out from "any file": `.DS_Store` and `Thumbs.db`, the two OS
      metadata files `.gitignore` already refuses, so opening the folder in Finder cannot fail a
      build. Citation and link problems leak nothing, so a wikilink to a missing or unpublished
      note goes through `warn()` and fails only the strict build, like every other link problem.
    - **Server-side Markdown with markdown-it-py 4.2.0**, vetted under the dev root's rule
      (Executable Books, MIT, released 2026-05-07, repo pushed two days before the check, the
      only advisories fixed in 2.2.0; verdict in the dev vault's `50_Library/Resources.md`).
      CommonMark plus tables and strikethrough, raw HTML off: an essay is Markdown, and a tag
      in one renders as visible text rather than being trusted. The Garden's `sanitize_note_html()`
      is deliberately *not* run on the Markdown first: nh3 reads Markdown as HTML and deletes an
      angle-bracket autolink (`<https://doi.org/...>`), the form a citation is most likely to take.
      Instead nh3 cleans the *rendered* page as a second gate, which also drops the `style`
      attribute markdown-it puts on an aligned table cell (the policy refuses inline styles).
      `[[wikilinks]]` are a markdown-it inline rule, not a regex over the output, so one quoted
      in a code span stays literal and one inside a link title cannot break out of the attribute.
      Garden notes keep rendering in the browser with marked.js; nothing about the Garden changed.
    - **Garden links are plain anchors.** `[[wikilinks]]` resolve through the Garden's own
      `build_link_resolver()` (aliases and title suffixes included) into `<a href="/garden.html#id">`,
      which the Garden already opens from the hash on load. Discipline labels link the same way
      when a published Discipline note has that name. Both link from the site root, since an
      essay page sits two folders down; `engine/csp.py` and `engine/cachebust.py` now walk
      `dist/` recursively for the same reason, and `base.html` takes a `page_path` for the
      canonical link of a page below the top.
    - **Nothing a visitor sees changes until the first essay.** The Essays nav item (desktop,
      phone menu, footer) and the index render only when at least one essay is published, and
      the browser spec holds the real build to that: no Essays link, `/essays/` is the 404 page.
      So `verify.sh` builds twice, the fixture build for the essay spec first and the real site
      last, with a flag that turns a silent "no essays built" into a failure.
    - **The factory clone carries Essays.** `deploy.py` copies `engine/` and the templates whole,
      so excluding Essays would mean forking the engine; a clone with no `vault/30_ESSAYS/`
      renders the same three pages as before, and its README now says how to add the folder.
    - **Left to later sessions, on purpose:** citations and the reference list (S16), the
      disclosure note, the companion zone and media (S17), per-essay Open Graph, the Article
      structured data, the Atom feed and search (S18), and essays in Garden backlinks (B22).
      Until S16 a citation key in an essay renders as written; the fixture essay has none.

44. **Essay citations and an in-house APA 7 formatter (roadmap S16, 2026-10-15).** The second
    Essays session, on item 41's decision of 2026-10-12: one CSL reference file per essay, Pandoc
    citation syntax, and APA 7 formatted by the engine from the records. What it built, and why:
    - **In-house, after the maintained processor failed the rules.** The entry asked first
      whether a maintained CSL processor renders APA 7 correctly for the five types. citeproc-py
      is maintained (0.11.1, released 2026-09-01) and was tried in a scratch environment, never
      installed here, with the official `apa.csl` from citeproc-py-styles 0.1.6. It printed no
      1979a/1979b suffixes, left the reference list in the order given rather than APA's, wrote
      "(eds.)" for "(Eds.)", and raised on a page locator. Those are four of the rules
      `docs/ESSAYS.md` names, so `engine/citations.py` formats the five types itself, in about
      the size the design expected, and no dependency was added. The records stay CSL, so a
      later processor can replace the module without touching an essay. The verdict is also in
      the dev vault's `50_Library/Resources.md`.
    - **Citations are markdown-it inline rules**, like S15's wikilinks, so code spans, fenced
      blocks and link text keep `[@key]` literal and nothing is a regex over the output. The
      bracketed rule runs before markdown-it's link rule, so `[@key]` is a citation, not a failed
      link, while `[@key](url)` stays a link. A narrative `@key` counts only at the start of a
      word and only for a key the reference file holds, so an email address is text. Each
      rendered citation is the engine's own anchor to `#ref-<key>`, written back after nh3 the
      way the Garden links are.
    - **Two tiers of failure, as S15 drew them.** What may be committed raises `EssayError` in
      every build: the record's field allowlist now reaches inside each name (only `family`,
      `given`, `literal`), the key must be safe as an HTML id, and `verified` is required on
      every record, because S17's disclosure note counts it and a missing answer must not read
      as "no". What only affects rendering warns, so the strict CI build fails and a local
      preview still builds: a citation with no record, a record nothing cites, a duplicate key,
      a type the formatter does not cover or a record missing what its type needs (left out of
      the list rather than rendered wrong), and two works that would cite identically.
    - **APA 7 calls made where the design was silent:** works in one parenthetical citation are
      put in reference-list order (APA 7 asks for it) unless a prefix such as "see" is present;
      the same authors share one name ("1979a, 1979b"); a publisher that repeats the group
      author is dropped; a first edition is not mentioned; "p." before a range becomes "pp.";
      list order compares authors letter by letter with accents ignored, one-author works before
      that author's co-authored ones. Not handled: adding names to separate two "et al." works
      (warns instead), group-author abbreviations, and the web style (S18).
    - **The `garden-publication-reviewer` pass** found no escaping hole (every field and every
      piece of citation text was probed) and one real gap: a misspelled narrative `@key` reached
      the page as raw text with no warning, since only known keys counted. Now any word-initial
      `@token` that is no key warns (`\@` writes a literal one), an `@` after `/` or `:` is a
      URL path, not a citation, a wrongly typed `issued` fails with the record's shape, a field
      a type's entry does not show warns, `![@key]` stays an image with its alt text, and a
      preprint names its server once even when the server is the author.
    - **The fixture essay now cites eight real sources** in every citation form, so the
      phone-width screenshots and the browser spec check a real list: the jump to each entry
      clears the fixed nav, the hanging indent, the italics, the DOI links. Two page locators
      first drafted for it were removed rather than shipped unchecked; the one that stayed
      (Prospect theory's value function, p. 279) is a page that can be checked.

45. **The essay disclosure note, the study companion and tap-to-load media (roadmap S17,
    2026-10-18).** The third Essays session, on item 41's media decision of 2026-10-12: audio on
    a Cloudflare R2 bucket at `media.travisrmckinzie.com`, YouTube loaded only on a tap, and the
    allowed media origins as one list in `user_config.json`. What it built, and the calls made
    where the design was silent:
    - **"How this essay was made" is `essays.disclosure()`**, one sentence per fact. Each of the
      three AI roles has its own sentence and drops out with it; with no role the note says no AI
      was used, and with only `citation audit` it says AI checked citations, not writing. The
      fixture's note reads word for word as the sample in `docs/ESSAYS.md`, which names Claude,
      so the engine does too. The counts are of the reference records (`verified: true` only),
      and the browser suite holds them equal to the rendered list. `drafted_on` and `edited_in`
      are written as given, except "reMarkable", which reads "a reMarkable tablet" as the sample
      has it.
    - **`media_origins` in `user_config.json`** is a list of bare https origins (no path, port,
      credentials or trailing slash, lowercase), validated like the rest of the file. **Every**
      companion URL must be on it, not only audio: `docs/ESSAYS.md` check 5 names "a companion
      or audio URL", and a link in the AI zone pointing at a host nobody listed is the same
      leak. So a `video` entry is a self-hosted `<video preload="none">`, and the YouTube episode
      stays in its own `youtube` field, which must carry a real 11-character video id. With no
      origins configured, any companion fails, so the factory clone errs closed. The origin was
      added on 2026-10-18, while `media.travisrmckinzie.com` did not yet resolve, because the
      fixture build in `verify.sh` needs it; with no essay published it changes nothing live.
    - **The policy widens per page, never site-wide.** `csp.build_policy()` lets a page add https
      origins to `media-src` and `frame-src` only, and raises on any other directive or any
      source that is not an origin; `apply_csp()` takes the pages by path and fails if it names
      one the build did not write. Only an essay page with a companion player gains the media
      origins, and only one with an episode gains `frame-src https://www.youtube-nocookie.com`
      (dropping `'none'`). Every other page keeps `media-src 'self'` and `frame-src 'none'`.
    - **"Inverted" is the theme's ink and paper swapped** (`text_main` as the surface, `bg_main`
      as the text) under a heavy rule in `secondary`. Read literally, "paper on the theme's
      darkest ink" is the dark theme's own page color, so the zone would vanish there; swapped,
      it is the one light block in the dark theme and the one dark block in the light one, with
      the page's body contrast. The browser suite holds the surfaces apart in both offered
      themes, and axe holds the zone to AA.
    - **The episode** follows the companion on the page surface, under "Listen": a "Play episode"
      button (a delegated `data-action`, like every control) with a note that nothing loads from
      YouTube until it is pressed, and a plain link to the video as the no-JavaScript fallback.
      The tap swaps in a `youtube-nocookie.com` iframe with `referrerpolicy` set to
      `strict-origin-when-cross-origin`, since YouTube's embeds refuse to play without a
      referrer, and moves focus to it. No thumbnail, no preconnect.
    - **The browser tests never reach the network.** They answer the media host and the player
      with `page.route()`, so CI depends on neither, and the guard's new `expectForeign()` lets a
      test declare the one foreign request it causes and assert when it happens: nothing before
      play or the tap, one request after. `AURELIA_LIVE_MEDIA=1` lets the audio test fetch the
      real `test/tone.wav` from the bucket instead.
    - **The `garden-publication-reviewer` pass** found no injection path, no way past the origin
      check (ports, credentials, case, trailing dots, look-alike full stops) and nothing loaded
      before a tap. It did find six things, all fixed: a port that is not a number raised a bare
      `ValueError` instead of a named problem, in both the essay check and `user_config.py`;
      `build_policy()`'s origin pattern let a trailing newline through (`$`, now `fullmatch`); the
      note counted every record while a local build without `--strict` can leave one out of the
      list with only a warning, so it now counts the records the list shows; the new links out
      carried no `rel="noopener noreferrer"`; `drafted_on` and `edited_in` had no length limit
      (now 60 characters, a tool's name, not a sentence); and an essay test checked for prose
      in the companion zone in a way that could not fail. A page with a player gains every
      configured media origin, not only the one it uses; with one origin that is the same thing.

46. **The S17 open calls, answered (2026-10-27).** Travis settled the three questions S17 left
    on PR #58:
    - **The disclosure note names no vendor.** "An AI assistant searched for sources…", not
      "Claude": `ai_roles` records what AI did, not which tool, and the summaries are made in
      the Gemini notebook, so a named tool could be wrong on the one paragraph whose job is to
      be accurate. `docs/ESSAYS.md`'s sample changed with it; the essay tests hold the note to
      no "Claude" and no "Gemini".
    - **With no AI role and a study companion, the "No AI was used" sentence is left out**
      (`disclosure(..., has_companion=True)`), since it would sit directly above the
      "AI-generated study companion" block. Without a companion it stays as written.
    - **The episode stays outside the AI zone**, under "Listen", as built: Travis makes
      it.
    The same pass fixed CodeQL's two alerts on the PR, both in tests: the media-request
    listener compares `new URL(...).origin` instead of a prefix, and the script-stripping regex
    in the episode test is case-insensitive and tolerates attributes.

47. **Dependabot waits 7 days; motion 14.6.0 went live 2 days early (2026-10-27).** Merging
    the Dependabot backlog (#47, #49, #59, #61, and #62 for the reader's "Prev note" label that
    axe 4.14 required), Dependabot's rebase of #49 moved motion from 14.1.0 to 14.6.0, released
    2026-10-22, and it was merged without the date being rechecked: five days old against
    ADR-006's seven. Travis chose to keep it (it clears the window on 2026-10-29; checks were
    green). The cause is that npm's min-release-age setting binds `npm install`, not
    Dependabot, which resolves versions itself, so `.github/dependabot.yml` now sets
    `cooldown: default-days: 7` on all three ecosystems.

48. **The web citation style, Article JSON-LD, per-essay Open Graph, the Essays feed and search
    (roadmap S18, 2026-10-28).** The fourth and last Essays session on item 41's plan. What it
    built, and the calls made where the design was silent:
    - **The web style shares everything with APA 7 except the two renderers.** `References.__init__`
      takes a `style` ("apa7" or "web"); the record-shape checks, the sort order, the 1979a/1979b
      lettering, and the missing-record, uncited-record and ambiguous-citation warnings are
      unchanged either way, since they are about the citations and the records, not about either
      style's text. Only `format_entry()` vs. `format_web_entry()` (the "Sources" list: title,
      authors, year, link, with none of APA 7's journal/volume/page detail) and the in-text
      link's target differ. `source_url(record)` -- DOI preferred, as an `https://doi.org/` link,
      else the URL, else `None` -- is the one DOI-or-URL rule, shared by the web style's in-text
      link, the APA 7 entry's own link (refactored to use it, no behaviour change), and the
      Article JSON-LD's per-citation `url` below. A record with neither has nothing to link to:
      its citations render as plain text, muted (`.essay-citation-unlinked`), and
      `engine/citations.py` warns once per record, not once per citation, since the record is
      the thing wrong, not any one occurrence -- `print()` would have made the problem invisible
      to `--strict`, exactly the trap `docs/ESSAYS.md`'s "Citations" section warns about.
      `unused_fields()` (a field an APA 7 entry would not show) only runs for `style == "apa7"`,
      since the web style was never going to show a volume or a page range either way -- nothing
      about a record is "unused" by a renderer that only ever shows five fields.
    - **Article JSON-LD reuses the About page's own Person, not a second copy of it.**
      `engine/essays.article_jsonld(essay, person, url)` takes the `person` dict
      `engine/profile.person_jsonld()` already built for About, so the two pages' author field is
      one function's output; `engine/pipeline.py` calls `person_jsonld()` again for each essay
      page rather than threading one object through the whole render, since the two calls are
      deterministic and cheap, and building `_essay_pages()` a `profile` parameter just to carry
      it through would be the wider change for no different result. `citation` entries
      (`engine/citations.citation_jsonld()`) cite the records `essay["listed_references"]` holds
      -- the ones the reference list actually shows, the same records `disclosure()` counts, not
      the file as written, so neither can claim a source the page does not display. A journal
      article or a preprint (CSL `article`) is a `ScholarlyArticle`; everything else is the more
      general `CreativeWork`. `url`/`mainEntityOfPage` are left out, like `person_jsonld()`'s own
      `url`, when `site.domain` is not configured -- there is no address worth claiming either way.
    - **`og:type` is a block (`{% block og_type %}website{% endblock %}`), not a second
      conditional.** `essaytemplate.html` overrides it to `article`; the Open Graph `article:`
      namespace's two time fields are the one addition that needed no existing mechanism:
      `article:published_time` is the essay's own `published`, and `article:modified_time` falls
      back to `published` with no `updated` -- the same rule the JSON-LD's `dateModified` uses, so
      the two can never disagree. `og:url` is new, site-wide, built from the same expression the
      canonical link already used (now a `{% set canonical_path %}` shared by both), since a page
      has exactly one canonical address for either consumer.
    - **The feed's entry ids are the essay's own absolute URL, not a `tag:` URI.** Considered
      both, as Atom's spec allows either: a `tag:` URI needs no working address and survives a
      future change of host, but an essay's URL is already permanent by contract
      (`docs/ESSAYS.md`, "Pages and URLs": "An essay's URL is permanent once published") and is
      also the address worth dereferencing to read the piece the id names, which a `tag:` URI is
      not. `engine/feed.py` builds the whole document with `xml.etree.ElementTree`, as the task
      asked, with a plain `xmlns` attribute on the root rather than etree's namespace-prefix
      machinery, since nothing here needs a second namespace or a `ns0:` prefix on every tag. An
      entry's `<content type="html">` is the essay's rendered body plus "How this essay was made"
      and the reference list (or the web style's "Sources" list) -- never the study companion or
      the YouTube episode, the one zone with AI output and the one piece of third-party-loading
      markup on the page, neither of which belongs in a reader's feed client. Relative links the
      content carries -- a Garden wikilink built from `site_root` ("/"), an in-text citation's own
      `#ref-<key>` anchor -- are rewritten absolute by two string replacements
      (`href="/` and `href="#`), since markdown-it's own link validator and nh3's cleaning pass
      already guarantee every other `href` is either `https://` or one of those two relative
      forms; nothing else needed rewriting. No `site.domain` configured means no absolute address
      to build ids and links from, so `engine/pipeline.py` warns and writes neither the feed file
      nor its `<link>` -- a state the real site is never in, since a domain was configured well
      before this session (roadmap S14).
    - **Essays join the Lobby's command-palette index, not the Garden's deep-search index.**
      `engine/pipeline._build_search_index()` (the `SYSTEM_INDEX` every page's command palette
      reads, `base.html`) is the one a result can navigate from, by `url`; the Garden's own
      `_write_deep_search_index()` only feeds `garden.html`'s in-page card filter and never
      produces a navigable result, so it was never the right place for a page that is not a
      Garden card. An essay entry's `url` is its own page (`essays/<slug>/`), not a
      `garden.html#id` hash, so a result opens the essay directly rather than the Garden's note
      reader -- the one real difference from a Garden entry, which the command palette's
      `resultUrl()` needed no change to handle, since it was already relative-or-absolute agnostic.
      A new `ESSAY` type got its own swatch colour in the palette's result list, the one
      genuinely optional piece of this item.
    - **A second fixture essay, E02 ("Attention is a budget"), carries `citation_style: web`.**
      E01 stays `apa7` so every existing S15-S17 test and golden string is untouched; every test
      that scanned `tests/fixtures/essays/` and assumed exactly one essay (`[essay] = _scan(...)`)
      was updated to ask for E01 by id instead. Both fixture essays build warning-free under
      `--strict`, so the "a record with neither a DOI nor a URL warns" case is a unit test
      (`tests/test_citations.py`), never shipped in a checked-in fixture.

49. **The Lobby portrait and the round photo switch with the theme (2026-10-28).** Travis's
    handoff of the same day: the light theme, TIMBERLINE, shows a photo of him and the dark
    theme, CYBER_PRIME, an AI "neural hero" avatar of him, so a theme switch reads as the same
    person's human side and AI side. His three answers before the build: the old hoodie
    `hero-portrait.webp` is deleted, not kept; the round `identity.photo` switches too, while
    `social-preview.jpg` stays (a page has one `og:image`, which cannot follow a reader's theme);
    and both avatars' alt text is the short "A stylized AI avatar of Travis R. McKinzie", which
    says what it is without describing the armor. The photo keeps its existing alt.
    - **The data stays in `profile.json`.** `identity.photo` and `identity.portrait` each take an
      optional `themes`, `{THEME_CONFIG key: {src, alt}}`; `engine/profile.py` holds every
      variant to the default image's checks (a real file under `assets/images/`, its own alt), a
      key must name a theme in `THEME_CONFIG`, and a variant cannot nest `themes` of its own. A
      theme with no entry shows the default `src`, so the three themes the menu no longer offers
      fall back to the photo. Keyed by `THEME_CONFIG` name (`CYBER_PRIME`) rather than slug,
      the name `engine/config.py` uses to pick the default theme; `theme_slug()` stays the one
      conversion.
    - **Every variant is in the page, and CSS alone picks.** `system/templates/theme_image.html`
      writes one `<img>` per variant from `engine/theming.theme_images()`: the default carries
      `data-theme-hide` (the slugs that replace it), each variant `data-theme-only` (its own).
      `generate_theme_css()` appends two selectors per theme to `theme-vars.css` that set the
      others to `display: none`. `<html data-theme>` is already right before first paint (the
      build stamps it and `base.html`'s head script corrects it from localStorage), so the
      first image painted is the right one, with or without JavaScript after that, and a switch
      is the same attribute change the colors use. Considered and rejected: swapping `src` from
      JavaScript, which paints the default first whenever the saved theme differs from the
      build's and fails without JavaScript, and a `<picture>`, whose `media` cannot see a
      localStorage choice. A hidden `<img>` is out of the accessibility tree, so a screen reader
      hears only the alt of the image shown. Every variant has the same `width`/`height`, and the
      hero's sit absolutely in the fixed-ratio `<figure>`, so nothing moves.
    - **Only the image for the build's default theme loads eagerly.** It keeps the hero's
      `loading="eager" fetchpriority="high"`; every other variant is `loading="lazy"`, and a
      `display: none` lazy image is never fetched, so a visitor who never switches downloads one
      portrait. Opening either theme menu flips the hidden variants to eager (`warmThemeImages()`
      in `base.html`), so the avatar is usually loaded by the time it is picked. The cost lands
      on a returning visitor whose saved theme is not the default: the default photo still loads
      first, hidden, at high priority, and their own image starts as a lazy load. Accepted for
      now; the remedy would be a per-image preload chosen by the head script.
    - **The switch fades the new image in, under the existing `.theme-transition` window.**
      `main.css` gives `[data-theme-only]`/`[data-theme-hide]` an opacity transition with
      `@starting-style { opacity: 0 }`, which applies only to an element coming out of
      `display: none`, so the image that stays shown never flickers and nothing fades on page
      load. `setTheme()` never adds `.theme-transition` under `prefers-reduced-motion`, so there
      the image cuts. The outgoing image disappears at once; a true crossfade would need both
      images rendered, which defeats the lazy load above.
    - **Print shows the photo whatever the theme.** The About page doubles as a printable resume
      and print forces white paper, so `main.css`'s `@media print` hides every variant and shows
      the default. Both need `!important`: the hiding rules in `theme-vars.css` are unlayered,
      and a normal declaration inside the utilities layer loses to them. Caught by the
      `garden-publication-reviewer` pass on this change.
    - **`theme_images` is registered as a template global in `engine/config.py`,** where `env` is
      made, beside `asset_url`, with the import deferred because `engine/theming.py` imports
      `config`. Registering it from `theming.py` worked only because every renderer happened to
      import that module too.
    - **Provenance.** The avatar was generated with Google Gemini (in a Temporary Chat, so not
      used for training) from a photo of Travis, then retouched in PhotoCraft 0.12.0: blacks
      matched to CYBER_PRIME's `bg_main` (`#0a0a0b`), an edge fade, a resize to 840 x 1120 and a
      light sharpen. The round avatar `headshot-cyber-prime.webp` is a 650 x 650 crop of that
      master in PhotoCraft's CLI (no resampling, WebP quality 82, 53 KB), its corners filled
      with `#0a0a0b` rather than made transparent: PhotoCraft 0.12.0 ignored `--quality` for a
      WebP with alpha (about 470 KB at any setting), and every place that draws the photo
      already clips it with `rounded-full`. The PNG masters live outside the repo, in
      `~/PhotoCraft-sandbox/aurelia-work/`.
    - **The avatar's chest light became Travis's "T" (2026-10-28, the same night).** The review
      before #66 merged noted that a round glowing chest light reads close to a well-known
      franchise design, so the circle was replaced with the favicon's "T" in PhotoCraft 0.12.0,
      by hand from its CLI (master `cyber-prime-avatar-v6-840x1120.png`, with an editable
      `-v6-layers.pcraft`). Two rejected tries are worth knowing: a square "T" badge, then the
      same badge recessed and bevelled, both read as a sticker on the armor however they were lit.
      What works is a "T" made of the armor's own light. The old core is removed with the Remove
      brush at 50 px, tight enough that the cyan conduits still run to the centre and feed the
      new stem, which ends where the armor's two vertical seam lines begin. The "T" is a
      teal tube with a white-hot core in the conduits' measured colours (`#7fe9ef`, `#f4ffff`),
      softened to their focus, in a bevelled groove with a faint contact shadow. Its glow is
      blurred copies added back (3 px and 10 px, Linear Dodge) rather than layer-style glows,
      a Color Dodge layer lets the light catch the scratches around it, and that area gets the
      photo's grain. The hero is re-encoded at WebP quality 85 (what the first one used, 103 KB)
      and the round avatar re-cropped with the same recipe as above (52 KB); both are still
      simple-format WebP, and `profile.json` is unchanged.
    - **Checked:** the Content-Security-Policy needs nothing new (same-origin images, no inline
      style; the fade is in `main.css`), and the post-deploy live check fetches pages and
      `main.css`, not images, so it is unaffected. `tests/browser/themes.spec.mjs` pins the swap,
      the unchanged box, the fallback for a theme without a variant, the lazy load and its
      warm-up, and, with a saved dark theme, that every rendered frame from the first shows the
      avatar and never the photo.
50. **The Garden's script is ES modules, with no bundler (roadmap S13, 2026-11-14).** Backlog
    B01: the Garden's one inline script, about 2,800 lines in `gardentemplate.html`, is now 21
    files in `assets/js/garden/`, loaded by a single `<script type="module">`. The browser suite
    passed unchanged on the result and the compiled `main.css` was byte-identical before and
    after, which is the evidence that the move changed nothing a reader sees.
    - **Real modules, not classic scripts in a row.** Cutting the script into classic files
      loaded one after another would have needed almost no code change, since their top-level
      names share one scope. It would also have left every function able to reach every other
      with nothing saying so, which is the thing the split is meant to end, and left nothing a
      test could import. With `import` and `export` the dependencies are written down and
      ESLint's `no-undef` checks them.
    - **No bundler.** The files in the repo are the files served. A bundler would give one
      request instead of 21 and nothing else this site needs, at the cost of a build step
      between the source and what a reader's browser runs, and a toolchain to keep patched.
      `main.js` imports every module itself, so the browser fetches them together, not as a
      chain; over HTTP/2 from one origin that is not a cost worth a toolchain.
    - **One version for the whole folder.** A template versions `main.js` through `asset_url()`,
      but nothing versions what it imports, and Pages lets a browser reuse a script for ten
      minutes. `engine/cachebust.stamp_module_imports()` rewrites each relative import in
      `dist/` to carry one hash of the folder. Per-file hashes were not possible (the modules
      import each other in cycles) and an import map was not wanted: it is an inline script the
      policy would have to hash, on the page whose inline script this session removed.
    - **Importing runs nothing; `main.js` starts everything.** Each module only declares, and
      exports an `init…()` for its listeners. `main.js` calls them in the order the single
      script ran. The one behaviour that could not survive as written was the card-entrance
      code reassigning `updateGrid` to wrap it, since an import cannot be reassigned;
      `grid.js` takes a wrapper through `setGridUpdateWrapper()` instead.
    - **Shared state on one object** (`state.js`), for the same reason: a module cannot assign
      to another's exported `let`. Thirteen fields; everything else stayed private to its module.
    - **Build data as JSON data blocks.** `#garden-backlinks` and `#garden-graph` are
      `<script type="application/json">`, which a browser never executes and the policy does not
      hash. `garden.html`'s `script-src` went from three hashes to the two `base.html` gives
      every page.
    - **Tailwind has a second source.** The modules add classes after load, and the page scan
      only found them while the script was inside `garden.html`. `dist/assets/js/garden/` is now
      named beside the pages.
    - **Tests on Node's own runner; ESLint for the lint.** `node --test` ships with Node 24, so
      the unit tests add no dependency, and they need no DOM library because the logic worth
      testing was separated from the DOM calls around it. ESLint 10.14.0 and `@eslint/js` are
      the two new dev dependencies, pinned exactly like Playwright; its browser globals are
      written out in `eslint.config.mjs` rather than taken from a third package. `package.json`
      gained `"type": "module"` so Node reads the modules as a browser does. 10.14.0, two weeks
      old that day, was chosen over 10.15.0, published the day before, in line with item 47's
      wait on fresh releases. The cost is one moderate `npm audit` advisory, dev-only: its
      `minimatch` 10.2.6 (GHSA-g3hv-75wg-m249, a slow match on a hostile glob pattern; the only
      patterns it sees here are the ones in `eslint.config.mjs`). ESLint 10.15.0 moves to
      `minimatch` 11 and clears it, so the first Dependabot bump does too.
    - **What a classic script needs stays a global.** `flashcards.js` calls `announce()` and
      `isTypingTarget()` through `window`, guarded by `typeof`, so when those two became module
      exports nothing failed: deck announcements simply stopped reaching a screen reader. No
      test caught it; reading the file did. Both moved to `utils.js`, which the modules now
      read as globals too, and a test holds every `window.` name a classic script guards that
      way to a definition outside the modules.
    - **What was left alone:** `review.js`, `flashcards.js` and `utils.js` stay classic scripts
      (the Lobby loads two of them too), and the Lobby's and essay page's inline scripts stay
      inline. Known gaps, below.
51. **Daily logs left the public Garden (2027-01-01).** Travis's call: the site is the finished
    side of his work, and a daily log is for thinking, so it is kept somewhere private. All 63
    (61 of them published) came out of the Garden's Daily Bridge folder under a one-time vault
    override, after a copy was checked against the originals word for word. No other note linked
    to one. The published Garden went from 257 notes to 196.
    - **Git history was not rewritten**, by Travis's decision.
    - **New logs do not belong in `vault/`**, whatever their `publish:` value, because the whole
      folder is public. An idea from a log worth sharing becomes a Garden note or an essay.
    - **The engine still supports the type** (`daily-bridge`), and so does the schema check.
      Only the Garden's "Daily Logs" filter changed: it now shows only when a published note has
      the type, as the Lobby's counts already did.
    - **One contrast fix came with it.** The reader's accessibility tests open the first suitable
      note, and with the logs gone that note mentions others not yet published. Those mentions
      were drawn at 70% opacity, 4.3:1, below the 4.5:1 minimum. `engine/content.py` now gives
      them the theme's muted colour instead.

- **Card HTML is still built via Python f-strings**, not Jinja2 macros, even though Jinja is the
  templating engine for everything else. This was considered and explicitly deferred as
  higher-risk-for-the-reward while there were 3 separate card-generator functions; now that only
  `generate_garden_card_html()` remains, it may be worth reconsidering, but hasn't been done.
- **Card body vocabulary was unified in the 2026-09 voice pass** (`Definition:`, `Author:`,
  `Scope:`, `Bio:`, `Summary:` and so on, all rendered through `.field-label`). The *markup* is
  still per-type f-strings — see the bullet above.
- **A raw-Tailwind-class → semantic `aurelia-*` migration is incomplete.** A one-off script
  (`refactor.py`) describing this exact mapping (`text-white` → `text-aurelia-text`, `bg-black` →
  `bg-aurelia-bg`, etc.) was found and deleted as dead code (it was never runnable and unreferenced
  anywhere) — but the migration it described was never finished, so both styles still coexist in
  templates and generated HTML.
- **`garden.html` is large** (about 3.6 MB) because every note's full body is embedded inline for
  the instant-open modal (no network request needed). The tradeoff was decided on 2026-10-01
  (item 32, backlog B04): keep every note in the page, and revisit only when the compressed page
  passes 1 MB. Since 2026-10-09 the build prints the compressed size on every run and warns past
  the threshold, so CI's `--strict` build fails the day it is crossed.
  The study layer added no per-note markup to it; `review.js` and `flashcards.js` ship as
  separately cached files.
- No performance (Lighthouse) or visual-regression testing. Browser and accessibility tests
  exist and block the merge: item 30.
- **Only the Garden's modules are linted and unit-tested** (`assets/js/garden/`, item 50).
  `review.js`, `flashcards.js` and `utils.js` are still classic scripts that publish globals,
  outside ESLint and with no unit tests: `review.js`'s SM-2 maths is exercised end to end by the
  browser suite, not unit by unit. The inline scripts in `base.html`, `indextemplate.html` and
  `essaytemplate.html` are untested by unit too.
- **Opening a note can log one blocked inline style in the console** (found 2026-11-14 during
  S13, present before it; backlog B23). A flashcard deck upgraded inside the hidden
  `#data-storage` copy of a note leaves an empty `style=""` on its "due only" checkbox, and
  `openNote()` re-parses that copy, so the policy refuses the empty attribute. Nothing visible
  changes, since the attribute sets nothing.
- **Study progress is per-browser.** The scheduler state is localStorage only; the Progress panel's
  export/import is the whole sync story. A backend or a synced store was deliberately not added —
  the site has no server and promises no tracking.
- **The `Contrasts With` field is still empty across the vault**, and the elaboration nudge would
  be strictly better with it: a contrast edge is exactly the confusable pair interleaved practice
  should juxtapose. Content work, not code — `tools/vault_health.py --report promotion` lists the
  candidates.
