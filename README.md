# Protobuf Text Format Highlighting

Contributions welcome.

## Installation

**Recommended:** Run the following script in the Sublime Text console (``Ctrl+` ``) to install with `git clone`:

```python
import os; path=sublime.packages_path(); os.makedirs(path, exist_ok=True); window.run_command('exec', {'cmd': ['git', 'clone', 'https://github.com/babelthuap/sublime-textproto', 'Protobuf Text Format Highlighting'], 'working_dir': path})
```

**Alternative:** Download the zip file from [GitHub](https://github.com/babelthuap/sublime-textproto) and extract it into your Sublime Text `Packages` folder, renaming the extracted folder to `Protobuf Text Format Highlighting`.

Restart Sublime Text (or reload syntax) if needed.

## Supported extensions

- `.pbtxt`
- `.pbtext`
- `.textproto`
- `.txtpb`
- `.prototxt`
- `.asciipb`

Also auto-detects files whose first line contains `# proto-file:`, `# proto-message:`, `# proto-import:`, an Emacs mode line, or a Vim modeline for `textproto`, `pbtxt`, `pbtext`, or `txtpb`.

## Features

- Syntax highlighting (`source.textproto`, Sublime Text `version: 2` syntax):
  - `#` line comments and `# proto-file:`, `# proto-message:`, `# proto-import:`, `# proto-allow-unknown-fields` directives
  - Git merge conflict markers
  - Regular field names, extension names (`[pkg.ext]`), `Any` type URLs (`[type.googleapis.com/pkg.Message]`), and numeric field tags (`protoc --decode_raw`)
  - Optional `:`, `,`, and `;` separators
  - Nested messages with `{ ... }` and `< ... >`, including mismatched-delimiter highlighting
  - Repeated field lists `[ ... ]` with error highlighting for leading/trailing commas, missing separators, and nested lists
  - Double- and single-quoted strings with standard, octal, hex, `\u`, and `\U` escapes, invalid-escape detection, unclosed-string recovery, and adjacent string concatenation across lines and comments
  - Decimal, hexadecimal, octal, float (with optional `f`/`F` suffix and exponents), and special float (`inf`, `infinity`, `nan`) literals, plus invalid numeric detection
  - Booleans (`true`, `True`, `false`, `False`) and enum identifiers
- Comment toggling (`Comments.tmPreferences`)
- Code folding for `{ ... }`, `< ... >`, and `[ ... ]` (`Fold.tmPreferences`)
- Auto-indentation rules (`Indentation Rules.tmPreferences`)
- Top-level and `Any` field symbols in Goto Symbol (`Symbol List.tmPreferences`)
- Default indentation settings (`Protobuf Text Format.sublime-settings`) and completions (`Protobuf Text Format.sublime-completions`)

## Running syntax tests

Once installed in `Packages/Protobuf Text Format Highlighting`, open `tests/syntax_test_textproto.textproto` in Sublime Text 4 and run **Tools → Build** (`Ctrl+B`) to execute the built-in syntax test runner.
