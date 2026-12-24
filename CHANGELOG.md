# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [7.0.0] - 2026-12-24

Built on [SpriteStudio-SDK v7.0.0](https://github.com/cri-middleware/SpriteStudio-SDK/releases/tag/v7.0.0).

### Changed
- **Conversion**: Two kinds of project now fail to convert, with an error naming the parts: one that uses the per-part Inheritance Settings SpriteStudio 6 deprecated, and one with a text part set as a mask. Both used to convert and then draw differently from SpriteStudio. The error says what to change in SpriteStudio.
- **Dependencies**: FlatBuffers 26.12.11.

## [7.0.0-beta.2] - 2026-12-04

### Changed
- **Distribution**: Each release archive names its OS as well as its architecture: `SSConverterGUI_<version>_macos-universal.tar.gz`, `SSConverterGUI_<version>_windows-x86_64.zip` and `SSConverterGUI_<version>_windows-arm64.zip`.
- **Dependencies**: Tauri 2.13.
- **Documentation**: Usage keeps the conversion to six short steps, with sections on where the output goes, what the end of a run shows and what stopping one leaves. Limitations gives images and sounds outside the project folder a section of their own, and the home page points to SpriteStudio's sample data.

## [7.0.0-beta.1] - 2026-11-18

### Added
- **Initial Public Release**: Cross-platform GUI application (Tauri v2) for converting SpriteStudio projects (`.sspj`) to `.ssab` (animations) and `.ssqb` (sequences) binaries.
- **Conversion**: Single-file and batch (folder) conversion with drag & drop, an asset-embedding option, conversion history, and real-time logs.
- **Progress and results**: A bar counting a batch's projects off, a result dialog listing every failed project with its full path and the converter's reason, and **Reveal Output** to open what was written. Stopping a batch keeps the projects that finished before the stop.
- **Everyday use**: Keyboard shortcuts for choosing a file or folder and for converting; a light / dark / follow-the-system theme; the app, converter and `.ssab` / `.ssqb` schema versions in the footer, copyable for a bug report.
- **Distribution**: Portable builds — Windows `.zip` (portable exe, x86_64 and arm64) and macOS universal `.tar.gz` (signed & notarized).
- **Documentation**: Bilingual (EN/JA) README and documentation site.

[7.0.0]: https://github.com/cri-middleware/SSConverterGUI/releases/tag/v7.0.0
[7.0.0-beta.2]: https://github.com/cri-middleware/SSConverterGUI/releases/tag/v7.0.0-beta.2
[7.0.0-beta.1]: https://github.com/cri-middleware/SSConverterGUI/releases/tag/v7.0.0-beta.1
