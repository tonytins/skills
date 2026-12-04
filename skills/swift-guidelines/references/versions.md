# Version Differences

Read this when a feature, flag, or behavior may not exist on the project's toolchain, when
raising a package's tools version, or when code behaves differently on two toolchains.

Check the project's toolchain with `swift --version` and the oldest one it claims with
`swift-tools-version` in `Package.swift`. A feature listed here for 6.3 isn't safe in a
package whose tools version says 6.2, even if your own toolchain builds it.

**Sources.** Release notes on the [Swift blog](https://www.swift.org/blog/), the
[Swift Evolution dashboard](https://www.swift.org/swift-evolution/) filtered by version,
and the Revision History in [swiftlang/swift-book](https://github.com/swiftlang/swift-book).
Entries marked **checked** were compiled or run on Swift 6.4.3. That shows they work on
6.4.3, not exactly which release added them; the release comes from the sources above.
Entries without the mark are from release notes only.

## Telling versions apart

| Question | Where to look |
| --- | --- |
| Which toolchain is running? | `swift --version` |
| Which toolchains does the package claim? | `swift-tools-version` in `Package.swift` |
| How is the source interpreted? | `swiftLanguageModes`, or the tools version's default (mode 6 from 6.0) |
| Which future behaviors are on? | `.enableUpcomingFeature(…)` and `.enableExperimentalFeature(…)` in `swiftSettings` |
| Which OS does an API need on Apple platforms? | The API's availability in Apple's documentation, and a macOS build |
| Which proposals shipped in a release? | The Evolution dashboard, filtered by version |

## Swift 6.4 (September 2026)

### Language

- **Optional `some` and `any` without parentheses** (SE-0521). `some Rocket?` instead of
  `(some Rocket)?`. **Checked.**
- **`@diagnose`** (SE-0522) changes a warning group's level for one declaration.
  **Checked:**

  ```swift
  @diagnose(DeprecatedDeclaration, as: error)
  func strictPath() { legacyCall() }   // error: 'legacyCall()' is deprecated

  @diagnose(DeprecatedDeclaration, as: ignored)
  func bridge() { legacyCall() }       // no diagnostic
  ```

  The group name is the bracketed tag at the end of a diagnostic, such as
  `[#DeprecatedDeclaration]`. Prefer fixing the warning; use `ignored` only with a
  comment that says why.
- **`await` in `defer`** (SE-0493). Async cleanup in a `defer` block runs to completion
  before the scope exits. **Checked.**
- **Module selectors** (SE-0491). `ModuleA::getValue()` picks one module's declaration when
  two imported modules share a name, and `Swift::Task { … }` reaches the standard
  library's type past a local one. **Checked.** The 6.3 post also describes these.
- **`@c` and `@implementation`.** `@c` exposes a Swift function or enum to C through the
  generated header, and `@c(Name)` sets the C name. `@c @implementation` implements a
  declaration from a C header instead, and Swift checks the two match. **Checked** for
  plain `@c`. The 6.3 post also describes these.

### Standard library

New ownership-aware types for noncopyable values and borrowed memory: borrow accessors
(SE-0507), `Ref` and `MutableRef` (SE-0519), `UniqueBox` (SE-0517), `UniqueArray`
(SE-0527), the `Iterable` protocol for borrowing iteration (SE-0516), borrowing access to
optionals of noncopyable types (SE-0532), `withTemporaryAllocation` (SE-0524), and safe
`RawSpan` loads and stores (SE-0525). Noncopyable types can conform to `Equatable`,
`Comparable`, and `Hashable`. `Span` bridges to C++ `std::span`.

These are new standard library types, so on Apple platforms they need a new enough OS as
well as the 6.4 toolchain. Check availability before using them in a package with an
older `platforms` floor.

### Concurrency

- **`withTaskCancellationShield`** (SE-0504) runs a closure that ignores the surrounding
  task's cancellation, for cleanup that must finish. **Checked.**

  ```swift
  defer {
    await withTaskCancellationShield { await connection.close() }
  }
  ```

### Swift Testing

- **XCTest interop** (ST-0021). XCTest assertions inside `@Test` and `#expect` inside
  `XCTestCase` are both recognized. The `SWIFT_TESTING_XCTEST_INTEROP_MODE` environment
  variable sets how. **Checked**, with a failing `XCTAssertEqual` inside `@Test`:

  | Mode | Result |
  | --- | --- |
  | `limited` (default) | A warning, "Replace XCTest API such as 'XCTAssert'…", and the test **passes** |
  | `complete` | The test fails |
  | `strict` | The run stops with a fatal error |
  | `none` | Ignored, and the test passes with no warning |

  A failing `#expect` inside an `XCTestCase` fails that test in the default mode.
  Set `SWIFT_TESTING_XCTEST_INTEROP_MODE=complete` in CI while migrating a suite, so a
  leftover `XCTAssert` can't pass silently.
- **`CustomTestReflectable`** (ST-0022) customizes the values shown in a failed expectation.
- **Repeating test cases** (ST-0024) to chase flaky tests.
- **`Transferable` attachments** (ST-0023), on Apple platforms only.

### SwiftPM

- **Swift Build is the default build system** on Linux, macOS, and Windows. **Checked:**
  build products now live under `.build/out/Products/Debug`, with `.build/debug` left as a
  symbolic link. `--build-system native` still works but warns that it's deprecated.
  Scripts should ask for the path with `swift build --show-bin-path` rather than hard-code
  `.build/<triple>/debug`.
- **SBOM generation** (SE-0509) in SPDX or CycloneDX format.
- Android builds through Swift Build without a post-install script.

### Tools and platforms

- Debug info tracks modules precisely, so LLDB no longer imports them by name, and debug
  builds and dSYM bundles are smaller.
- The Swift extension for VS Code is on Open VSX and picks toolchains through `swiftly`.
- Embedded Swift supports `any Protocol` existentials and throwing `any Error`.
- The Android SDK is built with NDK 30.

## Swift 6.3 (March 2026)

### Language

- **`@c`** and **module selectors**, as above. The 6.4 post describes them too, so treat
  6.4 as the safe floor until you've built the code on 6.3.
- **Library performance attributes.** `@specialize` ships prespecialized versions of a
  generic API, `@inline(always)` guarantees inlining for direct calls, and
  `@export(implementation)` exposes a function body to clients of an ABI-stable library.
  These trade code size and library evolution for speed, so use them only when profiling
  shows the need.

### Swift Testing

- **Warning issues** (ST-0013). `Issue.record("…", severity: .warning)` is reported but
  doesn't fail the test. **Checked.**
- **Cancelling a test** (ST-0016). `try Test.cancel("reason")` stops the current test or
  argument case without failing it, for example to skip one unsupported argument.
  **Checked.**
- **Image attachments** (ST-0014, ST-0015, ST-0017) on Apple platforms and Windows.
- Exit tests can capture values (ST-0012).

### SwiftPM

- A preview of Swift Build, which became the default in 6.4.
- `swift package show-traits` lists a package's traits. **Checked.**
- Libraries used only by macros can share prebuilt swift-syntax.

### DocC

Experimental Markdown output, per-page static HTML, and code block options such as
`highlight=` and `showLineNumbers`. Each needs a flag; the swift-docc skill covers them.

### Platforms

First official Swift SDK for Android.

## Swift 6.2 (September 2025)

- **Default isolation** per target, `.defaultIsolation(MainActor.self)` in `swiftSettings`.
  Needs tools version 6.2. **Checked.**
- **`@concurrent`** and the **`NonisolatedNonsendingByDefault`** upcoming feature
  (SE-0461). With the feature on, a `nonisolated` `async` function runs on the caller's
  actor, and `@concurrent` marks one that should always leave it. In 6.4.3 the feature is
  still off by default in mode 6. **Checked.**
- **Raw identifiers** (SE-0451). Backticks can hold any name, such as
  ``func `parses an empty file`()``. Before 6.2, backticks only let a keyword be used as a
  name. **Checked.**
- **`InlineArray`** (SE-0453), its `[3 of Int]` shorthand, and integer generic parameters
  such as `struct Vector<let count: Int>` (SE-0452). **Checked.** `InlineArray` needs
  macOS 26 or the matching OS on other Apple platforms: with an older deployment target,
  6.4.3 reports `'InlineArray' is only available in macOS 26.0 or newer`.
- TSPL added sections for implicit `Sendable`, `Copyable`, and `BitwiseCopyable`
  conformance and for `if case` patterns.

## Swift 6.1 (March 2025)

- **`nonisolated` on types and extensions** (SE-0449), so a main-actor type can opt a whole
  extension out. **Checked.**
- **Trailing commas** in parameter lists, tuples, and other comma-separated lists
  (SE-0439). **Checked.**
- Clang reads API notes for C struct fields, which C-wrapping packages such as
  raylib-swift depend on.

## Swift 6.0 (September 2024)

- **Language mode 6.** Data-race checks become errors. Tools version 6.0 makes it the
  default; set `swiftLanguageModes: [.v5]` to stay on mode 5 while migrating.
- **Typed throws** (SE-0413), `throws(SomeError)`. **Checked.**
- **Swift Testing** ships with the toolchain, so `import Testing` needs no package
  dependency.
- **`Mutex`** in the `Synchronization` module. On Apple platforms it needs macOS 15 or the
  matching OS.

## Older features worth knowing the floor for

| Feature | Since |
| --- | --- |
| `if` and `switch` expressions | 5.9 |
| `package` access level | 5.9 |
| `if let x` shorthand | 5.7 |
| Regex literals (`/a+/` in mode 6, `#/a+/#` in mode 5) | 5.7 |
| `some` in parameter position | 5.7 |
