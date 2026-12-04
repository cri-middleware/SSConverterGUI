# ▶️ Usage

This page walks through a conversion from start to finish. If you have not installed the
application yet, see [Installation](install.md).

## Converting a project

1. Launch the application.
2. Drag and drop a `.sspj` file, or a folder containing `.sspj` files, into the
   **"📥 Target .sspj File or Folder"** area, or choose one with **"File..."** or **"Folder..."**.
   One item per drop: the outlined box tells you where the drop will land, and anything past the
   first is reported and ignored.
3. *(Optional)* Choose where the output goes in the **"📤 Output"** row. Left alone, it is a
   folder named after the project, next to its `.sspj` — see [Where the output goes](#where-the-output-goes).
4. *(Optional)* Check **"Embedded Assets"** to put the images and sounds inside the `.ssab`. Not
   every player loads an embedded build — check yours in
   [Reference and embedded](https://cri-middleware.github.io/SpriteStudio-Docs/overview/conversion/#reference-and-embedded)
   first.
5. Click **"⚡ Convert"**.
6. When the run finishes, **"📂 Reveal Output"** appears beside the button if anything converted,
   and opens the output — see [When the run ends](#when-the-run-ends).

Copy the output folder to where your player loads assets from; each player's Quick Start shows where
— start from [Choose Your Platform](https://cri-middleware.github.io/SpriteStudio-Docs/overview/choose-your-platform/).

## Where the output goes

The **"📤 Output"** row shows where the output will go.

- **Left alone**, it is a `<name>/` folder next to the `.sspj`, or `<name>_emb/` with
  **Embedded Assets** checked, so an embedded build never overwrites a plain one.
- **A folder you choose**, with **"Change..."** or by dropping a folder onto the row, stays for the
  next project you select. Set it once and convert several in turn. **"Reset"**, which appears once
  you have chosen one, goes back to the default.
- **A chosen folder takes the files directly**, with no `<name>/` folder of their own. A file
  already there under the same name is overwritten: an embedded build of the same project, or an
  image, sound or animation pack of the same name from another project.
- **A batch** writes each project next to its own `.sspj`, so there is no single folder to name.
  Selecting a folder in step 2 resets the row and switches it off.

## When the run ends

While it runs, a bar counts the projects off — `12 / 50` — over the log of what each one is doing.

- **A clean run** closes the dialog. The badge beside the button says `Success`, and
  **"📂 Reveal Output"** appears next to it.
- **A run with something to read** keeps the dialog open as the **result**: a project failed, a scan
  stopped early, or the run could not start. The headline says what happened. Every project that
  failed is listed with its full path and the converter's reason, and a scan that stopped early is
  listed as a warning.
- **"Copy"** puts the result on the clipboard as text, with the versions, to paste into a bug report
  or an AI assistant. **"Close"** or Esc closes the result; the badge and the button beside it stay
  until you select another input.

**"📂 Reveal Output"** opens the folder the converter wrote to: for one project that folder, for a
batch the folder you selected, since a batch spreads its output through it.

When a failure's reason names an image or sound file, see
[Images and sounds stay inside the project folder](limitations.md#images-and-sounds-stay-inside-the-project-folder).

## Stopping a run

**"Stop / Cancel"** ends the run at the file in flight and closes the dialog without a result. Esc
does not stop a run.

- **The badge says how far the run got**, as in `Cancelled (29 / 50)`.
- **What finished before the stop is kept.** If anything converted, **"📂 Reveal Output"** opens it
  and the run goes into the history.
- **The file in flight may be only partly written.** The converter creates its folder, writes the
  binaries and then copies the images and sounds, and a stop can land between any two. Convert that
  project again before using its folder.

Closing the window or quitting during a run ends it at once. That can also cut short a file being
written, even one left by an earlier conversion, so convert that project again in that case too.

## Batch conversion

Selecting a folder in step 2 converts every `.sspj` file under it in one run.

- **One failure does not stop the batch.** Each `.sspj` converts on its own, and the run goes on to
  the next one. A project that fails is reported with its **full path**, since projects in
  different folders can share a name.
- **The badge counts both** at the end, as in `3 ok / 1 failed`.
- **The search for `.sspj` files has a limit**, and passes over some folders without a message. A
  project missing from a batch is most likely one of those — see
  [Batch conversion stops at a budget](limitations.md#batch-conversion-stops-at-a-budget).

## Conversion history

The history keeps **one entry** for each thing you converted: a `.sspj` for a single conversion,
the folder for a batch. Converting the same one again replaces its entry with that run's settings
and moves it to the top. An entry's **⚡ Convert** repeats it with those settings, without selecting
the input and output again — the way to convert a project again after editing it in SpriteStudio.
The line under the path says what those settings were and when it last ran. **Clear History**
removes every entry after asking, and a cleared history cannot be brought back.

## Keyboard

| Keys (Windows / macOS) | Does |
|---|---|
| `Ctrl+O` / `⌘O` | Choose a `.sspj`, like **File...** |
| `Ctrl+Shift+O` / `⇧⌘O` | Choose a folder, like **Folder...** |
| `Ctrl+Enter` / `⌘Enter` | Convert |

Once an input is chosen, focus moves to **Convert**, so Enter starts the run. While a run is going,
the progress dialog holds the keyboard: Tab stays inside it, and Esc does not stop the run — use
**Stop / Cancel**. Once the result is showing, Esc closes it like **Close** does.

## Appearance

The button at the top right sets the theme. By default the application follows the system's light
or dark setting. Each click steps to light, then dark, then back to following the system, and the
icon shows which is in effect: 🖥️ system, ☀️ light, 🌙 dark. The choice is remembered.
