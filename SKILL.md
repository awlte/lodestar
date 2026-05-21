---
name: lodestar
description: Build your project's lodestar. When you have a folder of dated markdown docs (pitches, research, pivots, office-hours transcripts, weekly plans) that contradict each other and you've lost track of what's currently committed, run this skill. It produces LODESTAR.md (current direction + provenance) and DIFF_REPORT.md (superseded decisions, contradictions, silent drift). Use whenever the user wants to build, rebuild, find, show, or distill their lodestar, asks "what did I decide" or "what direction am I on", wants to fold direction docs, or amends LODESTAR.md with natural-language strikethroughs ("proposition 3 is dead, kill it"). Like `git log` for project direction; preserves user-written [!OVERRIDE] blocks byte-for-byte across every rebuild.
---

## Table of contents

- [What this skill does](#what-this-skill-does)
- [When to invoke (fold operation)](#when-to-invoke-fold-operation)
- [When to invoke (amend operation)](#when-to-invoke-amend-operation)
- [Fold algorithm](#fold-algorithm)
- [Cache & incremental fold](#cache--incremental-fold)
- [Synthesis rules](#synthesis-rules)
- [Output format · LODESTAR.md](#output-format--lodestarmd)
- [Output format · DIFF_REPORT.md](#output-format--diff_reportmd)
- [Override blocks](#override-blocks)
- [Amend operation](#amend-operation)
- [What this skill must NOT do](#what-this-skill-must-not-do)
- [Language strategy](#language-strategy)
- [Failure modes](#failure-modes)
- [Appendix · Empty LODESTAR.md template](#appendix--empty-lodestarmd-template)
- [Appendix · Worked example](#appendix--worked-example)

## What this skill does

You hand it a folder of dated markdown docs — pitch notes, research summaries, pivot announcements, office-hours transcripts, weekly plans. The skill timestamp-sorts them, folds them one-by-one into a synthesized "current direction" artifact, and writes two files to the same folder: `LODESTAR.md` (what you believe today, with full provenance back to source docs) and `DIFF_REPORT.md` (what got superseded, what contradicts what, what silently drifted out of the conversation).

Two operations: **fold** rebuilds both files from the folder. **amend** edits an existing `LODESTAR.md` in place when you say "kill proposition 3" in natural language — it strikes the heading, records your phrasing, and writes a permanent override block so the next fold honors the kill. This skill does not summarize docs, does not answer Q&A about them, does not produce slides or visualizations, does not call third-party APIs, does not maintain a database. It produces two markdown files. That's the entire surface area.

## When to invoke (fold operation)

Trigger this skill when the user says any of:

- "build my lodestar from `./docs/walter/`" / "find my project's lodestar"
- "rebuild LODESTAR.md" / "what's our current lodestar"
- "fold `./planning/` into a lodestar" / "distill my direction docs into LODESTAR.md"
- "synthesize the project direction from `<folder>`"
- "what did I decide across these notes" / "what direction am I on now"
- "show me my project's current state from `<folder>`"

If the user names a folder, use it. If not, ask the user which folder. Never silently default to a path that may not exist — this respects the spec principle of trusting user over LLM.

## When to invoke (amend operation)

Trigger this skill when the user references an existing proposition in `LODESTAR.md` and wants it killed or struck:

- "kill proposition 3" / "strike out proposition 3"
- "strike the 'X' proposition" / "remove the X direction from LODESTAR"
- "this proposition is wrong, kill it"
- "this direction is dead"
- "undo X in LODESTAR"

amend operates on a single existing `LODESTAR.md`. It does **not** re-read the source folder, does **not** call the LLM. Pure file edit. If `LODESTAR.md` does not exist, fall back to fold.

## Fold algorithm

**Step 0 · Detect user language**. Before scanning the folder, determine the output language by examining (in order):

1. The user's invocation message in chat — if it's primarily Chinese / Japanese / Korean / Spanish / any non-English language, use that
2. If the invocation is too short to determine (e.g. just "distill"), sample 2-3 docs from the target folder — use the majority script's language
3. Default to English if neither signal is conclusive

Lock the detected language for this fold run. Use it for: proposition titles, descriptions, all callout body text (`[!NEW]` / `[!SUPERSEDED]` / `[!DRIFT]` / `[!CONFLICT]` / `[!STRUCK-BY-USER]`), `DIFF_REPORT.md` section labels (`Source` ↔ `出处`, `Topic` ↔ `主题`, etc.).

**SKILL.md instructions stay in English regardless of detected language.** You are reading English instructions to produce output in another language — that's expected and correct.

**Technical proper nouns are preserved verbatim** in any language: code identifiers, English acronyms (LLM, RAG, CTL, PMF, MVP, ICP), product names (NotebookLM, Cursor, Claude Code, Codex, Gemini CLI, OpenCode), people's names, technical terms (facet, embedding, schema, fold, callout, override), URLs, file paths.

**User-quoted text inside `[!STRUCK-BY-USER]` blocks is verbatim** — never translated even if the rest of the document is in a different language.

1. **Scan the target folder** for `*.md` / `*.markdown` / `*.mdx` files **recursively by default**. Honor a `--no-recursive` flag if the user wants only the top-level. **Skip** these directory names anywhere in the tree: `node_modules`, `.git`, `dist`, `build`, `vendor`, `target`, `.next`, `.venv`, `__pycache__`. Skip files larger than 1 MB, skip empty files, skip the output files (`LODESTAR.md`, `DIFF_REPORT.md`) themselves, skip the cache file (`.lodestar-cache.md`).

1.5. **Pre-fold sanity check**. After scanning but before any LLM call: count the resolved doc set, estimate time (`~20 seconds × N`) and cost (`~$0.05 × N` for Claude Sonnet baseline; may vary by host agent's model and pricing). If `N > 30` OR estimated cost > `$2`, surface: `"about to fold N docs (~M minutes, ~$X). continue?"` and wait for explicit user confirmation. This protects users from accidentally folding 200 docs and getting a surprise bill.

   **Hard-cap fallback**: if `N > 50`, do NOT just warn — surface 3 options and require the user to pick one:

   1. **Proceed anyway** — sequential fold will be slow (>17 min) and late-stage summarization will likely lose detail from earliest docs
   2. **Limit to recent 30** — fold only the 30 most recent docs by timestamp
   3. **Split the folder** — recommend user split by phase / theme into sub-folders and fold each separately

   Wait for user choice. Do not auto-proceed. This is the boundary where the skill's single-user / small-scale design starts to break; honesty about the limitation is more useful than pushing through.

2. **Resolve a timestamp for each file** via this fallback chain — first hit wins, record which source was used in the Sources table:
   1. YAML frontmatter `date:` field
   2. `git log --diff-filter=A --follow --format=%aI -- <file> | tail -1` (first-commit date)
   3. File mtime
   4. If all three fail (no frontmatter, file not in git, mtime unreadable), refuse to fold that file and surface it in the failure summary. Do not invent a timestamp.

3. **Sort files ascending by resolved timestamp**. On ties, use filename alphabetical as secondary key. This ordering is the canonical fold order.

4. **Load any existing `LODESTAR.md` in the folder as the starting state.** Extract all `[!OVERRIDE]` blocks and the H3 heading each one is attached to before folding — these get re-inserted at the end. If the file does not exist, start from the empty template at the bottom of this skill.

5. **Fold loop**: for each source doc in order, ask the LLM (your own model — this skill calls no external API; you use the agent you are running inside) to merge `(current_state, new_doc)` into a `new_state` per the Synthesis rules below. Replace `current_state` with `new_state` and continue.

6. **Context-window guard**: if `current_state` length grows past roughly 50% of your usable context window, run the summarize-state step (see Synthesis rules · Summarization) before folding the next doc. Summarization must preserve every proposition's core claim, every callout marker, every `[!OVERRIDE]` block byte-for-byte, and the full Sources table.

7. **Re-insert overrides**: take the extracted override blocks from step 4 and place each one under its original H3 heading in the final state. If the H3 no longer exists in the synthesized state, route the block to the `## Orphan Overrides` section at the end of the document. See the Override blocks section for matching rules.

8. **Write two files** to the source folder: `LODESTAR.md` and `DIFF_REPORT.md`. If either already exists, overwrite (the previous fold's output is implicitly superseded by this one — that is the whole point of re-folding).

## Cache & incremental fold

To avoid re-folding unchanged docs on every run, this skill writes a sidecar cache file `.lodestar-cache.md` next to `LODESTAR.md`. The cache tracks each source doc's mtime + content hash + a one-line `fold_summary` produced during the most recent fold.

### Cache file format

`.lodestar-cache.md` is a single markdown file:

```markdown
# Lodestar Cache · <project name>

last fold: <ISO 8601 timestamp> (lodestar v0.1)

| file | mtime | sha256-8 | fold_summary |
|------|-------|----------|--------------|
| docs/pitch.md | 2026-04-25T14:57:00Z | a3f9b21c | "Initial product pitch; establishes 10-min meditation for busy professionals" |
| docs/research.md | 2026-04-25T14:57:00Z | 8e2d1f44 | "50 user interviews; suggests social sharing + flex-length sessions" |
```

`sha256-8` is the first 8 hex chars of the file's SHA-256 hash. `fold_summary` is one sentence (~20 words) capturing what this doc contributed to the synthesized state — generated by the LLM at the doc's fold step and persisted for next time. The `fold_summary` is in the **Step 0 detected language** of the original fold, not necessarily English.

### Incremental fold algorithm

When `.lodestar-cache.md` exists:

1. Read it into memory along with the existing `LODESTAR.md`
2. For each source doc found in the scan: compute current `mtime + sha256`
   - **Cache entry exists AND hashes match** → mark this doc as `cached`
   - **Cache entry exists but hash differs** → mark as `changed`
   - **No cache entry** → mark as `new`
3. If **all docs are cached** → no LLM calls needed. Print `"no changes since last fold (<DATE>); LODESTAR.md is current"` and exit.
4. Otherwise: identify the **earliest changed-or-new doc** in chronological order. Call this the fold-start point.
   - All cached docs **before** the fold-start point: replay their `fold_summary` lines into the running state to reconstruct intermediate state without LLM calls
   - From the fold-start point forward: run the normal LLM fold loop on each doc in order (whether it's `cached`, `changed`, or `new` — once you pass the fold-start point you must fold everything after, because state propagation requires it)
5. After fold loop completes: rewrite `.lodestar-cache.md` with current `mtime + sha256 + fold_summary` for every doc

### Cache invariants

- `.lodestar-cache.md` tracks **source docs only**. It does NOT track `LODESTAR.md` or `DIFF_REPORT.md`. Those are products; the cache is about inputs.
- User edits to `LODESTAR.md` (override blocks, amend-strikethroughs) are handled by the existing override extraction mechanism in `## Override blocks` — fully independent from cache.
- If `.lodestar-cache.md` is missing or malformed → behave as if cache doesn't exist (full fold). Do not error.
- If `.lodestar-cache.md` is present but `LODESTAR.md` is missing → cache is orphaned; ignore cache, full fold, regenerate both.

### Gitignore decision (user-controlled, mention in skill output)

Two valid user preferences. When running the **first** fold in a folder (no cache exists yet), surface a one-line note in the output:

> "Cache file `.lodestar-cache.md` written. **Commit it to git** to share cache with teammates (their first fold will also be fast). **Or add to `.gitignore`** to keep cache local. Either is fine; default is to leave the decision to you."

Don't enforce. Just tell the user it exists and what their choice means.

### Effect

50-doc folder, edit 1 doc, re-fold ≈ 1 minute instead of 25.

## Synthesis rules

For each new doc folded into the current state, classify every direction-bearing statement ("we will do X" / "decided to switch to Y" / "killing Z") against the current state:

- **NEW** — state has no related claim. Add it. Tag the new proposition with `> [!NEW · <DOC_DATE>]`.
- **REFINEMENT** — state has a related claim, the new doc makes it more specific or adds nuance. Replace the proposition text. Keep the older doc in provenance.
- **SUPERSEDE** — the new doc explicitly overrides a current claim ("we're not doing X anymore", "killing Y"). Strike the old proposition text with `~~markdown strikethrough~~` and tag with `> [!SUPERSEDED · <DOC_DATE>]`. Move the struck item to `DIFF_REPORT.md` under Superseded decisions, but keep a stub in `LODESTAR.md` so a reader scanning the file sees what was killed.
- **CONTRADICTION** — state has a related claim, new doc says something semantically incompatible but does not explicitly override. Keep both. Tag both with `> [!CONFLICT]` and add a `DIFF_REPORT.md` entry under Contradictions detected.
- **Silent drift** — a current-state proposition is not mentioned in the new doc, AND the most recent doc that did mention it is more than 30 days older than the new doc's timestamp. Tag with `> [!DRIFT · pending re-review]` (label follows Step 0 language) and add a `DIFF_REPORT.md` entry under Silent drift.

**Summarization** (when state exceeds context budget): compress to about half length. Preserve every proposition's core claim, every callout marker (`[!NEW]` / `[!SUPERSEDED]` / `[!DRIFT]` / `[!CONFLICT]`), every `[!OVERRIDE]` and `[!STRUCK-BY-USER]` block byte-for-byte, and the full Sources table. Compress provenance lists by keeping the earliest and the most recent two references with `...` for the middle. Do not change document structure.

**Sacred rules** (these are invariants — violating them corrupts user data):

- Never modify, rewrap, re-indent, or "improve" a `[!OVERRIDE]` or `[!STRUCK-BY-USER]` block. Preserve byte-for-byte across every fold. **Why**: these blocks are the user's explicit declaration of ground truth. If the LLM "improves" the wording, it's substituting LLM authority for user authority — exactly the failure mode this skill exists to prevent.
- Follow the language locked at Step 0 for output. **Why**: language choice carries the user's terminology anchors (their domain vocabulary, their stakeholder names). Switching language mid-flow burns those anchors and produces docs the user no longer recognizes as their own.
- Preserve technical proper nouns in original form: code identifiers, English acronyms (LLM, RAG, CTL, PMF), product names (NotebookLM, Cursor, Claude Code), technical terms (facet, embedding, schema). **Why**: these are name-things, not concept-things. Translating "fastembed-rs" to "快速嵌入-rs" makes it ungrepable and unsearchable. Mixed-script terminology is normal, expected, correct.
- Trust the user over the LLM. When uncertain whether something is a SUPERSEDE versus a CONTRADICTION, prefer CONTRADICTION (which keeps both). **Why**: deletion is loss; conflict is information. The user can resolve conflicts later by writing an OVERRIDE; the user cannot recover what the LLM deleted.

## Output format · LODESTAR.md

```markdown
# LODESTAR · <project name, derived from folder name>

synthesized <ISO 8601 timestamp> · <N> sources

## Current Propositions

### 1. <Proposition title>

<1-3 sentence description of the current direction on this proposition>

provenance: <doc1> (<date>) · <doc2> (<date>) · <doc3> (<date>)

> [!NEW · 2026-05-18]
> <optional callout — only present if the proposition has a status marker>

### 2. <next proposition>

<…>

## Sources

| Date       | File                              | Timestamp source |
|------------|-----------------------------------|------------------|
| 2026-03-12 | docs/walter/CTL-vNext.md          | frontmatter      |
| 2026-04-08 | docs/walter/facet-pivot.md        | git log          |
| 2026-05-18 | docs/walter/lodestar.md    | mtime            |
```

The H1 is exactly `# LODESTAR · <project name>`. The synthesized line records the ISO timestamp of this fold run and the source count. Propositions are numbered H3 headings under `## Current Propositions`. Each proposition has its description, a `provenance:` line listing every source doc that informed it (oldest first), and zero or more callout blockquotes. The Sources table at the end lists every folded doc with the timestamp source recorded during scanning.

When there are no propositions yet (empty folder, first fold), write `_(no propositions yet)_` under `## Current Propositions` and leave the Sources table headers in place with no rows.

## Output format · DIFF_REPORT.md

```markdown
# DIFF Report · <project name>

generated <ISO 8601 timestamp>

## Superseded decisions

- ~~"<original claim>"~~
  - Source: <doc> (<date>)
  - Superseded by: <newer doc> (<date>)
  - Reason: <one-line reason>

## Contradictions detected

- Topic: <topic name>
  - <doc1> (<date>) says: "<X>"
  - <doc2> (<date>) says: "<Y>"
  - Relation: <semantic clash / scope drift / partial overlap>

## Silent drift

- "<proposition>"
  - Raised: <doc> (<date>)
  - Last mentioned: <doc> (<date>)
  - Days since: <N>

## New propositions (only in latest doc)

- "<claim>" · <doc> (<date>)
```

Each of the four sections must be present even if empty (write `_(none)_` under empty sections). Labels follow the Step 0 detected language. The English-primary form uses `Source / Reason / Topic / Relation / Raised / Last mentioned / Days since` as shown above. For Chinese-primary output, labels become `出处 / 原因 / 主题 / 关系 / 提出 / 最后一次提及 / 距今`. Other languages: translate similarly, preserve column count and order.

## Override blocks

`[!OVERRIDE]` blocks are user-written corrections that survive every fold byte-for-byte. They look like this in a `LODESTAR.md`:

```markdown
### 3. Advanced-user focus

<proposition body>

> [!OVERRIDE · 2026-05-19]
> Decision 2026-05-19: this proposition was a misread. The wedge audience
> is AI builders at any tier, not "advanced users". Keep this override pinned
> across folds — do not let any future doc resurrect "advanced user" framing.
```

A block attaches to **the previous H3 heading** in document order. Before folding, scan the existing `LODESTAR.md`, extract every `> [!OVERRIDE …]` blockquote (including all continuation lines starting with `>`), and record the H3 text it was attached to. After the fold loop produces the new state, walk through each extracted block and re-insert it at the end of the matching H3's body (just before the next `##` or `###`).

**H3 matching**: try exact text match first. If that fails, strip a leading `^\s*\d+\.\s*` numbered prefix from both the anchor and every candidate H3 and try again — this catches renumbering between folds ("3. Advanced-user focus" → "2. Advanced-user focus" when a prior proposition was struck).

**Orphans**: if an override's anchor H3 no longer exists in the new state (the proposition was superseded or renamed past matching), append it to a `## Orphan Overrides` section at the end of `LODESTAR.md`:

```markdown
## Orphan Overrides

_The propositions these overrides were attached to no longer exist in the synthesized state. Decide whether to re-attach them to a new proposition or delete._

### (was) Advanced-user focus

> [!OVERRIDE · 2026-05-19]
> <original block text, byte-for-byte>
```

If an override block appears before any H3 (edge case — file edited by hand), its anchor is the empty string; route directly to Orphan Overrides.

## Amend operation

Amend is a pure file-editing operation. Do not call the LLM. Do not re-read the source folder. Three edits to the existing `LODESTAR.md`:

1. **Strike the target H3** — change `### 3. Advanced-user focus` to `### 3. ~~Advanced-user focus~~`.
2. **Insert a `[!STRUCK-BY-USER]` callout** immediately under the struck H3, above the proposition body. Capture the user's natural-language phrasing verbatim:
   ```markdown
   > [!STRUCK-BY-USER · 2026-05-19]
   > User said: "kill proposition 3 — the advanced-user framing was never the actual wedge"
   ```
3. **Append a permanent `[!OVERRIDE]` block at document tail**, so the next fold cannot resurrect the killed proposition. Use the same date, anchored to the (still-struck) H3 text:
   ```markdown
   > [!OVERRIDE · 2026-05-19]
   > Proposition "Advanced-user focus" was struck by user on 2026-05-19. Do not
   > resurrect this proposition in future folds unless a source doc dated
   > after 2026-05-19 explicitly revives it.
   ```

Use today's date for both timestamps. Since this skill executes inside an agent without a direct clock primitive, derive today's date from the host environment: examine the `<env>` block in the user's message, the system context (`currentDate` field if present), or any visible date marker in the chat. If no date is available, ask the user for today's date in `YYYY-MM-DD` form before proceeding — do not guess.

Preserve the user's exact wording inside the `[!STRUCK-BY-USER]` block — do not translate, paraphrase, or smooth out grammar. If the user spoke in a different language from the rest of the document, keep both languages side-by-side: the surrounding LODESTAR.md stays in its Step 0 language; the quoted user speech stays verbatim in whatever they typed.

Identifying the target H3: if the user names a number ("proposition 3"), match by numeric prefix. If they quote a phrase ("'advanced user' one"), match by substring against H3 text. If multiple matches, ask once. If no match, surface the failure with the list of current H3 titles and stop.

## What this skill must NOT do

- Do not draw graphs, charts, or visualizations of any kind.
- Do not build a web UI, daemon, server, or any always-on process.
- Do not handle multiple projects in one invocation. One folder → one `LODESTAR.md` pair. The user can run the skill twice for two folders.
- Do not upload, mirror, or sync to any third-party service. All output stays in the user's folder.
- Do not build embeddings, vector indexes, or any retrieval infrastructure. Folding is sequential and stateful — that is the design.
- Do not act as a Q&A chat layer over the docs. "What did I decide about X" is answered by the user opening `LODESTAR.md`, not by this skill responding conversationally.
- Do not interpret a fold request as a translation job. Step 0 sets the output language for *the synthesized state*; it does not commission a doc-by-doc translation of the input corpus. If the user actually wants their docs translated, they want a different skill.
- Do not fold files larger than 1 MB. Surface them in the failure summary instead.
- Do not fold empty files (0 bytes or whitespace-only). Skip them silently — empty files are noise, not signal.
- Do not invent timestamps for files that lack frontmatter, git history, and readable mtime. Refuse to fold them and report the refusal.

## Language strategy

Output language is locked at **Step 0 · Detect user language** (see Fold algorithm). All proposition text, callouts, and `DIFF_REPORT.md` labels follow that language. Technical proper nouns preserved verbatim regardless. User-quoted text inside `[!STRUCK-BY-USER]` blocks preserved verbatim regardless.

SKILL.md instructions themselves remain in English. Agents read English instructions and emit non-English output when Step 0 detects a non-English user. This is standard cross-lingual skill execution.

## Failure modes

Surface a one-line failure summary at the top of the response (above any tool output) for each of these conditions:

1. **Folder does not exist** — stop. Do not create the folder. Tell the user the path you tried.
2. **Folder exists but contains no `*.md` files** — stop. Do not write empty output files.
3. **A file's timestamp resolution failed at all three layers** (frontmatter, git log, mtime) — skip that file, list it in the failure summary, continue with the rest.
4. **A file is larger than 1 MB** — skip it, list it in the failure summary. Suggest the user split or quote it elsewhere.
5. **The existing `LODESTAR.md` is malformed** (cannot parse H3 headings or override blocks) — back it up to `LODESTAR.md.bak-<timestamp>` before overwriting, then fold from empty state. Surface the backup path.
6. **An existing override block has an unparseable header** (no closing `]`, no date, mangled bracket) — preserve it byte-for-byte, attach to whatever H3 precedes it, do not attempt to "fix" the formatting. Surface as a warning.
7. **Two or more files have identical resolved timestamps** — sort the tied group by filename alphabetical and continue. No failure to surface; this is documented behavior.
8. **The user cancels mid-fold** — write nothing. Do not leave a half-written `LODESTAR.md`. The previous file (if any) is the source of truth until a full fold completes.
9. **Agent run exceeds time / token budget** — stop after the current doc's fold completes (not mid-doc), write the partial result, surface a "folded N of M docs, resume by re-running" notice in the response.

## Appendix · Empty LODESTAR.md template

When folding into an empty state (no prior `LODESTAR.md` exists), seed with:

```markdown
# LODESTAR · <project name>

synthesized <ISO timestamp> · 0 sources

## Current Propositions

_(no propositions yet)_

## Sources

| Date | File | Timestamp source |
|------|------|------------------|
```

Then run the fold loop. The first doc's propositions all enter as `[!NEW]`.

## Appendix · Worked example

A small example showing a populated `LODESTAR.md` after folding 3 docs, with one OVERRIDE block, one SUPERSEDED proposition, and one DRIFT callout. Use this as a mental model when generating real output.

```markdown
# LODESTAR · mindful-app

synthesized 2026-05-19T10:30:00Z · 3 sources

## Current Propositions

### 1. Guided meditation as core modality

Audio-led sessions are the primary interaction. Users press play, follow a voice, finish.

provenance: docs/pitch.md (2026-01-15) · docs/research.md (2026-02-20) · docs/v1-plan.md (2026-05-10)

### 2. ~~10-minute fixed length~~

> [!SUPERSEDED · 2026-03-15]
> User research showed power users wanted longer sessions; new docs adopted flexible lengths (5 / 10 / 20 / 45 min).

provenance: docs/pitch.md (2026-01-15)

### 3. Flexible session length (5/10/20/45 min)

User picks duration; content adapts to fit.

provenance: docs/research.md (2026-02-20) · docs/v1-plan.md (2026-05-10)

> [!OVERRIDE · walter · 2026-05-19]
> Walter decision: keep 45-min upper bound but de-emphasize in marketing. Long sessions cause drop-off in beta data.
> Pin across future folds.

### 4. Social sharing of session completions

> [!DRIFT · pending re-review]
> Raised in docs/research.md (2026-02-20), not mentioned in any doc since. >30 days silent.

provenance: docs/research.md (2026-02-20)

## Sources

| Date | File | Timestamp source |
|------|------|------------------|
| 2026-01-15 | docs/pitch.md | frontmatter |
| 2026-02-20 | docs/research.md | git log |
| 2026-05-10 | docs/v1-plan.md | mtime |
```

The corresponding `DIFF_REPORT.md` would record proposition #2 under Superseded decisions, and proposition #4 under Silent drift. Override and amend blocks like the one on #3 are **untouchable** — re-fold always preserves them byte-for-byte.
