# Pseudocode Studio (CAIE)

A self-contained, offline pseudocode editor and interpreter for the **Cambridge International AS & A Level Computer Science (9618)** syllabus. Everything lives in a single HTML file — just open it in a browser, no installation, server, or internet connection required.

Created by **AI and Avik**.

## What's New in This Edition

- **Prev button in the debugger** — step backward one executed statement, not just forward. Rewinding restores the highlighted line, the **Vars** pane, and the **Console** output to match that exact point in the run, and you can then **Step** or **Continue** forward again from there.
- **Short-circuit AND / OR** — logical operators now evaluate lazily. In `A AND B`, `B` is not evaluated if `A` is false; in `A OR B`, `B` is not evaluated if `A` is true. Bounds guards such as `comp >= lowerbound AND numList[comp] > key` are now safe and behave as expected.
- **Deterministic rewind** — `RAND` results are recorded so replay produces the same values, and `INPUT` values are remembered for steps already passed. After stepping back, inputs that occur only later in the program will be requested again.

## Features

- **CAIE 9618 pseudocode editor** — syntax highlighting built specifically for the syllabus, with bundled CodeMirror and Hack font for reliable offline use.
- **Smart typing** — keyword auto-capitalization, autocomplete for keywords, types, built-ins **and the variable names already used in your file**, auto-indent, and a one-click **Format** action.
- **Instant execution** — run pseudocode and see output in the **Console**, execution steps in the **Trace** table, the parsed syntax tree in the **AST** viewer, and positioned diagnostics in **Errors**.
- **Debugger** — click line numbers to toggle breakpoints, start **Debug** to pause before the first statement, then **Step** one statement at a time, **Continue** to the next breakpoint, or **Prev** to step back one statement. The current line is highlighted in the editor, the **Vars** tab shows local and global variables (with types and values) at each pause, and **Stop** ends the session cleanly.
- **Execution modes** — run manually with **Run**, automatically as you type (**Live**), when the editor loses focus (**On Blur**), or from the Run button (**Run on Click**).
- **Interactive console input** — programs that read input prompt you inline at the bottom of the console.
- **Open `.pseudo` files** — **Open** launches a file picker that loads any `.pseudo` file into a new tab (other file types are rejected with a warning). You can also drag a `.pseudo` or `.txt` file onto the page.
- **Multiple files & templates** — open and save `.pseudo` programs, keep several tabs open, and start from built-in examples (Hello World, Loops, Arrays, Procedures & Functions, Records, OOP, Enums & Pointers, File Handling, CASE, Input/Output, Blank).
- **Code snippets** — a library of reusable pseudocode patterns you can insert at the cursor.
- **Built-in reference panel** — browse CAIE keywords, data types, and built-in functions without leaving the editor.
- **Themes & fonts** — light and dark mode, eight syntax colour schemes (GitHub, Dracula, Nord, Monokai, Solarized, Gruvbox, Tokyo Night, One Dark), seven editor fonts, and independent editor/console font sizes. All preferences are remembered across sessions.

## Quick Start

1. Open `PseudocodeStudio(CAIE).html` in a modern browser (Chrome, Firefox, Edge, Safari).
2. Edit the sample program in the **Welcome.pseudo** tab, or create a new file from the header.
3. Press **Run** (or `Ctrl+Enter`) to execute it and check the Console, Trace, AST, and Errors tabs.
4. To debug, click a line number in the gutter to set a breakpoint, press **Debug**, then use **Step**, **Continue**, and **Prev** while inspecting live values in the **Vars** tab.

To share the app, simply copy the single HTML file.

## Debugging Tips

- **Step** executes the next statement and pauses again.
- **Continue** runs until the next breakpoint or the end of the program.
- **Prev** rewinds one executed statement and restores the variables and console output to what they were at that point.
- Rewinding works by replaying the program from the start up to the target statement, so long-running programs may take a moment to rewind. Editing is locked while debugging so replay stays consistent.
- If the program uses `INPUT`, any input already consumed before the rewind point is restored automatically; inputs needed after that point will prompt again when you step or continue forward.
- `RAND` is replayed deterministically, so going back and continuing reproduces the earlier random value until you pass the point where it was generated.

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
- Debugger reverse-stepping uses snapshot replay from the start of the program with recorded `INPUT` and `RAND` values; no external tools or dependencies are required.

## Notes

- Supports CAIE 9618 pseudocode conventions only.
- Short-circuit evaluation is enabled for both `AND` and `OR`, matching standard boolean logic and making guarded array conditions safe.
- Built as a study and practice tool; always cross-check behaviour against the official CAIE pseudocode guide.

## Credits

Created by **AI and Avik**.
