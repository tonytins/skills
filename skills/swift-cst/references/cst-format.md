# CST format and SwiftCST reference

Based on `doc/CST.md` and the SwiftCST 0.4.1 sources. The spec is a Draft rebuilt from
Sims Steering Committee (SSC), The Sims Online beta 1.3.2.121, base game 1.145.1.0, and
New & Improved 1.1097.1.0. Rules carry one of these labels:

- **Confirmed:** real files do this and something shows how the game reads it.
- **Observed:** real files do this, but the game's treatment is not shown.
- **Unsettled:** evidence does not decide; the choice may change.
- **Not seen:** no real file does this; readers accept it anyway.

## The format in one page

```text
// A comment. So is a line starting with #, and a /* */ block.
1 ^A value after its key^
    2 ^An indented key^
3
^A key above its value^
4 ^A value that runs
across lines^
ok button ^A key with spaces^
kErrNoFood
^A name above its value^
A note for translators.

^A value with a note above it^
^A value on its own^ with a note after it
^Another value on its own^
9.A label
^A numbered key above its value^
10: ^A numbered key on its line^
```

| Lookup | Result |
| --- | --- |
| `1`, `2`, `3` | First three values |
| `4` | `A value that runs\ nacross lines` (newline preserved) |
| `ok button` | `A key with spaces` |
| `kErrNoFood`, or `5` through a wrapper | `A name above its value` |
| `A note for translators.`, or `6` through a wrapper | `A value with a note above it` |
| `7` through a wrapper | `A value on its own` |
| `8` through a wrapper | `Another value on its own` |
| `9`, or `A label` | `A numbered key above its value` |
| `10` | `A numbered key on its line` |

The table itself reads value 5 as having name `kErrNoFood`, value 6 as having name
`A note for translators.`, and values 7 and 8 as having no key, name, or position
until a wrapper counts them.

## Entries and keys

A value is the text between two carets. No escape exists for a caret, so a value
cannot contain one (Confirmed: no real table has an odd number of carets).

How a value gets its key or name, based on what precedes the opening caret:

1. **Same line (Confirmed):** preceding text on the line, trimmed, is the key. It may
   be a number, a word, or several words. Lookups must match the whole key.
2. **A number alone on the nearest line above (Not seen):** that number is the key.
3. **Any other text on the nearest line above (Confirmed):** that trimmed line is the
   value's **name**, not its key. Names can be looked up like keys; they may be code
   names (`kPErrLocationOutOfBounds`) or translator notes (`tooltips`).
4. **Nothing above (Confirmed):** no key or name.

Blank lines and comments between a line and its value do not matter. Text after a
closing caret on the same line describes the value before it and is ignored. Only the
nearest non-blank line above becomes a name; earlier lines are ignored.

### Numbered keys

**Observed.** SSC writes a number followed by `.` or `:` in either key position:

```text
1.new house window name
    ^New World^

5.
    ^:not used^

1:^biped^
```

The digits are the key and the trimmed text after the separator is the name:
`1.new house window name` gives key `1` and name `new house window name`; `5.` gives
key `5` with no name; `1:` gives key `1`. A digit immediately after the separator
means the text is not a numbered key, so `1.5` or `10:30` stays whole under the ordinary
rules. Before 0.4.0 these were treated differently; existing lookups for `1:`, `5.`,
or the whole label line now miss.

### Keys with two numbers

**Unsettled.** Entries like `24 012 ^...^` in New & Improved table 210 are kept as the
whole key `24 012`; `24` does not find them.

## Positions and wrappers

A reader returns entries in file order. A wrapper adds positions and lookups:

- **Position** counts every value in the table from 0, including values with keys and
  values that were never closed. Keys are text, so position 5 can be the key `5`.
- A written key always wins over a position, so a position only reaches a value with no
  key of its own. `UIText` and `CSTLayers` take positions from 0 (freeSO also does; the
  spec labels the starting point Unsettled because TSO numbering suggests otherwise).
- A key written in the file always wins over a name, whichever appears first.
- Repeated keys: the first value wins, and the repeat is reported
  (`CSTTable.Problem.repeatedKey(key, line:)`). The spec labels this Unsettled because
  FreeSO keeps the last.
- Names cannot collide with positions because a number above a value becomes its key.
  The one exception is a numbered key whose label is a number (`3. 7`), which no real
  table has.
- Empty values `^^` are valid and take a position. In override layers they can mean
  "use the layer below", which the wrapper leaves to the caller.

## Comments, whitespace, and multiline values

- A line whose first non-space characters are `//` is a comment (Confirmed); `#` is the
  same (Observed); a line starting `/*` begins a block comment running through the line
  containing `*/` (Not seen).
- Comments are removed before scanning, so a comment line inside a multiline value is
  not part of the value. Text outside values that isn't a key or name is ignored.
- A value runs to its closing caret and keeps its line breaks, blank lines, and spacing
  exactly (Confirmed). `^^` is an empty value.
- Only a line start triggers a comment; the line `a ^value^ // note` is not a comment.

## Encoding and line endings

- **Encoding (Confirmed):** readers accept UTF-8, with or without a byte order mark,
  and file wrappers fall back to Windows-1252. TSO beta/base have three non-UTF-8
  tables and New & Improved has one (the credits). SwiftCST decodes UTF-8, then
  Windows-1252; if neither succeeds it decodes as lossy UTF-8 with replacement
  characters.
- **Line endings (Observed):** real tables use CRLF. Readers normalize LF, CR, CRLF, and
  U+2028 to LF, converting CRLF first. A leading BOM is stripped.
- Default Foundation string APIs do not strip a BOM or normalize all of these line
  endings; use SwiftCST's loading paths or reproduce the same steps.

## Malformed entries

No real table is malformed; this behavior is the spec's design.

- **Unclosed values:** if a line holding a complete one-line entry (exactly two
  carets, only whitespace after the last) appears while a value is open, the open value
  is closed off as missing and reported. Otherwise one stray caret would misread every
  later entry. Any other line containing a caret closes the open value.
- The last non-blank line read into an unclosed value counts as the nearest line above
  the next entry (`broken ^unfinished`, `next`, `^value^` keeps key `next`).
- A value still open at end of file is skipped, reported, and still occupies a
  position.
- `CSTTable.Problem`: `.unclosedValue(line: Int)` uses the 1-based line where the value
  opened; `.repeatedKey(String, line: Int)` uses the 1-based line of the repeated key.
- Reading a table never throws. Only an unreadable file or directory throws.
- Missing values are returned as `nil` by `CSTTable.value(forKey:)` and
  `UIText.textIfPresent`; the older string-returning APIs still return
  `"*** MISSING ***"` for compatibility, which can't be told apart from real text.

## Files and layouts

- **Names (Confirmed):** tables are `_<id>_<name>.cst` (TSO) or `#<id>#<name>.cst`
  (SSC). `<id>` is a decimal number; extension case does not matter. Other files are
  ignored. TSO has an unnumbered `objectdata.dir/gamecompdrawacard.cst`; ignore it.
- **TSO layouts (Confirmed):** New & Improved uses
  `gamedata/uitext/<language>.dir`; earlier versions use `gamedata/uitext.dir`.
- **SSC layout (Observed):** `<name>.dir` folders beside `<name>.iff`. Shared tables
  live in `Global/Global.dir` and `Shell.dir`; each person has `<person>.dir`. Table
  IDs repeat across folders, and a person's table overrides the global one by ID.
- **`.uis` references (Confirmed, TSO):** a `.uis` file names a table with `stringDir`
  and `stringTable` and an entry with `stringIndex`; every real `stringDir` is `UIText`.

`CSTDirectory` accepts both `#` and `_` forms, sorts files by name, keeps the first
file for a repeated ID, and ignores non-matching files and subdirectories.

## References between tables

Thirty-nine entries in New & Improved's table 208 hold references (Confirmed):

```text
16 ^<U+0002><cst><cst_id>276</cst_id><string_id>1</string_id></cst>^
17 ^<U+0002><cst><cst_id>276</cst_id><string_id>2</string_id><string arg="1">%s</string></cst>^
```

- The value starts with the control character `U+0002`, then `<cst>` with `cst_id`
  (table) and `string_id` (key).
- A `UIText` lookup follows one reference and stops, so a cycle or a reference to
  another reference returns missing. A raw `CSTTable` returns the value as written.
- `arg` numbers are ignored; arguments fill placeholders in order. All real references
  use `arg="1"`, so ordering with multiple args is untested (Unsettled).

## Placeholders

Filled in order by code using the text; raw readers leave them untouched.

| Placeholder | Status | Meaning |
| --- | --- | --- |
| `%s` | Confirmed | Text |
| `%d`, `%i`, `%u` | Observed | A number |
| `%ld` | Observed | A number, treated like `%d` |
| `%02d` | Observed | At least 2 characters including a minus sign, zero-filled |
| `%.2d` | Observed | At least 2 digits excluding a minus sign, zero-filled |
| `%3d` | Not seen | At least 3 characters, space-filled |
| `%%` | Observed | One percent sign, consuming no variable |

- Padding never shortens a number. `%3d` pads with spaces; `%03d` and `%.3d` pad with
  zeros (0.2.0 fixed `%3d` from zero-padding to space-padding). Negative numbers keep
  the minus sign in front.
- A placeholder with no argument left stays exactly as written. A lone `%` or other use
  of `%` is left alone so game code can handle placeholders like `to sell % for $` or
  `<%>`.
- `CST.format` accepts `[any CustomStringConvertible]` and converts with
  `String(describing:)`. `CST.parse` and the variadic `UIText` methods take values in
  order. The array overload `textIfPresent(for:key:with:)` exists because Swift would
  otherwise pass an array as the first variadic argument.

## Public API summary

```swift
// One-off parse (re-reads the document, returns "*** MISSING ***" on a miss)
CST.parse(_ content: String, key: some CustomStringConvertible,
          variables: any CustomStringConvertible...) -> String
// Fill placeholders
CST.format(_ value: String, with variables: [any CustomStringConvertible]) -> String

// Parse once
CSTTable(_ content: String)
let entries: [CSTTable.Entry]        // key: String?, name: String?, value: String?
let problems: [CSTTable.Problem]     // .unclosedValue(line:), .repeatedKey(_:line:)
func value(forKey key: some CustomStringConvertible) -> String?

// Folder of tables
CSTDirectory(contentsOf directory: URL) throws
CSTDirectory(tables: [Int: CSTTable])
func table(for id: Int) -> CSTTable?
let problems: [CSTDirectory.Problem] // .repeatedTable(Int, file: String)

// Layered lookup
CSTLayers(_ layers: [CSTDirectory])  // top layer first
func value(inTable id: Int, forKey key: some CustomStringConvertible,
           treatingEmptyAsMissing: Bool = false) -> String?
func value(inTable id: Int, atPosition position: Int,
           treatingEmptyAsMissing: Bool = false) -> String?

// Catalogs
UIText(language: String = "english", basePath: URL? = nil)
UIText(gameData: URL, language: String = "english")
UIText(directory: URL)
let language: String
let basePath: URL
func text(for id: Int, key: some CustomStringConvertible,
          variables: any CustomStringConvertible...) throws -> String
func textIfPresent(for id: Int, key: some CustomStringConvertible,
                   variables: any CustomStringConvertible...) throws -> String?
func textIfPresent(for id: Int, key: some CustomStringConvertible,
                   with variables: [any CustomStringConvertible]) throws -> String?
func table(for id: Int) throws -> CSTTable?
```

The `async` overloads of `CST.parse`, `UIText.text`, and `UIText.textIfPresent` are
deprecated compatibility shims. All lookup is synchronous.

## Real tables hold more than text

| Game | Table | Contents |
| --- | --- | --- |
| SSC | 240 | Directory, file, and resource names |
| SSC | 128, 130 | Animation names followed by C constant names |
| SSC | 200 | Body, texture, and bone names |
| SSC | 300 (`Global.dir`) | Motive curves such as `(10,10),(-45,0)` |
| SSC | 300 (`Shell.dir`) | Goal paragraphs and placeholders |
| TSO | 148 | Text followed by milliseconds to show it |
| TSO | 145 | Coordinates such as `(88;6)` alternating with button labels |
| TSO | 161 | Keyboard shortcuts such as `^p^ pause` |
| TSO | 242 | Credits renderer script (unkeyed values read in order) |

Do not model CST values as UI text only; parse meaning in the caller.

## Checking a reader

Hand-written samples only cover the shapes their author knows. Real tables mix keyless
values, indented keys, notes, CRLF, and Windows-1252. SwiftCST's tests read every table
of a local install when `SSC_GAME_DIR`, `TSO_BETA_DIR`, `TSO_CLASSIC_DIR`, or
`TSO_GAME_DIR` is set. When checking a change, test lookups that should hit and lookups
that should miss, and check the behavior differences from FreeSO listed in `doc/CST.md`:

| Case | FreeSO | This spec |
| --- | --- | --- |
| A note above a value | Becomes the only key; no position | Value has both name and position |
| Text after a closing caret | Can become the next key | Ignored |
| `#` and `/*` comments | Treated as text outside values | Comments |
| Indented `//` inside a value | Part of the value | Comment |
| Repeated key | Last wins | First wins and reports |
| Unclosed value | Misreads the rest of the table | Skipped, reported, still takes a position |
