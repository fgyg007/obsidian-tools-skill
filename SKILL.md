---
name: obsidian-tools
description: Create, edit, and validate Obsidian vault content, including Obsidian Flavored Markdown, wikilinks, embeds, properties, Bases (.base), Canvas (.canvas), attachments, and internal-link integrity. Use when Codex works inside an Obsidian vault, converts notes into Obsidian-native formats, creates database-like views or canvases, or checks links and attachments. Do not use this skill to decide project-document authority or reorganize an entire knowledge system; pair it with organize-project-knowledge for that work.
---

# Obsidian Tools

Operate on Obsidian files without breaking vault conventions, links, or attachments.

## Establish the Vault Context

1. Locate the vault root and read its navigation or inbox instructions before writing.
2. Inspect neighboring notes to preserve naming, properties, tags, language, and attachment conventions.
3. Determine whether the request is read-only, a narrow edit, or a broader reorganization.
4. For broad authority, lifecycle, archive, or duplicate decisions, also use `organize-project-knowledge` and let it own those decisions.
5. Preserve imported originals. When reorganizing media-backed notes, move or copy referenced attachments together with the note only when authorized.

## Select the Artifact

- Use `.md` for durable narrative notes, indexes, procedures, project memory, and ordinary linked knowledge.
- Use `.base` for dynamic views over note properties. Read [references/bases.md](references/bases.md) before creating or changing a Base.
- Use `.canvas` for spatial relationships, flows, maps, or boards. Read [references/canvas.md](references/canvas.md) before creating or changing a Canvas.
- Prefer links over duplicated content. Do not create a Base or Canvas when a short Markdown table or list communicates the same thing better.

## Write Obsidian Markdown

- Use valid YAML frontmatter at the top only when properties add retrieval or workflow value.
- Quote wikilinks stored as YAML values, for example `related: "[[Project Note]]"`.
- Use `[[Note]]`, `[[Note#Heading]]`, or `[[Note|Label]]` for internal links.
- Use `![[file]]` for vault embeds and keep attachment paths consistent with the vault.
- Escape pipes inside table wikilinks: `[[Note\|Label]]`.
- Use callouts only when they improve scanning: `> [!note]`, `> [!warning]`, `> [!todo]`.
- Keep stable headings when other notes link to them. Avoid silently renaming linked headings or block IDs.
- Do not add tags, aliases, or properties merely for decoration.

## Edit Safely

1. Read the complete target file before changing it.
2. Search for inbound references before renaming or moving a note, heading, attachment, Base, or Canvas.
3. Update affected links within the authorized scope.
4. Preserve unrelated frontmatter keys and user formatting.
5. Do not rewrite an entire note for a small change unless the existing structure makes a narrow edit unsafe.
6. Keep secrets out of public or synchronized notes. Mask sensitive values in reports.

## Validate

After editing, verify what the format permits:

- Markdown: frontmatter parses, fences are balanced, referenced local targets exist, and moved attachments remain reachable.
- Base: YAML parses, view types and property references are valid, and filters/formulas use supported syntax.
- Canvas: JSON parses, node and edge IDs are unique, every edge references existing nodes, file nodes point to existing vault files, and nodes do not unintentionally overlap.
- Vault-wide moves: search for old paths and unresolved wikilinks in the affected scope.

When Obsidian itself is available and visual behavior matters, open the result and inspect the rendered note, Base, or Canvas. Otherwise state that validation was structural rather than visual.

## Report

Summarize:

1. files created or changed;
2. links, attachments, Bases, or Canvas relationships affected;
3. validation performed;
4. unresolved links or behavior requiring human inspection.

