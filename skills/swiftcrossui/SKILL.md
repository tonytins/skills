---
name: swiftcrossui
description: Patterns, APIs, and anti-patterns for SwiftCrossUI, the cross-platform SwiftUI-like app framework, covering Package.swift setup, DefaultBackend and platform backends (AppKit, UIKit, Gtk, WinUI, Android), @main App and scenes, @State and Binding, ObservableObject and @ObservableObject, @Published, @AppStorage, @Environment and @Entry, ForEach identity, controls, layout, styling, logging, hot reloading, and common pitfalls. Use whenever Swift code imports SwiftCrossUI or DefaultBackend, when building, reviewing, or debugging a SwiftCrossUI app, or when fixing errors like "used before initialization", duplicate identifiers in ForEach, views not updating from an ObservableObject, linker errors after SCUI_DEFAULT_BACKEND, or Gtk/WinUI/Android backend setup, even if nobody names SwiftCrossUI.
---

# SwiftCrossUI

[SwiftCrossUI](https://github.com/moreSwift/swift-cross-ui) is a SwiftUI-like framework
for cross-platform Swift apps. It shares much of SwiftUI's surface vocabulary (`App`,
`Scene`, `View`, `@State`, `VStack`, `WindowGroup`), but it is not a drop-in SwiftUI
clone: modifiers are missing, some behaviors differ, and each backend supports a
different subset. Check the framework's own sources and DocC catalog for the exact API
instead of assuming SwiftUI behavior.

This file is organized as patterns and the anti-patterns they replace. Detail for
platforms, state, environment, and supported views lives in
[references/api.md](references/api.md).

## Check the version first

- Read `Package.swift` and the pinned revision in `Package.resolved` (or
  `.build/checkouts/swift-cross-ui`) before relying on a specific type or modifier.
  The package is pre-1.0; the README pins it with `.upToNextMinor(from: "0.2.0")` and
  APIs move between minor releases.
- The package itself uses tools version 5.10 and declares macOS 10.15, iOS/tvOS/
  macCatalyst 13, and visionOS 1. Android support needs Swift 6.2 or newer and the
  Swift Android SDK; Windows builds need WinUI 3 tooling.
- The DocC catalog in `Sources/SwiftCrossUI/SwiftCrossUI.docc/` is short and current.
  The repository's `Examples/Sources/` apps are the best working reference for each
  feature.
- The repo's examples expect [Swift Bundler](https://github.com/moreSwift/swift-bundler).
  Plain `swift run` works for host-platform examples, but resources and deep links may
  not load, and iOS/tvOS/Android destinations need Swift Bundler.

## Package setup

**Pattern:** depend on both `SwiftCrossUI` and the backend product you want, usually
`DefaultBackend`.

```swift
// swift-tools-version: 5.10
import PackageDescription

let package = Package(
    name: "YourApp",
    platforms: [.macOS(.v10_15)], // if you declare platforms, don't go below these
    dependencies: [
        .package(
            url: "https://github.com/moreSwift/swift-cross-ui",
            .upToNextMinor(from: "0.2.0")
        ),
    ],
    targets: [
        .executableTarget(
            name: "YourApp",
            dependencies: [
                .product(name: "SwiftCrossUI", package: "swift-cross-ui"),
                .product(name: "DefaultBackend", package: "swift-cross-ui"),
            ]
        ),
    ]
)
```

- `DefaultBackend` is a typealias chosen at compile time: AppKit on macOS, UIKit on
  iOS/tvOS/visionOS, GtkBackend on Linux, WinUIBackend on Windows, AndroidBackend on
  Android when the compiler supports it.
- **Anti-pattern:** importing only `SwiftCrossUI` and expecting a backend. Nothing
  draws without a backend product, and `DefaultBackend` resolves to whichever product
  SwiftPM actually linked.
- Pick an explicit product (`AppKitBackend`, `UIKitBackend`, `GtkBackend`,
  `Gtk3Backend`, `WinUIBackend`, `AndroidBackend`) when you need that backend
  unconditionally. Importing a built-in backend automatically provides the `backend`
  property; initialize it yourself only when you have a reason.
- **Anti-pattern:** switching backends with `SCUI_DEFAULT_BACKEND` and treating odd
  missing-symbol link errors as a code bug. That variable is read when the
  `DefaultBackend` target's manifest compiles; run `swift package clean` before
  rebuilding after a change.
- System dependencies are per backend, not per package. `GtkBackend` needs GTK 4
  development files (`libgtk-4-dev clang` on Debian, `gtk4-devel clang` on Fedora,
  `brew install pkg-config gtk4` on macOS). `Gtk3Backend` needs GTK 3 and is explicitly
  for older Linux distributions. `WinUIBackend` needs Windows SDK 10.0.17763 and the
  matching Windows App SDK runtime. `AndroidBackend` needs Android Studio, SDK command
  line tools, a Swift Android SDK, and a matching Swift toolchain. `AppKitBackend` and
  `UIKitBackend` need only system frameworks.

## Overriding the default backend

`DefaultBackend` picks the platform's native backend, but the `SCUI_DEFAULT_BACKEND`
environment variable overrides that choice at compile time. Point it at a built-in
backend target to try that backend, such as GTK on another platform:

```sh
SCUI_DEFAULT_BACKEND=GtkBackend swift run
```

The recognized values are `AppKitBackend`, `UIKitBackend`, `GtkBackend`, `Gtk3Backend`,
`WinUIBackend`, and `AndroidBackend` (where supported). The app target must depend on
`DefaultBackend` for the override to take effect; naming a backend product directly
bypasses it.

The variable is read while SwiftPM evaluates the `DefaultBackend` target's manifest, so
it controls which backend that target links. After changing it, run
`swift package clean` if the build reports stale or missing symbols. The selected
backend still needs its system dependencies (GTK 4 development files for `GtkBackend`,
for example) and must be compatible with the host.

## App and scenes

```swift
import SwiftCrossUI
import DefaultBackend

@main
struct YourApp: App {
    @State var count = 0

    var body: some Scene {
        WindowGroup("YourApp") {
            HStack(spacing: 20) {
                Button("-") { count -= 1 }
                Text("Count: \(count)")
                Button("+") { count += 1 }
            }
            .padding()
        }
        .defaultSize(width: 400, height: 200)
    }
}
```

- `App` and `View` are `@MainActor`; app entry runs through the `App` protocol's
  `static main()`. `body` is built with `@SceneBuilder` and returns a `Scene`, not a
  `View`.
- Scenes include `WindowGroup`, `Window`, `AlertScene`, and scene modifiers such as
  `.defaultSize(width:height:)`, `.windowResizability(_:)`, `.commands { ... }`, and
  `.defaultLaunchBehavior(...)`.
- `WindowGroup(id:)` plus `@Environment(\.openWindow)` opens another instance later;
  `@Environment(\.dismissWindow)` closes the current one.
- **Anti-pattern:** putting views directly in `body` of an `App`, or scenes inside a
  `View`. Views compose under a scene; scenes and scene modifiers stay at the top level.
- `App.init()` runs before the UI is created, so do early setup there. Implement
  `static func logHandler(label:metadataProvider:)` to redirect SwiftCrossUI's own
  logger.

## State and bindings

- **Pattern:** mark owned mutable state with `@State`. Plain `var` properties on a
  view are not reactive. `@State` works with value types, `ObservableObject` classes,
  and optionals of observable objects, and it forwards the object's changes.
- **Pattern:** pass `@Binding` to children that edit a parent's state, and hand it
  `$state`. A `Binding` is an arbitrary getter/setter pair, so its getter and setter
  must stay consistent or views will disagree with the value they hold.
- Child views are structs recreated as state changes. Keep long-lived state in
  `@State` or an observable model, not in a `let` captured at construction.

```swift
struct CounterView: View {
    @State var model = Model()

    var body: some View {
        CounterRow(count: $model.count)
    }
}

struct CounterRow: View {
    @Binding var count: Int

    var body: some View {
        Button("Increment") { count += 1 }
    }
}
```

### Observable objects

SwiftCrossUI has two mechanisms, and mixing them up is the usual cause of "my view
doesn't update":

1. **`ObservableObject` protocol + `@Published`.** The default `didChange`
   implementation only watches properties wrapped with `@Published`. Nested observable
   objects must also be `@Published` on the parent for their changes to propagate.
   Plain stored properties on an `ObservableObject` are not observed.
2. **`@ObservableObject` macro on a class.** The macro conforms the class to
   `ObservableObject` and adds `@Published` to its stored `var` properties, skipping
   `static`, `private`, `fileprivate`, computed properties, and anything marked
   `@ObservationIgnored`. Use it for small view models; use the protocol form when you
   need explicit control over what publishes.

```swift
@ObservableObject
class ViewModel {
    var count = 0
    @ObservationIgnored var draft = ""
}
```

- **Anti-pattern:** putting an `ObservableObject` in a plain property or `let` and
  expecting the view to refresh. Hold it in `@State` (or inject it through the
  environment) so the view graph observes it.
- `Observable` and `Observed` are deprecated aliases for `ObservableObject` and
  `Published`; write the new names.

### AppStorage

`@AppStorage` persists a `Codable & Sendable` value by key, using a provider from the
environment (UserDefaults by default) and a default value.

```swift
@AppStorage("username") var username = "Guest"
```

- Do not read or write an `@AppStorage` property before SwiftCrossUI requests the
  enclosing `App` or `View` body, and not in `init()`. Before the environment update it
  has no provider; a later write traps with "used before initialization".
- **Anti-pattern:** storing a class or an `ObservableObject` in `@AppStorage`. Those
  initializers are deprecated: classes don't publish property changes and observable
  objects don't persist updates. Store a `Codable` value type instead.
- Define typed keys by extending `AppStorageValues` with `@Entry`, or a custom key type
  conforming to `AppStorageKey`. Override the provider per view with
  `.appStorageProvider(_:)`.

### Environment

- Read built-in values with `@Environment(\.keyPath)`, such as `colorScheme`,
  `openURL`, `chooseFile`, `chooseFileSaveDestination`, `revealFile`, `dismiss`,
  `dismissWindow`, `openWindow`, and `presentAlert`.
- **Anti-pattern:** reading `@Environment` in `init()` or before the first `body` call.
  The value is resolved when the view graph updates the view and traps with "used
  before initialization" otherwise.
- Add custom entries by extending `EnvironmentValues` with `@Entry`; no manual
  `EnvironmentKey` type is needed for new code:

```swift
extension EnvironmentValues {
    @Entry var mySetting: String = "Default"
}
```

- Inject an observable object with `.environment(_:)` and read it with
  `@Environment(Model.self)`.

## Views, controls, and layout

- Layout primitives: `VStack`, `HStack`, `ZStack`, `Spacer`, `Divider`, `Group`,
  `ScrollView`, `GeometryReader`, `AnyView`.
- Controls: `Button`, `TextField`, `SecureField`, `TextEditor`, `Slider`, `Toggle`,
  `Checkbox`, `Picker`, `DatePicker`, `Menu`, `List`, `Table`, `ProgressView`,
  `WebView`, `NavigationStack`, `NavigationSplitView`, `NavigationLink`,
  `ContentUnavailableView`, `Image`, `Text`, shapes and gradients.
- Common modifiers: `.padding`, `.frame(width:height:alignment:)` and the
  min/ideal/max form, `.aspectRatio(_:contentMode:)`, `.background`, `.overlay`,
  `.foregroundColor`, `.font`, `.cornerRadius`, `.disabled`, `.onAppear`,
  `.onDisappear`, `.onChange(of:)`, `.sheet`, `.alert`, `.help`, `.environment`,
  `.preference`. The available set is smaller than SwiftUI's; read
  `Sources/SwiftCrossUI/Views/Modifiers/` before reaching for a modifier you haven't
  seen in the docs.
- Layout uses proposed sizes and each child chooses its own final size. Prefer a
  simple stack hierarchy over deep nesting; the catalog's `Layout performance` article
  explains caching constraints.
- **Anti-pattern:** copying a SwiftUI view wholesale and assuming each modifier exists
  or behaves identically. Check the DocC topic list and examples first.

### ForEach needs stable unique IDs

**Pattern:** give each element a stable, unique identity with `id:`:

```swift
ForEach(items, id: \.id) { item in
    Text(item.title)
}
```

- Without `id:`, SwiftCrossUI falls back to the deprecated positional behavior.
- **Anti-pattern:** duplicate IDs in a `ForEach`. The framework logs "duplicate
  identifier in ForEach; view state may not act as you would expect" and recreated
  nodes lose their identity. Filenames, array indices, or repeated titles that change
  when the data changes are not stable IDs; use a UUID or a database key.
- If you need both the index and the element, enumerate first and use the element's
  real ID (`id: \.element.id`), not the index.

## Logging

SwiftCrossUI uses [swift-log](https://github.com/apple/swift-log) and does not bootstrap
the global logging system. By default its own logger writes to standard error (debug
level in `DEBUG`, info otherwise).

- Override the handler for SwiftCrossUI's messages by implementing
  `static func logHandler(label:metadataProvider:) -> any LogHandler` on the `App`.
- To configure logging for your app and other libraries, call
  `LoggingSystem.bootstrap(_:)` in `App.init()`. SwiftCrossUI uses the handler you
  return directly rather than the global bootstrap.
- Do not rely on `import Logging` alone if you want SwiftCrossUI messages routed to a
  custom backend; implement the app requirement.

## Hot reloading

- Hot reloading requires Swift Bundler and is only supported at runtime on macOS. The
  macros compile away elsewhere, so leave them in place unconditionally.
- Put `@HotReloadable` on the `App` struct and wrap the reloadable portion of the view
  tree in `#hotReloadable { ... }`. State inside the boundary is persisted across
  reloads; anything outside stays untouched.
- The build must define `SWIFT_BUNDLER_HOT_RELOADING=1` or `SCUI_HOT_RELOADING=1`.
  Swift Bundler sets this up; if the macros appear to do nothing in a manual build,
  check those environment variables. Hot reloading also forces the SwiftCrossUI
  library product to build dynamically unless `SCUI_LIBRARY_TYPE` says otherwise.

## Common pitfalls

| Symptom | Cause and fix |
| --- | --- |
| Views don't update after changing a model | The model is held in a plain property, or it's an `ObservableObject` whose property lacks `@Published`. Use `@State` for the object and `@Published` or `@ObservableObject`. |
| Nested observable object's changes don't propagate | The parent's property for the nested object isn't `@Published`. Mark it. |
| `duplicate identifier in ForEach` in the log, state jumps between rows | Duplicate or unstable IDs. Give every row a unique stable ID via `id:`. |
| Crash with "used before initialization" | An `@Environment` or `@AppStorage` property was read in `init()` or before `body`. Move setup into `body` or an `onAppear` handler, or initialize after the body starts. |
| `@AppStorage` warns about classes or observable objects | Unsupported. Persist a `Codable & Sendable` value type, or write your own storage. |
| `#error("Unknown backend selected")` or no UI shown | The `DefaultBackend` product is missing from the target, or `SCUI_DEFAULT_BACKEND` names a backend that isn't linked for the platform. |
| Missing-symbol link errors after changing `SCUI_DEFAULT_BACKEND` | SwiftPM build cache issue. Run `swift package clean` and rebuild. |
| GTK build fails on Linux with missing `gtk/gtk.h` | Install GTK 4 development headers (`libgtk-4-dev`, `gtk4-devel`) and `clang`. |
| `'someViewModifier' is unavailable` or does not exist | Copied a SwiftUI modifier not implemented here. Check the DocC topics or source and compose primitives instead. |
| App runs with `swift run` but resources or deep links fail | Use Swift Bundler; plain SwiftPM doesn't fully support the examples' app metadata and resources. |
| Build succeeds but UI is blank under GtkBackend on macOS | GtkBackend on macOS has known rendering issues. Prefer AppKitBackend on macOS, or test in a Linux environment. |

## Verifying

- Run `swift build` and `swift run` for the host platform, then exercise the change.
- For cross-platform work, build and run at least one non-native backend where
  possible: `SCUI_DEFAULT_BACKEND=GtkBackend swift build` on a machine with GTK 4, or
  CI on Linux/Windows. Remember to `swift package clean` after switching.
- For graphical checks, run the app on a virtual display and look at a screenshot rather
  than relying on logs or a blank capture.
- When a backend-specific behavior is suspected, reproduce against the built-in backend
  that shares the platform (AppKit, UIKit, Gtk, WinUI, Android) and state which backend
  was actually tested.

More detail: [references/api.md](references/api.md).
