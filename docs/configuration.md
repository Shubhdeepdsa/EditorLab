# Configuration Guide

`EditorLab` exposes one root configuration type:

```swift
let configuration = MarkdownEditorConfiguration(
    theme: .init(),
    behavior: .init()
)
```

## Theme

`MarkdownEditorTheme` controls the inner editor appearance:

- body text style
- heading text styles
- bullet text style
- editor background color
- content inset
- bullet indentation
- divider color, thickness, and spacing

Text styles are built with `MarkdownEditorTextStyle`.

## Behavior

`MarkdownEditorBehavior` controls which live editor transforms are active:

- `enabledHeadingLevels`
- `enablesBullets`
- `enablesDividers`
- `exitsBulletOnReturnWhenEmpty`
- `convertsEmptyHeadingOnDeleteBackward`

## Styling boundary

Keep these inside `EditorLab` configuration:

- typography
- text colors
- editor background color
- paragraph spacing
- bullet alignment
- divider styling

Keep these in the host app:

- gradients
- textures
- cards
- shadows
- full-window presentation
