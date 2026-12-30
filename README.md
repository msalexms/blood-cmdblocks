<p align="center"><img src=".github/header.svg" alt="blood-cmdblocks: Space and colour around what commands print" width="100%"></p>

# blood-cmdblocks

[![CI](https://github.com/msalexms/blood-cmdblocks/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-cmdblocks/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-cmdblocks?color=d3202f)](https://github.com/msalexms/blood-cmdblocks/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-cmdblocks.svg)](https://bloodpkg.org/pkg/msalexms/blood-cmdblocks/)

**Tells commands from their output in the lines of a terminal, to leave space around them and colour what they print.**

For terminals written in Blood. It works on the text of the screen, so it needs nothing in the shell and works over SSH too. It only says where rows go and which colours they get: the terminal's own contents, and what is copied from it, stay as they are.

## Features

- A blank line before each prompt, or also between a command and its output, without ever pushing the last row out of view.
- Knows lines that wrap and commands typed in several lines.
- After `cat`, `bat`, `head`, `tail`, `type` or `Get-Content`, the output gets the colours of that file's language.
- Any other output gets colours when it looks like JSON or a log: levels, times, `key=value`, numbers.
- Uses the 16 colours of the terminal, so it follows its theme.
- No I/O: files named in commands are never opened.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.2.0`](https://github.com/msalexms/blood-cmdblocks/tree/v0.2.0); with Blood 0.0.19, [`v0.1.3`](https://github.com/msalexms/blood-cmdblocks/tree/v0.1.3). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "cmdblocks", source: .Git { url: "https://github.com/msalexms/blood-cmdblocks", tag: "v0.2.1" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
// Where each row of the screen is drawn. `is_prompt` is yours: see blood-autosuggest.
let rows: Vec<cmdblocks.Row> = []
for text in screen { rows.push(cmdblocks.row_of(text, is_prompt(text), false)) }
let at = cmdblocks.slots(rows.view_of(), last_row_in_use, lines_to_scroll_back, .AroundCommands)
// Row r goes in line at[r] of the view; those below 0 are off the top.
let clicked = cmdblocks.row_at(at.view_of(), line_of_the_pointer)

// The colours of each line.
let painter = cmdblocks.Painter.new()       // one per terminal
let tints = painter.paint(lines.view_of(), lines_above.view_of(), true)
for one in tints[0] {
    // lines[0][one.start..one.end] in colour one.colour: 0 to 15, or NO_COLOUR
}
```

## API

| API | What it does |
| --- | --- |
| `Spacing` | `Off`, `BetweenCommands` or `AroundCommands` |
| `row_of(text, prompt, wraps)` | What a row of the screen holds |
| `slots(rows, last, room, spacing)` | The line of the view for each row |
| `row_at(slots, line)` | The row at a line of the view |
| `boundary(line)` | `Viewer(file)`, `Prompt` or `Output` |
| `viewer_file(command)` | The name of the file that a command shows |
| `Painter.new()`, `Painter.paint(lines, above, at_end)` | The colours of the lines on the screen |
| `Painter.paint_with(..., rules)` | The same, with the languages that the user wants for some files |
| `needs_above(first)` | Whether `paint` needs the lines above the view |
| `line_tints(line)` | The colours of one line of JSON or of a log |

Lines go in joined when they wrap. `Tint` positions are bytes. For the output of `cat` and the like, `Tint.code` is the `highlight.Kind` of the piece.

## Platforms

Linux and Windows. It is plain Blood with no calls to the system; CI runs the tests on Linux.

## Limits

- Prompts are told by their shape. A prompt with none of `$ # % > ❯ ➜` counts as output, and output that looks just like a prompt counts as one.
- `paint` only sees text: leave out the cells that a program coloured itself.
- A block that starts above the view is coloured from its first visible line, so one that starts inside a long comment or string can be wrong.
- Lines over 20000 bytes of a file keep their colour.

## Development

```sh
blood pkg fetch
blood test
```

## Related

- [blood-highlight](https://github.com/msalexms/blood-highlight): the colours of each language.
- [blood-autosuggest](https://github.com/msalexms/blood-autosuggest): suggests commands typed before; its `is_prompt_line` tells prompts.
- [blood-termstream](https://github.com/msalexms/blood-termstream): plain text and other uses of what a terminal prints.

## Licence

MIT, see [LICENSE](LICENSE).
