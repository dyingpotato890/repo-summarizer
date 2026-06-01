# summarize — Claude Code Plugin

A Claude Code plugin that reads your entire codebase and generates two Obsidian-ready markdown documents aimed at new developers who need to get up to speed fast.

## What it produces

Running `/summarize` in any project generates two files in the repo root:

| File | Purpose |
|------|---------|
| `CODEBASE_ARCHITECTURE.md` | 19-section deep-dive: architecture diagrams, module map, API layer, data flow, DB schema, CI/CD pipeline, env vars, testing strategy, gotchas, glossary |
| `QUICK_REFERENCE.md` | 1-page cheat sheet: stack at a glance, key commands, where-to-find-things table, common workflows, top gotchas |

Both files use [Obsidian](https://obsidian.md)-compatible Markdown — wikilinks, callout blocks, Mermaid diagrams, and dataview-ready frontmatter tags.

## Install

```bash
claude plugins install github:niranjay-a/summarize-skill
```

Then restart Claude Code. The `/summarize` command will be available in every project.

## Usage

Open any repository in Claude Code and run:

```
/summarize
```

Claude will fan out nine parallel analysis agents covering:

1. File structure & entry points
2. Packages & dependencies (npm, pip, cargo, go mod, maven, etc.)
3. CI/CD & automation workflows
4. Navigation & routing patterns
5. Core modules & their responsibilities
6. Data flow & state management
7. API layer & endpoints
8. Configuration & environment setup
9. Testing strategy

It synthesizes the findings and writes both documents to the repo root.

## Works with any tech stack

| Stack type | Supported |
|------------|-----------|
| Monorepo (Turborepo, Nx, pnpm workspaces) | Yes |
| Microservices | Yes |
| Frontend-only (React, Vue, Svelte, Angular) | Yes |
| Backend-only (Express, FastAPI, Rails, Go, Spring) | Yes |
| Fullstack (Next.js, Nuxt, SvelteKit, Remix, Django) | Yes |
| Mobile (React Native, Flutter) | Yes |

## File structure

```
summarize-skill/
├── .claude-plugin/
│   └── plugin.json          # plugin metadata
└── skills/
    └── summarize/
        ├── SKILL.md          # skill instructions (loaded when /summarize triggers)
        └── references/
            ├── full-report-template.md       # Obsidian architecture doc template
            └── quick-reference-template.md   # cheat sheet template
```

## License

MIT
# repo-summarizer
