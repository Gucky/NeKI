# Testing

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** Unit, UI, Swift Testing, XCTest, test design, and test automation.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **1432**

## Direct-source reading

- [A Few Reflections on Learning and Building with AI Agents Over the Past Few Months](https://fatbobman.com/en/posts/learning-and-building-with-ai-agents) — Fatbobman · article catalogue
  **Published:** `2026-12-09T14:00:00.000Z`
  **NeKI brief:** Describes learning Swift through project-specific agent experiments, using Swift packages to enforce architecture boundaries, and verifying behavior across tests and devices. A folding-screen layout feedback loop illustrates the value of investigating an apparent simulator issue.
- [CompilationTesting Case Studies](https://www.pointfree.co/blog/posts/242-compilationtesting-case-studies) — Point-Free · article catalogue
  **Published:** `2026-12-09T00:00:00Z`
  **NeKI brief:** Uses CompilationTesting to pin down an unavailable overload's diagnostic, preserve a known compilation issue, and snapshot macro errors and fix-its after type checking. The StructuredQueries examples cover behavior a syntax-only macro test cannot observe.
- [CompilationTesting 0.1: Now available to everyone](https://www.pointfree.co/blog/posts/241-compilationtesting-0-1-now-available-to-everyone) — Point-Free · article catalogue
  **Published:** `2026-12-07T00:00:00Z`
  **NeKI brief:** Introduces the public CompilationTesting release with inline snapshots of compiler diagnostics from Swift snippets. Examples exercise unavailable operators, loaded macro plugins, and compiler settings such as Swift language mode and default actor isolation.
- [Share iOS Simulator Flows with Designers and QA Engineers](https://www.avanderlee.com/ai-development/share-ios-simulator-flows-with-designers-and-qa-engineers) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-12-06T18:15:00+00:00`
  **NeKI brief:** Records replayable Simulator paths as read-only screenshot pages for design and QA, with checkpoint comments and explicit approval before external feedback reaches an agent. Shows when to share a visual flow and when reviewers still need TestFlight.
- [Xcode MCP vs xcodebuild: Build Speed Compared - SwiftLee](https://www.avanderlee.com/ai-development/xcode-mcp-vs-xcodebuild) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-11-23T14:54:13+00:00`
  **NeKI brief:** Benchmarks Xcode MCP builds and tests against xcodebuild on one project and machine. Separates small repeated runs, full test suites, structured diagnostics and the cache effects of switching tools in the same worktree.
- [What’s New in Swift 6.4?](https://www.kodeco.com/53754585-what-s-new-in-swift-6-4) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-10-30T18:00:16Z`
  **NeKI brief:** Tours Swift 6.4 changes with migration examples for availability checks, memberwise initializers, diagnostics, asynchronous cleanup, and cancellation shielding. Later pages cover XCTest interoperability, weighted progress reporting, and the unified Swift Build toolchain.
- [Beta preview: CompilationTesting](https://www.pointfree.co/blog/posts/234-beta-preview-compilationtesting) — Point-Free · article catalogue
  **Published:** `2026-10-26`
  **NeKI brief:** Introduces compiler-diagnostic snapshots for Swift snippets, including code that must fail compilation. Demonstrates dependency and macro-plugin discovery plus language-mode configuration; the explanatory article is public, while the library beta requires Point-Free Max membership.
- [Testing callbacks with confirmations in Swift Testing](https://tanaschita.com/testing-swift-testing-confirmations) — Tanaschita · article catalogue
  **Published:** `2026-10-26`
  **NeKI brief:** Verifies progress callbacks with Swift Testing confirmations and explicit event counts, including zero occurrences. Explains that confirmations stop observing when their closure returns, and why a continuation is preferable for a single callback result that arrives later.
- [Moving from XCTest to Swift Testing | Kodeco](https://www.kodeco.com/53560697-moving-from-xctest-to-swift-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-09-20`
  **NeKI brief:** Guides an XCTest-to-Swift-Testing migration through translated assertions, suite structure, parameterized tests, traits, and Xcode's coding-agent assistance. Useful for planning an incremental conversion rather than a wholesale rewrite.
- [How to Test iOS Apps in Different Time Zones on a Physical iPhone - SwiftLee](https://www.avanderlee.com/xcode/ios-time-zone-testing-physical-iphone) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-07-20T12:27:42+00:00`
  **NeKI brief:** Compares ways to validate time-sensitive app behavior on a physical iPhone, including automatic time-zone handling and simulated location changes.
- [Unit Testing on macOS: Part 1/2 | Kodeco](https://www.kodeco.com/972-unit-testing-on-macos-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The first macOS testing installment establishes unit-test structure and explains how an executable test suite protects behavior while implementation changes.
- [Unit Testing on macOS: Part 2/2 | Kodeco](https://www.kodeco.com/971-unit-testing-on-macos-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The follow-up adds UI tests, coverage inspection, and asynchronous test cases, highlighting the different failure surfaces that a macOS app needs to exercise.
- [Advanced MapKit Tutorial: Custom MapKit Tiles | Kodeco](https://www.kodeco.com/9697133-advanced-mapkit-tutorial-custom-mapkit-tiles) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The MapKit example replaces the default tile presentation with custom tiles, showing where a map's visual data source can be tailored to an application's world.
- [Swift Algorithm Club: September Digest | Kodeco](https://www.kodeco.com/952-swift-algorithm-club-september-digest) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The digest gathers the Swift Algorithm Club's September work, including the Swift 3 migration, so readers can locate implementation-focused data-structure updates without treating the roundup as a single tutorial.
- [iOS 10 by Tutorials: 11 Chapters Now Available! | Kodeco](https://www.kodeco.com/946-ios-10-by-tutorials-11-chapters-now-available) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Publication update for an early-access iOS 10 book, identifying new coverage of Xcode 8 editor extensions, SiriKit, and speech recognition rather than presenting a standalone tutorial.
- [Testing in iOS | Kodeco](https://www.kodeco.com/8458722-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** An overview links unit testing, UI testing, and test-driven development into a layered iOS quality strategy, useful for deciding where a regression test belongs.
- [Updated Course: Beginning iOS Unit & UI Testing | Kodeco](https://www.kodeco.com/802-updated-course-beginning-ios-unit-ui-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers unit and UI testing setup for an iOS application. Follow it to distinguish fast logic tests from simulator-driven interaction tests and to keep each suite’s feedback role clear.
- [Updated Course: Intermediate Core Data | Kodeco](https://www.kodeco.com/751-updated-course-intermediate-core-data) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Summarizes intermediate Core Data patterns beyond basic setup. It is useful for tracing managed-object contexts, fetch behavior, and persistence boundaries before introducing custom repository abstractions.
- [Testing Your RxSwift Code | Kodeco](https://www.kodeco.com/7408-testing-your-rxswift-code) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Observable streams are tested with deterministic unit-test scenarios, giving RxSwift code a way to verify emitted values and timing-sensitive behavior.
- [Networking With URLSession Course Updated for iOS 10, Xcode 8 and Swift 3 | Kodeco](https://www.kodeco.com/705-networking-with-urlsession-course-updated-for-ios-10-xcode-8-and-swift-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Describes a URLSession course spanning JSON GET and POST requests, authentication, client architecture, and testing in the Swift 3 era.
- [Scroll View School Course Updated for Swift 3 & iOS 10 in March, 2017 | Kodeco](https://www.kodeco.com/694-scroll-view-school-course-updated-for-swift-3-ios-10-in-march-2017) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Announces the Swift 3, iOS 10, and Xcode 8 revision of a scroll-view course; it is useful for identifying the course's vintage, not for current API guidance.
- [Introducing RxSwift: Reactive Programming with Swift! | Kodeco](https://www.kodeco.com/688-introducing-rxswift-reactive-programming-with-swift) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces RxSwift through observables, operators, schedulers, and side effects in a cross-platform reactive model. Useful for gaining conceptual footing before deciding whether an event stream's composition and scheduling semantics fit an iOS feature.
- [RxSwift: Transforming Operators | Kodeco](https://www.kodeco.com/682-rxswift-transforming-operators) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses RxSwift transformation operators, including flatMapLatest, to change values and replace inner observable work. Useful for recognizing cancellation semantics in reactive search or input flows where only the most recent request should affect the interface.
- [RxSwift: Transforming Operators in Practice | Kodeco](https://www.kodeco.com/677-rxswift-transforming-operators-in-practice) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a feed request pipeline with map, flatMap, sharing, error handling, persistence, and Last-Modified headers. Useful for seeing how reactive operators compose network transformation and cache revalidation without nesting completion closures.
- [Test Driven Development Tutorial for iOS: Getting Started | Kodeco](https://www.kodeco.com/5522-test-driven-development-tutorial-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Applies test-driven development to an iOS feature through failing tests and incremental production code. Useful for evaluating whether a test expresses a behavior before implementation details make it difficult to change.
- [Building a Portal App in ARKit: Adding Objects | Kodeco](https://www.kodeco.com/5519-building-a-portal-app-in-arkit-adding-objects) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This portal tutorial adds SceneKit objects to an ARKit camera scene and manages their placement. It is useful for tracing anchor-to-node ownership, where virtual content should respond to tracking changes without owning session control.
- [What’s New in Swift 4.2? | Kodeco](https://www.kodeco.com/5357-what-s-new-in-swift-4-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys the Swift 4.2 language changes as a migration-oriented overview. Useful for identifying version-era assumptions in older code before deciding which changes should be adopted or preserved.
- [What's New in Xcode 11: Testing | Kodeco](https://www.kodeco.com/5148735-what-s-new-in-xcode-11-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Xcode 11 test plans for running suites with multiple configurations. Use it to turn device, environment, and locale variation into named test-plan entries instead of duplicating schemes or hiding setup in scripts.
- [iOS Snapshot Test Case: Testing the UI | Kodeco](https://www.kodeco.com/5043-ios-snapshot-test-case-testing-the-ui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses snapshot testing to compare rendered UI against approved reference output. Useful for protecting visual regressions in views where behavioral tests pass but typography, spacing, colors, or state-specific appearance has changed.
- [Swift Testing: Getting Started | Kodeco](https://www.kodeco.com/45333595-swift-testing-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Swift Testing's #Test and #Expect model alongside parameterized tests and traits, contrasting it with XCTest. Follow it when choosing a modern test structure that works naturally with async Swift code and can run beyond Apple platforms.
- [Demystifying Views in iOS | Kodeco](https://www.kodeco.com/4518-demystifying-views-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This UIKit and Interface Builder guide separates view responsibilities from view-controller responsibilities. Its diagnostic value is architectural: clearer ownership makes lifecycle, layout and event-routing bugs easier to localize.
- [What's New in Swift 4 | Kodeco](https://www.kodeco.com/4374-what-s-new-in-swift-4) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews Swift 4 additions and changes. Useful historical context for maintaining or migrating projects that retain pre-Swift-4 language and API assumptions.
- [What’s New in Swift 5.1? | Kodeco](https://www.kodeco.com/4187396-what-s-new-in-swift-5-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Summarizes Swift 5.1 language changes and their practical implications. Useful for scoping a migration by feature category instead of treating a compiler-version bump as one undifferentiated task.
- [iOS 11 Screencasts: What's New in Foundation | Kodeco](https://www.kodeco.com/4035-ios-11-screencasts-what-s-new-in-foundation) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers Foundation changes introduced around iOS 11. Useful for locating new system value types and APIs that may simplify older custom date, URL, notification, or data-handling code.
- [iOS App Distribution | Kodeco](https://www.kodeco.com/39089753-ios-app-distribution) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys iOS distribution paths and their operational implications. Useful for distinguishing development, testing, internal, and public release channels before treating code signing and provisioning as a single deployment switch.
- [Intermediate Core Data | Kodeco](https://www.kodeco.com/3815-intermediate-core-data) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores intermediate Core Data concepts beyond a basic fetch-and-save flow. Useful for evaluating context behavior, relationships, and persistence design when an application's data model starts carrying real synchronization and lifecycle complexity.
- [Saving Data in iOS | Kodeco](https://www.kodeco.com/3761-saving-data-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews saving application data on iOS through several storage approaches. Use it to compare serialization, file placement, and database requirements before adding a persistence abstraction.
- [Getting Started with Xcode Cloud | Kodeco](https://www.kodeco.com/36548823-getting-started-with-xcode-cloud) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Xcode Cloud setup and automated build workflow. Useful for connecting repository changes, CI actions, test execution, and distribution steps without hand-maintaining a separate pipeline service.
- [What’s New in Swift 2 | Kodeco](https://www.kodeco.com/3609-what-s-new-in-swift-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews Swift 2 changes from `guard` syntax to protocol-oriented design. Useful historical context when encountering pre-modern Swift patterns or reasoning about the language direction behind them.
- [Beginning iOS Unit and UI Testing | Kodeco](https://www.kodeco.com/3573-beginning-ios-unit-and-ui-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This testing series distinguishes unit tests, UI tests and test-driven workflows in Xcode. It is useful for assigning behavior to the cheapest reliable test layer instead of making every regression depend on slow end-to-end interaction.
- [Testing in iOS | Kodeco](https://www.kodeco.com/3530-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores testing iOS application code with the tools available in its era. It remains useful for legacy suites where test targets, fixtures, and UI harnesses need incremental modernization.
- [Testing in iOS | Kodeco](https://www.kodeco.com/3493-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces practical iOS testing techniques and test-target organization. Follow it when auditing an older project’s coverage boundaries, especially the separation between deterministic logic and simulator-dependent behavior.
- [SwiftUI Button Tutorial: Customization | Kodeco](https://www.kodeco.com/34851726-swiftui-button-tutorial-customization) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Compares SwiftUI button roles, labels, and custom ButtonStyle implementations, showing how interaction semantics stay separate from visual treatment. Use it when a design system needs consistent buttons without duplicating action wiring.
- [Local API Call Tutorial with WireMock and UI Tests in Xcode | Kodeco](https://www.kodeco.com/3462646-local-api-call-tutorial-with-wiremock-and-ui-tests-in-xcode) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses WireMock responses selected by launch arguments so UI tests can exercise loading, empty, and failure states without a live service. Useful for making end-to-end tests deterministic while retaining the app's real network-client integration boundary.
- [Saving Data in iOS | Kodeco](https://www.kodeco.com/3425-saving-data-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces iOS data persistence concepts and common mechanisms. Follow it when auditing older code to identify which values are durable, recreatable, or better treated as cache state.
- [How To Use Blocks in iOS 5 Tutorial – Part 2 | Kodeco](https://www.kodeco.com/3166-how-to-use-blocks-in-ios-5-tutorial-part-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This blocks tutorial explains completion handlers and asynchronous callbacks in legacy Objective-C-era iOS code. Follow it mainly when maintaining old APIs, where capture lifetime and callback ordering still cause subtle bugs.
- [Beta Test Tutorial for iOS: How To Host a Beta Test for your iOS App | Kodeco](https://www.kodeco.com/3116-beta-test-tutorial-for-ios-how-to-host-a-beta-test-for-your-ios-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This beta-testing guide covers distributing builds and gathering tester feedback before release. Its routing value is process-oriented: separate tester provisioning, crash evidence and product feedback so a beta does not become an unstructured bug queue.
- [Unit Testing Tutorial for iOS: Xcode 4 Quick Start Guide | Kodeco](https://www.kodeco.com/3064-unit-testing-tutorial-for-ios-xcode-4-quick-start-guide) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces unit testing in an older Xcode workflow, including test targets and assertions. Follow it when maintaining legacy suites and planning incremental migration toward current XCTest structure.
- [SwiftUI Testing With ViewInspector for iOS | Kodeco](https://www.kodeco.com/30227776-swiftui-testing-with-viewinspector-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses ViewInspector to traverse SwiftUI view hierarchies, read state, and trigger controls in tests. It fills a gap in older SwiftUI-era tooling, while making clear that inspection depends on a third-party library rather than Apple’s UI test surface.
- [How To Use Blocks in iOS 5 Tutorial – Part 1 | Kodeco](https://www.kodeco.com/2957-how-to-use-blocks-in-ios-5-tutorial-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The first blocks tutorial introduces callback syntax and capture behavior in legacy iOS APIs. Follow it to understand completion-handler ownership and ordering when modernizing code toward closures or async functions.
- [Core Data Tutorial Series Updated for iOS 5 | Kodeco](https://www.kodeco.com/2927-core-data-tutorial-series-updated-for-ios-5) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This Core Data series update covers model creation, contexts and fetches for iOS 5. Its value is legacy maintenance context, helping identify assumptions about managed objects and persistence setup before a migration.
- [Vision Tutorial for iOS: What’s New With Face Detection? | Kodeco](https://www.kodeco.com/29023965-vision-tutorial-for-ios-what-s-new-with-face-detection) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews newer Vision face-detection capabilities for segmentation and image analysis. It is useful for selecting request revisions and understanding how detector output should be converted into stable, user-visible regions.
- [User Interface Customization in iOS 6 | Kodeco](https://www.kodeco.com/2847-user-interface-customization-in-ios-6) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Customizes UIKit interface appearance through supported styling mechanisms. Useful historical context for distinguishing global appearance configuration from view-specific visual state.
- [Beginning Core Image in iOS 6 | Kodeco](https://www.kodeco.com/2844-beginning-core-image-in-ios-6) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Core Image fundamentals show composing filters and rendering CIImage results efficiently. It is a useful historical reference for deciding when a filter graph can replace custom pixel processing while preserving GPU-friendly execution.
- [Beginning Twitter in iOS 6 Tutorial | Kodeco](https://www.kodeco.com/2843-beginning-twitter-in-ios-6-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This legacy Twitter integration covers OAuth-era login and timeline requests. Its value is migration context: keep authentication and token storage isolated while replacing obsolete endpoints and permission flows.
- [Beginning Automated Testing With Xcode Part 1/2 | Kodeco](https://www.kodeco.com/2842-beginning-automated-testing-with-xcode-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Automated testing is introduced through Xcode test targets, assertions and repeatable setup. It is useful for establishing isolation and test naming before layering UI automation or asynchronous integration behavior on top.
- [Beginning Automated Testing With Xcode Part 2/2 | Kodeco](https://www.kodeco.com/2841-beginning-automated-testing-with-xcode-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The automated-testing continuation covers test doubles and broader Xcode test organization. Its routing value is isolating collaborators so failures identify a behavior under test instead of depending on network, disk or UI timing.
- [Demystifying iOS Application Crash Logs | Kodeco](https://www.kodeco.com/2805-demystifying-ios-application-crash-logs) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Crash-log analysis maps exception details, stacks and symbolication to a reproducible failure. Follow it to distinguish actionable app frames from system noise and to preserve the exact build symbols needed for diagnosis.
- [Intermediate Unity 3D for iOS: Part 3/3 | Kodeco](https://www.kodeco.com/2797-intermediate-unity-3d-for-ios-part-3-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Completes a Unity game with scoring, menus, skins, visibility changes, device testing, and optimization. Useful for connecting a prototype's physics and controls to the surrounding game-state and presentation work needed for an actual release build.
- [Overlay Images and Overlay Views with MapKit Tutorial | Kodeco](https://www.kodeco.com/2765-overlay-images-and-overlay-views-with-mapkit-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds MapKit overlays, annotations, polylines, polygons, circles, and map-type changes around interactive map data. Useful for distinguishing rendered geographic shapes from point annotations when a map must show routes, zones, or imagery.
- [Overview of iOS Crash Reporting Tools: Part 2/2 | Kodeco](https://www.kodeco.com/2720-overview-of-ios-crash-reporting-tools-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Configures several historical crash-reporting SDKs and uploads symbol files before testing reports. Useful as a comparison of the recurring integration steps—SDK setup, dSYM delivery, and validation—while not treating the listed services as current recommendations.
- [Supporting Multiple iOS Versions and Devices | Kodeco](https://www.kodeco.com/2668-supporting-multiple-ios-versions-and-devices) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains availability, device variation, and compatibility strategies. Useful for isolating version-specific behavior without scattering platform checks through feature code.
- [Developing and Testing Server-Side Swift with Docker and Vapor | Kodeco](https://www.kodeco.com/26322368-developing-and-testing-server-side-swift-with-docker-and-vapor) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Docker and Vapor are combined with tests to make server-side Swift development reproducible. The article is useful for separating containerized dependencies from application assertions, so local success does not hide deployment-specific failures.
- [Testing in iOS | Kodeco](https://www.kodeco.com/25842120-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Presents iOS testing workflows for validating application behavior. Use it to route between unit, integration, and UI coverage, ensuring test speed and environment requirements match the behavior being protected.
- [WWDC 2021: Upgrading to StoreKit 2 | Kodeco](https://www.kodeco.com/25451472-wwdc-2021-upgrading-to-storekit-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces StoreKit 2 APIs for products, purchases, and transaction verification. Use it when migrating commerce code, keeping async transaction handling and entitlement verification separate from paywall presentation.
- [iOS UI Testing with KIF | Kodeco](https://www.kodeco.com/2512-ios-ui-testing-with-kif) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses KIF to drive taps, text entry, swipes, timing, and history interactions through an app scenario. Useful for comparing an older UI-testing DSL's readable user actions with the synchronization and maintenance concerns of end-to-end tests.
- [Updated Course: Testing in iOS | Kodeco](https://www.kodeco.com/251-updated-course-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews iOS testing practices and tools in an updated course format. Use it for historical test-suite orientation, especially when a legacy project still depends on XCTest-era conventions and schemes.
- [Snapshot Testing Tutorial for SwiftUI: Getting Started | Kodeco](https://www.kodeco.com/24426963-snapshot-testing-tutorial-for-swiftui-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses snapshot tests to compare rendered SwiftUI views against reference images. It helps catch visual regressions quickly, while making device traits, rendering determinism, and intentional baseline updates explicit review decisions.
- [Integrate Combine Into an App | Kodeco](https://www.kodeco.com/22070915-integrate-combine-into-an-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Applies Combine to a complete SwiftUI app through published state, view models, networking, Core Data, and tests. Useful for seeing where reactive pipelines belong in an application rather than adding publishers directly to every view.
- [Intermediate Combine | Kodeco](https://www.kodeco.com/21773708-intermediate-combine) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers Combine networking, decoding, error handling, sharing, and test-oriented use. Useful for reasoning about subscription ownership and duplicate work when several consumers depend on the same asynchronous publisher.
- [AVAudioEngine Tutorial for iOS: Getting Started | Kodeco](https://www.kodeco.com/21672160-avaudioengine-tutorial-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** AVAudioEngine setup connects input, processing nodes and output for real-time audio. Follow it to understand graph attachment and session configuration, where route changes and interruption handling are as important as signal processing.
- [What’s New in Swift 1.2 | Kodeco](https://www.kodeco.com/2129-what-s-new-in-swift-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Documents Swift 1.2 language and tooling updates. Use it as source context when maintaining early Swift projects whose compiler behavior differs substantially from current language semantics.
- [iOS Unit Testing and UI Testing Tutorial | Kodeco](https://www.kodeco.com/21020457-ios-unit-testing-and-ui-testing-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Separates unit, asynchronous, interaction, UI, performance, and coverage testing concerns, with stubs and mocks for controllable inputs. Useful for choosing the smallest test layer that proves a behavior instead of treating code coverage as a quality proxy.
- [Firebase Tutorial: iOS A/B Testing | Kodeco](https://www.kodeco.com/20974552-firebase-tutorial-ios-a-b-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Firebase A/B Testing demonstrates remotely assigning configuration variants and measuring outcomes. It is useful for separating experiment assignment from feature logic, while considering delayed fetches, cached values and statistical interpretation.
- [AWS Lambda Tutorial for Swift: Getting Started | Kodeco](https://www.kodeco.com/18302911-aws-lambda-tutorial-for-swift-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** AWS Lambda for Swift packages a function that runs on demand without a persistent server. Follow it to evaluate cold starts, deployment artifacts and stateless request handling before moving backend work into serverless infrastructure.
- [Server-Side Swift: Testing on Linux | Kodeco](https://www.kodeco.com/16969126-server-side-swift-testing-on-linux) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Runs server-side Swift tests on Linux and contrasts that environment with macOS, including Docker and Compose setup. Follow it when CI parity matters, because platform differences can expose dependencies hidden by local Xcode runs.
- [Testing in Vapor 4 | Kodeco](https://www.kodeco.com/16909142-testing-in-vapor-4) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses a Vapor application to demonstrate endpoint and application tests, while emphasizing fixtures and reusable test helpers. The practical value is a test structure that exercises server behavior without repeating setup in every case.
- [StoreKit Testing in Xcode 12: Getting Started | Kodeco](https://www.kodeco.com/15410082-storekit-testing-in-xcode-12-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Xcode’s local StoreKit testing configuration for exercising in-app purchases without live App Store transactions. It helps isolate entitlement, product, and failure scenarios before relying on sandbox accounts or production-like receipt flows.
- [New Video Tutorial Series: Testing in iOS | Kodeco](https://www.kodeco.com/1536-new-video-tutorial-series-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Points to an iOS testing series covering unit tests and UI tests. Useful for distinguishing behavioral coverage at the model layer from automation that validates a user-facing interaction.
- [What’s New in Testing With Xcode 12 | Kodeco](https://www.kodeco.com/14202823-what-s-new-in-testing-with-xcode-12) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys Xcode 12 testing additions, including test plans and improved workflows for unit and UI suites. It is useful for comparing configuration-driven test execution with one-scheme setups that cannot represent device or locale matrices cleanly.
- [Behavior-Driven Testing Tutorial for iOS with Quick & Nimble | Kodeco](https://www.kodeco.com/135-behavior-driven-testing-tutorial-for-ios-with-quick-nimble) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Quick and Nimble express iOS behavior specifications in readable expectations. Follow it to compare BDD vocabulary with XCTest, while keeping asynchronous setup and failure diagnostics precise enough for maintainable suites.
- [Fastlane for iOS | Kodeco](https://www.kodeco.com/1259223-fastlane-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Fastlane automates signing, portal, and App Store Connect workflows; the article is most useful for identifying which release steps deserve repeatable lanes.
- [Unit Testing Core Data in iOS | Kodeco](https://www.kodeco.com/11349416-unit-testing-core-data-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Demonstrates testing Core Data with isolated stores and controlled managed-object contexts. The key diagnostic boundary is preventing persistent test state from leaking between cases while still exercising fetch, save, and relationship behavior realistically.
- [TestFlight Essentials: Quickstart Guide for iOS Beta Testing | Kodeco](https://www.kodeco.com/10868372-testflight-essentials-quickstart-guide-for-ios-beta-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains TestFlight’s build upload, tester invitation, and feedback loop across Apple platforms. Use it when designing a release pipeline that distinguishes internal validation, external review, expiration, and App Store submission constraints.
- [Mani Ramezan: Writing Reliable Tests in iOS | Kodeco](https://www.kodeco.com/10528490-mani-ramezan-writing-reliable-tests-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Discusses practices for writing reliable iOS tests from an experienced practitioner. Useful as a decision-oriented complement to framework tutorials when diagnosing flaky tests, unclear test seams, or excessive dependence on implementation details.
- [Xcode Test Plans for iOS: Getting Started | Kodeco](https://www.kodeco.com/10212963-xcode-test-plans-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Xcode test plans to run unit and UI suites across configurations such as languages and regions. It is valuable for making localization and environment coverage declarative, reviewable, and reproducible in CI.
- [Proposing task-local test traits for Swift Testing](https://www.pointfree.co/blog/posts/217-proposing-task-local-test-traits-for-swift-testing) — Point-Free · article catalogue
  **Published:** `2026-06-25T00:00:00Z`
  **NeKI brief:** Proposes task-local test traits for Swift Testing, based on patterns developed in Point-Free libraries. The article is useful for understanding how per-test configuration could compose with structured concurrency before the proposal becomes platform API.
- [“Trait-ifying” our libraries to reduce transitive dependencies](https://www.pointfree.co/blog/posts/216-trait-ifying-our-libraries-to-reduce-transitive-dependencies) — Point-Free · article catalogue
  **Published:** `2026-06-24T00:00:00Z`
  **NeKI brief:** Applies SwiftPM traits to make optional library features opt-in, using SwiftNavigation as the test case. Follow it when reducing transitive dependencies while weighing package configuration complexity against smaller builds.
- [Introducing @DependencyEntry](https://www.pointfree.co/blog/posts/213-introducing-dependencyentry) — Point-Free · article catalogue
  **Published:** `2026-06-17T00:00:00Z`
  **NeKI brief:** Presents @DependencyEntry as a macro for registering dependencies while supporting live, preview, and test values. The design shows how generated declarations can keep dependency setup concise without losing explicit override points.
- [Scheduling and handling background app refresh in SwiftUI](https://nilcoalescing.com/blog/SchedulingAndHandlingBackgroundAppRefreshInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-06-10`
  **NeKI brief:** Shows how a SwiftUI app enables, schedules, handles, and tests background refresh work using Background Tasks and backgroundTask(_:action:).
- [iOS app setup for remote push notifications](https://nilcoalescing.com/blog/RemotePushSetup) — Nil Coalescing · article catalogue
  **Published:** `2026-06-10`
  **NeKI brief:** Walks through remote push notification setup, entitlements, payload handling, and testing. Useful for diagnosing why a correctly signed app still fails to receive or process pushes.
- [Formatting data inside SwiftUI Text views](https://nilcoalescing.com/blog/FormattingDataInsideSwiftUITextViews) — Nil Coalescing · article catalogue
  **Published:** `2026-06-09`
  **NeKI brief:** Formats inline values inside SwiftUI Text using interpolation and format styles. Useful for localized dates, measurements, and numbers where presentation should follow locale rather than manual string assembly.
- [TaskLocal test traits](https://www.pointfree.co/blog/posts/209-tasklocal-test-traits) — Point-Free · article catalogue
  **Published:** `2026-06-04T00:00:00Z`
  **NeKI brief:** A Swift Testing trait can install a task-local value for an entire test or suite, eliminating repetitive `withValue` wrappers. Traits compose, but the approach still depends on task inheritance and must account for Xcode test-support build quirks.
- [Clearing UserDefaults during macOS app development](https://nilcoalescing.com/blog/ClearingUserDefaultsDuringmacOSAppDevelopment) — Nil Coalescing · article catalogue
  **Published:** `2026-06-02`
  **NeKI brief:** Shows targeted UserDefaults cleanup during macOS development. Use it to reset persisted test state without deleting unrelated preferences, especially when a menu-bar or sandboxed app retains configuration between launches.
- [DebugSnapshots: Public beta](https://www.pointfree.co/blog/posts/207-debugsnapshots-public-beta) — Point-Free · article catalogue
  **Published:** `2026-05-27T00:00:00Z`
  **NeKI brief:** Introduces DebugSnapshots for recording and inspecting application state as debugging artifacts. Use it when a visual or state regression needs reproducible evidence that can be reviewed without reproducing the entire interactive session.
- [Training an LLM in Swift, Part 1: Taking matrix multiplication from Gflop/s to Tflop/s | Cocoa with Love](https://www.cocoawithlove.com/blog/matrix-multiplications-swift.html) — Cocoa with Love · article catalogue
  **Published:** `2026-04-18`
  **NeKI brief:** Implements matrix multiplication ten ways, moving from straightforward C and Swift loops to vectorized Accelerate and Metal kernels. The measurements make optimization costs visible and provide a useful baseline for deciding when GPU work is justified.
- [RocketSim 15: VoiceOver Navigator & Pro Simulator Recordings - SwiftLee](https://www.avanderlee.com/xcode/rocketsim-15-voiceover-navigator-pro-simulator-recordings) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-07T07:30:42+00:00`
  **NeKI brief:** Covers RocketSim 15’s VoiceOver navigator and simulator recording controls, including accessibility inspection and polished capture output. The link is useful for shortening the feedback loop between VoiceOver behavior, visual review, and shareable bug evidence.
- [Beta Preview: ComposableArchitecture 2.0](https://www.pointfree.co/blog/posts/206-beta-preview-composablearchitecture-2-0) — Point-Free · article catalogue
  **Published:** `2026-04-01T00:00:00Z`
  **NeKI brief:** Previews Composable Architecture 2.0 changes and their implications for state, effects, and dependency management. Use it to assess an upcoming migration path before adopting beta conventions in a production feature.
- [Beta Preview: DebugSnapshots](https://www.pointfree.co/blog/posts/205-beta-preview-debugsnapshots) — Point-Free · article catalogue
  **Published:** `2026-04-01T00:00:00Z`
  **NeKI brief:** Introduces DebugSnapshots for recording structured debugging state alongside UI behavior. Follow it when reproducing visual or state-dependent failures requires an inspectable artifact rather than a screenshot detached from its model inputs.
- [Introducing: Point-Free Beta Previews](https://www.pointfree.co/blog/posts/204-introducing-point-free-beta-previews) — Point-Free · article catalogue
  **Published:** `2026-04-01T00:00:00Z`
  **NeKI brief:** Beta previews distribute DebugSnapshots and an early Composable Architecture 2.0 without making unfinished APIs the default release. The workflow gives adopters a controlled feedback channel while isolating compatibility and migration risk.
- [CDE - An Attempt to Make Core Data Feel More Like Modern Swift](https://fatbobman.com/en/posts/cde-an-attempt-to-make-core-data-feel-more-like-modern-swift) — Fatbobman · article catalogue
  **Published:** `2026-03-18T14:00:00.000Z`
  **NeKI brief:** Explores a typed modernization layer for Core Data covering model declarations, paths, concurrency, testing, and tooling. The project is useful for judging how far wrappers can improve expressiveness without replacing the persistence engine.
- [Agent skills in Xcode: How to install and use them today – Hacking with Swift](https://www.hackingwithswift.com/articles/283/how-to-install-and-use-ai-agent-skills-in-xcode) — Hacking with Swift articles · article catalogue
  **Published:** `2026-03-11T16:30:08+00:00`
  **NeKI brief:** Shows how to install and invoke agent skills from Xcode, covering the practical workflow for Swift and Swift Testing guidance. Use it when evaluating how editor-integrated assistants should receive specialized project context.
- [Is SwiftUI finally as fast as UIKit in iOS 26?](https://blog.jacobstechtavern.com/p/swiftui-vs-uikit) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2026-03-09T16:01:18.122Z`
  **NeKI brief:** Compare SwiftUI and UIKit performance with equivalent view hierarchies, realistic data, and measured scrolling or interaction workloads. Use profiling evidence to locate layout, diffing, or rendering bottlenecks, then bridge to UIKit only where a specific capability or performance constraint requires it.
- [RequestSpec: Make Your Networking Code More Maintainable, Organized, and Testable - iOS Dev Tools](https://iosdev.tools/blog/requestspec) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-03-06T12:42:00+00:00`
  **NeKI brief:** Profiles RequestSpec as make Your Networking Code More Maintainable, Organized, and Testable. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [VoiceOver Navigator & 120 FPS Recordings for Xcode's Simulator](https://www.avanderlee.com/xcode/voiceover-navigator-120-fps-recordings-for-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-24T11:11:21+00:00`
  **NeKI brief:** Shows simulator VoiceOver navigation and 120-FPS recording workflows for inspecting accessibility and animation details. The combination provides more diagnostic fidelity than screenshots when reporting focus order or motion regressions.
- [Swift Testing Agent Skill: Write high quality tests with AI - SwiftLee](https://www.avanderlee.com/ai-development/swift-testing-agent-skill-write-high-quality-tests-with-ai) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-17T09:37:01+00:00`
  **NeKI brief:** Uses a Swift Testing agent skill to guide test naming, setup, assertions, and coverage decisions. The examples show how reusable testing constraints reduce plausible-looking but weak AI-generated tests.
- [Setting up a delivery pipeline for your agentic iOS projects – Donny Wals](https://www.donnywals.com/setting-up-a-delivery-pipeline-for-your-agentic-ios-projects) — Donny Wals · article catalogue
  **Published:** `2026-02-16T07:00:39+00:00`
  **NeKI brief:** Connects agentic planning and local setup with BugBot pull-request review, Bitrise builds, and rapid TestFlight feedback. Use it to design a delivery loop where generated changes meet automated gates before human device validation.
- [Agentic coding in Xcode | Swift with Majid](https://swiftwithmajid.com/2026/02/10/agentic-coding-in-xcode) — Swift with Majid · article catalogue
  **Published:** `2026-02-10T00:00:00+00:00`
  **NeKI brief:** Details configuring Xcode 26.3’s agentic coding support and practical habits for delegating Apple-platform work. Follow it when establishing project context, reviewing generated diffs, and keeping Xcode’s agent actions inside an auditable workflow.
- [Migrating an iOS app from Paid up Front to Freemium – Donny Wals](https://www.donnywals.com/migrating-an-ios-app-from-paid-up-front-to-freemium) — Donny Wals · article catalogue
  **Published:** `2026-01-30T08:34:51+00:00`
  **NeKI brief:** Documents the product and StoreKit decisions involved in moving an app from paid-up-front to freemium. Useful as business migration context, not as a universal monetization prescription.
- [Sharing content among apps using AppEntity and Transferable protocol](https://www.createwithswift.com/sharing-content-among-apps-using-appentity-and-transferable-protocol) — Create with Swift · article catalogue
  **Published:** `2026-01-27T14:00:34.000Z`
  **NeKI brief:** Combines AppEntity and Transferable to expose app content across system sharing surfaces. Use it when designing typed representations that can serve both App Intents discovery and drag, drop, or share operations.
- [Providing access to premium features with StoreKit 2](https://www.createwithswift.com/providing-access-to-premium-features-with-storekit-2) — Create with Swift · article catalogue
  **Published:** `2026-01-20T14:00:05.000Z`
  **NeKI brief:** Shows how StoreKit 2 entitlement state can gate premium SwiftUI features, separating product configuration, transaction verification, and view-level access. Follow it when designing subscription boundaries and test failure or restore paths against current StoreKit documentation.
- [11 Things I learned after using AI Agents full-time](https://www.avanderlee.com/ai-development/11-things-i-learned-after-using-ai-agents-full-time) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-01-19T11:07:39+00:00`
  **NeKI brief:** Catalogues full-time AI-agent usage lessons around context management, verification, and task decomposition. The observations are useful for designing guardrails that preserve review quality when generation becomes the default implementation path.
- [Replay - NSHipster](https://nshipster.com/replay) — NSHipster · article catalogue
  **Published:** `2025-12-31T00:00:00-08:00`
  **NeKI brief:** Presents Replay, which records HTTP exchanges as HAR files and replays them through URL loading hooks during Swift Testing. The approach keeps networking tests realistic without live servers, while the sensitive-data section makes fixture sanitization part of the design.
- [Implementing Consumable In-App Purchases with StoreKit 2](https://www.createwithswift.com/implementing-consumable-in-app-purchases-with-storekit-2) — Create with Swift · article catalogue
  **Published:** `2025-12-18T14:00:50.000Z`
  **NeKI brief:** Walks through StoreKit 2 consumable purchases, transaction handling, and entitlement updates. Use it when implementing one-time consumables and ensuring verified transactions are finished only after app-side delivery succeeds.
- [Implementing subscriptions In-App Purchases with StoreKit 2](https://www.createwithswift.com/implementing-subscriptions-in-app-purchases-with-storekit-2) — Create with Swift · article catalogue
  **Published:** `2025-12-16T14:00:15.000Z`
  **NeKI brief:** Walks through StoreKit 2 subscription setup and purchase handling in a SwiftUI app. Follow it for the transaction-to-entitlement flow, but validate product identifiers, verification, renewal, and refund behavior for the target OS.
- [Implementing Non-Consumable In-App Purchases with StoreKit 2](https://www.createwithswift.com/implementing-non-consumable-in-app-purchases-with-storekit-2) — Create with Swift · article catalogue
  **Published:** `2025-12-04T14:00:58.000Z`
  **NeKI brief:** Implements a StoreKit 2 non-consumable purchase flow and uses verified transactions to unlock a durable feature. Follow it when modelling one-time entitlements, with current guidance covering restore and transaction listener lifecycle.
- [Mocking Star: One Stop Solution for UI‑Test Networking - iOS Dev Tools](https://iosdev.tools/blog/mocking-star) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-11-05T10:45:00+00:00`
  **NeKI brief:** Profiles Mocking Star as one Stop Solution for UI‑Test Networking. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Simulator Camera: Test your app without a physical device](https://www.avanderlee.com/xcode/simulator-camera-test-your-app-without-a-physical-device) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-03T18:46:15+00:00`
  **NeKI brief:** Shows how to feed camera input through Xcode’s simulator so capture flows can be tested without hardware. It highlights the simulator’s coverage boundary and the cases that still require a physical camera for validation.
- [Feature flags in Swift | Swift with Majid](https://swiftwithmajid.com/2025/09/16/feature-flags-in-swift) — Swift with Majid · article catalogue
  **Published:** `2025-09-16T00:00:00+00:00`
  **NeKI brief:** Shows modeling feature flags in Swift and routing conditional behavior through a centralized configuration. Use it when controlling staged releases while keeping flag evaluation testable and avoiding scattered compile-time or global checks.
- [My ADHD vs. the AlarmKit API](https://blog.jacobstechtavern.com/p/adhd-vs-alarmkit) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-07-28T21:00:20.731Z`
  **NeKI brief:** Explores the new AlarmKit API from the perspective of building a real reminder experience and understanding its underlying behavior.
- [App Store Screenshot Tester: Optimize Your App Store Presence Before You Ship - iOS Dev Tools](https://iosdev.tools/blog/appstorescreenshottester) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-18T14:32:07+00:00`
  **NeKI brief:** Profiles App Store Screenshot Tester as optimize Your App Store Presence Before You Ship. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Safely Renaming Your Xcode Project](https://www.createwithswift.com/safely-renaming-your-xcode-project) — Create with Swift · article catalogue
  **Published:** `2025-07-10T13:00:14.000Z`
  **NeKI brief:** Renames an Xcode project by updating references, settings, and identifiers systematically, reducing broken targets, schemes, and bundle mismatches.
- [Supporting Universal Links on iOS – Donny Wals](https://www.donnywals.com/supporting-universal-links-on-ios) — Donny Wals · article catalogue
  **Published:** `2025-07-04T10:02:51+00:00`
  **NeKI brief:** Universal Links pair an associated-domains entitlement with a server association file, routing verified URLs into the app while leaving unverified links safely on the web.
- [Notepad.exe - A Lightweight Swift Code Editor](https://fatbobman.com/en/posts/notepad-exe-a-lightweight-swift-code-editor) — Fatbobman · article catalogue
  **Published:** `2025-06-04T14:30:00.000Z`
  **NeKI brief:** Notepad.exe is a lightweight editor built in Swift, making a concrete case study in composing document handling, syntax presentation, and macOS UI without a heavyweight IDE. Follow it for pragmatic scope and architecture trade-offs.
- [Creating Xcode source editor extensions](https://www.createwithswift.com/creating-xcode-source-editor-extensions) — Create with Swift · article catalogue
  **Published:** `2025-05-23T14:00:01.000Z`
  **NeKI brief:** Walks through developing and distributing Xcode source editor extensions. Use it to add focused editor automation and understand the packaging, command, and distribution requirements.
- [Universal Links implementation on iOS - SwiftLee](https://www.avanderlee.com/swiftui/universal-links-ios) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-12T07:18:42+00:00`
  **NeKI brief:** Details Universal Links setup across associated domains, application routing, and fallback behavior when a link cannot open the app. The checklist is useful for diagnosing why valid HTTPS links remain in Safari.
- [Testing push notifications on the iOS simulator - SwiftLee](https://www.avanderlee.com/workflow/testing-push-notifications-ios-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-06T07:14:06+00:00`
  **NeKI brief:** Shows a local Mac workflow for sending test push payloads to the iOS simulator, including repeatable payload triggering for teammates. It shortens feedback cycles while preserving the need for device testing of production delivery.
- [Introducing Swift Testing. Scoping. | Swift with Majid](https://swiftwithmajid.com/2025/04/15/introducing-swift-testing-scoping) — Swift with Majid · article catalogue
  **Published:** `2025-04-15T00:00:00+00:00`
  **NeKI brief:** Demonstrates Swift Testing scopes for sharing setup and teardown around groups of tests. Scoping reduces repeated fixtures while preserving isolation, provided shared state is reset and the scope boundaries match the intended lifecycle.
- [Say Goodbye to dismiss - A State-Driven Path to More Maintainable SwiftUI](https://fatbobman.com/en/posts/say-goodbye-to-dismiss) — Fatbobman · article catalogue
  **Published:** `2025-04-02T14:12:00.000Z`
  **NeKI brief:** Reframes SwiftUI dismissal as state-driven navigation. Use it when child views imperatively dismiss themselves and ownership of presentation state becomes hard to test or reason about.
- [New in Swift 6.1: Test Scoping Traits](https://www.pointfree.co/blog/posts/169-new-in-swift-6-1-test-scoping-traits) — Point-Free · article catalogue
  **Published:** `2025-04-02T00:00:00Z`
  **NeKI brief:** Explains Swift 6.1 Test Scoping Traits as a mechanism for controlling test context before and after execution. Use it when suite-level fixtures must remain isolated under concurrent Swift Testing runs.
- [Modern URL construction in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/modern-url-construction-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2025-03-31`
  **NeKI brief:** Builds URLs with modern Foundation components rather than string concatenation. Use it when paths, query items, and percent encoding must remain correct under optional or user-provided values.
- [Notification action buttons with images in iOS](https://nilcoalescing.com/blog/NotificationActionButtonsWithImages) — Nil Coalescing · article catalogue
  **Published:** `2025-03-31`
  **NeKI brief:** Shows adding icons to actionable push-notification buttons with UNNotificationActionIcon. Use it to make notification actions more recognizable while checking platform and asset requirements.
- [Count the number of objects that pass a test in Swift using count(where:)](https://nilcoalescing.com/blog/CountTheNumberOfObjectsThatPassATestInSwift) — Nil Coalescing · article catalogue
  **Published:** `2025-03-31`
  **NeKI brief:** Counts collection elements satisfying a predicate using readable standard-library operations. Useful for expressing test-like aggregate conditions without manual counters or unnecessary intermediate arrays.
- [Provide macOS system-wide services from your app](https://nilcoalescing.com/blog/macOSSystemWideServices) — Nil Coalescing · article catalogue
  **Published:** `2025-03-21`
  **NeKI brief:** Shows integrating macOS system-wide services into a SwiftUI application. Useful when exposing text or data transformations to other apps through the platform Services menu.
- [WebSocket demo server in Node.js](https://nilcoalescing.com/blog/WebSocketDemoServerInNodeJS) — Nil Coalescing · article catalogue
  **Published:** `2025-03-21`
  **NeKI brief:** A small Node.js WebSocket server exposes connection lifecycle, message framing, and broadcast behavior behind a minimal demo. Follow it to validate a Swift client protocol before introducing production authentication and reconnection policy.
- [Swift Testing Completion Handlers](https://useyourloaf.com/blog/swift-testing-completion-handlers) — Use Your Loaf · article catalogue
  **Published:** `2025-03-10T15:43:28+00:00`
  **NeKI brief:** Uses a Core Data persistent-store example to replace XCTest expectations with Swift Testing’s async confirmation, explaining how to await completion-handler callbacks without blocking the test thread.
- [Testing remote push notifications on iOS simulator](https://nilcoalescing.com/blog/TestingRemotePushOniOSSimulator) — Nil Coalescing · article catalogue
  **Published:** `2025-03-03`
  **NeKI brief:** Explains the Xcode 14 simulator device-token support for remote push testing, including obtaining a token and sending server payloads without a physical device, .apns fixture, or simctl push command.
- [Tapping on Stack Views](https://useyourloaf.com/blog/tapping-on-stack-views) — Use Your Loaf · article catalogue
  **Published:** `2025-02-24T11:01:09+00:00`
  **NeKI brief:** Explains why tapping empty space in a SwiftUI stack may not trigger a gesture and how contentShape changes hit testing. Useful for reliable row and card interactions.
- [Testing SceneStorage state persistence in Xcode](https://nilcoalescing.com/blog/TestingSceneStorageStatePersistenceInXcode) — Nil Coalescing · article catalogue
  **Published:** `2025-02-19`
  **NeKI brief:** Describes a repeatable simulator sequence for testing SceneStorage restoration: background the app, terminate or relaunch it, and verify state after scene recreation. The workflow avoids false positives from merely navigating away within one process.
- [Screenshotbot: Scale up Your Screenshot Tests Without the Friction - iOS Dev Tools](https://iosdev.tools/blog/screenshotbot) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-02-13T14:16:45+00:00`
  **NeKI brief:** Profiles Screenshotbot as scale up Your Screenshot Tests Without the Friction. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Parameterized tests in Swift: Reducing boilerplate code](https://www.avanderlee.com/swift-testing/parameterized-tests-reducing-boilerplate-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-04T08:48:32+00:00`
  **NeKI brief:** Shows how Swift Testing parameterization turns repeated assertions into one @Test with arguments, including custom types and combinations, so edge cases can be expanded without duplicating test functions.
- [Network Link Conditioner: Simulating Slow Networking](https://www.avanderlee.com/debugging/network-link-conditioner-utility) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-27T10:02:13+00:00`
  **NeKI brief:** Shows how Network Link Conditioner profiles latency, bandwidth, and packet loss on Apple platforms. The workflow helps reproduce loading and retry failures under controlled conditions instead of relying on an engineer’s fast local connection.
- [Color mixing in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2025/01/21/color-mixing-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2025-01-21T00:00:00+00:00`
  **NeKI brief:** Explains SwiftUI color mixing for creating derived colors. Use it when an interface needs controlled interpolation between semantic colors while preserving dynamic appearance behavior.
- [RocketSim 13.0: Builds Apps Faster - SwiftLee](https://www.avanderlee.com/xcode/rocketsim-simulator-tool) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-20T13:39:25+00:00`
  **NeKI brief:** Catalogues RocketSim features such as quick builds, touch recordings, device frames, and simulator controls. The link is useful for deciding which repetitive Simulator tasks can be moved into a faster development utility.
- [Swift Parameterized Testing](https://useyourloaf.com/blog/swift-parameterized-testing) — Use Your Loaf · article catalogue
  **Published:** `2025-01-06T10:06:42+00:00`
  **NeKI brief:** Demonstrates Swift Testing’s @Test arguments with single values, Cartesian products, and zip-based pairing, showing how the Test Navigator reports each case and where the two-argument limit shapes test data design.
- [Swift Tutorials: Learn Swift with Easy-to-Follow Code Examples](https://www.avanderlee.com/swift/swift-tutorials-learn-swift-code-examples) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-23T09:17:18+00:00`
  **NeKI brief:** Organizes Swift learning around language fundamentals, testing, concurrency, and UI examples, linking concepts to progressively larger exercises. The index is useful for routing a learner to the next missing prerequisite rather than repeating beginner material.
- [Mocking a network connection in your Swift Tests – Donny Wals](https://www.donnywals.com/mocking-a-network-connection-in-your-swift-tests) — Donny Wals · article catalogue
  **Published:** `2024-12-12T09:56:48+00:00`
  **NeKI brief:** Injecting a controllable network connection keeps Swift tests deterministic and offline, letting failures assert request and response behavior without relying on a live server.
- [Migrating XCTest to Swift Testing](https://useyourloaf.com/blog/migrating-xctest-to-swift-testing) — Use Your Loaf · article catalogue
  **Published:** `2024-12-09T10:59:14+00:00`
  **NeKI brief:** A migration field guide that mixes XCTest and Swift Testing in one target, maps assertions and setup, and calls out the boundary: UI automation and XCTMetric performance tests still require XCTest.
- [Testing completion handler based code in Swift Testing – Donny Wals](https://www.donnywals.com/testing-completion-handler-based-code-in-swift-testing) — Donny Wals · article catalogue
  **Published:** `2024-12-04T09:10:47+00:00`
  **NeKI brief:** Completion-handler APIs are adapted into async Swift Testing tests, where continuations and explicit expectations expose callback ordering; missing exactly-once resumption can hang the suite.
- [Testing requirements with #require in Swift Testing – Donny Wals](https://www.donnywals.com/testing-requirements-with-require-in-swift-testing) — Donny Wals · article catalogue
  **Published:** `2024-11-28T14:02:48+00:00`
  **NeKI brief:** #require turns prerequisite failures into thrown test exits, separating invalid setup from behavioral assertions; use it sparingly so ordinary expectation failures still report together.
- [Asserting state with #expect in Swift Testing – Donny Wals](https://www.donnywals.com/asserting-state-with-expect-in-swift-testing) — Donny Wals · article catalogue
  **Published:** `2024-11-21T10:45:26+00:00`
  **NeKI brief:** #expect records failed boolean assertions without aborting the test, so multiple state mismatches can be reported together instead of hiding later failures behind one early exit.
- [Navigating Pitfalls: The Do's and Don'ts of Gestural Interfaces](https://www.createwithswift.com/navigating-pitfalls-the-dos-and-donts-of-gestural-interfaces) — Create with Swift · article catalogue
  **Published:** `2024-11-12T14:00:25.000Z`
  **NeKI brief:** Examines gesture-only interaction as an accessibility risk and recommends preserving discoverable, alternative controls. It is useful during interaction design reviews where a swipe or multi-finger gesture would otherwise be the sole path.
- [Introducing Swift Testing. Parameterized Tests. | Swift with Majid](https://swiftwithmajid.com/2024/11/12/introducing-swift-testing-parameterized-tests) — Swift with Majid · article catalogue
  **Published:** `2024-11-12T00:00:00+00:00`
  **NeKI brief:** Shows parameterized Swift Testing cases that reuse one test body across input matrices. Useful for expanding edge-case coverage without duplicating assertion and setup code.
- [Introducing Swift Testing. Traits. | Swift with Majid](https://swiftwithmajid.com/2024/11/05/introducing-swift-testing-traits) — Swift with Majid · article catalogue
  **Published:** `2024-11-05T00:00:00+00:00`
  **NeKI brief:** Uses Swift Testing traits to tag, condition, and customize tests. Useful for expressing platform requirements and execution policy close to the test rather than in external schemes.
- [Improving test coverage with parameterized tests in Swift testing](https://www.donnywals.com/improving-test-coverage-with-parameterized-tests-in-swift-testing) — Donny Wals · article catalogue
  **Published:** `2024-10-31T09:59:49+00:00`
  **NeKI brief:** Parameterized Swift Testing runs one test body over representative inputs, reducing duplicated setup while preserving per-case diagnostics and making boundary coverage easier to expand.
- [Introducing Swift Testing. Lifecycle. | Swift with Majid](https://swiftwithmajid.com/2024/10/29/introducing-swift-testing-lifecycle) — Swift with Majid · article catalogue
  **Published:** `2024-10-29T00:00:00+00:00`
  **NeKI brief:** Explains Swift Testing lifecycle hooks and how setup or teardown scopes differ from XCTest methods. Useful for isolating shared fixtures without leaking state between parallel tests.
- [Using the #require macro for Swift Testing - SwiftLee](https://www.avanderlee.com/swift-testing/require-macro) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-28T08:01:48+00:00`
  **NeKI brief:** Explains #require as Swift Testing’s throwing precondition for setup and optional unwrapping, contrasting its fail-fast behavior with #expect and showing how failure messages retain useful source context.
- [Swift Testing basics explained – Donny Wals](https://www.donnywals.com/swift-testing-basics-explained) — Donny Wals · article catalogue
  **Published:** `2024-10-23T10:11:38+00:00`
  **NeKI brief:** Swift Testing replaces XCTest ceremony with traits, expectations, and async tests, shifting suite design toward declarative metadata and explicit required setup.
- [Vapor and Swift Testing: Running tests in parallel - SwiftLee](https://www.avanderlee.com/swift-testing/vapor-and-swift-testing-running-tests-in-parallel) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-22T08:29:49+00:00`
  **NeKI brief:** Explains why Vapor tests become unsafe under Swift Testing’s parallel execution and shows isolation strategies for shared databases and application state, making the concurrency trade-off concrete for server-side Swift.
- [Introducing Swift Testing. Basics. | Swift with Majid](https://swiftwithmajid.com/2024/10/22/introducing-swift-testing-basics) — Swift with Majid · article catalogue
  **Published:** `2024-10-22T00:00:00+00:00`
  **NeKI brief:** Introduces Swift Testing's test declarations, expectations, and setup model. Useful as a migration starting point when replacing XCTest boilerplate while keeping behavioral assertions readable.
- [Testing completion handler APIs with Swift Testing – Donny Wals](https://www.donnywals.com/testing-completion-handler-apis-with-swift-testing) — Donny Wals · article catalogue
  **Published:** `2024-10-16T13:53:50+00:00`
  **NeKI brief:** Completion handlers are bridged into async tests with continuations, making callback order testable; the continuation must resume exactly once or the test can deadlock.
- [Using the #expect macro for Swift Testing - SwiftLee](https://www.avanderlee.com/swift-testing/expect-macro) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-30T11:46:30+00:00`
  **NeKI brief:** Walks through #expect’s expression-aware assertions, including equality, errors, and optional values, and shows how the macro records evaluated subexpressions to make failing tests easier to diagnose.
- [Using Traits to annotate and customize test behavior - SwiftLee](https://www.avanderlee.com/swift-testing/using-traits-to-annotate-and-customize-test-behavior) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-17T07:42:39+00:00`
  **NeKI brief:** Introduces Swift Testing traits for tags, bug links, time limits, and conditional execution, demonstrating how metadata and runtime policies can be attached declaratively to individual tests or suites.
- [Swift Testing: Writing a Modern Unit Test](https://www.avanderlee.com/swift-testing/modern-unit-test) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-10T08:19:39+00:00`
  **NeKI brief:** Builds a modern Swift Testing unit test from a small example, covering @Test, #expect, async code, and descriptive names while highlighting the framework’s macro-driven differences from XCTestCase methods.
- [How to automatically detect memory leaks on CI/CD using UI tests](https://www.polpiella.dev/automatically-detect-memory-leaks-using-ui-tests) — Pol Piella · article catalogue
  **Published:** `2024-08-07T00:00:00.000Z`
  **NeKI brief:** Uses XCTMemoryMetric with xcodebuild’s enablePerformanceTestsDiagnostics flag to emit memory graphs for failed UI tests on physical devices, providing a CI-oriented workflow for detecting regressions without simulator-only evidence.
- [How to programmatically parse the contents of an XCResult bundle](https://www.polpiella.dev/parse-contents-of-xcresult-files) — Pol Piella · article catalogue
  **Published:** `2024-08-01T00:00:00.000Z`
  **NeKI brief:** Shows how to inspect XCResult bundles programmatically, using Apple’s xcresulttool output to extract test names, durations, statuses, attachments, and logs for post-processing in CI pipelines.
- [How to get the checksum of a file in Swift](https://www.polpiella.dev/get-checksum) — Pol Piella · article catalogue
  **Published:** `2024-07-25T00:00:00.000Z`
  **NeKI brief:** A cross-platform Swift checksum helper streams file bytes into a cryptographic hash instead of loading the whole file into memory. The design keeps verification bounded for large artifacts while making algorithm choice an explicit interoperability decision.
- [Swift Testing Bonanza](https://www.pointfree.co/blog/posts/148-swift-testing-bonanza) — Point-Free · article catalogue
  **Published:** `2024-07-24T00:00:00Z`
  **NeKI brief:** Surveys Swift Testing techniques used in Point-Free projects, including traits, parameterization, and dependency control. It provides concrete test-design patterns for keeping asynchronous feature tests deterministic and readable.
- [Unobtrusive and testable issue reporting](https://www.pointfree.co/blog/posts/147-unobtrusive-and-testable-issue-reporting) — Point-Free · article catalogue
  **Published:** `2024-07-23T00:00:00Z`
  **NeKI brief:** Designs issue reporting as an unobtrusive, testable dependency rather than a global crash or alert path. Useful for collecting actionable diagnostics while keeping user-facing reporting separate from feature logic.
- [Test iOS build from production Xcode on beta iOS simulators](https://nilcoalescing.com/blog/TestIOSBuildFromProductionXcodeOnBetaIOSSimulators) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Testing a production Xcode build on beta simulators separates app compatibility from adopting an unfinished toolchain. The workflow is useful for catching OS regressions while keeping release builds reproducible.
- [Swifter and Swifty - Mastering the Swift Testing Framework](https://fatbobman.com/en/posts/mastering-the-swift-testing-framework) — Fatbobman · article catalogue
  **Published:** `2024-07-03T00:12:00.000Z`
  **NeKI brief:** Swift Testing replaces XCTest's class-and-method conventions with traits, parameterized cases, and expression-based expectations. The walkthrough is valuable for mapping setup, discovery, and failure reporting onto a modern Swift-native test suite.
- [Getting started with Swift Testing](https://www.polpiella.dev/swift-testing) — Pol Piella · article catalogue
  **Published:** `2024-06-12T00:00:00.000Z`
  **NeKI brief:** Introduces Swift Testing in the Swift 6 toolchain, then maps representative XCTest cases to the macro-based test and expectation APIs.
- [Swift Testing support for SnapshotTesting](https://www.pointfree.co/blog/posts/146-swift-testing-support-for-snapshottesting) — Point-Free · article catalogue
  **Published:** `2024-06-08T00:00:00Z`
  **NeKI brief:** Connects Swift Testing test functions with SnapshotTesting assertions, preserving snapshot diffs while adopting the newer test framework. Follow it when migrating suites without losing failure artifacts or custom traits.
- [ChatGPT for Swift: Top 5 code generation prompts](https://www.avanderlee.com/swift/chatgpt-code-generation-prompts) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-28T07:00:00+00:00`
  **NeKI brief:** Presents five prompt patterns for generating Swift code, then stresses supplying context, constraints, and tests so output can be reviewed. Useful as a practical checklist for making AI-assisted coding reproducible rather than speculative.
- [Repository design pattern in Swift explained using code examples - SwiftLee](https://www.avanderlee.com/swift/repository-design-pattern) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-13T18:45:10+00:00`
  **NeKI brief:** Uses a repository abstraction to isolate persistence or networking from callers, with protocols enabling substitutions in tests. The examples clarify the trade-off between centralized data access and an extra layer of indirection.
- [iPad 2024 Screen Sizes](https://useyourloaf.com/blog/ipad-2024-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2024-05-13T10:05:13+01:00`
  **NeKI brief:** Summarizes the 2024 iPad Pro and Air point/pixel sizes, scale factors, size classes, safe areas, and landscape camera changes. Keep it as a concrete geometry reference when testing adaptive layouts across the new 11- and 13-inch models.
- [Building an app in the Composable Architecture, from scratch](https://www.pointfree.co/blog/posts/138-building-an-app-in-the-composable-architecture-from-scratch) — Point-Free · article catalogue
  **Published:** `2024-05-09T00:00:00Z`
  **NeKI brief:** Building a feature from scratch in the Composable Architecture makes state, actions, reducer logic, and effects visible in sequence. The workflow is useful for tracing where domain decisions belong before adding navigation or persistence.
- [Testing your App Icon with Parallax Previewer](https://www.createwithswift.com/testing-your-app-icon-parallax-previewer) — Create with Swift · article catalogue
  **Published:** `2024-05-02T13:00:42.000Z`
  **NeKI brief:** Tests an app icon with Parallax Previewer, checking layered appearance behavior before shipping icon variants to supported Apple platforms.
- [Testing your app's accessibility with UI Tests](https://www.createwithswift.com/testing-your-apps-accessibility-ui-tests) — Create with Swift · article catalogue
  **Published:** `2024-04-30T13:09:42.000Z`
  **NeKI brief:** Demonstrates accessibility assertions in XCTest UI tests by querying accessibility labels, traits, and values, turning VoiceOver-facing semantics into repeatable regression checks alongside normal interaction flows.
- [Asking AI to Refactor Swift Code | Swiftjective-C](https://swiftjectivec.com/Asking-AI-to-Refactor-my-Swift-Code) — Swiftjective-C · article catalogue
  **Published:** `2024-04-29T00:00:00-05:00`
  **NeKI brief:** AI-assisted refactoring is evaluated through constrained prompts and human review, keeping architectural intent and compilation evidence ahead of superficially plausible edits.
- [Creating an App Store Connect-like picker for macOS with SwiftUI](https://www.polpiella.dev/app-store-connect-like-picker-with-swiftui) — Pol Piella · article catalogue
  **Published:** `2024-04-27T00:00:00.000Z`
  **NeKI brief:** A macOS picker can combine Menu, Button, hover state, and overlays to reproduce App Store Connect-style selection without a custom AppKit control. The composition keeps interaction declarative while making pointer affordances explicit.
- [Practical SwiftData - Building SwiftUI Applications with Modern Approaches](https://fatbobman.com/en/posts/practical-swiftdata-building-swiftui-applications-with-modern-approaches) — Fatbobman · article catalogue
  **Published:** `2024-03-21T00:20:00.000Z`
  **NeKI brief:** Examines practical SwiftData application structure, including strict-concurrency challenges, model contexts, and SwiftUI integration. Use it to evaluate persistence boundaries and actor isolation before scaling a data-driven app beyond a demo.
- [How to make sure your CI pipelines are always up to date? – Donny Wals](https://www.donnywals.com/how-to-make-sure-your-ci-pipelines-are-always-up-to-date) — Donny Wals · article catalogue
  **Published:** `2024-03-12T14:45:16+00:00`
  **NeKI brief:** Keeping CI current requires treating toolchain and action versions as maintained dependencies, with scheduled review preventing a release-day upgrade surprise.
- [Test-Driven Development (TDD) for bug fixes in Swift - SwiftLee](https://www.avanderlee.com/workflow/test-driven-development-tdd-for-bug-fixes-in-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-03-12T09:19:08+00:00`
  **NeKI brief:** Frames a bug fix as a regression test first, then the smallest implementation change that makes it pass. Useful for preserving the failure case and preventing a narrowly fixed defect from returning.
- [Async Unit Testing: The Comprehensive Guide](https://blog.jacobstechtavern.com/p/async-unit-testing-in-swift-the-comprehensive) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-03-11T17:15:13.685Z`
  **NeKI brief:** Builds asynchronous unit testing from dependency injection and controllable test doubles through async/await, unstructured tasks, and Combine interoperation. Use the staged examples to reason about deterministic setup, cancellation, and ownership of asynchronous work.
- [Optionals in Swift explained: 5 things you should know - SwiftLee](https://www.avanderlee.com/swift/optionals-in-swift-explained-5-things-you-should-know) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-03-05T14:45:22+00:00`
  **NeKI brief:** Walks through optional binding, map/flatMap, nil coalescing, and optional chaining with contrasting examples. Useful for choosing explicit failure handling instead of piling force unwraps into production code.
- [Validate your XCTest utilities and extensions with unit tests](https://www.polpiella.dev/validate-your-xctest-utilities-with-unit-tests) — Pol Piella · article catalogue
  **Published:** `2024-02-29T00:00:00.000Z`
  **NeKI brief:** Testing XCTest helpers like production code catches incorrect expectations around asynchronous fulfillment, failure messages, and cleanup. The article turns test infrastructure into a maintained API rather than trusting it implicitly in every suite.
- [How to use @ScaledMetric in SwiftUI for Dynamic Type support](https://www.avanderlee.com/swiftui/scaledmetric-dynamic-type-support) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-02-13T09:08:14+00:00`
  **NeKI brief:** Uses @ScaledMetric to scale custom dimensions with the user's Dynamic Type setting, alongside text styles. Useful when controls and spacing need accessibility scaling without manually observing size categories.
- [Embracing Spatial Computing: the Speculative Spatial Design Canvas](https://www.createwithswift.com/embracing-spatial-computing-the-speculative-spatial-design-canvas) — Create with Swift · article catalogue
  **Published:** `2024-02-01T14:43:41.000Z`
  **NeKI brief:** Presents a speculative spatial design canvas and its use with artboards, development workflow, and visionOS Simulator testing. Useful for turning early spatial ideas into testable hypotheses before implementation detail or visual polish hides fundamental interaction and comfort questions.
- [StoreKit testing in Swift | Swift with Majid](https://swiftwithmajid.com/2024/01/09/storekit-testing-in-swift) — Swift with Majid · article catalogue
  **Published:** `2024-01-09T00:00:00+00:00`
  **NeKI brief:** Covers StoreKit 2 testing with a local StoreKit configuration, async product and transaction APIs, and test-session controls, enabling purchase-flow verification without contacting the App Store.
- [SwiftLee 2023: A Year in Review - SwiftLee](https://www.avanderlee.com/general/swiftlee-2023-a-year-in-review) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-27T08:00:00+00:00`
  **NeKI brief:** Summarizes SwiftLee's 2023 growth across articles, newsletters, and RocketSim. It provides historical creator-business context and shows how multiple channels were combined, not current technical guidance.
- [Mastering MapKit in SwiftUI. Basics. | Swift with Majid](https://swiftwithmajid.com/2023/11/28/mastering-mapkit-in-swiftui-basics) — Swift with Majid · article catalogue
  **Published:** `2023-11-28T00:00:00+00:00`
  **NeKI brief:** Introduces MapKit's SwiftUI map composition and annotation model. Use it when moving from imperative map delegates to state-driven regions, content, and selection handling.
- [My Toddler Loves Planes, So I Built Her A Radar](https://blog.jacobstechtavern.com/p/my-toddler-loves-planes-so-i-built) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-11-27T18:00:26.285Z`
  **NeKI brief:** Builds an iOS flight-radar experience from real aircraft data, using map presentation and altitude-aware visual reasoning to make nearby flights understandable. Useful as a product case study where external data quality and spatial UI decisions interact.
- [Unit testing async/await Swift code - SwiftLee](https://www.avanderlee.com/concurrency/unit-testing-async-await) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-11-21T07:52:59+00:00`
  **NeKI brief:** Shows how to structure async XCTest methods, await asynchronous values, and test throwing paths without races. The examples cover expectations and actor-aware setup, giving a concrete migration path from callback-based tests.
- [Unit Test the Observation Framework](https://blog.jacobstechtavern.com/p/unit-test-the-observation-framework) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-11-13T17:00:43.653Z`
  **NeKI brief:** Shows how to unit-test code built on the Observation framework, with attention to reliable view-model behavior.
- [How to Observe Data Changes in SwiftData using Persistent History Tracking](https://fatbobman.com/en/posts/persistent-history-tracking-in-swiftdata) — Fatbobman · article catalogue
  **Published:** `2023-11-02T00:12:00.000Z`
  **NeKI brief:** SwiftData persistent history exposes transactions from the same store, including widgets and batch work, so a client can react selectively instead of treating every save alike. The article shows filtering, replay, and tests for deterministic change handling.
- [Building and testing Swift packages on Windows using GitHub Actions](https://www.polpiella.dev/running-swift-on-widnows-with-gha) — Pol Piella · article catalogue
  **Published:** `2023-11-01T00:00:00.000Z`
  **NeKI brief:** GitHub Actions can exercise a Swift package on Windows, exposing filesystem, Foundation, and path assumptions hidden by macOS CI. A matrix job turns portability into a repeatable test rather than a late release surprise.
- [Mastering TipKit - Basics](https://fatbobman.com/en/posts/mastering-tipkit-basic) — Fatbobman · article catalogue
  **Published:** `2023-10-18T00:12:00.000Z`
  **NeKI brief:** TipKit combines eligibility rules, display events, and persistent tip state to control contextual education. The basics explain where configuration and donation timing belong, useful for avoiding tips that appear too early or never qualify.
- [Using Core Data and Swift Data side by side](https://www.polpiella.dev/core-data-and-swift-data) — Pol Piella · article catalogue
  **Published:** `2023-10-05T00:00:00.000Z`
  **NeKI brief:** Compares running Core Data and SwiftData side by side, focusing on model and persistence boundaries during migration. Follow it when incrementally adopting SwiftData without rewriting an established store all at once.
- [MacroTesting 0.2.0: Test more with less](https://www.pointfree.co/blog/posts/115-macrotesting-0-2-0-test-more-with-less) — Point-Free · article catalogue
  **Published:** `2023-10-03T00:00:00Z`
  **NeKI brief:** Describes MacroTesting’s snapshot-based harness for Swift macro expansion, including failure diffs and fixture updates, so compiler-plugin behavior can be reviewed as concise source transformations.
- [Supporting Dynamic Type and Larger Text in your app to enhance Accessibility](https://www.createwithswift.com/supporting-dynamic-type-and-larger-text-in-your-app-to-enhance-accessibility) — Create with Swift · article catalogue
  **Published:** `2023-09-21T13:00:41.000Z`
  **NeKI brief:** Explains preparing SwiftUI text for Larger Text by using scalable text styles, flexible layout, and testing across content-size categories. Follow it when fixed frames or truncation make accessibility-size content lose meaning.
- [A new tool for testing macros in Swift](https://www.pointfree.co/blog/posts/114-a-new-tool-for-testing-macros-in-swift) — Point-Free · article catalogue
  **Published:** `2023-09-18T00:00:00Z`
  **NeKI brief:** Introduces a macro-testing tool that compares expanded source against expected output. Useful for regression-testing code generation without relying only on downstream compilation failures.
- [Swift on Linux CI/CD using swiftly](https://www.polpiella.dev/setting-up-swift-on-linux-ci-cd-using-swiftly) — Pol Piella · article catalogue
  **Published:** `2023-09-13T00:00:00.000Z`
  **NeKI brief:** Swiftly pins and installs a chosen Swift toolchain on Linux runners before SwiftPM builds execute. This makes CI versions reproducible and exposes portability failures independently from the developer's local Xcode installation.
- [Inline Snapshot Testing](https://www.pointfree.co/blog/posts/113-inline-snapshot-testing) — Point-Free · article catalogue
  **Published:** `2023-09-13T00:00:00Z`
  **NeKI brief:** Introduces inline snapshot testing, keeping expected output beside the test and updating it deliberately when behavior changes; the examples clarify reviewable diffs for serialized values and rendered output.
- [Combine, async/await, and Unit Testing](https://blog.jacobstechtavern.com/p/combine-asyncawait-and-unit-testing) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-08-22T08:15:10.291Z`
  **NeKI brief:** Connects Combine, async/await, and unit testing when designing and verifying asynchronous application behavior.
- [Advanced async testing: Unstructured concurrency](https://blog.jacobstechtavern.com/p/async-testing-masterclass-4-advanced) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-08-01T08:15:49.247Z`
  **NeKI brief:** Explores advanced async testing with unstructured concurrency and the resulting control and cancellation concerns. Use it to reason about test lifetimes and task cleanup before adopting detached or manually managed tasks.
- [Localization testing in Xcode - SwiftLee](https://www.avanderlee.com/xcode/localization-testing-in-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-08-01T07:08:07+00:00`
  **NeKI brief:** Configures Xcode schemes and previews to test localized strings, right-to-left layouts, and longer translations. Useful for finding truncation and layout assumptions before translators or users expose them.
- [Mastering charts in SwiftUI. Scrolling. | Swift with Majid](https://swiftwithmajid.com/2023/07/25/mastering-charts-in-swiftui-scrolling) — Swift with Majid · article catalogue
  **Published:** `2023-07-25T00:00:00+00:00`
  **NeKI brief:** Shows how Swift Charts can scroll through dense data while preserving axes and marks. Scrolling improves inspection of long series, but visible-range state should drive expensive aggregation rather than rendering every point eagerly.
- [Reliably testing async code in Swift](https://www.pointfree.co/blog/posts/110-reliably-testing-async-code-in-swift) — Point-Free · article catalogue
  **Published:** `2023-07-19T00:00:00Z`
  **NeKI brief:** Analyzes flaky asynchronous tests and presents deterministic scheduling and clock-control techniques, explaining how explicit task coordination removes sleeps and makes concurrent effects reproducible.
- [Unit Testing with async/await](https://blog.jacobstechtavern.com/p/async-testing-masterclass-3-the-basics) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-07-18T08:15:53.603Z`
  **NeKI brief:** Shows the fundamentals of unit testing async/await code, including awaiting work and asserting outcomes. It is a practical entry point, but concurrency isolation and framework APIs should be checked against the target Swift version.
- [Announcing Concurrency Extras: Useful, testable Swift concurrency.](https://www.pointfree.co/blog/posts/109-announcing-concurrency-extras-useful-testable-swift-concurrency) — Point-Free · article catalogue
  **Published:** `2023-07-18T00:00:00Z`
  **NeKI brief:** ConcurrencyExtras packages testable helpers around Swift concurrency, giving code explicit control over clocks, task behavior, and isolation in tests. The library addresses determinism without pretending production scheduling can be made globally synchronous.
- [Unidirectional flow in Swift | Swift with Majid](https://swiftwithmajid.com/2023/07/11/unidirectional-flow-in-swift) — Swift with Majid · article catalogue
  **Published:** `2023-07-11T00:00:00+00:00`
  **NeKI brief:** Models state, actions, and reducers as a one-way flow, making mutations traceable and testable. The approach reduces incidental coupling, while large reducers need decomposition to avoid creating a new central bottleneck.
- [The Secret to Flawless SwiftUI Animations - A Deep Dive into Transactions](https://fatbobman.com/en/posts/mastering-transaction) — Fatbobman · article catalogue
  **Published:** `2023-06-27T00:12:00.000Z`
  **NeKI brief:** SwiftUI transactions carry animation intent through the update tree, distinguishing implicit from explicit animation and allowing local overrides. Tracing transaction propagation is a practical way to explain animations that unexpectedly start, stop, or use the wrong curve.
- [Unit Testing Masterclass: Mocking like a Pro](https://blog.jacobstechtavern.com/p/async-testing-masterclass-2-mocking) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-06-20T18:00:52.462Z`
  **NeKI brief:** Covers mock design for testing asynchronous code and the trade-offs of different test doubles. Use it when deciding which dependencies deserve protocols, fakes, or recorded fixtures in Swift tests.
- [Swift Macros: Extend Swift with New Kinds of Expressions](https://www.avanderlee.com/swift/macros) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-13T08:03:31+00:00`
  **NeKI brief:** Explains Swift macro roles and expansion, distinguishing freestanding from attached macros and showing generated declarations. Useful for evaluating when compile-time code generation reduces boilerplate without obscuring API behavior.
- [How to test In-App purchases in Development | Sarunw](https://sarunw.com/posts/test-in-app-purchases-in-development) — Sarunw · article catalogue
  **Published:** `2023-06-12`
  **NeKI brief:** Sets up App Store Connect sandbox test users and signs in through the development purchase flow instead of using a personal Apple ID. The caveats explain why local StoreKit testing and sandbox behavior should be treated as separate test environments.
- [Xcode Cloud: Generating and translating TestFlight test notes automatically](https://www.polpiella.dev/setting-testflight-test-notes-for-xcode-cloud-builds) — Pol Piella · article catalogue
  **Published:** `2023-06-09T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud automation generates localized TestFlight test notes through build metadata and APIs. It is useful for treating release communication as pipeline output, with authentication and locale mapping kept outside app code.
- [Dependency Injection Demystified](https://blog.jacobstechtavern.com/p/async-testing-masterclass-1-dependency) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-06-06T18:01:07.294Z`
  **NeKI brief:** Explains dependency injection as a testability boundary for asynchronous Swift code. Follow it to separate side effects from assertions and to make async tests deterministic without relying on production services.
- [Navigation tools come to the Composable Architecture](https://www.pointfree.co/blog/posts/106-navigation-tools-come-to-the-composable-architecture) — Point-Free · article catalogue
  **Published:** `2023-05-30T00:00:00Z`
  **NeKI brief:** Navigation tools model presentation and destination state inside a feature domain, allowing tests to exercise routing decisions without a live UI. The integration trades imperative convenience for explicit state transitions.
- [Creating a SwiftUI App to generate Text Completions with GPT-3.5 through the OpenAI API](https://www.createwithswift.com/creating-a-swiftui-app-to-generate-text-completions-with-gpt-3-5-through-the-openai-api) — Create with Swift · article catalogue
  **Published:** `2023-05-23T08:50:54.000Z`
  **NeKI brief:** Builds a simple SwiftUI client for GPT-3.5 text completions through an OpenAI package and SPM. Useful as an historical example of separating API setup, a test interface, and generated-text presentation before designing a production AI feature.
- [10 Tips to Get Your App Featured on the App Store - SwiftLee](https://www.avanderlee.com/optimization/getting-app-featured-app-store) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-05-23T07:48:51+00:00`
  **NeKI brief:** Shares tactics the author associates with repeated App Store editorial featuring, such as polish, timing, and presentation. Treat the list as a hypothesis checklist because editorial selection is discretionary and changes.
- [API availability in Swift | Swift with Majid](https://swiftwithmajid.com/2023/05/17/api-availability-in-swift) — Swift with Majid · article catalogue
  **Published:** `2023-05-17T00:00:00+00:00`
  **NeKI brief:** Explains availability annotations and conditional execution for supporting APIs across OS versions. Marking declarations precisely lets the compiler enforce deployment boundaries instead of scattering version checks through call sites.
- [Testing your app's accessibility with the Accessibility Inspector](https://www.createwithswift.com/testing-you-apps-accessibilty-with-the-accessibility-inspector) — Create with Swift · article catalogue
  **Published:** `2023-05-05T07:49:00.000Z`
  **NeKI brief:** Uses Xcode’s Accessibility Inspector to audit an app’s element tree, labels, traits, and actions, showing an interactive diagnostic loop before encoding the discovered contract in automated tests.
- [Xcode Previews: What is it, and how to use it | Sarunw](https://sarunw.com/posts/xcode-previews) — Sarunw · article catalogue
  **Published:** `2023-05-04`
  **NeKI brief:** Walks through creating and opening Xcode Previews with PreviewProvider and the canvas, including preview variants and device context. It is a workflow reference for shortening visual iteration without changing runtime navigation.
- [Optimizing your app for Network Reachability - SwiftLee](https://www.avanderlee.com/swift/optimizing-network-reachability) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-25T07:45:16+00:00`
  **NeKI brief:** Uses NWPathMonitor to observe connectivity without treating reachability as proof that a request will succeed. Useful for gating retries or UI hints while keeping the server response authoritative.
- [Scheduling app releases with Xcode Cloud](https://www.polpiella.dev/scheduling-app-releases-with-xcode-cloud) — Pol Piella · article catalogue
  **Published:** `2023-04-19T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud scheduling coordinates release builds with App Store delivery windows. The guide is useful for separating build readiness from release approval, so automation does not bypass human checks for production distribution.
- [Deeplink URL handling in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/deeplink-url-handling) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-18T07:00:00+00:00`
  **NeKI brief:** Implements SwiftUI deep links by parsing incoming URLs, mapping routes into navigation state, and handling links while the app is active or launching. It highlights where scene and view lifecycle timing affects reliable routing.
- [Deploying beta versions of your app to TestFlight and AppCenter using Xcode Cloud](https://www.polpiella.dev/how-to-deploy-beta-versions-of-your-app-to-testflight-and-appcenter-with-xcode-cloud) — Pol Piella · article catalogue
  **Published:** `2023-04-12T00:00:00.000Z`
  **NeKI brief:** This Xcode Cloud workflow distributes beta builds to TestFlight and App Center from one pipeline. Follow it to compare destination credentials, artifact handling and tester feedback loops without coupling them to source code.
- [How to fix "You are not authorized to make purchases of this InApp in Sandbox at this time" error | Sarunw](https://sarunw.com/posts/how-to-fix-you-are-not-authorized-to-make-purchases-of-this-inapp-in-sandbox-at-this-time-error) — Sarunw · article catalogue
  **Published:** `2023-03-29`
  **NeKI brief:** Explains the Sandbox purchase authorization error as an environment and account-state problem, then lists reset checks. Use it to distinguish StoreKit configuration failures from code defects before changing transaction handling.
- [Location Simulation in Xcode's Simulator - SwiftLee](https://www.avanderlee.com/workflow/location-simulation-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-03-28T07:33:04+00:00`
  **NeKI brief:** Configures custom GPX routes and location simulation in Xcode to exercise geofencing and map behavior. Useful for repeatable location tests that would be difficult to reproduce with manual device movement.
- [Activities and attachments in the XCTest framework | Swift with Majid](https://swiftwithmajid.com/2023/03/21/activities-and-attachments-in-xctest-framework) — Swift with Majid · article catalogue
  **Published:** `2023-03-21T00:00:00+00:00`
  **NeKI brief:** Uses XCTest activities and attachments to group diagnostics and preserve screenshots or logs with failures. Structured evidence shortens debugging cycles, but attachments should remain bounded to avoid bloating CI results.
- [Performance testing in Swift using the XCTest framework | Swift with Majid](https://swiftwithmajid.com/2023/03/15/performance-testing-in-swift-using-xctest-framework) — Swift with Majid · article catalogue
  **Published:** `2023-03-15T00:00:00+00:00`
  **NeKI brief:** Builds XCTest performance measurements around repeatable blocks and baselines. Reliable results require controlled inputs and environment noise; a single fast run is not evidence of a regression fix.
- [Creating a SwiftUI App to generate images with Dall-E through the OpenAI API](https://www.createwithswift.com/creating-a-swiftui-app-to-generate-images-with-dall-e-through-the-openai-api) — Create with Swift · article catalogue
  **Published:** `2023-03-07T14:03:20.000Z`
  **NeKI brief:** Builds a SwiftUI image-generation experiment using DALL-E through an OpenAI package. Useful for tracing the path from package integration to a small testing UI, while recognizing that authentication, cost, safety, and response handling need production-specific design.
- [How to Run code in Release build in Xcode | Sarunw](https://sarunw.com/posts/run-code-in-release-build-in-xcode) — Sarunw · article catalogue
  **Published:** `2023-02-28`
  **NeKI brief:** Runs an app with Xcode's Release configuration to expose optimization-only behavior and performance characteristics. Release diagnostics complement Debug testing, but stripped assertions and instrumentation mean failures need deliberate logging or profiling.
- [Composable navigation beta](https://www.pointfree.co/blog/posts/104-composable-navigation-beta) — Point-Free · article catalogue
  **Published:** `2023-02-27T00:00:00Z`
  **NeKI brief:** Composable navigation represents destination state in reducers, allowing deep-link and test flows to share the same transitions. The beta framing signals that migration APIs and semantics need validation before adoption.
- [Creating a SwiftUI App to interact with the OpenAI ChatGPT API](https://www.createwithswift.com/building-a-swiftui-app-to-interact-with-the-openai-chatgpt-api) — Create with Swift · article catalogue
  **Published:** `2023-02-14T09:44:19.000Z`
  **NeKI brief:** Builds a small SwiftUI client around a Swift OpenAI package and a test interface for ChatGPT requests. Follow it to trace request-to-view-state wiring, while replacing exposed-key patterns with a secure service boundary.
- [Modern SwiftUI: Testing](https://www.pointfree.co/blog/posts/98-modern-swiftui-testing) — Point-Free · article catalogue
  **Published:** `2023-01-27T00:00:00Z`
  **NeKI brief:** Modern SwiftUI testing focuses on state transitions and dependency behavior before rendering assertions, keeping most tests deterministic. The workflow reserves UI-level checks for behavior that truly crosses the presentation boundary.
- [Setting up a simple local web socket server – Donny Wals](https://www.donnywals.com/setting-up-a-simple-local-web-socket-server) — Donny Wals · article catalogue
  **Published:** `2023-01-24T09:00:58+00:00`
  **NeKI brief:** A local WebSocket server provides a controllable peer for app development, separating protocol experiments from production infrastructure while requiring lifecycle cleanup.
- [Mastering charts in SwiftUI. Mark styling. | Swift with Majid](https://swiftwithmajid.com/2023/01/18/mastering-charts-in-swiftui-mark-styling) — Swift with Majid · article catalogue
  **Published:** `2023-01-18T00:00:00+00:00`
  **NeKI brief:** Explains styling Swift Charts marks through visual channels such as color and size. Follow it when encoding categories or emphasis while keeping chart semantics understandable beyond decoration.
- [Unwrap Swift optional value in Switch case | Sarunw](https://sarunw.com/posts/optional-binding-switch-case) — Sarunw · article catalogue
  **Published:** `2023-01-01`
  **NeKI brief:** Combines optional binding with switch cases to unwrap values at the branch boundary, keeping success and nil handling explicit without force casts.
- [Configuring UI tests with launch arguments](https://www.polpiella.dev/configuring-ui-tests-with-launch-arguments) — Pol Piella · article catalogue
  **Published:** `2022-12-14T00:00:00.000Z`
  **NeKI brief:** Launch arguments let UI tests set deterministic app configuration before the process starts. Use them to disable network-dependent behavior or seed states, keeping production-only code paths protected from test configuration leaks.
- [Testing Apps with an iPhone and the CarPlay Simulator](https://www.createwithswift.com/testing-apps-with-an-iphone-and-the-carplay-simulator) — Create with Swift · article catalogue
  **Published:** `2022-12-08T13:23:33.000Z`
  **NeKI brief:** Shows testing an iPhone app with the CarPlay Simulator, including target setup and simulator interaction. Use it to validate scene lifecycle and restricted driving UI separately from handset tests.
- [SwiftUI and Core Data - Data Fetching](https://fatbobman.com/en/posts/modern-core-data-fetcher) — Fatbobman · article catalogue
  **Published:** `2022-12-06T00:20:00.000Z`
  **NeKI brief:** A dedicated Core Data fetcher separates request construction, context access, and published results, making asynchronous data loading explicit. Follow it when view code has become entangled with fetch timing and cancellation.
- [Collecting GitHub Action workflow metrics using Swift](https://www.polpiella.dev/collecting-gihub-actions-workflow-metrics-with-swift) — Pol Piella · article catalogue
  **Published:** `2022-11-30T00:00:00.000Z`
  **NeKI brief:** A Swift command-line tool can collect GitHub Actions metrics through asynchronous API requests. Use pagination, rate-limit handling and stable aggregation, keeping the reporting tool independent of any individual workflow's success.
- [SwiftUI and Core Data - Data Definition](https://fatbobman.com/en/posts/modern-core-data-data-definition) — Fatbobman · article catalogue
  **Published:** `2022-11-29T00:20:00.000Z`
  **NeKI brief:** Core Data data definition in a SwiftUI app establishes entities, identity, and optionality before view observation begins. The guide helps prevent model shortcuts that later complicate predicates, migrations, and bindings.
- [clipped() doesn’t affect hit testing – Ole Begemann](https://oleb.net/2022/clipped-hit-testing) — Ole Begemann · article catalogue
  **Published:** `2022-11-24T18:30:58Z`
  **NeKI brief:** Shows that clipping a SwiftUI view does not automatically constrain its hit-testing region. Use it when oversized content intercepts touches outside its visible bounds and the fix requires an explicit content shape.
- [SwiftUI and Core Data - The Challenges](https://fatbobman.com/en/posts/modern-core-data-problem) — Fatbobman · article catalogue
  **Published:** `2022-11-22T00:20:00.000Z`
  **NeKI brief:** Using Core Data from SwiftUI exposes friction around context confinement, change propagation, and generated object lifetimes. The problem analysis is useful for choosing explicit boundaries before adding observation or convenience wrappers.
- [Testing your release pipeline using Fastlane](https://www.polpiella.dev/testing-your-release-pipeline-using-fastlane) — Pol Piella · article catalogue
  **Published:** `2022-11-19T00:00:00.000Z`
  **NeKI brief:** Fastlane is used to test release automation before production distribution. Follow it to exercise signing, metadata and artifact steps in a controlled lane, where pipeline failures become repeatable test cases.
- [Getting started with Unit Tests in Swift - SwiftLee](https://www.avanderlee.com/swift/unit-tests-best-practices) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-01T08:57:10+00:00`
  **NeKI brief:** Covers unit-test isolation, naming, deterministic fixtures, and focused assertions in Swift. Useful for reducing flaky tests and making failures identify behavior rather than implementation details.
- [Non-exhaustive testing in the Composable Architecture](https://www.pointfree.co/blog/posts/83-non-exhaustive-testing-in-the-composable-architecture) — Point-Free · article catalogue
  **Published:** `2022-10-31T05:00:00Z`
  **NeKI brief:** Non-exhaustive reducer tests focus assertions on behavior relevant to a scenario while allowing unrelated state changes. The approach reduces brittle fixtures but requires teams to decide which omissions would hide a regression.
- [Ask Apple 2022 Q&A Related to SwiftUI (Part 1)](https://fatbobman.com/en/posts/swiftui-of-ask-apple-2022-1) — Fatbobman · article catalogue
  **Published:** `2022-10-27T00:12:00.000Z`
  **NeKI brief:** Ask Apple SwiftUI answers capture framework guidance on layout, state, and navigation directly from engineers, including limitations often absent from API signatures. Use it as historical context before applying a workaround.
- [Open Sourcing swift-clocks](https://www.pointfree.co/blog/posts/82-open-sourcing-swift-clocks) — Point-Free · article catalogue
  **Published:** `2022-10-24T05:00:00Z`
  **NeKI brief:** A controllable clock dependency lets asynchronous features test time-based behavior deterministically instead of sleeping in tests. Production code can still use the live clock through the same boundary.
- [How to Upload dSYM to Firebase using upload_symbols_to_crashlytics and SPM | Sarunw](https://sarunw.com/posts/upload-dsym-to-firebase-with-fastlane) — Sarunw · article catalogue
  **Published:** `2022-10-23`
  **NeKI brief:** Uploads dSYM files to Firebase Crashlytics with Fastlane and SPM, preserving symbolication when Xcode build artifacts change across release configurations.
- [iPhone 14 Screen Sizes](https://useyourloaf.com/blog/iphone-14-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2022-09-12T10:56:55+01:00`
  **NeKI brief:** Records the iPhone 14 generation’s point and pixel dimensions, scale factors, size classes, and safe-area insets, including the Dynamic Island change on Pro models. Use it when legacy device geometry still matters to adaptive layout and regression testing.
- [Improving Composable Architecture performance](https://www.pointfree.co/blog/posts/80-improving-composable-architecture-performance) — Point-Free · article catalogue
  **Published:** `2022-09-08T05:00:00Z`
  **NeKI brief:** Performance work in a reducer architecture starts by measuring state propagation and identifying unnecessary copies or view updates. The article routes to concrete optimization trade-offs without abandoning value semantics.
- [Testing SwiftUI Bindings in Xcode Previews | Swiftjective-C](https://swiftjectivec.com/Testing-SwiftUI-Bindings-in-Xcode-Previews) — Swiftjective-C · article catalogue
  **Published:** `2022-09-01T00:00:00-05:00`
  **NeKI brief:** Previews can exercise binding-driven states with controllable sample data, making interaction variants visible before writing a full UI test.
- [Unit Test Setup And Teardown](https://useyourloaf.com/blog/unit-test-setup-and-teardown) — Use Your Loaf · article catalogue
  **Published:** `2022-08-22T12:39:29+01:00`
  **NeKI brief:** Maps XCTest’s synchronous, throwing, and async setup/teardown hooks to their execution order and failure semantics. It helps choose the narrowest lifecycle method for required preparation, asynchronous cleanup, and tests that still need XCTest-only features.
- [Faster StoreKit testing by syncing in-app purchase products](https://www.avanderlee.com/xcode/storekit-testing-syncing-configuration-file) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-16T07:00:00+00:00`
  **NeKI brief:** Uses StoreKit configuration synchronization to refresh local in-app-purchase products from App Store Connect, reducing manual fixture drift. Useful for faster purchase testing while keeping local products aligned with production metadata.
- [Shared with You implementation and testing explained - SwiftLee](https://www.avanderlee.com/swift/shared-with-you) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-09T15:18:02+00:00`
  **NeKI brief:** Integrates Shared with You by saving incoming metadata, exposing a SWHighlightCenter, and testing shared URLs. Useful for making content discoverable in system surfaces without building a parallel sharing database.
- [Async Composable Architecture](https://www.pointfree.co/blog/posts/79-async-composable-architecture) — Point-Free · article catalogue
  **Published:** `2022-08-08T05:00:00Z`
  **NeKI brief:** Async effects integrate structured concurrency into reducer workflows, making cancellation and task lifetime part of feature logic. The design reduces callback plumbing but requires disciplined actor and dependency boundaries.
- [Advances in Swift Package Manager's dependency access control](https://www.polpiella.dev/advances-in-swift-package-access-control) — Pol Piella · article catalogue
  **Published:** `2022-08-03T00:00:00.000Z`
  **NeKI brief:** Swift Package Manager access-control changes refine which declarations cross target boundaries. The article is useful for modular API design, where package visibility should expose capabilities without leaking implementation types.
- [Content transition in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2022/08/02/content-transition-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2022-08-02T00:00:00+00:00`
  **NeKI brief:** Applies contentTransition to animate changing values without replacing the surrounding view hierarchy. The effect works best for small semantic updates; broad identity changes can still reset state and produce distracting motion.
- [Code generation using Swift Package Plugins](https://www.polpiella.dev/code-generation-using-swift-package-plugins) — Pol Piella · article catalogue
  **Published:** `2022-07-05T00:00:00.000Z`
  **NeKI brief:** A Swift package plugin can inspect package inputs and generate source before compilation. Use deterministic output and declared inputs, keeping generated APIs reviewable and avoiding plugins that hide essential build-time dependencies.
- [Introducing XCTUnimplemented](https://www.pointfree.co/blog/posts/77-introducing-xctunimplemented) — Point-Free · article catalogue
  **Published:** `2022-06-29T05:00:00Z`
  **NeKI brief:** XCTUnimplemented creates test-only dependency implementations that fail on unexpected endpoint use, while explicit placeholders cover required return values. Use it to prove side effects stay absent unless a test deliberately configures them.
- [Scripting in Swift: Git Hooks](https://www.polpiella.dev/scripting-in-swift-git-hooks) — Pol Piella · article catalogue
  **Published:** `2022-05-14T00:00:00.000Z`
  **NeKI brief:** Swift scripts can run as Git hooks to enforce repository checks before commits or pushes. Follow it to build typed tooling, while keeping hook installation explicit so contributors are not surprised by local automation.
- [Memory leaks prevention using an autoreleasepool in unit tests - SwiftLee](https://www.avanderlee.com/swift/memory-leaks-unit-tests) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-05-10T07:25:29+00:00`
  **NeKI brief:** Uses autoreleasepool around repeated unit-test allocations to surface leaks and bound temporary Objective-C memory. Useful for differentiating retained-object leaks from allocator growth during stress tests.
- [Handle Keyboard Presses Using SwiftUI in macOS | Swiftjective-C](https://swiftjectivec.com/Handling-Keyboard-Presses-in-SwiftUI-for-macOS) — Swiftjective-C · article catalogue
  **Published:** `2022-05-09T00:00:00-05:00`
  **NeKI brief:** Keyboard handling in macOS SwiftUI maps key events into focused view behavior, requiring clear responder ownership and a fallback for standard shortcuts.
- [Using Combine’s futures and subjects | Swift by Sundell](https://www.swiftbysundell.com/articles/using-combine-futures-and-subjects) — Swift by Sundell · article catalogue
  **Published:** `2022-05-07`
  **NeKI brief:** Shows how Future adapts one-shot callback results and subjects expose externally-driven events without writing custom publishers. The distinction helps choose ownership and replay semantics when adding Combine to existing APIs.
- [Logging in Swift | Swift with Majid](https://swiftwithmajid.com/2022/04/06/logging-in-swift) — Swift with Majid · article catalogue
  **Published:** `2022-04-06T00:00:00+00:00`
  **NeKI brief:** Introduces structured logging with Apple's Logger APIs. Use it when production diagnostics need privacy-aware categories and levels rather than unstructured print statements.
- [Getting Started with Swift AWS Lambda Runtime](https://www.createwithswift.com/tutorial-getting-started-with-swift-aws-lambda-runtime) — Create with Swift · article catalogue
  **Published:** `2022-03-22T16:41:53.000Z`
  **NeKI brief:** Introduces the Swift AWS Lambda runtime, handler structure, event decoding, and deployment boundary. Use it to separate serverless request processing from client concerns and make failures observable.
- [How to set UserDefaults value with Launch Arguments | Sarunw](https://sarunw.com/posts/how-to-set-userdefaults-value-with-launch-arguments) — Sarunw · article catalogue
  **Published:** `2022-03-10`
  **NeKI brief:** Use launch arguments to override UserDefaults values during tests or debug runs without changing persistent app state manually. Define predictable argument-to-key mapping and reset behavior, so test scenarios remain reproducible across simulator and CI launches.
- [Swift actors: How do they work, and what kinds of problems do they solve? | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-actors) — Swift by Sundell · article catalogue
  **Published:** `2022-03-07`
  **NeKI brief:** Explains Swift actors as isolated mutable-state containers. Use it when concurrent tasks share data and serialization is safer than manually locking every access.
- [Async Core Data Testing](https://useyourloaf.com/blog/async-core-data-testing) — Use Your Loaf · article catalogue
  **Published:** `2022-02-28T14:36:12+00:00`
  **NeKI brief:** Tests asynchronous Core Data operations with explicit completion synchronization, preventing false positives where a test exits before the store work has actually finished.
- [Redux-like state container in SwiftUI. Swift concurrency model. | Swift with Majid](https://swiftwithmajid.com/2022/02/17/redux-like-state-container-in-swiftui-part5) — Swift with Majid · article catalogue
  **Published:** `2022-02-17T00:00:00+00:00`
  **NeKI brief:** Applies Swift concurrency to a Redux-like SwiftUI state container, serializing actions and publishing state changes. The design clarifies event flow, while actor isolation and main-actor delivery must be chosen deliberately.
- [Writing testable code when using SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/writing-testable-code-when-using-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2022-02-17`
  **NeKI brief:** Moves stateful UI decisions into independently testable types and injects dependencies at the view boundary. This keeps SwiftUI declarations thin while allowing behavior to be verified without rendering the entire interface.
- [Embedding a dylib in a Swift Package](https://www.polpiella.dev/embedding-a-dylib-in-a-swift-package) — Pol Piella · article catalogue
  **Published:** `2022-02-12T00:00:00.000Z`
  **NeKI brief:** Embeds a dynamic library in a Swift package. Use it when distributing binary dependencies and needing explicit packaging, runtime loading, and platform compatibility handling.
- [Setting up Xcode Cloud for Automated Builds, Tests and Distribution](https://www.createwithswift.com/tutorial-setting-up-xcode-cloud-for-automated-builds-tests-and-distribution) — Create with Swift · article catalogue
  **Published:** `2022-02-11T11:48:00.000Z`
  **NeKI brief:** Walks through Xcode Cloud setup for automated builds, tests, and distribution. Separate workflow triggers, signing credentials, environments, and artifact destinations so release automation remains auditable.
- [Microapps architecture in Swift. Dependency Injection. | Swift with Majid](https://swiftwithmajid.com/2022/02/02/microapps-architecture-in-swift-dependency-injection) — Swift with Majid · article catalogue
  **Published:** `2022-02-02T00:00:00+00:00`
  **NeKI brief:** Uses dependency injection between Swift package modules to keep microapp features independently testable. Explicit composition at the boundary avoids hidden globals, though the root assembly becomes responsible for wiring all capabilities.
- [Combine: switchToLatest](https://www.createwithswift.com/reference-combine-switchtolatest) — Create with Swift · article catalogue
  **Published:** `2022-01-27T15:35:00.000Z`
  **NeKI brief:** Explains Combine's switchToLatest operator for replacing an active publisher when a new inner publisher arrives. Use it to cancel stale asynchronous work while preserving downstream error and completion semantics.
- [How to test UI layout for different languages with Pseudolanguages | Sarunw](https://sarunw.com/posts/how-to-test-ui-layout-for-different-languages-with-pseudolanguages) — Sarunw · article catalogue
  **Published:** `2022-01-17`
  **NeKI brief:** Use pseudolanguages to stress layouts with expanded text, altered glyph heights, and right-to-left direction before localization ships. Test screens with these variants in Simulator so truncation, fixed widths, and directional assumptions become visible early.
- [Asserting errors from throwing functions](https://www.polpiella.dev/asserting-errors-from-throwing-functions) — Pol Piella · article catalogue
  **Published:** `2022-01-16T00:00:00.000Z`
  **NeKI brief:** This testing technique verifies that a throwing Swift function fails with the expected error. It is useful for precise negative-path tests, avoiding broad catches that pass while the wrong failure reaches the assertion.
- [How to quickly test apps in other languages with an Xcode scheme | Sarunw](https://sarunw.com/posts/how-to-test-apps-in-other-languages-with-xcode-scheme) — Sarunw · article catalogue
  **Published:** `2022-01-10`
  **NeKI brief:** Configures Xcode schemes to test an app in another language. Use it when localization needs quick manual validation without changing the device-wide language setting.
- [Creating Combine-compatible versions of async/await-based APIs | Swift by Sundell](https://www.swiftbysundell.com/articles/creating-combine-compatible-versions-of-async-await-apis) — Swift by Sundell · article catalogue
  **Published:** `2022-01-05`
  **NeKI brief:** Bridges async functions to Combine publishers by wrapping task execution and forwarding completion or failure. The adapter preserves each framework's calling style while making cancellation and subscription lifetime explicit.
- [Exploring Xcode Playground (Part 2)](https://fatbobman.com/en/posts/xcodeplayground2) — Fatbobman · article catalogue
  **Published:** `2021-12-31T00:12:00.000Z`
  **NeKI brief:** Xcode Playground techniques use small executable experiments to isolate framework behavior, while acknowledging their runtime differs from a full app. Follow it to reduce a layout or language question before changing production code.
- [Unit testing Combine-based Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/unit-testing-combine-based-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-12-27`
  **NeKI brief:** Tests Combine pipelines by waiting for publisher completion and collecting outputs, with helper utilities to reduce XCTest boilerplate. Deterministic subscriptions and cancellation checks are more valuable than asserting only the first emitted value.
- [Forcing an app out of memory on iOS – Donny Wals](https://www.donnywals.com/forcing-an-app-out-of-memory-on-ios) — Donny Wals · article catalogue
  **Published:** `2021-12-23T10:44:57+00:00`
  **NeKI brief:** Forces low-memory conditions on iOS for testing. Use it when verifying cache eviction, recovery, and state restoration behavior that ordinary simulator runs rarely trigger.
- [How to make custom XCTest assertions show an error at the call site | Sarunw](https://sarunw.com/posts/how-to-make-custom-xctest-assertions-show-an-error-at-call-site) — Sarunw · article catalogue
  **Published:** `2021-12-13`
  **NeKI brief:** Forward file and line default parameters from a custom XCTest assertion into the underlying failure API, so Xcode marks the caller instead of the helper. This preserves the debugging ergonomics developers expect from built-in assertions.
- [Lightweight dependency injection and unit testing using async functions | Swift by Sundell](https://www.swiftbysundell.com/articles/dependency-injection-and-unit-testing-using-async-await) — Swift by Sundell · article catalogue
  **Published:** `2021-12-09`
  **NeKI brief:** Builds lightweight async tests by injecting a networking dependency and replacing it with protocol-based mocks. The pattern keeps asynchronous production code intact while making response timing and failure paths deterministic enough to test.
- [Customizing view content shape in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2021/12/03/customizing-view-content-shape-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2021-12-03T00:00:00+00:00`
  **NeKI brief:** Uses contentShape to define which region participates in hit testing independently from visible pixels. Enlarging a target improves usability, but the shape must still match the control's semantic bounds.
- [Creating an App Update Notifier using Combine and async/await - SwiftLee](https://www.avanderlee.com/swift/app-update-notifier) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-11-30T08:50:19+00:00`
  **NeKI brief:** Builds an update notifier by combining App Store version checks with Combine and async/await, then exposes state to the UI. The workflow covers caching and deciding when prompts appear.
- [Improving Swift compile times | Swift by Sundell](https://www.swiftbysundell.com/articles/improving-swift-compile-times) — Swift by Sundell · article catalogue
  **Published:** `2021-11-22`
  **NeKI brief:** Starts compile-time work by gathering measurements, then fixes warnings and structural hotspots rather than guessing at settings. The diagnostic workflow is the lasting takeaway: quantify the slow target before trading code clarity for build speed.
- [Unit testing Swift code that uses async/await | Swift by Sundell](https://www.swiftbysundell.com/articles/unit-testing-code-that-uses-async-await) — Swift by Sundell · article catalogue
  **Published:** `2021-11-16`
  **NeKI brief:** Shows how to test async/await code by awaiting real task results, injecting clocks or dependencies where timing matters, and asserting thrown errors without reverting to expectation-based sleeps.
- [Async/await in Swift unit tests | Swift by Sundell](https://www.swiftbysundell.com/articles/asyncawait-in-swift-unit-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-11-16`
  **NeKI brief:** Adapts unit tests to async/await so assertions can await the operation directly instead of coordinating expectations manually. It reduces synchronization noise, while the discussion of added complexity helps identify tests that still need explicit eventual behavior.
- [Working on async code in a playground | Swift by Sundell](https://www.swiftbysundell.com/tips/working-on-async-code-in-a-playground) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses a playground as a small async experiment surface, making it easier to probe concurrency APIs before integrating them into an app. Treat it as a diagnostic workflow, not production execution, since lifecycle and tooling differ.
- [Using typealiases to reduce the length of method signatures | Swift by Sundell](https://www.swiftbysundell.com/tips/using-typealiases-to-reduce-the-length-of-method-signatures) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Shortens repeated generic or closure-heavy signatures with typealiases, making declarations easier to read and refactor. Keep aliases near the domain they describe so reduced visual noise does not hide important type relationships.
- [Using test assertion messages as comments | Swift by Sundell](https://www.swiftbysundell.com/tips/using-test-assertion-messages-as-comments) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Adds contextual assertion messages so failures explain the intended invariant at the failure site. This complements, rather than replaces, precise assertions and keeps test output useful when many similar values are checked.
- [Using DispatchWorkItem | Swift by Sundell](https://www.swiftbysundell.com/tips/using-dispatchworkitem) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses DispatchWorkItem to encapsulate cancellable queued work and submit it to a dispatch queue. It is a focused legacy-GCD tool; new async code should compare Task cancellation semantics before introducing another scheduler abstraction.
- [Using a custom exception handler | Swift by Sundell](https://www.swiftbysundell.com/tips/using-a-custom-exception-handler) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Installs a custom exception handler for diagnosing Objective-C exceptions that ordinary Swift error handling cannot catch. Treat it as a debugging boundary only, since continuing after an exception may leave process state corrupted.
- [Throwing tests and LocalizedError | Swift by Sundell](https://www.swiftbysundell.com/tips/throwing-tests-and-localizederror) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses a throwing test and LocalizedError to express expected failure paths with domain-readable messages. Throwing keeps setup linear, while assertions should still verify behavior rather than merely matching error text.
- [Testing custom Codable implementations | Swift by Sundell](https://www.swiftbysundell.com/tips/testing-custom-codable-implementations) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests custom Codable implementations with representative encoded payloads and failure cases instead of trusting synthesis. Keeping fixtures small makes schema regressions visible, while round-trip tests alone may miss compatibility with older formats.
- [Testing code that uses static APIs | Swift by Sundell](https://www.swiftbysundell.com/tips/testing-code-that-uses-static-apis) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces seams for code calling static APIs so tests can supply deterministic collaborators. The trade-off is a small abstraction around global behavior, buying isolation without requiring a full dependency framework.
- [Structuring UI tests as extensions on XCUIApplication | Swift by Sundell](https://www.swiftbysundell.com/tips/structuring-ui-tests-as-extensions-on-xcuiapplication) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Adds semantic UI-test actions as XCUIApplication extensions, centralizing launch and navigation mechanics. Tests read like user workflows, while extension methods must remain thin to avoid hiding assertions and timing assumptions.
- [Setting up tests to avoid retain cycles with weak references | Swift by Sundell](https://www.swiftbysundell.com/tips/setting-up-tests-to-avoid-retain-cycles-with-weak-references) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses weak references in test setup to verify delegates and callbacks do not retain their owner. The test must retain the system under test strongly while allowing collaborators to deallocate naturally.
- [Referring to overloaded functions | Swift by Sundell](https://www.swiftbysundell.com/tips/referring-to-overloaded-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Shows how explicit function types or labels select one overload when passing a method as a value. Clarifying the expected signature helps the compiler and prevents accidental capture of a similarly named variant.
- [Reducing the need for mocks | Swift by Sundell](https://www.swiftbysundell.com/tips/reducing-the-need-for-mocks) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Suggests designing boundaries around values and pure transformations so tests need fewer behavior-heavy mocks. Realistic fakes or injected data often expose integration bugs that interaction-count assertions would miss.
- [Quickly replacing singletons with functions | Swift by Sundell](https://www.swiftbysundell.com/tips/quickly-replacing-singletons-with-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Replaces singleton lookups with functions that return dependencies, creating a lightweight seam for tests and future configuration. The approach improves call-site control without forcing a large container, but shared lifetime must be decided explicitly.
- [Passing operators as functions | Swift by Sundell](https://www.swiftbysundell.com/tips/passing-operators-as-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Swift operators as first-class functions when a transform already matches an operator signature. This can make collection pipelines concise, but a named closure is clearer when operand order is non-obvious.
- [Making async tests faster and more stable | Swift by Sundell](https://www.swiftbysundell.com/tips/making-async-tests-faster-and-more-stable) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Improves async test stability by controlling dependencies and waiting on meaningful signals rather than arbitrary delays. Deterministic clocks or injected schedulers reduce runtime while preserving the behavior under test.
- [Lightweight data hierarchies using tuples | Swift by Sundell](https://www.swiftbysundell.com/tips/lightweight-data-hierarchies-using-tuples) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses tuples for small local data hierarchies when a dedicated model would add ceremony. Tuple labels improve readability, but evolving or widely shared data deserves a named type.
- [Gathering test coverage in Xcode | Swift by Sundell](https://www.swiftbysundell.com/tips/gathering-test-coverage-in-xcode) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains Xcode’s coverage reports and command-line collection, including selecting targets and interpreting line and function percentages, to connect coverage numbers with concrete untested branches rather than treating them as a quality score.
- [Faster and more stable UI tests | Swift by Sundell](https://www.swiftbysundell.com/tips/faster-and-more-stable-ui-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Improves UI tests by waiting for meaningful UI state instead of fixed delays and by limiting shared setup. Stable accessibility identifiers and deterministic launch arguments reduce flakiness more than retries.
- [Annotating properties with default decoding values | Swift by Sundell](https://www.swiftbysundell.com/tips/default-decoding-values) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Provides default values during decoding so missing fields can map to a valid model state. Defaults must represent safe compatibility behavior; silently inventing required data can hide a server contract break.
- [Converting Swift errors to NSError | Swift by Sundell](https://www.swiftbysundell.com/tips/converting-swift-errors-to-nserror) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Bridges Swift Error values to NSError when interoperating with Objective-C APIs. Preserve domain and code information so legacy callers can inspect failures without losing Swift-specific context.
- [Capturing multiple values in mocks | Swift by Sundell](https://www.swiftbysundell.com/tips/capturing-multiple-values-in-mocks) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Captures multiple mock invocations and their arguments so tests can assert ordering and payloads without brittle one-off flags. Keep the mock focused on observable behavior rather than duplicating implementation logic.
- [Avoiding mocking UserDefaults | Swift by Sundell](https://www.swiftbysundell.com/tips/avoiding-mocking-userdefaults) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Avoids mocking UserDefaults directly by injecting a protocol, suite, or values abstraction. This produces deterministic persistence tests while keeping production defaults behavior at one boundary.
- [Avoiding manual Codable implementations | Swift by Sundell](https://www.swiftbysundell.com/tips/avoiding-manual-codable-implementations) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Relies on Codable synthesis where the model matches the payload, avoiding hand-written encode/decode code. Custom implementations remain appropriate for schema adaptation, defaults, and backward compatibility.
- [Avoiding default cases in switch statements | Swift by Sundell](https://www.swiftbysundell.com/tips/avoiding-default-cases-in-switch-statements) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Avoids default switch cases when enumerating a known enum so compiler exhaustiveness catches new cases. A default remains appropriate for open domains, but it can hide required behavior after evolution.
- [Unit Testing | Swift by Sundell](https://www.swiftbysundell.com/basics/unit-testing) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces unit testing around deterministic behavior, isolated setup, and clear assertions. A useful test observes outcomes rather than duplicating implementation details through mocks and internal calls.
- [Networking | Swift by Sundell](https://www.swiftbysundell.com/basics/networking) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces networking as request construction, asynchronous transport, decoding, and error handling. Separate these stages to make retries, caching, and tests depend on clear policies.
- [Memory Management | Swift by Sundell](https://www.swiftbysundell.com/basics/memory-management) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Covers ARC ownership, strong references, and cycles in Swift object graphs. Use weak or unowned references based on lifetime guarantees, then verify deallocation through targeted tests or memory tools.
- [Writing unit tests in Swift playgrounds | Swift by Sundell](https://www.swiftbysundell.com/articles/writing-unit-tests-in-a-swift-playground) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses a Swift playground to experiment with lightweight unit tests and isolated behavior. It supports fast learning, but package or app tests remain necessary for build settings and integration coverage.
- [Writing end-to-end JSON mapping tests in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/writing-end-to-end-json-mapping-tests-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests JSON mapping end-to-end from fixture data through decoding to domain assertions. These tests catch schema drift, while focused unit tests still help isolate individual decoding failures.
- [Using unit tests to identify and avoid memory leaks in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-unit-tests-to-identify-avoid-memory-leaks-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses weak references and lifecycle assertions in unit tests to catch retained objects after work completes. Tests need controlled ownership; a passing deallocation check does not replace runtime memory-graph inspection.
- [Using tokens to handle async Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/using-tokens-to-handle-async-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses tokens to associate asynchronous callbacks with the current request and ignore stale results. Tokens prevent out-of-order UI updates, while cancellation should still stop unnecessary work where possible.
- [Using the builder pattern in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-the-builder-pattern-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses a builder to assemble complex values step by step while separating configuration from final construction. Builders help when optional setup grows, but simple values remain clearer with direct initializers.
- [Using errors as control flow in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-errors-as-control-flow-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Examines using thrown errors for control-flow branches and the trade-off with explicit optionals or enums. Errors fit exceptional failures; normal expected states are often clearer as data.
- [Using Combine’s share operator to avoid duplicate work | Swift by Sundell](https://www.swiftbysundell.com/articles/using-combines-share-operator-to-avoid-duplicate-work) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Combine's share operator to multicast one upstream subscription to multiple observers, preventing repeated requests. Sharing changes lifetime and replay behavior, so subscribers must be coordinated deliberately.
- [Unit testing asynchronous Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/unit-testing-asynchronous-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests asynchronous Swift code by controlling completion and synchronization rather than sleeping. Injecting dependencies or clocks improves deterministic assertions and reveals race conditions earlier.
- [Under the hood of Assertions in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/under-the-hood-of-assertions-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Examines assertion behavior across debug and release builds, clarifying which checks execute in production. Assertions protect programmer invariants, while user-recoverable failures require ordinary error handling.
- [UI testing analytics code in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/ui-testing-analytics-code-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests analytics through injected recording dependencies rather than requiring a live backend during UI tests. Assert meaningful events and payloads, while keeping test instrumentation separate from production transport.
- [Time traveling in Swift unit tests | Swift by Sundell](https://www.swiftbysundell.com/articles/time-traveling-in-swift-unit-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Controls time in unit tests through injectable clocks or schedulers so timers and delayed work become deterministic. Advancing a test clock is faster and more reliable than sleeping in assertions.
- [The power of UserDefaults in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/the-power-of-userdefaults-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses UserDefaults for small preference values with typed access patterns and defaults. It is not a database or secret store; migrations and key ownership should be centralized.
- [The lifecycle and semantics of a SwiftUI view | Swift by Sundell](https://www.swiftbysundell.com/articles/the-lifecycle-and-semantics-of-a-swiftui-view) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains SwiftUI views as transient value descriptions rather than long-lived UI objects. Store durable state in appropriate property wrappers or models, not in assumptions about a body instance.
- [Testing Swift code that uses system singletons in 3 easy steps | Swift by Sundell](https://www.swiftbysundell.com/articles/testing-swift-code-that-uses-system-singletons-in-3-easy-steps) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Creates seams around system singletons so tests can control environmental behavior without touching global process state. Thin wrappers preserve production APIs while enabling deterministic test doubles.
- [Testing networking logic in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/testing-networking-logic-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Separates networking logic from URLSession by injecting a request-performing abstraction, then tests success and failure paths with deterministic stubs; the archived article remains useful for dependency boundaries and response decoding.
- [Testing error code paths in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/testing-error-code-paths-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds focused tests for thrown-error branches by injecting failing dependencies and asserting domain-specific errors, illustrating how error seams make recovery behavior testable without coupling tests to implementation details.
- [Test assertions in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/test-assertions-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains writing clear test assertions that verify outcomes and produce useful failures. Prefer focused expectations over broad boolean checks so regressions reveal the violated contract.
- [Static factory methods in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/static-factory-methods-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses static factory methods to name construction intent and centralize configured defaults. Factories are most useful when creation validates or selects variants beyond a plain initializer.
- [Simple Swift dependency injection with functions | Swift by Sundell](https://www.swiftbysundell.com/articles/simple-swift-dependency-injection-with-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses functions as simple dependency-injection seams for operations such as loading or formatting. This keeps tests lightweight, while larger dependency groups may need a dedicated value type.
- [Review: Swift Playgrounds 3.0 for iPad | Swift by Sundell](https://www.swiftbysundell.com/articles/review-swift-playgrounds-30-for-ipad) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Reviews Swift Playgrounds on iPad as a learning and experimentation environment. It can support rapid exploration, while production projects still need full build, test, and source-control workflows.
- [Replacing legacy code using Swift protocols | Swift by Sundell](https://www.swiftbysundell.com/articles/replacing-legacy-code-using-swift-protocols) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses protocols as seams for incrementally replacing legacy implementations without a big-bang rewrite. Preserve observable behavior with tests, then migrate callers behind the new abstraction.
- [Refactoring Swift code for testability | Swift by Sundell](https://www.swiftbysundell.com/articles/refactoring-swift-code-for-testability) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Refactors code toward injectable dependencies and explicit inputs so behavior can be tested in isolation. Preserve observable behavior during extraction and avoid introducing abstractions that only serve mock mechanics.
- [Reducing flakiness in Swift tests | Swift by Sundell](https://www.swiftbysundell.com/articles/reducing-flakiness-in-swift-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Reduces test flakiness by controlling asynchronous work, shared state, and timing assumptions. A stable test waits on meaningful conditions and isolates external services rather than retrying failures.
- [Pure functions in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/pure-functions-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses pure functions for deterministic transformations without side effects or hidden dependencies. Purity improves testability and composition, while IO and stateful work belong in explicit outer layers.
- [Pragmatic unit testing in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/pragmatic-unit-testing-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Advocates unit tests that target behavior and valuable risk instead of mechanical coverage. Keep setup concise and assertions specific so tests remain maintainable through refactoring.
- [Mocking in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/mocking-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses mocks selectively to observe collaborations in tests while avoiding replication of implementation details. Favor fakes or values when behavior can be tested without interaction-count assertions.
- [Mock-free unit tests in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/mock-free-unit-tests-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses values, pure functions, and controllable dependencies to test behavior without elaborate mocks. Mock-free tests often better survive refactoring, though interaction verification still has focused use cases.
- [Making Swift tests easier to debug | Swift by Sundell](https://www.swiftbysundell.com/articles/making-swift-tests-easier-to-debug) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Improves test diagnostics with precise assertions, fixtures, and contextual failure messages. Debuggable tests shorten feedback loops without adding logging noise to every successful run.
- [Lightweight API design in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/lightweight-api-design-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Designs lightweight Swift APIs around clear types, sensible defaults, and small surface area. Good ergonomics should not hide costly work, ownership rules, or invalid configuration states.
- [Launch arguments in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/launch-arguments-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses launch arguments to configure process behavior for testing or diagnostics without changing source. Keep flags scoped to development paths and document precedence over persisted user settings.
- [Integration tests in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/integration-tests-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses integration tests to exercise real collaboration between modules, persistence, or network adapters. They complement unit tests and need controlled environments to remain reliable.
- [Inline types and functions in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/inline-types-and-functions-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses inline types and functions to keep small implementation details near their only consumer. Locality improves readability, while reusable or independently tested behavior should move to named scope.
- [Initializers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/initializers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains Swift initialization rules, designated and convenience paths, and invariant establishment. Keep all stored properties valid before self escapes or overridable behavior runs.
- [Handling model variants in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/handling-model-variants-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Models variants with enums or typed representations instead of loosely optional fields. Variant-aware types make rendering and serialization branches exhaustive and easier to evolve.
- [Getting started with Xcode UI testing in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/getting-started-with-xcode-ui-testing-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Starts Xcode UI testing with accessibility queries, actions, and assertions tied to user-visible state. Stable identifiers and synchronization conditions are essential for reliable test runs.
- [Functional networking in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/functional-networking-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds networking from composable pure request and response transformations, isolating side effects at the transport edge. This improves tests while authentication and retry policy stay explicit.
- [Extending Combine with convenience APIs | Swift by Sundell](https://www.swiftbysundell.com/articles/extending-combine-with-convenience-apis) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Extends Combine with domain-focused operators or helpers to remove repeated pipeline glue. Keep cancellation, scheduling, and error behavior visible so convenience does not obscure reactive lifecycle.
- [Designing reusable Swift libraries | Swift by Sundell](https://www.swiftbysundell.com/articles/designing-reusable-swift-libraries) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Designs reusable Swift libraries around small public APIs, stable abstractions, and explicit dependencies. Keep application-specific assumptions out of the package so clients can adopt it independently.
- [Dependency injection using factories in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/dependency-injection-using-factories-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Factories can assemble dependencies near their creation site and avoid giant initializers while preserving test substitution. Give each factory a narrow product responsibility; a global container merely relocates hidden dependency coupling unless its ownership is explicit.
- [Defining testing data in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/defining-testing-data-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Separate test input construction from verification and define reusable stubs for values that are irrelevant to each assertion. Focused fixture builders reduce duplication, while explicit expected output keeps tests readable when models gain new fields.
- [Customizing how an external Swift type is encoded or decoded | Swift by Sundell](https://www.swiftbysundell.com/articles/customizing-how-a-type-is-encoded-or-decoded) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Customizes Codable encoding and decoding when external schemas differ from domain models. Keep conversion logic version-aware and test both successful and malformed payloads.
- [Constructing URLs in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/constructing-urls-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Constructs URLs from components so paths, queries, and percent encoding remain structurally correct. Avoid concatenating raw strings, especially when user input supplies query values.
- [Building iPad Pro features in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/building-ipad-pro-features-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Treat Apple Pencil input, double taps, external displays, and keyboard shortcuts as distinct iPad capabilities with tailored interaction paths. Do not infer touch behavior from Pencil input; feature-specific affordances need explicit availability and focus handling.
- [Building an enum-based analytics system in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/building-an-enum-based-analytics-system-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Represent a closed analytics event vocabulary with enums, serialize each case centrally, and send it through a replaceable engine. This makes event names and payload requirements compiler-visible while letting production and test backends share the same API.
- [Building a command line tool using the Swift Package Manager | Swift by Sundell](https://www.swiftbysundell.com/articles/building-a-command-line-tool-using-the-swift-package-manager) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Structure a Swift command-line tool as an executable target plus reusable library code, then define the entry point, arguments, dependencies, and installation path through Swift Package Manager. This separation keeps command parsing from consuming application logic.
- [Avoiding force unwrapping in Swift unit tests | Swift by Sundell](https://www.swiftbysundell.com/articles/avoiding-force-unwrapping-in-swift-unit-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests can unwrap values with guard plus XCTFail, throwing helpers, or required-option APIs instead of force unwraps. Preserve a useful failure message and source location; a crash loses the context needed to distinguish broken setup from failed behavior.
- [Avoiding deeply nested Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/avoiding-deeply-nested-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Reduce Swift nesting with guard-based early exits, extracted helpers, and explicit intermediate decisions. Flattening should expose the success path, not split one cohesive operation into fragments that hide shared preconditions or make error handling harder to follow.
- [iPad 2021 Screen Sizes](https://useyourloaf.com/blog/ipad-2021-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2021-09-17T12:18:47+01:00`
  **NeKI brief:** Summarizes 2021 iPad screen sizes and resolutions to support asset and interface testing. Device tables help reproduce edge cases, but size classes and dynamic type should drive production layout decisions.
- [Thread Sanitizer explained: Data Races in Swift - SwiftLee](https://www.avanderlee.com/swift/thread-sanitizer-data-races) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-09-14T13:00:39+00:00`
  **NeKI brief:** Shows how Thread Sanitizer instruments Swift tests and apps to detect conflicting memory accesses, then interprets reports. It is a practical diagnostic for races that rarely reproduce.
- [Open Sourcing: Custom Dump](https://www.pointfree.co/blog/posts/62-open-sourcing-custom-dump) — Point-Free · article catalogue
  **Published:** `2021-08-23T05:00:00Z`
  **NeKI brief:** Introduces Custom Dump for structured value comparison and diagnostics. Use it when test failures need readable nested differences rather than opaque string descriptions.
- [How to show multiple alerts on the same view in SwiftUI | Sarunw](https://sarunw.com/posts/how-to-show-multiple-alerts-on-the-same-view-in-swiftui) — Sarunw · article catalogue
  **Published:** `2021-08-18`
  **NeKI brief:** Coordinates multiple SwiftUI alerts from one view. Use it when distinct error or confirmation states must present predictably without competing modifier bindings.
- [Hiding implementation details using the adapter pattern in Swift](https://www.polpiella.dev/hide-implementation-details-using-the-adapter-pattern) — Pol Piella · article catalogue
  **Published:** `2021-08-01T00:00:00.000Z`
  **NeKI brief:** An adapter presents an app-owned interface over an external implementation. Follow it to reduce coupling and make tests easier, while resisting adapters that only rename every method without adding a boundary.
- [Dependency Injection in Swift using latest Swift features - SwiftLee](https://www.avanderlee.com/swift/dependency-injection) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-07-20T09:49:01+00:00`
  **NeKI brief:** Builds dependency injection with protocols and initializer defaults, then substitutes test doubles. The design separates construction from behavior while preserving convenient production call sites.
- [Testing Core Data In A Swift Package](https://useyourloaf.com/blog/testing-core-data-in-a-swift-package) — Use Your Loaf · article catalogue
  **Published:** `2021-07-12T10:16:08+01:00`
  **NeKI brief:** Sets up an isolated Core Data test stack inside a Swift Package, keeping persistence tests independent from the application target. In-memory stores speed tests, but schema and migration coverage still need dedicated fixtures.
- [Testing dates consistently](https://www.polpiella.dev/testing-dates-consistently) — Pol Piella · article catalogue
  **Published:** `2021-07-02T00:00:00.000Z`
  **NeKI brief:** Date tests become deterministic by controlling clocks, calendars and time zones instead of comparing wall-clock values. The article is useful for eliminating locale-dependent failures from serialization and scheduling tests.
- [Flaky tests resolving using Test Repetitions in Xcode - SwiftLee](https://www.avanderlee.com/debugging/flaky-tests-test-repetitions) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-22T06:00:00+00:00`
  **NeKI brief:** Uses Xcode test repetitions to rerun a test automatically and expose intermittent failures, with controls for count and stop conditions. It turns flaky behavior into reproducible evidence.
- [Creating an Object Detection Machine Learning Model with Create ML](https://www.createwithswift.com/creating-an-object-detection-machine-learning-model-with-create-ml) — Create with Swift · article catalogue
  **Published:** `2021-06-16T08:21:42.000Z`
  **NeKI brief:** Covers assembling an object-detection dataset in Create ML, evaluating the trained model, and exporting a Core ML artifact. Follow it when the key question is data preparation and validation rather than runtime Vision code.
- [Core Data In Memory Store](https://useyourloaf.com/blog/core-data-in-memory-store) — Use Your Loaf · article catalogue
  **Published:** `2021-05-24T10:55:02+01:00`
  **NeKI brief:** Uses Core Data's in-memory store for isolated tests and previews. Use it when persistence behavior should be exercised without filesystem state or cleanup.
- [Changing The Core Data Test Store Location](https://useyourloaf.com/blog/changing-the-core-data-test-store-location) — Use Your Loaf · article catalogue
  **Published:** `2021-05-10T10:36:57+01:00`
  **NeKI brief:** Moves a Core Data test store to a controlled location so fixtures and SQLite artifacts are predictable. Explicit paths simplify cleanup and inspection, but tests must avoid sharing mutable stores across parallel runs.
- [URLSession: Common pitfalls with background download & upload tasks](https://www.avanderlee.com/swift/urlsession-common-pitfalls-with-background-download-upload-tasks) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-05-04T07:39:17+00:00`
  **NeKI brief:** Details background URLSession constraints, including delegate ownership, identifiers, relaunch handling, and file-based transfer requirements. Foreground request code cannot simply be reused for reliable background transfers.
- [Chaining publishers with Combine in Swift | Swift with Majid](https://swiftwithmajid.com/2021/05/04/chaining-publishers-with-combine-framework-in-swift) — Swift with Majid · article catalogue
  **Published:** `2021-05-04T00:00:00+00:00`
  **NeKI brief:** flatMap and switchToLatest model two different ways to sequence asynchronous publisher work. Use switching for latest-user-intent flows and flattening for retained concurrent work, with cancellation semantics made explicit.
- [XCTUnwrap Optionals In Your Tests](https://useyourloaf.com/blog/xctunwrap-optionals-in-your-tests) — Use Your Loaf · article catalogue
  **Published:** `2021-05-03T10:21:23+01:00`
  **NeKI brief:** Uses XCTUnwrap to turn an optional test value into a required local with a useful failure instead of force-unwrapping. This keeps subsequent assertions readable and identifies missing setup at the exact test boundary.
- [Using .switchToLatest()](https://www.polpiella.dev/the-power-of-the-switchtolatest-operator) — Pol Piella · article catalogue
  **Published:** `2021-04-28T00:00:00.000Z`
  **NeKI brief:** Combine switchToLatest cancels older inner publishers when a newer one arrives. Follow it for search or request pipelines where only the latest intent should win and stale responses must not update state.
- [NSPredicate based XCTestExpectations for conditional checks - SwiftLee](https://www.avanderlee.com/swift/nspredicate-xctestexpectations) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-04-27T18:09:21+00:00`
  **NeKI brief:** Combines NSPredicate expectations with XCTest to wait until observable state satisfies a condition instead of sleeping. The approach reduces timing flakiness in asynchronous integration tests.
- [How to test optionals in Swift with XCTest - SwiftLee](https://www.avanderlee.com/swift/test-optionals-xctest) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-03-30T09:58:17+00:00`
  **NeKI brief:** Compares XCTest's throwing XCTUnwrap with a custom optional assertion helper, focusing on readable failure messages and avoiding setup noise. Useful when deciding whether an optional is required test state or the behavior under test.
- [UI Testing using Page Object pattern in Swift | Swift with Majid](https://swiftwithmajid.com/2021/03/24/ui-testing-using-page-object-pattern-in-swift) — Swift with Majid · article catalogue
  **Published:** `2021-03-24T00:00:00+00:00`
  **NeKI brief:** Applies the Page Object pattern to Swift UI tests. Use it to isolate accessibility queries and interaction details from test scenarios, improving maintenance as screen structure changes.
- [App architecture basics in SwiftUI Part 4: Services | Cocoa with Love](https://www.cocoawithlove.com/blog/separated-services-layer.html) — Cocoa with Love · article catalogue
  **Published:** `2021-03-23`
  **NeKI brief:** Argues for a distinct Services layer in SwiftUI applications and shows how it isolates external effects from models and views. Follow it when deciding where networking, persistence, or system integration should live in a maintainable app.
- [Better Testing Bonanza](https://www.pointfree.co/blog/posts/56-better-testing-bonanza) — Point-Free · article catalogue
  **Published:** `2021-03-22T05:00:00Z`
  **NeKI brief:** The testing collection emphasizes deterministic dependencies, state assertions, and focused failure output for Swift features. Its value is a workflow for reducing flaky tests without weakening behavioral coverage.
- [UI Testing in Swift with XCTest framework | Swift with Majid](https://swiftwithmajid.com/2021/03/18/ui-testing-in-swift-with-xctest-framework) — Swift with Majid · article catalogue
  **Published:** `2021-03-18T00:00:00+00:00`
  **NeKI brief:** XCTest UI tests exercise visible workflows even when unit-level seams are scarce. Use stable accessibility identifiers and wait for observable state, keeping the suite small enough to avoid brittle timing-dependent coverage.
- [Composable Architecture Test Store Improvements](https://www.pointfree.co/blog/posts/53-composable-architecture-test-store-improvements) — Point-Free · article catalogue
  **Published:** `2021-03-08T16:00:00Z`
  **NeKI brief:** Test-store improvements make action sequencing and state assertions clearer while keeping effects under test control. The workflow improves failure diagnosis, but tests still need to describe meaningful user-visible transitions.
- [How to add a unit test target to a Tuist project | Sarunw](https://sarunw.com/posts/how-to-add-unit-test-target-to-tuist-project) — Sarunw · article catalogue
  **Published:** `2021-02-13`
  **NeKI brief:** Add a Tuist unit-test target by declaring its product, sources, dependencies, and host relationship in the manifest, then regenerate the project. Keep test-only dependencies out of the app target so production linkage and test setup remain independently understandable.
- [24 Quick Xcode Tips – Hacking with Swift](https://www.hackingwithswift.com/articles/229/24-quick-xcode-tips) — Hacking with Swift articles · article catalogue
  **Published:** `2021-02-12T22:05:19+00:00`
  **NeKI brief:** Collects focused Xcode productivity techniques. Use it as a desk-side reference for navigation, editing, debugging, and build workflow details that reduce routine IDE friction.
- [XCTExpectFailure: Expected test failures explained with code examples](https://www.avanderlee.com/swift/xctexpectfailure-expected-failures) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-02-02T08:56:40+00:00`
  **NeKI brief:** Introduces XCTExpectFailure for documenting known failing assertions while keeping the suite informative when a bug is fixed. Configuration controls unexpected passes and additional failures.
- [Different ways to compare string in Swift | Sarunw](https://sarunw.com/posts/different-ways-to-compare-string-in-swift) — Sarunw · article catalogue
  **Published:** `2021-01-08`
  **NeKI brief:** Compare Swift strings with equality for exact values, comparison APIs for ordering, and explicit case or locale options when the product rule requires them. Do not substitute one for another: user-visible sorting and identifier matching can have different correctness contracts.
- [10 things iOS developers should focus on in 2021 – Donny Wals](https://www.donnywals.com/10-things-ios-developers-should-focus-on-in-2021) — Donny Wals · article catalogue
  **Published:** `2021-01-04T08:00:12+00:00`
  **NeKI brief:** A 2021 iOS learning snapshot connecting Combine, SwiftUI, testing, and package-management priorities; use it to compare a team's skills against its dated ecosystem baseline rather than current platform guidance.
- [App Launch Time: 7 tips to increase performance - SwiftLee](https://www.avanderlee.com/optimization/launch-time-performance-optimization) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-01T08:00:00+00:00`
  **NeKI brief:** Breaks launch latency into loading, initialization, and first-frame work, then prioritizes reductions with profiling. The tips focus on moving or deferring nonessential startup tasks.
- [Testing delegates and protocols in XCTest | Sarunw](https://sarunw.com/posts/testing-delegates-and-protocols-in-xctest) — Sarunw · article catalogue
  **Published:** `2020-09-06`
  **NeKI brief:** Builds XCTest coverage for delegate and protocol callbacks with a small system under test, Arrange-Act assertions, and a test double that records interactions. It helps test behavior delivered through delegation without coupling tests to unrelated UI implementation details.
- [Quick way to open a Custom URL Scheme in iOS Simulator | Sarunw](https://sarunw.com/posts/quick-way-to-open-custom-url-scheme-in-ios-simulator) — Sarunw · article catalogue
  **Published:** `2020-08-19`
  **NeKI brief:** Test an app's custom URL scheme from the command line with xcrun simctl openurl booted instead of repeatedly typing it into Simulator Safari. Keep representative deep-link URLs as reproducible commands so route handling can be triggered quickly during development and debugging.
- [Setting up a Core Data store for unit tests – Donny Wals](https://www.donnywals.com/setting-up-a-core-data-store-for-unit-tests) — Donny Wals · article catalogue
  **Published:** `2020-07-27T07:00:53+00:00`
  **NeKI brief:** Sets up an isolated Core Data store for unit tests. Use it when persistence tests need deterministic data and migrations without touching an application's real database.
- [HTTP in Swift, Part 5: Testing and Mocking | Dave DeLong](https://davedelong.com/blog/2020/07/03/http-in-swift-part-5-testing-and-mocking) — Dave DeLong · article catalogue
  **Published:** `2020-07-03T00:00:00+00:00`
  **NeKI brief:** Mock loaders make request pipelines testable without network access, allowing assertions on composition and failure handling while preserving the same loading interface as production.
- [WWDC 2020: 7 Tips to prepare yourself - SwiftLee](https://www.avanderlee.com/optimization/wwdc-2020-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-16T07:00:00+00:00`
  **NeKI brief:** Suggests preparing for the fully online WWDC 2020 by reserving time, planning keynote and State of the Union viewing, and organizing sessions and community activities. Useful as historical event-planning context for remote conferences.
- [Open Sourcing CombineSchedulers](https://www.pointfree.co/blog/posts/45-open-sourcing-combineschedulers) — Point-Free · article catalogue
  **Published:** `2020-06-15T04:00:00Z`
  **NeKI brief:** Injectable Combine schedulers make timing and thread delivery explicit, allowing asynchronous pipelines to be tested without real delays. The library separates scheduling policy from publisher transformation logic.
- [Throttle network speeds for a specific host in Charles – Donny Wals](https://www.donnywals.com/throttle-network-speeds-for-a-specific-host-in-charles) — Donny Wals · article catalogue
  **Published:** `2020-05-21T10:32:26+00:00`
  **NeKI brief:** Host-specific network throttling simulates constrained backend conditions without slowing unrelated traffic, making latency and failure behavior testable during development.
- [Getting started with testing your Combine code – Donny Wals](https://www.donnywals.com/getting-started-with-testing-your-combine-code) — Donny Wals · article catalogue
  **Published:** `2020-05-11T08:00:35+00:00`
  **NeKI brief:** Combine tests control publishers and schedulers so asynchronous emissions become deterministic, allowing assertions on values, completion, and cancellation without live timing.
- [Composable Architecture, the library](https://www.pointfree.co/blog/posts/41-composable-architecture-the-library) — Point-Free · article catalogue
  **Published:** `2020-05-04T05:00:00Z`
  **NeKI brief:** Introduces Point-Free's Composable Architecture and its state, action, reducer, and effect model. Use it when evaluating a unidirectional architecture with testable feature boundaries.
- [Testing UIKit accessibility in unit tests – Ole Begemann](https://oleb.net/2020/accessibility-unit-tests) — Ole Begemann · article catalogue
  **Published:** `2020-04-30T16:29:29Z`
  **NeKI brief:** Builds a UIKit unit test comparing a custom progress view's accessibility properties with UIProgressView. The pattern is useful for asserting semantic parity when replacing system controls with drop-in custom implementations.
- [Find and copy Xcode device support files – Donny Wals](https://www.donnywals.com/find-and-copy-xcode-device-support-files) — Donny Wals · article catalogue
  **Published:** `2020-04-01T07:30:37+00:00`
  **NeKI brief:** Device-support files let older Xcode installations communicate with newer iOS versions, but copied support data must match the debugging toolchain's expectations.
- [Testing private methods and variables in Swift - SwiftLee](https://www.avanderlee.com/swift/testing-private-methods-variables) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-03-17T08:00:00+00:00`
  **NeKI brief:** Argues for testing private behavior through public outcomes, while presenting limited access techniques when a seam is unavoidable. This avoids freezing implementation details in tests.
- [XCTest Error Handling Improvements](https://useyourloaf.com/blog/xctest-error-handling-improvements) — Use Your Loaf · article catalogue
  **Published:** `2020-02-17T11:04:16+00:00`
  **NeKI brief:** Explains XCTest error assertions that preserve thrown-error context instead of reducing failures to Boolean checks. Use it when modernizing legacy tests and ensuring diagnostics identify both the failing operation and its underlying error.
- [Testing push notifications in the Simulator with Xcode 11.4 – Donny Wals](https://www.donnywals.com/testing-push-notifications-in-the-simulator-with-xcode-11-4) — Donny Wals · article catalogue
  **Published:** `2020-02-12T08:00:46+00:00`
  **NeKI brief:** Simulator push-notification testing shortens iteration by injecting payloads locally, while production delivery, entitlement, and token behavior still need device coverage.
- [Testing Remote Push Notification in iOS simulator | Sarunw](https://sarunw.com/posts/testing-remote-push-notification-in-ios-simulator) — Sarunw · article catalogue
  **Published:** `2020-02-10`
  **NeKI brief:** Demonstrates remote push testing on an iOS Simulator using an APNs JSON payload and xcrun simctl push. The workflow covers selecting a booted device or identifier and drag-and-drop alternatives, enabling repeatable notification and deep-link checks without a physical device.
- [Testing Swift packages on Linux using Docker – Ole Begemann](https://oleb.net/2020/swift-docker-linux) — Ole Begemann · article catalogue
  **Published:** `2020-02-02T18:44:07Z`
  **NeKI brief:** Running SwiftPM tests in a Linux Docker image catches platform assumptions before deployment and gives CI a repeatable toolchain. The workflow trades container setup time for an environment that differs meaningfully from a Mac host.
- [Automatic test discovery in Swift on Linux – Ole Begemann](https://oleb.net/2020/swift-test-discovery) — Ole Begemann · article catalogue
  **Published:** `2020-02-02T18:43:03Z`
  **NeKI brief:** SwiftPM's Linux test discovery is not enabled by default for older Swift toolchains, so packages need generated discovery or an explicit configuration step. The article identifies the portability gap that can make tests appear missing in CI.
- [Xcode Test Plans](https://useyourloaf.com/blog/xcode-test-plans) — Use Your Loaf · article catalogue
  **Published:** `2020-01-27T10:04:16+00:00`
  **NeKI brief:** Uses Xcode test plans to select configurations, arguments, and test subsets without duplicating schemes. Plans make CI matrices explicit, while shared mutable settings should be minimized to keep runs reproducible.
- [@ - NSHipster](https://nshipster.com/at-compiler-directives) — NSHipster · article catalogue
  **Published:** `2020-01-06T00:00:00-08:00`
  **NeKI brief:** Objective-C's `@` directives mark language and runtime boundaries, from declarations to literals and synchronization constructs. Mapping those forms explains which behavior the compiler lowers and which semantics remain in the Objective-C runtime.
- [Getting ready to publish your app on the App Store – Donny Wals](https://www.donnywals.com/getting-ready-to-publish-your-app-on-the-app-store) — Donny Wals · article catalogue
  **Published:** `2019-12-24T08:00:25+00:00`
  **NeKI brief:** App Store publication requires coordinated signing, metadata, screenshots, review requirements, and release controls, turning shipping into an operational checklist.
- [No space left on device: Testing low storage scenarios - SwiftLee](https://www.avanderlee.com/debugging/no-space-left-on-device) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-24T08:00:00+00:00`
  **NeKI brief:** Tests low-storage behavior by filling simulator or device capacity and observing app failures, cleanup, and recovery. The scenario exposes writable-space assumptions ordinary tests miss.
- [Snapshot Testing SwiftUI](https://www.pointfree.co/blog/posts/35-snapshot-testing-swiftui) — Point-Free · article catalogue
  **Published:** `2019-12-23T06:00:00Z`
  **NeKI brief:** Snapshot testing SwiftUI renders a view under controlled traits and compares pixels or images against a reference. The technique catches visual regressions, but needs deterministic data, fonts, and rendering environments.
- [Testing your push notifications without a third party service – Donny Wals](https://www.donnywals.com/testing-your-push-notifications-without-a-third-party-service) — Donny Wals · article catalogue
  **Published:** `2019-12-13T08:00:06+00:00`
  **NeKI brief:** Local tooling can inject push payloads without an external provider, speeding UI and routing tests while leaving real APNs delivery to integration coverage.
- [Sign in with Apple Tutorial, Part 1: Apps | Sarunw](https://sarunw.com/posts/sign-in-with-apple-1) — Sarunw · article catalogue
  **Published:** `2019-12-11`
  **NeKI brief:** Introduces Sign in with Apple configuration and the authorization request flow. Use it to route capability setup, nonce handling, and credential state before implementing account creation or session restoration.
- [Advanced asynchronous operations by making use of generics - SwiftLee](https://www.avanderlee.com/swift/advanced-asynchronous-operations) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-10T08:00:00+00:00`
  **NeKI brief:** Builds reusable asynchronous operations with explicit state, cancellation, and completion handling instead of nesting callbacks. The patterns are useful when coordinating legacy Operation-based work with newer async/await entry points.
- [Manually symbolicate crash reports | Sarunw](https://sarunw.com/posts/symbolicate-crash-reports) — Sarunw · article catalogue
  **Published:** `2019-12-05`
  **NeKI brief:** Walks through manually symbolicating an iOS crash report by locating the matching dSYM and applying the symbolication tools to unsymbolicated addresses. It is useful for diagnosing crashes when an external reporting service has not already resolved the stack frames.
- [Unwrap optional values in XCTest with XCTUnwrap | Sarunw](https://sarunw.com/posts/unwrap-optional-values-in-xctest-with-xctunwrap) — Sarunw · article catalogue
  **Published:** `2019-11-18`
  **NeKI brief:** Use XCTUnwrap in a throwing XCTest when an optional is required before subsequent assertions. It records a focused failure at the unwrap site and supplies the non-optional value, avoiding optional-chaining assertions that obscure which setup condition failed.
- [Higher-Order Snapshot Testing](https://www.pointfree.co/blog/posts/31-higher-order-snapshot-testing) — Point-Free · article catalogue
  **Published:** `2019-11-07T06:00:00Z`
  **NeKI brief:** Higher-order snapshot helpers wrap a test strategy with shared device, trait, or naming configuration. The abstraction removes repeated setup while keeping each feature's visual assertion explicit.
- [Dark Mode: Adding support to your app in Swift - SwiftLee](https://www.avanderlee.com/swift/dark-mode-support-ios) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-11-05T08:30:36+00:00`
  **NeKI brief:** Adds dark-mode support by auditing colors and images, using semantic system colors, and responding to trait changes. The workflow prevents hard-coded contrast failures.
- [Testing App Launch Time](https://useyourloaf.com/blog/testing-app-launch-time) — Use Your Loaf · article catalogue
  **Published:** `2019-10-28T10:29:53+00:00`
  **NeKI brief:** Measures launch performance with repeatable startup scenarios instead of subjective timing. Separate process launch, dependency initialization, and first-frame work so optimization targets correspond to user-visible delays.
- [Faking network responses in tests – Donny Wals](https://www.donnywals.com/faking-network-responses-in-tests) — Donny Wals · article catalogue
  **Published:** `2019-10-21T06:00:28+00:00`
  **NeKI brief:** Fake network responses let tests control data, latency, and failures without live services, making decoding and error behavior reproducible.
- [Xcode UI Testing Cheat Sheet – Hacking with Swift](https://www.hackingwithswift.com/articles/148/xcode-ui-testing-cheat-sheet) — Hacking with Swift articles · article catalogue
  **Published:** `2019-10-14T22:37:01+00:00`
  **NeKI brief:** Xcode UI tests locate controls through accessibility queries and synchronize on eventual UI state, making tests resilient when identifiers are explicit but brittle when timing is implicit.
- [Getting started with unit testing your Swift code on iOS - part 2 – Donny Wals](https://www.donnywals.com/getting-started-with-unit-testing-on-ios-part-2) — Donny Wals · article catalogue
  **Published:** `2019-10-02T06:20:47+00:00`
  **NeKI brief:** Network-dependent unit tests inject controllable responses, allowing error and decoding paths to run deterministically without a live service.
- [Getting started with unit testing your Swift code on iOS - part 1 – Donny Wals](https://www.donnywals.com/getting-started-with-unit-testing-on-ios-part-1) — Donny Wals · article catalogue
  **Published:** `2019-09-30T08:00:46+00:00`
  **NeKI brief:** Unit tests isolate one behavior with controlled inputs and assertions, creating regression evidence before broader UI or integration tests are needed.
- [5 Xcode breakpoints tips you might not yet know - SwiftLee](https://www.avanderlee.com/debugging/xcode-breakpoints-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-09-24T19:12:44+00:00`
  **NeKI brief:** Shows conditional, symbolic, exception, and action breakpoints plus logging and auto-continue behavior. These options capture state without repeatedly editing source.
- [Rich notifications on iOS explained in Swift - SwiftLee](https://www.avanderlee.com/swift/rich-notifications) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-09-17T07:00:56+00:00`
  **NeKI brief:** Builds rich notifications with attachments, custom actions, categories, and a notification service extension. The extension can transform content before delivery within time and resource limits.
- [Spend less time maintaining your test suite by using the Builder Pattern](https://www.donnywals.com/spend-less-time-maintaining-your-test-suite-by-using-the-builder-pattern) — Donny Wals · article catalogue
  **Published:** `2019-09-16T07:51:03+00:00`
  **NeKI brief:** Test builders provide defaults with targeted overrides, reducing fixture duplication while keeping each test's meaningful setup visible and resilient to initializer changes.
- [Adopting iOS Dark Mode | Sarunw](https://sarunw.com/posts/adopting-ios-dark-mode) — Sarunw · article catalogue
  **Published:** `2019-09-13`
  **NeKI brief:** Adopt Dark Mode with semantic colors, adaptive images, and trait-aware overrides instead of maintaining separate fixed palettes. Test both appearances as first-class states, because hard-coded colors and cached assets can break hierarchy or contrast after a mode change.
- [Cleaning up your dependencies with protocols – Donny Wals](https://www.donnywals.com/cleaning-up-your-dependencies-with-protocols) — Donny Wals · article catalogue
  **Published:** `2019-09-09T14:04:19+00:00`
  **NeKI brief:** Protocols define narrow dependency contracts for injection and fakes, though overly broad abstractions can hide concrete behavior rather than improve testability.
- [22 short tests of combine – Part 3: Asynchrony | Cocoa with Love](https://www.cocoawithlove.com/blog/twenty-two-short-tests-of-combine-part-3.html) — Cocoa with Love · article catalogue
  **Published:** `2019-08-18`
  **NeKI brief:** Uses focused experiments to explain Combine asynchrony, including scheduling and delivery timing. The tests are valuable when diagnosing race-prone pipelines or checking whether an operator chain preserves the execution context an app expects.
- [22 short tests of combine – Part 2: Sharing | Cocoa with Love](https://www.cocoawithlove.com/blog/twenty-two-short-tests-of-combine-part-2.html) — Cocoa with Love · article catalogue
  **Published:** `2019-08-17`
  **NeKI brief:** Explores how Combine publishers share work and state through small executable tests. It helps distinguish duplicated subscriptions from shared upstream computation before choosing multicast, share, or replay behavior in a reactive feature.
- [22 short tests of Combine – Part 1: Protocols | Cocoa with Love](https://www.cocoawithlove.com/blog/twenty-two-short-tests-of-combine-part-1.html) — Cocoa with Love · article catalogue
  **Published:** `2019-08-16`
  **NeKI brief:** Uses small focused tests to probe Combine operator behavior and scheduling. Follow it when validating assumptions about demand, completion, cancellation, or ordering instead of relying on visual behavior alone.
- [Empty Strings in Swift](https://useyourloaf.com/blog/empty-strings-in-swift) — Use Your Loaf · article catalogue
  **Published:** `2019-05-20T09:57:50+01:00`
  **NeKI brief:** Compares empty-string checks and clarifies when isEmpty communicates intent better than count or literal equality. The choice avoids unnecessary work while keeping code generic over Collection-like string views.
- [Swift Code Formatters - NSHipster](https://nshipster.com/swift-format) — NSHipster · article catalogue
  **Published:** `2019-05-20T00:00:00-07:00`
  **NeKI brief:** Swift formatting is an integration decision, not merely an editor preference: a formatter can enforce one representation in review and automation while limiting local style freedom. The article compares the proposal's scope with existing lint and formatting workflows.
- [Extracting presentation logic to make it testable | Swift with Majid](https://swiftwithmajid.com/2019/05/01/extracting-presentation-logic-to-make-it-testable) — Swift with Majid · article catalogue
  **Published:** `2019-05-01T00:00:00+00:00`
  **NeKI brief:** Presentation logic is extracted from view controllers into testable transformation code. The article is useful for separating formatting and UI decisions from side effects, enabling focused unit tests without loading views.
- [Introducing CwlViews | Cocoa with Love](https://www.cocoawithlove.com/blog/introducing-cwlviews.html) — Cocoa with Love · article catalogue
  **Published:** `2019-04-28`
  **NeKI brief:** Introduces CwlViews as a declarative Swift wrapper around UIKit view construction. Use it to compare typed, compositional view descriptions with SwiftUI and assess the trade-offs in an incremental UIKit codebase.
- [Starting Unit Testing with Model layer | Swift with Majid](https://swiftwithmajid.com/2019/04/24/starting-unit-testing-with-model-layer) — Swift with Majid · article catalogue
  **Published:** `2019-04-24T00:00:00+00:00`
  **NeKI brief:** Model-layer unit tests establish behavior around pure domain logic before UI automation. Follow it to keep test fixtures small and failures diagnostic, reserving integration tests for boundaries that require them.
- [How to refactor your app to add unit tests – Hacking with Swift](https://www.hackingwithswift.com/articles/94/how-to-refactor-your-app-to-add-unit-tests) — Hacking with Swift articles · article catalogue
  **Published:** `2019-03-29T23:50:01+00:00`
  **NeKI brief:** Refactors application code toward unit-testable seams. Use it when dependencies, global access, or large controllers prevent isolated tests and changes must proceed incrementally.
- [How to test your user interface using Xcode – Hacking with Swift](https://www.hackingwithswift.com/articles/83/how-to-test-your-user-interface-using-xcode) — Hacking with Swift articles · article catalogue
  **Published:** `2019-03-29T23:43:20+00:00`
  **NeKI brief:** UI tests exercise the app through accessibility-facing interactions, catching navigation regressions that unit tests miss while costing more runtime and setup stability.
- [Character Properties in Swift 5](https://useyourloaf.com/blog/character-properties-in-swift-5) — Use Your Loaf · article catalogue
  **Published:** `2019-02-04T10:20:19+00:00`
  **NeKI brief:** Explores Unicode-aware Character properties in Swift so code can classify text without assuming ASCII bytes. This is safer for international input, though user-perceived characters may span multiple scalars.
- [Faster App Setup For Unit Tests](https://useyourloaf.com/blog/faster-app-setup-for-unit-tests) — Use Your Loaf · article catalogue
  **Published:** `2019-01-28T10:34:42+00:00`
  **NeKI brief:** Describes reducing application launch overhead for unit tests by separating test setup from full app initialization. Follow it when test suites are slow because production composition runs unnecessarily for isolated cases.
- [Announcing swift-html 0.2.0](https://www.pointfree.co/blog/posts/26-announcing-swift-html-0-2-0) — Point-Free · article catalogue
  **Published:** `2019-01-08T09:00:00Z`
  **NeKI brief:** Type-safe HTML construction models elements and attributes in Swift values, catching structural mistakes before rendering. The library trades template familiarity for compiler-checked composition and reusable view functions.
- [Swift Tip: Testing Swift on Linux · objc.io](https://www.objc.io/blog/2018/08/28/testing-swift-on-linux) — objc.io · article catalogue
  **Published:** `2018-8-28`
  **NeKI brief:** Linux test execution exposes assumptions about Apple-only frameworks, paths and toolchains. Use it to keep a Swift package portable, separating platform adapters from core behavior and running the intended Swift version in CI.
- [UI Testing Quick Guide](https://useyourloaf.com/blog/ui-testing-quick-guide) — Use Your Loaf · article catalogue
  **Published:** `2018-12-31T12:58:19+00:00`
  **NeKI brief:** Outlines XCTest UI testing around launch, queries, actions, and assertions. Stable accessibility identifiers make tests resilient; coordinate taps and timing sleeps should remain last-resort fallbacks.
- [Bundles and Packages - NSHipster](https://nshipster.com/bundles-and-packages) — NSHipster · article catalogue
  **Published:** `2018-12-17T00:00:00-08:00`
  **NeKI brief:** Bundles package resources and metadata alongside executable code, while Swift packages provide a source and dependency boundary for distribution. The comparison clarifies which mechanism an app should use for runtime resources versus reusable libraries.
- [Handling System Alerts In UI Tests](https://useyourloaf.com/blog/handling-system-alerts-in-ui-tests) — Use Your Loaf · article catalogue
  **Published:** `2018-12-10T12:43:10+00:00`
  **NeKI brief:** Handles permission and system alerts in UI tests with predicates and explicit expectations. Tests should synchronize on alert existence rather than fixed delays, reducing flakiness across simulator speeds.
- [Xcode 10 Random And Parallel Tests](https://useyourloaf.com/blog/xcode-10-random-and-parallel-tests) — Use Your Loaf · article catalogue
  **Published:** `2018-12-03T09:37:58+00:00`
  **NeKI brief:** Configures randomized and parallel XCTest execution to expose order dependencies and shared-state races. Isolation and deterministic fixtures are prerequisites before trusting failures as product regressions.
- [SnapshotTesting 1.0: Delightful Swift snapshot testing](https://www.pointfree.co/blog/posts/23-snapshottesting-1-0-delightful-swift-snapshot-testing) — Point-Free · article catalogue
  **Published:** `2018-12-03T09:00:00Z`
  **NeKI brief:** Introduces SnapshotTesting for asserting rendered views and other values against recorded representations. Follow it when visual regressions need reviewable diffs and test fixtures must capture exact UI state.
- [Swift Program Distribution with Homebrew - NSHipster](https://nshipster.com/homebrew) — NSHipster · article catalogue
  **Published:** `2018-12-03T00:00:00-08:00`
  **NeKI brief:** Homebrew packages Swift command-line tools with versioned formulas and repeatable installation, extending distribution beyond the App Store. The workflow highlights release artifacts, executable paths, and the maintenance cost of supporting a package manager.
- [Speeding up with Xcode Behaviors - SwiftLee](https://www.avanderlee.com/xcode/xcode-behaviours-optimized) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-11-27T14:10:31+00:00`
  **NeKI brief:** Configures Xcode Behaviors to open issue or test navigators on failures and start debugging in a focused tab. Useful for shortening the feedback loop after builds, tests, or breakpoints without adding project code.
- [Announcing Modern Auto Layout](https://useyourloaf.com/blog/announcing-modern-auto-layout) — Use Your Loaf · article catalogue
  **Published:** `2018-10-23T08:00:00+01:00`
  **NeKI brief:** Frames modern Auto Layout around anchors, safe areas, and readable constraint construction. The migration payoff is clearer layout intent, while constraint priorities still need testing under dynamic content.
- [How to Control the World](https://www.pointfree.co/blog/posts/21-how-to-control-the-world) — Point-Free · article catalogue
  **Published:** `2018-10-09T14:00:00Z`
  **NeKI brief:** Controlling dependencies through explicit environment values makes effects replaceable in tests and previews. The functional approach avoids hidden globals, but requires deliberate propagation of the dependency context.
- [Measure the performance of code in Swift - SwiftLee](https://www.avanderlee.com/optimization/measure-performance-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-09T06:44:53+00:00`
  **NeKI brief:** Measures Swift code with repeatable test input, runs the benchmark from the terminal, and compares observed timings before optimizing. Useful for replacing intuition with a small reproducible performance experiment.
- [UIFieldBehavior - NSHipster](https://nshipster.com/uifieldbehavior) — NSHipster · article catalogue
  **Published:** `2018-09-24T00:00:00-07:00`
  **NeKI brief:** UIFieldBehavior configures how UIKit's dynamic system applies forces to views, turning a field into a reusable physics influence rather than hand-updating positions. The mechanism is useful for prototyping motion while leaving collision and performance trade-offs explicit.
- [Bug Reporting - NSHipster](https://nshipster.com/bug-reporting) — NSHipster · article catalogue
  **Published:** `2018-07-16T00:00:00-07:00`
  **NeKI brief:** Effective bug reports capture reproduction steps, environment, expected behavior and evidence. Follow this workflow to turn a vague failure into an actionable engineering artifact without prematurely diagnosing the cause.
- [Useful less known Xcode tips to improve your workflow - SwiftLee](https://www.avanderlee.com/workflow/useful-xcode-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-19T07:00:42+00:00`
  **NeKI brief:** Collects lesser-known Xcode actions such as Edit All in Scope, custom search scopes, and filtered test or issue views. Useful for making navigation and failure triage faster without changing project configuration.
- [Enabling newly added opt-in features in Xcode 10 - SwiftLee](https://www.avanderlee.com/xcode/optin-features-xcode-10) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-05T20:04:39+00:00`
  **NeKI brief:** Shows Xcode 10 settings worth opting into, including code folding, incremental builds, optimization levels, faster testing, and #warning markers. Useful for tuning the development environment while understanding which changes affect build or test behavior.
- [Share Extension UI Tests written in Swift - SwiftLee](https://www.avanderlee.com/swift/ui-test-share-extension) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-05-18T11:38:41+00:00`
  **NeKI brief:** Builds an XCTest UI flow that opens a share extension and verifies its interaction steps. Useful for covering extension-specific presentation and handoff behavior that ordinary app-target UI tests cannot exercise.
- [How to validate code changes using CircleCI – Hacking with Swift](https://www.hackingwithswift.com/articles/100/how-to-validate-code-changes-using-circleci) — Hacking with Swift articles · article catalogue
  **Published:** `2018-05-13T22:17:46+00:00`
  **NeKI brief:** Shows CI validation of code changes with CircleCI. Use it as historical pipeline guidance; adapt the testing and status-gate concepts to a currently maintained CI platform.
- [How to streamline your development with Fastlane – Hacking with Swift](https://www.hackingwithswift.com/articles/98/how-to-streamline-your-development-with-fastlane) — Hacking with Swift articles · article catalogue
  **Published:** `2018-05-11T22:44:13+00:00`
  **NeKI brief:** Introduces Fastlane automation for builds, signing, screenshots, and distribution. Use it as an older workflow reference when evaluating which repeatable release steps belong in automation.
- [XCTKVOExpectation for native Swift key paths – Ole Begemann](https://oleb.net/blog/2018/02/xctkvoexpectation-swift-keypaths) — Ole Begemann · article catalogue
  **Published:** `2018-02-28T21:27:00Z`
  **NeKI brief:** A native Swift key-path variant of XCTKVOExpectation keeps observation type-checked while retaining XCTest's asynchronous fulfillment model. The adapter reduces stringly-typed tests but still requires precise lifetime and change-trigger setup.
- [Model-View-Controller without the Controller | Cocoa with Love](https://www.cocoawithlove.com/blog/mvc-without-the-c.html) — Cocoa with Love · article catalogue
  **Published:** `2018-01-20`
  **NeKI brief:** CwlViews turns view construction into a unidirectional pipeline, so state changes flow without UIViewController subclasses; navigation and imperative escape hatches remain the main trade-off.
- [Do you have to manually unregister block-based NotificationCenter observers? – Ole Begemann](https://oleb.net/blog/2018/01/notificationcenter-removeobserver) — Ole Begemann · article catalogue
  **Published:** `2018-01-05T18:10:00Z`
  **NeKI brief:** Tests block-based NotificationCenter observers and explains their lifetime under modern Foundation, including why relying on automatic cleanup can still leave a retained observer active. Useful when reviewing observer teardown and closure ownership.
- [How to import a C library in Swift using the Swift Package Manager – Ole Begemann](https://oleb.net/blog/2017/12/importing-c-library-into-swift) — Ole Begemann · article catalogue
  **Published:** `2017-12-18T21:18:00Z`
  **NeKI brief:** Importing a C library into Swift requires a module map or SwiftPM system-library target that describes headers and linker settings. The setup makes interoperability repeatable, while platform-specific paths remain a packaging concern.
- [Level up your debugging skills | Dave DeLong](https://davedelong.com/blog/2017/11/29/level-up-your-debugging-skills) — Dave DeLong · article catalogue
  **Published:** `2017-11-29T00:00:00+00:00`
  **NeKI brief:** Effective debugging begins by forming falsifiable hypotheses and narrowing the system with observable evidence. Use reproducible cases, logs and breakpoints to test assumptions, resisting broad speculative changes that obscure the original failure.
- [View-state driven applications | Cocoa with Love](https://www.cocoawithlove.com/blog/view-state-driven-applications.html) — Cocoa with Love · article catalogue
  **Published:** `2017-11-08`
  **NeKI brief:** Explores driving application behavior from explicit view state rather than scattered callbacks. Use it when designing predictable state transitions that can be rendered, tested, and restored independently of UIKit lifecycle events.
- [How to test a Swift package on Linux using Docker – Ole Begemann](https://oleb.net/blog/2017/03/testing-swift-packages-on-linux) — Ole Begemann · article catalogue
  **Published:** `2017-03-31T12:03:32Z`
  **NeKI brief:** Testing Swift packages on Linux in Docker isolates the toolchain and filesystem from the developer Mac. The repeatable setup catches portability assumptions while adding an image-maintenance cost to CI.
- [Keeping XCTest in sync on Linux – Ole Begemann](https://oleb.net/blog/2017/03/keeping-xctest-in-sync) — Ole Begemann · article catalogue
  **Published:** `2017-03-30T13:59:21Z`
  **NeKI brief:** Explains how Linux XCTest discovery can silently omit tests in cross-platform Swift packages, then proposes a synchronization check. Follow it when CI must verify that Apple and Linux test suites execute equivalent coverage.
- [Swift Hashable](https://useyourloaf.com/blog/swift-hashable) — Use Your Loaf · article catalogue
  **Published:** `2017-02-13T11:09:35+00:00`
  **NeKI brief:** Explains Hashable as the contract enabling Swift values in sets and dictionary keys. Hashes support lookup, not identity serialization, and equal values must stay consistent as their fields evolve.
- [Swift 3 and Comparing Optionals](https://useyourloaf.com/blog/swift-3-and-comparing-optionals) — Use Your Loaf · article catalogue
  **Published:** `2017-01-09T12:44:47+00:00`
  **NeKI brief:** Explains optional comparison behavior and why unwrapping should precede domain ordering. Treat nil as an explicit absence policy rather than relying on implicit comparison rules that obscure intent.
- [CwlSignal, a library for reactive programming | Cocoa with Love](https://www.cocoawithlove.com/blog/cwlsignal.html) — Cocoa with Love · article catalogue
  **Published:** `2016-11-28`
  **NeKI brief:** Presents CwlSignal as a thread-safe reactive programming library with explicit signal composition. Follow it to compare lightweight event propagation and cancellation semantics with Combine or callback-based application code.
- [Testing actions over time | Cocoa with Love](https://www.cocoawithlove.com/blog/testing-actions-over-time.html) — Cocoa with Love · article catalogue
  **Published:** `2016-10-25`
  **NeKI brief:** A debug context coordinator replaces wall-clock scheduling with simulated time, making ordering and execution-context assertions deterministic at the cost of testing through a scheduler abstraction.
- [Updating Cocoa with Love for Swift 3 | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/09/14/updating-cocoawithlove.html) — Cocoa with Love · article catalogue
  **Published:** `2016-09-14`
  **NeKI brief:** The Swift 3 migration records API renames and platform changes as a repeatable compatibility pass, useful for estimating modernization effort rather than treating upgrades as one edit.
- [Enforcing modular code with frameworks in Xcode – Donny Wals](https://www.donnywals.com/enforcing-modular-code-with-frameworks-in-xcode) — Donny Wals · article catalogue
  **Published:** `2016-07-17T14:54:12+00:00`
  **NeKI brief:** Framework boundaries enforce module dependencies at compile time, improving reuse and ownership while adding build, linking, and interface-maintenance cost.
- [Ellen Shapiro: Outside In – Using UI Tests to Start Improving Your App – Ole Begemann](https://oleb.net/blog/2016/06/ellen-shapiro-ui-testing) — Ole Begemann · article catalogue
  **Published:** `2016-06-06T13:14:00Z`
  **NeKI brief:** Presents an outside-in testing approach that begins with UI tests on existing apps, stabilizing observable behavior before refactoring individual units and reducing fear of changing legacy code.
- [Errors: unexpected, composite, non-pure, external. | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/03/17/non-pure-errors.html) — Cocoa with Love · article catalogue
  **Published:** `2016-03-17`
  **NeKI brief:** Presenting errors to users is one of the trickiest things to get right in any app. Matt Gallagher follows up his previous article and this time takes a look at what to do when the user needs to be notified.
- [Partial functions in Swift, Part 2: Catching precondition failures | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/02/02/partial-functions-part-two-catching-precondition-failures.html) — Cocoa with Love · article catalogue
  **Published:** `2016-02-02`
  **NeKI brief:** Catching precondition failures can contain invalid-input crashes at a boundary, but it also risks normalizing programmer bugs that should remain fail-fast during development.
- [Using nullable to annotate Objective-C code](https://useyourloaf.com/blog/using-nullable-to-annotate-objective-c) — Use Your Loaf · article catalogue
  **Published:** `2016-01-11T12:25:03+00:00`
  **NeKI brief:** Uses nullable annotations in Objective-C headers so Swift imports optionality correctly. Accurate annotations improve safety, but legacy APIs may need staged auditing before marking values nonnull.
- [Did ATS Change Since the GM?](https://useyourloaf.com/blog/did-ats-change-since-the-gm) — Use Your Loaf · article catalogue
  **Published:** `2015-09-21T20:03:15+01:00`
  **NeKI brief:** Reviews App Transport Security configuration changes and their effect on insecure network exceptions. Keep ATS exceptions narrow and documented; transport policy is a security boundary, not a workaround for arbitrary endpoints.
- [App Transport Security](https://useyourloaf.com/blog/app-transport-security) — Use Your Loaf · article catalogue
  **Published:** `2015-09-14T12:32:55+01:00`
  **NeKI brief:** Explains App Transport Security's HTTPS requirements and how Info.plist exceptions affect networking. Prefer server fixes and modern TLS over broad exceptions, which weaken the app's connection policy.
- [Querying URL Schemes with canOpenURL](https://useyourloaf.com/blog/querying-url-schemes-with-canopenurl) — Use Your Loaf · article catalogue
  **Published:** `2015-09-07T16:41:17+01:00`
  **NeKI brief:** Uses canOpenURL to query whether another app handles a URL scheme before presenting a handoff. Scheme queries require declaration and should provide a fallback when the target is absent.
- [Xcode code coverage](https://useyourloaf.com/blog/xcode-code-coverage) — Use Your Loaf · article catalogue
  **Published:** `2015-08-31T20:36:28+01:00`
  **NeKI brief:** Uses Xcode code coverage reports to find unexecuted code paths after tests run. Coverage is a signal for investigation, not a quality score; meaningful assertions matter more than percentage alone.
- [Dynamic Dispatch and Whole Module Optimization](https://useyourloaf.com/blog/dynamic-dispatch-and-whole-module-optimization) — Use Your Loaf · article catalogue
  **Published:** `2015-08-10T20:33:11+01:00`
  **NeKI brief:** Explains how dynamic dispatch can affect optimization and why whole-module optimization changes compiler visibility. Optimize only after measurement; architectural flexibility is often more valuable than a speculative dispatch saving.
- [Quick Look Debugging - NSHipster](https://nshipster.com/quick-look-debugging) — NSHipster · article catalogue
  **Published:** `2015-03-30T00:00:00-07:00`
  **NeKI brief:** Quick Look can render selected values directly in Xcode's debugger for faster inspection. Use custom representations for complex domain objects, ensuring debug helpers do not mutate state or hide the underlying value.
- [Stanford iOS 8 Course With Swift](https://useyourloaf.com/blog/stanford-ios-8-course-with-swift) — Use Your Loaf · article catalogue
  **Published:** `2015-01-26T20:40:22+00:00`
  **NeKI brief:** Routes to a historical Stanford Swift course as foundational learning material. The architectural concepts can remain useful, but examples and APIs require current-SDK verification.
- [iPhone 6 Plus Pixel Peeping Follow-Up – Ole Begemann](https://oleb.net/blog/2014/12/pixel-peeping-followup) — Ole Begemann · article catalogue
  **Published:** `2014-12-17T15:51:00Z`
  **NeKI brief:** Examines Display Zoom rendering on iPhone 6 and 6 Plus, distinguishing logical point dimensions from backing-pixel buffers so UI debugging does not confuse interface scale with panel resolution.
- [Continuous Integration With Xcode Server](https://useyourloaf.com/blog/continuous-integration-with-xcode-server) — Use Your Loaf · article catalogue
  **Published:** `2014-11-02T20:13:37+00:00`
  **NeKI brief:** Describes Xcode Server-based continuous integration as historical workflow context. CI principles endure, but the tooling integration itself should be evaluated against currently supported automation systems.
- [XCTestCase /XCTestExpectation / measureBlock() - NSHipster](https://nshipster.com/xctestcase) — NSHipster · article catalogue
  **Published:** `2014-07-21T00:00:00-07:00`
  **NeKI brief:** XCTestCase organizes setup, assertions, expectations and performance measurement around isolated test scenarios. Use expectations for asynchronous completion and deterministic fixtures, keeping tests focused on behavior instead of implementation timing.
- [Reset Location and Privacy Permissions](https://useyourloaf.com/blog/reset-location-and-privacy-permissions) — Use Your Loaf · article catalogue
  **Published:** `2014-07-15T21:56:37+01:00`
  **NeKI brief:** Resets simulator or device privacy state to retest first-run permission flows. This supports repeatable QA, but reset steps should not mask how an upgrade preserves existing authorization.
- [NSOperation - NSHipster](https://nshipster.com/nsoperation) — NSHipster · article catalogue
  **Published:** `2014-07-14T00:00:00-07:00`
  **NeKI brief:** Operation models a cancellable unit of work with dependencies and execution state. Use it when scheduling needs more structure than a queue closure, implementing KVO-compliant state transitions correctly for asynchronous subclasses.
- [iOS 8 Adds Hebrew Speech Synthesis](https://useyourloaf.com/blog/ios-8-adds-hebrew-speech-synthesis) — Use Your Loaf · article catalogue
  **Published:** `2014-07-13T22:40:28+01:00`
  **NeKI brief:** Notes language support changes in speech synthesis as a localization capability. Check voice availability dynamically, since installed voices and system versions vary across user devices.
- [Running Custom Clang Analyzer Builds](https://useyourloaf.com/blog/running-custom-clang-analyzer-builds) — Use Your Loaf · article catalogue
  **Published:** `2014-04-16T15:44:00+00:00`
  **NeKI brief:** Runs custom Clang Static Analyzer configurations to find memory and API misuse beyond default diagnostics. Treat findings as leads to inspect, then reproduce and prioritize based on actual execution paths.
- [Format String Issue Using NSInteger](https://useyourloaf.com/blog/format-string-issue-using-nsinteger) — Use Your Loaf · article catalogue
  **Published:** `2014-04-13T21:10:00+00:00`
  **NeKI brief:** Explains format-specifier mismatches when printing NSInteger across architectures. Use the correct platform-aware format or Swift interpolation to avoid truncation and misleading diagnostics.
- [Enumerating Strings By Sentence](https://useyourloaf.com/blog/enumerating-strings-by-sentence) — Use Your Loaf · article catalogue
  **Published:** `2014-03-07T21:00:00+00:00`
  **NeKI brief:** Enumerates text by sentence with Foundation APIs instead of splitting on punctuation manually. Linguistic segmentation handles more languages, while product-specific rules may still require custom treatment.
- [A Geocoding Service for OS X – Ole Begemann](https://oleb.net/blog/2014/01/geocoding-automator-service) — Ole Begemann · article catalogue
  **Published:** `2014-01-23T21:15:00Z`
  **NeKI brief:** Builds an OS X Automator service around command-line geocoding, turning selected place names into coordinates for development testing while keeping the external geocoder and output format explicit.
- [Launch Arguments & Environment Variables - NSHipster](https://nshipster.com/launch-arguments-and-environment-variables) — NSHipster · article catalogue
  **Published:** `2013-10-21T00:00:00-07:00`
  **NeKI brief:** Launch arguments and environment variables configure Xcode test and debug runs without code changes. Follow it to inject deterministic feature flags or fixtures, keeping production defaults and secrets out of schemes.
- [Network Link Conditioner - NSHipster](https://nshipster.com/network-link-conditioner) — NSHipster · article catalogue
  **Published:** `2013-09-09T00:00:00-07:00`
  **NeKI brief:** Network Link Conditioner simulates bandwidth, latency and packet loss on Apple platforms. Follow it to test failure and loading states under realistic conditions instead of assuming simulator or office Wi-Fi behavior.
- [Using Launch Arguments To Test Localizations](https://useyourloaf.com/blog/using-launch-arguments-to-test-localizations) — Use Your Loaf · article catalogue
  **Published:** `2013-07-22T21:35:00+00:00`
  **NeKI brief:** Uses launch arguments to force language and region during UI tests, exercising localization without changing device settings manually. Include right-to-left and long-text scenarios to catch layout assumptions.
- [Unit Testing - NSHipster](https://nshipster.com/unit-testing) — NSHipster · article catalogue
  **Published:** `2013-05-27T00:00:00-07:00`
  **NeKI brief:** Unit tests verify small behavior units with controlled dependencies and deterministic inputs. Use them to protect decisions and edge cases, distinguishing them from integration tests that exercise actual framework or network boundaries.
- [Starting With Bluetooth Low Energy Development on iOS – Ole Begemann](https://oleb.net/blog/2013/04/starting-bluetooth-low-energy-development-ios) — Ole Begemann · article catalogue
  **Published:** `2013-04-29T18:04:00Z`
  **NeKI brief:** Introduces Core Bluetooth's central/peripheral model for communicating with Bluetooth Low Energy devices, distinguishing app-managed BLE peripherals from accessory classes controlled directly by the operating system.
- [NSAssertionHandler - NSHipster](https://nshipster.com/nsassertionhandler) — NSHipster · article catalogue
  **Published:** `2013-02-25T00:00:00-08:00`
  **NeKI brief:** Assertion handling surfaces programmer-contract violations during development. Use assertions for impossible states and diagnostics, never for recoverable user or network errors that require a production fallback.
- [Remote Packet Capture for iOS devices](https://useyourloaf.com/blog/remote-packet-capture-for-ios-devices) — Use Your Loaf · article catalogue
  **Published:** `2012-02-07T23:33:00+00:00`
  **NeKI brief:** Captures device network traffic remotely for diagnosing protocol behavior and unexpected requests. Treat captures as sensitive data and use them to corroborate, not replace, application-level logging.
- [CGPath Hit Testing – Ole Begemann](https://oleb.net/blog/2012/02/cgpath-hit-testing) — Ole Begemann · article catalogue
  **Published:** `2012-02-03T18:00:00Z`
  **NeKI brief:** Performs hit testing against Core Graphics paths by converting touch coordinates into the path's coordinate space and applying the appropriate fill-rule semantics.
- [Network Link Conditioner](https://useyourloaf.com/blog/network-link-conditioner) — Use Your Loaf · article catalogue
  **Published:** `2012-01-30T23:38:00+00:00`
  **NeKI brief:** Uses Network Link Conditioner to simulate constrained or unreliable connections during development. Test slow, offline, and lossy paths to validate loading states, retries, and cancellation behavior.
- [Hello Lion, Goodbye Xcode 3](https://useyourloaf.com/blog/hello-lion-goodbye-xcode-3) — Use Your Loaf · article catalogue
  **Published:** `2011-07-20T21:50:00+00:00`
  **NeKI brief:** Discusses the transition away from Xcode 3 as historical toolchain context. Current project decisions should rely on supported Xcode releases and documented migration paths.
- [Background audio through an iOS movie player | Cocoa with Love](https://www.cocoawithlove.com/2011/04/background-audio-through-ios-movie.html) — Cocoa with Love · article catalogue
  **Published:** `2011-04-20`
  **NeKI brief:** Background audio through the movie-player APIs depends on session configuration and interruption behavior, so playback reliability is a lifecycle contract rather than a single flag.
- [Violating user privacy in mobile apps](https://useyourloaf.com/blog/violating-user-privacy-in-mobile-apps) — Use Your Loaf · article catalogue
  **Published:** `2011-04-19T20:09:00+00:00`
  **NeKI brief:** Discusses privacy violations in mobile apps and the importance of minimizing data collection. Treat permission prompts, retention, and third-party sharing as explicit product and security decisions.
- [Mac QuartzGL (2D drawing on the graphics card) performance | Cocoa with Love](https://www.cocoawithlove.com/2011/03/mac-quartzgl-2d-drawing-on-graphics.html) — Cocoa with Love · article catalogue
  **Published:** `2011-03-25`
  **NeKI brief:** QuartzGL can move 2D drawing to the graphics card, yet compositing and upload overhead may erase gains; profiling the actual workload determines whether acceleration helps.
- [Creating iPhone Ad Hoc Distribution builds](https://useyourloaf.com/blog/creating-iphone-ad-hoc-distribution-builds) — Use Your Loaf · article catalogue
  **Published:** `2010-12-23T21:58:00+00:00`
  **NeKI brief:** Explains ad hoc distribution builds and their signing/provisioning requirements. Distribution certificates and device lists are security-sensitive operational inputs, not application source configuration.
- [Ad inventory unavailable with iOS 4.2](https://useyourloaf.com/blog/ad-inventory-unavailable-with-ios-42) — Use Your Loaf · article catalogue
  **Published:** `2010-11-28T21:44:00+00:00`
  **NeKI brief:** Diagnoses unavailable advertising inventory as an external service condition rather than a guaranteed app state. Treat ad loading as optional, with timeouts and a product-safe fallback.
- [Xcode Unknown iOS detected](https://useyourloaf.com/blog/xcode-unknown-ios-detected) — Use Your Loaf · article catalogue
  **Published:** `2010-11-23T21:21:00+00:00`
  **NeKI brief:** When Xcode reports an unknown iOS version on a connected device, its installed debugging support no longer matches the device OS. Install compatible developer support or update the toolchain before trusting device debugging, symbols, or Organizer diagnostics.
- [Xcode 3.2.5 Base SDK](https://useyourloaf.com/blog/xcode-325-base-sdk) — Use Your Loaf · article catalogue
  **Published:** `2010-11-22T21:38:00+00:00`
  **NeKI brief:** Explains base SDK configuration as historical Xcode build context. Modern projects should choose supported SDK defaults and use deployment targets, not obsolete base-SDK pinning.
- [Testing if an arbitrary pointer is a valid object pointer | Cocoa with Love](https://www.cocoawithlove.com/2010/10/testing-if-arbitrary-pointer-is-valid.html) — Cocoa with Love · article catalogue
  **Published:** `2010-10-06`
  **NeKI brief:** Testing arbitrary pointer validity exposes the limits of defensive runtime probing, since memory can change between check and use and undefined behavior remains possible.
- [The overhead of spawning threads (a performance experiment) | Cocoa with Love](https://www.cocoawithlove.com/2010/09/overhead-of-spawning-threads.html) — Cocoa with Love · article catalogue
  **Published:** `2010-09-14`
  **NeKI brief:** Thread-spawning benchmarks show startup overhead can dominate short tasks, motivating reuse or dispatch queues when latency matters more than isolation simplicity.
- [iPhone Analytics Updates and News](https://useyourloaf.com/blog/iphone-analytics-updates-and-news) — Use Your Loaf · article catalogue
  **Published:** `2010-07-22T21:16:00+00:00`
  **NeKI brief:** Discusses iPhone analytics updates as third-party telemetry context. Analytics should be privacy-minimizing, consent-aware, and isolated from product logic that must work without tracking.
- [Xcode 3.2.3 Instant Setup](https://useyourloaf.com/blog/xcode-323-instant-setup) — Use Your Loaf · article catalogue
  **Published:** `2010-06-22T20:48:00+00:00`
  **NeKI brief:** Xcode Organizer automatic device provisioning can register a test device and create team profiles without manual portal entry. Verify the selected team and resulting profile scope, because automatic setup is convenient only when its managed signing matches the intended target.
- [Requesting a new development certificate](https://useyourloaf.com/blog/requesting-a-new-development-certificate) — Use Your Loaf · article catalogue
  **Published:** `2010-06-19T11:57:00+00:00`
  **NeKI brief:** A development certificate expiry blocks new test-device installs even though already-installed apps keep running. Check certificate status in Keychain or Xcode, request a replacement through the developer portal, and regenerate dependent profiles for a complete recovery.
- [Automatically Running Unit Tests](https://useyourloaf.com/blog/automatically-running-unit-tests) — Use Your Loaf · article catalogue
  **Published:** `2010-05-31T20:41:00+00:00`
  **NeKI brief:** Make a unit-test target depend on the application target so normal builds execute tests automatically. This shortens feedback loops, but retain a dedicated CI test command as the authoritative check because build-triggered tests can be skipped by configuration.
- [Unit Testing with OCUnit](https://useyourloaf.com/blog/unit-testing-with-ocunit) — Use Your Loaf · article catalogue
  **Published:** `2010-05-26T21:33:00+00:00`
  **NeKI brief:** Shows setting up legacy OCUnit model tests inside Xcode and explains why starting with non-UI code reduces harness complexity. Use it for historical XCTest migration context, replacing obsolete SenTestCase APIs today.
- [Handling unhandled exceptions and signals | Cocoa with Love](https://www.cocoawithlove.com/2010/05/handling-unhandled-exceptions-and.html) — Cocoa with Love · article catalogue
  **Published:** `2010-05-25`
  **NeKI brief:** Unhandled exceptions and signals require different capture paths and have different recovery guarantees. This guide helps distinguish crash diagnostics from safe recovery, avoiding handlers that continue after corrupted process state.
- [Testing universal app for iPhone](https://useyourloaf.com/blog/testing-universal-app-for-iphone) — Use Your Loaf · article catalogue
  **Published:** `2010-05-12T22:07:00+00:00`
  **NeKI brief:** Test every supported device-family path explicitly: a universal target may run its iPad variant in Simulator while its iPhone variant needs device coverage in older toolchains. Build configuration success does not demonstrate each interface idiom actually launched.
- [Conditional compilation for debug or distribution builds](https://useyourloaf.com/blog/conditional-compilation-for-debug-or-distribution-builds) — Use Your Loaf · article catalogue
  **Published:** `2010-05-07T19:44:00+00:00`
  **NeKI brief:** Use build-configuration compiler flags to compile diagnostics, test services, analytics, and purchase testing appropriately for debug versus distribution. Keep the switch in configuration, not scattered runtime checks, and verify release builds exclude development-only behavior.
- [Archiving builds with Xcode Organizer](https://useyourloaf.com/blog/archiving-builds-with-xcode-organizer) — Use Your Loaf · article catalogue
  **Published:** `2010-04-04T12:50:00+00:00`
  **NeKI brief:** Archive every distributed build with its exact application binary and dSYM so later crash reports can be symbolicated. Build and Archive creates a recoverable distribution record; source control alone cannot reconstruct the compiler artifacts needed for diagnosis.
- [Quality control in application development without unit testing | Cocoa with Love](https://www.cocoawithlove.com/2010/01/high-quality-in-software-development.html) — Cocoa with Love · article catalogue
  **Published:** `2010-01-05`
  **NeKI brief:** Contrasts code-level unit tests with system-level tests for application defect detection, identifying isolation, integration, timing, and reentrancy gaps; an historically opinionated testing perspective to interrogate rather than adopt.
- [A sample iPhone application with complete unit tests | Cocoa with Love](https://www.cocoawithlove.com/2009/12/sample-iphone-application-with-complete.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-27`
  **NeKI brief:** The sample iPhone application connects application lifecycle, model ownership, navigation, and view setup as one complete flow. It is useful historical evidence for locating responsibilities in UIKit-era architecture.
- [A sample Mac application with complete unit tests | Cocoa with Love](https://www.cocoawithlove.com/2009/12/sample-mac-application-with-complete.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-21`
  **NeKI brief:** The complete Mac sample traces document, controller, and window coordination through an AppKit application. Follow it for a concrete lifecycle map when untangling legacy desktop code.
- [Performance tests: Replacing Core Data Key Paths | Cocoa with Love](https://www.cocoawithlove.com/2009/11/performance-tests-replacing-core-data.html) — Cocoa with Love · article catalogue
  **Published:** `2009-11-21`
  **NeKI brief:** Replacing Core Data should be evaluated with representative persistence benchmarks, not assumptions about ORM overhead. The tests connect query shape, object creation, and caching behavior to measurable trade-offs.
- [Optimizing the loading of a very large table on the iPhone | Cocoa with Love](https://www.cocoawithlove.com/2009/09/optimizing-loading-of-very-large-table.html) — Cocoa with Love · article catalogue
  **Published:** `2009-09-28`
  **NeKI brief:** Very large table loading is optimized by separating data preparation, cell reuse, and incremental display. The workflow helps distinguish loading latency from drawing cost when profiling UIKit list responsiveness.
- [An Asteroids-style game in CoreAnimation, Part Four. | Cocoa with Love](https://www.cocoawithlove.com/2009/03/asteroids-style-game-in-coreanimation_08.html) — Cocoa with Love · article catalogue
  **Published:** `2009-03-08`
  **NeKI brief:** An Asteroids-style game in Core Animation treats layers, transforms, and frame updates as a lightweight rendering loop. The example helps compare retained-mode animation with a custom drawing or game engine approach.
- [Breadth-first traversal of a graph of Objective-C objects | Cocoa with Love](https://www.cocoawithlove.com/2009/02/breadth-first-traversal-of-graph-of.html) — Cocoa with Love · article catalogue
  **Published:** `2009-02-07`
  **NeKI brief:** Breadth-first traversal visits graph nodes in distance order using a queue and explicit visited set. The implementation is useful for hierarchy searches where recursive depth-first traversal gives the wrong route semantics.
- [Automated user interface testing on the iPhone | Cocoa with Love](https://www.cocoawithlove.com/2008/11/automated-user-interface-testing-on.html) — Cocoa with Love · article catalogue
  **Published:** `2008-11-23`
  **NeKI brief:** Automated UI testing drives application controls through repeatable interactions, requiring stable accessibility and deterministic setup. Follow it when manual regression coverage must become an executable behavior contract.
- [Synthesizing a touch event on the iPhone | Cocoa with Love](https://www.cocoawithlove.com/2008/10/synthesizing-touch-event-on-iphone.html) — Cocoa with Love · article catalogue
  **Published:** `2008-10-17`
  **NeKI brief:** Programmatically construct touch and event objects through categories to drive an interface for testing, then dispatch the resulting event through the normal responder path. This relies on private behavior, so testing convenience carries distribution and compatibility risk.
- [Streaming and playing an MP3 stream | Cocoa with Love](https://www.cocoawithlove.com/2008/09/streaming-and-playing-live-mp3-stream.html) — Cocoa with Love · article catalogue
  **Published:** `2008-09-28`
  **NeKI brief:** Extend AudioFileStreamExample into a Cocoa app that incrementally receives, parses, queues, and plays remote MP3 data. The implementation documents stream-buffer boundaries and a crash workaround, showing that live audio needs defensive handling beyond a local-file player.
- [Speed test: NSManagedObject ObjC-2.0 accessors | Cocoa with Love](https://www.cocoawithlove.com/2008/06/speed-test-nsmanagedobject-objc-20.html) — Cocoa with Love · article catalogue
  **Published:** `2008-06-13`
  **NeKI brief:** Compare the available NSManagedObject property-access styles with a focused relative benchmark before optimizing generated accessors. Core Data's dynamic behavior means convenience syntax and direct access may differ in cost, but measurements must match the workload.
- [Testing Core Data with very big hierarchical data sets | Cocoa with Love](https://www.cocoawithlove.com/2008/03/testing-core-data-with-very-big.html) — Cocoa with Love · article catalogue
  **Published:** `2008-03-28`
  **NeKI brief:** Benchmark Core Data with a realistic large hierarchy across creation, load, fetch, and traversal phases instead of inferring scale from small fixtures. Split measurements by operation so indexing, faulting, and relationship walking bottlenecks are distinguishable.
- [mikeash.com: Testing Hashcash-Based Anti-Spam Measures](https://www.mikeash.com/pyblog/testing-hashcash-based-anti-spam-measures.html) — Mike Ash · article catalogue
  **NeKI brief:** Testing Hashcash anti-spam measures requires measuring client work, server verification, and abuse economics together. The write-up is useful for understanding proof-of-work trade-offs rather than treating a challenge as a free filter.
- [mikeash.com: Friday Q&A 2011-07-22: Writing Unit Tests](https://www.mikeash.com/pyblog/friday-qa-2011-07-22-writing-unit-tests.html) — Mike Ash · article catalogue
  **NeKI brief:** Unit tests isolate one behavior with controlled inputs and observable outcomes; make dependencies deterministic, cover edge cases and failures, and prefer assertions about contracts over implementation incidental details.
- [Manipulating networking requests and responses with Charles](https://tanaschita.com/tools-charles-proxy-manipulating-network-requests-and-responses) — Tanaschita · article catalogue
  **NeKI brief:** Uses Charles Breakpoints to intercept a matched request or response, edit its payload, and release the modified data to the app. This creates deterministic tests for malformed, missing, or unexpected server values without changing the production endpoint.
- [Getting started with UI Testing for SwiftUI](https://tanaschita.com/testing-ui-swiftui-xctest-framework) — Tanaschita · article catalogue
  **NeKI brief:** Demonstrates UI testing SwiftUI applications with XCTest, including accessibility-driven queries and interaction assertions. Useful for testing user-visible behavior without coupling tests to implementation details.
- [Parameterized tests and test organization with Swift Testing](https://tanaschita.com/testing-swift-testing-parameterized-tests) — Tanaschita · article catalogue
  **NeKI brief:** Replaces repetitive test functions with parameterized cases and organizes a larger suite through nested suites and tags. Useful when the same behavior must be checked across many inputs without losing individual failure reporting.
- [Developer guide on Swift Testing for iOS](https://tanaschita.com/testing-swift-testing-overview) — Tanaschita · article catalogue
  **NeKI brief:** Introduces Swift Testing's test functions, expectations, traits, and suites, then compares migration choices from XCTest. Useful as an orientation for organizing new tests before adopting more advanced parameterization.
- [How to unit test async/await functions in Swift](https://tanaschita.com/testing-swift-async-await) — Tanaschita · article catalogue
  **NeKI brief:** Demonstrates that XCTest methods can be marked async and await asynchronous work directly, eliminating manual XCTestExpectation bookkeeping. Throwing functions use try in the test, making success and failure paths explicit while keeping the test focused on returned behavior.
- [Testing remote iOS push notifications in a simulator with simctl](https://tanaschita.com/testing-remote-push-notifications-in-ios-simulator) — Tanaschita · article catalogue
  **NeKI brief:** Explains testing remote push notifications in the iOS Simulator with simctl, including preparing payloads and delivering them locally. Useful for repeatable notification QA without waiting on a production provider, while still separating simulator limits from device behavior.
- [How to test in-app purchases locally using StoreKit](https://tanaschita.com/testing-in-app-purchases-locally-storekit) — Tanaschita · article catalogue
  **NeKI brief:** Explains local StoreKit configuration in Xcode for simulating purchases, subscriptions, and failure cases without depending on App Store sandbox accounts.
- [Preventing forgotten database migrations with automated tests in iOS](https://tanaschita.com/testing-database-migrations) — Tanaschita · article catalogue
  **NeKI brief:** Presents a database-migration testing workflow that verifies schema changes against realistic stores. Use it to catch destructive transformations, ordering mistakes, and data-loss regressions before shipping a new persistence version.
- [Structuring universal links in iOS](https://tanaschita.com/swiftui-navigation-universal-links-architecture) — Tanaschita · article catalogue
  **NeKI brief:** Structures universal-link handling around SwiftUI navigation state. Use it when parsing an incoming URL, restoring a scene, and selecting a nested destination must work consistently on cold launch and while running.
- [Using NavigationPath with TabView in SwiftUI](https://tanaschita.com/swiftui-navigation-path-with-tabview) — Tanaschita · article catalogue
  **NeKI brief:** Uses NavigationPath with TabView to preserve typed navigation state per tab. Use it when deep links and tab switching must restore the correct nested destination.
- [Bridging interfaces with the Adapter pattern in Swift](https://tanaschita.com/swift-design-patterns-adapter) — Tanaschita · article catalogue
  **NeKI brief:** Demonstrates the Adapter pattern in Swift for integrating third-party or legacy APIs behind clean interfaces. Use it to isolate incompatible contracts and keep application code testable.
- [Switching Swift Package Manager dependencies between versioned and local development](https://tanaschita.com/spm-quick-tip-on-switching-to-local-dev) — Tanaschita · article catalogue
  **NeKI brief:** Shows how to switch a Swift Package dependency between a versioned remote requirement and a local checkout during development. Use it to test package changes quickly while preserving a clean, reproducible dependency declaration for collaborators and CI.
- [Developer guide on Swift Testing for iOS](https://tanaschita.com/ios-swift-testing) — Tanaschita · article catalogue
  **NeKI brief:** This Swift Testing guide covers expectations, traits and XCTest migration. It is useful for choosing modern test structure while preserving clear failure diagnostics and keeping required setup separate from behavioral assertions.
- [Using associated domains alternate mode during development](https://tanaschita.com/ios-associated-domains-alternate-mode) — Tanaschita · article catalogue
  **NeKI brief:** Explains alternate associated-domains mode for development and testing. Use it when universal-link or web-credential configuration must point at a non-production environment without changing the application's primary entitlement design.
- [Essential VoiceOver gestures for iOS - a quick guide to testing app accessibility](https://tanaschita.com/ios-accessibility-voiceover-gestures) — Tanaschita · article catalogue
  **NeKI brief:** Catalogues essential VoiceOver gestures and a quick toggle workflow for testing. It is useful for establishing a repeatable manual pass that checks focus order and activation instead of relying only on simulator screenshots.
- [Automating accessibility audits for SwiftUI apps with XCTest](https://tanaschita.com/ios-accessibility-automated-audits) — Tanaschita · article catalogue
  **NeKI brief:** Adds XCTest accessibility audits to a SwiftUI UI test to catch missing descriptions, contrast problems, and clipped text. Useful for establishing automated coverage while still checking interactions that require manual assistive-technology testing.
- [How to intercept and edit a server response with Proxyman for iOS](https://tanaschita.com/20230918-proxyman-how-to-change-request) — Tanaschita · article catalogue
  **NeKI brief:** Proxyman breakpoint rules intercept and edit responses to exercise client edge cases. It is useful for testing error and empty states, provided interception remains confined to development traffic and credentials.
- [How to automate taking screenshots with fastlane for iOS](https://tanaschita.com/20230724-fastlane-screenshots-ios) — Tanaschita · article catalogue
  **NeKI brief:** Fastlane automates localized App Store screenshots through repeatable simulator runs. Follow it to keep devices, schemes and locale data deterministic, turning a manual release artifact into a checked pipeline output.
- [Quick tip on how to unit test Swift optionals with XCTUnwrap](https://tanaschita.com/20230306-xctunwrap-quick-tip) — Tanaschita · article catalogue
  **NeKI brief:** Presents a concise XCTest technique for unwrapping optionals with useful failure output. Use it to keep test setup readable while preserving clear diagnostics when required fixtures are missing.
- [Quick guide on fastlane for iOS development](https://tanaschita.com/20230213-fastlane-ios-developer-guide) — Tanaschita · article catalogue
  **NeKI brief:** Fastlane organizes testing, signing and App Store delivery into repeatable lanes. The guide is useful for making release steps explicit, with credentials and environment-specific configuration kept out of source control.
- [Quick guide on Proxyman for iOS development](https://tanaschita.com/20220704-quick-guide-on-proxyman) — Tanaschita · article catalogue
  **NeKI brief:** Introduces Proxyman for inspecting iOS network traffic. Use it when HTTPS requests, payloads, and response failures need external debugging evidence.
- [Accessibility: App Design with Everyone in Mind](https://martiancraft.com/blog/2023/10/accessibility-designed-for-everyone) — MartianCraft · article catalogue
  **NeKI brief:** Discusses designing creative interfaces with accessibility included from the outset. The useful routing angle is process: evaluate inclusive interaction and presentation while shaping the concept, not after visual polish is complete.
- [WWDC ‘22: What’s new and notable](https://martiancraft.com/blog/2022/06/WWDC-2022) — MartianCraft · article catalogue
  **NeKI brief:** This WWDC 2022 recap distills notable platform changes into developer consequences, including SwiftUI, concurrency, and system API direction. It is a useful historical routing point when tracing why later migration guidance exists.
- [WWDC 2021: What’s notable from the keynote and Platform State of the Union](https://martiancraft.com/blog/2021/06/wwdc-2021) — MartianCraft · article catalogue
  **NeKI brief:** The WWDC 2021 recap filters keynote and Platforms State of the Union announcements through likely app impact. It is useful historical context for tracing the introduction of concurrency, SwiftUI, and privacy-era API decisions.
- [Apple App Tracking Transparency](https://martiancraft.com/blog/2021/06/app-tracking-transparency) — MartianCraft · article catalogue
  **NeKI brief:** App Tracking Transparency changes the default authorization flow for ad attribution: apps must declare usage and request consent before accessing the advertising identifier. The article frames timing and product implications for an iOS 14.5 migration.
- [iOS 14.6 is a Game Changer for Test and Development Devices](https://martiancraft.com/blog/2021/05/ios146-is-a-game-changer-for-test-and-development-devices) — MartianCraft · article catalogue
  **NeKI brief:** iOS 14.6 changed the usefulness of test devices and development workflows through platform and tooling updates. The article captures compatibility considerations that matter when reproducing bugs across production and development hardware.
- [Building a Spreadsheet Using a Compositional Layout](https://martiancraft.com/blog/2021/05/building-spreadsheet-using-compositional-layout) — MartianCraft · article catalogue
  **NeKI brief:** Uses UICollectionViewCompositionalLayout to assemble a spreadsheet-like grid with pinned row and column headers. The example shows how nested groups and supplementary items can express a complex UIKit layout without manual frame calculations.
- [Mistakes New Developers Make](https://martiancraft.com/blog/2017/11/rookie-mistakes) — MartianCraft · article catalogue
  **NeKI brief:** Common new-developer mistakes are framed as feedback, testing, and maintainability gaps rather than syntax errors. Follow it for a mentoring checklist that links small habits to long-term iOS project cost.
- [Swift and C functions — Chris Eidhof](https://chris.eidhof.nl/post/swift-c-interop) — Chris Eidhof · article catalogue
  **NeKI brief:** Demonstrates Swift and C interoperability by wrapping qsort and handling C function pointers. Use it to understand low-level bridging patterns, while checking modern compiler syntax and safety rules.
- [New build and screenshots — Chris Eidhof](https://chris.eidhof.nl/post/new-build-and-screenshots) — Chris Eidhof · article catalogue
  **NeKI brief:** A visual progress update from the Met beta, centered on a new build and screenshots rather than a technical explanation. It is useful for following the product's iteration history, but contains limited reusable engineering detail.
- [Lots of Test Projects — Chris Eidhof](https://chris.eidhof.nl/post/lots-of-test-projects) — Chris Eidhof · article catalogue
  **NeKI brief:** Advocates tiny throwaway projects for isolating one framework behavior or implementation idea at a time. Use it as a practical debugging and API-learning workflow rather than a testing-framework tutorial.
- [How to add a new Unit Test target and OCMock to an existing XCode project — Chris Eidhof](https://chris.eidhof.nl/post/how-to-add-a-new-unit-test-target-and-ocmock-to-an) — Chris Eidhof · article catalogue
  **NeKI brief:** Documents a workaround for adding an Objective-C unit-test target and OCMock to an existing CocoaPods-based Xcode project. Treat it as version-specific historical troubleshooting, not current Xcode setup guidance.
- [Becoming a better programmer: Test-Driven Development — Chris Eidhof](https://chris.eidhof.nl/post/becoming-a-better-programmer-test-driven-development) — Chris Eidhof · article catalogue
  **NeKI brief:** A personal learning account of adopting test-driven development while trying to improve code quality. Use it as historical practice-oriented perspective rather than a comprehensive TDD guide.
- [Analyzing a MySQL database with R — Chris Eidhof](https://chris.eidhof.nl/post/analyzing-a-mysql-database-with-r) — Chris Eidhof · article catalogue
  **NeKI brief:** Demonstrates connecting R to a MySQL database and analyzing soccer-transfer data on macOS. It is a historical data-analysis tutorial outside NeKI's main Apple-development focus, with setup details likely outdated.
- [Weeknotes № 14 — Chris Eidhof](https://chris.eidhof.nl/post/2023-14) — Chris Eidhof · article catalogue
  **NeKI brief:** A publishing-tool update on moving older attributed-string-builder features into the public repository for use in the book workflow. Useful for following the project's practical adoption.

## Newsletter and related leads

- [Issue 1: Accessibility and the iPhone Duo](https://buttondown.com/zerotoaccessible/archive/issue-1-accessibility-and-the-iphone-duo) — Those Who Swift · Issue 297 — Article · Topics: Accessibility · Objective-C & Cocoa · Testing
  **Published:** `2026-12-16T21:30:49.742Z`
  **NeKI brief:** Examines whether VoiceOver focus and assistive interactions remain usable when iPhone Duo changes pose or layout. Includes observations from developers who tried accessibility features on the hardware.
- [My Atomic Design System Journey in a Legacy UIKit App and How a Simple Blue Button Can Fool an AI Agent](https://emredegirmenci.substack.com/p/the-ai-passed-the-snapshot-test-then) — Those Who Swift · Issue 297 — Article · Topics: AI Development · Testing · UIKit
  **Published:** `2026-12-16T21:30:49.742Z`
  **NeKI brief:** Demonstrates a UIKit design-token mistake where a snapshot can pass while a price label and button use the same semantic color. Explains how checking the result after a token change exposes the coupling.
- [GPT-6.3 Models are now available](https://developers.openai.com/api/docs/guides/latest-model) — SwiftLee Weekly · Issue 354 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `2026-12-15T15:05:07.000Z`
  **NeKI brief:** Documents persistent reasoning and native audio and video input, including a workflow for inspecting frames at different sampling rates. Routes developers to model configuration and prompting examples.
- [Shipping one of the first AlarmKit apps: what the docs don’t tell you](https://l.fatbobman.com/w0166-05) — Fatbobman’s Swift Weekly · Issue 166 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `2026-12-14T12:02:00.956Z`
  **NeKI brief:** Describes AlarmKit integration problems encountered while shipping a calendar-alarm app, from provisioning to stable alarm identity and reconciliation. The author also reports how they tested idempotence and handled the live alarm budget.
- [simbox: Run Apple Simulators and Toolchains Near-Natively on Linux](https://l.fatbobman.com/w0166-07) — Fatbobman’s Swift Weekly · Issue 166 — Article · Topics: Dependency Injection · Developer Tools · Product Design
  **Published:** `2026-12-14T12:02:00.956Z`
  **NeKI brief:** Documents experimental tooling for replaying and comparing an iOS Simulator build between a Mac worker and Linux runtime. Distinguishes paired-Mac builds, fixture tests, and current physical-device coverage.
- [swift-compilation-testing](https://github.com/pointfreeco/swift-compilation-testing) — iOS Dev Weekly · Issue 780 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `11th December 2026`
  **NeKI brief:** Provides Swift tests that assert whether code compiles and which diagnostics it produces. Rendered diagnostics can be used to record expected type-system and API constraints at the test call site.
- [near and dear](https://swiftology.io/collections/type-driven-design) — iOS Dev Weekly · Issue 780 — Article · Topics: Swift · Testing
  **Published:** `11th December 2026`
  **NeKI brief:** Uses type-driven design to encode domain invariants in Swift, offering patterns for making invalid states harder to represent while weighing stronger modeling against API complexity and migration cost.
- [App Icon Generator](https://bestlatestapps.com/tools/app-icon-generator) — iOS Dev Tools · iOS Dev Tools: DuoKit, Liquid Glass Design, App Icon Generator , IPA-Decrypt — Article · Topics: Cross-Platform & Web · Testing · Xcode
  **Published:** `2026-12-10T17:30:41.100Z`
  **NeKI brief:** Builds app icons from artwork, drawn backgrounds, or system-style glyphs, with separate previews for default, dark and tinted appearances.
- [Why I Didn’t Ship the On-Device Quiz Generator](https://en.kou-works.jp/blog/on-device-quiz-generator-not-shipped) — Those Who Swift · Issue 296 — Article · Topics: Testing
  **Published:** `2026-12-09T21:30:45.736Z`
  **NeKI brief:** Describes an on-device quiz prototype whose questions failed its quality target and whose self-check missed errors. The shipped feature uses NLTagger to generate fill-in-the-blank exercises from transcripts.
- [Past and Future of macOS Privacy & Security System Settings](https://lapcatsoftware.com/articles/2026/12/2.html) — Those Who Swift · Issue 296 — Article · Topics: Accessibility · Cross-Platform & Web · Security & Privacy
  **Published:** `2026-12-09T21:30:45.736Z`
  **NeKI brief:** Compares macOS privacy settings before and after the planned split of Device Control and Data Access. Follow it when checking where authorization for accessibility or protected data is configured.
- [RocketSim 17: Faster CLI, Blindness app testing](https://www.rocketsim.app/blog/rocketsim-17-flows-capture-editor-iphone-duo) — SwiftLee Weekly · Issue 353 — Article · Topics: Concurrency · Testing
  **Published:** `2026-12-08T15:04:58.000Z`
  **NeKI brief:** Documents browser-shared app flows, a capture editor that can pose iPhone Duo screenshots, and Simulator color-vision testing. The launch article also explains how the command-line workflow captures and edits flows.
- [iCloud Key-Value Store Sync: Merge Rules That Keep Data Safe](https://l.fatbobman.com/w0165-02) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Designs deterministic merge rules for game progress stored in NSUbiquitousKeyValueStore. Shows how pure merge functions, tie-breakers, and tests address independent edits and externally delivered updates.
- [PopoverRoute: Bringing Value-Based Routing to SwiftUI Popovers](https://l.fatbobman.com/w0165-07) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Provides a package that registers and presents value-based routes through SwiftUI’s native popover APIs. The source includes examples, tests, and the supported platform versions.
- [Apple 应用孵化器二期招募开始啦](https://l.fatbobman.com/w0165-09) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Testing
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Publishes the second Apple App Incubator intake, including eligibility for small Apple-platform teams with a published or testable product and the application and selection process.
- [🧩 How Blackbox ships updates](https://helm-app.com/changelog/shipped-with-helm-blackbox) — iOS CI Newsletter · Issue 99 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `2026-12-06T00:00:00.000Z`
  **NeKI brief:** Interviews Blackbox's developer about release routines, team coordination, and using a dedicated App Store workflow to ship updates.
- [[Pitch] Colocated Tests](https://forums.swift.org/t/pitch-colocated-tests/91282) — iOS Dev Weekly · Issue 779 — Article · Topics: Swift · Testing
  **Published:** `4th December 2026`
  **NeKI brief:** Proposes allowing SwiftPM tests beside the code they exercise. The forum discussion is evidence of a design under consideration, including questions about access to implementation details and target layout.
- [The Loss And Rebirth Of Identity](https://build.ms/2026/11/30/the-loss-and-rebirth-of-identity) — iOS Dev Weekly · Issue 779 — Tutorial · Topics: AI Development · Developer Community & Business · Personal Essays
  **Published:** `4th December 2026`
  **NeKI brief:** A personal essay about how AI-assisted programming changes the way software developers define their work. It argues for keeping expertise and purpose broader than the act of writing code.
- [Mobile Agent Testers](https://github.com/pierridotite/mobile-agent-testers) — iOS Dev Tools · iOS Dev Tools: PreviewMD, Drew's Xcode MCP Server, ShotLingo, Echobell — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-12-03T18:01:59.448Z`
  **NeKI brief:** Runs parallel mobile UX test scenarios on hosted runners and documents how results become reproducible testing leads. Treat the runner coverage and test-persona results as repository-provided examples.
- [Cognitive Debt](https://livsycode.com/best-practices/cognitive-debt-keeping-your-codebase-understandable-in-the-age-of-ai) — Those Who Swift · Issue 295 — Article · Topics: AI Development · Testing
  **Published:** `2026-12-02T21:30:41.804Z`
  **NeKI brief:** Uses a stale account refresh to show how plausible abstractions can hide which operation owns state. Offers practices for preserving understanding during review of AI-generated changes.
- [+41%, And Most Of My Tests Lost](https://sebastianroehl.substack.com/p/41-and-most-of-my-tests-lost) — SwiftLee Weekly · Issue 352 — Article · Topics: Testing
  **Published:** `2026-12-01T15:07:17.000Z`
  **NeKI brief:** Reviews unsuccessful price, product-page, and ad experiments alongside rising revenue for HabitKit. Describes what still changed in the app and how a monthly review helps track the experiments separately from overall growth.
- [we're now using 79x fewer tokens than Xcode MCP for Simulator navigation](https://www.rocketsim.app/blog/testing-ai-agents-ios-simulator) — SwiftLee Weekly · Issue 352 — Tutorial · Topics: Accessibility · AI Development · Testing
  **Published:** `2026-12-01T15:07:17.000Z`
  **NeKI brief:** Benchmarks agent-driven Simulator interactions against a deterministic test app. Uses repeated labels, sparse accessibility data, and visually ambiguous screens to separate tool limitations from inconsistent model decisions.
- [xcmutate: diff-driven mutation testing for Swift](https://github.com/RyoHirota68/xcmutate) — iOS Dev Weekly · Issue 778 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `27th November 2026`
  **NeKI brief:** Runs tests after modifying candidate expressions in changed Swift code and reports surviving mutations. Examples illustrate how a passing line-coverage check can miss a boundary-value assertion.
- [I built a mutation testing tool for Swift to check whether AI-written tests actually test anything](https://forums.swift.org/t/i-built-a-mutation-testing-tool-for-swift-to-check-whether-ai-written-tests-actually-test-anything/91043) — iOS Dev Weekly · Issue 778 — Article · Topics: AI Development · Swift · Testing
  **Published:** `27th November 2026`
  **NeKI brief:** Introduces xcmutate, which changes source expressions and reruns tests to see whether they detect the behavioral change. The discussion covers screening changed code and sharing work across CI jobs.
- [DeskFleet](https://www.deskfleet.org/) — iOS Dev Tools · iOS Dev Tools: App Store Preview Video Checker, PriceCopilot, AppScreen, Codex Desk — Article · Topics: Testing
  **Published:** `2026-11-26T17:30:35.647Z`
  **NeKI brief:** Presents a shared interface for seeing and collaborating on agent work across a team's machines. Its sample workflow shows an agent acting on an assigned test device and a team member reviewing progress.
- [WhipDesk](https://whipdesk.com/) — iOS Dev Tools · iOS Dev Tools: App Store Preview Video Checker, PriceCopilot, AppScreen, Codex Desk — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-11-26T17:30:35.647Z`
  **NeKI brief:** Describes self-hosted browser access to local development machines, with support for terminal and desktop agent sessions. The comparison outlines supported agent and machine-access workflows.
- [KeepMacAwake](https://keepmacawake.com/) — iOS Dev Tools · iOS Dev Tools: App Store Preview Video Checker, PriceCopilot, AppScreen, Codex Desk — Article · Topics: AI Development · macOS & AppKit · Testing
  **Published:** `2026-11-26T17:30:35.647Z`
  **NeKI brief:** Controls a timed MacBook wake session for tasks such as builds and exports. The public FAQ explains the supported conditions and distinguishes keeping the computer awake from remote control of the coding agent.
- [Working With AGENTS.md: What I Learned](https://azamsharp.com/2026/11/12/working-with-agents-md-what-i-learned.html) — Those Who Swift · Issue 294 — Article · Topics: Cross-Platform & Web · Testing · Xcode
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Experiments with repository instructions for Codex in Xcode. Observes how the agent applies conventions when AGENTS.md changes during a conversation.
- [Native 128-Bit Decimal Floating-Point Arithmetic](https://forums.swift.org/t/native-128-bit-decimal-floating-point-arithmetic/90827) — Those Who Swift · Issue 294 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Introduces DecimalAnnex, a native Swift implementation of IEEE 754 decimal128 arithmetic. The author compares storage, special values, precision, and performance with other decimal libraries.
- [How We Rebuilt the Shopify App in 12 Weeks](https://shopify.engineering/shopify-app-rebuild) — Those Who Swift · Issue 294 — Article · Topics: Cross-Platform & Web · Swift · Testing
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Describes Shopify’s migration from React Native to Swift and Kotlin and the review, simulator, and test workflows used to validate agent-generated code across a large app.
- [Migrating 10,000 tests from XCTest to Swift Testing](https://engineering.depop.com/from-xctest-to-swift-testing-migrating-10-000-unit-tests-at-depop-4bc0b438eb12) — iOS CI Newsletter · Issue 98 — Article · Topics: AI Development · Swift · Testing
  **Published:** `2026-11-25T00:00:00.000Z`
  **NeKI brief:** Describes Depop's migration of roughly 10,000 unit tests using a syntax-based converter and portable assertions. Covers in-process parallelism, data races, and the CI failures the team saw during rollout.
- [Make Shared Test Helpers Fail In XCTest And Swift Testing](https://www.theswift.dev/posts/make-shared-test-helpers-fail-in-xctest-and-swift-testing) — SwiftLee Weekly · Issue 351 — Article · Topics: Swift · Testing
  **Published:** `2026-11-24T15:09:34.000Z`
  **NeKI brief:** Builds a migration fixture for shared XCTest and Swift Testing assertions. Shows how the Swift 6.4 test interoperation setting changes failure reporting and how to verify that both frameworks point to the caller.
- [How an Animation Gets to the Screen](https://l.fatbobman.com/w0163-02) — Fatbobman’s Swift Weekly · Issue 163 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-11-23T12:03:58.692Z`
  **NeKI brief:** Traces animation work from app code through the Apple rendering stack. Compares UIKit, AppKit, and SwiftUI, relating the framework contracts to recordings and measurements from three platforms.
- [Syncnext: Real-Time Video Frame Interpolation on Apple TV](https://l.fatbobman.com/w0163-03) — Fatbobman’s Swift Weekly · Issue 163 — Article · Topics: Graphics, Media & Games · Performance · Testing
  **Published:** `2026-11-23T12:03:58.692Z`
  **NeKI brief:** Tests real-time video interpolation approaches on physical Apple TV hardware. Compares format and device constraints, optical-flow quality, and frame-time evidence for representative content.
- [I gave Claude a Mac mini…](https://l.fatbobman.com/w0163-06) — Fatbobman’s Swift Weekly · Issue 163 — Article · Topics: Testing
  **Published:** `2026-11-23T12:03:58.692Z`
  **NeKI brief:** Describes separating local iOS coding from remote simulator work on another Mac. Discusses how queueing, selective test runs, and headless tool access affected the author’s workflow.
- [Preview: Embedded Swift support in Swift Testing](https://forums.swift.org/t/preview-embedded-swift-support-in-swift-testing/90281) — Those Who Swift · Issue 293 — Article · Topics: Graphics, Media & Games · Swift · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Demonstrates experimental Embedded Swift support in Swift Testing on WASI and several hardware targets. The preview describes limitations around parallel tests, tests in type extensions and the values that failure messages can display.
- [96% line coverage, and three questions it can’t answer](https://silentspice.substack.com/p/96-percent-line-coverage-three-questions) — Those Who Swift · Issue 293 — Article · Topics: Swift · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Audits a heavily covered Swift parser and finds a test that executes code while swallowing errors and asserting nothing. Looks for expected values independently derived from a reference implementation or specification, and suggests reviewing what each test actually promises.
- [Script the steps of manual QA, not the verdict](https://en.kou-works.jp/blog/scripted-manual-qa-simulator) — Those Who Swift · Issue 293 — Article · Topics: Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Automates release-review setup with a separate XCUITest scheme, controlling Simulator settings and saving screenshots at specific checkpoints. Keeps visual judgment with the reviewer and retains real-device checks for media and iCloud behavior.
- [A Better Kokoro Voice for iPhone: 5, 10, and 15 Second Core ML Exports](https://adamwulf.me/2026/11/kokoro-coreml-masked-export) — Those Who Swift · Issue 293 — Article · Topics: Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Compares short Core ML windows for Kokoro text-to-speech on iPhone, with listening tests for timing, artifacts and short replies. Explains token masking, inference chunking, and a Float16 compatibility change for Intel Macs.
- [Hurry Up And Wait](https://benscheirman.com/2026/11/hurry-up-and-wait) — Those Who Swift · Issue 293 — Article · Topics: AI Development · Concurrency · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Questions productivity claims for AI software factories by following work through scope agreement, validation, deployment and operational feedback. Argues that faster coding can move queues downstream and that delivery improves by addressing the current bottleneck.
- [I gave Claude a Mac mini...](https://www.natashatherobot.com/p/claude-mac-mini) — Those Who Swift · Issue 293 — Article · Topics: Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Describes moving agent-driven Simulator runs to a rented Mac mini, then adding a queue when parallel Simulators saturated the host. Also records headless build tools and changes to reduce avoidable work in the author’s own test loop.
- [Blacksmith Testbox for iOS development](https://rizwan.dev/blog/2026-11-14_blacksmith-testbox-for-ios) — Those Who Swift · Issue 293 — Article · Topics: Dependency Injection · Developer Tools · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Exercises an iOS build and localized Simulator screenshot sweep on a persistent cloud GitHub Actions runner. Explains the use of repository setup and dependencies, a failed initial macOS configuration, and the trade-offs of shell access without Xcode’s visual tools.
- [#file vs #filePath in Swift Tests - Cleaner, Cacheable Builds](https://www.sagarunagar.com/blog/swift-file-vs-filepath-tests) — Those Who Swift · Issue 293 — Article · Topics: Swift · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Shows how absolute #filePath strings can make test artifacts depend on the checkout location. Uses #fileID for source labels and distinguishes fixture code that genuinely needs a file path or a bundled resource.
- [How we rebuilt the Shopify app in 12 weeks](https://l.fatbobman.com/w0162-01) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: Cross-Platform & Web · Swift · Testing
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Describes Shopify’s migration from React Native to Swift and Kotlin and the review, simulator, and test workflows used to validate agent-generated code across a large app.
- [What is GlassEffectContainer in SwiftUI and how to use it](https://l.fatbobman.com/w0162-04) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: Liquid Glass · Swift · SwiftUI
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Demonstrates grouping custom Liquid Glass shapes with GlassEffectContainer. Compares proximity blending, explicit glassEffectUnion grouping, and matched-geometry or materialize transitions, with tested spacing observations scoped to iOS 27.
- [Yardlet: A Native Multi-Agent Workspace Built with Swift](https://l.fatbobman.com/w0162-07) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: Personal Essays · Swift · SwiftUI
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Documents a native Mac workspace for running multiple coding-agent CLIs side by side while leaving the underlying agent loops and settings in place. The project publishes its own test conditions for memory consumption.
- [Heimdall: Managing App Store Connect Safely with AI Agents](https://l.fatbobman.com/w0162-08) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: AI Development · App Distribution & Store Operations · Developer Career & Practice
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Documents an App Store Connect and App Store Server API integration arranged by functional profiles. Describes read-only operation, write confirmation, and audit history for authorized account administration.
- [Apple Intelligence Group Lab 11/5/26 — Q&A](https://antongubarenko.substack.com/p/apple-intelligence-group-lab-11526) — Create with Swift · Issue 127 — Article · Topics: AI Development · Developer Community & Business · Testing
  **Published:** `2026-11-13T19:00:00.000Z`
  **NeKI brief:** Community notes from Apple’s group lab summarize tool-intent opt-in, choosing among exposed actions, background execution, and testing. Includes questions on skill composition, privacy, and Foundation Models.
- [iPhone Duo Group Lab 10/15/26 — Q&A](https://antongubarenko.substack.com/p/iphone-duo-group-lab-101526-q-and) — Create with Swift · Issue 127 — Article · Topics: Testing
  **Published:** `2026-11-13T19:00:00.000Z`
  **NeKI brief:** Summarizes an iPhone Duo Group Lab with questions on vertical bars, scrolling, reserved regions, right-to-left layouts, and where arrangement views help.
- [Image Attachments](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0014-image-attachments-in-swift-testing-apple-platforms.md) — iOS Dev Weekly · Issue 776 — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `13th November 2026`
  **NeKI brief:** The implemented Swift Testing proposal describes attaching images to test results on Apple platforms, with report integration and examples of supported attachment inputs.
- [Poses](https://github.com/naftaly/poses) — iOS Dev Tools · iOS Dev Tools: Poses, AppDrift, App Discovery Radar, Screenshot Size Validator — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2026-11-12T17:31:04.286Z`
  **NeKI brief:** Documents a test helper that sets named hinge poses in an iPhone Duo simulator. Includes its Xcode runtime requirements, a simulator self-test and a distinction between the helper and an Apple-supported automation interface.
- [Offstage Cloud](https://offstage.cloud/) — iOS Dev Tools · iOS Dev Tools: Poses, AppDrift, App Discovery Radar, Screenshot Size Validator — Article · Topics: AI Development · Security & Privacy · Testing
  **Published:** `2026-11-12T17:31:04.286Z`
  **NeKI brief:** Describes agent-initiated builds and simulator interactions on hosted Macs. Its examples include replaying a remote test run to see what happened in the simulated app.
- [Release Testing with Agents](https://kean.blog/post/release-testing-with-agents) — Those Who Swift · Issue 292 — Article · Topics: Accessibility · AI Development · Testing
  **Published:** `2026-11-11T21:30:49.723Z`
  **NeKI brief:** Turns a Pocket Casts release checklist into Simulator scenarios that agents run across accessibility, locale and appearance settings. Compares visual investigation with conventional regression tests and describes human triage before filing issues.
- [Being a meat proxy for AI should be grounds for getting people fired](https://swiftrocks.com/being-a-meat-proxy-for-ai-should-be-grounds-for-getting-people-fired) — Those Who Swift · Issue 292 — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-11-11T21:30:49.723Z`
  **NeKI brief:** Argues that delegating implementation or review to an agent still leaves its human owner responsible for verifying claims and understanding the change. Describes the review burden when untested answers are passed through as completed work.
- [Reflex: an architecture for building mobile apps with agents](https://go.peterfriese.dev/ai-shopify-reflex-architecture?s=web&t=ext) — Not only Swift · Issue 110 — Article · Topics: AI Development · Architecture · Objective-C & Cocoa
  **Published:** `2026-11-10`
  **NeKI brief:** Describes Shopify’s use of a shared behavior suite to validate native app logic across iOS and Android without requiring an emulator for each test.
- [whenwords](https://go.peterfriese.dev/github-issue-110?s=web&t=ext) — Not only Swift · Issue 110 — Article · Topics: AI Development · Foundation & Data Formats · Testing
  **Published:** `2026-11-10`
  **NeKI brief:** Specifies relative time formatting and duration parsing with a language-independent behavior spec and YAML test cases. The repository illustrates how an agent can implement a shared interface in a project’s own language.
- [State-of-the-art code reviews for less than $2](https://go.peterfriese.dev/ai-doist-code-reviews-under-2-dollars?s=web&t=ext) — Not only Swift · Issue 110 — Article · Topics: AI Development · Code Quality · Testing
  **Published:** `2026-11-10`
  **NeKI brief:** Describes testing and operating automated code review at Todoist, including its shared evaluation harness, deployment options, and reported cost trade-offs.
- [SwiftData rollback after a failed save](https://l.fatbobman.com/w0161-03) — Fatbobman’s Swift Weekly · Issue 161 — Article · Topics: Dependency Injection · Swift · SwiftData
  **Published:** `2026-11-09T12:04:05.430Z`
  **NeKI brief:** Centralizes SwiftData failed-save rollback so pending edits cannot leak into a later save. Explains the shared-context trade-off, processPendingChanges before rollback in injected failures, and task-local failure flags that isolate parallel tests.
- [MockMini: A Minimalist Network Proxy Core Built with C and Swift](https://l.fatbobman.com/w0161-09) — Fatbobman’s Swift Weekly · Issue 161 — Article · Topics: Developer Tools · Swift · Testing
  **Published:** `2026-11-09T12:04:05.430Z`
  **NeKI brief:** Documents a small C and Swift network-proxy core and the boundary of its supported transports. The project describes its packet processing, sanitizer checks, and fuzz testing.
- [🚀 Helm 2.4 is here!](https://helm-app.com/changelog/helm-2-4) — iOS CI Newsletter · Issue 97 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `2026-11-08T00:00:00.000Z`
  **NeKI brief:** Summarizes changes to Helm's App Store Connect workflow including variant testing, custom product pages, release controls, and support for team roles.
- [Xcode Code Snippets - Automate Boilerplate with Placeholders](https://www.sagarunagar.com/blog/xcode-code-snippets-boilerplate?ref=createwithswift.com) — Create with Swift · Issue 126 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2026-11-06T17:00:00.000Z`
  **NeKI brief:** Builds reusable Xcode snippets with editable placeholders and completion shortcuts. Explains how to select a scope and track useful snippets with the team.
- [timestamped Q&A summary](https://antongubarenko.substack.com/p/apple-intelligence-group-lab-11426) — iOS Dev Weekly · Issue 775 — Article · Topics: AI Development · App Intents & System Surfaces · Testing
  **Published:** `6th November 2026`
  **NeKI brief:** Summarizes developer questions from the November Apple Intelligence Group Lab with time references for App Intents, tool availability, error handling, testing, and localization.
- [Push Notification Tester](https://bestlatestapps.com/tools/push-notification-tester) — iOS Dev Tools · iOS Dev Tools: Push Notification Tester, Rejection Decoder, simulator-use — Article · Topics: App Services & Extensions · Testing
  **Published:** `2026-11-05T19:19:04.493Z`
  **NeKI brief:** Builds and validates APNs payloads in the browser, including optional notification-extension and background fields. The tool separates inspecting payloads from sending a real notification using a supplied key.
- [What my UI tests could not hear](https://silentspice.substack.com/p/what-my-ui-tests-could-not-hear) — Those Who Swift · Issue 291 — Article · Topics: Testing
  **Published:** `2026-11-04T21:56:06.117Z`
  **NeKI brief:** Traces an iPhone playback failure that did not affect UI tests because automated coverage deliberately substituted fake audio players. Explains why the signed-build smoke check listens for the real output while retaining the faster fake-backed tests.
- [Why Your App Looks Right but Feels Wrong](https://livsycode.com/best-practices/why-your-app-looks-right-but-feels-wrong) — Those Who Swift · Issue 291 — Article · Topics: Personal Essays · Testing
  **Published:** `2026-11-04T21:56:06.117Z`
  **NeKI brief:** Explains why visual agreement with a mockup leaves questions about transitions, navigation and changing content unanswered. Shows how conventional platform behavior and testing the running interface can guide reusable components across layouts.
- [Touch on Mac for Developers: 36 Points, Recognizers, Sidecar](https://blakecrosley.com/blog/touch-on-mac-for-developers) — Those Who Swift · Issue 291 — Article · Topics: Testing
  **Published:** `2026-11-04T21:56:06.117Z`
  **NeKI brief:** Synthesizes Apple’s touch guidance for macOS, with AppKit recognizers, minimum target sizes, hover alternatives and Sidecar testing. Separates behavior observed in inspected SDKs from capabilities still described in preview material.
- [SwiftData rollback after a failed save](https://roland.leth.ro/blog/tech/swiftdata-rollback-after-a-failed-save) — SwiftLee Weekly · Issue 348 — Article · Topics: Persistence & Synchronisation · SwiftData · Testing
  **Published:** `2026-11-03T15:05:23.000Z`
  **NeKI brief:** Centralizes SwiftData failed-save rollback so pending edits cannot leak into a later save. Explains the shared-context trade-off, processPendingChanges before rollback in injected failures, and task-local failure flags that isolate parallel tests.
- [Bring Receipts](https://kean.blog/post/pr-reviews-are-for-humans) — SwiftLee Weekly · Issue 348 — Article · Topics: AI Development · Code Quality · Developer Career & Practice · Testing
  **Published:** `2026-11-03T15:05:23.000Z`
  **NeKI brief:** Moves agent code review and evidence gathering before opening a pull request. Describes reproduced failures, before-and-after artifacts, independent integration review, and risk tiers that increase human scrutiny for critical areas while preserving merge responsibility.
- [Run Multiple Claude Code Agents on the Same Xcode Project](https://l.fatbobman.com/w0160-7) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: AI Development · Developer Tools · Testing · Xcode
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Demonstrates parallel coding agents silently overwriting each other’s app on a shared simulator despite separate worktrees. Uses stamped build numbers to expose the collision, then isolates simulator UDIDs and DerivedData per session.
- [Pocket Casts on iPhone Duo](https://kean.blog/post/pocket-casts-iphone-duo) — iOS Dev Weekly · Issue 774 — Article · Topics: AI Development · Product Design · SwiftUI · Testing · UIKit
  **Published:** `30th October 2026`
  **NeKI brief:** Explains Pocket Casts’ adaptation to horizontal safe areas and wider player layouts. Describes agent-driven screenshot sweeps, independent finding review, and acceptance-scenario regression runs, including simulator coverage gaps and nondeterministic testing costs.
- [NoMac](https://nomac.app/) — iOS Dev Tools · iOS Dev Tools: Simulator Broker, SwiftPieces, Appstead — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `2026-10-29T17:30:48.266Z`
  **NeKI brief:** Offers an agent-oriented cloud pipeline that creates signed iOS builds, installs them on a phone, sends them to TestFlight, and submits to the App Store. Its model avoids local Xcode and certificate handling.
- [Your On-Device AI Doesn't Crash in Minute One. It Crashes at Minute Sixty](https://sairamkotha.hashnode.dev/your-on-device-ai-doesn-t-crash-in-minute-one-it-crashes-at-minute-sixty) — Those Who Swift · Issue 290 — Article · Topics: AI Development · Performance · Testing
  **Published:** `2026-10-28T21:31:01.553Z`
  **NeKI brief:** Connects growing on-device model state to jetsam diagnostics and bounded conversation budgets. Distinguishes measured memory evidence from unverified Foundation Models assumptions, and proposes sustained-device testing instead of extrapolating server KV-cache measurements.
- [Pocket Casts on iPhone Duo](https://go.peterfriese.dev/swiftui-pocket-casts-on-iphone-duo?s=web&t=ext) — Not only Swift · Issue 108 — Article · Topics: AI Development · Product Design · SwiftUI · Testing · UIKit
  **Published:** `2026-10-28`
  **NeKI brief:** Explains Pocket Casts’ adaptation to horizontal safe areas and wider player layouts. Describes agent-driven screenshot sweeps, independent finding review, and acceptance-scenario regression runs, including simulator coverage gaps and nondeterministic testing costs.
- [SimRun: Run iOS Apps in Independent Mac Windows](https://l.fatbobman.com/w0159-09) — Fatbobman’s Swift Weekly · Issue 159 — Article · Topics: Developer Tools · macOS & AppKit · Testing · Xcode
  **Published:** `2026-10-26T12:04:07.007Z`
  **NeKI brief:** Runs existing iOS Simulator builds in standalone Mac windows and exposes profiles, scripting, and inspection tools. The repository documents an experimental runtime requiring disabled SIP, with unsandboxed apps and behavior that differs from device testing.
- [Zeptap](https://zeptap.com/) — iOS Dev Tools · iOS Dev Tools: PaletteWright, Applore, Sukuji — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-10-22T16:30:46.744Z`
  **NeKI brief:** Describes controlling a physical iPhone through USB screen capture and Bluetooth AssistiveTouch input exposed over local MCP. Explains setup and data flow, useful when comparing device automation that avoids installing a signed helper app on the phone.
- [Using JEV to help a human decide](https://go.peterfriese.dev/ai-using-jev-to-help-a-human-decide?s=web&t=ext) — Not only Swift · Issue 107 — Article · Topics: AI Development · CI/CD & Automation · Testing
  **Published:** `2026-10-22`
  **NeKI brief:** Uses deterministic code to gather CI evidence, a small classifier to rank four failure causes, and a human to choose the action. Confidence changes advisory wording while model output cannot trigger merges or branch updates.
- [The boss fight, part 1: a known issue, not a skipped test](https://silentspice.substack.com/p/the-boss-fight-part-1-a-known-issue) — Those Who Swift · Issue 289 — Article · Topics: Code Quality · Testing
  **Published:** `2026-10-21T21:27:18.079Z`
  **NeKI brief:** Shows how a narrowly scoped withKnownIssue wrapper keeps an acceptance test running while documenting one known defect. A reconstructed run demonstrates the unexpected-pass failure that signals the wrapper should be removed.
- [Pragmatic Testing for Agents](https://sergdort.github.io/pragmatic-testing-for-agents) — Those Who Swift · Issue 289 — Article · Topics: AI Development · Code Quality · Testing
  **Published:** `2026-10-21T21:27:18.079Z`
  **NeKI brief:** Prunes agent-written tests using behavior contracts, independent expected values, and refactor resilience. Per-function coverage exposes a lost narration path that a small mutation sample missed, motivating targeted replacement tests.
- [Claude Code for iOS development](https://roland.leth.ro/blog/tech/claude-code-for-ios-development) — Those Who Swift · Issue 289 — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-10-21T21:27:18.079Z`
  **NeKI brief:** Introduces an iOS-specific Claude Code series covering simulator failures, tests with independent expectations, and generated App Store media. The author separates agent reports from observable results across three personal apps.
- [iOS 27: App Intents TestingModern testing of IntentsAnton’s SubstackAnton Gubarenko](https://antongubarenko.substack.com/p/ios-27-app-intents-testing) — iOS Code Review · Issue 92 — Article · Topics: App Intents & System Surfaces · Testing
  **Published:** `2026-10-20T17:12:00.000Z`
  **NeKI brief:** Tests App Intents through a live app's registered definitions in a UI Testing target, rather than directly calling perform(). Covers stable entity references, query results, chained intents, and debug-only setup intents without automating Shortcuts screens.
- [find SwiftUI views in unit tests](https://qualitycoding.org/find-swiftui-views-unit-tests?ref=ioscodereview.com) — iOS Code Review · Issue 92 — Article · Topics: SwiftUI · Testing
  **Published:** `2026-10-20T17:12:00.000Z`
  **NeKI brief:** Finds SwiftUI subviews with ViewInspector accessibility-identifier searches instead of hierarchy positions or visible text. Wraps those searches in domain-named helpers so layout, label, and subview refactors do not unnecessarily invalidate behavior tests.
- [iOS 27: App Intents Testing](https://l.fatbobman.com/w0158-01) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: App Intents & System Surfaces · Testing
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Tests App Intents through a live app's registered definitions in a UI Testing target, rather than directly calling perform(). Covers stable entity references, query results, chained intents, and debug-only setup intents without automating Shortcuts screens.
- [Comparing On-Device and Private Cloud Compute Summaries](https://l.fatbobman.com/w0158-05) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: AI Development · Testing
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Compares trimmed on-device summaries with full-text Private Cloud Compute using fixed baselines, sentence checks, and pairwise model judging. A short-issue control separates model preference from benefits attributed to preserving late conclusions.
- [Decompose Run-On Tests (In Swift Testing)](https://jaimzuber.com/testing/decompose-run-on-tests.html) — Those Who Swift · Issue 288 — Article · Topics: Code Quality · Testing
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Decomposes a long playlist test into independently named behavior checks, removing irrelevant setup and earlier assertions. Explains why coverage belongs to the green suite as a whole rather than repeated claims inside every test.
- [Comparing On-Device and Private Cloud Compute Summaries](https://www.ioscoffeebreak.com/issue/issue79) — Those Who Swift · Issue 288 — Article · Topics: AI Development · Testing
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Compares trimmed on-device summaries with full-text Private Cloud Compute using fixed baselines, sentence checks, and pairwise model judging. A short-issue control separates model preference from benefits attributed to preserving late conclusions.
- [Testing Async Code in Swift: Stop Using Task.yield() in Your Tests](https://www.nsvasilev.com/posts/testing-swift-tasks-with-itaskfactory) — Those Who Swift · Issue 288 — Article · Topics: Concurrency · Dependency Injection · Testing
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Injects an ITaskFactory so tests can await unstructured tasks started by synchronous lifecycle APIs. Explains why yield and callback expectations can race, and limits the approach to work whose completion the factory can observe.
- [Why your fastlane snapshot screenshots are all in English(and how to check every language)](https://l.fatbobman.com/w0157-05) — Fatbobman’s Swift Weekly · Issue 157 — Article · Topics: App Distribution & Store Operations · Localization · Testing
  **Published:** `2026-10-12T12:01:33.317Z`
  **NeKI brief:** Diagnoses English-only fastlane screenshots through helper ordering, launch context, missing translations, simulator language, and persisted app settings. Describes OCR checks against the built app’s strings, including unsupported-script and unverified-image limitations.
- [SimAgentation: Annotate the iOS Simulator in Your Browser and Hand the Work to AI](https://l.fatbobman.com/w0157-09) — Fatbobman’s Swift Weekly · Issue 157 — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-10-12T12:01:33.317Z`
  **NeKI brief:** Connects browser annotations on a simulator to coding agents using accessibility elements, screenshots, and MCP tools. An optional SDK adds source locations; private Xcode frameworks and inaccessible custom drawing define important integration limits.
- [InnoFlow](https://github.com/InnoSquadCorp/InnoFlow) — SwiftUI Weekly · SwiftUI Weekly - Issue #242 — Source repository · Topics: Architecture · Composable Architecture · Concurrency · Testing
  **Published:** `2026-10-12T10:37:23.167Z`
  **NeKI brief:** Documents a reducer-based Swift framework with optional macros, SwiftUI bindings, scoped effect lifetimes, and exhaustive TestStore assertions. Separates domain-state ownership from navigation and dependencies, and explains cooperative cancellation and bounded orchestration limits.
- [Ship the Fallback First](https://appforce1.net/blog/ship-the-fallback-first) — iOS Dev Weekly · Issue 771 — Article · Topics: AI Development · SwiftUI · Testing
  **Published:** `9th October 2026`
  **NeKI brief:** Builds a note editor whose saving workflow survives unavailable Foundation Models, unsupported locales, and generation failures. Adds optional structured title/tag suggestions, token-budget checks, user confirmation, and sample-based Evaluations metrics before judging instruction changes.
- [OpenDeviceHub and SimParcel](https://github.com/Mastersam07/OpenDeviceHub) — iOS Dev Weekly · Issue 771 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `9th October 2026`
  **NeKI brief:** Documents an alternative iOS Simulator window manager with per-device windows, familiar shortcuts, scaling, drag-and-drop, and an automation CLI. Explains coexistence with Xcode Device Hub and discloses accessibility, platform, and private-framework limitations.
- [SimParcel](https://github.com/vadimkatenin/SimParcel) — iOS Dev Weekly · Issue 771 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `9th October 2026`
  **NeKI brief:** Restores drag-and-drop imports into iOS simulators through a macOS app wrapping simctl. Covers media, Live Photos, contacts, app builds, push payloads, links, and Files imports, with multi-device delivery, retry queues, and Canvas-device constraints.
- [Baguette](https://github.com/tddworks/baguette) — iOS Dev Weekly · Issue 771 — Source repository · Topics: Developer Tools · Testing
  **Published:** `9th October 2026`
  **NeKI brief:** Provides headless Apple Simulator control with streaming, 3D models, touch and multi-finger input, and multi-device operation. Review host permissions and protocol stability before using it in automated test infrastructure.
- [Automating accessibility audits for SwiftUI apps with XCTest](https://l.fatbobman.com/w0156-05) — Fatbobman’s Swift Weekly · Issue 156 — Article · Topics: Accessibility · Testing
  **Published:** `2026-10-05T12:03:46.706Z`
  **NeKI brief:** Adds XCTest accessibility audits to a SwiftUI UI test to catch missing descriptions, contrast problems, and clipped text. Useful for establishing automated coverage while still checking interactions that require manual assistive-technology testing.
- [Argent: Let AI Coding Assistants Participate in App Runtime and Verification](https://l.fatbobman.com/w0156-09) — Fatbobman’s Swift Weekly · Issue 156 — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-10-05T12:03:46.706Z`
  **NeKI brief:** Provides agent-driven simulator and device interaction, deterministic replay, visual comparisons, runtime inspection, and native profiling. The repository describes platform coverage and identifies opt-out telemetry and proprietary helper binaries alongside Apache-licensed source.
- [Stop Sleeping: Deterministic Tests for Concurrent Swift Code](https://raska.io/blog/testing-concurrent-code) — Those Who Swift · Issue 286 — Article · Topics: Swift · Testing
  **Published:** `2026-09-30T20:30:56.651Z`
  **NeKI brief:** Builds deterministic tests for concurrent Swift code with spies that coordinate success, failure, timeout, and cancellation paths. Useful when sleep-based timing makes an asynchronous test suite flaky.
- [McKinley: The SF Symbols Editor Apple Never Built](https://amerpie.lol/2026/09/08/mckinley-the-sf-symbols-editor.html) — Those Who Swift · Issue 286 — Article · Topics: Cross-Platform & Web · Graphics, Media & Games · Testing
  **Published:** `2026-09-30T20:30:56.651Z`
  **NeKI brief:** Tests McKinley as a Mac editor for custom SF Symbols weights, scales, and export rules, noting both strengths and rough edges. Useful when evaluating symbol-authoring tools through an independent hands-on account.
- [iPhone Duo Group Lab - Q&A](https://antongubarenko.substack.com/p/iphone-duo-group-lab-q-and-a) — iOS Code Review · Issue 89 — Article · Topics: Accessibility · Testing
  **Published:** `2026-09-30T17:47:06.000Z`
  **NeKI brief:** Organizes Apple engineers' iPhone Duo group-lab answers by practical questions about layout, fold poses, vertical controls, windows, accessibility, and testing. Useful for locating edge cases to verify in the current SDK.
- [iPhone Duo Group Lab 2 - Q&A](https://antongubarenko.substack.com/p/iphone-duo-group-lab-2-q-and-a) — iOS Code Review · Issue 89 — Article · Topics: Accessibility · Testing
  **Published:** `2026-09-30T17:47:06.000Z`
  **NeKI brief:** Continues the iPhone Duo group-lab Q&A with further questions on adaptive layout, system components, camera regions, and tooling. Useful for planning focused device-pose checks after the initial overview.
- [⏱️ Measure the build you ship](https://en.kou-works.jp/blog/debug-build-performance-trap) — iOS CI Newsletter · Issue 94 — Article · Topics: Developer Tools · Graphics, Media & Games · Performance
  **Published:** `2026-09-30T00:00:00.000Z`
  **NeKI brief:** Compares a camera app's slow Vision processing under Xcode's Debug configuration with smooth TestFlight behavior. Useful for distinguishing debugger overhead from release performance before optimizing a frame pipeline.
- [tried](https://github.com/Alex-Ozun/swift-effect) — iOS Dev Weekly · Issue 769 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `25th September 2026`
  **NeKI brief:** Swift Effect models I/O and other side effects behind effect handlers so behavior can be replaced in tests without restructuring the whole app. Useful for evaluating explicit effect control in concurrent code.
- [hinge](https://github.com/artemnovichkov/hinge?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Hinge sets an iPhone Duo simulator fold angle from the command line by compiling and caching a small helper. Useful for scripted pose checks when Device Hub's manual slider is insufficient.
- [Michael Tsai - Blog - Jumping to 27.2Jumping to 27.2Michael J. Tsai](https://mjtsai.com/blog/2026/09/17/jumping-to-27-2?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article · Topics: Testing · Xcode
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Explains Apple's unusual iOS 27.2 beta numbering alongside the iPhone Duo's 27.1 release path. Useful as dated release context when interpreting SDK and TestFlight compatibility during the transition.
- [Compressing images and PDFs from the Finder context menu](https://danielsaidi.com/blog/2026/09/15/using-automator-workflows-to-compress-images-and-pdfs) — Those Who Swift · Issue 285 — Article · Topics: Testing
  **Published:** `2026-09-23T21:06:47.068Z`
  **NeKI brief:** Creates Finder Quick Actions for compressing images and PDFs locally through Automator. Useful for replacing repeated web uploads with a one-click file workflow while retaining control over the output.
- [XCRunway](https://xcrunway.app/) — iOS Dev Tools · iOS Dev Tools: fullcoverage, XCRunway, Spek — Article · Topics: Testing · Xcode
  **Published:** `2026-09-18T06:41:54.696Z`
  **NeKI brief:** Provides a native Xcode Cloud client for iPhone, iPad, and Mac that can start workflows, monitor progress, inspect tests and logs, and download artifacts while keeping API credentials in Keychain.
- [Sagar Unagar](https://l.fatbobman.com/w0153-09) — Fatbobman’s Swift Weekly · Issue 153 — Article · Topics: Testing
  **Published:** `2026-09-14T12:04:34.663Z`
  **NeKI brief:** Condenses Apple's iPhone Duo design guidance into size-class adaptation, side-mounted system bars, fold displacement, safe areas, and split or overlay arrangement containers.
- [Headless Xcode: From Prompt to Simulator with MCP](https://artemnovichkov.com/blog/headless-xcode-from-prompt-to-simulator-with-mcp?ref=createwithswift.com) — Create with Swift · Issue 119 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-09-11T16:00:59.000Z`
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [macOS Tahoe silently sabotaged the login keychain](https://lapcatsoftware.com/articles/2026/9/4.html) — iOS Dev Weekly · Issue 767 — Article · Topics: Cross-Platform & Web · Persistence & Synchronisation · Security & Privacy
  **Published:** `11th September 2026`
  **NeKI brief:** Investigates macOS Tahoe and Golden Gate login-keychain encryption tied to the Secure Enclave, showing why copied keychain files cannot be unlocked on another Mac and what that means for backup assumptions.
- [What's New in Swift: August 2026 Edition](https://www.swift.org/blog/whats-new-in-swift-august-2026) — Those Who Swift · Issue 283 — Article · Topics: Swift · Testing
  **Published:** `2026-09-09T20:05:48.711Z`
  **NeKI brief:** Rounds up August 2026 Swift work across web and Windows support, Embedded Swift, package registries, testing proposals, and ownership-oriented language changes. Use the digest to locate primary project discussions and proposals.
- [Connecting two iOS simulators over BLE](https://l.fatbobman.com/w0152-05) — Fatbobman’s Swift Weekly · Issue 152 — Article · Topics: Swift · Testing
  **Published:** `2026-09-07T12:03:43.098Z`
  **NeKI brief:** Works around the Simulator's missing CoreBluetooth transport by connecting two simulated apps through host-side BLESwift support. Evaluate how the test path differs from real radios, permissions, restoration, and timing.
- [BLESwift 2.0](https://github.com/kylebrowning/BLESwift) — Fatbobman’s Swift Weekly · Issue 152 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2026-09-07T12:03:43.098Z`
  **NeKI brief:** Provides Swift 6.2 async and actor-isolated CoreBluetooth APIs, AsyncSequence scanning, typed GATT operations, multicast notifications, background restoration, and Simulator transport. Check supported Apple platforms and real-device parity before adoption.
- [Naseem](https://ayman3000.github.io/naseem-app) — iOS Dev Tools · iOS Dev Tools: Baguette, SwiftMocking, Toplify — Article · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-09-03T17:14:44.570Z`
  **NeKI brief:** Presents a native macOS agent that can use local or hosted models to run commands, edit files, automate apps, and drive Simulator behind approval gates. Review its permission and secret boundaries first.
- [Building A Reusable HTTP Client In Swift With async/await](https://azamsharp.com/2026/08/29/building-a-reusable-http-client-in-swift.html) — Those Who Swift · Issue 282 — Article · Topics: Concurrency · Networking · Swift
  **Published:** `2026-09-02T21:05:28.721Z`
  **NeKI brief:** Builds an async Swift HTTP client around request construction, typed decoding, and reusable error handling. Use it to evaluate dependency boundaries and testability rather than adopting one universal networking layer.
- [Uploading To TestFlight From The Command Line](https://kylebrowning.com/posts/uploading-to-testflight-from-the-command-line) — Those Who Swift · Issue 282 — Article · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **Published:** `2026-09-02T21:05:28.721Z`
  **NeKI brief:** Walks through archiving, exporting, and uploading an iOS build with xcodebuild and Apple's command-line tools without Fastlane. Verify the current upload utility, signing, and authentication requirements before scripting releases.
- [anticipated foldable iPhone](https://www.macrumors.com/2026/08/23/apple-foldable-iphone-early-tester-thoughts) — iOS Dev Weekly · Issue 765 — Article · Topics: Testing
  **Published:** `28th August 2026`
  **NeKI brief:** Reports early discussion of a foldable iPhone form factor. Use it only as industry context while waiting for Apple hardware specifications and SDK guidance.
- [asc-cli](https://github.com/tddworks/asc-cli) — iOS Dev Tools · iOS Dev Tools: JoltPhysics, asc-cli, Xtend — Source repository · Topics: AI Development · App Distribution & Store Operations · Developer Tools
  **Published:** `2026-08-27T20:30:45.555Z`
  **NeKI brief:** Provides a command-line interface for App Store Connect workflows such as builds, TestFlight, releases, subscriptions, and screenshots. Treat its structured output as an automation integration point while protecting credentials and release authority.
- [🎥 Using an automation to generate promotional assets](https://thosewhoswift.substack.com/p/devs-for-devs-from-xcuitest-to-promo) — iOS CI Newsletter · Issue 92 — Article · Topics: Swift · Testing
  **Published:** `2026-08-23T00:00:00.000Z`
  **NeKI brief:** Treats App Store screenshots and promo videos as reproducible build output: launch exact SwiftUI state, operate capture through XCUITest, compose in Remotion, and verify inputs with manifests and hashes.
- [Looking for maintainers](https://www.massicotte.org/blog/looking-for-maintainers) — iOS Dev Weekly · Issue 764 — Article · Topics: Testing
  **Published:** `21st August 2026`
  **NeKI brief:** Invites maintainers for an open-source portfolio and frames maintenance as an ongoing engineering responsibility rather than a one-time publication event. It is relevant when evaluating the sustainability, ownership, and contribution paths of Swift community projects.
- [How to stream SSE with URLSession in Swift](https://onmyway133.com/posts/how-to-stream-sse-with-urlsession-in-swift) — Those Who Swift · Issue 280 — Article · Topics: AI Development · Networking · Swift
  **Published:** `2026-08-19T20:31:22.272Z`
  **NeKI brief:** Builds a Server-Sent Events client from URLSession.bytes, first parsing data lines and then handling multi-field events through AsyncStream. The progression is useful for lightweight LLM token streaming without a separate dependency.
- [Recording VoiceOver on iOS & macOS](https://www.basbroek.nl/recording-voiceover) — Those Who Swift · Issue 280 — Article · Topics: Accessibility · Testing
  **Published:** `2026-08-19T20:31:22.272Z`
  **NeKI brief:** Explains why iOS screen recording captures VoiceOver directly and how macOS needs virtual audio routing, illustrated with Loopback. The workflow produces clean accessibility demonstrations without recording speakers or room noise.
- [Unit Testing Navigation Logic In Swiftui](https://azamsharp.com/2026/08/13/unit-testing-navigation-logic-in-swiftui.html) — SwiftLee Weekly · Issue 337 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-08-18T14:06:21.000Z`
  **NeKI brief:** Moves business-dependent destinations into explicit router state so registration roles and conditions can be tested without driving NavigationStack UI. The example separates navigation decisions from view presentation and asserts the resulting route directly.
- [Headless Xcode: From Prompt to Simulator with MCP](https://artemnovichkov.com/blog/headless-xcode-from-prompt-to-simulator-with-mcp) — SwiftLee Weekly · Issue 337 — Article · Topics: AI Development · Testing · Xcode
  **Published:** `2026-08-18T14:06:21.000Z`
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [From XCUITest to Promo Video](https://l.fatbobman.com/w0149-04) — Fatbobman’s Swift Weekly · Issue 149 — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Testing
  **Published:** `2026-08-17T12:03:38.576Z`
  **NeKI brief:** Treats screenshots and promo videos as reproducible build artifacts: launch into exact SwiftUI state, drive capture with XCUITest, compose with Remotion, and bind inputs through manifests and hashes. It exposes where automation paid off.
- [Building Testable SwiftData Apps](https://azamsharp.com/2026/08/02/building-testable-swiftdata-apps.html) — Those Who Swift · Issue 279 — Article · Topics: Swift · SwiftData · Testing
  **Published:** `2026-08-12T20:30:39.583Z`
  **NeKI brief:** Structures SwiftData code so model containers and observations can be exercised outside a SwiftUI view hierarchy. Use it to test persistence behavior and query-driven updates without coupling every assertion to UI rendering.
- [Scalable Custom Fonts in SwiftUI](https://jacobzivandesign.com/technology/custom-dynamic-fonts-in-swift-ui) — SwiftUI Weekly · SwiftUI Weekly - Issue #239 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-08-12T12:58:42.119Z`
  **NeKI brief:** Builds scalable custom-font styles around Dynamic Type text styles and UIFontMetrics so branded typography follows accessibility sizes instead of fixed device-specific points.
- [The iOS Testing Strategy Agent Skill](https://livsycode.com/best-practices/the-ios-testing-strategy-agent-skill) — Those Who Swift · Issue 278 — Article · Topics: AI Development · Code Quality · Testing
  **Published:** `2026-08-05T20:00:46.292Z`
  **NeKI brief:** Presents an agent skill that starts test design from behavior, risk, and observable outcomes rather than one test file per type. It chooses boundaries and doubles by determinism, execution time, maintenance cost, and the confidence each layer adds.
- [AcceptedSE-0526withDeadline](https://github.com/apple/swift-evolution/blob/main/proposals/0526-deadline.md) — SwiftLee Weekly · Issue 335 — Source repository · Topics: Developer Tools · Swift · SwiftData
  **Published:** `2026-08-04T14:04:01.000Z`
  **NeKI brief:** Proposal SE-0526 adds withDeadline for time-bounded asynchronous work. Read it to distinguish deadline expiry from ordinary cancellation and failure, and verify accepted semantics and toolchain availability before designing a public timeout API around it.
- [Active ReviewSE-0539Enable Macros to Grant `self` Access for Property Initializers](https://github.com/apple/swift-evolution/blob/main/proposals/0539-self-access-for-property-initializers.md) — SwiftLee Weekly · Issue 335 — Source repository · Topics: Developer Tools · Macros & Metaprogramming · Swift
  **Published:** `2026-08-04T14:04:01.000Z`
  **NeKI brief:** Proposal SE-0539 explores allowing attached macros to grant controlled self access during property initialization. Follow it when macro-generated storage needs enclosing-instance context, while checking review status and initialization-safety constraints before relying on the feature.
- [Memo Property: Reusing More Stateful Business Logic for SwiftUI Views](https://l.fatbobman.com/w0147-04) — Fatbobman’s Swift Weekly · Issue 147 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-08-03T12:02:34.944Z`
  **NeKI brief:** MemoProperty explores packaging reusable, stateful business logic for SwiftUI views without forcing each view to recreate ownership machinery. Inspect it when repeated observable workflows need a small composable boundary rather than another full view model.
- [TaskProperty](https://github.com/vanvoorden/TaskProperty) — Fatbobman’s Swift Weekly · Issue 147 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-08-03T12:02:34.944Z`
  **NeKI brief:** TaskProperty is a focused experiment for attaching asynchronous, stateful work to SwiftUI views. Use the source to examine task lifetime, cancellation, and reusable ownership semantics before adopting the pattern in production UI code.
- [SwiftUI @ContentBuilder - Faster Type Checking in Xcode 27](https://l.fatbobman.com/w0146-05) — Fatbobman’s Swift Weekly · Issue 146 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-07-27T12:04:26.788Z`
  **NeKI brief:** Explains Xcode 27’s SwiftUI ContentBuilder unification and how it reduces result-builder type-checking work while retaining older deployment targets. Follow it when large view expressions compile slowly or custom builders duplicate SwiftUI’s behavior.
- [Test iOS apps in the simulator with Claude Code Desktop [Beta]](https://code.claude.com/docs/en/desktop-ios-simulator) — iOS Dev Weekly · Issue 760 — Article · Topics: AI Development · Developer Tools · Testing · Xcode
  **Published:** `24th July 2026`
  **NeKI brief:** Documents Claude Code Desktop's session-specific iOS Simulator pane, including requirements, manual device control, permissions, captures, policy switches, and troubleshooting. Use it to evaluate the current beta workflow and its device-isolation boundaries.
- [https://www.figma.com/community/file/1651309003795292092/ios-and-ipados-27](https://www.figma.com/community/file/1651309003795292092/ios-and-ipados-27?ref=createwithswift.com) — Create with Swift · Issue 115 — Article · Topics: Apple Platform Ecosystem · Developer Community & Business · Swift
  **Published:** `2026-07-10T15:00:44.000Z`
  **NeKI brief:** Apple has updated its official Figma UI kits for iOS, iPadOS, and macOS 27, giving designers and developers a refreshed set of components, styles, materials, and templates that reflect the latest platform updates. The new kits are useful for creating more…
- [The Platform for Agentic macOS Development](https://go.macstadium.com/build-faster-with-orka) — iOS Dev Weekly · Issue 758 — Article · Topics: AI Development · CI/CD & Automation · Testing
  **Published:** `10th July 2026`
  **NeKI brief:** MacStadium's Orka overview describes API- and CLI-driven Apple-silicon virtual machines for CI, testing, and agent workflows. Use it to evaluate elastic macOS capacity against cost, isolation, Kubernetes integration, and reproducible build requirements.
- [Control the Simulator with AI](https://www.rocketsim.app/docs/features/agentic-development) — iOS Dev Weekly · Issue 758 — Article · Topics: AI Development · Testing
  **Published:** `10th July 2026`
  **NeKI brief:** The documentation explains RocketSim's agentic-development feature for controlling the iOS Simulator with AI-assisted workflows.
- [MockingKit](https://github.com/danielsaidi/MockingKit) — iOS Dev Tools · iOS Dev Tools: TourKit, MockingKit, MemoryMap — Source repository · Topics: Dependency Injection · Developer Tools · Swift
  **Published:** `2026-07-09T16:30:20.398Z`
  **NeKI brief:** MockingKit generates or supplies mock implementations for Swift protocols and classes, reducing hand-written test doubles. Useful for isolating collaborators while comparing generated convenience against explicit, behavior-focused test seams.
- [Swift Algorithms & Data Structures](https://waynewbishop.github.io/swift-algorithms) — Fatbobman’s Swift Weekly · Issue 143 — Article · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-07-06T12:03:13.020Z`
  **NeKI brief:** Collects Swift algorithms and data-structure examples in runnable form, making it useful for comparing standard-library techniques, complexity trade-offs, and interview-style implementations before introducing custom utilities.
- [☁️ How to set a custom build number for your builds in Xcode Cloud](https://antongubarenko.substack.com/p/swift-bits-xcode-cloud-build-number) — iOS CI Newsletter · Issue 90 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2026-07-06T00:00:00.000Z`
  **NeKI brief:** Walks through how to set a custom build number for your builds in Xcode Cloud, with practical context for Swift and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🧐 What you need to know about Git LFS](https://www.scottberrevoets.com/2026/07/01/how-github-handles-git-lfs) — iOS CI Newsletter · Issue 90 — Article · Topics: Developer Tools · Testing
  **Published:** `2026-07-06T00:00:00.000Z`
  **NeKI brief:** Examines What you need to know about Git LFS in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [A Community Agent Skill for Swift Testing](https://github.com/twostraws/Swift-Testing-Agent-Skill?ref=ioscodereview.com) — iOS Code Review · Issue 81 — Source repository · Topics: Developer Community & Business · Swift · Testing
  **Published:** `2026-06-30T16:31:22.000Z`
  **NeKI brief:** Provides the source and change history for A Community Agent Skill for Swift Testing, relevant to Developer Community & Business and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [iOS Simulator Camera: Test Camera Flows](https://www.rocketsim.app/blog/ios-simulator-camera) — SwiftLee Weekly · Issue 330 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `2026-06-30T14:07:37.000Z`
  **NeKI brief:** Documents iOS Simulator Camera: Test Camera Flows, focusing on an iOS Simulator workflow and the concrete debugging or testing decisions it enables for Apple-platform development.
- [Testing Foundation Models: Code That Won’t Give The Same Answer Twice](https://www.wesleymatlock.com/testing-on-device-ai-swift-testing) — Those Who Swift · Issue 271 — Article · Topics: AI Development · Foundation & Data Formats · Testing
  **Published:** `2026-06-18`
  **NeKI brief:** Discusses testing nondeterministic Foundation Models output with Swift Testing. Use it when designing assertions for on-device AI, focusing on stable structure, bounded behavior, and controlled inputs instead of brittle exact-text comparisons.
- [WWDC26: Xcode Tips and Tricks Group Lab - Q&A](https://antongubarenko.substack.com/p/wwdc26-xcode-tips-and-tricks-group) — SwiftLee Weekly · Issue 328 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `2026-06-16T14:06:32.000Z`
  **NeKI brief:** Explains WWDC26: Xcode Tips and Tricks Group Lab - Q&A, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Release 4.0.0 · AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill/releases/tag/4.0.0) — SwiftLee Weekly · Issue 328 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-06-16T14:06:32.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Release 4.0.0 · AvdLee/SwiftUI-Agent-Skill. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [WWDC 2026 - What's New in Swift](https://dev.to/arshtechpro/wwdc-2026-whats-new-in-swift-3nb2?ref=ioscodereview.com) — iOS Code Review · Issue 80 — Article · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `2026-06-15T17:08:20.000Z`
  **NeKI brief:** Summarises WWDC 2026 - What's New in Swift for Apple Platform Ecosystem and Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [MacRumors + 2](https://www.macrumors.com/2026/05/18/apple-design-award-finalists-2026?ref=ioscodereview.com) — iOS Code Review · Issue 79 — Article · Topics: Architecture · Composable Architecture · Testing
  **Published:** `2026-06-01T16:27:14.000Z`
  **NeKI brief:** Examines MacRumors + 2 in the context of Architecture and Composable Architecture. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Xcsift](https://github.com/ldomaradzki/xcsift) — Fatbobman’s Swift Weekly · Issue 138 — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-06-01T12:04:47.860Z`
  **NeKI brief:** xcsift condenses xcodebuild output so coding agents receive actionable build and test diagnostics instead of full verbose logs. Use it when agent context windows are consumed by compiler noise rather than failures requiring repair.
- [Hot Reloading a Bazel-Based iOS App with InjectionNext](https://adincebic.com/2026/05/17/hot-reloading-a-bazelbased-ios.html) — iOS Dev Weekly · Issue 751 — Article · Topics: Cross-Platform & Web · Systems Programming · Testing
  **Published:** `22nd May 2026`
  **NeKI brief:** Presents hot reloading a bazel-based ios app with injectionnext for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Using Xcode MCP With Claude Code](https://danielsaidi.com/blog/2026/04/30/using-xcode-mcp-with-claude-code) — Those Who Swift · Issue 267 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-05-21`
  **NeKI brief:** Describes connecting Claude Code to Xcode through Model Context Protocol. Follow it when evaluating agent-assisted build and debugging workflows, paying attention to permissions, simulator boundaries, generated changes, and human review checkpoints.
- [⚠️ GitHub Actions macos-latest image is changing](https://github.blog/changelog/2026-05-14-github-actions-upcoming-image-migrations) — iOS CI Newsletter · Issue 88 — Article · Topics: Developer Tools · macOS & AppKit · Testing
  **Published:** `2026-05-18T00:00:00.000Z`
  **NeKI brief:** Examines GitHub Actions macos-latest image is changing in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Checking accessibility with SwiftUI Previews](https://mobilea11y.com/blog/swiftui-preview-testing?ref=ioscodereview.com) — iOS Code Review · Issue 78 — Article · Topics: Accessibility · Swift · SwiftUI
  **Published:** `2026-05-16T17:59:28.000Z`
  **NeKI brief:** Rob shows how SwiftUI Previews can be used as a lightweight accessibility testing tool, letting you quickly inspect UI variations before testing on a device.
- [SwiftSafeUI](https://github.com/BaherTamer/SwiftSafeUI) — iOS Dev Tools · iOS Dev Tools: SwiftSafeUI, Northstar, Ezscreenshots — Source repository · Topics: Developer Career & Practice · Developer Tools · Swift
  **Published:** `2026-05-14T16:15:24.123Z`
  **NeKI brief:** SwiftSafeUI wraps deprecated SwiftUI APIs behind compatibility-aware modifiers, views, and environment values. The repository demonstrates how to centralize availability branching so newer OS APIs are selected automatically while older deployment targets keep working.
- [Agent View In Claude Code](https://claude.com/blog/agent-view-in-claude-code) — Those Who Swift · Issue 266 — Article · Topics: Personal Essays · Testing
  **Published:** `2026-05-13`
  **NeKI brief:** Introduces an agent view in Claude Code. Useful for understanding how a coding agent exposes progress and interaction state during development workflows, with human review still required for generated changes.
- [AI-Powered Xcode Simulator Automation (token-efficient)](https://www.youtube.com/watch?v=mD6vpokRpsU) — SwiftLee Weekly · Issue 323 — Video · Topics: AI Development · Testing · Xcode
  **Published:** `2026-05-12T14:05:49.000Z`
  **NeKI brief:** Demonstrates RocketSim's command-line and agent skill controlling an iOS Simulator through a compact accessibility-tree representation. Useful for evaluating repeatable agent-driven navigation, inspection, and simulator automation against conventional screenshot-heavy workflows.
- [ios-build-verify](https://github.com/vermont42/ios-build-verify) — iOS Dev Weekly · Issue 750 — Source repository · Topics: Accessibility · Developer Tools · Testing
  **Published:** `8th May 2026`
  **NeKI brief:** Provides a command-line verifier for iOS build artifacts and project settings. Use it in CI to catch invalid configurations early, while reviewing its checks against your signing, SDK, and reproducibility requirements.
- [CLI](https://www.rocketsim.app/docs/features/agentic-development/rocketsim-cli) — SwiftLee Weekly · Issue 322 — Article · Topics: AI Development · Testing
  **Published:** `2026-05-05T14:09:40.000Z`
  **NeKI brief:** Explains CLI, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Agent Skill](https://www.rocketsim.app/docs/features/agentic-development/agent-skill) — SwiftLee Weekly · Issue 322 — Article · Topics: AI Development · Testing
  **Published:** `2026-05-05T14:09:40.000Z`
  **NeKI brief:** Documents Agent Skill, focusing on an iOS Simulator workflow and the concrete debugging or testing decisions it enables for Apple-platform development.
- [join the TestFlight](https://testflight.apple.com/join/gW6FgtZP) — SwiftLee Weekly · Issue 322 — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `2026-05-05T14:09:40.000Z`
  **NeKI brief:** Links to join the TestFlight, a concrete TestFlight distribution page for evaluating the referenced iOS build anonymously.
- [RocketSim for Teams](https://www.rocketsim.app/for-teams) — SwiftLee Weekly · Issue 322 — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `2026-05-05T14:09:40.000Z`
  **NeKI brief:** Documents RocketSim for Teams, focusing on an iOS Simulator workflow and the concrete debugging or testing decisions it enables for Apple-platform development.
- [KIF](https://github.com/kif-framework/KIF) — iOS Dev Tools · iOS Dev Tools: KIF, AeroSpace, FineTune — Source repository · Topics: Developer Tools · Testing
  **Published:** `2026-05-01T08:18:29.566Z`
  **NeKI brief:** KIF provides an integration-testing framework for iOS interfaces. Follow its source for concrete user-action, synchronization, and assertion patterns, while checking compatibility with current XCTest and accessibility behavior.
- [SimCam](https://simcam.swmansion.com/) — iOS Dev Tools · iOS Dev Tools: KIF, AeroSpace, FineTune — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `2026-05-01T08:18:29.566Z`
  **NeKI brief:** SimCam provides camera simulation or testing capabilities for Apple-platform development. Follow it for concrete input and device-testing workflows, while checking supported simulators, APIs, and project integration.
- [iOS 26 SDK Migration Guide: What Every App Needs To Update](https://idiotswithios.com/ios-26-sdk-migration-guide-what-every-app-needs-to-update) — Those Who Swift · Issue 264 — Article · Topics: Liquid Glass · Security & Privacy · Testing
  **Published:** `2026-04-29`
  **NeKI brief:** Highlights migration areas when adopting the iOS 26 SDK, including project settings and UI changes. Use it as a checklist for an upgrade pass, then verify each required change against current Xcode release notes and API documentation.
- [Checking accessibility with SwiftUI Previews](https://mobilea11y.com/blog/swiftui-preview-testing) — SwiftUI Weekly · SwiftUI Weekly - Issue #232 — Article · Topics: Maps & Location · Swift · SwiftUI
  **Published:** `2026-04-27T08:30:04.557Z`
  **NeKI brief:** Rob shows how SwiftUI Previews can be used as a lightweight accessibility testing tool, letting you quickly inspect UI variations before testing on a device.
- [Revyl](https://github.com/RevylAI/revyl-cli) — iOS Dev Tools · iOS Dev Tools: Yotei, Pica, Revyl — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-04-23T16:32:50.159Z`
  **NeKI brief:** Revyl is a command-line or AI-assisted tool for testing and validating application behavior. Follow its source for concrete CLI workflows and automation hooks, then verify supported project formats and generated artifacts.
- [Lessons Learned from Security Incidents in Mobile Apps](https://hubs.la/Q049VR2g0) — SwiftLee Weekly · Issue 320 — Article · Topics: Objective-C & Cocoa · Security & Privacy · Testing
  **Published:** `2026-04-21T14:11:27.000Z`
  **NeKI brief:** Discusses Lessons Learned from Security Incidents in Mobile Apps, providing concrete engineering context that Apple-platform developers can use when evaluating the referenced workflow.
- [Project Glasswing](https://www.anthropic.com/glasswing) — Those Who Swift · Issue 262 — Article · Topics: Objective-C & Cocoa · Security & Privacy · Testing
  **Published:** `2026-04-15`
  **NeKI brief:** Reviews Project Glasswing. Useful as a focused reference for evaluating the described workflow or technology, while validating current platform behavior and project-specific constraints against primary documentation.
- [xcodebuild.nvim](https://github.com/wojciech-kulik/xcodebuild.nvim) — iOS Dev Tools · iOS Dev Tools: Superset, xcodebuild.nvim, Mole — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `2026-04-02T18:33:52.413Z`
  **NeKI brief:** xcodebuild.nvim integrates Xcode build actions into Neovim. Follow its source for concrete command, output, and project-discovery behavior, while verifying the required Neovim, Xcode, and environment configuration.
- [OpenAI: Build For iOS And macOS](https://developers.openai.com/codex/use-cases/native-ios-macos-apps) — Those Who Swift · Issue 260 — Article · Topics: AI Development · Apple Platform Ecosystem · Testing
  **Published:** `2026-04-01`
  **NeKI brief:** Examines OpenAI: Build For iOS And macOS, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [iOS Agent Skills, App Store Connect CLI, Foundation Models Tokens & More](https://www.youtube.com/watch?v=VU-NiioUpxg&t=237s) — Those Who Swift · Issue 260 — Video · Topics: AI Development · App Distribution & Store Operations · Foundation & Data Formats
  **Published:** `2026-04-01`
  **NeKI brief:** Reviews iOS Agent Skills, App Store Connect CLI, Foundation Models Tokens & More. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Swift 6.3 Released](https://www.swift.org/blog/swift-6.3-released) — SwiftLee Weekly · Issue 317 — Article · Topics: Swift · Testing
  **Published:** `2026-03-31T14:07:14.000Z`
  **NeKI brief:** Announces Swift 6.3 and summarizes the language, package, and tooling changes in that release. Use it to identify migration candidates, then consult the release notes and proposal links for exact compiler behavior and availability.
- [Swift 6.3 ReleasedSwift is designed to be the language you reach for at every layer of the software stack. Whether you’re building embedded firmware, internet-scale services, or full-featured mobile apps, Swift delivers strong safety guarantees, performance control when you need it, and expressive language features and APIs.Swift.orgApple Inc.](https://www.swift.org/blog/swift-6.3-released?ref=ioscodereview.com) — iOS Code Review · Issue 76 — Article · Topics: Graphics, Media & Games · Swift · Testing
  **Published:** `2026-03-30T18:21:46.000Z`
  **NeKI brief:** Announces Swift 6.3 and summarizes the language, package, and tooling changes in that release. Use it to identify migration candidates, then consult the release notes and proposal links for exact compiler behavior and availability.
- [Generally Useful Prompts](https://david-smith.org/blog/2026/03/20/generally-useful-prompts) — Those Who Swift · Issue 259 — Article · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-03-26`
  **NeKI brief:** Discusses Generally Useful Prompts, extracting concrete engineering practices and trade-offs that Apple-platform developers can apply when evaluating this workflow.
- [Join the TestFlight](https://testflight.apple.com/join/emGszFpq) — SwiftLee Weekly · Issue 316 — Article · Topics: App Distribution & Store Operations · Developer Community & Business · Testing
  **Published:** `2026-03-24T15:03:10.000Z`
  **NeKI brief:** Links to Join the TestFlight, a concrete TestFlight distribution page for evaluating the referenced iOS build anonymously.
- [web2wave](https://www.web2wave.com/) — iOS Dev Tools · iOS Dev Tools: web2wave, CoreDataBrowser, DataStoreKit — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `2026-03-19T17:30:50.047Z`
  **NeKI brief:** Web2Wave promotes services for mobile-app subscription monetization. It is commercial growth material rather than technical implementation reading and should normally be excluded from the knowledge index.
- [YouTube playlist](https://www.youtube.com/watch?v=jAgydnnjj0Y&list=PLeb93j_rsErO182fdoJ4m1p_suKAOcBnM&ref=ioscodereview.com) — iOS Code Review · Issue 75 — Video · Topics: Swift · Testing
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Records YouTube playlist as a visual walkthrough relevant to Swift and Testing. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Swift Build](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs/swiftbuildpreview) — iOS Dev Weekly · Issue 746 — Article · Topics: Swift · Swift Package Manager · Testing
  **Published:** `13th March 2026`
  **NeKI brief:** Presents swift build for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Testing the Swift C compatibility with Raylib](https://carette.xyz/posts/swift_c_compatibility_with_raylib) — iOS Dev Weekly · Issue 746 — Article · Topics: Swift · Testing
  **Published:** `13th March 2026`
  **NeKI brief:** Walks through testing Swift interoperability with the Raylib C library, including the practical friction around pointers and integration. It is a useful grounded reference when assessing whether a C dependency can be wrapped safely and ergonomically in Swift.
- [Learning to develop more accessible iOS games](https://accessibilityupto11.com/post/2026-02-22-01) — iOS Dev Weekly · Issue 745 — Article · Topics: Accessibility · Graphics, Media & Games · Testing
  **Published:** `13th March 2026`
  **NeKI brief:** Daniel shares lessons from making his new game, RetroRapid!, more accessible, focusing on multiple control options, alternative feedback, and customizable settings to make gameplay inclusive.
- [What AI Coding Costs You](https://tomwojcik.com/posts/2026-02-15/finding-the-right-amount-of-ai) — Those Who Swift · Issue 257 — Article · Topics: AI Development · Testing
  **Published:** `2026-03-11`
  **NeKI brief:** Discusses What AI coding costs you in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [FOSDEM](https://swiftlang.github.io/event-fosdem) — Fatbobman’s Swift Weekly · Issue 126 — Article · Topics: Developer Community & Business · Developer Tools · Swift
  **Published:** `2026-03-09T12:02:58.691Z`
  **NeKI brief:** Collects Swift DevRoom talks from FOSDEM 2025 in one searchable programme and video index. Use the recordings to compare implementation techniques and ecosystem direction, then follow the referenced repositories or proposals when a talk informs production design.
- [SE-0506](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0506-advanced-observation-tracking.md) — Fatbobman’s Swift Weekly · Issue 126 — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **Published:** `2026-03-09T12:02:58.691Z`
  **NeKI brief:** SE-0506 advances observation tracking for more precise dependency detection and update control. Follow it when SwiftUI or Observation invalidates too broadly and a feature needs explicit understanding of what reads drive recomputation.
- [Tusk](https://www.usetusk.ai/) — iOS Dev Tools · iOS Dev Tools: Notepad.exe, SimTag, Rich HTML Editor — Article · Topics: AI Development · Testing
  **Published:** `2026-03-05T17:46:01.942Z`
  **NeKI brief:** Tusk presents an AI or developer productivity workflow. Follow it for concrete project and automation behavior, while verifying provider integration, credentials, and privacy boundaries.
- [Release 2.0.0 · AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill/releases/tag/2.0.0) — SwiftLee Weekly · Issue 313 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-03-03T15:11:29.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Release 2.0.0 · AvdLee/SwiftUI-Agent-Skill. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [latest article](https://shapeof.com/archives/2026/2/greg_knauss_is_losing_himself.html) — iOS Dev Weekly · Issue 744 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Testing
  **Published:** `27th February 2026`
  **NeKI brief:** It was Gus Mueller’s latest article that prompted me to write about this topic again this week:
- [Is Automation Dead? How to Build an AI-Native Testing Strategy](https://info.autify.com/webinar-is-automation-dead-how-to-build-an-ai-native-testing-strategy) — iOS Dev Weekly · Issue 744 — Article · Topics: AI Development · Testing
  **Published:** `27th February 2026`
  **NeKI brief:** Presents is automation dead? how to build an ai-native testing strategy for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Testing Event Streams](https://www.massicotte.org/blog/testing-event-stream) — Those Who Swift · Issue 255 — Article · Topics: Concurrency · Testing
  **Published:** `2026-02-25`
  **NeKI brief:** Explains Testing with Event Streams, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Opus 4.6 Vending Bench](https://andonlabs.com/blog/opus-4-6-vending-bench) — Those Who Swift · Issue 254 — Article · Topics: Personal Essays · Testing
  **Published:** `2026-02-18`
  **NeKI brief:** Reports on Opus 4.6 through a Vending Bench evaluation. Useful as comparative evidence for agent capability and cost, while separating benchmark behavior from production reliability claims.
- [Container-Based Dependency Injection](https://livsycode.com/best-practices/container-based-dependency-injection) — Those Who Swift · Issue 253 — Article · Topics: Architecture · Dependency Injection · Developer Career & Practice
  **Published:** `2026-02-12`
  **NeKI brief:** Presents container-based dependency injection in Swift and the trade-offs of centralized resolution. Use it when comparing composition strategies, keeping dependencies explicit, and preventing a container from becoming hidden global state.
- [full tutorial available](https://www.electronjs.org/docs/latest/tutorial/native-code-and-electron-swift-macos) — iOS Dev Weekly · Issue 742 — Tutorial · Topics: macOS & AppKit · Swift · Testing
  **Published:** `6th February 2026`
  **NeKI brief:** Presents full tutorial available for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Save Time on Every Build and Test Run](https://bitrise.io/whitepapers/level-up-your-ios-game-tips-for-speeding-up-your-continuous-integration) — iOS Dev Tools · iOS Dev Tools: Bullseye, Commander, InAppPurchaseKit — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `2026-01-29T21:12:37.433Z`
  **NeKI brief:** Discusses Save Time on Every Build and Test Run in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [HealthKit Data Generator](https://github.com/aminbenarieb/healthkit-data-generator) — iOS Dev Tools · iOS Dev Tools: MachScope, SwiftFindRefs, HealthKit Data Generator — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-01-22T20:01:38.499Z`
  **NeKI brief:** HealthKit Data Generator creates configurable, realistic HealthKit samples for iOS development and tests, including natural-language-assisted profiles. Useful for exercising charts and analytics without manually producing device health records.
- [Universal Links At Scale: The Challenges Nobody Talks About](https://albertodebortoli.com/2026/01/15/universal-links-at-scale-the-challenges-nobody-talks-about) — SwiftLee Weekly · Issue 307 — Article · Topics: Testing
  **Published:** `2026-01-20T15:10:47.000Z`
  **NeKI brief:** Explains Universal Links At Scale: The Challenges Nobody Talks About, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [instructions for the agent in the form of a skill](https://github.com/mikker/steve/blob/main/skills/steve/SKILL.md) — iOS Dev Weekly · Issue 739 — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `16th January 2026`
  **NeKI brief:** The page covers “instructions for the agent in the form of a skill” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [The Swift AI Playbook](https://twostraws.gumroad.com/l/swift-ai-playbook) — iOS Dev Weekly · Issue 739 — Article · Topics: AI Development · Swift · Testing
  **Published:** `16th January 2026`
  **NeKI brief:** There has been a lot written on the internet over the past few years about using AI inside your apps. 😬 Some of what you’ll find is great, and some … not so much. The initial release of Paul Hudson’s latest book contains only the first of many chapters, but…
- [WWDC Index](https://nonstrict.eu/wwdcindex) — iOS Dev Weekly · Issue 739 — Article · Topics: Apple Platform Ecosystem · Graphics, Media & Games · Testing
  **Published:** `16th January 2026`
  **NeKI brief:** This technical resource covers a searchable index of WWDC material. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [MVVM and Reducer Pattern in Swift](https://www.fractal-dev.com/blog/mvvm-and-reducer-pattern?lang=en) — Those Who Swift · Issue 249 — Article · Topics: Objective-C & Cocoa · Swift · Testing
  **Published:** `2026-01-14`
  **NeKI brief:** Examines MVVM and Reducer Pattern in Swift, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [my YouTube series on this app](https://youtube.com/playlist?list=PLg4qABgFp_nRYMtGFdXz8sUeXb2IDxdPL&si=Imqah2BEAj-b-WAM) — SwiftLee Weekly · Issue 306 — Video · Topics: App Distribution & Store Operations · Graphics, Media & Games · Testing
  **Published:** `2026-01-13T15:06:45.000Z`
  **NeKI brief:** Documents building and launching an open-source app toward $10K monthly recurring revenue, including releases, App Store review, crashes, growth, pricing, and technical decisions. Useful for connecting product milestones with implementation trade-offs.
- [iOS Versions Market Share](https://telemetrydeck.com/survey/apple/iOS/majorSystemVersions) — iOS Dev Weekly · Issue 738 — Article · Topics: Testing
  **Published:** `9th January 2026`
  **NeKI brief:** Examines iOS versions market share: Top 10 most used iOS versions worldwide. Monthly updated charts. Subscribe to our newsletter to get the latest numbers to your inbox. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift Package Manager Mirrors for Local Development](https://kunat.dev/notes/spm-package-mirroring) — iOS Dev Weekly · Issue 738 — Article · Topics: Swift · Swift Package Manager · Testing
  **Published:** `9th January 2026`
  **NeKI brief:** Presents Swift Package Manager Mirrors for Local Development, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Adaptive Sheet Presentation in SwiftUI](https://alexanderweiss.dev/blog/2025-12-30-adaptive-sheet-presentation-in-swiftui) — Those Who Swift · Issue 248 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-01-08`
  **NeKI brief:** Examines Adaptive Sheet Presentation in SwiftUI, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Mobile Engineers, You’re All Full-Stack](https://newsletter.mobileengineer.io/p/mobile-engineers-youre-all-full-stack?r=g891u&triedRedirect=true) — Those Who Swift · Issue 248 — Article · Topics: Code Quality · Networking · Persistence & Synchronisation
  **Published:** `2026-01-08`
  **NeKI brief:** Examines Mobile Engineers, You’re All Full-Stack, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Discovering iOS Memory Leaks IV: Detecting via Unit Tests](https://www.amanjeet.me/discovering-ios-memory-leaks-iv-detecting-via-unit-tests) — Those Who Swift · Issue 248 — Article · Topics: Testing
  **Published:** `2026-01-08`
  **NeKI brief:** Shows detecting iOS memory leaks through unit tests. Useful for turning leak detection into repeatable verification and catching ownership regressions before they surface during manual profiling.
- [Explicit Dependency Injection Best Practices](https://livsycode.com/best-practices/explicit-dependency-injection) — Those Who Swift · Issue 247 — Article · Topics: Architecture · Dependency Injection · Swift
  **Published:** `2026-01-01`
  **NeKI brief:** Explains explicit dependency injection in Swift and why construction-time wiring improves testability. Use it when removing hidden singletons, defining feature boundaries, and keeping production composition separate from previews and test fixtures.
- [check out our latest post on the Helm blog](https://helm-app.com/changelog/helm-2025-past-present-future) — iOS CI Newsletter · Issue 84 — Article · Topics: Testing
  **Published:** `2025-12-31T00:00:00.000Z`
  **NeKI brief:** Examines check out our latest post on the Helm blog in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [From broken to testable SwiftUI navigation: The decoupled approach of MVVM with coordinators](https://matteomanferdini.com/mvvm-coordinator-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #226 — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **Published:** `2025-12-22T12:33:43.144Z`
  **NeKI brief:** Builds a decoupled SwiftUI navigation approach combining MVVM and coordinators, with route orchestration outside view bodies. Useful for testing navigation decisions and containing flow complexity as features expand.
- [🎩 Install mobile apps from CI artifacts](https://shopify.engineering/shopify-tophat-mobile-developer-testing) — iOS CI Newsletter · Issue 83 — Article · Topics: Testing
  **Published:** `2025-12-16T00:00:00.000Z`
  **NeKI brief:** Examines Install mobile apps from CI artifacts in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 Automated Accessibility testing with UI Tests](https://github.com/Steady5063/iOS-Automated-Accessibility-Example-Lib) — iOS CI Newsletter · Issue 83 — Source repository · Topics: Accessibility · Developer Tools · Testing
  **Published:** `2025-12-16T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Automated Accessibility testing with UI Tests, relevant to Accessibility and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🎥 [FREE WEBINAR] Running iOS Automated Tests on Real Devices](https://streamyard.com/watch/6UKiHuAgBQb7) — iOS CI Newsletter · Issue 83 — Article · Topics: CI/CD & Automation · Personal Essays · Testing
  **Published:** `2025-12-16T00:00:00.000Z`
  **NeKI brief:** Examines FREE WEBINAR] Running iOS Automated Tests on Real Devices in the context of CI/CD & Automation and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Full iOS coverage. Fast](https://www.qawolf.com/solutions/ios-testing) — SwiftLee Weekly · Issue 301 — Article · Topics: Testing
  **Published:** `2025-12-09T15:08:23.000Z`
  **NeKI brief:** Explains Full iOS coverage. Fast, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Tuist: Build Smart Before You Build Fast](https://tuist.dev/blog/2025/11/17/smart-before-fast) — Those Who Swift · Issue 242 — Article · Topics: Developer Career & Practice · Testing
  **Published:** `2025-11-26`
  **NeKI brief:** Presents Build Smart Before You Build Fast, with practical context for Apple-platform developers evaluating the technique, workflow, or engineering decision described on the page.
- [Introducing Claude Opus 4.5](https://www.anthropic.com/news/claude-opus-4-5) — Those Who Swift · Issue 242 — Article · Topics: AI Development · Testing
  **Published:** `2025-11-26`
  **NeKI brief:** Reviews Introducing Claude Opus 4.5. Useful as a focused reference for evaluating the described workflow or technology, while validating current platform behavior and project-specific constraints against primary documentation.
- [Tien Quoc Bui improving console output for Swift Testing](https://www.swift.org/blog/gsoc-2025-showcase-swift-testing-output) — iOS Dev Weekly · Issue 736 — Article · Topics: Swift · Testing
  **Published:** `21st November 2025`
  **NeKI brief:** Presents tien quoc bui improving console output for swift testing for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Attach to Multiple Processes](https://indiestack.com/2025/11/attach-to-multiple-processes) — iOS Dev Weekly · Issue 736 — Article · Topics: Testing
  **Published:** `21st November 2025`
  **NeKI brief:** Examines For the vast majority of developers of software for Apple products, the process (har, har) of debugging involves attaching to and inspecting only one process: the main application. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Handling Non-Breaking Numbers in Dynamic Text](https://livsycode.com/best-practices/handling-non-breaking-numbers-in-dynamic-text) — iOS Dev Weekly · Issue 736 — Article · Topics: Testing
  **Published:** `21st November 2025`
  **NeKI brief:** Examines Greetings, traveler! Displaying dynamically formatted numbers in user-facing strings is a common requirement in many iOS applications. Price labels, account balances, min/max amoun. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Singletons with Swift Concurrency](https://www.massicotte.org/singletons) — Those Who Swift · Issue 241 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2025-11-20`
  **NeKI brief:** Explains Singletons with Swift Concurrency, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [UniFFI](https://mozilla.github.io/uniffi-rs/latest) — Fatbobman’s Swift Weekly · Issue 111 — Article · Topics: Developer Tools · Swift · Testing
  **Published:** `2025-11-17T12:02:46.781Z`
  **NeKI brief:** UniFFI generates language bindings from Rust components, including Swift-facing APIs. Use it when sharing performant or security-sensitive core logic across platforms while keeping the generated Swift boundary explicit and testable.
- [The Pitfalls of Parameterized Tests](https://swiftology.io/articles/pitfalls-of-parameterized-tests) — iOS Dev Weekly · Issue 735 — Article · Topics: Swift · Testing
  **Published:** `14th November 2025`
  **NeKI brief:** Alex outlines several key pitfalls when using parameterized tests in Swift, including coverage gaps, fragility and reduced clarity.
- [Chris Eidhof](https://m.objc.io/@chris) — iOS Dev Weekly · Issue 735 — Article · Topics: Swift · Testing
  **Published:** `14th November 2025`
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [How to Build a Modern Async/Await Location Manager in Swift](https://www.vbutko.com/articles/swift-async-await-location-manager) — Those Who Swift · Issue 240 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2025-11-12`
  **NeKI brief:** Examines How to Build a Modern Async/Await Location Manager in Swift, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Building a Custom Markdown Formatter in Swift: The Journey and Why Unit Tests Matter](https://medium.com/@majidboudaoud/building-a-custom-markdown-formatter-in-swift-the-journey-and-why-unit-tests-matter-d47a80a4847f) — Those Who Swift · Issue 239 — Article · Topics: Swift · Testing
  **Published:** `2025-11-05`
  **NeKI brief:** Examines Building a Custom Markdown Formatter in Swift: The Journey and Why Unit Tests Matter, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [🎥 Speed up your CI/CD pipelines with Selective Testing](https://www.youtube.com/watch?v=U1fJQRbq-TY) — iOS CI Newsletter · Issue 79 — Video · Topics: CI/CD & Automation · Swift · Testing
  **Published:** `2025-11-02T00:00:00.000Z`
  **NeKI brief:** Records Speed up your CI/CD pipelines with Selective Testing as a visual walkthrough relevant to CI/CD & Automation and Swift. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [was originally called a “Community Workgroup”](https://forums.swift.org/t/swift-on-android-working-group/77780) — iOS Dev Weekly · Issue 733 — Article · Topics: Cross-Platform & Web · Developer Community & Business · Swift
  **Published:** `31st October 2025`
  **NeKI brief:** Tracks the Swift on Android working group's scope and coordination. Use it to distinguish language/runtime portability from UIKit availability when assessing a shared Swift codebase for Android targets.
- [regularly announces new workgroups](https://forums.swift.org/t/announcing-the-build-and-packaging-workgroup/82937/3) — iOS Dev Weekly · Issue 733 — Article · Topics: Developer Community & Business · Swift · Testing
  **Published:** `31st October 2025`
  **NeKI brief:** Examines The workgroup started with the formation of what was originally called a “Community Workgroup”, which then developed into a “full” workgroup, and in my opinion, it’s a testament to how well the Swift open source project Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Cultivated Task Cancellation](https://macguru.dev/cultivated-task-cancellation) — iOS Dev Weekly · Issue 733 — Article · Topics: Dependency Injection · Testing
  **Published:** `31st October 2025`
  **NeKI brief:** Explains Cultivated Task Cancellation, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [The Fast Engineer Trap](https://digitalbunker.dev/the-fast-engineer-trap) — Those Who Swift · Issue 237 — Article · Topics: Developer Tools · Testing
  **Published:** `2025-10-22`
  **NeKI brief:** Examines the fast-engineer trap and its costs. Useful for reflecting on delivery incentives, sustainable engineering practice, and where speed can conceal quality or maintenance risk.
- [Build, run, debug, and test your Swift apps in Zed](https://luxmentis.org/blog/ios-and-mac-apps-in-zed) — iOS Dev Weekly · Issue 731 — Article · Topics: Objective-C & Cocoa · Performance · Product Design
  **Published:** `17th October 2025`
  **NeKI brief:** Presents build, run, debug, and test your swift apps in zed for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Now you can test Xcode apps and Swift packages in Zed](https://luxmentis.org/blog/test-xcode-apps-in-zed) — iOS Dev Weekly · Issue 731 — Article · Topics: Swift · Testing · Xcode
  **Published:** `17th October 2025`
  **NeKI brief:** Presents now you can test xcode apps and swift packages in zed for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Advanced Codable](https://nothingtocommitworkingtreeclean.com/advanced_codable.html) — iOS Dev Weekly · Issue 731 — Article · Topics: Cross-Platform & Web · Foundation & Data Formats · Testing
  **Published:** `17th October 2025`
  **NeKI brief:** There’s a nice set of Codable tips and tricks in Alan Kantz-Durand’s latest post. I especially liked the idea of a Maybe:
- [Beyond QA: Mobile Testing Strategies](https://mobilesystemdesign.substack.com/p/beyond-qa-mobile-testing-strategies) — Those Who Swift · Issue 236 — Article · Topics: CI/CD & Automation · Testing
  **Published:** `2025-10-15`
  **NeKI brief:** Discusses mobile testing strategies beyond conventional QA. Useful for combining exploratory, automated, and production-signal approaches when assessing confidence in an iOS release.
- [Purchase here.](https://a.co/d/eTPTooh) — Those Who Swift · Issue 236 — Tutorial · Topics: Concurrency · Developer Community & Business · Testing
  **Published:** `2025-10-15`
  **NeKI brief:** Routes to a purchase page rather than technical reading. Useful only as a commercial lead, not as a knowledge-index source.
- [Run your entire CI/CD pipeline in AWS](https://aws.amazon.com/blogs/aws/announcing-amazon-ec2-m4-and-m4-pro-mac-instances) — iOS CI Newsletter · Issue 78 — Article · Topics: CI/CD & Automation · Performance · Testing
  **Published:** `2025-10-13T00:00:00.000Z`
  **NeKI brief:** Examines Run your entire CI/CD pipeline in AWS in the context of CI/CD & Automation and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 How to test Swift CLIs using GitHub Actions](https://www.ioscoffeebreak.com/issue/issue59) — iOS CI Newsletter · Issue 78 — Article · Topics: Developer Tools · Swift · Testing
  **Published:** `2025-10-13T00:00:00.000Z`
  **NeKI brief:** Walks through how to test Swift CLIs using GitHub Actions, with practical context for Developer Tools and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Evolving AltStore PAL](https://rileytestut.com/blog/2025/10/07/evolving-altstore-pal) — iOS Dev Weekly · Issue 730 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `10th October 2025`
  **NeKI brief:** It’s been a while since I mentioned AltStore PAL, the (currently) EU-exclusive third-party app store developed by Riley Testut and Shane Gill and funded by Epic. This week saw them post an update covering their progress so far and some of their plans for the…
- [funded by Epic](https://www.theverge.com/2024/8/14/24220623/altstore-pal-third-party-app-store-drops-subscription-epic-grant) — iOS Dev Weekly · Issue 730 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `10th October 2025`
  **NeKI brief:** The article reports AltStore PAL's third-party app-store developments, including its subscription change and Epic funding.
- [Adopting Liquid Glass: Experiences and Pitfalls](https://juniperphoton.substack.com/p/adopting-liquid-glass-experiences) — Those Who Swift · Issue 235 — Article · Topics: Liquid Glass · Testing
  **Published:** `2025-10-08`
  **NeKI brief:** Examines Adopting Liquid Glass: Experiences and Pitfalls, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [iOS 26: Foundation Model Framework - Code-Along Q&A](https://antongubarenko.substack.com/p/ios-26-foundation-model-framework-f6d) — Those Who Swift · Issue 235 — Article · Topics: AI Development · Foundation & Data Formats · Testing
  **Published:** `2025-10-08`
  **NeKI brief:** Examines iOS 26: Foundation Model Framework - Code-Along Q&A, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Testing Private Members in Swift with @_private](https://l.fatbobman.com/w0105-06) — Fatbobman’s Swift Weekly · Issue 105 — Article · Topics: Swift · Testing
  **Published:** `2025-10-06T12:03:37.161Z`
  **NeKI brief:** Explains using Swift’s @_private(sourceFile:) facility to test otherwise private members. Follow it when weighing test visibility against encapsulation and keeping source-file coupling explicit in a Swift test strategy.
- [Use your SwiftUI Previews as Snapshot Tests!](https://screenshotbot.io/blog/swiftui-previews-and-prefire-free-snapshot-tests) — iOS CI Newsletter · Issue 77 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2025-10-06T00:00:00.000Z`
  **NeKI brief:** Examines Use your SwiftUI Previews as Snapshot Tests! in the context of Swift and SwiftUI. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Building SyntaxKit](https://brightdigit.com/tutorials/syntaxkit-swift-code-generation) — iOS Dev Weekly · Issue 729 — Tutorial · Topics: Developer Tools · Macros & Metaprogramming · Swift
  **Published:** `3rd October 2025`
  **NeKI brief:** Presents building syntaxkit for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Leo Dion](https://c.im/@leogdion) — iOS Dev Weekly · Issue 729 — Article · Topics: Macros & Metaprogramming · Testing
  **Published:** `3rd October 2025`
  **NeKI brief:** Presents leo dion for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Run your entire CI/CD pipeline in AWS](https://aws.amazon.com/ec2/instance-types/mac) — iOS CI Newsletter · Issue 76 — Article · Topics: CI/CD & Automation · Performance · Testing
  **Published:** `2025-10-01T00:00:00.000Z`
  **NeKI brief:** Examines Run your entire CI/CD pipeline in AWS in the context of CI/CD & Automation and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚖️ Is your project ready to scale?](https://tuist.dev/blog/2025/09/22/scale) — iOS CI Newsletter · Issue 76 — Article · Topics: Dependency Injection · Swift · Testing
  **Published:** `2025-10-01T00:00:00.000Z`
  **NeKI brief:** Examines Is your project ready to scale? in the context of Dependency Injection and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [AsyncSequence for Real-Time APIs](https://medium.com/@wesleymatlock/asyncsequence-for-real-time-apis-from-legacy-polling-to-swift-6-elegance-c2b8139c21e0) — Those Who Swift · Issue 234 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-10-01`
  **NeKI brief:** Examines AsyncSequence for Real-Time APIs, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [this tool](https://docs.rocketsim.app/features/hzQMSrSga7BGWvxdNVdwYs/deeplinks-universal-links/mYuk1cx8REK8mbbt4rhvWz) — SwiftLee Weekly · Issue 291 — Article · Topics: Navigation & Deep Linking · Testing
  **Published:** `2025-09-30T13:58:29.000Z`
  **NeKI brief:** Explains this tool, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Benjamin Button Reviews macOS](https://l.fatbobman.com/w0104-04) — Fatbobman’s Swift Weekly · Issue 104 — Article · Topics: Liquid Glass · Testing
  **Published:** `2025-09-29T12:00:38.726Z`
  **NeKI brief:** Reviews macOS through the Benjamin Button utility’s perspective and feature set. Follow it as a product-oriented macOS observation, not as a technical implementation guide or platform reference.
- [How I QA iOS Apps](https://l.fatbobman.com/w0104-05) — Fatbobman’s Swift Weekly · Issue 104 — Article · Topics: Testing
  **Published:** `2025-09-29T12:00:38.726Z`
  **NeKI brief:** Describes a practical QA process for iOS applications. Follow it when shaping manual and exploratory test coverage, release checklists, and the boundary between repeatable verification and ad hoc device testing.
- [chaos monkey](https://en.wikipedia.org/wiki/Chaos_engineering) — Fatbobman’s Swift Weekly · Issue 104 — Article · Topics: Testing
  **Published:** `2025-09-29T12:00:38.726Z`
  **NeKI brief:** Introduces the resilience-testing discipline of deliberately injecting disruptive conditions. Use it to turn informal iOS stress checks—rotation, backgrounding, rapid input, and network loss—into repeatable failure scenarios with observable recovery criteria.
- [LaunchNext](https://github.com/RoversX/LaunchNext) — iOS Dev Tools · iOS Dev Tools: LaunchNext, Feather, DeskRest — Source repository · Topics: Developer Tools · Testing
  **Published:** `2025-09-25T16:45:27.027Z`
  **NeKI brief:** LaunchNext is a macOS launcher utility for opening applications or workflows. Follow its source for concrete menu-bar, search, and process-launch interactions, while checking its permissions and current macOS compatibility.
- [Launch your app’s website, paywall, and checkout in minutes](https://www.paddle.com/web-monetization-kit) — Those Who Swift · Issue 233 — Article · Topics: Testing
  **Published:** `2025-09-24`
  **NeKI brief:** Reviews Launch your app’s website, paywall, and checkout in minutes. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [The TCA Playbook: Debugging Large Reducers Without Losing Your Mind](https://medium.com/@wesleymatlock/the-tca-playbook-debugging-large-reducers-without-losing-your-mind-e8813c9c6eda) — Those Who Swift · Issue 233 — Article · Topics: Composable Architecture · Developer Tools · Performance
  **Published:** `2025-09-24`
  **NeKI brief:** Examines The TCA Playbook: Debugging Large Reducers Without Losing Your Mind, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Feature Flags in Swift](https://l.fatbobman.com/w0103-03) — Fatbobman’s Swift Weekly · Issue 103 — Article · Topics: Combine & Reactive Programming · Swift · Testing
  **Published:** `2025-09-22T12:03:29.428Z`
  **NeKI brief:** Shows how Swift feature flags can vary behavior across Debug, TestFlight, and App Store configurations. Follow it when designing compile-time or runtime switches that keep release behavior explicit and testable.
- [I forced myself to spend a week in Instagram instead of Xcode](https://substack.com/home/post/p-173290358) — iOS Dev Weekly · Issue 727 — Article · Topics: Testing · Xcode
  **Published:** `19th September 2025`
  **NeKI brief:** Presents i forced myself to spend a week in instagram instead of xcode for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Exploring AI for iOS Development](https://academy.rudrank.com/product/ai) — iOS Dev Weekly · Issue 727 — Article · Topics: AI Development · Foundation & Data Formats · Testing
  **Published:** `19th September 2025`
  **NeKI brief:** Presents exploring ai for ios development for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Swift Protocol Oriented Design: Build a Pluggable Data Source](https://blog.stackademic.com/swift-protocol-oriented-design-build-a-pluggable-data-source-57e7937312aa) — Those Who Swift · Issue 232 — Article · Topics: Objective-C & Cocoa · Swift · Testing
  **Published:** `2025-09-17`
  **NeKI brief:** Examines Swift Protocol Oriented Design: Build a Pluggable Data Source, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Paywalls Made Easy](https://www.revenuecat.com/feature/paywalls) — SwiftLee Weekly · Issue 289 — Article · Topics: Testing
  **Published:** `2025-09-16T14:09:42.000Z`
  **NeKI brief:** Explains Paywalls Made Easy, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [We Need to Talk About Observation](https://jaredsinclair.com/2025/09/10/observation.html) — SwiftLee Weekly · Issue 289 — Article · Topics: Combine & Reactive Programming · Cross-Platform & Web · Testing
  **Published:** `2025-09-16T14:09:42.000Z`
  **NeKI brief:** Explains We Need to Talk About Observation, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Swift-Build GitHub Action](https://l.fatbobman.com/w0102-07) — Fatbobman’s Swift Weekly · Issue 102 — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2025-09-15T12:03:30.479Z`
  **NeKI brief:** Provides a GitHub Action for building and testing Swift packages across platforms. Follow it when setting up matrix-based package validation and comparing CI workflows for Linux, macOS, and other supported targets.
- [detailed introduction](https://brightdigit.com/tutorials/swift-build) — Fatbobman’s Swift Weekly · Issue 102 — Tutorial · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2025-09-15T12:03:30.479Z`
  **NeKI brief:** Explains using the swift-build GitHub Action to run Swift Package Manager builds and tests on macOS and Linux. Use it as a compact cross-platform CI starting point before adding caching, matrices, or release artifacts.
- [brand-new feature, Memory Integrity Enforcement](https://security.apple.com/blog/memory-integrity-enforcement) — iOS Dev Weekly · Issue 726 — Article · Topics: Security & Privacy · Testing
  **Published:** `12th September 2025`
  **NeKI brief:** Examines Memory Integrity Enforcement: A complete vision for memory safety in Apple devices, outlining the platform-security mechanism and its implications for designing, debugging, and shipping Apple-platform software.
- [Matching Strings In Unit Tests](https://elegantchaos.com/2025/09/03/matching-strings-in-unit-tests.html) — SwiftLee Weekly · Issue 288 — Article · Topics: Cross-Platform & Web · Testing
  **Published:** `2025-09-09T18:49:30.000Z`
  **NeKI brief:** Discusses Matching Strings In Unit Tests, extracting concrete engineering practices and trade-offs that Apple-platform developers can apply when evaluating this workflow.
- [join the TestFlight here](https://testflight.apple.com/join/jNkgt4mf) — SwiftLee Weekly · Issue 288 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `2025-09-09T18:49:30.000Z`
  **NeKI brief:** Links to join the TestFlight here, a concrete TestFlight distribution page for evaluating the referenced iOS build anonymously.
- [SwiftUI is Stifling your App’s Maintainability and Testability](https://l.fatbobman.com/w0101-02) — Fatbobman’s Swift Weekly · Issue 101 — Article · Topics: Code Quality · Swift · SwiftUI
  **Published:** `2025-09-08T12:03:42.721Z`
  **NeKI brief:** Argues for separating SwiftUI view responsibilities from oversized view models and connects that choice to maintainability and testability. Follow it when revisiting feature boundaries, dependency flow, and preview-friendly state ownership.
- [Pedometer++ Redesign Walkthrough](https://david-smith.org/blog/2025/09/04/pedometer-redesign) — iOS Dev Weekly · Issue 725 — Article · Topics: Graphics, Media & Games · Liquid Glass · Testing
  **Published:** `5th September 2025`
  **NeKI brief:** Presents pedometer++ redesign walkthrough for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Check out Grant Oganyan's latest article.](https://open.substack.com/pub/swiftdiscovery/p/indie-app-devs-3) — iOS Dev Tools · iOS Dev Tools: IQListKit, Radar, HapticPlayer — Article · Topics: Swift · Testing
  **Published:** `2025-09-04T15:31:16.101Z`
  **NeKI brief:** This Swift Discovery article discusses independent app development and the tools or practices surrounding it. Use it for practitioner perspective and idea generation, not as authoritative guidance on current Apple APIs or store policy.
- [Managing code deprecations on iOS](https://www.scottberrevoets.com/2025/08/20/managing-code-deprecations-on-ios) — SwiftLee Weekly · Issue 286 — Article · Topics: Testing
  **Published:** `2025-08-26T14:12:25.000Z`
  **NeKI brief:** Explains Managing code deprecations on iOS, focusing on the underlying Swift or Apple-platform mechanism and the implementation trade-offs relevant to production code.
- [Discover TestFlight apps on Indie App Catalog](https://indieappcatalog.com/news/discover-testflight-apps) — iOS Dev Weekly · Issue 723 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `22nd August 2025`
  **NeKI brief:** Examines You can now find and share TestFlight invites right on Indie App Catalog. Browse app betas, submit your own invite links, and see live availability so you don’t. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Make Foundation Models Deterministic: Greedy Decoding in Swift](https://www.youtube.com/watch?v=Q6x3VeGlqwg) — Those Who Swift · Issue 228 — Video · Topics: AI Development · Foundation & Data Formats · Swift
  **Published:** `2025-08-20`
  **NeKI brief:** Configures Apple's Foundation Models GenerationOptions for greedy decoding so identical inputs produce more repeatable output. Useful for debugging and tests that need reduced sampling variance while recognizing model behavior is not universally deterministic.
- [Dependencies](https://github.com/pointfreeco/swift-dependencies) — iOS Dev Tools · iOS Dev Tools: ch.at, Mercato, Dependencies — Source repository · Topics: Dependency Injection · Developer Tools · Swift
  **Published:** `2025-08-14T19:53:26.103Z`
  **NeKI brief:** Swift Dependencies models dependency values in a SwiftUI-inspired environment, allowing production implementations to be replaced in tests and previews. Useful for making side effects explicit without threading every service through initializer parameters.
- [Tuist’s AI Whitepaper](https://tuist.dev/blog/2025/08/11/tuist-ai-whitepaper) — Those Who Swift · Issue 227 — Article · Topics: AI Development · Swift · Testing
  **Published:** `2025-08-13`
  **NeKI brief:** Examines Tuist’s AI Whitepaper, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Adapt Unidirectional Flow Virtues to Your Plain SwiftUI App](https://christiantietze.de/posts/2025/08/adapt-unidirectional-flow-virtues-to-your-plain-swiftui-app) — iOS Dev Weekly · Issue 721 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `8th August 2025`
  **NeKI brief:** Presents adapt unidirectional flow virtues to your plain swiftui app for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Designing for the Eye](https://www.nubero.ch/blog/015) — iOS Dev Weekly · Issue 721 — Article · Topics: Testing
  **Published:** `8th August 2025`
  **NeKI brief:** It took me a little while to get around to reading Niko Kitsakis’ latest post. At around 5,000 words, it’s something you need to set aside some time for. So, I’d recommend pouring yourself a nice cup of tea or beverage of your choice, finding your comfiest…
- [The Basics of Legibility](https://www.nubero.ch/blog/011) — iOS Dev Weekly · Issue 721 — Article · Topics: Testing
  **Published:** `8th August 2025`
  **NeKI brief:** The article introduces the basics of legibility and explains typography and visual factors that determine how easily interface text can be read.
- [swiftlang/swift-testing: A modern, expressive testing package for Swift](https://github.com/swiftlang/swift-testing) — SwiftLee Weekly · Issue 283 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2025-08-05T17:17:03.000Z`
  **NeKI brief:** Presents a concrete implementation of Swift Testing. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Swift](https://github.com/swiftlang/swift) — SwiftLee Weekly · Issue 283 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2025-08-05T17:17:03.000Z`
  **NeKI brief:** Points to Swift, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [swift-package-manager](https://github.com/swiftlang/swift-package-manager) — SwiftLee Weekly · Issue 283 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2025-08-05T17:17:03.000Z`
  **NeKI brief:** Points to swift-package-manager, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [swiftlang/swiftly: A Swift toolchain installer and manager, written in Swift.](https://github.com/swiftlang/swiftly) — SwiftLee Weekly · Issue 283 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2025-08-05T17:17:03.000Z`
  **NeKI brief:** Points to swiftlang/swiftly: A Swift toolchain installer and manager, written in Swift., an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [Giselle Katics](https://gkatics.github.io/giKatics) — iOS Dev Weekly · Issue 720 — Article · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **Published:** `1st August 2025`
  **NeKI brief:** But could there be more metadata on App Store pages in the future? I felt inspired to write this after reading Giselle Katics‘ latest article, “Building for hate: Designing for deception”. The whole article is worth a read, but this piece stood out to me:
- [Swift Concurrency Course](https://www.avanderlee.com/swift-concurrency-course-swift-6-migration) — iOS Dev Weekly · Issue 720 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `1st August 2025`
  **NeKI brief:** Presents swift concurrency course for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [iOS 26 Public Beta](https://sixcolors.com/post/2025/07/first-look-ios-26-public-beta) — iOS Dev Weekly · Issue 719 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `25th July 2025`
  **NeKI brief:** Examines Six Colors by Jason Snell, Dan Moren and friends. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Mocking Star](https://github.com/Trendyol/mockingstar) — iOS Dev Tools · iOS Dev Tools: XCFolder, Mocking Star, SwiftPostgresClient — Source repository · Topics: Developer Tools · Testing
  **Published:** `2025-07-24T17:41:16.681Z`
  **NeKI brief:** Mocking Star focuses on HTTP request mocking for network debugging and UI tests. Useful for creating deterministic response scenarios while comparing a dedicated mock server or interceptor with hand-written URLProtocol fixtures.
- [Giving Claude Code Eyes to See Your SwiftUI Views](https://twocentstudios.com/2025/07/13/giving-claude-code-eyes-to-see-your-swiftui-views) — Those Who Swift · Issue 224 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2025-07-24`
  **NeKI brief:** Chriss shows a method to enhance Claude Code’s AI-assisted SwiftUI development by letting the model visually verify and iteratively refine its view-generated code based on image comparisons.
- [⚠️ Important updates to GitHub-hosted macOS runners](https://github.blog/changelog/2025-07-11-upcoming-changes-to-macos-hosted-runners-macos-latest-migration-and-xcode-support-policy-updates) — iOS CI Newsletter · Issue 72 — Article · Topics: Developer Tools · macOS & AppKit · Testing
  **Published:** `2025-07-14T00:00:00.000Z`
  **NeKI brief:** Examines Important updates to GitHub-hosted macOS runners in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🏷️ Uploading your app to TestFlight using GitHub Actions](https://nowham.dev/posts/github_actions_testflight) — iOS CI Newsletter · Issue 72 — Article · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **Published:** `2025-07-14T00:00:00.000Z`
  **NeKI brief:** Examines Uploading your app to TestFlight using GitHub Actions in the context of App Distribution & Store Operations and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Apple Announces Sweeping but Complicated Policy Changes for Apps in the EU, Attempting to Comply With the Latest Dictums Regarding the DMA”](https://daringfireball.net/2025/06/apple_app_store_policy_updates_dma) — iOS Dev Weekly · Issue 717 — Article · Topics: Testing
  **Published:** `11th July 2025`
  **NeKI brief:** Examines If you’d like a concise summary of the changes, read John Gruber’s: “Apple Announces Sweeping but Complicated Policy Changes for Apps in the EU, Attempting to Comply With the Latest Dictums Regarding the DMA”¹. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Announcing the Android Workgroup](https://forums.swift.org/t/announcing-the-android-workgroup/80666) — Those Who Swift · Issue 221 — Article · Topics: Cross-Platform & Web · Swift · Testing
  **Published:** `2025-07-02`
  **NeKI brief:** Introduces the Swift Android workgroup. Useful for following Swift’s cross-platform coordination and understanding how ecosystem work affects Android support and package authors.
- [🧪 How to run Unit Tests on CI/CD](https://nowham.dev/posts/github_actions_unit_tests) — iOS CI Newsletter · Issue 71 — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `2025-06-30T00:00:00.000Z`
  **NeKI brief:** Walks through how to run Unit Tests on CI/CD, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [AI sceptic in LLM adventure land](https://aplus.rs/2025/ai-sceptic-in-llm-adventure-land) — iOS Dev Weekly · Issue 716 — Article · Topics: AI Development · Testing
  **Published:** `27th June 2025`
  **NeKI brief:** Presents ai sceptic in llm adventure land for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Embedding Godot games in iOS apps is easy now](https://christianselig.com/2025/05/godot-ios-interop) — iOS Dev Weekly · Issue 716 — Article · Topics: Apple Platform Ecosystem · Graphics, Media & Games · Personal Essays
  **Published:** `27th June 2025`
  **NeKI brief:** You might have missed Christian Selig’s latest article in the run up to WWDC, but it’s worth reading as it’ll quickly get you up and running with a Godot scene inside your iOS or Mac. There has been plenty of work going on with Godot on Apple platforms…
- [Essential xcodebuild Commands for iOS Developers](https://medium.com/@awasthi027.ashish/essential-xcodebuild-commands-for-ios-developers-9ff101783ce2) — Those Who Swift · Issue 195 — Article · Topics: CI/CD & Automation · Objective-C & Cocoa · Xcode
  **Published:** `2025-06-18`
  **NeKI brief:** Examines Essential xcodebuild Commands for iOS Developers, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Developer experience wins from WWDC25](https://tuist.dev/blog/2025/06/10/wwdc) — SwiftLee Weekly · Issue 275 — Article · Topics: Apple Platform Ecosystem · Macros & Metaprogramming · Testing
  **Published:** `2025-06-12T15:03:23.000Z`
  **NeKI brief:** Explains Developer experience wins from WWDC25, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Apple Turnaround](https://hypercritical.co/2025/05/20/apple-turnaround) — iOS Dev Weekly · Issue 713 — Article · Topics: Testing
  **Published:** `6th June 2025`
  **NeKI brief:** There’s a lot in John Siracusa’s latest post, but this paragraph stood out to me:
- [Porkbun.com — Offering .app and .dev Domains For Under $6](https://porkbun.com/land/dot-app-domains-dot-dev-domains?coupon=APPDEV599) — iOS Dev Tools · iOS Dev Tools: Bezel, Footprint, AppRouter — Article · Topics: Developer Tools · Testing
  **Published:** `2025-06-05T19:50:55.283Z`
  **NeKI brief:** This Porkbun page is a discounted .app and .dev domain advertisement. It is commercial promotion rather than technical reading and should normally be excluded from the knowledge index.
- [.app or .dev domain for less than $6](http://porkbun.com/land/app-domain-dev-domain-foo-domain?coupon=APPDEVFOO1) — iOS Dev Tools · iOS Dev Tools: Bezel, Footprint, AppRouter — Article · Topics: Developer Tools · Testing
  **Published:** `2025-06-05T19:50:55.283Z`
  **NeKI brief:** This Porkbun page is a discounted .app, .dev, or .foo domain advertisement. It is commercial promotion rather than technical reading and should normally be excluded from the knowledge index.
- [XCUITest: How to Write UI Tests for SwiftUI Apps](https://www.swiftyplace.com/blog/xcuitest-ui-testing-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #216 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2025-05-26T11:50:16.922Z`
  **NeKI brief:** Walks through XCUITest coverage for SwiftUI views using accessibility identifiers and user-level interactions. Useful for writing resilient UI tests that verify behavior rather than private view structure.
- [Supercharge your GitHub Actions with fully managed M4 Pro runners from Cirrus Labs](https://cirrus-runners.app/) — iOS Dev Tools · iOS Dev Tools: Bullseye, ProgressUI, Harmonize — Article · Topics: Developer Tools · Testing
  **Published:** `2025-05-22T17:27:20.321Z`
  **NeKI brief:** Describes managed M4 Pro runners for GitHub Actions workloads. Use it to evaluate faster macOS CI capacity, queue behavior, and cost before moving iOS builds to hosted hardware.
- [Harmonize](https://github.com/perrystreetsoftware/Harmonize) — iOS Dev Tools · iOS Dev Tools: Bullseye, ProgressUI, Harmonize — Source repository · Topics: Architecture · Swift · Testing
  **Published:** `2025-05-22T17:27:20.321Z`
  **NeKI brief:** Harmonize coordinates shared state and communication across SwiftUI views, addressing the friction of passing bindings and environment values through deeper hierarchies. Its implementation is a concrete reference for reducing view wiring while keeping data flow explicit.
- [The Evolution of Native Engineering at Tripadvisor: Part 1](https://medium.com/tripadvisor/the-evolution-of-native-engineering-at-tripadvisor-part-1-577cc0e36ec8) — Those Who Swift · Issue 215 — Article · Topics: Architecture · Composable Architecture · Objective-C & Cocoa
  **Published:** `2025-05-21`
  **NeKI brief:** Traces Tripadvisor's evolution of native mobile engineering and organizational architecture. Useful as large-team context for evaluating ownership, platform investment, and migration strategy alongside SwiftUI-specific decisions.
- [Ultimate Guide to Dependency Injection for Modular iOS Apps](https://swiftandmemes.com/ultimate-guide-to-dependency-injection-for-modular-ios-apps) — Those Who Swift · Issue 215 — Article · Topics: Architecture · Dependency Injection · Swift
  **Published:** `2025-05-21`
  **NeKI brief:** Discusses Dependency Injection for Modular iOS Apps in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Getting Started with Unit Testing for iOS Development in Swift](https://www.youtube.com/watch?v=CsuUwdoVwyw) — Those Who Swift · Issue 215 — Video · Topics: Swift · Testing
  **Published:** `2025-05-21`
  **NeKI brief:** Introduces unit testing in an Xcode 16 sample app, then strengthens the tests with edge cases, clearer naming, and less brittle assertions. Useful for seeing how an initial test evolves toward maintainable behavioral coverage.
- [Watch here.](https://youtu.be/CsuUwdoVwyw) — Those Who Swift · Issue 215 — Video · Topics: Swift · Testing
  **Published:** `2025-05-21`
  **NeKI brief:** Introduces unit testing in an Xcode 16 sample app, then strengthens the tests with edge cases, clearer naming, and less brittle assertions. Useful for seeing how an initial test evolves toward maintainable behavioral coverage.
- [Testing Remote Push Notifications with iOS Simulators](https://www.tiagohenriques.dev/blog/testing-push-notifications-ios-simulators) — SwiftLee Weekly · Issue 272 — Article · Topics: App Services & Extensions · Testing · Xcode
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Explains Testing Remote Push Notifications with iOS Simulators, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [AcceptedSE-0471Improved Custom SerialExecutor isolation checking for Concurrency Runtime](https://github.com/apple/swift-evolution/blob/main/proposals/0471-SerialExecutor-isIsolated.md) — SwiftLee Weekly · Issue 272 — Source repository · Topics: App Services & Extensions · Swift · Testing
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0471Improved Custom SerialExecutor isolation checking for Concurrency Runtime. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [AcceptedSE-0481`weak let`](https://github.com/apple/swift-evolution/blob/main/proposals/0481-weak-let.md) — SwiftLee Weekly · Issue 272 — Source repository · Topics: App Services & Extensions · Swift · Testing
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0481`weak let`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Sway](https://testflight.apple.com/join/dmAf4kmN) — iOS Dev Weekly · Issue 712 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `16th May 2025`
  **NeKI brief:** Examines Using TestFlight is a great way to help developers test beta versions of their apps. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Xtool: Cross-platform Xcode replacement](https://forums.swift.org/t/xtool-cross-platform-xcode-replacement-build-ios-apps-on-linux-and-more/79803) — iOS Dev Weekly · Issue 712 — Article · Topics: Cross-Platform & Web · Product Design · Xcode
  **Published:** `16th May 2025`
  **NeKI brief:** Presents xtool: cross-platform xcode replacement for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Using Model Context Protocol in iOS Apps](https://www.artemnovichkov.com/blog/using-model-context-protocol-in-ios-apps) — Those Who Swift · Issue 214 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2025-05-15`
  **NeKI brief:** Artem continues exploring the Model Context Protocol (MCP) to facilitate interaction between AI models and external tools or data sources, this time showing how to access HealthKit data through the Claude API.
- [Can You use PreferenceKeys for Testing SwiftUI Views](https://www.swiftyplace.com/blog/swiftui-testing-with-preferencekeys) — SwiftLee Weekly · Issue 271 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Investigates whether PreferenceKeys can expose SwiftUI layout information to tests. Useful for understanding testability limits and deciding when a semantic UI assertion is preferable to measuring implementation details.
- [Concurrency-Safe Testing in Swift 6.1 with @TaskLocal and Test Scoping](https://www.mobiledevdiary.com/posts/concurency-safe-testing-in-swift-6-1) — SwiftLee Weekly · Issue 271 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Explains Concurrency-Safe Testing in Swift 6.1 with @TaskLocal and Test Scoping, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [ImplementedSE-0461Run nonisolated async functions on the caller's actor by default](https://github.com/apple/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) — SwiftLee Weekly · Issue 271 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0461Run nonisolated async functions on the caller's actor by default. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0484Allow Additional Arguments to `@dynamicMemberLookup` Subscripts](https://github.com/apple/swift-evolution/blob/main/proposals/0484-allow-additional-args-to-dynamicmemberlookup-subscripts.md) — SwiftLee Weekly · Issue 271 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Records Active ReviewSE-0484Allow Additional Arguments to `@dynamicMemberLookup` Subscripts, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Test Scoping Traits](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0007-test-scoping-traits.md) — Fatbobman’s Swift Weekly · Issue 82 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-05T12:02:30.935Z`
  **NeKI brief:** Proposes Swift Testing scoping traits that use TaskLocal context to establish isolated setup and teardown behavior. Follow it when async tests need predictable per-test environment control without global mutable configuration.
- [💨 Speed up your CI/CD pipelines by running Unit Tests in parallel](https://nowham.dev/posts/parallelize_unit_tests) — iOS CI Newsletter · Issue 67 — Article · Topics: CI/CD & Automation · Personal Essays · Testing
  **Published:** `2025-05-04T00:00:00.000Z`
  **NeKI brief:** Examines Speed up your CI/CD pipelines by running Unit Tests in parallel in the context of CI/CD & Automation and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Enforce Your Architecture in Swift with Harmonize](https://itnext.io/goodbye-code-reviews-hello-harmonize-0a49e2872b5a) — iOS Dev Weekly · Issue 710 — Article · Topics: Architecture · Objective-C & Cocoa · Swift
  **Published:** `2nd May 2025`
  **NeKI brief:** Presents enforce your architecture in swift with harmonize for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Applying to, prepping for, and speaking at Deep Dish Swift](https://jacobzivandesign.com/technology/preparing-my-first-talk) — iOS Dev Weekly · Issue 710 — Article · Topics: Developer Community & Business · Swift · Testing
  **Published:** `2nd May 2025`
  **NeKI brief:** Presents Applying to, prepping for, and speaking at Deep Dish Swift, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Qwen3 Release](https://qwenlm.github.io/blog/qwen3) — Those Who Swift · Issue 212 — Article · Topics: Developer Tools · Testing
  **Published:** `2025-04-30`
  **NeKI brief:** Introduces Qwen3. Useful for comparing model capabilities and deployment options while separating release claims from measured behavior in a target application.
- [Make a View Scrollable Only When Needed](https://www.youtube.com/watch?v=KxU1UKEfYH0) — Those Who Swift · Issue 212 — Video · Topics: Testing
  **Published:** `2025-04-30`
  **NeKI brief:** Reviews Make a View Scrollable Only When Needed. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [How to profile a SwiftUI app's performance?](https://www.youtube.com/watch?v=Dyh-ymg-qAo) — Those Who Swift · Issue 212 — Video · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-04-30`
  **NeKI brief:** Profiles a SwiftUI app with Instruments to locate unexpected body reevaluations and slow code. The walkthrough covers collecting a representative trace, interpreting redraw behavior, and distinguishing measured bottlenecks from assumptions.
- [latest post](https://snopia.net/en/blog/recipe-sticker-effect-swiftui) — iOS Dev Weekly · Issue 709 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `25th April 2025`
  **NeKI brief:** Presents latest post for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Swift Testing Challenge: Can You Refactor This?](https://www.mobiledevdiary.com/posts/swift-testing-challange-can-you-refactor-this) — Those Who Swift · Issue 211 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2025-04-24`
  **NeKI brief:** Examines Swift Testing Challenge: Can You Refactor This?, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Workflow that runs unit tests on all available platforms on every push to main and every push to a Pull Request targetting the main branch](https://github.com/polpielladev/reading-time/blob/main/.github/workflows/main.yml) — iOS CI Newsletter · Issue 65 — Source repository · Topics: CI/CD & Automation · Developer Tools · Swift
  **Published:** `2025-04-06T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Workflow that runs unit tests on all available platforms on every push to main and every push to a Pull…, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [📦 Swiftly 1.0: Apple’s own Swift toolchain manager](https://www.swift.org/blog/introducing-swiftly_10) — iOS CI Newsletter · Issue 65 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2025-04-06T00:00:00.000Z`
  **NeKI brief:** This technical resource covers Swiftly 1.0 as a Swift toolchain manager. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [✂️ How Duolingo reduced 70% of their manual regression tests using AI](https://blog.duolingo.com/reduced-regression-testing) — iOS CI Newsletter · Issue 65 — Article · Topics: AI Development · Testing
  **Published:** `2025-04-06T00:00:00.000Z`
  **NeKI brief:** Examines How Duolingo reduced 70% of their manual regression tests using AI in the context of AI Development and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Modern URL construction in Swift](https://www.swiftbysundell.com/articles/modern-url-construction-in-swift?ref=createwithswift.com) — Create with Swift · Issue 55 — Article · Topics: Foundation & Data Formats · Swift
  **Published:** `2025-04-04T15:49:40.000Z`
  **NeKI brief:** Builds URLs with modern Foundation components rather than string concatenation. Use it when paths, query items, and percent encoding must remain correct under optional or user-provided values.
- [Swiftdata Architecture Patterns And PracticesBlog about iOS development and musings on technologyAzamSharpMohammad Azam](https://azamsharp.com/2025/03/28/swiftdata-architecture-patterns-and-practices.html?ref=createwithswift.com) — Create with Swift · Issue 55 — Article · Topics: Architecture · Objective-C & Cocoa · Swift
  **Published:** `2025-04-04T15:49:40.000Z`
  **NeKI brief:** Using a practical example, Mohammad shows how to build scalable SwiftData apps in SwiftUI, covering model structure, business logic, DTOs, testing, previews, CloudKit integration, and strategies to future-proof your architecture.
- [Discover the Top 10 Best Practices in App Distribution](https://appcircle.io/blog/10-best-practices-in-app-distribution-for-testing) — SwiftLee Weekly · Issue 265 — Article · Topics: CI/CD & Automation · Testing
  **Published:** `2025-04-01T14:13:42.000Z`
  **NeKI brief:** Examines Discover the Top 10 Best Practices in App Distribution in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Deploying a Swift Server App](https://swifttoolkit.dev/posts/deploy-fly-railway) — iOS Dev Weekly · Issue 705 — Article · Topics: Swift · Testing
  **Published:** `28th March 2025`
  **NeKI brief:** Presents deploying a swift server app for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Not all AI-assisted programming is vibe coding (but vibe coding rocks)](https://simonwillison.net/2025/Mar/19/vibe-coding) — iOS Dev Weekly · Issue 704 — Article · Topics: AI Development · Testing
  **Published:** `21st March 2025`
  **NeKI brief:** Distinguishes exploratory AI-assisted programming from the engineering work required to understand, test, and maintain generated code. It is useful for teams setting expectations around where rapid prompting helps and where conventional review and ownership remain necessary.
- [one of the latest vision documents](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md) — SwiftLee Weekly · Issue 263 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-03-18T15:01:58.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for the vision document. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Customizing and Animating SF Symbols in SwiftUI](https://serialcoder.dev/text-tutorials/swiftui/customizing-and-animating-sf-symbols-in-swiftui) — iOS Dev Weekly · Issue 702 — Tutorial · Topics: Swift · SwiftUI · Testing
  **Published:** `7th March 2025`
  **NeKI brief:** Presents customizing and animating sf symbols in swiftui for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Simple Modularization Setup for a New App](https://www.manu.show/2025-02-27-simple-modularization-setup) — Those Who Swift · Issue 204 — Article · Topics: Architecture · Swift · Swift Package Manager
  **Published:** `2025-03-05`
  **NeKI brief:** Examines Simple Modularization Setup for a New App, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [PrettyPrintedJSON](https://apps.apple.com/dk/app/prettyprintedjson/id6737001147) — iOS Dev Tools · iOS Dev Tools: PrettyPrintedJSON, LinksKit, Hex — Article · Topics: Testing
  **Published:** `2025-02-27T16:23:55.746Z`
  **NeKI brief:** PrettyPrintedJSON sends configurable HTTP requests, inspects JSON responses, monitors request activity, and exports JSON models to Swift. Follow it for a concrete API-debugging workflow aimed at Apple-platform developers.
- [ViewInspector](https://github.com/nalexn/ViewInspector) — Fatbobman’s Swift Weekly · Issue 72 — Source repository · Topics: Swift · SwiftUI · Testing
  **Published:** `2025-02-24T12:03:49.550Z`
  **NeKI brief:** ViewInspector enables runtime inspection of SwiftUI view hierarchies in tests. Use it when asserting view structure or extracting state that normal UI tests cannot observe, while keeping tests resilient to intentional implementation changes.
- [Snapshot Testing](https://github.com/pointfreeco/swift-snapshot-testing) — Fatbobman’s Swift Weekly · Issue 72 — Source repository · Topics: Swift · SwiftUI · Testing
  **Published:** `2025-02-24T12:03:49.550Z`
  **NeKI brief:** SnapshotTesting can launch UI tests with a specified content-size category, making large accessibility sizes reproducible in image assertions. Follow it to catch Dynamic Type layout regressions that ordinary interaction tests may miss.
- [Test on all available platforms:](https://github.com/AvdLee/appstoreconnect-swift-sdk/blob/master/.github/workflows/ci.yml) — iOS CI Newsletter · Issue 62 — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **Published:** `2025-02-23T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Test on all available platforms, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [return to advertising on Twitter/X](https://www.macrumors.com/2025/01/30/apple-x-ads-talks) — iOS Dev Weekly · Issue 700 — Article · Topics: Testing
  **Published:** `21st February 2025`
  **NeKI brief:** Discusses return to advertising on Twitter/X, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [Leverage](https://www.massicotte.org/leverage) — iOS Dev Weekly · Issue 700 — Article · Topics: Testing
  **Published:** `21st February 2025`
  **NeKI brief:** Argues for withholding beta feedback and participation as leverage in response to Apple's platform decisions. This is an opinion and community-policy perspective, useful for understanding developer sentiment rather than implementation guidance.
- [Apple has open-sourced Swift's build system](https://www.swiftwithvincent.com/blog/apple-has-open-sourced-swifts-build-system) — SwiftLee Weekly · Issue 259 — Article · Topics: Swift · Testing
  **Published:** `2025-02-18T15:10:59.000Z`
  **NeKI brief:** Explains Apple has open-sourced Swift's build system, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [VS Code extension for Swift update](https://www.swift.org/blog/vscode-swift-2) — Those Who Swift · Issue 201 — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2025-02-12`
  **NeKI brief:** Introduces updates to the VS Code extension for Swift. Follow it when comparing editor workflows, language-server capabilities, and debugging support outside Xcode, while checking the extension and toolchain versions required by a project.
- [🍎 Running Xcode in unsupported macOS versions](https://marcelvoss.com/2025/tricking-xcode-into-running-on-an-unsupported-macos) — iOS CI Newsletter · Issue 61 — Article · Topics: Apple Platform Ecosystem · Personal Essays · Xcode
  **Published:** `2025-02-09T00:00:00.000Z`
  **NeKI brief:** Examines Running Xcode in unsupported macOS versions in the context of Apple Platform Ecosystem and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [this great conference talk from GodotCon](https://youtu.be/irVRaTj0SGU) — iOS Dev Weekly · Issue 697 — Video · Topics: Developer Community & Business · Graphics, Media & Games · Testing
  **Published:** `31st January 2025`
  **NeKI brief:** Examines Bringing Godot to the iPad has been a fabulous and fun adventure.In this talk I will discuss both the technical challenges imposed by the platform as well as. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift Everywhere: Bringing Swift Packages to Android](https://skip.tools/blog/android-native-swift-packages) — iOS Dev Weekly · Issue 697 — Article · Topics: Cross-Platform & Web · Swift · Testing
  **Published:** `31st January 2025`
  **NeKI brief:** Presents swift everywhere: bringing swift packages to android for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Scale up your snapshot tests, without the friction](https://screenshotbot.io/) — iOS Dev Tools · iOS Dev Tools: SwiftUIX, Vapor, DevCleaner — Article · Topics: Developer Tools · Testing
  **Published:** `2025-01-30T15:53:21.682Z`
  **NeKI brief:** Provides Screenshotbot’s service for collecting and reviewing visual test artifacts. Use it to assess snapshot-test workflows, change review, and CI integration before selecting a visual regression platform.
- [Compose multiplatform is real!](https://whackylabs.com/swift/kotlin/compose/2025/01/12/compose-multiplatform-is-real) — iOS Dev Weekly · Issue 695 — Article · Topics: Swift · Testing
  **Published:** `17th January 2025`
  **NeKI brief:** Presents compose multiplatform is real! for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Active ReviewSE-0455SwiftPM @testable build setting](https://github.com/apple/swift-evolution/blob/main/proposals/0455-swiftpm-testable-build-setting.md) — SwiftLee Weekly · Issue 254 — Source repository · Topics: Objective-C & Cocoa · Swift · Testing
  **Published:** `2025-01-14T14:03:25.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Active ReviewSE-0455SwiftPM @testable build setting. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Testing Background Uploads in iOS](https://adamwulf.me/2025/01/testing-background-uploads-in-ios) — Those Who Swift · Issue 196 — Article · Topics: Networking · Testing
  **Published:** `2025-01-09`
  **NeKI brief:** Tests background uploads in iOS, focusing on execution constraints and reliable completion. Useful when validating upload behavior that must survive suspension rather than assuming foreground networking semantics.
- [Add paywalls in one line of code](https://www.revenuecat.com/docs/tools/paywalls) — iOS Dev Weekly · Issue 693 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `3rd January 2025`
  **NeKI brief:** Explains how RevenueCat’s paywall tools let an app configure and present subscription purchase UI with minimal code. Use it to evaluate hosted paywall workflows, entitlement integration, localization, and experimentation requirements before adopting the service.
- [Nimble](https://github.com/Quick/Nimble) — iOS Dev Tools · iOS Dev Tools: Finch, Swift-mod, Nimble — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **Published:** `2025-01-02T17:37:26.914Z`
  **NeKI brief:** Provides the public source repository for Nimble. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Tabnine](https://www.tabnine.com/) — iOS Dev Tools · iOS Dev Tools: Finch, Swift-mod, Nimble — Article · Topics: AI Development · Concurrency · Testing
  **Published:** `2025-01-02T17:37:26.914Z`
  **NeKI brief:** Tabnine provides AI-assisted code completion and developer productivity tooling. Follow its materials for concrete editor and model-assisted workflows, while checking privacy, provider, and code-handling boundaries.
- [The latest research results announced by Professor Chen Gang's team in China](https://www.stdaily.com/web/gdxw/2024-11/29/content_266525.html) — Fatbobman’s Swift Weekly · Issue 63 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Testing
  **Published:** `2024-12-23T12:01:34.355Z`
  **NeKI brief:** Provides contextual background on The latest research results announced by Professor Chen Gang's team in China, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [📸 An insight into OpenAI’s snapshot testing](https://www.emergetools.com/blog/posts/openai-on-mobile-development-previews-and-snapshot-testing) — iOS CI Newsletter · Issue 57 — Article · Topics: AI Development · Testing
  **Published:** `2024-12-17T00:00:00.000Z`
  **NeKI brief:** Examines An insight into OpenAI’s snapshot testing in the context of AI Development and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Enhance Xcode Previews with Unit Test Coverage](https://www.emergetools.com/blog/posts/unit-test-xcode-previews) — iOS Dev Weekly · Issue 690 — Article · Topics: Testing · Xcode
  **Published:** `6th December 2024`
  **NeKI brief:** Presents enhance xcode previews with unit test coverage for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Measuring Product Impact Without A/B Testing](https://discord.com/blog/measuring-product-impact-without-a-b-testing-how-discord-used-the-synthetic-control-method-for-voice-messages) — iOS Dev Weekly · Issue 690 — Article · Topics: Testing
  **Published:** `6th December 2024`
  **NeKI brief:** Describes Discord’s synthetic-control method for measuring product impact without a conventional A/B test. Useful when random assignment is unavailable and rollout constraints make control groups difficult.
- [Swift Testing: Parameters](https://swiftwithmajid.com/2024/11/12/introducing-swift-testing-parameterized-tests?ref=ioscodereview.com) — iOS Code Review · Issue 74 — Article · Topics: Swift · Testing
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** Shows parameterized Swift Testing cases that reuse one test body across input matrices. Useful for expanding edge-case coverage without duplicating assertion and setup code.
- [Swift Testing: Traits & Tags](https://swiftwithmajid.com/2024/11/05/introducing-swift-testing-traits?ref=ioscodereview.com) — iOS Code Review · Issue 74 — Article · Topics: Swift · Testing
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** Uses Swift Testing traits to tag, condition, and customize tests. Useful for expressing platform requirements and execution policy close to the test rather than in external schemes.
- [Swift Testing: Suites](https://swiftwithmajid.com/2024/10/29/introducing-swift-testing-lifecycle?ref=ioscodereview.com) — iOS Code Review · Issue 74 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** Explains Swift Testing lifecycle hooks and how setup or teardown scopes differ from XCTest methods. Useful for isolating shared fixtures without leaking state between parallel tests.
- [SwiftLee](https://www.avanderlee.com/swift-testing/require-macro?ref=ioscodereview.com) — iOS Code Review · Issue 74 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** Explains #require as Swift Testing’s throwing precondition for setup and optional unwrapping, contrasting its fail-fast behavior with #expect and showing how failure messages retain useful source context.
- [Danny Walls](https://www.donnywals.com/testing-requirements-with-require-in-swift-testing?ref=ioscodereview.com) — iOS Code Review · Issue 74 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** #require turns prerequisite failures into thrown test exits, separating invalid setup from behavioral assertions; use it sparingly so ordinary expectation failures still report together.
- [VirtualBuddy](https://github.com/insidegui/VirtualBuddy) — iOS Dev Tools · iOS Dev Tools: VirtualBuddy, Facebook SDK, SocketRocket — Source repository · Topics: Developer Tools · Testing
  **Published:** `2024-11-21T15:40:40.034Z`
  **NeKI brief:** Guilherme Rambo has been experimenting with macOS 11’s Virtualization framework and the Ventura beta, and just like that, he now has a new app! It’s open-source, so feel free to look at how it works or contribute something!
- [Xcode 16: Try Swift Testing](https://swiftwithmajid.com/2024/10/22/introducing-swift-testing-basics?ref=ioscodereview.com) — iOS Code Review · Issue 73 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Introduces Swift Testing's test declarations, expectations, and setup model. Useful as a migration starting point when replacing XCTest boilerplate while keeping behavioral assertions readable.
- [Active ReviewSE-0453Vector, a fixed-size array](https://github.com/apple/swift-evolution/blob/main/proposals/0453-vector.md) — SwiftLee Weekly · Issue 246 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2024-11-19T12:58:52.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0453InlineArray, a fixed-size array. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [📦 Bitrise Release Management is now CI agnostic!](https://bitrise.io/blog/post/bitrise-release-management-introduces-ci-agnostic-distribution-tool-for-testing-and-releasing-to-stores) — iOS CI Newsletter · Issue 55 — Article · Topics: CI/CD & Automation · Developer Career & Practice · Testing
  **Published:** `2024-11-17T00:00:00.000Z`
  **NeKI brief:** Summarises Bitrise Release Management is now CI agnostic! for CI/CD & Automation and Developer Career & Practice. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Swift Package Index source code](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server) — iOS Dev Weekly · Issue 687 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `15th November 2024`
  **NeKI brief:** Examines open-source, focusing on georgios recommends the point-free swift-snapshot-testing which we also use to test the rendered html output from the…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [ImplementedSE-0106Add a `macOS` Alias for the `OSX` Platform Configuration Test](https://github.com/apple/swift-evolution/blob/main/proposals/0106-rename-osx-to-macos.md) — SwiftLee Weekly · Issue 245 — Source repository · Topics: Developer Tools · macOS & AppKit · Swift
  **Published:** `2024-11-12T19:03:27.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0106Add a `macOS` Alias for the `OSX` Platform Configuration Test. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Being Sendable with SwiftData](https://brightdigit.com/tutorials/swiftdata-sendable?issue=057) — Fatbobman’s Swift Weekly · Issue 57 — Tutorial · Topics: Concurrency · Swift · SwiftData
  **Published:** `2024-11-11T12:03:02.180Z`
  **NeKI brief:** Explains Sendable boundaries around SwiftData models and persistence access. Use it when concurrency checking exposes non-Sendable model crossings and you need to decide where actors or value projections belong.
- [Testing the Untestable](https://allenpike.com/2024/testing-automated-evals) — iOS Dev Weekly · Issue 686 — Article · Topics: AI Development · Testing
  **Published:** `8th November 2024`
  **NeKI brief:** Presents four phases for automated evaluation of LLM-powered features, moving beyond a convincing demo toward repeatable quality checks. Follow it when defining fixtures, evaluation criteria, and release confidence for output whose correctness is probabilistic rather than binary.
- [a talk at Infer Vancouver](https://www.youtube.com/watch?v=ZwcN-APT_gE) — iOS Dev Weekly · Issue 686 — Video · Topics: AI Development · Testing
  **Published:** `8th November 2024`
  **NeKI brief:** Captures a technical talk presented at Infer Vancouver, providing a recorded explanation that can be followed alongside the speaker’s examples. Useful as supplemental learning material when the talk’s concrete subject matches the surrounding issue context.
- [Type-Driven Design with Swift](https://swiftology.io/collections/type-driven-design?issue=056) — Fatbobman’s Swift Weekly · Issue 56 — Article · Topics: Developer Community & Business · Swift · Testing
  **Published:** `2024-11-04T12:02:30.932Z`
  **NeKI brief:** This Swiftology collection gathers type-driven design material for modeling domain rules with compiler-checked types. Use it to explore stronger invariants and API boundaries, balancing abstraction costs against the application's actual complexity.
- [🚨 Important update to Bitrise’s App Secrets API](https://bitrise.io/blog/post/important-updates-changes-to-app-secrets-api) — iOS CI Newsletter · Issue 54 — Article · Topics: Testing
  **Published:** `2024-11-03T00:00:00.000Z`
  **NeKI brief:** Examines Important update to Bitrise’s App Secrets API in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Introducing Swift Testing. Basics.](https://swiftwithmajid.com/2024/10/22/introducing-swift-testing-basics?ref=createwithswift.com) — Create with Swift · Issue 34 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2024-11-01T19:30:40.000Z`
  **NeKI brief:** Introduces Swift Testing's test declarations, expectations, and setup model. Useful as a migration starting point when replacing XCTest boilerplate while keeping behavioral assertions readable.
- [Orka Desktop](https://www.macstadium.com/orka-desktop) — iOS Dev Weekly · Issue 685 — Article · Topics: Personal Essays · Testing
  **Published:** `1st November 2024`
  **NeKI brief:** Presents orka desktop for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Testpiler](https://furnacecreek.org/testpiler) — iOS Dev Tools · iOS Dev Tools: Testpiler, HelpKit, DeepLinkKit — Article · Topics: Swift · Testing
  **Published:** `2024-10-31T18:17:35.458Z`
  **NeKI brief:** Testpiler is a tool-oriented page focused on generating or managing tests. Follow it for a concrete testing workflow, while confirming supported languages, generated output, and whether the tool integrates with XCTest or Swift Testing.
- [Swift Testing basics explained](https://www.donnywals.com/swift-testing-basics-explained?ref=createwithswift.com) — Create with Swift · Issue 33 — Article · Topics: Swift · Testing
  **Published:** `2024-10-25T15:15:21.000Z`
  **NeKI brief:** Swift Testing replaces XCTest ceremony with traits, expectations, and async tests, shifting suite design toward declarative metadata and explicit required setup.
- [App development on iPad](https://mutatingfunc.github.io/blog/2024-10-12-app-development-on-ipad) — iOS Dev Weekly · Issue 684 — Article · Topics: Developer Tools · Testing
  **Published:** `25th October 2024`
  **NeKI brief:** Presents app development on ipad for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Test Linux compatibility for Swift packages](https://www.fline.dev/test-your-swift-packages-linux-compatibility-on-mac) — iOS Dev Weekly · Issue 684 — Article · Topics: Product Design · Swift · Testing
  **Published:** `25th October 2024`
  **NeKI brief:** Presents test linux compatibility for swift packages for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Introducing a Market-Changing Approach to Mobile App Security](https://www.vpdae.com/redirect/znjt9r8xniuegpkx3er2x73sr09) — iOS Dev Tools · iOS Dev Tools: FeaturesKit, SwipeActions, Carthage — Article · Topics: Security & Privacy · Testing
  **Published:** `2024-10-24T17:09:28.334Z`
  **NeKI brief:** This VPDAE redirect is an attribution link whose final destination should be inspected before relying on it. Treat it as a discovery lead, verify the resolved product and source, and avoid sharing credentials through unverified redirects.
- [formatting code across multiple lines](https://diggingdeveloper.blog/2024/10/06/til-xcode-can-format-to-multiple-lines) — iOS Dev Weekly · Issue 682 — Article · Topics: Testing · Xcode
  **Published:** `11th October 2024`
  **NeKI brief:** Presents formatting code across multiple lines for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Quick](https://github.com/Quick/Quick) — iOS Dev Tools · iOS Dev Tools: Jazzy, Concentric Onboarding, Quick — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **Published:** `2024-10-10T16:40:59.907Z`
  **NeKI brief:** Quick adds a behavior-driven testing DSL for Swift and Objective-C, organizing examples with describe/context blocks and readable expectations. Its companion Nimble matcher style is useful when comparing specification-oriented tests with XCTest assertions.
- [🧪 Converting Fastlane lanes to shell scripts](https://danielsaidi.com/blog/2024/10/03/replacing-fastlane-with-shell-scripts) — iOS CI Newsletter · Issue 52 — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `2024-10-06T00:00:00.000Z`
  **NeKI brief:** Examines Converting Fastlane lanes to shell scripts in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📱 Install older simulator runtimes on CI/CD](https://testableapple.com/install-ios-simulator-runtimes) — iOS CI Newsletter · Issue 51 — Article · Topics: CI/CD & Automation · Objective-C & Cocoa · Testing
  **Published:** `2024-09-23T00:00:00.000Z`
  **NeKI brief:** Examines Install older simulator runtimes on CI/CD in the context of CI/CD & Automation and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [XcodeSelectiveTesting](https://github.com/mikeger/XcodeSelectiveTesting) — iOS Dev Tools · iOS Dev Tools: UItesting.tools, XcodeSelectiveTesting, Suborbital — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `2024-09-19T13:14:54.513Z`
  **NeKI brief:** Provides the source and change history for XcodeSelectiveTesting, relevant to Architecture and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — iOS CI Newsletter · Issue 50 — Article · Topics: CI/CD & Automation · Testing · Xcode
  **Published:** `2024-09-08T00:00:00.000Z`
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 How to test your Swift executables](https://swifttoolkit.dev/posts/testing-commands-mockable) — iOS CI Newsletter · Issue 50 — Article · Topics: Developer Tools · Swift · Testing
  **Published:** `2024-09-08T00:00:00.000Z`
  **NeKI brief:** Walks through how to test your Swift executables, with practical context for Developer Tools and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Speculative Spatial Canvas Updates](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Create with Swift · Issue 26 — Article · Topics: Swift · Testing
  **Published:** `2024-09-06T15:00:39.000Z`
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.
- [The Case of the Crimson Test Suite](https://editorscut.gumroad.com/l/testing) — iOS Dev Weekly · Issue 677 — Article · Topics: Swift · Testing
  **Published:** `6th September 2024`
  **NeKI brief:** Presents the case of the crimson test suite for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Can a broken iPhone screen get a Snapchat account banned?](https://www.finnvoorhees.com/words/banned-iphone) — iOS Dev Weekly · Issue 676 — Article · Topics: Testing
  **Published:** `30th August 2024`
  **NeKI brief:** Examines Apple Repaired My iPhone Screen, but Now My Social Media Account Is Banned. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Writing Great Release Notes Doesn’t Need to Be Hard](https://blog.eliperkins.com/great-release-notes) — iOS Dev Weekly · Issue 676 — Article · Topics: Testing
  **Published:** `30th August 2024`
  **NeKI brief:** Examines A bunch of ramblings from Eli Perkins. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [📦 Define ownership of Swift Package Manager dependencies](https://alejandromp.com/blog/swift-package-manager-dependency-owners) — iOS CI Newsletter · Issue 49 — Article · Topics: Dependency Injection · Swift · Swift Package Manager
  **Published:** `2024-08-25T00:00:00.000Z`
  **NeKI brief:** Examines Define ownership of Swift Package Manager dependencies in the context of Dependency Injection and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [turn this feature on and get alerts when you accidentally leak secrets in your repo](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/introduction/about-secret-scanning) — iOS CI Newsletter · Issue 49 — Source repository · Topics: Developer Tools · Security & Privacy · Testing
  **Published:** `2024-08-25T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for turn this feature on and get alerts when you accidentally leak secrets in your repo, relevant to Developer Tools and Security & Privacy. Inspect its implementation, open issues, and release state before adopting the approach.
- [NSSpain XII 2024](https://ti.to/nsspain/2024) — iOS Dev Tools · iOS Dev Tools: FreemiumKit, PR Focus, Swift Testing — Article · Topics: Swift · Testing
  **Published:** `2024-08-22T19:06:22.711Z`
  **NeKI brief:** NSSpain XII 2024 is a conference event page. It is event promotion rather than technical reading and should normally be excluded from the knowledge index.
- [PragmaConf](https://pragmaconference.com/) — iOS Dev Tools · iOS Dev Tools: FreemiumKit, PR Focus, Swift Testing — Article · Topics: Developer Community & Business · Swift · Testing
  **Published:** `2024-08-22T19:06:22.711Z`
  **NeKI brief:** Provides the Pragmaconference event hub for talks and community sessions about Apple development. Use it to discover practitioner perspectives and verify session details before relying on a conference presentation.
- [one specific app](https://github.com/rileytestut/Delta) — iOS Dev Weekly · Issue 674 — Source repository · Topics: Developer Tools · Testing
  **Published:** `16th August 2024`
  **NeKI brief:** The GitHub repository contains Delta, an open-source iOS emulator project with publicly readable source and project documentation.
- [The meme that gave me imposter syndrome](https://jacobbartlett.substack.com/p/the-meme-that-gave-me-imposter-syndrome) — iOS Dev Weekly · Issue 673 — Article · Topics: Testing
  **Published:** `9th August 2024`
  **NeKI brief:** Jacob Bartlett’s latest article had me chuckling as I read the title, right up until I realised that the meme also gave me imposter syndrome. 😬 What follows is full of good humour and good knowledge. I’d thoroughly recommend reading it as long as you can…
- [Looking for an App Center Alternative?](https://bitrise.io/resources/compare/app-center) — iOS Dev Weekly · Issue 672 — Article · Topics: App Distribution & Store Operations · Developer Career & Practice · Testing
  **Published:** `2nd August 2024`
  **NeKI brief:** Bitrise Release Management supports App Store and Google Play releases. Soon, it will also assist you with internal test distribution. Enjoy an automated, transparent, unified solution for managing store releases and test distribution. Use it with Bitrise CI…
- [Non-Sendable types are cool too you know](https://www.massicotte.org/non-sendable) — iOS Dev Weekly · Issue 672 — Article · Topics: Concurrency · Testing
  **Published:** `2nd August 2024`
  **NeKI brief:** Presents non-sendable types are cool too you know for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [latest update 2.0](https://touchlab.co/xcode-kotlin-2-0) — iOS Dev Tools · iOS Dev Tools: AnimationPlanner, Xcode-Kotlin, React-native-vision-camera — Article · Topics: Performance · Testing · Xcode
  **Published:** `2024-08-01T16:50:45.265Z`
  **NeKI brief:** Touchlab’s Xcode-Kotlin update describes integration changes for Kotlin development in Xcode. Follow it for concrete build and editor workflow details, while verifying toolchain compatibility independently.
- [🤯 Automatically migrate suites from XCTest to Swift Testing](https://github.com/giginet/swift-testing-revolutionary) — iOS CI Newsletter · Issue 47 — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Automatically migrate suites from XCTest to Swift Testing, relevant to Apple Platform Ecosystem and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [swift-testing](https://github.com/apple/swift-testing) — iOS CI Newsletter · Issue 47 — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for new macro-based open-source proof of concept Swift package, relevant to Macros & Metaprogramming and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Line](https://line.me/en) — iOS CI Newsletter · Issue 47 — Article · Topics: CI/CD & Automation · Swift · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Examines Line in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 How to build and run tests for an iOS app using GitHub Actions](https://brightinventions.pl/blog/ios-build-run-tests-github-actions) — iOS CI Newsletter · Issue 47 — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Walks through how to build and run tests for an iOS app using GitHub Actions, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Xcode 16’s Entry macro](https://www.donnywals.com/adding-values-to-the-swiftui-environment-with-xcode-16s-entry-macro) — iOS Dev Weekly · Issue 670 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `19th July 2024`
  **NeKI brief:** Presents xcode 16’s entry macro for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Using SwiftUI in Command Line Tools](https://swifttoolkit.dev/posts/swiftui-meets-command-line) — iOS Dev Weekly · Issue 670 — Article · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `19th July 2024`
  **NeKI brief:** Presents using swiftui in command line tools for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Make SF Symbols Wiggle](https://www.rudrank.com/exploring-swiftui-make-sf-symbols-wiggle) — iOS Dev Weekly · Issue 670 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `19th July 2024`
  **NeKI brief:** Presents make sf symbols wiggle for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [AltStore: Q&A with Riley Testut](https://www.revenuecat.com/blog/growth/altstore-riley-testut-interview) — iOS Dev Weekly · Issue 670 — Article · Topics: Testing
  **Published:** `19th July 2024`
  **NeKI brief:** Examines Explore the pioneering AltStore with founder Riley Testut, discussing the rise of third-party iOS app stores. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [🧪 Detecting flaky tests using Tuist](https://tuist.io/blog/2024/07/10/detecting-flaky-tests) — iOS CI Newsletter · Issue 46 — Article · Topics: Testing
  **Published:** `2024-07-14T00:00:00.000Z`
  **NeKI brief:** Examines Detecting flaky tests using Tuist in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [😥 Release tooling and knowledge is way too distributed](https://www.runway.team/blog/your-mobile-teams-knowledge-and-release-tooling-is-way-too-distributed) — iOS CI Newsletter · Issue 46 — Article · Topics: Testing
  **Published:** `2024-07-14T00:00:00.000Z`
  **NeKI brief:** Summarises Release tooling and knowledge is way too distributed for Testing. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [State of in-app subscriptions 2024](https://adapty.io/reports/state-of-in-app-subscriptions-2024) — SwiftUI Weekly · SwiftUI Weekly - Issue #193 — Article · Topics: App Distribution & Store Operations · Swift · SwiftUI
  **Published:** `2024-07-08T08:54:13.719Z`
  **NeKI brief:** Collects current subscription-market benchmarks and growth metrics for mobile apps. Useful for framing pricing, conversion, retention, and monetization decisions with industry data rather than app-level intuition alone.
- [Mastering the Swift Testing Framework](https://fatbobman.com/en/posts/mastering-the-swift-testing-framework?ref=createwithswift.com) — Create with Swift · Issue 20 — Article · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `2024-07-05T15:00:56.000Z`
  **NeKI brief:** Swift Testing replaces XCTest's class-and-method conventions with traits, parameterized cases, and expression-based expectations. The walkthrough is valuable for mapping setup, discovery, and failure reporting onto a modern Swift-native test suite.
- [Plotting a Path to a Package Ecosystem without Data Race Errors](https://www.swift.org/blog/ready-for-swift-6) — iOS Dev Weekly · Issue 668 — Article · Topics: Swift · Swift Package Manager · Testing
  **Published:** `5th July 2024`
  **NeKI brief:** Presents plotting a path to a package ecosystem without data race errors for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🧐 How GitHub reduced testing time for iOS apps with new runner features](https://github.blog/2024-06-03-how-github-reduced-testing-time-for-ios-apps-with-new-runner-features) — iOS CI Newsletter · Issue 44 — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `2024-06-16T00:00:00.000Z`
  **NeKI brief:** Examines How GitHub reduced testing time for iOS apps with new runner features in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Getting started with Swift Testing](https://www.polpiella.dev/swift-testing?ref=createwithswift.com) — Create with Swift · Issue 17 — Article · Topics: Swift · Testing
  **Published:** `2024-06-14T15:15:32.000Z`
  **NeKI brief:** Introduces Swift Testing in the Swift 6 toolchain, then maps representative XCTest cases to the macro-based test and expectation APIs.
- [A New Direction for Testing in Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/swift-testing.md) — iOS Dev Weekly · Issue 665 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `14th June 2024`
  **NeKI brief:** Presents a new direction for testing in swift for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [recently accepted](https://github.com/swiftlang/swift-evolution/pull/2466) — iOS Dev Weekly · Issue 665 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `14th June 2024`
  **NeKI brief:** Presents recently accepted for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [getuniversal.link](https://getuniversal.link/) — iOS Dev Tools · iOS Dev Tools: AppScreen Studio, StringSwitch, getuniversal.link — Article · Topics: Testing
  **Published:** `2024-06-06T16:11:51.001Z`
  **NeKI brief:** getuniversal.link provides a service for creating or managing universal links. Follow it for a concrete deep-link distribution workflow, checking its association-file, redirect, and platform-configuration requirements before adoption.
- [💨 Save CI resources by running tests before committing](https://antran.app/2024/ios_selective_testing) — iOS CI Newsletter · Issue 43 — Article · Topics: Architecture · Personal Essays · Testing
  **Published:** `2024-06-02T00:00:00.000Z`
  **NeKI brief:** Examines Save CI resources by running tests before committing in the context of Architecture and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Jogo](https://www.avanderlee.com/swift/chatgpt-code-generation-prompts?ref=createwithswift.com) — Create with Swift · Issue 15 — Article · Topics: AI Development · Swift
  **Published:** `2024-05-31T15:00:03.000Z`
  **NeKI brief:** Presents five prompt patterns for generating Swift code, then stresses supplying context, constraints, and tests so output can be reviewed. Useful as a practical checklist for making AI-assisted coding reproducible rather than speculative.
- [Configuring Previews](https://www.manu.show/2024-05-30-previews) — iOS Dev Weekly · Issue 663 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `31st May 2024`
  **NeKI brief:** Presents configuring previews for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [blog post](https://tech.phlux.us/Juice-Sucking-Servers) — iOS Dev Weekly · Issue 662 — Article · Topics: Product Design · Swift · Testing
  **Published:** `24th May 2024`
  **NeKI brief:** Presents blog post for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [forum thread](https://forums.swift.org/t/standard-vapor-website-drops-1-5-of-requests-even-at-concurrency-of-100/71583) — iOS Dev Weekly · Issue 662 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `24th May 2024`
  **NeKI brief:** Presents forum thread for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Reducing iOS Test execution time with Selective Testing](https://levelup.gitconnected.com/reducing-ios-test-execution-time-with-selective-testing-384879e5f243?issue=031) — Fatbobman’s Swift Weekly · Issue 32 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2024-05-20T12:02:52.341Z`
  **NeKI brief:** Explains selective testing as a way to shorten iOS test feedback cycles by choosing affected tests. Use it to discuss CI optimization, validating its heuristics against the project's dependency graph and failure-reporting needs.
- [Backend APIs: Constant evolution but tethered to the past](https://blog.thomasdurand.fr/story/2024-05-12-backend-api-tethered-to-the-past?issue=031) — Fatbobman’s Swift Weekly · Issue 32 — Article · Topics: Testing
  **Published:** `2024-05-20T12:02:52.341Z`
  **NeKI brief:** Examines how backend APIs accumulate compatibility constraints while continuing to evolve. Follow it when deciding whether a client-facing contract should preserve legacy shapes, introduce versioning, or migrate incrementally.
- [Craftsmanship & Consideration](https://www.david-smith.org/blog/2024/05/15/craftsmanship-and-consideration?issue=031) — Fatbobman’s Swift Weekly · Issue 32 — Article · Topics: Testing
  **Published:** `2024-05-20T12:02:52.341Z`
  **NeKI brief:** David Smith reflects on software craftsmanship and consideration for users and teammates. Use it as engineering-practice perspective that complements, but does not replace, concrete accessibility, quality, or review standards.
- [15th of March, the Swift language team created the release branch for Swift 6](https://forums.swift.org/t/swift-6-0-release-process/70220) — iOS CI Newsletter · Issue 42 — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **Published:** `2024-05-19T00:00:00.000Z`
  **NeKI brief:** post. This link is retained as a technical reading lead for Apple-platform development.
- [making snapshots from this branch regularly available for download](https://www.swift.org/download) — iOS CI Newsletter · Issue 42 — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **Published:** `2024-05-19T00:00:00.000Z`
  **NeKI brief:** Examines making snapshots from this branch regularly available for download in the context of Objective-C & Cocoa and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [AppDab](https://appdab.app/) — iOS Dev Tools · iOS Dev Tools: AppDab, MessageKit, Stats — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **Published:** `2024-05-16T13:45:55.601Z`
  **NeKI brief:** AppDab is a native App Store Connect client for shipping beta builds, updating screenshots, and submitting apps for review. Its page is a concrete lead for automating recurring distribution tasks outside the web dashboard.
- [Migrating from CocoaPods to Tuist at Playtomic](https://dev.to/playtomic/migrating-from-cocoapods-to-tuist-at-playtomic-26ed?issue=031) — Fatbobman’s Swift Weekly · Issue 31 — Article · Topics: Architecture · Composable Architecture · Objective-C & Cocoa
  **Published:** `2024-05-13T12:02:47.849Z`
  **NeKI brief:** Describes a production migration from CocoaPods to Tuist, including project-generation and dependency-management implications. Follow it when planning a build-system transition and identifying CI or target-configuration risks.
- [macOS style Settings windows](https://paulpeelen.com/SettingsView) — iOS Dev Weekly · Issue 660 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `10th May 2024`
  **NeKI brief:** Presents macos style settings windows for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [the second](https://paulpeelen.com/SettingsViewPart2) — iOS Dev Weekly · Issue 660 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `10th May 2024`
  **NeKI brief:** Presents the second for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [LocationSimulator](https://github.com/Schlaubischlump/LocationSimulator) — iOS Dev Tools · iOS Dev Tools: LocationSimulator, EarlGrey 2.0, SwiftUI Introspect — Source repository · Topics: Developer Tools · Testing
  **Published:** `2024-05-09T15:35:40.691Z`
  **NeKI brief:** LocationSimulator is a macOS utility for injecting simulated locations into iOS apps and Simulator targets. Use it to exercise geofencing, map, and route states without a physical device or repeated manual coordinate changes.
- [EarlGrey 2.0](https://github.com/google/EarlGrey/tree/earlgrey2) — iOS Dev Tools · iOS Dev Tools: LocationSimulator, EarlGrey 2.0, SwiftUI Introspect — Source repository · Topics: Combine & Reactive Programming · Developer Tools · Testing
  **Published:** `2024-05-09T15:35:40.691Z`
  **NeKI brief:** EarlGrey 2 combines synchronized white-box UI testing with XCUITest integration for iOS. Use it when black-box assertions cannot reliably wait for app idleness, while considering its framework and maintenance cost against native UI tests.
- [SwiftIO Playground Kit](https://madmachine.io/products/swiftio-playground-kit?issue=030) — Fatbobman’s Swift Weekly · Issue 30 — Article · Topics: Swift · Testing
  **Published:** `2024-05-06T12:01:46.954Z`
  **NeKI brief:** Uses SwiftIO Playground Kit as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.
- [Boost Your iOS Workflow with Orka Toolkit](https://www.macstadium.com/ios-dev-weekly-try-orka-toolkit) — iOS Dev Weekly · Issue 659 — Article · Topics: Testing
  **Published:** `3rd May 2024`
  **NeKI brief:** Presents boost your ios workflow with orka toolkit for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Improve Test Clarity (TDD with SwiftUI)](https://www.youtube.com/watch?v=AF8cCxrJr8M) — SwiftUI Weekly · SwiftUI Weekly - Issue #183 — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2024-04-22T17:42:59.039Z`
  **NeKI brief:** Refactors a SwiftUI microtest so its assertions expose intent while setup and interaction details remain hidden. Useful for test-driven development discussions about readable tests before expanding a suite.
- [announcement](https://rileytestut.com/blog/2024/04/17/introducing-altstore-pal) — iOS Dev Weekly · Issue 657 — Article · Topics: Testing
  **Published:** `19th April 2024`
  **NeKI brief:** Examines This is a day I’ve been looking forward to for over 10 years. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [ten years](https://rileytestut.com/blog/2024/02/19/happy-10-birthday-gba4ios) — iOS Dev Weekly · Issue 657 — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `19th April 2024`
  **NeKI brief:** Examines 10 years ago today, I released GBA4iOS — a passion project my friend Paul Thorsen and I built during our senior year of high school. I’ve reflected many times over the impact GBA4i. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Veertu](https://veertu.com/) — iOS Dev Tools · iOS Dev tools: Chime, Parse Platform, Veertu — Article · Topics: CI/CD & Automation · Testing
  **Published:** `2024-04-18T13:45:11.063Z`
  **NeKI brief:** Veertu provides ephemeral macOS virtual machines intended for iOS continuous-integration testing without dedicated physical hardware. Use it when comparing reproducible macOS build capacity, accounting for licensing, performance, provisioning, and simulator constraints.
- [example code](https://github.com/steipete/OSLogTest/blob/master/LoggingTest/ContentView.swift) — iOS Dev Weekly · Issue 656 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `12th April 2024`
  **NeKI brief:** Presents example code for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Quick and Painless Persistency on iOS](https://www.swiftjectivec.com/stupid-and-quick-persistency-on-ios-with-swift) — iOS Dev Weekly · Issue 655 — Article · Topics: Core Data · Persistence & Synchronisation · Swift
  **Published:** `5th April 2024`
  **NeKI brief:** Presents quick and painless persistency on ios for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [new Benchmarks Swift Package](https://github.com/ordo-one/package-benchmark) — iOS CI Newsletter · Issue 38 — Source repository · Topics: Performance · Swift · Swift Package Manager
  **Published:** `2024-03-24T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for new Benchmarks Swift Package, relevant to Performance and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Optionals in Swift explained: 5 things you should know](https://www.avanderlee.com/swift/optionals-in-swift-explained-5-things-you-should-know?ref=createwithswift.com) — Create with Swift · Issue 5 — Article · Topics: Architecture · Swift · Testing
  **Published:** `2024-03-22T16:00:01.000Z`
  **NeKI brief:** Walks through optional binding, map/flatMap, nil coalescing, and optional chaining with contrasting examples. Useful for choosing explicit failure handling instead of piling force unwraps into production code.
- [Visual Studio App Center Retirement](https://learn.microsoft.com/en-us/appcenter/retirement) — iOS Dev Weekly · Issue 653 — Article · Topics: Testing
  **Published:** `22nd March 2024`
  **NeKI brief:** Examines Visual Studio App Center is scheduled for retirement. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Complementing Unit Tests with Performance Checks](https://www.swift.org/blog/benchmarks) — iOS Dev Weekly · Issue 653 — Article · Topics: Performance · Swift · Testing
  **Published:** `22nd March 2024`
  **NeKI brief:** Presents complementing unit tests with performance checks for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Unit Test the Observation FrameworkMake your iOS 17 view models rock-solidJacob’s Tech TavernJacob Bartlett](https://jacobbartlett.substack.com/p/unit-test-the-observation-framework) — iOS Code Review · Issue 66 — Article · Topics: Combine & Reactive Programming · Observation & State Management · Testing
  **Published:** `2024-03-18T13:34:21.000Z`
  **NeKI brief:** Examines Unit Test the Observation FrameworkMake your iOS 17 view models rock-solidJacob’s Tech TavernJacob Bartlett in the context of Combine & Reactive Programming and Observation & State Management. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Concurrency Recipes](https://github.com/mattmassicotte/ConcurrencyRecipes) — iOS Dev Weekly · Issue 652 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `15th March 2024`
  **NeKI brief:** Collects practical Swift concurrency examples covering isolation, tasks, actors, and Sendable boundaries. Use the repository as a pattern library, adapting each recipe to current Swift 6 diagnostics and your app’s ownership model.
- [Hacking Disneyland’s App to fix a Freeze](https://youtube.com/watch?v=SpHl5_0n3Ps) — iOS Dev Weekly · Issue 652 — Video · Topics: Graphics, Media & Games · Testing
  **Published:** `15th March 2024`
  **NeKI brief:** I really enjoyed Bryce Pauken’s latest video on fixing a bug in the Disney app. I’ve never seen a more straightforward demonstration of the techniques he uses here. 👍
- [released Swift 5.10](https://www.swift.org/blog/swift-5.10-released?ref=createwithswift.com) — Create with Swift · Issue 3 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2024-03-08T16:00:49.000Z`
  **NeKI brief:** Summarises What's new in Swift 5.10 for Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Haptics](https://apps.apple.com/us/app/haptics-test-haptic-feedback/id1474606532) — iOS Dev Tools · iOS Dev tools: Haptics, CodeEdit, Pastepal — Article · Topics: Testing
  **Published:** `2024-02-22T14:00:50.078Z`
  **NeKI brief:** Haptics lets developers configure and trigger built-in haptic feedback variations on iPhone and Apple Watch without creating a demo app. It is a concrete testing aid for tactile interaction design.
- [Automating SwiftUI Accessibility Audits in Xcode 15](https://holyswift.app/xcode-15-new-feature-streamlined-accessibility-audits) — SwiftUI Weekly · SwiftUI Weekly - Issue #176 — Article · Topics: Accessibility · Swift · Xcode
  **Published:** `2024-02-12T08:54:16.360Z`
  **NeKI brief:** Examines Finding SwiftUI accessibility issues automatically in the context of Accessibility and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [iOS Universal links, developer mode, and VPNs](https://tapadoo.com/blog/posts/struggling%20with%20universal%20links) — iOS Dev Weekly · Issue 644 — Article · Topics: Testing
  **Published:** `19th January 2024`
  **NeKI brief:** This won’t help every one of you, but I must include Dermot Daly’s latest blog post here to save days of time and stress for a few of you. Read it now, because he’s setting you up to be the hero when this happens to someone you know! 🦹‍♂️
- [Naming unit tests](https://qualitycoding.org/unit-test-naming?ref=ioscodereview.com) — iOS Code Review · Issue 62 — Article · Topics: Testing
  **Published:** `2024-01-18T12:04:53.000Z`
  **NeKI brief:** Examines Naming unit tests in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📝 Platform-specific release notes with Xcode Cloud](https://www.finnvoorhees.com/words/platform-specific-release-notes-with-xcode-cloud) — iOS CI Newsletter · Issue 33 — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem · Xcode
  **Published:** `2024-01-14T00:00:00.000Z`
  **NeKI brief:** Summarises Platform-specific release notes with Xcode Cloud for App Distribution & Store Operations and Apple Platform Ecosystem. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Flora Damiano](https://www.behance.net/FloraDamiano) — iOS Dev Weekly · Issue 643 — Article · Topics: Apple Platform Ecosystem · Testing
  **Published:** `12th January 2024`
  **NeKI brief:** Flora Damiano's portfolio showcases visual and interaction design work. Use it as a design reference when discussing visual language, illustration, and product presentation rather than as an engineering source.
- [threading torture test](https://github.com/LucasVanDongen/ThreadTortureTests) — iOS Dev Weekly · Issue 642 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `5th January 2024`
  **NeKI brief:** Presents threading torture test for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🥉 A new approach to testing in Swift](https://forums.swift.org/t/a-new-approach-to-testing-in-swift/67425) — iOS CI Newsletter · Issue 32 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2023-12-31T00:00:00.000Z`
  **NeKI brief:** Examines A new macro-based approach to testing in Swift in the context of Macros & Metaprogramming and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Online tool](https://app.quicktype.io/) — iOS Dev Tools · 🔨 Quicktype, RapidAPI, Kintsugi — Article · Topics: Testing
  **Published:** `2023-12-28T14:58:37.485Z`
  **NeKI brief:** Quicktype's web application provides quick model-generation experiments, while its CLI supports generation inside projects. Use it for a fast first pass over JSON payloads, then reproduce and review the result through a pinned local workflow.
- [RapidAPI](https://paw.cloud/) — iOS Dev Tools · 🔨 Quicktype, RapidAPI, Kintsugi — Article · Topics: Networking · Testing
  **Published:** `2023-12-28T14:58:37.485Z`
  **NeKI brief:** Paw is a macOS REST client for composing, testing, and documenting HTTP requests. Use it as historical API-workflow context and compare with maintained tooling before adoption.
- [Bushel](https://getbushel.app/) — iOS Dev Tools · 🔨 Wins, Bushel, Warp — Article · Topics: Testing
  **Published:** `2023-12-21T15:03:29.456Z`
  **NeKI brief:** Bushel presents a product for managing Apple devices or deployment workflows. Follow it for the concrete administration capabilities described on the page, while verifying platform scope and operational prerequisites.
- [Mobile UI testing with Maestro (Swift version)](https://paul-samuels.com/blog/2023/12/13/mobile-ui-testing-with-maestro-swift) — Fatbobman’s Swift Weekly · Issue 11 — Article · Topics: AI Development · Swift · Testing
  **Published:** `2023-12-18T22:00:30.856Z`
  **NeKI brief:** Introduces Maestro-based mobile UI testing for Swift applications, using declarative flows to exercise screens and interactions. Use it when comparing black-box coverage and setup cost with XCTest or XCUITest in a CI pipeline.
- [Testing network calls using URLProtocol](https://arturgruchala.com/testing-network-calls-using) — Fatbobman’s Swift Weekly · Issue 11 — Article · Topics: Cross-Platform & Web · Swift · Testing
  **Published:** `2023-12-18T22:00:30.856Z`
  **NeKI brief:** Uses URLProtocol interception to test network calls without a live server. Follow it when isolating request construction, response decoding, and error handling in deterministic XCTest cases.
- [latest issue of iOS Dev Weekly](https://iosdevweekly.com/issues/640) — iOS CI Newsletter · Issue 31 — Article · Topics: Testing
  **Published:** `2023-12-17T00:00:00.000Z`
  **NeKI brief:** Examines latest issue of iOS Dev Weekly in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Add paywalls in one line of code](https://www.revenuecat.com/docs/paywalls) — iOS Dev Weekly · Issue 640 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `15th December 2023`
  **NeKI brief:** RevenueCat documentation for configuring and presenting in-app paywalls through its SDK and dashboard tooling. Use it when evaluating a subscription implementation, validating entitlement flow choices, or integrating RevenueCat's paywall APIs into an Apple-platform app.
- [Find and Fix Vulnerabilities in your iOS apps](https://www.guardsquare.com/appsweep-mobile-application-security-testing) — iOS Dev Weekly · Issue 639 — Article · Topics: Security & Privacy · Testing
  **Published:** `8th December 2023`
  **NeKI brief:** AppSweep by Guardsquare helps developers automate the mobile app security testing process with fast, free scans. By using AppSweep’s actionable recommendations, developers can improve the security posture of their apps in accordance with security standards…
- [Automating Memory Leak Detection with CI Integration for iOSA solution to automate memory leak detection in iOS DevelopmentLevel Up CodingTuan Hoang (Eric)](https://levelup.gitconnected.com/automating-memory-leak-detection-with-ci-integration-for-ios-380f08a55f0b?ref=ioscodereview.com) — iOS Code Review · Issue 61 — Article · Topics: Developer Tools · Testing
  **Published:** `2023-12-07T13:38:43.000Z`
  **NeKI brief:** Examines Automating Memory Leak Detection with CI Integration for iOSA solution to automate memory leak detection in… in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✨ How and why to use Bazel to build your iOS projects](https://blog.codemagic.io/bazel-how-i-learned-to-stop-worrying-and-love-building-systems) — iOS CI Newsletter · Issue 30 — Article · Topics: Testing
  **Published:** `2023-12-03T00:00:00.000Z`
  **NeKI brief:** Examines How and why to use Bazel to build your iOS projects in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Test your apps in the cloud, fast, with no complicated setup](https://www.testim.io/testim-mobile) — iOS Dev Weekly · Issue 638 — Article · Topics: AI Development · Testing
  **Published:** `1st December 2023`
  **NeKI brief:** Examines Test mobile iOS and Android apps with codeless authoring on real and virtual devices. Execute tests locally or remotely on your device cloud. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Living with flaky tests (temporarily)](https://holyswift.app/unit-test-expected-failures-in-swift?ref=ioscodereview.com) — iOS Code Review · Issue 60 — Article · Topics: Swift · Testing
  **Published:** `2023-11-23T12:38:53.000Z`
  **NeKI brief:** Examines Living with flaky tests (temporarily) in the context of Swift and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Inferno – SwiftUI + Metal](https://www.youtube.com/watch?v=EgzWwgRpUuw) — iOS Dev Weekly · Issue 636 — Video · Topics: Developer Career & Practice · Graphics, Media & Games · Swift
  **Published:** `17th November 2023`
  **NeKI brief:** Builds Metal shaders for SwiftUI effects including recoloring, animated gradients, waves, loupe distortion, and custom transitions. The examples show how fragment shaders receive view-relative data and drive GPU-rendered visual changes.
- [Live Panel Discussion: Mobile App Security Testing for Developers](https://vpdae.com/redirect/tthks72z1qmeaja4jkwn3ij5z0k) — iOS Dev Tools · 🔨 MotionScape, XCTestParametrizedMacro, Swiftly — Article · Topics: Security & Privacy · Testing
  **Published:** `2023-11-16T15:47:07.018Z`
  **NeKI brief:** This VPDAE redirect is an attribution link to an external resource. Resolve it before use, verify the destination and publisher, and assess licensing, privacy, and technical relevance rather than treating the redirect as authoritative content.
- [XCTestParametrizedMacro](https://github.com/PGSSoft/XCTestParametrizedMacro) — iOS Dev Tools · 🔨 MotionScape, XCTestParametrizedMacro, Swiftly — Source repository · Topics: Developer Tools · Macros & Metaprogramming · Testing
  **Published:** `2023-11-16T15:47:07.018Z`
  **NeKI brief:** XCTestParametrizedMacro uses a Swift macro to expand a parameterized test into concrete XCTest cases. Use it to reduce duplicated test bodies while preserving separately reported inputs and failures in an XCTest-based suite.
- [Missing Xcode run test buttons](https://paul-samuels.com/blog/2023/10/24/missing-xcode-run-test-buttons) — iOS Dev Weekly · Issue 635 — Article · Topics: Testing · Xcode
  **Published:** `10th November 2023`
  **NeKI brief:** Troubleshoots missing Xcode Run and Test controls by tracing scheme and project configuration, a focused diagnostic checklist for broken local test workflows.
- [Swift Algorithms - split an array into chunks, and more](https://www.swift.org/blog/swift-algorithms?ref=ioscodereview.com) — iOS Code Review · Issue 59 — Article · Topics: Performance · Swift · Testing
  **Published:** `2023-11-09T13:26:49.000Z`
  **NeKI brief:** Examines Swift Algorithms - split an array into chunks, and more in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Breadcrumbs](https://github.com/icanzilb/Breadcrumbs) — iOS Dev Weekly · Issue 633 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `27th October 2023`
  **NeKI brief:** Presents breadcrumbs for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SwiftHub](https://apps.apple.com/us/app/swifthub-learn-build-share/id1539940969) — iOS Dev Tools · 🔨 SwiftHub, WishKit, Presentify — Podcast · Topics: Developer Community & Business · Swift · Testing
  **Published:** `2023-10-26T14:13:35.621Z`
  **NeKI brief:** SwiftHub aggregates Swift articles, books, podcasts, documentation, videos, and community questions in one discovery app. Use it as a curated learning index, not as authoritative framework documentation.
- [Writing better unit tests](https://blog.devgenius.io/writing-good-unit-tests-2158be9ee82d?ref=ioscodereview.com) — iOS Code Review · Issue 58 — Article · Topics: Testing
  **Published:** `2023-10-26T11:38:39.000Z`
  **NeKI brief:** Examines Writing better unit tests in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Introducing Insights](https://revealapp.com/news/introducing-insights-and-new-pricing) — iOS Dev Weekly · Issue 632 — Article · Topics: Accessibility · Testing
  **Published:** `20th October 2023`
  **NeKI brief:** Reveal has some big news for their app and a significant step forward for proactive accessibility testing. I think the key point from their announcement is this:
- [Senior iOS Developer at Xgrid](https://www.xgrid.co/open-positions?jobId=WrsuE00eyuJ8) — iOS Dev Tools · 🔨 Introducing Trace, Boop, FileKit — Article · Topics: Testing
  **Published:** `2023-10-12T15:37:25.698Z`
  **NeKI brief:** This Xgrid careers link advertises a specific open position. Use it as a hiring lead, verifying the role, location, contract, technology expectations, and current availability directly through Xgrid’s official recruitment process.
- [Demystifying AttributeGraph Behind SwiftUI](https://kyleye.top/posts/demystify-attributegraph-1) — Fatbobman’s Swift Weekly · Issue 1 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2023-10-09T14:00:25.178Z`
  **NeKI brief:** Investigates SwiftUI update behavior through AttributeGraph internals and debugging observations. Use it to form performance hypotheses about dependency propagation, while treating the implementation details as private and version-sensitive rather than supported API.
- [Senior iOS Engineer at Flo Health](https://boards.greenhouse.io/flohealth/jobs/5675877003) — iOS Dev Tools · 🔨 Introducing ClyAppIcon, Keyboard Cowboy, ASO — Article · Topics: Testing
  **Published:** `2023-10-05T14:01:05.650Z`
  **NeKI brief:** This Flo Health listing describes a senior iOS engineering opportunity at a health-app company. It is a career lead rather than a technical resource and should normally remain excluded from the knowledge index.
- [How to use the new inspector SwiftUI view modifier](https://dimillian.medium.com/how-to-use-the-new-inspector-swiftui-view-modifier-9cefb8353beb) — SwiftUI Weekly · SwiftUI Weekly - Issue #161 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2023-09-25T21:58:53.226Z`
  **NeKI brief:** Shows the SwiftUI inspector modifier for presenting supplemental controls alongside a view. Useful when adding platform-appropriate inspector panels while reasoning about visibility, content, and state-driven presentation.
- [actions/checkout](https://github.com/actions/checkout) — iOS CI Newsletter · Issue 25 — Source repository · Topics: Developer Tools · Testing
  **Published:** `2023-09-24T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for @actions/checkout (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [actions/upload-artifact](https://github.com/actions/upload-artifact) — iOS CI Newsletter · Issue 25 — Source repository · Topics: Developer Tools · Testing
  **Published:** `2023-09-24T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for @actions/upload-artifact (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [vision document](https://github.com/apple/swift-testing/blob/main/Documentation/Vision.md) — iOS Dev Weekly · Issue 628 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `22nd September 2023`
  **NeKI brief:** Examines A modern, expressive testing package for Swift. Contribute to swiftlang/swift-testing development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Statused](https://statused.com/?=iosdevtools) — iOS Dev Tools · Introducing RemafoX, Statused, I18n Studio — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `2023-09-21T12:20:19.663Z`
  **NeKI brief:** This Statused URL is the same status-monitoring resource with a newsletter query parameter. Follow the canonical page for concrete incident-visibility behavior; the query variant adds no separate technical content.
- [Senior iOS Developer at Hatch](https://boards.greenhouse.io/hatchcareers/jobs/4281699006?gh_src=cab1f41d6us%3Futm_source%3Diosdevtools.substack.com) — iOS Dev Tools · Introducing RemafoX, Statused, I18n Studio — Article · Topics: Developer Career & Practice · Testing
  **Published:** `2023-09-21T12:20:19.663Z`
  **NeKI brief:** This Hatch listing is a company job-board page containing current openings and a product-development role. It is recruitment material, not technical reading, and should normally remain excluded from the knowledge index.
- [Junior iOS Developer at Experian](https://www.wayup.com/i-Information-Services-j-iOS-Developer-Intern-Experian-733920046833399) — iOS Dev Tools · Introducing iOS Security Suite, AspirinShot, Arkana — Article · Topics: Testing
  **Published:** `2023-09-14T12:30:13.346Z`
  **NeKI brief:** This WayUp page lists an iOS developer internship at Experian. It is recruitment material rather than technical reading and should normally be excluded from the knowledge index.
- [iOS Mobile Developer at Globant](https://career.globant.com/job/Barcelona-IOS-Mobile-Developer-Barc/540106917) — iOS Dev Tools · Introducing iOS Security Suite, AspirinShot, Arkana — Article · Topics: Developer Career & Practice · Objective-C & Cocoa · Testing
  **Published:** `2023-09-14T12:30:13.346Z`
  **NeKI brief:** This Globant page advertises an iOS mobile developer position in Barcelona. It is a career listing rather than technical reading and should normally be excluded from the knowledge index.
- [Paywalls Made Easy](https://www.revenuecat.com/blog/growth/introducing-revenuecat-paywalls) — iOS Dev Weekly · Issue 626 — Article · Topics: Combine & Reactive Programming · Testing
  **Published:** `8th September 2023`
  **NeKI brief:** Introduces RevenueCat Paywalls as a way to configure and iterate subscription purchase screens without shipping every presentation change in app code. Useful for separating paywall experimentation from entitlement and transaction logic.
- [Mid-level iOS Developer at Gumtree](https://clientapps.jobadder.com/31874/gumtree-group-australia/532485/mid-level-ios-developer) — iOS Dev Tools · 🔨 Introducing Snapshots, BuildSwitcher, SwiftFormat — Article · Topics: Testing
  **Published:** `2023-09-07T13:05:06.561Z`
  **NeKI brief:** This Gumtree Group listing describes a mid-level iOS developer role in Australia. It is a hiring lead rather than technical reading and should normally remain excluded from the knowledge index.
- [guard](https://github.com/guard/guard) — iOS Dev Weekly · Issue 625 — Source repository · Topics: Developer Tools · Testing
  **Published:** `1st September 2023`
  **NeKI brief:** The page covers “guard” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Swift Typo Detector](https://www.manu.show/2023-08-30-swift-typo-detector) — iOS Dev Weekly · Issue 625 — Article · Topics: Swift · Testing
  **Published:** `1st September 2023`
  **NeKI brief:** Introduces a tool that collects spelling mistakes across a Swift codebase rather than relying only on Xcode’s inline checker. Useful for adding a lightweight documentation-and-comments quality pass to CI or a pre-release maintenance workflow.
- [iOS Developer at Luxoft](https://career.luxoft.com/job/ios-developer/359759) — iOS Dev Tools · 🔨 Introducing OmniPrompt, Xcodes, Rollbar — Article · Topics: Developer Career & Practice · Product Design · Testing
  **Published:** `2023-08-24T13:00:52.825Z`
  **NeKI brief:** This Luxoft page advertises an iOS developer position. It is recruitment material rather than a technical resource and should normally be excluded from the knowledge index.
- [iOS Native Developer at Clevertech](https://clevertech.biz/remote-jobs/i-os-mobile-developer) — iOS Dev Tools · 🔨 Introducing OmniPrompt, Xcodes, Rollbar — Article · Topics: Testing
  **Published:** `2023-08-24T13:00:52.825Z`
  **NeKI brief:** This Clevertech page advertises an iOS developer position in a remote-work context. It is recruitment material rather than technical reading and should normally be excluded from the knowledge index.
- [Automating Memory Leak Detection with XCTest](https://qualitycoding.org/swift-memory-leak-detection-xctest) — iOS Dev Weekly · Issue 623 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `18th August 2023`
  **NeKI brief:** Explores Automating Memory Leak Detection with XCTest, focusing on what a clever technique written up by dan torres for. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Swift URL absoluteString versus path](https://www.jessesquires.com/blog/2023/08/17/swift-url-absolutestring-path) — iOS Dev Weekly · Issue 623 — Article · Topics: Swift · Testing
  **Published:** `18th August 2023`
  **NeKI brief:** Explores Swift URL absoluteString versus path, focusing on when is a url, not a url? when it’s a file url. jesse squires explains. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Senior iOS Developer jobs at Kiwi.com](https://jobs.kiwi.com/jobs?q=ios) — iOS Dev Tools · 🔨 Introducing Charts, IQKeyboardManager, SDWebImage — Article · Topics: Testing
  **Published:** `2023-08-17T12:00:28.327Z`
  **NeKI brief:** This Kiwi.com page lists current senior iOS developer job openings. It is recruitment material rather than technical reading and should normally remain excluded from the knowledge index.
- [Technical Lead at HLCTech](https://www.hcltech.com/jobs/technical-lead-29) — iOS Dev Tools · 🔨 Introducing SnapKit, SwiftyJSON, RxSwift — Article · Topics: Testing
  **Published:** `2023-08-10T11:11:05.792Z`
  **NeKI brief:** This HCLTech page advertises a technical-lead job opportunity. It is recruitment material rather than technical reading and should normally be excluded from the knowledge index.
- [iOS Developer at TUI](https://careers.tuigroup.com/job/121911_en) — iOS Dev Tools · 🔨 Introducing SnapKit, SwiftyJSON, RxSwift — Article · Topics: Developer Career & Practice · Testing
  **Published:** `2023-08-10T11:11:05.792Z`
  **NeKI brief:** This TUI careers page provides a company job listing for an iOS developer role. It is recruitment material rather than technical reading and should normally be excluded from the knowledge index.
- [5 iOS job opportunities at Orange Quarter](https://orange-quarter.com/jobs?_search=ios%3Futm_source%3Diosdevtools.substack.com) — iOS Dev Tools · 🔨 Introducing SnapKit, SwiftyJSON, RxSwift — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `2023-08-10T11:11:05.792Z`
  **NeKI brief:** This Orange Quarter page aggregates iOS job opportunities. It is recruitment material rather than technical reading and should normally be excluded from the knowledge index.
- [Xcode Search Scopes](https://xcode.tips/search-scopes) — iOS Dev Weekly · Issue 621 — Article · Topics: Objective-C & Cocoa · Swift · Xcode
  **Published:** `4th August 2023`
  **NeKI brief:** Explores Xcode Search Scopes, focusing on i’m a fan of the xcode feature in this latest. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [🔐 How to pass environment variables to Xcode from the CI](https://testableapple.com/xctest-credentials-management) — iOS CI Newsletter · Issue 21 — Article · Topics: Developer Career & Practice · Testing · Xcode
  **Published:** `2023-07-31T00:00:00.000Z`
  **NeKI brief:** Walks through how to pass environment variables to Xcode from the CI, with practical context for Developer Career & Practice and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Qonto](https://qonto.com/en) — iOS CI Newsletter · Issue 21 — Article · Topics: CI/CD & Automation · Testing
  **Published:** `2023-07-31T00:00:00.000Z`
  **NeKI brief:** Examines Qonto in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [a lab](https://www.david-smith.org/blog/2023/07/27/vision-lab-tips) — iOS Dev Weekly · Issue 620 — Article · Topics: Spatial Computing · Testing
  **Published:** `28th July 2023`
  **NeKI brief:** I won’t go into detail about what Apple announced regarding testing visionOS apps on Vision Pro hardware this week, as I’m sure you’ve already read about it in their announcement article. You’ve also almost certainly already applied for a lab, a developer…
- [Why you should use OSLog in 2023](https://samwize.com/2023/07/25/why-you-should-use-oslog-in-2023) — iOS Dev Weekly · Issue 620 — Article · Topics: Testing
  **Published:** `28th July 2023`
  **NeKI brief:** Explores Why you should use OSLog in 2023, focusing on it’s taken a while to get here, but junda ong. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [swift-unidirectional-flow](https://github.com/mecid/swift-unidirectional-flow) — SwiftUI Weekly · SwiftUI Weekly - Issue #150 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2023-07-10T08:48:10.425Z`
  **NeKI brief:** Explains Unidirectional flow implemented using the latest Swift Generics and Swift Concurrency features. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [LocationSimulator - Your On-Demand iOS Location Testing Suite](https://github.com/utmapp/UTM) — iOS Dev Tools · 🔨 Audio Alchemy & Virtual Ventures! — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2023-07-06T14:06:48.701Z`
  **NeKI brief:** UTM virtualizes or emulates operating systems on Apple platforms. Follow its source for concrete virtual-machine configuration, hardware acceleration, and device integration, while checking performance and supported guest systems.
- [🔨 Modifying Xcode project files programmatically](https://testableapple.com/managing-xcode-project-files-programmatically) — iOS CI Newsletter · Issue 19 — Article · Topics: Testing · Xcode
  **Published:** `2023-07-02T00:00:00.000Z`
  **NeKI brief:** Examines Modifying Xcode project files programmatically in the context of Testing and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Trailing label TextField](https://www.magnuskahr.dk/posts/2023/05/swiftui-trailing-label-textfield) — iOS Dev Weekly · Issue 616 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `30th June 2023`
  **NeKI brief:** Shows SwiftUI layout techniques that keep a unit suffix or domain label visually attached to an editable TextField. Useful when designing structured input without turning the label into placeholder text or losing alignment as the value changes.
- [Nuke - Efficient Image Handling for Swift](https://github.com/tuist/tuist) — iOS Dev Tools · 🔨 It's Clipboard Magic (and Other Stuff) — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `2023-06-29T13:51:11.661Z`
  **NeKI brief:** Tuist declares Xcode projects, targets, dependencies, and automation in Swift manifests, then generates workspace artifacts. Use it to centralize large-project configuration and speed team onboarding, with generated files treated as derived output.
- [On skipping tests](https://www.wwdcnotes.com/notes/wwdc20/10164?ref=ioscodereview.com) — iOS Code Review · Issue 51 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `2023-06-22T13:14:57.000Z`
  **NeKI brief:** Examines On skipping tests in the context of Apple Platform Ecosystem and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📱 Comparing build distribution services](https://www.runway.team/blog/comparing-the-top-pre-production-and-beta-app-distribution-tools) — iOS CI Newsletter · Issue 18 — Article · Topics: Testing
  **Published:** `2023-06-18T00:00:00.000Z`
  **NeKI brief:** Examines Comparing build distribution services in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [A better way to distribute mobile builds](https://www.runway.team/features/build-distro) — iOS Dev Weekly · Issue 613 — Article · Topics: Testing
  **Published:** `9th June 2023`
  **NeKI brief:** Runway Build Distribution automates mobile build delivery to testers and stakeholders. Use it to evaluate release-pipeline handoffs, signing boundaries, auditability, and whether distribution automation fits existing CI controls.
- [If you want a fast and easy way of updating the version for these built-in actions on all your workflows, make sure you check out this article](https://blog.eidinger.info/why-and-how-to-adopt-actionscheckoutv3-in-your-github-action-workflow) — iOS CI Newsletter · Issue 16 — Article · Topics: Developer Tools · Testing
  **Published:** `2023-05-21T00:00:00.000Z`
  **NeKI brief:** Examines actions/checkout GitHub action updated! in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Scriptless test automation for mobile](https://www.waldo.com/blog/how-scripts-test-your-app) — iOS Dev Weekly · Issue 610 — Article · Topics: Testing
  **Published:** `19th May 2023`
  **NeKI brief:** Explores Scriptless test automation for mobile, focusing on scripted test automation can be a pain to implement, especially. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [🆕 GitHub Actions: macOS 13 available!](https://github.blog/changelog/2023-04-24-github-actions-macos-13-is-now-available) — iOS CI Newsletter · Issue 15 — Article · Topics: Developer Tools · macOS & AppKit · Personal Essays
  **Published:** `2023-05-07T00:00:00.000Z`
  **NeKI brief:** Examines GitHub Actions: macOS 13 available! in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔒 Try GitHub’s new code-scanning support for Swift now!](https://forums.swift.org/t/beta-testers-wanted-get-a-sneak-peek-at-github-s-code-scanning-support-for-swift/64632) — iOS CI Newsletter · Issue 15 — Article · Topics: Developer Tools · Security & Privacy · Swift
  **Published:** `2023-05-07T00:00:00.000Z`
  **NeKI brief:** Examines Try GitHub’s new code-scanning support for Swift now! in the context of Developer Tools and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Implementing reachability](https://www.avanderlee.com/swift/optimizing-network-reachability?ref=ioscodereview.com) — iOS Code Review · Issue 47 — Article · Topics: Networking · Swift
  **Published:** `2023-04-28T10:30:39.000Z`
  **NeKI brief:** Uses NWPathMonitor to observe connectivity without treating reachability as proof that a request will succeed. Useful for gating retries or UI hints while keeping the server response authoritative.
- [Speedrun Design](https://www.david-smith.org/blog/2023/04/24/design-notes-35) — iOS Dev Weekly · Issue 607 — Article · Topics: Swift · Testing
  **Published:** `28th April 2023`
  **NeKI brief:** Builds a SwiftUI heart-rate-zone view as a compact design exercise, exposing the visual decisions behind a data-driven display. It is useful for studying how a constrained, real-world metric can become a readable custom SwiftUI component.
- [Why Don’t A/B Tests Add Up?](https://www.lukew.com/ff/entry.asp?2012=) — iOS Dev Weekly · Issue 607 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `28th April 2023`
  **NeKI brief:** Examines LukeW Ideation + Design provides resources for mobile and Web product design and strategy including presentations, workshops, articles, books and more on usability, interaction des. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [whole talk is worth watching](https://youtu.be/mAiNdU1go1A) — iOS Dev Weekly · Issue 607 — Video · Topics: AI Development · Graphics, Media & Games · Testing
  **Published:** `28th April 2023`
  **NeKI brief:** The YouTube page provides the publicly viewable full talk recommended by the newsletter and its associated metadata.
- [🏉 A behind-the-scenes look into Rugby’s latest update](https://swiftyfinch.github.io/en/2023-04-22-rugby-remastered) — iOS CI Newsletter · Issue 14 — Article · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2023-04-23T00:00:00.000Z`
  **NeKI brief:** Examines A behind-the-scenes look into Rugby’s latest update in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Fast track mobile test automation](https://www.waldo.com/features/test-builder) — iOS Dev Weekly · Issue 606 — Article · Topics: Testing
  **Published:** `21st April 2023`
  **NeKI brief:** Presents Fast track mobile test automation, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Preparing my app for Swift 6](https://www.fline.dev/preparing-for-swift-6) — iOS Dev Weekly · Issue 606 — Article · Topics: Swift · Testing
  **Published:** `21st April 2023`
  **NeKI brief:** Describes enabling Swift 6 language mode in Xcode projects and SwiftPM modules before a full migration is forced. Useful for planning incremental adoption, discovering strict-concurrency diagnostics early, and isolating migration work by module.
- [Canopy for CloudKit](https://blog.justtact.com/canopy) — iOS Dev Weekly · Issue 605 — Article · Topics: Testing
  **Published:** `14th April 2023`
  **NeKI brief:** The article introduces Canopy for CloudKit and explains how the tool supports development with Apple's CloudKit services.
- [Live App Store & TestFlight review times from Runway](https://www.runway.team/appreviewtimes) — iOS Dev Weekly · Issue 604 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `7th April 2023`
  **NeKI brief:** Explores Live App Store & TestFlight review times from Runway, focusing on get a pulse check on current average review times, beta. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [announced their support for the Swift Package Index](https://www.swift.org/blog/swift-package-index-developer-spotlight) — iOS Dev Weekly · Issue 602 — Article · Topics: App Intents & System Surfaces · Swift · Swift Package Manager
  **Published:** `24th March 2023`
  **NeKI brief:** Explores this blog post, focusing on you may have already seen the latest post on the. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [#1 in Developer Tools on Product Hunt](https://www.waldo.com/sessions) — iOS Dev Weekly · Issue 602 — Article · Topics: Testing
  **Published:** `24th March 2023`
  **NeKI brief:** Examines Accelerate mobile app testing with our comprehensive solutions. Ensure flawless performance across devices. Learn about our mobile testing solutions. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [bliki: GivenWhenThena bliki entry for GivenWhenThenmartinfowler.comMartin Fowler](https://martinfowler.com/bliki/GivenWhenThen.html?ref=ioscodereview.com) — iOS Code Review · Issue 44 — Article · Topics: Cross-Platform & Web · Testing
  **Published:** `2023-03-02T12:48:03.000Z`
  **NeKI brief:** Examines bliki: GivenWhenThena bliki entry for GivenWhenThenmartinfowler.comMartin Fowler in the context of Cross-Platform & Web and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [The making of Ice Cubes](https://dimillian.medium.com/the-making-of-ice-cubes-an-open-source-swiftui-mastodon-client-45ebea5cf6b6) — iOS Dev Weekly · Issue 598 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `24th February 2023`
  **NeKI brief:** Presents a concrete implementation of The making of Ice Cubes, an open source, SwiftUI Mastodon client. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Reliable mobile tests and actionable results in a fraction of the time](https://app.waldo.com/signup) — iOS Dev Weekly · Issue 597 — Article · Topics: Developer Tools · Testing
  **Published:** `17th February 2023`
  **NeKI brief:** Explores Reliable mobile tests and actionable results in a fraction of the time, focusing on developers deserve to ship releases with confidence. waldo helps teams. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [KeepSafe has saved +1000 hours](https://www.waldo.com/customer-stories/keepsafe) — iOS Dev Weekly · Issue 597 — Article · Topics: Developer Tools · Testing
  **Published:** `17th February 2023`
  **NeKI brief:** Explores KeepSafe has saved +1000 hours, focusing on stop spending time reproducing issues discovered during testing, and start. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Two ways to mock in tests](https://mdb1.github.io/2023-02-13-enhancing-testability-with-protocols?ref=ioscodereview.com) — iOS Code Review · Issue 43 — Article · Topics: Developer Tools · Testing
  **Published:** `2023-02-14T12:18:23.000Z`
  **NeKI brief:** Examines Two ways to mock in tests in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [GitHub merge queues are now on public beta](https://github.blog/changelog/2023-02-08-pull-request-merge-queue-public-beta) — iOS CI Newsletter · Issue 9 — Article · Topics: Developer Tools · Testing
  **Published:** `2023-02-12T00:00:00.000Z`
  **NeKI brief:** Examines Pull request merge queue (public beta) | GitHub ChangelogPull request merge queue (public beta)The GitHub Blog in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Beautifying your CI’s test results](https://testableapple.com/beautifying-xctest-results) — iOS CI Newsletter · Issue 9 — Article · Topics: Testing
  **Published:** `2023-02-12T00:00:00.000Z`
  **NeKI brief:** Examines Beautifying your CI’s test results in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [xcpretty](https://github.com/xcpretty/xcpretty) — iOS CI Newsletter · Issue 9 — Source repository · Topics: Developer Tools · Testing
  **Published:** `2023-02-12T00:00:00.000Z`
  **NeKI brief:** xcpretty reformats xcodebuild output into readable build, test, and failure summaries and can emit CI-friendly reports. Use it when raw compiler logs obscure the actionable failure, while retaining the original log as diagnostic evidence.
- [xcmonkey](https://github.com/alteral/xcmonkey) — iOS CI Newsletter · Issue 8 — Source repository · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `2023-01-29T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for xcmonkey, relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [Disconnect your app from unit testing](https://samwize.com/2023/01/18/disconnect-your-app-from-unit-testing) — iOS Dev Weekly · Issue 594 — Article · Topics: Testing
  **Published:** `27th January 2023`
  **NeKI brief:** The article explains how to disconnect an application from unit testing and discusses the relevant Xcode project configuration.
- [Stress testing iOS apps](https://testableapple.com/note-36) — iOS CI Newsletter · Issue 7 — Article · Topics: Testing
  **Published:** `2023-01-15T00:00:00.000Z`
  **NeKI brief:** Examines Stress testing iOS apps in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Running audio/video UI tests on CI](https://www.kubilayerdogan.net/xctest-fixing-audio-video-ui-tests-on-your-ci-cd) — iOS CI Newsletter · Issue 7 — Article · Topics: Graphics, Media & Games · Personal Essays · Testing
  **Published:** `2023-01-15T00:00:00.000Z`
  **NeKI brief:** Examines Running audio/video UI tests on CI in the context of Graphics, Media & Games and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Testing Swift command-line tools](https://blog.eidinger.info/test-your-command-line-tool-in-xcode) — iOS CI Newsletter · Issue 7 — Article · Topics: Objective-C & Cocoa · Swift · Testing
  **Published:** `2023-01-15T00:00:00.000Z`
  **NeKI brief:** Examines Testing Swift command-line tools in the context of Objective-C & Cocoa and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [The Tyranny of the Churn Equation](https://www.david-smith.org/blog/2023/01/12/churn) — iOS Dev Weekly · Issue 592 — Article · Topics: Testing
  **Published:** `13th January 2023`
  **NeKI brief:** Presents The Tyranny of the Churn Equation, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Better XCTest failure messages](https://qualitycoding.org/unit-test-optionals-swift?ref=ioscodereview.com) — iOS Code Review · Issue 40 — Article · Topics: Swift · Testing
  **Published:** `2023-01-05T13:13:42.000Z`
  **NeKI brief:** Examines Better XCTest failure messages in the context of Swift and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Walk the Line: iOS Account Deletion](https://steamclock.com/blog/2022/12/ios-account-deletion) — iOS Dev Weekly · Issue 589 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `16th December 2022`
  **NeKI brief:** I enjoyed every word of this post from Nick Wilkinson on the new account deletion rule and how tricky it is for both developers and the App Store review team. During the latest “Ask Apple” event, he put some questions to the review team, then kindly took the…
- [Repeato 🤝 Bitrise](https://blog.bitrise.io/post/the-repeato-bitrise-verified-step-codeless-ui-testing-for-mobile-apps) — iOS CI Newsletter · Issue 4 — Article · Topics: Testing
  **Published:** `2022-12-04T00:00:00.000Z`
  **NeKI brief:** Examines Repeato 🤝 Bitrise in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [launch blog post](https://trycombine.com/posts/datatile-for-simulator-public-beta-on-testflight-now) — iOS Dev Weekly · Issue 587 — Article · Topics: App Distribution & Store Operations · Combine & Reactive Programming · Developer Tools
  **Published:** `2nd December 2022`
  **NeKI brief:** Explores launch blog post, focusing on the article discusses don’t know about you, but i still. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Mobile Testing Made Easy](https://www.waldo.com/free-trial) — iOS Dev Weekly · Issue 586 — Article · Topics: Testing
  **Published:** `25th November 2022`
  **NeKI brief:** Explores Mobile Testing Made Easy, focusing on waldo is end-to-end mobile testing done right. easily create and. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Bidirectional collection view with orthogonalScrollingBehavior](https://arturgruchala.com/bidirectional-collection-view-with-orthogonalscrollingbehavior) — iOS Dev Weekly · Issue 580 — Article · Topics: Testing
  **Published:** `14th October 2022`
  **NeKI brief:** Explores Bidirectional collection view with orthogonalScrollingBehavior, focusing on i’ll let artur gruchała introduce his latest post. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [His latest post covers IOS 16](https://blog.timac.org/2022/1005-state-of-swift-and-swiftui-ios16) — iOS Dev Weekly · Issue 579 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `7th October 2022`
  **NeKI brief:** Explores His latest post covers IOS 16, focusing on his latest post covers ios 16, and the results start. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [latest article](https://artandscienceofcoding.com/science/kmm-for-ios-engineers) — iOS Dev Weekly · Issue 577 — Article · Topics: Swift · Swift Package Manager · Testing
  **Published:** `23rd September 2022`
  **NeKI brief:** Explores latest article, focusing on the article discusses had an email from derek lee this week informing me about his latest article on getting started with kotlin. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform.html) — iOS Dev Weekly · Issue 577 — Article · Topics: Cross-Platform & Web · Swift · Swift Package Manager
  **Published:** `23rd September 2022`
  **NeKI brief:** Documents Kotlin Multiplatform and its shared-code model. Useful for comparing cross-platform sharing boundaries with native UI and platform integration requirements in an Apple-platform project.
- [Stop Xcode 14 betas draining your battery](https://blog.nihongo-app.com/stop-xcode-14-beta-from-pegging-cpu) — iOS Dev Weekly · Issue 573 — Article · Topics: Testing · Xcode
  **Published:** `26th August 2022`
  **NeKI brief:** Explores Stop Xcode 14 betas draining your battery, focusing on have you noticed your ios simulator slowing down or taking. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [How to Make Custom Test Assertions in Swift](https://qualitycoding.org/swift-test-assertions) — iOS Dev Weekly · Issue 573 — Article · Topics: Swift · Testing
  **Published:** `26th August 2022`
  **NeKI brief:** Explores How to Make Custom Test Assertions in Swift, focusing on xctest has a good set of assertions that are enough. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Difference](https://github.com/krzysztofzablocki/Difference?ref=ioscodereview.com) — iOS Code Review · Issue 30 — Source repository · Topics: Developer Tools · Testing
  **Published:** `2022-08-25T11:13:00.000Z`
  **NeKI brief:** Provides the source and change history for the Difference library, relevant to Developer Tools and Foundation & Data Formats. Inspect its implementation, open issues, and release state before adopting the approach.
- [TDD Is About Writing Counter-Factual Statements](https://christiantietze.de/posts/2022/07/tdd-writing-counter-factual-statements) — iOS Dev Weekly · Issue 569 — Article · Topics: Testing
  **Published:** `29th July 2022`
  **NeKI brief:** Examines Writing unit tests first, in the manner of test-driven development, is some kind of "wishful programming": you create a counter-factual situation in the test code, e.g. o. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [How to test custom Codable initializer | Danijela's blog](https://danijelavrzan.com/posts/2022/07/how-to-test-custom-codable?ref=ioscodereview.com) — iOS Code Review · Issue 28 — Article · Topics: Foundation & Data Formats · Testing
  **Published:** `2022-07-28T11:12:02.000Z`
  **NeKI brief:** Walks through how to test custom Codable initializer | Danijela's blog, with practical context for Foundation & Data Formats and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Scalable Apple silicon M1 in the cloud, for your iOS CI/CD by Bitrise](https://www.bitrise.io/why/technologies/virtualized-m1-environment) — iOS Dev Weekly · Issue 565 — Article · Topics: CI/CD & Automation · Testing
  **Published:** `1st July 2022`
  **NeKI brief:** Explores Scalable Apple silicon M1 in the cloud, for your iOS CI/CD by Bitrise, focusing on accelerate your transition to apple silicon through our fully virtualized,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [via Docker and VS Code development containers](https://finestructure.co/blog/2022/6/9/trying-new-swift-features-on-linux-via-vs-code-dev-containers) — iOS Dev Weekly · Issue 562 — Article · Topics: Apple Platform Ecosystem · Product Design · Swift
  **Published:** `10th June 2022`
  **NeKI brief:** Explores wrote a simple tutorial covering this feature, focusing on of course, xcode also supports all these features! so why. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Swift Snippets](https://github.com/apple/swift-evolution/blob/main/proposals/0356-swift-snippets.md) — iOS Dev Weekly · Issue 560 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `27th May 2022`
  **NeKI brief:** Explores integration with DocC, focusing on the article discusses don’t link to swift evolution proposals often,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Unit testing: The pragmatic guide on where to start | Marina Gornostaeva](https://hybridcattt.com/blog/start-testing-pragmatic-guide?ref=ioscodereview.com) — iOS Code Review · Issue 23 — Article · Topics: Testing
  **Published:** `2022-05-19T11:03:01.000Z`
  **NeKI brief:** Examines Unit testing: The pragmatic guide on where to start | Marina Gornostaeva in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Jesse Squires’ recent blog post](https://www.jessesquires.com/blog/2022/04/17/quick-5-released) — iOS Dev Weekly · Issue 555 — Article · Topics: Swift · Testing
  **Published:** `22nd April 2022`
  **NeKI brief:** I was inspired to write about this by Jesse Squires’ recent blog post covering the release of Quick 5.0, with significant fixes and enhancements to the BDD Swift testing framework.
- [read this post](https://tidbits.com/2022/04/08/apples-app-store-stubbornness-may-be-ioss-greatest-security-vulnerability) — iOS Dev Weekly · Issue 554 — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `15th April 2022`
  **NeKI brief:** Examines Apple’s App Store helped make iPads and iPhones the most secure consumer-focused computers ever created. But Apple’s opaque policy enforcement and payment restrictions are now moti. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Building Ramps, not Walls](https://blog.curtisherbert.com/slopes-diaries-42-building-ramps-not-walls) — iOS Dev Weekly · Issue 554 — Article · Topics: Testing
  **Published:** `15th April 2022`
  **NeKI brief:** Presents Building Ramps, not Walls, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [we’ve had confirmation from Apple](https://techcrunch.com/2022/04/05/apple-pilot-tests-feature-that-allows-developers-to-automatically-charge-users-for-subscription-price-increases) — iOS Dev Weekly · Issue 553 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `8th April 2022`
  **NeKI brief:** Last week, the custom, automated subscription change people saw in Disney+ was surrounded by speculation. This week, we’ve had confirmation from Apple via Sarah Perez at TechCrunch:
- [Run iOS builds on M1, Intel or both with Orka](https://www.macstadium.com/orka) — iOS Dev Weekly · Issue 553 — Article · Topics: Combine & Reactive Programming · Testing
  **Published:** `8th April 2022`
  **NeKI brief:** Explores Accelerate Your iOS DevOps with Granular VM Control in Orka, focusing on orka 2.0 is now available and includes support for macos. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Injection](http://johnholdsworth.com/injection.html) — iOS Dev Weekly · Issue 553 — Article · Topics: Cross-Platform & Web · Testing
  **Published:** `8th April 2022`
  **NeKI brief:** Explores Injection II, the App in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [accompanying blog post](https://merowing.info/2022/04/hot-reloading-in-swift) — iOS Dev Weekly · Issue 553 — Article · Topics: Swift · Testing
  **Published:** `8th April 2022`
  **NeKI brief:** Explores accompanying blog post, focusing on i’ve linked to john holdsworth’s injection app several times in. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Xcodes.app](https://github.com/RobotsAndPencils/XcodesApp) — iOS Dev Weekly · Issue 552 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `1st April 2022`
  **NeKI brief:** Explores Xcodes.app, focusing on the last time i mentioned xcodes, i was still using xcinfo. that changed recently with some fantastic improvements to xcodes.app. especially in. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [latest release](https://github.com/RobotsAndPencils/XcodesApp/releases/tag/v1.3.1b11) — iOS Dev Weekly · Issue 552 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `1st April 2022`
  **NeKI brief:** Explores latest release, focusing on the last time i mentioned xcodes, i was still using xcinfo. that changed recently with some fantastic improvements to xcodes.app. especially in. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [tirelessly maintained since 2015](https://github.com/realm/SwiftLint/graphs/contributors) — iOS Dev Weekly · Issue 551 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `25th March 2022`
  **NeKI brief:** Explores tirelessly maintained since 2015, focusing on the article discusses don’t link to swiftlint enough in this. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Manipulating in-flight networking requests and responses](https://tanaschita.com/20220307-manipulating-network-requests-and-responses-with-charles) — iOS Dev Weekly · Issue 549 — Article · Topics: Developer Tools · Networking · Personal Essays
  **Published:** `11th March 2022`
  **NeKI brief:** Examines Learn how to use Charles breakpoints tool to change network data and test your iOS application. The breakpoints tool lets us intercept and manipulate requests and responses before. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Better performance with canvas in SwiftUI](https://swdevnotes.com/swift/2022/better-performance-with-canvas-in-swiftui) — iOS Dev Weekly · Issue 548 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `4th March 2022`
  **NeKI brief:** Explores Better performance with canvas in SwiftUI, focusing on the article discusses enjoyed this article from eric callanan on. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Ready to move your iOS builds to M1?](https://www.macstadium.com/transitioning-from-intel-to-apple-silicon) — iOS Dev Weekly · Issue 544 — Article · Topics: Testing
  **Published:** `4th February 2022`
  **NeKI brief:** Explores Transitioning from Intel to Apple Silicon, focusing on not sure how your mac builds or tests will be. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [How to solve a data race](https://www.avanderlee.com/swift/thread-sanitizer-data-races?ref=ioscodereview.com) — iOS Code Review · Issue 15 — Article · Topics: Concurrency · Swift
  **Published:** `2022-01-27T11:57:44.000Z`
  **NeKI brief:** Shows how Thread Sanitizer instruments Swift tests and apps to detect conflicting memory accesses, then interprets reports. It is a practical diagnostic for races that rarely reproduce.
- [the official Unicode documentation](http://unicode.org/reports/tr35/tr35-31/tr35-dates.html?ref=ioscodereview.com) — iOS Code Review · Issue 14 — Article · Topics: Cross-Platform & Web · Foundation & Data Formats · Testing
  **Published:** `2022-01-13T12:22:06.000Z`
  **NeKI brief:** Examines the official Unicode documentation in the context of Cross-Platform & Web and Foundation & Data Formats. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [GitHub - russell-archer/StoreHelper](https://github.com/russell-archer/StoreHelper?ref=ioscodereview.com) — iOS Code Review · Issue 14 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2022-01-13T12:22:06.000Z`
  **NeKI brief:** Provides the source and change history for GitHub - russell-archer/StoreHelper, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [GitHub - russell-archer/IAPDemo](https://github.com/russell-archer/IAPDemo?ref=ioscodereview.com) — iOS Code Review · Issue 14 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2022-01-13T12:22:06.000Z`
  **NeKI brief:** Provides the source and change history for GitHub - russell-archer/IAPDemo, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [Easier comparison of XCTest failure output](https://blog.kaleidoscope.app/2022/01/04/xctest-results) — iOS Dev Weekly · Issue 540 — Article · Topics: Testing
  **Published:** `7th January 2022`
  **NeKI brief:** Explains improvements for comparing XCTest failure output, making differences between test runs easier to inspect. Useful for tightening test-review workflows and reducing the time spent locating meaningful changes in verbose results.
- [The world’s first virtualized M1 CI/CD environment on Bitrise](https://www.bitrise.io/m1-preregister) — iOS Dev Weekly · Issue 538 — Article · Topics: CI/CD & Automation · Performance · Testing
  **Published:** `17th December 2021`
  **NeKI brief:** Explores The world’s first virtualized M1 CI/CD environment on Bitrise, focusing on optimized for speed, stability, and extensibility. the performance of apple. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Test asynchronous code](https://www.gfrigerio.com/test-asynchronous-code) — iOS Dev Weekly · Issue 536 — Tutorial · Topics: Concurrency · Developer Community & Business · Testing
  **Published:** `3rd December 2021`
  **NeKI brief:** Explores Test asynchronous code, focusing on of course, the addition of async/await to swift makes writing. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [guide to completing them](https://github.com/vanvoorden/TDD-Albums-II/wiki) — iOS Dev Weekly · Issue 534 — Source repository · Topics: Developer Tools · Testing
  **Published:** `19th November 2021`
  **NeKI brief:** I love this set of exercises teaching TDD from Rick van Voorden. There’s a guide to completing them. If you’ve never attempted TDD, or if you’re new to unit testing, this is going to be a great place to start!
- [Stream Releases v4.0 of its iOS Chat SDK](https://getstream.io/blog/chat-ios-sdk-v4) — iOS Dev Weekly · Issue 533 — Article · Topics: Performance · Testing
  **Published:** `12th November 2021`
  **NeKI brief:** Explains Stream Releases v4.0 of its iOS Chat SDK, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [1](https://peterfriese.dev/swiftui-listview-part1) — iOS Dev Weekly · Issue 533 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `12th November 2021`
  **NeKI brief:** Explores 1, focusing on i’ve been following along with peter friese’s ongoing set of articles on swiftui list views (1, 2, 3, 4, and 5) and. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [2](https://peterfriese.dev/swiftui-listview-part2) — iOS Dev Weekly · Issue 533 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `12th November 2021`
  **NeKI brief:** Explores 2, focusing on i’ve been following along with peter friese’s ongoing set of articles on swiftui list views (1, 2, 3, 4, and 5) and. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [3](https://peterfriese.dev/swiftui-listview-part3) — iOS Dev Weekly · Issue 533 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `12th November 2021`
  **NeKI brief:** Explores 3, focusing on i’ve been following along with peter friese’s ongoing set of articles on swiftui list views (1, 2, 3, 4, and 5) and. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Michael Tsai - Blog - Dangerous NSLog() Calls in Swift](https://mjtsai.com/blog/2021/11/02/dangerous-nslog-calls-in-swift?ref=ioscodereview.com) — iOS Code Review · Issue 11 — Article · Topics: Swift · Testing
  **Published:** `2021-11-11T13:07:22.000Z`
  **NeKI brief:** Examines Michael Tsai - Blog - Dangerous NSLog() Calls in Swift in the context of Swift and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [run a benchmark](https://github.com/SwiftPackageIndex/spi-benchmark) — iOS Dev Weekly · Issue 532 — Source repository · Topics: Swift · Swift Package Manager · Testing
  **Published:** `5th November 2021`
  **NeKI brief:** Explores SPI benchmark tool, focusing on what began as an experiment to test how fast our. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Refactoring an app to use the latest SwiftUI and async/await](https://www.youtube.com/watch?v=U3tKbUX_UVA) — iOS Dev Weekly · Issue 532 — Video · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `5th November 2021`
  **NeKI brief:** Examines In this video, we are going to update the MovieDB App that we have built last year with the initial release of SwiftUI on iOS 13.#swiftui #ios15 #iosdevelopm. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Modern Concurrency in Swift](https://www.raywenderlich.com/books/modern-concurrency-in-swift) — iOS Dev Weekly · Issue 532 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `5th November 2021`
  **NeKI brief:** Provides a structured learning route for modern Swift concurrency, including tasks, actors, and isolation. Useful for organizing a migration or study plan alongside current Swift documentation.
- [More on deleting your app from the iOS simulator during UI tests](https://www.jessesquires.com/blog/2021/10/25/delete-app-during-ui-tests) — iOS Dev Weekly · Issue 531 — Article · Topics: Testing
  **Published:** `29th October 2021`
  **NeKI brief:** Examines In last week’s issue of iOS Dev Weekly, Dave linked to this tweet from Mohammad Azam, which linked to this StackOverflow post on resetting your app between U. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Debugging on iOS 15 with Xcode 12](https://hybridcattt.com/blog/debugging-on-latest-ios-with-older-xcode) — iOS Dev Weekly · Issue 530 — Article · Topics: Developer Tools · Testing · Xcode
  **Published:** `22nd October 2021`
  **NeKI brief:** Explores Debugging on iOS 15 with Xcode 12, focusing on this time of year is always awkward with versions of. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [(Improving Your) XCTAssert* Failure Messages | Bas’ Blog](https://www.basbroek.nl/xctassert-asterisk?ref=ioscodereview.com) — iOS Code Review · Issue 9 — Article · Topics: Testing
  **Published:** `2021-10-14T13:09:40.000Z`
  **NeKI brief:** Examines Improving Your) XCTAssert* Failure Messages | Bas’ Blog in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift 5.5 has serious stack corruption bugs! - Compiler - Swift Forums](https://forums.swift.org/t/swift-5-5-has-serious-stack-corruption-bugs/52344?ref=ioscodereview.com) — iOS Code Review · Issue 8 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2021-09-30T11:10:38.000Z`
  **NeKI brief:** Explores Stack Corruption Problems in Swift 5.5, focusing on it’s hard to say how widespread or severe the issues. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Dependency Injection in Swift using latest Swift features - SwiftLee](https://www.avanderlee.com/swift/dependency-injection?ref=ioscodereview.com) — iOS Code Review · Issue 8 — Article · Topics: Dependency Injection · Swift · Testing
  **Published:** `2021-09-30T11:10:38.000Z`
  **NeKI brief:** Builds dependency injection with protocols and initializer defaults, then substitutes test doubles. The design separates construction from behavior while preserving convenient production call sites.
- [How to write unit tests for SwiftUI apps](https://mokacoding.com/blog/how-to-test-swiftui-apps) — iOS Dev Weekly · Issue 521 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `20th August 2021`
  **NeKI brief:** Explores How to write unit tests for SwiftUI apps, focusing on the article discusses wrote about one way to test swiftui. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Getting Started with Snapshot Testing SwiftUI](https://www.raywenderlich.com/24426963-snapshot-testing-tutorial-for-swiftui-getting-started) — iOS Dev Weekly · Issue 520 — Tutorial · Topics: Swift · SwiftUI · Testing
  **Published:** `13th August 2021`
  **NeKI brief:** Explores Getting Started with Snapshot Testing SwiftUI, focusing on swiftui views are not the most testable things because of all the @fancy @property @wrappers. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Testing your mobile app internally isn’t enough to ensure its quality](https://instabug.com/product/app-performance-monitoring) — iOS Dev Weekly · Issue 517 — Article · Topics: Graphics, Media & Games · Performance · Testing
  **Published:** `23rd July 2021`
  **NeKI brief:** Explores Testing your mobile app internally isn’t enough to ensure its quality, focusing on whether it’s a crash, slow screen transitions, slow network calls. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [rolled back the fairly radical new Safari tab design](https://9to5mac.com/2021/07/14/macos-monterey-beta-3-brings-redesigned-safari-tab-interface-to-address-complaints) — iOS Dev Weekly · Issue 516 — Article · Topics: macOS & AppKit · Testing
  **Published:** `16th July 2021`
  **NeKI brief:** The page covers “rolled back the fairly radical new Safari tab design” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [What’s New in Unit Testing with Xcode 12.5?](https://qualitycoding.org/wwdc21-unit-testing) — iOS Dev Weekly · Issue 515 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `9th July 2021`
  **NeKI brief:** Explores What’s New in Unit Testing with Xcode 12.5?, focusing on the two things that stuck out for me in this. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Build an iOS News App with SwiftUI 3 & NewsAPI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyJnY9TFJuYkZqcTBiVE0iLCJwb3N0X2lkIjoiMzZjZjViY2ItZjA1Ny00MzdhLTlmNzYtYzA0NDU3NGFkMmI3IiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6ImVjMmY1MWE2LWUxY2MtNDFhYy04YTE4LWRkMTdkMTExOGY2MCIsImlhdCI6MTY3NDA2MjY3Ny4wNjEsImlzcyI6Im9yY2hpZCJ9.r7-p50YbFCYfvRxSccrB_jpoMBivOTJRcLwl-txmetU) — SwiftUI Weekly · SwiftUI Weekly - Issue #66 — Tutorial · Topics: Developer Community & Business · Swift · SwiftUI
  **Published:** `2021-07-06T10:24:10.000Z`
  **NeKI brief:** Walks through a SwiftUI 3 news app backed by NewsAPI. Use it as an end-to-end reference for networking, decoding, list presentation, and loading or error states in a small app.
- [Getting the Most out of Custom Product Pages in the New App Store](https://appfigures.com/resources/guides/custom-product-pages-ios-15) — iOS Dev Weekly · Issue 513 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `25th June 2021`
  **NeKI brief:** Examines The art of landing page optimization is (finally) coming to the App Store. Here. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [What’s New in iOS 15 for App Store Optimization](https://appfigures.com/resources/guides/ios15-aso-updates) — iOS Dev Weekly · Issue 512 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `18th June 2021`
  **NeKI brief:** Examines The latest release of iOS bundles great features for developers that when used correctly can easily get more downloads. Here. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Why Should You Care about Manual Testing?](https://pspdfkit.com/blog/2021/pragmatic-manual-testing) — iOS Dev Weekly · Issue 510 — Article · Topics: Testing
  **Published:** `4th June 2021`
  **NeKI brief:** Explores Why Should You Care about Manual Testing?, focusing on oh my gosh, yes!. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [sweet solution](https://youtu.be/vKKISOnOCaw) — iOS Dev Weekly · Issue 504 — Video · Topics: Testing
  **Published:** `23rd April 2021`
  **NeKI brief:** Examines Steve Jobs shows the Developers a very "sweet" solution. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Introducing Swift Collections](https://swift.org/blog/swift-collections) — iOS Dev Weekly · Issue 502 — Article · Topics: Swift · Swift Package Manager · Testing
  **Published:** `9th April 2021`
  **NeKI brief:** Explores Introducing Swift Collections, focusing on have you ever wished for an ordered dictionary? me too!. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [How to Set Up Core Data and CloudKit When You Haven’t the Faintest Clue What You’re Doing](https://beckyhansmeyer.com/2021/03/30/how-to-set-up-core-data-cloudkit-and-swiftui-when-you-havent-the-faintest-clue-what-youre-doing) — iOS Dev Weekly · Issue 501 — Article · Topics: Core Data · Persistence & Synchronisation · Testing
  **Published:** `2nd April 2021`
  **NeKI brief:** Explores How to Set Up Core Data and CloudKit When You Haven’t the Faintest Clue What You’re Doing, focusing on what a candid blog post title from. Follow it to assess trade-offs before applying it in a current Swift or Apple-platform project.
- [UI Testing using Page Object pattern in Swift](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3N3aWZ0d2l0aG1hamlkLmNvbS8yMDIxLzAzLzI0L3VpLXRlc3RpbmctdXNpbmctcGFnZS1vYmplY3QtcGF0dGVybi1pbi1zd2lmdC8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJjZmY2MjQyNy0xNDQzLTQ4MGYtOTE2Ny01ODc5NDY5ODAxOWQiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiYTFkMjlmNTMtMTM5Yi00NDNjLThiZjQtY2MwZmFiYjczZmYyIiwiaWF0IjoxNjc0MDYyNjc4LjM3MiwiaXNzIjoib3JjaGlkIn0.olUbTNfXEn-CkpeMcfiwqOX22xZeNYdenz5YGlU08Po) — SwiftUI Weekly · SwiftUI Weekly - Issue #52 — Article · Topics: Swift · Testing
  **Published:** `2021-03-29T17:21:08.000Z`
  **NeKI brief:** Applies the Page Object pattern to Swift UI tests. Use it to isolate accessibility queries and interaction details from test scenarios, improving maintenance as screen structure changes.
- [Testing for watchOS Apps](https://jasonzurita.com/automated-testing-for-watchos-apps) — iOS Dev Weekly · Issue 496 — Article · Topics: Testing · Xcode
  **Published:** `26th February 2021`
  **NeKI brief:** Examines Testing for watchOS Apps, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Who said we can’t unit test SwiftUI views?](https://nalexn.github.io/swiftui-unit-testing) — iOS Dev Weekly · Issue 492 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `29th January 2021`
  **NeKI brief:** Examines Who said we can't unit test SwiftUI views?, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [snapshot test](https://www.vadimbulavin.com/snapshot-testing-swiftui-views) — iOS Dev Weekly · Issue 492 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `29th January 2021`
  **NeKI brief:** Covers snapshot test, focusing on testing, diagnostics, and feedback quality. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [well documented](https://github.com/nalexn/ViewInspector/blob/master/guide.md) — iOS Dev Weekly · Issue 492 — Source repository · Topics: Swift · SwiftUI · Testing
  **Published:** `29th January 2021`
  **NeKI brief:** Examines well documented, focusing on when i first saw that all swiftui view hierarchy was a function of state stored in structs, i figured it would be ideal…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [Tribute](https://github.com/nicklockwood/Tribute) — iOS Dev Weekly · Issue 485 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `4th December 2020`
  **NeKI brief:** Is this new tool from Nick Lockwood the greatest utility in the world, or is it just a … 😂 I was a big fan of how CocoaPods made it easy to keep your open-source attributions in order, but this tool isn’t tied to a specific dependency manager.
- [iOS Apps on M1 Macs](https://ryanashcraft.com/ios-apps-on-m1-macs) — iOS Dev Weekly · Issue 484 — Article · Topics: Personal Essays · Testing
  **Published:** `27th November 2020`
  **NeKI brief:** Examines Why I'm incredibly excited about iOS apps on the Mac, and what I had to do to get FoodNoms ready. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [AccessibilitySnapshot](https://github.com/cashapp/AccessibilitySnapshot) — iOS Dev Weekly · Issue 483 — Source repository · Topics: Accessibility · Developer Tools · Testing
  **Published:** `20th November 2020`
  **NeKI brief:** Examines AccessibilitySnapshot, focusing on this project from nick entin isn’t new, but i came across it recently via ryo aoyama’s extension to playbook, and it’s great. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Ryo Aoyama’s extension to Playbook](https://github.com/playbook-ui/accessibility-snapshot-ios) — iOS Dev Weekly · Issue 483 — Source repository · Topics: Accessibility · Developer Tools · Testing
  **Published:** `20th November 2020`
  **NeKI brief:** Examines Ryo Aoyama’s extension to Playbook, focusing on this project from nick entin isn’t new, but i came across it recently via ryo aoyama’s extension to playbook, and it’s great. Use it as a focused research reference for related Apple-platform work, and verify version-specific details.
- [Replicating Types in Swift](https://appdecentral.com/posts-in-the-replicating-types-crdts-in-swift-series) — iOS Dev Weekly · Issue 481 — Article · Topics: Swift · Testing
  **Published:** `6th November 2020`
  **NeKI brief:** Examines Replicating Types in Swift, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Thoughts on the App Store](http://rileytestut.com/blog/2020/10/14/thoughts-on-app-store) — iOS Dev Weekly · Issue 478 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `16th October 2020`
  **NeKI brief:** Discusses Thoughts on the App Store, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [more details](https://ibuildmyideas.substack.com/p/i-build-my-ideas-9-080920) — iOS Dev Weekly · Issue 469 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `14th August 2020`
  **NeKI brief:** Examines Building Airport: The TestFlight App Store from idea to app. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Price Testing for Subscription Apps](https://www.revenuecat.com/blog/price-testing-for-subscription-apps) — iOS Dev Weekly · Issue 467 — Article · Topics: App Distribution & Store Operations · Persistence & Synchronisation · Testing
  **Published:** `31st July 2020`
  **NeKI brief:** Covers Price Testing for Subscription Apps, focusing on testing, diagnostics, and feedback quality. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [The Case for Lists in UICollectionView](https://pspdfkit.com/blog/2020/the-case-for-lists-in-uicollectionview) — iOS Dev Weekly · Issue 466 — Article · Topics: Testing
  **Published:** `24th July 2020`
  **NeKI brief:** Examines Exploring the power and flexibility offered by creating lists using UICollectionView. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [What’s New in Unit Testing?](https://qualitycoding.org/wwdc20-unit-testing) — iOS Dev Weekly · Issue 464 — Article · Topics: Apple Platform Ecosystem · Graphics, Media & Games · Testing
  **Published:** `10th July 2020`
  **NeKI brief:** Reviews the unit-testing changes presented at WWDC 2020 and connects them to practical Xcode test workflows. Follow it when maintaining older XCTest infrastructure and checking which release-era features can simplify test organization or diagnostics.
- [StoreKit Testing in Xcode](https://www.revenuecat.com/blog/storekit-testing-in-xcode) — iOS Dev Weekly · Issue 463 — Article · Topics: App Distribution & Store Operations · Testing · Xcode
  **Published:** `3rd July 2020`
  **NeKI brief:** Examines StoreKit Testing in Xcode, focusing on the building, debugging, and testing of storekit code is always stressful. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Jordan Morgan’s latest post](https://www.swiftjectivec.com/the-big-update) — iOS Dev Weekly · Issue 460 — Article · Topics: Swift · Testing
  **Published:** `12th June 2020`
  **NeKI brief:** Explains Jordan Morgan’s latest post, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [Swift Techniques for Testing](https://www.youtube.com/watch?v=Or6xjaCUCd4) — iOS Dev Weekly · Issue 459 — Video · Topics: Graphics, Media & Games · Swift · Testing
  **Published:** `5th June 2020`
  **NeKI brief:** Examines Swift Techniques for Testing, focusing on the author’s note that liked the testing techniques in this video from kaya thomas. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [You know StoreKit, but you don’t want to do StoreKit](https://docs.revenuecat.com/docs) — iOS Dev Weekly · Issue 458 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `29th May 2020`
  **NeKI brief:** Examines You know StoreKit, but you don't want to do StoreKit, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Nuke 9](https://kean.github.io/post/nuke-9) — iOS Dev Weekly · Issue 457 — Article · Topics: Combine & Reactive Programming · Developer Tools · Swift
  **Published:** `22nd May 2020`
  **NeKI brief:** Covers Nuke 9, focusing on Swift and Apple-platform engineering practice. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Nuke](https://github.com/kean/Nuke/releases/tag/9.0.0) — iOS Dev Weekly · Issue 457 — Source repository · Topics: Combine & Reactive Programming · Developer Tools · Swift
  **Published:** `22nd May 2020`
  **NeKI brief:** Examines Nuke, focusing on it’s always nice to see a mature, stable, well-loved open-source project get an update, and that’s what nuke from…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Making iOS Accessibility Testing Easy](https://cashapp.github.io/2020-05-20/making-ios-accessibility-testing-easy) — iOS Dev Weekly · Issue 457 — Article · Topics: Accessibility · Developer Tools · Testing
  **Published:** `22nd May 2020`
  **NeKI brief:** Covers Making iOS Accessibility Testing Easy, focusing on testing, diagnostics, and feedback quality. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [UI Testing iOS application with EarlGrey](https://www.onswiftwings.com/posts/ui-tests-earlgrey) — iOS Dev Weekly · Issue 456 — Article · Topics: Swift · Testing
  **Published:** `15th May 2020`
  **NeKI brief:** Introduces iOS UI testing with EarlGrey and contrasts its approach with manually verifying feature changes. Useful when assessing whether synchronized UI-test tooling can make a large app’s behavioural regression suite more trustworthy than ad hoc UI automation.
- [EarlGrey](https://github.com/google/EarlGrey) — iOS Dev Weekly · Issue 456 — Source repository · Topics: Developer Tools · Testing
  **Published:** `15th May 2020`
  **NeKI brief:** Presents EarlGrey, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [watch this interview](https://www.cnet.com/news/apple-unveils-wwdc-2020-coding-contest-for-students) — iOS Dev Weekly · Issue 455 — Article · Topics: Apple Platform Ecosystem · Testing
  **Published:** `8th May 2020`
  **NeKI brief:** Examines For this year's virtual WWDC, Apple's Swift Student Challenge puts the spotlight on coding and STEM. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [this new architecture framework](https://github.com/pointfreeco/swift-composable-architecture) — iOS Dev Weekly · Issue 455 — Source repository · Topics: Architecture · Objective-C & Cocoa · Testing
  **Published:** `8th May 2020`
  **NeKI brief:** The Composable Architecture structures feature state, actions, reducers, dependencies, and tests around explicit unidirectional flow. Use the repository and migration material to evaluate operational trade-offs before adopting or upgrading TCA in a production app.
- [this walkthrough video](https://www.pointfree.co/episodes/ep100-a-tour-of-the-composable-architecture-part-1) — iOS Dev Weekly · Issue 455 — Article · Topics: Architecture · Objective-C & Cocoa · Testing
  **Published:** `8th May 2020`
  **NeKI brief:** A free tour of the newly open-sourced Composable Architecture that builds an application while introducing its state-management model. Useful for assessing the framework from a concrete implementation rather than only its API surface or architectural claims.
- [example apps](https://github.com/pointfreeco/swift-composable-architecture/tree/master/Examples) — iOS Dev Weekly · Issue 455 — Source repository · Topics: Architecture · Objective-C & Cocoa · Testing
  **Published:** `8th May 2020`
  **NeKI brief:** Examines example apps, focusing on from a first look at this new architecture framework from brandon williams and stephen celis, i like it. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [this post from Alejandro Martinez](https://alejandromp.com/blog/pointfree-composable-architecture-showcase) — iOS Dev Weekly · Issue 455 — Article · Topics: Architecture · Objective-C & Cocoa · Testing
  **Published:** `8th May 2020`
  **NeKI brief:** Collects a hands-on showcase of Point-Free’s Composable Architecture after early access to the library. It is useful for comparing a third-party implementation perspective with the framework’s own materials and identifying concrete patterns before committing an app architecture.
- [DocTest](https://github.com/SwiftDocOrg/DocTest) — iOS Dev Weekly · Issue 454 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `1st May 2020`
  **NeKI brief:** Examines DocTest, focusing on adding code samples into your documentation comments is a great way to show other developers how to use your api, but…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [View Communication Patterns in SwiftUI](https://www.vadimbulavin.com/passing-data-between-swiftui-views) — iOS Dev Weekly · Issue 451 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `10th April 2020`
  **NeKI brief:** Covers View Communication Patterns in SwiftUI, focusing on Apple UI composition and interaction design. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [The Ultimate Guide to iOS Subscription Testing](https://www.revenuecat.com/blog/the-ultimate-guide-to-subscription-testing-on-ios) — iOS Dev Weekly · Issue 451 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `10th April 2020`
  **NeKI brief:** Examines This guide to iOS testing will help you find and fix bugs so you don't lose money due to issues in your subscription code. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Playbook](https://github.com/playbook-ui/playbook-ios) — iOS Dev Weekly · Issue 450 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `3rd April 2020`
  **NeKI brief:** Examines Playbook, focusing on inspired by storybook, this swiftui library from ryo aoyama lets you develop, and test ui components in isolation from…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [ErrorAssertions](https://github.com/SlaunchaMan/ErrorAssertions) — iOS Dev Weekly · Issue 447 — Source repository · Topics: Developer Tools · Testing
  **Published:** `13th March 2020`
  **NeKI brief:** Examines ErrorAssertions, focusing on ever wish you could pass an error to assert, precondition, or fatalerror? what about writing tests that expect one of…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Poes](https://github.com/AvdLee/Poes) — iOS Dev Weekly · Issue 444 — Source repository · Topics: App Services & Extensions · Developer Tools · Testing
  **Published:** `21st February 2020`
  **NeKI brief:** Examines Poes, focusing on one of the best new features of xcode 11.4 is that the new simulator can easily test remote push notifications. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Spek](https://github.com/onmyway133/Spek) — iOS Dev Weekly · Issue 439 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `17th January 2020`
  **NeKI brief:** Examines Spek, focusing on this new bdd testing framework from khoa pham is implemented with swift 5.1 function builders and uses xctest assertions. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [How to Switch Your iOS App and Scene Delegates for Improved Testing](https://medium.com/@hacknicity/how-to-switch-your-ios-app-and-scene-delegates-for-improved-testing-9746279378c3) — iOS Dev Weekly · Issue 439 — Article · Topics: Personal Essays · Testing
  **Published:** `17th January 2020`
  **NeKI brief:** Examines How to Switch Your iOS App and Scene Delegates for Improved Testing, focusing on do your app’s tests take a long time to run because your app is doing its full initialisation process every time it…. Use it as a focused research reference for.
- [Exploring SwiftUI Apple Watch Performance](https://david-smith.org/blog/2020/01/07/exploring-swiftui-apple-watch-performance) — iOS Dev Weekly · Issue 438 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `10th January 2020`
  **NeKI brief:** Examines Exploring SwiftUI Apple Watch Performance, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [A11yUITests](https://mobilea11y.com/blog/a11yuitests) — iOS Dev Weekly · Issue 437 — Article · Topics: Testing
  **Published:** `3rd January 2020`
  **NeKI brief:** Rob Whitaker with an extension to XCTestCase to help you ensure that your app is as accessible as possible. It can help you check whether your UI is too small, whether your buttons and images have labels, and whether those labels are sensible. 👍
- [UBKAccessibilityKit](https://github.com/NAB/UBKAccessibilityKit) — iOS Dev Weekly · Issue 437 — Source repository · Topics: Accessibility · Developer Tools · Testing
  **Published:** `3rd January 2020`
  **NeKI brief:** Examines UBKAccessibilityKit, focusing on it’s typical, isn’t it? you wait years for a good accessibility testing framework and then two come along at once! 😂 this…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Build and operate better iOS apps, faster](https://www.bitrise.io/features/ios-features) — iOS Dev Weekly · Issue 424 — Article · Topics: CI/CD & Automation · Testing · Xcode
  **Published:** `4th October 2019`
  **NeKI brief:** Examines Build and operate better iOS apps, faster, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [open source](https://github.com/rileytestut/AltStore) — iOS Dev Weekly · Issue 423 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **Published:** `27th September 2019`
  **NeKI brief:** Examines AltStore is an alternative app store for non-jailbroken iOS devices. - altstoreio/AltStore. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [accompanying blog post](http://rileytestut.com/blog/2019/09/25/introducing-altstore) — iOS Dev Weekly · Issue 423 — Article · Topics: Testing
  **Published:** `27th September 2019`
  **NeKI brief:** Examines I honestly can’t believe I’m finally writing about all of this. Everything in this blog post is something I’ve been working on in some form or another for the past several years. I. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [significant amount of publicity](https://www.theverge.com/2019/9/25/20884363/altstore-riley-testut-delta-nintendo-emulator-ios-app-store-alternative-jailbreak) — iOS Dev Weekly · Issue 423 — Article · Topics: Testing
  **Published:** `27th September 2019`
  **NeKI brief:** The way it works is very clever (the details are in the accompanying blog post) but I can’t see any way that this lasts very long before being shut down. I mentioned in a comment a few weeks ago that one thing Apple have been 100% consistent with is that…
- [Combine Latest Collection](https://danieltull.co.uk//blog/2019/08/04/combine-latest-collection) — iOS Dev Weekly · Issue 416 — Article · Topics: Combine & Reactive Programming · Testing
  **Published:** `9th August 2019`
  **NeKI brief:** The page covers “Combine Latest Collection” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Combine vs. RxSwift: Should you switch to Combine?](https://quickbirdstudios.com/blog/combine-vs-rxswift) — iOS Dev Weekly · Issue 416 — Article · Topics: Combine & Reactive Programming · Swift · Testing
  **Published:** `9th August 2019`
  **NeKI brief:** Covers Combine vs. RxSwift: Should you switch to Combine?, focusing on Swift and Apple-platform engineering practice. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [performance testing](https://github.com/quickbirdstudios/CombineRxSwiftPerformance/blob/master/Readme.md) — iOS Dev Weekly · Issue 416 — Source repository · Topics: Combine & Reactive Programming · Performance · Testing
  **Published:** `9th August 2019`
  **NeKI brief:** Examines performance testing, focusing on so much combine content this week! we’ll finish with stefan kofler taking a balanced look comparing rxswift to combine. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Continuous Integration](http://khanlou.com/2019/07/continuous-integration) — iOS Dev Weekly · Issue 413 — Article · Topics: CI/CD & Automation · Personal Essays · Testing
  **Published:** `19th July 2019`
  **NeKI brief:** Examines Khanlou | Continuous Integration. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [The Swift 5.0 Algorithms Book](http://www.waynewbishop.com/ios-interview/book) — iOS Dev Weekly · Issue 411 — Article · Topics: Swift · Testing
  **Published:** `5th July 2019`
  **NeKI brief:** Examines The Swift 5.0 Algorithms Book, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [test them out](https://github.com/FancyPixel/moby) — iOS Dev Weekly · Issue 410 — Source repository · Topics: Developer Tools · Testing
  **Published:** `28th June 2019`
  **NeKI brief:** Examines A sample app to test out AHAP (Apple Haptic and Audio Pattern) files - FancyPixel/moby. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [this test](https://gist.github.com/mattgallagher/eaa5d3242d83360a52c45c9706479e34) — iOS Dev Weekly · Issue 410 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `28th June 2019`
  **NeKI brief:** Examines this test, focusing on when i saw this tweet i did wonder whether we were going to find that the true cost of a great api was runtime…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [One small change for Xcode, one giant leap for productivity](http://mohsen.dev/2019/05/19/one-small-change-for-xcode-one-giant-leap-for-productivity.html) — iOS Dev Weekly · Issue 409 — Article · Topics: Cross-Platform & Web · Personal Essays · Xcode
  **Published:** `21st June 2019`
  **NeKI brief:** Examines One small change for Xcode, one giant leap for productivity, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [XCLogParser](https://github.com/spotify/XCLogParser) — iOS Dev Weekly · Issue 408 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Testing
  **Published:** `14th June 2019`
  **NeKI brief:** Examines Tool to parse Xcode and xcodebuild logs stored in the xcactivitylog format - MobileNativeFoundation/XCLogParser. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Getting Started with Xcode Test Plans](https://shashikantjagtap.net/wwdc19-getting-started-with-test-plan-for-xctest) — iOS Dev Weekly · Issue 407 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `7th June 2019`
  **NeKI brief:** Examines Getting Started with Xcode Test Plans, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [UIButton: Padding Between Image and Text](https://noahgilmore.com/blog/uibutton-padding) — iOS Dev Weekly · Issue 403 — Article · Topics: Testing
  **Published:** `10th May 2019`
  **NeKI brief:** Examines UIButton: Padding Between Image and Text, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [NGUIButtonInsetsExample](https://github.com/noahsark769/NGUIButtonInsetsExample) — iOS Dev Weekly · Issue 402 — Source repository · Topics: Developer Tools · Testing
  **Published:** `3rd May 2019`
  **NeKI brief:** Examines Talking of buttons, have you ever struggled to figure out the correct incantations to separate the text and image in a UIButton? Noah Gilmore struggled with this, so he built a test harness that makes this possible. 😂 Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [iOS Unit Testing and UI Testing Tutorial](https://www.raywenderlich.com/960290-ios-unit-testing-and-ui-testing-tutorial) — iOS Dev Weekly · Issue 399 — Tutorial · Topics: Testing
  **Published:** `12th April 2019`
  **NeKI brief:** If you’re getting up to speed with iOS development, you may not have tackled testing yet. There’s no time like right now though, so read this updated version of a comprehensive tutorial on testing from Audrey Tam and Michael Katz.
- [Structuring Your iOS App for Split Testing](https://heartbeat.fritz.ai/structuring-your-ios-app-for-split-testing-178eacf5aa7c) — iOS Dev Weekly · Issue 398 — Article · Topics: AI Development · Testing
  **Published:** `5th April 2019`
  **NeKI brief:** Examines Structuring Your iOS App for Split Testing, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Receive Detailed Feedback and Debug your iOS App 10x Faster](https://try.instabug.com/product/ios) — iOS Dev Weekly · Issue 396 — Article · Topics: Testing
  **Published:** `22nd March 2019`
  **NeKI brief:** Examines Receive Detailed Feedback and Debug your iOS App 10x Faster, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Dos and Don’ts for creating an onboarding journey on iOS](https://benoitpasquier.com/dos-donts-onboarding-ios) — iOS Dev Weekly · Issue 396 — Article · Topics: Testing
  **Published:** `22nd March 2019`
  **NeKI brief:** Great tips from Benoit Pasquier, the greatest tip on this subject is probably the first one. Don’t make an on boarding screen unless you really need one.
- [Automatic App Landing Page](https://github.com/emilbaehr/automatic-app-landing-page) — iOS Dev Weekly · Issue 394 — Source repository · Topics: Developer Tools · Testing
  **Published:** `8th March 2019`
  **NeKI brief:** Need a quick and easy way to generate a simple landing page for your latest app? Emil Baehr has put together this great Jekyll theme for showing off your latest creation by grabbing metadata from the store. 👍
- [Experienced iOS Developer at SportPesa (Liverpool, England)](https://sportpesa.bamboohr.co.uk/jobs/view.php?id=24) — iOS Dev Weekly · Issue 389 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `1st February 2019`
  **NeKI brief:** Examines BambooHR makes it easy to simplify HR, with award-winning solutions for everything from hire to retire. Learn more with a free demo today. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Designing a Modern Swift Network Stack](http://mikezornek.com/posts/2019/1/designing-a-modern-swift-network-stack-video-and-slides) — iOS Dev Weekly · Issue 387 — Article · Topics: Graphics, Media & Games · Networking · Swift
  **Published:** `18th January 2019`
  **NeKI brief:** Examines Designing a Modern Swift Network Stack, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Measuring iOS scroll performance is tough](http://thisiskyle.me/posts/measuring-ios-scroll-performance-is-tough-use-this-to-make-it-simple-and-automated.html) — iOS Dev Weekly · Issue 380 — Article · Topics: Cross-Platform & Web · Performance · Testing
  **Published:** `30th November 2018`
  **NeKI brief:** Examines Measuring iOS scroll performance is tough, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Dependency Injection for Testability](http://racecondition.software/blog/unit-testing) — iOS Dev Weekly · Issue 380 — Article · Topics: Architecture · Dependency Injection · Testing
  **Published:** `30th November 2018`
  **NeKI brief:** Examines Dependency Injection for Testability, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Swift Community Awards](https://www.hackingwithswift.com/awards) — iOS Dev Weekly · Issue 377 — Article · Topics: Developer Community & Business · Swift · Testing
  **Published:** `9th November 2018`
  **NeKI brief:** I’m not really a big fan of community awards as they can sometimes feel like a bit of a popularity contest. So, it may come as a surprise that I’m opening this week’s issue with a link to the Swift Community Awards which are open for voting right now.
- [Picking and Hit-Testing in Metal](http://metalbyexample.com/picking-hit-testing) — iOS Dev Weekly · Issue 377 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `9th November 2018`
  **NeKI brief:** Examines Picking and Hit-Testing in Metal, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [this library](https://github.com/airbnb/AloeStackView) — iOS Dev Weekly · Issue 376 — Source repository · Topics: Developer Tools · Testing
  **Published:** `2nd November 2018`
  **NeKI brief:** Examines this library, focusing on when uistackview isn’t quite enough and uitableview feels unwieldy for managing disparate collections of controls, where…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Apple Event Invite StickerPack](https://github.com/azzoor/AppleEventInviteStickerPack) — iOS Dev Weekly · Issue 376 — Source repository · Topics: Developer Tools
  **Published:** `2nd November 2018`
  **NeKI brief:** Examines Contribute to azzoor/AppleEventInviteStickerPack development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Finally, a complete course on advanced iOS architecture](http://matteomanferdini.com/ios-architect) — iOS Dev Weekly · Issue 374 — Tutorial · Topics: Architecture · Objective-C & Cocoa · Testing
  **Published:** `19th October 2018`
  **NeKI brief:** Walks through Finally, a complete course on advanced iOS architecture with practical Apple-platform examples. Use it to understand the underlying workflow, identify assumptions and trade-offs, and adapt the ideas carefully while checking API availability and behavior against current SDK documentation.
- [the acquisition](https://techcrunch.com/2014/02/21/rumor-testflight-owner-burstly-is-being-acquired-by-apple) — iOS Dev Weekly · Issue 371 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `28th September 2018`
  **NeKI brief:** Discusses the acquisition, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [iPhone Device Templates](https://applypixels.com/template/iphone-xs) — iOS Dev Weekly · Issue 369 — Article · Topics: Testing
  **Published:** `14th September 2018`
  **NeKI brief:** Examines This resource contains pixel-precise vector renders of the iPhone XS and iPhone XS Max in the Space Gray, Silver and Gold color variants. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [iPhone XR version available](https://applypixels.com/template/iphone-xr) — iOS Dev Weekly · Issue 369 — Article · Topics: Testing
  **Published:** `14th September 2018`
  **NeKI brief:** Examines This resource contains pixel-precise vector renders of the iPhone XR in the White, Coral, Blue, Yellow and Black color variants. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Hacking Hit Tests](http://khanlou.com/2018/09/hacking-hit-tests) — iOS Dev Weekly · Issue 368 — Article · Topics: Testing
  **Published:** `7th September 2018`
  **NeKI brief:** Explores Hacking Hit Tests in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [surprisingly good](https://www.adobe.com/uk/products/xd.html) — iOS Dev Weekly · Issue 367 — Article · Topics: Cross-Platform & Web · Testing
  **Published:** `31st August 2018`
  **NeKI brief:** Examines Adobe XD Help. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [not so much](https://www.invisionapp.com/studio) — iOS Dev Weekly · Issue 367 — Article · Topics: Testing
  **Published:** `31st August 2018`
  **NeKI brief:** Examines Speed up product development from ideation to launch. Align teams, break tool silos and ship what customers need in one AI-powered visual platform. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Adding Spellchecking to Your Tests](https://pspdfkit.com/blog/2018/adding-spellchecking-to-your-tests) — iOS Dev Weekly · Issue 365 — Article · Topics: Testing
  **Published:** `17th August 2018`
  **NeKI brief:** Explores Adding Spellchecking to Your Tests in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [knil](https://github.com/ethanhuang13/knil) — iOS Dev Weekly · Issue 364 — Source repository · Topics: Developer Tools · Testing
  **Published:** `10th August 2018`
  **NeKI brief:** Examines Universal Links testing made easy. Contribute to ethanhuang13/knil development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Apple](https://search.developer.apple.com/appsearch-validation-tool) — iOS Dev Weekly · Issue 364 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `10th August 2018`
  **NeKI brief:** Explains App Search API Validation Tool with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Branch](https://branch.io/resources/aasa-validator) — iOS Dev Weekly · Issue 364 — Article · Topics: Testing
  **Published:** `10th August 2018`
  **NeKI brief:** The page documents an AASA validator for checking Apple's apple-app-site-association files used by Universal Links.
- [Non-Destructive Image Editing with PSPDFKit](https://pspdfkit.com/blog/2018/image-documents) — iOS Dev Weekly · Issue 363 — Article · Topics: Testing
  **Published:** `3rd August 2018`
  **NeKI brief:** Did you know that PNG/JPG files have a secret place for storing metadata? Use our SDK and mark up images just as you would with PDFs. The twist? All your annotations are still editable when you open them with PSPDFKit. Test it out with PDF Viewer and…
- [‎DevCleaner](https://itunes.apple.com/app/devcleaner/id1388020431) — iOS Dev Weekly · Issue 361 — Article · Topics: Testing
  **Published:** `20th July 2018`
  **NeKI brief:** That 4TB disk option in the new MacBook Pro is a bit 💸💸💸 isn’t it! There is another way if you’re short on disk space though. This app will find old and (potentially) unused device symbols from previous point releases of iOS that you may no longer be testing…
- [battle tested networking library](https://github.com/twitter/ios-twitter-network-layer) — iOS Dev Weekly · Issue 361 — Source repository · Topics: Developer Community & Business · Networking · Testing
  **Published:** `20th July 2018`
  **NeKI brief:** Examines battle tested networking library, focusing on is this a networking library where every request only returns the first 280 characters of data? 🤣 no, of course it isn’t. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Distribute your iOS apps to beta testers faster with auto-provisioning](https://blogs.msdn.microsoft.com/vsappcenter/announcing-auto-provisioning-build-and-distribute-apps-faster) — iOS Dev Weekly · Issue 360 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `13th July 2018`
  **NeKI brief:** Get your iOS apps in the hands of your testers faster with the new auto-provisioning capability in App Center. We’ve added this capability into the install portal, so you can automate the distribution process, enable testers, and team members to install the…
- [Money](https://github.com/Flight-School/Money) — iOS Dev Weekly · Issue 358 — Source repository · Topics: Developer Tools · Testing
  **Published:** `29th June 2018`
  **NeKI brief:** Examines Money, focusing on described as a precise, type-safe representation of a monetary amount in a given currency, this library is extracted from…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Apple Silently Launched Creative Testing in App Store Search Ads](https://asostack.com/apple-secretly-launched-creative-testing-in-app-store-search-ads-761a9f7b8abb) — iOS Dev Weekly · Issue 354 — Article · Topics: App Distribution & Store Operations · Objective-C & Cocoa · Testing
  **Published:** `1st June 2018`
  **NeKI brief:** Examines Mobile marketers and developers can as of now test different Apple Search Ads assets in the App Store. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Want to automatically build, test, and release your apps? Try App Center](https://www.youtube.com/watch?v=RDluKlJneZA) — iOS Dev Weekly · Issue 353 — Video · Topics: Developer Tools · Testing
  **Published:** `25th May 2018`
  **NeKI brief:** Examines Want to automatically build, test, and release your apps? Try App Center, focusing on from the creators of hockeyapp: ship better apps faster by connecting your app’s github repo and automating the rest!…. Use it as a focused research reference for related Apple-platform work.
- [Visual Studio IntelliCode](https://blogs.msdn.microsoft.com/visualstudio/2018/05/07/introducing-visual-studio-intellicode) — iOS Dev Weekly · Issue 352 — Article · Topics: Testing
  **Published:** `18th May 2018`
  **NeKI brief:** Explores Visual Studio IntelliCode in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Senior iOS Developer - HubSpot - Dublin, Ireland - Office based](https://www.hubspot.com/jobs/apply?gh_jid=172571) — iOS Dev Weekly · Issue 352 — Article · Topics: Swift · Testing
  **Published:** `18th May 2018`
  **NeKI brief:** Lead exciting and company critical projects while using the latest iOS technology - Swift and MVVM.
- [Microsoft and GitHub Present: A Solution for Mobile CI](https://aka.ms/appcentermarketplace) — iOS Dev Weekly · Issue 351 — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `11th May 2018`
  **NeKI brief:** Examines Microsoft and GitHub Present: A Solution for Mobile CI, focusing on automate the build-test-distribute process for your mobile projects in github. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [iOS Springboard Security](https://medium.com/@dfplaughton/ios-springboard-security-revisited-f55d7f057e4a) — iOS Dev Weekly · Issue 350 — Article · Topics: Security & Privacy · Testing
  **Published:** `4th May 2018`
  **NeKI brief:** Examines iOS Springboard Security, focusing on there’s a couple of lessons to be learned from this article by damien laughton. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Generating Testing Device Wallpapers](https://david-smith.org/blog/2018/04/25/generating-testing-device-wallpapers) — iOS Dev Weekly · Issue 349 — Article · Topics: Testing
  **Published:** `27th April 2018`
  **NeKI brief:** David Smith not only celebrated a bit of a milestone this week 🎉but also wrote about a little technique he has for identifying which testing watch device is paired with which phone.
- [milestone this week](https://david-smith.org/blog/2018/04/25/pedometer-plus-equals-5-million) — iOS Dev Weekly · Issue 349 — Article · Topics: Testing
  **Published:** `27th April 2018`
  **NeKI brief:** Examines Pedometer += 5,000,000 - David Smith, Independent iOS Developer. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [RFC: In-Line Tests for Swift](https://forums.swift.org/t/rfc-in-line-tests/12111) — iOS Dev Weekly · Issue 349 — Tutorial · Topics: Developer Community & Business · Swift · Testing
  **Published:** `27th April 2018`
  **NeKI brief:** Examines RFC: In-Line Tests for Swift, focusing on i’ve not really much more to say about this than i really like this idea. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [SwiftLint](https://github.com/realm/SwiftLint) — iOS Dev Weekly · Issue 347 — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **Published:** `13th April 2018`
  **NeKI brief:** Documents SwiftLint integration, configurable rule sets, and regex custom rules for enforcing project conventions. Distinguishes syntax-filtered lint rules from slower compiler-log analysis, and explains nested configuration and toolchain selection.
- [latest release](https://github.com/realm/SwiftLint/releases/tag/0.25.1) — iOS Dev Weekly · Issue 347 — Source repository · Topics: Developer Community & Business · Swift · Testing
  **Published:** `13th April 2018`
  **NeKI brief:** Examines latest release, focusing on the author’s note that said a couple of weeks ago that i was going to link to some established, and well maintained frameworks and when i came…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Why work with simulators when you can test with real devices in the cloud?](https://blogs.msdn.microsoft.com/vsappcenter/continuous-quality-ship-better-apps-faster-with-visual-studio-app-center) — iOS Dev Weekly · Issue 345 — Article · Topics: Testing
  **Published:** `30th March 2018`
  **NeKI brief:** Discusses Why work with simulators when you can test with real devices in the cloud?, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [Get a sneak peek at the new App Center iOS Tester App](https://blogs.msdn.microsoft.com/vsappcenter/how-and-why-we-built-our-new-visual-studio-app-center-tester-apps-preview-now-available) — iOS Dev Weekly · Issue 341 — Article · Topics: Testing
  **Published:** `2nd March 2018`
  **NeKI brief:** We’re excited to announce that HockeyApp for App Center, our native iOS app, is now available! The app enables you to instantly distribute the latest and greatest iOS app builds to your beta testers faster, and with fewer clicks, so you and your testers can…
- [Xcode’s Secret Performance Tests](http://indiestack.com/2018/02/xcodes-secret-performance-tests) — iOS Dev Weekly · Issue 341 — Article · Topics: Performance · Testing · Xcode
  **Published:** `2nd March 2018`
  **NeKI brief:** Explores Xcode’s Secret Performance Tests in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Succulent](https://github.com/cactuslab/Succulent) — iOS Dev Weekly · Issue 341 — Source repository · Topics: Developer Tools · Testing
  **Published:** `2nd March 2018`
  **NeKI brief:** Presents Succulent, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [The Big List of Naughty Strings](https://github.com/minimaxir/big-list-of-naughty-strings) — iOS Dev Weekly · Issue 341 — Source repository · Topics: Developer Tools · Foundation & Data Formats · Testing
  **Published:** `2nd March 2018`
  **NeKI brief:** Examines So the latest Unicode crash bug was fixed recently, and obviously Apple are going to take care of these on an operating system level. But do you test your apps with anything that’s not standard? Maybe you should give thi Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Prototyping in Sketch](https://blog.sketchapp.com/prototyping-libraries-on-sketch-cloud-and-an-official-ios-ui-kit-in-sketch-49-bf090c70796c) — iOS Dev Weekly · Issue 341 — Article · Topics: Testing
  **Published:** `2nd March 2018`
  **NeKI brief:** The page covers “Prototyping in Sketch” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Tired of manually publishing updates to your iOS apps?](https://blogs.msdn.microsoft.com/vsappcenter/distribute-apps-faster-with-visual-studio-app-center-and-azure-functions-part-i) — iOS Dev Weekly · Issue 339 — Article · Topics: Testing
  **Published:** `16th February 2018`
  **NeKI brief:** The page covers “Tired of manually publishing updates to your iOS apps?” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Serialization - Speed and Size](https://holtwick.de/blog/serialization) — iOS Dev Weekly · Issue 339 — Tutorial · Topics: Developer Community & Business · Foundation & Data Formats · Objective-C & Cocoa
  **Published:** `16th February 2018`
  **NeKI brief:** Walks through Serialization - Speed and Size with practical Apple-platform examples. Use it to understand the underlying workflow, identify assumptions and trade-offs, and adapt the ideas carefully while checking API availability and behavior against current SDK documentation.
- [Unit testing asynchronous Swift code](https://www.swiftbysundell.com/posts/unit-testing-asynchronous-swift-code) — iOS Dev Weekly · Issue 339 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `16th February 2018`
  **NeKI brief:** Explores Unit testing asynchronous Swift code in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Promises by Google](https://github.com/google/promises) — iOS Dev Weekly · Issue 337 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `2nd February 2018`
  **NeKI brief:** Examines Promises by Google, focusing on the author’s note that recommend checking out promises if you hate the messiness that comes with nested async operations. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Optimizing Sketch Files](https://www.smashingmagazine.com/2018/01/reduce-app-optimizing-sketch-files) — iOS Dev Weekly · Issue 337 — Article · Topics: Product Design · Testing
  **Published:** `2nd February 2018`
  **NeKI brief:** Examines Let’s be honest: It. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift Design Patterns](https://www.hackingwithswift.com/store/swift-design-patterns) — iOS Dev Weekly · Issue 337 — Article · Topics: Swift · Testing
  **Published:** `2nd February 2018`
  **NeKI brief:** Examines Swift Design Patterns, focusing on whether you’re new to swift, or just looking to brush up on your skills, paul hudson’s new book on design patterns seems…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [Using Unit Tests to Identify & Avoid Memory Leaks](https://www.swiftbysundell.com/posts/using-unit-tests-to-identify-avoid-memory-leaks-in-swift) — iOS Dev Weekly · Issue 329 — Article · Topics: Swift · Testing
  **Published:** `1st December 2017`
  **NeKI brief:** Explores Using Unit Tests to Identify & Avoid Memory Leaks in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Kotlin/Objective-C Interoperability](https://blog.jetbrains.com/kotlin/2017/11/kotlinnative-v0-4-released-objective-c-interop-webassembly-and-more) — iOS Dev Weekly · Issue 328 — Article · Topics: Objective-C & Cocoa · Systems Programming · Testing
  **Published:** `24th November 2017`
  **NeKI brief:** Examines We’re happy to announce the release of Kotlin/Native v0.4, KotlinConf 2017 edition! This release adds support for accessing Objective-C APIs on iOS and macOS, WebAssembly target pl. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [cloud based testing service](https://channel9.msdn.com/Events/Connect/2017/T197) — iOS Dev Weekly · Issue 327 — Article · Topics: Testing
  **Published:** `17th November 2017`
  **NeKI brief:** Presents cloud based testing service, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [The Essentials of iOS App Testing For iPhone X](https://mobiletestingblog.com/2017/11/05/the-essentials-of-ios-app-testing-for-iphone-x) — iOS Dev Weekly · Issue 326 — Article · Topics: Testing
  **Published:** `10th November 2017`
  **NeKI brief:** The article outlines essential iOS app-testing considerations for the iPhone X, including its distinct device and interface behavior.
- [WhatsNew](https://github.com/BalestraPatrick/WhatsNew) — iOS Dev Weekly · Issue 325 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **Published:** `3rd November 2017`
  **NeKI brief:** Examines WhatsNew, focusing on almost nobody reads app update information in the app store anymore, so how do you let your users know about what’s new…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Free Mobile App Testing on Real iOS Devices with Kobiton](http://www.kobiton.com/freetrial) — iOS Dev Weekly · Issue 321 — Article · Topics: Graphics, Media & Games · Testing
  **Published:** `6th October 2017`
  **NeKI brief:** Kobiton is a mobile device cloud that lets you test mobile, Web and hybrid apps on real iOS devices. Test your way with manual and automation testing. Automatically generated activity logs help you track your progress. Supports Appium 1.6.4. Sign up for a no…
- [Is Apple Still Detail-Oriented?](https://hackernoon.com/dive-into-the-details-of-ios-11-is-apple-still-detail-oriented-fe70af065a7d) — iOS Dev Weekly · Issue 319 — Article · Topics: Testing
  **Published:** `22nd September 2017`
  **NeKI brief:** Examines Few days ago, Apple had their fall special event at Steve Jobs Theater located inside Apple Park, unveiling the all screen iPhone X, and later pushing iOS 11 GM to beta testers, wh. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Container like Devops for iOS development environment](https://veertu.com/getting-started-anka-trials) — iOS Dev Weekly · Issue 318 — Article · Topics: Performance · Testing
  **Published:** `15th September 2017`
  **NeKI brief:** Explores Container like Devops for iOS development environment in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [A story about Swift source compatibility](http://www.jessesquires.com/blog/a-story-about-swift-source-compat) — iOS Dev Weekly · Issue 311 — Article · Topics: Swift · Testing
  **Published:** `28th July 2017`
  **NeKI brief:** Remember the announcement of the Swift source compatibility test suite? Well here’s a happy story from Jesse Squires about why it’s valuable and how he added his project to it!
- [iOS 11 Code Examples](https://github.com/artemnovichkov/iOS-11-by-Examples) — iOS Dev Weekly · Issue 307 — Source repository · Topics: Developer Tools · Testing
  **Published:** `30th June 2017`
  **NeKI brief:** Examines iOS 11 Code Examples, focusing on if you’d like to play with the latest ios 11 apis, but don’t feel like reading the docs or rolling out your own mini…. Use it as a focused research reference for related Apple-platform work, and verify version-specific.
- [one of our events](https://www.buddybuild.com/blog/buddybuild-events-at-wwdc17) — iOS Dev Weekly · Issue 303 — Article · Topics: Apple Platform Ecosystem · CI/CD & Automation · Testing
  **Published:** `2nd June 2017`
  **NeKI brief:** Explores one of our events in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Swift Source Compatibility Test Suite Now Available](https://swift.org/blog/swift-source-compatibility-test-suite) — iOS Dev Weekly · Issue 298 — Article · Topics: Swift · Testing
  **Published:** `28th April 2017`
  **NeKI brief:** Examines Swift Source Compatibility Test Suite Now Available, focusing on well this is a little surprising! to ensure minimal source compatibility issues in future versions of swift, apple…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [TestDrive](https://github.com/JohnSundell/TestDrive) — iOS Dev Weekly · Issue 298 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `28th April 2017`
  **NeKI brief:** Examines Quickly try out any Swift pod or framework in a playground - JohnSundell/TestDrive. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [What is the value of iOS code signing?](https://krausefx.com/blog/the-developer-part-of-ios-code-signing-doesnt-add-any-security-to-anything) — iOS Dev Weekly · Issue 298 — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `28th April 2017`
  **NeKI brief:** Do we really need code signing today? Felix Krause argues that we don’t (with the exception of local development and AdHoc builds) and it’s hard to disagree. The code signing that you add has never been used for App Store builds and with TestFlight, it’s…
- [Using protocol compositon for dependency injection](http://merowing.info/2017/04/using-protocol-compositon-for-dependency-injection) — iOS Dev Weekly · Issue 297 — Article · Topics: Architecture · Dependency Injection · Testing
  **Published:** `21st April 2017`
  **NeKI brief:** Explores Using protocol compositon for dependency injection in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [FengNiao](https://github.com/onevcat/FengNiao) — iOS Dev Weekly · Issue 295 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `7th April 2017`
  **NeKI brief:** FengNiao scans an iOS project for image and resource references to identify unused assets. Use it as a cleanup candidate generator, then verify dynamic names and storyboard or runtime lookups before deleting anything.
- [Spry](https://github.com/Quick/Spry) — iOS Dev Weekly · Issue 290 — Source repository · Topics: Developer Tools · Testing
  **Published:** `3rd March 2017`
  **NeKI brief:** Examines Spry, focusing on ever wanted to use nimble unit tests inside a playground? then spry will be what you’re looking for. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [quick demo app](https://github.com/steventroughtonsmith/AlternateIconTest) — iOS Dev Weekly · Issue 285 — Source repository · Topics: Developer Tools · Testing
  **Published:** `27th January 2017`
  **NeKI brief:** Examines quick demo app, focusing on more 10.3 changes! this is a slightly strange feature, but the new beta allows apps to include two icons and change…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [TinyConsole](https://github.com/Cosmo/TinyConsole) — iOS Dev Weekly · Issue 280 — Source repository · Topics: Developer Tools · Testing
  **Published:** `9th December 2016`
  **NeKI brief:** Ever wanted to see console output directly inside your app? At first I thought this might be a little gimmicky but I can actually see real world uses for apps that need to be tested in the field, or even in a field. 😁
- [Zendesk: 3 months free for iOS Dev Weekly readers](https://www.zendesk.com/in-app-customer-service) — iOS Dev Weekly · Issue 278 — Article · Topics: Swift · Testing
  **Published:** `25th November 2016`
  **NeKI brief:** Profiles Zendesk’s in-app customer-support tooling for embedding help and issue reporting inside an iOS product. Evaluate SDK integration, privacy and data handling, operational ownership, and user-experience trade-offs before adopting a vendor support channel.
- [Our Experience with App Store Search Ads](http://blog.supertop.co/post/153268162187/search-ads) — iOS Dev Weekly · Issue 277 — Article · Topics: App Distribution & Store Operations · Objective-C & Cocoa · Testing
  **Published:** `18th November 2016`
  **NeKI brief:** Examines Apple started rolling out Search Ads on the U.S. App Store last month, offering developers and marketers an opportunity to promote their apps on the search screen of the iOS App St. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [PlaygroundTDD](https://github.com/WhiskerzAB/PlaygroundTDD) — iOS Dev Weekly · Issue 276 — Source repository · Topics: Developer Tools · Testing
  **Published:** `11th November 2016`
  **NeKI brief:** Examines PlaygroundTDD, focusing on chris schools and gabriel peart with a small library that adds a playgroundtestobserver to easily run your tests directly…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [The Touch Bar on your iPad](https://github.com/bikkelbroeders/TouchBarDemoApp) — iOS Dev Weekly · Issue 276 — Source repository · Topics: Developer Tools · Graphics, Media & Games · Testing
  **Published:** `11th November 2016`
  **NeKI brief:** Examines Allows you to use your macOS Touch Bar from an iPad (through USB connection) or on-screen by pressing the Fn-key. - bikkelbroeders/TouchBarDemoApp. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [demo video](https://www.youtube.com/watch?v=RZLx03OPpUU) — iOS Dev Weekly · Issue 276 — Video · Topics: Graphics, Media & Games · Testing
  **Published:** `11th November 2016`
  **NeKI brief:** Want to develop for the touch bar on-device, but don’t have a shiny new MacBook? Andreas Verhoeven and Robbert Klarenbeek have just the thing for you. I haven’t tested this myself as I still haven’t upgraded to Sierra but it looks good from the demo video.
- [How to run your iPhone test on AWS Device Farm](http://www.mobdesignapps.fr/blog/2016/9/17/running-your-test-on-aws-device-farm) — iOS Dev Weekly · Issue 271 — Article · Topics: Personal Essays · Testing
  **Published:** `7th October 2016`
  **NeKI brief:** Explores How to run your iPhone test on AWS Device Farm in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [How to generate haptic feedback with UIFeedbackGenerator](https://www.hackingwithswift.com/example-code/uikit/how-to-generate-haptic-feedback-with-uifeedbackgenerator) — iOS Dev Weekly · Issue 267 — Article · Topics: Swift · Testing · UIKit
  **Published:** `9th September 2016`
  **NeKI brief:** Explores How to generate haptic feedback with UIFeedbackGenerator in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [FiraCode](https://github.com/tonsky/FiraCode) — iOS Dev Weekly · Issue 264 — Source repository · Topics: Developer Tools · Testing
  **Published:** `18th August 2016`
  **NeKI brief:** Examines Free monospaced font with programming ligatures. Contribute to tonsky/FiraCode development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [PMHTTP](https://github.com/postmates/PMHTTP) — iOS Dev Weekly · Issue 264 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `18th August 2016`
  **NeKI brief:** Examines PMHTTP, focusing on kevin ballard with a new networking library written in swift but compatible with objective-c, pmhttp. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [reference implementation](https://github.com/tomkowz/NetworkLayerExample) — iOS Dev Weekly · Issue 263 — Source repository · Topics: Architecture · Core Data · Developer Tools
  **Published:** `11th August 2016`
  **NeKI brief:** Examines reference implementation, focusing on tomasz szulc on building network architecture that isn’t dependent on any third party libraries, or any apple provided…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [How Apple is experimenting with tvOS top charts](http://blog.equinux.com/2016/05/apple-changes-apple-tv-os-top-charts-algorithm) — iOS Dev Weekly · Issue 253 — Article · Topics: App Distribution & Store Operations · Product Design · Testing
  **Published:** `3rd June 2016`
  **NeKI brief:** Examines It makes sense to do this kind of testing on the tvOS App Store as right now it’s smaller, and frankly less important than the main store. This seems like a very sensible change though. Along with the app review time cha Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Networking](https://github.com/3lvis/Networking) — iOS Dev Weekly · Issue 251 — Source repository · Topics: Developer Tools · Networking · Testing
  **Published:** `20th May 2016`
  **NeKI brief:** Examines Networking, focusing on new networking library from elvis nuñez which shipped a 1.0 this week. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [search problems](http://techcrunch.com/2016/05/05/apples-app-store-search-is-completely-broken-right-now) — iOS Dev Weekly · Issue 249 — Article · Topics: App Distribution & Store Operations · Objective-C & Cocoa · Testing
  **Published:** `6th May 2016`
  **NeKI brief:** Analyzes problems with App Store search during an early period. Follow it for historical storefront and ranking context, while treating the reported behavior as version-specific.
- [Running UI Tests on iOS With Ludicrous Speed](https://pspdfkit.com/blog/2016/running-ui-tests-with-ludicrous-speed) — iOS Dev Weekly · Issue 248 — Article · Topics: Personal Essays · Testing
  **Published:** `29th April 2016`
  **NeKI brief:** Explains Running UI Tests on iOS With Ludicrous Speed, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [speeding up the test suite](https://corner.squareup.com/2016/04/debugging-ios9-test-slowness.html) — iOS Dev Weekly · Issue 248 — Article · Topics: Cross-Platform & Web · Developer Tools · Testing
  **Published:** `29th April 2016`
  **NeKI brief:** Examines The Corner is Square's technical blog covering software engineering, APIs, data, open source and more. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Under the Radar](https://www.relay.fm/radar/24) — iOS Dev Weekly · Issue 247 — Article · Topics: Testing
  **Published:** `22nd April 2016`
  **NeKI brief:** If you’re on the fence about whether to attend, you’ve still got about an hour to get your name in the hat for the lottery. If you need a little advice on the decision, why not take the next 30 minutes and listen to the latest episode of Under the Radar with…
- [available on GitHub](https://github.com/fbsamples/f8app) — iOS Dev Weekly · Issue 246 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Testing
  **Published:** `15th April 2016`
  **NeKI brief:** Examines Source code of the official F8 app of 2017, powered by React Native and other Facebook open source projects. - fbsamples/f8app. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Using Xcode’s Schemes to run a subset of your tests](http://artsy.github.io/blog/2016/04/06/Testing-Schemes) — iOS Dev Weekly · Issue 245 — Article · Topics: Developer Tools · Testing · Xcode
  **Published:** `8th April 2016`
  **NeKI brief:** Explains Using Xcode’s Schemes to run a subset of your tests with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical.
- [wrote about](http://qualitycoding.org/xcode-vs-appcode-testing) — iOS Dev Weekly · Issue 245 — Article · Topics: Testing · Xcode
  **Published:** `8th April 2016`
  **NeKI brief:** Explains wrote about with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Using Git Hooks to prevent commiting test code](http://appventure.me/2016/04/04/prevent-accidental-test-code-commits) — iOS Dev Weekly · Issue 245 — Article · Topics: Developer Tools · Testing
  **Published:** `8th April 2016`
  **NeKI brief:** Explains Using Git Hooks to prevent commiting test code with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [Creating Swift Frameworks for iOS, watchOS, and tvOS](http://basememara.com/creating-cross-platform-swift-frameworks-ios-watchos-tvos-via-carthage-cocoapods) — iOS Dev Weekly · Issue 243 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Swift
  **Published:** `25th March 2016`
  **NeKI brief:** Explains Creating Swift Frameworks for iOS watchOS and tvOS with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [GitHub repository](https://github.com/joemasilotti/TestingNSURLSession) — iOS Dev Weekly · Issue 242 — Source repository · Topics: Developer Tools · Networking · Testing
  **Published:** `18th March 2016`
  **NeKI brief:** Provides the GitHub repository source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Over $45,000 is up for grabs in the tvOS App Challenge](https://applovin.com/appchallenge) — iOS Dev Weekly · Issue 240 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `4th March 2016`
  **NeKI brief:** Examines Reach over a billion daily users in mobile games. AppLovin helps consumer brands and gaming apps scale their business profitably. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [xcbuild](https://github.com/facebook/xcbuild) — iOS Dev Weekly · Issue 240 — Source repository · Topics: Developer Tools · Testing
  **Published:** `4th March 2016`
  **NeKI brief:** Provides the xcbuild source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [xctool](https://github.com/facebook/xctool) — iOS Dev Weekly · Issue 240 — Source repository · Topics: Developer Tools · Testing
  **Published:** `4th March 2016`
  **NeKI brief:** Provides the xctool source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Xcode 7.3 b4, Swift 2.2](http://www.russbishop.net/xcode-7-3-b4-swift-2-2) — iOS Dev Weekly · Issue 239 — Article · Topics: Swift · Testing · Xcode
  **Published:** `26th February 2016`
  **NeKI brief:** Explains Xcode 7.3 b4 Swift 2.2 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [#selector](https://github.com/apple/swift-evolution/blob/master/proposals/0022-objc-selectors.md) — iOS Dev Weekly · Issue 239 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `26th February 2016`
  **NeKI brief:** What’s new the latest release of Swift 2.2? Russ Bishop has a good round up as always. I like the new Swift version availability checks and the removal of the ugly, C style __SOMETHING__ symbols. The new #selector functionality is also in this release which…
- [simctl](https://github.com/plu/simctl) — iOS Dev Weekly · Issue 238 — Source repository · Topics: Developer Tools · Personal Essays · Testing
  **Published:** `19th February 2016`
  **NeKI brief:** If you’re running unit and UI tests on multiple simulator versions then it’s likely that your test suite is taking a long time to run. Not a great situation. Johannes Plunien has a project here that uses simctl and xctool to run tests in parallel without…
- [associated library](https://github.com/linkedin/LayoutTest-iOS) — iOS Dev Weekly · Issue 235 — Source repository · Topics: Developer Tools · Testing
  **Published:** `29th January 2016`
  **NeKI brief:** Provides an iOS library and examples for testing view layout code with unit tests. It is useful when making layout behavior executable and regression-testable instead of relying only on visual inspection.
- [Knuff](https://github.com/KnuffApp/Knuff) — iOS Dev Weekly · Issue 234 — Source repository · Topics: App Services & Extensions · Developer Tools · Testing
  **Published:** `22nd January 2016`
  **NeKI brief:** The GitHub repository contains Knuff, an open-source macOS utility for testing and sending Apple Push Notification service payloads.
- [Feature Toggles](http://martinfowler.com/articles/feature-toggles.html) — iOS Dev Weekly · Issue 234 — Tutorial · Topics: Cross-Platform & Web · Developer Community & Business · Testing
  **Published:** `22nd January 2016`
  **NeKI brief:** Explains Feature Toggles with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [running tests](https://github.com/fastlane/scan) — iOS Dev Weekly · Issue 221 — Source repository · Topics: CI/CD & Automation · Developer Tools · Personal Essays
  **Published:** `23rd October 2015`
  **NeKI brief:** Presents running tests, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Preparing to Test Receipt Validation for iOS](https://www.andrewcbancroft.com/2015/10/05/preparing-to-test-receipt-validation-for-ios) — iOS Dev Weekly · Issue 220 — Article · Topics: Testing
  **Published:** `16th October 2015`
  **NeKI brief:** Examines This walk-through should provide guidance to get you ready to work with receipts in your iOS application. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Volkswagen](https://github.com/cezheng/Volkswagen-Xcode) — iOS Dev Weekly · Issue 220 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `16th October 2015`
  **NeKI brief:** Examines Detects when your Xcode tests are being run in a CI server, and makes them pass:see_no_evil: - cezheng/Volkswagen-Xcode. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [FBSimulatorControl](https://github.com/facebook/FBSimulatorControl) — iOS Dev Weekly · Issue 215 — Source repository · Topics: Developer Tools · Testing
  **Published:** `11th September 2015`
  **NeKI brief:** Want to run tests on several iOS simulator versions at the same time? This new library by Facebook aims to make that possible. It supports iOS 7, 8 and 9 and should save you a load of time.
- [SafariAutoLoginTest](https://github.com/mackuba/SafariAutoLoginTest) — iOS Dev Weekly · Issue 212 — Source repository · Topics: Developer Tools · Testing
  **Published:** `21st August 2015`
  **NeKI brief:** Provides the SafariAutoLoginTest source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [How on Earth the Facebook iOS Application is so large](http://quellish.tumblr.com/post/126712999812/how-on-earth-the-facebook-ios-application-is-so) — iOS Dev Weekly · Issue 212 — Article · Topics: Testing
  **Published:** `21st August 2015`
  **NeKI brief:** This is really cool. Over time your projects (especially if you work on a large app) are going to accumulate code which is no longer used. This tool finds that code and adds warnings to Xcode for what it finds. Sounds like a good idea to me.
- [disabled again](http://9to5mac.com/2015/08/13/ios-9-testflight) — iOS Dev Weekly · Issue 211 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `14th August 2015`
  **NeKI brief:** Explains disabled again, focusing on the concrete UIKit or iOS implementation technique and the trade-offs relevant to production apps.
- [Brent Simmons’ latest post](http://inessential.com/2015/08/11/swift_diary_11_objective-swift) — iOS Dev Weekly · Issue 211 — Tutorial · Topics: Developer Community & Business · Swift · Testing
  **Published:** `14th August 2015`
  **NeKI brief:** Explains Brent Simmons’ latest post with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [watchOS 2 apps can now be uploaded and distributed to internal testers](http://www.macstories.net/news/apple-updates-testflight-app-with-support-for-ios-9-and-watchos-2-betas-app-thinning) — iOS Dev Weekly · Issue 210 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `7th August 2015`
  **NeKI brief:** We’re probably 5-6 weeks out from a final iOS 9/watchOS 2 release and while we haven’t yet got TestFlight support for iOS 9, watchOS 2 apps can now be uploaded and distributed to internal testers. I’d expect to see full iOS 9 support added very shortly…
- [Pilot and Boarding](https://github.com/fastlane/pilot) — iOS Dev Weekly · Issue 208 — Source repository · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `24th July 2015`
  **NeKI brief:** Examines The best way to manage your TestFlight testers and builds from your terminal - fastlane-old/pilot. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Boarding](https://github.com/fastlane/boarding) — iOS Dev Weekly · Issue 208 — Source repository · Topics: CI/CD & Automation · Developer Tools · Testing
  **Published:** `24th July 2015`
  **NeKI brief:** Examines Instantly create a simple signup page for TestFlight beta testers - fastlane/boarding. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [thoughts on automation](https://krausefx.com/blog/letting-computers-do-the-hard-work) — iOS Dev Weekly · Issue 208 — Article · Topics: CI/CD & Automation · Testing
  **Published:** `24th July 2015`
  **NeKI brief:** The page covers “thoughts on automation” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Half-Assed](http://furbo.org/2015/07/22/half-assed) — iOS Dev Weekly · Issue 208 — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Product Design
  **Published:** `24th July 2015`
  **NeKI brief:** Discusses Half-Assed, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [worth a read](http://bitsplitting.org/2015/07/23/six-in-one) — iOS Dev Weekly · Issue 208 — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Product Design
  **Published:** `24th July 2015`
  **NeKI brief:** Examines Craig Hockenberry's "Half-Assed" calls out the disparity between Apple's Mac and iOS App Stores with respect to app analytics, limiting customer reviews from be. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [NotificationExtensionTest](https://github.com/hamzasood/NotificationExtensionTest) — iOS Dev Weekly · Issue 206 — Source repository · Topics: Developer Tools · Graphics, Media & Games · Testing
  **Published:** `10th July 2015`
  **NeKI brief:** Animated GIF notifications for everyone! Hamza Sood has been digging around with an undocumented feature in El Capitan. Check out the demo video for a quick look at what’s possible. Note: This may never make it as a feature we can use, but it’s interesting…
- [Dixie](https://github.com/Skyscanner/Dixie) — iOS Dev Weekly · Issue 205 — Source repository · Topics: Developer Tools · Testing
  **Published:** `3rd July 2015`
  **NeKI brief:** Examines Dixie, turning chaos to your advantage. Contribute to Skyscanner/Dixie development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [UI Testing with Xcode 7](https://medium.com/@larcus94/ui-testing-with-xcode-7-221d16bad276) — iOS Dev Weekly · Issue 204 — Article · Topics: Developer Tools · Testing · Xcode
  **Published:** `26th June 2015`
  **NeKI brief:** Explains UI Testing with Xcode 7 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [ImagePickerSheetController](https://github.com/larcus94/ImagePickerSheetController) — iOS Dev Weekly · Issue 204 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `26th June 2015`
  **NeKI brief:** Examines Replicate of the custom photo action sheet in iMessage - lerboe/ImagePickerSheetController. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [tests from the command line with XCTest](https://krausefx.com/blog/run-xcode-7-ui-tests-from-the-command-line) — iOS Dev Weekly · Issue 204 — Article · Topics: Developer Tools · Personal Essays · Testing
  **Published:** `26th June 2015`
  **NeKI brief:** The article explains how to run Xcode 7 UI tests from the command line with XCTest for automated iOS testing workflows.
- [On conversational UIs](http://interconnected.org/home/2015/06/16/conversational_uis) — iOS Dev Weekly · Issue 203 — Article · Topics: Testing
  **Published:** `19th June 2015`
  **NeKI brief:** Discusses conversational user interfaces and the interaction model behind them. Follow it for concrete input, feedback, and state-design considerations when building assistant-like experiences.
- [CocoaPods and the Quality Index](http://blog.cocoapods.org/CocoaPods.org-Two-point-Five) — iOS Dev Weekly · Issue 202 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `12th June 2015`
  **NeKI brief:** This CocoaPods post describes the CocoaPods.org quality index and its role in evaluating packages. Follow it for historical package-discovery and metadata context, while treating the scoring model as time-bound.
- [Apple begins releasing the first set of 3rd party Watch apps](http://9to5mac.com/2015/03/26/apple-watch-apps-3) — iOS Dev Weekly · Issue 191 — Article · Topics: Testing
  **Published:** `27th March 2015`
  **NeKI brief:** Reports Apple's early, selected-developer release of third-party Apple Watch apps before general submission opened. It provides launch-era context for the watchOS ecosystem.
- [usual suspects](https://itunes.apple.com/us/app/mlb.com-at-bat/id493619333?mt=8&at=10laZc) — iOS Dev Weekly · Issue 191 — Article · Topics: Testing
  **Published:** `27th March 2015`
  **NeKI brief:** The App Store page publicly documents the MLB application, including its product listing and app-store metadata.
- [The state of iOS testing in 2015](http://www.mokacoding.com/blog/ios-testing-in-2015) — iOS Dev Weekly · Issue 191 — Article · Topics: Testing
  **Published:** `27th March 2015`
  **NeKI brief:** Examines In this post we. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Xcode Coverage](https://github.com/jonreid/XcodeCoverage) — iOS Dev Weekly · Issue 191 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `27th March 2015`
  **NeKI brief:** Provides the Xcode Coverage source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [7 Minute Workout](https://itunes.apple.com/gb/app/7-minute-workout/id650762525?mt=8) — iOS Dev Weekly · Issue 185 — Article · Topics: Testing
  **Published:** `13th February 2015`
  **NeKI brief:** Examines Stuart Hall with the final post in his detailed look at the business of his 7 Minute Workout app. This has been a fascinating series of posts (here are parts 1, 2, 3 and 4 if you missed them) and this post covers the res Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [App Developer Friends: Try TestFlight](http://blog.supertop.co/post/108759935377) — iOS Dev Weekly · Issue 182 — Article · Topics: Testing
  **Published:** `23rd January 2015`
  **NeKI brief:** Explains App Developer Friends: Try TestFlight, focusing on the concrete UIKit or iOS implementation technique and the trade-offs relevant to production apps.
- [Same Tests, Different Class](http://indiestack.com/2015/01/same-tests-different-class) — iOS Dev Weekly · Issue 182 — Article · Topics: Concurrency · Networking · Testing
  **Published:** `23rd January 2015`
  **NeKI brief:** Explains Same Tests Different Class with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [follow up discussion](http://indiestack.com/2015/01/brents-feedback) — iOS Dev Weekly · Issue 182 — Article · Topics: Concurrency · Networking · Testing
  **Published:** `23rd January 2015`
  **NeKI brief:** Explains follow up discussion with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Debugging: A Case Study](http://www.objc.io/issue-19/debugging-case-study.html) — iOS Dev Weekly · Issue 176 — Article · Topics: Cross-Platform & Web · Developer Tools · Testing
  **Published:** `12th December 2014`
  **NeKI brief:** Explains Debugging A Case Study with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [great tips on the same subject](http://indiestack.com/2014/12/xcode-consolation) — iOS Dev Weekly · Issue 176 — Article · Topics: Testing · Xcode
  **Published:** `12th December 2014`
  **NeKI brief:** The latest objc.io was published this week and as always, it’s a good one. This article by Peter Steinberger was my favourite from this issue though, it’s an in depth investigation into a specific bug in PSPDFKit and is fascinating to read. Daniel Jalkut…
- [The Smartest App Banners](http://in.tapstream.com/iosdev/22) — iOS Dev Weekly · Issue 172 — Article · Topics: Testing
  **Published:** `14th November 2014`
  **NeKI brief:** Explains The Smartest App Banners, focusing on the concrete iOS implementation technique and the trade-offs relevant to production applications.
- [builds can also be uploaded with iTMSTransporter as well](https://devforums.apple.com/message/1049285) — iOS Dev Weekly · Issue 170 — Article · Topics: Testing
  **Published:** `31st October 2014`
  **NeKI brief:** Explains builds can also be uploaded with iTMSTransporter as well with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [Mac OS X Resources At Your Fingertips](http://cloudbees.com/dev) — iOS Dev Weekly · Issue 167 — Article · Topics: Testing · Xcode
  **Published:** `10th October 2014`
  **NeKI brief:** Explains Mac OS X Resources At Your Fingertips with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [official Apple iBook](https://itunes.apple.com/gb/book/swift-programming-language/id881256329?mt=11) — iOS Dev Weekly · Issue 167 — Article · Topics: Swift · Testing
  **Published:** `10th October 2014`
  **NeKI brief:** The page covers “official Apple iBook” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [dig into the details of how Pay really works](http://www.tuaw.com/2014/10/02/apple-pay-an-in-depth-look-at-whats-behind-the-secure-payment) — iOS Dev Weekly · Issue 166 — Article · Topics: Swift · Testing
  **Published:** `3rd October 2014`
  **NeKI brief:** Explains dig into the details of how Pay really works with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [Overcast is now accidentally an iPad app, too](http://www.marco.org/2014/09/17/overcast-accidentally-universal) — iOS Dev Weekly · Issue 164 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `19th September 2014`
  **NeKI brief:** Explains Overcast is now accidentally an iPad app too with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [tip for replacing launch images with a storyboard](http://oleb.net/blog/2014/08/replacing-launch-images-with-storyboards) — iOS Dev Weekly · Issue 164 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `19th September 2014`
  **NeKI brief:** Launch screen storyboards replace static image variants with adaptive layout, reducing device-specific assets. The migration must avoid app-like initialization work because the system displays the launch screen before the process is ready.
- [new iTunes Connect](http://www.macstories.net/news/apple-updates-itunes-connect-design-rolls-out-testflight-app) — iOS Dev Weekly · Issue 162 — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Testing
  **Published:** `5th September 2014`
  **NeKI brief:** Discusses new iTunes Connect, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [Apples to apples](http://www.jessesquires.com/apples-to-apples-part-two) — iOS Dev Weekly · Issue 160 — Article · Topics: Performance · Swift · Testing
  **Published:** `22nd August 2014`
  **NeKI brief:** Explains Apples to apples with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode 6 and Testing](http://nshipster.com/xctestcase) — iOS Dev Weekly · Issue 156 — Article · Topics: Testing · Xcode
  **Published:** `25th July 2014`
  **NeKI brief:** XCTestCase organizes setup, assertions, expectations and performance measurement around isolated test scenarios. Use expectations for asynchronous completion and deterministic fixtures, keeping tests focused on behavior instead of implementation timing.
- [How to break (and fix) the accessibility of a table view](https://gist.github.com/d-ronnqvist/3584ccf3379f9c318e4f) — iOS Dev Weekly · Issue 155 — Source repository · Topics: Accessibility · Developer Tools · Testing
  **Published:** `18th July 2014`
  **NeKI brief:** Provides the How to break and fix the accessibility of a table view source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current.
- [The importance of bug reporting](http://www.imore.com/importance-of-bug-reporting) — iOS Dev Weekly · Issue 152 — Article · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `27th June 2014`
  **NeKI brief:** I talked about this a few weeks ago but with WWDC behind us and with iOS 8, Yosemite and Swift in our hands it’s even more important to log bugs in this period of beta testing. Now is the time to get the feedback in to Apple on bugs and feature requests…
- [Apple Software Engineering Author, Cupertino](https://jobs.apple.com/search?job=31081438&openJobId=31081438) — iOS Dev Weekly · Issue 152 — Article · Topics: Objective-C & Cocoa · Swift · Testing
  **Published:** `27th June 2014`
  **NeKI brief:** Like the Swift Programming Language book? Want to get your hands on the latest and greatest technologies early, and change the way developers learn about them? Make your mark by joining the documentation team at Apple. We’re looking for an experienced…
- [Swift Programming Language book](https://itunes.apple.com/us/book/swift-programming-language/id881256329?mt=11) — iOS Dev Weekly · Issue 152 — Article · Topics: Swift · Testing
  **Published:** `27th June 2014`
  **NeKI brief:** Explains language guide with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [What Developers Should Know About Apple’s TestFlight](http://www.neglectedpotential.com/2014/06/testflight) — iOS Dev Weekly · Issue 150 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `13th June 2014`
  **NeKI brief:** The article explains what developers should know about Apple's TestFlight beta-distribution service and its practical workflow.
- [Clarification on Beta App Review](http://oleb.net/blog/2014/06/testflight-beta-builds-app-review) — iOS Dev Weekly · Issue 149 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `6th June 2014`
  **NeKI brief:** Ole Begemann (again!) on the new TestFlight service which is going to go live later in the year. Provisioning for beta has been a huge issue for a long time now and it looks like Apple have fixed the vast majority of complaints with these changes (along with…
- [Apple scoops up Burstly, owner of TestFlight](http://www.macworld.com/article/2099906/apple-scoops-up-burstly-owner-of-testflight-beta-testing-platform.html) — iOS Dev Weekly · Issue 135 — Article · Topics: App Distribution & Store Operations · Cross-Platform & Web · Testing
  **Published:** `28th February 2014`
  **NeKI brief:** The Macworld article reports Apple's acquisition of Burstly, the company behind the TestFlight beta-testing platform.
- [NSString and Unicode](http://www.objc.io/issue-9/unicode.html) — iOS Dev Weekly · Issue 133 — Article · Topics: Cross-Platform & Web · Foundation & Data Formats · Testing
  **Published:** `14th February 2014`
  **NeKI brief:** Explains NSString and Unicode with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Identifying iPhone models](http://support.apple.com/kb/ht3939) — iOS Dev Weekly · Issue 130 — Article · Topics: Testing
  **Published:** `24th January 2014`
  **NeKI brief:** Examines Learn how to identify your iPhone model by its model number and other details. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Automating OS X app test build distribution across multiple OS versions](http://www.cimgf.com/2013/12/17/automating-os-x-app-test-build-distribution-across-multiple-os-versions) — iOS Dev Weekly · Issue 125 — Article · Topics: Testing
  **Published:** `20th December 2013`
  **NeKI brief:** Explains Automating OS X app test build distribution across multiple OS versions with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a.
- [XCPretty](https://github.com/mneorr/XCPretty) — iOS Dev Weekly · Issue 124 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `13th December 2013`
  **NeKI brief:** Provides the XCPretty source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [The Build Process](http://www.objc.io/issue-6/build-process.html) — iOS Dev Weekly · Issue 120 — Article · Topics: Cross-Platform & Web · Testing · Xcode
  **Published:** `15th November 2013`
  **NeKI brief:** Explains The Build Process with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Inkpad](https://github.com/sprang/Inkpad) — iOS Dev Weekly · Issue 119 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `8th November 2013`
  **NeKI brief:** Provides the Inkpad source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [BeaconEmitter](https://github.com/lgaches/BeaconEmitter) — iOS Dev Weekly · Issue 119 — Source repository · Topics: Developer Tools · Testing
  **Published:** `8th November 2013`
  **NeKI brief:** Provides macOS code for emitting iBeacon advertisements, based on CoreBluetooth-style beacon behavior. It is useful when prototyping proximity signals or testing beacon consumers without dedicated beacon hardware.
- [OS X Application Testing Mindmap](http://objdev.com/2013/10/OS-X-Application-Testing-Mindmap) — iOS Dev Weekly · Issue 118 — Article · Topics: Testing
  **Published:** `1st November 2013`
  **NeKI brief:** I linked to Nick Arnott’s iOS testing mind map back in issue 58 and now Cory Bohon has taken it and made an alternative version for testing OS X apps. Lots of edge cases mentioned here and this would make a great place to start when planning testing of a new…
- [iOS Snapshot Test Case](https://github.com/facebook/ios-snapshot-test-case) — iOS Dev Weekly · Issue 117 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `25th October 2013`
  **NeKI brief:** Provides the iOS Snapshot Test Case source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [HiBeacons](https://github.com/nicktoumpelis/HiBeacons) — iOS Dev Weekly · Issue 115 — Source repository · Topics: Developer Tools · Testing
  **Published:** `11th October 2013`
  **NeKI brief:** Provides the HiBeacons source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [MLB and iBeacon](http://mashable.com/2013/09/26/mlb-at-the-ballpark-app) — iOS Dev Weekly · Issue 114 — Article · Topics: Testing
  **Published:** `4th October 2013`
  **NeKI brief:** Explains MLB and iBeacon with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Clearly We Have a Problem](http://512pixels.net/2013/09/clearly-we-have-a-problem) — iOS Dev Weekly · Issue 113 — Article · Topics: App Distribution & Store Operations · Testing
  **Published:** `27th September 2013`
  **NeKI brief:** Stephen Hackett examines the fallout from Clear's upgrade and pricing transition, including the difficulty of sustaining an App Store business across new app versions. It is historical product-business context for paid-upgrade decisions.
- [PLCrashReporter beta with ARM64 Support](http://www.plausible.coop/blog?p=181) — iOS Dev Weekly · Issue 112 — Article · Topics: Testing
  **Published:** `20th September 2013`
  **NeKI brief:** Examines Amazingly quick work from Landon Fuller on updating PLCrashReporter with support for ARM64 (which is obviously untested on real hardware at the moment) along with a whole host of other features and improvements as well. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Updated iOS Device Summary with iPhone 5S and iPhone 5C](http://jamesdempsey.net/2013/09/10/updated-ios-device-summary-with-iphone-5s-and-iphone-5c) — iOS Dev Weekly · Issue 111 — Article · Topics: Testing
  **Published:** `13th September 2013`
  **NeKI brief:** James Dempsey with an update to his useful device matrix. We drew a big chart up on the whiteboard this week to sort out what devices needed to have what installed on them to give ourselves a decent set of testing devices. Now I just need to charge them all…
- [AGAsyncTestHelper](https://github.com/hfossli/AGAsyncTestHelper) — iOS Dev Weekly · Issue 109 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `30th August 2013`
  **NeKI brief:** Provides the AGAsyncTestHelper source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [IGHTMLQuery](https://github.com/siuying/IGHTMLQuery) — iOS Dev Weekly · Issue 108 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Testing
  **Published:** `23rd August 2013`
  **NeKI brief:** Provides the IGHTMLQuery source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [ParcelKit](https://github.com/overcommitted/ParcelKit) — iOS Dev Weekly · Issue 104 — Source repository · Topics: Core Data · Objective-C & Cocoa · Testing
  **Published:** `26th July 2013`
  **NeKI brief:** Provides the ParcelKit source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Subliminal](https://github.com/inkling/Subliminal) — iOS Dev Weekly · Issue 98 — Source repository · Topics: Cross-Platform & Web · Objective-C & Cocoa · Testing
  **Published:** `14th June 2013`
  **NeKI brief:** Provides the Subliminal source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Overview of iOS Crash Reporting Tools](http://www.raywenderlich.com/33669/overview-of-ios-crash-reporting-tools-part-1) — iOS Dev Weekly · Issue 95 — Article · Topics: Testing
  **Published:** `24th May 2013`
  **NeKI brief:** Examines Learn how crash reporting works on iOS, how to automatically get and diagnose crash logs, and which crash reporting tool is best for you. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Overlaying application version on top of your icon](http://www.merowing.info/2013/03/overlaying-application-version-on-top-of-your-icon) — iOS Dev Weekly · Issue 84 — Article · Topics: Developer Community & Business · Testing
  **Published:** `8th March 2013`
  **NeKI brief:** Explains Overlaying application version on top of your icon with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [Visualising CATransform3D](https://github.com/honcheng/CATransform3D-Test) — iOS Dev Weekly · Issue 80 — Source repository · Topics: Developer Tools · Testing
  **Published:** `8th February 2013`
  **NeKI brief:** Ever wondered how all of the parameters in a CATransform3D affect it visually? I know I have. This small test app by Muh Hon Cheng is a great way to visualise a transform and learn more about how the parameters work by experimenting with them live.
- [Objective-C Vitamins](http://ashfurrow.com/blog/objective-c-vitamins) — iOS Dev Weekly · Issue 79 — Article · Topics: Accessibility · Objective-C & Cocoa · Testing
  **Published:** `1st February 2013`
  **NeKI brief:** Explains Objective-C Vitamins with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Nocilla](https://github.com/luisobo/Nocilla) — iOS Dev Weekly · Issue 67 — Source repository · Topics: Developer Tools · Networking · Testing
  **Published:** `9th November 2012`
  **NeKI brief:** Provides the Nocilla source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Chaos Testing With UI AutoMonkey](http://cocoamanifest.net/articles/2012/11/chaos-testing-with-ui-automonkey.html) — iOS Dev Weekly · Issue 66 — Article · Topics: Cross-Platform & Web · Developer Tools · Testing
  **Published:** `2nd November 2012`
  **NeKI brief:** Explains Chaos Testing With UI AutoMonkey with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [iOS Device Summary](http://jamesdempsey.net/2012/10/09/ios-device-summary) — iOS Dev Weekly · Issue 63 — Article · Topics: Testing
  **Published:** `12th October 2012`
  **NeKI brief:** James Dempsey with a useful technique for measuring how effectively you are able to test across the full range of released iOS devices. Mark the models/operating systems that you have access to with a star and get an overview of how effective your on-device…
- [Shenzhen](https://github.com/mattt/shenzhen) — iOS Dev Weekly · Issue 62 — Source repository · Topics: Developer Tools · Testing
  **Published:** `5th October 2012`
  **NeKI brief:** Provides the Shenzhen source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Using Network Link Conditioner in iOS 6](http://www.neglectedpotential.com/2012/09/ios6-network-link-conditioner) — iOS Dev Weekly · Issue 60 — Article · Topics: Testing
  **Published:** `21st September 2012`
  **NeKI brief:** The Network Link Conditioner that was introduced on the Mac with 10.7 comes to iOS 6. Rejoice at not having to cripple your Mac network connection to test your app on a slow network.
- [A Mind Map for iOS Testing](http://www.neglectedpotential.com/2012/09/a-mind-map-for-ios-testing) — iOS Dev Weekly · Issue 58 — Article · Topics: Testing
  **Published:** `7th September 2012`
  **NeKI brief:** Explains A Mind Map for iOS Testing with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [SkyLab](https://github.com/mattt/SkyLab) — iOS Dev Weekly · Issue 58 — Source repository · Topics: Developer Tools · Testing
  **Published:** `7th September 2012`
  **NeKI brief:** Provides the SkyLab source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Test Studio for iOS](http://www.tuaw.com/2012/06/21/devjuice-test-studio-for-ios) — iOS Dev Weekly · Issue 47 — Article · Topics: Testing
  **Published:** `22nd June 2012`
  **NeKI brief:** Explains Test Studio for iOS with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Unit Testing with Core Data](http://www.cimgf.com/2012/05/15/unit-testing-with-core-data) — iOS Dev Weekly · Issue 42 — Article · Topics: Core Data · Persistence & Synchronisation · Testing
  **Published:** `18th May 2012`
  **NeKI brief:** Explains Unit Testing with Core Data with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [CGPath Hit Testing](http://oleb.net/blog/2012/02/cgpath-hit-testing) — iOS Dev Weekly · Issue 28 — Article · Topics: Testing
  **Published:** `10th February 2012`
  **NeKI brief:** Performs hit testing against Core Graphics paths by converting touch coordinates into the path's coordinate space and applying the appropriate fill-rule semantics.
- [More iOS device and OS version stats from Instapaper](http://www.marco.org/2011/11/30/more-ios-device-and-os-version-stats-from-instapaper) — iOS Dev Weekly · Issue 18 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `2nd December 2011`
  **NeKI brief:** Marco Arment with a look at the latest device, carrier and iOS version number stats from Instapaper. Looks like iOS 5 is growing steadily but I agree with him that at 50% it seems too early to require it right now.
- [Why you should almost always write a test app for your Radar bug reports](http://boredzo.org/blog/archives/2011-11-09/why-you-should-almost-always-write-a-test-app-for-your-radar-bug-reports) — iOS Dev Weekly · Issue 15 — Article · Topics: Objective-C & Cocoa · Testing
  **Published:** `11th November 2011`
  **NeKI brief:** Explains Why you should almost always write a test app for your Radar bug reports with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because.
- [Breakfast of Champions](http://blog.bluelightninglabs.com/2011/10/breakfast-of-champions) — iOS Dev Weekly · Issue 11 — Article · Topics: Testing
  **Published:** `14th October 2011`
  **NeKI brief:** Explains Breakfast of Champions with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [iOS Integration Testing](http://corner.squareup.com/2011/07/ios-integration-testing.html) — iOS Dev Weekly · Issue 1 — Article · Topics: Cross-Platform & Web · Testing
  **Published:** `5th August 2011`
  **NeKI brief:** Explains iOS Integration Testing, focusing on the concrete UIKit or iOS implementation technique and the trade-offs relevant to production apps.
- [Pangram](https://go.peterfriese.dev/pangram?s=web&t=ext) — Not only Swift · Issue 104 — Article · Topics: AI Development · Testing
  **NeKI brief:** Presents a commercial detector for text attributed to major generative models. Use it only as one probabilistic signal because detector claims do not establish provenance or author intent.
- [DeviceCheck and App Attest: Stopping Fraud in iOS Apps](https://go.peterfriese.dev/firebase-devicecheck-and-app-attest-stopping-fraud?s=web&t=ext) — Not only Swift · Issue 103 — Tutorial · Topics: Testing
  **NeKI brief:** Compares DeviceCheck and App Attest as server-verified signals for mitigating abuse in an iOS app. Use it to frame the client, backend, and risk-model boundaries before treating either mechanism as a complete fraud solution.
- [Arsh](https://dev.to/arshtechpro) — Not only Swift · Issue 103 — Tutorial · Topics: Testing
  **NeKI brief:** Identifies the author profile linked from the newsletter rather than a specific technical article. It is attribution and not a standalone implementation source.
- [Why Normal People Aren’t Using AI Agents](https://go.peterfriese.dev/ai-why-normal-people-arent-using-ai-agents?s=web&t=ext) — Not only Swift · Issue 103 — Article · Topics: AI Development · Testing
  **NeKI brief:** Discusses why AI-agent products can remain hard for ordinary users to adopt. Use it as product-design context, not as evidence for a particular agent capability.
- [SwiftUI's ContentBuilder explained](https://go.peterfriese.dev/swiftui-contentbuilder-explained?s=web&t=ext) — Not only Swift · Issue 101 — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI’s ContentBuilder separates result construction from validation through conditional-conformance structure, reducing type-checking work. Benchmarks connect this compiler design to practical builder performance, making it useful when diagnosing complex conditional SwiftUI content.
- [How Generative and Agentic AI shift concern from technical debt to cognitive debt](http://margaretstorey.com/blog/2026/02/09/cognitive-debt) — Not only Swift · Issue 96 — Article · Topics: AI Development · Testing
  **NeKI brief:** This article covers how generative and agentic AI can shift technical debt into cognitive debt. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [flatMapLatest in swift-async-algorithms](https://github.com/apple/swift-async-algorithms/releases/tag/1.1.3) — Not only Swift · Issue 95 — Source repository · Topics: Concurrency · Swift · Testing
  **NeKI brief:** Explores flatMapLatest in swift-async-algorithms with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [Moltbook is the most interesting place on the internet right now](https://simonwillison.net/2026/Jan/30/moltbook) — Not only Swift · Issue 92 — Article · Topics: Personal Essays · Testing
  **NeKI brief:** This article covers the emergence and implications of the Moltbook agent network. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [GitHub](https://github.com/dbreunig/whenwords) — Not only Swift · Issue 92 — Source repository · Topics: AI Development · Developer Tools · Testing
  **NeKI brief:** A small open-source project from David Breunig that explores a focused words-and-time interaction. The repository is useful for examining how a compact application organizes its domain model, interface behavior, and implementation around a narrow idea.
- [Play](https://youtube.com/watch?v=UXG7U6iFxxM) — Not only Swift · Issue 85 — Video · Topics: Liquid Glass · Product Design · Testing
  **NeKI brief:** Works through supporting iOS 26 Liquid Glass while retaining earlier deployment targets, using availability checks and a custom SwiftUI backport after a library approach fails on iOS 18. Useful for concrete compatibility trade-offs.
