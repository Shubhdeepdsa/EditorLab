# EditorLab

`EditorLab` is a native macOS WYSIWYG markdown-trigger editor built on AppKit.

It is designed for apps that want Typora-style live block conversion without embedding a web editor. The package wraps an `NSTextView` editing engine and exposes a small SwiftUI-first API for host apps.

## Status

`EditorLab` is an early-stage Swift package focused on one thing: native macOS editor behavior.

It is not:

- a note-taking app
- a markdown serializer
- a collaboration framework
- an iOS editor package

## Features

- Native macOS editor built on `NSTextView`
- SwiftUI embedding API
- Live markdown-like trigger conversion
- Attributed text state surface
- Configurable typography, spacing, colors, bullets, and divider appearance
- Paste normalization so pasted markdown-like content is restyled into the editor’s visual system
- Package tests for normalization, selection math, and AppKit integration behavior

## Supported Triggers

- `# ` at the start of a line -> Heading 1
- `## ` at the start of a line -> Heading 2
- `### ` at the start of a line -> Heading 3
- `#### ` at the start of a line -> Heading 4
- `- ` at the start of a line -> Bullet item
- `---` on a line by itself -> Divider

## Installation

### Swift Package dependency

```swift
dependencies: [
    .package(url: "https://github.com/Shubhdeepdsa/EditorLab.git", from: "0.1.0")
]
```

Then add the product to your target:

```swift
.target(
    name: "YourApp",
    dependencies: [
        .product(name: "EditorLab", package: "EditorLab")
    ]
)
```

### Local package in Xcode

1. Open your app project in Xcode.
2. Choose `File` -> `Add Package Dependencies...`
3. Click `Add Local...`
4. Select this `EditorLab` repository root
5. Add the `EditorLab` product to your app target

## Quick Start

```swift
import EditorLab
import SwiftUI

struct ContentView: View {
    @StateObject private var editorState = MarkdownEditorState(
        text: """
        # Title

        - First item
        - Second item
        """
    )

    var body: some View {
        MarkdownEditorView(
            state: editorState,
            configuration: .default
        )
    }
}
```

## Public API

The current public API is intentionally small:

- `MarkdownEditorView`
- `MarkdownEditorState`
- `MarkdownEditorConfiguration`

## Configuration

`MarkdownEditorConfiguration` is split into:

- `MarkdownEditorTheme`
- `MarkdownEditorBehavior`

Theme configuration supports:

- body text font and color
- heading fonts and sizes
- bullet font and spacing
- editor background color
- content inset
- bullet indentation
- divider color, thickness, and spacing

Behavior configuration supports:

- `enabledHeadingLevels`
- `enablesBullets`
- `enablesDividers`
- `exitsBulletOnReturnWhenEmpty`
- `convertsEmptyHeadingOnDeleteBackward`

## Project Layout

```text
Package.swift
Sources/
Tests/
README.md
LICENSE
.github/workflows/
```

## Validation

The package test command is:

```bash
env DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer CLANG_MODULE_CACHE_PATH=/tmp/editorlab-clang-cache SWIFTPM_ENABLE_CLANG_MODULE_CACHE=1 xcrun swift test
```

## Documentation

- [Installation guide](docs/installation.md)
- [Configuration guide](docs/configuration.md)
- [Behavior reference](docs/behavior.md)
- [Release guide](docs/releasing.md)

## License

MIT. See [LICENSE](LICENSE).
