# djour

Terminal journal and notes application written in Rust.

## Main Features

- Multiple journal modes: `daily`, `weekly`, `monthly`, `single`
- Time references: `today`, `yesterday`, `tomorrow`, weekdays, `last <weekday>`, `next <weekday>`, day/week offsets, specific dates
- Tag-aware markdown notes with boolean tag queries
- Compile tagged content into markdown reports
- Convert one tag to another across notes
- Works with your preferred editor and plain files on disk

## Installation

### From source

```bash
git clone https://github.com/yourusername/djour.git
cd djour
cargo install --path .
```

## Quick Start

```bash
# Initialize journal in current directory (default mode: daily)
djour init

# Open today's note in your editor
djour --open today

# List recent notes
djour list

# Print journal folder path
djour folder

# List all tags used in notes
djour tags

# Convert all #work tags to #project
djour retag work project

# Compile all content tagged #work
djour compile work
```

## Weekly notes

Weekly filenames and default headings use the ISO week number and year.
For example, December 29, 2025 through January 4, 2026 share the file
`2026-W01-2025-12-29.md` and the heading `Week 01, 2026`.

In a custom `.djour/templates/weekly.md`, use `{WEEK_NUMBER}` and `{WEEK_YEAR}`
for the ISO week. `{YEAR}` gives the calendar year of the selected date.

## How Tags Work

Tags are written directly in markdown as `#tag_name`.

### Tag syntax

- Start with `#`
- Allowed characters after `#`: letters, numbers, `_`, `-`
- Case-insensitive (`#Work` and `#work` are treated the same)

### Section-level tags

Tags in a heading apply to content under that heading until the next heading of the same or higher level.

```markdown
## Sprint Planning #work #sprint

Define scope and tasks.

### Backend

This subsection inherits #work and #sprint.
```

### Paragraph-level tags

Tags at the end of a paragraph apply only to that paragraph.

```markdown
Prepare release checklist. #work #ops

Buy groceries after work.
```

### Tag queries (`compile`)

`djour compile <QUERY>` supports:

- `AND`
- `OR`
- `NOT`
- Parentheses for grouping

Examples:

```bash
djour compile "work AND urgent"
djour compile "work OR personal"
djour compile "work NOT meeting"
djour compile "(work AND sprint) OR (personal AND learning)"
```

## Executable Arguments

### Global usage

```bash
djour [OPTIONS] [TIME_REF]
djour <COMMAND>
```

### Global arguments and options

- `[TIME_REF]`: time reference for note selection
- `--open`: open selected note in configured editor (requires `TIME_REF`)
- `-h, --help`: print help
- `-V, --version`: print version

Accepted `TIME_REF` forms:

- `today`, `yesterday`, `tomorrow`
- `monday` ... `sunday`
- `last monday`, `next friday`
- `day +2`, `day -2`, `day 0` (daily mode only)
- `last week`, `week +2`, `week -2`, `week 0` (weekly mode only)
- Date in `DD-MM-YYYY` format, for example `17-01-2025`

### `init`

Initialize a new journal.

```bash
djour init [PATH] [--mode <MODE>]
```

- `[PATH]`: target directory (default: `.`)
- `-m, --mode <MODE>`: `daily|weekly|monthly|single` (default: `daily`)

### `config`

View or modify config.

```bash
djour config [OPTIONS] [KEY] [VALUE]
```

- `[KEY]`: config key to read/write
- `[VALUE]`: value to set
- `-l, --list`: list all config values

Examples:

```bash
djour config --list
djour config mode
djour config mode weekly
djour config editor "code -w"
```

### `folder`

Print the journal root folder path.

```bash
djour folder [--open]
```

- `--open`: open the journal root folder in configured editor

### `list`

List notes.

```bash
djour list [--from <DATE>] [--to <DATE>] [--limit <N>]
```

- `--from <DATE>`: start date inclusive (`DD-MM-YYYY`)
- `--to <DATE>`: end date inclusive (`DD-MM-YYYY`)
- `--limit <N>`: max entries to show (default: `10`)
- `--recursive`: search notes recursively (excluding directories starting with `.`)

### `tags`

List all tags used in notes.

```bash
djour tags [--from <DATE>] [--to <DATE>]
```

- `--from <DATE>`: start date filter (`DD-MM-YYYY`)
- `--to <DATE>`: end date filter (`DD-MM-YYYY`)
- `--recursive`: search notes recursively (excluding directories starting with `.`)

### `compile`

Compile tagged content.

```bash
djour compile <QUERY> [OPTIONS]
```

- `<QUERY>`: tag query expression
- `-o, --output <PATH>`: output file (default: `.compilations/<tag>.md`)
- `--from <DATE>`: start date filter (`DD-MM-YYYY`)
- `--to <DATE>`: end date filter (`DD-MM-YYYY`)
- `--open`: open compiled output in editor
- `--recursive`: search notes recursively (excluding directories starting with `.`)

Compiled markdown is grouped as:
- `# <default note header>`: section 1, derived from the mode/template used to create a new diary entry for that note date; if unavailable, falls back to a date-or-filename label
- `## <diary H2>`: section 2, taken from the nearest level-2 heading in the diary

If a diary file has no level-2 heading, compile synthesizes one using the same text as section 1.

Each compiled item is preceded by a source link back to the original note and line number.

### `retag`

Convert one tag to another across notes.

```bash
djour retag <FROM_TAG> <TO_TAG> [OPTIONS]
```

- `<FROM_TAG>`: source tag (`work` or `#work`)
- `<TO_TAG>`: destination tag (`project` or `#project`)
- `--from <DATE>`: start date filter (`DD-MM-YYYY`)
- `--to <DATE>`: end date filter (`DD-MM-YYYY`)
- `--recursive`: search notes recursively (excluding directories starting with `.`)
- `--dry-run`: show what would change without writing files

Notes:
- Retagging skips fenced code blocks and inline code spans.
- Duplicate tags are preserved (no deduplication).

### `mode`

Migrate journal mode (`daily <-> weekly`).

```bash
djour mode <MODE> [OPTIONS]
```

- `<MODE>`: target mode (`daily` or `weekly`)
- `--from <MODE>`: override detected current mode (`daily` or `weekly`)
- `--dry-run`: show migration plan only
- `--archive-dir <PATH>`: archive folder relative to journal root
- Note: `mode` migration is always non-recursive; `--recursive` is intentionally omitted.

## Configuration Keys

- `mode`: journal mode
- `editor`: editor command

## Environment Variables

| Variable | Purpose |
|---|---|
| `DJOUR_ROOT` | Default journal directory |
| `DJOUR_MODE` | Override configured journal mode |
| `EDITOR` | Preferred editor |
| `VISUAL` | Fallback editor |

Journal root discovery order:

1. Current working directory (if it contains `.djour`)
2. `DJOUR_ROOT` (if set; must contain `.djour`)
3. Walk up from current working directory to find nearest ancestor with `.djour` (only when `DJOUR_ROOT` is not set)

Editor selection order:

1. `EDITOR`
2. `VISUAL`
3. `.djour/config.toml` `editor`
4. System default (`notepad` on Windows, `nano` on Unix)

## Development

```bash
cargo build
cargo test
cargo fmt
cargo clippy --all-targets --all-features
```
