# Installation

`EditorLab` is a macOS-only Swift package built on AppKit.

## Add from GitHub

In Xcode:

1. Open your app project.
2. Choose `File` -> `Add Package Dependencies...`
3. Paste `https://github.com/Shubhdeepdsa/EditorLab`
4. Choose a version rule
5. Add the `EditorLab` product to your app target

## Add as a local package

If you have `EditorLab` on disk:

1. Open your app project.
2. Choose `File` -> `Add Package Dependencies...`
3. Click `Add Local...`
4. Select the `EditorLab` repository root
5. Add the `EditorLab` product to your app target

## Package.swift integration

```swift
dependencies: [
    .package(url: "https://github.com/Shubhdeepdsa/EditorLab.git", from: "0.1.0")
]
```

Then:

```swift
.target(
    name: "YourApp",
    dependencies: [
        .product(name: "EditorLab", package: "EditorLab")
    ]
)
```
