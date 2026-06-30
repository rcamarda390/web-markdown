---
description: Convert one documentation page (or section) into gnosis-mcp formatted vault files
argument-hint: <url> <category-folder-name> [section-anchor]
---

Convert this page into vault-ready markdown following `CONVERSION_RULES.yml`
and `GNOSIS_MCP_IMPORT_RULES.md` in the repo root. Read both files first if
you haven't already this session.

URL: $1
Category (parent folder name): $2
Section anchor (optional, for splitting a large page): $3

## Steps

1. Fetch the URL (or the specific section if a `$3` anchor is given).

2. Clean the raw content. Strip navigation, footers, sidebars, ads, cookie
   notices, breadcrumbs, related-article links, newsletter signups, version
   switchers, search boxes, and auto-generated tables of contents. Preserve
   all technical content exactly — commands, config, code blocks, warnings,
   limitations, best practices. Do not summarize or shorten technical
   content. Use the cheaper model for this step (`claude-haiku-4-5-20251001`)
   if running as a subagent — this step is mechanical, not judgment work.

3. Check size. If the cleaned content is much larger than 2-4 KB, split it
   by H2 (then H3 if a single H2 is still too large) into multiple files
   instead of producing one oversized file. Use the H2/H3 headings as the
   file boundary and task-intent naming for each resulting file.

4. For each resulting file, write gnosis-mcp frontmatter exactly in this
   shape:

   ```yaml
   ---
   title: 
   category: $2
   audience: agent
   tags: []
   source_url: $1
   last_reviewed: <today's date, YYYY-MM-DD>
   verified_against: 
   task: 
   relates_to: []
   ---
   ```

   Fill `title`, `tags`, `verified_against`, and `task` from the content.
   If no version number is present in the source, set `verified_against` to
   `Needs verification`. Never invent facts not present in the source —
   mark anything ambiguous or missing as `Needs verification`.

5. Save each file under `official/$2/` using task-intent kebab-case naming
   (lowercase, hyphens, no underscores, max 50 chars).

6. Update or create `official/$2/index.md` with a keyword-to-file mapping
   and an "I want to..." task-based entry for each new file. Don't skip
   this step.

7. Report what was written: file paths, sizes, and anything marked
   `Needs verification` that the user should check.

Follow lazy senior dev mode from `CLAUDE.md` — minimum code/files that
satisfy the rules, no extra scaffolding beyond what's asked.
