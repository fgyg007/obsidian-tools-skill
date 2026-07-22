# Obsidian Canvas

Use this reference when creating or editing `.canvas` files.

## Minimal structure

```json
{
  "nodes": [
    {
      "id": "0123456789abcdef",
      "type": "text",
      "x": 0,
      "y": 0,
      "width": 320,
      "height": 160,
      "text": "# Topic"
    },
    {
      "id": "fedcba9876543210",
      "type": "file",
      "x": 440,
      "y": 0,
      "width": 320,
      "height": 200,
      "file": "Notes/Detail.md"
    }
  ],
  "edges": [
    {
      "id": "0011223344556677",
      "fromNode": "0123456789abcdef",
      "fromSide": "right",
      "toNode": "fedcba9876543210",
      "toSide": "left",
      "toEnd": "arrow"
    }
  ]
}
```

## Rules

- Write valid JSON with top-level `nodes` and `edges` arrays.
- Give every node and edge a unique lowercase hexadecimal ID, preferably 16 characters.
- Use node types deliberately: `text`, `file`, `link`, and `group`.
- File node paths are vault-relative. Use `subpath` for a heading or block target when needed.
- Give every node numeric `x`, `y`, `width`, and `height` values.
- Keep group nodes behind and large enough to contain their intended children.
- Connect edges only to existing node IDs. Use side fields and arrow ends consistently.
- Lay out the canvas with readable spacing and a clear direction instead of stacking nodes at the same coordinates.

## Validation

- Parse the file as JSON.
- Check ID uniqueness.
- Check edge endpoints against the node ID set.
- Check file nodes against existing vault-relative files.
- Detect exact coordinate overlap and obviously undersized groups.
- If Obsidian is available, open the Canvas and inspect labels, clipping, grouping, and routing visually.

