
# markdown-vault

Offline markdown knowledge vault for an air-gapped Cline agent. Converts
web documentation into gnosis-mcp formatted markdown.

Full rules: `CONVERSION_RULES.yml` and `GNOSIS_MCP_IMPORT_RULES.md` in
repo root. Read both before any conversion work. This file is the short
version for quick reference.

## Vault layers

```
official/        externally extracted docs
institutional/   company-specific knowledge
agent-context/   project-specific config
```

Web conversions land in `official/<subject>/<domain>/`.

## File rules

```
2-4 KB per file
1 topic per file
1 H2 section = 1 retrievable chunk
files under 50 chars get skipped by gnosis — never generate stubs
```

## Frontmatter (every file, exact shape)

```yaml
---
title: 
category: 
audience: agent
tags: []
source_url: 
last_reviewed: 
verified_against: 
task: 
relates_to: []
---
```

`category` falls back to parent folder name if omitted — keep folder
names clean. `title` falls back to first H1 if omitted.

Never invent facts not in the source. Mark missing or ambiguous info
as `Needs verification`.

## File naming

Task-intent, lowercase, hyphens. `install-vscode.md`, not
`Installing_VSCode.md`.

## Model-per-step

```
fetch + noise removal   -> haiku (claude-haiku-4-5-20251001)
chunk + frontmatter      -> sonnet (claude-sonnet-4-6)
```

Set per-step model via the `model` flag in skill/command frontmatter
or `--model` flag at invocation. Don't run the whole pipeline on one
model — noise removal doesn't need reasoning, chunking and frontmatter
inference does.

## Workflow

Use `/convert-page <url> <category>` to run one page through the
pipeline. For large pages, split into H2/H3 sections first and run the
command once per section — see `CONVERSION_RULES.yml` section 3
(folder mapping) for how to decide section boundaries.

After any conversion, update the relevant `index.md` with the new
file's keyword/intent mapping. Don't skip this — it's how the agent
finds the file later.

## Ingest

```
gnosis-mcp ingest ./official/<subject>/
gnosis-mcp serve
```

No custom scripts needed for ingestion — gnosis-mcp handles chunking,
category inference, and indexing on its own.

## Air-gap constraint

This repo's output still has to be physically moved to the air-gapped
server. Nothing in this repo or Claude Code's environment can reach
that server directly.

## Lazy senior dev mode

Minimum code that works. No abstractions, no boilerplate, no new
dependencies unless explicitly needed. Reuse existing helpers before
writing new ones. Root-cause fixes over symptom patches — if a bug is
in a shared function, fix it once there, not per caller.

