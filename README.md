# Pseudocode Studio (CAIE)

A self-contained, offline pseudocode editor and interpreter for the **Cambridge International AS & A Level Computer Science (9618)** syllabus. Everything lives in a single HTML file — just open it in a browser, no installation, server, or internet connection required.

Created by **AI and Avik**.

## Features

- **CAIE 9618 pseudocode editor** — syntax highlighting built specifically for the syllabus, with bundled CodeMirror and Hack font for reliable offline use.
- **Smart typing** — keyword auto-capitalization, autocomplete for keywords, types, built-ins **and the variable names already used in your file**, auto-indent, and a one-click **Format** action.
- **Instant execution** — run pseudocode and see output in the **Console**, execution steps in the **Trace** table, the parsed syntax tree in the **AST** viewer, and positioned diagnostics in **Errors**.
- **Execution modes** — run manually with **Run**, automatically as you type (**Live**), when the editor loses focus (**On Blur**), or from the Run button (**Run on Click**).
- **Interactive console input** — programs that read input prompt you inline at the bottom of the console.
- **Folder browser** — **Open** lets you pick a folder, browse its subfolders right inside the app, and open any `.pseudo` file with a click (other file types are ignored), or use **Open File…** to pick a single `.pseudo` file directly. The last folder is remembered where the browser supports it; you can still paste pseudocode or drag a file onto the page instead.
- **Multiple files & templates** — open and save `.pseudo` programs, keep several tabs open, and start from built-in examples (Hello World, Loops, Arrays, Procedures & Functions, Records, OOP, Enums & Pointers, File Handling, CASE, Input/Output, Blank).
- **Code snippets** — a library of reusable pseudocode patterns you can insert at the cursor.
- **Built-in reference panel** — browse CAIE keywords, data types, and built-in functions without leaving the editor.
- **Themes & fonts** — light and dark mode, eight syntax colour schemes (GitHub, Dracula, Nord, Monokai, Solarized, Gruvbox, Tokyo Night, One Dark), seven editor fonts, and independent editor/console font sizes. All preferences are remembered across sessions.

## Quick Start

1. Open `PseudocodeStudio(CAIE).html` in a modern browser (Chrome, Firefox, Edge, Safari).
2. Edit the sample program in the **Welcome.pseudo** tab, or create a new file from the header.
3. Press **Run** (or `Ctrl+Enter`) to execute it and check the Console, Trace, AST, and Errors tabs.

To share the app, simply copy the single HTML file.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+Enter` | Run program |
| `Ctrl+S` | Save current file |
| `Ctrl+B` | Collapse / expand sidebar |
| `Ctrl+Space` | Show autocomplete suggestions |
| `Ctrl+ +` / `Ctrl+ -` | Increase / decrease editor font size |
| `Ctrl+Alt+ +` / `Ctrl+Alt+ -` | Increase / decrease console font size |
| `F11` | Toggle fullscreen |
| `Esc` | Dismiss popups / close modal |

## File Format

Programs are saved as plain-text `.pseudo` files. Multiple tabs are kept in memory while the app is open.

## Tech Notes

- Single-file HTML with embedded CSS and JavaScript; no build step and no runtime dependencies.
- Editor powered by an embedded copy of CodeMirror 5.65.16 (MIT License).
- Hack font is embedded for offline use; other fonts fall back gracefully when unavailable.
- Preferences (font, sizes, theme, colour scheme) are stored in `localStorage`.

## Notes

- Supports CAIE 9618 pseudocode conventions only.
- Built as a study and practice tool; always cross-check behaviour against the official CAIE pseudocode guide.

## Credits

Created by **AI and Avik**.
