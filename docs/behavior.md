# Behavior Reference

`EditorLab` converts markdown-like triggers into styled blocks while you type.

## Supported triggers

At paragraph start:

- `# ` -> Heading 1
- `## ` -> Heading 2
- `### ` -> Heading 3
- `#### ` -> Heading 4
- `- ` -> Bullet

On a line by itself:

- `---` -> Divider

## Important editing behavior

- conversion is paragraph-local
- raw trigger text is removed after conversion
- pasted markdown-like content is normalized and restyled
- `Return` on an empty bullet exits the bullet paragraph
- `Delete` backward on an empty heading converts it back to a paragraph
- `Delete` backward on an empty bullet removes the bullet and exits to a paragraph
- `Return` on a divider inserts a paragraph after the divider
