# SwiftCrossUI API and backend reference

Checked against `moreSwift/swift-cross-ui` at commit `f8bdf05` (2026-08-17). The
framework is pre-1.0; verify a symbol against the pinned checkout before relying on it.

## Toolchain and platform support

- Package tools version: 5.10. The README describes SwiftCrossUI as a Swift 5.10+
  framework.
- Package platforms: macOS 10.15, iOS 13, tvOS 13, macCatalyst 13, visionOS 1.
- Android support compiles only with Swift 6.2 or newer and requires the Swift Android
  SDK, Android Studio, and Android SDK command-line tools. Android builds are
  officially supported only from macOS hosts.
- Windows uses WinUI 3. Install Windows SDK 10.0.17763 and the Windows App SDK
  1.5.240205001-preview1 runtime for the target architecture.
- Linux uses GTK 4 (`libgtk-4-dev clang`, `gtk4-devel clang`) or GTK 3 for older
  distributions.

## Backends

| Product | Platform | Notes |
| --- | --- | --- |
| `DefaultBackend` | All | Typealias selected at compile time: AppKit, UIKit, GtkBackend, WinUIBackend, AndroidBackend. |
| `AppKitBackend` | macOS | Native AppKit, supports all current features. |
| `UIKitBackend` | iOS, tvOS, visionOS, macCatalyst | Native UIKit, supports most features. |
| `GtkBackend` | Linux (also macOS/Windows for testing) | GTK 4. Default on Linux. Known rendering issues on macOS. |
| `Gtk3Backend` | Linux | GTK 3 for older distributions. Non-Linux support is not a priority. |
| `WinUIBackend` | Windows 10+ | WinUI 3, arm64 and x64. |
| `AndroidBackend` | Android | Android Views, API 30+. Requires Swift 6.2+. |

- `DefaultBackend` is resolved in `Sources/DefaultBackend/DefaultBackend.swift` using
  `#if canImport(...)`. The package manifest reads `SCUI_DEFAULT_BACKEND` when building
  the `DefaultBackend` target and links that backend alone. If the variable is unset,
  platform conditions choose the backend.
- After changing `SCUI_DEFAULT_BACKEND` or dependency pins, run `swift package clean` if
  the linker reports missing symbols or stale backend code. This is a known SwiftPM
  build-cache issue.
- Only built-in backends work with `SCUI_DEFAULT_BACKEND`. A custom backend is
  implemented as a package target conforming to the backend protocols (see the DocC
  `Custom backends` article and existing backends in `Sources/`), and must be selected
  in `Package.swift` rather than through the environment variable.

## App, scenes, and windows

```swift
@main
struct YourApp: App {
    @State var count = 0

    var body: some Scene {
        WindowGroup("YourApp") {
            HStack {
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

- `App` is `@MainActor`. Its requirements are `associatedtype Backend: BaseAppBackend`,
  `associatedtype Body: Scene`, `init()`, `var backend: Backend`, `@SceneBuilder var
  body: Body`, and a static `logHandler`. Default implementations exist for
  `backend`, `metadata`, `logHandler`, and `main()`.
- `WindowGroup(_ title: String? = nil, id: String? = nil, @ViewBuilder content:)`
  creates a group of identically structured windows. `Window` creates a single window.
- Scene modifiers in the checkout include `.defaultSize(width:height:)`,
  `.defaultLaunchBehavior(...)`, `.windowResizability(_:)`, `.commands { ... }`,
  `.appStorageProvider(_:)`, and `.presentationDetents`/related presentation modifiers.
- With a `WindowGroup(id:)`, `@Environment(\.openWindow)` opens another instance of
  that scene; `@Environment(\.dismissWindow)` closes the current window.
- `AlertScene`, `Commands`, `CommandMenu`, and `CommandsBuilder` cover alerts and app
  menus. `Scene` and `SceneBuilder` are the underlying protocols/builders.
- Avoid putting a `Scene` inside a `View` or a bare `View` directly in `App.body`.

## State

### State and Binding

- `@State` is the source of truth for view state. It supports value types,
  `ObservableObject` classes, and optional observable objects, and automatically
  observes objects it holds.
- A plain stored property without `@State` is not reactive.
- `@Binding` wraps a getter/setter pair and is passed as `$projectedState` from a parent
  or via `Binding(get:set:)`.
- Views are value types. Do not keep long-lived mutable objects in non-state properties
  unless they are shared on purpose and observed properly.
- `@State` and `@Binding` conform to `DynamicProperty`; property wrappers are updated
  by the view graph before `body` runs.

### ObservableObject

Two ways to make a model observable:

```swift
// Protocol form: only @Published properties publish changes.
final class CounterModel: ObservableObject {
    @Published var count = 0
    @Published var nested = NestedModel() // required to forward nested changes
    var untracked = 0
}

// Macro form: stored var properties become @Published automatically.
@ObservableObject
final class ViewModel {
    var count = 0
    @ObservationIgnored var draft = ""
}
```

- `ObservableObject` is `AnyObject`-constrained and requires `var didChange: Publisher
  { get }`. The default implementation observes only `@Published` properties (also
  forwarding nested `ObservableObject` changes from `@Published` properties).
- `@ObservableObject` is a macro that adds the conformance and applies `@Published` to
  stored `var` properties that are not `static`, `private`, `fileprivate`, computed,
  or marked `@ObservationIgnored`. The macro only applies to classes.
- `@Published` publishes on set and links upstream changes from an observable value.
  The `@Published` initializer is deprecated for non-`ObservableObject` classes.
- Hold an observable model in `@State` or inject it with `.environment(_:)` and
  `@Environment(Model.self)`.
- `Observable` and `Observed` are deprecated typealiases.

### AppStorage

- `@AppStorage<Value: Codable & Sendable>` stores a value by key with a default:
  `@AppStorage("key") var value = default`, or with a provider passed to the property.
- Default provider is `UserDefaultsAppStorageProvider` through the environment's
  `appStorageProvider`; a view can override it with `.appStorageProvider(_:)`.
- The provider is attached when the view's `update(with:previousValue:)` runs, after
  the body starts. Accessing `wrappedValue` before that returns the default for
  reads, and writing traps with a message saying not to use `@AppStorage` before
  SwiftCrossUI requests the `App` or `View` body.
- Classes and `ObservableObject` types have deprecated initializers: class property
  changes aren't published and observable objects aren't persisted on publish. Use a
  `Codable` struct.
- Create typed entries by extending `AppStorageValues` with `@Entry` and using
  `@AppStorage(\.myValue)`, or by conforming a type to `AppStorageKey`.

### Environment

- `@Environment(\.keyPath)` reads values from `EnvironmentValues`. The property must not
  be accessed in `init()` or before the view graph calls `body`; otherwise it traps
  with "Environment value at ... used before initialization".
- Extend `EnvironmentValues` with `@Entry` to define a new key with a default. The
  older route is a type conforming to `EnvironmentKey`.
- Inject observable objects with `.environment(object)` and read them with
  `@Environment(Model.self)`.

Built-in environment values (see `Sources/SwiftCrossUI/Environment/`):

| Value | Purpose |
| --- | --- |
| `openURL` | Opens a URL with the system handler. |
| `revealFile` | Reveals a file in the file manager (unavailable where unsupported). |
| `dismiss` | Dismisses the current presentation. |
| `dismissWindow` | Closes the current window. |
| `openWindow` | Opens a window by scene ID. |
| `chooseFile` | Presents a single-file open dialog; returns `FileChooserResult?`. |
| `chooseFileSaveDestination` | Presents a save destination dialog. |
| `presentAlert` | Presents an alert with configurable actions. |
| `isPickerStyleSupported` | Checks picker style support on the backend. |
| `colorScheme` | Current color scheme, light or dark. |
| `layoutOrientation`, `layoutAlignment` | Layout context. |
| `appStorageProvider` | Storage backend for `@AppStorage`. |

## Views and controls

Construction signatures verified in this checkout:

```swift
Text("Hello")
Button("Save") { save() }
TextField("Name", text: $name)
SecureField("Password", text: $password)
TextEditor(text: $notes)
Toggle("Enabled", isOn: $enabled)
Slider(value: $level, in: 0...100)
Picker(of: options, selection: $selected) // Binding<Value?>
ForEach(items, id: \.id) { item in Text(item.title) }
```

- Controls also include `Checkbox`, `DatePicker`, `Menu`, `List`, `Table` /
  `TableColumn`, `ProgressView`, `WebView`, `ContentUnavailableView`, and
  `NavigationStack`, `NavigationSplitView`, `NavigationLink`, `NavigationPath`.
- Layout: `VStack(alignment:spacing:content:)`, `HStack`, `ZStack`, `Spacer`,
  `Divider`, `Group`, `ScrollView`, `GeometryReader`, `AnyView`, `EmptyView`.
- Layout and style modifiers found in the checkout include `.padding(_:)` and
  `.padding(_:_:)`, `.frame(width:height:alignment:)` and the min/ideal/max variant,
  `.aspectRatio(_:contentMode:)`, `.background(...)`, `.overlay(...)`, `.fixedSize`,
  `.layoutPriority`, `.multilineTextAlignment`, `.foregroundColor`, `.font`,
  `.fontWeight`, `.fontDesign`, `.emphasized`, `.cornerRadius`, `.colorScheme`,
  `.preferredColorScheme`, `.disabled`, `.help`, `.onAppear`, `.onDisappear`,
  `.onChange(of:)`, `.sheet`, `.alert`, `.environment`, `.preference`, `.menuOrder`,
  `.textSelectionEnabled`, `.textContentType`, and picker style modifiers.
- Styling values: `Font.system(size:weight:design:)` and dynamic text styles such as
  `.body`, `.title`, `.headline`, `.caption`; `Color` initializers, `Color.system(...)`,
  and `Color.adaptive(light:dark:)`; `Gradient`, shapes, and `PickerStyle` variants
  (`DefaultPickerStyle`, `InlinePickerStyle`, `MenuPickerStyle`, `PalettePickerStyle`,
  `SegmentedPickerStyle`, `RadioGroupPickerStyle`, `WheelPickerStyle`).
- Not every SwiftUI modifier exists. Check the DocC topic lists or the source tree
  before using a modifier name from memory.

### ForEach identity

`ForEach(_ elements:, id: KeyPath<Element, ID>, @ViewBuilder _ child:)` requires
`Items: Collection`, `ID: Hashable`. It uses the key path to match existing view
graph nodes to elements and move widgets when order changes. Duplicate IDs cause a
warning ("duplicate identifier in ForEach; view state may not act as you would
expect") and the duplicate rows do not keep stable state. Omitting `id:` selects the
deprecated positional update path.

## Logging

- SwiftCrossUI depends on `swift-log` and exposes a `Logger` internally to backends.
- Default `App.logHandler(label:metadataProvider:)` returns
  `StreamLogHandler.standardError(label:)`, with `.debug` in DEBUG builds and `.info`
  otherwise.
- Override `static func logHandler(label:metadataProvider:) -> any LogHandler` on your
  `App` to route messages elsewhere.
- SwiftCrossUI does not call `LoggingSystem.bootstrap`; call it in `App.init()` if you
  want your own handler for your app and other libraries too.

## Hot reloading

- `@HotReloadable` applied to the `App` and `#hotReloadable { ... }` around view
  content. Only supported at runtime on macOS, with [Swift Bundler](https://github.com/moreSwift/swift-bundler).
- Compile flag: `SWIFT_BUNDLER_HOT_RELOADING=1` or `SCUI_HOT_RELOADING=1`. Without
  the flag, the macro output is compiled out.
- Hot reloading sets the SwiftCrossUI library product to `.dynamic` by default unless
  `SCUI_LIBRARY_TYPE` overrides it.
- State inside a reloadable boundary is persisted across reloads; state outside is
  untouched.

## Repository layout and examples

- `Sources/SwiftCrossUI/`: core framework, `Views/`, `State/`, `Environment/`,
  `Scenes/`, `SwiftCrossUI.docc/`.
- `Sources/<Backend>Backend/`: platform implementations.
- `Examples/Sources/`: `CounterExample`, `ControlsExample`, `ForEachExample`,
  `MusicPlayerExample`, `NotesExample`, `WindowingExample`, `NavigationExample`,
  `WebViewExample`, `WindowingExample`, and others.
- Run examples with Swift Bundler when resources or mobile targets matter:
  `swift-bundler run CounterExample`.
- DocC articles in `Sources/SwiftCrossUI/SwiftCrossUI.docc/` cover view and scene
  graphs, layout, state, environment, preferences, navigation, tables, styling,
  gestures, gradients, logging, and hot reloading.
