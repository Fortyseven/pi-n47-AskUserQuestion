# CHANGES

All notable changes made in this fork since forking `pi-ask-user` v0.11.1
(from [edlsh/pi-ask-user](https://github.com/edlsh/pi-ask-user)) on 2026-05-30.

## Unreleased (package version still 0.11.1)

### Added
- **Series mode** (`a14750a`, 2026-05-30): sequential multi-question support,
  letting the agent ask up to 4 questions one at a time in a single tool call.
  Includes a modal UI with navigation between questions and freeform text input.
- **Series mode follow-ups** (`973dec8`, 2026-05-30): modal UI polish,
  per-question navigation, and freeform text input.
- **Claude Code question-field compatibility** (`65b04fb`, 2026-12-11):
  accepts `multiSelect` and `header` fields on questions, so calls shaped for
  Claude Code's AskUserQuestion work without modification.
- **Multi-select in series mode** (`003a804`, 2026-12-12): Space toggles
  individual options, Enter commits all checked options at once.
- **`allowSkip` wired up** (`c27e47e`, 2026-12-13): series questions with
  `allowSkip: true` now show a "Skip this question" row; Enter on it leaves
  the answer null (rendered as `(no answer)` in the summary) and advances.

### Fixed
- **Series crash in RPC mode** (unreleased): `executeSeries` assumed
  `ctx.ui.custom` resolves with `null` or a result object, but in RPC mode
  it is a no-op stub that resolves with `undefined`, crashing on
  `result.answers`. The single-question path already degraded to the
  dialog protocol in that case; series mode now does too via a shared
  `runHeadlessSeries` helper.
- **Long question wrapping** (`1e965fb`, 2026-12-12): long questions now wrap
  in the series dialog, and answers are correctly returned in the series result.
- **`prompt` alias** (`6249508`, 2026-12-13): accepts `prompt` as an alias for
  `question` in series mode.
- **`label` alias** (`94e11d2`, 2026-12-11): accepts `label` as an alias for an
  option's `title`.
- **Optional top-level question** (`c76fa50`, 2026-12-11): top-level `question`
  is now optional so series-mode calls validate.
- **Series overlay centering** (`287b2d5`, 2026-05-30): series overlay is
  centered using `anchor: 'center'`.
- **SeriesComponent internals** (`c618cbc`, `f8cc96d`, `da3a4bb`, 2026-05-30):
  extracted a `SeriesCtx` interface to fix a parse error, switched to
  `handleInput` + `invalidate()` instead of `registerKeybinding`, and fixed
  `render()` to return `string[]` as required.

### Changed
- **Renamed extension** (`85be259`, 2026-05-30): `pi-ask-user` →
  `pi-n47-AskUserQuestion`.
- **Renamed trigger/tool** (`ff1a67b`, 2026-05-30): `ask_user` →
  `AskUserQuestion`.
- **Renamed skill** (`c086d62`, `5392a27`, `7fc5d53`, 2026-05-30): skill
  directory and references updated from `ask_user` to `AskUserQuestion`;
  skill renamed to `AskUserQuestion`.
- **Metadata** (`50be925`, 2026-05-30): points to the local fork repo,
  removes `publishConfig`, credits the original author.
- **README** (`c58243f`, `d44d293`, 2026-05-30): adds fork attribution,
  removes the video link, updates the tool name, and removes the
  supply-chain risk note.