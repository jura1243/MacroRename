# MacroRename — file renaming plugin for far2l

Rename files using a name template with macros: the old name, the old extension,
and a sequential number with a configurable start value.

Repository: [github.com/jura1243/MacroRename](https://github.com/jura1243/MacroRename)

Russian version: [README.ru.md](README.ru.md)

## Features

- Launch from the plugins menu: **F11 → "Rename files..."**
- Processes the **selected files** of the active panel; if nothing is selected,
  the file under the cursor
- New name template with macros:

  | Macro | Meaning |
  |---|---|
  | `[N]` | old file name **without extension** |
  | `[E]` | old file extension **without the dot** |
  | `[C]` | sequential number: start number + file position in the list (0-based) |

  Macros can also be written in lowercase (`[n]`, `[e]`, `[c]`),
  combined with any text, and used multiple times.
- The start number is set in a separate dialog field (digits only)
- The template and the start number are remembered between runs
  (`~/.config/far2l/plugins/macrorename/config.ini`); the template field has a history
- Existing files are **never overwritten**: if the target name is taken,
  the file is skipped and counted as an error
- Directories are renamed as well (for them `[E]` is the part after the last dot,
  if any); `..` and `.` are skipped
- After the operation the panel is refreshed and a summary is shown:
  how many files were renamed, how many names were unchanged, how many errors

### How names are split

- `photo.jpg` → `[N]` = `photo`, `[E]` = `jpg`
- `archive.tar.gz` → `[N]` = `archive.tar`, `[E]` = `gz`
- `Makefile` → `[N]` = `Makefile`, `[E]` = empty
- `.bashrc` → `[N]` = `.bashrc`, `[E]` = empty (a leading dot is not an extension)

## Template examples

| Template | Start number | Before | After |
|---|---|---|---|
| `photo_[C].[E]` | 1 | `img001.jpg`, `img002.jpg` | `photo_1.jpg`, `photo_2.jpg` |
| `[N]_copy.[E]` | — | `report.pdf` | `report_copy.pdf` |
| `[C].[E]` | 100 | `a.txt`, `b.txt` | `100.txt`, `101.txt` |
| `[N] ([C]).[E]` | 5 | `song.mp3` | `song (5).mp3` |
| `prefix_[N].[E]` | — | `doc.odt` | `prefix_doc.odt` |

If the template does not contain `[C]`, the number does no harm: it is simply not used.
The template `[N].[E]` leaves names unchanged (such files are counted as "unchanged").

## Localization

The plugin interface is translated into English and Russian. Translation files
live in `configs/plug/` and are copied next to the plugin module at build time
(`Plugins/MacroRename/plug/`):

| File | Language |
|---|---|
| `MacroRenameEng.lng` | English (fallback if the far2l language is not supported) |
| `MacroRenameRus.lng` | Russian |

The language is selected automatically based on the current far2l interface language
(F9 → Options → Languages). Strings in `.lng` follow the order of the `M*`
enumeration in `src/MacroRename.cpp` — when adding new strings, the order must match
in both files and in the enumeration.

**Help (F1):** press **F1** in the plugin dialog — the built-in far2l help opens
with a description of the macros and the workflow. Help files:
`configs/plug/MacroRenameEng.hlf` and `configs/plug/MacroRenameRus.hlf`
(topic `Contents`, the language is selected based on the far2l help language).

## Building

From the root of the far2l repository:

```bash
cmake -B _build -DCMAKE_BUILD_TYPE=Release
cmake --build _build --target MacroRename
```

If the build directory is already configured (like `_build` in this repository),
the second command alone is enough.

Build result:

```
_build/install/Plugins/MacroRename/plug/MacroRename.far-plug-wide
```

To disable the plugin at build time: `-DMACRORENAME=no`.

## Installation and launching

far2l looks for plugins **relative to its own location**:
the `Plugins` directory next to far2l is scanned recursively (files `*.far-plug-*`).

### Option 1: run the built far2l (the easiest way)

The build already puts the plugin where it belongs:

```bash
cd /path/to/far2l/_build/install
./far2l
```

Then **F11 → "Rename files..."**.

### Option 2: install into an existing far2l

```bash
# system-wide installation (requires root)
sudo cp -r _build/install/Plugins/MacroRename /usr/lib/far2l/Plugins/

# or a portable build
cp -r _build/install/Plugins/MacroRename /path/to/far2l/Plugins/
```

Restart far2l — plugins are loaded at startup.

### Option 3: personal plugins directory (no root required)

In far2l: **F9 → Options → Plugins manager settings →
"Path for personal plugins:"** — specify a directory, e.g.
`~/.config/far2l/Plugins`, and copy `MacroRename` there:

```bash
mkdir -p ~/.config/far2l/Plugins
cp -r _build/install/Plugins/MacroRename ~/.config/far2l/Plugins/
```

The same without the dialog, via a startup switch:

```bash
far2l -set:System.PersonalPluginsPath=$HOME/.config/far2l/Plugins
```

## Usage

1. Open a directory with files in far2l.
2. Select the files to rename (Insert / Ctrl+T, etc.).
   Without a selection, only the file under the cursor is processed.
3. **F11 → "Rename files..."**
4. In the dialog:
   - **New name template** — e.g. `photo_[C].[E]`
     (Up/Down arrows — template history);
   - **Start number** — the number to start counting from (default 1);
   - the **"Rename"** button (Enter) — perform the renaming, **"Cancel"** (Esc) — exit.
5. A summary message appears and the panel is refreshed.

The numbering order is the order of files in the panel (respecting the current sorting).
File number = start number + its position in the list, starting from 0.

### Limitations

- The plugin works only with a file panel (not with a plugin panel or the tree).
- The new name must not contain `/`; empty names, `.` and `..` are rejected.
- Taken names are not overwritten — such files are skipped with an error.
- Files are renamed within the same directory; moving to another directory is not supported.

## Internals

A single file `src/MacroRename.cpp`, four far2l API exports:

| Export | Purpose |
|---|---|
| `SetStartupInfoW` | stores `PluginStartupInfo`/`FSF`, reads settings from the ini |
| `GetPluginInfoW` | the F11 menu item "Rename files..." |
| `OpenPluginW` | the template dialog, renaming, panel refresh |
| `GetMinFarVersionW` | the minimum far2l version |

Renaming is performed by `MoveFile` (WinPort): the function fails
if the target name already exists, so data loss is impossible.
The file list is obtained via `FCTL_GETSELECTEDPANELITEM`
(or `FCTL_GETCURRENTPANELITEM` without a selection), the directory via `FCTL_GETPANELDIR`,
and the panel is refreshed with `FCTL_UPDATEPANEL` + `FCTL_REDRAWPANEL`.
