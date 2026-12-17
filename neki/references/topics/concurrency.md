# Concurrency

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** Swift concurrency, async/await, actors, Sendable, tasks, cancellation, and diagnostics.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **1273**

## Direct-source reading

- [What’s New in Swift 6.4?](https://www.kodeco.com/53754585-what-s-new-in-swift-6-4) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-10-30T18:00:16Z`
  **NeKI brief:** Tours Swift 6.4 changes with migration examples for availability checks, memberwise initializers, diagnostics, asynchronous cleanup, and cancellation shielding. Later pages cover XCTest interoperability, weighted progress reporting, and the unified Swift Build toolchain.
- [Testing callbacks with confirmations in Swift Testing](https://tanaschita.com/testing-swift-testing-confirmations) — Tanaschita · article catalogue
  **Published:** `2026-10-26`
  **NeKI brief:** Verifies progress callbacks with Swift Testing confirmations and explicit event counts, including zero occurrences. Explains that confirmations stop observing when their closure returns, and why a continuation is preferable for a single callback result that arrives later.
- [Iterative data loading in Swift | Swift with Majid](https://swiftwithmajid.com/2026/09/29/iterative-data-loading-in-swift) — Swift with Majid · article catalogue
  **Published:** `2026-09-29T00:00:00+00:00`
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [The iOS Simulator Inside Cursor, Claude Code, and Codex - SwiftLee](https://www.avanderlee.com/ai-development/the-ios-simulator-inside-cursor-claude-code-and-codex) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-09-07T13:07:15+00:00`
  **NeKI brief:** Shows how keeping a live iOS Simulator beside an agentic editor shortens the prompt, run, and review loop for interface work. It also frames visual inspection and performance evidence as continuing developer responsibilities.
- [Swift protocols and the main actor | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-protocols-and-the-main-actor) — Swift by Sundell · article catalogue
  **Published:** `2026-07-31`
  **NeKI brief:** Compares isolating an entire protocol with isolating individual requirements. The examples expose how conformance placement can affect a type's actor isolation and why requirement-level annotations give custom actors a more flexible boundary.
- [How to Test iOS Apps in Different Time Zones on a Physical iPhone - SwiftLee](https://www.avanderlee.com/xcode/ios-time-zone-testing-physical-iphone) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-07-20T12:27:42+00:00`
  **NeKI brief:** Compares ways to validate time-sensitive app behavior on a physical iPhone, including automatic time-zone handling and simulated location changes.
- [Unit Testing on macOS: Part 2/2 | Kodeco](https://www.kodeco.com/971-unit-testing-on-macos-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The follow-up adds UI tests, coverage inspection, and asynchronous test cases, highlighting the different failure surfaces that a macOS app needs to exercise.
- [iOS Concurrency with GCD and Operations | Kodeco](https://www.kodeco.com/9461083-ios-concurrency-with-gcd-and-operations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A practical comparison of GCD and Operation-based concurrency focuses on keeping UI work responsive while avoiding races, priority inversion, and deadlocks.
- [Testing in iOS | Kodeco](https://www.kodeco.com/8458722-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** An overview links unit testing, UI testing, and test-driven development into a layered iOS quality strategy, useful for deciding where a regression test belongs.
- [SwiftNIO Tutorial: Practical Guide for Asynchronous Problems | Kodeco](https://www.kodeco.com/8016626-swiftnio-tutorial-practical-guide-for-asynchronous-problems) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Solves promise and future coordination problems in SwiftNIO through a quotations app. The examples expose how chaining, error recovery, and event-loop execution interact when several asynchronous operations must produce one response.
- [Metal Tutorial with Swift 3 Part 2: Moving to 3D | Kodeco](https://www.kodeco.com/728-metal-tutorial-with-swift-3-part-2-moving-to-3d) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Refactors a Metal renderer into nodes, vertex data, model/view/projection matrices, and uniform buffers before drawing a rotating cube. Useful for separating scene transforms from shader code when moving from a flat primitive to 3D geometry.
- [iOS MVVM Tutorial: Refactoring from MVC | Kodeco](https://www.kodeco.com/6733535-ios-mvvm-tutorial-refactoring-from-mvc) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Refactors a controller-driven weather screen into a view model with explicit formatting, binding, and test seams. It clarifies the decision boundary: move presentation transformation and actions out of UIKit while keeping view rendering and navigation at the edge.
- [SwiftUI Tutorial for iOS: Creating Charts | Kodeco](https://www.kodeco.com/6398124-swiftui-tutorial-for-ios-creating-charts) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds custom SwiftUI charts to map application data into visual marks. The examples help distinguish data transformation from chart presentation, a useful boundary when adding legends, scales, or accessibility descriptions.
- [Alamofire: Routing Requests | Kodeco](https://www.kodeco.com/5830-alamofire-routing-requests) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Alamofire request routing centralizes endpoint configuration and removes repeated networking setup. The example is useful for weighing a router’s consistency against hidden coupling, particularly when authentication, retries and request-specific headers diverge.
- [Reactive Programming in iOS with Combine | Kodeco](https://www.kodeco.com/5429795-reactive-programming-in-ios-with-combine) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Combine's publishers, subscribers, transformation, and error-handling model in an iOS context. Useful for deciding where a declarative stream clarifies asynchronous state propagation better than manually coordinated callbacks.
- [Migrating to Swift 6 Tutorial | Kodeco](https://www.kodeco.com/48297451-migrating-to-swift-6-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Frames Swift 6.2 migration around isolation domains, Sendable values, protocol boundaries, and incremental concurrency adoption. Useful for planning a staged conversion: establish safe ownership at crossings before adding actors or moving work away from the main domain.
- [Combine: Intro to Combine | Kodeco](https://www.kodeco.com/4764404-combine-intro-to-combine) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Provides a conceptual introduction to Combine's publishers, subscribers, and events. Useful for orienting a team before it decides whether a reactive pipeline improves a given state-flow problem.
- [Swift Testing: Getting Started | Kodeco](https://www.kodeco.com/45333595-swift-testing-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Swift Testing's #Test and #Expect model alongside parameterized tests and traits, contrasting it with XCTest. Follow it when choosing a modern test structure that works naturally with async Swift code and can run beyond Apple platforms.
- [Swift Concurrency Continuations: Getting Started | Kodeco](https://www.kodeco.com/38838074-swift-concurrency-continuations-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Converts callback- and delegate-shaped APIs into async functions with checked continuations, including a photo-loading example. The key diagnostic value is learning that every continuation must resume exactly once, including failure paths.
- [iOS Concurrency with GCD & Operations | Kodeco](https://www.kodeco.com/38462287-ios-concurrency-with-gcd-operations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers queues, operations, dependencies, cancellation, races, priority inversion, and deadlock. Useful for selecting the appropriate pre-async/await concurrency primitive when work needs explicit ordering or observable lifecycle.
- [iOS Concurrency with GCD and Operations | Kodeco](https://www.kodeco.com/3648-ios-concurrency-with-gcd-and-operations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains GCD and Operation-based concurrency for responsive iOS work. Useful for comparing unstructured queued blocks with operations that expose cancellation, dependencies, and scheduling policy.
- [SwiftUI View Modifiers Tutorial for iOS | Kodeco](https://www.kodeco.com/34699757-swiftui-view-modifiers-tutorial-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Extracts repeated styling and behavior into custom ViewModifier types and demonstrates composing them into a reusable design layer. It is a practical guide to keeping view declarations readable while preserving modifier order and configuration.
- [AsyncSequence & AsyncStream Tutorial for iOS | Kodeco](https://www.kodeco.com/34044359-asyncsequence-asyncstream-tutorial-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** AsyncSequence and AsyncStream are used to turn callback-style events into structured-concurrency streams. The article is valuable for deciding where an event producer owns continuation lifetime, buffering and cancellation rather than leaking those concerns into views.
- [Core Data: Beyond the Basics | Kodeco](https://www.kodeco.com/32317039-core-data-beyond-the-basics) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Core Data’s fetch, sort and filter behavior is explored beyond model creation, including persistent-store access patterns. It is useful when tuning predicates and fetch requests instead of moving all filtering into application memory.
- [SwiftUI and Structured Concurrency | Kodeco](https://www.kodeco.com/31056103-swiftui-and-structured-concurrency) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Connects SwiftUI task-driven loading to structured concurrency, handling cancellation and errors while an image request follows view lifetime. The workflow makes transient UI work easier to reason about than manually retained completion handlers.
- [Rss Reader Tutorial for iOS: How To Make A Simple RSS Reader iPhone App | Kodeco](https://www.kodeco.com/3091-rss-reader-tutorial-for-ios-how-to-make-a-simple-rss-reader-iphone-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Downloads and parses RSS feeds asynchronously, sorts entries, and presents them in a web view. Useful as a compact data-flow example where network retrieval, XML parsing, ordering, and UI navigation need explicit boundaries.
- [Multithreading and Grand Central Dispatch on iOS for Beginners Tutorial | Kodeco](https://www.kodeco.com/3049-multithreading-and-grand-central-dispatch-on-ios-for-beginners-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses asynchronous downloads, notifications, dispatch queues, and locks to keep work off the UI path. Useful for understanding the failure modes behind naive background work before applying modern structured-concurrency equivalents in a current codebase.
- [ViewBuilder Tutorial: Creating Reusable SwiftUI Views | Kodeco](https://www.kodeco.com/30070603-viewbuilder-tutorial-creating-reusable-swiftui-views) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Refactors repeated SwiftUI layouts into generic reusable views using ViewBuilder and constrained content closures. The examples show how type constraints preserve compile-time composition instead of falling back to copied, feature-specific view trees.
- [async/await in Server-Side Swift and Vapor | Kodeco](https://www.kodeco.com/29095914-async-await-in-server-side-swift-and-vapor) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Async/await is applied to Vapor handlers and server-side data access, clarifying how suspension replaces callback nesting. Follow it to inspect actor and task boundaries, especially when shared request state could otherwise become a race.
- [Grand Central Dispatch Tutorial for Swift 5: Part 1/2 | Kodeco](https://www.kodeco.com/28540615-grand-central-dispatch-tutorial-for-swift-5-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The GCD tutorial explains queues, dispatching and coordinating background work in Swift 5. It is useful for recognizing serial-versus-concurrent ownership, though new code should weigh structured concurrency before adding manual queue plumbing.
- [Grand Central Dispatch Tutorial for Swift 5: Part 2/2 | Kodeco](https://www.kodeco.com/28221123-grand-central-dispatch-tutorial-for-swift-5-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The GCD continuation coordinates groups, barriers and concurrent work in Swift 5. Follow it to reason about synchronization and queue ownership, while considering structured concurrency for new code.
- [iPad for iPhone Developers 101 in iOS 6: Custom Input View Tutorial | Kodeco](https://www.kodeco.com/2757-ipad-for-iphone-developers-101-in-ios-6-custom-input-view-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Creates a custom input view and controller, then installs it for a specific editing context. Useful for understanding the UIKit extension point behind specialized keyboards or pickers that replace the standard text-entry input surface.
- [Testing in iOS | Kodeco](https://www.kodeco.com/25842120-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Presents iOS testing workflows for validating application behavior. Use it to route between unit, integration, and UI coverage, ensuring test speed and environment requirements match the behavior being protected.
- [WWDC 2021: Understand Swift Actors | Kodeco](https://www.kodeco.com/25359873-wwdc-2021-understand-swift-actors) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains Swift actors as isolation boundaries for mutable state. Follow it when moving concurrent code toward structured concurrency, identifying which data truly requires serialized access.
- [WWDC 2021: AsyncSequence vs. Combine | Kodeco](https://www.kodeco.com/25254315-wwdc-2021-asyncsequence-vs-combine) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Compares Swift 5.5 AsyncSequence with Combine for processing asynchronous streams. Follow it when choosing a concurrency abstraction, weighing cancellation, back-pressure, composition, and the existing publisher-based ecosystem rather than treating one as universally superior.
- [async/await in SwiftUI | Kodeco](https://www.kodeco.com/25013447-async-await-in-swiftui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Async/await is integrated into SwiftUI task lifecycles, showing how view identity starts and cancels asynchronous work. Follow it to keep loading state tied to the right task rather than allowing stale results to update recycled views.
- [Video Tutorial: Using LLDB in iOS Part 3: Backtraces, Threads, and Frames | Kodeco](https://www.kodeco.com/2426-video-tutorial-using-lldb-in-ios-part-3-backtraces-threads-and-frames) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reads LLDB backtraces, threads, and frames. Useful for locating the execution path and concurrent context behind a stalled or failing operation.
- [Resolver for iOS Dependency Injection: Getting Started | Kodeco](https://www.kodeco.com/22203552-resolver-for-ios-dependency-injection-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Refactors tightly coupled types with Resolver registrations, scopes, argument injection, protocol bindings, and mock containers. Useful for evaluating a service locator-style DI library against explicit injection, particularly where tests require isolated object graphs.
- [Two-Factor Authentication With Vapor | Kodeco](https://www.kodeco.com/21471300-two-factor-authentication-with-vapor) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Implements two-factor authentication in Vapor and separates verification from ordinary login. Use it to trace challenge state, expiry, and recovery boundaries rather than treating a second code as a UI detail.
- [Intermediate iOS Design Patterns | Kodeco](https://www.kodeco.com/1941302-intermediate-ios-design-patterns) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Develops intermediate iOS design-pattern applications. Useful for comparing pattern choices against the actual responsibility, dependency direction, and variation point a codebase needs to manage.
- [Advanced Swift: Error Handling | Kodeco](https://www.kodeco.com/1940818-advanced-swift-error-handling) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This Advanced Swift course treats programming, input and asynchronous failures as different error classes. Its routing value is in deciding where errors are recovered, translated or surfaced, instead of collapsing every failure into one generic catch.
- [SwiftNIO: A simple guide to async on the server | Kodeco](https://www.kodeco.com/1124580-swiftnio-a-simple-guide-to-async-on-the-server) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces SwiftNIO futures and promises for asynchronous server work. Follow it to reason about callback composition, failure propagation, and event-loop scheduling before adopting higher-level async abstractions in a networking service.
- [SOLID in Real-World iOS Apps | Kodeco](https://www.kodeco.com/10480721-solid-in-real-world-ios-apps) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Applies SOLID principles to concrete Swift refactorings rather than treating them as abstract acronyms. Follow it when reducing coupling, especially to test whether a proposed protocol or dependency boundary improves changeability instead of adding indirection.
- [User Diagnostics Reports: Solving app bugs faster with AI Agents - SwiftLee](https://www.avanderlee.com/debugging/introducing-diagnostics-improved-debugging-and-user-support) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-07-13T07:21:09+00:00`
  **NeKI brief:** Describes collecting structured user diagnostics—logs, context, and app state—to give an AI agent enough evidence to reproduce a bug. The workflow connects an in-app report to faster triage without requiring a live debugger session.
- [React to network status updates in SwiftUI](https://nilcoalescing.com/blog/ReactToNetworkStatusUpdatesInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Adapts NWPathMonitor into an AsyncSequence so SwiftUI state can react to connectivity changes with structured cancellation. Follow it when replacing callback plumbing while preserving lifecycle-safe observation.
- [Create an AsyncStream from withObservationTracking() function](https://nilcoalescing.com/blog/AsyncStreamFromWithObservationTrackingFunc) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Builds an AsyncStream from withObservationTracking to bridge observation changes into async sequences. Follow it when an async consumer needs cancellation-aware updates from an observation-based model.
- [Defer in Swift explained with Code Examples - SwiftLee](https://www.avanderlee.com/swift/defer-usage-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-07-06T12:51:59+00:00`
  **NeKI brief:** Explains defer’s reverse-order cleanup semantics, scope boundaries, and Swift 6.4’s support for asynchronous cleanup. The examples help decide where resource-release code belongs and avoid assuming defer runs at task or function completion.
- [Memberwise Initializer in Swift explained with Code Examples](https://www.avanderlee.com/swift/memberwise-initializers) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-29T13:40:35+00:00`
  **NeKI brief:** Shows how Swift synthesizes memberwise initializers for structs, how default values alter their signatures, and when a custom initializer replaces synthesis. Useful for designing value types without accidentally losing convenient construction APIs.
- [AsyncImage improvements in iOS 27](https://nilcoalescing.com/blog/AsyncImageImprovementsInSwiftUIOnIOS27) — Nil Coalescing · article catalogue
  **Published:** `2026-06-22`
  **NeKI brief:** Covers iOS 27 AsyncImage improvements for loading behavior and presentation. Useful when replacing custom image loaders, while checking cache, cancellation, and failure semantics against the deployment target.
- [Swift 6.4: What’s New in Concurrency - SwiftLee](https://www.avanderlee.com/concurrency/swift-6-4-whats-new-in-concurrency) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-21T07:05:27+00:00`
  **NeKI brief:** Surveys Swift 6.4 concurrency additions with runnable examples, highlighting changes that affect isolation, task behavior, and migration choices. It is a compact map for checking which language improvements are relevant before changing production concurrency code.
- [SwiftUI Best Practices, straight from Apple's Xcode 27 Agent Skill - SwiftLee](https://www.avanderlee.com/ai-development/swiftui-best-practices-xcode-27-agent-skill) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-16T08:23:05+00:00`
  **NeKI brief:** Turns Apple’s Xcode 27 SwiftUI guidance into an agent skill covering state flow, view composition, accessibility, and previews. The link is useful for making code-generation prompts enforce framework conventions instead of merely producing compilable views.
- [Using Xcode 27's Agent Skills in Claude, Codex, and Cursor - SwiftLee](https://www.avanderlee.com/ai-development/using-xcode-27s-agent-skills-in-claude-codex-and-cursor) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-09T13:58:37+00:00`
  **NeKI brief:** Demonstrates exporting Xcode 27 agent skills for Claude, Codex, and Cursor, then invoking the same reusable guidance across tools. It addresses portability and setup trade-offs when teams want consistent AI-assisted Swift development workflows.
- [TaskLocal test traits](https://www.pointfree.co/blog/posts/209-tasklocal-test-traits) — Point-Free · article catalogue
  **Published:** `2026-06-04T00:00:00Z`
  **NeKI brief:** A Swift Testing trait can install a task-local value for an entire test or suite, eliminating repetitive `withValue` wrappers. Traits compose, but the approach still depends on task inheritance and must account for Xcode test-support build quirks.
- [WWDC 2026: My predictions and wishes](https://www.avanderlee.com/wwdc/wwdc-2026-my-predictions-and-wishes) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-02T08:36:35+00:00`
  **NeKI brief:** Previews possible WWDC directions around Xcode agentic development, App Store Connect MCP, App Intents, and official agent tooling. Use it as a hypothesis checklist before validating announced capabilities in primary Apple sessions.
- [Using Xcode Instruments to optimize Swift Concurrency Code - SwiftLee](https://www.avanderlee.com/concurrency/using-xcode-instruments-to-optimize-swift-concurrency-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-05-26T07:36:44+00:00`
  **NeKI brief:** Uses Instruments’ concurrency and time-based views to correlate task execution with latency, then validates a change with a second recording. The workflow is a practical guard against optimizing async code from source inspection alone.
- [Recording a Physical iPhone for App Preview Videos - SwiftLee](https://www.avanderlee.com/xcode/record-iphone-app-preview-videos) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-05-18T10:11:37+00:00`
  **NeKI brief:** Details a physical-iPhone capture workflow for App Store previews, including clean status-bar presentation, high-resolution recording, and transfer into marketing edits. It is useful when simulator output cannot represent device-only behavior or appearance.
- [AI-Powered Xcode Simulator Automation (token-efficient) - SwiftLee](https://www.avanderlee.com/ai-development/ai-powered-xcode-simulator-automation-token-efficient) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-05-11T07:16:11+00:00`
  **NeKI brief:** Shows a token-efficient simulator automation loop that uses focused CLI actions and AI agents instead of repeatedly transmitting full UI state. The approach helps balance reproducibility, context cost, and coverage in agent-driven UI testing.
- [Unexpected Task suspension points in Swift Concurrency - SwiftLee](https://www.avanderlee.com/concurrency/unexpected-task-suspension-points-in-swift-concurrency) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-05-04T06:41:29+00:00`
  **NeKI brief:** Explains why seemingly synchronous sections can suspend at hidden async boundaries, such as actor hops and awaited calls inside expressions. The examples help locate latency and ordering surprises when reading concurrent Swift code.
- [Overview of the onChange() modifier in SwiftUI](https://nilcoalescing.com/blog/OverviewOfonChangeInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-04-28`
  **NeKI brief:** The onChange modifier observes Equatable values after SwiftUI updates, with overload differences affecting old and new value access. This overview is useful for choosing the right observation boundary and avoiding feedback loops.
- [Immediate tasks in Swift Concurrency explained](https://www.avanderlee.com/concurrency/immediate-tasks-in-swift-concurrency-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-27T11:46:14+00:00`
  **NeKI brief:** Explains immediate tasks and their execution timing in Swift 6.2, contrasting them with ordinary task scheduling and actor hops. The examples clarify when reduced scheduling latency is useful and where ordering assumptions become unsafe.
- [Xcode Instruments Time Profiler: Improve performance with AI](https://www.avanderlee.com/ai-development/xcode-instruments-time-profiler-improve-performance-with-ai) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-20T09:45:14+00:00`
  **NeKI brief:** Combines Time Profiler recordings with an AI-assisted investigation loop: capture a hot stack, provide the relevant code, and validate the proposed change with another profile. It emphasizes evidence-based optimization over guessing from source alone.
- [Network Requests Optimization using Xcode's Simulator & Agents - SwiftLee](https://www.avanderlee.com/ai-development/network-requests-optimization-using-xcodes-simulator-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-14T09:06:47+00:00`
  **NeKI brief:** Combines simulator observation with agent-assisted profiling to inspect slow network requests, identify repeated work, and verify improvements. It provides a concrete loop for measuring request behavior rather than trusting perceived UI responsiveness.
- [RocketSim 15: VoiceOver Navigator & Pro Simulator Recordings - SwiftLee](https://www.avanderlee.com/xcode/rocketsim-15-voiceover-navigator-pro-simulator-recordings) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-07T07:30:42+00:00`
  **NeKI brief:** Covers RocketSim 15’s VoiceOver navigator and simulator recording controls, including accessibility inspection and polished capture output. The link is useful for shortening the feedback loop between VoiceOver behavior, visual review, and shareable bug evidence.
- [Beta Preview: ComposableArchitecture 2.0](https://www.pointfree.co/blog/posts/206-beta-preview-composablearchitecture-2-0) — Point-Free · article catalogue
  **Published:** `2026-04-01T00:00:00Z`
  **NeKI brief:** Previews Composable Architecture 2.0 changes and their implications for state, effects, and dependency management. Use it to assess an upcoming migration path before adopting beta conventions in a production feature.
- [Xcode Build Optimization using 6 Agent Skills - SwiftLee](https://www.avanderlee.com/xcode/xcode-build-optimization-using-6-agent-skills) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-03-30T10:22:39+00:00`
  **NeKI brief:** Presents six focused agent skills for inspecting Xcode build reports, dependency graphs, and compiler hotspots. The separation turns build optimization into repeatable diagnostics while keeping proposed settings changes tied to measured bottlenecks.
- [The "One More Prompt" risk of agentic coding](https://www.avanderlee.com/ai-development/the-one-more-prompt-risk-of-agentic-coding) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-03-23T10:48:10+00:00`
  **NeKI brief:** Examines how repeated follow-up prompts can expand an agentic coding task beyond its original scope, increasing churn and regressions. The discussion offers a useful boundary-setting heuristic for deciding when to stop prompting and review the diff.
- [CDE - An Attempt to Make Core Data Feel More Like Modern Swift](https://fatbobman.com/en/posts/cde-an-attempt-to-make-core-data-feel-more-like-modern-swift) — Fatbobman · article catalogue
  **Published:** `2026-03-18T14:00:00.000Z`
  **NeKI brief:** Explores a typed modernization layer for Core Data covering model declarations, paths, concurrency, testing, and tooling. The project is useful for judging how far wrappers can improve expressiveness without replacing the persistence engine.
- [Agentic Development: Multi-Project Challenges - SwiftLee](https://www.avanderlee.com/ai-development/agentic-development-multi-project-challenges) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-03-16T13:11:45+00:00`
  **NeKI brief:** Describes the coordination problems agents encounter across multiple repositories, such as context switching, inconsistent conventions, and shared tooling. The proposed workflow helps structure project boundaries before delegating changes that span codebases.
- [Why I'm Still Thinking About Core Data in 2026](https://fatbobman.com/en/posts/why-i-am-still-thinking-about-core-data-in-2026) — Fatbobman · article catalogue
  **Published:** `2026-03-11T14:00:00.000Z`
  **NeKI brief:** Frames Core Data's continuing value against its growing mismatch with Swift concurrency, type safety, and modern model expression. It is a useful requirements analysis for modernization efforts that must preserve existing stores.
- [A 9-Step Framework for Choosing the Right Agent Skill - SwiftLee](https://www.avanderlee.com/ai-development/a-9-step-framework-for-choosing-the-right-agent-skill) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-03-09T08:55:45+00:00`
  **NeKI brief:** Provides a nine-step selection process that matches an agent skill to task scope, evidence needs, and tool permissions. It is useful for avoiding broad, overlapping instructions when a narrowly routed skill would be safer.
- [Why Does Passing NSManagedObjectContext Across Isolation Domains No Longer Error in Swift 6.2? The Real Change Isn't in the Compiler](https://fatbobman.com/en/posts/sendable-nsmanagedobjectcontext) — Fatbobman · article catalogue
  **Published:** `2026-03-04T14:00:00.000Z`
  **NeKI brief:** Explains why NSManagedObjectContext crossing isolation domains no longer errors in Swift 6.2. Use it to review Core Data concurrency assumptions and verify the behavior against the active compiler and SDK.
- [Using an MCP to perform product optimizations - SwiftLee](https://www.avanderlee.com/ai-development/using-an-mcp-to-perform-product-optimizations) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-03-02T13:56:03+00:00`
  **NeKI brief:** Illustrates using an MCP server to connect product data with an optimization workflow, from querying evidence to evaluating an intervention. The article helps distinguish tool integration that improves decisions from automation that merely adds another interface.
- [VoiceOver Navigator & 120 FPS Recordings for Xcode's Simulator](https://www.avanderlee.com/xcode/voiceover-navigator-120-fps-recordings-for-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-24T11:11:21+00:00`
  **NeKI brief:** Shows simulator VoiceOver navigation and 120-FPS recording workflows for inspecting accessibility and animation details. The combination provides more diagnostic fidelity than screenshots when reporting focus order or motion regressions.
- [Swift Testing Agent Skill: Write high quality tests with AI - SwiftLee](https://www.avanderlee.com/ai-development/swift-testing-agent-skill-write-high-quality-tests-with-ai) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-17T09:37:01+00:00`
  **NeKI brief:** Uses a Swift Testing agent skill to guide test naming, setup, assertions, and coverage decisions. The examples show how reusable testing constraints reduce plausible-looking but weak AI-generated tests.
- [Core Data Agent Skill: Now available open-source - SwiftLee](https://www.avanderlee.com/ai-development/core-data-agent-skill-now-available-open-source) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-08T23:15:00+00:00`
  **NeKI brief:** Introduces an open-source Core Data agent skill containing model, migration, fetch, and persistence guidance. It is useful for steering an assistant through framework-specific invariants instead of letting generated code treat Core Data like a generic database.
- [SwiftUI Agent Skill: Build better views with AI](https://www.avanderlee.com/ai-development/swiftui-agent-skill-build-better-views-with-ai) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-02T12:51:55+00:00`
  **NeKI brief:** Demonstrates a SwiftUI agent skill that reviews state ownership, composition, and view refactoring decisions. The link is valuable when using AI to improve an existing hierarchy rather than generating isolated demo views.
- [AI App Development: What I Learned in One Month - SwiftLee](https://www.avanderlee.com/ai-development/ai-app-development-what-i-learned-in-one-month) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-01-25T23:55:00+00:00`
  **NeKI brief:** Reflects on building and shipping an app with AI over a month, separating rapid scaffolding from decisions still requiring human product and engineering judgment. It offers practical signals for evaluating where agent speed creates later maintenance cost.
- [isolated(any) and #isolation - Letting Swift Closures Automatically Inherit Isolation](https://fatbobman.com/en/posts/letting-swift-closures-automatically-inherit-isolation) — Fatbobman · article catalogue
  **Published:** `2026-01-21T14:00:00.000Z`
  **NeKI brief:** Explains how isolated(any) and #isolation let closure-taking APIs preserve the caller's actor context when ordinary inference loses it. The worked solution reduces redundant MainActor annotations while retaining compile-time isolation checks.
- [11 Things I learned after using AI Agents full-time](https://www.avanderlee.com/ai-development/11-things-i-learned-after-using-ai-agents-full-time) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-01-19T11:07:39+00:00`
  **NeKI brief:** Catalogues full-time AI-agent usage lessons around context management, verification, and task decomposition. The observations are useful for designing guardrails that preserve review quality when generation becomes the default implementation path.
- [Agent Skills explained: Replacing AGENTS.md with reusable AI knowledge](https://www.avanderlee.com/ai-development/agent-skills-replacing-agents-md-with-reusable-ai-knowledge) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-01-12T09:13:31+00:00`
  **NeKI brief:** Explains packaging recurring repository guidance as reusable agent skills instead of duplicating large AGENTS.md files. The approach addresses discoverability, selective loading, and keeping project instructions focused on local constraints.
- [Icon Composer: Transforming an AI-generated icon - SwiftLee](https://www.avanderlee.com/workflow/icon-composer-transforming-an-ai-generated-icon) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-01-05T07:53:01+00:00`
  **NeKI brief:** Walks through refining an AI-generated icon in Apple’s Icon Composer, focusing on layers, materials, and platform-ready variants. It is useful for understanding where manual composition remains necessary after image generation.
- [SwiftLee in 2025: A full year as an indie developer - SwiftLee](https://www.avanderlee.com/general/swiftlee-in-2025-a-full-year-as-an-indie-developer) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-12-29T10:37:29+00:00`
  **NeKI brief:** Reviews SwiftLee's 2025 indie-development milestones and the product, publishing, and business choices behind them. Use it as retrospective context when weighing audience growth against sustainable solo-product work.
- [From App Idea to 10K MRR - YouTube Series - SwiftLee](https://www.avanderlee.com/workflow/from-app-idea-to-10k-mrr-youtube-series) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-12-23T07:56:41+00:00`
  **NeKI brief:** Introduces a video case study following an app from initial idea toward recurring revenue, making the product and marketing steps visible. It is useful for assessing indie-app sequencing, not for treating revenue as a guaranteed outcome.
- [9 months of a Swift Concurrency Course](https://www.avanderlee.com/concurrency/9-months-of-a-swift-concurrency-course) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-12-15T08:58:00+00:00`
  **NeKI brief:** Reflects on teaching Swift Concurrency over nine months, identifying the concepts that repeatedly challenge learners and the order that makes them approachable. It is useful for planning a concurrency curriculum around mental models rather than isolated syntax.
- [Battery life on iOS and the myth of killing apps](https://www.avanderlee.com/optimization/battery-life-on-ios-and-the-myth-of-killing-apps) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-12-09T00:00:00+00:00`
  **NeKI brief:** Separates background execution, suspension, and force-quitting from common battery folklore, then identifies energy-saving behaviors that actually matter. The article is a useful diagnostic reference before prescribing app-lifecycle changes for power complaints.
- [The 7 changes I do for every new Xcode project](https://www.avanderlee.com/xcode/the-7-changes-i-do-for-every-new-xcode-project) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-12-01T07:58:55+00:00`
  **NeKI brief:** Collects baseline project-setting decisions intended to reduce later migration debt, including Approachable Concurrency, upcoming features, and Swift 6 mode.
- [Black Friday: SwiftLee Courses & RocketSim - SwiftLee](https://www.avanderlee.com/general/black-friday-swiftlee-courses-rocketsim) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-24T10:19:24+00:00`
  **NeKI brief:** Announces time-limited discounts for RocketSim and SwiftLee courses. Keep it as historical commercial context only; the offer and pricing are inherently stale and should not drive current tooling decisions.
- [Approachable Concurrency in Swift 6.2: A Clear Guide](https://www.avanderlee.com/concurrency/approachable-concurrency-in-swift-6-2-a-clear-guide) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-17T12:11:51+00:00`
  **NeKI brief:** Breaks down the compiler settings behind Approachable Concurrency in Swift 6.2 and shows how new and existing Xcode projects opt into them.
- [Grow on iOS 26 - Liquid Glass Adaptation in UIKit + SwiftUI Hybrid Architecture](https://fatbobman.com/en/posts/grow-on-ios26) — Fatbobman · article catalogue
  **Published:** `2025-11-12T14:12:00.000Z`
  **NeKI brief:** Documents Grow's iOS 26 Liquid Glass migration across UIKit and SwiftUI, including navigation refactors, sheet behavior, bar-button sizing, and CABackdropLayer side effects. Follow it for production integration pitfalls beyond sample code.
- [MainActorMessage & AsyncMessage: Concurrency-safe notifications](https://www.avanderlee.com/concurrency/mainactormessage-asyncmessage-concurrency-safe-notifications) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-10T13:20:40+00:00`
  **NeKI brief:** Introduces concurrency-safe notification messages for actor-isolated consumers, contrasting MainActorMessage with AsyncMessage delivery. The examples show how typed messages replace unstructured NotificationCenter payloads while preserving asynchronous observation.
- [A deep dive into Collections, Sequences, and Iterators in Swift – Donny Wals](https://www.donnywals.com/a-deep-dive-into-collections-sequences-and-iterators-in-swift) — Donny Wals · article catalogue
  **Published:** `2025-11-05T11:49:20+00:00`
  **NeKI brief:** Clarifies the relationship between Collection, Sequence, and IteratorProtocol in Swift. Use it when a custom data source needs the right traversal guarantees and you must distinguish single-pass iteration from multi-pass indexed access.
- [SwiftPostgresClient: Pure Swift Interface for Postgres Workflows - iOS Dev Tools](https://iosdev.tools/blog/swiftpostgresclient) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-11-04T03:30:00+00:00`
  **NeKI brief:** Profiles SwiftPostgresClient as pure Swift Interface for Postgres Workflows. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Simulator Camera: Test your app without a physical device](https://www.avanderlee.com/xcode/simulator-camera-test-your-app-without-a-physical-device) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-03T18:46:15+00:00`
  **NeKI brief:** Shows how to feed camera input through Xcode’s simulator so capture flows can be tested without hardware. It highlights the simulator’s coverage boundary and the cases that still require a physical camera for validation.
- [Build performance analysis for speeding up Xcode builds - SwiftLee](https://www.avanderlee.com/optimization/analysing-build-performance-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-27T10:32:43+00:00`
  **NeKI brief:** Uses Xcode's build reports and timing data to identify slow compilation, then narrows work to expensive files, type checking, and dependency structure. The workflow turns an otherwise vague 'build is slow' complaint into measurable candidates.
- [Opt for Localized Strings | Swiftjective-C](https://swiftjectivec.com/Using-Localized-String-For-Easy-Localization-Refactoring) — Swiftjective-C · article catalogue
  **Published:** `2025-10-22T00:00:00-05:00`
  **NeKI brief:** Moves user-facing literals behind localized string types early, reducing later refactoring while making translators' context and stable key choices part of the implementation contract.
- [SwiftUI Architecture: Structure Views for Reusability and Clarity](https://www.avanderlee.com/swiftui/swiftui-architecture-structure-views-for-reusability-and-clarity) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-21T07:28:53+00:00`
  **NeKI brief:** Refactors oversized SwiftUI view bodies by extracting responsibilities, choosing stable data flow, and isolating reusable components. The examples make the trade-off between abstraction and readable composition concrete for growing screens.
- [Why Swift Migration Tooling Matters](https://www.avanderlee.com/concurrency/swift-migration-tooling-upcoming-swift-features) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-14T07:26:08+00:00`
  **NeKI brief:** Explains how Swift migration tooling previews upcoming language changes and surfaces source edits needed for adoption. It is useful for planning incremental compiler migrations while distinguishing mechanical fixes from semantic concurrency decisions.
- [The 5 biggest mistakes iOS Developers make with async/await - SwiftLee](https://www.avanderlee.com/concurrency/the-5-biggest-mistakes-ios-developers-make-with-async-await) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-07T07:02:52+00:00`
  **NeKI brief:** Reviews common async/await errors such as unstructured tasks, missing cancellation, actor misuse, and accidental sequential work. Each example links the symptom to a safer structured-concurrency design, making it useful during code review.
- [Derived Data: 5 Things iOS Developers Do Wrong - SwiftLee](https://www.avanderlee.com/xcode/derived-data-5-things-ios-developers-do-wrong) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-09-29T07:10:58+00:00`
  **NeKI brief:** Explains what Derived Data contains, why deleting it is not a universal fix, and which Xcode problems stem from stale build state. The guidance helps choose targeted cleanup or diagnosis instead of masking reproducible build issues.
- [App Store Optimization: Real-world Best Practices - SwiftLee](https://www.avanderlee.com/optimization/app-store-optimization-real-world-best-practices) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-09-23T08:03:19+00:00`
  **NeKI brief:** Connects App Store metadata, screenshots, localization, and experiment results to discoverability and conversion decisions. The real-world workflow is useful when prioritizing store changes with measurable funnel impact rather than aesthetic preference.
- [How to unwrap [weak self] in Swift Concurrency Tasks? – Donny Wals](https://www.donnywals.com/how-to-use-weak-self-in-swift-concurrency-tasks) — Donny Wals · article catalogue
  **Published:** `2025-09-18T13:56:57+00:00`
  **NeKI brief:** Explains how weak self interacts with Swift concurrency tasks and object lifetime. Use it to choose capture strategies deliberately, avoiding retain cycles without accidentally discarding work that should complete.
- [Should you opt-in to Swift 6.2’s Main Actor isolation? – Donny Wals](https://www.donnywals.com/should-you-opt-in-to-swift-6-2s-main-actor-isolation) — Donny Wals · article catalogue
  **Published:** `2025-09-11T13:59:33+00:00`
  **NeKI brief:** Weighs opting into Swift 6.2 default MainActor isolation, including migration benefits and accidental UI-executor work. Useful for choosing a project-wide concurrency baseline deliberately.
- [SwiftUI Toggle: A Complete Guide - SwiftLee](https://www.avanderlee.com/swiftui/toggle-switch-a-complete-guide) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-09-09T10:01:00+00:00`
  **NeKI brief:** Covers Toggle binding, labels, custom styles, accessibility, and state-driven behavior in SwiftUI. The examples help select system controls or custom presentation without breaking two-way state updates.
- [Using MainActor.assumeIsolated to Solve Legacy API Compatibility Issues with Swift 6](https://fatbobman.com/en/posts/mainactor-assumeisolated) — Fatbobman · article catalogue
  **Published:** `2025-09-03T14:00:00.000Z`
  **NeKI brief:** Explains how MainActor.assumeIsolated bridges synchronous legacy callbacks to actor-isolated code while preserving Sendable return values. It is useful when Swift 6 diagnostics expose an isolation mismatch that cannot be solved by simply adding async.
- [@ViewBuilder usage explained with code examples - SwiftLee](https://www.avanderlee.com/swiftui/viewbuilder) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-08-31T10:22:04+00:00`
  **NeKI brief:** Explains @ViewBuilder’s result-builder rules, conditional branches, and interaction with opaque View return types. It is useful for diagnosing compiler errors when composing generic SwiftUI content closures.
- [Swift Computed Property: Code Examples - SwiftLee](https://www.avanderlee.com/swift/computed-property) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-08-25T10:41:11+00:00`
  **NeKI brief:** Demonstrates stored-versus-computed property semantics, get/set accessors, lazy alternatives, and async or throwing accessors. The comparisons clarify when derived values should remain synchronous and side-effect free.
- [Property Wrappers in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/property-wrappers) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-08-19T12:08:35+00:00`
  **NeKI brief:** Builds custom property wrappers to centralize storage and projected values, then shows their initialization and composition rules. The article helps evaluate when a wrapper removes duplication without hiding important state transitions.
- [Async await in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/async-await) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-08-11T06:53:59+00:00`
  **NeKI brief:** Introduces async/await with structured tasks, throwing functions, and parallel work, showing how control flow remains readable while operations suspend. It is a practical entry point for replacing callback nesting without losing cancellation semantics.
- [Swift 6 - Sendable, @unchecked Sendable, @Sendable, sending and nonsending](https://fatbobman.com/en/posts/sendable-sending-nonsending) — Fatbobman · article catalogue
  **Published:** `2025-08-06T14:00:00.000Z`
  **NeKI brief:** Compares Sendable, sending, and nonsending boundaries in Swift concurrency. Use it when designing APIs that transfer values across isolation domains and need precise ownership or compiler-checking semantics.
- [Global actor in Swift Concurrency explained with code examples - SwiftLee](https://www.avanderlee.com/concurrency/global-actor) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-08-05T17:14:41+00:00`
  **NeKI brief:** Defines and applies a custom global actor, contrasting it with MainActor and ordinary actors. The examples show how global isolation serializes shared domain work across otherwise unrelated types and functions.
- [Swift Observations AsyncSequence for State Changes](https://useyourloaf.com/blog/swift-observations-asyncsequence-for-state-changes) — Use Your Loaf · article catalogue
  **Published:** `2025-08-04T10:44:12+01:00`
  **NeKI brief:** Connects Swift Observation state changes to AsyncSequence consumption. Use it when a task should react to model updates without Combine, while defining lifetime and cancellation ownership.
- [@isolated(any) - NSHipster](https://nshipster.com/isolated-any) — NSHipster · article catalogue
  **Published:** `2025-08-04T00:00:00-07:00`
  **NeKI brief:** Explains Swift's isolated(any) function parameter for accepting closures whose actor isolation is inferred at the call site. The examples clarify how it can preserve isolation while designing reusable asynchronous APIs.
- [Default Actor Isolation - New Problems from Good Intentions](https://fatbobman.com/en/posts/default-actor-isolation) — Fatbobman · article catalogue
  **Published:** `2025-07-30T14:00:00.000Z`
  **NeKI brief:** Swift 6.2 infers a default actor for otherwise unmarked declarations, reducing annotations but exposing actor-boundary errors in macros and mixed-isolation code. This is useful when auditing migration diagnostics and deciding where explicit isolation remains necessary.
- [Combine and Swift Concurrency: A threading risk - SwiftLee](https://www.avanderlee.com/concurrency/combine-and-swift-concurrency-a-threading-risk) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-07-28T22:05:00+00:00`
  **NeKI brief:** Examines how Combine delivery and Swift concurrency isolation can disagree, especially when receiving values on a scheduler and updating actor-isolated state. It traces the threading hazard and shows patterns for making the handoff explicit.
- [Threads vs. Tasks in Swift Concurrency - SwiftLee](https://www.avanderlee.com/concurrency/threads-vs-tasks-in-swift-concurrency) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-07-21T23:00:00+00:00`
  **NeKI brief:** Contrasts OS threads with Swift tasks, explaining cooperative scheduling, suspension, and why task count need not equal thread count. The model helps reason about concurrency behavior without importing thread-centric assumptions into async code.
- [Approachable Concurrency in Swift Packages](https://useyourloaf.com/blog/approachable-concurrency-in-swift-packages) — Use Your Loaf · article catalogue
  **Published:** `2025-07-21T10:14:20+01:00`
  **NeKI brief:** Applies approachable concurrency settings to Swift packages and explains how target configuration changes diagnostics. Useful for aligning library and application migration plans.
- [Modern Swift Lock: Mutex & the Synchronization Framework - SwiftLee](https://www.avanderlee.com/concurrency/modern-swift-lock-mutex-the-synchronization-framework) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-07-14T23:00:00+00:00`
  **NeKI brief:** Introduces Mutex and the Synchronization framework as a lock-based option for small critical sections, contrasting it with actors. Examples cover protected state and scoped mutation, clarifying when synchronous locking is preferable to an async hop.
- [What is Approachable Concurrency in Xcode 26? – Donny Wals](https://www.donnywals.com/what-is-approachable-concurrency-in-xcode-26) — Donny Wals · article catalogue
  **Published:** `2025-07-09T11:00:33+00:00`
  **NeKI brief:** Explains Xcode 26's approachable concurrency settings and how default actor isolation changes migration ergonomics. Useful when staging strict concurrency adoption without immediately annotating every legacy declaration.
- [Swift Concurrency & Swift 6 Course (Launch offer)](https://www.avanderlee.com/swift/swift-concurrency-course-tutorial-book) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-07-08T07:17:37+00:00`
  **NeKI brief:** Outlines a Swift Concurrency and Swift 6 course covering actors, tasks, async sequences, synchronization, and migration. The structured progression helps teams choose a coherent learning resource instead of collecting disconnected concurrency articles.
- [Sparkle: Distribution apps in- and out of the Mac App Store - SwiftLee](https://www.avanderlee.com/xcode/sparkle-distribution-apps-in-and-out-of-the-mac-app-store) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-30T09:43:46+00:00`
  **NeKI brief:** Explains integrating Sparkle updates for macOS apps while retaining Mac App Store distribution, including signing and channel differences. It helps choose an update architecture that respects each distribution path’s constraints.
- [Solving actor-isolated protocol conformance related errors in Swift 6.2 – Donny Wals](https://www.donnywals.com/solving-actor-isolated-protocol-conformance-related-errors-in-swift-6-2) — Donny Wals · article catalogue
  **Published:** `2025-06-27T15:08:23+00:00`
  **NeKI brief:** Actor-isolated conformances restrict protocol use to a chosen actor, resolving Swift 6.2 isolation diagnostics; callers outside that actor must accept async or isolation handoffs.
- [NotificationCenter.Message - A New Concurrency-Safe Notification Experience in Swift 6.2](https://fatbobman.com/en/posts/notificationcentermessage-a-new-concurrency-safe-notification-experience-in-swift-62) — Fatbobman · article catalogue
  **Published:** `2025-06-25T14:00:00.000Z`
  **NeKI brief:** Introduces Swift 6.2’s concurrency-safe NotificationCenter.Message APIs for typed notifications. Use it to replace loosely typed broadcasts and make notification payloads, isolation, and observer handling explicit.
- [#Playground Macro: Running Code Snippets in Xcode's canvas - SwiftLee](https://www.avanderlee.com/swift/playground-macro-running-code-snippets-in-xcodes-canvas) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-24T07:08:46+00:00`
  **NeKI brief:** Demonstrates Xcode 26's #Playground macro for running named Swift snippets in the canvas and navigating among multiple experiments.
- [What is @concurrent in Swift 6.2? – Donny Wals](https://www.donnywals.com/what-is-concurrent-in-swift-6-2) — Donny Wals · article catalogue
  **Published:** `2025-06-23T10:29:31+00:00`
  **NeKI brief:** Introduces the @concurrent attribute in Swift 6.2 and its relationship to actor isolation and explicitly concurrent execution. Use it when reviewing performance-sensitive code and deciding where opt-in parallel work is safe without weakening data-race guarantees.
- [Default Actor Isolation in Swift 6.2 - SwiftLee](https://www.avanderlee.com/concurrency/default-actor-isolation-in-swift-6-2) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-16T08:24:57+00:00`
  **NeKI brief:** Shows how Swift 6.2 default actor isolation changes unannotated code and how to opt into it during migration. The examples clarify the convenience gained and the explicit Sendable or nonisolated work still required.
- [@concurrent explained with code examples - SwiftLee](https://www.avanderlee.com/concurrency/concurrent-explained-with-code-examples) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-10T15:06:06+00:00`
  **NeKI brief:** Explains the @concurrent attribute and how it permits parallel execution for functions otherwise isolated by default. The examples expose the safety requirements and help decide when parallelism is worth the added isolation annotations.
- [Setting default actor isolation in Xcode 26 – Donny Wals](https://www.donnywals.com/setting-default-actor-isolation-in-xcode-26) — Donny Wals · article catalogue
  **Published:** `2025-06-10T08:00:12+00:00`
  **NeKI brief:** Shows configuring default actor isolation in Xcode 26 and the resulting compiler assumptions. Useful for making concurrency policy explicit at project scope instead of annotating declarations reactively.
- [Unique values in Swift: Removing duplicates from an array - SwiftLee](https://www.avanderlee.com/swift/unique-values-removing-duplicates-array) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-02T08:18:08+00:00`
  **NeKI brief:** Compares duplicate removal by Set conversion with order-preserving approaches, including their performance and Hashable requirements. The trade-off matters when uniqueness must be retained without silently changing collection order.
- [Swift 6 Refactoring in a Camera App - SLIT_STUDIO Development Log](https://fatbobman.com/en/posts/swift6-refactoring-in-a-camera-app) — Fatbobman · article catalogue
  **Published:** `2025-05-28T14:00:00.000Z`
  **NeKI brief:** The SLIT_STUDIO log documents a real Swift 6 refactor in a camera app, where strict concurrency and Sendable diagnostics expose hidden ownership assumptions. It is useful for seeing incremental fixes in feature-rich, hardware-facing code.
- [Billing Grace Period Explained: How It Works and Why It Matters - SwiftLee](https://www.avanderlee.com/optimization/billing-grace-period-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-27T07:01:54+00:00`
  **NeKI brief:** Describes StoreKit subscription billing grace periods, eligibility, and entitlement handling while Apple retries payment. It is useful for implementing a temporary access policy that avoids treating every billing failure as immediate cancellation.
- [Experience the Charm of Swift - One-Click DataFrame Export](https://fatbobman.com/en/posts/experience-the-charm-of-swift-one-click-export-dataframe) — Fatbobman · article catalogue
  **Published:** `2025-05-21T14:00:00.000Z`
  **NeKI brief:** The DataFrame export example shows Swift tabular data moving into a one-click file workflow, connecting typed values with user-facing document output. Follow it when evaluating ergonomics and format boundaries in data-heavy tools.
- [Exploring concurrency changes in Swift 6.2 – Donny Wals](https://www.donnywals.com/exploring-concurrency-changes-in-swift-6-2) — Donny Wals · article catalogue
  **Published:** `2025-05-20T08:30:04+00:00`
  **NeKI brief:** Swift 6.2 adjusts concurrency defaults and diagnostics to reduce migration friction, but teams still need explicit isolation decisions when legacy synchronous APIs cross actor boundaries.
- [Advanced Swift Concurrency: AsyncStream](https://blog.jacobstechtavern.com/p/async-stream) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-05-19T15:01:49.012Z`
  **NeKI brief:** Explains where AsyncStream fits in Swift Concurrency and how to use it for asynchronous event sequences.
- [Institutional Purchases: Understanding and Detecting - SwiftLee](https://www.avanderlee.com/optimization/institutional-purchases-volume-purchase-program) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-19T11:36:50+00:00`
  **NeKI brief:** Explains how Apple institutional or volume purchases differ from ordinary transactions and how an app can detect related installs. The guidance helps interpret download metrics and choose appropriate entitlement or support messaging.
- [Universal Links implementation on iOS - SwiftLee](https://www.avanderlee.com/swiftui/universal-links-ios) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-12T07:18:42+00:00`
  **NeKI brief:** Details Universal Links setup across associated domains, application routing, and fallback behavior when a link cannot open the app. The checklist is useful for diagnosing why valid HTTPS links remain in Safari.
- [Delay an async Task in Swift using the new clock APIs](https://nilcoalescing.com/blog/DelayAnAsyncTaskInSwift) — Nil Coalescing · article catalogue
  **Published:** `2025-05-10`
  **NeKI brief:** Swift 5.7 clock, instant, and duration APIs express an async delay without nanosecond arithmetic and can include tolerance. The example is a useful migration reference for readable, testable timing and cancellation-aware Task scheduling.
- [Testing push notifications on the iOS simulator - SwiftLee](https://www.avanderlee.com/workflow/testing-push-notifications-ios-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-06T07:14:06+00:00`
  **NeKI brief:** Shows a local Mac workflow for sending test push payloads to the iOS simulator, including repeatable payload triggering for teammates. It shortens feedback cycles while preserving the need for device testing of production delivery.
- [Protecting mutable state with Mutex in Swift – Donny Wals](https://www.donnywals.com/protecting-mutable-state-with-mutex-in-swift) — Donny Wals · article catalogue
  **Published:** `2025-04-30T08:18:44+00:00`
  **NeKI brief:** Mutex offers synchronous protected access when an actor would force asynchronous APIs, making it useful for small critical regions but placing deadlock and lock-duration responsibility on the caller.
- [Dependency container on top of task local values in Swift | Swift with Majid](https://swiftwithmajid.com/2025/04/30/dependency-container-on-top-of-task-local-values-in-swift) — Swift with Majid · article catalogue
  **Published:** `2025-04-30T00:00:00+00:00`
  **NeKI brief:** Builds a dependency container using TaskLocal values. Use it when async call chains need contextual dependencies without passing parameters everywhere, while guarding scope and inheritance carefully.
- [SwiftUI ForEach Explained with Code Examples - SwiftLee](https://www.avanderlee.com/swiftui/swiftui-foreach-loop-index) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-04-28T09:00:00+00:00`
  **NeKI brief:** Demonstrates index-aware ForEach patterns and explains identity requirements when iterating collections. The examples help avoid unstable IDs and out-of-range indexing while rendering editable SwiftUI lists.
- [Using singletons in Swift 6 – Donny Wals](https://www.donnywals.com/using-singletons-in-swift-6) — Donny Wals · article catalogue
  **Published:** `2025-04-23T09:41:05+00:00`
  **NeKI brief:** Revisits singleton state under Swift 6 concurrency checking, including isolation and Sendable implications. Useful for deciding whether a shared instance is safe or should become an injected actor-owned dependency.
- [Swift 6.2: A first look at how it's changing Concurrency - SwiftLee](https://www.avanderlee.com/concurrency/swift-6-2-concurrency-changes) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-04-22T09:13:35+00:00`
  **NeKI brief:** Reviews Swift 6.2 concurrency changes that make isolation and asynchronous code more approachable, including compiler defaults and annotations. It is useful for identifying migration-impacting behavior before enabling the new mode across a project.
- [Swift Reduce: Combining elements into a single value - SwiftLee](https://www.avanderlee.com/swift/swift-reduce-combining-elements-into-a-single-value) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-04-15T07:28:50+00:00`
  **NeKI brief:** Uses reduce to fold a collection into sums, dictionaries, and other accumulated values, explaining accumulator typing and initial state. The examples help choose reduce where a single pass is clearer than a multi-step transformation.
- [Using Swift’s defer keyword within async and throwing contexts | Swift by Sundell](https://www.swiftbysundell.com/articles/using-defer-within-async-and-throwing-contexts) — Swift by Sundell · article catalogue
  **Published:** `2025-04-15`
  **NeKI brief:** Explains defer cleanup across async suspension and thrown errors. Use it when file handles, transactions, or temporary state must release reliably without duplicating cleanup paths.
- [SwiftUI Alert Guide + Code Examples - SwiftLee](https://www.avanderlee.com/swiftui/swiftui-alert-presenting) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-04-07T11:44:45+00:00`
  **NeKI brief:** Builds SwiftUI alerts from state, including dynamic messages, multiple actions, and reusable error presentation. The patterns clarify how presentation state should be modeled so alerts do not race with view updates.
- [Implementing Task timeout with Swift Concurrency – Donny Wals](https://www.donnywals.com/implementing-task-timeout-with-swift-concurrency) — Donny Wals · article catalogue
  **Published:** `2025-04-01T08:33:07+00:00`
  **NeKI brief:** A timeout races work against a sleeping task and cancels the loser, giving structured callers a bounded result; cancellation only works if the operation cooperatively checks it.
- [SwiftUI Grid, LazyVGrid, LazyHGrid Explained with Code Examples](https://www.avanderlee.com/swiftui/grid-lazyvgrid-lazyhgrid-gridviews) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-03-31T12:53:32+00:00`
  **NeKI brief:** Compares Grid, LazyVGrid, and LazyHGrid layout behavior, column definitions, and lazy rendering. The article helps select a grid based on content size and scrolling direction rather than treating the APIs as interchangeable.
- [SwiftUI Environment - @Environment, EnvironmentObject, Custom Values](https://fatbobman.com/en/posts/swiftui-environment-concepts-and-practice) — Fatbobman · article catalogue
  **Published:** `2025-03-26T14:12:00.000Z`
  **NeKI brief:** Explains SwiftUI Environment as dependency propagation and value lookup. Use it when shared configuration or services need scoped injection without threading parameters through every intermediate view.
- [Handle Deep Links with Async Algorithms](https://blog.jacobstechtavern.com/p/deep-links-with-async-algorithms) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-03-24T16:02:06.309Z`
  **NeKI brief:** Models deep links as asynchronous event streams and composes routing with Async Algorithms, making navigation ordering, cancellation, and multi-step dependencies explicit instead of scattering URL handling across view lifecycle callbacks.
- [SwiftUI TabView: Explained with Code Examples - SwiftLee](https://www.avanderlee.com/swiftui/tabview-tabbed-views) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-03-24T12:20:10+00:00`
  **NeKI brief:** Explains TabView selection, tab items, styles, and state restoration for multi-section SwiftUI apps. The examples are useful for keeping navigation state explicit while adapting presentation across platforms.
- [Awaiting multiple async tasks in Swift | Swift with Majid](https://swiftwithmajid.com/2025/03/24/awaiting-multiple-async-tasks-in-swift) — Swift with Majid · article catalogue
  **Published:** `2025-03-24T00:00:00+00:00`
  **NeKI brief:** Explains Swift async let for concurrently starting multiple child tasks and awaiting their results. Use it when parallel work has fixed structure and needs clear cancellation and error propagation.
- [Picker in SwiftUI explained with code examples](https://www.avanderlee.com/swiftui/picker-styles-color) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-03-10T13:07:12+00:00`
  **NeKI brief:** Demonstrates Picker bindings and style choices such as menu, segmented, wheel, and navigation-link presentations. It connects control style to platform context and option count instead of only changing appearance.
- [How to plan a migration to Swift 6 – Donny Wals](https://www.donnywals.com/how-to-plan-a-migration-to-swift-6) — Donny Wals · article catalogue
  **Published:** `2025-03-06T14:18:33+00:00`
  **NeKI brief:** Swift 6 migration is staged by measuring strict-concurrency diagnostics, fixing isolation boundaries, and tightening settings incrementally; postponing ownership decisions merely defers compile-time failures.
- [What is Structured Concurrency? - SwiftLee](https://www.avanderlee.com/swift/what-is-structured-concurrency) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-03-03T23:00:00+00:00`
  **NeKI brief:** Introduces structured concurrency’s parent-child task hierarchy, cancellation propagation, and scoped lifetimes. The model explains why task groups and async let are easier to reason about than detached, unowned work.
- [Task.sleep() vs. Task.yield(): The differences explained](https://www.avanderlee.com/concurrency/task-sleep-vs-yield-differences) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-24T13:12:42+00:00`
  **NeKI brief:** Compares Task.sleep, which suspends for a duration and is cancellation-aware, with Task.yield, which merely gives other work a scheduling opportunity. The timing examples clarify which primitive fits throttling, polling, or cooperative responsiveness.
- [Yielding and debouncing in Swift Concurrency | Swift with Majid](https://swiftwithmajid.com/2025/02/18/yielding-and-debouncing-in-swift-concurrency) — Swift with Majid · article catalogue
  **Published:** `2025-02-18T00:00:00+00:00`
  **NeKI brief:** Explains yielding and debouncing techniques with Swift concurrency, showing how tasks can cooperate and suppress redundant work. Follow it for search, input, or event pipelines where cancellation, scheduling fairness, and latest-value behavior must be explicit.
- [Swift 6: What’s New and How to Migrate](https://www.avanderlee.com/concurrency/swift-6-migrating-xcode-projects-packages) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-17T08:53:56+00:00`
  **NeKI brief:** Explains the goals and major changes of Swift 6 and lays out an incremental migration path for Xcode projects and Swift packages.
- [How to develop an app for iOS](https://www.avanderlee.com/swiftui/how-to-develop-an-app-for-ios) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-11T08:52:36+00:00`
  **NeKI brief:** Provides a staged path from installing Xcode and choosing a project structure through building, testing, and distributing an iOS app. It is useful as a newcomer roadmap, not as a substitute for framework-specific references.
- [Task Cancellation in Swift Concurrency | Swift with Majid](https://swiftwithmajid.com/2025/02/11/task-cancellation-in-swift-concurrency) — Swift with Majid · article catalogue
  **Published:** `2025-02-11T00:00:00+00:00`
  **NeKI brief:** Demonstrates cooperative task cancellation in Swift, including checking cancellation and stopping asynchronous work promptly. Useful for preventing stale network or search results from continuing after a view disappears.
- [Parameterized tests in Swift: Reducing boilerplate code](https://www.avanderlee.com/swift-testing/parameterized-tests-reducing-boilerplate-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-04T08:48:32+00:00`
  **NeKI brief:** Shows how Swift Testing parameterization turns repeated assertions into one @Test with arguments, including custom types and combinations, so edge cases can be expanded without duplicating test functions.
- [Mastering TaskGroups in Swift | Swift with Majid](https://swiftwithmajid.com/2025/02/04/mastering-task-groups-in-swift) — Swift with Majid · article catalogue
  **Published:** `2025-02-04T00:00:00+00:00`
  **NeKI brief:** Uses task groups to fan out dynamic child work, collect results, and propagate cancellation. Useful for concurrent aggregation where the number of operations is known only at runtime.
- [Network Link Conditioner: Simulating Slow Networking](https://www.avanderlee.com/debugging/network-link-conditioner-utility) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-27T10:02:13+00:00`
  **NeKI brief:** Shows how Network Link Conditioner profiles latency, bandwidth, and packet loss on Apple platforms. The workflow helps reproduce loading and retry failures under controlled conditions instead of relying on an engineer’s fast local connection.
- [RocketSim 13.0: Builds Apps Faster - SwiftLee](https://www.avanderlee.com/xcode/rocketsim-simulator-tool) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-20T13:39:25+00:00`
  **NeKI brief:** Catalogues RocketSim features such as quick builds, touch recordings, device frames, and simulator controls. The link is useful for deciding which repetitive Simulator tasks can be moved into a faster development utility.
- [SwiftUI Lists: Present rows of data explained with code examples](https://www.avanderlee.com/swiftui/list-style-selection) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-13T23:00:00+00:00`
  **NeKI brief:** Covers SwiftUI List styles, selection bindings, row identity, and background customization. The examples expose platform-specific differences that matter when a list must support both navigation and multi-selection.
- [Solving “Main actor-isolated property can not be referenced from a Sendable closure” in Swift – Donny Wals](https://www.donnywals.com/solving-main-actor-isolated-property-can-not-be-referenced-from-a-sendable-closure-in-swift) — Donny Wals · article catalogue
  **Published:** `2025-01-10T09:17:29+00:00`
  **NeKI brief:** Diagnoses the compiler error caused by accessing main-actor-isolated state from a Sendable closure and presents isolation-aware fixes. Use it when migrating Swift concurrency code, choosing capture strategies, and preserving actor boundaries rather than silencing diagnostics.
- [Sharing 2](https://www.pointfree.co/blog/posts/164-sharing-2) — Point-Free · article catalogue
  **Published:** `2025-01-07T00:00:00Z`
  **NeKI brief:** Sharing 2 expands state persistence tools around a composable Swift interface, allowing local and shared state to use the same dependency-aware model. The update is useful for evaluating migration cost from ad-hoc UserDefaults wrappers.
- [Adopting Swift 6 across the app codebase | Swift with Majid](https://swiftwithmajid.com/2025/01/07/adopting-swift6-across-the-app-codebase) — Swift with Majid · article catalogue
  **Published:** `2025-01-07T00:00:00+00:00`
  **NeKI brief:** Describes a staged approach to adopting Swift 6 across an existing app, including strict concurrency diagnostics and incremental remediation. Useful for planning migration work by ownership boundary, measuring warning debt, and keeping delivery possible during the transition.
- [iOS App Development: How to get started?](https://www.avanderlee.com/swift/ios-app-development-software-how-to) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-06T23:00:00+00:00`
  **NeKI brief:** Maps the software stack for iOS development—from Xcode and SDKs to testing and distribution—and explains how the pieces fit together. It is useful for orienting new developers before they choose third-party tools.
- [SwiftLee in 2024: Lessons learned and achievements - SwiftLee](https://www.avanderlee.com/general/swiftlee-in-2024-lessons-learned-and-achievements) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-30T23:00:00+00:00`
  **NeKI brief:** Reflects on SwiftLee's 2024 launches, including courses and a podcast, and the lessons drawn from operating independently. Follow for creator-business context rather than current Swift or App Store guidance.
- [Why Certain View Modifiers in Swift 6 Cannot Use the @State Property](https://fatbobman.com/en/posts/why-certain-view-modifiers-in-swift-6-cannot-usethe-state-property) — Fatbobman · article catalogue
  **Published:** `2024-12-24T00:12:00.000Z`
  **NeKI brief:** Explains why Swift 6’s stricter concurrency and MainActor rules reject @State in some SwiftUI view modifiers. Use it to align modifier isolation and resolve issues in alignmentGuide or scrollTransition code.
- [Swift Tutorials: Learn Swift with Easy-to-Follow Code Examples](https://www.avanderlee.com/swift/swift-tutorials-learn-swift-code-examples) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-23T09:17:18+00:00`
  **NeKI brief:** Organizes Swift learning around language fundamentals, testing, concurrency, and UI examples, linking concepts to progressively larger exercises. The index is useful for routing a learner to the next missing prerequisite rather than repeating beginner material.
- [Sending vs Sendable in Swift – Donny Wals](https://www.donnywals.com/sending-vs-sendable-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-12-18T09:50:16+00:00`
  **NeKI brief:** sending transfers a value across an isolation boundary once, while Sendable describes reusable safe sharing; confusing them leads either to needless copying or unsafe concurrent access.
- [SwiftUI Button: Custom Styles, Variants, and Best Practices](https://www.avanderlee.com/swiftui/swiftui-button-styles) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-17T00:00:00+00:00`
  **NeKI brief:** Builds reusable ButtonStyle implementations and shows how role, pressed state, and environment values influence rendering. It helps centralize interaction design while retaining SwiftUI’s accessibility and hit-testing behavior.
- [SF Symbol: How to for Swift & SwiftUI](https://www.avanderlee.com/swift/sf-symbol-guide) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-10T12:50:37+00:00`
  **NeKI brief:** Explains selecting SF Symbols, applying weight, scale, rendering modes, and accessibility labels in Swift and SwiftUI. The guidance helps use Apple’s iconography without treating symbols as unannotated decorative images.
- [Testing completion handler based code in Swift Testing – Donny Wals](https://www.donnywals.com/testing-completion-handler-based-code-in-swift-testing) — Donny Wals · article catalogue
  **Published:** `2024-12-04T09:10:47+00:00`
  **NeKI brief:** Completion-handler APIs are adapted into async Swift Testing tests, where continuations and explicit expectations expose callback ordering; missing exactly-once resumption can hang the suite.
- [Enum explained in-depth with code examples in Swift](https://www.avanderlee.com/swift/enumerations) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-03T13:39:07+00:00`
  **NeKI brief:** Explores enum associated values, pattern matching, fallthrough, Equatable conformance, and CaseIterable. The examples show how enums can model state transitions while keeping exhaustive handling enforced by the compiler.
- [Black Friday: 50% discount on RocketSim & Going Indie Course - SwiftLee](https://www.avanderlee.com/general/black-friday-2024) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-11-25T12:39:30+00:00`
  **NeKI brief:** Documents a 2024 promotional bundle for RocketSim and an indie-development course. The article can explain the historical product positioning, but its discounts and calls to action are no longer actionable.
- [Using Transactions Instead of Save in SwiftData and Core Data](https://fatbobman.com/en/posts/using-transactions-instead-of-save-in-swiftdata-and-core-data) — Fatbobman · article catalogue
  **Published:** `2024-11-20T14:00:00.000Z`
  **NeKI brief:** Compares transaction-style persistence work with ordinary save calls in SwiftData and Core Data. Use it when batching mutations, rollback boundaries, and consistency matter more than one-off writes.
- [Contingent pricing for in-app subscriptions - SwiftLee](https://www.avanderlee.com/optimization/contingent-pricing-for-in-app-subscriptions) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-11-19T10:04:11+00:00`
  **NeKI brief:** Explains StoreKit contingent pricing for offering a subscription price conditioned on another purchase, including eligibility and configuration boundaries. It is useful for evaluating retention offers without implementing ad-hoc discount logic.
- [MainActor usage in Swift explained to dispatch to the main thread](https://www.avanderlee.com/swift/mainactor-dispatch-main-thread) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-11-11T09:09:30+00:00`
  **NeKI brief:** Clarifies that MainActor isolation expresses UI-thread access but does not make every operation globally synchronous. Examples contrast annotating declarations, hopping with MainActor.run, and avoiding unnecessary main-thread work.
- [URLSession async await: API Requests & JSON Decoding](https://www.avanderlee.com/concurrency/urlsession-async-await-network-requests-in-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-11-05T00:00:00+00:00`
  **NeKI brief:** Builds URLSession requests with async/await, HTTP validation, decoding, and typed error handling without third-party networking frameworks. The sequence provides a concrete baseline for deciding where retries and cancellation belong.
- [Starting with Project Refactoring - Sharing Five Swift Modules](https://fatbobman.com/en/posts/starting-with-project-refactoring-sharing-five-swift-modules) — Fatbobman · article catalogue
  **Published:** `2024-10-30T14:00:00.000Z`
  **NeKI brief:** A refactoring log extracts five Swift modules from an application, exposing boundaries around shared models, utilities, and feature ownership. Follow it for decisions that reduce coupling without turning every file into a package.
- [Using the #require macro for Swift Testing - SwiftLee](https://www.avanderlee.com/swift-testing/require-macro) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-28T08:01:48+00:00`
  **NeKI brief:** Explains #require as Swift Testing’s throwing precondition for setup and optional unwrapping, contrasting its fail-fast behavior with #expect and showing how failure messages retain useful source context.
- [Vapor and Swift Testing: Running tests in parallel - SwiftLee](https://www.avanderlee.com/swift-testing/vapor-and-swift-testing-running-tests-in-parallel) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-22T08:29:49+00:00`
  **NeKI brief:** Explains why Vapor tests become unsafe under Swift Testing’s parallel execution and shows isolation strategies for shared databases and application state, making the concurrency trade-off concrete for server-side Swift.
- [Reinventing Core Data Development with SwiftData Principles](https://fatbobman.com/en/posts/reinventing-core-data-development-with-swiftdata-principles) — Fatbobman · article catalogue
  **Published:** `2024-10-16T14:00:00.000Z`
  **NeKI brief:** Examines SwiftData through Core Data's persistence principles, highlighting schema, context, and migration trade-offs. Useful when adopting SwiftData without discarding lessons from mature persistence architecture.
- [Security-scoped bookmarks for URL access - SwiftLee](https://www.avanderlee.com/swift/security-scoped-bookmarks-for-url-access) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-14T07:04:44+00:00`
  **NeKI brief:** Shows how macOS security-scoped bookmarks persist permission to user-selected files or directories across launches, including resolving and stopping access. The lifecycle details help avoid sandbox failures and leaked access scopes.
- [How to listen for property changes in an @Observable class using AsyncStreams](https://www.polpiella.dev/observable-property-changes) — Pol Piella · article catalogue
  **Published:** `2024-10-10T00:00:00.000Z`
  **NeKI brief:** AsyncStream can bridge Observation changes into an async consumer, replacing ObservableObject publishers while preserving cancellation and backpressure decisions. The comparison clarifies when a stream should be scoped to a task and when direct observation is simpler.
- [The Going Indie Podcast with Antoine van der Lee - SwiftLee](https://www.avanderlee.com/general/the-going-indie-podcast-with-antoine-van-der-lee) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-08T10:19:48+00:00`
  **NeKI brief:** Introduces interviews with indie creators about leaving employment, shipping products, and building sustainable businesses. Use the series for varied experience reports, not as a prescriptive career or financial plan.
- [Migrating Combine to AsyncAlgorithms](https://blog.jacobstechtavern.com/p/migrating-combine-to-asyncalgorithms) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-10-07T16:15:57.105Z`
  **NeKI brief:** Guides a migration from Combine pipelines to AsyncAlgorithms, focusing on how asynchronous stream operations translate.
- [How to run Swift Data and Core Data operations in the background and share models across concurrency contexts](https://www.polpiella.dev/core-data-swift-data-concurrency) — Pol Piella · article catalogue
  **Published:** `2024-10-04T00:00:00.000Z`
  **NeKI brief:** Core Data and SwiftData models are context-bound, so background work must pass IDs or values rather than share managed objects across threads. The article builds a stack around that boundary to prevent races and context violations.
- [Using the #expect macro for Swift Testing - SwiftLee](https://www.avanderlee.com/swift-testing/expect-macro) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-30T11:46:30+00:00`
  **NeKI brief:** Walks through #expect’s expression-aware assertions, including equality, errors, and optional values, and shows how the macro records evaluated subexpressions to make failing tests easier to diagnose.
- [NSManagedObjectID and PersistentIdentifier - Mastering Data Identifiers in Core Data and SwiftData](https://fatbobman.com/en/posts/nsmanagedobjectid-and-persistentidentifier) — Fatbobman · article catalogue
  **Published:** `2024-09-25T14:00:00.000Z`
  **NeKI brief:** Core Data's NSManagedObjectID and SwiftData's PersistentIdentifier encode object identity differently across stores and contexts. Comparing their lifecycle and URI-style use helps diagnose stale references and choose safe handoff values between persistence layers.
- [Indie Development: Full Course now Available - SwiftLee](https://www.avanderlee.com/general/indie-development-full-course-now-available) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-24T08:58:23+00:00`
  **NeKI brief:** Presents a course framework for reducing risk while moving from employment toward indie development. It is a useful map of skills and sequencing, while the commercial course content and claims require independent evaluation.
- [Why is my Task running on the main thread?](https://blog.jacobstechtavern.com/p/why-is-task-running-on-main-thread) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-09-23T16:15:11.379Z`
  **NeKI brief:** Builds an intuition for why a Swift Task may execute on the main thread and how actor isolation changes that behavior.
- [Using Traits to annotate and customize test behavior - SwiftLee](https://www.avanderlee.com/swift-testing/using-traits-to-annotate-and-customize-test-behavior) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-17T07:42:39+00:00`
  **NeKI brief:** Introduces Swift Testing traits for tags, bug links, time limits, and conditional execution, demonstrating how metadata and runtime policies can be attached declaratively to individual tests or suites.
- [Swift Testing: Writing a Modern Unit Test](https://www.avanderlee.com/swift-testing/modern-unit-test) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-10T08:19:39+00:00`
  **NeKI brief:** Builds a modern Swift Testing unit test from a small example, covering @Test, #expect, async code, and descriptive names while highlighting the framework’s macro-driven differences from XCTestCase methods.
- [App onboarding funnel optimization to increase conversions](https://www.avanderlee.com/optimization/app-onboarding-funnel-increase-conversions) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-09-02T23:00:00+00:00`
  **NeKI brief:** Breaks onboarding into measurable funnel stages and discusses when to defer account creation, request permissions, or expose value. The advice is useful for testing conversion hypotheses without confusing completion rate with long-term activation.
- [Designing Apps: 5 Methods to improve your workflow](https://www.avanderlee.com/workflow/designing-apps-5-methods-to-improve-your-workflow) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-08-27T07:00:00+00:00`
  **NeKI brief:** Presents five concrete design-workflow practices, from early sketches and component reuse to feedback loops and platform conventions. The link helps teams reduce rework before implementation rather than polishing isolated screens late.
- [Solving “Value of non-Sendable type accessed after being transferred; later accesses could race;” – Donny Wals](https://www.donnywals.com/solving-value-of-non-sendable-type-accessed-after-being-transferred-later-accesses-could-race) — Donny Wals · article catalogue
  **Published:** `2024-08-23T08:48:20+00:00`
  **NeKI brief:** The transfer diagnostic indicates a value is used after crossing isolation; fixing ownership or making the type Sendable is safer than silencing the warning with unchecked annotations.
- [Solving “Task-isolated value of type ‘() async -> Void’ passed as a strongly transferred parameter”](https://www.donnywals.com/solving-task-isolated-value-of-type-async-void-passed-as-a-strongly-transferred-parameter) — Donny Wals · article catalogue
  **Published:** `2024-08-21T08:38:51+00:00`
  **NeKI brief:** The strongly transferred task diagnostic exposes an escaping closure that captures task-isolated state; restructuring captures or adding Sendable boundaries preserves race safety.
- [JSON Parsing in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/json-parsing-decoding) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-08-19T11:58:35+00:00`
  **NeKI brief:** Demonstrates Codable-based JSON decoding, nested models, custom keys, dates, and error diagnosis. The examples provide a dependency-free baseline and show where custom decoding is preferable to weakening model types.
- [Solving “reference to var myVariable is not concurrency-safe because it involves shared mutable state” in Swift](https://www.donnywals.com/solving-reference-to-var-myvariable-is-not-concurrency-safe-because-it-involves-shared-mutable-state-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-08-15T09:50:01+00:00`
  **NeKI brief:** Strict concurrency rejects global or shared mutable variables because accesses can race; actor isolation or immutable snapshots provide a real ownership boundary.
- [@Entry macro: Creating custom environment values in SwiftUI](https://www.avanderlee.com/swiftui/entry-macro-custom-environment-values) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-08-13T18:33:02+00:00`
  **NeKI brief:** Uses SwiftUI’s @Entry macro to declare custom environment values with less boilerplate, then injects and reads them through the view hierarchy. It is useful when sharing dependencies while keeping defaults and ownership explicit.
- [Solving “Converting non-sendable function value may introduce data races” in Swift](https://www.donnywals.com/solving-converting-non-sendable-function-value-may-introduce-data-races-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-08-12T13:23:21+00:00`
  **NeKI brief:** Converting a non-Sendable closure across isolation can capture unsafe state, so annotating the closure or redesigning its inputs is preferable to forcing an unchecked send.
- [Solving “Capture of non-sendable type in @Sendable closure” in Swift](https://www.donnywals.com/solving-capture-of-non-sendable-type-in-sendable-closure-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-08-07T09:28:12+00:00`
  **NeKI brief:** A Sendable closure cannot safely capture non-Sendable state across isolation; moving access behind an actor or capturing an immutable value preserves the compiler's race guarantee.
- [App design: 5 benefits of using system components](https://www.avanderlee.com/optimization/app-design-5-benefits-of-using-system-components) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-08-06T07:00:00+00:00`
  **NeKI brief:** Explains why system controls improve accessibility, localization, consistency, and maintenance compared with fully custom replacements. The trade-offs help decide when visual customization justifies taking on platform behavior yourself.
- [Going Indie: From Side Project to Going Independent](https://www.avanderlee.com/general/from-side-project-to-going-indie) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-29T12:56:44+00:00`
  **NeKI brief:** Outlines a transition from full-time employment to independent app development, including the role of side projects and revenue. Follow for one practitioner's risk-management narrative rather than a universal business formula.
- [Memory consumption when loading UIImage from disk](https://www.avanderlee.com/swiftui/memory-consumption-loading-uiimage-from-disk) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-23T07:00:00+00:00`
  **NeKI brief:** Measures memory impact when loading UIImage data from disk and compares downsampling strategies for large assets. The article is useful for diagnosing image-driven memory spikes before adding caches or arbitrary autorelease workarounds.
- [Why macOS Development is Perfect for Indie Developers](https://www.avanderlee.com/swiftui/macos-development-powerful-utilities) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-16T11:39:36+00:00`
  **NeKI brief:** Describes macOS utility opportunities, lifecycle differences, and distribution considerations learned from shipping indie apps. It is useful for evaluating a Mac companion product where desktop capabilities can justify a separate target.
- [Inspect network traffic using the Xcode Simulator](https://www.avanderlee.com/xcode/inspect-network-traffic-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-08T23:00:00+00:00`
  **NeKI brief:** Compares ways to inspect Simulator network traffic, including proxy configuration and request visibility during development. The workflow helps identify malformed requests, unexpected payloads, and performance problems before server-side investigation.
- [Typed throws in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/typed-throws) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-02T09:42:15+00:00`
  **NeKI brief:** Shows how typed throws constrain a function's error type, including propagation through do-catch and Result. Useful for evaluating where compile-time error specificity improves APIs and where it increases generic/concurrency friction.
- [@Previewable: Dynamic SwiftUI Previews Made Easy](https://www.avanderlee.com/swiftui/previewable-macro-usage-in-previews) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-06-11T07:39:09+00:00`
  **NeKI brief:** Explains how @Previewable works in Xcode 16 and uses it to make SwiftUI previews interactive without adding preview-only state to production views.
- [What's new in Swift 5.10? – Hacking with Swift](https://www.hackingwithswift.com/articles/267/whats-new-in-swift-5-10) — Hacking with Swift articles · article catalogue
  **Published:** `2024-06-09T21:24:13+00:00`
  **NeKI brief:** Swift 5.10 tightens concurrency diagnostics ahead of Swift 6, giving teams an intermediate checkpoint to surface actor and Sendable issues before strict mode becomes mandatory.
- [Swift Package Manager framework creation in Xcode - SwiftLee](https://www.avanderlee.com/swift/creating-swift-package-manager-framework) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-06-04T08:10:16+00:00`
  **NeKI brief:** Creates a Swift package in Xcode and covers Package.swift configuration, platform requirements, dependencies, and local development-package workflows.
- [@preconcurrency usage in swift explained – Donny Wals](https://www.donnywals.com/preconcurrency-usage-in-swift-explained) — Donny Wals · article catalogue
  **Published:** `2024-05-28T19:50:01+00:00`
  **NeKI brief:** @preconcurrency imports legacy APIs with reduced checking during migration, providing a temporary compatibility bridge that should shrink as dependencies gain concurrency annotations.
- [ChatGPT for Swift: Top 5 code generation prompts](https://www.avanderlee.com/swift/chatgpt-code-generation-prompts) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-28T07:00:00+00:00`
  **NeKI brief:** Presents five prompt patterns for generating Swift code, then stresses supplying context, constraints, and tests so output can be reviewed. Useful as a practical checklist for making AI-assisted coding reproducible rather than speculative.
- [Sharing shared state with everyone!](https://www.pointfree.co/blog/posts/139-sharing-shared-state-with-everyone) — Point-Free · article catalogue
  **Published:** `2024-05-24T00:00:00Z`
  **NeKI brief:** Shared state becomes manageable when reads and writes pass through a dependency-aware abstraction instead of global singletons. The article highlights synchronization ownership and test substitution as the trade-off for convenient cross-feature access.
- [MVVM: An architectural coding pattern to structure SwiftUI Views - SwiftLee](https://www.avanderlee.com/swiftui/mvvm-architectural-coding-pattern-to-structure-views) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-21T07:45:24+00:00`
  **NeKI brief:** Separates SwiftUI view rendering from observable view-model state and actions, while discussing when that indirection helps testing and when it adds ceremony. Useful for choosing MVVM boundaries in larger view hierarchies.
- [Repository design pattern in Swift explained using code examples - SwiftLee](https://www.avanderlee.com/swift/repository-design-pattern) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-13T18:45:10+00:00`
  **NeKI brief:** Uses a repository abstraction to isolate persistence or networking from callers, with protocols enabling substitutions in tests. The examples clarify the trade-off between centralized data access and an extra layer of indirection.
- [Xcode Build Insights: Keep track of project compilation times - SwiftLee](https://www.avanderlee.com/xcode/xcode-build-insights-keep-track-of-project-compilation-times) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-07T11:18:19+00:00`
  **NeKI brief:** Demonstrates Xcode Build Insights for recording compilation times and locating expensive targets or files. Useful when turning an anecdotal slow-build complaint into measurable hotspots and prioritised refactoring work.
- [Refactoring to TipKit from AppStorage and Custom Views in SwiftUI | Swiftjective-C](https://swiftjectivec.com/Refactoring-TipKit-SwiftUI-From-Appstorage) — Swiftjective-C · article catalogue
  **Published:** `2024-05-01T00:00:00-05:00`
  **NeKI brief:** Moving TipKit state out of AppStorage replaces custom persistence and presentation logic with framework-managed eligibility, but migration must preserve user-facing dismissal behavior.
- [Solve Missing API declaration using required reason (ITMS-91053)](https://www.avanderlee.com/xcode/missing-api-declaration-required-reason-itms-91053) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-04-30T08:39:33+00:00`
  **NeKI brief:** Explains ITMS-91053 required-reason API failures and maps affected APIs to the privacy manifest declarations App Store validation expects. Useful for diagnosing archive rejection without guessing at unrelated project settings.
- [What is defer in Swift? – Donny Wals](https://www.donnywals.com/what-is-defer-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-04-29T07:00:26+00:00`
  **NeKI brief:** defer guarantees cleanup at scope exit across early returns and thrown errors, making resource release reliable while potentially obscuring ordering when multiple defers stack.
- [Asking AI to Refactor Swift Code | Swiftjective-C](https://swiftjectivec.com/Asking-AI-to-Refactor-my-Swift-Code) — Swiftjective-C · article catalogue
  **Published:** `2024-04-29T00:00:00-05:00`
  **NeKI brief:** AI-assisted refactoring is evaluated through constrained prompts and human review, keeping architectural intent and compilation evidence ahead of superficially plausible edits.
- [Using @Environment in SwiftUI to link Swift Package dependencies - SwiftLee](https://www.avanderlee.com/swiftui/environment-property-wrapper) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-04-23T11:23:35+00:00`
  **NeKI brief:** Shows injecting shared values through SwiftUI's Environment, including defining custom EnvironmentKey values in a Swift package. Useful for keeping package views configurable without hard-coding app-level dependencies.
- [Dispatching to the Main thread with MainActor in Swift – Donny Wals](https://www.donnywals.com/dispatching-to-the-main-thread-with-mainactor-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-04-23T08:46:53+00:00`
  **NeKI brief:** MainActor isolation expresses UI-thread ownership in the type system, replacing ad hoc dispatch calls while making asynchronous hops and actor boundaries explicit.
- [Core Data Reform - Achieving Elegant Concurrency Operations like SwiftData](https://fatbobman.com/en/posts/core-data-reform-achieving-elegant-concurrency-operations-like-swiftdata) — Fatbobman · article catalogue
  **Published:** `2024-04-18T00:20:00.000Z`
  **NeKI brief:** The proposed Core Data reform wraps contexts and queue confinement to approximate SwiftData's actor-oriented access model. It is useful when modernizing legacy persistence while preserving existing stores and managed-object APIs.
- [Bar Chart creation using Swift Charts - SwiftLee](https://www.avanderlee.com/swift-charts/bar-chart-creation-using-swift-charts) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-04-16T09:15:48+00:00`
  **NeKI brief:** Builds a bar chart with Swift Charts by mapping model values to BarMark and configuring axes, labels, and styling. Useful as a concrete starting point for data-driven chart views.
- [Actor reentrancy in Swift explained – Donny Wals](https://www.donnywals.com/actor-reentrancy-in-swift-explained) — Donny Wals · article catalogue
  **Published:** `2024-04-11T11:37:05+00:00`
  **NeKI brief:** Actor methods can be re-entered after an await, so invariants spanning suspension points need local snapshots or validation rather than assuming serialized execution throughout.
- [Statistical significance and its importance with app experiments](https://www.avanderlee.com/general/statistical-significance-app-experiments) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-04-09T07:00:00+00:00`
  **NeKI brief:** Explains why experiment results need statistical significance rather than raw conversion differences, and connects sample size and confidence to product decisions. Useful for avoiding premature conclusions from noisy A/B tests.
- [Identifiable protocol in SwiftUI explained with code examples - SwiftLee](https://www.avanderlee.com/swiftui/identifiable-protocol-object-identifier) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-04-02T08:07:42+00:00`
  **NeKI brief:** Compares stable model identifiers with ObjectIdentifier-based identity in SwiftUI. Useful for understanding how ForEach diffing behaves and why identity must remain stable when rows are updated or reordered.
- [SwiftUI Views and @MainActor](https://fatbobman.com/en/posts/swiftui-views-and-mainactor) — Fatbobman · article catalogue
  **Published:** `2024-03-28T00:12:00.000Z`
  **NeKI brief:** Explains SwiftUI View isolation and MainActor behavior under modern Swift concurrency. Useful for understanding why view code can interact with UI state safely while model work belongs elsewhere.
- [Key press events detection in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/key-press-events-detection) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-03-26T08:41:37+00:00`
  **NeKI brief:** Handles keyboard input in SwiftUI using key-event modifiers and phases, including modifier flags. Useful for making iPad hardware-keyboard and macOS-style shortcuts respond without dropping events into UIKit bridges.
- [Building async button in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2024/03/26/building-async-button-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2024-03-26T00:00:00+00:00`
  **NeKI brief:** Builds an async-aware Button abstraction around Swift concurrency, including in-flight state and completion behavior. It centralizes disabling and progress feedback, preventing duplicate taps while leaving cancellation and error presentation to the caller.
- [Building an AsyncSequence with AsyncStream.makeStream – Donny Wals](https://www.donnywals.com/building-an-asyncsequence-with-asyncstream-makestream) — Donny Wals · article catalogue
  **Published:** `2024-03-25T14:39:55+00:00`
  **NeKI brief:** AsyncStream.makeStream separates continuation creation from consumer iteration, making callback-to-sequence adapters easier to wire while requiring explicit termination and buffering policies.
- [Where Swift Concurrency will run your function? | Swift with Majid](https://swiftwithmajid.com/2024/03/20/where-swift-concurrency-will-run-your-function) — Swift with Majid · article catalogue
  **Published:** `2024-03-20T00:00:00+00:00`
  **NeKI brief:** Explains how actor isolation and executor context determine where an async function runs, correcting the assumption that async automatically means background execution. Use isolation annotations to express UI or shared-state requirements explicitly.
- [The power of consistency in side projects - SwiftLee](https://www.avanderlee.com/optimization/the-power-of-consistency-in-side-projects) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-03-19T08:00:00+00:00`
  **NeKI brief:** Argues that sustained, focused iteration compounds side-project progress and audience signals. Use it to frame execution habits and measurement cadence; the implied revenue outcomes remain anecdotal.
- [Test-Driven Development (TDD) for bug fixes in Swift - SwiftLee](https://www.avanderlee.com/workflow/test-driven-development-tdd-for-bug-fixes-in-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-03-12T09:19:08+00:00`
  **NeKI brief:** Frames a bug fix as a regression test first, then the smallest implementation change that makes it pass. Useful for preserving the failure case and preventing a narrowly fixed defect from returning.
- [Global actors in Swift | Swift with Majid](https://swiftwithmajid.com/2024/03/12/global-actors-in-swift) — Swift with Majid · article catalogue
  **Published:** `2024-03-12T00:00:00+00:00`
  **NeKI brief:** Explains global actors as a way to serialize access across multiple types, extending actor isolation beyond one instance. This is appropriate for shared domains such as UI state, but overuse can turn unrelated work into a needless serialization bottleneck.
- [Async Unit Testing: The Comprehensive Guide](https://blog.jacobstechtavern.com/p/async-unit-testing-in-swift-the-comprehensive) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-03-11T17:15:13.685Z`
  **NeKI brief:** Builds asynchronous unit testing from dependency injection and controllable test doubles through async/await, unstructured tasks, and Combine interoperation. Use the staged examples to reason about deterministic setup, cancellation, and ownership of asynchronous work.
- [Everything you need to know about Swift 5.10 – Donny Wals](https://www.donnywals.com/everything-you-need-to-know-about-swift-5-10) — Donny Wals · article catalogue
  **Published:** `2024-03-07T07:40:56+00:00`
  **NeKI brief:** Surveys Swift 5.10 language and concurrency changes with practical migration context. Useful as a release overview when maintaining projects across compiler and SDK transitions.
- [Optionals in Swift explained: 5 things you should know - SwiftLee](https://www.avanderlee.com/swift/optionals-in-swift-explained-5-things-you-should-know) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-03-05T14:45:22+00:00`
  **NeKI brief:** Walks through optional binding, map/flatMap, nil coalescing, and optional chaining with contrasting examples. Useful for choosing explicit failure handling instead of piling force unwraps into production code.
- [SwiftUI Tasks Blocking the MainActor](https://useyourloaf.com/blog/swiftui-tasks-blocking-the-mainactor) — Use Your Loaf · article catalogue
  **Published:** `2024-03-02T13:38:16+00:00`
  **NeKI brief:** Diagnoses SwiftUI tasks that accidentally block MainActor execution and explains how to move expensive work off the UI executor. Useful for investigating frozen interfaces during async operations.
- [How the Swift compiler knows that DispatchQueue.main implies @MainActor – Ole Begemann](https://oleb.net/2024/dispatchqueue-mainactor) — Ole Begemann · article catalogue
  **Published:** `2024-02-29T18:54:47Z`
  **NeKI brief:** Traces the compiler attribute that lets DispatchQueue.main.async closures satisfy @MainActor isolation, linking source behavior to Swift compiler implementation. It helps explain why some legacy GCD code type-checks while similar queues do not.
- [Third-party libraries acknowledgments using a Settings bundle](https://www.avanderlee.com/workflow/third-party-libraries-acknowledgments-swift-packages) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-02-27T10:05:22+00:00`
  **NeKI brief:** Builds a Settings bundle acknowledgement screen from Swift Package dependencies, turning package metadata into user-visible credits. Useful for satisfying attribution requirements while keeping acknowledgements aligned with dependency changes.
- [Discovering Swift Async Algorithms package | Swift with Majid](https://swiftwithmajid.com/2024/02/26/discovering-swift-async-algorithms-package) — Swift with Majid · article catalogue
  **Published:** `2024-02-26T00:00:00+00:00`
  **NeKI brief:** Surveys Swift Async Algorithms operators for composing streams such as debounce, merge, and throttle. The package can replace bespoke task plumbing, but cancellation and backpressure semantics still need to match the product's event flow.
- [Extensions in Swift: How and when to use them - SwiftLee](https://www.avanderlee.com/swift/extensions) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-02-20T13:59:52+00:00`
  **NeKI brief:** Shows extensions for grouping protocol conformances and related behavior while warning against hiding core state or creating oversized catch-all files. Useful for deciding when an extension improves cohesion versus scattering implementation.
- [The 2FA app that tells you when you get `314159`](https://blog.jacobstechtavern.com/p/building-a-2fa-app-that-detects-patterns) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-02-19T17:15:16.374Z`
  **NeKI brief:** Details a local 2FA-code processing pipeline that generates future six-digit values, detects numeric patterns, and schedules notifications. Follow it for the algorithm, batching, and scheduling constraints of doing substantial computation without turning a small app into a battery problem.
- [How to determine where tasks and async functions run in Swift?](https://www.donnywals.com/how-to-determine-where-tasks-and-async-functions-run-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-02-16T10:57:21+00:00`
  **NeKI brief:** Task execution depends on actor isolation and executor inheritance rather than a simple thread rule; tracing those boundaries prevents incorrect assumptions about UI or background work.
- [How to use @ScaledMetric in SwiftUI for Dynamic Type support](https://www.avanderlee.com/swiftui/scaledmetric-dynamic-type-support) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-02-13T09:08:14+00:00`
  **NeKI brief:** Uses @ScaledMetric to scale custom dimensions with the user's Dynamic Type setting, alongside text styles. Useful when controls and spacing need accessibility scaling without manually observing size categories.
- [App Preview Videos Capturing using the Xcode simulator - SwiftLee](https://www.avanderlee.com/workflow/capture-ios-simulator-video-app-preview) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-02-04T12:26:16+00:00`
  **NeKI brief:** Examines Create App Preview videos using App Store Connect's required specifications without the need of conversions using tools like ffmpeg. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Status bar overrides in the iOS Simulator](https://www.avanderlee.com/workflow/status-bar-overrides-in-the-ios-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-30T08:23:21+00:00`
  **NeKI brief:** Configures Simulator status-bar overrides so time, battery, and connectivity appear deterministic in screenshots and recordings. Useful for producing consistent UI evidence and App Store imagery across capture runs.
- [ScrollView Bounce Behavior configuration in SwiftUI](https://www.avanderlee.com/swiftui/scrollview-bounce-behavior) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-23T08:33:41+00:00`
  **NeKI brief:** Configures ScrollView bounce independently per axis with the modern scrollBounceBehavior modifier. Useful when nested or horizontally paged layouts need controlled elasticity without globally disabling expected scrolling physics.
- [Concurrency-safe global variables to prevent data races - SwiftLee](https://www.avanderlee.com/concurrency/concurrency-safe-global-variables-to-prevent-data-races) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-16T08:39:40+00:00`
  **NeKI brief:** Replaces mutable global state with actor isolation or other synchronization so concurrent tasks cannot race. Useful for auditing legacy globals and choosing an ownership boundary the compiler can enforce.
- [@Observable Macro performance increase over ObservableObject](https://www.avanderlee.com/swiftui/observable-macro-performance-increase-observableobject) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-09T08:00:00+00:00`
  **NeKI brief:** Compares the Observation framework's @Observable macro with ObservableObject, focusing on property-level tracking and view invalidation. The measurements and migration examples explain why fewer unnecessary updates can improve SwiftUI performance.
- [StoreKit testing in Swift | Swift with Majid](https://swiftwithmajid.com/2024/01/09/storekit-testing-in-swift) — Swift with Majid · article catalogue
  **Published:** `2024-01-09T00:00:00+00:00`
  **NeKI brief:** Covers StoreKit 2 testing with a local StoreKit configuration, async product and transaction APIs, and test-session controls, enabling purchase-flow verification without contacting the App Store.
- [Swift Newsletters: How to stay up to date as an app developer - SwiftLee](https://www.avanderlee.com/optimization/swift-newsletters) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-02T08:00:00+00:00`
  **NeKI brief:** Explains how a developer can build a deliberate reading routine from Swift newsletters and filter useful updates. The workflow is valuable for information triage, although publication availability and recommendations change over time.
- [SwiftLee 2023: A Year in Review - SwiftLee](https://www.avanderlee.com/general/swiftlee-2023-a-year-in-review) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-27T08:00:00+00:00`
  **NeKI brief:** Summarizes SwiftLee's 2023 growth across articles, newsletters, and RocketSim. It provides historical creator-business context and shows how multiple channels were combined, not current technical guidance.
- [Using campaign links to track impressions, downloads, and sales](https://www.avanderlee.com/optimization/campaign-links-app-store-connect) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-19T08:08:01+00:00`
  **NeKI brief:** Uses App Store campaign links and their analytics to distinguish impressions, downloads, and sales by acquisition source. Useful for connecting promotional work to measurable store outcomes instead of relying on aggregate totals.
- [Symbolicate crash logs with Xcode - SwiftLee](https://www.avanderlee.com/xcode/symbolicate-crash-logs-reports) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-12T08:35:59+00:00`
  **NeKI brief:** Explains symbolication by matching a crash report with the exact archive's dSYM, then locating the original Swift call site. Useful when diagnosing release-only crashes whose addresses are otherwise unreadable.
- [SFSafariViewController in SwiftUI: Open webpages in-app - SwiftLee](https://www.avanderlee.com/swiftui/sfsafariviewcontroller-open-webpages-in-app) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-06T09:13:43+00:00`
  **NeKI brief:** Wraps SFSafariViewController in UIViewControllerRepresentable so SwiftUI can present an authenticated, in-app browser while retaining Safari's security model. Useful when a web flow should not leave the app context.
- [Swift Evolution: Reading and learning from proposals - SwiftLee](https://www.avanderlee.com/swift/swift-evolution-proposals) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-11-28T09:01:01+00:00`
  **NeKI brief:** Describes a workflow for reading Swift Evolution proposals: identify motivation, review alternatives, and track implementation status. Useful for assessing upcoming language changes before adopting a proposal's syntax or assumptions.
- [Unit testing async/await Swift code - SwiftLee](https://www.avanderlee.com/concurrency/unit-testing-async-await) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-11-21T07:52:59+00:00`
  **NeKI brief:** Shows how to structure async XCTest methods, await asynchronous values, and test throwing paths without races. The examples cover expectations and actor-aware setup, giving a concrete migration path from callback-based tests.
- [Debugging SwiftUI views: what caused that change? - SwiftLee](https://www.avanderlee.com/swiftui/debugging-swiftui-views) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-11-13T13:19:06+00:00`
  **NeKI brief:** Shows techniques for identifying which state change caused a SwiftUI view update. Follow it when body recomputation is surprising and you need instrumentation before optimizing layout or observation.
- [Promotional offers: Increase App Revenue using discounts - SwiftLee](https://www.avanderlee.com/optimization/promotional-offers-increase-app-revenue-using-discounts) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-10-31T08:16:50+00:00`
  **NeKI brief:** Compares App Store promotional offer mechanisms and the eligibility or configuration work behind discounts. Useful for designing subscription promotions that are technically valid and measurable rather than merely changing displayed prices.
- [User Defaults reading and writing in Swift - SwiftLee](https://www.avanderlee.com/swift/user-defaults-preferences) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-10-23T17:31:53+00:00`
  **NeKI brief:** Covers UserDefaults registration, typed access, and suite selection for lightweight preferences. Useful for separating defaults from sensitive or relational data and avoiding scattered string-key persistence.
- [Thread dispatching and Actors: understanding execution - SwiftLee](https://www.avanderlee.com/concurrency/thread-dispatching-actor-execution) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-10-17T07:33:53+00:00`
  **NeKI brief:** Contrasts dispatch queues and actors by tracing where work executes and how isolation serializes access. Useful for migrating queue-based code while preserving execution guarantees and spotting accidental main-thread assumptions.
- [Welcome to Jacob’s Tech Tavern! 🍺](https://blog.jacobstechtavern.com/p/aviator-demo-video) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-10-14T14:29:06.846Z`
  **NeKI brief:** Introduces a newsletter focused on Swift concurrency, agentic engineering, SwiftUI, and iOS performance. Follow it as a routing point for future deep-dive articles rather than as evidence for a specific implementation decision.
- [Concurrent Programming in SwiftData](https://fatbobman.com/en/posts/concurret-programming-in-swiftdata) — Fatbobman · article catalogue
  **Published:** `2023-10-11T00:20:00.000Z`
  **NeKI brief:** SwiftData's ModelActor-backed serial executor provides a safer concurrency boundary than ad-hoc Core Data queue usage, but context ownership still matters. The discussion helps diagnose cross-actor model access and design explicit read/write entry points.
- [Updating the User’s Location with Core Location and Swift Concurrency in SwiftUI](https://www.createwithswift.com/updating-the-users-location-with-core-location-and-swift-concurrency-in-swiftui) — Create with Swift · article catalogue
  **Published:** `2023-10-10T13:00:35.000Z`
  **NeKI brief:** Demonstrates updating a user's location with Core Location and Swift concurrency in SwiftUI. Isolate authorization, delegate bridging, cancellation, and UI observation so location updates remain lifecycle-safe.
- [Advanced Swift Actors: Re-entrancy & Interleaving](https://blog.jacobstechtavern.com/p/advanced-swift-actors-re-entrancy) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-10-10T08:15:07.357Z`
  **NeKI brief:** Examines actor re-entrancy and interleaving, showing why an actor-isolated method can observe changed state after an await. Follow it when diagnosing ordering assumptions and designing invariants across suspension points.
- [@preconcurrency: Incremental migration to concurrency checking](https://www.avanderlee.com/concurrency/preconcurrency-checking-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-10-10T07:12:09+00:00`
  **NeKI brief:** Uses @preconcurrency imports to stage a migration toward strict concurrency checking when dependencies are not yet annotated. It explains which diagnostics are suppressed and why the annotation should be temporary and narrowly scoped.
- [Picking your minimum iOS version to support - SwiftLee](https://www.avanderlee.com/workflow/minimum-ios-version) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-10-03T07:16:15+00:00`
  **NeKI brief:** Frames minimum-OS support as a product and engineering trade-off involving API availability, testing matrix, and adoption data. Useful for making deployment-target decisions explicit before implementation begins.
- [Mastering Observation framework in Swift | Swift with Majid](https://swiftwithmajid.com/2023/10/03/mastering-observable-framework-in-swift) — Swift with Majid · article catalogue
  **Published:** `2023-10-03T00:00:00+00:00`
  **NeKI brief:** Introduces the Observation framework's @Observable macro and property tracking, reducing manual objectWillChange plumbing. Fine-grained invalidation can improve updates, but reference ownership and main-actor boundaries still need explicit design.
- [Value and Type parameter packs in Swift explained with examples](https://www.avanderlee.com/swift/value-and-type-parameter-packs) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-09-26T08:26:44+00:00`
  **NeKI brief:** Introduces parameter packs for generic functions and types that accept a compile-time variable number of arguments. Useful for replacing overload families while understanding pack expansion and type-safety constraints.
- [App Intent driven development in Swift and SwiftUI - SwiftLee](https://www.avanderlee.com/swift/app-intent-driven-development) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-09-19T07:44:37+00:00`
  **NeKI brief:** Treats App Intents as a design input rather than an afterthought, modeling app actions and entities so Siri, Shortcuts, and Spotlight can invoke them. The examples connect intent definitions to SwiftUI app behavior and discoverability.
- [Thread safety in Swift with actors | Swift with Majid](https://swiftwithmajid.com/2023/09/19/thread-safety-in-swift-with-actors) — Swift with Majid · article catalogue
  **Published:** `2023-09-19T00:00:00+00:00`
  **NeKI brief:** Uses actors to serialize mutable state and make cross-task access explicit through await. Actors prevent data races, but isolation introduces suspension points and does not automatically make every contained value safe to share.
- [If and switch expressions in Swift - SwiftLee](https://www.avanderlee.com/swift/if-switch-expressions) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-09-12T07:22:56+00:00`
  **NeKI brief:** Uses if and switch as expressions to assign values directly, reducing temporary mutable variables. Useful for concise branching while retaining exhaustiveness and making refactors easier to review.
- [Strict Concurrency Checking in Swift Packages](https://useyourloaf.com/blog/strict-concurrency-checking-in-swift-packages) — Use Your Loaf · article catalogue
  **Published:** `2023-09-11T10:55:50+01:00`
  **NeKI brief:** Shows how Swift Package targets can set Swift concurrency checking to minimal, targeted, or complete, and why package manifests need explicit unsafe Swift settings. It provides a staged route toward Swift 6 diagnostics instead of forcing an all-at-once migration.
- [Predicate Macro in Swift for filtering and searching - SwiftLee](https://www.avanderlee.com/swift/predicate-macro-filtering-searching) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-09-05T08:40:34+00:00`
  **NeKI brief:** Builds Swift predicates with the #Predicate macro, including optional relationships and reusable filtering expressions. The article is useful when translating in-memory searches into type-checked SwiftData or Core Data queries without relying on string predicates.
- [SwiftSyntax: Parse and Generate Swift source code - SwiftLee](https://www.avanderlee.com/swift/swiftsyntax-parse-and-generate-swift-source-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-08-29T08:52:24+00:00`
  **NeKI brief:** Uses SwiftSyntax to parse source files and generate formatted Swift code, walking syntax nodes instead of manipulating text. The pipeline is a useful starting point for linters, refactoring tools, and source-generating macros.
- [Combine, async/await, and Unit Testing](https://blog.jacobstechtavern.com/p/combine-asyncawait-and-unit-testing) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-08-22T08:15:10.291Z`
  **NeKI brief:** Connects Combine, async/await, and unit testing when designing and verifying asynchronous application behavior.
- [Xcode Debug Console Tour: Exploring All Options - SwiftLee](https://www.avanderlee.com/xcode/xcode-debug-console) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-08-08T08:28:45+00:00`
  **NeKI brief:** Tours Xcode's debug console commands, expression evaluation, and output controls for inspecting a running process. Useful for choosing lightweight runtime probes before adding permanent logging or altering code.
- [Advanced async testing: Unstructured concurrency](https://blog.jacobstechtavern.com/p/async-testing-masterclass-4-advanced) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-08-01T08:15:49.247Z`
  **NeKI brief:** Explores advanced async testing with unstructured concurrency and the resulting control and cancellation concerns. Use it to reason about test lifetimes and task cleanup before adopting detached or manually managed tasks.
- [Localization testing in Xcode - SwiftLee](https://www.avanderlee.com/xcode/localization-testing-in-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-08-01T07:08:07+00:00`
  **NeKI brief:** Configures Xcode schemes and previews to test localized strings, right-to-left layouts, and longer translations. Useful for finding truncation and layout assumptions before translators or users expose them.
- [Reliably testing async code in Swift](https://www.pointfree.co/blog/posts/110-reliably-testing-async-code-in-swift) — Point-Free · article catalogue
  **Published:** `2023-07-19T00:00:00Z`
  **NeKI brief:** Analyzes flaky asynchronous tests and presents deterministic scheduling and clock-control techniques, explaining how explicit task coordination removes sleeps and makes concurrent effects reproducible.
- [Unit Testing with async/await](https://blog.jacobstechtavern.com/p/async-testing-masterclass-3-the-basics) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-07-18T08:15:53.603Z`
  **NeKI brief:** Shows the fundamentals of unit testing async/await code, including awaiting work and asserting outcomes. It is a practical entry point, but concurrency isolation and framework APIs should be checked against the target Swift version.
- [OSLog and Unified logging as recommended by Apple - SwiftLee](https://www.avanderlee.com/debugging/oslog-unified-logging) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-07-18T07:50:36+00:00`
  **NeKI brief:** Sets up OSLog categories and privacy-aware interpolation, then uses Console and Instruments to inspect signposts and messages. Useful for production diagnostics without leaking sensitive values or flooding logs.
- [Announcing Concurrency Extras: Useful, testable Swift concurrency.](https://www.pointfree.co/blog/posts/109-announcing-concurrency-extras-useful-testable-swift-concurrency) — Point-Free · article catalogue
  **Published:** `2023-07-18T00:00:00Z`
  **NeKI brief:** ConcurrencyExtras packages testable helpers around Swift concurrency, giving code explicit control over clocks, task behavior, and isolation in tests. The library addresses determinism without pretending production scheduling can be made globally synchronous.
- [@backDeployed to extend function availability to older OS releases](https://www.avanderlee.com/swift/backdeployed-function-back-deployment) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-07-11T07:50:33+00:00`
  **NeKI brief:** Explains the @backDeployed attribute for shipping a newer implementation while supplying a fallback to older OS releases. It distinguishes back deployment from availability checks and shows the constraints that affect API design.
- [App Intents Spotlight integration using Shortcuts - SwiftLee](https://www.avanderlee.com/swiftui/app-intents-spotlight-integration-using-shortcuts) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-07-05T08:15:59+00:00`
  **NeKI brief:** Connects App Intents to Spotlight and Shortcuts by defining discoverable actions and entities. Useful for designing intent parameters and donation behavior so app capabilities become searchable system actions.
- [#Preview SwiftUI Views using Macros - SwiftLee](https://www.avanderlee.com/xcode/preview-swiftui-uikit-appkit-views) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-27T07:35:07+00:00`
  **NeKI brief:** Uses the #Preview macro to render SwiftUI, UIKit, and AppKit views, including wrapper setup for controller-based components. Useful for shortening visual feedback loops across mixed UI stacks.
- [Unit Testing Masterclass: Mocking like a Pro](https://blog.jacobstechtavern.com/p/async-testing-masterclass-2-mocking) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-06-20T18:00:52.462Z`
  **NeKI brief:** Covers mock design for testing asynchronous code and the trade-offs of different test doubles. Use it when deciding which dependencies deserve protocols, fakes, or recorded fixtures in Swift tests.
- [Xcode Bookmarks: Save code landmarks & organize tasks](https://www.avanderlee.com/xcode/bookmarks-navigator) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-20T07:36:03+00:00`
  **NeKI brief:** Uses Xcode bookmarks to mark code landmarks and group follow-up work independently of source comments. Useful for maintaining a navigable review queue without leaving temporary TODO clutter in production files.
- [Swift Macros: Extend Swift with New Kinds of Expressions](https://www.avanderlee.com/swift/macros) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-13T08:03:31+00:00`
  **NeKI brief:** Explains Swift macro roles and expansion, distinguishing freestanding from attached macros and showing generated declarations. Useful for evaluating when compile-time code generation reduces boilerplate without obscuring API behavior.
- [Dependency Injection Demystified](https://blog.jacobstechtavern.com/p/async-testing-masterclass-1-dependency) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-06-06T18:01:07.294Z`
  **NeKI brief:** Explains dependency injection as a testability boundary for asynchronous Swift code. Follow it to separate side effects from assertions and to make async tests deterministic without relying on production services.
- [ContentUnavailableView: Handling Empty States in SwiftUI](https://www.avanderlee.com/swiftui/contentunavailableview-handling-empty-states) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-06T14:44:20+00:00`
  **NeKI brief:** Introduces ContentUnavailableView for standard empty and error states, including custom labels and actions. Useful for consistent SwiftUI fallback screens that communicate why content is absent and what the user can do.
- [Share Swift Code between Swift On Server Vapor and Client App](https://www.avanderlee.com/swift/share-swift-code-swift-on-server-vapor) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-05-30T07:35:04+00:00`
  **NeKI brief:** Shares Swift models and logic between a Vapor server and client target through a package, while isolating platform-specific code. Useful for reducing duplicated validation and keeping wire representations aligned.
- [10 Tips to Get Your App Featured on the App Store - SwiftLee](https://www.avanderlee.com/optimization/getting-app-featured-app-store) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-05-23T07:48:51+00:00`
  **NeKI brief:** Shares tactics the author associates with repeated App Store editorial featuring, such as polish, timing, and presentation. Treat the list as a hypothesis checklist because editorial selection is discretionary and changes.
- [How to avoid a big refactor with the @_exported attribute](https://www.polpiella.dev/how-we-avoided-a-big-refactor-with-the-exported-attribute) — Pol Piella · article catalogue
  **Published:** `2023-05-17T00:00:00.000Z`
  **NeKI brief:** The underscored @_exported attribute re-exports a module to soften an import migration. Follow it as a temporary compatibility tool, recognizing that underscored language features can change and hide dependencies.
- [Ranges in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/ranges-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-05-15T12:15:32+00:00`
  **NeKI brief:** Compares closed, half-open, and one-sided ranges and shows their use in slicing and pattern matching. Useful for preventing off-by-one errors while expressing interval intent directly in Swift.
- [Optimizing your app for Network Reachability - SwiftLee](https://www.avanderlee.com/swift/optimizing-network-reachability) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-25T07:45:16+00:00`
  **NeKI brief:** Uses NWPathMonitor to observe connectivity without treating reachability as proof that a request will succeed. Useful for gating retries or UI hints while keeping the server response authoritative.
- [Deeplink URL handling in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/deeplink-url-handling) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-18T07:00:00+00:00`
  **NeKI brief:** Implements SwiftUI deep links by parsing incoming URLs, mapping routes into navigation state, and handling links while the app is active or launching. It highlights where scene and view lifecycle timing affects reliable routing.
- [Understanding unstructured and detached tasks in Swift](https://www.donnywals.com/understanding-unstructured-and-detached-tasks-in-swift) — Donny Wals · article catalogue
  **Published:** `2023-04-13T09:01:43+00:00`
  **NeKI brief:** Unstructured tasks inherit useful context while detached tasks intentionally do not; choosing the latter requires explicit values, priority, and cancellation handling.
- [Network Extension Debugging on macOS - SwiftLee](https://www.avanderlee.com/debugging/network-extension-debugging-macos) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-04T07:00:00+00:00`
  **NeKI brief:** Outlines debugging Network Extension providers on macOS, including scheme setup, host/container processes, and console inspection. Useful when extension code runs outside the ordinary app debugger lifecycle.
- [Running Xcode on top of iPad - SwiftLee](https://www.avanderlee.com/xcode/running-xcode-on-top-of-ipad) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-01T06:08:36+00:00`
  **NeKI brief:** Explores using an iPad as a display or remote surface while Xcode runs on a Mac, noting input and performance limits. Useful for assessing mobile development setups before investing in hardware workflows.
- [Location Simulation in Xcode's Simulator - SwiftLee](https://www.avanderlee.com/workflow/location-simulation-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-03-28T07:33:04+00:00`
  **NeKI brief:** Configures custom GPX routes and location simulation in Xcode to exercise geofencing and map behavior. Useful for repeatable location tests that would be difficult to reproduce with manual device movement.
- [The operation couldn't be completed: solving errors in Swift](https://www.avanderlee.com/swift/operation-couldnt-completed-error-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-03-21T08:00:00+00:00`
  **NeKI brief:** Shows how to inspect NSError domains and codes behind the generic 'operation couldn't be completed' message. Useful for replacing vague error handling with actionable diagnostics and user-facing recovery paths.
- [Structured concurrency in Swift explained – Donny Wals](https://www.donnywals.com/the-basics-of-structured-concurrency-in-swift-explained) — Donny Wals · article catalogue
  **Published:** `2023-03-17T10:48:24+00:00`
  **NeKI brief:** Structured concurrency ties child-task lifetime and cancellation to a lexical scope, preventing orphaned work while requiring result handling before scope exit.
- [Equatable conformance in Swift explained with code examples](https://www.avanderlee.com/swift/equatable-comparible-conformance) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-03-07T08:09:46+00:00`
  **NeKI brief:** Explains implementing Equatable by selecting value-defining fields and using synthesized conformance when possible. Useful for predictable diffing and tests while avoiding equality that accidentally ignores meaningful state.
- [View Composition using ViewModifiers in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/view-composition-viewmodifiers) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-02-28T08:35:39+00:00`
  **NeKI brief:** Builds reusable SwiftUI styling through ViewModifier types and custom modifier extensions. Useful for centralizing visual policy while keeping call sites readable and avoiding repeated modifier chains.
- [SwiftUI views versus modifiers | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-views-versus-modifiers) — Swift by Sundell · article catalogue
  **Published:** `2023-02-27`
  **NeKI brief:** Compares extracting SwiftUI behavior as a View versus a ViewModifier. Both can structure, style, and own state; the useful deciding question is conceptual hierarchy—use modifiers when the change is styling, not a new structural component.
- [Introducing Roadmap: Offer Public Feature Voting](https://www.avanderlee.com/swiftui/roadmap-free-public-feature-voting) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-02-21T08:28:48+00:00`
  **NeKI brief:** Introduces a public roadmap and feature-voting process for SwiftUI-related development. Use it to understand community prioritization and product feedback loops, while treating roadmap items as non-binding plans.
- [Detached Tasks in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/concurrency/detached-tasks) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-02-07T08:46:06+00:00`
  **NeKI brief:** Details what Task.detached gives up compared with structured child tasks: inherited priority, actor context, task-local values, and cancellation. The examples frame detached tasks as an escape hatch requiring explicit ownership and Sendable data.
- [Xcode Simulator Directories Exploration - SwiftLee](https://www.avanderlee.com/xcode/simulator-directories-access) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-01-31T08:45:38+00:00`
  **NeKI brief:** Maps Simulator application, data, and container directories and shows how to reach them from Finder or Terminal. Useful for inspecting persisted state and test artifacts without confusing device and host paths.
- [Iterating over web socket messages with async / await in Swift](https://www.donnywals.com/iterating-over-web-socket-messages-with-async-await-in-swift) — Donny Wals · article catalogue
  **Published:** `2023-01-24T09:00:05+00:00`
  **NeKI brief:** WebSocket messages can become an async iteration stream, keeping receive loops structured while cancellation and connection errors determine termination behavior.
- [Task Groups in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/concurrency/task-groups-in-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-01-17T09:12:54+00:00`
  **NeKI brief:** Builds a task group to fan out work, collect child results, and propagate cancellation or errors. The article compares throwing and non-throwing groups and shows how dynamic task counts fit structured concurrency.
- [Engineering goals: How to become a more successful developer](https://www.avanderlee.com/optimization/engineering-goals-become-successful-developer) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-01-03T08:54:10+00:00`
  **NeKI brief:** Turns broad engineering ambitions into measurable goals with a feedback loop and review cadence. Useful for connecting technical growth to observable outcomes rather than maintaining an unprioritized learning list.
- [Understanding Swift Concurrency’s AsyncStream and AsyncThrowingStream – Donny Wals](https://www.donnywals.com/understanding-swift-concurrencys-asyncstream) — Donny Wals · article catalogue
  **Published:** `2023-01-02T15:41:02+00:00`
  **NeKI brief:** AsyncStream and AsyncThrowingStream turn multi-value callbacks into cancellation-aware iteration, with buffering and continuation finishing determining correctness under load.
- [SwiftLee 2022: A Year in Review - SwiftLee](https://www.avanderlee.com/general/swiftlee-2022-a-year-in-review) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-12-20T08:00:00+00:00`
  **NeKI brief:** Reviews SwiftLee's 2022 milestones, revenue experiments, and goals for the following year. It is useful as a dated indie-development case study, not evidence for present market expectations.
- [OptionSet in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/optionset-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-12-13T08:26:30+00:00`
  **NeKI brief:** Implements bitmask-style flags with OptionSet, including raw values, insertion, and membership checks. Useful for modeling combinable capabilities more clearly than parallel booleans or magic integers.
- [Swift async/await in AWS lambdas](https://www.polpiella.dev/swift-async-await-in-aws-lambdas) — Pol Piella · article catalogue
  **Published:** `2022-12-07T00:00:00.000Z`
  **NeKI brief:** Swift's async Lambda runtime allows handlers to await network and storage work naturally. Use cancellation-aware async boundaries and propagate failures to the platform, avoiding blocking bridges that defeat concurrency benefits.
- [How to use FormatStyle to restrict TextField input in SwiftUI](https://www.avanderlee.com/swiftui/formatstyle-formatter-restrict-textfield-input) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-12-06T08:33:45+00:00`
  **NeKI brief:** Uses FormatStyle and Formatter integration to constrain TextField input while preserving typed values. Useful for validating numeric or date entry at the boundary without duplicating parsing logic in view state.
- [Collecting GitHub Action workflow metrics using Swift](https://www.polpiella.dev/collecting-gihub-actions-workflow-metrics-with-swift) — Pol Piella · article catalogue
  **Published:** `2022-11-30T00:00:00.000Z`
  **NeKI brief:** A Swift command-line tool can collect GitHub Actions metrics through asynchronous API requests. Use pagination, rate-limit handling and stable aggregation, keeping the reporting tool independent of any individual workflow's success.
- [Sheets in SwiftUI explained with code examples - SwiftLee](https://www.avanderlee.com/swiftui/presenting-sheets) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-29T09:18:49+00:00`
  **NeKI brief:** Compares sheet presentation driven by Boolean and identifiable item state, including dismissal and nested content. Useful for avoiding stale modal data and making SwiftUI presentation follow model state.
- [@dynamicCallable in Swift explained with code examples](https://www.avanderlee.com/swift/dynamiccallable) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-22T09:32:05+00:00`
  **NeKI brief:** Adds call syntax to types with @dynamicCallable, forwarding arguments into a defined method. Useful for DSL-like wrappers, while the examples expose the loss of ordinary compile-time call-site clarity.
- [SwiftUI and Core Data - The Challenges](https://fatbobman.com/en/posts/modern-core-data-problem) — Fatbobman · article catalogue
  **Published:** `2022-11-22T00:20:00.000Z`
  **NeKI brief:** Using Core Data from SwiftUI exposes friction around context confinement, change propagation, and generated object lifetimes. The problem analysis is useful for choosing explicit boundaries before adding observation or convenience wrappers.
- [Binary Targets in Swift Package Manager - SwiftLee](https://www.avanderlee.com/swift/binary-targets-swift-package-manager) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-15T09:37:59+00:00`
  **NeKI brief:** Configures binary targets in Swift Package Manager using artifacts or XCFrameworks, including checksum and distribution concerns. Useful for shipping prebuilt proprietary code while understanding portability and cache trade-offs.
- [Result builders in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/result-builders) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-08T10:12:43+00:00`
  **NeKI brief:** Builds a custom result builder and traces how builder methods transform declarative blocks into a value. Useful for understanding control-flow limitations and designing readable DSL APIs.
- [Getting started with Unit Tests in Swift - SwiftLee](https://www.avanderlee.com/swift/unit-tests-best-practices) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-01T08:57:10+00:00`
  **NeKI brief:** Covers unit-test isolation, naming, deterministic fixtures, and focused assertions in Swift. Useful for reducing flaky tests and making failures identify behavior rather than implementation details.
- [Refactoring Swift: Best Practices to succeed](https://www.avanderlee.com/optimization/refactoring-swift-best-practices) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-10-25T07:52:50+00:00`
  **NeKI brief:** Frames a large Swift refactor as small, compiler-guided steps protected by tests and a deliberately narrow scope. Use it to maintain behavioral confidence while restructuring code instead of combining cleanup with unrelated feature changes.
- [Open Sourcing swift-clocks](https://www.pointfree.co/blog/posts/82-open-sourcing-swift-clocks) — Point-Free · article catalogue
  **Published:** `2022-10-24T05:00:00Z`
  **NeKI brief:** A controllable clock dependency lets asynchronous features test time-based behavior deterministically instead of sleeping in tests. Production code can still use the live clock through the same boundary.
- [Announcing the SwiftLee Talent Collective](https://www.avanderlee.com/swift/swiftlee-talent-collective) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-10-18T07:51:27+00:00`
  **NeKI brief:** Announces a talent-matching service connecting Swift developers with companies and salary expectations. The page is recruitment-oriented; use it only to understand the historical offering, not as independent career advice.
- [Xcode 14.0 generates wrong concurrency code for macOS targets – Ole Begemann](https://oleb.net/2022/xcode-14-mac-concurrency-bugs) — Ole Begemann · article catalogue
  **Published:** `2022-10-12T19:12:17Z`
  **NeKI brief:** Xcode 14.0 and 14.0.1 could emit incorrect Swift concurrency code for macOS 12 targets. The operational takeaway is to pin builds to Xcode 13.4.1 until 14.1, treating compiler choice as part of release risk management.
- [Where View.task gets its main-actor isolation from – Ole Begemann](https://oleb.net/2022/swiftui-task-mainactor) — Ole Begemann · article catalogue
  **Published:** `2022-10-11T16:41:34Z`
  **NeKI brief:** Explains why SwiftUI View.task receives main-actor isolation. Use it when task code touches UI state and you need to know which work inherits that isolation.
- [Alternate App Icon Configuration in Xcode - SwiftLee](https://www.avanderlee.com/swift/alternate-app-icon-configuration-in-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-10-11T07:53:11+00:00`
  **NeKI brief:** Configures alternate icons through asset catalogs and Info.plist entries, then switches them with UIApplication. Useful for implementing seasonal or user-selected icons while respecting system prompts and reset behavior.
- [Never keyword in Swift: return type explained with code examples](https://www.avanderlee.com/swift/never-keyword) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-10-04T07:20:26+00:00`
  **NeKI brief:** Explains Never as an uninhabited return type for functions that cannot complete normally, including fatal paths and exhaustive switches. Useful for expressing control-flow guarantees to the compiler and readers.
- [Side Projects: 10 Tips for being successful - SwiftLee](https://www.avanderlee.com/optimization/side-projects-10-tips-for-being-successful) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-09-27T08:05:32+00:00`
  **NeKI brief:** Collects practical habits for finishing and launching side projects under limited time. Follow it for scope, cadence, and launch-process prompts while adapting the advice to the project's actual constraints.
- [Deadlocks in Swift explained: detecting and solving - SwiftLee](https://www.avanderlee.com/swift/deadlocks-detecting-solving) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-09-20T08:25:43+00:00`
  **NeKI brief:** Illustrates deadlocks caused by synchronous waits and lock-order cycles, then applies safer asynchronous or ordered access. Useful for diagnosing hangs that produce no crash and designing synchronization with explicit ownership.
- [Use Swift Concurrency with Completion Handlers | Swiftjective-C](https://swiftjectivec.com/Snip-Completion-Handler-Block-Closure-To-Swift-Async-Concurrency) — Swiftjective-C · article catalogue
  **Published:** `2022-09-17T00:00:00-05:00`
  **NeKI brief:** A continuation bridges a completion handler into async code, but exactly-once resumption and cancellation behavior must be enforced at the adapter boundary.
- [Enabling Concurrency warnings in Xcode 16 – Donny Wals](https://www.donnywals.com/enabling-concurrency-warnings-in-xcode) — Donny Wals · article catalogue
  **Published:** `2022-09-13T12:09:36+00:00`
  **NeKI brief:** Concurrency warnings can be enabled before adopting Swift 6 mode, creating a staged inventory of isolation work without immediately blocking every build.
- [What are Sendable and @Sendable closures in Swift?](https://www.donnywals.com/what-are-sendable-and-sendable-closures-in-swift) — Donny Wals · article catalogue
  **Published:** `2022-09-13T09:08:10+00:00`
  **NeKI brief:** Explains Sendable values and @Sendable closures. Use it when crossing concurrency boundaries and compiler diagnostics expose unsafe captured mutable state.
- [Variable WidgetBundle configuration based on conditions - SwiftLee](https://www.avanderlee.com/swiftui/variable-widgetbundle-configuration) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-09-13T08:45:59+00:00`
  **NeKI brief:** Builds a WidgetBundle whose included widgets vary by configuration or platform conditions. Useful when shipping one extension across products or OS versions without registering unsupported widget types.
- [Accessibility in SwiftUI explained for UIKit developers - SwiftLee](https://www.avanderlee.com/swiftui/accessibility-uikit-developers) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-09-05T23:00:00+00:00`
  **NeKI brief:** Maps UIKit accessibility concepts to SwiftUI modifiers for labels, traits, grouping, and adjustable controls. Useful for porting accessibility behavior deliberately instead of assuming visual SwiftUI structure is automatically semantic.
- [VoiceOver navigation improvement tips for SwiftUI apps - SwiftLee](https://www.avanderlee.com/swiftui/voiceover-navigation-improvement-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-29T23:00:00+00:00`
  **NeKI brief:** Improves VoiceOver traversal by grouping related elements, supplying custom actions, and controlling sort priority. Useful for fixing navigation that is technically exposed but inefficient for screen-reader users.
- [Faster StoreKit testing by syncing in-app purchase products](https://www.avanderlee.com/xcode/storekit-testing-syncing-configuration-file) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-16T07:00:00+00:00`
  **NeKI brief:** Uses StoreKit configuration synchronization to refresh local in-app-purchase products from App Store Connect, reducing manual fixture drift. Useful for faster purchase testing while keeping local products aligned with production metadata.
- [Async Let | Swiftjective-C](https://swiftjectivec.com/Async-Let-Swift-Concurrency) — Swiftjective-C · article catalogue
  **Published:** `2022-08-16T00:00:00-05:00`
  **NeKI brief:** Explains async let as structured parallel child work, emphasizing scope, awaiting, and cancellation behavior so concurrent requests do not become detached background tasks.
- [From NSRegularExpression to SwiftRegex](https://www.polpiella.dev/from-nsregular-expression-to-swift-regex) — Pol Piella · article catalogue
  **Published:** `2022-08-11T00:00:00.000Z`
  **NeKI brief:** Migrating from NSRegularExpression to SwiftRegex replaces stringly typed matches with Swift-native pattern composition. Follow it to evaluate readability and compile-time checking while preserving behavior for existing capture and replacement logic.
- [Shared with You implementation and testing explained - SwiftLee](https://www.avanderlee.com/swift/shared-with-you) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-09T15:18:02+00:00`
  **NeKI brief:** Integrates Shared with You by saving incoming metadata, exposing a SWHighlightCenter, and testing shared URLs. Useful for making content discoverable in system surfaces without building a parallel sharing database.
- [Mastering the SwiftUI task Modifier](https://fatbobman.com/en/posts/mastering_swiftui_task_modifier) — Fatbobman · article catalogue
  **Published:** `2022-08-09T00:12:00.000Z`
  **NeKI brief:** The task modifier ties asynchronous work to view identity and cancellation, so changing an id can restart a task while removal cancels it. Follow it when diagnosing duplicate loads or stale network results.
- [Async Composable Architecture](https://www.pointfree.co/blog/posts/79-async-composable-architecture) — Point-Free · article catalogue
  **Published:** `2022-08-08T05:00:00Z`
  **NeKI brief:** Async effects integrate structured concurrency into reducer workflows, making cancellation and task lifetime part of feature logic. The design reduces callback plumbing but requires disciplined actor and dependency boundaries.
- [Sendable and @Sendable closures explained with code examples](https://www.avanderlee.com/swift/sendable-protocol-closures) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-02T07:59:00+00:00`
  **NeKI brief:** Explains Sendable and @Sendable closures as compiler contracts for values crossing concurrency domains, with examples of structs, classes, and captured state. It identifies why seemingly harmless captures trigger diagnostics and how to redesign them safely.
- [UIViewRepresentable explained to host UIView instances in SwiftUI](https://www.avanderlee.com/swiftui/integrating-swiftui-with-uikit) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-26T07:19:53+00:00`
  **NeKI brief:** Wraps a UIView inside UIViewRepresentable and coordinates make/update lifecycle methods with SwiftUI state. Useful for incremental UIKit-to-SwiftUI migration when a control has no native SwiftUI equivalent.
- [URLSessionConfiguration: Exploring opt-in configurations - SwiftLee](https://www.avanderlee.com/swift/urlsessionconfiguration) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-19T08:05:51+00:00`
  **NeKI brief:** Compares URLSessionConfiguration choices for default, ephemeral, and background sessions, including caching, credentials, connectivity, and timeout behavior. The option-by-option examples help match transport policy to the app's privacy and reliability requirements.
- [App Store Connect API SDK in Swift: Creating Developer Tools - SwiftLee](https://www.avanderlee.com/swift/app-store-connect-api-adoption) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-12T17:15:35+00:00`
  **NeKI brief:** Walks through generating a Swift SDK around the App Store Connect API, including JWT authentication, endpoint models, and pagination concerns. It provides concrete structure for building repeatable developer tooling instead of scripting individual requests.
- [Generics in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/generics-constraints) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-05T07:43:43+00:00`
  **NeKI brief:** Uses generic constraints and where clauses to express relationships between types, reducing casts and overload duplication. Useful for designing reusable APIs whose valid combinations are checked at compile time.
- [Existential any in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/existential-any) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-28T07:00:00+00:00`
  **NeKI brief:** Contrasts existential any with generic parameters and opaque some types, showing when values erase their concrete type. Useful for choosing dynamic heterogeneity versus static specialization and understanding associated-type limitations.
- [The power of task view modifier in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2022/06/28/the-power-of-task-view-modifier-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2022-06-28T00:00:00+00:00`
  **NeKI brief:** Uses the task modifier to start async work with view lifetime and automatic cancellation. An id parameter restarts work when input changes, making dependency-driven reloads explicit instead of manually managing Task handles.
- [Some keyword in Swift: Opaque types explained with code examples](https://www.avanderlee.com/swift/some-opaque-types) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-21T08:48:09+00:00`
  **NeKI brief:** Explains opaque result types with some, preserving a hidden concrete type while exposing protocol behavior. Useful for SwiftUI builders and API design where callers need static identity without seeing implementation types.
- [Using NavigationLink programmatically based on binding in SwiftUI](https://www.avanderlee.com/swiftui/navigationlink-programmatically-binding) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-14T07:58:22+00:00`
  **NeKI brief:** Shows binding-driven NavigationLink routing in SwiftUI, including activating a destination from optional state and clearing that state on dismissal. The pattern is useful for replacing imperative navigation flags with data-driven presentation.
- [App Icon Generator is no longer needed with Xcode 14 - SwiftLee](https://www.avanderlee.com/xcode/replacing-app-icon-generators) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-07T09:25:22+00:00`
  **NeKI brief:** Shows how Xcode 14's asset catalog support replaces external app-icon generator tools, including alternate icon setup. Useful for simplifying build pipelines and keeping icon variants inside the project source of truth.
- [Increase App Ratings by using SKStoreReviewController - SwiftLee](https://www.avanderlee.com/swift/skstorereviewcontroller-app-ratings) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-05-31T07:57:45+00:00`
  **NeKI brief:** Covers requesting reviews with SKStoreReviewController, including scene-aware invocation and Apple's throttling. Useful for placing prompts at appropriate moments while accepting that the system may decline to display one.
- [Markdown rendering using Text in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/markdown-text) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-05-24T06:42:34+00:00`
  **NeKI brief:** Renders Markdown inline with SwiftUI Text and handles parsing failures or attributed styling. Useful for displaying server-authored rich text without embedding a web view for simple formatting.
- [Closures in Swift explained – Donny Wals](https://www.donnywals.com/closures-in-swift-explained) — Donny Wals · article catalogue
  **Published:** `2022-05-23T18:38:41+00:00`
  **NeKI brief:** Closures capture behavior and surrounding values for deferred execution, so capture lists and ownership choices are central when callbacks outlive their creator.
- [Modeling errors in Swift | Swift with Majid](https://swiftwithmajid.com/2022/05/11/modeling-errors-in-swift) — Swift with Majid · article catalogue
  **Published:** `2022-05-11T00:00:00+00:00`
  **NeKI brief:** Models errors in Swift with domain-specific cases and associated context. Use it when failures must remain actionable to callers rather than collapsing into strings.
- [Memory leaks prevention using an autoreleasepool in unit tests - SwiftLee](https://www.avanderlee.com/swift/memory-leaks-unit-tests) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-05-10T07:25:29+00:00`
  **NeKI brief:** Uses autoreleasepool around repeated unit-test allocations to surface leaks and bound temporary Objective-C memory. Useful for differentiating retained-object leaks from allocator growth during stress tests.
- [Using Swift’s concurrency system to run multiple tasks in parallel | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-concurrency-multiple-tasks-in-parallel) — Swift by Sundell · article catalogue
  **Published:** `2022-05-07`
  **NeKI brief:** Compares async let, task groups, and unstructured Tasks for parallel work. The choice depends on whether child count is fixed, dynamic, or independently managed, with cancellation and error propagation differing accordingly.
- [Rule-based logic in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/rule-based-logic-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2022-05-07`
  **NeKI brief:** Refactors branching decisions into ordered rule objects or functions that each decide whether they apply. This local strategy makes business logic composable, independently testable, and easier to extend than a growing conditional.
- [Making SwiftUI views refreshable | Swift by Sundell](https://www.swiftbysundell.com/articles/making-swiftui-views-refreshable) — Swift by Sundell · article catalogue
  **Published:** `2022-05-07`
  **NeKI brief:** Explains refreshable's async contract and how SwiftUI keeps refresh UI active until the awaited operation completes. The same mechanism can drive custom reload controls while centralizing loading and error handling.
- [How @MainActor works – Ole Begemann](https://oleb.net/2022/how-mainactor-works) — Ole Begemann · article catalogue
  **Published:** `2022-05-05T13:52:42Z`
  **NeKI brief:** `MainActor` is a global actor backed by an executor that runs jobs on the main dispatch queue; annotation therefore expresses isolation, not merely a UI convention. The explanation helps diagnose why crossing into actor-isolated code can suspend or require `await`.
- [AsyncSequence explained with Code Examples - SwiftLee](https://www.avanderlee.com/concurrency/asyncsequence) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-05-03T07:18:43+00:00`
  **NeKI brief:** Introduces AsyncSequence by adapting asynchronous event sources and consuming them with for-await-in. Examples cover iteration, cancellation, and throwing sequences, making the article a practical bridge from callback or Combine streams to structured concurrency.
- [AsyncThrowingStream and AsyncStream explained with code examples](https://www.avanderlee.com/swift/asyncthrowingstream-asyncstream) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-04-26T07:51:56+00:00`
  **NeKI brief:** Bridges callback or delegate events into AsyncStream and AsyncThrowingStream, covering continuation yield, finish, and cancellation. Useful for migrating event APIs to for-await-in while preserving termination and error semantics.
- [The difference between checked and unsafe continuations in Swift](https://www.donnywals.com/the-difference-between-checked-and-unsafe-continuation-in-swift) — Donny Wals · article catalogue
  **Published:** `2022-04-24T13:47:35+00:00`
  **NeKI brief:** Checked continuations detect misuse such as double resumption, while unsafe continuations remove that protection for narrow performance cases that need strong external guarantees.
- [Migrating callback based code to Swift Concurrency with continuations](https://www.donnywals.com/migrating-callback-based-code-to-swift-concurrency-with-continuations) — Donny Wals · article catalogue
  **Published:** `2022-04-24T13:47:27+00:00`
  **NeKI brief:** Continuations bridge one-shot callbacks into async functions, but every callback path must resume exactly once to avoid hangs or runtime misuse.
- [Downloading and Caching images in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/downloading-caching-images) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-04-19T07:08:36+00:00`
  **NeKI brief:** Implements asynchronous image loading with in-memory caching and SwiftUI state updates, including placeholder and failure paths. Useful for avoiding duplicate requests and keeping scrolling views responsive.
- [Comparing lifecycle management for async sequences and publishers](https://www.donnywals.com/comparing-lifecycle-management-for-async-sequences-and-publishers) — Donny Wals · article catalogue
  **Published:** `2022-04-12T10:07:34+00:00`
  **NeKI brief:** Compares cancellation and ownership for AsyncSequence versus Combine publishers. The discussion clarifies where each abstraction ends work, which is useful when migrating a stream without accidentally retaining tasks or subscriptions.
- [Comparing use cases for async sequences and publishers – Donny Wals](https://www.donnywals.com/comparing-use-cases-for-async-sequences-and-publishers) — Donny Wals · article catalogue
  **Published:** `2022-04-12T10:06:45+00:00`
  **NeKI brief:** AsyncSequence favors structured pull-based iteration, whereas publishers model subscription and operator pipelines; selecting one should follow cancellation, fan-out, and platform constraints.
- [Using MetricKit to monitor user data like launch times - SwiftLee](https://www.avanderlee.com/swift/metrickit-launch-time) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-04-12T07:20:27+00:00`
  **NeKI brief:** Shows how MetricKit delivers aggregated launch and performance payloads from real devices, including subscription and payload parsing. It helps connect production launch-time measurements to actionable trends without collecting a per-user trace.
- [Disable animations on a specific view in SwiftUI using transactions](https://www.avanderlee.com/swiftui/disable-animations-transactions) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-04-05T07:16:57+00:00`
  **NeKI brief:** Disables animation for a specific SwiftUI update by changing the transaction rather than globally disabling animations. Useful when one state transition must snap while unrelated view updates retain motion.
- [AnyObject, Any, and any: When to use which?](https://www.avanderlee.com/swift/anyobject-any) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-03-22T11:33:32+00:00`
  **NeKI brief:** Distinguishes AnyObject class constraints, Any value erasure, and the any existential spelling. Useful for modernizing APIs and avoiding accidental reference-type requirements or unnecessary type casts.
- [How to use the #available attribute in Swift - SwiftLee](https://www.avanderlee.com/swift/available-deprecated-renamed) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-03-07T10:17:32+00:00`
  **NeKI brief:** Uses #available and related attributes to gate APIs, mark deprecations, and provide renamed replacements. Useful for maintaining multi-OS code while keeping compiler diagnostics actionable during API evolution.
- [Swift actors: How do they work, and what kinds of problems do they solve? | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-actors) — Swift by Sundell · article catalogue
  **Published:** `2022-03-07`
  **NeKI brief:** Explains Swift actors as isolated mutable-state containers. Use it when concurrent tasks share data and serialization is safer than manually locking every access.
- [@Published risks and usage explained with code examples - SwiftLee](https://www.avanderlee.com/swiftui/published-property-wrapper) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-03-01T08:54:28+00:00`
  **NeKI brief:** Explains that @Published emits from willSet, so subscribers can see the new value while the owning property still reads the old one. This timing matters when updating UI or combining publishers with imperative state.
- [Async Core Data Testing](https://useyourloaf.com/blog/async-core-data-testing) — Use Your Loaf · article catalogue
  **Published:** `2022-02-28T14:36:12+00:00`
  **NeKI brief:** Tests asynchronous Core Data operations with explicit completion synchronization, preventing false positives where a test exits before the store work has actually finished.
- [@StateObject vs. @ObservedObject: The differences explained - SwiftLee](https://www.avanderlee.com/swiftui/stateobject-observedobject-differences) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-02-22T09:07:26+00:00`
  **NeKI brief:** Contrasts @StateObject's view-owned lifetime with @ObservedObject's externally owned reference. The distinction prevents model recreation during SwiftUI redraws and clarifies which view constructs observable state.
- [Redux-like state container in SwiftUI. Swift concurrency model. | Swift with Majid](https://swiftwithmajid.com/2022/02/17/redux-like-state-container-in-swiftui-part5) — Swift with Majid · article catalogue
  **Published:** `2022-02-17T00:00:00+00:00`
  **NeKI brief:** Applies Swift concurrency to a Redux-like SwiftUI state container, serializing actions and publishing state changes. The design clarifies event flow, while actor isolation and main-actor delivery must be chosen deliberately.
- [Writing testable code when using SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/writing-testable-code-when-using-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2022-02-17`
  **NeKI brief:** Moves stateful UI decisions into independently testable types and injects dependencies at the view boundary. This keeps SwiftUI declarations thin while allowing behavior to be verified without rendering the entire interface.
- [How to use the Redacted View Modifier in SwiftUI with useful extensions](https://www.avanderlee.com/swiftui/redacted-view-modifier) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-02-15T09:26:55+00:00`
  **NeKI brief:** Shows SwiftUI redacted placeholders for loading states and extends them with custom reasons and conditional modifiers. The pattern keeps skeleton UI and previews aligned with production layout.
- [Memory management when using async/await in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/memory-management-when-using-async-await) — Swift by Sundell · article catalogue
  **Published:** `2022-02-03`
  **NeKI brief:** Examines how Tasks retain captured objects across suspension and how weak captures can alter lifetime and cancellation behavior. Use the patterns to avoid accidental retention while ensuring required work still has an owner.
- [Synchronous functions can support cancellation too – Ole Begemann](https://oleb.net/2022/sync-functions-cancellation) — Ole Begemann · article catalogue
  **Published:** `2022-02-01T22:59:43Z`
  **NeKI brief:** Synchronous work can call `Task.checkCancellation()` or inspect cancellation even without being async. Adding those checkpoints lets long-running CPU work stop promptly when invoked from async code, trading a small polling cost for responsive cancellation.
- [@EnvironmentObject explained for sharing data between views in SwiftUI](https://www.avanderlee.com/swiftui/environmentobject) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-02-01T08:53:05+00:00`
  **NeKI brief:** Demonstrates injecting an ObservableObject through SwiftUI's environment and reading it in descendants without forwarding properties through every initializer. It also highlights the runtime failure when a required object is missing.
- [Cancellation can come in many forms – Ole Begemann](https://oleb.net/2022/cancellation-forms) — Ole Begemann · article catalogue
  **Published:** `2022-01-31T18:20:07Z`
  **NeKI brief:** Cancellation is a protocol between caller and callee, not one universal error path: code may throw, return partial data, or ignore the signal. The article compares these forms so an API can document and test its chosen cancellation semantics.
- [Combine: switchToLatest](https://www.createwithswift.com/reference-combine-switchtolatest) — Create with Swift · article catalogue
  **Published:** `2022-01-27T15:35:00.000Z`
  **NeKI brief:** Explains Combine's switchToLatest operator for replacing an active publisher when a new inner publisher arrives. Use it to cancel stale asynchronous work while preserving downstream error and completion semantics.
- [Self-documenting code in Swift to increase readability - SwiftLee](https://www.avanderlee.com/swift/self-documenting-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-01-25T09:22:11+00:00`
  **NeKI brief:** Uses expressive names, focused types, and intent-revealing APIs to reduce explanatory comments. The examples frame readability as a design decision that lowers maintenance and review cost.
- [Automatically retrying an asynchronous Swift Task | Swift by Sundell](https://www.swiftbysundell.com/articles/retrying-an-async-swift-task) — Swift by Sundell · article catalogue
  **Published:** `2022-01-25`
  **NeKI brief:** Builds a retry loop around an async operation with bounded attempts and error propagation. A production implementation should additionally respect cancellation and distinguish transient failures from errors that should fail immediately.
- [Tasks in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/concurrency/tasks) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-01-18T09:26:30+00:00`
  **NeKI brief:** Introduces Task as an unstructured concurrency entry point, covering priority, cancellation, handles, and inheritance. The examples show where tasks belong in UI code and why cancellation must be observed.
- [Combine: Networking and the dataTaskPublisher](https://www.createwithswift.com/reference-combine-networking-and-the-datataskpublisher) — Create with Swift · article catalogue
  **Published:** `2022-01-14T15:15:00.000Z`
  **NeKI brief:** Explains using Combine's URLSession dataTaskPublisher for networking, response validation, decoding, and error propagation. Keep transport, decoding, and UI state transformations separate for testability.
- [Guard statements in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/guard-statements) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-01-11T10:06:05+00:00`
  **NeKI brief:** Explains guard as an early-exit construct for validating preconditions and unwrapping optionals while keeping the main path unindented. Failure must exit the enclosing function, loop, or closure.
- [Creating Combine-compatible versions of async/await-based APIs | Swift by Sundell](https://www.swiftbysundell.com/articles/creating-combine-compatible-versions-of-async-await-apis) — Swift by Sundell · article catalogue
  **Published:** `2022-01-05`
  **NeKI brief:** Bridges async functions to Combine publishers by wrapping task execution and forwarding completion or failure. The adapter preserves each framework's calling style while making cancellation and subscription lifetime explicit.
- [Writing Swift Articles: Tips to become a better writer - SwiftLee](https://www.avanderlee.com/optimization/writing-swift-articles) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-01-04T10:15:45+00:00`
  **NeKI brief:** Connects technical writing with clearer engineering thinking and community contribution, then suggests ways to develop an article. Use it as a communication workflow reference rather than a Swift tutorial.
- [Five things iOS developers should focus on in 2022 – Donny Wals](https://www.donnywals.com/five-things-ios-developers-should-focus-on-in-2022) — Donny Wals · article catalogue
  **Published:** `2022-01-03T09:54:17+00:00`
  **NeKI brief:** The focus areas connect platform fundamentals with sustainable learning habits, offering a prioritization perspective rather than a substitute for project-specific technical requirements.
- [Type-safe identifiers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/type-safe-identifiers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2022-01-03`
  **NeKI brief:** Builds identifier wrappers that prevent mixing IDs for different model types, then relates the pattern to Swift's later Identifiable protocol. Stronger types move accidental cross-entity lookups from runtime bugs to compiler errors.
- [Task-based concurrency in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/task-based-concurrency-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2022-01-03`
  **NeKI brief:** Frames Tasks as a focused abstraction for asynchronous work, distinct from futures and Operation. Their lifetime and cancellation model make them suitable for scoped operations, but not automatically a replacement for every queue or workflow.
- [Making async system APIs backward compatible | Swift by Sundell](https://www.swiftbysundell.com/articles/making-async-system-apis-backward-compatible) — Swift by Sundell · article catalogue
  **Published:** `2022-01-03`
  **NeKI brief:** Uses continuations to wrap iOS 15-only async system APIs behind availability-aware implementations. The pattern preserves one async-facing call site while retaining callback-based compatibility on older deployment targets.
- [Swift in 2021: A Year in Review - SwiftLee](https://www.avanderlee.com/general/swift-in-2021-a-year-in-review) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-12-28T10:00:05+00:00`
  **NeKI brief:** Recaps the 2021 Swift ecosystem through releases such as async/await and Xcode Cloud. Its value is historical orientation; verify all language and tooling details against current Apple and Swift documentation.
- [Exploring Xcode Playground (Part 1)](https://fatbobman.com/en/posts/xcodeplayground1) — Fatbobman · article catalogue
  **Published:** `2021-12-27T00:12:00.000Z`
  **NeKI brief:** Xcode Playgrounds isolate experiments with immediate execution and visual feedback, but their runtime differs from a full app target. Follow it for testing language or framework behavior before extrapolating to production lifecycle conditions.
- [Building an asynchronous SwiftUI button | Swift by Sundell](https://www.swiftbysundell.com/articles/building-an-async-swiftui-button) — Swift by Sundell · article catalogue
  **Published:** `2021-12-22`
  **NeKI brief:** Encapsulates an async action in a reusable SwiftUI button and disables repeated taps while work is in flight. The control centralizes task state, spinner presentation, and completion handling instead of duplicating guards in each view.
- [Reflection in Swift: How Mirror works - SwiftLee](https://www.avanderlee.com/swift/reflection-how-mirror-works) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-12-21T11:10:26+00:00`
  **NeKI brief:** Explains Mirror's runtime view of values, including children, labels, and display styles, and demonstrates reflective traversal. It clarifies what reflection can inspect and where compile-time safety no longer applies.
- [Connecting async/await to other Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/connecting-async-await-with-other-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-12-17`
  **NeKI brief:** Presents continuation and Task-based adapters for connecting async/await with callback APIs, delegates, and Combine. These boundaries ease incremental migration while making resumption, cancellation, and single-completion guarantees explicit.
- [What role do Tasks play within Swift’s concurrency system? | Swift by Sundell](https://www.swiftbysundell.com/articles/the-role-tasks-play-in-swift-concurrency) — Swift by Sundell · article catalogue
  **Published:** `2021-12-13`
  **NeKI brief:** Frames Task as the handle for starting, observing, and cancelling asynchronous work, including inherited actor context and awaited results. This makes lifecycle ownership explicit instead of letting detached work outlive the UI that initiated it.
- [Delaying an asynchronous Swift Task | Swift by Sundell](https://www.swiftbysundell.com/articles/delaying-an-async-swift-task) — Swift by Sundell · article catalogue
  **Published:** `2021-12-13`
  **NeKI brief:** Uses Task.sleep to delay async work without blocking a thread, a better fit for debounce-like operations than synchronous sleeps. The workflow still needs cancellation handling, because a delayed task may become irrelevant before its wake-up.
- [Lightweight dependency injection and unit testing using async functions | Swift by Sundell](https://www.swiftbysundell.com/articles/dependency-injection-and-unit-testing-using-async-await) — Swift by Sundell · article catalogue
  **Published:** `2021-12-09`
  **NeKI brief:** Builds lightweight async tests by injecting a networking dependency and replacing it with protocol-based mocks. The pattern keeps asynchronous production code intact while making response timing and failure paths deterministic enough to test.
- [RunLoop.main vs DispatchQueue.main: The differences explained](https://www.avanderlee.com/combine/runloop-main-vs-dispatchqueue-main) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-12-07T10:01:39+00:00`
  **NeKI brief:** Compares RunLoop.main scheduling with DispatchQueue.main, showing that both target the main thread but differ in queueing and run-loop behavior. The distinction helps diagnose delivery timing.
- [Collaboration between Combine and async/await](https://fatbobman.com/en/posts/combineandasync) — Fatbobman · article catalogue
  **Published:** `2021-12-06T00:12:00.000Z`
  **NeKI brief:** Combine and async/await solve overlapping asynchronous coordination problems but differ in cancellation, streams, and composition. The comparison helps select a boundary rather than mixing models until ownership becomes unclear.
- [Creating an App Update Notifier using Combine and async/await - SwiftLee](https://www.avanderlee.com/swift/app-update-notifier) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-11-30T08:50:19+00:00`
  **NeKI brief:** Builds an update notifier by combining App Store version checks with Combine and async/await, then exposes state to the UI. The workflow covers caching and deciding when prompts appear.
- [Cancelling unnecessary GitHub actions automatically](https://www.polpiella.dev/cancelling-unnecessary-github-actions-automatically) — Pol Piella · article catalogue
  **Published:** `2021-11-26T00:00:00.000Z`
  **NeKI brief:** A GitHub Actions workflow cancels superseded runs when newer commits make them obsolete. Follow it to reduce queue time and cost, while ensuring release or deployment jobs are not cancelled mid-critical operation.
- [Non-fatal errors vs fatal crashes: The differences explained - SwiftLee](https://www.avanderlee.com/optimization/non-fatal-errors-vs-fatal-crashes) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-11-23T08:53:13+00:00`
  **NeKI brief:** Distinguishes recoverable errors from process-terminating crashes and pairs crash-free sessions with non-fatal-error rates. Use it when telemetry should reveal degraded user journeys that never appear in a crash dashboard.
- [Composition vs. Inheritance: code architecture solutions explained in Swift](https://www.avanderlee.com/swift/composition-inheritance-code-architecture) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-11-16T09:52:06+00:00`
  **NeKI brief:** Contrasts inheritance's coupled override hierarchy with composition through collaborating types and protocols. Examples show how composition improves substitution and testability while inheritance remains useful for specialization.
- [Unit testing Swift code that uses async/await | Swift by Sundell](https://www.swiftbysundell.com/articles/unit-testing-code-that-uses-async-await) — Swift by Sundell · article catalogue
  **Published:** `2021-11-16`
  **NeKI brief:** Shows how to test async/await code by awaiting real task results, injecting clocks or dependencies where timing matters, and asserting thrown errors without reverting to expectation-based sleeps.
- [Async/await in Swift unit tests | Swift by Sundell](https://www.swiftbysundell.com/articles/asyncawait-in-swift-unit-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-11-16`
  **NeKI brief:** Adapts unit tests to async/await so assertions can await the operation directly instead of coordinating expectations manually. It reduces synchronization noise, while the discussion of added complexity helps identify tests that still need explicit eventual behavior.
- [Building async and concurrent versions of forEach and map | Swift by Sundell](https://www.swiftbysundell.com/articles/async-and-concurrent-forEach-and-map) — Swift by Sundell · article catalogue
  **Published:** `2021-11-10`
  **NeKI brief:** Derives asynchronous and concurrent collection transforms from ordinary forEach/map semantics. The distinction matters: concurrency improves throughput for independent work, but ordering, cancellation, and task-group error propagation remain part of the API contract.
- [Several Tips on Core Data Concurrency Programming](https://fatbobman.com/en/posts/concurrencyofcoredata) — Fatbobman · article catalogue
  **Published:** `2021-11-05T00:20:00.000Z`
  **NeKI brief:** Core Data concurrency depends on context queue confinement and safely passing object IDs rather than managed objects. The article provides a diagnostic model for crashes caused by cross-thread object access.
- [Understanding Swift’s AsyncSequence – Donny Wals](https://www.donnywals.com/understanding-swifts-asyncsequence) — Donny Wals · article catalogue
  **Published:** `2021-11-01T11:32:49+00:00`
  **NeKI brief:** AsyncSequence represents values arriving over time through structured iteration, giving cancellation-aware consumers a common abstraction beyond one-off callbacks.
- [Working on async code in a playground | Swift by Sundell](https://www.swiftbysundell.com/tips/working-on-async-code-in-a-playground) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses a playground as a small async experiment surface, making it easier to probe concurrency APIs before integrating them into an app. Treat it as a diagnostic workflow, not production execution, since lifecycle and tooling differ.
- [Using test assertion messages as comments | Swift by Sundell](https://www.swiftbysundell.com/tips/using-test-assertion-messages-as-comments) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Adds contextual assertion messages so failures explain the intended invariant at the failure site. This complements, rather than replaces, precise assertions and keeps test output useful when many similar values are checked.
- [Using first class functions when iterating over a dictionary | Swift by Sundell](https://www.swiftbysundell.com/tips/using-first-class-functions-when-iterating-over-a-dictionary) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Applies first-class functions such as map or forEach when traversing dictionary contents, keeping transformation logic composable. Dictionary ordering is not a presentation contract, so sort explicitly when output order matters.
- [Using enums for async result types | Swift by Sundell](https://www.swiftbysundell.com/tips/using-enums-for-async-result-types) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Models asynchronous outcomes with an enum so success, loading, and failure states remain mutually explicit. This avoids state-specific optionals whose combinations are invalid, while associated values retain useful payloads and errors.
- [Using DispatchWorkItem | Swift by Sundell](https://www.swiftbysundell.com/tips/using-dispatchworkitem) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses DispatchWorkItem to encapsulate cancellable queued work and submit it to a dispatch queue. It is a focused legacy-GCD tool; new async code should compare Task cancellation semantics before introducing another scheduler abstraction.
- [Using associated enum values to avoid state-specific optionals | Swift by Sundell](https://www.swiftbysundell.com/tips/using-associated-enum-values-to-avoid-state-specific-optionals) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Stores related state in enum associated values instead of several optionals whose combinations can contradict one another. Pattern matching then makes transitions exhaustive, forcing callers to handle each valid state deliberately.
- [Testing code that uses static APIs | Swift by Sundell](https://www.swiftbysundell.com/tips/testing-code-that-uses-static-apis) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces seams for code calling static APIs so tests can supply deterministic collaborators. The trade-off is a small abstraction around global behavior, buying isolation without requiring a full dependency framework.
- [Refactoring SwiftUI views using functions | Swift by Sundell](https://www.swiftbysundell.com/tips/refactoring-swiftui-views-using-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Extracts repeated SwiftUI view fragments into functions to reduce body complexity while retaining local data flow. Functions are a low-cost refactor, though independently stateful pieces may warrant dedicated subviews instead.
- [Refactoring enums which cases contain the same data | Swift by Sundell](https://www.swiftbysundell.com/tips/refactoring-enums-which-cases-contain-the-same-data) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Refactors enum cases that repeat associated data into shared payload types, reducing duplication while preserving exhaustive pattern matching. Keep the payload semantic so the enum still communicates meaningful state transitions.
- [Quickly replacing singletons with functions | Swift by Sundell](https://www.swiftbysundell.com/tips/quickly-replacing-singletons-with-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Replaces singleton lookups with functions that return dependencies, creating a lightweight seam for tests and future configuration. The approach improves call-site control without forcing a large container, but shared lifetime must be decided explicitly.
- [Namespacing with nested types | Swift by Sundell](https://www.swiftbysundell.com/tips/namespacing-with-nested-types) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses an enclosing type as a namespace for related constants and helper values without allocating instances. This avoids global collisions, but nested names should remain discoverable and stable if used in persisted data.
- [Making async tests faster and more stable | Swift by Sundell](https://www.swiftbysundell.com/tips/making-async-tests-faster-and-more-stable) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Improves async test stability by controlling dependencies and waiting on meaningful signals rather than arbitrary delays. Deterministic clocks or injected schedulers reduce runtime while preserving the behavior under test.
- [Defining custom option sets | Swift by Sundell](https://www.swiftbysundell.com/tips/defining-custom-option-sets) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses OptionSet for combinable flags while retaining type safety and expressive membership checks. Reserve flags for independent boolean capabilities; mutually exclusive state is clearer as an enum.
- [Creating extensions with static factory methods | Swift by Sundell](https://www.swiftbysundell.com/tips/creating-extensions-with-static-factory-methods) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses static factory methods in extensions to create readable, discoverable construction APIs. Factories can validate or configure defaults, but should not obscure heavyweight work behind an innocuous-looking property.
- [Avoiding mocking UserDefaults | Swift by Sundell](https://www.swiftbysundell.com/tips/avoiding-mocking-userdefaults) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Avoids mocking UserDefaults directly by injecting a protocol, suite, or values abstraction. This produces deterministic persistence tests while keeping production defaults behavior at one boundary.
- [Networking | Swift by Sundell](https://www.swiftbysundell.com/basics/networking) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces networking as request construction, asynchronous transport, decoding, and error handling. Separate these stages to make retries, caching, and tests depend on clear policies.
- [Layout Anchors | Swift by Sundell](https://www.swiftbysundell.com/basics/layout-anchors) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces layout anchors as typed UIKit constraints for positioning and sizing views. Anchor APIs improve compiler checking, while content priorities and safe-area relationships remain design decisions.
- [Grand Central Dispatch | Swift by Sundell](https://www.swiftbysundell.com/basics/grand-central-dispatch) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains GCD queues and asynchronous scheduling for legacy or low-level concurrency work. Queue selection controls thread safety, while modern async/await may express structured task relationships more clearly.
- [Enums | Swift by Sundell](https://www.swiftbysundell.com/basics/enums) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains enums as finite state models with associated values and exhaustive switching. Model invalid combinations out of existence rather than storing several loosely related optionals.
- [Access Control | Swift by Sundell](https://www.swiftbysundell.com/basics/access-control) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains Swift access levels as module and implementation boundaries. Start with the narrowest visibility that supports callers, then widen intentionally when a stable public contract is needed.
- [Writing unit tests in Swift playgrounds | Swift by Sundell](https://www.swiftbysundell.com/articles/writing-unit-tests-in-a-swift-playground) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses a Swift playground to experiment with lightweight unit tests and isolated behavior. It supports fast learning, but package or app tests remain necessary for build settings and integration coverage.
- [Writing end-to-end JSON mapping tests in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/writing-end-to-end-json-mapping-tests-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests JSON mapping end-to-end from fixture data through decoding to domain assertions. These tests catch schema drift, while focused unit tests still help isolate individual decoding failures.
- [Using tokens to handle async Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/using-tokens-to-handle-async-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses tokens to associate asynchronous callbacks with the current request and ignore stale results. Tokens prevent out-of-order UI updates, while cancellation should still stop unnecessary work where possible.
- [Using the factory pattern to avoid shared state in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-the-factory-pattern-to-avoid-shared-state-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses factories to create dependencies on demand rather than storing mutable shared instances globally. This improves isolation and tests, but factory ownership must still define lifetimes and caching policy.
- [Using lazy properties in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-lazy-properties-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses lazy properties to defer expensive or self-dependent construction until first use. The timing change is observable, so avoid assuming initialization work has occurred during object creation.
- [Using Combine’s share operator to avoid duplicate work | Swift by Sundell](https://www.swiftbysundell.com/articles/using-combines-share-operator-to-avoid-duplicate-work) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Combine's share operator to multicast one upstream subscription to multiple observers, preventing repeated requests. Sharing changes lifetime and replay behavior, so subscribers must be coordinated deliberately.
- [Useful APIs when writing scripts and tools in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/useful-apis-when-writing-scripts-and-tools-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Collects Foundation and process APIs useful for Swift command-line tools, such as paths and arguments. Tooling code still needs explicit error output and stable exit statuses for automation.
- [Unit testing asynchronous Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/unit-testing-asynchronous-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests asynchronous Swift code by controlling completion and synchronization rather than sleeping. Injecting dependencies or clocks improves deterministic assertions and reveals race conditions earlier.
- [Under the hood of Futures and Promises in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/under-the-hood-of-futures-and-promises-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains futures and promises as abstractions for values delivered later and the state transitions they manage. They can organize callbacks, but cancellation and error propagation need explicit semantics.
- [UI testing analytics code in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/ui-testing-analytics-code-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Tests analytics through injected recording dependencies rather than requiring a live backend during UI tests. Assert meaningful events and payloads, while keeping test instrumentation separate from production transport.
- [Throwing and asynchronous Swift properties | Swift by Sundell](https://www.swiftbysundell.com/articles/throwing-async-properties) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains async and throwing computed properties as accessors that may suspend or fail. Use them for value-like retrieval, while operations with significant side effects may be clearer as methods.
- [Using the MainActor attribute to automatically dispatch UI updates on the main queue | Swift by Sundell](https://www.swiftbysundell.com/articles/the-main-actor-attribute) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses MainActor isolation to express UI-affine state and make compiler-enforced hops to the main executor. It prevents many data races, but long work must still leave the main actor.
- [Testing error code paths in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/testing-error-code-paths-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds focused tests for thrown-error branches by injecting failing dependencies and asserting domain-specific errors, illustrating how error seams make recovery behavior testable without coupling tests to implementation details.
- [SwiftUI and UIKit interoperability - Part 1 | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-and-uikit-interoperability-part-1) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces integrating SwiftUI into UIKit and UIKit views into SwiftUI for gradual migration. Clear ownership of navigation, state, and lifecycle prevents adapters from becoming hidden architecture layers.
- [Swift playgrounds tips and tricks | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-playgrounds-tips-tricks) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Swift playgrounds for small experiments, visual output, and API exploration without an app target. Playgrounds shorten feedback loops, while project integration and concurrency behavior still need real-target verification.
- [Subclass-free view controllers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/subclass-free-view-controllers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds view-controller composition without deep subclass hierarchies by injecting behavior or child components. This reduces inheritance coupling, while UIKit lifecycle responsibilities must remain clear.
- [Static factory methods in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/static-factory-methods-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses static factory methods to name construction intent and centralize configured defaults. Factories are most useful when creation validates or selects variants beyond a plain initializer.
- [Replacing legacy code using Swift protocols | Swift by Sundell](https://www.swiftbysundell.com/articles/replacing-legacy-code-using-swift-protocols) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses protocols as seams for incrementally replacing legacy implementations without a big-bang rewrite. Preserve observable behavior with tests, then migrate callers behind the new abstraction.
- [Refactoring Swift code for testability | Swift by Sundell](https://www.swiftbysundell.com/articles/refactoring-swift-code-for-testability) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Refactors code toward injectable dependencies and explicit inputs so behavior can be tested in isolation. Preserve observable behavior during extraction and avoid introducing abstractions that only serve mock mechanics.
- [Reducing flakiness in Swift tests | Swift by Sundell](https://www.swiftbysundell.com/articles/reducing-flakiness-in-swift-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Reduces test flakiness by controlling asynchronous work, shared state, and timing assumptions. A stable test waits on meaningful conditions and isolates external services rather than retrying failures.
- [Reducers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/reducers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses reducers to turn state and actions into deterministic next state, making event handling testable. Effects should be modeled at the boundary so reducer logic stays pure.
- [Pure functions in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/pure-functions-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses pure functions for deterministic transformations without side effects or hidden dependencies. Purity improves testability and composition, while IO and stateful work belong in explicit outer layers.
- [Property observers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/property-observers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses willSet and didSet for localized reactions to stored-property mutation. Observers are synchronous and can cascade changes, so complex side effects should move into explicit methods or models.
- [Preventing views from being model aware in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/preventing-views-from-being-model-aware-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Prevents views from directly depending on rich models by supplying presentation-focused values or view models. The separation improves testability, while transformations should remain close to feature ownership.
- [Pragmatic unit testing in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/pragmatic-unit-testing-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Advocates unit tests that target behavior and valuable risk instead of mechanical coverage. Keep setup concise and assertions specific so tests remain maintainable through refactoring.
- [Observers in Swift - Part 2 | Swift by Sundell](https://www.swiftbysundell.com/articles/observers-in-swift-part-2) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Continues observer design in Swift with lifecycle and callback management concerns. Observers should have explicit registration and cancellation rules to avoid leaks or stale updates.
- [Observers in Swift - Part 1 | Swift by Sundell](https://www.swiftbysundell.com/articles/observers-in-swift-part-1) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces observer patterns for broadcasting changes between Swift components. Keep event contracts narrow and make ownership of subscriptions visible at the registration boundary.
- [Managing objects using Locks and Keys in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/managing-objects-using-locks-and-keys-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Manages shared objects with synchronization and keyed lookup patterns. Locks require disciplined scope and ordering; actor isolation may provide a safer modern alternative for async code.
- [Lightweight API design in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/lightweight-api-design-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Designs lightweight Swift APIs around clear types, sensible defaults, and small surface area. Good ergonomics should not hide costly work, ownership rules, or invalid configuration states.
- [Integration tests in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/integration-tests-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses integration tests to exercise real collaboration between modules, persistence, or network adapters. They complement unit tests and need controlled environments to remain reliable.
- [Inline types and functions in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/inline-types-and-functions-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses inline types and functions to keep small implementation details near their only consumer. Locality improves readability, while reusable or independently tested behavior should move to named scope.
- [Initializers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/initializers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains Swift initialization rules, designated and convenience paths, and invariant establishment. Keep all stored properties valid before self escapes or overridable behavior runs.
- [Handling loading states within SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/articles/handling-loading-states-in-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Models loading, loaded, and failure UI states in SwiftUI. Use it when asynchronous content needs an explicit state machine instead of optional data scattered through a view.
- [Getting started with Xcode UI testing in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/getting-started-with-xcode-ui-testing-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Starts Xcode UI testing with accessibility queries, actions, and assertions tied to user-visible state. Stable identifiers and synchronization conditions are essential for reliable test runs.
- [Generalizing Swift code | Swift by Sundell](https://www.swiftbysundell.com/articles/generalizing-swift-code) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Generalizes Swift code by extracting the true variable parts into parameters or generic constraints. Abstraction should follow repeated stable behavior, not anticipated reuse without evidence.
- [Dependency injection using factories in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/dependency-injection-using-factories-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Factories can assemble dependencies near their creation site and avoid giant initializers while preserving test substitution. Give each factory a narrow product responsibility; a global container merely relocates hidden dependency coupling unless its ownership is explicit.
- [Delegation in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/delegation-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Choose protocol delegates for ongoing behavior contracts, closures for localized callbacks, and configuration values for static policy. The delegation mechanism should match ownership and lifetime; using a closure for long-lived coordination can obscure retention and cancellation.
- [Deciding whether to adopt new Swift technologies | Swift by Sundell](https://www.swiftbysundell.com/articles/deciding-whether-to-adopt-new-swift-technologies) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Offers criteria for adopting new Swift technologies, balancing capability, deployment targets, maturity, and team cost. Follow it when a platform feature is attractive but migration and support constraints remain material.
- [Connecting and merging Combine publishers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/connecting-and-merging-combine-publishers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Connects and merges Combine publishers to coordinate multiple asynchronous streams. Define completion, failure, and cancellation semantics explicitly so merged output does not obscure source lifecycle.
- [Conditional compilation within Swift expressions | Swift by Sundell](https://www.swiftbysundell.com/articles/conditional-compilation-within-swift-expressions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses conditional compilation inside Swift expressions for platform or build differences without duplicating surrounding code. Keep branches small and retire compatibility conditions as targets advance.
- [Calling async functions within a Combine pipeline | Swift by Sundell](https://www.swiftbysundell.com/articles/calling-async-functions-within-a-combine-pipeline) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Bridge async functions into a Combine pipeline with a publisher wrapper that forwards values, errors, and cancellation coherently. Keep the concurrency boundary small, since combining two asynchronous models without ownership rules can leave tasks running after cancellation.
- [Async sequences, streams, and Combine | Swift by Sundell](https://www.swiftbysundell.com/articles/async-sequences-streams-and-combine) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** AsyncSequence models values arriving over time; AsyncStream bridges callback-based producers into that iteration model. Compare it with Combine by cancellation, back-pressure, and transformation needs, rather than wrapping every publisher merely to adopt async/await syntax.
- [A deep dive into Grand Central Dispatch in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/a-deep-dive-into-grand-central-dispatch-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Use DispatchWorkItem for cancellable delays, DispatchGroup for task coordination, semaphores only for carefully bounded waiting, and DispatchSource for event observation. Choose the GCD primitive from cancellation and ownership needs rather than treating async as one operation.
- [Increasing development effectiveness by recognizing repetition - SwiftLee](https://www.avanderlee.com/optimization/increasing-development-effectiveness) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-10-26T07:33:13+00:00`
  **NeKI brief:** Uses repeated manual work as a signal for automation and process improvement. The article helps identify high-leverage developer workflows, but each proposed optimization should be validated against actual team cost.
- [Presentation tips for performing professional Swift talks - SwiftLee](https://www.avanderlee.com/optimization/presentation-tips-swift-talks) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-10-12T07:30:39+00:00`
  **NeKI brief:** Distills lessons from delivering Swift talks into preparation, narrative, and presentation practices. It is useful for communicating technical decisions to teams, not for framework implementation.
- [Nonisolated and isolated keywords: Understanding Actor isolation](https://www.avanderlee.com/swift/nonisolated-isolated) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-10-05T09:08:11+00:00`
  **NeKI brief:** Demonstrates nonisolated members for safe immutable access and protocol conformance, then uses isolated parameters to borrow an actor's isolation. The examples make await requirements concrete.
- [EXC_BAD_ACCESS crash error: Understanding and solving it - SwiftLee](https://www.avanderlee.com/swift/exc-bad-access-crash) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-09-28T07:21:30+00:00`
  **NeKI brief:** Explains EXC_BAD_ACCESS as invalid memory access and routes diagnosis through Xcode sanitizers. Use it when crashes suggest lifetime, use-after-free, or unsafe-memory faults that require evidence beyond the visible stack trace.
- [Race condition vs. Data Race: the differences explained - SwiftLee](https://www.avanderlee.com/swift/race-condition-vs-data-race) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-09-21T10:11:48+00:00`
  **NeKI brief:** Distinguishes logical race conditions from simultaneous unsynchronized memory access, showing why thread safety does not guarantee valid ordering. The terminology improves diagnosis and synchronization-tool choice.
- [What's new in Swift 5.5? – Hacking with Swift](https://www.hackingwithswift.com/articles/233/whats-new-in-swift-5-5) — Hacking with Swift articles · article catalogue
  **Published:** `2021-09-20T08:36:38+00:00`
  **NeKI brief:** Summarizes Swift 5.5, including the concurrency era's major additions. Use it when tracing availability constraints in code that adopted async/await or actors.
- [Point Freebies: Swift Concurrency and More](https://www.pointfree.co/blog/posts/64-point-freebies-swift-concurrency-and-more) — Point-Free · article catalogue
  **Published:** `2021-09-15T05:00:00Z`
  **NeKI brief:** The concurrency collection routes to examples of task cancellation, isolation, and structured lifetime. Use it as a map to concrete implementations, verifying each technique against the current Swift concurrency model.
- [Thread Sanitizer explained: Data Races in Swift - SwiftLee](https://www.avanderlee.com/swift/thread-sanitizer-data-races) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-09-14T13:00:39+00:00`
  **NeKI brief:** Shows how Thread Sanitizer instruments Swift tests and apps to detect conflicting memory accesses, then interprets reports. It is a practical diagnostic for races that rarely reproduce.
- [PassthroughSubject vs. CurrentValueSubject explained](https://www.avanderlee.com/combine/passthroughsubject-currentvaluesubject-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-09-07T07:00:00+00:00`
  **NeKI brief:** Compares subjects that emit only future values with subjects retaining and replaying the latest value. Choosing between them changes initial-state delivery and Combine pipeline semantics.
- [Using async await in Swift to build an image loader – Donny Wals](https://www.donnywals.com/using-swifts-async-await-to-build-an-image-loader) — Donny Wals · article catalogue
  **Published:** `2021-09-06T18:52:45+00:00`
  **NeKI brief:** Builds an image loader with async/await. Use it when download, cache, cancellation, and UI updates need explicit ownership rather than callback-based image loading.
- [Rebuilding SwiftUI's Redux-like State Container with Async-Await](https://fatbobman.com/en/posts/async-await-store) — Fatbobman · article catalogue
  **Published:** `2021-09-06T03:05:00.000Z`
  **NeKI brief:** An async/await store wrapper turns callback-based persistence or service work into structured tasks with clear cancellation and error flow. The design helps prevent completion handlers from leaking into model state management.
- [@AppStorage explained and replicated for a better alternative - SwiftLee](https://www.avanderlee.com/swift/appstorage-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-08-24T08:23:08+00:00`
  **NeKI brief:** Explains @AppStorage's UserDefaults bridge and recreates its publisher behavior, exposing limitations around supported types, suites, and test isolation. The implementation makes persistence mechanics inspectable.
- [My favorite new Swift API from iOS 15 – Hacking with Swift](https://www.hackingwithswift.com/articles/241/how-to-fetch-remote-data-the-easy-way-with-url-lines) — Hacking with Swift articles · article catalogue
  **Published:** `2021-08-19T13:11:29+00:00`
  **NeKI brief:** Uses URL.lines to consume remote text asynchronously. Use it when streaming line-oriented data and cancellation matters more than loading an entire response into memory.
- [How to use throwing properties to catch failures in Swift - SwiftLee](https://www.avanderlee.com/swift/throwing-properties) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-08-17T08:09:37+00:00`
  **NeKI brief:** Shows Swift throwing getters and subscripts for fallible read-only access. Use it when retrieving a derived value can genuinely fail and a property-like API remains clearer than a method with hidden mutation or work.
- [Building a token refresh flow using async await in Swift](https://www.donnywals.com/building-a-token-refresh-flow-with-async-await-and-swift-concurrency) — Donny Wals · article catalogue
  **Published:** `2021-08-16T06:45:32+00:00`
  **NeKI brief:** A token-refresh actor can serialize credential renewal so concurrent requests await one refresh, preventing duplicate network work and inconsistent authentication state.
- [Unwrap or throw: Exploring solutions in Swift - SwiftLee](https://www.avanderlee.com/swift/unwrap-or-throw) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-08-10T08:21:32+00:00`
  **NeKI brief:** Presents helper patterns converting optional absence into domain errors, including throwing unwrap functions. The trade-off is explicit failure propagation instead of silently carrying nil through later code.
- [Using Swift’s TaskGroup for tasks with varying output](https://www.donnywals.com/using-swift-concurrencys-task-group-for-tasks-with-varying-output) — Donny Wals · article catalogue
  **Published:** `2021-08-09T06:00:40+00:00`
  **NeKI brief:** Task groups require a common child result type; an associated-value enum can represent heterogeneous results while keeping parallel work structured and collectable.
- [How to use async let in Swift? – Donny Wals](https://www.donnywals.com/how-to-use-async-let-in-swift) — Donny Wals · article catalogue
  **Published:** `2021-08-09T06:00:15+00:00`
  **NeKI brief:** async let launches a scoped child task for independent values, giving concurrent work automatic cancellation and requiring awaits before the enclosing scope exits.
- [Swift Concurrency’s TaskGroup explained – Donny Wals](https://www.donnywals.com/swift-concurrencys-taskgroup-explained) — Donny Wals · article catalogue
  **Published:** `2021-08-05T13:48:42+00:00`
  **NeKI brief:** TaskGroup dynamically adds structured child tasks and iterates their results, fitting fan-out work where inputs are discovered during execution rather than fixed upfront.
- [User Interaction with Notifications with async/await](https://www.createwithswift.com/notifications-tutorial-user-interaction-with-notifications-with-async-await) — Create with Swift · article catalogue
  **Published:** `2021-08-04T13:19:00.000Z`
  **NeKI brief:** Shows local-notification actions with async/await, covering action creation and response handling after a user selects an option. Useful for modeling a notification as an interaction flow, where the selected action must be routed into app state rather than merely displayed.
- [Async let explained: call async functions in parallel - SwiftLee](https://www.avanderlee.com/swift/async-let-asynchronous-functions-in-parallel) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-08-03T08:30:17+00:00`
  **NeKI brief:** Uses async let child tasks to start independent work concurrently and awaits results at consumption. Structured cancellation and error propagation remain tied to the parent scope.
- [Development Assets in Xcode to enrich SwiftUI Previews](https://www.avanderlee.com/xcode/development-assets-preview-catalog) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-07-27T07:54:09+00:00`
  **NeKI brief:** Shows development asset catalogs providing preview-only resources and sample data without shipping them in production. This keeps SwiftUI previews rich while controlling bundle contents.
- [Combine: Sharing Publishers](https://www.createwithswift.com/reference-combine-sharing-publishers) — Create with Swift · article catalogue
  **Published:** `2021-07-21T10:40:13.000Z`
  **NeKI brief:** Explains sharing Combine publishers so multiple subscribers reuse one upstream subscription. Use sharing deliberately to prevent duplicate network work while defining replay and cancellation expectations.
- [Dependency Injection in Swift using latest Swift features - SwiftLee](https://www.avanderlee.com/swift/dependency-injection) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-07-20T09:49:01+00:00`
  **NeKI brief:** Builds dependency injection with protocols and initializer defaults, then substitutes test doubles. The design separates construction from behavior while preserving convenient production call sites.
- [Creating Local Notifications with async/await](https://www.createwithswift.com/notifications-tutorial-creating-and-scheduling-user-notifications-with-async-await) — Create with Swift · article catalogue
  **Published:** `2021-07-14T12:14:31.000Z`
  **NeKI brief:** Explains creating and scheduling local notifications with async/await. Useful for separating content, trigger, and scheduling concerns, then handling the fact that a successfully submitted request does not guarantee later delivery under every device or authorization condition.
- [Request Authorization for Notifications with async/await](https://www.createwithswift.com/notifications-tutorial-requesting-user-authorization-for-notifications-with-async-await) — Create with Swift · article catalogue
  **Published:** `2021-07-09T11:24:00.000Z`
  **NeKI brief:** Shows notification authorization with async/await, including request and current-status checks. Useful for treating permission as a stateful capability that can be denied, provisional, or changed later, instead of assuming an initial prompt grants a stable entitlement.
- [What is structured concurrency? – Ole Begemann](https://oleb.net/2021/structured-concurrency) — Ole Begemann · article catalogue
  **Published:** `2021-07-08T20:51:24Z`
  **NeKI brief:** Structured concurrency ties child-task lifetime and error propagation to lexical scope, unlike detached work that can outlive its caller. The article supplies a vocabulary for choosing task groups, cancellation ownership, and safe cleanup boundaries.
- [Mastering AsyncImage in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2021/07/07/mastering-asyncimage-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2021-07-07T00:00:00+00:00`
  **NeKI brief:** AsyncImage handles remote image loading inside SwiftUI and exposes phases for loading, success and failure. Use phase-specific UI to prevent layout jumps and provide sensible placeholders or recovery paths.
- [How Swift runs an async executable – Ole Begemann](https://oleb.net/2021/async-program-launch-sequence) — Ole Begemann · article catalogue
  **Published:** `2021-06-30T21:04:29Z`
  **NeKI brief:** Explains how Swift starts an async executable. Use it when command-line async code needs a correct mental model of entry points and runtime setup.
- [Actors in Swift: how to use and prevent data races - SwiftLee](https://www.avanderlee.com/swift/actors) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-29T08:34:45+00:00`
  **NeKI brief:** Introduces actors as isolated reference types serializing access to mutable state and requiring await across boundaries. Serialization prevents data races but does not promise a fixed thread.
- [What are Swift Concurrency’s task local values? – Donny Wals](https://www.donnywals.com/what-are-swift-concurrencys-task-local-values) — Donny Wals · article catalogue
  **Published:** `2021-06-22T13:49:51+00:00`
  **NeKI brief:** Task-local values propagate contextual metadata through child tasks without global mutable state, useful for tracing while requiring a deliberate scope and default.
- [Flaky tests resolving using Test Repetitions in Xcode - SwiftLee](https://www.avanderlee.com/debugging/flaky-tests-test-repetitions) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-22T06:00:00+00:00`
  **NeKI brief:** Uses Xcode test repetitions to rerun a test automatically and expose intermittent failures, with controls for count and stop conditions. It turns flaky behavior into reproducible evidence.
- [Random Lessons from the SwiftUI Digital Lounge - The SwiftUI Lab](https://swiftui-lab.com/random-lessons) — SwiftUI Lab · article catalogue
  **Published:** `2021-06-21T14:39:10+00:00`
  **NeKI brief:** Collects small SwiftUI lessons from Digital Lounge discussions, offering diagnostic ideas for unusual behavior while requiring validation because the advice is tied to an older release.
- [Improve discoverability using Static Member Lookup in Generic Contexts](https://www.avanderlee.com/swift/static-member-lookup-generic-contexts) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-15T08:41:36+00:00`
  **NeKI brief:** Explains SE-0299's generic static-member lookup through a SwiftUI ButtonStyle example. A constrained extension enables leading-dot syntax such as .swiftLee, improving autocomplete and reducing explicit type construction in generic modifier calls.
- [Actors in Swift explained with examples – Donny Wals](https://www.donnywals.com/actors-in-swift-explained-with-examples) — Donny Wals · article catalogue
  **Published:** `2021-06-14T19:29:29+00:00`
  **NeKI brief:** Actors isolate mutable state behind asynchronous access, preventing data races while requiring callers to account for actor hops and reentrancy after awaits.
- [WWDC 2021 Viewing Guide](https://useyourloaf.com/blog/wwdc-2021-viewing-guide) — Use Your Loaf · article catalogue
  **Published:** `2021-06-14T13:42:45+01:00`
  **NeKI brief:** Organizes WWDC21 sessions around SwiftUI, concurrency, and platform changes so teams can prioritize relevant talks. Follow linked Apple sessions for exact availability and migration details before coding.
- [WWDC Notes: Swift concurrency: Behind the scenes – Donny Wals](https://www.donnywals.com/wwdc-notes-swift-concurrency-behind-the-scenes) — Donny Wals · article catalogue
  **Published:** `2021-06-10T20:37:36+00:00`
  **NeKI brief:** The session notes connect async functions, structured tasks, and actors into one execution model, helping map legacy queue assumptions onto Swift concurrency concepts.
- [WWDC Notes: Bring Core Data concurrency to Swift and SwiftUI – Donny Wals](https://www.donnywals.com/wwdc-notes-bring-core-data-concurrency-to-swift-and-swiftui) — Donny Wals · article catalogue
  **Published:** `2021-06-10T19:27:35+00:00`
  **NeKI brief:** Core Data concurrency requires contexts to respect their queue or executor boundaries, so SwiftUI integration must transfer object identifiers or values rather than managed objects.
- [WWDC Notes: Discover concurrency in SwiftUI – Donny Wals](https://www.donnywals.com/wwdc-notes-discover-concurrency-in-swiftui) — Donny Wals · article catalogue
  **Published:** `2021-06-09T16:56:18+00:00`
  **NeKI brief:** SwiftUI asynchronous work should keep slow operations off the main actor and return UI mutations to the correct isolation boundary, avoiding update races.
- [WWDC Notes: Meet AsyncSequence – Donny Wals](https://www.donnywals.com/wwdc-notes-meet-asyncsequence) — Donny Wals · article catalogue
  **Published:** `2021-06-09T16:06:04+00:00`
  **NeKI brief:** AsyncSequence supports familiar transformations while suspending between elements, making time-varying sources composable without manually managing callback chains.
- [WWDC Notes: Protect mutable state with Swift actors – Donny Wals](https://www.donnywals.com/wwdc-notes-protect-mutable-state-with-swift-actors) — Donny Wals · article catalogue
  **Published:** `2021-06-08T18:08:12+00:00`
  **NeKI brief:** Actors protect mutable state by serializing access through their executor, but APIs must still define what happens when an awaited method is re-entered.
- [WWDC Notes: Explore structured concurrency in Swift – Donny Wals](https://www.donnywals.com/wwdc-notes-explore-structured-concurrency-in-swift) — Donny Wals · article catalogue
  **Published:** `2021-06-08T16:35:58+00:00`
  **NeKI brief:** Structured concurrency uses lexical scope to make task lifetime and cancellation visible, reducing orphaned work compared with independently launched operations.
- [WWDC Notes: Meet async await in Swift – Donny Wals](https://www.donnywals.com/wwdc-notes-meet-async-await-in-swift) — Donny Wals · article catalogue
  **Published:** `2021-06-08T14:37:23+00:00`
  **NeKI brief:** Async-await SDK APIs replace completion-handler nesting with sequential control flow, while errors and cancellation remain explicit parts of each call boundary.
- [Presenting sheets with UIKit using a UISheetPresentationController](https://www.avanderlee.com/swift/presenting-sheets-uikit-uisheetpresentationcontroller) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-08T10:11:41+00:00`
  **NeKI brief:** Configures UIKit sheets with UISheetPresentationController detents, grabbers, and interactive dismissal. The article provides the native presentation contract for medium and large bottom sheets.
- [Thoughts on Combine in an async/await world – Donny Wals](https://www.donnywals.com/thoughts-on-combine-in-an-async-await-world) — Donny Wals · article catalogue
  **Published:** `2021-06-08T08:01:02+00:00`
  **NeKI brief:** Combine and async-await solve overlapping asynchronous problems with different composition models; existing stream pipelines may justify Combine even after concurrency adoption.
- [WWDC 2021 Events, Parties, and Panels you don't want to miss - SwiftLee](https://www.avanderlee.com/wwdc/wwdc-2021-events-parties-panels) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-01T09:01:41+00:00`
  **NeKI brief:** Catalogues remote WWDC 2021 community events, including watch parties, mentorship, labs, hackathons, and panels. Useful for reconstructing the online conference ecosystem and planning supplemental learning or networking around Apple's official sessions.
- [Swift Jobs: How to make the right career move - SwiftLee](https://www.avanderlee.com/swift/swift-jobs-career-move) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-05-25T07:00:00+00:00`
  **NeKI brief:** Uses the author's career changes to frame evaluating Swift roles through growth, responsibilities, company context, and timing rather than compensation alone. Useful as a reflective checklist for comparing an opportunity with a developer's longer-term direction.
- [Fileprivate vs private in Swift: The differences explained - SwiftLee](https://www.avanderlee.com/swift/fileprivate-private-differences-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-05-18T07:37:52+00:00`
  **NeKI brief:** Clarifies Swift access-control boundaries: private limits the enclosing declaration and extensions, while fileprivate spans the source file. Choosing the narrower scope protects implementation details.
- [URLSession: Common pitfalls with background download & upload tasks](https://www.avanderlee.com/swift/urlsession-common-pitfalls-with-background-download-upload-tasks) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-05-04T07:39:17+00:00`
  **NeKI brief:** Details background URLSession constraints, including delegate ownership, identifiers, relaunch handling, and file-based transfer requirements. Foreground request code cannot simply be reused for reliable background transfers.
- [Chaining publishers with Combine in Swift | Swift with Majid](https://swiftwithmajid.com/2021/05/04/chaining-publishers-with-combine-framework-in-swift) — Swift with Majid · article catalogue
  **Published:** `2021-05-04T00:00:00+00:00`
  **NeKI brief:** flatMap and switchToLatest model two different ways to sequence asynchronous publisher work. Use switching for latest-user-intent flows and flattening for retained concurrent work, with cancellation semantics made explicit.
- [NSPredicate based XCTestExpectations for conditional checks - SwiftLee](https://www.avanderlee.com/swift/nspredicate-xctestexpectations) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-04-27T18:09:21+00:00`
  **NeKI brief:** Combines NSPredicate expectations with XCTest to wait until observable state satisfies a condition instead of sleeping. The approach reduces timing flakiness in asynchronous integration tests.
- [How to observe NSManagedObject changes in Core Data using Combine](https://www.avanderlee.com/combine/nsmanagedobject-observe-changes-core-data) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-04-20T07:00:00+00:00`
  **NeKI brief:** Bridges NSManagedObject changes into Combine publishers so individual property updates can refresh UI without redrawing an entire fetched-results list. Useful when NSFetchedResultsController or diffable snapshots miss fine-grained relationship or value changes.
- [How to create a Conditional View Modifier in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/conditional-view-modifier) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-04-13T08:27:07+00:00`
  **NeKI brief:** Creates a conditional SwiftUI modifier applying a transformation only when a Boolean is true, preserving fluent composition. The extension avoids duplicated branches while keeping modifier order explicit.
- [Getting started with the Combine framework in Swift - SwiftLee](https://www.avanderlee.com/swift/combine) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-04-06T07:00:00+00:00`
  **NeKI brief:** Introduces Combine's publishers, subscribers, operators, subjects, and cancellables as a pipeline for values over time. Useful for building a mental model of how ObservableObject and @Published connect asynchronous events to SwiftUI state.
- [How to test optionals in Swift with XCTest - SwiftLee](https://www.avanderlee.com/swift/test-optionals-xctest) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-03-30T09:58:17+00:00`
  **NeKI brief:** Compares XCTest's throwing XCTUnwrap with a custom optional assertion helper, focusing on readable failure messages and avoiding setup noise. Useful when deciding whether an optional is required test state or the behavior under test.
- [How to use the rethrows keyword in Swift - SwiftLee](https://www.avanderlee.com/swift/rethrows) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-03-23T08:49:58+00:00`
  **NeKI brief:** Explains rethrows as a signature propagating errors only when a supplied closure can throw. Examples expose compiler rules and prevent unnecessarily broad throws declarations.
- [How to use @autoclosure in Swift to improve performance - SwiftLee](https://www.avanderlee.com/swift/autoclosure) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-03-09T08:16:31+00:00`
  **NeKI brief:** Demonstrates @autoclosure's deferred implicit closure conversion for assertions and lazy conditions. Delayed evaluation can obscure control flow, so it suits readable side-effect-free expressions.
- [How to create a Dynamic Pager View for onboardings - SwiftLee](https://www.avanderlee.com/swiftui/dynamic-pager-view-onboarding) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-03-02T08:00:00+00:00`
  **NeKI brief:** Builds a SwiftUI onboarding pager from enum-defined pages, supporting different page sets for new and returning users and older OS versions before PageTabViewStyle. Useful for dynamic feature announcements with explicit page identity.
- [How and when to use Lazy Collections in Swift - SwiftLee](https://www.avanderlee.com/swift/lazy-collections-arrays) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-02-23T08:56:37+00:00`
  **NeKI brief:** Explains lazy collection adapters deferring map, filter, and traversal work until elements are requested. The trade-off is lower intermediate allocation versus repeated computation on revisits.
- [How to use Variadic parameters in Swift - SwiftLee](https://www.avanderlee.com/swift/variadic-parameters) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-02-16T08:48:34+00:00`
  **NeKI brief:** Uses variadic parameters to accept a variable number of values through one argument, then covers array conversion and overload limits. The examples help choose concise APIs without confusing variadics with collections.
- [XCTExpectFailure: Expected test failures explained with code examples](https://www.avanderlee.com/swift/xctexpectfailure-expected-failures) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-02-02T08:56:40+00:00`
  **NeKI brief:** Introduces XCTExpectFailure for documenting known failing assertions while keeping the suite informative when a bug is fixed. Configuration controls unexpected passes and additional failures.
- [Lazy var in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/lazy-var-property) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-01-25T16:36:46+00:00`
  **NeKI brief:** Explains lazy stored properties as deferred, cached initialization and demonstrates closure-backed computation. Useful for postponing expensive setup until first use, while remembering that lazy state is mutable and not thread-safe by itself.
- [Closures in Swift explained with Code Examples - SwiftLee](https://www.avanderlee.com/swift/trailing-escaping-closures) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-01-19T09:48:02+00:00`
  **NeKI brief:** Explains closure syntax, trailing closures, escaping storage, and capture behavior through examples. The distinctions matter when callback APIs retain work beyond a function call.
- [SwiftLee 2020 In Review: Most read blog posts - SwiftLee](https://www.avanderlee.com/swift/swiftlee-2020-in-review) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-01-05T09:25:40+00:00`
  **NeKI brief:** Reviews SwiftLee's 2020 readership, publishing cadence, and business metrics, then identifies the year's most-read technical posts. Useful as historical context for Swift community interests and the author's evolution toward independent development.
- [10 things iOS developers should focus on in 2021 – Donny Wals](https://www.donnywals.com/10-things-ios-developers-should-focus-on-in-2021) — Donny Wals · article catalogue
  **Published:** `2021-01-04T08:00:12+00:00`
  **NeKI brief:** A 2021 iOS learning snapshot connecting Combine, SwiftUI, testing, and package-management priorities; use it to compare a team's skills against its dated ecosystem baseline rather than current platform guidance.
- [Getting started with associated types in Swift Protocols - SwiftLee](https://www.avanderlee.com/swift/associated-types-protocols) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-22T08:38:57+00:00`
  **NeKI brief:** Uses associated types to let a protocol describe relationships between inputs and outputs without fixing concrete types. Examples show why such protocols cannot always be used directly as existentials.
- [Result in Swift: Getting started with Code Examples - SwiftLee](https://www.avanderlee.com/swift/result-enum-type) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-15T10:02:11+00:00`
  **NeKI brief:** Introduces Result as an explicit success-or-failure value for APIs, including mapping and extracting outcomes. Typed error transport can replace nested callbacks while preserving failure information.
- [Xcode Mark Line to improve readability using // Mark: comments](https://www.avanderlee.com/xcode/xcode-mark-line-comment) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-08T10:21:56+00:00`
  **NeKI brief:** Shows how // MARK: comments create navigable sections in Xcode, but treats a growing number of marks as a signal to split an oversized type. Useful for balancing editor navigation convenience against single-responsibility design.
- [App Launch Time: 7 tips to increase performance - SwiftLee](https://www.avanderlee.com/optimization/launch-time-performance-optimization) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-01T08:00:00+00:00`
  **NeKI brief:** Breaks launch latency into loading, initialization, and first-frame work, then prioritizes reductions with profiling. The tips focus on moving or deferring nonessential startup tasks.
- [Data validation on insertion, update, and deletion in Core Data - SwiftLee](https://www.avanderlee.com/core-data/data-validation) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-11-10T07:58:43+00:00`
  **NeKI brief:** Covers Core Data validation hooks for insertion, updates, and deletion, showing how managed objects reject invalid state before persistence. Checks remain tied to object-level save errors.
- [Building a concurrency-proof token refresh flow in Combine – Donny Wals](https://www.donnywals.com/building-a-concurrency-proof-token-refresh-flow-in-combine) — Donny Wals · article catalogue
  **Published:** `2020-11-09T08:30:48+00:00`
  **NeKI brief:** Builds a Combine token-refresh flow that prevents overlapping refresh requests. Use it when concurrent API failures must share one authentication renewal and retry safely.
- [Derived Attributes to improve Core Data Fetch Performance - SwiftLee](https://www.avanderlee.com/core-data/derived-attributes-optimise-fetch-performance) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-11-03T09:25:35+00:00`
  **NeKI brief:** Uses Core Data derived attributes to precompute values needed for sorting or filtering, reducing fetch-time work. The trade-off is maintaining derived data when source properties change.
- [Constraints in Core Data Entities explained - SwiftLee](https://www.avanderlee.com/swift/constraints-core-data-entities) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-10-27T07:00:00+00:00`
  **NeKI brief:** Explains Core Data entity constraints enforcing uniqueness and resolving conflicts during saves. Model configuration must be paired with an appropriate merge policy for duplicates.
- [NSManagedObject events: handling state in Core Data - SwiftLee](https://www.avanderlee.com/swift/nsmanagedobject-awakefrominsert-preparefordeletion) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-10-20T06:35:23+00:00`
  **NeKI brief:** Traces NSManagedObject callbacks such as awakeFromInsert and prepareForDeletion for defaults and relationship cleanup. Knowing callback timing prevents lifecycle side effects in ordinary observers.
- [Try Catch Throw: Error Handling in Swift with Code Examples](https://www.avanderlee.com/swift/try-catch-throw-error-handling) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-10-05T07:00:00+00:00`
  **NeKI brief:** Walks through Swift throw, do-catch, try?, and try! forms, then shows error propagation across function boundaries. The comparison makes failure handling choices explicit.
- [Overriding UserDefaults for improved productivity - SwiftLee](https://www.avanderlee.com/xcode/overriding-userdefaults-launch-arguments) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-29T07:00:00+00:00`
  **NeKI brief:** Uses Xcode scheme launch arguments to override UserDefaults at process startup, enabling repeatable flags and test configuration. Overrides stay isolated to the run.
- [How-to use Diffable Data Sources with Core Data - SwiftLee](https://www.avanderlee.com/swift/diffable-data-sources-core-data) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-22T07:45:52+00:00`
  **NeKI brief:** Integrates Core Data changes with UICollectionViewDiffableDataSource using stable identifiers and snapshots. The approach replaces index-path bookkeeping but requires careful update and deletion handling.
- [Diffable Data Sources Adoption with Ease - SwiftLee](https://www.avanderlee.com/swift/diffable-data-sources-adoption) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-15T07:00:00+00:00`
  **NeKI brief:** Explains incremental adoption of diffable data sources: model Hashable identifiers, build snapshots, and apply changes declaratively. This reduces synchronization bugs in collection and table views.
- [Persistent History Tracking in Core Data - SwiftLee](https://www.avanderlee.com/swift/persistent-history-tracking-core-data) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-08T07:00:00+00:00`
  **NeKI brief:** Shows persistent history tracking for querying transactions made by other contexts or processes, then marking history consumed. It supports extension synchronization without observing every live context.
- [withAnimation completion callback with animatable modifiers - SwiftLee](https://www.avanderlee.com/swiftui/withanimation-completion-callback) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-01T07:00:00+00:00`
  **NeKI brief:** Adds a completion callback to SwiftUI animations by observing animatable progress, including interruption concerns. The technique lets code react after visual state reaches its target.
- [Dispatching async or sync? The differences explained](https://www.donnywals.com/dispatching-async-or-sync-the-differences-explained) — Donny Wals · article catalogue
  **Published:** `2020-08-31T07:00:28+00:00`
  **NeKI brief:** Contrasts synchronous and asynchronous dispatch queues. Use it when reasoning about ordering, deadlocks, and whether a caller waits for a block to complete.
- [Write-Ahead Logging (WAL) disabled to force commits in Core Data](https://www.avanderlee.com/swift/write-ahead-logging-wal) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-08-25T13:51:17+00:00`
  **NeKI brief:** Explains SQLite write-ahead logging in Core Data and why disabling WAL can force commits into the main store. The trade-off matters for durability and cross-process visibility.
- [How to combine text weights in SwiftUI - SwiftLee](https://www.avanderlee.com/swiftui/text-weight-combinations) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-08-18T07:00:00+00:00`
  **NeKI brief:** Combines SwiftUI Text values with the plus operator to mix font weights while preserving natural wrapping, contrasting this with HStack and UIViewRepresentable approaches. Useful for styled inline copy without abandoning SwiftUI layout behavior.
- [Adding a closure as a target to UIButton and other controls in Swift](https://www.avanderlee.com/swift/uibutton-uicontrol-closure-target) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-08-05T17:15:14+00:00`
  **NeKI brief:** Builds a closure-based UIControl target helper that stores callbacks and forwards events without selectors. The implementation must retain the target for the control's lifetime.
- [Launch screens in Xcode: All the options explained - SwiftLee](https://www.avanderlee.com/xcode/launch-screen) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-07-28T07:00:00+00:00`
  **NeKI brief:** Traces launch-screen options from static images to storyboards and Xcode 12's launch-screen configuration, including caching and URL-scheme considerations. Useful for auditing legacy launch assets and avoiding dynamic-content assumptions during startup.
- [ValueTransformer in Core Data explained: Storing absolute URLs](https://www.avanderlee.com/swift/valuetransformer-core-data) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-07-14T07:00:00+00:00`
  **NeKI brief:** Implements a Core Data ValueTransformer to persist URL values while exposing a typed Swift property, including registration and conversion failures. It bridges unsupported model types safely.
- [Full-screen development with Xcode and the Simulator - SwiftLee](https://www.avanderlee.com/workflow/full-screen-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-07-07T07:00:00+00:00`
  **NeKI brief:** Configures a focused full-screen workspace with Xcode and the Simulator side by side using macOS Mission Control. Useful as a low-friction workflow adjustment for reducing visual distractions during iterative UI development.
- [SVG Assets in Xcode for Single Scale Images - SwiftLee](https://www.avanderlee.com/xcode/svg-image-assets) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-30T07:00:00+00:00`
  **NeKI brief:** Explains Xcode 12's SVG image assets as single-scale vector resources for Apple platforms, contrasting them with PDF assets and generated @1x/@2x/@3x files. Useful for simplifying scalable icon pipelines while checking asset-rendering constraints.
- [WWDC 2020: 7 Tips to prepare yourself - SwiftLee](https://www.avanderlee.com/optimization/wwdc-2020-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-16T07:00:00+00:00`
  **NeKI brief:** Suggests preparing for the fully online WWDC 2020 by reserving time, planning keynote and State of the Union viewing, and organizing sessions and community activities. Useful as historical event-planning context for remote conferences.
- [@discardableResult in Swift explained: Ignoring return values - SwiftLee](https://www.avanderlee.com/swift/discardableresult) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-09T07:00:00+00:00`
  **NeKI brief:** Explains @discardableResult as an API annotation permitting callers to ignore a return value without warnings. The decision should reflect optional results, not hide misuse.
- [Understanding property wrappers in Swift with examples – Donny Wals](https://www.donnywals.com/understanding-property-wrappers-in-swift-with-examples) — Donny Wals · article catalogue
  **Published:** `2020-06-08T07:45:58+00:00`
  **NeKI brief:** Property wrappers separate storage policy from property syntax, but initialization, projection, and enclosing-instance behavior must be understood before using them as generic magic.
- [Core Data Performance: 6 tips you should know - SwiftLee](https://www.avanderlee.com/swift/core-data-performance) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-02T07:00:00+00:00`
  **NeKI brief:** Connects Core Data performance to fetch limits, batching, faulting, predicates, and background contexts. Each technique targets store work or memory pressure and suggests profiling leads.
- [Introducing GitBuddy: Changelog and Release manager for GitHub](https://www.avanderlee.com/workflow/gitbuddy-changelog-generator) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-05-26T07:40:33+00:00`
  **NeKI brief:** Introduces GitBuddy as a release workflow that reads repository changes, groups pull requests, and generates changelogs and release notes across projects. Useful for reducing forgotten tags and manual release bookkeeping in open-source maintenance.
- [Expressible literals in Swift explained by 3 useful examples - SwiftLee](https://www.avanderlee.com/swift/expressible-literals) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-05-19T07:13:24+00:00`
  **NeKI brief:** Demonstrates ExpressibleBy*Literal conformances allowing custom types to initialize from literals. Examples show concise syntax while exposing conversion and type-inference constraints.
- [String Interpolation in Swift explained using 4 useful cases - SwiftLee](https://www.avanderlee.com/swift/string-interpolation) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-05-12T06:31:41+00:00`
  **NeKI brief:** Uses custom String interpolation segments to embed formatted values and domain-specific rendering directly in strings. The approach centralizes presentation rules while preserving compile-time syntax.
- [Using Custom debug descriptions to improve debugging - SwiftLee](https://www.avanderlee.com/swift/custom-debug-descriptions) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-05-05T07:43:44+00:00`
  **NeKI brief:** Implements CustomDebugStringConvertible to provide structured diagnostic output distinct from user-facing descriptions. Better debug representations make logs and LLDB inspection useful.
- [URLs in Swift: Common scenarios explained in-depth - SwiftLee](https://www.avanderlee.com/swift/url-components) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-04-21T07:00:00+00:00`
  **NeKI brief:** Builds URLs with URLComponents and URLQueryItem instead of manual concatenation, covering encoding and query mutation. The method avoids malformed escaping and keeps requests inspectable.
- [Why your @Atomic property wrapper doesn’t work for collection types](https://www.donnywals.com/why-your-atomic-property-wrapper-doesnt-work-for-collection-types) — Donny Wals · article catalogue
  **Published:** `2020-04-20T07:00:43+00:00`
  **NeKI brief:** Explains why an atomic property wrapper fails to provide safe collection mutation when read-modify-write operations interleave. Follow it when designing synchronization around value types and distinguishing accessor locking from compound-operation atomicity.
- [SwiftUI Previews: Validating views in different states - SwiftLee](https://www.avanderlee.com/swiftui/previews-different-states) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-04-14T07:00:00+00:00`
  **NeKI brief:** Uses SwiftUI previews to render loading, empty, populated, and error states with representative dependencies. State-focused previews reveal layout regressions before running the application.
- [Custom Operators in Swift with practical code examples - SwiftLee](https://www.avanderlee.com/swift/custom-operators-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-04-07T07:48:23+00:00`
  **NeKI brief:** Explains declaring custom prefix, postfix, and infix operators with precedence and associativity, then weighs readability against cleverness. Operators should express domain relations consistently.
- [Custom subscripts in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/custom-subscripts) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-03-31T09:22:14+00:00`
  **NeKI brief:** Shows custom subscripts exposing indexed or keyed access over domain types, including get/set behavior. The API can simplify models but should preserve predictable bounds and mutation.
- [NSFetchedResultsController extension to observe relationship changes](https://www.avanderlee.com/swift/nsfetchedresultscontroller-observe-relationship-changes) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-03-24T08:00:00+00:00`
  **NeKI brief:** Extends NSFetchedResultsController to react when related Core Data objects change, a gap in its normal object and section callbacks. Useful when list cells depend on relationship values that otherwise leave fetched results visually stale.
- [Getting Started With Combine](https://useyourloaf.com/blog/getting-started-with-combine) — Use Your Loaf · article catalogue
  **Published:** `2020-03-23T14:22:21+00:00`
  **NeKI brief:** Introduces Combine publishers, subscribers, and operators as a pipeline for asynchronous values. The model makes cancellation explicit through AnyCancellable, but ownership and scheduling still determine whether updates reach the UI safely.
- [Testing private methods and variables in Swift - SwiftLee](https://www.avanderlee.com/swift/testing-private-methods-variables) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-03-17T08:00:00+00:00`
  **NeKI brief:** Argues for testing private behavior through public outcomes, while presenting limited access techniques when a seam is unavoidable. This avoids freezing implementation details in tests.
- [Profiling and debugging your Combine code with Timelane](https://www.donnywals.com/profiling-and-debugging-your-combine-code-with-timelane) — Donny Wals · article catalogue
  **Published:** `2020-03-16T08:00:41+00:00`
  **NeKI brief:** Shows using Timeline to record and inspect Combine event streams, making ordering and subscription behavior visible. Follow it when a reactive pipeline produces unexpected timing, duplicate values, or missing completions.
- [How to mock Alamofire and URLSession requests in Swift](https://www.avanderlee.com/swift/mocking-alamofire-urlsession-requests) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-03-10T08:00:00+00:00`
  **NeKI brief:** Introduces protocol abstraction and URLProtocol interception for mocking Alamofire or URLSession responses. Tests exercise decoding and error paths deterministically without real network calls.
- [Creating a command line tool using the Swift Package Manager - SwiftLee](https://www.avanderlee.com/swift/command-line-tool-package-manager) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-03-03T08:00:00+00:00`
  **NeKI brief:** Creates a Swift Package Manager executable target, defines its manifest, and runs it from the command line. The workflow is a compact template for Swift developer utilities.
- [Authentication with signed requests in Alamofire 5 - SwiftLee](https://www.avanderlee.com/swift/authentication-alamofire-request-adapter) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-02-25T08:00:00+00:00`
  **NeKI brief:** Uses Alamofire's RequestAdapter to attach signed authentication data consistently, centralizing credential preparation and retry behavior. Endpoint code stays focused on payloads.
- [Using Promises and Futures in Combine – Donny Wals](https://www.donnywals.com/using-promises-and-futures-in-combine) — Donny Wals · article catalogue
  **Published:** `2020-02-10T08:30:35+00:00`
  **NeKI brief:** A Future adapts one asynchronous result into a Combine publisher, but its eager execution and single-output semantics differ from deferred or streaming publishers.
- [Refactoring a networking layer to use Combine – Donny Wals](https://www.donnywals.com/refactoring-a-networking-layer-to-use-combine) — Donny Wals · article catalogue
  **Published:** `2020-01-20T08:00:13+00:00`
  **NeKI brief:** A Combine networking layer expresses requests, decoding, errors, and cancellation as one pipeline, but scheduler and lifetime choices become part of the API contract.
- [SwiftUI: Loading Data Asynchronously · objc.io](https://www.objc.io/blog/2019/06/25/swiftui-data-loading) — objc.io · article catalogue
  **Published:** `2019-6-25`
  **NeKI brief:** Asynchronous SwiftUI loading separates a view's initial, loading, success, and failure states instead of mutating UI from a callback. The pattern makes cancellation and repeated loads visible, which is safer than an implicit one-shot side effect.
- [SwiftLee 2019 in review: Top Swift Development blog posts - SwiftLee](https://www.avanderlee.com/swift/swiftlee-2019-in-review-top-swift-development-blog-posts) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-31T08:00:00+00:00`
  **NeKI brief:** Summarizes SwiftLee's 2019 audience growth, weekly publishing milestone, and most-read Swift articles. Useful as a dated map of community interests and a historical route into older implementation discussions.
- [No space left on device: Testing low storage scenarios - SwiftLee](https://www.avanderlee.com/debugging/no-space-left-on-device) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-24T08:00:00+00:00`
  **NeKI brief:** Tests low-storage behavior by filling simulator or device capacity and observing app failures, cleanup, and recovery. The scenario exposes writable-space assumptions ordinary tests miss.
- [Fetching and displaying data from the network – Donny Wals](https://www.donnywals.com/fetching-and-displaying-data-from-the-network) — Donny Wals · article catalogue
  **Published:** `2019-12-20T08:00:52+00:00`
  **NeKI brief:** Fetching remote data for UI requires separating transport, decoding, loading state, and presentation so failures and retries do not become view-controller side effects.
- [4 Tips to make it easier to fix crashes and bugs - SwiftLee](https://www.avanderlee.com/workflow/fixing-crashes-bugs) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-17T08:00:00+00:00`
  **NeKI brief:** Recommends combining crash reports, reproducible context, diagnostics, and regression tests when fixing production issues. Useful as an evidence-first debugging workflow that turns vague reports into actionable code paths and prevents recurrence.
- [Sequencing tasks with DispatchGroup – Donny Wals](https://www.donnywals.com/sequencing-tasks-with-dispatchgroup) — Donny Wals · article catalogue
  **Published:** `2019-12-16T08:00:20+00:00`
  **NeKI brief:** DispatchGroup coordinates completion of several asynchronous tasks before a dependent step, but it does not itself provide cancellation, error aggregation, or ordering.
- [Advanced asynchronous operations by making use of generics - SwiftLee](https://www.avanderlee.com/swift/advanced-asynchronous-operations) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-10T08:00:00+00:00`
  **NeKI brief:** Builds reusable asynchronous operations with explicit state, cancellation, and completion handling instead of nesting callbacks. The patterns are useful when coordinating legacy Operation-based work with newer async/await entry points.
- [Effectively using static and class methods and properties – Donny Wals](https://www.donnywals.com/effectively-using-static-and-class-methods-and-properties) — Donny Wals · article catalogue
  **Published:** `2019-12-07T08:00:45+00:00`
  **NeKI brief:** static members belong to a type, while class members allow subclass overrides; selecting one expresses whether polymorphic customization is intended.
- [Asynchronous operations for writing concurrent solutions in Swift - SwiftLee](https://www.avanderlee.com/swift/asynchronous-operations) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-12-03T09:14:06+00:00`
  **NeKI brief:** Builds an asynchronous Operation by managing executing and finished KVO states around callback completion. Correct transitions let OperationQueue schedule dependencies and recognize completion.
- [Appropriately using DispatchQueue.main – Donny Wals](https://www.donnywals.com/appropriately-using-dispatchqueue-main) — Donny Wals · article catalogue
  **Published:** `2019-12-03T08:00:21+00:00`
  **NeKI brief:** DispatchQueue.main is for UI-bound work, while unnecessary hops can hide ownership mistakes and add ordering latency to an already main-thread caller.
- [Combine and SwiftUI views | Swift with Majid](https://swiftwithmajid.com/2019/11/27/combine-and-swiftui-views) — Swift with Majid · article catalogue
  **Published:** `2019-11-27T00:00:00+00:00`
  **NeKI brief:** Combine publishers feed SwiftUI view updates through observable state. The article is useful for understanding subscription lifetime and main-thread delivery when asynchronous values drive rendering.
- [Getting started with Operations and OperationQueues in Swift - SwiftLee](https://www.avanderlee.com/swift/operations) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-11-26T13:00:46+00:00`
  **NeKI brief:** Introduces Operation and OperationQueue for cancellable, dependency-aware units of work, contrasting them with raw GCD blocks. Examples show lifecycle hooks for composable tasks.
- [Concurrent vs Serial DispatchQueue: Concurrency in Swift explained](https://www.avanderlee.com/swift/concurrent-serial-dispatchqueue) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-11-12T08:00:04+00:00`
  **NeKI brief:** Compares serial and concurrent DispatchQueues, including barrier synchronization and targeting. The behavior explains ordering guarantees versus parallel throughput and why queues alone do not make state safe.
- [Dark Mode: Adding support to your app in Swift - SwiftLee](https://www.avanderlee.com/swift/dark-mode-support-ios) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-11-05T08:30:36+00:00`
  **NeKI brief:** Adds dark-mode support by auditing colors and images, using semantic system colors, and responding to trait changes. The workflow prevents hard-coded contrast failures.
- [Core Data and App extensions: Sharing a single database - SwiftLee](https://www.avanderlee.com/swift/core-data-app-extension-data-sharing) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-10-29T08:00:39+00:00`
  **NeKI brief:** Shares a Core Data store between an app and extensions through an app group, coordinating container setup and saves. Cross-process use requires concurrency and migration care.
- [Auto Layout in Swift: Writing constraints programmatically - SwiftLee](https://www.avanderlee.com/swift/auto-layout-programmatically) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-10-22T07:00:07+00:00`
  **NeKI brief:** Constructs Auto Layout constraints in code using anchors and activation, then explains ambiguity errors. Programmatic constraints stay reviewable when grouped around view relationships.
- [Getting started with unit testing your Swift code on iOS - part 2 – Donny Wals](https://www.donnywals.com/getting-started-with-unit-testing-on-ios-part-2) — Donny Wals · article catalogue
  **Published:** `2019-10-02T06:20:47+00:00`
  **NeKI brief:** Network-dependent unit tests inject controllable responses, allowing error and decoding paths to run deterministically without a live service.
- [Redux-like state container in SwiftUI. Container Views. | Swift with Majid](https://swiftwithmajid.com/2019/10/02/redux-like-state-container-in-swiftui-part3) — Swift with Majid · article catalogue
  **Published:** `2019-10-02T00:00:00+00:00`
  **NeKI brief:** The Redux-style container series connects feature views to scoped state and dispatched actions. Follow it to keep presentation components focused, while ensuring container boundaries do not obscure data dependencies.
- [Mastering the assistant editor in Xcode 11 - SwiftLee](https://www.avanderlee.com/xcode/xcode-assistant-editor) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-10-01T07:00:32+00:00`
  **NeKI brief:** Explains Xcode 11's Assistant Editor as a second context-aware source pane and shows how editor placement and navigation changed. Useful for restoring a predictable two-editor workflow after migrating from earlier Xcode behavior.
- [5 Xcode breakpoints tips you might not yet know - SwiftLee](https://www.avanderlee.com/debugging/xcode-breakpoints-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-09-24T19:12:44+00:00`
  **NeKI brief:** Shows conditional, symbolic, exception, and action breakpoints plus logging and auto-continue behavior. These options capture state without repeatedly editing source.
- [Rich notifications on iOS explained in Swift - SwiftLee](https://www.avanderlee.com/swift/rich-notifications) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-09-17T07:00:56+00:00`
  **NeKI brief:** Builds rich notifications with attachments, custom actions, categories, and a notification service extension. The extension can transform content before delivery within time and resource limits.
- [Struct vs classes in Swift: The differences explained - SwiftLee](https://www.avanderlee.com/swift/struct-class-differences) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-27T07:00:16+00:00`
  **NeKI brief:** Compares value semantics, reference identity, inheritance, and copy-on-write behavior between structs and classes. The guidance connects ownership and mutation requirements to API design.
- [Xcode Instruments usage to improve app performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-20T07:00:46+00:00`
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [22 short tests of combine – Part 3: Asynchrony | Cocoa with Love](https://www.cocoawithlove.com/blog/twenty-two-short-tests-of-combine-part-3.html) — Cocoa with Love · article catalogue
  **Published:** `2019-08-18`
  **NeKI brief:** Uses focused experiments to explain Combine asynchrony, including scheduling and delivery timing. The tests are valuable when diagnosing race-prone pipelines or checking whether an operator chain preserves the execution context an app expects.
- [Error handling in Combine explained with code examples - SwiftLee](https://www.avanderlee.com/swift/combine-error-handling) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-13T07:00:42+00:00`
  **NeKI brief:** Explains Combine's Failure type, mapError, catch, retry, and replaceError operators. Each choice determines whether a stream terminates, retries work, or recovers with fallback data.
- [Array vs Set: Fundamentals in Swift explained - SwiftLee](https://www.avanderlee.com/swift/array-vs-set-differences-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-06T07:00:41+00:00`
  **NeKI brief:** Contrasts Array's ordered duplicate-preserving storage with Set's uniqueness and hash-based membership, including performance implications. Selection should follow access and identity requirements.
- [Xcode refactoring options explained with examples - SwiftLee](https://www.avanderlee.com/swift/xcode-refactoring) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-30T08:00:12+00:00`
  **NeKI brief:** Surveys Xcode refactoring commands for renaming symbols, extracting methods, and restructuring Swift code while preserving references. Tool-assisted edits reduce mechanical mistakes.
- [Unused images and resources clean up in Xcode - SwiftLee](https://www.avanderlee.com/optimization/unused-images-clean-up) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-23T07:00:01+00:00`
  **NeKI brief:** Identifies unused image assets through build outputs and asset-catalog inspection, then removes candidates safely. Cleanup reduces bundle size while requiring checks for runtime-generated names.
- [UIKeyCommand how-to add keyboard shortcuts & speed up your workflow](https://www.avanderlee.com/swift/uikeycommand-keyboard-shortcuts) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-16T08:46:22+00:00`
  **NeKI brief:** Adds UIKeyCommand entries by overriding UIResponder.keyCommands, then routes shortcuts through responders such as tab bars and collection views. Useful for testing hardware-keyboard workflows in the Simulator and designing discoverable iPad commands.
- [Combine debugging using operators in Swift - SwiftLee](https://www.avanderlee.com/debugging/combine-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-09T07:00:42+00:00`
  **NeKI brief:** Debugs Combine pipelines with handleEvents, print-style tracing, breakpointOnError, and conditional breakpoints. The operator-based workflow exposes subscription and completion timing without deciphering a long asynchronous stack trace.
- [Creating a custom Combine Publisher to extend UIKit - SwiftLee](https://www.avanderlee.com/swift/custom-combine-publisher) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-02T07:00:25+00:00`
  **NeKI brief:** Builds a custom Combine Subscription and Publisher to turn UIControl events into a cancellable stream. Useful when UIKit lacks a native publisher, while making demand and cancellation responsibilities explicit.
- [Using Xcode Previews with existing UIKit views without using SwiftUI - SwiftLee](https://www.avanderlee.com/xcode/xcode-previews) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-06-18T07:00:26+00:00`
  **NeKI brief:** Uses Xcode 11 previews for existing UIView and UIViewController types through lightweight PreviewProvider wrappers, so UIKit screens can iterate in the canvas without a SwiftUI rewrite. Useful for incremental UI modernization.
- [Dynamic Member Lookup combined with key paths in Swift](https://www.avanderlee.com/swift/dynamic-member-lookup) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-06-11T18:48:03+00:00`
  **NeKI brief:** Combines @dynamicMemberLookup with key paths to forward member access through a wrapper while retaining typed paths. Useful for proxy or JSON-style APIs, but the indirection trade-off should be weighed against ordinary properties.
- [Using NSBatchDeleteRequest to delete batches in Core Data - SwiftLee](https://www.avanderlee.com/swift/nsbatchdeleterequest-core-data) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-05-21T07:00:06+00:00`
  **NeKI brief:** Uses NSBatchDeleteRequest to remove records directly at the persistent-store SQL layer, then addresses context-merging pitfalls. Useful for large purges where per-object deletion is slow, provided in-memory contexts are refreshed correctly.
- [Weak self and unowned self explained in Swift - SwiftLee](https://www.avanderlee.com/swift/weak-self) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-05-14T07:00:33+00:00`
  **NeKI brief:** Contrasts weak and unowned captures under ARC, tying each choice to whether the referenced object may disappear. The examples also explain why value types do not need these capture modifiers and where retain cycles arise.
- [Typealias usage in Swift - SwiftLee](https://www.avanderlee.com/swift/typealias-usage-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-04-30T07:00:45+00:00`
  **NeKI brief:** Shows typealias for readable domain names and generic aliases, while clarifying that an alias does not create a new type. Useful for API readability without expecting additional compile-time type separation.
- [Optional, throws, Result, async/await - NSHipster](https://nshipster.com/optional-throws-result-async-await) — NSHipster · article catalogue
  **Published:** `2019-04-29T00:00:00-07:00`
  **NeKI brief:** Compares Optional, throws, Result, and async/await as different failure and control-flow representations. Follow it when choosing an API contract that communicates recoverability, sequencing, and error ownership clearly.
- [CoreGraphics Geometry Primitives - NSHipster](https://nshipster.com/cggeometry) — NSHipster · article catalogue
  **Published:** `2019-04-22T00:00:00-07:00`
  **NeKI brief:** Core Graphics geometry types make coordinate-space conversion and rectangle arithmetic explicit, reducing ad-hoc tuple math. The article is useful when choosing value semantics for points, sizes, transforms, and intersection logic in rendering code.
- [Asynchronous completion handlers with Result type | Swift with Majid](https://swiftwithmajid.com/2019/04/17/asynchronous-completion-handlers-with-result-type) — Swift with Majid · article catalogue
  **Published:** `2019-04-17T00:00:00+00:00`
  **NeKI brief:** Result makes asynchronous completion success and failure explicit in one value. Follow it when bridging legacy callbacks, ensuring every branch completes once before migrating the API to async/await.
- [Developer productivity boost with Google Search Tips & Tricks - SwiftLee](https://www.avanderlee.com/optimization/developer-productivity-boost-with-google-search-tips-tricks) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-04-16T07:00:03+00:00`
  **NeKI brief:** Presents focused Google queries—wildcards, domain filters, and ‘solved’ qualifiers—to narrow programming research quickly. Useful as a practical debugging and documentation-search workflow rather than a code technique.
- [@unknown default usage with enums in Swift - SwiftLee](https://www.avanderlee.com/swift/unknown-default-enums-in-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-04-09T11:29:34+00:00`
  **NeKI brief:** Explains @unknown default as a future-proof switch branch that still warns when a known enum case is added. Useful for SDK-facing enums where exhaustive handling must evolve without silently swallowing new cases.
- [How to refactor massive view controllers – Hacking with Swift](https://www.hackingwithswift.com/articles/159/how-to-refactor-massive-view-controllers) — Hacking with Swift articles · article catalogue
  **Published:** `2019-04-07T14:01:18+00:00`
  **NeKI brief:** Extracting view-controller responsibilities into model, view, and coordinator collaborators reduces change coupling, but each new boundary needs a clear ownership contract.
- [Swift 5.0: How to migrate your project and frameworks - SwiftLee](https://www.avanderlee.com/swift/updating-swift-5) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-04-02T07:00:10+00:00`
  **NeKI brief:** Outlines a Swift 5 migration pass covering the migration assistant, dependencies, CI images, Result adoption, and ABI-stability implications. Useful for planning project-wide upgrade work beyond merely changing the compiler version.
- [How to refactor your app to add unit tests – Hacking with Swift](https://www.hackingwithswift.com/articles/94/how-to-refactor-your-app-to-add-unit-tests) — Hacking with Swift articles · article catalogue
  **Published:** `2019-03-29T23:50:01+00:00`
  **NeKI brief:** Refactors application code toward unit-testable seams. Use it when dependencies, global access, or large controllers prevent isolated tests and changes must proceed incrementally.
- [WWDC First timer tips: How to get the most out of it - SwiftLee](https://www.avanderlee.com/wwdc/wwdc-first-timer-tips-after-visiting) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-03-25T18:06:15+00:00`
  **NeKI brief:** Offers a first-time WWDC workflow covering session planning, labs, meetups, and conference logistics. Useful for turning a large event into actionable learning and networking time rather than relying on the keynote alone.
- [Blog about Swift: Tips and ideas to start your own - SwiftLee](https://www.avanderlee.com/swift/blog-about-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-03-19T07:30:15+00:00`
  **NeKI brief:** Reflects on starting and sustaining a Swift blog, from choosing a narrow audience to publishing consistently and measuring reach. Useful for developers evaluating technical writing as a knowledge-sharing or career practice.
- [Unused localized strings clean up from a Strings file - SwiftLee](https://www.avanderlee.com/xcode/unused-localized-strings) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-03-12T10:59:21+00:00`
  **NeKI brief:** Describes scanning localization files for keys no longer referenced by source and removing confirmed leftovers. Useful for keeping growing Strings resources maintainable, while recognizing that dynamic lookup needs manual review.
- [Navigation with Flow Controllers | Swift with Majid](https://swiftwithmajid.com/2019/02/20/navigation-with-flow-controllers) — Swift with Majid · article catalogue
  **Published:** `2019-02-20T00:00:00+00:00`
  **NeKI brief:** Flow controllers centralize navigation decisions outside individual screens. The pattern is useful for multi-step journeys, provided flow ownership and dismissal routes remain explicit rather than becoming a second global router.
- [Required keyword usage in Swift classes and structs - SwiftLee](https://www.avanderlee.com/swift/required-keyword) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-02-19T08:00:38+00:00`
  **NeKI brief:** Clarifies that required marks an initializer every subclass must implement; it does not make that initializer the only construction path. Useful when designing class hierarchies and avoiding incorrect assumptions about initializer inheritance.
- [Speeding up development: a collection of tips - SwiftLee](https://www.avanderlee.com/optimization/speeding-up-development-a-collection-of-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-02-12T08:00:02+00:00`
  **NeKI brief:** Groups productivity practices around focus, automation, learning, and mastery of development tools. Useful as a workflow checklist for reducing context switching and repetitive work, not as a framework-specific optimization guide.
- [Danger plugins to speed up code reviews - SwiftLee](https://www.avanderlee.com/optimization/danger-plugins) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-02-05T08:00:25+00:00`
  **NeKI brief:** Introduces Danger as a pull-request automation layer and shows plugins that flag reviewable issues such as missing documentation or unsafe captures. Useful for moving repeatable review comments into CI while keeping human design review intact.
- [Alamofire vs URLSession: a comparison for networking in Swift - SwiftLee](https://www.avanderlee.com/swift/alamofire-vs-urlsession) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-01-29T14:22:55+00:00`
  **NeKI brief:** Compares Foundation URLSession with Alamofire across API ergonomics, dependency cost, and built-in request features. Useful for making a networking choice based on project needs instead of assuming an external abstraction is automatically better.
- [How to use for loop, for each, while, and repeat in Swift (in-depth)](https://www.avanderlee.com/swift/loops-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-01-22T07:25:22+00:00`
  **NeKI brief:** Contrasts for-in, forEach, while, repeat-while, and where clauses, including their control-flow differences. Useful for selecting iteration syntax deliberately when early exit, guaranteed execution, or readability matters.
- [Refactoring With Protocols](https://useyourloaf.com/blog/refactoring-with-protocols) — Use Your Loaf · article catalogue
  **Published:** `2019-01-21T13:58:36+00:00`
  **NeKI brief:** Uses protocols to isolate behavior and reduce concrete-type coupling during refactoring. Introduce a protocol at a stable boundary; broad protocolization can otherwise add indirection without improving substitution.
- [QR Code generation with a custom logo and color using Swift - SwiftLee](https://www.avanderlee.com/swift/qr-code-generation-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-01-02T14:18:03+00:00`
  **NeKI brief:** Generates QR images with Core Image, adjusts foreground color, and composites a custom logo while preserving scannability. Useful for implementing branded codes and validating output in a small playground before integrating it into an app.
- [Swift Tip: Refactoring with Deprecations · objc.io](https://www.objc.io/blog/2018/06/26/refactoring-with-deprecations) — objc.io · article catalogue
  **Published:** `2018-6-26`
  **NeKI brief:** Deprecation attributes let an API migration guide callers toward replacements while preserving a transition period. Use clear messages and forwarding implementations, removing the old path only after downstream adoption is measurable.
- [Cheat sheet examples for Xcode and Swift development - SwiftLee](https://www.avanderlee.com/workflow/cheat-sheet-xcode-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-12-26T14:24:57+00:00`
  **NeKI brief:** Collects compact references for assert/precondition/fatalError, Xcode shortcuts, and Git commands. Useful as a desk-side lookup for daily development decisions, especially distinguishing recoverable checks from deliberate process termination.
- [SwiftLee 2018 in review: Top Swift Development blog posts](https://www.avanderlee.com/swift/swiftlee-2018-in-review-top-swift-development-blog-posts) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-12-18T07:16:51+00:00`
  **NeKI brief:** Reviews SwiftLee’s 2018 readership and highlights the year’s most-read Swift development articles. Useful as a curated route into older topics, with the caveat that APIs and recommendations may reflect that release era.
- [Implementing Siri support using NSUserActivity, intents and shortcuts - SwiftLee](https://www.avanderlee.com/swift/siri-support-nsuseractivity) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-12-04T07:59:50+00:00`
  **NeKI brief:** Implements Siri entry points with NSUserActivity, shortcut donation, and handling an incoming activity, avoiding the heavier Intents extension for a simple deep-link flow. Useful for exposing app navigation and actions to Siri predictions.
- [Speeding up with Xcode Behaviors - SwiftLee](https://www.avanderlee.com/xcode/xcode-behaviours-optimized) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-11-27T14:10:31+00:00`
  **NeKI brief:** Configures Xcode Behaviors to open issue or test navigators on failures and start debugging in a focused tab. Useful for shortening the feedback loop after builds, tests, or breakpoints without adding project code.
- [Swift Tip: An Example Refactoring · objc.io](https://www.objc.io/blog/2018/10/18/an-example-refactoring) — objc.io · article catalogue
  **Published:** `2018-10-18`
  **NeKI brief:** A small refactoring example demonstrates changing structure while preserving observable behavior. Use incremental tests and compiler guidance to make each step safe, resisting broad rewrites that combine unrelated design decisions.
- [Shortcuts essentials in Xcode to speed up your workflow - SwiftLee](https://www.avanderlee.com/workflow/essential-shortcuts-xcode-workflow) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-16T11:04:28+00:00`
  **NeKI brief:** Demonstrates Xcode shortcuts for running without rebuilding, jumping to definitions, opening document items, and using the assistant editor. Useful for reducing mouse-driven navigation and preserving coding flow during everyday maintenance.
- [Swift Tip: Refactoring to Associated Values · objc.io](https://www.objc.io/blog/2018/10/11/refactoring-to-associated-values) — objc.io · article catalogue
  **Published:** `2018-10-11`
  **NeKI brief:** Associated enum values can replace parallel fields and invalid case combinations with one typed state model. Use the refactor when each case has distinct required data, preserving exhaustive handling at all consumers.
- [Measure the performance of code in Swift - SwiftLee](https://www.avanderlee.com/optimization/measure-performance-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-09T06:44:53+00:00`
  **NeKI brief:** Measures Swift code with repeatable test input, runs the benchmark from the terminal, and compares observed timings before optimizing. Useful for replacing intuition with a small reproducible performance experiment.
- [Performance, functional programming and collections in Swift - SwiftLee](https://www.avanderlee.com/swift/performance-collections) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-02T12:38:26+00:00`
  **NeKI brief:** Shows collection-level choices such as contains over first(where:), isEmpty over count checks, and specialized min/max or allSatisfy operations. Useful for clearer intent and avoiding unnecessary traversal in hot paths.
- [SwiftLint valuable opt-in rules to improve your code - SwiftLee](https://www.avanderlee.com/optimization/swiftlint-optin-rules) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-09-25T11:00:03+00:00`
  **NeKI brief:** Reviews SwiftLint opt-in rules including empty_count, first_where, modifier_order, prohibited_interface_builder, and unused_private_declaration. Useful for selectively enforcing conventions that catch maintainability issues without enabling every rule globally.
- [Updating to Swift 4.2 with Xcode 10 using related sources - SwiftLee](https://www.avanderlee.com/swift/updating-swift-4-2) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-09-17T20:32:29+00:00`
  **NeKI brief:** Summarizes Swift 4.2 migration conveniences such as self in closures, #warning replacing TODO markers, enum case iteration, and random-value APIs. Useful when modernizing older code alongside Xcode 10’s migration guidance.
- [Command-click on code options and possibilities in Xcode - SwiftLee](https://www.avanderlee.com/xcode/command-click-code-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-09-10T20:13:04+00:00`
  **NeKI brief:** Explains Xcode’s Command-click menu for callers, rename-in-scope, extraction, and navigation, plus how to restore definition-jump behavior. Useful for discovering refactoring actions without leaving the editor.
- [CompactMap vs flatMap: The differences explained - SwiftLee](https://www.avanderlee.com/swift/compactmap-flatmap-differences-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-08-28T07:03:08+00:00`
  **NeKI brief:** Distinguishes compactMap’s nil-filtering transformation from flatMap’s flattening of nested sequences, with examples of when each expresses intent. Useful for avoiding accidental data loss or the wrong collection shape in pipelines.
- [Effective development by improving the daily routine as a developer](https://www.avanderlee.com/workflow/effective-development) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-08-21T11:28:40+00:00`
  **NeKI brief:** Connects developer productivity to a repeatable daily routine: clear goals, fewer notifications, scheduled meetings, and protected focus. Useful as a lightweight process experiment for reducing interruptions and increasing consistency.
- [Compiler Diagnostic Directives using a hashtag in Swift - SwiftLee](https://www.avanderlee.com/swift/compiler-diagnostic-directives) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-08-14T06:49:15+00:00`
  **NeKI brief:** Catalogues Swift compiler diagnostic directives such as #warning, #error, and availability-related checks, with examples of using them to enforce migration or configuration requirements. It is a practical reference for making build failures intentional.
- [Where usage in Swift - SwiftLee](https://www.avanderlee.com/swift/where-using-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-08-07T07:15:42+00:00`
  **NeKI brief:** Catalogues where clauses in switches, loops, protocol extensions, initializers, and collection predicates. Useful for expressing filtering conditions close to the control-flow construct instead of adding nested if statements.
- [Debugging breakpoints as a replacement for prints - SwiftLee](https://www.avanderlee.com/debugging/debugging-breakpoints) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-07-31T12:00:53+00:00`
  **NeKI brief:** Uses reusable Xcode breakpoints, conditions, and actions as a cleaner alternative to temporary print statements. Useful for inspecting state repeatedly while keeping diagnostic code out of production sources.
- [Typed notifications using custom extensions - SwiftLee](https://www.avanderlee.com/swift/typed-notifications-using-extensions) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-07-24T06:58:46+00:00`
  **NeKI brief:** Wraps NotificationCenter notifications in typed representers so names and userInfo payloads become discoverable Swift APIs. Useful for reducing stringly typed casts while preserving access to system and app lifecycle events.
- [Core Data Debugging in Xcode using launch arguments - SwiftLee](https://www.avanderlee.com/debugging/core-data-debugging-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-07-03T10:00:11+00:00`
  **NeKI brief:** Uses launch arguments and Xcode diagnostics to inspect Core Data SQL, query performance, thread-safety violations, and migration behavior. Useful for turning opaque persistence bugs into observable store-level evidence.
- [Using Xcode custom file templates with GIT - SwiftLee](https://www.avanderlee.com/workflow/xcode-custom-file-templates-git) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-26T14:00:45+00:00`
  **NeKI brief:** Stores user-defined Xcode file templates in a Git repository and shares them across a team. Useful for standardizing repetitive file structure while keeping template evolution reviewable and recoverable.
- [Useful less known Xcode tips to improve your workflow - SwiftLee](https://www.avanderlee.com/workflow/useful-xcode-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-19T07:00:42+00:00`
  **NeKI brief:** Collects lesser-known Xcode actions such as Edit All in Scope, custom search scopes, and filtered test or issue views. Useful for making navigation and failure triage faster without changing project configuration.
- [App Store Optimization for your App Store Page - SwiftLee](https://www.avanderlee.com/optimization/app-store-optimization) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-12T09:00:42+00:00`
  **NeKI brief:** Breaks App Store Optimization into title, subtitle, promotional text, assets, keywords, ratings, and Search Ads feedback. Useful for treating store discoverability as an iterative product surface rather than a one-time metadata task.
- [Enabling newly added opt-in features in Xcode 10 - SwiftLee](https://www.avanderlee.com/xcode/optin-features-xcode-10) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-05T20:04:39+00:00`
  **NeKI brief:** Shows Xcode 10 settings worth opting into, including code folding, incremental builds, optimization levels, faster testing, and #warning markers. Useful for tuning the development environment while understanding which changes affect build or test behavior.
- [Printing data requests using a custom URLProtocol - SwiftLee](https://www.avanderlee.com/swift/printing-data-requests) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-05-29T19:09:02+00:00`
  **NeKI brief:** Implements a custom URLProtocol that intercepts requests and prints their details, then scopes activation so it can be enabled for debugging. Useful for inspecting networking without embedding logging in every request call site.
- [Controlling Progress children by adding remove - SwiftLee](https://www.avanderlee.com/swift/controlling-progress-children) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-05-24T09:00:26+00:00`
  **NeKI brief:** Extends Progress to remove child progress entries and recompute completion, addressing a gap in the default add-only API. Useful for dynamic workflows where tasks can be cancelled or replaced after registration.
- [Share Extension UI Tests written in Swift - SwiftLee](https://www.avanderlee.com/swift/ui-test-share-extension) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-05-18T11:38:41+00:00`
  **NeKI brief:** Builds an XCTest UI flow that opens a share extension and verifies its interaction steps. Useful for covering extension-specific presentation and handoff behavior that ordinary app-target UI tests cannot exercise.
- [Fixing crashes with Firebase Crashlytics - SwiftLee](https://www.avanderlee.com/workflow/firebase-crashlytics-breadcrumbs) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-05-08T20:26:56+00:00`
  **NeKI brief:** Triages a real Crashlytics crash by examining dashboard context, drilling into the failing code path, and reproducing the triggering state. Useful as a concrete crash-investigation workflow rather than a generic logging overview.
- [Case Study: Algebraic Data Types](https://www.pointfree.co/blog/posts/2-case-study-algebraic-data-types) — Point-Free · article catalogue
  **Published:** `2018-04-23T04:01:02Z`
  **NeKI brief:** Algebraic data types model product and sum domains explicitly, making impossible states harder to represent. The case study connects those types to exhaustive logic and maintainable feature state.
- [Update to Swift 4.1 with Xcode 9.3 using related sources](https://www.avanderlee.com/swift/update-to-swift-4-1) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-03-30T09:58:40+00:00`
  **NeKI brief:** Provides a historical migration checklist for Swift 4.1 and Xcode 9.3, including related release resources. Keep it for migration-history context only; modern projects need current Swift migration documentation.
- [Working with Asynchronous Objective-C APIs in Swift – Ole Begemann](https://oleb.net/blog/2017/01/result-init-helper) — Ole Begemann · article catalogue
  **Published:** `2017-01-19T16:43:06Z`
  **NeKI brief:** Bridging asynchronous Objective-C completion handlers into Swift benefits from a Result initializer that centralizes success and error mapping. The helper reduces repeated callback plumbing while preserving explicit failure ownership.
- [What is reactive programming and why should I use it? | Cocoa with Love](https://www.cocoawithlove.com/blog/reactive-programming-what-and-why.html) — Cocoa with Love · article catalogue
  **Published:** `2016-11-28`
  **NeKI brief:** Motivates reactive programming through recurring application problems such as unsafe callbacks, verbosity, and difficult refactoring. Use it as conceptual context before choosing a concrete publisher or async-sequence implementation.
- [CwlSignal, a library for reactive programming | Cocoa with Love](https://www.cocoawithlove.com/blog/cwlsignal.html) — Cocoa with Love · article catalogue
  **Published:** `2016-11-28`
  **NeKI brief:** Presents CwlSignal as a thread-safe reactive programming library with explicit signal composition. Follow it to compare lightweight event propagation and cancellation semantics with Combine or callback-based application code.
- [Completion Handlers as an Alternative to Delegation](https://useyourloaf.com/blog/completion-handlers-as-an-alternative-to-delegation) — Use Your Loaf · article catalogue
  **Published:** `2016-11-07T12:10:14+00:00`
  **NeKI brief:** Uses completion closures for one-shot callback results where a delegate protocol would add persistent relationship overhead. Closures simplify local flows, but repeated events and lifecycle ownership still favor delegates.
- [Specifying function execution contexts | Cocoa with Love](https://www.cocoawithlove.com/blog/specifying-execution-contexts.html) — Cocoa with Love · article catalogue
  **Published:** `2016-10-14`
  **NeKI brief:** Execution context is a contract negotiated between caller and callee rather than a single queue choice; documenting both sides prevents accidental latency or thread-safety regressions.
- [Design patterns for safe timer usage | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/07/30/timer-problems.html) — Cocoa with Love · article catalogue
  **Published:** `2016-07-30`
  **NeKI brief:** Timer ownership, run-loop modes, and invalidation are treated as design constraints, preventing retain cycles and missed firings that appear when scheduling is hidden in view code.
- [How to get iOS reviews with 4+ stars for your app - SwiftLee](https://www.avanderlee.com/optimization/buienradar-featured-reviews) — Antoine van der Lee articles · article catalogue
  **Published:** `2016-06-08T19:23:46+00:00`
  **NeKI brief:** Describes a Buienradar ratings campaign that selected an in-app moment and used Swrve targeting to request reviews from engaged users. Useful for understanding timing and segmentation trade-offs behind higher-quality App Store feedback.
- [Mutexes and closure capture in Swift | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/06/02/threads-and-mutexes.html) — Cocoa with Love · article catalogue
  **Published:** `2016-06-02`
  **NeKI brief:** Closure capture and mutex scope determine whether shared Swift state is actually protected; locking too broadly avoids races but can create reentrancy and latency hazards.
- [A Swift Refactor | Swiftjective-C](https://swiftjectivec.com/A-Swift-Refactor) — Swiftjective-C · article catalogue
  **Published:** `2016-03-26T00:00:00-05:00`
  **NeKI brief:** Refactor Swift by extracting cohesive responsibilities and simplifying control flow before changing behavior. Smaller seams make ownership and tests explicit, while preserving stable call sites limits the blast radius of structural change.
- [Optional protocol methods in Swift - SwiftLee](https://www.avanderlee.com/swift/optional-protocol-methods) — Antoine van der Lee articles · article catalogue
  **Published:** `2016-03-18T16:08:16+00:00`
  **NeKI brief:** Explains the pre-protocol-extension workaround for optional Swift requirements and contrasts it with @objc optional methods. Useful when designing protocol APIs that need default behavior without imposing Objective-C runtime constraints.
- [Lazy Properties in Structs – Ole Begemann](https://oleb.net/blog/2015/12/lazy-properties-in-structs-swift) — Ole Begemann · article catalogue
  **Published:** `2015-12-17T19:01:00Z`
  **NeKI brief:** Lazy properties in value types expose a tension between deferred work and mutation: reading the property can require a mutable instance. The detail matters when designing cache-like behavior in structs.
- [Wrapping your callbacks in Promises – Donny Wals](https://www.donnywals.com/wrapping-your-callbacks-in-promises) — Donny Wals · article catalogue
  **Published:** `2015-11-02T17:46:50+00:00`
  **NeKI brief:** Wrapping callbacks in promises linearizes one-shot asynchronous results, but every success, failure, and cancellation path must settle the promise exactly once.
- [Unwind segues as an alternative to delegation](https://useyourloaf.com/blog/unwind-segues-as-an-alternative-to-delegation) — Use Your Loaf · article catalogue
  **Published:** `2015-11-01T16:00:00+00:00`
  **NeKI brief:** Uses unwind segues to return through storyboard navigation without a custom delegate channel. The technique preserves navigation structure, but implicit targets can be harder to trace than explicit callbacks.
- [cellForRowAtIndexPath in Four Lines](https://useyourloaf.com/blog/cellforrowatindexpath-in-four-lines) — Use Your Loaf · article catalogue
  **Published:** `2015-10-26T12:59:18+00:00`
  **NeKI brief:** Demonstrates reducing table-cell configuration boilerplate through focused helpers or data modeling. Concision should not hide reuse identifiers, registration, or the cell's state-reset responsibilities.
- [Step up your async game with PromiseKit – Donny Wals](https://www.donnywals.com/step-up-your-async-game-with-promisekit) — Donny Wals · article catalogue
  **Published:** `2015-09-03T18:03:00+00:00`
  **NeKI brief:** Promise chains compose dependent asynchronous operations with centralized error flow, but ownership and cancellation policies remain outside the syntax itself.
- [Refactoring with Storyboard References](https://useyourloaf.com/blog/refactoring-with-storyboard-references) — Use Your Loaf · article catalogue
  **Published:** `2015-07-20T21:40:10+01:00`
  **NeKI brief:** Uses storyboard references to split a large storyboard into feature-sized files while retaining segue navigation. References reduce merge conflicts, but identifiers and cross-storyboard routes need clear ownership.
- [Quality of Service | Swiftjective-C](https://swiftjectivec.com/Quality-of-Service) — Swiftjective-C · article catalogue
  **Published:** `2015-07-11T00:00:00-05:00`
  **NeKI brief:** Quality-of-service communicates urgency to the scheduler; assign it from user-visible latency and workload importance, then keep dependent work consistent so background tasks do not accidentally delay interactive results.
- [WWDC First timers tips collection top 10 - SwiftLee](https://www.avanderlee.com/wwdc/wwdc-first-timers-tips-collection-top-10) — Antoine van der Lee articles · article catalogue
  **Published:** `2015-06-03T17:56:29+00:00`
  **NeKI brief:** Collects practical first-time WWDC advice on planning sessions, meeting developers, and balancing talks with the wider event. Useful for preparing an efficient conference itinerary when the schedule is larger than one attendee can cover.
- [XCPlayground - NSHipster](https://nshipster.com/xcplayground) — NSHipster · article catalogue
  **Published:** `2015-05-11T00:00:00-07:00`
  **NeKI brief:** XCPlayground supports interactive exploration of Swift code and visual results. Use it to isolate a language or framework experiment, keeping production behavior covered by normal tests rather than relying on playground state.
- [The start of a new blog - SwiftLee](https://www.avanderlee.com/swift/the-start-of-a-new-blog) — Antoine van der Lee articles · article catalogue
  **Published:** `2015-05-02T12:52:51+00:00`
  **NeKI brief:** Describes the motivation and scope behind starting a Swift development blog, including choosing a technical audience and publishing consistently. Useful as historical context for the author’s later writing and as a reflection on developer knowledge sharing.
- [Death by papercut (why small optimizations matter) – Donny Wals](https://www.donnywals.com/death-by-papercut-why-small-optimizations-matter) — Donny Wals · article catalogue
  **Published:** `2015-03-21T22:02:59+00:00`
  **NeKI brief:** Small inefficiencies compound in hot paths and repeated user flows, so profiling-guided micro-optimizations can matter when they target measured aggregate cost.
- [Xcode 6 Objective-C Modernization](https://useyourloaf.com/blog/xcode-6-objective-c-modernization) — Use Your Loaf · article catalogue
  **Published:** `2014-08-19T15:53:20+01:00`
  **NeKI brief:** Reviews Xcode modernization assistance for Objective-C syntax and API updates. Automated rewrites accelerate migration, but compiler-clean code still needs behavioral review and targeted tests.
- [NSOperation - NSHipster](https://nshipster.com/nsoperation) — NSHipster · article catalogue
  **Published:** `2014-07-14T00:00:00-07:00`
  **NeKI brief:** Operation models a cancellable unit of work with dependencies and execution state. Use it when scheduling needs more structure than a queue closure, implementing KVO-compliant state transitions correctly for asynchronous subclasses.
- [Core Data Concurrency Debugging – Ole Begemann](https://oleb.net/blog/2014/06/core-data-concurrency-debugging) — Ole Begemann · article catalogue
  **Published:** `2014-06-11T21:22:00Z`
  **NeKI brief:** Enables Core Data's concurrency debugging to expose managed-object-context access on the wrong queue, turning a corruption-prone threading mistake into a diagnosable runtime failure during development.
- [How Dropbox Uses C++ for Cross-Platform iOS and Android Development – Ole Begemann](https://oleb.net/blog/2014/05/how-dropbox-uses-cplusplus-cross-platform-development) — Ole Begemann · article catalogue
  **Published:** `2014-05-23T20:17:00Z`
  **NeKI brief:** Analyzes Dropbox's former C++ shared-core strategy for iOS and Android, including the integration costs that later led it back to native languages and SDKs.
- [Method Swizzling - NSHipster](https://nshipster.com/method-swizzling) — NSHipster · article catalogue
  **Published:** `2014-02-17T00:00:00-08:00`
  **NeKI brief:** Method swizzling replaces Objective-C method implementations at runtime and can alter framework behavior globally. Use it only as a tightly tested last resort, accounting for inheritance, thread safety and future OS changes.
- [Parallelize Your for Loops With GCD – Ole Begemann](https://oleb.net/blog/2013/07/parallelize-for-loops-gcd-dispatch_apply) — Ole Begemann · article catalogue
  **Published:** `2013-07-17T13:50:00Z`
  **NeKI brief:** Compares concurrent Foundation enumeration with dispatch_apply for parallel collection work, emphasizing that speed gains require independent iterations, controlled shared state, and measured scheduling overhead.
- [Search Kit - NSHipster](https://nshipster.com/search-kit) — NSHipster · article catalogue
  **Published:** `2013-03-25T00:00:00-07:00`
  **NeKI brief:** Search Kit is a legacy macOS text-indexing API for local search. Use it as maintenance context only, evaluating supported modern indexing or Core Spotlight APIs for new searchable content.
- [Using Xcode 4 Refactor to rename a class](https://useyourloaf.com/blog/using-xcode-4-refactor-to-rename-a-class) — Use Your Loaf · article catalogue
  **Published:** `2011-06-27T18:45:00+00:00`
  **NeKI brief:** Uses IDE refactoring to rename a class across source references rather than manual search-and-replace. Review generated diffs because string identifiers, storyboards, and external integrations may not update safely.
- [Using heapshots to find abandoned memory](https://useyourloaf.com/blog/using-heapshots-to-find-abandoned-memory) — Use Your Loaf · article catalogue
  **Published:** `2011-03-08T22:23:00+00:00`
  **NeKI brief:** Uses heapshot comparisons to find objects that remain allocated after a workflow finishes. The snapshots identify suspects, while ownership code and allocation backtraces confirm whether a leak exists.
- [Updating for the iPhone 4 retinal display](https://useyourloaf.com/blog/updating-for-the-iphone-4-retinal-display) — Use Your Loaf · article catalogue
  **Published:** `2010-06-29T20:08:00+00:00`
  **NeKI brief:** iPhone 4 preserves point-based layout dimensions while doubling pixel scale, so geometry should use points and image assets need appropriate high-resolution variants. Hard-coding pixel coordinates breaks the abstraction that lets UIKit render across screen densities.
- [Avoiding deadlocks and latency in libdispatch | Cocoa with Love](https://www.cocoawithlove.com/2010/06/avoiding-deadlocks-and-latency-in.html) — Cocoa with Love · article catalogue
  **Published:** `2010-06-02`
  **NeKI brief:** libdispatch deadlocks arise when synchronous work waits on a queue that is already executing the caller, while latency grows from unnecessary serialization. Queue-graph reasoning reveals both failure modes.
- [Converting to a Universal App (Part III)](https://useyourloaf.com/blog/converting-to-a-universal-app-part-iii) — Use Your Loaf · article catalogue
  **Published:** `2010-04-24T19:20:00+00:00`
  **NeKI brief:** Finish universal-app migration by adopting iPad-specific controls and presentation patterns after project conversion and shared-code refactoring. Treat new UI elements as different interaction models, not optional decorations layered onto an unchanged iPhone hierarchy.
- [Cocoa Factory Classes and Autorelease](https://useyourloaf.com/blog/cocoa-factory-classes-and-autorelease) — Use Your Loaf · article catalogue
  **Published:** `2010-04-14T21:09:00+00:00`
  **NeKI brief:** Cocoa factory methods return autoreleased objects so callers receive convenience without immediately owning a release obligation. Understand the naming convention and autorelease-pool lifetime; mixing alloc/init and factories incorrectly causes either leaks or over-release bugs.
- [A drop-in fix for the problems with NSHost | Cocoa with Love](https://www.cocoawithlove.com/2009/11/drop-in-fix-for-problems-with-nshost.html) — Cocoa with Love · article catalogue
  **Published:** `2009-11-14`
  **NeKI brief:** A drop-in NSHost fix addresses hostname resolution edge cases through a compatibility wrapper rather than changing callers. Follow it when legacy network failures require isolating platform behavior behind a narrow boundary.
- [Memory and thread-safe custom property methods | Cocoa with Love](https://www.cocoawithlove.com/2009/10/memory-and-thread-safe-custom-property.html) — Cocoa with Love · article catalogue
  **Published:** `2009-10-25`
  **NeKI brief:** A memory- and thread-safe custom property requires explicit synchronization and ownership semantics around accessors. The example helps identify why merely marking a property atomic does not protect compound operations.
- [Safe, threaded design and inter-thread communication | Cocoa with Love](https://www.cocoawithlove.com/2009/08/safe-threaded-design-and-inter-thread.html) — Cocoa with Love · article catalogue
  **Published:** `2009-08-09`
  **NeKI brief:** Safe threaded design makes message ownership, queue crossing, and handoff timing explicit instead of sharing mutable state. The article provides a diagnostic model for intermittent cross-thread UI and data races.
- [Revisiting an old post: Streaming and playing an MP3 stream | Cocoa with Love](https://www.cocoawithlove.com/2009/06/revisiting-old-post-streaming-and.html) — Cocoa with Love · article catalogue
  **Published:** `2009-06-17`
  **NeKI brief:** Revisiting audio streaming exposes how earlier buffering and transport assumptions aged with platform APIs. Follow it when maintaining historical playback code and deciding which compatibility behaviors still warrant support.
- [Demystifying NSApplication by recreating it | Cocoa with Love](https://www.cocoawithlove.com/2009/01/demystifying-nsapplication-by.html) — Cocoa with Love · article catalogue
  **Published:** `2009-01-18`
  **NeKI brief:** NSApplication coordinates event dispatch, activation, and responder routing across an AppKit process. The article helps locate responsibility when custom menus, windows, or application delegates behave unexpectedly.
- [mikeash.com: GCD Is Not Blocks, Blocks Are Not GCD](https://www.mikeash.com/pyblog/gcd-is-not-blocks-blocks-are-not-gcd.html) — Mike Ash · article catalogue
  **NeKI brief:** Blocks are closures and GCD is a scheduling API; conflating them obscures capture, queue, and lifetime behavior. Separating those mechanisms clarifies retain cycles, synchronous waits, and why moving work to a block does not itself make it concurrent.
- [mikeash.com: Friday Q&A 2015-05-29: Concurrent Memory Deallocation in the Objective-C Runtime](https://www.mikeash.com/pyblog/friday-qa-2015-05-29-concurrent-memory-deallocation-in-the-objective-c-runtime.html) — Mike Ash · article catalogue
  **NeKI brief:** The article examines how Objective-C runtime deallocation can race under concurrency; saved technical context supports a concrete ownership and synchronization brief in a later source-specific override batch.
- [mikeash.com: Friday Q&A 2011-10-14: What's New in GCD](https://www.mikeash.com/pyblog/friday-qa-2011-10-14-whats-new-in-gcd.html) — Mike Ash · article catalogue
  **NeKI brief:** GCD API additions should refine queue ownership and work submission rather than obscure it; adopt newer primitives when they express cancellation, groups, or synchronization more directly than manual coordination.
- [mikeash.com: Friday Q&A 2010-12-03: Accessors, Memory Management, and Thread Safety](https://www.mikeash.com/pyblog/friday-qa-2010-12-03-accessors-memory-management-and-thread-safety.html) — Mike Ash · article catalogue
  **NeKI brief:** Accessors define synchronization and ownership boundaries as well as syntax; keep ivar access, atomicity, and side effects consistent so callers cannot observe partially updated or prematurely released state.
- [mikeash.com: Friday Q&A 2010-03-05: Compound Futures](https://www.mikeash.com/pyblog/friday-qa-2010-03-05-compound-futures.html) — Mike Ash · article catalogue
  **NeKI brief:** Compound futures coordinate dependent asynchronous results by composing completion and error paths; preserve ordering and cancellation semantics rather than blocking workers while waiting for each prerequisite.
- [mikeash.com: Friday Q&A 2010-02-26: Futures](https://www.mikeash.com/pyblog/friday-qa-2010-02-26-futures.html) — Mike Ash · article catalogue
  **NeKI brief:** Futures can proxy a calculation until a caller needs its value: background futures overlap work but may block on resolution, while lazy futures defer cost until the value is actually requested.
- [mikeash.com: Friday Q&A 2009-12-11: A GCD Case Study: Building an HTTP Server](https://www.mikeash.com/pyblog/friday-qa-2009-12-11-a-gcd-case-study-building-an-http-server.html) — Mike Ash · article catalogue
  **NeKI brief:** An event-driven HTTP server can assign connection I/O and parsing to queues, but must retain per-client state, apply backpressure, and serialize each connection’s protocol transitions.
- [mikeash.com: Friday Q&A 2009-09-25: GCD Practicum](https://www.mikeash.com/pyblog/friday-qa-2009-09-25-gcd-practicum.html) — Mike Ash · article catalogue
  **NeKI brief:** Parallel thumbnail generation should separate independent decode and transform work from aggregation, then bound fan-out and measure whether disk, memory, or queue overhead—not CPU—limits throughput.
- [mikeash.com: Friday Q&A 2009-09-18: Intro to Grand Central Dispatch, Part IV: Odds and Ends](https://www.mikeash.com/pyblog/friday-qa-2009-09-18-intro-to-grand-central-dispatch-part-iv-odds-and-ends.html) — Mike Ash · article catalogue
  **NeKI brief:** Queue suspension, targeting, semaphores, and one-time initialization are coordination primitives with sharp edges; apply them only with explicit ownership and progress guarantees to avoid stalled work or accidental deadlocks.
- [mikeash.com: Friday Q&A 2009-09-11: Intro to Grand Central Dispatch, Part III: Dispatch Sources](https://www.mikeash.com/pyblog/friday-qa-2009-09-11-intro-to-grand-central-dispatch-part-iii-dispatch-sources.html) — Mike Ash · article catalogue
  **NeKI brief:** Dispatch sources monitor kernel or system events and enqueue a handler on a chosen queue; keep handlers short, consume the reported state correctly, and define cancellation before releasing source-owned resources.
- [mikeash.com: Friday Q&A 2009-08-28: Intro to Grand Central Dispatch, Part I: Basics and Dispatch Queues](https://www.mikeash.com/pyblog/friday-qa-2009-08-28-intro-to-grand-central-dispatch-part-i-basics-and-dispatch-queues.html) — Mike Ash · article catalogue
  **NeKI brief:** Dispatch queues serialize work per queue while allowing independent queues to run concurrently; express ownership through queue confinement and avoid synchronous waits that can form dependency deadlocks.
- [mikeash.com: Friday Q&A 2009-04-10: Multithreaded Optimization in ChemicalBurn](https://www.mikeash.com/pyblog/friday-qa-2009-04-10-multithreaded-optimization-in-chemicalburn.html) — Mike Ash · article catalogue
  **NeKI brief:** Parallelizing path computation helps only after profiling identifies it as the bottleneck; partition independent routing work, preserve synchronization around changing graph state, and compare throughput against coordination overhead.
- [mikeash.com: Friday Q&A 2009-02-13: Operations-Based Parallelization](https://www.mikeash.com/pyblog/friday-qa-2009-02-13-operations-based-parallelization.html) — Mike Ash · article catalogue
  **NeKI brief:** Model concurrent work as operations with explicit dependencies, readiness, cancellation, and completion; the queue can then schedule safely without embedding coordination inside every worker task.
- [mikeash.com: Deadlocks and Lock Ordering: a Vignette](https://www.mikeash.com/pyblog/deadlocks-and-lock-ordering-a-vignette.html) — Mike Ash · article catalogue
  **NeKI brief:** If a critical section needs two locks, establish one global acquisition order so opposing threads cannot wait cyclically; prefer a semantic order, using an imposed stable order only when none exists.
- [How to unit test async/await functions in Swift](https://tanaschita.com/testing-swift-async-await) — Tanaschita · article catalogue
  **NeKI brief:** Demonstrates that XCTest methods can be marked async and await asynchronous work directly, eliminating manual XCTestExpectation bookkeeping. Throwing functions use try in the test, making success and failure paths explicit while keeping the test focused on returned behavior.
- [How to call async/await functions in SwiftUI](https://tanaschita.com/swiftui-with-async-await) — Tanaschita · article catalogue
  **NeKI brief:** Maps SwiftUI async work to its trigger: task starts and automatically cancels work with view identity, Task handles button actions, and refreshable integrates pull-to-refresh. This separation helps avoid launching lifecycle work from synchronous view construction.
- [How to manage view lifecycle events in SwiftUI](https://tanaschita.com/swiftui-view-lifecycle-events) — Tanaschita · article catalogue
  **NeKI brief:** Explains SwiftUI lifecycle callbacks such as task, onAppear, and onDisappear and their execution behavior. Follow it when attaching loading or cleanup work without accidentally duplicating effects across view identity changes.
- [Building responsive and reliable search in SwiftUI](https://tanaschita.com/swiftui-responsive-race-free-debounce-search) — Tanaschita · article catalogue
  **NeKI brief:** Builds debounced SwiftUI search with task cancellation and query identity checks, preventing slow obsolete requests from overwriting newer results without introducing Combine.
- [Cancelling async tasks in SwiftUI](https://tanaschita.com/swiftui-cancel-async-work) — Tanaschita · article catalogue
  **NeKI brief:** Shows task and task(id:) cancellation in SwiftUI, emphasizing view lifetime as the cancellation boundary and preventing stale asynchronous results from updating disappeared screens.
- [Building a reusable API client with URLSession in Swift](https://tanaschita.com/swift-urlsession) — Tanaschita · article catalogue
  **NeKI brief:** Builds a small async URLSession API client that centralises request construction, status-code validation and JSON decoding. Configuration injection and cancellation handling show how to keep feature endpoints concise without hiding transport failures.
- [Async cleanup with defer in Swift](https://tanaschita.com/swift-defer-async) — Tanaschita · article catalogue
  **NeKI brief:** Shows how defer interacts with async and throwing Swift code so cleanup still occurs across suspension and errors. Use it to centralize resource release while keeping asynchronous lifetime and cancellation behavior explicit.
- [Using defer in Swift to manage state cleanup](https://tanaschita.com/swift-defer) — Tanaschita · article catalogue
  **NeKI brief:** Swift defer scopes cleanup and state restoration to a function or block exit. Follow it for loading indicators, locks and temporary resources, especially where multiple early returns would otherwise duplicate cleanup paths.
- [Understanding Sendable in Swift](https://tanaschita.com/swift-concurrency-sendable) — Tanaschita · article catalogue
  **NeKI brief:** Explains Sendable and the compiler's concurrency-safety model with practical Swift examples. Use it when auditing values crossing actor boundaries and deciding whether types need immutable storage, explicit conformance, or isolation instead.
- [Understanding actors in Swift](https://tanaschita.com/swift-concurrency-actors-basics) — Tanaschita · article catalogue
  **NeKI brief:** Actors serialize access to isolated mutable state while allowing asynchronous calls across the boundary. Follow this guide to decide what belongs in an actor and where Sendable values are still required.
- [Comparing Combine's subjects with AsyncStream in Swift](https://tanaschita.com/swift-combine-subjects-vs-asyncstream) — Tanaschita · article catalogue
  **NeKI brief:** Compares Combine subjects with `AsyncStream`, contrasting multicasting and operator ecosystems with Swift Concurrency's cancellation-aware async iteration. Follow it when migrating event pipelines and deciding whether a stream needs replay, multiple consumers, or structured concurrency.
- [How to call async/await functions concurrently in Swift](https://tanaschita.com/swift-call-async-await-functions-concurrently) — Tanaschita · article catalogue
  **NeKI brief:** Concurrent async calls are coordinated with task constructs and awaited results. Follow it to compare parallelism with sequencing, while checking cancellation and shared-state safety before launching independent work together.
- [How to use async/await in synchronous Swift code with tasks](https://tanaschita.com/swift-await-async-in-synchronious-swift-code-with-tasks) — Tanaschita · article catalogue
  **NeKI brief:** Task provides an entry point from synchronous code into async functions. The article is useful for migration, but its key caution is lifetime: unstructured tasks can outlive the caller unless cancellation is owned explicitly.
- [How to avoid retain cycles when working with tasks in Swift](https://tanaschita.com/swift-async-tasks-memory-management) — Tanaschita · article catalogue
  **NeKI brief:** Explains retain-cycle risks around Task closures and reference ownership. Use it when asynchronous work outlives a view or controller and cancellation, weak capture, or task storage determines whether objects release.
- [Understanding task cancellation and lifetimes in Swift concurrency](https://tanaschita.com/swift-async-tasks-cancellation) — Tanaschita · article catalogue
  **NeKI brief:** This concurrency guide contrasts structured cancellation with unstructured task lifetimes. Follow it to ensure cleanup and cooperative cancellation reach the actual operation rather than merely discarding a task handle.
- [Understanding Task and Task.detached in Swift concurrency](https://tanaschita.com/swift-async-task-vs-task-detached) — Tanaschita · article catalogue
  **NeKI brief:** Task and Task.detached differ in inheritance of actor context, priority and task-local values. The comparison is valuable when choosing isolation deliberately instead of using detached work as a generic background queue.
- [Bridging completion handlers to Swift's async/await](https://tanaschita.com/swift-async-completions-to-async-await) — Tanaschita · article catalogue
  **NeKI brief:** withCheckedContinuation bridges completion handlers into async functions while enforcing one resume. Follow it to migrate callback APIs, paying attention to cancellation and exactly-once completion when wrapping delegates.
- [Getting started with async/await in Swift](https://tanaschita.com/swift-async-await) — Tanaschita · article catalogue
  **NeKI brief:** This async/await introduction contrasts callback nesting with structured suspension and result handling. It is useful for planning migrations, where actor isolation and cancellation should be designed alongside syntax changes.
- [Transforming AsyncStream with Swift Async Algorithms](https://tanaschita.com/swift-async-algorithms-asyncstream) — Tanaschita · article catalogue
  **NeKI brief:** Transforms AsyncStream values with Swift Async Algorithms rather than hand-writing stream plumbing. Use it when throttling, combining, or mapping asynchronous events needs clear cancellation and buffering semantics.
- [Memory management in Combine](https://tanaschita.com/combine-memory-management) — Tanaschita · article catalogue
  **NeKI brief:** Combine memory management centers on subscription ownership, cancellables and closure capture. The guide is valuable for diagnosing retain cycles where a publisher pipeline keeps its view model alive after the screen disappears.
- [Using URLSession with async/await in Swift](https://tanaschita.com/20221017-using-urlsession-with-async-await) — Tanaschita · article catalogue
  **NeKI brief:** URLSession async APIs turn HTTP responses into structured suspension and typed decoding. The guide is useful for cancellation and error propagation, especially where a view task should not outlive its request context.
- [How to bridge async/await functions to Combine's Future type in Swift](https://tanaschita.com/20220822-bridge-async-await-to-combine-future) — Tanaschita · article catalogue
  **NeKI brief:** Bridges async/await work into Combine Future. Use it when a legacy publisher pipeline must call modern asynchronous APIs during an incremental concurrency migration.
- [Calling asynchronous Firebase APIs from Swift](https://peterfriese.dev/blog/2022/firebase-async-calls-swift) — Peter Friese articles · article catalogue
  **NeKI brief:** Demonstrates bridging Firebase completion-handler APIs into Swift async functions, preserving thrown errors and return values at the call site. Follow it when isolating callback adapters from the rest of a structured-concurrency codebase.
- [Asynchronous programming with SwiftUI and Combine](https://peterfriese.dev/blog/2022/combine-vs-async) — Peter Friese articles · article catalogue
  **NeKI brief:** Bridging asynchronous work between Combine and Swift concurrency exposes a boundary between stream composition and structured task lifetime. The comparison helps choose one owner for cancellation and avoid accidentally subscribing and awaiting the same operation twice.
- [Building Dynamic Lists in SwiftUI](https://peterfriese.dev/blog/2021/swiftui-listview-part2) — Peter Friese articles · article catalogue
  **NeKI brief:** Builds a dynamic SwiftUI List with asynchronous loading, pull-to-refresh, searching, and editable rows. The example illustrates how list identity and state updates must cooperate when remote data changes underneath active editing.
- [SwiftUI List Bindings](https://peterfriese.dev/blog/2021/swiftui-list-item-bindings-behind-the-scenes) — Peter Friese articles · article catalogue
  **NeKI brief:** Explains how SwiftUI derives bindings for individual collection elements and why stable identity matters when rows mutate. The discussion helps diagnose disappearing edits or index-based binding bugs in editable lists.
- [Cooperative Task Cancellation](https://peterfriese.dev/blog/2021/swiftui-concurrency-essentials-part2) — Peter Friese articles · article catalogue
  **NeKI brief:** Uses cooperative cancellation with async/await in SwiftUI, checking cancellation while work is in progress and stopping updates when a task is no longer relevant. The pattern prevents stale results from winning after view state changes.
- [Getting Started with async/await in SwiftUI](https://peterfriese.dev/blog/2021/swiftui-concurrency-essentials-part1) — Peter Friese articles · article catalogue
  **NeKI brief:** Introduces async/await in SwiftUI by moving asynchronous work into task-aware view code and awaiting results directly. It clarifies the lifecycle boundary that cancels work when the associated view disappears.
- [Using async/await in SwiftUI](https://peterfriese.dev/blog/2021/async-await-in-swiftui) — Peter Friese articles · article catalogue
  **NeKI brief:** Compares callback-based networking with Swift's async/await syntax and shows how asynchronous results feed SwiftUI state. The migration examples are useful for untangling nested closures without changing the underlying endpoint behavior.
- [Xcode 26.3: What are MCP and Agentic Development, and How Do You Get Started?](https://martiancraft.com/blog/2026/03/xcode26-3-what-is-mcp-and-agentic-development) — MartianCraft · article catalogue
  **NeKI brief:** Explains how Xcode 26.3 exposes project context to coding agents through MCP and frames the workflow beyond copy-and-paste prompts. Follow it to understand setup and trust boundaries before enabling agent access in a production project.
- [Revisiting “The True Cost of Mobile Development” a Decade Later](https://martiancraft.com/blog/2025/02/revisiting-the-true-cost-of-mobile-development) — MartianCraft · article catalogue
  **NeKI brief:** Revisiting mobile development cost connects initial implementation estimates with maintenance, platform updates, and product iteration. Follow it when making the lifecycle cost visible in a technical investment decision.
- [Developer Lingo Every iOS Project Manager Should Know](https://martiancraft.com/blog/2020/04/dev-lingo) — MartianCraft · article catalogue
  **NeKI brief:** Shared terminology around builds, releases, APIs, and bugs reduces translation loss between project managers and iOS engineers. The glossary is useful for establishing a precise delivery vocabulary before planning work.
- [Creating a Corporate Directory App with SAP's Cloud Platform SDK for iOS](https://martiancraft.com/blog/2018/05/corporate-directory-app-with-SAP-cloud-platform) — MartianCraft · article catalogue
  **NeKI brief:** Build an enterprise directory around SAP Cloud Platform SDK for iOS and SuccessFactors user data, then layer contact browsing on top. The integration demonstrates that identity and HR-system boundaries shape the app model as much as the interface.
- [Disintegrating Baddies: Dissolve Effects in UE4](https://martiancraft.com/blog/2015/02/disintegrating-baddies) — MartianCraft · article catalogue
  **NeKI brief:** Build a UE4 dissolve effect from a transparent material, a configurable threshold, fringe styling, and a dynamic material instance driven by gameplay damage. Separating reusable material parameters from actor logic makes the visual effect tunable without code duplication.
- [Using Blueprints in Unreal Engine 4](https://martiancraft.com/blog/2014/07/blueprints-unreal-engine) — MartianCraft · article catalogue
  **NeKI brief:** UE4 Blueprints can compose actors and gameplay through reusable base classes, raycasts, and explicit cleanup. Keep graphs structured around responsibility boundaries; visual scripting accelerates iteration but becomes as difficult to maintain as code when dependencies sprawl.
- [Reducers — Chris Eidhof](https://chris.eidhof.nl/post/reducers) — Chris Eidhof · article catalogue
  **NeKI brief:** Introduces reducers as a model for state transitions and asynchronous effects, relating them to architectures such as Redux and Elm. Use it to understand reducer composition before adopting a specific framework.
- [mikeash.com: Friday Q&A 2010-02-26: Futures](http://www.mikeash.com/pyblog/friday-qa-2010-02-26-futures.html) — Mike Ash · article catalogue
  **NeKI brief:** Futures can proxy a calculation until a caller needs its value: background futures overlap work but may block on resolution, while lazy futures defer cost until the value is actually requested.

## Newsletter and related leads

- [RocketSim 17: Faster CLI, Blindness app testing](https://www.rocketsim.app/blog/rocketsim-17-flows-capture-editor-iphone-duo) — SwiftLee Weekly · Issue 353 — Article · Topics: Concurrency · Testing
  **Published:** `2026-12-08T15:04:58.000Z`
  **NeKI brief:** Documents browser-shared app flows, a capture editor that can pose iPhone Duo screenshots, and Simulator color-vision testing. The launch article also explains how the command-line workflow captures and edits flows.
- [swift-service-lifecycle](https://ivantokar.com/posts/swift-service-lifecycle-making-service-lifetime-part-of-swift-structured-concurrency) — Those Who Swift · Issue 295 — Article · Topics: Concurrency · Swift
  **Published:** `2026-12-02T21:30:41.804Z`
  **NeKI brief:** Models multiple server components under a shared structured-concurrency lifetime. Explains how swift-service-lifecycle coordinates cancellation, service errors, and graceful shutdown.
- [My Code, My Rules](https://fatbobman.com/en/weekly/issue-164) — Those Who Swift · Issue 295 — Article · Topics: Concurrency
  **Published:** `2026-12-02T21:30:41.804Z`
  **NeKI brief:** Discusses developer ownership when coding agents write much of a codebase. The issue considers how teams can keep their preferred design choices understandable and inspectable as the project grows.
- [ActorRPC: An Experiment with Swift Distributed Actors over HTTP](https://l.fatbobman.com/w0164-01) — Fatbobman’s Swift Weekly · Issue 164 — Article · Topics: Concurrency · Swift
  **Published:** `2026-11-30T12:03:47.288Z`
  **NeKI brief:** Introduces the renamed CovalentRPC experiment with an Embedded Swift browser client and a Swift distributed actor on a server. The discussion covers the limits of the current proof of concept and the design of its HTTP transport.
- [ActorRPC](https://github.com/elementary-swift/actor-rpc) — Fatbobman’s Swift Weekly · Issue 164 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-11-30T12:03:47.288Z`
  **NeKI brief:** Documents CovalentRPC, the project previously called ActorRPC. Shows protocol-defined service calls over HTTP and states that its alpha API and wire format require a Swift snapshot and may change.
- [A ‘Weak’ Too Far: Debugging a Swift Miscompilation](https://l.fatbobman.com/w0164-02) — Fatbobman’s Swift Weekly · Issue 164 — Article · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-11-30T12:03:47.288Z`
  **NeKI brief:** Investigates a release-only crash involving weak capture in an AppKit closure. Compares optimized and unoptimized compiler output and reports how the author isolated the optimizer behavior.
- [swift-server/swift-service-lifecycle](https://github.com/swift-server/swift-service-lifecycle) — iOS Dev Weekly · Issue 778 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `27th November 2026`
  **NeKI brief:** Documents Swift Service Lifecycle support for coordinated asynchronous startup, shutdown and cancellation across application services.
- [said this myself](https://swiftology.io/articles/swift-concurrency-zero-to-hero) — iOS Dev Weekly · Issue 778 — Article · Topics: Concurrency · Swift
  **Published:** `27th November 2026`
  **NeKI brief:** Explores Swift Concurrency from Zero to Hero with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [SE-0568: Task Cancellation Scopes](https://forums.swift.org/t/se-0568-task-cancellation-scopes/90920) — Those Who Swift · Issue 294 — Article · Topics: Concurrency · Swift
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Discussion of SE-0568, which proposes task cancellation scopes for cancelling a portion of asynchronous work without cancelling its enclosing task.
- [Task cancellation scopes](https://forums.swift.org/t/se-0568-task-cancellation-scopes/90920?ref=ioscodereview.com) — iOS Code Review · Issue 94 — Article · Topics: Concurrency · Developer Tools · Security & Privacy
  **Published:** `2026-11-23T18:47:34.000Z`
  **NeKI brief:** Discussion of SE-0568, which proposes task cancellation scopes for cancelling a portion of asynchronous work without cancelling its enclosing task.
- [Xcode Instruments: Profile, Fix, and Verify Performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler?ref=createwithswift.com) — Create with Swift · Issue 128 — Article · Topics: Developer Tools · Performance · Xcode
  **Published:** `2026-11-20T17:00:00.000Z`
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [Hurry Up And Wait](https://benscheirman.com/2026/11/hurry-up-and-wait) — Those Who Swift · Issue 293 — Article · Topics: AI Development · Concurrency · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Questions productivity claims for AI software factories by following work through scope agreement, validation, deployment and operational feedback. Argues that faster coding can move queues downstream and that delivery improves by addressing the current bottleneck.
- [GSoC 2026 Showcase](https://www.swift.org/blog/gsoc-2026-showcase) — Those Who Swift · Issue 292 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `2026-11-11T21:30:49.723Z`
  **NeKI brief:** Summarizes Google Summer of Code work on links from DocC previews into source, a Swift concurrency runtime task registry, and symbol lookup support in SwiftSyntax. Points to the contributors and projects behind each improvement.
- [How to Use Communication Patterns in Swift](https://go.peterfriese.dev/swift-how-to-use-communication-pattern-in-swift?s=web&t=ext) — Not only Swift · Issue 109 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2026-11-04`
  **NeKI brief:** Compares delegate callbacks, closures, notifications, Combine, Observation and asynchronous streams as distinct ways to deliver changes across Swift components.
- [Orchestrating a One-Person Software Factory](https://go.peterfriese.dev/ai-orchestrating-a-one-person-software-factory?s=web&t=ext) — Not only Swift · Issue 109 — Article · Topics: AI Development · Concurrency
  **Published:** `2026-11-04`
  **NeKI brief:** Describes a one-person software operation using agents and examines how simultaneous work streams increase coordination demands for the developer.
- [macOS/iOS Audio Ducking and Smooth Mixing: AVFoundation Pipelines and Concurrency Pitfalls](https://l.fatbobman.com/w0159-04) — Fatbobman’s Swift Weekly · Issue 159 — Article · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `2026-10-26T12:04:07.007Z`
  **NeKI brief:** Builds speech-aware audio ducking with fast attenuation, slower recovery, and generation-token debounce across utterance gaps. Connects that mixer to iOS audio-session competition and main-actor state handling, with separate macOS lifecycle considerations.
- [Swift Actor Reentrancy: Stop Duplicate Network Requests](https://warmodroid.com/posts/swift-actor-reentrancy-network-requests) — Those Who Swift · Issue 289 — Article · Topics: Concurrency · Networking
  **Published:** `2026-10-21T21:27:18.079Z`
  **NeKI brief:** Builds an actor cache that stores in-flight tasks before suspension, coalesces duplicate requests, and rejects obsolete completions by identity. Explicit cancellation and invalidation policies expose the limits of shared work ownership.
- [Why my Swift debouncer got 50× faster](https://ivanmagda.dev/posts/swift-debounce-runtime-investigation) — SwiftLee Weekly · Issue 346 — Article · Topics: Concurrency · Performance · Systems Programming
  **Published:** `2026-10-20T14:04:07.000Z`
  **NeKI brief:** Investigates debounce costs through task reuse, locks, clock representation, generic specialization, and inlinable helpers. Provides benchmark conditions and generated-code observations while separating aggregate implementation gains from experiments that cannot isolate individual causes.
- [SwiftUI .task vs .onAppear - Async Work Done Right](https://www.sagarunagar.com/blog/swiftui-task-vs-onappear?ref=createwithswift.com) — Create with Swift · Issue 124 — Article · Topics: Concurrency · SwiftUI
  **Published:** `2026-10-17T16:00:00.000Z`
  **NeKI brief:** Replaces manually tracked onAppear tasks with task(id:) for view-owned loading and debounced search. Covers cooperative cancellation, changing request inputs, repeat appearances, and work whose lifetime must belong to a model instead.
- [How I Architect SwiftUI Apps for Swift Concurrency – So the Compiler Stays Quiet](https://www.swiftyplace.com/blog/swiftui-architecture-swift-concurrency) — iOS Dev Weekly · Issue 772 — Article · Topics: Architecture · Concurrency · SwiftUI
  **Published:** `16th October 2026`
  **NeKI brief:** Organizes SwiftUI architecture around state ownership: main-actor UI stores, independent actors for shared non-UI state, and stateless concurrent services. Sendable DTOs define the crossings, with default actor isolation settings made explicit.
- [Swift Evolution: Three Decisions on October 8 (accepted, not yet shipped)](https://forums.swift.org/t/se-0553-task-identity/89728?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Collects Swift Evolution review of task identity and questions about observable task IDs across concurrency helpers. Useful for understanding debugging motivation and potential semantic constraints before adoption.
- [split isolation](https://massicotte.org/blog/revisiting-split-isolation?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: Architecture · Concurrency
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Examines partially actor-isolated non-Sendable types and why sending self into a main-actor task exposes unsafe boundaries. Weighs whole-type isolation against intentional secondary functionality and temporary Swift 6 migration constraints.
- [Swift Weekly #157](https://fatbobman.com/en/weekly/issue-157?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: Concurrency · Developer Community & Business
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Lower cloning costs change the risks of sharing unfinished indie products. The issue pairs that discussion with work ownership beyond task lifetime, calendar performance, localized screenshot verification, and tools that expose verifiable dependency and UI feedback.
- [SwiftUI .task vs .onAppear — Async Work Done Right](https://www.sagarunagar.com/blog/swiftui-task-vs-onappear) — Those Who Swift · Issue 288 — Article · Topics: Concurrency · SwiftUI
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Replaces manually tracked onAppear tasks with task(id:) for view-owned loading and debounced search. Covers cooperative cancellation, changing request inputs, repeat appearances, and work whose lifetime must belong to a model instead.
- [Testing Async Code in Swift: Stop Using Task.yield() in Your Tests](https://www.nsvasilev.com/posts/testing-swift-tasks-with-itaskfactory) — Those Who Swift · Issue 288 — Article · Topics: Concurrency · Dependency Injection · Testing
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Injects an ITaskFactory so tests can await unstructured tasks started by synchronous lifecycle APIs. Explains why yield and callback expectations can race, and limits the approach to work whose completion the factory can observe.
- [Active ReviewSE-0556Cell, ConstCell, and Volatile](https://github.com/apple/swift-evolution/blob/main/proposals/0556-cell.md) — SwiftLee Weekly · Issue 345 — Source repository · Topics: Concurrency · Swift · Systems Programming
  **Published:** `2026-10-13T13:21:18.000Z`
  **NeKI brief:** Proposes Cell and ConstCell wrappers for memory that cannot satisfy Swift's exclusivity guarantees, plus Volatile for explicit hardware-facing loads and stores. Explains composition with spans, lifetime preservation, and why synchronization remains a separate responsibility.
- [Revisiting “Split Isolation”](https://l.fatbobman.com/w0157-01) — Fatbobman’s Swift Weekly · Issue 157 — Article · Topics: Concurrency
  **Published:** `2026-10-12T12:01:33.317Z`
  **NeKI brief:** Examines partially actor-isolated non-Sendable types and why sending self into a main-actor task exposes unsafe boundaries. Weighs whole-type isolation against intentional secondary functionality and temporary Swift 6 migration constraints.
- [The Task Is Not the Unit of Work: Ownership, Isolation, and Cancellation Beyond async/await](https://l.fatbobman.com/w0157-02) — Fatbobman’s Swift Weekly · Issue 157 — Article · Topics: Architecture · Concurrency
  **Published:** `2026-10-12T12:01:33.317Z`
  **NeKI brief:** Separates presentation, task, resource, and product-operation lifetimes before choosing Swift concurrency primitives. Uses uploads, shared sessions, search cancellation, and purchases to show why actors and structured task trees cannot decide ownership or cancellation semantics.
- [InnoFlow](https://github.com/InnoSquadCorp/InnoFlow) — SwiftUI Weekly · SwiftUI Weekly - Issue #242 — Source repository · Topics: Architecture · Composable Architecture · Concurrency · Testing
  **Published:** `2026-10-12T10:37:23.167Z`
  **NeKI brief:** Documents a reducer-based Swift framework with optional macros, SwiftUI bindings, scoped effect lifetimes, and exhaustive TestStore assertions. Separates domain-state ownership from navigation and dependencies, and explains cooperative cancellation and bounded orchestration limits.
- [Revisiting "Split Isolation"](https://massicotte.org/blog/revisiting-split-isolation) — Those Who Swift · Issue 287 — Article · Topics: Architecture · Concurrency
  **Published:** `2026-10-07T19:46:46.337Z`
  **NeKI brief:** Examines partially actor-isolated non-Sendable types and why sending self into a main-actor task exposes unsafe boundaries. Weighs whole-type isolation against intentional secondary functionality and temporary Swift 6 migration constraints.
- [withTaskCancellationShield: Swift 6.4 new feature](https://www.swiftdifferently.com/blog/swift/concurrency/with-task-cancellation-shield) — Those Who Swift · Issue 287 — Article · Topics: Concurrency · Swift
  **Published:** `2026-10-07T19:46:46.337Z`
  **NeKI brief:** Walks through Swift 6.4 withTaskCancellationShield and cleanup that must continue after task cancellation. Use the examples to examine cancellation boundaries and ensure protected work remains deliberately scoped.
- [Concurrency: Load a Screen in Steps With AsyncSequence (iOS 17+)](https://swiftwithmajid.com/2026/09/29/iterative-data-loading-in-swift?ref=ioscodereview.com) — iOS Code Review · Issue 90 — Article · Topics: Concurrency · Swift
  **Published:** `2026-10-06T19:11:26.000Z`
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Iterative data loading in Swift](https://l.fatbobman.com/w0156-02) — Fatbobman’s Swift Weekly · Issue 156 — Article · Topics: Concurrency · Health Apps · Performance
  **Published:** `2026-10-05T12:03:46.706Z`
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [What minimumScaleFactor trades away in SwiftUI](https://salari.dev/writing/what-minimum-scale-factor-trades-away-in-swiftui) — Those Who Swift · Issue 286 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-09-30T20:30:56.651Z`
  **NeKI brief:** Measures how independently shrinking SwiftUI text with minimumScaleFactor can disturb neighboring typography and Dynamic Type hierarchy. Useful when a compact label seems to fit but no longer reads consistently across sizes.
- [How Much Should Developers Invest in iPhone Duo?](https://samwize.com/2026/09/14/how-much-should-developers-invest-in-iphone-duo) — Those Who Swift · Issue 284 — Article · Topics: Concurrency
  **Published:** `2026-09-17T06:08:23.173Z`
  **NeKI brief:** Balances iPhone Duo's substantial layout and testing work against projected adoption, helping teams decide how deeply to optimize beyond baseline adaptive behavior during the device's first year.
- [Designing for iPhone Duo: The HIG Guide in 5 Minutes](https://www.sagarunagar.com/blog/iphone-duo-human-interface-guidelines) — Those Who Swift · Issue 284 — Article · Topics: Concurrency
  **Published:** `2026-09-17T06:08:23.173Z`
  **NeKI brief:** Condenses Apple's iPhone Duo guidance into size-class adaptation, side-mounted bars, fold displacement, safe regions, and ArrangementView split or overlay containers, with emphasis on designing for space rather than enumerating poses.
- [SwiftUI: Debounced Search Without Stale Results (iOS 15+)](https://tanaschita.com/swiftui-responsive-race-free-debounce-search?ref=ioscodereview.com) — iOS Code Review · Issue 87 — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **Published:** `2026-09-15T17:33:22.000Z`
  **NeKI brief:** Builds debounced SwiftUI search with task cancellation and query identity checks, preventing slow obsolete requests from overwriting newer results without introducing Combine.
- [Active ReviewSE-0548resignRemoteID for remote distributed actor references](https://github.com/apple/swift-evolution/blob/main/proposals/0548-resign-remote-id.md) — SwiftLee Weekly · Issue 340 — Source repository · Topics: App Intents & System Surfaces · Concurrency · Swift
  **Published:** `2026-09-08T14:05:49.000Z`
  **NeKI brief:** Adds resignRemoteID so a DistributedActorSystem can observe deinitialization of remote actor references and release connection-related resources. The default no-op preserves existing implementations while balancing repeated references per ID.
- [Building A Reusable HTTP Client In Swift With async/await](https://azamsharp.com/2026/08/29/building-a-reusable-http-client-in-swift.html) — Those Who Swift · Issue 282 — Article · Topics: Concurrency · Networking · Swift
  **Published:** `2026-09-02T21:05:28.721Z`
  **NeKI brief:** Builds an async Swift HTTP client around request construction, typed decoding, and reusable error handling. Use it to evaluate dependency boundaries and testability rather than adopting one universal networking layer.
- [Some things are never truly lost - How git recovered two weeks of deleted work](https://danielsaidi.com/blog/2026/08/27/some-things-are-never-truly-lost) — iOS Dev Weekly · Issue 765 — Article · Topics: AI Development · Concurrency · Developer Tools
  **Published:** `28th August 2026`
  **NeKI brief:** Recounts recovering a force-pushed, reset branch by locating its old tip in the local reflog and restoring a branch reference. It is a practical reminder that recovery depends on local object retention and should be paired with normal backup and remote protection.
- [Handling CoreBluetooth Timeouts and Task Cancellation Correctly](https://l.fatbobman.com/w0150-2) — Fatbobman’s Swift Weekly · Issue 150 — Article · Topics: Concurrency
  **Published:** `2026-08-24T12:03:48.210Z`
  **NeKI brief:** Explains wrapping CoreBluetooth delegate callbacks in Swift concurrency while resolving timeout, cancellation, and concurrent-completion races. It distinguishes cancelling a Swift task from ending the underlying Bluetooth operation and uses ArcBLEKit to demonstrate a safer API design.
- [ArcBLEKit](https://github.com/ilawsonlu/ArcBLEKit) — Fatbobman’s Swift Weekly · Issue 150 — Source repository · Topics: Concurrency · Developer Tools · Objective-C & Cocoa
  **Published:** `2026-08-24T12:03:48.210Z`
  **NeKI brief:** Provides a zero-dependency Swift Concurrency package for BLE central apps on iOS 14 and macOS 11 onward. Its cancellable scanning, connection, GATT, notification, timeout, reconnect, and write-backpressure APIs show how to contain CoreBluetooth delegate complexity.
- [Sendable and @Sendable closures explained with code examples](https://www.avanderlee.com/swift/sendable-protocol-closures?ref=ioscodereview.com) — iOS Code Review · Issue 84 — Article · Topics: Concurrency · Swift
  **Published:** `2026-08-20T05:35:08.000Z`
  **NeKI brief:** Explains Sendable and @Sendable closures as compiler contracts for values crossing concurrency domains, with examples of structs, classes, and captured state. It identifies why seemingly harmless captures trigger diagnostics and how to redesign them safely.
- [July digest](https://www.swift.org/blog/whats-new-in-swift-july-2026?ref=ioscodereview.com) — iOS Code Review · Issue 84 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `2026-08-20T05:35:08.000Z`
  **NeKI brief:** Summarizes July activity across Swift releases, evolution, tooling and community workgroups, providing a routing overview rather than a single API tutorial.
- [iOS 26: Data Detector](https://l.fatbobman.com/w0149-02) — Fatbobman’s Swift Weekly · Issue 149 — Article · Topics: Concurrency · Swift
  **Published:** `2026-08-17T12:03:38.576Z`
  **NeKI brief:** Shows how the Swift-native DataDetector replaces NSTextCheckingResult-style branching with typed matches for links, contacts, calendar events, addresses, and other semantic objects. The examples make the migration from NSDataDetector concrete.
- [Bluetooth Without the Delegate Dance](https://kylebrowning.com/posts/bluetooth-without-the-delegate-dance) — Those Who Swift · Issue 279 — Article · Topics: Concurrency · Swift
  **Published:** `2026-08-12T20:30:39.583Z`
  **NeKI brief:** Compares raw CoreBluetooth delegates, an older wrapper and a Swift 6.2 actor design, then introduces BLESwift and its macOS command-line companion for async device workflows.
- [An Even Closer Look at Protocols and Global Actors](https://www.massicotte.org/blog/protocols-and-global-actors) — Those Who Swift · Issue 279 — Article · Topics: Concurrency
  **Published:** `2026-08-12T20:30:39.583Z`
  **NeKI brief:** Compares whole-protocol, per-requirement and conformance-level global-actor isolation, showing how each choice changes protocol usability and where nonisolated conformances preserve flexibility.
- [Swift 6.2 Concurrency in Practice: Default to MainActor, Escape on Purpose](https://blakecrosley.com/blog/swift-6-2-concurrency-in-practice) — Those Who Swift · Issue 279 — Article · Topics: Concurrency · Swift
  **Published:** `2026-08-12T20:30:39.583Z`
  **NeKI brief:** Explains approachable-concurrency defaults: module-wide MainActor isolation, caller-actor execution for nonisolated async functions and explicit @concurrent escape points for CPU-heavy work.
- [My Swift Concurrency Agent Skill should already work](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill/releases/tag/2.2.0) — SwiftLee Weekly · Issue 336 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-08-11T14:07:13.000Z`
  **NeKI brief:** Updates the Swift concurrency skill with approachable-concurrency settings, Xcode defaults and SendableMetatype guidance while adopting the Agent Plugins 1.0 portable package format.
- [An Even Closer Look at Protocols and Global Actors](https://l.fatbobman.com/w0148-01) — Fatbobman’s Swift Weekly · Issue 148 — Article · Topics: Concurrency · Swift
  **Published:** `2026-08-10T12:01:23.212Z`
  **NeKI brief:** Compares whole-protocol, per-requirement and conformance-level global-actor isolation, showing how each choice changes protocol usability and where nonisolated conformances preserve flexibility.
- [Swift Subprocess 1.0](https://l.fatbobman.com/w0148-08) — Fatbobman’s Swift Weekly · Issue 148 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `2026-08-10T12:01:23.212Z`
  **NeKI brief:** Documents the cross-platform swift-subprocess package for launching processes with Swift Concurrency, including streamed I/O, process configuration and an optional Foundation integration trait.
- [Building Testable SwiftData Applications](https://azamsharp.com/2026/08/02/building-testable-swiftdata-apps.html) — iOS Dev Weekly · Issue 762 — Article · Topics: Swift · SwiftData · Testing
  **Published:** `7th August 2026`
  **NeKI brief:** Structures SwiftData code so model containers and observations can be exercised outside a SwiftUI view hierarchy. Use it to test persistence behavior and query-driven updates without coupling every assertion to UI rendering.
- [Demystifying Thread Hopping with Swift 6.2 Approachable Concurrency](https://www.nsvasilev.com/posts/approachable_concurrency) — Those Who Swift · Issue 278 — Article · Topics: Concurrency · Swift
  **Published:** `2026-08-05T20:00:46.292Z`
  **NeKI brief:** Explains Swift 6.2 thread hopping under Approachable Concurrency, especially the effect of nonisolated-nonsending defaults on executor inheritance. Use it to reason about isolation and scheduling without treating a particular thread as the concurrency contract.
- [Bluetooth without the delegate dance](https://l.fatbobman.com/w0146-01) — Fatbobman’s Swift Weekly · Issue 146 — Article · Topics: Concurrency · Swift
  **Published:** `2026-07-27T12:04:26.788Z`
  **NeKI brief:** Introduces BLESwift and a companion CLI as async/await interfaces over CoreBluetooth’s delegate model. Use it to study actor ownership, asynchronous discovery, cancellation, and testable Bluetooth workflows before replacing an existing delegate implementation.
- [Continuation vs CheckedContinuation vs UnsafeContinuation](https://livsycode.com/swift/continuation-vs-checkedcontinuation-vs-unsafecontinuation-in-swift) — Those Who Swift · Issue 276 — Article · Topics: Concurrency · Swift
  **Published:** `2026-07-22T20:01:13.378Z`
  **NeKI brief:** Artem dives deep into Continuation API, showing how it differs from CheckedContinuation and UnsafeContinuation, and when each is the right tool for bridging callback-based code to async/await.
- [Swift Actors Explained with Real Examples](https://www.swiftbyrahul.com/posts/SwiftActorsExplainedWithRealExamples) — Those Who Swift · Issue 276 — Article · Topics: Concurrency · Swift
  **Published:** `2026-07-22T20:01:13.378Z`
  **NeKI brief:** Explains actor isolation as serialized access to mutable state, contrasting it with locks, semaphores, and dispatch queues through practical examples. Follow it when deciding whether a shared resource should become actor-owned and where calls must suspend.
- [RejectedSE-0533Generating synchronous overloads of `async` functions with a macro](https://github.com/apple/swift-evolution/blob/main/proposals/0533-reasync-macros.md) — SwiftLee Weekly · Issue 323 — Source repository · Topics: Architecture · Concurrency · Swift
  **Published:** `2026-07-21T14:05:55.000Z`
  **NeKI brief:** Records RejectedSE-0533Generating synchronous overloads of `async` functions with a macro, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Continuation vs CheckedContinuation vs UnsafeContinuation in Swift](https://livsycode.com/swift/continuation-vs-checkedcontinuation-vs-unsafecontinuation-in-swift?ref=createwithswift.com) — Create with Swift · Issue 116 — Article · Topics: Concurrency · Swift
  **Published:** `2026-07-17T15:00:19.000Z`
  **NeKI brief:** Artem dives deep into Continuation API, showing how it differs from CheckedContinuation and UnsafeContinuation, and when each is the right tool for bridging callback-based code to async/await.
- [SE-0526: withDeadline](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0526-deadline.md?ref=ioscodereview.com) — iOS Code Review · Issue 82 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-07-14T19:04:53.000Z`
  **NeKI brief:** Provides the source and change history for SE-0526: withDeadline, relevant to Concurrency and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Understanding Sendable in Swift](https://tanaschita.com/swift-concurrency-sendable?ref=ioscodereview.com) — iOS Code Review · Issue 82 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-07-14T19:04:53.000Z`
  **NeKI brief:** Explains Sendable and the compiler's concurrency-safety model with practical Swift examples. Use it when auditing values crossing actor boundaries and deciding whether types need immutable storage, explicit conformance, or isolation instead.
- [URLRequest](https://nilcoalescing.com/blog/AsyncImageImprovementsInSwiftUIOnIOS27?ref=ioscodereview.com) — iOS Code Review · Issue 82 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-07-14T19:04:53.000Z`
  **NeKI brief:** Covers iOS 27 AsyncImage improvements for loading behavior and presentation. Useful when replacing custom image loaders, while checking cache, cancellation, and failure semantics against the deployment target.
- [physical devices](https://www.rocketsim.app/docs/features/capturing/physical-device-support) — SwiftLee Weekly · Issue 331 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `2026-07-07T14:05:55.000Z`
  **NeKI brief:** Documents RocketSim capture support for USB-connected physical devices. Use it to evaluate a device-recording workflow for demos or bug evidence, checking supported OS versions and the operational limits of the tool.
- [ImplementedSE-0528`Continuation` — Safe and Performant Async Continuations](https://github.com/apple/swift-evolution/blob/main/proposals/0528-noncopyable-continuation.md) — SwiftLee Weekly · Issue 330 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-06-30T14:07:37.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0528`Continuation` — Safe and Performant Async Continuations. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [SwiftUI Is One Graph, Over 40+ Years of Engineering](https://aleahim.com/blog/swiftui-is-one-graph) — SwiftUI Weekly · SwiftUI Weekly - Issue #237 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-06-30T10:02:02.302Z`
  **NeKI brief:** Uses SwiftUI's graph model to explain how declarative descriptions, dependencies, and updates fit together. Useful for forming a concrete mental model before diagnosing invalidation, identity, or unexpected recomputation in complex view hierarchies.
- [patch-swift](https://github.com/patch-release/patch-swift) — Fatbobman’s Swift Weekly · Issue 142 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-06-29T12:03:26.222Z`
  **NeKI brief:** patch-swift explores compiling Swift to WebAssembly and hot-updating views through dynamic replacement and serializable descriptions. Use it to study the toolchain and runtime constraints behind a SwiftUI-like web update model.
- [Actors in Swift: The Problem They Solve and How it Works](https://www.swiftdifferently.com/blog/swift/concurrency/how-actors-work?ref=createwithswift.com) — Create with Swift · Issue 113 — Article · Topics: Concurrency · Swift
  **Published:** `2026-06-27T18:12:28.000Z`
  **NeKI brief:** Omar explains why Swift actors exist, how actor isolation protects shared mutable state, and what happens under the hood.
- [AsyncImage improvements in iOS 27](https://nilcoalescing.com/blog/AsyncImageImprovementsInSwiftUIOnIOS27?ref=createwithswift.com) — Create with Swift · Issue 113 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-06-27T18:12:28.000Z`
  **NeKI brief:** Covers iOS 27 AsyncImage improvements for loading behavior and presentation. Useful when replacing custom image loaders, while checking cache, cancellation, and failure semantics against the deployment target.
- [Actors In Swift: The Problem They Solve And How It Works](https://www.swiftdifferently.com/blog/swift/concurrency/how-actors-work) — Those Who Swift · Issue 272 — Article · Topics: Concurrency · Swift
  **Published:** `2026-06-24`
  **NeKI brief:** Omar explains why Swift actors exist, how actor isolation protects shared mutable state, and what happens under the hood.
- [Async Cleanup In defer With Swift 6.4](https://livsycode.com/swift/async-cleanup-in-defer-with-swift-6-4) — Those Who Swift · Issue 271 — Article · Topics: Concurrency · Swift
  **Published:** `2026-06-18`
  **NeKI brief:** Explains asynchronous cleanup in defer with Swift 6.4. Follow it when resource release itself must await work, and verify execution order, cancellation behavior, and toolchain support before introducing async cleanup into production paths.
- [Using Xcode 27's Agent Skills in Claude, Codex, and Cursor](https://www.avanderlee.com/ai-development/using-xcode-27s-agent-skills-in-claude-codex-and-cursor?ref=ioscodereview.com) — iOS Code Review · Issue 80 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-06-15T17:08:20.000Z`
  **NeKI brief:** Demonstrates exporting Xcode 27 agent skills for Claude, Codex, and Cursor, then invoking the same reusable guidance across tools. It addresses portability and setup trade-offs when teams want consistent AI-assisted Swift development workflows.
- [A Vision for Networking in Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/networking.md) — Fatbobman’s Swift Weekly · Issue 139 — Source repository · Topics: Apple Platform Ecosystem · Networking · Swift
  **Published:** `2026-06-09T12:03:24.234Z`
  **NeKI brief:** Swift's networking vision analyzes overlapping responsibilities among URLSession, Network.framework, SwiftNIO, and related clients. Follow it when designing an abstraction that should align with the language ecosystem's planned consolidation.
- [Swift HTTP API Proposal](https://github.com/apple/swift-http-api-proposal) — Fatbobman’s Swift Weekly · Issue 139 — Source repository · Topics: Apple Platform Ecosystem · Networking · Swift
  **Published:** `2026-06-09T12:03:24.234Z`
  **NeKI brief:** The Swift HTTP API proposal explores a common foundation for HTTP types and behavior across client and server libraries. Use it to track interoperable networking direction before committing a new cross-library adapter.
- [Task Names in Swift ConcurrencyName Swift tasks for clearer debugging and profilingArtem Novichkov](https://artemnovichkov.com/blog/task-names-in-swift-concurrency?ref=createwithswift.com) — Create with Swift · Issue 110 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-06T14:00:23.000Z`
  **NeKI brief:** Artem explains Swift Concurrency task names, showing how to label Task, Task.detached, task groups, and SwiftUI .task calls so they’re easier to identify in LLDB, Instruments, and logs.
- [Stateless Actors](https://www.massicotte.org/stateless-actors) — iOS Dev Weekly · Issue 753 — Article · Topics: Concurrency · Swift
  **Published:** `5th June 2026`
  **NeKI brief:** Examines stateless actors and what remains useful about actor isolation when no mutable state is stored. Follow it when choosing concurrency boundaries, distinguishing synchronization guarantees from mere type organization and measuring whether an actor adds real value.
- [Task Names In Swift Concurrency](https://artemnovichkov.com/blog/task-names-in-swift-concurrency) — Those Who Swift · Issue 269 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-04`
  **NeKI brief:** Artem explains Swift Concurrency task names, showing how to label Task, Task.detached, task groups, and SwiftUI .task calls so they’re easier to identify in LLDB, Instruments, and logs.
- [How Do You Build A Mutex That Works With Async/Await?](https://www.swiftdifferently.com/blog/swift/concurrency/how-do-you-build-a-mutex-that-works-with-async-await) — Those Who Swift · Issue 269 — Article · Topics: Concurrency · Swift
  **Published:** `2026-06-04`
  **NeKI brief:** Builds a mutex that works with async/await. Useful for comparing synchronous locking with actor-based isolation and avoiding blocking the cooperative concurrency runtime.
- [Reactive Frameworks Vs Async/Await Vs AsyncAlgorithms](https://livsycode.com/best-practices/reactive-is-no-longer-the-default-in-swift) — Those Who Swift · Issue 269 — Article · Topics: Concurrency · Swift
  **Published:** `2026-06-04`
  **NeKI brief:** Compares reactive frameworks with async/await and AsyncAlgorithms. Useful for reviewing whether a stream-processing dependency still fits a project’s concurrency model and maintenance constraints.
- [Enter Sandman Mode: Three Months Inside Xcode 26.3’s Agentic Coding](https://medium.com/@wesleymatlock/enter-sandman-mode-three-months-inside-xcode-26-3s-agentic-coding-cbe67ce46df9) — Those Who Swift · Issue 269 — Article · Topics: AI Development · Concurrency · Xcode
  **Published:** `2026-06-04`
  **NeKI brief:** Examines Enter Sandman Mode: Three Months Inside Xcode 26.3’s Agentic Coding, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Using Xcode Instruments to optimize Swift Concurrency CodeExplore how Xcode Instruments can help you analyze, debug, and optimize your code for better app performance.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/concurrency/using-xcode-instruments-to-optimize-swift-concurrency-code?ref=ioscodereview.com) — iOS Code Review · Issue 79 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-01T16:27:14.000Z`
  **NeKI brief:** Uses Instruments’ concurrency and time-based views to correlate task execution with latency, then validates a change with a second recording. The workflow is a practical guard against optimizing async code from source inspection alone.
- [Swift Task Lifecycle Management - Structured vs Unstructured Concurrency](https://www.sagarunagar.com/blog/swift-task-lifecycle-management?ref=createwithswift.com) — Create with Swift · Issue 109 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2026-05-29T16:00:08.000Z`
  **NeKI brief:** Sagar explains Swift task lifecycle management by comparing structured and unstructured concurrency, showing how choices like async let, TaskGroup, SwiftUI’s .task, Task, and Task.detached affect cancellation, errors, memory, and UI.
- [Swift Task Lifecycle Management - Structured vs Unstructured Concurrency](https://www.sagarunagar.com/blog/swift-task-lifecycle-management) — Those Who Swift · Issue 268 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2026-05-27`
  **NeKI brief:** Sagar explains Swift task lifecycle management by comparing structured and unstructured concurrency, showing how choices like async let, TaskGroup, SwiftUI’s .task, Task, and Task.detached affect cancellation, errors, memory, and UI.
- [Modern Isn’t A Value. Fit Is.](https://www.swiftdifferently.com/blog/system-desgin/modern-isnot-a-value-fit-Is) — Those Who Swift · Issue 268 — Article · Topics: Architecture · Concurrency · Objective-C & Cocoa
  **Published:** `2026-05-27`
  **NeKI brief:** Argues that modern APIs are not automatically the right fit for every product or codebase. Use it as an architecture prompt: weigh compatibility, team understanding, migration cost, and user value before adopting a newer framework pattern.
- [Using Xcode Instruments to optimize Swift Concurrency Code](https://www.youtube.com/watch?v=hDFOy-ynJ6I) — SwiftLee Weekly · Issue 325 — Video · Topics: Concurrency · Performance · Xcode
  **Published:** `2026-05-26T14:06:24.000Z`
  **NeKI brief:** Profiles inefficient AI-generated Swift concurrency code with Instruments' Tasks, Actors, Hangs, and Time Profiler instruments, then improves it using isolation choices, task groups, @concurrent, and a clearer understanding of suspension points.
- [How To Recognize Text In Images With Vision In Swift](https://onmyway133.com/posts/how-to-recognize-text-in-images-with-vision-in-swift) — Those Who Swift · Issue 267 — Article · Topics: Concurrency · Swift
  **Published:** `2026-05-21`
  **NeKI brief:** Shows text recognition in images with Apple's Vision framework. Use it when prototyping OCR, considering request configuration, region or language hints, result confidence, and asynchronous image processing before integrating recognized text into user-visible features.
- [AcceptedSE-0530Async Result Support](https://github.com/apple/swift-evolution/blob/main/proposals/0530-async-result-support.md) — SwiftLee Weekly · Issue 324 — Source repository · Topics: AI Development · Concurrency · Swift
  **Published:** `2026-05-19T14:04:54.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0530Async Result Support. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Production SwiftUI: Scalable Networking Architecture With Async/Await And Generics](https://www.youtube.com/watch?v=M5ZUGBeugP4) — Those Who Swift · Issue 266 — Video · Topics: Architecture · Concurrency · Networking
  **Published:** `2026-05-13`
  **NeKI brief:** Builds a protocol-driven SwiftUI networking stack with a Sendable API client, typed errors, endpoints, services, dependency injection, and preview mocks. The architectural discussion clarifies boundaries between view models, services, and concurrency isolation.
- [Actors Vs Queues Vs Locks In Swift](https://livsycode.com/best-practices/actors-vs-queues-vs-locks-in-swift) — Those Who Swift · Issue 265 — Article · Topics: Concurrency · Swift
  **Published:** `2026-05-06`
  **NeKI brief:** Artem compares actors, queues, and locks in Swift, showing when each is useful for safely synchronizing shared state and what trade-offs they bring.
- [Swift Concurrency: One await, Two Actors: A Runtime Trace](https://adjoe.io/company/engineer-blog/swift-concurrency-await-runtime-trace-executor-hops) — Those Who Swift · Issue 265 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `2026-05-06`
  **NeKI brief:** Traces how an await can move execution between actors and executors at runtime. Follow it when diagnosing latency or unexpected scheduling, using Instruments or logs to validate hops instead of inferring behavior from source order alone.
- [Swift Concurrency Agent Skill](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) — SwiftLee Weekly · Issue 322 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-05-05T14:09:40.000Z`
  **NeKI brief:** Provides focused agent guidance for Swift concurrency work. Use it to give coding agents project-relevant rules around isolation, Sendable boundaries, and async tests before they propose or edit concurrent Swift code.
- [Q&A: Swift Concurrency - Formatted](https://antongubarenko.substack.com/p/q-and-a-swift-concurrency-formatted) — Those Who Swift · Issue 264 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `2026-04-29`
  **NeKI brief:** Answers practical Swift concurrency questions with formatted examples. Useful for comparing isolation, task structure, and compiler behavior against a concrete implementation rather than applying concurrency rules without checking their context.
- [Concurrency Step-By-Step: Designing Protocols](https://www.massicotte.org/step-by-step-designing-protocols) — Those Who Swift · Issue 264 — Article · Topics: Concurrency · Swift
  **Published:** `2026-04-29`
  **NeKI brief:** Matt walks you through designing Swift protocols under Swift concurrency, explaining how choices like async requirements, nonisolated, and more specific constraints can make protocols safer and easier.
- [Previewing SwiftUI views in both dark and light mode](https://peterringset.dev/articles/light-and-dark-preview) — SwiftUI Weekly · SwiftUI Weekly - Issue #232 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-04-27T08:30:04.557Z`
  **NeKI brief:** Demonstrates previewing SwiftUI views in both light and dark color schemes with representative content. Useful for catching contrast, asset, and layout failures before device testing, especially in reusable components.
- [SE-0526: WithDeadline](https://forums.swift.org/t/se-0526-withdeadline/85850) — Those Who Swift · Issue 263 — Article · Topics: Concurrency · Swift
  **Published:** `2026-04-22`
  **NeKI brief:** Presents the Swift Evolution discussion for SE-0526, WithDeadline. Follow the proposal thread to understand motivation, naming, and review trade-offs, but consult the accepted proposal and installed SDK before relying on a specific API shape.
- [A Small SwiftUI Warning and a Long Journey to Understand It](https://alejandromp.com/development/blog/a-small-swiftui-warning-and-a-long-journey-to-understand-it) — SwiftLee Weekly · Issue 320 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2026-04-21T14:11:27.000Z`
  **NeKI brief:** Traces a seemingly minor SwiftUI warning back through view updates and concurrency interactions. Use it as a diagnostic case study for following framework diagnostics to their underlying data-flow cause instead of suppressing them.
- [Mutex In Swift - Protecting Shared Mutable State With Locks](https://www.sagarunagar.com/blog/swift-mutex-shared-mutable-state) — Those Who Swift · Issue 261 — Article · Topics: Concurrency · Swift
  **Published:** `2026-04-08`
  **NeKI brief:** Explains Swift Mutex for protecting shared mutable state. Useful for comparing synchronous locking with actors and choosing coordination primitives deliberately.
- [Thread Vs Queue Vs Actor Executor In Swift: Interview Essentials](https://livsycode.com/swift/thread-vs-queue-vs-actor) — Those Who Swift · Issue 260 — Article · Topics: Concurrency · Swift
  **Published:** `2026-04-01`
  **NeKI brief:** Compares threads, queues, and actor executors for Swift concurrency reasoning. Follow it when explaining execution models or debugging ordering, while distinguishing conceptual scheduling from the guarantees provided by structured concurrency and isolation.
- [🔍 How fast can each CI/CD service build your app?](https://blog.codemagic.io/build-speed-benchmark-comparison) — iOS CI Newsletter · Issue 86 — Article · Topics: CI/CD & Automation · Concurrency
  **Published:** `2026-03-31T00:00:00.000Z`
  **NeKI brief:** Examines How fast can each CI/CD service build your app? in the context of CI/CD & Automation and Concurrency. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [I Refactored 3 Apps In A Year. Here’s What I Actually Learned](https://kubamilcarz.medium.com/i-refactored-3-apps-in-a-year-heres-what-i-actually-learned-bc519ba33bb1?source=rss-b30973e2bd56------2) — Those Who Swift · Issue 259 — Article · Topics: Architecture · Concurrency · Objective-C & Cocoa
  **Published:** `2026-03-26`
  **NeKI brief:** Examines I Refactored 3 Apps In A Year. Here’s What I Actually Learned, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Swift Concurrency Explained With Matt Massicotte](https://www.youtube.com/watch?v=cUu0M5ewpPM) — Those Who Swift · Issue 259 — Video · Topics: Concurrency · Swift
  **Published:** `2026-03-26`
  **NeKI brief:** Reviews Swift Concurrency Explained With Matt Massicotte. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [ImplementedSE-0493Support `async` calls in `defer` bodies](https://github.com/apple/swift-evolution/blob/main/proposals/0493-defer-async.md) — SwiftLee Weekly · Issue 316 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-03-24T15:03:10.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0493Support `async` calls in `defer` bodies. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Over-Extended Types On The Overuse Of Swift Extensions](https://pastey.github.io/blog/2026-02-15-extensions) — Those Who Swift · Issue 258 — Article · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-03-18`
  **NeKI brief:** Examines Over-Extended Types On The Overuse Of Swift Extensions, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Swift Concurrency Agent Skill](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill/releases/tag/2.0.0) — SwiftLee Weekly · Issue 315 — Source repository · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2026-03-17T15:01:49.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Swift Concurrency Agent Skill. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Default Actor Isolation in Swift 6.2Use Default Actor Isolation in Swift 6.2 to run code on the @MainActor by default and smoothen your migration.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/concurrency/default-actor-isolation-in-swift-6-2?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Concurrency · Swift
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Shows how Swift 6.2 default actor isolation changes unannotated code and how to opt into it during migration. The examples clarify the convenience gained and the explicit Sendable or nonisolated work still required.
- [Swift](https://www.swift.org/blog/swift-6.2-released?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Concurrency · Swift
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Swift 6.2 is here with improvements that make coding smoother and faster. It delivers improved performance, faster build times, enhanced tools, and early WebAssembly support, making Swift easier and more reliable for developers.
- [Fatbobman's Swift Weekly](https://fatbobman.com/en/posts/default-actor-isolation?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Concurrency · Swift
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Swift 6.2 infers a default actor for otherwise unmarked declarations, reducing annotations but exposing actor-boundary errors in macros and mixed-isolation code. This is useful when auditing migration diagnostics and deciding where explicit isolation remains necessary.
- [Should you opt-in to Swift 6.2’s Main Actor isolation? – Donny WalsSwift 6.2 comes with some interesting Concurrency improvements. One of the most notable changes is that there’s now a compiler flag that will, by default, isolate all your (implicitly nonisolated)…Donny Walsdonnywals](https://www.donnywals.com/should-you-opt-in-to-swift-6-2s-main-actor-isolation?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Weighs opting into Swift 6.2 default MainActor isolation, including migration benefits and accidental UI-executor work. Useful for choosing a project-wide concurrency baseline deliberately.
- [Active ReviewSE-0518`~Sendable` for explicitly marking non-`Sendable` types](https://github.com/apple/swift-evolution/blob/main/proposals/0518-tilde-sendable.md) — SwiftLee Weekly · Issue 314 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-03-10T15:03:18.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Active ReviewSE-0518`~Sendable` for explicitly marking non-`Sendable` types. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [IMKSwift](https://github.com/vChewing/IMKSwift) — Fatbobman’s Swift Weekly · Issue 126 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-03-09T12:02:58.691Z`
  **NeKI brief:** IMKSwift provides a Swift 6-oriented, @MainActor-isolated base controller for InputMethodKit sessions. Use it when modernizing macOS input methods and avoiding the concurrency hazards inherited from IMKInputController-style callbacks.
- [Building a Reusable Network Manager in Swift](https://www.youtube.com/watch?v=zEzIxdA8zLQ) — Those Who Swift · Issue 256 — Video · Topics: Concurrency · Networking · Swift
  **Published:** `2026-03-06`
  **NeKI brief:** Refactors view-specific URLSession code into a generic async NetworkManager with HTTP validation, typed failures, dictionary and array decoding, and caller-configured date strategies. Useful for keeping decoding flexibility outside the shared transport layer.
- [Testing Event Streams](https://www.massicotte.org/blog/testing-event-stream) — Those Who Swift · Issue 255 — Article · Topics: Concurrency · Testing
  **Published:** `2026-02-25`
  **NeKI brief:** Explains Testing with Event Streams, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [PicoClaw](https://github.com/sipeed/picoclaw) — iOS Dev Tools · iOS Dev Tools: FRTMProxy, LLM Checker, PicoClaw — Source repository · Topics: AI Development · Concurrency · Developer Tools
  **Published:** `2026-02-19T20:00:59.741Z`
  **NeKI brief:** PicoClaw is a compact project for AI or edge-device workflows. Follow its source for concrete model, tool, and runtime integration, while verifying hardware, provider, and privacy requirements before adoption.
- [nanobot](https://github.com/HKUDS/nanobot) — iOS Dev Tools · iOS Dev Tools: FRTMProxy, LLM Checker, PicoClaw — Source repository · Topics: AI Development · Concurrency · Developer Tools
  **Published:** `2026-02-19T20:00:59.741Z`
  **NeKI brief:** nanobot is a compact project for building an AI or automation bot. Follow its source and README to inspect the concrete agent loop, tool integration, and runtime assumptions before relying on it.
- [Core Data](https://github.com/AvdLee/Core-Data-Agent-Skill) — Fatbobman’s Swift Weekly · Issue 121 — Source repository · Topics: Core Data · Persistence & Synchronisation · Swift
  **Published:** `2026-02-02T12:03:11.621Z`
  **NeKI brief:** Provides focused agent guidance for Core Data tasks. Use it to constrain an agent around contexts, threading, migrations, and persistence boundaries before it modifies an existing Core Data stack.
- [Commander](https://commanderai.app/) — iOS Dev Tools · iOS Dev Tools: Bullseye, Commander, InAppPurchaseKit — Article · Topics: AI Development · Concurrency · Developer Tools
  **Published:** `2026-01-29T21:12:37.433Z`
  **NeKI brief:** Commander is a macOS utility that exposes actions and workflows from a keyboard-oriented command interface. Follow it for a concrete productivity pattern centered on searchable commands and rapid app control.
- [Swift Actors: Common Pitfalls and How to Avoid Them](https://www.fractal-dev.com/blog/swift-actors-pitfalls?lang=en) — Those Who Swift · Issue 251 — Article · Topics: Concurrency · Foundation & Data Formats · Swift
  **Published:** `2026-01-28`
  **NeKI brief:** Catalogues common Swift actor pitfalls, including reentrancy and isolation misunderstandings. Use it when reviewing actor-based designs, pairing each warning with compiler diagnostics, tests, and a clear model of which state is actually protected.
- [Creating and Introducing AsyncSharedStream](https://medium.com/the-swift-cooperative/creating-and-introducing-asyncsharedstream-3e9185317a5a) — Those Who Swift · Issue 250 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2026-01-21`
  **NeKI brief:** Introduces an AsyncSharedStream abstraction for sharing asynchronous events among consumers. Follow it when evaluating fan-out stream design, cancellation, buffering, and termination semantics instead of assuming AsyncStream alone defines the desired policy.
- [Modern Concurrency and Legacy Code](https://www.swiftdifferently.com/blog/swift/concurrency/modern-concurrency-and-legacy-code) — Those Who Swift · Issue 250 — Article · Topics: Concurrency · Swift
  **Published:** `2026-01-21`
  **NeKI brief:** Discusses integrating modern Swift concurrency with legacy callback or synchronization code. Use it when planning incremental migration, marking isolation boundaries, and preventing accidental blocking or duplicated ownership during the transition.
- [SwiftAgents](https://github.com/christopherkarani/SwiftAgents) — iOS Dev Tools · iOS Dev Tools: SwiftAgents, XML Comparator, Colorful — Source repository · Topics: AI Development · Concurrency · Swift
  **Published:** `2026-01-15T18:30:34.396Z`
  **NeKI brief:** SwiftAgents is a Swift-oriented agent framework inspired by LangChain concepts. Use it to evaluate typed agent orchestration in a Swift project, while scrutinizing tool permissions, memory design, and provider boundaries.
- [Approachable Concurrency](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md) — Those Who Swift · Issue 247 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-01-01`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for the vision document. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [F*** Approachable Swift Concurrency](https://fuckingapproachableswiftconcurrency.com/en) — Those Who Swift · Issue 247 — Article · Topics: Concurrency · Swift
  **Published:** `2026-01-01`
  **NeKI brief:** This article covers Swift concurrency through an approachable learning guide. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Swift Concurrency](https://www.swift.org/blog/swift-6.2-released) — Those Who Swift · Issue 246 — Article · Topics: Concurrency · Product Design · Swift
  **Published:** `2025-12-24`
  **NeKI brief:** Swift 6.2 is here with improvements that make coding smoother and faster. It delivers improved performance, faster build times, enhanced tools, and early WebAssembly support, making Swift easier and more reliable for developers.
- [Non-Sendable First Design](https://www.massicotte.org/blog/non-sendable-first-design) — SwiftLee Weekly · Issue 303 — Article · Topics: Concurrency · Swift
  **Published:** `2025-12-23T15:06:56.000Z`
  **NeKI brief:** Matt argues for designing Swift code around non-Sendable types by default, introducing Sendable and actors only when crossing isolation boundaries to keep concurrency simpler and more intentional.
- [swift-openapi-generator](https://github.com/apple/swift-openapi-generator) — Fatbobman’s Swift Weekly · Issue 115 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-12-15T12:01:14.054Z`
  **NeKI brief:** Generates type-safe Swift client and server interfaces from OpenAPI descriptions, separating schema-driven transport code from application logic. Use it when a REST contract should drive refactors and reduce manual endpoint decoding.
- [ThreadCommissionerKit](https://github.com/phil-margetson/ThreadCommissionerKit) — iOS Dev Tools · iOS Dev Tools: Price Localize App, Swift AI SDK, ThreadCommissionerKit — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-12-11T17:45:25.072Z`
  **NeKI brief:** ThreadCommissionerKit provides Swift support for Thread or connected-device workflows. Follow its source for concrete commissioning, network, and device-state APIs, while verifying hardware and platform requirements.
- [What Settings Should You Use for Swift Concurrency?](https://www.massicotte.org/blog/what-settings) — Those Who Swift · Issue 244 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2025-12-11`
  **NeKI brief:** Asks which settings to use for Swift concurrency. Useful for auditing compiler and language-mode choices during migration and matching diagnostics to the project’s intended safety level.
- [Journey to Swift 6 and Strict Concurrency](https://calcopilot.app/blog/posts/swift-6-and-strict-concurrency) — Those Who Swift · Issue 244 — Article · Topics: AI Development · Concurrency · Swift
  **Published:** `2025-12-11`
  **NeKI brief:** Examines Journey to Swift 6 and Strict Concurrency, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Singletons with Swift Concurrency](https://www.massicotte.org/singletons) — Those Who Swift · Issue 241 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2025-11-20`
  **NeKI brief:** Explains Singletons with Swift Concurrency, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Approachable Concurrency in Swift 6.2: A Clear Guide](https://youtu.be/y_Qc8cT-O_g?si=W2ExWkL4BbMjT8cH) — SwiftLee Weekly · Issue 298 — Video · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-11-18T19:03:17.000Z`
  **NeKI brief:** Explains Swift 6.2 approachable concurrency through default actor isolation, nonisolated async behavior, isolated conformances, and upcoming features, then applies the migration concepts to RocketSim. Useful for planning incremental concurrency adoption.
- [Zettelkasten](https://en.wikipedia.org/wiki/Zettelkasten) — Fatbobman’s Swift Weekly · Issue 111 — Article · Topics: Concurrency · Swift
  **Published:** `2025-11-17T12:02:46.781Z`
  **NeKI brief:** The Zettelkasten article explains a linked-note method for retaining and recombining ideas. Use it to design durable technical research notes and cross-references, while adapting the workflow to the project's actual review needs.
- [How to Build a Modern Async/Await Location Manager in Swift](https://www.vbutko.com/articles/swift-async-await-location-manager) — Those Who Swift · Issue 240 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2025-11-12`
  **NeKI brief:** Examines How to Build a Modern Async/Await Location Manager in Swift, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Introducing Temporal Swift SDK: Building Durable Workflows](https://www.swift.org/blog/swift-temporal-sdk) — Those Who Swift · Issue 240 — Article · Topics: Concurrency · Macros & Metaprogramming · Swift
  **Published:** `2025-11-12`
  **NeKI brief:** Introduces a Temporal SDK for Swift and explains how Swift code can define durable workflows. Follow it when assessing workflow orchestration, persistence, retries, and deployment boundaries for server-side or long-running Swift services.
- [Combine Annotations and Swift Concurrency](https://www.massicotte.org/combine-annotations) — Those Who Swift · Issue 239 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-11-05`
  **NeKI brief:** Explains The Problem With Combine Annotations, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Swift Concurrency Part 2](https://www.nsvasilev.com/posts/swift-concurrency-part-2) — Those Who Swift · Issue 239 — Article · Topics: Concurrency · Swift
  **Published:** `2025-11-05`
  **NeKI brief:** Examines Swift Concurrency Part 2, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Concurrency Step-by-Step: Conforming to Protocols](https://www.massicotte.org/step-by-step-conforming-to-protocols) — Those Who Swift · Issue 238 — Article · Topics: Concurrency · Swift
  **Published:** `2025-10-29`
  **NeKI brief:** Matt offers a walkthrough in organizing protocol requirements and extensions especially under concurrency by explaining how and when to isolate protocol conformances, solve isolation mismatches and apply proven best practices for robust, actor-aware code.
- [AsyncBroadcastSequence](https://forums.swift.org/t/swift-async-algorithms-proposal-broadcast-previously-shared/61210) — Fatbobman’s Swift Weekly · Issue 108 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-10-27T12:02:17.397Z`
  **NeKI brief:** Proposes AsyncBroadcastSequence for sharing async values among consumers with cached history, backpressure, and lifecycle policy. Follow it when one producer must fan out events without reimplementing a Combine-style relay.
- [AsyncCombine](https://github.com/will-lumley/AsyncCombine) — Fatbobman’s Swift Weekly · Issue 108 — Source repository · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-10-27T12:02:17.397Z`
  **NeKI brief:** AsyncCombine bridges familiar Combine-style concepts into Swift concurrency, including relay-like state sharing. Use it to compare an interim async stream abstraction with the proposed AsyncBroadcastSequence and choose explicit buffering semantics.
- [Don't make this mistake with a TaskGroup](https://www.swiftwithvincent.com/blog/dont-make-this-mistake-with-a-taskgroup) — SwiftLee Weekly · Issue 294 — Article · Topics: Concurrency · Swift
  **Published:** `2025-10-21T14:13:02.000Z`
  **NeKI brief:** Explains Don't make this mistake with a TaskGroup, focusing on the underlying Swift or Apple-platform mechanism and the implementation trade-offs relevant to production code.
- [Tunable, physics-driven motion primitives for SwiftUI](https://github.com/roberthein/kinetics) — SwiftUI Weekly · SwiftUI Weekly - Issue #223 — Source repository · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2025-10-20T15:15:23.773Z`
  **NeKI brief:** Kinetics is an Apple-platform project related to motion or animation behavior. Follow its source for concrete timing, physics, or interaction techniques, while verifying framework and performance assumptions.
- [Purchase here.](https://a.co/d/eTPTooh) — Those Who Swift · Issue 236 — Tutorial · Topics: Concurrency · Developer Community & Business · Testing
  **Published:** `2025-10-15`
  **NeKI brief:** Routes to a purchase page rather than technical reading. Useful only as a commercial lead, not as a knowledge-index source.
- [Cultivated Task Cancellation](https://macguru.dev/cultivated-task-cancellation) — SwiftLee Weekly · Issue 293 — Article · Topics: Concurrency · Swift
  **Published:** `2025-10-14T14:14:22.000Z`
  **NeKI brief:** Explains Cultivated Task Cancellation, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [AsyncLifetime](https://github.com/nonameplum/AsyncLifetime) — iOS Dev Tools · iOS Dev Tools: SwiftGitX, AsyncLifetime, Navigator — Source repository · Topics: Concurrency · Developer Career & Practice · Developer Tools
  **Published:** `2025-10-09T16:31:37.747Z`
  **NeKI brief:** AsyncLifetime provides Swift abstractions for asynchronous resource lifetimes. Follow its source for concrete cancellation, cleanup, and ownership semantics, then assess how they interact with Swift concurrency in the target project.
- [AsyncItemProvider - Timing-Safe Async Loading](https://l.fatbobman.com/w0105-08) — Fatbobman’s Swift Weekly · Issue 105 — Article · Topics: Concurrency
  **Published:** `2025-10-06T12:03:37.161Z`
  **NeKI brief:** Provides a Swift Concurrency interface for NSItemProvider. Follow it when bridging callback-based item loading into async workflows while keeping cancellation, type conversion, and provider failure behavior visible.
- [AsyncSequence for Real-Time APIs](https://medium.com/@wesleymatlock/asyncsequence-for-real-time-apis-from-legacy-polling-to-swift-6-elegance-c2b8139c21e0) — Those Who Swift · Issue 234 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `2025-10-01`
  **NeKI brief:** Examines AsyncSequence for Real-Time APIs, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [What is Approachable Concurrency in Xcode 26?](https://www.youtube.com/watch?v=-YPXrXD6sqE) — Those Who Swift · Issue 234 — Video · Topics: Concurrency · Swift · Xcode
  **Published:** `2025-10-01`
  **NeKI brief:** Reviews What is Approachable Concurrency in Xcode 26?. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Zettelkasten for Programmers: Processing Swift Actor Usage Advice in Depth](https://l.fatbobman.com/w0103-02) — Fatbobman’s Swift Weekly · Issue 103 — Article · Topics: Concurrency · Swift
  **Published:** `2025-09-22T12:03:29.428Z`
  **NeKI brief:** Uses a Zettelkasten-style reading of Swift actor guidance to extract concurrency lessons and caveats. Follow it when comparing actor recommendations critically and turning broad advice into explicit isolation decisions for a codebase.
- [Should you opt-in to Swift 6.2's Main Actor isolation?](https://l.fatbobman.com/w0102-02) — Fatbobman’s Swift Weekly · Issue 102 — Article · Topics: Concurrency · Swift
  **Published:** `2025-09-15T12:03:30.479Z`
  **NeKI brief:** Explains Swift 6.2’s main-actor isolation changes and the compiler option that makes default isolation more explicit. Follow it when planning concurrency migrations and measuring how UI isolation affects existing nonisolated code.
- [When should you use an actor?](https://www.massicotte.org/actors) — iOS Dev Weekly · Issue 726 — Article · Topics: Concurrency · Swift
  **Published:** `12th September 2025`
  **NeKI brief:** Matt explores when actors are the right tool in Swift, explaining their unique isolation domain capabilities, why this protection mechanism matters for concurrent programming and outlining the specific conditions that make them the optimal choice.
- [Using MainActor.assumeIsolated to Solve Legacy API Compatibility Issues with Swift 6](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0101?publication_id=843693&post_id=173061745&isFreemail=true&r=21t43r&triedRedirect=true) — Those Who Swift · Issue 231 — Article · Topics: Concurrency · Swift
  **Published:** `2025-09-10`
  **NeKI brief:** Examines Using MainActor.assumeIsolated to Solve Legacy API Compatibility Issues with Swift 6, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Active ReviewSE-0490Environment Constrained Shared Libraries](https://github.com/apple/swift-evolution/blob/main/proposals/0490-environment-constrained-shared-libraries.md) — SwiftLee Weekly · Issue 288 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-09-09T18:49:30.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Returned For RevisionSE-0490Environment Constrained Shared Libraries. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [When should you use an actor?](https://l.fatbobman.com/w0101-01) — Fatbobman’s Swift Weekly · Issue 101 — Article · Topics: Concurrency · Swift
  **Published:** `2025-09-08T12:03:42.721Z`
  **NeKI brief:** Explains when Swift actors are appropriate for protecting shared mutable state and when they add unnecessary isolation. Follow it to distinguish data-race safety from broader architectural questions about ownership, synchronization, and performance.
- [Subprocess](https://l.fatbobman.com/w0101-07) — Fatbobman’s Swift Weekly · Issue 101 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `2025-09-08T12:03:42.721Z`
  **NeKI brief:** Provides Swift Subprocess as a cross-platform package for spawning processes from Swift. Follow it when replacing platform-specific process-launch code and reviewing argument handling, output capture, and portability requirements.
- [curved edges](https://furbo.org/2025/08/17/liquid-glass-why) — iOS Dev Weekly · Issue 725 — Article · Topics: Concurrency
  **Published:** `5th September 2025`
  **NeKI brief:** Explores why Liquid Glass matters in Apple-platform UI. Useful for evaluating visual-system changes in terms of hierarchy, interaction, and platform behavior rather than decoration alone.
- [What’s New in Swift 6.2 (Beyond Concurrency Updates)](https://www.youtube.com/watch?v=0hI_4OWN31o) — Those Who Swift · Issue 230 — Video · Topics: Concurrency · Swift
  **Published:** `2025-09-03`
  **NeKI brief:** Reviews What’s New in Swift 6.2 (Beyond Concurrency Updates). Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Debugging Swift Concurrency: "Am I on the Main Actor?" (Not the Main Thread)](https://www.swiftyplace.com/blog/debugging-swift-concurrency) — SwiftLee Weekly · Issue 287 — Article · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-09-02T14:17:18.000Z`
  **NeKI brief:** Explains how to determine whether Swift code runs on the MainActor rather than merely the main thread. Use it to diagnose isolation mistakes and validate actor assumptions during concurrency debugging.
- [Pragma Conference](https://www.pragmaconference.com/speakers.html) — SwiftLee Weekly · Issue 287 — Article · Topics: Concurrency · Cross-Platform & Web · Developer Community & Business
  **Published:** `2025-09-02T14:17:18.000Z`
  **NeKI brief:** Describes Pragma Conference, providing the event-specific information needed to identify its Apple-platform community context.
- [Discussion on SwiftData’s ModelActor](https://l.fatbobman.com/w0100-04) — Fatbobman’s Swift Weekly · Issue 100 — Article · Topics: Concurrency · Swift · SwiftData
  **Published:** `2025-09-01T12:03:36.183Z`
  **NeKI brief:** Examines why SwiftData’s ModelActor can feel surprising and where its isolation model complicates persistence design. Follow it when reviewing actor boundaries, model-container ownership, and concurrency assumptions in SwiftData code.
- [CoreDataEvolution](https://github.com/fatbobman/CoreDataEvolution) — Fatbobman’s Swift Weekly · Issue 100 — Source repository · Topics: Concurrency · Core Data · Persistence & Synchronisation
  **Published:** `2025-09-01T12:03:36.183Z`
  **NeKI brief:** CoreDataEvolution experiments with bringing ModelActor-like concurrency structure to Core Data. Use it when modernizing a Core Data stack while retaining its model and store, especially to centralize context ownership and serialized mutations.
- [Remote’s Global Life-Work Balance Index 2025](https://remote.com/resources/research/global-life-work-balance-index) — Those Who Swift · Issue 228 — Article · Topics: Concurrency · Objective-C & Cocoa
  **Published:** `2025-08-20`
  **NeKI brief:** Presents a global work-life balance index. Useful as organizational context, not as a technical Apple-platform source.
- [How to Work with SwiftData in the Background in Swift 6](https://www.natashatherobot.com/p/swiftdata-background-swift-6) — Those Who Swift · Issue 228 — Article · Topics: AI Development · Swift · SwiftData
  **Published:** `2025-08-20`
  **NeKI brief:** Explains How to Work with SwiftData in the Background in Swift 6, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Swift Sendable: A Practical Guide to Safer Concurrency](https://medium.com/@himalimarasinghe/swift-sendable-a-practical-guide-to-safer-concurrency-88826e44fd6c) — Those Who Swift · Issue 228 — Article · Topics: Concurrency · Swift
  **Published:** `2025-08-20`
  **NeKI brief:** Examines Swift Sendable: A Practical Guide to Safer Concurrency, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Nonisolated Functions Become Nonsending by Default in Swift 6.2](https://docs.swift.org/compiler/documentation/diagnostics/nonisolated-nonsending-by-default) — Those Who Swift · Issue 228 — Article · Topics: Concurrency · Swift
  **Published:** `2025-08-20`
  **NeKI brief:** Documents Swift 6.2’s change making nonisolated functions nonsending by default. Useful for auditing concurrency diagnostics and understanding which isolation or sending annotations must change during migration.
- [3 Swift Concurrency Challenges from the Last 2 Weeks](https://twocentstudios.com/2025/08/12/3-swift-concurrency-challenges-from-the-last-2-weeks) — Those Who Swift · Issue 227 — Article · Topics: Concurrency · Swift
  **Published:** `2025-08-13`
  **NeKI brief:** Presents practical Swift concurrency challenges. Useful for testing isolation, cancellation, and task structure against realistic code rather than relying on simplified examples.
- [Valkey](https://github.com/valkey-io/valkey) — Fatbobman’s Swift Weekly · Issue 97 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-08-11T12:04:06.619Z`
  **NeKI brief:** Valkey is a BSD-licensed, Redis-compatible high-performance key-value store forked from Redis 7.2.4. Use it when server-side caching or queues need Redis protocol compatibility without the later Redis licensing model.
- [valkey-swift](https://github.com/valkey-io/valkey-swift) — Fatbobman’s Swift Weekly · Issue 97 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-08-11T12:04:06.619Z`
  **NeKI brief:** valkey-swift is the official Swift-concurrency client for Valkey. Use it when a server-side Swift service needs asynchronous commands against a Redis-compatible store with library-managed connection and protocol handling.
- [Swift Concurrency: Part 1](https://www.nsvasilev.com/posts/swift-concurrency-part-1) — Those Who Swift · Issue 226 — Article · Topics: Concurrency · Foundation & Data Formats · Swift
  **Published:** `2025-08-06`
  **NeKI brief:** Examines Swift Concurrency: Part 1, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [apple/swift-async-algorithms: Async Algorithms for Swift](https://github.com/apple/swift-async-algorithms) — SwiftLee Weekly · Issue 283 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-08-05T17:17:03.000Z`
  **NeKI brief:** swift-async-algorithms adds reusable asynchronous sequence operators and utilities for Swift concurrency. Use it when async/await code needs throttling, merging, buffering, or other stream composition without reintroducing a full Combine pipeline.
- [Swift Concurrency Course](https://www.avanderlee.com/swift-concurrency-course-swift-6-migration) — iOS Dev Weekly · Issue 720 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `1st August 2025`
  **NeKI brief:** Presents swift concurrency course for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [GitHub repository](https://github.com/AvdLee/CoreDataBestPractices) — SwiftLee Weekly · Issue 282 — Source repository · Topics: Core Data · Developer Tools · Persistence & Synchronisation
  **Published:** `2025-07-29T14:14:45.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for GitHub repository. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [SwiftPostgresClient](https://github.com/willtemperley/swift-postgres-client) — iOS Dev Tools · iOS Dev Tools: XCFolder, Mocking Star, SwiftPostgresClient — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-07-24T17:41:16.681Z`
  **NeKI brief:** swift-postgres-client supplies a pure-Swift PostgreSQL client, exposing database connectivity without requiring a C driver wrapper. Useful for evaluating async database access in Swift services while checking pooling, TLS, and query-lifecycle needs.
- [ImplementedSE-0470Global-actor isolated conformances](https://github.com/apple/swift-evolution/blob/main/proposals/0470-isolated-conformances.md) — SwiftLee Weekly · Issue 281 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-07-22T14:08:43.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0470Global-actor isolated conformances. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Writing a macOS Finder "action" Extension with Swift 6 Concurrency](https://cmsj.net/2025/05/23/finder-action-swift6.html) — Fatbobman’s Swift Weekly · Issue 94 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `2025-07-21T12:02:54.857Z`
  **NeKI brief:** Shows a macOS Finder action extension that bridges synchronous system callbacks into Swift 6 concurrency. Use it when adapting callback-based extension points while preserving correct actor isolation and completion timing.
- [Chris Jones](https://cmsj.net/author/chris-jones.html) — Fatbobman’s Swift Weekly · Issue 94 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `2025-07-21T12:02:54.857Z`
  **NeKI brief:** Provides contextual background on Chris Jones, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [Active ReviewSE-0466Control default actor isolation inference](https://github.com/apple/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md) — SwiftLee Weekly · Issue 280 — Source repository · Topics: AI Development · Concurrency · Swift
  **Published:** `2025-07-15T14:13:29.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Active ReviewSE-0466Control default actor isolation inference. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Using WebKit to Load Web Content in SwiftUI](https://www.artemnovichkov.com/blog/using-webkit-to-load-web-content-in-swiftui) — Those Who Swift · Issue 222 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2025-07-10`
  **NeKI brief:** Artem explores the new WebView and WebPage APIs demonstrating how to integrate web views, handle loading states, and save content as snapshots, all with SwiftUI.
- [Diagnostics](https://github.com/wetransfer/diagnostics) — SwiftLee Weekly · Issue 278 — Source repository · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2025-07-01T14:14:53.000Z`
  **NeKI brief:** Points to Diagnostics, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [NIOFileSystem](https://github.com/apple/swift-nio/tree/main/Sources/NIOFileSystem) — SwiftLee Weekly · Issue 278 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-07-01T14:14:53.000Z`
  **NeKI brief:** Points to NIOFileSystem, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [this thread](https://forums.swift.org/t/task-safe-way-to-write-a-file-asynchronously/54639) — SwiftLee Weekly · Issue 278 — Article · Topics: Concurrency · Swift
  **Published:** `2025-07-01T14:14:53.000Z`
  **NeKI brief:** Discusses this thread, extracting concrete engineering practices and trade-offs that Apple-platform developers can apply when evaluating this workflow.
- [📦 How to set up a Swift Package registry](https://albertodebortoli.com/2025/06/06/how-to-setup-a-swift-package-registry-in-artifactory) — iOS CI Newsletter · Issue 71 — Article · Topics: Concurrency · Swift · Swift Package Manager
  **Published:** `2025-06-30T00:00:00.000Z`
  **NeKI brief:** Walks through how to set up a Swift Package registry, with practical context for Concurrency and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [what you’re looking for](https://www.massicotte.org/default-isolation-swift-6_2) — iOS Dev Weekly · Issue 715 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `20th June 2025`
  **NeKI brief:** Explains Default isolation with Swift 6.2, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Task Closure Lifecycle in Swift Explained (vs Regular Closures)](https://www.youtube.com/watch?v=_0r7VL69l7I) — Those Who Swift · Issue 217 — Video · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `2025-06-18`
  **NeKI brief:** Reviews Task Closure Lifecycle in Swift Explained (vs Regular Closures). Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [ImplementedSE-0468`Hashable` conformance for `Async(Throwing)Stream.Continuation`](https://github.com/apple/swift-evolution/blob/main/proposals/0468-async-stream-continuation-hashable-conformance.md) — SwiftLee Weekly · Issue 276 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0468`Hashable` conformance for `Async(Throwing)Stream.Continuation`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Apple Intelligence APIs](https://alexanderlogan.co.uk/blog/wwdc25/01-apple-intelligence) — Fatbobman’s Swift Weekly · Issue 88 — Article · Topics: AI Development · Apple Platform Ecosystem · Concurrency
  **Published:** `2025-06-12T02:52:10.753Z`
  **NeKI brief:** The first part of a Foundation Models overview maps Apple Intelligence APIs relevant to app developers. Use it to orient implementation research, then cross-check model availability, privacy, and entitlement details against current Apple material.
- [The evolution of native engineering at Tripadvisor: Part 1](https://medium.com/tripadvisor/the-evolution-of-native-engineering-at-tripadvisor-part-1-577cc0e36ec8) — SwiftUI Weekly · SwiftUI Weekly - Issue #217 — Article · Topics: Architecture · Composable Architecture · Concurrency
  **Published:** `2025-06-02T12:56:10.176Z`
  **NeKI brief:** Traces Tripadvisor's evolution of native mobile engineering and organizational architecture. Useful as large-team context for evaluating ownership, platform investment, and migration strategy alongside SwiftUI-specific decisions.
- [AcceptedSE-0471Improved Custom SerialExecutor isolation checking for Concurrency Runtime](https://github.com/apple/swift-evolution/blob/main/proposals/0471-SerialExecutor-isIsolated.md) — SwiftLee Weekly · Issue 272 — Source repository · Topics: App Services & Extensions · Swift · Testing
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0471Improved Custom SerialExecutor isolation checking for Concurrency Runtime. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [AsyncExtensions](https://github.com/sideeffect-io/AsyncExtensions) — SwiftLee Weekly · Issue 272 — Source repository · Topics: Combine & Reactive Programming · Concurrency · Developer Tools
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Points to AsyncExtensions, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [Building a Serial Task Executor in Swift](https://iosdevlibrary.com/building-a-serial-task-executor-in-swift) — Those Who Swift · Issue 214 — Article · Topics: Concurrency · Swift
  **Published:** `2025-05-15`
  **NeKI brief:** Builds a serial task executor in Swift for ordering asynchronous work. Use it when a feature needs one-at-a-time execution, checking cancellation, failure propagation, fairness, and actor isolation instead of relying on incidental task ordering.
- [Concurrency-Safe Testing in Swift 6.1 with @TaskLocal and Test Scoping](https://www.mobiledevdiary.com/posts/concurency-safe-testing-in-swift-6-1) — SwiftLee Weekly · Issue 271 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Explains Concurrency-Safe Testing in Swift 6.1 with @TaskLocal and Test Scoping, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [ImplementedSE-0461Run nonisolated async functions on the caller's actor by default](https://github.com/apple/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) — SwiftLee Weekly · Issue 271 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0461Run nonisolated async functions on the caller's actor by default. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0484Allow Additional Arguments to `@dynamicMemberLookup` Subscripts](https://github.com/apple/swift-evolution/blob/main/proposals/0484-allow-additional-args-to-dynamicmemberlookup-subscripts.md) — SwiftLee Weekly · Issue 271 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Records Active ReviewSE-0484Allow Additional Arguments to `@dynamicMemberLookup` Subscripts, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Start a free 14-day trial ->](https://teams.rocketsim.app/signup/trial) — SwiftLee Weekly · Issue 271 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2025-05-13T09:07:48.000Z`
  **NeKI brief:** Introduces Start a free 14-day trial -> as a developer resource or service relevant to Swift and Apple-platform work. Use it to assess the stated workflow or offering, checking scope, pricing, access requirements, and technical fit before relying on it.
- [Test Scoping Traits](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0007-test-scoping-traits.md) — Fatbobman’s Swift Weekly · Issue 82 — Source repository · Topics: Concurrency · Swift · Testing
  **Published:** `2025-05-05T12:02:30.935Z`
  **NeKI brief:** Proposes Swift Testing scoping traits that use TaskLocal context to establish isolated setup and teardown behavior. Follow it when async tests need predictable per-test environment control without global mutable configuration.
- [withValue](https://github.com/pointfreeco/swift-concurrency-extras/blob/main/Sources/ConcurrencyExtras/LockIsolated.swift) — Fatbobman’s Swift Weekly · Issue 82 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-05-05T12:02:30.935Z`
  **NeKI brief:** LockIsolated wraps mutable state behind a lock, but separate get and set operations do not make read-modify-write atomic. Use it to study why a single locked mutation closure is safer than exposing individual synchronized accessors.
- [ImplementedSE-0463Import Objective-C completion handler parameters as `@Sendable`](https://github.com/apple/swift-evolution/blob/main/proposals/0463-sendable-completion-handlers.md) — SwiftLee Weekly · Issue 269 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-04-29T14:18:33.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0463Import Objective-C completion handler parameters as `@Sendable`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Using singletons in Swift 6](https://www.donnywals.com/using-singletons-in-swift-6?ref=createwithswift.com) — Create with Swift · Issue 58 — Article · Topics: Concurrency · Swift
  **Published:** `2025-04-25T15:00:38.000Z`
  **NeKI brief:** Revisits singleton state under Swift 6 concurrency checking, including isolation and Sendable implications. Useful for deciding whether a shared instance is safe or should become an injected actor-owned dependency.
- [Swift Actors: What Are They For?](https://blog.egesucu.com.tr/swift-actors-what-are-they-for-fd40b4264d9a) — iOS Dev Weekly · Issue 709 — Article · Topics: Concurrency · Swift
  **Published:** `25th April 2025`
  **NeKI brief:** Examines Swift Actors: What Are They For? Basics, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Is There A Better AsyncButton?](https://captainswiftui.substack.com/p/is-there-a-better-asyncbutton?triedRedirect=true) — Those Who Swift · Issue 211 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2025-04-24`
  **NeKI brief:** Compares AsyncButton designs for loading, cancellation, and repeated taps in SwiftUI. Useful when standardizing asynchronous action controls and deciding which state transitions belong in the button versus its caller.
- [Swift Testing Challenge: Can You Refactor This?](https://www.mobiledevdiary.com/posts/swift-testing-challange-can-you-refactor-this) — Those Who Swift · Issue 211 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2025-04-24`
  **NeKI brief:** Examines Swift Testing Challenge: Can You Refactor This?, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [swiftlang/swift-subprocess: Subprocess is a cross-platform package for spawning processes in Swift.](https://github.com/swiftlang/swift-subprocess) — SwiftLee Weekly · Issue 268 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Swift
  **Published:** `2025-04-22T13:40:18.000Z`
  **NeKI brief:** swift-subprocess modernizes launching and interacting with child processes through Swift concurrency. Use it for scripts and tools that need structured stdin, stdout, cancellation, and exit-status handling beyond Foundation's older Process API.
- [SwiftUI Alert Guide + Code Examples](https://www.avanderlee.com/swiftui/swiftui-alert-presenting?ref=createwithswift.com) — Create with Swift · Issue 56 — Article · Topics: Swift · SwiftUI
  **Published:** `2025-04-11T15:33:31.000Z`
  **NeKI brief:** Builds SwiftUI alerts from state, including dynamic messages, multiple actions, and reusable error presentation. The patterns clarify how presentation state should be modeled so alerts do not race with view updates.
- [Server-Side Swift… Served From The Client-Side](https://captainswiftui.substack.com/p/server-side-swift-served-from-the) — Those Who Swift · Issue 209 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2025-04-09`
  **NeKI brief:** Explores serving server-side Swift concepts from a client-side Swift perspective. Useful for understanding where shared language helps and where deployment, networking, and runtime boundaries remain distinct.
- [Working With The task Modifier In SwiftUI](https://serialcoder.dev/text-tutorials/swiftui/working-with-the-task-modifier-in-swiftui) — Those Who Swift · Issue 209 — Tutorial · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2025-04-09`
  **NeKI brief:** Examines Working With The task Modifier In SwiftUI, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Building a Business on Swift on the Server, Vapor & Open Source - Tim Condon](https://share.transistor.fm/s/941efac7) — SwiftLee Weekly · Issue 266 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2025-04-08T14:10:02.000Z`
  **NeKI brief:** Discusses building a business around server-side Swift, Vapor, and open source in an interview format. Use it for ecosystem and product context rather than as API documentation or implementation guidance.
- [Implementing Task timeout with Swift Concurrency](https://www.donnywals.com/implementing-task-timeout-with-swift-concurrency?ref=createwithswift.com) — Create with Swift · Issue 55 — Article · Topics: Concurrency · Swift
  **Published:** `2025-04-04T15:49:40.000Z`
  **NeKI brief:** A timeout races work against a sleeping task and cancels the loser, giving structured callers a bounded result; cancellation only works if the operation cooperatively checks it.
- [ModelActor is Just Weird](https://www.massicotte.org/model-actor?ref=createwithswift.com) — Create with Swift · Issue 55 — Article · Topics: Concurrency · Swift · SwiftData
  **Published:** `2025-04-04T15:49:40.000Z`
  **NeKI brief:** In this article, Matt shows his journey in understanding how the ModelActor protocol and how Swift Data deals with concurrency in the system.
- [Swift 6.1 Released](https://www.swift.org/blog/swift-6.1-released) — iOS Dev Weekly · Issue 706 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `4th April 2025`
  **NeKI brief:** The community has already shared some excellent insights. If you’re looking to dive deeper, we highly recommend checking out this video by Vincent!
- [Does AsyncStream Replace Combine? No.](https://levelup.gitconnected.com/does-asyncstream-replace-combine-a4fc091a8175) — Those Who Swift · Issue 208 — Article · Topics: Combine & Reactive Programming · Concurrency · Developer Tools
  **Published:** `2025-04-02`
  **NeKI brief:** This article covers the boundary between AsyncStream and Combine. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Await multiple async tasks in Swift](https://swiftwithmajid.com/2025/03/24/awaiting-multiple-async-tasks-in-swift?ref=createwithswift.com) — Create with Swift · Issue 54 — Article · Topics: Concurrency · Swift
  **Published:** `2025-03-28T17:14:20.000Z`
  **NeKI brief:** Explains Swift async let for concurrently starting multiple child tasks and awaiting their results. Use it when parallel work has fixed structure and needs clear cancellation and error propagation.
- [ModelActor is Just Weird](https://www.massicotte.org/model-actor) — Those Who Swift · Issue 207 — Article · Topics: Concurrency · Swift · SwiftData
  **Published:** `2025-03-28`
  **NeKI brief:** In this article, Matt shows his journey in understanding how the ModelActor protocol and how Swift Data deals with concurrency in the system.
- [Refactoring my SwiftUI Navigation Layer to follow the Coordinator Pattern](https://www.tiagohenriques.dev/blog/swiftui-refactor-navigation-layer-using-coordinator-pattern) — SwiftLee Weekly · Issue 263 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2025-03-18T15:01:58.000Z`
  **NeKI brief:** Refactors a SwiftUI navigation layer toward the Coordinator pattern, separating route orchestration from views. Useful for deep-link handling and feature composition when NavigationStack state is spreading across screens.
- [ImplementedSE-0451Raw identifiers](https://github.com/apple/swift-evolution/blob/main/proposals/0451-escaped-identifiers.md) — SwiftLee Weekly · Issue 263 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-03-18T15:01:58.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0451Raw identifiers. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [AcceptedSE-0462Task Priority Escalation APIs](https://github.com/apple/swift-evolution/blob/main/proposals/0462-task-priority-escalation-apis.md) — SwiftLee Weekly · Issue 263 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-03-18T15:01:58.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0462Task Priority Escalation APIs. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0467MutableSpan and MutableRawSpan: delegate mutations of contiguous memory](https://github.com/apple/swift-evolution/blob/main/proposals/0467-MutableSpan.md) — SwiftLee Weekly · Issue 263 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-03-18T15:01:58.000Z`
  **NeKI brief:** Records ImplementedSE-0467MutableSpan and MutableRawSpan: delegate mutations of contiguous memory, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Active ReviewSE-0469Task Naming](https://github.com/apple/swift-evolution/blob/main/proposals/0469-task-names.md) — SwiftLee Weekly · Issue 263 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-03-18T15:01:58.000Z`
  **NeKI brief:** Records ImplementedSE-0469Task Naming, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Synchronous Work](https://www.massicotte.org/synchronous-work) — SwiftLee Weekly · Issue 262 — Article · Topics: Concurrency · Swift
  **Published:** `2025-03-11T15:01:20.000Z`
  **NeKI brief:** Matt delves into the trade-offs between synchronous and asynchronous execution, emphasizing the importance of understanding when and how to use each approach effectively, highlighting the trade-offs between efficiency and complexity when deciding whether to…
- [Synchronous Work](https://www.massicotte.org/synchronous-work?ref=createwithswift.com) — Create with Swift · Issue 51 — Article · Topics: Concurrency · Swift
  **Published:** `2025-03-07T16:16:53.000Z`
  **NeKI brief:** Matt delves into the trade-offs between synchronous and asynchronous execution, emphasizing the importance of understanding when and how to use each approach effectively, highlighting the trade-offs between efficiency and complexity when deciding whether to…
- [a new thread on the Swift Forums](https://forums.swift.org/t/so-is-task-unstructured-or-what/78111) — SwiftLee Weekly · Issue 261 — Article · Topics: Concurrency · Swift
  **Published:** `2025-03-04T15:16:50.000Z`
  **NeKI brief:** Discusses a new thread on the Swift Forums, extracting concrete engineering practices and trade-offs that Apple-platform developers can apply when evaluating this workflow.
- [SE-461 Run nonisolated async functions on the caller's actor by default](https://github.com/swiftlang/swift-evolution/blob/e56820b8eaeb5441ad4b0a4e0132eb501729f291/proposals/0461-async-function-isolation.md) — SwiftLee Weekly · Issue 261 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-03-04T15:16:50.000Z`
  **NeKI brief:** Records SE-461 Run nonisolated async functions on the caller's actor by default, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [sample code](https://github.com/artemnovichkov/ShazamKitExample) — Fatbobman’s Swift Weekly · Issue 73 — Source repository · Topics: Concurrency · Developer Career & Practice · Developer Tools
  **Published:** `2025-03-04T01:25:29.647Z`
  **NeKI brief:** ShazamKitExample demonstrates music recognition with ShazamKit's modern async APIs. Use it to trace recognition-result flow without manually coordinating AVAudioEngine callbacks, then adapt audio capture and permissions to the product's needs.
- [What’s new in Swift 6.1?](https://www.massicotte.org/concurrency-6_1) — iOS Dev Weekly · Issue 701 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `28th February 2025`
  **NeKI brief:** Explains New Concurrency Stuff with 6.1, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Swift 6: What’s New and How to Migrate](https://www.avanderlee.com/concurrency/swift-6-migrating-xcode-projects-packages?ref=createwithswift.com) — Create with Swift · Issue 49 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `2025-02-21T16:30:25.000Z`
  **NeKI brief:** Explains the goals and major changes of Swift 6 and lays out an incremental migration path for Xcode projects and Swift packages.
- [Yielding and debouncing in Swift Concurrency](https://swiftwithmajid.com/2025/02/18/yielding-and-debouncing-in-swift-concurrency?ref=createwithswift.com) — Create with Swift · Issue 49 — Article · Topics: Concurrency · Swift
  **Published:** `2025-02-21T16:30:25.000Z`
  **NeKI brief:** Explains yielding and debouncing techniques with Swift concurrency, showing how tasks can cooperate and suppress redundant work. Follow it for search, input, or event pipelines where cancellation, scheduling fairness, and latest-value behavior must be explicit.
- [Introducing gRPC Swift 2](https://www.swift.org/blog/grpc-swift-2) — Those Who Swift · Issue 202 — Article · Topics: Concurrency · Swift
  **Published:** `2025-02-19`
  **NeKI brief:** Introduces gRPC Swift 2. Useful for evaluating generated client/server boundaries, transport choices, and compatibility when adopting gRPC in a Swift service or app.
- [Task Cancellation in Swift Concurrency](https://swiftwithmajid.com/2025/02/11/task-cancellation-in-swift-concurrency?ref=createwithswift.com) — Create with Swift · Issue 4 — Article · Topics: Concurrency · Swift
  **Published:** `2025-02-14T16:00:59.000Z`
  **NeKI brief:** Demonstrates cooperative task cancellation in Swift, including checking cancellation and stopping asynchronous work promptly. Useful for preventing stale network or search results from continuing after a view disappears.
- [The Next Chapter in Swift Build TechnologiesSwift continues to grow in popularity as a cross-platform language supporting a wide variety of use cases, with support on a variety of embedded devices, form factors that encompass wearables to server, and a wide variety of operating systems. As Swift expands, there’s value in investing in matching cross-platform build tools that provide a powerful, consistent, and flexible experience across the ecosystem.Swift.orgApple Inc.](https://www.swift.org/blog/the-next-chapter-in-swift-build-technologies?ref=createwithswift.com) — Create with Swift · Issue 47 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `2025-02-07T16:00:24.000Z`
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [Mastering TaskGroups in Swift](https://swiftwithmajid.com/2025/02/04/mastering-task-groups-in-swift?ref=createwithswift.com) — Create with Swift · Issue 47 — Article · Topics: Concurrency · Swift
  **Published:** `2025-02-07T16:00:24.000Z`
  **NeKI brief:** Uses task groups to fan out dynamic child work, collect results, and propagate cancellation. Useful for concurrent aggregation where the number of operations is known only at runtime.
- [The Swift Concurrency Glossary](https://www.massicotte.org/concurrency-glossary) — iOS Dev Weekly · Issue 697 — Article · Topics: Concurrency · Swift
  **Published:** `31st January 2025`
  **NeKI brief:** Presents the swift concurrency glossary for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SwiftData CRUD Operations with ModelActor](https://brightdigit.com/tutorials/swiftdata-crud-operations-modelactor) — Those Who Swift · Issue 198 — Tutorial · Topics: Concurrency · Swift · SwiftData
  **Published:** `2025-01-23`
  **NeKI brief:** Examines SwiftData CRUD Operations with ModelActor, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Solving “Main actor-isolated property can not be referenced from a Sendable closure” in Swift](https://www.donnywals.com/solving-main-actor-isolated-property-can-not-be-referenced-from-a-sendable-closure-in-swift?ref=createwithswift.com) — Create with Swift · Issue 44 — Article · Topics: Concurrency · Swift
  **Published:** `2025-01-17T16:05:04.000Z`
  **NeKI brief:** Diagnoses the compiler error caused by accessing main-actor-isolated state from a Sendable closure and presents isolation-aware fixes. Use it when migrating Swift concurrency code, choosing capture strategies, and preserving actor boundaries rather than silencing diagnostics.
- [Migrating from the Outside in](https://www.massicotte.org/outside-in-migration) — Those Who Swift · Issue 197 — Article · Topics: Concurrency · Personal Essays · Swift
  **Published:** `2025-01-17`
  **NeKI brief:** Explores an outside-in migration approach. Useful for planning incremental architectural change from user-facing behavior inward while keeping intermediate states testable and shippable.
- [Adopting Swift 6 across the app codebase](https://swiftwithmajid.com/2025/01/07/adopting-swift6-across-the-app-codebase?ref=createwithswift.com) — Create with Swift · Issue 43 — Article · Topics: Concurrency · Swift
  **Published:** `2025-01-10T16:30:02.000Z`
  **NeKI brief:** Describes a staged approach to adopting Swift 6 across an existing app, including strict concurrency diagnostics and incremental remediation. Useful for planning migration work by ownership boundary, measuring warning debt, and keeping delivery possible during the transition.
- [Tabnine](https://www.tabnine.com/) — iOS Dev Tools · iOS Dev Tools: Finch, Swift-mod, Nimble — Article · Topics: AI Development · Concurrency · Testing
  **Published:** `2025-01-02T17:37:26.914Z`
  **NeKI brief:** Tabnine provides AI-assisted code completion and developer productivity tooling. Follow its materials for concrete editor and model-assisted workflows, while checking privacy, provider, and code-handling boundaries.
- [SwiftUI Button: Custom Styles, Variants, and Best Practices](https://www.avanderlee.com/swiftui/swiftui-button-styles?ref=createwithswift.com) — Create with Swift · Issue 41 — Article · Topics: Swift · SwiftUI
  **Published:** `2024-12-20T16:00:23.000Z`
  **NeKI brief:** Builds reusable ButtonStyle implementations and shows how role, pressed state, and environment values influence rendering. It helps centralize interaction design while retaining SwiftUI’s accessibility and hit-testing behavior.
- [focus areas](https://forums.swift.org/t/swift-language-focus-areas-heading-into-2025/76611) — Fatbobman’s Swift Weekly · Issue 62 — Article · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2024-12-16T12:01:20.048Z`
  **NeKI brief:** Records Swift language focus areas heading into 2025, including concurrency adoption concerns. Follow it for roadmap context when prioritizing migration work and interpreting which language friction the core team considers material.
- [vision document](https://github.com/hborla/swift-evolution/blob/approachable-concurrency-vision/visions/approachable-concurrency.md) — Fatbobman’s Swift Weekly · Issue 62 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2024-12-16T12:01:20.048Z`
  **NeKI brief:** The approachable-concurrency vision frames migration barriers and proposed defaults for making isolation easier to adopt. Use it to connect compiler diagnostics and project settings with a staged Swift 6 concurrency rollout.
- [Concurrency Step-by-Step: Reading from Storage](https://www.massicotte.org/step-by-step-reading-from-storage?ref=createwithswift.com) — Create with Swift · Issue 40 — Article · Topics: Concurrency · Swift
  **Published:** `2024-12-13T16:30:39.000Z`
  **NeKI brief:** Matt offers a step-by-step guide to handling concurrent data storage operations in Swift, focusing on common challenges and best practices explaining how to properly manage data access across different threads while maintaining type safety.
- [platform channels](https://docs.flutter.dev/platform-integration/platform-channels) — iOS Dev Weekly · Issue 691 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `13th December 2024`
  **NeKI brief:** “One thing I really want to drive home is that this is not rocket science. I’ve not done anything half as clever as the Swift team has with C++ and Java interoperability. FlutterSwift is just a few thousand lines of structured concurrency glue around Flutter…
- [Be careful wrapping a throwing function in a Task](https://www.swiftwithvincent.com/blog/be-careful-wrapping-a-throwing-function-in-a-task) — SwiftLee Weekly · Issue 249 — Article · Topics: Concurrency · Swift
  **Published:** `2024-12-10T13:47:59.000Z`
  **NeKI brief:** Explains Be careful wrapping a throwing function in a Task, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Concurrency Step-by-Step: Reading from Storage](https://www.massicotte.org/step-by-step-reading-from-storage) — iOS Dev Weekly · Issue 690 — Article · Topics: Concurrency
  **Published:** `6th December 2024`
  **NeKI brief:** Matt offers a step-by-step guide to handling concurrent data storage operations in Swift, focusing on common challenges and best practices explaining how to properly manage data access across different threads while maintaining type safety.
- [SwiftLee](https://www.avanderlee.com/swift-testing/require-macro?ref=ioscodereview.com) — iOS Code Review · Issue 74 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** Explains #require as Swift Testing’s throwing precondition for setup and optional unwrapping, contrasting its fail-fast behavior with #expect and showing how failure messages retain useful source context.
- [MacWhisper: Transcribe audio files into text with OpenAI](https://goodsnooze.gumroad.com/l/macwhisper) — SwiftLee Weekly · Issue 248 — Article · Topics: AI Development · Concurrency · Swift
  **Published:** `2024-12-03T14:26:41.000Z`
  **NeKI brief:** Explains MacWhisper: Transcribe audio files into text with OpenAI, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [That's possible!](https://getsponsy.com/my/swiftlee-weekly-newsletter) — SwiftLee Weekly · Issue 248 — Article · Topics: Concurrency · Swift
  **Published:** `2024-12-03T14:26:41.000Z`
  **NeKI brief:** Discusses get your link in front of my audience, providing concrete engineering context that Apple-platform developers can use when evaluating the referenced workflow.
- [Find out in this interview I've had with Firm24](https://www.firm24.com/ondernemersverhalen/swiftlee) — SwiftLee Weekly · Issue 248 — Article · Topics: Concurrency · Swift
  **Published:** `2024-12-03T14:26:41.000Z`
  **NeKI brief:** Discusses Find out in this interview I've had with Firm24, providing concrete engineering context that Apple-platform developers can use when evaluating the referenced workflow.
- [Secrets to Success With @MainActor](https://www.hackingwithswift.com/quick-start/concurrency/how-to-use-mainactor-to-run-code-on-the-main-queue?ref=ioscodereview.com) — iOS Code Review · Issue 73 — Article · Topics: App Services & Extensions · Concurrency · Observation & State Management
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Examines this article by Paul Hudson in the context of Concurrency and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [More Secrets to Success With @MainActor](https://www.avanderlee.com/swift/mainactor-dispatch-main-thread?ref=ioscodereview.com) — iOS Code Review · Issue 73 — Article · Topics: Concurrency · Swift
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Clarifies that MainActor isolation expresses UI-thread access but does not make every operation globally synchronous. Examples contrast annotating declarations, hopping with MainActor.run, and avoiding unnecessary main-thread work.
- [MainActor usage in Swift explained to dispatch to the main thread](https://www.avanderlee.com/swift/mainactor-dispatch-main-thread?ref=createwithswift.com) — Create with Swift · Issue 36 — Article · Topics: Concurrency · Swift
  **Published:** `2024-11-15T15:53:25.000Z`
  **NeKI brief:** Clarifies that MainActor isolation expresses UI-thread access but does not make every operation globally synchronous. Examples contrast annotating declarations, hopping with MainActor.run, and avoiding unnecessary main-thread work.
- [ImplementedSE-0449Allow `nonisolated` to prevent global actor inference](https://github.com/apple/swift-evolution/blob/main/proposals/0449-nonisolated-for-global-actor-cutoff.md) — SwiftLee Weekly · Issue 245 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2024-11-12T19:03:27.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0449Allow `nonisolated` to prevent global actor inference. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Being Sendable with SwiftData](https://brightdigit.com/tutorials/swiftdata-sendable?issue=057) — Fatbobman’s Swift Weekly · Issue 57 — Tutorial · Topics: Concurrency · Swift · SwiftData
  **Published:** `2024-11-11T12:03:02.180Z`
  **NeKI brief:** Explains Sendable boundaries around SwiftData models and persistence access. Use it when concurrency checking exposes non-Sendable model crossings and you need to decide where actors or value projections belong.
- [How to Use URLSession with Async/Await for Network Requests in Swift](https://www.avanderlee.com/concurrency/urlsession-async-await-network-requests-in-swift?ref=createwithswift.com) — Create with Swift · Issue 35 — Article · Topics: Concurrency · Networking · Swift
  **Published:** `2024-11-08T16:05:59.000Z`
  **NeKI brief:** Builds URLSession requests with async/await, HTTP validation, decoding, and typed error handling without third-party networking frameworks. The sequence provides a concrete baseline for deciding where retries and cancellation belong.
- [Problematic Patterns in Swift Concurrency](https://www.massicotte.org/problematic-patterns) — SwiftLee Weekly · Issue 244 — Article · Topics: Concurrency · Swift
  **Published:** `2024-11-05T21:06:10.000Z`
  **NeKI brief:** Explains Problematic Patterns in Swift Concurrency, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [How to listen for property changes in an @Observable class using AsyncStreams](https://www.polpiella.dev/observable-property-changes?ref=createwithswift.com) — Create with Swift · Issue 31 — Article · Topics: Concurrency · Observation & State Management · Swift
  **Published:** `2024-10-11T15:30:29.000Z`
  **NeKI brief:** AsyncStream can bridge Observation changes into an async consumer, replacing ObservableObject publishers while preserving cancellation and backpressure decisions. The comparison clarifies when a stream should be scoped to a task and when direct observation is simpler.
- [Announcing Swift 6](https://www.swift.org/blog/announcing-swift-6) — iOS Dev Weekly · Issue 679 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `20th September 2024`
  **NeKI brief:** Presents announcing swift 6 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Hummingbird 2](https://forums.swift.org/t/hummingbird-2/74535) — iOS Dev Weekly · Issue 678 — Article · Topics: Concurrency · Swift
  **Published:** `13th September 2024`
  **NeKI brief:** Presents hummingbird 2 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Concurrency in detail](https://www.massicotte.org/step-by-step-network-request?ref=ioscodereview.com) — iOS Code Review · Issue 70 — Article · Topics: Concurrency · Swift
  **Published:** `2024-09-02T10:30:09.000Z`
  **NeKI brief:** Presents a network request for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Beautiful async buttons](https://github.com/Dean151/ButtonKit?ref=ioscodereview.com) — iOS Code Review · Issue 70 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `2024-09-02T10:30:09.000Z`
  **NeKI brief:** Provides the source and change history for Beautiful async buttons, relevant to Concurrency and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Concurrency Step-by-Step: A Network Request](https://www.massicotte.org/step-by-step-network-request) — iOS Dev Weekly · Issue 674 — Article · Topics: Concurrency · Swift
  **Published:** `16th August 2024`
  **NeKI brief:** Presents a network request for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [making concurrency mistakes](https://www.massicotte.org/mistakes-with-concurrency) — iOS Dev Weekly · Issue 674 — Article · Topics: Concurrency · Swift
  **Published:** `16th August 2024`
  **NeKI brief:** Presents making concurrency mistakes for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Non-Sendable types are cool too you know](https://www.massicotte.org/non-sendable) — iOS Dev Weekly · Issue 672 — Article · Topics: Concurrency · Testing
  **Published:** `2nd August 2024`
  **NeKI brief:** Presents non-sendable types are cool too you know for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [The Full Async/Await Toolkit](https://www.emergetools.com/blog/posts/swift-async-await-the-full-toolkit) — iOS Dev Weekly · Issue 672 — Article · Topics: Concurrency · Swift
  **Published:** `2nd August 2024`
  **NeKI brief:** Jacob explains various concurrency tools available in Swift including both theoretical explanations and practical examples to demonstrate how and when to use them.
- [Quick and Nimble](https://github.com/Quick/Nimble) — iOS CI Newsletter · Issue 47 — Source repository · Topics: AI Development · Concurrency · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Provides the public source repository for Nimble. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Async await in Swift: The Full Toolkit](https://www.emergetools.com/blog/posts/swift-async-await-the-full-toolkit?ref=createwithswift.com) — Create with Swift · Issue 23 — Article · Topics: Concurrency · Swift
  **Published:** `2024-07-26T15:00:26.000Z`
  **NeKI brief:** Jacob explains various concurrency tools available in Swift including both theoretical explanations and practical examples to demonstrate how and when to use them.
- [Why macOS Development is Perfect for Indie DevelopersLearn from the experiences of a successful macOS app developer and gain the confidence to dive into creating your own Mac applications.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/swiftui/macos-development-powerful-utilities?ref=createwithswift.com) — Create with Swift · Issue 22 — Article · Topics: macOS & AppKit · Swift · SwiftUI
  **Published:** `2024-07-19T16:00:03.000Z`
  **NeKI brief:** Describes macOS utility opportunities, lifecycle differences, and distribution considerations learned from shipping indie apps. It is useful for evaluating a Mac companion product where desktop capabilities can justify a separate target.
- [😱 Vulnerabilities found in CocoaPods](https://www.evasec.io/blog/eva-discovered-supply-chain-vulnerabities-in-cocoapods) — iOS CI Newsletter · Issue 46 — Article · Topics: Concurrency · Objective-C & Cocoa · Security & Privacy
  **Published:** `2024-07-14T00:00:00.000Z`
  **NeKI brief:** Examines Vulnerabilities found in CocoaPods in the context of Concurrency and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Understanding Swift 6 concurrency via evolution proposal analysis](https://www.massicotte.org/concurrency-swift-6-se-0431) — iOS Dev Weekly · Issue 669 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `12th July 2024`
  **NeKI brief:** Presents understanding swift 6 concurrency via evolution proposal analysis for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [JFrog Artifactory](https://jfrog.com/blog/artifactory-your-swift-package-repository) — iOS Dev Weekly · Issue 668 — Article · Topics: Concurrency · Swift
  **Published:** `5th July 2024`
  **NeKI brief:** Presents jfrog artifactory for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [AWS CodeArtifact](https://aws.amazon.com/blogs/aws/new-add-your-swift-packages-to-aws-codeartifact) — iOS Dev Weekly · Issue 668 — Article · Topics: Concurrency · Swift
  **Published:** `5th July 2024`
  **NeKI brief:** Presents aws codeartifact for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Cloudsmith](https://changelog.cloudsmith.com/en/swift-support-is-ga?user_id=60bff76f-1420-48e6-aa72-3f11e3b637cc) — iOS Dev Weekly · Issue 668 — Article · Topics: Concurrency · Swift
  **Published:** `5th July 2024`
  **NeKI brief:** Presents cloudsmith for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Factory](https://github.com/hmlongco/Factory) — iOS Dev Tools · iOS Dev Tools: Anka, Factory, Runme — Source repository · Topics: Architecture · Concurrency · Swift
  **Published:** `2024-07-04T18:41:08.075Z`
  **NeKI brief:** Factory is a Swift dependency-injection container using property wrappers and scoped registrations for SwiftUI and UIKit. Use it when dependency overrides must be concise in previews and tests, while keeping registration ownership visible.
- [@Previewable: Dynamic SwiftUI Previews Made Easy](https://www.avanderlee.com/swiftui/previewable-macro-usage-in-previews?ref=createwithswift.com) — Create with Swift · Issue 17 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2024-06-14T15:15:32.000Z`
  **NeKI brief:** Explains how @Previewable works in Xcode 16 and uses it to make SwiftUI previews interactive without adding preview-only state to production views.
- [playground](https://github.com/twostraws/whats-new-in-swift-6-0) — iOS Dev Weekly · Issue 665 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `14th June 2024`
  **NeKI brief:** Provides an executable Xcode playground for Swift 6 features including complete concurrency checking, typed throws, pack iteration, noncopyable improvements, and 128-bit integers. Use it to experiment alongside the corresponding language overview.
- [Swift Package Manager framework creation in Xcode](https://www.avanderlee.com/swift/creating-swift-package-manager-framework?ref=createwithswift.com) — Create with Swift · Issue 16 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2024-06-07T15:00:34.000Z`
  **NeKI brief:** Creates a Swift package in Xcode and covers Package.swift configuration, platform requirements, dependencies, and local development-package workflows.
- [Concurrency in Swift 6](https://www.massicotte.org/concurrency-swift-6-se-401) — iOS Dev Weekly · Issue 664 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `7th June 2024`
  **NeKI brief:** Presents concurrency in swift 6 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [AsyncImage in SwiftUI: Loading Images from URLs](https://matteomanferdini.com/swiftui-asyncimage) — SwiftUI Weekly · SwiftUI Weekly - Issue #189 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2024-06-04T09:49:38.933Z`
  **NeKI brief:** Explains AsyncImage loading phases, placeholders, and failures in SwiftUI. Useful for simple remote-image screens while clarifying when caching or a dedicated loader is still required.
- [Jogo](https://www.avanderlee.com/swift/chatgpt-code-generation-prompts?ref=createwithswift.com) — Create with Swift · Issue 15 — Article · Topics: AI Development · Swift
  **Published:** `2024-05-31T15:00:03.000Z`
  **NeKI brief:** Presents five prompt patterns for generating Swift code, then stresses supplying context, constraints, and tests so output can be reviewed. Useful as a practical checklist for making AI-assisted coding reproducible rather than speculative.
- [forum thread](https://forums.swift.org/t/standard-vapor-website-drops-1-5-of-requests-even-at-concurrency-of-100/71583) — iOS Dev Weekly · Issue 662 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `24th May 2024`
  **NeKI brief:** Presents forum thread for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Avoid These Common Errors When Switching from UIKit to SwiftUI](https://dev.jeremygale.com/avoid-these-common-errors-when-switching-from-uikit-to-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #187 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2024-05-20T22:04:41.287Z`
  **NeKI brief:** Catalogues common migration mistakes when moving from UIKit to SwiftUI. Useful as a review checklist for state ownership, lifecycle assumptions, and layout translation.
- [Reducing iOS Test execution time with Selective Testing](https://levelup.gitconnected.com/reducing-ios-test-execution-time-with-selective-testing-384879e5f243?issue=031) — Fatbobman’s Swift Weekly · Issue 32 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2024-05-20T12:02:52.341Z`
  **NeKI brief:** Explains selective testing as a way to shorten iOS test feedback cycles by choosing affected tests. Use it to discuss CI optimization, validating its heuristics against the project's dependency graph and failure-reporting needs.
- [Refactoring to TipKit from AppStorage and Custom Views in SwiftUI](https://swiftjectivec.com/Refactoring-TipKit-SwiftUI-From-Appstorage?ref=createwithswift.com) — Create with Swift · Issue 13 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2024-05-17T15:00:52.000Z`
  **NeKI brief:** Moving TipKit state out of AppStorage replaces custom persistence and presentation logic with framework-managed eligibility, but migration must preserve user-facing dismissal behavior.
- [Boost performance with the Accelerate framework](https://getstream.io/blog/accelerate-framework) — iOS Dev Weekly · Issue 661 — Article · Topics: Concurrency · Performance
  **Published:** `17th May 2024`
  **NeKI brief:** Presents boost performance with the accelerate framework for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Refactoring to TipKit from AppStorage and Custom Views](https://www.swiftjectivec.com/refactoring-tipkit-swiftui-from-appstorage) — iOS Dev Weekly · Issue 661 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `17th May 2024`
  **NeKI brief:** Presents refactoring to tipkit from appstorage and custom views for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Concurrency in Swift 6: SE-0418](https://www.massicotte.org/concurrency-swift-6-se-0418) — SwiftUI Weekly · SwiftUI Weekly - Issue #185 — Article · Topics: Concurrency · Swift
  **Published:** `2024-05-06T13:22:31.904Z`
  **NeKI brief:** Explains This is a dense proposal, covering a lot of tricky stuff around the relationships between functions, key paths, and sendability. I’m going to go out on a limb here and say that the changes here won’t affect the majority Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Automerge Swift](https://github.com/automerge/automerge-swift) — Fatbobman’s Swift Weekly · Issue 30 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2024-05-06T12:01:46.954Z`
  **NeKI brief:** Automerge Swift brings CRDT-based document synchronization to Swift. Use it when offline-first collaboration requires mergeable edits and conflict resolution rather than last-write-wins persistence.
- [Subscribing to SwiftData changes outside SwiftUI](https://www.finnvoorhees.com/words/subscribing-to-swiftdata-changes-outside-swiftui) — iOS Dev Weekly · Issue 659 — Article · Topics: Swift · SwiftData · SwiftUI
  **Published:** `3rd May 2024`
  **NeKI brief:** Presents subscribing to swiftdata changes outside swiftui for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Dispatching to the Main thread with MainActor in Swift](https://www.donnywals.com/dispatching-to-the-main-thread-with-mainactor-in-swift?issue=029) — Fatbobman’s Swift Weekly · Issue 29 — Article · Topics: Concurrency · Foundation & Data Formats · Swift
  **Published:** `2024-04-29T12:02:14.611Z`
  **NeKI brief:** Compares dispatching work to the main actor with older main-queue patterns in Swift concurrency. Use it to clarify isolation boundaries and diagnostics, then adapt the examples to the project's strict-concurrency settings.
- [Initializing @MainActor type from a non-isolated context in Swift](https://augmentedcode.io/2024/04/22/initializing-mainactor-type-from-a-non-isolated-context-in-swift?issue=029) — Fatbobman’s Swift Weekly · Issue 29 — Article · Topics: Concurrency · Swift
  **Published:** `2024-04-29T12:02:14.611Z`
  **NeKI brief:** Explains the isolation error that appears when constructing a MainActor type from a nonisolated context. Use it to reason about initialization boundaries and choose an explicit actor hop instead of weakening annotations.
- [How the Swift compiler knows that DispatchQueue.main implies @MainActor](https://oleb.net/2024/dispatchqueue-mainactor?issue=029) — Fatbobman’s Swift Weekly · Issue 29 — Article · Topics: Concurrency · Swift
  **Published:** `2024-04-29T12:02:14.611Z`
  **NeKI brief:** Explains how the compiler recognizes `DispatchQueue.main` and infers `@MainActor` isolation. Use it to diagnose surprising concurrency diagnostics and understand when closure context preserves or loses main-actor guarantees.
- [Bar Chart creation using Swift Charts](https://www.avanderlee.com/swift-charts/bar-chart-creation-using-swift-charts?ref=createwithswift.com) — Create with Swift · Issue 9 — Article · Topics: Swift · SwiftUI
  **Published:** `2024-04-19T15:00:58.000Z`
  **NeKI brief:** Builds a bar chart with Swift Charts by mapping model values to BarMark and configuring axes, labels, and styling. Useful as a concrete starting point for data-driven chart views.
- [Getting Started With Observation Framework in SwiftUI](https://www.avanderlee.com/swiftui/identifiable-protocol-object-identifier?ref=createwithswift.com) — Create with Swift · Issue 8 — Tutorial · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-04-12T15:00:48.000Z`
  **NeKI brief:** Compares stable model identifiers with ObjectIdentifier-based identity in SwiftUI. Useful for understanding how ForEach diffing behaves and why identity must remain stable when rows are updated or reordered.
- [Splitting Up a Monolith](https://ryanashcraft.com/splitting-up-a-monolithic-swift-package) — iOS Dev Weekly · Issue 656 — Article · Topics: Concurrency · Swift
  **Published:** `12th April 2024`
  **NeKI brief:** Presents splitting up a monolith for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [example code](https://github.com/steipete/OSLogTest/blob/master/LoggingTest/ContentView.swift) — iOS Dev Weekly · Issue 656 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `12th April 2024`
  **NeKI brief:** Presents example code for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Building async button in SwiftUI](https://swiftwithmajid.com/2024/03/26/building-async-button-in-swiftui?ref=createwithswift.com) — Create with Swift · Issue 6 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2024-03-29T16:00:49.000Z`
  **NeKI brief:** Builds an async-aware Button abstraction around Swift concurrency, including in-flight state and completion behavior. It centralizes disabling and progress feedback, preventing duplicate taps while leaving cancellation and error presentation to the caller.
- [Swift Isolation Intuition](https://www.massicotte.org/isolation-intuition) — iOS Dev Weekly · Issue 654 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `29th March 2024`
  **NeKI brief:** Presents swift isolation intuition for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [shared mutable state](https://swiftonserver.com/structured-concurrency-and-shared-state-in-swift) — iOS Dev Weekly · Issue 654 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `29th March 2024`
  **NeKI brief:** Presents shared mutable state for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Optionals in Swift explained: 5 things you should know](https://www.avanderlee.com/swift/optionals-in-swift-explained-5-things-you-should-know?ref=createwithswift.com) — Create with Swift · Issue 5 — Article · Topics: Architecture · Swift · Testing
  **Published:** `2024-03-22T16:00:01.000Z`
  **NeKI brief:** Walks through optional binding, map/flatMap, nil coalescing, and optional chaining with contrasting examples. Useful for choosing explicit failure handling instead of piling force unwraps into production code.
- [Global actors in Swift](https://swiftwithmajid.com/2024/03/12/global-actors-in-swift?ref=createwithswift.com) — Create with Swift · Issue 5 — Article · Topics: Concurrency · Swift
  **Published:** `2024-03-22T16:00:01.000Z`
  **NeKI brief:** Explains global actors as a way to serialize access across multiple types, extending actor isolation beyond one instance. This is appropriate for shared domains such as UI state, but overuse can turn unrelated work into a needless serialization bottleneck.
- [Swift concurrency roadmap](https://forums.swift.org/t/swift-concurrency-roadmap/41611?ref=ioscodereview.com) — iOS Code Review · Issue 66 — Article · Topics: Concurrency · Swift
  **Published:** `2024-03-18T13:34:21.000Z`
  **NeKI brief:** Examines Swift concurrency roadmap in the context of Concurrency and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Everything you need to know about Swift 5.10](https://www.donnywals.com/everything-you-need-to-know-about-swift-5-10?ref=createwithswift.com) — Create with Swift · Issue 4 — Article · Topics: Concurrency · Swift
  **Published:** `2024-03-15T16:00:42.000Z`
  **NeKI brief:** Surveys Swift 5.10 language and concurrency changes with practical migration context. Useful as a release overview when maintaining projects across compiler and SDK transitions.
- [the documentation](https://www.swift.org/documentation/concurrency) — iOS Dev Weekly · Issue 652 — Article · Topics: Concurrency · Personal Essays · Swift
  **Published:** `15th March 2024`
  **NeKI brief:** Presents the documentation for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Concurrency Recipes](https://github.com/mattmassicotte/ConcurrencyRecipes) — iOS Dev Weekly · Issue 652 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `15th March 2024`
  **NeKI brief:** Collects practical Swift concurrency examples covering isolation, tasks, actors, and Sendable boundaries. Use the repository as a pattern library, adapting each recipe to current Swift 6 diagnostics and your app’s ownership model.
- [strict concurrency for global variables](https://github.com/apple/swift-evolution/blob/main/proposals/0412-strict-concurrency-for-global-variables.md) — Fatbobman’s Swift Weekly · Issue 22 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2024-03-11T22:00:11.596Z`
  **NeKI brief:** The strict-concurrency proposal addresses global-variable isolation and data-race diagnostics. Follow it when auditing shared mutable state and deciding which globals need actor isolation, Sendable wrappers, or removal.
- [the Swift.org blog](https://www.swift.org/blog/swift-5.10-released) — iOS CI Newsletter · Issue 37 — Article · Topics: Concurrency · Swift
  **Published:** `2024-03-10T00:00:00.000Z`
  **NeKI brief:** Summarises What's new in Swift 5.10 for Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [the work he did with the Thread Sanitizer](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server/issues/2321) — iOS Dev Weekly · Issue 651 — Source repository · Topics: Concurrency · Swift · Swift Package Manager
  **Published:** `8th March 2024`
  **NeKI brief:** Presents the work he did with the thread sanitizer for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [sanitiser switched on today](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server/blob/1e36b0d7bbec844621ecef178773043fed80ea29/Makefile) — iOS Dev Weekly · Issue 651 — Source repository · Topics: Concurrency · Swift · Swift Package Manager
  **Published:** `8th March 2024`
  **NeKI brief:** I chatted about it with Sven, and he suspects that we’re in such good shape because of the work he did with the Thread Sanitizer from some concurrency issues we had last year. The Thread Sanitizer does a similar job to these strict concurrency checks but at…
- [An Introduction to Isolation in Swift](https://www.massicotte.org/intro-to-isolation) — SwiftUI Weekly · SwiftUI Weekly - Issue #178 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2024-03-04T12:24:09.172Z`
  **NeKI brief:** Explores An Introduction to Isolation in Swift with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [Extensions in Swift: How and when to use them](https://www.avanderlee.com/swift/extensions?ref=createwithswift.com) — Create with Swift · Issue 2 — Article · Topics: Swift
  **Published:** `2024-03-01T16:10:00.000Z`
  **NeKI brief:** Shows extensions for grouping protocol conformances and related behavior while warning against hiding core state or creating oversized catch-all files. Useful for deciding when an extension improves cohesion versus scattering implementation.
- [Swift joins Google Summer of Code 2024](https://www.swift.org/blog/swift-google-summer-of-code-2024) — iOS Dev Weekly · Issue 650 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st March 2024`
  **NeKI brief:** Presents swift joins google summer of code 2024 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Swift-related GSoC](https://www.swift.org/gsoc2024) — iOS Dev Weekly · Issue 650 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st March 2024`
  **NeKI brief:** Presents swift-related gsoc for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Swift forums](https://forums.swift.org/c/development/gsoc/98) — iOS Dev Weekly · Issue 650 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st March 2024`
  **NeKI brief:** Presents swift forums for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Periphery](https://github.com/peripheryapp/periphery) — iOS Dev Tools · iOS Dev tools: SwiftUI, Swifty Compiler, Periphery — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `2024-02-29T15:07:10.919Z`
  **NeKI brief:** Periphery statically analyzes Swift projects to find unused declarations and code paths. Use its report to drive cleanup reviews in large codebases, but validate dynamic dispatch, reflection, and externally referenced symbols before removal.
- [Should You Enable Swift’s Complete Concurrency Checking?](https://www.massicotte.org/complete-checking) — iOS Dev Weekly · Issue 648 — Article · Topics: Concurrency · Swift
  **Published:** `16th February 2024`
  **NeKI brief:** Weighs enabling Swift complete concurrency checking, focusing on diagnostics, migration cost, and when stricter compiler enforcement is worth adopting.
- [Asynchronous SwiftUI buttons](https://blog.thomasdurand.fr/story/2024-01-14-asynchronous-swiftui-buttons) — iOS Dev Weekly · Issue 644 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `19th January 2024`
  **NeKI brief:** Explores Asynchronous SwiftUI buttons with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [Can Swift Keep Its Compile-Safe Thread Management Promise?](https://lucasvandongen.dev/swift_actors_and_protocol_extensions.php) — iOS Dev Weekly · Issue 642 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `5th January 2024`
  **NeKI brief:** Presents can swift keep its compile-safe thread management promise? for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [AsyncPhoto for displayng large photos in SwiftUI](https://augmentedcode.io/2023/12/11/asyncphoto-in-swiftui-for-displayng-large-photos) — SwiftUI Weekly · SwiftUI Weekly - Issue #170 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2023-12-11T13:23:19.560Z`
  **NeKI brief:** Implements an AsyncPhoto-style loader that accepts an async data-producing closure instead of only a URL, with placeholder and failure states. Useful when loading large or transformed images while keeping view code asynchronous and testable.
- [AsyncStream in the real world](https://damian.fyi/swift/2023/12/03/asyncstream-in-the-real-world-wrapping-an-apple-photos-callback.html) — iOS Dev Weekly · Issue 639 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `8th December 2023`
  **NeKI brief:** Presents asyncstream in the real world for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Opening SFSafariViewController, cleanly](https://www.avanderlee.com/swiftui/sfsafariviewcontroller-open-webpages-in-app?ref=ioscodereview.com) — iOS Code Review · Issue 61 — Article · Topics: Swift · SwiftUI
  **Published:** `2023-12-07T13:38:43.000Z`
  **NeKI brief:** Wraps SFSafariViewController in UIViewControllerRepresentable so SwiftUI can present an authenticated, in-app browser while retaining Safari's security model. Useful when a web flow should not leave the app context.
- [Distributing Work Between Actors](https://jackmorris.xyz/posts/2023/11/06/distributing-work-between-actors) — iOS Dev Weekly · Issue 636 — Article · Topics: Concurrency · Persistence & Synchronisation
  **Published:** `17th November 2023`
  **NeKI brief:** Presents distributing work between actors for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [samples in the repository](https://github.com/apple/swift-distributed-actors/tree/main/Samples) — iOS Dev Weekly · Issue 631 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `13th October 2023`
  **NeKI brief:** Explains samples in the repository, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [more awaiting merging](https://github.com/apple/swift-distributed-actors/pull/1139) — iOS Dev Weekly · Issue 631 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `13th October 2023`
  **NeKI brief:** Examines Peer-to-peer cluster implementation for Swift Distributed Actors - Another mini sample to show starting two processes and discovery by ktoso · Pull Request #1139 · apple/swift-dist. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Demystifying AttributeGraph Behind SwiftUI](https://kyleye.top/posts/demystify-attributegraph-1) — Fatbobman’s Swift Weekly · Issue 1 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2023-10-09T14:00:25.178Z`
  **NeKI brief:** Investigates SwiftUI update behavior through AttributeGraph internals and debugging observations. Use it to form performance hypotheses about dependency propagation, while treating the implementation details as private and version-sensitive rather than supported API.
- [How async/await works internally in Swift](https://swiftrocks.com/how-async-await-works-internally-in-swift) — Fatbobman’s Swift Weekly · Issue 1 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `2023-10-09T14:00:25.178Z`
  **NeKI brief:** Explains how Swift async/await is implemented internally through continuations, tasks, and runtime scheduling. Follow it to build a mental model for suspension and overhead, while keeping implementation details distinct from supported concurrency APIs.
- [【详细攻略】用英国公司注册苹果开发者账号](https://blog.imjp.uk/uk-apple-dev) — Fatbobman’s Swift Weekly · Issue 1 — Article · Topics: Concurrency
  **Published:** `2023-10-09T14:00:25.178Z`
  **NeKI brief:** Describes registering an Apple Developer account through a UK company structure. Use it only as administrative context when evaluating account setup; verify current enrollment, identity, tax, and legal requirements with Apple and relevant authorities.
- [The Future of Accessing User Location in SwiftUI](https://holyswift.app/the-new-way-to-get-current-user-location-in-swiftu-tutorial) — SwiftUI Weekly · SwiftUI Weekly - Issue #162 — Tutorial · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2023-10-02T11:07:38.791Z`
  **NeKI brief:** Explains Apple “recently” launched the async/await and a lot of old APIs are migrating to this new way of receiving asynchronous updates. Apple then released the AsyncSequence which is a way to continuously listen to an async str Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Crossing the Boundary](https://www.massicotte.org/crossing-the-boundary) — iOS Dev Weekly · Issue 629 — Article · Topics: Concurrency · Swift
  **Published:** `29th September 2023`
  **NeKI brief:** Presents crossing the boundary for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SDWebImage](https://github.com/SDWebImage/SDWebImage) — iOS Dev Tools · 🔨 Introducing Charts, IQKeyboardManager, SDWebImage — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `2023-08-17T12:00:28.327Z`
  **NeKI brief:** SDWebImage provides asynchronous image loading, caching, and decoding for Apple-platform applications. Follow its source for concrete pipeline and cache-extension points, then verify current format and concurrency support before adoption.
- [A refactoring story](https://qualitycoding.org/refactoring-cleaning-mess?ref=ioscodereview.com) — iOS Code Review · Issue 53 — Article · Topics: Concurrency
  **Published:** `2023-08-17T11:03:56.000Z`
  **NeKI brief:** Examines A refactoring story in the context of Concurrency. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [RxSwift](https://github.com/ReactiveX/RxSwift) — iOS Dev Tools · 🔨 Introducing SnapKit, SwiftyJSON, RxSwift — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2023-08-10T11:11:05.792Z`
  **NeKI brief:** RxSwift provides reactive programming primitives for Swift, including observable streams, operators, and schedulers. Follow its source and documentation for concrete composition and cancellation patterns, while considering Swift concurrency trade-offs.
- [swift-unidirectional-flow](https://github.com/mecid/swift-unidirectional-flow) — SwiftUI Weekly · SwiftUI Weekly - Issue #150 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2023-07-10T08:48:10.425Z`
  **NeKI brief:** Explains Unidirectional flow implemented using the latest Swift Generics and Swift Concurrency features. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [View vs View modifier?](https://www.swiftbysundell.com/articles/swiftui-views-versus-modifiers?ref=ioscodereview.com) — iOS Code Review · Issue 52 — Article · Topics: Swift · SwiftUI
  **Published:** `2023-07-06T18:35:01.000Z`
  **NeKI brief:** Compares extracting SwiftUI behavior as a View versus a ViewModifier. Both can structure, style, and own state; the useful deciding question is conceptual hierarchy—use modifiers when the change is styling, not a new structural component.
- [Featuring XcodeGen, Factory, & Swinject](https://github.com/yonaskolb/XcodeGen) — iOS Dev Tools · 🔨 Xcode Mastery & Updated Strategy? — Source repository · Topics: Concurrency · Swift · Xcode
  **Published:** `2023-06-01T12:01:55.488Z`
  **NeKI brief:** XcodeGen generates Xcode projects from a declarative YAML or JSON specification. Use it to make targets, build settings, schemes, and dependencies reviewable text, avoiding fragile manual edits to project.pbxproj files.
- [Factory - A New Dawn for Swift and SwiftUI Dependency Injection](https://github.com/Swinject/Swinject) — iOS Dev Tools · 🔨 Xcode Mastery & Updated Strategy? — Source repository · Topics: Architecture · Dependency Injection · Swift
  **Published:** `2023-06-01T12:01:55.488Z`
  **NeKI brief:** Swinject resolves object graphs through registered factories and supports scopes such as transient or container lifetime. Use it to compare explicit dependency composition with container-based injection, especially around runtime resolution failures and test overrides.
- [Implementing reachability](https://www.avanderlee.com/swift/optimizing-network-reachability?ref=ioscodereview.com) — iOS Code Review · Issue 47 — Article · Topics: Networking · Swift
  **Published:** `2023-04-28T10:30:39.000Z`
  **NeKI brief:** Uses NWPathMonitor to observe connectivity without treating reachability as proof that a request will succeed. Useful for gating retries or UI hints while keeping the server response authoritative.
- [Discover how @MainActor works](https://www.swiftwithvincent.com/blog/discover-how-main-actor-works-in-swift) — SwiftUI Weekly · SwiftUI Weekly - Issue #140 — Article · Topics: Concurrency · Swift
  **Published:** `2023-04-25T07:37:25.660Z`
  **NeKI brief:** Explains MainActor isolation, executor scheduling, and why UI-facing Swift code belongs on the main actor. Useful when reviewing async SwiftUI code for accidental data races, unnecessary hops, or blocked responsiveness.
- [Swift Concurrency Quick Start](https://dev.srdanstanic.com/swift-concurrency-quick-start) — SwiftUI Weekly · SwiftUI Weekly - Issue #139 — Article · Topics: Concurrency · Swift
  **Published:** `2023-04-17T14:01:12.627Z`
  **NeKI brief:** Provides a condensed entry point into Swift concurrency concepts for developers starting with async work. Useful for orienting task, async/await, and structured-concurrency terminology before deeper production design.
- [Downloading Data in SwiftUI with URLSession and async/await](https://matteomanferdini.com/swift-urlsession) — SwiftUI Weekly · SwiftUI Weekly - Issue #135 — Article · Topics: Concurrency · Networking · Swift
  **Published:** `2023-03-13T10:48:39.427Z`
  **NeKI brief:** Explains Many modern iOS apps are connected to the internet. When you need to download or upload data, URLSession is the solution. Together with other types, URLSession not only transfers data over a network but also groups trans Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [TaskGroup error handling in Swift](https://augmentedcode.io/2023/03/06/taskgroup-error-handling-in-swift) — iOS Dev Weekly · Issue 600 — Article · Topics: Concurrency · Swift
  **Published:** `10th March 2023`
  **NeKI brief:** Explores TaskGroup error handling in Swift, focusing on task groups in swift’s async/await support are a fantastic tool,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Asynchronous Programming with SwiftUI and Combine](https://link.springer.com/book/10.1007/978-1-4842-8572-5) — iOS Dev Weekly · Issue 595 — Article · Topics: Combine & Reactive Programming · Swift · SwiftUI
  **Published:** `3rd February 2023`
  **NeKI brief:** Explores Asynchronous Programming with SwiftUI and Combine, focusing on this new book from peter friese may not be trying. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Efficiently Managing Multiple Async Tasks in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2hvbHlzd2lmdC5hcHAvZWZmaWNpZW50bHktbWFuYWdpbmctbXVsdGlwbGUtYXN5bmMtdGFza3MtaW4tc3dpZnR1aS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJjZmM5ZTE2MC02YWY1LTRlMWUtOGI1OS0zZGNmZmRkNTVhYmQiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiMDU5Zjc1ZDEtOGJlYy00ZGY3LWEwMzAtMjQ1NTIzYWE3Y2I1IiwiaWF0IjoxNjc0MDYyNTU2LjgyMSwiaXNzIjoib3JjaGlkIn0.HZzGOwzhoPo69a-J0S_8WKXHvIGOrH2bNN_LiZNPSQY) — SwiftUI Weekly · SwiftUI Weekly - Issue #126 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2022-12-26T08:42:03.000Z`
  **NeKI brief:** Explores coordinating multiple asynchronous operations from a SwiftUI view, including task lifetime and result handling. Useful for dashboards or detail screens that must combine independent loads while respecting cancellation and view identity.
- [Balance Stability, Performance, and Feature Development with Instabug](https://www.instabug.com/product/app-performance-monitoring) — iOS Dev Weekly · Issue 587 — Article · Topics: Concurrency · Performance
  **Published:** `2nd December 2022`
  **NeKI brief:** Discusses Balance Stability, Performance, and Feature Development with Instabug, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [Development Assets in Xcode to enrich SwiftUI Previews](https://www.avanderlee.com/xcode/development-assets-preview-catalog?ref=ioscodereview.com) — iOS Code Review · Issue 38 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2022-12-01T13:37:36.000Z`
  **NeKI brief:** Shows development asset catalogs providing preview-only resources and sample data without shipping them in production. This keeps SwiftUI previews rich while controlling bundle contents.
- [How Does Swift Concurrency Prevents Thread Explosions?](https://swiftsenpai.com/swift/swift-concurrency-prevent-thread-explosion) — iOS Dev Weekly · Issue 585 — Article · Topics: Concurrency · Swift
  **Published:** `18th November 2022`
  **NeKI brief:** Explores How Does Swift Concurrency Prevents Thread Explosions?, focusing on the article discusses enjoyed this post from lee kah seng. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Five ways to break Swift Concurrency](http://blog.hobbyistsoftware.com/2022/11/five-ways-to-break-swift-concurrency) — iOS Dev Weekly · Issue 585 — Article · Topics: Concurrency · Swift
  **Published:** `18th November 2022`
  **NeKI brief:** Explores Five ways to break Swift Concurrency, focusing on talking of swift concurrency, is code annotated with @mainactor guaranteed. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Swift Concurrency – Things They Don’t Tell You](https://wojciechkulik.pl/ios/swift-concurrency-things-they-dont-tell-you?ref=ioscodereview.com) — iOS Code Review · Issue 35 — Article · Topics: Concurrency · Swift
  **Published:** `2022-11-03T12:33:05.000Z`
  **NeKI brief:** Explores The Things They Don’t Tell You About Swift Concurrency, focusing on i’m not sure i particularly agree with the introduction of. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Codelime](https://onmyway133.com/codelime?ref=ioscodereview.com) — iOS Code Review · Issue 35 — Article · Topics: Concurrency · Swift
  **Published:** `2022-11-03T12:33:05.000Z`
  **NeKI brief:** Examines Codelime in the context of Concurrency and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [The Things They Don’t Tell You About Swift Concurrency](https://wojciechkulik.pl/ios/swift-concurrency-things-they-dont-tell-you) — iOS Dev Weekly · Issue 582 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `28th October 2022`
  **NeKI brief:** Explores The Things They Don’t Tell You About Swift Concurrency, focusing on i’m not sure i particularly agree with the introduction of. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Three Ways to Refactor Massive SwiftUI Views](https://holyswift.app/three-ways-to-refactor-massive-swiftui-views) — iOS Dev Weekly · Issue 581 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `21st October 2022`
  **NeKI brief:** Explores Three Ways to Refactor Massive SwiftUI Views, focusing on if you’ve written any swiftui code, you’ve probably hit the. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Accessibility in SwiftUI explained for UIKit developers - SwiftLee](https://www.avanderlee.com/swiftui/accessibility-uikit-developers?ref=ioscodereview.com) — iOS Code Review · Issue 34 — Article · Topics: Accessibility · Swift · SwiftUI
  **Published:** `2022-10-20T11:05:16.000Z`
  **NeKI brief:** Maps UIKit accessibility concepts to SwiftUI modifiers for labels, traits, grouping, and adjustable controls. Useful for porting accessibility behavior deliberately instead of assuming visual SwiftUI structure is automatically semantic.
- [Enabling Concurrency warnings in Xcode 14](https://www.donnywals.com/enabling-concurrency-warnings-in-xcode-14) — iOS Dev Weekly · Issue 576 — Article · Topics: Concurrency · Xcode
  **Published:** `16th September 2022`
  **NeKI brief:** Explores Enabling Concurrency warnings in Xcode 14, focusing on the first sentence of this post from donny wals says it all, really. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Xcode’s refactoring options for async/await](https://blog.eidinger.info/xcodes-refactoring-options-for-asyncawait) — iOS Dev Weekly · Issue 574 — Article · Topics: Concurrency · Objective-C & Cocoa · Xcode
  **Published:** `2nd September 2022`
  **NeKI brief:** Explores Xcode’s refactoring options for async/await, focusing on is anyone else guilty of only using the xcode refactoring menu for rename…?. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Thread Safety in Swift](https://swiftrocks.com/thread-safety-in-swift?ref=ioscodereview.com) — iOS Code Review · Issue 29 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2022-08-11T10:30:02.000Z`
  **NeKI brief:** Examines Thread Safety in Swift in the context of Concurrency and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Project wide refactoring for if let](https://dev.to/vibrazy/if-let-shorthand-project-wide-refactoring-using-xcode-regex-search-replace-enh) — iOS Dev Weekly · Issue 562 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `10th June 2022`
  **NeKI brief:** Explores Project wide refactoring for if let, focusing on if you’re already fully switched over to swift 5.7. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Using AsyncAlgorithms to close the gap on Combine](https://johnoreilly.dev/posts/swift-async-algorithms-combine) — iOS Dev Weekly · Issue 556 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `29th April 2022`
  **NeKI brief:** Explores Using AsyncAlgorithms to close the gap on Combine, focusing on the article discusses enjoyed this post from john o’reilly talking. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Wikipedia](https://en.wikipedia.org/wiki/Code_refactoring?ref=ioscodereview.com) — iOS Code Review · Issue 21 — Article · Topics: Concurrency
  **Published:** `2022-04-21T11:21:14.000Z`
  **NeKI brief:** Examines Wikipedia in the context of Concurrency. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [few months later](https://www.swift.org/blog/crypto) — iOS Dev Weekly · Issue 552 — Article · Topics: Concurrency · Swift
  **Published:** `1st April 2022`
  **NeKI brief:** The Swift.org post discusses Swift Crypto and its relationship to the broader Swift ecosystem, providing technical background on cryptographic APIs.
- [Introducing Swift Async Algorithms](https://www.swift.org/blog/swift-async-algorithms) — iOS Dev Weekly · Issue 552 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `1st April 2022`
  **NeKI brief:** Explores Introducing Swift Async Algorithms, focusing on the article discusses mentioned it briefly in this week’s comment,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Refactoring Uber's Rider app • Space is Disorienting](http://spaceisdisorienting.com/refactoring-the-uber-rider-app?ref=ioscodereview.com) — iOS Code Review · Issue 19 — Article · Topics: Concurrency
  **Published:** `2022-03-24T11:50:04.000Z`
  **NeKI brief:** Examines Refactoring Uber's Rider app • Space is Disorienting in the context of Concurrency. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Optimization in Swift](https://trycombine.com/posts/swift-performance-concurrency-1) — iOS Dev Weekly · Issue 550 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `18th March 2022`
  **NeKI brief:** Explores Optimization in Swift, focusing on the article discusses enjoyed this four-part (1, 2, 3, and. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [2](https://trycombine.com/posts/swift-performance-concurrency-2) — iOS Dev Weekly · Issue 550 — Article · Topics: Combine & Reactive Programming · Concurrency · Performance
  **Published:** `18th March 2022`
  **NeKI brief:** Explores 2, focusing on the article discusses enjoyed this four-part (1, 2, 3, and 4) series of posts from marin todorov on optimising a concurrent filter. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [3](https://trycombine.com/posts/swift-performance-concurrency-3) — iOS Dev Weekly · Issue 550 — Article · Topics: Combine & Reactive Programming · Concurrency · Performance
  **Published:** `18th March 2022`
  **NeKI brief:** Explores 3, focusing on the article discusses enjoyed this four-part (1, 2, 3, and 4) series of posts from marin todorov on optimising a concurrent filter. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [4](https://trycombine.com/posts/swift-performance-concurrency-4) — iOS Dev Weekly · Issue 550 — Article · Topics: Combine & Reactive Programming · Concurrency · Performance
  **Published:** `18th March 2022`
  **NeKI brief:** Explores 4, focusing on the article discusses enjoyed this four-part (1, 2, 3, and 4) series of posts from marin todorov on optimising a concurrent filter. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Loading an Image with AsyncImage() in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5zd2lmdGx5cnVzaC5jb20vbG9hZGluZy1hbi1pbWFnZS13aXRoLWFzeW5jaW1hZ2UtaW4tc3dpZnR1aS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiIxOTk1YWIwNy0zNjQwLTQxYzktYWNjMy1jN2VkZDc5Mjc1NzAiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiMzRhNjRmMTctNGJmMC00YTJjLWEyYjUtZjg1OTFmODJlYjdkIiwiaWF0IjoxNjc0MDYyNjE2Ljg4NywiaXNzIjoib3JjaGlkIn0.gB5E-_40OIJVOYvlR7U6h1dSSf9F77MWV43dY8TlP-g) — SwiftUI Weekly · SwiftUI Weekly - Issue #94 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2022-02-28T09:54:32.000Z`
  **NeKI brief:** Introduces AsyncImage for loading remote images with phase-aware success, failure, and placeholder views. Useful for simple network imagery when you can accept system loading behavior and provide explicit fallback UI.
- [Memory management when using async/await in Swift | Swift by Sundell](https://swiftbysundell.com/articles/memory-management-when-using-async-await?ref=ioscodereview.com) — iOS Code Review · Issue 16 — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **Published:** `2022-02-10T11:16:37.000Z`
  **NeKI brief:** Examines Memory management when using async/await in Swift | Swift by Sundell in the context of Concurrency and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [How to solve a data race](https://www.avanderlee.com/swift/thread-sanitizer-data-races?ref=ioscodereview.com) — iOS Code Review · Issue 15 — Article · Topics: Concurrency · Swift
  **Published:** `2022-01-27T11:57:44.000Z`
  **NeKI brief:** Shows how Thread Sanitizer instruments Swift tests and apps to detect conflicting memory accesses, then interprets reports. It is a practical diagnostic for races that rarely reproduce.
- [source post from Doug Gregor](https://forums.swift.org/t/49337) — iOS Dev Weekly · Issue 537 — Article · Topics: Concurrency · Swift
  **Published:** `10th December 2021`
  **NeKI brief:** Explores source post from Doug Gregor, focusing on if you’ve jumped in with async/await already, you’ll want to. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Test asynchronous code](https://www.gfrigerio.com/test-asynchronous-code) — iOS Dev Weekly · Issue 536 — Tutorial · Topics: Concurrency · Developer Community & Business · Testing
  **Published:** `3rd December 2021`
  **NeKI brief:** Explores Test asynchronous code, focusing on of course, the addition of async/await to swift makes writing. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [The Essential Guide to Mobile App Quality](https://instabug.com/blog/mobile-app-quality-an-essential-guide) — iOS Dev Weekly · Issue 535 — Article · Topics: Concurrency
  **Published:** `26th November 2021`
  **NeKI brief:** Explores The Essential Guide to Mobile App Quality, focusing on learn about the factors that affect the quality of your. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [his recent article](https://www.avanderlee.com/optimization/non-fatal-errors-vs-fatal-crashes?ref=ioscodereview.com) — iOS Code Review · Issue 12 — Article
  **Published:** `2021-11-25T12:50:15.000Z`
  **NeKI brief:** Distinguishes recoverable errors from process-terminating crashes and pairs crash-free sessions with non-fatal-error rates. Use it when telemetry should reveal degraded user journeys that never appear in a crash dashboard.
- [Getting Started with Swift Concurrency](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD9mZWF0dXJlPXlvdXR1LmJlJnV0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXImdj1VNmxRdXN0aVRHRSIsInBvc3RfaWQiOiJjMmZkZTdjMS00NjU0LTQ2ODctYWI0MC00NWEyNTI4NTVlMDUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiOGUyZmQzNDUtYWJjYS00YTA5LThkYTMtNDE2NDVmNzA5OTJhIiwiaWF0IjoxNjc0MDYyNjE3LjcxNiwiaXNzIjoib3JjaGlkIn0.b6NKewbwPA4mJtumWudUDdzfNgnrnE7GRvN53k3htnk) — SwiftUI Weekly · SwiftUI Weekly - Issue #83 — Tutorial · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `2021-11-15T14:19:45.000Z`
  **NeKI brief:** Introduces Swift concurrency concepts and basic async code through practical examples. Useful for understanding async/await, task structure, and the migration mindset before applying concurrency to SwiftUI features.
- [accompanying blog post](https://swiftbysundell.com/articles/async-and-concurrent-forEach-and-map) — iOS Dev Weekly · Issue 533 — Article · Topics: Concurrency · Swift
  **Published:** `12th November 2021`
  **NeKI brief:** Builds asynchronous and concurrent variants of forEach and map, exposing the choices hidden by familiar collection APIs. Follow it when processing independent work concurrently and you need to reason about ordering, task lifetime, error propagation, and back pressure.
- [Refactoring an app to use the latest SwiftUI and async/await](https://www.youtube.com/watch?v=U3tKbUX_UVA) — iOS Dev Weekly · Issue 532 — Video · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `5th November 2021`
  **NeKI brief:** Examines In this video, we are going to update the MovieDB App that we have built last year with the initial release of SwiftUI on iOS 13.#swiftui #ios15 #iosdevelopm. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Modern Concurrency in Swift](https://www.raywenderlich.com/books/modern-concurrency-in-swift) — iOS Dev Weekly · Issue 532 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `5th November 2021`
  **NeKI brief:** Provides a structured learning route for modern Swift concurrency, including tasks, actors, and isolation. Useful for organizing a migration or study plan alongside current Swift documentation.
- [Distributed actors in Swift](https://swift.org/blog/distributed-actors) — iOS Dev Weekly · Issue 531 — Article · Topics: Concurrency · Swift
  **Published:** `29th October 2021`
  **NeKI brief:** Explores Distributed actors in Swift, focusing on did you think that swift’s concurrency features were complete? konrad. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Download Progress With Awaited Network Tasks](https://khanlou.com/2021/10/download-progress-with-awaited-network-tasks) — iOS Dev Weekly · Issue 529 — Article · Topics: Concurrency · Networking
  **Published:** `15th October 2021`
  **NeKI brief:** Explores Download Progress With Awaited Network Tasks, focusing on so, if you no longer need to deal with urlsessiondatatask. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Stack Corruption Problems in Swift 5.5](https://forums.swift.org/t/swift-5-5-has-serious-stack-corruption-bugs/52344) — iOS Dev Weekly · Issue 527 — Article · Topics: Concurrency · Swift
  **Published:** `1st October 2021`
  **NeKI brief:** Explores Stack Corruption Problems in Swift 5.5, focusing on it’s hard to say how widespread or severe the issues. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [1](https://bugs.swift.org/browse/SR-15225) — iOS Dev Weekly · Issue 527 — Article · Topics: Concurrency · Swift
  **Published:** `1st October 2021`
  **NeKI brief:** Explores 1, focusing on it’s hard to say how widespread or severe the issues (1, 2, and 3) in this thread are, but if you’re using. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [2](https://bugs.swift.org/browse/SR-15241) — iOS Dev Weekly · Issue 527 — Article · Topics: Concurrency · Swift
  **Published:** `1st October 2021`
  **NeKI brief:** It’s hard to say how widespread or severe the issues (1, 2, and 3) in this thread are, but if you’re using the new concurrency features in Swift 5.5 and see stack corruption, you’ll want to read this.
- [3](https://bugs.swift.org/browse/SR-15240) — iOS Dev Weekly · Issue 527 — Article · Topics: Concurrency · Swift
  **Published:** `1st October 2021`
  **NeKI brief:** Examines Previous ID SR-15240 Radar rdar://problem/83635955 Original Reporter @Kelvin13 Type Bug Status Resolved Resolution Done Environment $ swiftc --version Swift version 5.6-dev (LLVM a. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Thread.sleep() and Task.sleep()](https://trycombine.com/posts/thread-task-sleep) — iOS Dev Weekly · Issue 527 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `1st October 2021`
  **NeKI brief:** Explores Thread.sleep() and Task.sleep(), focusing on it used to be a safe bet to stick to. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Swift 5.5 has serious stack corruption bugs! - Compiler - Swift Forums](https://forums.swift.org/t/swift-5-5-has-serious-stack-corruption-bugs/52344?ref=ioscodereview.com) — iOS Code Review · Issue 8 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `2021-09-30T11:10:38.000Z`
  **NeKI brief:** Explores Stack Corruption Problems in Swift 5.5, focusing on it’s hard to say how widespread or severe the issues. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Dependency Injection in Swift using latest Swift features - SwiftLee](https://www.avanderlee.com/swift/dependency-injection?ref=ioscodereview.com) — iOS Code Review · Issue 8 — Article · Topics: Dependency Injection · Swift · Testing
  **Published:** `2021-09-30T11:10:38.000Z`
  **NeKI brief:** Builds dependency injection with protocols and initializer defaults, then substitutes test doubles. The design separates construction from behavior while preserving convenient production call sites.
- [Preventing Data Races Using Actors](https://swiftsenpai.com/swift/actor-prevent-data-race) — iOS Dev Weekly · Issue 524 — Article · Topics: Concurrency · Swift
  **Published:** `10th September 2021`
  **NeKI brief:** Explores Preventing Data Races Using Actors, focusing on you’ve likely read a few articles about swift 5.5 actors. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Keeping WWDC videos and sample code current](https://dimsumthinking.com/Blog/2021/08/30-KeepingCurrent.html) — iOS Dev Weekly · Issue 523 — Article · Topics: Apple Platform Ecosystem · Concurrency · Cross-Platform & Web
  **Published:** `3rd September 2021`
  **NeKI brief:** Explores Keeping WWDC videos and sample code current, focusing on here’s another advantage of not having on-stage presentations at wwdc.. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Modern Concurrency in Swift](https://www.andyibanez.com/posts/modern-concurrency-in-swift-introduction) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Explores Modern Concurrency in Swift, focusing on here’s a wonderful set of articles from andy ibanez that. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [async/await](https://www.andyibanez.com/posts/understanding-async-await-in-swift) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Explores async/await, focusing on here’s a wonderful set of articles from andy ibanez that he’s been working on since wwdc. it’s a seven-part series covering async/await,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [converting your existing concurrent code](https://www.andyibanez.com/posts/converting-closure-based-code-into-async-await-in-swift) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Explores converting your existing concurrent code, focusing on here’s a wonderful set of articles from andy ibanez that. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [async let](https://www.andyibanez.com/posts/structured-concurrency-in-swift-using-async-let) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Explains async let as a structured-concurrency tool for starting a small, fixed set of independent operations. Follow it when parallel work has a clear parent scope and should be awaited, cancelled, and error-handled with that scope.
- [group tasks](https://www.andyibanez.com/posts/structured-concurrency-with-group-tasks-in-swift) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Covers task groups for dynamically sized concurrent work, including how results flow back to the parent task. Useful when async let is too fixed and an operation must spawn, collect, and contain a variable number of child tasks.
- [unstructured concurrency](https://www.andyibanez.com/posts/introduction-to-unstructured-concurrency-in-swift) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Introduces unstructured concurrency and the lifetime it creates outside a caller’s structured task tree. Follow it when work intentionally outlives the current scope, and use its framing to avoid confusing that choice with ordinary child-task concurrency.
- [detached tasks](https://www.andyibanez.com/posts/unstructured-concurrency-with-detached-tasks-in-swift) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Explains detached tasks as an unstructured-concurrency escape hatch with different inheritance and isolation characteristics. Useful when considering background work that must not inherit actor context, priority, or task-local values, and when that trade-off is justified.
- [actors](https://www.andyibanez.com/posts/understanding-actors-in-the-new-concurrency-model-in-swift) — iOS Dev Weekly · Issue 519 — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **Published:** `6th August 2021`
  **NeKI brief:** Places actors within a broader modern-concurrency series, explaining their role in protecting mutable state. A useful companion to task-based examples when a design needs both asynchronous orchestration and an explicit isolation boundary for shared data.
- [Protocols in Gradient and Chroma Game](https://rudrank.blog/protocols-in-gradient-game) — iOS Dev Weekly · Issue 515 — Article · Topics: Concurrency · Graphics, Media & Games
  **Published:** `9th July 2021`
  **NeKI brief:** Explores Protocols in Gradient and Chroma Game, focusing on the article discusses really liked this story of refactoring an. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Getting Started with async/await in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3BldGVyZnJpZXNlLmRldi9zd2lmdHVpLWNvbmN1cnJlbmN5LWVzc2VudGlhbHMtcGFydDEvP3V0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXIiLCJwb3N0X2lkIjoiMzZjZjViY2ItZjA1Ny00MzdhLTlmNzYtYzA0NDU3NGFkMmI3IiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6ImVjMmY1MWE2LWUxY2MtNDFhYy04YTE4LWRkMTdkMTExOGY2MCIsImlhdCI6MTY3NDA2MjY3Ny4wNjEsImlzcyI6Im9yY2hpZCJ9.6Ti6EtUakdORyaUjvr0Y0E9Y7NLJETJnd6ddAaFzkgI) — SwiftUI Weekly · SwiftUI Weekly - Issue #66 — Article · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2021-07-06T10:24:10.000Z`
  **NeKI brief:** Introduces async/await in SwiftUI with task-based asynchronous work and result handling. Follow it when replacing callback code and deciding where view-triggered work should start, cancel, and update state.
- [async/await is available on older releases](http://www.alwaysrightinstitute.com//jsc-async-await) — iOS Dev Weekly · Issue 512 — Tutorial · Topics: Concurrency · Developer Community & Business
  **Published:** `18th June 2021`
  **NeKI brief:** Examines The secret Apple doesn’t want you to know about: It has been shipping an async/await runtime for years. Let’s have a look on how to use it from within Swift!. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [SwiftUI List Bindings - Behind the Scenes](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3BldGVyZnJpZXNlLmRldi9zd2lmdHVpLWxpc3QtaXRlbS1iaW5kaW5ncy1iZWhpbmQtdGhlLXNjZW5lcy8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiI5ODU0MmZlMy05ZTlmLTRmZjgtOTljMC00NDg3NTczYmQ2NDIiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiZTBkMTY3OTItMWZmNS00YTIxLTk4NGMtNGU5NDE4YjlhMzllIiwiaWF0IjoxNjc0MDYyNjc3LjAxLCJpc3MiOiJvcmNoaWQifQ.cVZAeLciuou9hqP3-whh96OkazPcGkriDvNEXgvfY4c) — SwiftUI Weekly · SwiftUI Weekly - Issue #63 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2021-06-14T22:35:11.000Z`
  **NeKI brief:** Explains how SwiftUI list bindings derive writable access to collection elements. Use it when editing rows in place and when diagnosing identity or mutation behavior in ForEach-driven forms.
- [The Future of Combine](https://benscheirman.com/2021/06/async-await-and-the-future-of-combine) — iOS Dev Weekly · Issue 511 — Article · Topics: Combine & Reactive Programming · Concurrency
  **Published:** `11th June 2021`
  **NeKI brief:** The article examines how Swift async/await changes the future role and design of Apple's Combine framework.
- [AsyncImage in SwiftUI](https://serialcoder.dev/text-tutorials/swiftui/asyncimage-in-swiftui) — iOS Dev Weekly · Issue 511 — Tutorial · Topics: Concurrency · Swift · SwiftUI
  **Published:** `11th June 2021`
  **NeKI brief:** Explores AsyncImage in SwiftUI, focusing on since the earliest days of ios development, we’ve been writing. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [soon include Swift](https://github.com/apple/swift-evolution/blob/main/proposals/0296-async-await.md) — iOS Dev Weekly · Issue 509 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `28th May 2021`
  **NeKI brief:** The Swift Evolution proposal documents the design of async/await in Swift and the language changes needed to support structured asynchronous code.
- [Swift Actors: A Practical Example](https://trycombine.com/posts/swift-actors) — iOS Dev Weekly · Issue 507 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `14th May 2021`
  **NeKI brief:** Explores Swift Actors: A Practical Example, focusing on one of the new features coming in swift 5.5 is. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [language support for Actors](https://github.com/apple/swift-evolution/blob/main/proposals/0306-actors.md) — iOS Dev Weekly · Issue 507 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `14th May 2021`
  **NeKI brief:** Explores language support for Actors, focusing on one of the new features coming in swift 5.5 is. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [2](https://trycombine.com/posts/swift-actors-combine) — iOS Dev Weekly · Issue 507 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `14th May 2021`
  **NeKI brief:** Explores 2, focusing on one of the new features coming in swift 5.5 is language support for actors. what are actors? i’ll let marin todorov explain. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [What thread should your code run on?](https://inessential.com/2021/03/20/how_netnewswire_handles_threading) — iOS Dev Weekly · Issue 500 — Article · Topics: Concurrency · Networking
  **Published:** `26th March 2021`
  **NeKI brief:** Examines What thread should your code run on?, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [follow-up post](https://inessential.com/2021/03/21/benefits_of_netnewswires_threading_model) — iOS Dev Weekly · Issue 500 — Article · Topics: Concurrency · Networking
  **Published:** `26th March 2021`
  **NeKI brief:** Explores the benefits of NetNewsWire's threading model, connecting queue choices with responsive UI and safe data access. Use it to review actor or dispatch boundaries, then verify historical SDK assumptions before production use.
- [this post from Alex Grebenyuk](https://kean.blog/post/concurrency) — iOS Dev Weekly · Issue 500 — Article · Topics: Concurrency
  **Published:** `26th March 2021`
  **NeKI brief:** On the same subject, I also enjoyed this post from Alex Grebenyuk, which covers the “until absolutely necessary.” part of what I said above. 👍
- [fastlane and the Upcoming Two-Step/Two-Factor Enforcement](https://www.joshholtz.com/blog/2021/02/17/apples-2fa-with-fastlane.html) — iOS Dev Weekly · Issue 495 — Article · Topics: CI/CD & Automation · Concurrency · Cross-Platform & Web
  **Published:** `19th February 2021`
  **NeKI brief:** Examines Preface. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [and playground](https://github.com/twostraws/whats-new-in-swift-5-4) — iOS Dev Weekly · Issue 493 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `5th February 2021`
  **NeKI brief:** Examines and playground, focusing on the xcode 12.5 beta comes along with a beta of swift 5.4 too! it’s not quite async/await time yet, but that doesn’t mean…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [URLSession’s Delegate Queue Should Be the Main Queue](https://inessential.com/2021/01/27/urlsession_delegate_main_queue) — iOS Dev Weekly · Issue 493 — Article · Topics: Concurrency · Networking
  **Published:** `5th February 2021`
  **NeKI brief:** Examines URLSession's Delegate Queue Should Be the Main Queue, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Experimenting with Swift async and await](https://ohmyswift.com/blog/2020/12/25/experimenting-with-swift-async-and-await-pattern-using-xcode) — iOS Dev Weekly · Issue 489 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `8th January 2021`
  **NeKI brief:** Examines Experimenting with Swift async and await, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Understanding @inlinable](https://swiftrocks.com/understanding-inlinable-in-swift) — iOS Dev Weekly · Issue 489 — Article · Topics: Concurrency · Swift
  **Published:** `8th January 2021`
  **NeKI brief:** Explains the purpose and consequences of Swift’s @inlinable attribute, including the optimization motivation behind exposing implementation details. Useful for library authors considering performance annotations and the compatibility constraints they impose on a public API.
- [James Dempsey’s Build Settings Extractor](https://github.com/dempseyatgithub/BuildSettingExtractor) — iOS Dev Weekly · Issue 483 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `20th November 2020`
  **NeKI brief:** Examines James Dempsey’s Build Settings Extractor, focusing on i’ll push people to learn about xcconfig files at every opportunity, so i’m grateful for junda ong provided me with a…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Combine and Swift Concurrency](https://rhonabwy.com/2020/11/08/combine-and-swift-concurrency) — iOS Dev Weekly · Issue 482 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `13th November 2020`
  **NeKI brief:** Examines Combine and Swift Concurrency, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [about Combine](https://heckj.github.io/swiftui-notes) — iOS Dev Weekly · Issue 482 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `13th November 2020`
  **NeKI brief:** Examines about Combine, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Swift Concurrency Roadmap](https://forums.swift.org/t/swift-concurrency-roadmap/41611) — iOS Dev Weekly · Issue 481 — Article · Topics: Concurrency · Swift
  **Published:** `6th November 2020`
  **NeKI brief:** Examines Swift concurrency roadmap in the context of Concurrency and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [manifesto](https://gist.github.com/lattner/31ed37682ef1576b16bca1432ea9f782) — iOS Dev Weekly · Issue 481 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `6th November 2020`
  **NeKI brief:** Examines Chris proposed, focusing on like bill atkins, i too am keen to see swift get support for async/await style concurrency. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [actors and actor isolation](https://forums.swift.org/t/concurrency-actors-actor-isolation/41613) — iOS Dev Weekly · Issue 481 — Article · Topics: Concurrency · Swift
  **Published:** `6th November 2020`
  **NeKI brief:** Explains actors and actor isolation, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [interoperate with Objective-C](https://forums.swift.org/t/concurrency-interoperability-with-objective-c/41616) — iOS Dev Weekly · Issue 481 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `6th November 2020`
  **NeKI brief:** Discusses the interoperability boundary between Swift concurrency and Objective-C APIs, including the challenges of importing asynchronous behavior. Useful for anticipating migration issues when modern Swift code calls legacy Objective-C interfaces.
- [asynchronous functions](https://forums.swift.org/t/concurrency-asynchronous-functions/41619) — iOS Dev Weekly · Issue 481 — Article · Topics: Concurrency · Swift
  **Published:** `6th November 2020`
  **NeKI brief:** Examines Hi, folks. Central to the overall Swift concurrency effort is the ability to directly express what we call asynchronous functions . An asynchronous function still returns a result. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [structured concurrency](https://forums.swift.org/t/concurrency-structured-concurrency/41622) — iOS Dev Weekly · Issue 481 — Article · Topics: Concurrency · Swift
  **Published:** `6th November 2020`
  **NeKI brief:** Explains structured concurrency, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [Introducing Swift Atomics](https://swift.org/blog/swift-atomics) — iOS Dev Weekly · Issue 476 — Article · Topics: Concurrency · Swift
  **Published:** `2nd October 2020`
  **NeKI brief:** Examines Introducing Swift Atomics, focusing on as karoy lorentey explains, this new library won’t solve all of your problems when writing asynchronous code. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [new library](https://github.com/apple/swift-atomics) — iOS Dev Weekly · Issue 476 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd October 2020`
  **NeKI brief:** Examines new library, focusing on as karoy lorentey explains, this new library won’t solve all of your problems when writing asynchronous code. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Using Combine to simulate async / await](https://moreindirection.wordpress.com/2020/05/13/using-combine-to-simulate-async-await-in-swift) — iOS Dev Weekly · Issue 456 — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `15th May 2020`
  **NeKI brief:** Covers Using Combine to simulate async / await, focusing on Swift and Apple-platform engineering practice. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [more information here](http://trycombine.com/posts/announcing-timelane-combine) — iOS Dev Weekly · Issue 445 — Article · Topics: Combine & Reactive Programming · Concurrency · Performance
  **Published:** `28th February 2020`
  **NeKI brief:** Examines more information here, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Combine by Tutorials](https://store.raywenderlich.com/products/combine-asynchronous-programming-with-swift) — iOS Dev Weekly · Issue 428 — Tutorial · Topics: Combine & Reactive Programming · Concurrency · Swift
  **Published:** `1st November 2019`
  **NeKI brief:** Examines Combine by Tutorials, focusing on the author’s note that should make it clear that i haven’t read all of these books myself. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [The Curious Case of the Core Data Crash](https://blog.iconfactory.com/2019/08/the-curious-case-of-the-core-data-crash) — iOS Dev Weekly · Issue 419 — Article · Topics: Concurrency · Core Data · Developer Tools
  **Published:** `30th August 2019`
  **NeKI brief:** Examines The Curious Case of the Core Data Crash, offering practical guidance on data modeling and persistence trade-offs. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [What to Expect From Marzipan](https://blog.iconfactory.com/2019/05/what-to-expect-from-marzipan) — iOS Dev Weekly · Issue 403 — Article · Topics: Concurrency
  **Published:** `10th May 2019`
  **NeKI brief:** The best thing I read this week was this piece by Craig Hockenberry. I’m going to butcher together a quote here which I think sums it up perfectly.
- [Downloading files asynchronously and sequentially](https://fluffy.es/download-files-sequentially) — iOS Dev Weekly · Issue 403 — Article · Topics: Concurrency
  **Published:** `10th May 2019`
  **NeKI brief:** Covers Downloading files asynchronously and sequentially, focusing on networking and asynchronous reliability. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [async/await](https://gist.github.com/lattner/429b9070918248274f25b714dcfc7619) — iOS Dev Weekly · Issue 402 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `3rd May 2019`
  **NeKI brief:** Examines async/await proposal, focusing on there has been plenty of speculation that language native concurrency will be a focus for a future release of swift. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Dark Mode and CSS](https://blog.iconfactory.com/2018/10/dark-mode-and-css) — iOS Dev Weekly · Issue 375 — Article · Topics: Concurrency · Cross-Platform & Web
  **Published:** `26th October 2018`
  **NeKI brief:** I know we’re straying quite far from iOS development with this article from Craig Hockenberry. But, you all have web sites to market your apps, and people look at those web sites on macOS in Dark Mode. Justified! 😂
- [Refactoring Massive App Delegate](http://www.vadimbulavin.com/refactoring-massive-app-delegate) — iOS Dev Weekly · Issue 364 — Article · Topics: Concurrency
  **Published:** `10th August 2018`
  **NeKI brief:** Examines App delegate connects your app and the system and is usually considered to be the core of every iOS project. The common tendency is that it keeps growing as the development goes, g. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [this one is](https://github.com/ios-factor/ios-factor.com) — iOS Dev Weekly · Issue 354 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `1st June 2018`
  **NeKI brief:** The page covers “this one is” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Making efficient use of libdispatch](https://gist.github.com/tclementdev/6af616354912b0347cdf6db159c37057) — iOS Dev Weekly · Issue 349 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `27th April 2018`
  **NeKI brief:** Examines Are you doing heavy work with GCD in your app? Originally based on this twitter thread it ended up as a more structured gist. You won’t need this if you’re just doing basic async work with GCD, but if you’re spinning out Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Craig Hockenberry’s article](https://blog.iconfactory.com/2018/03/a-lot-can-happen-in-a-decade) — iOS Dev Weekly · Issue 342 — Article · Topics: Concurrency
  **Published:** `9th March 2018`
  **NeKI brief:** Last year was the 10 year anniversary of the iPhone, and this year it’s been 10 years since our world as developers changed with the release of the iPhone SDK. I’m sure you’ve read Craig Hockenberry’s article by now as it’s been widely shared, but it’s a…
- [SwiftNIO - Event-driven network application framework](https://github.com/apple/swift-nio) — iOS Dev Weekly · Issue 341 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd March 2018`
  **NeKI brief:** Examines SwiftNIO, focusing on it’s great to see this major release from the vapor team and it’s encouraging to see that it’s been built on top of…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Unit testing asynchronous Swift code](https://www.swiftbysundell.com/posts/unit-testing-asynchronous-swift-code) — iOS Dev Weekly · Issue 339 — Article · Topics: Concurrency · Swift · Testing
  **Published:** `16th February 2018`
  **NeKI brief:** Explores Unit testing asynchronous Swift code in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Promises by Google](https://github.com/google/promises) — iOS Dev Weekly · Issue 337 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `2nd February 2018`
  **NeKI brief:** Examines Promises by Google, focusing on the author’s note that recommend checking out promises if you hate the messiness that comes with nested async operations. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [LSAnimator and CoreAnimator](https://github.com/Lision/LSAnimator) — iOS Dev Weekly · Issue 333 — Source repository · Topics: Concurrency · Developer Tools · Objective-C & Cocoa
  **Published:** `5th January 2018`
  **NeKI brief:** Provides chained animation utilities for iOS, including reusable animation composition around UIKit-style transitions. Inspect it when comparing abstractions that make sequential or concurrent visual effects easier to express.
- [Staying Focused with an App Mission Statement](http://beckyhansmeyer.com/2017/10/26/staying-focused-with-an-app-mission-statement) — iOS Dev Weekly · Issue 325 — Article · Topics: Concurrency
  **Published:** `3rd November 2017`
  **NeKI brief:** Feature creep and other factors lead to a lack of focus in many apps – some mature, some new. Becky Hansmeyer’s proposed solution: create a mission statement to keep you on track.
- [Using the factory pattern to avoid shared state 🏭](https://www.swiftbysundell.com/posts/using-the-factory-pattern-to-avoid-shared-state-in-swift) — iOS Dev Weekly · Issue 317 — Article · Topics: Concurrency · Swift
  **Published:** `8th September 2017`
  **NeKI brief:** Explores Using the factory pattern to avoid shared state 🏭 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Swift Local Refactoring](https://swift.org/blog/swift-local-refactoring) — iOS Dev Weekly · Issue 316 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st September 2017`
  **NeKI brief:** Examines Swift Local Refactoring, focusing on xi ge with details on the implementation of refactoring in xcode and some information on how it can be extended. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [prototype](https://github.com/apple/swift/pull/11501) — iOS Dev Weekly · Issue 315 — Source repository · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `25th August 2017`
  **NeKI brief:** Examines prototype, focusing on there has been plenty of speculation that language native concurrency will be a focus for a future release of swift. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Actor model](https://en.wikipedia.org/wiki/Actor_model) — iOS Dev Weekly · Issue 315 — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **Published:** `25th August 2017`
  **NeKI brief:** There has been plenty of speculation that language native concurrency will be a focus for a future release of Swift. So when Chris Lattner publishes a manifesto on the topic you’ll want to make sure you read it. Of course, it talks about the recent…
- [Queuer](https://github.com/FabrizioBrancati/Queuer) — iOS Dev Weekly · Issue 312 — Source repository · Topics: Concurrency · Developer Tools · Product Design
  **Published:** `4th August 2017`
  **NeKI brief:** Examines Queuer, focusing on built on top of operationqueue and gcd, queuer is a queue manager that makes it easy to create synchronous and…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Dealing With Asynchrony in a Synchronous Swift World](https://news.realm.io/news/greg-heo-dealing-asynchrous-synchronous-swift-swift-language-user-group-2017) — iOS Dev Weekly · Issue 308 — Article · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `7th July 2017`
  **NeKI brief:** Explores Dealing With Asynchrony in a Synchronous Swift World in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [BuildSettingExtractor and the new Xcode build system](http://jamesdempsey.net/2017/06/13/new-xcode-build-system-and-buildsettingextractor) — iOS Dev Weekly · Issue 306 — Article · Topics: Concurrency · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Explores BuildSettingExtractor and the new Xcode build system in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [the original announcement](http://jamesdempsey.net/2015/01/31/generating-xcode-build-configuration-files-with-buildsettingextractor-xcodeproj-to-xcconfig) — iOS Dev Weekly · Issue 306 — Article · Topics: Concurrency · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Explores the original announcement in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Apple Open-Sourcing the Swift Toolchain](https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20170605/004751.html) — iOS Dev Weekly · Issue 305 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `16th June 2017`
  **NeKI brief:** Examines Apple Open-Sourcing the Swift Toolchain, focusing on ted kremenek lays out apple’s plans to open-source parts of the swift toolchain, including the new refactoring engine. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [new home](https://github.com/texturegroup/texture) — iOS Dev Weekly · Issue 297 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `21st April 2017`
  **NeKI brief:** Examines Smooth asynchronous user interfaces for iOS apps. Contribute to TextureGroup/Texture development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [150 issues](https://github.com/facebook/AsyncDisplayKit/issues) — iOS Dev Weekly · Issue 297 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `21st April 2017`
  **NeKI brief:** Examines Smooth asynchronous user interfaces for iOS apps. Contribute to facebookarchive/AsyncDisplayKit development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Using protocol compositon for dependency injection](http://merowing.info/2017/04/using-protocol-compositon-for-dependency-injection) — iOS Dev Weekly · Issue 297 — Article · Topics: Architecture · Dependency Injection · Testing
  **Published:** `21st April 2017`
  **NeKI brief:** Explores Using protocol compositon for dependency injection in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Refactor Swift, Objective-C and C++ with AppCode](https://www.jetbrains.com/objc/whatsnew) — iOS Dev Weekly · Issue 288 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `17th February 2017`
  **NeKI brief:** Explores Refactor Swift, Objective-C and C++ with AppCode in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Refactoring Slow and Steady](http://robnapier.net/refactoring) — iOS Dev Weekly · Issue 288 — Article · Topics: Concurrency
  **Published:** `17th February 2017`
  **NeKI brief:** Explores Refactoring Slow and Steady in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [what you should never do](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i) — iOS Dev Weekly · Issue 288 — Article · Topics: Concurrency
  **Published:** `17th February 2017`
  **NeKI brief:** There is a very old, and very famous blog post from Joel Spolsky that states that the “single worst strategic mistake that any software company can make” is to rewrite an app from scratch.
- [Refactoring singleton usage in Swift](http://www.jessesquires.com/refactoring-singletons-in-swift) — iOS Dev Weekly · Issue 288 — Article · Topics: Concurrency · Swift
  **Published:** `17th February 2017`
  **NeKI brief:** Explores Refactoring singleton usage in Swift in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [AsyncDisplayKit 2.0](https://github.com/facebook/AsyncDisplayKit/releases/tag/2.0) — iOS Dev Weekly · Issue 280 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `9th December 2016`
  **NeKI brief:** Examines AsyncDisplayKit 2.0, focusing on big changes if you’re using asyncdisplaykit, and from the stats in this post it appears that many people are as it’s…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [migration guide](http://asyncdisplaykit.org/docs/adoption-guide-2-0-beta1.html) — iOS Dev Weekly · Issue 280 — Article · Topics: Concurrency · Cross-Platform & Web
  **Published:** `9th December 2016`
  **NeKI brief:** Examines Texture. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [RefactoratorApp](https://github.com/johnno1962/RefactoratorApp) — iOS Dev Weekly · Issue 279 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd December 2016`
  **NeKI brief:** Examines RefactoratorApp, focusing on it’s pretty clear that apple don’t see refactoring support for swift as any kind of priority in xcode, it’s been more…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Swift renaming plugin](https://github.com/johnno1962/Refactorator) — iOS Dev Weekly · Issue 279 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd December 2016`
  **NeKI brief:** Provides the Refactorator source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Overdrive](https://github.com/arikis/Overdrive) — iOS Dev Weekly · Issue 277 — Source repository · Topics: Concurrency · Dependency Injection · Developer Tools
  **Published:** `18th November 2016`
  **NeKI brief:** Examines Overdrive, focusing on said sikira with a really nice looking concurrency library built on top of gcd. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Import: Xcode extension to automatically add imports](https://github.com/markohlebar/Import) — iOS Dev Weekly · Issue 272 — Source repository · Topics: Concurrency · Developer Tools · Xcode
  **Published:** `14th October 2016`
  **NeKI brief:** Examines Import: Xcode extension to automatically add imports, focusing on let’s face it, there’s a definite lack of code assistance and refactoring tools in xcode, especially when writing swift. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [video recorded recently](https://realm.io/news/tryswift-ryan-nystrom-refactoring-at-scale-lessons-learned-rewriting-instagram-feed) — iOS Dev Weekly · Issue 272 — Article · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `14th October 2016`
  **NeKI brief:** Examines video recorded recently, focusing on iglistkit is a new open source library focused on splitting up your massive collection view controllers, and also being…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [PMHTTP](https://github.com/postmates/PMHTTP) — iOS Dev Weekly · Issue 264 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `18th August 2016`
  **NeKI brief:** Examines PMHTTP, focusing on kevin ballard with a new networking library written in swift but compatible with objective-c, pmhttp. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [pretty complicated](https://infinitediaries.net/how-to-fix-ios-9-x-safarimail-link-bug) — iOS Dev Weekly · Issue 244 — Article · Topics: Concurrency
  **Published:** `1st April 2016`
  **NeKI brief:** The unfortunate part of the bug is that once you’d run into it, fixing it was pretty complicated. Ben Collier has a good write up of the possible causes of the problem and it looks like it was a combination of factors, rather than purely the large…
- [possible causes of the problem](https://bencollier.net/2016/03/unable-to-open-links-in-safari-mail-or-messages-on-ios-9-3) — iOS Dev Weekly · Issue 244 — Article · Topics: Concurrency
  **Published:** `1st April 2016`
  **NeKI brief:** Examines The unfortunate part of the bug is that once you’d run into it, fixing it was pretty complicated. Ben Collier has a good write up of the possible causes of the problem and it looks like it was a combination of factors, r Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Why Swift guard Should Be Avoided](https://medium.com/swift-programming/why-swift-guard-should-be-avoided-484cfc2603c5) — iOS Dev Weekly · Issue 231 — Article · Topics: Concurrency · Swift
  **Published:** `1st January 2016`
  **NeKI brief:** Explains Why Swift guard Should Be Avoided with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Getting app coverage that actually sells your app](http://theappfactor.com/developer-tips-getting-app-coverage-that-actually-sells-your-app) — iOS Dev Weekly · Issue 223 — Article · Topics: Concurrency
  **Published:** `6th November 2015`
  **NeKI brief:** Explains Getting app coverage that actually sells your app with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [SwiftGo](https://github.com/Zewo/SwiftGo) — iOS Dev Weekly · Issue 219 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `9th October 2015`
  **NeKI brief:** Provides the SwiftGo source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [libmill](https://github.com/sustrik/libmill) — iOS Dev Weekly · Issue 219 — Source repository · Topics: Concurrency · Developer Tools · Performance
  **Published:** `9th October 2015`
  **NeKI brief:** Provides the libmill source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Async](https://github.com/duemunk/Async) — iOS Dev Weekly · Issue 218 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd October 2015`
  **NeKI brief:** Provides the Async source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [designing Twitterrific for the watch](http://blog.iconfactory.com/2015/04/twitterrific-for-apple-watch) — iOS Dev Weekly · Issue 198 — Article · Topics: Concurrency · Objective-C & Cocoa
  **Published:** `15th May 2015`
  **NeKI brief:** Examines What would a Twitter app look like on the watch? Looks like you’ll be able to find out on the 24th. Ged Maheux explains some of the design decisions that went into the process. Instead of a timeline (the phone is much be Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Same Tests, Different Class](http://indiestack.com/2015/01/same-tests-different-class) — iOS Dev Weekly · Issue 182 — Article · Topics: Concurrency · Networking · Testing
  **Published:** `23rd January 2015`
  **NeKI brief:** Explains Same Tests Different Class with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [follow up discussion](http://indiestack.com/2015/01/brents-feedback) — iOS Dev Weekly · Issue 182 — Article · Topics: Concurrency · Networking · Testing
  **Published:** `23rd January 2015`
  **NeKI brief:** Explains follow up discussion with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Achieving 60 FPS Scrolling with AsyncDisplayKit](http://www.raywenderlich.com/86365/asyncdisplaykit-tutorial-achieving-60-fps-scrolling) — iOS Dev Weekly · Issue 174 — Tutorial · Topics: Concurrency · Product Design
  **Published:** `28th November 2014`
  **NeKI brief:** Explains Achieving 60 FPS Scrolling with AsyncDisplayKit with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [videos](https://www.youtube.com/watch?v=-IPMNWqA638) — iOS Dev Weekly · Issue 168 — Video · Topics: Concurrency · Graphics, Media & Games
  **Published:** `17th October 2014`
  **NeKI brief:** Explains the engineering behind Facebook Paper's AsyncDisplayKit, particularly asynchronous UI rendering used to keep interaction and animation smooth. Valuable historical context for Texture-style architectures and off-main-thread display work.
- [GitHub repository](https://github.com/albertodebortoli/ADBActors) — iOS Dev Weekly · Issue 147 — Source repository · Topics: Concurrency · Developer Tools · Objective-C & Cocoa
  **Published:** `23rd May 2014`
  **NeKI brief:** Provides the GitHub repository source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [PromiseKit](https://github.com/mxcl/PromiseKit) — iOS Dev Weekly · Issue 143 — Source repository · Topics: Concurrency · Developer Tools
  **Published:** `25th April 2014`
  **NeKI brief:** Provides the PromiseKit source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Part two of the talk is also online here](http://vimeo.com/90642682) — iOS Dev Weekly · Issue 140 — Video · Topics: Concurrency · Graphics, Media & Games · Objective-C & Cocoa
  **Published:** `4th April 2014`
  **NeKI brief:** Chris Eidhof with a collection of tips and tricks on asynchronous programming from Cocoaheads Kiev recently. Part two of the talk is also online here.
- [Bolts](https://github.com/BoltsFramework/Bolts-iOS) — iOS Dev Weekly · Issue 131 — Source repository · Topics: Concurrency · Dependency Injection · Developer Tools
  **Published:** `31st January 2014`
  **NeKI brief:** Provides the Bolts source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [AGAsyncTestHelper](https://github.com/hfossli/AGAsyncTestHelper) — iOS Dev Weekly · Issue 109 — Source repository · Topics: Concurrency · Developer Tools · Testing
  **Published:** `30th August 2013`
  **NeKI brief:** Provides the AGAsyncTestHelper source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Callbacks as our Generations’ Go To Statement](http://tirania.org/blog/archive/2013/Aug-15.html) — iOS Dev Weekly · Issue 107 — Article · Topics: Concurrency · Cross-Platform & Web · Objective-C & Cocoa
  **Published:** `16th August 2013`
  **NeKI brief:** Explains Callbacks as our Generations’ Go To Statement with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [xScope Mirror for iOS 7](http://design.iconfactory.com/xscope-mirror-for-ios-7) — iOS Dev Weekly · Issue 107 — Article · Topics: Concurrency
  **Published:** `16th August 2013`
  **NeKI brief:** I love when people publish iterations of a new icon design and I couldn’t resist linking to this one from Iconfactory. Follow the design of the iOS 7 icon for xScope Mirror’s icon through 5 versions ending in a beautiful icon which fits beautifully into the…
- [iOS Artwork Extractor](https://github.com/0xced/iOS-Artwork-Extractor) — iOS Dev Weekly · Issue 99 — Source repository · Topics: Concurrency · Developer Tools · Xcode
  **Published:** `21st June 2013`
  **NeKI brief:** Provides the iOS Artwork Extractor source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [MSCachedAsyncViewDrawing](https://github.com/mindsnacks/MSCachedAsyncViewDrawing) — iOS Dev Weekly · Issue 68 — Source repository · Topics: Concurrency · Developer Tools · Graphics, Media & Games
  **Published:** `16th November 2012`
  **NeKI brief:** Provides the MSCachedAsyncViewDrawing source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [My Top 5 Factors for iOS Contracting Success](http://www.escortmissions.com/blog/2012/6/10/my-top-5-factors-for-ios-contracting-success.html) — iOS Dev Weekly · Issue 46 — Article · Topics: Concurrency · Cross-Platform & Web · Developer Career & Practice
  **Published:** `15th June 2012`
  **NeKI brief:** Examines A solid list of tips for those of you just starting out as independent or freelance developers from Carl Brown although I would say that any developer should be doing most of these. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [UIKit Artwork Extractor](https://github.com/0xced/UIKit-Artwork-Extractor) — iOS Dev Weekly · Issue 35 — Source repository · Topics: Concurrency · Developer Tools · UIKit
  **Published:** `30th March 2012`
  **NeKI brief:** Provides the UIKit Artwork Extractor source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Iterative data loading in Swift](https://go.peterfriese.dev/swift-iterative-data-loading-in-swift?s=web&t=ext) — Not only Swift · Issue 106 — Article · Topics: Concurrency · Health Apps · Performance
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Sendable and @Sendable closures explained with code examples](https://go.peterfriese.dev/swift-sendable-protocol-closures?s=web&t=ext) — Not only Swift · Issue 100 — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains how Sendable conformance and @Sendable closures let the compiler check values crossing actors, tasks and other isolation domains, including implicit value-type conformance and unsafe escape hatches.
- [Adaptive SwiftUI toolbars in iOS 27](https://go.peterfriese.dev/swiftui-adaptive-swiftui-toolbars-in-ios-27?s=web&t=ext) — Not only Swift · Issue 100 — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Explains iOS 27 toolbar visibility priorities, explicit overflow placement, trailing-edge pinning and navigation-bar minimization so important actions survive compact layouts.
- [Making a SwiftUI sheet automatically size to fit its content](https://go.peterfriese.dev/swiftui-making-a-sheet-automatically-size?s=web&t=ext) — Not only Swift · Issue 99 — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Builds a SwiftUI sheet whose detent follows measured content instead of a fixed fraction of the screen. Use it when content-driven sizing matters, testing measurement loops, dynamic type, rotation, and interactive dismissal.
- [several of my talks](https://speakerdeck.com/peterfriese/building-reusable-swiftui-components-98b3272c-3056-44ad-879c-2780c1f89e2d?slide=57) — Not only Swift · Issue 98 — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Presents techniques for separating SwiftUI rendering from business logic and shaping reusable components with explicit inputs. The deck is useful when a large view mixes ownership, actions, and presentation in ways that make previews and tests brittle.
- [decision framework](https://emredegirmenci.substack.com/i/204279449/practical-checklist-what-i-use-in-code-reviews-now) — Not only Swift · Issue 98 — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Provides a code-review checklist for deciding whether SwiftUI extraction should become a subview, a builder, or remain local. Use the deep link as the actionable companion to the article’s broader decomposition argument.
- [flatMapLatest in swift-async-algorithms](https://github.com/apple/swift-async-algorithms/releases/tag/1.1.3) — Not only Swift · Issue 95 — Source repository · Topics: Concurrency · Swift · Testing
  **NeKI brief:** Explores flatMapLatest in swift-async-algorithms with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [SwiftUI-Agent-Skill: Expert reviews for your codebase](https://github.com/twostraws/SwiftUI-Agent-Skill) — Not only Swift · Issue 95 — Source repository · Topics: Composable Architecture · Swift · SwiftUI
  **NeKI brief:** Provides a reusable SwiftUI-focused agent skill with guidance for generating and reviewing views. Useful as a concrete prompt and workflow artifact when evaluating AI-assisted UI composition, accessibility, and maintainability in a project.
- [Designing Swift Errors for an SDK](https://nonstrict.eu/blog/2026/designing-swift-errors-for-an-sdk) — Not only Swift · Issue 93 — Article · Topics: Concurrency · Swift
  **NeKI brief:** This article covers designing stable, expressive error APIs for Swift SDKs. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [collection of tools and utilities for Swift and SwiftUI development](https://github.com/hmlongco/Runes) — Not only Swift · Issue 92 — Source repository · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** This source repository covers reusable Swift and SwiftUI extensions and modifiers. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [The Secret to Buttery Smooth SwiftUI](https://www.swiftdifferently.com/blog/swiftui/swiftui-performance-article) — Not only Swift · Issue 92 — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Explores practical causes of sluggish SwiftUI rendering and techniques for reducing unnecessary work. Useful as a performance checklist before profiling view identity, expensive body computations, and state-driven update frequency with Instruments.
- [Jules Companion: A native home for Google's agent](https://github.com/simpsoka/jules-companion) — Not only Swift · Issue 91 — Source repository · Topics: AI Development · Concurrency · Developer Tools
  **NeKI brief:** Jules Companion is a native application that provides a home for Google's Jules coding agent. The repository is a concrete reference for integrating an agent-oriented workflow into a native app and for examining the project structure behind that experience.
- [SKILL.md](https://github.com/pepicrft/fuckingapproachableswiftconcurrency/blob/main/src/SKILL.md) — Not only Swift · Issue 89 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** This source repository covers the accompanying AGENTS skill source for the concurrency guide. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [English version for humans](https://github.com/pepicrft/fuckingapproachableswiftconcurrency/blob/main/src/en/index.md) — Not only Swift · Issue 89 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** This source repository covers the human-readable source of the concurrency guide. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [join my livestream](https://www.youtube.com/watch?v=1OJe57kDf3Y) — Not only Swift · Issue 88 — Video · Topics: Concurrency · Swift
  **NeKI brief:** This livestream explores adding AsyncSequence support to Firebase. The recording provides a concrete implementation discussion around asynchronous streams and their integration with Firebase APIs in Swift applications.
- [since I last did a livestream](https://www.youtube.com/watch?v=jxootvtpEZ8&list=PLsnLd2esiGRTmfGZcZMnEy6hkBHXBH_en&index=2) — Not only Swift · Issue 88 — Video · Topics: Concurrency
  **NeKI brief:** This livestream focuses on Firebase and AsyncStream usage in Swift. It provides a concrete walkthrough of asynchronous event delivery and the practical considerations when connecting stream-based Swift code to Firebase workflows.
- [Play](https://youtube.com/watch?v=1OJe57kDf3Y) — Not only Swift · Issue 88 — Video · Topics: Concurrency
  **NeKI brief:** This livestream explores adding AsyncSequence support to Firebase. The recording provides a concrete implementation discussion around asynchronous streams and their integration with Firebase APIs in Swift applications.
- [Swift Error Handling Done Right: Overcoming the Objective-C Error Legacy](https://www.fline.dev/swift-error-handling-done-right-overcoming-the-objective-c-error-legacy) — Not only Swift · Issue 80 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **NeKI brief:** Presents a concrete implementation of Swift Error Handling Done Right: Overcoming the Objective-C Error Legacy. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Building a MCP Server in Swift](https://adamwulf.me/2025/03/building-a-mcp-server-in-swift) — Not only Swift · Issue 78 — Article · Topics: AI Development · Combine & Reactive Programming · Swift
  **NeKI brief:** Describes Building a MCP Server in Swift, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Resolver](https://github.com/hmlongco/Resolver) — Not only Swift · Issue 77 — Source repository · Topics: Architecture · Swift · SwiftUI
  **NeKI brief:** This source repository covers Resolver's dependency-injection approach and its deprecated status. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Navigator: Advanced Navigation Support for SwiftUI.](https://github.com/hmlongco/Navigator) — Not only Swift · Issue 77 — Source repository · Topics: Architecture · Swift · SwiftUI
  **NeKI brief:** Navigator provides a SwiftUI navigation abstraction centered on route-driven presentation. Use it to compare centralized routing decisions with native NavigationStack state when complex flows need testable deep-link handling.
