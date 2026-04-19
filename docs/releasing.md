# Release Guide

Before publishing a public package release:

1. confirm package tests pass
2. confirm the GitHub Actions workflow passes
3. review public API changes
4. update README and docs if behavior changed
5. tag a semantic version

## Recommended first release

Use `0.1.0` for the first public package release while the API is still expected to evolve.

## Tagging

```bash
git tag 0.1.0
git push origin 0.1.0
```

Consumers can then install:

```swift
.package(url: "https://github.com/Shubhdeepdsa/EditorLab.git", from: "0.1.0")
```
