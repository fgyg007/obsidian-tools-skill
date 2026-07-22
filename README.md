# Obsidian Tools

A reusable Codex / Claude Code skill for creating, editing, and validating Obsidian-native Markdown, Bases, and Canvas files without breaking links or attachment conventions.

## What it covers

- Obsidian Markdown properties, wikilinks, embeds, callouts, headings, and attachments
- YAML-based `.base` views, filters, formulas, and property references
- JSON `.canvas` nodes, edges, groups, file links, and layout validation
- link-aware edits and structural validation
- clear separation from project-document governance

Use `organize-project-knowledge` to decide which project document is authoritative; use this skill to express and maintain that decision correctly inside Obsidian.

## Install

```bash
git clone https://github.com/fgyg007/obsidian-tools-skill.git ~/.codex/skills/obsidian-tools
```

For Claude Code:

```bash
git clone https://github.com/fgyg007/obsidian-tools-skill.git ~/.claude/skills/obsidian-tools
```

Restart the agent or start a new session after installation.

## Use

```text
Use $obsidian-tools to turn these notes into an Obsidian project index with correct properties and wikilinks.
```

```text
Use $obsidian-tools to create a .base view for active projects and validate its filters and formulas.
```

```text
Use $obsidian-tools to build a Canvas showing the relationship between these project documents.
```

## Safety

- Read vault conventions before writing.
- Preserve unrelated properties and formatting.
- Search inbound references before renaming or moving files.
- Keep attachments with their notes when authorized.
- Do not place secrets in public or synchronized notes.

## License

[MIT](LICENSE)
