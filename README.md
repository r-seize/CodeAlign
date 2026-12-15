# CodeAlign

Universal text alignment for VS Code - variables, operators, comments, tables and more, in any language or file format.

[![Version](https://vsmarketplacebadges.dev/version/r-seize.code-align.png)](https://marketplace.visualstudio.com/items?itemName=r-seize.code-align)
[![Installs](https://vsmarketplacebadges.dev/installs/r-seize.code-align.png)](https://marketplace.visualstudio.com/items?itemName=r-seize.code-align)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.png)](LICENSE.txt)
[![Maintained](https://img.shields.io/badge/Maintained-yes-green.png)](https://github.com/r-seize/CodeAlign)

![CodeAlign demo](https://raw.githubusercontent.com/r-seize/CodeAlign/main/images/demo.gif)

## Features

| | |
|---|---|
| **Smart auto-detect** | Picks the best separator from your configured list and aligns. No setup needed for common cases. |
| **Multi-column alignment** | Align Smart also aligns trailing inline comments to the same column in one pass - true multi-column output, not just a single separator. |
| **Align Block at Cursor** | No selection needed - detects the logical block around the cursor (object, assignment group, YAML block, table) and aligns only that. |
| **Re-align Last** | Repeats the last alignment operation (same separator, regex, or table) on a new selection. |
| **Safe mode** | Optionally refuses to push any line past a configured max length instead of applying an alignment that would. |
| **Align by regex** | Any regular expression as an alignment target - align SQL `AS`, Go channels, or any custom pattern. |
| **Sort & Align** | Sort selected lines (A–Z, Z–A, by length, by value) then align in one step. |
| **Git-diff aware** | Aligns only the groups that contain lines you've actually changed - leaves untouched code alone. |
| **Format as table** | Converts comma-, tab- or pipe-separated text into a clean Markdown table with a header separator row. |
| **Align to column** | Pad lines so a separator lands at a specific column number - great for trailing comments. |
| **Live preview** | Ghost text appears as you select lines, showing the aligned result before you commit. _(opt-in)_ |
| **Column indicator** | Status bar shows the column position of the aligned separator when the cursor is in an aligned block. |
| **Align folder** | Right-click any folder in the Explorer → **Align All Files in Folder** - recursive, with progress and cancellation. |
| **Profiles** | Named config presets switchable in one click. Auto-applied per language via `languageProfiles`. |
| **Auto-align** | Background alignment on save or while typing - opt-in, non-intrusive. |
| **Align on paste** | Automatically aligns multi-line pastes. _(opt-in)_ |
| **Inline comments** | Aligns `//`, `#`, `--`, `;` comment markers to the same column, separately from separators. |
| **Nth occurrence** | Align on the 2nd, 3rd… occurrence of a separator. |
| **Unalign** | Collapse padded spaces back to minimum - clean diffs, before re-aligning with a different separator. |
| **Preview** | Manual ghost-text preview with Apply / Cancel before touching the document. |
| **Group isolation** | Only consecutive lines at the same indent level are aligned together. Blank lines and indent changes create boundaries. |
| **Context-aware** | Separators inside strings, comments, and parentheses are ignored. Compound operators (`+=`, `-=`…) are never broken. |

## Installation

`Ctrl+Shift+X` → search **CodeAlign** → Install.

## Usage

- **With selection:** select lines → `Ctrl+Alt+A` (auto-detect) or right-click → **CodeAlign** submenu.
- **Without selection:** `Ctrl+Alt+A` aligns the entire file.
- **Folder:** right-click a folder in the Explorer → **Align All Files in Folder**.
- **Command Palette:** `Ctrl+Shift+P` → type `CodeAlign` to see all commands.

## Commands

| Command | Description |
|---|---|
| **Align Smart** | Auto-detect best separator and align |
| **Align by…** | QuickPick from your `separators` list |
| **Align by Custom Separator** | Any separator string |
| **Align by Regex** | Any regex pattern as the alignment target |
| **Align Changed Lines (Git Diff)** | Only align groups containing git-modified lines |
| **Sort & Align** | Sort lines then align (6 sort modes) |
| **Format as Table** | Convert delimited text to a Markdown table |
| **Align to Column** | Pad to a fixed column number |
| **Align Inline Comments** | Align `//`, `#`, `--`, `;` to the same column |
| **Preview Alignment** | Ghost text preview - apply or cancel |
| **Unalign** | Collapse aligned spaces back to minimum |
| **Switch Profile** | QuickPick between named config profiles |
| **Toggle Auto-Align** | Enable / disable background alignment |
| **Align All Files in Folder** | Align all files in a folder recursively |
| **Align Block at Cursor** | No selection - aligns only the logical block surrounding the cursor |
| **Re-align Last** | Repeats the last alignment with the same parameters on a new selection |

## Keyboard Shortcuts

| Windows / Linux | macOS | Command |
|---|---|---|
| `Ctrl+Alt+A` | `Cmd+Alt+A` | Align Smart |
| `Ctrl+Alt+C` | `Cmd+Alt+C` | Align Inline Comments |
| `Ctrl+Alt+U` | `Cmd+Alt+U` | Unalign |
| `Ctrl+Alt+S` | `Cmd+Alt+S` | Sort & Align |
| `Ctrl+Alt+B` | `Cmd+Alt+B` | Align Block at Cursor |
| `Ctrl+Alt+R` | `Cmd+Alt+R` | Re-align Last |

Rebind anything via `Ctrl+K Ctrl+S` → search `CodeAlign`.

## Configuration

`File > Preferences > Settings` → search `CodeAlign`, or edit `settings.json` directly.

### General

| Setting | Default | Description |
|---|---|---|
| `minimumSpacesBefore` | `1` | Spaces between content and separator |
| `minimumSpacesAfter` | `1` | Spaces after the separator |
| `separators` | `["="]` | Separator candidates for auto-detect and the **Align by…** QuickPick |
| `commentSeparators` | `["//","#","--",";"]` | Comment prefixes for inline comment alignment |
| `commentMinSpaces` | `2` | Min spaces between code and inline comment |
| `separatorOccurrence` | `1` | Which occurrence to align on (1 = first, 2 = second…) |
| `smartDetectionThreshold` | `0.5` | Fraction of lines that must have the separator for smart detection |
| `excludedLanguages` | `[]` | Language IDs where CodeAlign is disabled |
| `pasteAlign.enabled` | `false` | Auto-align multi-line pastes |
| `smartAlign.multiPass` | `false` | When enabled, `Align Smart` processes **all** separators in `separators` sequentially instead of picking only the best match - useful when your code mixes `=>` and `=` for example |
| `smartAlign.alignComments` | `false` | `Align Smart` and `Align Block at Cursor` also align trailing inline comments to the same column as a final pass - true multi-column output. **Off by default** - see warning below |
| `smartAlign.maxColumns` | `0` | Caps how many separators from `separators` are processed when `smartAlign.multiPass` is on. `0` = no limit |
| `safeMode.enabled` | `false` | With `maxLineLength` set, leaves a line unchanged instead of padding it past the limit |
| `maxLineLength` | `0` | Maximum line length CodeAlign may produce when `safeMode.enabled` is `true`. `0` = no limit |
| `livePreview.enabled` | `false` | Show aligned ghost text as you select lines |
| `columnIndicator.enabled` | `true` | Show separator column in the status bar |

**Available separators** (multi-char must come before single-char):
```
:=  =>  ->  <-  !=  ==  =  :  |  ,
```

> **Warning about `smartAlign.alignComments` and `;`**: the default `commentSeparators` list (`//`, `#`, `--`, `;`) includes `;` because it's a line-comment marker in some languages (assembly, Lisp, INI...). In C-like languages (JavaScript, TypeScript, Java, Go, C...) `;` is a statement terminator, not a comment - enabling `smartAlign.alignComments` there would align trailing semicolons as if they were comment markers, padding every statement needlessly. That's why this setting defaults to `false`. Only turn it on for a language/profile whose `commentSeparators` doesn't include a character your code also uses as punctuation.

### Auto-align

| Setting | Default | Description |
|---|---|---|
| `autoAlign.enabled` | `false` | Enable background alignment |
| `autoAlign.trigger` | `"onSave"` | `"onSave"` or `"onType"` |
| `autoAlign.debounceMs` | `400` | Keystroke delay for `onType` mode |

Auto-align uses `codealign.separators` - no separate list needed.

### Profiles & language auto-detection

Define named presets in `codealign.profiles`. Each profile overrides `separators`, `minimumSpacesBefore`, and `minimumSpacesAfter`.

Switch manually with **Switch Profile**, or automatically by language using `codealign.languageProfiles`:

```json
"codealign.profiles": {
  "Python": { "separators": ["=", ":"], "minimumSpacesBefore": 1 },
  "YAML":   { "separators": [":"],      "minimumSpacesBefore": 0 },
  "Tables": { "separators": ["|", ","] }
},
"codealign.languageProfiles": {
  "python": "Python",
  "yaml":   "YAML"
}
```

The active profile is shown in the status bar. `languageProfiles` only applies when no profile is manually set.

### Complete settings.json example

```json
{
  // -- Spacing
  "codealign.minimumSpacesBefore": 1,
  "codealign.minimumSpacesAfter":  1,

  // -- Separators (single source of truth for all alignment operations)
  "codealign.separators":              ["=>", "=", ":", "|"],
  "codealign.commentSeparators":       ["//", "#", "--", ";"],
  "codealign.commentMinSpaces":        2,
  "codealign.separatorOccurrence":     1,
  "codealign.smartDetectionThreshold": 0.5,

  // -- Paste & exclusions
  "codealign.pasteAlign.enabled":  true,
  "codealign.excludedLanguages":   [],

  // -- Auto-align (uses codealign.separators)
  "codealign.autoAlign.enabled":    true,
  "codealign.autoAlign.trigger":    "onSave",
  "codealign.autoAlign.debounceMs": 400,

  // -- UI
  "codealign.smartAlign.multiPass":       false,
  "codealign.smartAlign.alignComments":   false,
  "codealign.smartAlign.maxColumns":      0,
  "codealign.safeMode.enabled":           false,
  "codealign.maxLineLength":              0,
  "codealign.livePreview.enabled":        false,
  "codealign.columnIndicator.enabled":    true,

  // -- Profiles 
  "codealign.activeProfile": "",
  "codealign.profiles": {
    "Python":   { "separators": ["=", ":"], "minimumSpacesBefore": 1, "minimumSpacesAfter": 1 },
    "YAML":     { "separators": [":"],      "minimumSpacesBefore": 0, "minimumSpacesAfter": 1 },
    "Markdown": { "separators": ["|", ","], "minimumSpacesBefore": 1, "minimumSpacesAfter": 1 },
    "Go":       { "separators": [":=", "="] }
  },

  // -- Language auto-profile 
  "codealign.languageProfiles": {
    "python":   "Python",
    "yaml":     "YAML",
    "go":       "Go",
    "markdown": "Markdown"
  }
}
```

## Examples

### Variable assignments
```js
// Before
const name = "John";
const age = 30;
const city = "New York";

// After - Align Smart (=)
const name = "John";
const age  = 30;
const city = "New York";
```

### YAML / config
```yaml
# Before
host: localhost
port: 5432
database: mydb

# After - Align by :
host     : localhost
port     : 5432
database : mydb
```

### Sort & Align
```js
// Before (selected, Sort A→Z + align)
const zebra = 3;
const apple = 1;
const mango = 2;

// After
const apple = 1;
const mango = 2;
const zebra = 3;
```

### Format as Table
```
// Before (CSV or pipe-separated, 2+ lines selected)
Name, Age, City
Alice, 30, Paris
Bob, 25, London

// After - Format as Table
| Name  | Age | City   |
| ----- | --- | ------ |
| Alice | 30  | Paris  |
| Bob   | 25  | London |
```

### Align by Regex
```sql
-- Pattern: \s+AS\s+
SELECT user_id AS id, email_address AS email, created_at AS created
-- becomes:
SELECT user_id       AS id,
       email_address AS email,
       created_at    AS created
```

### Git-diff aware
Only the group containing your modified lines gets aligned. Code you didn't touch is not reformatted - no noisy diffs.

### Align to Column
```python
# Target column: 40
x = 1               # short var
very_long_name = 2  # long var

# After - both separators at column 40
x              = 1               # short var
very_long_name = 2               # long var
```

### Inline comments
```python
# Before
name = "John"  # user name
age = 30  # age
city = "NYC"  # location

# After - Align Inline Comments
name = "John"  # user name
age  = 30      # age
city = "NYC"   # location
```

### Unalign
Collapses aligned spaces back to the configured minimum - useful before re-aligning with a different separator or to keep diffs clean.

### Multi-column alignment
```js
// Before - cursor anywhere inside the object, no selection needed
const user = {
  name: "Alice", // string
  age: 30, // number
  email: "a@b.c", // contact
};

// After - Align Block at Cursor (or Align Smart with a selection)
const user = {
  name  : "Alice",  // string
  age   : 30,       // number
  email : "a@b.c",  // contact
};
```
Both the `:` and the `//` columns are aligned in a single pass once you enable `codealign.smartAlign.alignComments` (off by default - see the warning above about `;` in C-like languages before turning it on).

### Align Block at Cursor
No selection, no risk of reformatting the whole file: place the cursor inside a block and run `Ctrl+Alt+B`. CodeAlign expands to the nearest run of same-indent, non-blank lines - stopping at blank lines, indentation changes, and code fences - and aligns only that.

### Re-align Last
`Ctrl+Alt+R` repeats whichever alignment you last triggered (separator, regex pattern, or table) on the current selection - handy for applying the same operation to a different block without reopening a QuickPick or typing the pattern again.

## Alignment rules

- **Groups:** consecutive lines, same indentation, same separator. Blank lines and indent changes are boundaries. Minimum 2 lines to align.
- **Strings:** separators inside `'...'`, `"..."`, or `` `...` `` (template literals) are ignored.
- **Comments:** separators inside comment tails are ignored.
- **Parentheses:** `=` inside `(...)` is ignored (for-loops, default params).
- **Compound operators:** `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `~=`, `??=` are never broken.
- **Mixed indent:** tabs and spaces are normalised using the editor's `tabSize` for grouping; actual characters are preserved.
- **Code fences:** content inside ` ``` ` and `~~~` blocks is never modified - syntax is preserved as-is.
- **Markdown tables:** `Ctrl+Alt+A` on pipe-separated lines auto-formats column widths instead of aligning on `|` - even when `=` appears inside cells.

## Why doesn't Ctrl+Alt+A change anything?

CodeAlign does nothing rather than risk breaking your file's syntax when no separator is detected clearly enough above the threshold. This is intentional - a false alignment can introduce syntax errors in code files.

**What to do:**
- **Select a specific block** instead of the entire file - alignment works on targeted sections
- **Lower `codealign.smartDetectionThreshold`** (e.g. `0.2`) if your block has few lines
- **Use `Align by…`** (right-click → CodeAlign) to force a specific separator
- **Use `Format as Table`** for Markdown tables instead of `Align Smart`

## Supported languages

Works on any file VS Code can open as text. Tested with Python, JavaScript, TypeScript, Rust, Go, C, C++, Java, Lua, PHP, Ruby, Swift, Kotlin, Bash, PowerShell, SQL, HTML, CSS, SCSS, JSON, YAML, TOML, XML, Markdown, Dockerfile, `.env`, and plain text.

## Contributing

Bug reports and feature requests welcome - [github.com/r-seize/CodeAlign/issues](https://github.com/r-seize/CodeAlign/issues). Include the text you were aligning and the result you expected.