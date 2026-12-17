# Observation & State Management

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** Observation, bindings, view state, data flow, and state-management trade-offs.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **248**

## Direct-source reading

- [Making UndoManager observable in SwiftUI](https://tanaschita.com/swiftui-undo-redo-observable-wrapper) — Tanaschita · article catalogue
  **Published:** `2026-12-14`
  **NeKI brief:** Wraps a shared UndoManager in a main-actor observable model. Undo-group and undo/redo notifications keep button availability synchronized across controls while the system manager retains responsibility for grouping.
- [Supporting undo and redo in SwiftUI](https://tanaschita.com/swiftui-undo-redo) — Tanaschita · article catalogue
  **Published:** `2026-12-07`
  **NeKI brief:** Makes a color edit reversible with the environment's UndoManager. Calling the same model method during undo registers its inverse as redo, and manager notifications refresh the availability of custom controls.
- [Restoring UI state with SceneStorage in SwiftUI](https://tanaschita.com/swiftui-scene-storage) — Tanaschita · article catalogue
  **Published:** `2026-11-30`
  **NeKI brief:** Compares @SceneStorage with view-local @State and shared @AppStorage using a document search query and sort choice. Shows why a restored scene can maintain its own values independently of other windows.
- [Drag and drop reordering in SwiftUI grids](https://tanaschita.com/swiftui-drag-to-reorder) — Tanaschita · article catalogue
  **Published:** `2026-11-23`
  **NeKI brief:** Adds iOS 27 drag reordering to a LazyVGrid with reorderable and reorderContainer. Applies the ReorderDifference to a stable-ID array by removing moved items before finding their destination.
- [LazyState 1.0: Now available to everyone](https://www.pointfree.co/blog/posts/228-lazystate-1-0-now-available-to-everyone) — Point-Free · article catalogue
  **Published:** `2026-09-14T00:00:00Z`
  **NeKI brief:** Introduces LazyState 1.0 for SwiftUI models whose initial value depends on parent data, explaining why the State macro solves inline lazy initialization but not dynamically constructed state.
- [SwiftUI data dependencies and their effect on view updates](https://nilcoalescing.com/blog/SwiftUIDataDependenciesAndTheirEffectOnViewUpdates) — Nil Coalescing · article catalogue
  **Published:** `2026-09-03`
  **NeKI brief:** Distinguishes how stored inputs, State, Binding, environment values, Observable models, and ObservableObject subscriptions trigger SwiftUI updates. Use it to diagnose invalidation from actual body reads rather than wrapper names alone.
- [Beta Preview: LazyState](https://www.pointfree.co/blog/posts/223-beta-preview-lazystate) — Point-Free · article catalogue
  **Published:** `2026-08-31T00:00:00Z`
  **NeKI brief:** Previews the LazyState macro for lazily creating stateful reference values from parent inputs once per view identity. It replaces optional-state and onAppear workarounds, but is a beta, member-only API rather than a platform contract.
- [Responding to geometry changes in SwiftUI](https://nilcoalescing.com/blog/RespondingToGeometryChangesInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-08-17`
  **NeKI brief:** Uses onGeometryChange to derive only the layout metric an interface needs, then updates state when that Equatable value changes. This limits feedback and invalidation while adapting SwiftUI content to available space.
- [Tracking value sources to prevent recursive SwiftUI updates](https://nilcoalescing.com/blog/TrackingValueSourcesToPreventRecursiveSwiftUIUpdates) — Nil Coalescing · article catalogue
  **Published:** `2026-08-04`
  **NeKI brief:** Tags binding writes with a custom SwiftUI transaction value so wrapped text views can recognise their own updates. This avoids repeated large-string comparisons, redundant layout and cursor jumps in UITextView or NSTextView representables.
- [Cocoa Bindings on macOS | Kodeco](https://www.kodeco.com/921-cocoa-bindings-on-macos) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This macOS tutorial wires Cocoa Bindings between model, controller, and views, showing how key-value observing can remove glue code while introducing naming and lifecycle conventions that must stay consistent.
- [iOS MVVM Tutorial: Refactoring from MVC | Kodeco](https://www.kodeco.com/6733535-ios-mvvm-tutorial-refactoring-from-mvc) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Refactors a controller-driven weather screen into a view model with explicit formatting, binding, and test seams. It clarifies the decision boundary: move presentation transformation and actions out of UIKit while keeping view rendering and navigation at the edge.
- [Bond Tutorial: Bindings in Swift | Kodeco](https://www.kodeco.com/667-bond-tutorial-bindings-in-swift) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Bond supplies typed bindings for an MVVM-style Swift app. Follow it to evaluate reactive state propagation and disposal ownership, especially when deciding whether a third-party binding layer still earns its complexity beside Combine or Observation.
- [MVVM with Combine Tutorial for iOS | Kodeco](https://www.kodeco.com/4161005-mvvm-with-combine-tutorial-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Applies Combine publishers to MVVM data binding for a weather app, separating asynchronous updates from view rendering. Useful when deciding how view models expose state and navigation while avoiding controller-owned subscriptions and formatting logic.
- [SwiftUI | Kodeco](https://www.kodeco.com/4001741-swiftui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A broad SwiftUI course catalogue covering views, layout, UIKit integration, and accessibility. Use it to judge whether its curriculum fits an onboarding need, not as a focused reference for a specific SwiftUI accessibility mechanism.
- [How to Use Cocoa Bindings and Core Data in a Mac App | Kodeco](https://www.kodeco.com/2814-how-to-use-cocoa-bindings-and-core-data-in-a-mac-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Cocoa Bindings connect Core Data objects to AppKit controls with less glue code. It is useful legacy material for understanding binding keys and context ownership, while modern SwiftUI may replace the presentation layer.
- [What’s New in Swift 2 | Kodeco](https://www.kodeco.com/1794-what-s-new-in-swift-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Records early impressions of Swift 2 and its language highlights. Useful historical context for interpreting older Swift source or documentation that predates later syntax and API conventions.
- [WWDC 2020: Combine & SwiftUI | Kodeco](https://www.kodeco.com/11654888-wwdc-2020-combine-swiftui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Connects Combine publishers to SwiftUI through assign and StateObject, showing how asynchronous values become observable view state. Follow it when deciding where a publisher should be owned and how subscriptions should track a view model’s lifetime.
- [Using Observation framework outside of SwiftUI](https://nilcoalescing.com/blog/ObservationFrameworkOutsideOfSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Uses withObservationTracking to observe selected properties of an @Observable class without requiring a SwiftUI view. It demonstrates a focused bridge for model, service, or test code that needs change notifications without broad invalidation.
- [Using @Observable in SwiftUI views](https://nilcoalescing.com/blog/ObservableInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Introduces @Observable and explains its property-level tracking difference from ObservableObject. The examples show why migration can reduce needless view updates while still requiring deliberate ownership of observable instances.
- [Lazy vars in @Observable classes in Swift](https://nilcoalescing.com/blog/LazyVarsInObservableClasses) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Shows why lazy properties in @Observable types need @ObservationIgnored and where observation would otherwise treat initialization as a tracked mutation. It is a targeted fix for compiler or runtime behavior during Observation migration.
- [Initializing @Observable classes within the SwiftUI hierarchy](https://nilcoalescing.com/blog/InitializingObservableClassesWithinTheSwiftUIHierarchy) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Compares ownership patterns for creating @Observable reference types inside SwiftUI, including state storage and dependency injection. Useful for preventing model recreation when view identity changes.
- [Initializing @Observable classes with the @State macro in Xcode 27](https://nilcoalescing.com/blog/InitializingObservableClassesWithTheStateMacroInXcode27) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Explains initializing an @Observable reference type through @State in current SwiftUI. Use it when a view owns an observable model and must preserve its identity across body recalculation rather than recreating it inline.
- [Equatable properties in @Observable classes](https://nilcoalescing.com/blog/EquatablePropertiesInObservableClasses) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Explains using equatable properties to limit Observation invalidation in reference types. Useful when expensive SwiftUI views depend on models whose unrelated mutations should not trigger recomputation.
- [Custom bindings in SwiftUI: closures vs subscripts](https://nilcoalescing.com/blog/CustomBindingsInSwiftUIClosuresVsSubscripts) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Compares closure-based and subscript-based custom Bindings in SwiftUI, including how each expresses read and write access. Use it when designing reusable bindings and choosing an approach that keeps transformations clear, composable, and maintainable.
- [Automatic property observation in UIKit with @Observable](https://nilcoalescing.com/blog/AutomaticPropertyObservationInUIKitWithObservable) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Shows applying @Observable-style automatic property tracking outside SwiftUI, including UIKit. Use it when an imperative UI needs targeted change observation without manually maintaining a broad notification mechanism.
- [New macros for SwiftNavigation](https://www.pointfree.co/blog/posts/215-new-macros-for-swiftnavigation) — Point-Free · article catalogue
  **Published:** `2026-06-23T00:00:00Z`
  **NeKI brief:** Introduces @CaseBindable and @UITransactionEntry macros for deriving enum-case bindings and custom UI transaction keys. The examples show how code generation can remove repetitive navigation glue while preserving typed state.
- [DebugSnapshots now logs SwiftUI bindings](https://www.pointfree.co/blog/posts/214-debugsnapshots-now-logs-swiftui-bindings) — Point-Free · article catalogue
  **Published:** `2026-06-22T00:00:00Z`
  **NeKI brief:** Extends DebugSnapshots to record mutations made through SwiftUI bindings, making model evolution visible during interaction tests. It is particularly useful for diagnosing unexpected state transitions that ordinary final-screen snapshots hide.
- [Core Data + Observation - From Property-Level Reactivity to a Freer Mental Model](https://fatbobman.com/en/posts/core-data-observation-freer-mental-model) — Fatbobman · article catalogue
  **Published:** `2026-06-03T14:00:00.000Z`
  **NeKI brief:** Explains how Core Data observation shifts from property-level change tracking toward a broader data-flow model, clarifying where SwiftUI invalidation and persistence boundaries meet.
- [DebugSnapshots: Public beta](https://www.pointfree.co/blog/posts/207-debugsnapshots-public-beta) — Point-Free · article catalogue
  **Published:** `2026-05-27T00:00:00Z`
  **NeKI brief:** Introduces DebugSnapshots for recording and inspecting application state as debugging artifacts. Use it when a visual or state regression needs reproducible evidence that can be reviewed without reproducing the entire interactive session.
- [Beta Preview: DebugSnapshots](https://www.pointfree.co/blog/posts/205-beta-preview-debugsnapshots) — Point-Free · article catalogue
  **Published:** `2026-04-01T00:00:00Z`
  **NeKI brief:** Introduces DebugSnapshots for recording structured debugging state alongside UI behavior. Follow it when reproducing visual or state-dependent failures requires an inspectable artifact rather than a screenshot detached from its model inputs.
- [Using Observations to observe @Observable model properties – Donny Wals](https://www.donnywals.com/using-observations-to-observe-observable-model-properties) — Donny Wals · article catalogue
  **Published:** `2025-09-24T11:27:53+00:00`
  **NeKI brief:** Uses Observation tracking to react to specific model property reads rather than broad object changes. Useful for reducing unnecessary SwiftUI updates and understanding what actually establishes a dependency.
- [SwiftUI Toggle: A Complete Guide - SwiftLee](https://www.avanderlee.com/swiftui/toggle-switch-a-complete-guide) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-09-09T10:01:00+00:00`
  **NeKI brief:** Covers Toggle binding, labels, custom styles, accessibility, and state-driven behavior in SwiftUI. The examples help select system controls or custom presentation without breaking two-way state updates.
- [Perception 2.0: An updated back-port of Swift’s Observation framework](https://www.pointfree.co/blog/posts/180-perception-2-0-an-updated-back-port-of-swift-s-observation-framework) — Point-Free · article catalogue
  **Published:** `2025-07-30T00:00:00Z`
  **NeKI brief:** Explains Perception 2.0 as a back-port of Swift Observation for older deployment targets. Useful when sharing modern observation patterns while an application cannot yet require iOS 17.
- [Streaming changes with Observations | Swift with Majid](https://swiftwithmajid.com/2025/07/30/streaming-changes-with-observations) — Swift with Majid · article catalogue
  **Published:** `2025-07-30T00:00:00+00:00`
  **NeKI brief:** Streams Observation changes as asynchronous values. Use it when observation must drive an async workflow outside a view body and cancellation or coalescing behavior needs explicit control.
- [Say Goodbye to dismiss - A State-Driven Path to More Maintainable SwiftUI](https://fatbobman.com/en/posts/say-goodbye-to-dismiss) — Fatbobman · article catalogue
  **Published:** `2025-04-02T14:12:00.000Z`
  **NeKI brief:** Reframes SwiftUI dismissal as state-driven navigation. Use it when child views imperatively dismiss themselves and ownership of presentation state becomes hard to test or reason about.
- [SwiftUI Environment - @Environment, EnvironmentObject, Custom Values](https://fatbobman.com/en/posts/swiftui-environment-concepts-and-practice) — Fatbobman · article catalogue
  **Published:** `2025-03-26T14:12:00.000Z`
  **NeKI brief:** Explains SwiftUI Environment as dependency propagation and value lookup. Use it when shared configuration or services need scoped injection without threading parameters through every intermediate view.
- [Lazy Initialization @State in SwiftUI - Overcoming Premature Object Creation](https://fatbobman.com/en/posts/lazy-initialization-state-in-swiftui) — Fatbobman · article catalogue
  **Published:** `2025-03-05T14:12:00.000Z`
  **NeKI brief:** Explains lazy @State initialization for avoiding premature object construction. Use it when a state-owned object is expensive or depends on inputs that should be captured only at the correct lifecycle point.
- [Preview SwiftUI views with bindings using @Previewable](https://nilcoalescing.com/blog/PreviewSwiftUIViewsWithBindings) — Nil Coalescing · article catalogue
  **Published:** `2025-03-04`
  **NeKI brief:** Shows how Xcode 16's @Previewable macro supplies local mutable state so SwiftUI previews can exercise views that require bindings.
- [SQLiteData: A SwiftData Alternative](https://www.pointfree.co/blog/posts/168-sharinggrdb-a-swiftdata-alternative) — Point-Free · article catalogue
  **Published:** `2025-02-14T17:00:00Z`
  **NeKI brief:** Introduces SharingGRDB as a SQLite-backed state-sharing approach for SwiftUI, combining persistence with observation. Useful when evaluating a relational alternative to SwiftData for shared, queryable application state.
- [Observing properties on an @Observable class outside of SwiftUI views – Donny Wals](https://www.donnywals.com/observing-properties-on-an-observable-class-outside-of-swiftui-views) — Donny Wals · article catalogue
  **Published:** `2025-01-21T10:59:24+00:00`
  **NeKI brief:** Observation can track an @Observable property from non-view code, extending SwiftUI's dependency model to coordinators while requiring a lifetime-managed observation scope.
- [Using withObservationTracking to monitor changes in @Observable properties outside SwiftUI views](https://www.polpiella.dev/observable-outside-of-a-view) — Pol Piella · article catalogue
  **Published:** `2025-01-11T00:00:00.000Z`
  **NeKI brief:** Uses withObservationTracking to observe @Observable changes outside SwiftUI views. Use it when an imperative coordinator or service needs dependency-aware callbacks without adopting Combine.
- [How to listen for property changes in an @Observable class using AsyncStreams](https://www.polpiella.dev/observable-property-changes) — Pol Piella · article catalogue
  **Published:** `2024-10-10T00:00:00.000Z`
  **NeKI brief:** AsyncStream can bridge Observation changes into an async consumer, replacing ObservableObject publishers while preserving cancellation and backpressure decisions. The comparison clarifies when a stream should be scoped to a task and when direct observation is simpler.
- [UserDefaults and Observation in SwiftUI - How to Achieve Precise Responsiveness](https://fatbobman.com/en/posts/userdefaults-and-observation) — Fatbobman · article catalogue
  **Published:** `2024-10-09T14:00:00.000Z`
  **NeKI brief:** Observation does not automatically make UserDefaults changes precise inside SwiftUI. The @ObservableDefaults approach bridges key reads and writes into tracked properties, avoiding broad invalidation while retaining UserDefaults persistence semantics.
- [How to pass Bindings to views in SwiftUI's NavigationDestination modifier](https://www.polpiella.dev/binding-navigation) — Pol Piella · article catalogue
  **Published:** `2024-09-16T00:00:00.000Z`
  **NeKI brief:** Passing a Binding through `navigationDestination` requires making the destination's identity and mutable source explicit. The alternatives show how to avoid stale copies while keeping navigation data-driven and compatible with SwiftUI's value semantics.
- [SwiftUI Previewable Macro](https://useyourloaf.com/blog/swiftui-previewable-macro) — Use Your Loaf · article catalogue
  **Published:** `2024-08-26T13:14:36+01:00`
  **NeKI brief:** Uses the Previewable macro to create mutable preview state without manually declaring State wrappers. Useful for interactive previews that exercise editing and selection flows quickly.
- [Swift Navigation: Powerful navigation tools for all Swift platforms](https://www.pointfree.co/blog/posts/149-swift-navigation-powerful-navigation-tools-for-all-swift-platforms) — Point-Free · article catalogue
  **Published:** `2024-08-05T00:00:00Z`
  **NeKI brief:** Presents composable navigation tools for Swift across Apple platforms, emphasizing state-driven routes and testable destinations. Useful when navigation logic has outgrown direct view-to-view links.
- [Selection based navigation in SwiftUI macOS apps](https://nilcoalescing.com/blog/ListSelectionForNavigation) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Selection-driven navigation in macOS SwiftUI binds a List selection to detail content, separating route identity from the visible row. The pattern is useful for split views and state restoration.
- [Use KeyPath to drive programmatic focus](https://nilcoalescing.com/blog/KeyPathFocus) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Key-path focus APIs connect SwiftUI focus state to a specific model field, keeping keyboard navigation and validation aligned with domain identity. The pattern helps avoid ad-hoc booleans for complex forms.
- [Handling undo & redo in SwiftUI](https://nilcoalescing.com/blog/HandlingUndoAndRedoInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Wraps UndoManager access in a reusable SwiftUI view modifier that records binding changes and exposes undo/redo actions. The design keeps editing history close to state mutation while leaving the surrounding view declarative.
- [Editable navigation titles in SwiftUI on iOS 16](https://nilcoalescing.com/blog/EditableNavigationTitlesInSwiftUIoniOS16) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Editable navigation titles expose a compact editing interaction whose binding must reconcile draft text, validation, and navigation state. Follow it when titles are user data rather than static labels.
- [Dynamic List of items in SwiftUI](https://nilcoalescing.com/blog/BindingToArrayInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Bindings to array elements rely on stable indices and collection mutation rules, otherwise a view can write to the wrong item after reorder or deletion. The guide helps model editable lists safely.
- [A preview of our upcoming UIKitNavigation library](https://www.pointfree.co/blog/posts/145-a-preview-of-our-upcoming-uikitnavigation-library) — Point-Free · article catalogue
  **Published:** `2024-06-18T00:00:00Z`
  **NeKI brief:** UIKitNavigation previews a navigation layer that makes UIKit state-driven while retaining imperative controllers. The design is useful for assessing migration seams and lifecycle ownership before depending on a beta abstraction.
- [This is what peak UIKit looks like](https://www.pointfree.co/blog/posts/140-this-is-what-peak-uikit-looks-like) — Point-Free · article catalogue
  **Published:** `2024-05-27T00:00:00Z`
  **NeKI brief:** The peak UIKit discussion treats view controllers, state, and navigation as explicit seams rather than incidental callbacks. It is useful for evaluating imperative architecture with the same ownership and testing discipline applied to SwiftUI.
- [Before WWDC 2024 - Reviewing Key SwiftUI Upgrades from 2019 to 2023 and Their Impact](https://fatbobman.com/en/posts/before-wwdc-2024) — Fatbobman · article catalogue
  **Published:** `2024-05-22T00:12:00.000Z`
  **NeKI brief:** The pre-WWDC review traces SwiftUI's accumulated layout, navigation, and observation upgrades, showing which old workarounds became obsolete. It is useful for planning cleanup while keeping deployment-target constraints explicit.
- [Safely unwrap optional values in SwiftUI bindings](https://www.polpiella.dev/safely-unwrap-optional-value-in-swiftui-binding) — Pol Piella · article catalogue
  **Published:** `2024-05-01T00:00:00.000Z`
  **NeKI brief:** SwiftUI's Binding initializer can project an optional model value into a non-optional control only while the source exists. The pattern keeps editing code simple, but the view must define what happens when the optional becomes nil.
- [The @State Specter - Analyzing a Bug in Multi-Window SwiftUI Applications](https://fatbobman.com/en/posts/the-state-specter-analyzing-a-bug-in-multi-window-swiftui-applications) — Fatbobman · article catalogue
  **Published:** `2024-04-11T00:12:00.000Z`
  **NeKI brief:** A multi-window SwiftUI bug reveals that @State storage and view identity can diverge between scenes. The investigation gives a reproducible way to distinguish scene-local state from shared model ownership.
- [SwiftUI Views and @MainActor](https://fatbobman.com/en/posts/swiftui-views-and-mainactor) — Fatbobman · article catalogue
  **Published:** `2024-03-28T00:12:00.000Z`
  **NeKI brief:** Explains SwiftUI View isolation and MainActor behavior under modern Swift concurrency. Useful for understanding why view code can interact with UI state safely while model work belongs elsewhere.
- [SwiftUI Inverting A Boolean Binding](https://useyourloaf.com/blog/swiftui-inverting-a-boolean-binding) — Use Your Loaf · article catalogue
  **Published:** `2024-03-18T14:27:46+00:00`
  **NeKI brief:** Demonstrates deriving an inverted SwiftUI Binding<Bool> for controls such as suppression toggles and confirmation dialogs. Follow it when a UI expresses the opposite meaning of stored state without introducing duplicated or unsynchronized properties.
- [Async Unit Testing: The Comprehensive Guide](https://blog.jacobstechtavern.com/p/async-unit-testing-in-swift-the-comprehensive) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-03-11T17:15:13.685Z`
  **NeKI brief:** Builds asynchronous unit testing from dependency injection and controllable test doubles through async/await, unstructured tasks, and Combine interoperation. Use the staged examples to reason about deterministic setup, cancellation, and ownership of asynchronous work.
- [How to generate Swift interfaces from Pkl configuration files using SPM plugins](https://www.polpiella.dev/how-to-generate-swift-interfaces-from-pkl-files-with-spm-plugins) — Pol Piella · article catalogue
  **Published:** `2024-03-06T00:00:00.000Z`
  **NeKI brief:** An SPM build-tool plugin can transform Pkl configuration models into Swift interfaces during the build, keeping generated types aligned with configuration schemas. The trade-off is adding a toolchain dependency and making generation failures part of compilation.
- [Exploring Property Wrappers in SwiftUI - @UIApplicationDelegateAdaptor, @AccessibilityFocusState, @FocusedObject, @FocusedValue, and @FocusedBinding](https://fatbobman.com/en/posts/exploring-swiftui-property-wrappers-4) — Fatbobman · article catalogue
  **Published:** `2024-02-07T04:00:00.000Z`
  **NeKI brief:** Explains @AccessibilityFocusState for binding SwiftUI state to the element VoiceOver should focus, alongside related focus wrappers. The mechanism is useful after navigation or validation when focus must move deliberately.
- [@Observable in SwiftUI explained – Donny Wals](https://www.donnywals.com/observable-in-swiftui-explained) — Donny Wals · article catalogue
  **Published:** `2024-02-06T20:53:04+00:00`
  **NeKI brief:** @Observable tracks property reads so SwiftUI can invalidate only dependent views, improving update precision while making ownership and mutation boundaries more important.
- [@Observable Macro performance increase over ObservableObject](https://www.avanderlee.com/swiftui/observable-macro-performance-increase-observableobject) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-09T08:00:00+00:00`
  **NeKI brief:** Compares the Observation framework's @Observable macro with ObservableObject, focusing on property-level tracking and view invalidation. The measurements and migration examples explain why fewer unnecessary updates can improve SwiftUI performance.
- [Perception: A back-port of @Observable](https://www.pointfree.co/blog/posts/129-perception-a-back-port-of-observable) — Point-Free · article catalogue
  **Published:** `2024-01-09T00:00:00Z`
  **NeKI brief:** Introduces Perception as a back-port of Swift Observation for older deployment targets. Useful when sharing observation-based SwiftUI architecture before the application can require iOS 17.
- [Using @Binding with @Environment(Object.self) | Swiftjective-C](https://swiftjectivec.com/Getting-Bindings-From-Environment-SwiftUI) — Swiftjective-C · article catalogue
  **Published:** `2023-12-31T00:00:00-06:00`
  **NeKI brief:** Derives bindings from an environment-injected observable, keeping shared state centralized while allowing child controls to edit only intended fields.
- [Exploring Key Property Wrappers in SwiftUI - @State, @Binding, @StateObject, @ObservedObject, @EnvironmentObject, and @Environment](https://fatbobman.com/en/posts/exploring-key-property-wrappers-in-swiftui) — Fatbobman · article catalogue
  **Published:** `2023-12-21T04:00:00.000Z`
  **NeKI brief:** Comparing State, Binding, StateObject, ObservedObject, and EnvironmentObject by ownership and lifetime clarifies which wrapper should create or merely receive reference state. Follow it when view recreation causes lost data or duplicate models.
- [Observable Architecture Beta!](https://www.pointfree.co/blog/posts/125-observable-architecture-beta) — Point-Free · article catalogue
  **Published:** `2023-11-27T00:00:00Z`
  **NeKI brief:** Introduces the beta Observable Architecture tools from Point-Free and how existing Composable Architecture code can adopt the observation model. Useful for evaluating migration trade-offs between view-driven observation, testable state, and deployment support.
- [Unit Test the Observation Framework](https://blog.jacobstechtavern.com/p/unit-test-the-observation-framework) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-11-13T17:00:43.653Z`
  **NeKI brief:** Shows how to unit-test code built on the Observation framework, with attention to reliable view-model behavior.
- [Mastering Observation framework in Swift | Swift with Majid](https://swiftwithmajid.com/2023/10/03/mastering-observable-framework-in-swift) — Swift with Majid · article catalogue
  **Published:** `2023-10-03T00:00:00+00:00`
  **NeKI brief:** Introduces the Observation framework's @Observable macro and property tracking, reducing manual objectWillChange plumbing. Fine-grained invalidation can improve updates, but reference ownership and main-actor boundaries still need explicit design.
- [Observation Framework in iOS 17 | Sarunw](https://sarunw.com/posts/observation-framework-in-ios17) — Sarunw · article catalogue
  **Published:** `2023-07-17`
  **NeKI brief:** Introduces the iOS 17 Observation framework and migration from ObservableObject. Useful for understanding macro-generated tracking, ownership, and the deployment constraints of the newer model.
- [Unidirectional flow in Swift | Swift with Majid](https://swiftwithmajid.com/2023/07/11/unidirectional-flow-in-swift) — Swift with Majid · article catalogue
  **Published:** `2023-07-11T00:00:00+00:00`
  **NeKI brief:** Models state, actions, and reducers as a one-way flow, making mutations traceable and testable. The approach reduces incidental coupling, while large reducers need decomposition to avoid creating a new central bottleneck.
- [Migrating to Observable](https://useyourloaf.com/blog/migrating-to-observable) — Use Your Loaf · article catalogue
  **Published:** `2023-07-03T16:44:01+01:00`
  **NeKI brief:** Presents a focused migration from ObservableObject to the Observation framework's @Observable model. Useful for identifying property-wrapper and ownership changes in an incremental SwiftUI modernization.
- [A Deep Dive Into Observation - A New Way to Boost SwiftUI Performance](https://fatbobman.com/en/posts/mastering-observation) — Fatbobman · article catalogue
  **Published:** `2023-06-19T00:12:00.000Z`
  **NeKI brief:** The Observation framework records which properties a view actually reads, narrowing invalidations compared with object-wide KVO or Combine updates. The Q&A format is useful for understanding registrar behavior, nested models, and performance limits before adopting @Observable.
- [What’s the difference between @Binding and @Bindable – Donny Wals](https://www.donnywals.com/whats-the-difference-between-binding-and-bindable) — Donny Wals · article catalogue
  **Published:** `2023-06-10T18:18:16+00:00`
  **NeKI brief:** @Binding receives an existing binding whereas @Bindable derives bindings from an observable value; confusing them leads to the wrong ownership model.
- [On Apple’s Guidance for StateObject Initialization | Swiftjective-C](https://swiftjectivec.com/Dependency-Injection-with-State-Object-SwiftUI) — Swiftjective-C · article catalogue
  **Published:** `2023-04-20T00:00:00-05:00`
  **NeKI brief:** Initializes a StateObject with injected dependencies, preserving ownership semantics while making previews and tests deterministic without hidden global services.
- [How to initialize @Binding in SwiftUI | Sarunw](https://sarunw.com/posts/binding-initialization) — Sarunw · article catalogue
  **Published:** `2023-04-19`
  **NeKI brief:** Clarifies initializing SwiftUI views that accept Binding values and the distinction between a binding and its wrapped value. Useful for avoiding underscore-storage mistakes in custom view initializers.
- [How to pop View programmatically in SwiftUI | Sarunw](https://sarunw.com/posts/how-to-pop-view-from-navigation-view-in-swiftui) — Sarunw · article catalogue
  **Published:** `2023-03-22`
  **NeKI brief:** Demonstrates programmatic dismissal from the older NavigationView model using SwiftUI's presentation environment. It is a compatibility reference for pre-NavigationStack code, where route state and modal dismissal have different ownership rules.
- [Passing Data in SwiftUI via the View’s Environment](https://www.createwithswift.com/passing-data-in-swiftui-via-the-views-environment) — Create with Swift · article catalogue
  **Published:** `2023-02-21T15:54:40.000Z`
  **NeKI brief:** Explains passing shared data through SwiftUI's environment instead of manually threading values through every view initializer. Useful for deciding when an ambient dependency improves composition and when explicit ownership or injection remains clearer for testing and navigation boundaries.
- [Modern SwiftUI](https://www.pointfree.co/blog/posts/99-modern-swiftui) — Point-Free · article catalogue
  **Published:** `2023-01-27T00:00:00Z`
  **NeKI brief:** Presents a modern SwiftUI architecture built around state, bindings, and composition rather than imperative view controllers. Useful as a conceptual reference when simplifying older SwiftUI code.
- [Renaming Toolbar Navigation Title](https://useyourloaf.com/blog/renaming-toolbar-navigation-title) — Use Your Loaf · article catalogue
  **Published:** `2023-01-09T10:46:04+00:00`
  **NeKI brief:** Uses a binding passed to navigationTitle with inline display mode to let users edit a title directly in the toolbar. It is a compact alternative to duplicating a title field, with the model binding remaining the source of truth.
- [Unwrap Swift optional value in Switch case | Sarunw](https://sarunw.com/posts/optional-binding-switch-case) — Sarunw · article catalogue
  **Published:** `2023-01-01`
  **NeKI brief:** Combines optional binding with switch cases to unwrap values at the branch boundary, keeping success and nil handling explicit without force casts.
- [Providing a default value for a SwiftUI Binding – Donny Wals](https://www.donnywals.com/providing-a-default-value-for-a-swiftui-binding) — Donny Wals · article catalogue
  **Published:** `2022-11-15T09:02:28+00:00`
  **NeKI brief:** A binding default adapts optional model state for controls that require a value, but fallback writes need a clear decision about whether they persist.
- [Adaptive Programmatic Navigation in SwiftUI](https://fatbobman.com/en/posts/adaptive-navigation-scheme) — Fatbobman · article catalogue
  **Published:** `2022-11-15T00:20:00.000Z`
  **NeKI brief:** Adaptive programmatic navigation coordinates selection state with different navigation containers and size classes. The design is useful for preventing push, split-view, and restoration paths from drifting into separate sources of truth.
- [How to dismiss fullScreenCover in SwiftUI | Sarunw](https://sarunw.com/posts/swiftui-dismiss-fullscreencover) — Sarunw · article catalogue
  **Published:** `2022-11-07`
  **NeKI brief:** Dismisses fullScreenCover through SwiftUI presentation state, avoiding parent view mutation and preserving the modal ownership boundary for every presentation path.
- [Should we manually call @StateObject initializer | Sarunw](https://sarunw.com/posts/manually-initialize-stateobject) — Sarunw · article catalogue
  **Published:** `2022-11-02`
  **NeKI brief:** Examines manual StateObject initialization, clarifying that stable ownership and initialization timing matter more than recreating injected inputs on render.
- [Presenting Sheets: Item, or a Boolean Binding? | Swiftjective-C](https://swiftjectivec.com/SwiftUI-sheet-present-item-vs-toggle) — Swiftjective-C · article catalogue
  **Published:** `2022-10-25T00:00:00-05:00`
  **NeKI brief:** item-based sheet presentation ties visibility to optional model identity, avoiding separate Boolean and payload state that can drift out of sync.
- [SwiftUI’s StateObject and ObservedObject - The Key Differences](https://fatbobman.com/en/posts/stateobject_and_observedobject) — Fatbobman · article catalogue
  **Published:** `2022-10-11T00:12:00.000Z`
  **NeKI brief:** StateObject owns and preserves an observable reference across view recreation, while ObservedObject observes one supplied by another owner. The distinction is a direct diagnostic for duplicate initialization and unexpectedly reset SwiftUI models.
- [How to dismiss sheet in SwiftUI | Sarunw](https://sarunw.com/posts/swiftui-dismiss-sheet) — Sarunw · article catalogue
  **Published:** `2022-10-10`
  **NeKI brief:** Dismisses a SwiftUI sheet through presentation state, preserving modal ownership instead of reaching into parent navigation state or changing unrelated routes.
- [Testing SwiftUI Bindings in Xcode Previews | Swiftjective-C](https://swiftjectivec.com/Testing-SwiftUI-Bindings-in-Xcode-Previews) — Swiftjective-C · article catalogue
  **Published:** `2022-09-01T00:00:00-05:00`
  **NeKI brief:** Previews can exercise binding-driven states with controllable sample data, making interaction variants visible before writing a full UI test.
- [New if let shorthand for optional binding | Sarunw](https://sarunw.com/posts/if-let-shorthand) — Sarunw · article catalogue
  **Published:** `2022-07-04`
  **NeKI brief:** Uses Swift's if-let shorthand for optional binding, reducing repeated variable names while retaining explicit nil control flow in branches.
- [Using NavigationLink programmatically based on binding in SwiftUI](https://www.avanderlee.com/swiftui/navigationlink-programmatically-binding) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-14T07:58:22+00:00`
  **NeKI brief:** Shows binding-driven NavigationLink routing in SwiftUI, including activating a destination from optional state and clearing that state on dismissal. The pattern is useful for replacing imperative navigation flags with data-driven presentation.
- [Rendering SwiftUI views within UITableView or UICollectionView cells on iOS 16 | Swift by Sundell](https://www.swiftbysundell.com/articles/rendering-swiftui-views-within-uitableview-or-uicollectionview) — Swift by Sundell · article catalogue
  **Published:** `2022-06-07`
  **NeKI brief:** Embeds SwiftUI views in UITableView or UICollectionView cells. Use it for incremental UIKit modernization while preserving reuse, sizing, and cell lifecycle behavior.
- [Q&A: When does the order of SwiftUI modifiers matter, and why? | Swift by Sundell](https://www.swiftbysundell.com/questions/swiftui-modifier-order) — Swift by Sundell · article catalogue
  **Published:** `2022-05-07`
  **NeKI brief:** Uses concrete SwiftUI examples to show why modifier order can change the resulting view hierarchy, layout, and rendering. Follow it when a seemingly equivalent chain produces different padding, backgrounds, or hit-testing behavior.
- [@Published risks and usage explained with code examples - SwiftLee](https://www.avanderlee.com/swiftui/published-property-wrapper) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-03-01T08:54:28+00:00`
  **NeKI brief:** Explains that @Published emits from willSet, so subscribers can see the new value while the owning property still reads the old one. This timing matters when updating UI or combining publishers with imperative state.
- [@StateObject vs. @ObservedObject: The differences explained - SwiftLee](https://www.avanderlee.com/swiftui/stateobject-observedobject-differences) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-02-22T09:07:26+00:00`
  **NeKI brief:** Contrasts @StateObject's view-owned lifetime with @ObservedObject's externally owned reference. The distinction prevents model recreation during SwiftUI redraws and clarifies which view constructs observable state.
- [@EnvironmentObject explained for sharing data between views in SwiftUI](https://www.avanderlee.com/swiftui/environmentobject) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-02-01T08:53:05+00:00`
  **NeKI brief:** Demonstrates injecting an ObservableObject through SwiftUI's environment and reading it in descendants without forwarding properties through every initializer. It also highlights the runtime failure when a required object is missing.
- [Using NSUbiquitousKeyValueStore with SwiftUI](https://fatbobman.com/en/posts/nsubiquitouskeyvaluestore) — Fatbobman · article catalogue
  **Published:** `2021-12-13T00:12:00.000Z`
  **NeKI brief:** NSUbiquitousKeyValueStore synchronizes small preference values through iCloud, with asynchronous updates and conflict considerations. Follow it when deciding whether lightweight cross-device settings belong here or in document/database sync.
- [Programmatic navigation in SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-programmatic-navigation) — Swift by Sundell · article catalogue
  **Published:** `2021-11-11`
  **NeKI brief:** Builds programmatic SwiftUI navigation from state. Use it when a feature must route after async work or a deep link instead of only after a user tap.
- [Stacking views in SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/tips/stacking-views-in-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Composes SwiftUI stacks to express layout hierarchy, clarifying when container choice affects alignment, spacing, adaptive behavior, and readability.
- [Optional SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/tips/optional-swiftui-views) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Makes a SwiftUI child view optional with generic content and builder overloads, preserving a single container API. Generic inference and empty content behavior need explicit tests to avoid surprising layout changes.
- [Defining custom option sets | Swift by Sundell](https://www.swiftbysundell.com/tips/defining-custom-option-sets) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses OptionSet for combinable flags while retaining type safety and expressive membership checks. Reserve flags for independent boolean capabilities; mutually exclusive state is clearer as an enum.
- [A first look at SwiftUI’s new StateObject property wrapper | Swift by Sundell](https://www.swiftbysundell.com/tips/a-first-look-at-swiftui-stateobject) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces StateObject for owning an observable reference model across SwiftUI body recomputation. Ownership differs from ObservedObject; instantiate once at the appropriate view boundary to avoid resetting state.
- [A guide to SwiftUI’s state management system | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-state-management-guide) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Provides a state-management guide for SwiftUI. Use it when choosing local state, bindings, observable objects, or environment propagation based on actual ownership.
- [SwiftUI and UIKit interoperability - Part 2 | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-and-uikit-interoperability-part-2) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Extends SwiftUI/UIKit interoperability with representable lifecycle and coordination patterns. Bridges should translate state deliberately in both directions and avoid treating either framework as a passive wrapper.
- [Swift sequences: The art of being lazy | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-sequences-the-art-of-being-lazy) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains lazy Swift sequences as deferred transformations that avoid intermediate allocation until iteration. Laziness can improve pipelines, but deferred work and retained inputs should be obvious to callers.
- [Rendering textured views with SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/rendering-textured-views-with-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Renders textured SwiftUI views using composable drawing and visual layers instead of bitmap-only backgrounds. Keep textures lightweight and ensure contrast and performance remain acceptable during scrolling.
- [Learning SwiftUI by building tools and prototypes | Swift by Sundell](https://www.swiftbysundell.com/articles/learning-swiftui-by-building-tools-and-prototypes) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses small tools and prototypes to learn SwiftUI interactions before applying them to a production feature. Experiments reveal API behavior, while accessibility, state ownership, and performance still need product validation.
- [Combining value and reference types in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/combining-value-and-reference-types-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Combines value and reference types according to ownership and mutation-sharing needs. Values model independent state; references suit identity or shared coordination with explicit synchronization.
- [Bindable values in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/bindable-values-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** A bindable value connects model changes to UI updates and can transform values at the binding boundary. Define ownership and cancellation explicitly so automatic observation does not retain views or silently deliver changes after the consumer is gone.
- [Bindable SwiftUI list elements | Swift by Sundell](https://www.swiftbysundell.com/articles/bindable-swiftui-list-elements) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Create two-way bindings to collection elements by preserving stable identity and deriving each element binding from the collection's source of truth. Prefer SwiftUI's newer element-binding syntax when available; custom index bindings need careful mutation handling.
- [Avoiding massive SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/articles/avoiding-massive-swiftui-views) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Discusses decomposing large SwiftUI views by extracting stateful responsibilities and reusable subviews. Use it when a body becomes difficult to reason about and architectural boundaries should improve testability without arbitrary file splitting.
- [Passing Data between Views in SwiftUI using @State and @Binding](https://www.createwithswift.com/tutorial-passing-data-between-views-in-swiftui-using-state-and-binding) — Create with Swift · article catalogue
  **Published:** `2021-09-10T12:30:00.000Z`
  **NeKI brief:** Shows passing mutable data between SwiftUI views with State and Binding. Keep ownership at the source of truth and project bindings only to controls that need mutation.
- [The Composable Architecture ❤️ SwiftUI Bindings](https://www.pointfree.co/blog/posts/63-the-composable-architecture-%EF%B8%8F-swiftui-bindings) — Point-Free · article catalogue
  **Published:** `2021-09-06T05:00:00Z`
  **NeKI brief:** Composable Architecture bindings route UI edits through actions and reducer state instead of mutating model references directly. The integration keeps effects and validation testable while adding explicit binding case definitions.
- [Rebuilding SwiftUI's Redux-like State Container with Async-Await](https://fatbobman.com/en/posts/async-await-store) — Fatbobman · article catalogue
  **Published:** `2021-09-06T03:05:00.000Z`
  **NeKI brief:** An async/await store wrapper turns callback-based persistence or service work into structured tasks with clear cancellation and error flow. The design helps prevent completion handlers from leaking into model state management.
- [What’s new in Xcode 13? – Hacking with Swift](https://www.hackingwithswift.com/articles/236/whats-new-in-xcode-13) — Hacking with Swift articles · article catalogue
  **Published:** `2021-06-10T20:22:54+00:00`
  **NeKI brief:** Summarizes Xcode 13 changes. Use it as historical context when supporting projects introduced during that toolchain transition.
- [FocusedValue and FocusedBinding property wrappers in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2021/03/03/focusedvalue-and-focusedbinding-property-wrappers-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2021-03-03T00:00:00+00:00`
  **NeKI brief:** FocusedValue and FocusedBinding route context through the active SwiftUI focus chain. Use them for commands and detail actions that depend on the selected editor, defining sensible behavior when no value is focused.
- [App architecture basics in SwiftUI, Part 2: SwiftUI's natural pattern | Cocoa with Love](https://www.cocoawithlove.com/blog/swiftui-natural-pattern.html) — Cocoa with Love · article catalogue
  **Published:** `2021-01-19`
  **NeKI brief:** A minimalist SwiftUI app naturally separates view descriptions, state, and side effects; the article uses those roles to explain when adding a conventional controller would only reintroduce ceremony.
- [TextField in SwiftUI | Sarunw](https://sarunw.com/posts/textfield-in-swiftui) — Sarunw · article catalogue
  **Published:** `2021-01-06`
  **NeKI brief:** Introduces SwiftUI TextField through data binding, editing callbacks, formatted input, validation states, and custom styling. Sarunw contrasts the control with UIKit’s UITextField and demonstrates how state flows into and out of the field before refining its appearance.
- [Attributed Strings with SwiftUI - The SwiftUI Lab](https://swiftui-lab.com/attributed-strings-with-swiftui) — SwiftUI Lab · article catalogue
  **Published:** `2020-11-09T16:00:41+00:00`
  **NeKI brief:** Explores attributed strings in SwiftUI text rendering. Use it when one text block needs multiple styles or links while preserving localization and dynamic typography.
- [3 lesser-known ways of using Swift enums | Sarunw](https://sarunw.com/posts/lesser-known-ways-of-using-swift-enums) — Sarunw · article catalogue
  **Published:** `2020-09-14`
  **NeKI brief:** Covers compound enum cases with value bindings, pattern matching through if or guard case, and optionals as enums. These patterns help replace nested switch or optional-unwrapping code with branches that state the exact case and associated data being handled.
- [@FocusedBinding Overview](https://fatbobman.com/en/posts/focusedbinding) — Fatbobman · article catalogue
  **Published:** `2020-07-05T04:00:00.000Z`
  **NeKI brief:** FocusedBinding exposes a binding through the focused view hierarchy using a FocusedValueKey, allowing commands to affect the current editor without manual view traversal. It is context-sensitive, so callers must tolerate no focused value or changing focus.
- [The difference between @StateObject, @EnvironmentObject, and @ObservedObject in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/07/02/the-difference-between-stateobject-environmentobject-and-observedobject-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-07-02T00:00:00+00:00`
  **NeKI brief:** Distinguishes StateObject, ObservedObject, and EnvironmentObject ownership. Use it when a reference model's creation, injection, and lifetime must remain predictable across view updates.
- [New property wrappers in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/06/29/new-property-wrappers-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-06-29T00:00:00+00:00`
  **NeKI brief:** New SwiftUI property wrappers divide ownership, environment access and observable state. The article is useful for selecting the wrapper that matches lifetime rather than fixing state loss with arbitrary annotations.
- [SwiftUI 2.0 —— Research on @StateObject](https://fatbobman.com/en/posts/stateobject) — Fatbobman · article catalogue
  **Published:** `2020-06-26T04:00:00.000Z`
  **NeKI brief:** StateObject owns an ObservableObject for the lifetime of the view identity, whereas ObservedObject receives ownership from elsewhere. Choose StateObject at the creation boundary; recreating reference state inside transient views loses data and subscriptions.
- [@StateObject vs @ObservedObject: understanding the difference – Donny Wals](https://www.donnywals.com/stateobject-vs-observedobject-understanding-the-difference) — Donny Wals · article catalogue
  **Published:** `2020-06-23T15:27:14+00:00`
  **NeKI brief:** @StateObject creates and retains an observable model for a view's lifetime, whereas @ObservedObject observes externally owned state and must not recreate it.
- [Single Source of Truth in SwiftUI - Is ObservableObject Enough?](https://fatbobman.com/en/posts/observableobject-study) — Fatbobman · article catalogue
  **Published:** `2020-05-17T04:00:00.000Z`
  **NeKI brief:** ObservableObject supports reference-type state propagation, but it does not automatically make a data graph a single source of truth. Inject it at a deliberate boundary and minimize dependent views so object-change notifications do not redraw unrelated interface regions.
- [Binding in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/04/08/binding-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-04-08T00:00:00+00:00`
  **NeKI brief:** SwiftUI Binding projects writable access into child views without copying source state. The guide is useful for preserving one source of truth while validating or transforming edits at the boundary.
- [Open Sourcing Case Paths](https://www.pointfree.co/blog/posts/38-open-sourcing-case-paths) — Point-Free · article catalogue
  **Published:** `2020-02-04T07:00:00Z`
  **NeKI brief:** Case paths provide extraction and embedding operations for enum cases, enabling generic navigation and composition over sum types. The library makes case-focused APIs reusable while preserving explicit failure when a case does not match.
- [Data in SwiftUI, Part 3: Tools | Sarunw](https://sarunw.com/posts/data-in-swiftui-3) — Sarunw · article catalogue
  **Published:** `2019-10-15`
  **NeKI brief:** Introduces SwiftUI's data flow concepts and explains why state ownership matters in declarative views. Follow it when deciding where observable data belongs and how bindings should cross view boundaries.
- [SwiftUI and State Management Corrections](https://www.pointfree.co/blog/posts/30-swiftui-and-state-management-corrections) — Point-Free · article catalogue
  **Published:** `2019-07-30T06:00:00Z`
  **NeKI brief:** Corrections to SwiftUI state guidance are valuable because ownership and identity mistakes can create stale or duplicated UI. The article routes readers to revised reasoning rather than preserving an obsolete pattern.
- [Animations in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2019/06/26/animations-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2019-06-26T00:00:00+00:00`
  **NeKI brief:** SwiftUI animations interpolate view changes from state transitions and transactions. The guide is useful for locating animation at the state boundary, avoiding animations that accidentally affect unrelated updates.
- [Understanding Property Wrappers in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2019/06/12/understanding-property-wrappers-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2019-06-12T00:00:00+00:00`
  **NeKI brief:** Property wrappers explain how SwiftUI stores, projects and observes values. The article is useful for understanding wrapper lifetime, rather than using annotations as a trial-and-error fix for view updates.
- [Introducing CwlViews | Cocoa with Love](https://www.cocoawithlove.com/blog/introducing-cwlviews.html) — Cocoa with Love · article catalogue
  **Published:** `2019-04-28`
  **NeKI brief:** Introduces CwlViews as a declarative Swift wrapper around UIKit view construction. Use it to compare typed, compositional view descriptions with SwiftUI and assess the trade-offs in an incremental UIKit codebase.
- [Swift Tip: Bindings with KVO and Key Paths · objc.io](https://www.objc.io/blog/2018/04/24/bindings-with-kvo-and-keypaths) — objc.io · article catalogue
  **Published:** `2018-4-24`
  **NeKI brief:** Key paths and KVO can create bindings between compatible observable properties in Cocoa code. Use explicit observation lifetime and threading rules, and prefer modern observation mechanisms where deployment targets permit them.
- [Model-View-Controller without the Controller | Cocoa with Love](https://www.cocoawithlove.com/blog/mvc-without-the-c.html) — Cocoa with Love · article catalogue
  **Published:** `2018-01-20`
  **NeKI brief:** CwlViews turns view construction into a unidirectional pipeline, so state changes flow without UIViewController subclasses; navigation and imperative escape hatches remain the main trade-off.
- [Looking at Model-View-Controller in Cocoa | Cocoa with Love](https://www.cocoawithlove.com/blog/mvc-and-cocoa.html) — Cocoa with Love · article catalogue
  **Published:** `2017-02-28`
  **NeKI brief:** Traces Cocoa MVC from its Smalltalk roots through Apple's implementation and highlights where the pattern's boundaries become weak. Use it for architecture context when deciding whether a new feature needs clearer state or presentation separation.
- [Xcode Key Bindings & Gestures - NSHipster](https://nshipster.com/xcode-key-bindings-and-gestures) — NSHipster · article catalogue
  **Published:** `2013-09-30T00:00:00-07:00`
  **NeKI brief:** Xcode key bindings and gestures can reduce repetitive editing friction. Use team-neutral conventions for shared instructions and keep personalized shortcuts documented only when they affect reproducible project workflows.
- [iOS 7 - NSHipster](https://nshipster.com/ios7) — NSHipster · article catalogue
  **Published:** `2013-09-23T00:00:00-07:00`
  **NeKI brief:** This iOS 7 API tour covers Base64 data encoding, URL components, NSProgress, metadata capture, Safari Reading List, speech synthesis and distance formatting. Use it as legacy context while replacing obsolete patterns with current frameworks.
- [Custom UI Bindings in Interface Builder | Cocoa with Love](https://www.cocoawithlove.com/2010/03/custom-ui-bindings-in-interface-builder.html) — Cocoa with Love · article catalogue
  **Published:** `2010-03-15`
  **NeKI brief:** Custom Interface Builder bindings connect key paths to controls, reducing glue code while making naming and observation contracts implicit. The article helps weigh binding convenience against runtime debugging difficulty.
- [Designing a view with Bindings (UITableView on the Mac) | Cocoa with Love](https://www.cocoawithlove.com/2010/03/designing-view-with-bindings.html) — Cocoa with Love · article catalogue
  **Published:** `2010-03-10`
  **NeKI brief:** Cocoa bindings can connect a UITableView to model values through controllers and key paths, reducing glue code. The design is useful when evaluating observation-driven UI against the debugging opacity of implicit wiring.
- [Multiple copy buffers, cursor and tab key tricks in Xcode | Cocoa with Love](https://www.cocoawithlove.com/2009/12/multiple-copy-buffers-cursor-and-tab.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-12`
  **NeKI brief:** Multiple copy buffers require explicit responder routing, pasteboard selection, and cursor state rather than assuming one global clipboard. The example helps design editor interactions with deterministic command behavior.
- [Key Value Information | Cocoa with Love](https://www.cocoawithlove.com/2008/07/key-value-information.html) — Cocoa with Love · article catalogue
  **Published:** `2008-07-27`
  **NeKI brief:** KVC dynamically resolves accessor methods but does not directly expose an object's complete supported-key contract. Inspecting classes and accessors can reveal likely keys, yet dynamic resolution means runtime behavior remains more authoritative than reflection alone.
- [How to use SceneDelegate in SwiftUI](https://tanaschita.com/swiftui-scenedelegate) — Tanaschita · article catalogue
  **NeKI brief:** Bridges scene lifecycle behavior into SwiftUI through a scene delegate integration. Useful when an application still needs UIKit lifecycle hooks for notifications, deep links, or window coordination.
- [Migrating to the Observation framework in SwiftUI](https://tanaschita.com/swiftui-observation-migrating-to-observation) — Tanaschita · article catalogue
  **NeKI brief:** Walks through migrating SwiftUI models from ObservableObject to Observation, including property wrappers and ownership changes. Useful for an incremental migration that keeps view dependencies testable.
- [Understanding the Bindable property wrapper in SwiftUI](https://tanaschita.com/swiftui-observation-bindable) — Tanaschita · article catalogue
  **NeKI brief:** Clarifies that an @Observable model can be read directly by a child view, but a child needing writable bindings must introduce @Bindable around that model. The wrapper exposes projected properties such as $model.name without reverting to ObservableObject ownership patterns.
- [Swift optionals cheat sheet](https://tanaschita.com/swift-optionals-cheat-sheet) — Tanaschita · article catalogue
  **NeKI brief:** The optional cheat sheet contrasts unwrapping, defaulting, and propagation, making absence-handling choices explicit instead of hiding them behind force casts.
- [Safe array subscription in Swift](https://tanaschita.com/swift-basics-safe-array-subscription) — Tanaschita · article catalogue
  **NeKI brief:** A safe array subscript returns an optional instead of trapping on an invalid index. Follow it when boundary input is expected, but keep silent absence distinct from a programming error that should still fail loudly.
- [How to manually subscribe to changes of SwiftUI's @Observable objects](https://tanaschita.com/20230822-observation-framework-subscribe-to-changes) — Tanaschita · article catalogue
  **NeKI brief:** Observation allows manual subscription to changes from @Observable models. Follow it to understand registrar-driven updates and when explicit observation is justified instead of relying on SwiftUI’s automatic tracking.
- [The difference between @StateObject and @ObservedObject in SwiftUI](https://tanaschita.com/20230731-stateobject-observedobject-swiftui) — Tanaschita · article catalogue
  **NeKI brief:** The StateObject versus ObservedObject distinction explains ownership and recreation across SwiftUI redraws. It is essential when diagnosing lost state, especially where a view creates versus receives its observable model.
- [How to map a SwiftUI state to a binding of a different type](https://tanaschita.com/20230605-swiftui-state-binding-different-types) — Tanaschita · article catalogue
  **NeKI brief:** A custom SwiftUI Binding maps state through a getter and setter of different types. The article is useful for adapting controls without duplicating source of truth, provided conversion failures remain explicit.
- [Understanding SwiftUI Preferences](https://peterfriese.dev/blog/2025/swiftui-preferences-swift6) — Peter Friese articles · article catalogue
  **NeKI brief:** Explains SwiftUI Preferences as an upward data channel from child views to ancestors, with Swift 6 examples. It is useful for designing reusable components that report measurements or actions without tight parent-child coupling.
- [Previewing Stateful SwiftUI Views](https://peterfriese.dev/blog/2022/swiftui-previews-interactive) — Peter Friese articles · article catalogue
  **NeKI brief:** Shows how to supply mutable preview state for views that depend on Binding, turning Xcode previews into an interactive harness. The setup is useful for exercising UI behavior without launching the full application.
- [Building Dynamic Lists in SwiftUI](https://peterfriese.dev/blog/2021/swiftui-listview-part2) — Peter Friese articles · article catalogue
  **NeKI brief:** Builds a dynamic SwiftUI List with asynchronous loading, pull-to-refresh, searching, and editable rows. The example illustrates how list identity and state updates must cooperate when remote data changes underneath active editing.
- [SwiftUI List Bindings](https://peterfriese.dev/blog/2021/swiftui-list-item-bindings-behind-the-scenes) — Peter Friese articles · article catalogue
  **NeKI brief:** Explains how SwiftUI derives bindings for individual collection elements and why stable identity matters when rows mutate. The discussion helps diagnose disappearing edits or index-based binding bugs in editable lists.
- [SwiftUI, Combine, and Firebase](https://peterfriese.dev/blog/2020/replicating-reminder-swiftui-firebase-part1) — Peter Friese articles · article catalogue
  **NeKI brief:** Combining SwiftUI, Combine, and Firebase requires keeping publishers for remote state separate from view-local mutations. The sample's layering makes asynchronous updates observable while retaining a clear place for authentication and persistence policy.
- [How to be a model — and successful — remote team member](https://martiancraft.com/blog/2022/11/successful-remote-teammember) — MartianCraft · article catalogue
  **NeKI brief:** Remote-team practices make communication cadence, visible progress, and asynchronous handoffs explicit. Follow it for delivery-process improvements that reduce coordination uncertainty in distributed engineering teams.
- [Creating a Component & Using Binding in SwiftUI](https://martiancraft.com/blog/2022/10/swiftui-reusable-components) — MartianCraft · article catalogue
  **NeKI brief:** Builds an animated SwiftUI card component whose state is controlled through Binding, demonstrating how reusable views expose mutation without owning the source of truth. The pattern helps separate presentation from app-level state transitions.
- [SwiftUI Binding Tips — Chris Eidhof](https://chris.eidhof.nl/post/swiftui-binding-tricks) — Chris Eidhof · article catalogue
  **NeKI brief:** Shows how dynamic member lookup and small transformations can make SwiftUI bindings easier to adapt. Use it when deriving focused bindings such as an inverted Boolean without repetitive closure code.
- [Bindings — Chris Eidhof](https://chris.eidhof.nl/post/binding-with-get-set) — Chris Eidhof · article catalogue
  **NeKI brief:** Compares key-path-derived SwiftUI bindings with manually constructed Binding(get:set:) values and explains behavioral differences that affect view updates and animation. Use it when diagnosing custom-binding surprises rather than assuming both forms are interchangeable.
- [Weeknotes № 25 — Chris Eidhof](https://chris.eidhof.nl/post/2023-25) — Chris Eidhof · article catalogue
  **NeKI brief:** A post-launch update on a new Thinking in SwiftUI chapter about state and bindings, supported by custom diagrams. Useful for understanding the book's explanation strategy and evolving coverage.

## Newsletter and related leads

- [Supporting undo and redo in SwiftUI](https://tanaschita.com/swiftui-undo-redo?ref=createwithswift.com) — Create with Swift · Issue 131 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-12-11T17:30:00.000Z`
  **NeKI brief:** Makes a color edit reversible with the environment's UndoManager. Calling the same model method during undo registers its inverse as redo, and manager notifications refresh the availability of custom controls.
- [Mastering Pickers in SwiftUI: Every Style, With Examples](https://mzeeshan.me/blog/mastering-swiftui-pickers?ref=createwithswift.com) — Create with Swift · Issue 130 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-12-04T17:00:00.000Z`
  **NeKI brief:** Demonstrates how SwiftUI Picker changes shape with styles such as wheel, menu, segmented, and navigation link, including the selection and tagging code shared across those examples.
- [A Dismantled NSHostingView Can Still Create Its View Again](https://l.fatbobman.com/w0159-05) — Fatbobman’s Swift Weekly · Issue 159 — Article · Topics: macOS & AppKit · Observation & State Management · SwiftUI
  **Published:** `2026-10-26T12:04:07.007Z`
  **NeKI brief:** Diagnoses nested NSHostingView content being recreated after its outer representable is dismantled, stealing a shared terminal view. Uses a minimal reproduction to justify explicit hosting-view teardown and recoverable ownership based on live windows.
- [When to Use a View Model in SwiftUI (and When It's Overkill)](https://www.swiftyplace.com/blog/mvvm-view-model-use-case) — Those Who Swift · Issue 289 — Article · Topics: Architecture · Observation & State Management · SwiftUI
  **Published:** `2026-10-21T21:27:18.079Z`
  **NeKI brief:** Weighs SwiftUI view models against their maintenance cost using concrete screens. A theme editor earns a shared store through coordinated mutations, persistence, and lifetime, while static content does not justify another layer.
- [SwiftUI state management best practices](https://salari.dev/writing/swiftui-state-management-best-practices) — SwiftUI Weekly · SwiftUI Weekly - Issue #242 — Article · Topics: Architecture · Observation & State Management · SwiftUI
  **Published:** `2026-10-12T10:37:23.167Z`
  **NeKI brief:** Chooses SwiftUI state storage by source of truth, lifetime, mutation authority, and persistence. Shows how unnecessary bindings, duplicated derived values, and broad observable reads create bugs or excessive updates, with feature-model examples.
- [Abstracting SwiftUI state with scopes](https://l.fatbobman.com/w0153-06) — Fatbobman’s Swift Weekly · Issue 153 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-09-14T12:04:34.663Z`
  **NeKI brief:** Develops a scoped approach to SwiftUI state that combines local values, environment dependencies, and observable models while remaining controllable from previews, navigation flows, and external callers.
- [ScopedState](https://github.com/auramagi/swift-scoped-state) — Fatbobman’s Swift Weekly · Issue 153 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-09-14T12:04:34.663Z`
  **NeKI brief:** Implements statically declared SwiftUI state scopes that connect local view state to external observable sources while supporting controlled setup for previews, navigation, and testing.
- [Multiplatform Swift, with C++ dependencies via XCFramework, apt and vcpkg](https://l.fatbobman.com/w0152-04) — Fatbobman’s Swift Weekly · Issue 152 — Article · Topics: Dependency Injection · Swift · Systems Programming
  **Published:** `2026-09-07T12:03:43.098Z`
  **NeKI brief:** Builds one Swift package around a C++ dependency across macOS, Linux, and Windows using XCFramework, apt, and vcpkg respectively. It exposes the packaging trade-offs behind a nominally shared API.
- [SwiftUI data dependencies and their effect on view updates](https://nilcoalescing.com/blog/SwiftUIDataDependenciesAndTheirEffectOnViewUpdates?ref=ioscodereview.com) — iOS Code Review · Issue 85 — Article · Topics: Dependency Injection · Swift · SwiftUI
  **Published:** `2026-09-01T18:37:07.000Z`
  **NeKI brief:** Distinguishes how stored inputs, State, Binding, environment values, Observable models, and ObservableObject subscriptions trigger SwiftUI updates. Use it to diagnose invalidation from actual body reads rather than wrapper names alone.
- [withContinuousObservation in Swift](https://livsycode.com/swift/withcontinuousobservation-in-swift) — SwiftLee Weekly · Issue 338 — Article · Topics: Observation & State Management · Swift
  **Published:** `2026-08-25T14:06:16.000Z`
  **NeKI brief:** Explains iOS 27’s withContinuousObservation(options:apply:) for non-View consumers that must re-register dependencies after each change, contrasting it with one-shot withObservationTracking.
- [SwiftTUI: Building Terminal Interfaces the SwiftUI Way](https://l.fatbobman.com/w0150-8) — Fatbobman’s Swift Weekly · Issue 150 — Article · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-08-24T12:03:48.210Z`
  **NeKI brief:** Provides a beta Swift framework that maps SwiftUI-style views, state, focus, gestures, layout, and animation onto terminal cells. It supports native macOS, Linux, and Windows binaries plus browser/WASI and native-host variants, with partial redraws and TTY-free frame testing.
- [The Anatomy of a Reusable SwiftUI View](https://alexanderweiss.dev/blog/2026-07-12-the-anatomy-of-a-reusable-swiftui-view) — iOS Dev Weekly · Issue 759 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `17th July 2026`
  **NeKI brief:** Examines how SwiftUI view responsibilities, inputs, and composition boundaries affect reuse. Useful when extracting components that remain readable, previewable, and stable under changing state.
- [Custom bindings in SwiftUI: closures vs subscripts](https://nilcoalescing.com/blog/CustomBindingsInSwiftUIClosuresVsSubscripts?ref=ioscodereview.com) — iOS Code Review · Issue 82 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-07-14T19:04:53.000Z`
  **NeKI brief:** Compares closure-based and subscript-based custom Bindings in SwiftUI, including how each expresses read and write access. Use it when designing reusable bindings and choosing an approach that keeps transformations clear, composable, and maintainable.
- [Equatable properties in @Observable classes](https://nilcoalescing.com/blog/EquatablePropertiesInObservableClasses?ref=ioscodereview.com) — iOS Code Review · Issue 82 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-07-14T19:04:53.000Z`
  **NeKI brief:** Explains using equatable properties to limit Observation invalidation in reference types. Useful when expensive SwiftUI views depend on models whose unrelated mutations should not trigger recomputation.
- [Custom bindings in SwiftUI: closures vs subscripts](https://nilcoalescing.com/blog/CustomBindingsInSwiftUIClosuresVsSubscripts?ref=createwithswift.com) — Create with Swift · Issue 115 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-07-10T15:00:44.000Z`
  **NeKI brief:** Compares closure-based and subscript-based custom Bindings in SwiftUI, including how each expresses read and write access. Use it when designing reusable bindings and choosing an approach that keeps transformations clear, composable, and maintainable.
- [SwiftUI: Observable Macro Under The Hood](https://www.nsvasilev.com/posts/swiftui-observable-macro) — Those Who Swift · Issue 270 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2026-06-10`
  **NeKI brief:** Peels back SwiftUI’s Observable macro expansion, showing the generated observation machinery behind an @Observable model. Useful when diagnosing tracking behavior, deciding which properties need observation, or explaining macro-generated code to a team.
- [Core Data + Observation: From Property-Level Reactivity to a Freer Mental Model](https://fatbobman.com/en/posts/core-data-observation-freer-mental-model?ref=createwithswift.com) — Create with Swift · Issue 110 — Article · Topics: Core Data · Persistence & Synchronisation · Swift
  **Published:** `2026-06-06T14:00:23.000Z`
  **NeKI brief:** Explains how Core Data observation shifts from property-level change tracking toward a broader data-flow model, clarifying where SwiftUI invalidation and persistence boundaries meet.
- [Why Your @Observable Class init Runs Multiple Times in SwiftUI?](https://livsycode.com/swiftui/why-your-observable-class-init-runs-multiple-times-in-swiftui) — Those Who Swift · Issue 255 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-02-25`
  **NeKI brief:** Artem explains why a SwiftUI @Observable class’s initializer can run multiple times, how SwiftUI recreates view structs and re-evaluates default @State values, and how to avoid unintended repeated work.
- [SwiftUI Foundations: Build Great Apps Q&A](https://antongubarenko.substack.com/p/swiftui-foundations-build-great-apps) — Those Who Swift · Issue 254 — Article · Topics: Foundation & Data Formats · Swift · SwiftUI
  **Published:** `2026-02-18`
  **NeKI brief:** Examines SwiftUI Foundations: Build Great Apps Q&A, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [How to Migrate to @Observable Without Breaking Your App](https://swiftandmemes.com/how-to-migrate-to-observable-without-breaking-your-app) — Those Who Swift · Issue 254 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-02-18`
  **NeKI brief:** Examines How to Migrate to @Observable Without Breaking Your App, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [The unexpected @Binding side effect](https://swiftunwrap.com/article/binding-side-effect) — SwiftLee Weekly · Issue 308 — Article · Topics: Developer Tools · Observation & State Management · Swift
  **Published:** `2026-01-27T15:08:00.000Z`
  **NeKI brief:** Presents The unexpected @Binding side effect, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Sidebar Selection in SwiftUI](https://swiftdevjournal.com/posts/sidebar-selection) — Those Who Swift · Issue 248 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2026-01-08`
  **NeKI brief:** Examines Sidebar Selection in SwiftUI, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Why Child State Won’t Update From Parent in SwiftUI](https://fatbobman.com/en/snippet/why-child-state-won-not-update-from-parent-in-swiftui) — Those Who Swift · Issue 246 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-12-24`
  **NeKI brief:** Explains why a child view's @State does not automatically follow later parent changes after initialization. Useful for distinguishing owned local state from bindings and selecting the correct data-flow fix instead of forcing refreshes.
- [Mastering SwiftUI — Free Guide](https://psimas.gumroad.com/l/swiftui?layout=discover&recommended_by=search&_gl=1%2A10g751b%2A_ga%2AODYxNDkzMDQzLjE3NjU2NDU4NjM.%2A_ga_6LJN6D94N6%2AczE3NjU2NDU4NjIkbzEkZzAkdDE3NjU2NDU4NjIkajYwJGwwJGgw) — Those Who Swift · Issue 245 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `2025-12-17`
  **NeKI brief:** Examines Mastering SwiftUI — Free Guide, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Returned For RevisionSE-0283Tuples Conform to `Equatable`, `Comparable`, and `Hashable`](https://github.com/apple/swift-evolution/blob/main/proposals/0283-tuples-are-equatable-comparable-hashable.md) — SwiftLee Weekly · Issue 301 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **Published:** `2025-12-09T15:08:23.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Returned For RevisionSE-0283Tuples Conform to `Equatable`, `Comparable`, and `Hashable`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0501HTML Coverage Report](https://github.com/apple/swift-evolution/blob/main/proposals/0501-swiftpm-html-coverage-report.md) — SwiftLee Weekly · Issue 301 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Swift
  **Published:** `2025-12-09T15:08:23.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0501HTML Coverage Report. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Singletons with Swift Concurrency](https://www.massicotte.org/singletons) — Those Who Swift · Issue 241 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2025-11-20`
  **NeKI brief:** Explains Singletons with Swift Concurrency, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [SwiftUI Redraw System In Depth](https://medium.com/@matgnt/swiftui-redraw-system-in-depth-attributes-recomputation-diffing-and-observation-66b469fdcada) — Those Who Swift · Issue 232 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-09-17`
  **NeKI brief:** Presents a concrete implementation of SwiftUI Redraw System In Depth. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [We Need to Talk About Observation](https://jaredsinclair.com/2025/09/10/observation.html) — Those Who Swift · Issue 232 — Article · Topics: Cross-Platform & Web · Developer Career & Practice · Observation & State Management
  **Published:** `2025-09-17`
  **NeKI brief:** Explains We Need to Talk About Observation, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [We Need to Talk About Observation](https://l.fatbobman.com/w0102-01) — Fatbobman’s Swift Weekly · Issue 102 — Article · Topics: Combine & Reactive Programming · Observation & State Management
  **Published:** `2025-09-15T12:03:30.479Z`
  **NeKI brief:** Challenges common assumptions about Swift Observation and its runtime behavior. Follow it when auditing observable state propagation, invalidation boundaries, and the differences between conceptual model ownership and what a framework actually tracks.
- [AppKitUI](https://l.fatbobman.com/w0102-08) — Fatbobman’s Swift Weekly · Issue 102 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-09-15T12:03:30.479Z`
  **NeKI brief:** Provides an AppKit UI toolkit that simplifies creating and managing NSView content with Swift. Follow it when evaluating reusable macOS UI abstractions that complement SwiftUI without hiding AppKit ownership and lifecycle details.
- [SBSObservation: A Swift Observation Framework Compatible with iOS 12](https://l.fatbobman.com/w0100-08) — Fatbobman’s Swift Weekly · Issue 100 — Article · Topics: Observation & State Management · Performance · Swift
  **Published:** `2025-09-01T12:03:36.183Z`
  **NeKI brief:** Provides a small Swift-macro observation framework for UIKit applications that manages observation lifetimes automatically. Follow it when comparing macro-based observation with manual notification cleanup in projects supporting older iOS versions.
- [similar implementation](https://l.fatbobman.com/w0100-09) — Fatbobman’s Swift Weekly · Issue 100 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-09-01T12:03:36.183Z`
  **NeKI brief:** Provides an open-source observation implementation inspired by SwiftUI’s model, useful for studying how observable state can be reconstructed outside Apple’s framework. Follow it for experimental architecture comparison, not API compatibility guarantees.
- [SwiftPostgresClient](https://github.com/willtemperley/swift-postgres-client) — iOS Dev Tools · iOS Dev Tools: XCFolder, Mocking Star, SwiftPostgresClient — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-07-24T17:41:16.681Z`
  **NeKI brief:** swift-postgres-client supplies a pure-Swift PostgreSQL client, exposing database connectivity without requiring a C driver wrapper. Useful for evaluating async database access in Swift services while checking pooling, TLS, and query-lifecycle needs.
- [Apple's open-sourced Async Algorithms framework](https://github.com/apple/swift-async-algorithms) — SwiftLee Weekly · Issue 272 — Source repository · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** swift-async-algorithms adds reusable asynchronous sequence operators and utilities for Swift concurrency. Use it when async/await code needs throttling, merging, buffering, or other stream composition without reintroducing a full Combine pipeline.
- [AsyncExtensions](https://github.com/sideeffect-io/AsyncExtensions) — SwiftLee Weekly · Issue 272 — Source repository · Topics: Combine & Reactive Programming · Concurrency · Developer Tools
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Points to AsyncExtensions, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [SE-475: Transactional Observation of Values](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0475-observed.md) — SwiftLee Weekly · Issue 272 — Source repository · Topics: Combine & Reactive Programming · Developer Tools · Swift
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Provides the public source repository for SE-0475. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Chris Eidhof](https://m.objc.io/@chris) — Fatbobman’s Swift Weekly · Issue 83 — Article · Topics: Developer Career & Practice · Swift · SwiftUI
  **Published:** `2025-05-12T12:02:48.422Z`
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [The Underground Wrapper Scene10 SwiftUI Property Wrappers and Values You Probably Don’t Know… But ShouldCaptain SwiftUIDanny Bolella](https://captainswiftui.substack.com/p/the-underground-wrapper-scene?ref=createwithswift.com) — Create with Swift · Issue 59 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-05-02T15:00:54.000Z`
  **NeKI brief:** Danny explores lesser-known SwiftUI property wrappers beyond the commonly used @State, @Binding, and @ObservedObject, sharing some of his favorites.
- [How SwiftUI Tracks UI Changes With @Observable (Behind the Scenes)](https://www.youtube.com/watch?v=nw3dnrik9vQ) — Those Who Swift · Issue 211 — Video · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-04-24`
  **NeKI brief:** Reviews How SwiftUI Tracks UI Changes With @Observable (Behind the Scenes). Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [SwiftUI Craftsmanship: State Management](https://captainswiftui.substack.com/p/swiftui-craftsmanship-state-management) — Those Who Swift · Issue 208 — Article · Topics: Developer Career & Practice · Swift · SwiftUI
  **Published:** `2025-04-02`
  **NeKI brief:** Examines state-management craftsmanship in SwiftUI. Useful for checking ownership, data flow, and observable boundaries before a view hierarchy accumulates implicit dependencies.
- [UserDefaults and Observation in SwiftUI: How to Achieve Precise Responsiveness](https://itnext.io/userdefaults-and-observation-in-swiftui-how-to-achieve-precise-responsiveness-2bd8bda1568e) — Those Who Swift · Issue 205 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2025-03-12`
  **NeKI brief:** Examines UserDefaults and Observation in SwiftUI: How to Achieve Precise Responsiveness, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Understanding the Bindable property wrapper in SwiftUI](https://tanaschita.com/swiftui-observation-bindable?ref=createwithswift.com) — Create with Swift · Issue 51 — Article · Topics: Swift · SwiftUI
  **Published:** `2025-03-07T16:16:53.000Z`
  **NeKI brief:** Clarifies that an @Observable model can be read directly by a child view, but a child needing writable bindings must introduce @Bindable around that model. The wrapper exposes projected properties such as $model.name without reverting to ObservableObject ownership patterns.
- [Using SwiftGodot: Godot on iPad](https://youtu.be/irVRaTj0SGU) — iOS Dev Weekly · Issue 688 — Video · Topics: Graphics, Media & Games · Observation & State Management · Swift
  **Published:** `22nd November 2024`
  **NeKI brief:** Examines Bringing Godot to the iPad has been a fabulous and fun adventure.In this talk I will discuss both the technical challenges imposed by the platform as well as. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift bindings](https://github.com/migueldeicaza/SwiftGodot) — iOS Dev Weekly · Issue 688 — Source repository · Topics: Developer Tools · Observation & State Management · Swift
  **Published:** `22nd November 2024`
  **NeKI brief:** I’ve been curious about Godot for a long time now. I got even more curious when Miguel de Icaza started working on Swift bindings for it. If you’re also curious then you should watch him giving this presentation from GodotCon 2024. I did, and thoroughly…
- [GodotCon 2024](https://conference.godotengine.org/2024) — iOS Dev Weekly · Issue 688 — Article · Topics: Developer Community & Business · Graphics, Media & Games · Observation & State Management
  **Published:** `22nd November 2024`
  **NeKI brief:** Examines GodotCon Berlin October 12-13. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Secrets to Success With @MainActor](https://www.hackingwithswift.com/quick-start/concurrency/how-to-use-mainactor-to-run-code-on-the-main-queue?ref=ioscodereview.com) — iOS Code Review · Issue 73 — Article · Topics: App Services & Extensions · Concurrency · Observation & State Management
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Examines this article by Paul Hudson in the context of Concurrency and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Preview SwiftUI views with bindings using @Previewable](https://nilcoalescing.com/blog/PreviewSwiftUIViewsWithBindings?ref=createwithswift.com) — Create with Swift · Issue 36 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-11-15T15:53:25.000Z`
  **NeKI brief:** Shows how Xcode 16's @Previewable macro supplies local mutable state so SwiftUI previews can exercise views that require bindings.
- [@ObservableDefaults](https://github.com/fatbobman/ObservableDefaults) — Fatbobman’s Swift Weekly · Issue 53 — Source repository · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-10-14T12:03:14.201Z`
  **NeKI brief:** Fatbobman explores the challenges of integrating UserDefaults with the new Observation framework and introduces the ObservableDefaults library, a custom solution that allows properties to react to external changes in real-time while reducing unnecessary view…
- [UserDefaults and Observation in SwiftUI: How to Achieve Precise Responsiveness](https://fatbobman.com/en/posts/userdefaults-and-observation?ref=createwithswift.com) — Create with Swift · Issue 31 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-10-11T15:30:29.000Z`
  **NeKI brief:** Observation does not automatically make UserDefaults changes precise inside SwiftUI. The @ObservableDefaults approach bridges key reads and writes into tracked properties, avoiding broad invalidation while retaining UserDefaults persistence semantics.
- [ObservableDefaults library](https://github.com/fatbobman/ObservableDefaults?ref=createwithswift.com) — Create with Swift · Issue 31 — Source repository · Topics: Developer Tools · Observation & State Management · Swift
  **Published:** `2024-10-11T15:30:29.000Z`
  **NeKI brief:** Fatbobman explores the challenges of integrating UserDefaults with the new Observation framework and introduces the ObservableDefaults library, a custom solution that allows properties to react to external changes in real-time while reducing unnecessary view…
- [How to listen for property changes in an @Observable class using AsyncStreams](https://www.polpiella.dev/observable-property-changes?ref=createwithswift.com) — Create with Swift · Issue 31 — Article · Topics: Concurrency · Observation & State Management · Swift
  **Published:** `2024-10-11T15:30:29.000Z`
  **NeKI brief:** AsyncStream can bridge Observation changes into an async consumer, replacing ObservableObject publishers while preserving cancellation and backpressure decisions. The comparison clarifies when a stream should be scoped to a task and when direct observation is simpler.
- [Introduction to Communication Patterns in SwiftUI](https://azamsharp.com/2024/09/22/introduction-to-communication-patterns-in-swiftui.html?ref=createwithswift.com) — Create with Swift · Issue 29 — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **Published:** `2024-09-27T15:10:02.000Z`
  **NeKI brief:** Mohammad explores different ways for SwiftUI views to communicate, such as closures, bindings, and @Environment objects through practical examples and discussing the pros and cons of each method.
- [The Composable Architecture (TCA)](https://github.com/pointfreeco/swift-composable-architecture) — Fatbobman’s Swift Weekly · Issue 30 — Source repository · Topics: Architecture · Composable Architecture · Objective-C & Cocoa
  **Published:** `2024-05-06T12:01:46.954Z`
  **NeKI brief:** The Composable Architecture structures feature state, actions, reducers, dependencies, and tests around explicit unidirectional flow. Use the repository and migration material to evaluate operational trade-offs before adopting or upgrading TCA in a production app.
- [Safely unwrap optional values in SwiftUI bindings](https://www.polpiella.dev/safely-unwrap-optional-value-in-swiftui-binding?ref=createwithswift.com) — Create with Swift · Issue 11 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-05-03T15:00:23.000Z`
  **NeKI brief:** SwiftUI's Binding initializer can project an optional model value into a non-optional control only while the source exists. The pattern keeps editing code simple, but the view must define what happens when the optional becomes nil.
- [Have you tried Observation framework?](https://www.donnywals.com/comparing-observable-to-observableobjects?ref=ioscodereview.com) — iOS Code Review · Issue 66 — Article · Topics: Observation & State Management
  **Published:** `2024-03-18T13:34:21.000Z`
  **NeKI brief:** Examines Have you tried Observation framework? in the context of Observation & State Management. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Unit Test the Observation FrameworkMake your iOS 17 view models rock-solidJacob’s Tech TavernJacob Bartlett](https://jacobbartlett.substack.com/p/unit-test-the-observation-framework) — iOS Code Review · Issue 66 — Article · Topics: Combine & Reactive Programming · Observation & State Management · Testing
  **Published:** `2024-03-18T13:34:21.000Z`
  **NeKI brief:** Examines Unit Test the Observation FrameworkMake your iOS 17 view models rock-solidJacob’s Tech TavernJacob Bartlett in the context of Combine & Reactive Programming and Observation & State Management. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Using the New Observation Framework to Network Monitoring in SwiftUI](https://holyswift.app/how-to-monitor-network-in-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #177 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-02-26T08:21:15.312Z`
  **NeKI brief:** Explains Today we will talk about NWPathMonitor. You can use this object to read the network status, which network you are using and more. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Comparing @Observable to ObservableObjects](https://www.donnywals.com/comparing-observable-to-observableobjects) — SwiftUI Weekly · SwiftUI Weekly - Issue #176 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-02-12T08:54:16.360Z`
  **NeKI brief:** Examines Have you tried Observation framework? in the context of Observation & State Management. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [StoreKit 2 Tutorial with Swift UI](https://superwall.com/blog/make-a-swiftui-app-with-in-app-purchases-and-subscriptions-using-storekit-2) — SwiftUI Weekly · SwiftUI Weekly - Issue #176 — Tutorial · Topics: App Distribution & Store Operations · Swift · SwiftUI
  **Published:** `2024-02-12T08:54:16.360Z`
  **NeKI brief:** Explains With Swift and the new Observation framework, setting up subscriptions for your iOS app is easier than ever. We'll show you how from beginning to end. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Flora Damiano](https://www.behance.net/FloraDamiano) — Fatbobman’s Swift Weekly · Issue 15 — Article · Topics: Macros & Metaprogramming · Observation & State Management · Swift
  **Published:** `2024-01-15T22:00:34.609Z`
  **NeKI brief:** Flora Damiano's portfolio showcases visual and interaction design work. Use it as a design reference when discussing visual language, illustration, and product presentation rather than as an engineering source.
- [Know your tools](https://khorbushko.github.io/article/2023/11/26/Know-your-tools.html) — Fatbobman’s Swift Weekly · Issue 9 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2023-12-03T22:00:35.768Z`
  **NeKI brief:** Surveys the everyday tools and diagnostics that support Swift development and debugging. Use it as a checklist for improving feedback loops around builds, source inspection, runtime logs, and repeatable project maintenance.
- [How (not) to monitor SwiftUI @State](https://blog.thomasdurand.fr/story/2023-10-21-how-not-to-monitor-swiftui-state?ref=ioscodereview.com) — iOS Code Review · Issue 58 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2023-10-26T11:38:39.000Z`
  **NeKI brief:** Examines How (not) to monitor SwiftUI @State in the context of Observation & State Management and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [How (not) to monitor SwiftUI @State](https://blog.thomasdurand.fr/story/2023-10-21-how-not-to-monitor-swiftui-state) — SwiftUI Weekly · SwiftUI Weekly - Issue #165 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2023-10-23T07:26:31.986Z`
  **NeKI brief:** Examines How (not) to monitor SwiftUI @State in the context of Observation & State Management and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Daniel Steinberg - SwiftUI to destroy the Publishing Industry](https://www.youtube.com/watch?v=rhqASksgJu0) — SwiftUI Weekly · SwiftUI Weekly - Issue #163 — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2023-10-09T12:59:37.492Z`
  **NeKI brief:** Discusses the shift from ObservableObject and @Published toward the @Observable macro, using SwiftUI refresh behavior as the concrete case. Useful for understanding observation changes before choosing a migration strategy for existing view models.
- [Migrating Ice Cubes to the Observation framework](https://dimillian.medium.com/migrating-ice-cubes-to-the-swiftui-observation-framework-821f90deebee) — iOS Dev Weekly · Issue 628 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `22nd September 2023`
  **NeKI brief:** Details a real migration from ObservableObject to Observation in Ice Cubes, exposing the state-model and compatibility changes involved in a production SwiftUI app.
- [Migrating to the Observation framework in SwiftUI](https://tanaschita.com/20230807-migrating-to-observation) — SwiftUI Weekly · SwiftUI Weekly - Issue #154 — Article · Topics: Apple Platform Ecosystem · Macros & Metaprogramming · Swift
  **Published:** `2023-08-08T03:29:42.397Z`
  **NeKI brief:** Explains Introduced at WWDC23, Observation is a new Swift framework for tracking changes of properties. It uses the new macro system in Swift to transform Swift types to observable objects. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [SwiftUI Data Flow in 2023](https://troz.net/post/2023/swiftui-data-flow-2023) — iOS Dev Weekly · Issue 617 — Article · Topics: Developer Career & Practice · Swift · SwiftUI
  **Published:** `7th July 2023`
  **NeKI brief:** Presents a concrete implementation of SwiftUI Data Flow 2023. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [SwiftUI Data Flow in iOS 17 - Observation](https://www.youtube.com/watch?v=EK7SthdWV2w) — SwiftUI Weekly · SwiftUI Weekly - Issue #148 — Video · Topics: Graphics, Media & Games · Macros & Metaprogramming · Observation & State Management
  **Published:** `2023-06-28T11:49:47.378Z`
  **NeKI brief:** Introduces iOS 17 Observation and the @Observable macro as a replacement for older SwiftUI object wrappers. Useful for comparing data-flow ownership and update behavior when migrating an existing model layer.
- [Get Started](https://github.com/SwiftedMind/Queryable) — iOS Dev Weekly · Issue 607 — Source repository · Topics: Developer Career & Practice · Developer Tools · Observation & State Management
  **Published:** `28th April 2023`
  **NeKI brief:** Explores Get Started, focusing on the article discusses like the idea behind this new package from dennis müller. it tidies up the state management around presenting alerts,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [The Nested Observables Problem in SwiftUI](https://holyswift.app/how-to-solve-observable-object-problem) — SwiftUI Weekly · SwiftUI Weekly - Issue #129 — Article · Topics: Swift · SwiftUI
  **Published:** `2023-01-30T11:20:24.661Z`
  **NeKI brief:** Examines why changes inside nested observable objects may not refresh a SwiftUI view as expected. Useful when a state graph appears correct but updates stop propagating, and you need to choose ownership, forwarding, or a newer observation model deliberately.
- [Previewing Stateful SwiftUI Views](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3BldGVyZnJpZXNlLmRldi9wb3N0cy9zd2lmdHVpLXByZXZpZXdzLWludGVyYWN0aXZlLz91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6ImNmYzllMTYwLTZhZjUtNGUxZS04YjU5LTNkY2ZmZGQ1NWFiZCIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiIwNTlmNzVkMS04YmVjLTRkZjctYTAzMC0yNDU1MjNhYTdjYjUiLCJpYXQiOjE2NzQwNjI1NTYuODIxLCJpc3MiOiJvcmNoaWQifQ.6TcnO7G482yXKeKCJPrYsiBFjJuIRDG-2UQm2zpi1aA) — SwiftUI Weekly · SwiftUI Weekly - Issue #126 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2022-12-26T08:42:03.000Z`
  **NeKI brief:** Shows interactive SwiftUI previews with mutable state and realistic user flows. Useful for exercising editing, selection, and navigation behavior in preview-driven development before writing a full UI test.
- [Pitfall of Nested ObservableObject](https://samwize.com/2022/09/30/pitfall-of-nested-observableobject) — iOS Dev Weekly · Issue 579 — Article · Topics: Combine & Reactive Programming · Observation & State Management · Swift
  **Published:** `7th October 2022`
  **NeKI brief:** Explores Pitfall of Nested ObservableObject, focusing on if you’ve worked with swiftui, you’ll likely have dealt with. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [SwiftUI Data Flow playlist](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS9wbGF5bGlzdD9saXN0PVBMdlVXaTV0ZGg5Mnpmc1Y5eFJneDd2VGxBU3ZtclRvcVEmdXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJhNTcwYzI5MS0wMDU4LTRkOWMtYjczZC01ZDk3YzRkOTEwOWYiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiOWFjZWE4ZWYtZmM5OC00Nzc2LWJmOTQtMGQ4ODc3YWZiNzZiIiwiaWF0IjoxNjc0MDYyNjE4LjYwOCwiaXNzIjoib3JjaGlkIn0.i30UMwNELl4qt5VzeTLua1q1IA4anAJXYp0FHOFHElM) — SwiftUI Weekly · SwiftUI Weekly - Issue #70 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2021-08-02T14:01:12.000Z`
  **NeKI brief:** Uses State, Binding, ObservableObject, StateObject, and EnvironmentObject in practical SwiftUI data-flow examples. Follow it to compare ownership and propagation choices when a view hierarchy has multiple sources of mutable state.
- [SwiftUI List Bindings - Behind the Scenes](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3BldGVyZnJpZXNlLmRldi9zd2lmdHVpLWxpc3QtaXRlbS1iaW5kaW5ncy1iZWhpbmQtdGhlLXNjZW5lcy8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiI5ODU0MmZlMy05ZTlmLTRmZjgtOTljMC00NDg3NTczYmQ2NDIiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiZTBkMTY3OTItMWZmNS00YTIxLTk4NGMtNGU5NDE4YjlhMzllIiwiaWF0IjoxNjc0MDYyNjc3LjAxLCJpc3MiOiJvcmNoaWQifQ.cVZAeLciuou9hqP3-whh96OkazPcGkriDvNEXgvfY4c) — SwiftUI Weekly · SwiftUI Weekly - Issue #63 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2021-06-14T22:35:11.000Z`
  **NeKI brief:** Explains how SwiftUI list bindings derive writable access to collection elements. Use it when editing rows in place and when diagnosing identity or mutation behavior in ForEach-driven forms.
- [Pass Data Between Views with SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2xlYXJuYXBwbWFraW5nLmNvbS9wYXNzLWRhdGEtYmV0d2Vlbi12aWV3cy1zd2lmdHVpLWhvdy10by8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJmYjdhOWIwMi05ZmIyLTQxYmQtOWE0ZS0zNGNjYmMzMjNmNDEiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiMDg1YWFlNzgtZjRkZC00OTU1LTgwMDYtNDJmYjBjNzEyY2E0IiwiaWF0IjoxNjc0MDYyNjc4LjQxOSwiaXNzIjoib3JjaGlkIn0.KzVZKR_YP_qh4MqxWhd3sEBAT-A1BIVJE-LJtoUxcOE) — SwiftUI Weekly · SwiftUI Weekly - Issue #47 — Tutorial · Topics: Product Design · Swift · SwiftUI
  **Published:** `2021-02-23T19:43:19.000Z`
  **NeKI brief:** Compares SwiftUI techniques for passing values and bindings between views. Follow it when selecting one-way data, two-way mutation, or shared observable state for a particular ownership relationship.
- [The Warlock of Firetop Mountain](https://en.wikipedia.org/wiki/The_Warlock_of_Firetop_Mountain) — iOS Dev Weekly · Issue 492 — Article · Topics: Observation & State Management
  **Published:** `29th January 2021`
  **NeKI brief:** I love what Paul Hudson has done with this post. He’s created a “choose your own adventure” style guide to the various property wrappers. Will you go left to find a @Binding, or right and accidentally face The Warlock of Firetop Mountain? 😱
- [SwiftUI patterns: @Bindings](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2ZpdmVzdGFycy5ibG9nL3N3aWZ0dWkvc3dpZnR1aS1wYXR0ZXJucy1iaW5kaW5ncy5odG1sP3V0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXIiLCJwb3N0X2lkIjoiZjQzMjc3NzctNjNkNi00NTA0LTllZDAtZWE4MGMzOGZlZWQ1IiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6IjI1Yzg5MmU1LWEzOTgtNGFlZi1hZDFhLTM2M2U5MzVhNThiYSIsImlhdCI6MTY3NDA2MjY3OS40NTksImlzcyI6Im9yY2hpZCJ9.VLZGw91JCdjf5JQ53J3emP3PShSceBSMPRXHzIC-ydM) — SwiftUI Weekly · SwiftUI Weekly - Issue #43 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2021-01-26T13:13:48.000Z`
  **NeKI brief:** Explains SwiftUI Binding patterns for exposing controlled mutable state to child views. Use it to separate ownership from editing capability and avoid introducing shared state where a projection is enough.
- [Working with Data in SwiftUI](https://www.bigmountainstudio.com/data?coupon=DAVE_VERWER_SPECIAL) — iOS Dev Weekly · Issue 484 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `27th November 2020`
  **NeKI brief:** Examines Working with Data in SwiftUI, focusing on this new book from mark moeykens is all about @state, @binding, @observedobject, @appstorage, @scenestorage, and many…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Core Data by Tutorials](https://www.raywenderlich.com/books/core-data-by-tutorials) — iOS Dev Weekly · Issue 484 — Tutorial · Topics: Core Data · Observation & State Management · Persistence & Synchronisation
  **Published:** `27th November 2020`
  **NeKI brief:** Examines Core Data by Tutorials, offering practical guidance on data modeling and persistence trade-offs. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [update this week](https://www.pietrorea.com/2020/11/24/core-data-by-tutorials-8th-edition) — iOS Dev Weekly · Issue 484 — Tutorial · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `27th November 2020`
  **NeKI brief:** Reviews the eighth Core Data by Tutorials edition, highlighting updated persistence examples and APIs. Compare its managed-object and migration guidance with your stack, then verify historical SDK assumptions before production use.
- [Hashable SwiftUI bindings](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2ZpdmVzdGFycy5ibG9nL3N3aWZ0dWkvaGFzaGFibGUtYmluZGluZ3MuaHRtbD91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6ImM3ZjI4NTk4LTg4ODEtNGI5NC1hMzQwLTQwOTJhMDk3Mjg0MCIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiI2ZDM4NmYxNi0wNzZmLTRiM2QtYTg5ZC01MWZlZTAwNDY2YzYiLCJpYXQiOjE2NzQwNjI3MzYuODE2LCJpc3MiOiJvcmNoaWQifQ.hYiEm2U7_ereRlPNa5ssDYaUJ8VIAANmxLLdRWD8xiI) — SwiftUI Weekly · SwiftUI Weekly - Issue #33 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2020-10-27T16:57:07.000Z`
  **NeKI brief:** Explores making SwiftUI Binding values Hashable for collection and navigation use cases. Use it when binding identity must participate in sets or routes, while checking whether hashing mutable state is semantically stable.
- [Handling Undo & Redo in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2xvc3Rtb2EuY29tL2Jsb2cvSGFuZGxpbmdVbmRvQW5kUmVkb0luU3dpZnRVSS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiIyNGIzNDdiZC1lMDY1LTRkYmYtOGMxMC0zMmFmNDhlMzUxNmYiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiOThkOWJhNmMtYTY2MC00N2I4LWJmODUtNDBmZTg4NjY4ZWI4IiwiaWF0IjoxNjc0MDYyNzM2Ljc5MiwiaXNzIjoib3JjaGlkIn0.zfLJGHqaxycBVGdd4RG7eF5-HkJteF590BGB1HSY62s) — SwiftUI Weekly · SwiftUI Weekly - Issue #29 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2020-09-28T20:44:06.000Z`
  **NeKI brief:** Describes undo and redo handling in SwiftUI, including command or state-history considerations. Use it when editing workflows need reversible mutations without conflating undo management with ordinary view state.
- [jsbindings](https://github.com/zynga/jsbindings) — iOS Dev Weekly · Issue 72 — Source repository · Topics: Developer Tools · Observation & State Management
  **Published:** `14th December 2012`
  **NeKI brief:** Provides the jsbindings source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [THObserversAndBinders](https://github.com/th-in-gs/THObserversAndBinders) — iOS Dev Weekly · Issue 71 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Observation & State Management
  **Published:** `7th December 2012`
  **NeKI brief:** Provides the THObserversAndBinders source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Make Keychain as easy to use as NSUserDefaults](https://github.com/carlbrown/PDKeychainBindingsController) — iOS Dev Weekly · Issue 2 — Source repository · Topics: Developer Tools · Persistence & Synchronisation · Security & Privacy
  **Published:** `12th August 2011`
  **NeKI brief:** Provides the Make Keychain as easy to use as NSUserDefaults source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [A SwiftUI agent skill for better code reviews](https://github.com/AvdLee/SwiftUI-Agent-Skill) — Not only Swift · Issue 91 — Source repository · Topics: Code Quality · Swift · SwiftUI
  **NeKI brief:** Describes A SwiftUI agent skill for better code reviews, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [@EnvironmentObject](https://www.hackingwithswift.com/quick-start/swiftui/how-to-use-environmentobject-to-share-data-between-views) — Not only Swift · Issue 86 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Discusses @EnvironmentObject in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
