# Gem IDE

![Gem IDE banner](gem_banner.svg)

A lightweight PyQt6 IDE for Ruby, built on the Base IDE skeleton.

## Features
- Top menu bar (File, Edit, View, Theme, Help)
- Toolbar
- Left file browser with bookmarks (shown by folder name, not full path; right-click to remove) and a right-click New File/New Folder/Rename/Delete menu on the tree
- Tabbed editor area with line numbers, current-line highlight, and Ruby syntax highlighting
- Full Edit menu: Undo, Redo, Cut, Copy, Paste, Find/Replace (Ctrl+F), Indent/Dedent Selection,
  Comment Selection, and Preferences (Ctrl+,) for editor, console, and theme settings
- Console/terminal panel that runs scripts with the system `ruby` interpreter, with an input
  line wired to the running process's stdin
- Status bar with cursor position
- Generic open/save workflow with error dialogs on failure
- Documentation pane (View → Toggle Documentation) for reference docs staged in `docs/`, and 16 built-in themes (Theme menu or Preferences → Theme)
- Window size, splitter layout, and theme persisted across restarts

## Requirements
A `ruby` interpreter must be on `PATH` (e.g. `sudo apt install ruby`).

## Run
```bash
cd "/home/chuck/Dropbox/Programming/Languages_and_Code/Programming_Projects/Programming_Tools/IDES/IDE_Suite 2/GEM"
./run.sh
```
`run.sh` creates `venv/` and installs requirements automatically (via
`setup.sh`) on first run, then launches the app. Run `./setup.sh` directly
if you just want to (re)provision the environment without launching.

## Build a standalone binary
```bash
source venv/bin/activate
python build.py
```
Produces a self-contained app in `dist/GEM/` via PyInstaller (see `build.py`
and the generated `GEM.spec`).

## Ruby support
Ruby-specific behavior lives in `app/ruby_language.py`'s `RubyLanguageProvider`:
- `create_highlighter` — regex-rule highlighter for keywords, builtins, strings,
  numbers, symbols (`:sym`), and instance/class/global variables (`@`, `@@`, `$`).
- `run` — writes the editor's contents to a temp `.rb` file and runs it with
  `ruby` via `QProcess`, streaming stdout/stderr to the console as they arrive.
- `handle_input` — forwards text typed into the console's input line to the
  running process's stdin, so `gets` works interactively.

## Documentation pane
A tabbed, "DOCUMENTATION"-labeled reader sits at the far right of the
window, always full height, independently resizable, toggled from
**View → Toggle Documentation**. It loads every plain text, Markdown, or
HTML file already staged in `docs/` automatically the first time it's
shown, so there's nothing to hunt for; double-clicking a specific one in
the file browser opens (or focuses) just that tab instead of an editor
tab. If `docs/` is empty, a dialog says so instead of opening a blank
panel.

## Themes
Themes are JSON files in `themes/`, picked from the Theme menu or Edit →
Preferences → Theme. Drop your own `<name>.json` into
`~/.config/gem_ide/themes/` to add a custom one — any color field you
don't specify falls back to the Dark theme's value.

## License
MIT — see [LICENSE](LICENSE).
