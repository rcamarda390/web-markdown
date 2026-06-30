# Gnosis-MCP Import Rules

Addendum to `CONVERSION_RULES.yml`. Apply whenever output target is
gnosis-mcp.

## Add to clarifying questions

```
6. Will this output be imported into gnosis-mcp?
```

If yes, the rules below override the generic folder/metadata defaults
in `CONVERSION_RULES.yml`.

## File sizing

No monster files. Gnosis chunks every file by H2 heading anyway — one
big file just becomes many ungrouped chunks with no file-level
structure. Target stays the same as current micro-file rule:

```
2-4 KB per file
1 topic per file
1 H2 section = 1 retrievable chunk — keep each H2 self-contained
```

Default chunk cutoff:

```
GNOSIS_MCP_CHUNK_SIZE = 2000 chars
```

If a section runs long, gnosis falls back to splitting on H3/H4. Don't
rely on that — split the source file yourself before it gets there.

Never let a single code block or table exceed the chunk size. Gnosis
will not split inside one, so an oversized block just produces one
oversized, badly-ranked chunk.

## Frontmatter (replaces markdown-header metadata block)

Gnosis only parses YAML frontmatter, not the
```
Source URL / Last Reviewed / Verified Against / Task
```
markdown-header block from `CONVERSION_RULES.yml` section 5. Fold both
standards into one frontmatter block at the top of every file:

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

`title` falls back to the first H1 if omitted.

`category` falls back to the parent folder name if omitted — keep
`by-subject/` folder names clean, they become gnosis categories
directly.

## Linking

`relates_to: []` in frontmatter builds the link graph used by
`get_related`. Plain markdown links and `[[wikilinks]]` in the body
also auto-link as `content_link`.

Typed edges, optional, via a `relations:` block:

```
prerequisite, depends_on, summarizes, summarized_by, extends,
extended_by, replaces, replaced_by, audited_by, audits, implements,
implemented_by, tests, tested_by, example_of, references
```

## Skip rules

```
Files under 50 chars get skipped — don't generate stub files.
```

## Formats accepted beyond .md

```
.txt .ipynb .toml .csv .json
```
auto-converted, no extra deps needed on the gnosis side.

## Ingest / serve

```
gnosis-mcp ingest ./docs/
gnosis-mcp serve
```

Cline MCP config:

```json
{
  "mcpServers": {
    "docs": {
      "command": "gnosis-mcp",
      "args": ["serve"]
    }
  }
}
```
