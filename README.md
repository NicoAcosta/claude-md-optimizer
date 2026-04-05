# CLAUDE.md Optimizer

Agent skill for optimizing bloated CLAUDE.md and AGENTS.md files by extracting content to `docs/`.

## What it does

Analyzes CLAUDE.md/AGENTS.md files and restructures them: keeps only critical content inline, extracts valuable detail to `docs/`, deletes filler.

**Goal:** CLAUDE.md under 50 lines (hard max 100). Every line must earn its token cost.

**4-phase workflow:**
1. **Discovery** -- find all CLAUDE.md/AGENTS.md files, detect repo type
2. **Analysis** -- classify sections as KEEP/EXTRACT/DELETE
3. **Proposal** -- present optimization plan with before/after projections
4. **Execution** -- restructure files, preserve GSD markers

## Installation

### Skills.sh
```bash
npx skills add NicoAcosta/claude-md-optimizer
```

### Claude Code
```
/plugin marketplace add NicoAcosta/agent-skills
```

### Cursor
```
/add-plugin claude-md-optimizer
```

### Codex / OpenCode
See `.codex/INSTALL.md` or `.opencode/INSTALL.md`.

### Gemini CLI
```bash
gemini extensions install https://github.com/NicoAcosta/claude-md-optimizer
```

### Manual
Clone this repo and read `skills/claude-md-optimizer/SKILL.md`.

## License

MIT
