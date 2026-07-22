# Obsidian Bases

Use this reference when creating or editing `.base` files.

## Minimal structure

```yaml
filters:
  and:
    - 'file.inFolder("10-项目")'
    - 'status != "archived"'

formulas:
  age_days: '(today() - file.ctime).days'

properties:
  file.name:
    displayName: "名称"
  formula.age_days:
    displayName: "存续天数"

views:
  - type: table
    name: "当前项目"
    order:
      - file.name
      - status
      - formula.age_days
```

## Rules

- Write valid YAML with the `.base` extension.
- Use global `filters` for every view and per-view `filters` only for view-specific narrowing.
- Supported view types commonly include `table`, `cards`, `list`, and `map`; preserve types already used by the vault.
- Address note properties directly, file metadata as `file.name`, `file.path`, `file.folder`, `file.ctime`, `file.mtime`, `file.tags`, or related `file.*` values, and formulas as `formula.name`.
- Use recursive `and`, `or`, and `not` filter objects for compound logic.
- Treat date subtraction as a duration; access `.days`, `.hours`, or another numeric field before rounding.
- Keep formula names stable when views reference them.
- Prefer a small number of useful views over multiple near-duplicates.

## Validation

- Parse the file as YAML.
- Confirm every ordered or grouped property exists in note properties, `file.*`, or `formula.*`.
- Confirm formula names are unique and every referenced formula is defined.
- Confirm folder and tag filters match the actual vault conventions.
- If Obsidian is available, open every view and confirm filters, grouping, summaries, and formulas render without errors.

