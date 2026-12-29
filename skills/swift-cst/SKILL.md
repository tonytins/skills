---
name: swift-cst
description: Patterns, APIs, and format rules for SwiftCST, the Swift parser and lookup library for Maxis' caret-separated text (.cst) tables, covering CSTTable and CST.parse, CST.format placeholders, UIText catalogs, CSTDirectory, CSTLayers, malformed-entry reporting, nil versus "*** MISSING ***", key and name rules, numbered keys, zero-based positions, references, layered tables, and UTF-8/Windows-1252 decoding. Use whenever Swift code imports SwiftCST, reads or writes .cst tables, looks up translated strings from The Sims Online or Sims Steering Committee game data, or fixes CST behavior like missing lookups, "%s" placeholders, "unclosedValue", "repeatedKey", or "*** MISSING ***", even if nobody names SwiftCST.
---

# SwiftCST

[SwiftCST](https://github.com/tonytins/swift-cst) reads and formats CST
(Caret-Separated Text), the plain-text key-value format Maxis used from Sims
Steering Committee through The Sims Online. It parses tables, reports malformed
entries without failing, and provides `UIText`, a language catalog wrapper for the
files The Sims Online reads.

The format is richer than "`key ^value^`": values can be unkeyed, named by the line
above, multiline, positional, layered, or references to other tables. Before changing
parsing or lookup code, read [references/cst-format.md](references/cst-format.md). The
authoritative spec is `doc/CST.md` in the repository.

## Check the version first

- Release checked: 0.4.1. `Package.swift` uses tools version 6.3 and Swift 6 language
  mode, so the package requires Swift 6.3 or newer.
- The API and lookup behavior changed noticeably in 0.2.0, 0.3.x, and 0.4.0 (whole-key
  matching, `CSTTable`, numbered keys, `CSTDirectory`, `CSTLayers`). Read
  `doc/changelog.md` before assuming older behavior.
- The spec is a Draft reconstructed from real game files; rules are labelled
  Confirmed, Observed, Unsettled, or Not seen. Do not "fix" an Unsettled rule (for
  example zero-based positions or first-key-wins) without checking that label.
- Parsing and file lookup are synchronous. `async` overloads exist only for source
  compatibility and are deprecated.

## Package setup

```swift
// swift-tools-version: 6.3
dependencies: [
    .package(url: "https://github.com/tonytins/swift-cst.git", from: "0.4.1"),
],
targets: [
    .executableTarget(
        name: "YourApp",
        dependencies: [
            .product(name: "SwiftCST", package: "swift-cst"),
        ]
    ),
]
```

The package declares no platform minimum of its own; your package's platforms still
have to support whatever you run on. Tests live in `Tests/SwiftCSTTests/` and include
the spec's worked example.

## Choose the right entry point

| Need | Use | Missing result |
| --- | --- | --- |
| Look up many keys in one document | `CSTTable(content)` then `value(forKey:)` | `nil` |
| One value from a string, re-read each call | `CST.parse(content, key:, variables:)` | `*** MISSING ***` |
| Fill placeholders in a value already read | `CST.format(value, with:)` | placeholders stay as written |
| Catalog of `_<id>_<name>.cst` tables by ID | `UIText` | `nil` via `textIfPresent`, marker via `text` |
| Every table in a folder | `CSTDirectory(contentsOf:)` | `table(for:)` returns `nil` |
| Several folders layered top to bottom | `CSTLayers` | `nil` |

### Prefer CSTTable for repeated lookups

```swift
let table = CSTTable(content)
if let greeting = table.value(forKey: 1) {
    print(CST.format(greeting, with: ["Ross"]))
}
```

- `CSTTable.init(_:)` never fails. Malformed entries are recorded in `table.problems`
  and the rest of the table remains usable.
- `.entries` returns every value in file order, including unclosed values (whose
  `value` is `nil`), with optional `key` and `name`.
- `value(forKey:)` returns the value untouched, or `nil` when the key or name is
  absent or its value was never closed. Both `1` and `"1"` work because keys compare
  as text (`some CustomStringConvertible`).
- Lookups match the whole key or name. `ok` does not find `ok button`. A written key
  always wins over a name, and the first occurrence of a repeated key wins.

**Anti-pattern:** calling `CST.parse` in a loop or once per frame. It reads the whole
document on every call. Build a `CSTTable` once, or use `UIText` for catalogs.

**Anti-pattern:** using `CST.parse` when you need to distinguish a missing string from
real text. If a real value is exactly `*** MISSING ***`, `parse` cannot tell you.
Use `CSTTable.value(forKey:)` or `UIText.textIfPresent`.

### Formatting placeholders

```swift
CST.format("Lot %s has %03d visitors", with: ["Alpha", 7])
// "Lot Alpha has 007 visitors"
```

- `CST.format(_:with:)` takes `[any CustomStringConvertible]`, converting each value
  with `String(describing:)`.
- Supported placeholders are a C `printf` subset: `%s`, `%d`, `%i`, `%u`, `%ld`, and
  width or zero padding such as `%3d`, `%03d`, `%.3d`. `%%` produces one `%` without
  consuming a variable.
- A placeholder with no variable left is kept exactly as written, so mistakes stay
  visible. Any other `%` usage is left alone.
- Values from `CSTTable` are returned unformatted; only `CST.format`, `CST.parse`, and
  `UIText.text`/`textIfPresent` fill placeholders.
- `%3d` pads with spaces, `%03d` and `%.3d` with zeros, and negative numbers keep
  their sign in front.

### UIText catalogs

`UIText` finds tables named `_<id>_<name>.cst` and looks up entries by key, name, or
position.

```swift
let text = UIText(language: "english")
let greeting = try text.text(for: 154, key: 1)
let optionalGreeting = try text.textIfPresent(for: 154, key: 1) // nil if missing
```

- Initializers:
  - `UIText(language: String = "english", basePath: URL? = nil)`: searches
    `<basePath>/<language>.dir`, defaulting `basePath` to `uitext` beside the running
    executable, then falls back to the app bundle's `uitext/<language>.dir`. If the
    base table is missing, the bundle fallback can supply it.
  - `UIText(gameData: URL, language: String = "english")`: reads an install's
    `gamedata` directory. Uses `uitext/<language>.dir` when it exists, otherwise the
    older single-language `uitext.dir` (with `language` becoming `uitext`). Searches
    only that install.
  - `UIText(directory: URL)`: reads tables directly in one folder, no language
    subdirectory and no bundle fallback.
- `text(for:key:variables:)` returns `*** MISSING ***` when the table, key, language
  directory, or referenced entry is missing. `textIfPresent(for:key:variables:)`
  returns `nil` for the same cases. The `with: [any CustomStringConvertible]` overload
  exists because an array passed to a variadic parameter becomes one variable.
- Position lookups happen when no key or name matches: a key that is the canonical
  decimal form of an integer (`"5"`, not `"05"`) looks at `entries[5]` if that entry
  has no key of its own. Positions are zero-based and count every entry, including
  keyed entries and unclosed ones.
- References: a value beginning with the control character `U+0002` followed by
  `<cst><cst_id>N</cst_id><string_id>K</string_id></cst>` resolves to another table's
  entry. Only one step is followed; a second reference or a cycle yields a missing
  value (`nil` / `*** MISSING ***`).
- Each table is read once and cached; changes to the file after the first successful
  lookup are not seen. A table that wasn't found is looked up again on the next call.
  Copies of a catalog share already-loaded tables. `table(for:)` returns the loaded
  `CSTTable?`.
- Missing files, keys, and language directories are not errors. An unreadable
  directory or table file throws to the caller.
- **Anti-pattern:** using `UIText.text` as a probe and comparing against a literal
  `"*** MISSING ***"` to decide whether text exists. Use `textIfPresent`.

### CSTDirectory and CSTLayers

- `CSTDirectory(contentsOf:)` reads every `#<id>#<name>.cst` and `_<id>_<name>.cst`
  file in one folder (extension case-insensitive, subdirectories skipped, other files
  ignored) and keys them by numeric ID. If two files share an ID, files are sorted by
  name and the first wins; the skipped file is reported in `problems` as
  `.repeatedTable(id, file:)`.
- Reading a directory throws only when the directory or a file can't be read. Table
  parse problems stay in each table's `problems`. `CSTDirectory(tables:)` builds one
  from tables already in memory.
- `CSTLayers` searches an ordered array of directories from first (top layer) to last
  with `value(inTable:forKey:treatingEmptyAsMissing:)` or
  `value(inTable:atPosition:treatingEmptyAsMissing:)`.
- Empty values count as answers by default, because most empty values are real empty
  text. Pass `treatingEmptyAsMissing: true` for override tables like Sims Steering
  Committee's, where an empty top-layer value means "use the layer below".
- **Anti-pattern:** expecting an empty value to fall through by default. It does not.
  Choose explicitly per game data.

## Format rules to keep in mind

Full rules with examples are in [references/cst-format.md](references/cst-format.md).
The short version:

- Values sit between two `^` carets. There is no caret escape. `^^` is a valid empty
  value and still occupies a position.
- A value can be found three ways: text before its opening caret on the same line
  (trimmed) is its key; a number alone on the nearest line above is its key; any other
  text on the nearest line above is its name (which lookups also match). No line
  above means no key or name.
- Numbered keys: a number followed by `.` or `:` and then non-digit text, such as
  `1.label`, `5.`, or `1:`, yields the digits as the key and the rest as the name. A
  digit immediately after the separator (`1.5`, `10:30`) keeps the whole text as a key
  or name.
- Only lines whose first non-space characters are `//`, `#`, or `/*` start comments.
  Block comments run through the line containing `*/`. Comment lines are stripped
  before scanning, including inside a multiline value.
- Values keep line breaks and spacing exactly. Input line endings CRLF, CR, LF, and
  U+2028 are normalized to LF; a leading BOM is removed. Files decode as UTF-8 first,
  then Windows-1252, then lossy UTF-8.
- Unclosed values are reported as `.unclosedValue(line:)` (1-based line where the
  value started) and stored with `value == nil`, still occupying a position. A line
  that itself holds a complete one-line entry closes off the open value first, so one
  stray caret doesn't swallow all following entries.
- Repeated keys keep the first value and report `.repeatedKey(key, line:)` for the
  later one. A key always wins over a name regardless of file order.
- Values are not interpreted. The same format carries animation names, motive curves,
  string durations, and the credits script. Parse meaning in the caller.

## Common pitfalls

| Symptom | Cause and fix |
| --- | --- |
| A lookup returns `*** MISSING ***` for a real value that is literally that text | `CST.parse` and `UIText.text` use the marker for misses. Use `CSTTable.value(forKey:)` or `UIText.textIfPresent`. |
| `ok` no longer finds `ok button` | Keys match whole since 0.2.0. Look up the full key or a name. |
| `table.value(forKey: 5)` versus position 5 confusion | A written key wins; a position only finds an entry with no key of its own, zero-based. `1` and `"1"` are the same text key. |
| `1.label` lookup by the whole line fails | Since 0.4.0 numbered keys are split into key `"1"` and name `"label"`. Look up `1` or `label`. |
| First or last entry missing after a stray caret | It was an unclosed value; check `table.problems` for `.unclosedValue`. |
| Duplicate table ID silently ignored | `CSTDirectory.problems` has `.repeatedTable`; files are sorted by name and the first name wins. |
| Updated `.cst` file not picked up at runtime | `UIText` caches tables after the first successful read. Build a new `UIText` or `CSTTable` to reload. |
| Empty layer value hides the layer below | `CSTLayers` defaults to `treatingEmptyAsMissing: false`. Pass `true`. |
| Windows-1252 characters turn into `?` or replacement characters | Check that you passed file `Data` to the library's decoder path (`CSTDirectory`/`UIText`); if you decode yourself, try UTF-8 then Windows-1252. |
| `await` needed on lookup | The `async` overloads are deprecated source-compat shims. Use the synchronous forms. |
| `%s` in a value stays as `%s` | Values from `CSTTable` are raw. Call `CST.format` (or `CST.parse`/`UIText` which format internally). A missing variable also leaves the placeholder untouched. |

## Verifying

- Add or update tests in `Tests/SwiftCSTTests/`; `CSTTableTests`, `ParserTests`,
  `CSTDirectoryTests`, and `UITextTests` show the expected shapes and the spec's
  example.
- Run `swift test` (or `swift test --filter <name>` while iterating). The package
  requires Swift 6.3 or newer.
- Feed real game files where possible. The spec is based on the beta, base game, and
  New & Improved tables, and edge cases like CRLF, Windows-1252, and unkeyed values
  only appear in them.
- When changing a format rule, update `doc/CST.md` and check whether the spec's
  example table and labels (Confirmed/Observed/Unsettled/Not seen) are still accurate.
