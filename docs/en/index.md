# 🖥️ SSConverter GUI

A cross-platform **desktop application** for converting SpriteStudio project files (`.sspj`) into
the binaries a player loads — `.ssab` for animations and `.ssqb` for sequences. No command-line
knowledge is required.

## ✨ Features

- **The same conversion every player runs.** A window around the SDK's `ssconverter` — the
  conversion `ssconverter-cli` and the players' own importers run — so the `.ssab` and `.ssqb` it
  writes load in every official player ([What it is](limitations.md#what-it-is)).
- **A file or a whole folder, by drag and drop.** Drop a `.sspj`, or a folder to convert every
  project under it in one run, with no command line. A project that fails is listed with its full
  path and the converter's reason, and never discards the rest of the batch
  ([Batch conversion](usage.md#batch-conversion)).
- **Output folder and asset packaging of your choice.** Embedded (a single self-contained file)
  or reference (images and sounds left beside it, replaceable and shared between packs), written
  either to `<name>/` (`<name>_emb/` for embedded) next to the `.sspj` or to a folder you choose and
  keep for the next project ([Where the output goes](usage.md#where-the-output-goes)).
- **A run you can watch and stop.** A bar counts the projects off over the converter's log, and
  **Stop / Cancel** ends the run at the file in flight, keeping what finished. **Copy** puts the
  result — failures, warnings and versions — on the clipboard for a bug report or an AI assistant
  ([When the run ends](usage.md#when-the-run-ends), [Stopping a run](usage.md#stopping-a-run)).
- **Re-run from history.** Each project or folder is kept with the settings it last ran with, so
  converting it again after editing needs nothing chosen again
  ([Conversion history](usage.md#conversion-history)).

> [!TIP] No `.sspj` of your own yet?
>
> SpriteStudio's [official sample data](https://www.webtech.co.jp/help/ja/spritestudio7/download/sample/)
> works as-is — the page is in Japanese, the downloads are not.
> [Ringo](https://www.webtech.co.jp/help/ja/spritestudio7/download/sample/#ringo) is a good character
> to start with. To make your own, you use SpriteStudio itself — see
> [its site](https://www.webtech.co.jp/eng/spritestudio/).

## Which converter should I use?

These all wrap the SDK's `ssconverter` and write the same `.ssab` and `.ssqb`. Pick the one that
fits your workflow:

| Tool | Use it when |
|---|---|
| **SSConverter GUI** (this app) | You want drag & drop, folder-wide batch conversion, and no command line. |
| [`ssconverter-cli`](https://github.com/cri-middleware/SpriteStudio-SDK/tree/HEAD/cli) | You want to script conversions or run them in CI. |
| [`ssconverter-web`](https://cri-middleware.github.io/SSPlayerForWeb/ssconverter/) | You want a one-off conversion in the browser with nothing to install. |

## Next steps

- [Installation](install.md) — download and launch the application.
- [Usage](usage.md) — convert your first `.sspj` file.
- [Choose Your Platform](https://cri-middleware.github.io/SpriteStudio-Docs/overview/choose-your-platform/)
  — your player's Quick Start shows where it loads the output from.
- [Limitations & Scope](limitations.md) — what it converts, and what it leaves to the players.
- [Development](development.md) — build the application from source.

## Related links

- [SpriteStudio Docs](https://cri-middleware.github.io/SpriteStudio-Docs/) — the documentation
  portal for the SDK and its official players, with a
  [glossary](https://cri-middleware.github.io/SpriteStudio-Docs/sdk/glossary/#-authoring---spritestudio-side) of SpriteStudio's terms
  and [how to hand these docs to an AI assistant](https://cri-middleware.github.io/SpriteStudio-Docs/ai/docs/).
- [SpriteStudio-SDK](https://github.com/cri-middleware/SpriteStudio-SDK) — the SDK itself,
  providing the `ssconverter` crate this application wraps.
