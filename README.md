# lodestar

**lodestar is not NotebookLM.** NotebookLM transforms a fixed set of sources into new formats. lodestar tracks how a project's direction evolves across sessions, so the AI builder doesn't forget what they decided yesterday.

A Claude Code skill — pure markdown, zero dependencies, zero CI. Works in Claude Code, Cursor, Codex, Gemini CLI, OpenCode.

## Install

```
git clone https://github.com/awlte/lodestar ~/.claude/skills/lodestar
```

That's it. Restart your agent and `lodestar` will surface when you ask about project direction.

## 60-second demo

_TODO: screencast of `build my lodestar from ./docs/walter/` producing `LODESTAR.md` + `DIFF_REPORT.md`, then `"strike proposition 3 — that direction is dead"` amending it in place._

## What you'll get

- **`LODESTAR.md`** — current direction, with provenance for every proposition
- **`DIFF_REPORT.md`** — superseded decisions, contradictions, silent drift, new propositions
- **Override blocks** (`[!OVERRIDE]` / `[!STRUCK-BY-USER]`) — your manual corrections survive every re-fold, byte-for-byte

## Limitations (by design)

This skill is intentionally narrow:

- **Single-user**. Designed for one person to fold their own project direction docs. Small teams can use it by designating ONE person as scribe — that person runs fold, commits `LODESTAR.md` + `DIFF_REPORT.md` + `.lodestar-cache.md` (optionally), others read via git
- **Recommended < 30 docs**. Sequential fold degrades past 50; the skill surfaces a 3-option fallback rather than pushing through silently
- **Local + markdown only**. No database, no embeddings, no visualization, no daemon, no third-party uploads
- **No cross-project**. One folder per invocation
- **No multi-author governance**. No per-role override authority, no team disagreement resolution

These aren't accidents — they are scope choices. **lodestar is the precursor (先导版) of [Synflow](https://github.com/awlte/synflow-mvp), a desktop application in development that solves the team / scale / cross-project / visual cases the skill deliberately doesn't.** Use the skill to probe whether direction-tracking is real pain in your workflow; graduate to Synflow when you need the heavy features.

## Compatibility

Works alongside ADR skills (write decisions as they happen → lodestar folds them retrospectively), planning skills, and any markdown-output tools. Cross-lingual: agent detects user language at runtime and produces output in that language.

## License

MIT
