# Performance

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** Profiling, Instruments, rendering cost, launch time, memory, and runtime efficiency.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **565**

## Direct-source reading

- [xctrace: Parse Xcode Instruments Traces with AI Agents](https://www.avanderlee.com/ai-development/xctrace-parse-xcode-instruments-traces-with-ai-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-11-30T11:05:00+00:00`
  **NeKI brief:** Compares three agent analyses of the same Instruments trace and finds recurring export overhead and inconsistent secondary findings. Extracts and ranks the measurements with reusable code, then gives the agent a compact result to investigate.
- [Xcode MCP vs xcodebuild: Build Speed Compared - SwiftLee](https://www.avanderlee.com/ai-development/xcode-mcp-vs-xcodebuild) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-11-23T14:54:13+00:00`
  **NeKI brief:** Benchmarks Xcode MCP builds and tests against xcodebuild on one project and machine. Separates small repeated runs, full test suites, structured diagnostics and the cache effects of switching tools in the same worktree.
- [Scroll-driven effects in SwiftUI: phases, geometry and scroll state](https://nilcoalescing.com/blog/ScrollDrivenEffectsInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-11-19`
  **NeKI brief:** Compares scroll transitions and geometry-derived visual effects with state driven by scroll geometry and visibility. Uses carousel examples to show when a view-local effect suffices and when an Equatable value or visibility threshold limits state updates.
- [SwiftUI Performance: Find Redraws in Xcode Instruments - SwiftLee](https://www.avanderlee.com/swiftui/swiftui-performance-xcode-instruments) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-10-19T11:27:45+00:00`
  **NeKI brief:** Profiles a focused interaction with Instruments' SwiftUI template, then follows View Body Updates from hierarchy totals to individual durations and root causes. Distinguishes expensive updates from frequent cheap redraws and calls for repeat measurements after changes.
- [Agentic iOS Development with RocketSim and RocketTrace](https://www.avanderlee.com/ai-development/agentic-ios-development-rocketsim-rockettrace) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-10-12T15:51:12+00:00`
  **NeKI brief:** Shows four agent workflows combining simulator interaction, accessibility audits, analytics, screenshot tooling, and performance traces. Emphasizes reviewing evidence before edits and records cases where incomplete attribution or missing post-change measurements leave performance conclusions open.
- [Introducing RocketTrace: Using Xcode Instruments with AI Agents - SwiftLee](https://www.avanderlee.com/ai-development/introducing-rockettrace-using-xcode-instruments-with-ai-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-10-05T07:58:25+00:00`
  **NeKI brief:** Demonstrates recording and querying Instruments analyses through RocketTrace's CLI, from compact triage to individual findings. Explains local processing, repeat-run comparisons, and a vendor benchmark whose limited trace coverage and agent reading choices constrain its conclusions.
- [Iterative data loading in Swift | Swift with Majid](https://swiftwithmajid.com/2026/09/29/iterative-data-loading-in-swift) — Swift with Majid · article catalogue
  **Published:** `2026-09-29T00:00:00+00:00`
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Diagnosing ForEach performance issues in SwiftUI lazy containers](https://nilcoalescing.com/blog/DiagnosingForEachPerformanceIssuesInSwiftUILazyContainers) — Nil Coalescing · article catalogue
  **Published:** `2026-09-16`
  **NeKI brief:** Shows how to enable SwiftUI's ForEach slow-path diagnostic, interpret variable-view-count warnings in List and lazy containers, and restructure conditional or multi-view row content so lazy reuse stays predictable.
- [The iOS Simulator Inside Cursor, Claude Code, and Codex - SwiftLee](https://www.avanderlee.com/ai-development/the-ios-simulator-inside-cursor-claude-code-and-codex) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-09-07T13:07:15+00:00`
  **NeKI brief:** Shows how keeping a live iOS Simulator beside an agentic editor shortens the prompt, run, and review loop for interface work. It also frames visual inspection and performance evidence as continuing developer responsibilities.
- [ContentBuilder Explained - The Secret Behind SwiftUI's Type-Checking Speedup](https://fatbobman.com/en/posts/contentbuilder-explained) — Fatbobman · article catalogue
  **Published:** `2026-08-12T14:00:00.000Z`
  **NeKI brief:** Dissects ContentBuilder as a separation between content construction and protocol-specific validation, then benchmarks the resulting type-checking gains. It also explains where the pattern helps shared SwiftUI APIs and where it is not a cure-all.
- [Tracking value sources to prevent recursive SwiftUI updates](https://nilcoalescing.com/blog/TrackingValueSourcesToPreventRecursiveSwiftUIUpdates) — Nil Coalescing · article catalogue
  **Published:** `2026-08-04`
  **NeKI brief:** Tags binding writes with a custom SwiftUI transaction value so wrapped text views can recognise their own updates. This avoids repeated large-string comparisons, redundant layout and cursor jumps in UITextView or NSTextView representables.
- [Keeping canvas interactions responsive with frame reprojection](https://nilcoalescing.com/blog/KeepingCanvasInteractionsResponsiveWithFrameReprojection) — Nil Coalescing · article catalogue
  **Published:** `2026-07-28`
  **NeKI brief:** Shows how Exsto keeps large Metal canvases responsive by reprojecting the last rendered frame while a newer offscreen frame is queued, then synchronising transform and texture updates with CAMetalLayer, CATransaction, overdraw, and gesture-time MSAA reduction.
- [Combine: Getting Started | Kodeco](https://www.kodeco.com/7864801-combine-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Combine’s Publisher and Subscriber model is introduced through event streams and composition. Follow it to understand cancellation and backpressure boundaries before migrating callback-heavy code, rather than treating operators as interchangeable syntax for async work.
- [Multiple Managed Object Contexts with Core Data Tutorial | Kodeco](https://www.kodeco.com/7586-multiple-managed-object-contexts-with-core-data-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Multiple Core Data contexts are introduced as a way to isolate work and reduce UI contention, with performance implications that still require current-API verification.
- [Updated Course: Intermediate Core Data | Kodeco](https://www.kodeco.com/751-updated-course-intermediate-core-data) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Summarizes intermediate Core Data patterns beyond basic setup. It is useful for tracing managed-object contexts, fetch behavior, and persistence boundaries before introducing custom repository abstractions.
- [RWDevCon 2017 Vault Free Tutorial #1: Swift Memory Management | Kodeco](https://www.kodeco.com/651-rwdevcon-2017-vault-free-tutorial-1-swift-memory-management) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Presents Swift memory-management concepts with debugging-oriented analysis. Useful for recognizing reference-cycle symptoms and connecting runtime inspection to ownership changes in a high-performance app.
- [ALT-U Live Online Training: iOS Debugging, Auto Layout, and Instruments | Kodeco](https://www.kodeco.com/533-alt-u-live-online-training-ios-debugging-auto-layout-and-instruments) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This training overview combines debugging, Auto Layout and Instruments as complementary diagnostic skills. Its useful takeaway is workflow sequencing: establish evidence with tools before changing constraints or performance-sensitive code.
- [Data Structures and Algorithms in Swift: Heap Sort | Kodeco](https://www.kodeco.com/53-data-structures-and-algorithms-in-swift-heap-sort) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The heap-sort chapter traces heap construction, ordering and complexity in Swift. Follow it when validating algorithmic assumptions or teaching priority-queue mechanics, then compare the hand-built version with standard-library collections.
- [HEIC Image Compression for iOS | Kodeco](https://www.kodeco.com/4726843-heic-image-compression-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The HEIC compression tutorial compares image formats and quality/size outcomes for iOS. It is useful when tuning storage and upload costs, while keeping decoder support and fallback conversion in mind for interoperability.
- [Intermediate Core Data | Kodeco](https://www.kodeco.com/3815-intermediate-core-data) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores intermediate Core Data concepts beyond a basic fetch-and-save flow. Useful for evaluating context behavior, relationships, and persistence design when an application's data model starts carrying real synchronization and lifecycle complexity.
- [Testing in iOS | Kodeco](https://www.kodeco.com/3493-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces practical iOS testing techniques and test-target organization. Follow it when auditing an older project’s coverage boundaries, especially the separation between deterministic logic and simulator-dependent behavior.
- [XML Tutorial for iOS: How To Choose The Best XML Parser for Your iPhone Project | Kodeco](https://www.kodeco.com/3145-xml-tutorial-for-ios-how-to-choose-the-best-xml-parser-for-your-iphone-project) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Compares XML parser options for an iOS project. Useful for choosing between streaming, tree-based, and third-party approaches based on document size, traversal needs, and API ergonomics.
- [Performance-Profiling Swift on Linux: Getting Started | Kodeco](https://www.kodeco.com/31390549-performance-profiling-swift-on-linux-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Linux perf samples, events, call graphs, frame pointers, DWARF metadata, and Swift symbol demangling to isolate hotspots. Useful when a server-side Swift slowdown cannot be diagnosed from wall-clock timing alone and needs stack-level evidence.
- [Facebook Tutorial for iOS: How To Get a User Profile with Facebook’s New Graph API from your iPhone App | Kodeco](https://www.kodeco.com/3118-facebook-tutorial-for-ios-how-to-get-a-user-profile-with-facebook-s-new-graph-api-from-your-iphone-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The profile tutorial retrieves remote user data through Facebook’s older Graph API. Follow it to identify permission, parsing and identity boundaries when maintaining integrations that predate modern OAuth and privacy requirements.
- [Instruments Tutorial for iOS: How To Debug Memory Leaks | Kodeco](https://www.kodeco.com/3089-instruments-tutorial-for-ios-how-to-debug-memory-leaks) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Zombies, static analysis, and the Leaks instrument to locate an object-lifetime problem. Useful for following a memory issue from a crash-like symptom to evidence about which object should have been released or broken from a cycle.
- [iOS Code Signing: Under The Hood | Kodeco](https://www.kodeco.com/3078-ios-code-signing-under-the-hood) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains signing identities, certificates, public-key cryptography, and the objects involved in iOS code signing. Useful for debugging provisioning failures by distinguishing a build signature from distribution policy and device trust.
- [25 iOS App Performance Tips & Tricks | Kodeco](https://www.kodeco.com/2752-25-ios-app-performance-tips-tricks) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Collects performance techniques across startup, memory, rendering, and responsiveness. Useful as a diagnostic checklist after measuring a concrete bottleneck rather than premature optimization.
- [Monitoring for iOS with MetricKit: Getting Started | Kodeco](https://www.kodeco.com/20952676-monitoring-for-ios-with-metrickit-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores MXMetricManager payloads, signposts, diagnostics, call-stack trees, exits, and Organizer reports. Useful for instrumenting production-only performance and stability evidence that normal debug sessions cannot reproduce across a user population.
- [Advanced Swift: Values and References | Kodeco](https://www.kodeco.com/1940309-advanced-swift-values-and-references) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Value and reference semantics are compared through Swift’s mutation model and local reasoning benefits. The article is a useful refresher when deciding whether shared identity is required or whether copying makes state ownership safer.
- [Swift Algorithms: Getting Started | Kodeco](https://www.kodeco.com/18517868-swift-algorithms-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Swift algorithm implementations and the data structures supporting them. Follow it when choosing standard-library building blocks versus custom algorithms, with complexity and testability kept visible.
- [Instruments Tutorial with Swift: Getting Started | Kodeco](https://www.kodeco.com/16126261-instruments-tutorial-with-swift-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Instruments for time profiling, allocations, generation analysis, persistent-object discovery, and reference-cycle diagnosis. Useful for moving from a symptom such as memory growth or jank to a trace-backed explanation before changing application code.
- [Dependency Injection Tutorial for iOS: Getting Started | Kodeco](https://www.kodeco.com/14223279-dependency-injection-tutorial-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Dependency injection is applied to a SwiftUI profile flow so services can be replaced and tested. Follow it to see constructor and environment trade-offs, particularly how much global convenience is acceptable before dependencies become implicit.
- [Top 5 iOS and Swift Newsletters | Kodeco](https://www.kodeco.com/1156-top-5-ios-and-swift-newsletters) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Curates Swift and iOS newsletters for continued technical discovery. Use it as a source-routing lead, then verify each linked publication independently rather than treating the list as technical evidence itself.
- ["The SwiftUI Way" book update: expanded guidance on data flow and performance](https://nilcoalescing.com/blog/TheSwiftUIWayUpdateJuly2026) — Nil Coalescing · article catalogue
  **Published:** `2026-07-14`
  **NeKI brief:** The SwiftUI Way update records changed patterns and examples as the framework evolves, making it a versioned perspective rather than a normative reference.
- [Designing a custom lazy list in SwiftUI with better performance](https://nilcoalescing.com/blog/CustomLazyListInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-06-10`
  **NeKI brief:** Constructs a custom lazy list to control virtualization and layout beyond List's built-in behavior. Useful when custom scrolling visuals or cell composition require more control than standard list styles provide.
- [Core Data + Observation - From Property-Level Reactivity to a Freer Mental Model](https://fatbobman.com/en/posts/core-data-observation-freer-mental-model) — Fatbobman · article catalogue
  **Published:** `2026-06-03T14:00:00.000Z`
  **NeKI brief:** Explains how Core Data observation shifts from property-level change tracking toward a broader data-flow model, clarifying where SwiftUI invalidation and persistence boundaries meet.
- [Taming Row Height and Spacing Jumps in SwiftUI List with a Custom Layout](https://fatbobman.com/en/posts/taming-row-height-and-spacing-jumps) — Fatbobman · article catalogue
  **Published:** `2026-05-27T14:00:00.000Z`
  **NeKI brief:** Addresses List row-height animation jumps by separating displayed state from source data and combining Animatable, custom Layout, and layout values. Useful when a dynamic SwiftUI row disappears before its size transition can interpolate smoothly.
- [Using Xcode Instruments to optimize Swift Concurrency Code - SwiftLee](https://www.avanderlee.com/concurrency/using-xcode-instruments-to-optimize-swift-concurrency-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-05-26T07:36:44+00:00`
  **NeKI brief:** Uses Instruments’ concurrency and time-based views to correlate task execution with latency, then validates a change with a second recording. The workflow is a practical guard against optimizing async code from source inspection alone.
- [Unexpected Task suspension points in Swift Concurrency - SwiftLee](https://www.avanderlee.com/concurrency/unexpected-task-suspension-points-in-swift-concurrency) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-05-04T06:41:29+00:00`
  **NeKI brief:** Explains why seemingly synchronous sections can suspend at hidden async boundaries, such as actor hops and awaited calls inside expressions. The examples help locate latency and ordering surprises when reading concurrent Swift code.
- [Xcode Instruments Time Profiler: Improve performance with AI](https://www.avanderlee.com/ai-development/xcode-instruments-time-profiler-improve-performance-with-ai) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-20T09:45:14+00:00`
  **NeKI brief:** Combines Time Profiler recordings with an AI-assisted investigation loop: capture a hot stack, provide the relevant code, and validate the proposed change with another profile. It emphasizes evidence-based optimization over guessing from source alone.
- [Network Requests Optimization using Xcode's Simulator & Agents - SwiftLee](https://www.avanderlee.com/ai-development/network-requests-optimization-using-xcodes-simulator-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-14T09:06:47+00:00`
  **NeKI brief:** Combines simulator observation with agent-assisted profiling to inspect slow network requests, identify repeated work, and verify improvements. It provides a concrete loop for measuring request behavior rather than trusting perceived UI responsiveness.
- [Is SwiftUI finally as fast as UIKit in iOS 26?](https://blog.jacobstechtavern.com/p/swiftui-vs-uikit) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2026-03-09T16:01:18.122Z`
  **NeKI brief:** Compare SwiftUI and UIKit performance with equivalent view hierarchies, realistic data, and measured scrolling or interaction workloads. Use profiling evidence to locate layout, diffing, or rendering bottlenecks, then bridge to UIKit only where a specific capability or performance constraint requires it.
- [From Pixel Capture to Metadata - Reimagining Screen Recording Architecture on macOS](https://fatbobman.com/en/posts/screensage-from-pixel-to-meta) — Fatbobman · article catalogue
  **Published:** `2026-02-04T14:12:00.000Z`
  **NeKI brief:** Uses a macOS recorder to connect ScreenCaptureKit and Metal capture, bitrate control, crash recovery, multi-window behavior, and SwiftUI timeline performance. The engineering log helps separate recording architecture from product-facing metadata workflows.
- [How Mobile Apps Can Finally Use Affiliate Marketing Without Breaking In-App Purchases - iOS Dev Tools](https://iosdev.tools/blog/insertaffiliate) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-02-03T20:37:08+00:00`
  **NeKI brief:** Presents How Mobile Apps Can Finally Use Affiliate Marketing Without Breaking In-App Purchases as an Apple-platform development resource. Use the profile to understand its concrete role, then check the linked project for current capabilities and maintenance status.
- [Solving SwiftUI Pain Points and Performance Bottlenecks - Zipic Development Technical Retrospective](https://fatbobman.com/en/posts/zipic-3-technical-details) — Fatbobman · article catalogue
  **Published:** `2025-12-22T14:10:00.000Z`
  **NeKI brief:** Explains Zipic's SwiftUI adaptation, Core Graphics and PDF compression work, Raycast integration, and performance fixes. The retrospective connects low-level image processing with native macOS interaction and component constraints.
- [Copy-on-write teaches you EVERYTHING about Swift Internals 🐮](https://blog.jacobstechtavern.com/p/copy-on-write-swift-internals) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-12-15T16:01:29.247Z`
  **NeKI brief:** Uses copy-on-write storage to expose Swift value semantics, uniqueness checks, heap allocation, and mutation behavior, helping developers reason about when apparently cheap collection copies actually trigger expensive duplication.
- [From YaoYao to Tooboo - watchOS Development Pitfalls and Practical Tips](https://fatbobman.com/en/posts/watchos-development-pitfalls-and-practical-tips) — Fatbobman · article catalogue
  **Published:** `2025-12-10T14:12:00.000Z`
  **NeKI brief:** Collects production lessons from two watch apps on phone-watch synchronization, mutual launching, abnormal restart recovery, leaks, and battery use. It highlights lifecycle and resource constraints that are difficult to expose in simple watchOS samples.
- [Monitoring app performance with MetricKit | Swift with Majid](https://swiftwithmajid.com/2025/12/09/monitoring-app-performance-with-metrickit) — Swift with Majid · article catalogue
  **Published:** `2025-12-09T00:00:00+00:00`
  **NeKI brief:** Uses MetricKit diagnostics to move beyond the aggregate metrics in Xcode Organizer and build more detailed monitoring for crashes, hangs, launches, memory, energy, and terminations.
- [Deep Dive into iMessage - Behind the Making of an Agent](https://fatbobman.com/en/posts/deep-dive-into-imessage) — Fatbobman · article catalogue
  **Published:** `2025-11-19T14:12:00.000Z`
  **NeKI brief:** Investigates iMessage storage through SQLite and Core Data timestamps, then uses imessage-kit to build an automation agent. The article is a concrete reference for understanding macOS message data boundaries and automation risks.
- [Bugfender: Catch Bugs Before Users Notice - iOS Dev Tools](https://iosdev.tools/blog/bugfender) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-11-04T09:24:37+00:00`
  **NeKI brief:** Profiles Bugfender as catch Bugs Before Users Notice. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Build performance analysis for speeding up Xcode builds - SwiftLee](https://www.avanderlee.com/optimization/analysing-build-performance-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-27T10:32:43+00:00`
  **NeKI brief:** Uses Xcode's build reports and timing data to identify slow compilation, then narrows work to expensive files, type checking, and dependency structure. The workflow turns an otherwise vague 'build is slow' complaint into measurable candidates.
- [The 5 biggest mistakes iOS Developers make with async/await - SwiftLee](https://www.avanderlee.com/concurrency/the-5-biggest-mistakes-ios-developers-make-with-async-await) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-07T07:02:52+00:00`
  **NeKI brief:** Reviews common async/await errors such as unstructured tasks, missing cancellation, actor misuse, and accidental sequential work. Each example links the symptom to a safer structured-concurrency design, making it useful during code review.
- [App Store Optimization: Real-world Best Practices - SwiftLee](https://www.avanderlee.com/optimization/app-store-optimization-real-world-best-practices) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-09-23T08:03:19+00:00`
  **NeKI brief:** Connects App Store metadata, screenshots, localization, and experiment results to discoverability and conversion decisions. The real-world workflow is useful when prioritizing store changes with measurable funnel impact rather than aesthetic preference.
- [A Peek into My Debugging Process (With Real Examples)](https://www.polpiella.dev/how-i-fix-bugs-in-my-apps) — Pol Piella · article catalogue
  **Published:** `2025-07-22T00:00:00.000Z`
  **NeKI brief:** Describes an evidence-first bug-fixing workflow that captures reproduction, narrows the failing path, and adds regression coverage. Useful as a practical debugging process rather than a framework recipe.
- [Threads vs. Tasks in Swift Concurrency - SwiftLee](https://www.avanderlee.com/concurrency/threads-vs-tasks-in-swift-concurrency) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-07-21T23:00:00+00:00`
  **NeKI brief:** Contrasts OS threads with Swift tasks, explaining cooperative scheduling, suspension, and why task count need not equal thread count. The model helps reason about concurrency behavior without importing thread-centric assumptions into async code.
- [PlayCover: Run iOS Apps and Games Natively on Your Apple Silicon Mac - iOS Dev Tools](https://iosdev.tools/blog/playcover) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-16T14:09:10+00:00`
  **NeKI brief:** Profiles PlayCover as run iOS Apps and Games Natively on Your Apple Silicon Mac. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [High Performance SwiftData Apps](https://blog.jacobstechtavern.com/p/high-performance-swiftdata) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-07-14T15:02:48.303Z`
  **NeKI brief:** Investigates SwiftData performance problems through measurements and diagnosis rather than assuming the model layer is free. Use it to identify query, observation, and persistence costs before changing an app's storage design.
- [ASO.Report: Get Your App an Audit in Seconds - iOS Dev Tools](https://iosdev.tools/blog/asoreport) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-10T17:16:00+00:00`
  **NeKI brief:** Profiles ASO.Report as get Your App an Audit in Seconds. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [SwiftUI Scroll Performance: The 120FPS Challenge](https://blog.jacobstechtavern.com/p/swiftui-scroll-performance-the-120fps) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-05-05T15:00:38.653Z`
  **NeKI brief:** Profile SwiftUI scrolling against the frame budget, especially on high-refresh-rate devices, and reduce unnecessary state changes, layout work, and view identity churn. Use Instruments and realistic data to find hitches before replacing declarative structure with imperative optimizations.
- [Using equatable() to Avoid the NavigationLink Pre-Build Pitfall](https://fatbobman.com/en/posts/using-equatable-to-avoid-the-navigationlink-pre-build-pitfall) — Fatbobman · article catalogue
  **Published:** `2025-04-29T14:12:00.000Z`
  **NeKI brief:** Explains how NavigationLink can pre-build destination views and how equatable() can limit unnecessary work. Use it when diagnosing navigation performance and stabilizing expensive destination construction.
- [Building Type‑Safe, High‑Performance SwiftData / Core Data Models](https://fatbobman.com/en/posts/building-typesafe-highperformance-swiftdata-core-data-models) — Fatbobman · article catalogue
  **Published:** `2025-04-23T14:00:00.000Z`
  **NeKI brief:** Explores type-safe, high-performance model design across SwiftData and Core Data, with attention to schema choices and query behavior. Use it when shaping a persistence layer that balances compile-time clarity, migration needs, and runtime performance.
- [Using Instruments to profile a SwiftUI app – Donny Wals](https://www.donnywals.com/using-instruments-to-profile-a-swiftui-app) — Donny Wals · article catalogue
  **Published:** `2025-04-16T09:45:47+00:00`
  **NeKI brief:** Profiles a SwiftUI app with Instruments to connect view updates and runtime cost to measured workloads. Useful for replacing assumptions about rendering performance with trace evidence.
- [SwiftUI Grid, LazyVGrid, LazyHGrid Explained with Code Examples](https://www.avanderlee.com/swiftui/grid-lazyvgrid-lazyhgrid-gridviews) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-03-31T12:53:32+00:00`
  **NeKI brief:** Compares Grid, LazyVGrid, and LazyHGrid layout behavior, column definitions, and lazy rendering. The article helps select a grid based on content size and scrolling direction rather than treating the APIs as interchangeable.
- [Method dispatch mechanisms in Swift: static and dynamic dispatch](https://nilcoalescing.com/blog/MethodDispatchMechanismsInSwift) — Nil Coalescing · article catalogue
  **Published:** `2025-03-28`
  **NeKI brief:** Contrasts static and dynamic Swift dispatch mechanisms. Use it when protocol requirements, extensions, class inheritance, or generics produce a method call that resolves differently than expected.
- [SwiftData Limitations - What to Know Before Adopting SwiftData](https://fatbobman.com/en/posts/key-considerations-before-using-swiftdata) — Fatbobman · article catalogue
  **Published:** `2025-03-12T14:00:00.000Z`
  **NeKI brief:** Evaluates SwiftData's practical limits before adoption. Use it when deciding whether its model, migration, query, or synchronization behavior fits a production persistence requirement.
- [Lazy Initialization @State in SwiftUI - Overcoming Premature Object Creation](https://fatbobman.com/en/posts/lazy-initialization-state-in-swiftui) — Fatbobman · article catalogue
  **Published:** `2025-03-05T14:12:00.000Z`
  **NeKI brief:** Explains lazy @State initialization for avoiding premature object construction. Use it when a state-owned object is expensive or depends on inputs that should be captured only at the correct lifecycle point.
- [SwiftUI Performance - How to use UIKit | Swift with Majid](https://swiftwithmajid.com/2025/03/04/swiftui-performance-how-to-use-uikit) — Swift with Majid · article catalogue
  **Published:** `2025-03-04T00:00:00+00:00`
  **NeKI brief:** Explains selectively replacing expensive SwiftUI portions with UIKit when profiling identifies a real rendering bottleneck. Useful as a measured interoperability fallback rather than a default architectural preference.
- [From Host to Serverless - A Blog Architecture Migration Journey](https://fatbobman.com/en/posts/from-host-to-serverless) — Fatbobman · article catalogue
  **Published:** `2025-02-19T14:20:00.000Z`
  **NeKI brief:** This architecture migration moves a blog from a traditional host toward serverless components, exposing trade-offs in deployment, storage, and operational coupling. Follow it for a concrete checklist when splitting a monolith without losing observability.
- [Traps and Countermeasures for Abnormal onAppear Calls in SwiftUI](https://fatbobman.com/en/posts/traps-and-countermeasures-for-abnormal-onappear-calls-in-swiftui) — Fatbobman · article catalogue
  **Published:** `2024-12-18T00:12:00.000Z`
  **NeKI brief:** NavigationStack and TabView can trigger onAppear more often than a screen's visible lifetime suggests, causing duplicate loads or state mutations. The article identifies the triggering structure and offers containment strategies for lifecycle-sensitive work.
- [Using Transactions Instead of Save in SwiftData and Core Data](https://fatbobman.com/en/posts/using-transactions-instead-of-save-in-swiftdata-and-core-data) — Fatbobman · article catalogue
  **Published:** `2024-11-20T14:00:00.000Z`
  **NeKI brief:** Compares transaction-style persistence work with ordinary save calls in SwiftData and Core Data. Use it when batching mutations, rollback boundaries, and consistency matter more than one-off writes.
- [Automate Apple app code signing using fastlane match](https://www.polpiella.dev/automate-code-signing-with-fastlane-match) — Pol Piella · article catalogue
  **Published:** `2024-11-08T00:00:00.000Z`
  **NeKI brief:** fastlane match stores signing certificates and provisioning profiles in a shared encrypted repository, allowing local and CI builds to resolve the same identities. The operational trade-off is central secret management and disciplined repository access.
- [Comprehensive Guide to Mastering KeyPath in Swift](https://fatbobman.com/en/posts/comprehensive-guide-to-mastering-keypath-in-swift) — Fatbobman · article catalogue
  **Published:** `2024-10-23T14:00:00.000Z`
  **NeKI brief:** Explains Swift key paths for typed property access and transformation. Use it when building reusable sorting, binding, observation, or mapping APIs without fragile string identifiers.
- [Vapor and Swift Testing: Running tests in parallel - SwiftLee](https://www.avanderlee.com/swift-testing/vapor-and-swift-testing-running-tests-in-parallel) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-10-22T08:29:49+00:00`
  **NeKI brief:** Explains why Vapor tests become unsafe under Swift Testing’s parallel execution and shows isolation strategies for shared databases and application state, making the concurrency trade-off concrete for server-side Swift.
- [Mastering Data Binning with Swift Charts](https://fatbobman.com/en/posts/mastering-data-binning-with-swift-charts) — Fatbobman · article catalogue
  **Published:** `2024-09-18T14:00:00.000Z`
  **NeKI brief:** Data binning groups continuous values before charting, trading exact point detail for readable distributions and stable visual scale. The Swift Charts examples provide a concrete route from raw observations to histogram-like summaries.
- [App design: 5 benefits of using system components](https://www.avanderlee.com/optimization/app-design-5-benefits-of-using-system-components) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-08-06T07:00:00+00:00`
  **NeKI brief:** Explains why system controls improve accessibility, localization, consistency, and maintenance compared with fully custom replacements. The trade-offs help decide when visual customization justifies taking on platform behavior yourself.
- [Memory consumption when loading UIImage from disk](https://www.avanderlee.com/swiftui/memory-consumption-loading-uiimage-from-disk) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-23T07:00:00+00:00`
  **NeKI brief:** Measures memory impact when loading UIImage data from disk and compares downsampling strategies for large assets. The article is useful for diagnosing image-driven memory spikes before adding caches or arbitrary autorelease workarounds.
- [List or LazyVStack - Choosing the Right Lazy Container in SwiftUI](https://fatbobman.com/en/posts/list-or-lazyvstack) — Fatbobman · article catalogue
  **Published:** `2024-07-10T00:12:00.000Z`
  **NeKI brief:** List and LazyVStack both defer row creation, but differ in recycling, platform behavior, system affordances, and measurement costs. The comparison gives a practical choice matrix instead of assuming one lazy container is universally faster.
- [Inspect network traffic using the Xcode Simulator](https://www.avanderlee.com/xcode/inspect-network-traffic-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-08T23:00:00+00:00`
  **NeKI brief:** Compares ways to inspect Simulator network traffic, including proxy configuration and request visibility during development. The workflow helps identify malformed requests, unexpected payloads, and performance problems before server-side investigation.
- [SwiftData in WWDC 2024 - The Revolution Continues, Stability Still Awaits](https://fatbobman.com/en/posts/swiftdata-in-wwdc2024) — Fatbobman · article catalogue
  **Published:** `2024-06-12T00:12:00.000Z`
  **NeKI brief:** WWDC 2024 SwiftData additions promise richer querying and persistence, but practical stability and migration concerns remain. This review helps separate announced API surface from production readiness when planning adoption.
- [Modern logging with the OSLog framework in Swift – Donny Wals](https://www.donnywals.com/modern-logging-with-the-oslog-framework-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-06-07T07:22:51+00:00`
  **NeKI brief:** OSLog categories and privacy annotations make production logs searchable without exposing sensitive values, turning logging into an operational interface rather than debug print output.
- [Before WWDC 2024 - The Future Potential and Real Challenges of SwiftData](https://fatbobman.com/en/posts/before-wwdc-2024-swiftdata) — Fatbobman · article catalogue
  **Published:** `2024-05-29T00:12:00.000Z`
  **NeKI brief:** The pre-WWDC survey identifies SwiftData's missing capabilities and rough edges from real projects, turning feature requests into concrete evaluation criteria. Follow it to compare expectations with later framework changes.
- [How to decide between a Set and Array in Swift? – Donny Wals](https://www.donnywals.com/how-to-decide-between-a-set-and-array-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-05-15T07:04:04+00:00`
  **NeKI brief:** Array preserves order and duplicates while Set optimizes membership and uniqueness; choosing between them makes data invariants explicit instead of relying on incidental lookup behavior.
- [How to profile your app's performance and Main Thread usage with Instruments and os_signposts](https://www.polpiella.dev/time-profiler-instruments) — Pol Piella · article catalogue
  **Published:** `2024-05-08T00:00:00.000Z`
  **NeKI brief:** Instruments Time Profiler paired with `os_signpost` links user-visible hangs to measured main-thread spans. The workflow separates sampling evidence from optimization guesses and helps verify that a change moves work off the critical path.
- [Xcode Build Insights: Keep track of project compilation times - SwiftLee](https://www.avanderlee.com/xcode/xcode-build-insights-keep-track-of-project-compilation-times) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-07T11:18:19+00:00`
  **NeKI brief:** Demonstrates Xcode Build Insights for recording compilation times and locating expensive targets or files. Useful when turning an anecdotal slow-build complaint into measurable hotspots and prioritised refactoring work.
- [Tips and Considerations for Using Lazy Containers in SwiftUI](https://fatbobman.com/en/posts/tips-and-considerations-for-using-lazy-containers-in-swiftui) — Fatbobman · article catalogue
  **Published:** `2024-03-14T00:12:00.000Z`
  **NeKI brief:** Discusses lazy stack and grid creation behavior, identity, measurement, and memory trade-offs. Useful for choosing lazy containers based on workload and avoiding assumptions that off-screen views are never evaluated.
- [High Performance Swift Apps](https://blog.jacobstechtavern.com/p/high-performance-swift-apps) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-03-04T17:16:05.054Z`
  **NeKI brief:** Presents a measure-first performance loop: reproduce user-visible cost on a real device, profile the bottleneck with Instruments, then change the implementation and measure again. The workflow helps avoid speculative optimisation and keeps concurrency changes tied to evidence.
- [The 2FA app that tells you when you get `314159`](https://blog.jacobstechtavern.com/p/building-a-2fa-app-that-detects-patterns) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-02-19T17:15:16.374Z`
  **NeKI brief:** Details a local 2FA-code processing pipeline that generates future six-digit values, detects numeric patterns, and schedules notifications. Follow it for the algorithm, batching, and scheduling constraints of doing substantial computation without turning a small app into a battery problem.
- [SwiftData Relationships - @Relationship, Inverse, One-to-Many](https://fatbobman.com/en/posts/relationships-in-swiftdata-changes-and-considerations) — Fatbobman · article catalogue
  **Published:** `2024-01-18T00:12:00.000Z`
  **NeKI brief:** SwiftData relationships infer inverses and delete behavior from model declarations, yet optionality and initialization still affect generated schema. The article helps diagnose unexpected relationship mutations and choose explicit @Relationship settings.
- [@Observable Macro performance increase over ObservableObject](https://www.avanderlee.com/swiftui/observable-macro-performance-increase-observableobject) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-01-09T08:00:00+00:00`
  **NeKI brief:** Compares the Observation framework's @Observable macro with ObservableObject, focusing on property-level tracking and view invalidation. The measurements and migration examples explain why fewer unnecessary updates can improve SwiftUI performance.
- [The Case Against [unowned self]](https://blog.jacobstechtavern.com/p/the-case-against-unowned-self) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-01-08T17:15:28.259Z`
  **NeKI brief:** Argues that unowned captures trade memory behavior for crash risk when object lifetimes diverge. Use it to review closure capture choices, retaining weak references where failure is preferable to a dangling access.
- [Using campaign links to track impressions, downloads, and sales](https://www.avanderlee.com/optimization/campaign-links-app-store-connect) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-19T08:08:01+00:00`
  **NeKI brief:** Uses App Store campaign links and their analytics to distinguish impressions, downloads, and sales by acquisition source. Useful for connecting promotional work to measurable store outcomes instead of relying on aggregate totals.
- [GeometryReader - Blessing or Curse?](https://fatbobman.com/en/posts/geometryreader-blessing-or-curse) — Fatbobman · article catalogue
  **Published:** `2023-11-09T00:20:00.000Z`
  **NeKI brief:** GeometryReader expands to its proposal and reports container coordinates, which can create feedback loops or surprising flexible layouts. This analysis is a practical diagnostic for deciding when preference keys or custom Layout are safer.
- [COW2LLVM: The isKnownUniquelyReferenced Deep-Dive](https://blog.jacobstechtavern.com/p/cow2llvm-the-isknownuniquelyreferenced) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-11-06T17:20:18.179Z`
  **NeKI brief:** Dives into Swift copy-on-write and isKnownUniquelyReferenced, connecting value semantics to heap buffers and compiler-generated behavior. Use it for performance reasoning, not as a license to bypass safe ownership abstractions.
- [Through the Ages: Apple CPU Architecture](https://blog.jacobstechtavern.com/p/through-the-ages-apple-cpu-architecture) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-10-30T19:47:24.880Z`
  **NeKI brief:** Traces Apple CPU architecture across generations while using each era to explain core processor concepts. It provides hardware context for performance discussions, with historical details that should not substitute for current device documentation.
- [Welcome to Jacob’s Tech Tavern! 🍺](https://blog.jacobstechtavern.com/p/aviator-demo-video) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-10-14T14:29:06.846Z`
  **NeKI brief:** Introduces a newsletter focused on Swift concurrency, agentic engineering, SwiftUI, and iOS performance. Follow it as a routing point for future deep-dive articles rather than as evidence for a specific implementation decision.
- [How to fix "libobjc.A.dylib is being read from process memory" error | Sarunw](https://sarunw.com/posts/how-to-fix-libobjc_A_dylib-is-being-read-from-process-memory-error) — Sarunw · article catalogue
  **Published:** `2023-08-28`
  **NeKI brief:** Diagnoses the slow device-launch warning about libobjc.A.dylib being read from process memory and ties it to Xcode's debugger behavior rather than app logic. Use the checks to separate a tooling delay from a runtime regression.
- [A Deep Dive Into Observation - A New Way to Boost SwiftUI Performance](https://fatbobman.com/en/posts/mastering-observation) — Fatbobman · article catalogue
  **Published:** `2023-06-19T00:12:00.000Z`
  **NeKI brief:** The Observation framework records which properties a view actually reads, narrowing invalidations compared with object-wide KVO or Combine updates. The Q&A format is useful for understanding registrar behavior, nested models, and performance limits before adopting @Observable.
- [MacBook Pro Usage Experience](https://fatbobman.com/en/posts/experience_of_macbook_pro) — Fatbobman · article catalogue
  **Published:** `2023-03-15T04:00:00.000Z`
  **NeKI brief:** A MacBook Pro experience report connects hardware choices to development workflow and simulator performance, offering practical context rather than universal purchasing advice.
- [Performance testing in Swift using the XCTest framework | Swift with Majid](https://swiftwithmajid.com/2023/03/15/performance-testing-in-swift-using-xctest-framework) — Swift with Majid · article catalogue
  **Published:** `2023-03-15T00:00:00+00:00`
  **NeKI brief:** Builds XCTest performance measurements around repeatable blocks and baselines. Reliable results require controlled inputs and environment noise; a single fast run is not evidence of a regression fix.
- [Memory Optimization Journey for a SwiftUI + Core Data App](https://fatbobman.com/en/posts/memory-usage-optimization) — Fatbobman · article catalogue
  **Published:** `2023-03-08T00:20:00.000Z`
  **NeKI brief:** A SwiftUI and Core Data memory investigation correlates object graph retention, fetch size, and view updates with measured footprint. It offers a concrete route from Instruments evidence to targeted reductions rather than speculative cleanup.
- [Building custom layout in SwiftUI. Caching. | Swift with Majid](https://swiftwithmajid.com/2022/11/29/building-custom-layout-in-swiftui-caching) — Swift with Majid · article catalogue
  **Published:** `2022-11-29T00:00:00+00:00`
  **NeKI brief:** Explains caching measurements in a custom SwiftUI Layout to avoid repeated expensive calculations. Follow it when layout performance suffers and cached proposal-dependent results can safely be invalidated.
- [Ask Apple 2022 Q&A Related to SwiftUI (Part 2)](https://fatbobman.com/en/posts/swiftui-of-ask-apple-2022-2) — Fatbobman · article catalogue
  **Published:** `2022-11-01T00:12:00.000Z`
  **NeKI brief:** Ask Apple SwiftUI answers collect framework-team guidance on lifecycle, layout, and data flow edge cases. Use this historical source to test a workaround's assumptions before treating it as a durable API contract.
- [Improving Composable Architecture performance](https://www.pointfree.co/blog/posts/80-improving-composable-architecture-performance) — Point-Free · article catalogue
  **Published:** `2022-09-08T05:00:00Z`
  **NeKI brief:** Performance work in a reducer architecture starts by measuring state propagation and identifying unnecessary copies or view updates. The article routes to concrete optimization trade-offs without abandoning value semantics.
- [How to Avoid Repeating SwiftUI View Updates](https://fatbobman.com/en/posts/avoid_repeated_calculations_of_swiftui_views) — Fatbobman · article catalogue
  **Published:** `2022-08-02T00:20:00.000Z`
  **NeKI brief:** Repeated SwiftUI calculations often come from expensive work inside body evaluation rather than excessive rendering alone. The article separates derived data, memoization, and dependency scope to make performance fixes measurable.
- [URLSessionConfiguration: Exploring opt-in configurations - SwiftLee](https://www.avanderlee.com/swift/urlsessionconfiguration) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-19T08:05:51+00:00`
  **NeKI brief:** Compares URLSessionConfiguration choices for default, ephemeral, and background sessions, including caching, credentials, connectivity, and timeout behavior. The option-by-option examples help match transport policy to the app's privacy and reliability requirements.
- [Existential any in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/existential-any) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-28T07:00:00+00:00`
  **NeKI brief:** Contrasts existential any with generic parameters and opaque some types, showing when values erase their concrete type. Useful for choosing dynamic heterogeneity versus static specialization and understanding associated-type limitations.
- [Some keyword in Swift: Opaque types explained with code examples](https://www.avanderlee.com/swift/some-opaque-types) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-21T08:48:09+00:00`
  **NeKI brief:** Explains opaque result types with some, preserving a hidden concrete type while exposing protocol behavior. Useful for SwiftUI builders and API design where callers need static identity without seeing implementation types.
- [Measuring app performance in Swift | Swift with Majid](https://swiftwithmajid.com/2022/05/04/measuring-app-performance-in-swift) — Swift with Majid · article catalogue
  **Published:** `2022-05-04T00:00:00+00:00`
  **NeKI brief:** Uses signposts and Instruments-oriented measurements to identify runtime cost instead of inferring performance from subjective feel. Repeatable scenarios and comparable baselines are necessary before optimizing a suspected hotspot.
- [Demystifying SwiftUI List Responsiveness - Best Practices for Large Datasets](https://fatbobman.com/en/posts/optimize_the_response_efficiency_of_list) — Fatbobman · article catalogue
  **Published:** `2022-04-26T00:12:00.000Z`
  **NeKI brief:** Large SwiftUI Lists become responsive when identity, row work, fetch strategy, and update scope are controlled together. The optimization guidance links measured scroll latency to concrete data and view changes.
- [Using MetricKit to monitor user data like launch times - SwiftLee](https://www.avanderlee.com/swift/metrickit-launch-time) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-04-12T07:20:27+00:00`
  **NeKI brief:** Shows how MetricKit delivers aggregated launch and performance payloads from real devices, including subscription and payload parsing. It helps connect production launch-time measurements to actionable trends without collecting a per-user trace.
- [How to draw custom paths and shapes in SwiftUI | Sarunw](https://sarunw.com/posts/how-to-draw-custom-paths-and-shapes-in-swiftui) — Sarunw · article catalogue
  **Published:** `2022-01-27`
  **NeKI brief:** Create a custom Shape by defining its Path in normalized geometry, then use it for clipped or drawn SwiftUI content such as hexagonal avatars. Base points on the supplied rect so the shape scales correctly across layout sizes.
- [Structural identity in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2021/12/09/structural-identity-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2021-12-09T00:00:00+00:00`
  **NeKI brief:** Explains structural identity and why conditional branches can create or destroy view state. Stable structure and explicit IDs help preserve local state, but IDs should represent domain identity rather than arbitrary indexes.
- [Understanding how and when SwiftUI decides to redraw views](https://www.donnywals.com/understanding-how-and-when-swiftui-decides-to-redraw-views) — Donny Wals · article catalogue
  **Published:** `2021-11-07T18:08:24+00:00`
  **NeKI brief:** Explains SwiftUI redraw decisions and dependency reads. Use it when a view updates too often or not at all and state ownership must be traced.
- [Several Tips on Core Data Concurrency Programming](https://fatbobman.com/en/posts/concurrencyofcoredata) — Fatbobman · article catalogue
  **Published:** `2021-11-05T00:20:00.000Z`
  **NeKI brief:** Core Data concurrency depends on context queue confinement and safely passing object IDs rather than managed objects. The article provides a diagnostic model for crashes caused by cross-thread object access.
- [Animations | Swift by Sundell](https://www.swiftbysundell.com/basics/animations) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Covers animation as state transition over time, including completion and interruption concerns. Keep model state correct independently of visual animation so user interaction cannot leave UI and data out of sync.
- [What makes code “Swifty”? | Swift by Sundell](https://www.swiftbysundell.com/articles/what-makes-code-swifty) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Discusses Swift style through type safety, expressive APIs, and value semantics rather than superficial syntax. Apply the ideas to improve clarity, while consistency with a codebase's established conventions still matters.
- [Using lazy properties in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-lazy-properties-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses lazy properties to defer expensive or self-dependent construction until first use. The timing change is observable, so avoid assuming initialization work has occurred during object creation.
- [The power of sets in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/the-power-of-sets-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Set for uniqueness and efficient membership checks when order is not part of the contract. Stable presentation order needs a separate sorted or ordered representation.
- [Swift sequences: The art of being lazy | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-sequences-the-art-of-being-lazy) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains lazy Swift sequences as deferred transformations that avoid intermediate allocation until iteration. Laziness can improve pipelines, but deferred work and retained inputs should be obvious to callers.
- [Sorting Swift collections | Swift by Sundell](https://www.swiftbysundell.com/articles/sorting-swift-collections) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains sorting Swift collections with custom comparators and key extraction. Ordering should be stable from the user's perspective, and comparator logic must define a coherent relation.
- [Slicing Swift collections | Swift by Sundell](https://www.swiftbysundell.com/articles/slicing-swift-collections) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses collection slices to work on a range without immediately copying storage. Slices retain their original collection, so convert to an owned array when storing a small subsection long term.
- [Custom container view controllers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/custom-container-view-controllers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds a custom UIViewController container by adding, removing, and transitioning child controllers while forwarding containment callbacks, illustrating how explicit ownership can modularize UIKit screen composition.
- [Computed properties in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/computed-properties-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses computed properties for derived, inexpensive value-like state. If computation is costly, effectful, or parameterized, a method or cached model may communicate intent better.
- [Caching in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/caching-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Design a cache with explicit keys, lifetime, invalidation, and persistence boundaries rather than treating memoization as automatic performance. Fast reads are only correct while cached values remain valid; stale-data policy is part of the cache API.
- [Inspecting HTTP Traffic With Instruments](https://useyourloaf.com/blog/inspecting-http-traffic-with-instruments) — Use Your Loaf · article catalogue
  **Published:** `2021-10-11T11:39:25+01:00`
  **NeKI brief:** Inspects HTTP traffic with Instruments. Use it when request timing, payload size, redirects, or connection behavior need measured network evidence.
- [Async let explained: call async functions in parallel - SwiftLee](https://www.avanderlee.com/swift/async-let-asynchronous-functions-in-parallel) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-08-03T08:30:17+00:00`
  **NeKI brief:** Uses async let child tasks to start independent work concurrently and awaits results at consumption. Structured cancellation and error propagation remain tied to the parent scope.
- [How I use GitHub Actions to update my GitHub profile](https://www.polpiella.dev/updating-your-profile-readme-with-github-actions) — Pol Piella · article catalogue
  **Published:** `2021-07-15T00:00:00.000Z`
  **NeKI brief:** GitHub Actions updates generated profile content through a scheduled workflow. The article is useful for automation design, where idempotent writes, token scope and generated-versus-handwritten sections must be explicit.
- [Better Performance Bonanza](https://www.pointfree.co/blog/posts/61-better-performance-bonanza) — Point-Free · article catalogue
  **Published:** `2021-07-14T05:00:00Z`
  **NeKI brief:** Performance improvements are most credible when accompanied by before-and-after measurements and a clear account of changed work. The collection routes to concrete Swift optimization examples rather than generic speed advice.
- [Random Lessons from the SwiftUI Digital Lounge - The SwiftUI Lab](https://swiftui-lab.com/random-lessons) — SwiftUI Lab · article catalogue
  **Published:** `2021-06-21T14:39:10+00:00`
  **NeKI brief:** Collects small SwiftUI lessons from Digital Lounge discussions, offering diagnostic ideas for unusual behavior while requiring validation because the advice is tied to an older release.
- [Announcing SwitchStore for the Composable Architecture](https://www.pointfree.co/blog/posts/59-announcing-switchstore-for-the-composable-architecture) — Point-Free · article catalogue
  **Published:** `2021-06-14T05:00:00Z`
  **NeKI brief:** SwitchStore selects a view branch from enum state while preserving the reducer as the state-transition owner. The pattern improves exhaustive UI modeling, but identity and child-store lifetime need deliberate handling.
- [How to use @autoclosure in Swift to improve performance - SwiftLee](https://www.avanderlee.com/swift/autoclosure) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-03-09T08:16:31+00:00`
  **NeKI brief:** Demonstrates @autoclosure's deferred implicit closure conversion for assertions and lazy conditions. Delayed evaluation can obscure control flow, so it suits readable side-effect-free expressions.
- [How and when to use Lazy Collections in Swift - SwiftLee](https://www.avanderlee.com/swift/lazy-collections-arrays) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-02-23T08:56:37+00:00`
  **NeKI brief:** Explains lazy collection adapters deferring map, filter, and traversal work until elements are requested. The trade-off is lower intermediate allocation versus repeated computation on revisits.
- [Lazy var in Swift explained with code examples - SwiftLee](https://www.avanderlee.com/swift/lazy-var-property) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-01-25T16:36:46+00:00`
  **NeKI brief:** Explains lazy stored properties as deferred, cached initialization and demonstrates closure-backed computation. Useful for postponing expensive setup until first use, while remembering that lazy state is mutable and not thread-safe by itself.
- [Profiling SwiftUI app using Instruments | Swift with Majid](https://swiftwithmajid.com/2021/01/20/profiling-swiftui-app-using-instruments) — Swift with Majid · article catalogue
  **Published:** `2021-01-20T00:00:00+00:00`
  **NeKI brief:** Uses Instruments to profile SwiftUI performance. Use it when a view-update or rendering problem needs measured call stacks and allocation evidence instead of intuition about declarative UI cost.
- [10 things iOS developers should focus on in 2021 – Donny Wals](https://www.donnywals.com/10-things-ios-developers-should-focus-on-in-2021) — Donny Wals · article catalogue
  **Published:** `2021-01-04T08:00:12+00:00`
  **NeKI brief:** A 2021 iOS learning snapshot connecting Combine, SwiftUI, testing, and package-management priorities; use it to compare a team's skills against its dated ecosystem baseline rather than current platform guidance.
- [A Fast Fuzzy Search Implementation · objc.io](https://www.objc.io/blog/2020/08/18/fuzzy-search) — objc.io · article catalogue
  **Published:** `2020-8-18`
  **NeKI brief:** Builds a fuzzy-search scorer that tolerates gaps and ordering differences while ranking stronger matches higher. The implementation is a useful baseline for command palettes or symbol search where substring matching is too strict.
- [Open Sourcing Parsing](https://www.pointfree.co/blog/posts/49-open-sourcing-parsing) — Point-Free · article catalogue
  **Published:** `2020-12-21T06:00:00Z`
  **NeKI brief:** Open-sourcing a parsing library makes parser composition, diagnostics, and performance trade-offs inspectable by users. It is a routing lead for comparing typed grammar models against handwritten string parsing.
- [App Launch Time: 7 tips to increase performance - SwiftLee](https://www.avanderlee.com/optimization/launch-time-performance-optimization) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-01T08:00:00+00:00`
  **NeKI brief:** Breaks launch latency into loading, initialization, and first-frame work, then prioritizes reductions with profiling. The tips focus on moving or deferring nonessential startup tasks.
- [Slow Swift Compiler Performance](https://useyourloaf.com/blog/slow-swift-compiler-performance) — Use Your Loaf · article catalogue
  **Published:** `2020-11-09T16:52:17+00:00`
  **NeKI brief:** Profiles slow Swift compilation by identifying expensive expressions and type-checking hotspots before refactoring. Measurement-led simplification can improve build times, though splitting code solely for the compiler may harm domain cohesion.
- [Derived Attributes to improve Core Data Fetch Performance - SwiftLee](https://www.avanderlee.com/core-data/derived-attributes-optimise-fetch-performance) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-11-03T09:25:35+00:00`
  **NeKI brief:** Uses Core Data derived attributes to precompute values needed for sorting or filtering, reducing fetch-time work. The trade-off is maintaining derived data when source properties change.
- [How-to use Diffable Data Sources with Core Data - SwiftLee](https://www.avanderlee.com/swift/diffable-data-sources-core-data) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-22T07:45:52+00:00`
  **NeKI brief:** Integrates Core Data changes with UICollectionViewDiffableDataSource using stable identifiers and snapshots. The approach replaces index-path bookkeeping but requires careful update and deletion handling.
- [Write-Ahead Logging (WAL) disabled to force commits in Core Data](https://www.avanderlee.com/swift/write-ahead-logging-wal) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-08-25T13:51:17+00:00`
  **NeKI brief:** Explains SQLite write-ahead logging in Core Data and why disabling WAL can force commits into the main store. The trade-off matters for durability and cross-process visibility.
- [Discussing List and ForEach in SwiftUI](https://fatbobman.com/en/posts/swiftui-list-foreach) — Fatbobman · article catalogue
  **Published:** `2020-08-24T04:00:00.000Z`
  **NeKI brief:** List and ForEach depend on stable identity to drive row reuse, diffing, and mutations. The guide helps diagnose deleted or reordered rows that display stale content after collection updates.
- [How to renew an expired certificate with Fastlane Match | Sarunw](https://sarunw.com/posts/how-to-renew-expired-certificate-with-fastlane-match) — Sarunw · article catalogue
  **Published:** `2020-08-17`
  **NeKI brief:** Treat an expired signing certificate as a coordinated fastlane match lifecycle event: revoke or replace the affected certificate, regenerate the matching profiles, and verify team and bundle identifiers before CI uses them. Avoid manual ad-hoc certificate sharing as the normal renewal path.
- [HowTo - SwiftUI 2.0 LazyVStack and LazyHStack](https://fatbobman.com/en/posts/howto-swiftui-lazystack) — Fatbobman · article catalogue
  **Published:** `2020-07-09T05:05:00.000Z`
  **NeKI brief:** LazyVStack and LazyHStack defer child creation for long or continuous content, reducing initial work compared with eager stacks. Their laziness is a rendering strategy, not data pagination, so the backing collection still needs its own growth policy.
- [Sleep sort: A sorting algorithm without compare | Sarunw](https://sarunw.com/posts/sleep-sort-sorting-algorithm-without-compare) — Sarunw · article catalogue
  **Published:** `2020-06-14`
  **NeKI brief:** Uses sleep sort as a deliberately impractical concurrency illustration. Use it to reason about ordering, task scheduling, and why timing is not a valid general sorting mechanism.
- [Core Data Performance: 6 tips you should know - SwiftLee](https://www.avanderlee.com/swift/core-data-performance) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-02T07:00:00+00:00`
  **NeKI brief:** Connects Core Data performance to fetch limits, batching, faulting, predicates, and background contexts. Each technique targets store work or memory pressure and suggests profiling leads.
- [Profiling and debugging your Combine code with Timelane](https://www.donnywals.com/profiling-and-debugging-your-combine-code-with-timelane) — Donny Wals · article catalogue
  **Published:** `2020-03-16T08:00:41+00:00`
  **NeKI brief:** Shows using Timeline to record and inspect Combine event streams, making ordering and subscription behavior visible. Follow it when a reactive pipeline produces unexpected timing, duplicate values, or missing completions.
- [Removing a specific object from an Array in Swift – Donny Wals](https://www.donnywals.com/remove-instances-of-an-object-from-an-array-in-swift) — Donny Wals · article catalogue
  **Published:** `2020-01-10T10:26:09+00:00`
  **NeKI brief:** Removing array elements can target first occurrence, all matches, or a predicate; choosing explicitly preserves intended ordering and mutation semantics.
- [@ - NSHipster](https://nshipster.com/at-compiler-directives) — NSHipster · article catalogue
  **Published:** `2020-01-06T00:00:00-08:00`
  **NeKI brief:** Objective-C's `@` directives mark language and runtime boundaries, from declarations to literals and synchronization constructs. Mapping those forms explains which behavior the compiler lowers and which semantics remain in the Objective-C runtime.
- [Measuring performance with os_signpost – Donny Wals](https://www.donnywals.com/measuring-performance-with-os_signpost) — Donny Wals · article catalogue
  **Published:** `2019-12-10T08:00:42+00:00`
  **NeKI brief:** os_signpost marks named intervals and events for Instruments, connecting user-visible latency to measured code paths without relying on coarse wall-clock logs.
- [Finding slow code with Instruments – Donny Wals](https://www.donnywals.com/finding-slow-code-with-instruments) — Donny Wals · article catalogue
  **Published:** `2019-12-08T08:00:15+00:00`
  **NeKI brief:** Instruments sampling traces identify hot stacks behind slow behavior, so optimization follows repeated evidence rather than intuition about expensive code.
- [Xcode Instruments usage to improve app performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-20T07:00:46+00:00`
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [22 short tests of combine – Part 3: Asynchrony | Cocoa with Love](https://www.cocoawithlove.com/blog/twenty-two-short-tests-of-combine-part-3.html) — Cocoa with Love · article catalogue
  **Published:** `2019-08-18`
  **NeKI brief:** Uses focused experiments to explain Combine asynchrony, including scheduling and delivery timing. The tests are valuable when diagnosing race-prone pipelines or checking whether an operator chain preserves the execution context an app expects.
- [Array vs Set: Fundamentals in Swift explained - SwiftLee](https://www.avanderlee.com/swift/array-vs-set-differences-explained) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-06T07:00:41+00:00`
  **NeKI brief:** Contrasts Array's ordered duplicate-preserving storage with Set's uniqueness and hash-based membership, including performance implications. Selection should follow access and identity requirements.
- [Image Resizing Techniques - NSHipster](https://nshipster.com/image-resizing) — NSHipster · article catalogue
  **Published:** `2019-05-06T00:00:00-07:00`
  **NeKI brief:** Image resizing choices differ by interpolation quality, memory cost, and whether work happens during decoding or display. The article compares Core Graphics and UIKit paths so a pipeline can resize once at the right boundary instead of repeatedly on the main thread.
- [Swift Tip: Quick Performance Timing · objc.io](https://www.objc.io/blog/2018/06/14/quick-performance-timing) — objc.io · article catalogue
  **Published:** `2018-6-14`
  **NeKI brief:** Lightweight timing around a focused operation can expose unexpected performance regressions before profiling. Use repeatable inputs and release-like conditions, treating elapsed time as a signal to investigate rather than a precise benchmark.
- [Optimizing Images | Swiftjective-C](https://swiftjectivec.com/optimizing-images) — Swiftjective-C · article catalogue
  **Published:** `2018-12-11T00:00:00-06:00`
  **NeKI brief:** UIImage memory cost follows decoded pixel dimensions rather than compressed file size; downsampling and sizing images for their rendered use prevent large buffers and scrolling-time frame drops.
- [Measure the performance of code in Swift - SwiftLee](https://www.avanderlee.com/optimization/measure-performance-code) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-09T06:44:53+00:00`
  **NeKI brief:** Measures Swift code with repeatable test input, runs the benchmark from the terminal, and compares observed timings before optimizing. Useful for replacing intuition with a small reproducible performance experiment.
- [Array performance: append() vs reserveCapacity() – Hacking with Swift](https://www.hackingwithswift.com/articles/128/array-performance-append-vs-reservecapacity) — Hacking with Swift articles · article catalogue
  **Published:** `2018-10-04T21:50:04+00:00`
  **NeKI brief:** reserveCapacity avoids repeated reallocations when a final count is known, while append remains the simpler choice when estimates are uncertain and memory should stay demand-driven.
- [Performance, functional programming and collections in Swift - SwiftLee](https://www.avanderlee.com/swift/performance-collections) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-02T12:38:26+00:00`
  **NeKI brief:** Shows collection-level choices such as contains over first(where:), isEmpty over count checks, and specialized min/max or allSatisfy operations. Useful for clearer intent and avoiding unnecessary traversal in hot paths.
- [SwiftLint valuable opt-in rules to improve your code - SwiftLee](https://www.avanderlee.com/optimization/swiftlint-optin-rules) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-09-25T11:00:03+00:00`
  **NeKI brief:** Reviews SwiftLint opt-in rules including empty_count, first_where, modifier_order, prohibited_interface_builder, and unused_private_declaration. Useful for selectively enforcing conventions that catch maintainability issues without enabling every rule globally.
- [The 2018 Macbook Pro – Ole Begemann](https://oleb.net/2018/macbook-pro) — Ole Begemann · article catalogue
  **Published:** `2018-09-07T14:59:26Z`
  **NeKI brief:** Hardware retrospectives are useful when they connect observed performance to workload, thermals, and tooling rather than benchmark numbers alone. This report provides context for deciding whether a development-machine upgrade changes actual iteration bottlenecks.
- [NSDataAsset - NSHipster](https://nshipster.com/nsdataasset) — NSHipster · article catalogue
  **Published:** `2018-08-26T00:00:00-07:00`
  **NeKI brief:** Shows packaging binary data in asset catalogs with NSDataAsset and loading it by name. Follow it when bundling configuration, certificates, or other data resources while keeping target membership and lookup explicit.
- [Nullability warnings with libextobjc’s @keypath macro – Ole Begemann](https://oleb.net/2018/@keypath) — Ole Begemann · article catalogue
  **Published:** `2018-07-27T21:31:14Z`
  **NeKI brief:** The Objective-C `@keypath` macro turns a property expression into a checked key-path string, reducing typos in KVO and bindings. Nullability warnings still depend on macro expansion and declarations, so the convenience does not remove annotation work.
- [Core Data Debugging in Xcode using launch arguments - SwiftLee](https://www.avanderlee.com/debugging/core-data-debugging-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-07-03T10:00:11+00:00`
  **NeKI brief:** Uses launch arguments and Xcode diagnostics to inspect Core Data SQL, query performance, thread-safety violations, and migration behavior. Useful for turning opaque persistence bugs into observable store-level evidence.
- [WWDC 2018 Viewing Guide](https://useyourloaf.com/blog/wwdc-2018-viewing-guide) — Use Your Loaf · article catalogue
  **Published:** `2018-06-11T10:38:07+01:00`
  **NeKI brief:** Routes developers through WWDC18 sessions by platform topic to reduce catalogue search time. It is a discovery index only; verify the linked session's availability and current API status.
- [Enabling newly added opt-in features in Xcode 10 - SwiftLee](https://www.avanderlee.com/xcode/optin-features-xcode-10) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-05T20:04:39+00:00`
  **NeKI brief:** Shows Xcode 10 settings worth opting into, including code folding, incremental builds, optimization levels, faster testing, and #warning markers. Useful for tuning the development environment while understanding which changes affect build or test behavior.
- [How to find and fix slow code using Instruments – Hacking with Swift](https://www.hackingwithswift.com/articles/81/how-to-find-and-fix-slow-code-using-instruments) — Hacking with Swift articles · article catalogue
  **Published:** `2018-04-18T15:16:58+00:00`
  **NeKI brief:** Instruments' Time Profiler identifies expensive stacks by sampling execution, turning vague slowness into a measured hotspot; optimization should follow repeated traces, not one noisy run.
- [How to find and fix memory leaks using Instruments – Hacking with Swift](https://www.hackingwithswift.com/articles/80/how-to-find-and-fix-memory-leaks-using-instruments) — Hacking with Swift articles · article catalogue
  **Published:** `2018-04-17T13:39:55+00:00`
  **NeKI brief:** Instruments' leak and allocation views correlate retained objects with ownership paths, turning suspected retain cycles into evidence for a targeted capture or lifecycle fix.
- [How to find and fix slow drawing using Instruments – Hacking with Swift](https://www.hackingwithswift.com/articles/79/how-to-find-and-fix-slow-drawing-using-instruments) — Hacking with Swift articles · article catalogue
  **Published:** `2018-04-16T10:33:03+00:00`
  **NeKI brief:** Core Animation profiling distinguishes expensive drawing from layout or CPU work, allowing visual simplification only where frame-time measurements show a real bottleneck.
- [Swift Tip: A Quick Tip For String Performance · objc.io](https://www.objc.io/blog/2017/12/12/quick-tip-for-string-performance) — objc.io · article catalogue
  **Published:** `2017-12-12`
  **NeKI brief:** String performance depends on Unicode correctness, indexing and allocation behavior rather than simple character counts. Use measurement on representative text before optimizing, preserving correct grapheme semantics over byte-oriented shortcuts.
- [A Sorted Array Implementation in Swift – Ole Begemann](https://oleb.net/blog/2017/02/sorted-array) — Ole Begemann · article catalogue
  **Published:** `2017-02-08T19:40:23Z`
  **NeKI brief:** A sorted-array type maintains ordering at insertion cost, enabling binary search and predictable traversal later. The implementation makes invariants explicit and shows when a specialized value type is preferable to sorting ad hoc arrays.
- [Xcode Visual Memory Debugger](https://useyourloaf.com/blog/xcode-visual-memory-debugger) — Use Your Loaf · article catalogue
  **Published:** `2016-07-25T21:18:40+01:00`
  **NeKI brief:** Presents Xcode Visual Memory Debugger, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Exponential time complexity in the Swift type checker | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/07/12/type-checker-issues.html) — Cocoa with Love · article catalogue
  **Published:** `2016-07-12`
  **NeKI brief:** Analyzes Swift type-checker blowups behind 'expression too complex' diagnostics and suggests restructuring expressions to reduce inference work. Follow it when compile-time performance points to constraint-solving shape rather than runtime algorithm cost.
- [Mutexes and closure capture in Swift | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/06/02/threads-and-mutexes.html) — Cocoa with Love · article catalogue
  **Published:** `2016-06-02`
  **NeKI brief:** Closure capture and mutex scope determine whether shared Swift state is actually protected; locking too broadly avoids races but can create reentrancy and latency hazards.
- [Random number generators in Swift | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/05/19/random-numbers.html) — Cocoa with Love · article catalogue
  **Published:** `2016-05-19`
  **NeKI brief:** Several Swift random generators are compared for statistical quality and speed, clarifying when a fast deterministic algorithm is acceptable and when stronger randomness is required.
- [Comparing Swift to C++ for parsing | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/05/01/swift-name-demangling.html) — Cocoa with Love · article catalogue
  **Published:** `2016-05-01`
  **NeKI brief:** Reimplementing Swift demangling in Swift beside the C++ original turns parsing into a measurable interoperability experiment, revealing performance costs of safety and expressiveness.
- [Swift Whole Module Optimization](https://useyourloaf.com/blog/swift-whole-module-optimization) — Use Your Loaf · article catalogue
  **Published:** `2015-07-27T20:04:43+01:00`
  **NeKI brief:** Covers Swift whole-module optimization as a release-build strategy that allows broader compiler analysis. It may improve performance, but debug iteration and build time trade-offs should guide configuration.
- [High performance shadows for UIView – Donny Wals](https://www.donnywals.com/high-performance-shadows-for-uiview) — Donny Wals · article catalogue
  **Published:** `2015-07-08T13:06:12+00:00`
  **NeKI brief:** Setting a layer shadowPath gives Core Animation fixed geometry, avoiding repeated offscreen shadow calculation while requiring updates when a view's shape changes.
- [XCTestCase /XCTestExpectation / measureBlock() - NSHipster](https://nshipster.com/xctestcase) — NSHipster · article catalogue
  **Published:** `2014-07-21T00:00:00-07:00`
  **NeKI brief:** XCTestCase organizes setup, assertions, expectations and performance measurement around isolated test scenarios. Use expectations for asynchronous completion and deterministic fixtures, keeping tests focused on behavior instead of implementation timing.
- [Benchmarking - NSHipster](https://nshipster.com/benchmarking) — NSHipster · article catalogue
  **Published:** `2014-05-19T00:00:00-07:00`
  **NeKI brief:** A useful benchmark controls compiler mode, inputs, warm-up and repetition before comparing implementations. Use it to answer one performance question at a time, corroborating measurements with profiling when a change affects architecture.
- [Configuration Profiles - NSHipster](https://nshipster.com/configuration-profiles) — NSHipster · article catalogue
  **Published:** `2014-04-07T00:00:00-07:00`
  **NeKI brief:** Explains iOS configuration profiles as a managed distribution mechanism for settings and restrictions. Useful for enterprise deployments where device configuration must be explicit, reviewable, and separate from app code.
- [AVSpeechSynthesizer - NSHipster](https://nshipster.com/avspeechsynthesizer) — NSHipster · article catalogue
  **Published:** `2014-03-31T00:00:00-07:00`
  **NeKI brief:** Introduces AVSpeechSynthesizer for spoken output using system voices and utterances. Useful for accessibility or guided experiences where speech configuration should remain distinct from presentation state.
- [Missing The Xcode Automatic Configuration Service](https://useyourloaf.com/blog/missing-the-xcode-automatic-configuration-service) — Use Your Loaf · article catalogue
  **Published:** `2013-08-04T21:17:00+00:00`
  **NeKI brief:** Discusses Xcode automatic configuration services as historical signing and provisioning workflow context. Modern signing should be verified against current Xcode behavior, with credentials and team selection treated as explicit inputs.
- [NSArray Binary Search – Ole Begemann](https://oleb.net/blog/2013/07/nsarray-binary-search) — Ole Begemann · article catalogue
  **Published:** `2013-07-10T19:25:00Z`
  **NeKI brief:** Uses NSArray's comparator-based binary search to reduce lookup cost in sorted ranges, while requiring callers to preserve the same ordering semantics used by the search comparator.
- [Starting With Bluetooth Low Energy Development on iOS – Ole Begemann](https://oleb.net/blog/2013/04/starting-bluetooth-low-energy-development-ios) — Ole Begemann · article catalogue
  **Published:** `2013-04-29T18:04:00Z`
  **NeKI brief:** Introduces Core Bluetooth's central/peripheral model for communicating with Bluetooth Low Energy devices, distinguishing app-managed BLE peripherals from accessory classes controlled directly by the operating system.
- [NSURLCache - NSHipster](https://nshipster.com/nsurlcache) — NSHipster · article catalogue
  **Published:** `2013-02-11T00:00:00-08:00`
  **NeKI brief:** URLCache stores HTTP responses according to cache policy and headers. Use it to reduce repeat network work, validating cache-control behavior and privacy expectations before persisting authenticated or sensitive responses.
- [Mac QuartzGL (2D drawing on the graphics card) performance | Cocoa with Love](https://www.cocoawithlove.com/2011/03/mac-quartzgl-2d-drawing-on-graphics.html) — Cocoa with Love · article catalogue
  **Published:** `2011-03-25`
  **NeKI brief:** QuartzGL can move 2D drawing to the graphics card, yet compositing and upload overhead may erase gains; profiling the actual workload determines whether acceleration helps.
- [Creating iPhone Ad Hoc Distribution builds](https://useyourloaf.com/blog/creating-iphone-ad-hoc-distribution-builds) — Use Your Loaf · article catalogue
  **Published:** `2010-12-23T21:58:00+00:00`
  **NeKI brief:** Explains ad hoc distribution builds and their signing/provisioning requirements. Distribution certificates and device lists are security-sensitive operational inputs, not application source configuration.
- [The overhead of spawning threads (a performance experiment) | Cocoa with Love](https://www.cocoawithlove.com/2010/09/overhead-of-spawning-threads.html) — Cocoa with Love · article catalogue
  **Published:** `2010-09-14`
  **NeKI brief:** Thread-spawning benchmarks show startup overhead can dominate short tasks, motivating reuse or dispatch queues when latency matters more than isolation simplicity.
- [Alternative Objective-C object allocation for large arrays | Cocoa with Love](https://www.cocoawithlove.com/2010/08/alternative-objective-c-object.html) — Cocoa with Love · article catalogue
  **Published:** `2010-08-30`
  **NeKI brief:** Alternative Objective-C allocation strategies can reduce overhead for very large arrays by changing object layout and initialization cost. The article is useful historical evidence that allocation behavior should be measured against workload.
- [Is a virtual machine for Cocoa programming inevitable? | Cocoa with Love](https://www.cocoawithlove.com/2010/07/is-virtual-machine-for-cocoa.html) — Cocoa with Love · article catalogue
  **Published:** `2010-07-15`
  **NeKI brief:** The virtual-machine question weighs runtime portability against native API access and performance. Follow it for a concrete lens on why cross-platform abstractions often leak platform lifecycle and rendering semantics.
- [Tracking background memory usage of iOS 4 apps](https://useyourloaf.com/blog/tracking-background-memory-usage-of-ios-4-apps) — Use Your Loaf · article catalogue
  **Published:** `2010-07-05T21:49:00+00:00`
  **NeKI brief:** Use Instruments VM Tracker to inspect an app's memory footprint around background transitions, then release recreatable resources before suspension. Measure actual virtual-memory categories rather than guessing from object counts, since background survival depends on process-level pressure.
- [Assign, retain, copy: pitfalls in Obj-C property accessors | Cocoa with Love](https://www.cocoawithlove.com/2010/06/assign-retain-copy-pitfalls-in-obj-c.html) — Cocoa with Love · article catalogue
  **Published:** `2010-06-30`
  **NeKI brief:** Objective-C assign, retain, and copy properties encode distinct ownership and mutation semantics; choosing the wrong one creates dangling pointers or shared mutable state. The examples remain useful when auditing legacy model declarations.
- [Xcode 3.2.3 Instant Setup](https://useyourloaf.com/blog/xcode-323-instant-setup) — Use Your Loaf · article catalogue
  **Published:** `2010-06-22T20:48:00+00:00`
  **NeKI brief:** Xcode Organizer automatic device provisioning can register a test device and create team profiles without manual portal entry. Verify the selected team and resulting profile scope, because automatic setup is convenient only when its managed signing matches the intended target.
- [Requesting a new development certificate](https://useyourloaf.com/blog/requesting-a-new-development-certificate) — Use Your Loaf · article catalogue
  **Published:** `2010-06-19T11:57:00+00:00`
  **NeKI brief:** A development certificate expiry blocks new test-device installs even though already-installed apps keep running. Check certificate status in Keychain or Xcode, request a replacement through the developer portal, and regenerate dependent profiles for a complete recovery.
- [Avoiding deadlocks and latency in libdispatch | Cocoa with Love](https://www.cocoawithlove.com/2010/06/avoiding-deadlocks-and-latency-in.html) — Cocoa with Love · article catalogue
  **Published:** `2010-06-02`
  **NeKI brief:** libdispatch deadlocks arise when synchronous work waits on a queue that is already executing the caller, while latency grows from unnecessary serialization. Queue-graph reasoning reveals both failure modes.
- [Renewing provisioning profiles](https://useyourloaf.com/blog/renewing-provisioning-profiles) — Use Your Loaf · article catalogue
  **Published:** `2010-05-30T20:39:00+00:00`
  **NeKI brief:** Provisioning maintenance spans developer, distribution, ad hoc, and push credentials with different expirations. Inventory each certificate-profile dependency and renew it before builds fail; treating signing as one credential obscures which device installation or distribution path is broken.
- [A look at how malloc works on the Mac | Cocoa with Love](https://www.cocoawithlove.com/2010/05/look-at-how-malloc-works-on-mac.html) — Cocoa with Love · article catalogue
  **Published:** `2010-05-12`
  **NeKI brief:** Understanding malloc's arenas, allocation sizes, and free-list behavior gives context to fragmentation and heap-growth measurements. Follow it before attributing a memory spike to a single retained object.
- [Downloading iPhone app data with the organizer](https://useyourloaf.com/blog/downloading-iphone-app-data-with-the-organizer) — Use Your Loaf · article catalogue
  **Published:** `2010-03-16T17:36:00+00:00`
  **NeKI brief:** Use Xcode Organizer device support to download an app's sandbox data for debugging without mounting the filesystem or jailbreaking. Inspecting the actual container helps verify created files, migrations, and persisted state against assumptions made on Simulator.
- [NSFetchedResultsController and sort performance](https://useyourloaf.com/blog/nsfetchedresultscontroller-and-sort-performance) — Use Your Loaf · article catalogue
  **Published:** `2010-03-15T14:29:00+00:00`
  **NeKI brief:** Fetched-results controllers simplify Core Data table updates, but grouped-table performance depends heavily on store-side sort descriptors. Avoid expensive case-insensitive sorting without measuring it; optimize the persistent representation or query when grouping becomes the bottleneck.
- [Debugging core data on the iPhone](https://useyourloaf.com/blog/debugging-core-data-on-the-iphone) — Use Your Loaf · article catalogue
  **Published:** `2010-03-11T19:36:00+00:00`
  **NeKI brief:** Enable Core Data SQL tracing through launch arguments when on-device tools do not expose persistence work. Read the emitted queries alongside slow operations to distinguish fetch design, faulting, and store-level costs before optimizing application code.
- [Load from NIB or construct views in code: which is faster? | Cocoa with Love](https://www.cocoawithlove.com/2010/03/load-from-nib-or-construct-views-in.html) — Cocoa with Love · article catalogue
  **Published:** `2010-03-01`
  **NeKI brief:** Nib loading and programmatic view construction trade serialization convenience against allocation and startup work. The comparison is useful when choosing a UIKit composition strategy based on measured launch and reuse costs.
- [Custom build rules, generated tables and faster floating point | Cocoa with Love](https://www.cocoawithlove.com/2010/02/custom-build-rules-generated-tables-and.html) — Cocoa with Love · article catalogue
  **Published:** `2010-02-08`
  **NeKI brief:** Custom build rules can generate lookup tables before compilation, moving repetitive computation out of runtime code. The trade-off is build complexity and generated-source maintenance, which should be justified with measurements.
- [Finding the cause of performance issues in your programs | Cocoa with Love](https://www.cocoawithlove.com/2010/02/finding-cause-of-simple-performance.html) — Cocoa with Love · article catalogue
  **Published:** `2010-02-01`
  **NeKI brief:** Simple performance investigations start by measuring a reproducible workload and narrowing the dominant operation before optimizing. The workflow remains useful for avoiding intuition-driven changes in Cocoa code.
- [Performance tests: Replacing Core Data Key Paths | Cocoa with Love](https://www.cocoawithlove.com/2009/11/performance-tests-replacing-core-data.html) — Cocoa with Love · article catalogue
  **Published:** `2009-11-21`
  **NeKI brief:** Replacing Core Data should be evaluated with representative persistence benchmarks, not assumptions about ORM overhead. The tests connect query shape, object creation, and caching behavior to measurable trade-offs.
- [Memory and thread-safe custom property methods | Cocoa with Love](https://www.cocoawithlove.com/2009/10/memory-and-thread-safe-custom-property.html) — Cocoa with Love · article catalogue
  **Published:** `2009-10-25`
  **NeKI brief:** A memory- and thread-safe custom property requires explicit synchronization and ownership semantics around accessors. The example helps identify why merely marking a property atomic does not protect compound operations.
- [Optimizing the loading of a very large table on the iPhone | Cocoa with Love](https://www.cocoawithlove.com/2009/09/optimizing-loading-of-very-large-table.html) — Cocoa with Love · article catalogue
  **Published:** `2009-09-28`
  **NeKI brief:** Very large table loading is optimized by separating data preparation, cell reuse, and incremental display. The workflow helps distinguish loading latency from drawing cost when profiling UIKit list responsiveness.
- [Rules to avoid retain cycles | Cocoa with Love](https://www.cocoawithlove.com/2009/07/rules-to-avoid-retain-cycles.html) — Cocoa with Love · article catalogue
  **Published:** `2009-07-27`
  **NeKI brief:** Retain-cycle avoidance depends on mapping ownership edges across delegates, blocks, and parent-child objects. The rules are useful for auditing legacy Cocoa lifetimes before relying on Instruments to find leaks.
- [An Asteroids-style game in CoreAnimation, Part Four. | Cocoa with Love](https://www.cocoawithlove.com/2009/03/asteroids-style-game-in-coreanimation_08.html) — Cocoa with Love · article catalogue
  **Published:** `2009-03-08`
  **NeKI brief:** An Asteroids-style game in Core Animation treats layers, transforms, and frame updates as a lightweight rendering loop. The example helps compare retained-mode animation with a custom drawing or game engine approach.
- [An Asteroids-style game in CoreAnimation, Part Three. | Cocoa with Love](https://www.cocoawithlove.com/2009/03/asteroids-style-game-in-coreanimation.html) — Cocoa with Love · article catalogue
  **Published:** `2009-03-01`
  **NeKI brief:** Core Animation game mechanics require separating model updates from layer presentation so collision and motion remain deterministic. Follow it when visual interpolation must not become the game's source of truth.
- [An Asteroids-style game in CoreAnimation, Part Two. | Cocoa with Love](https://www.cocoawithlove.com/2009/02/asteroids-style-game-in-coreanimation_22.html) — Cocoa with Love · article catalogue
  **Published:** `2009-02-22`
  **NeKI brief:** The Core Animation Asteroids follow-up explores frame updates and layer composition under an interactive workload. It is useful for understanding where rendering convenience stops and game-loop state management begins.
- [An Asteroids-style game in CoreAnimation, Part One. | Cocoa with Love](https://www.cocoawithlove.com/2009/02/asteroids-style-game-in-coreanimation.html) — Cocoa with Love · article catalogue
  **Published:** `2009-02-17`
  **NeKI brief:** Use Core Animation as a 2D game's renderer behind a model-view-controller design, with a constant-aspect view for resolution independence. Keeping world coordinates separate from the window prevents display size from leaking into gameplay calculations.
- [NSArray or NSSet, NSDictionary or NSMapTable | Cocoa with Love](https://www.cocoawithlove.com/2008/08/nsarray-or-nsset-nsdictionary-or.html) — Cocoa with Love · article catalogue
  **Published:** `2008-08-09`
  **NeKI brief:** Choose Cocoa collections by uniqueness, ordering, lookup needs, and measured workload rather than interchangeable syntax. Arrays, sets, dictionaries, and map tables encode different guarantees; a benchmark identifies when a semantically valid alternative also changes cost.
- [Speed test: NSManagedObject ObjC-2.0 accessors | Cocoa with Love](https://www.cocoawithlove.com/2008/06/speed-test-nsmanagedobject-objc-20.html) — Cocoa with Love · article catalogue
  **Published:** `2008-06-13`
  **NeKI brief:** Compare the available NSManagedObject property-access styles with a focused relative benchmark before optimizing generated accessors. Core Data's dynamic behavior means convenience syntax and direct access may differ in cost, but measurements must match the workload.
- [Testing Core Data with very big hierarchical data sets | Cocoa with Love](https://www.cocoawithlove.com/2008/03/testing-core-data-with-very-big.html) — Cocoa with Love · article catalogue
  **Published:** `2008-03-28`
  **NeKI brief:** Benchmark Core Data with a realistic large hierarchy across creation, load, fetch, and traversal phases instead of inferring scale from small fixtures. Split measurements by operation so indexing, faulting, and relationship walking bottlenecks are distinguishable.
- [mikeash.com: Performance Comparisons of Common Operations](https://www.mikeash.com/pyblog/performance-comparisons-of-common-operations.html) — Mike Ash · article catalogue
  **NeKI brief:** The benchmark compares common Cocoa operations under a defined workload, showing why intuition about relative cost is unreliable. It is useful for selecting measurements and identifying which micro-optimizations deserve profiling on the target OS.
- [mikeash.com: Performance Comparisons of Common Operations, Leopard Edition](https://www.mikeash.com/pyblog/performance-comparisons-of-common-operations-leopard-edition.html) — Mike Ash · article catalogue
  **NeKI brief:** The Leopard benchmark revisits operation costs on a changed runtime, demonstrating that performance tables are OS- and workload-specific. It is useful historical evidence for why profiling must accompany micro-optimization claims.
- [mikeash.com: Performance Comparisons of Common Operations, iPhone Edition](https://www.mikeash.com/pyblog/performance-comparisons-of-common-operations-iphone-edition.html) — Mike Ash · article catalogue
  **NeKI brief:** Benchmarking common iPhone operations requires measuring representative workloads and accounting for allocator, cache, and framework overhead. The comparisons are useful as relative signals, not universal constants for every device or optimization decision.
- [mikeash.com: Friday Q&A 2016-04-15: Performance Comparisons of Common Operations, 2016 Edition](https://www.mikeash.com/pyblog/friday-qa-2016-04-15-performance-comparisons-of-common-operations-2016-edition.html) — Mike Ash · article catalogue
  **NeKI brief:** Operation benchmarks become actionable when repeated across realistic inputs and hardware, then interpreted as relative costs. The comparison cautions against copying isolated numbers into universal optimization rules.
- [mikeash.com: Friday Q&A 2009-09-04: Intro to Grand Central Dispatch, Part II: Multi-Core Performance](https://www.mikeash.com/pyblog/friday-qa-2009-09-04-intro-to-grand-central-dispatch-part-ii-multi-core-performance.html) — Mike Ash · article catalogue
  **NeKI brief:** GCD improves throughput only for independent work of sufficient granularity; measure contention, queue overhead, and available cores before replacing a sequential algorithm with concurrent tasks.
- [mikeash.com: Friday Q&A 2009-04-10: Multithreaded Optimization in ChemicalBurn](https://www.mikeash.com/pyblog/friday-qa-2009-04-10-multithreaded-optimization-in-chemicalburn.html) — Mike Ash · article catalogue
  **NeKI brief:** Parallelizing path computation helps only after profiling identifies it as the bottleneck; partition independent routing work, preserve synchronization around changing graph state, and compare throughput against coordination overhead.
- [mikeash.com: Friday Q&A 2009-02-27: Holistic Optimization](https://www.mikeash.com/pyblog/friday-qa-2009-02-27-holistic-optimization.html) — Mike Ash · article catalogue
  **NeKI brief:** Optimize the system objective rather than isolated instructions: measure the bottleneck, account for memory, latency, power, and engineering cost, then change the highest-leverage algorithm or architecture first.
- [mikeash.com: Algorithmic Optimizations: a Case Study](https://www.mikeash.com/pyblog/algorithmic-optimizations-a-case-study.html) — Mike Ash · article catalogue
  **NeKI brief:** Reduce a memory-mapped string table by sorting strings longest-first and reusing substring storage; focus optimization on the costly lookup algorithm before tuning low-level representation details.
- [How to avoid using AnyView in SwiftUI](https://tanaschita.com/swiftui-how-to-avoid-using-anyview) — Tanaschita · article catalogue
  **NeKI brief:** Shows alternatives to AnyView through generics, builders, and conditional composition. Useful for preserving static view types and avoiding type erasure where it would obscure layout or performance.
- [How to delay server requests for user's search query with SwiftUI and Combine](https://tanaschita.com/combine-swiftui-search-query-debounce) — Tanaschita · article catalogue
  **NeKI brief:** Combine debounce delays search requests until input settles, reducing server load and result churn. Follow it to coordinate cancellation and latest-query wins semantics rather than allowing stale responses to replace newer results.
- [Introduction to Combine for iOS developers with RxSwift experience](https://tanaschita.com/combine-for-rxswift-devs) — Tanaschita · article catalogue
  **NeKI brief:** This RxSwift-to-Combine comparison maps concepts such as publishers, operators and cancellables across frameworks. Follow it during migration to identify semantic differences instead of performing a mechanical name replacement.
- [Why You Should Care About Green Coding](https://martiancraft.com/blog/2026/09/why-you-should-care-about-green-coding) — MartianCraft · article catalogue
  **NeKI brief:** Connects unnecessary background work and inefficient computation to battery drain, heat, and perceived app quality. Useful when prioritizing performance work by device and user impact rather than treating energy use as an abstract metric.
- [WWDC26 Recap: Siri Grows Up, Apple Intelligence Goes Everywhere, and Agents Move into Xcode](https://martiancraft.com/blog/2026/06/wwdc-26-recap-siri-grows-up-apple-intelligence-goes-everywhere-and-agents-move-Into-xcode) — MartianCraft · article catalogue
  **NeKI brief:** Summarizes WWDC26 changes across Siri, Apple Intelligence, and agentic Xcode workflows, connecting platform announcements to practical development consequences. Use it as a map of topics to verify in the corresponding Apple sessions and documentation.
- [Nailing Accessibility in Your iOS Apps: Going Beyond Compliance](https://martiancraft.com/blog/2025/06/nailing-accessibility) — MartianCraft · article catalogue
  **NeKI brief:** Frames accessibility as an ongoing design and engineering practice rather than a compliance checkbox, with attention to usability and performance. Follow it for product-level review prompts before implementation details are finalized.
- [Recapping Apple’s "It’s Glowtime” Event and What It Means for Developers](https://martiancraft.com/blog/2024/09/recapping-apples-glowtime-event) — MartianCraft · article catalogue
  **NeKI brief:** The Glowtime recap translates Apple platform announcements into likely developer implications, including device capabilities and API direction. Follow it as a dated routing point before checking current SDK documentation.
- [Migrating apps to Apple Silicon](https://martiancraft.com/blog/2021/03/migrating-apps-to-apple-silicon) — MartianCraft · article catalogue
  **NeKI brief:** Apple's architecture transition is eased by universal binaries and Rosetta, but dependencies, plugins, and assumptions about Intel tooling still require an audit. This migration guide helps separate source changes from build and distribution concerns.
- [Xcode 9's Manual Provisioning Changes](https://martiancraft.com/blog/2017/07/manual-provisioning) — MartianCraft · article catalogue
  **NeKI brief:** Xcode 9 manual signing requires an explicit team, profile, and certificate selection, yet Xcode may still request missing certificates. Treat manual provisioning as a controlled configuration workflow and verify portal assets whenever signing behavior looks automatic.
- [Demystifying iOS Provisioning Part 2: Creating and assigning certificates and profiles](https://martiancraft.com/blog/2017/07/demystifying-provisioning-part2) — MartianCraft · article catalogue
  **NeKI brief:** In part two of his two-part series, Cory Bohon covers in detail the process of creating and assigning certificates and signing an app. If you’re new to iOS development or want a recap of the basics, also check out part one! 😃
- [Exploration Day — Solutions for Blind and Visually Impaired](https://martiancraft.com/blog/2017/06/exploration-day-two) — MartianCraft · article catalogue
  **NeKI brief:** Reviews mobile concepts for blind and visually impaired users, including tactile navigation and facial-expression feedback. Follow it for examples of accessibility ideas that change the interaction channel instead of merely annotating visual controls.
- [Demystifying iOS Provisioning Part 1: Profiles, Certificates, and Xcode (oh my!)](https://martiancraft.com/blog/2017/05/demystifying-ios-provisioning-part1) — MartianCraft · article catalogue
  **NeKI brief:** Examines In part two of his two-part series, Cory Bohon covers in detail the process of creating and assigning certificates and signing an app. If you’re new to iOS development or want a recap of the basics, also check out part o Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Going Without the Flow - Exploring Collection View Layouts](https://martiancraft.com/blog/2017/05/collection-view-layouts) — MartianCraft · article catalogue
  **NeKI brief:** Examines Master the art of building complex UICollectionView layouts with expert insights and practical examples. Explore the intricacies of custom layouts, decoration views, and self-sizin. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [My Core Data Stack](https://martiancraft.com/blog/2015/03/core-data-stack) — MartianCraft · article catalogue
  **NeKI brief:** A production-oriented Core Data stack walkthrough covering setup, contexts, and persistence boundaries. Use it to compare lifecycle and concurrency choices before adopting a shared storage layer.

## Newsletter and related leads

- [Community Profile](https://developer.apple.com/news/community-profile-yang-xu) — Fatbobman’s Swift Weekly · Issue 166 — Article · Topics: Developer Community & Business · Performance · Swift
  **Published:** `2026-12-14T12:02:00.956Z`
  **NeKI brief:** Profiles the independent developer behind Fatbobman’s Blog and Swift Weekly, including how his SwiftUI and Core Data projects grew into bilingual developer education.
- [My Swift Package With 200~ Structs, NO Logics (YET) Took More than 5 (sometimes 10) Minutes To Build!](https://l.fatbobman.com/w0166-02) — Fatbobman’s Swift Weekly · Issue 166 — Article · Topics: Performance · Swift · Swift Package Manager
  **Published:** `2026-12-14T12:02:00.956Z`
  **NeKI brief:** Profiles a slow build in a package with many compiler-synthesized conformances, checks what the compilation batch labels actually identify, and compares one change to the synthesized coding path with the original build.
- [Why I Am Moving Typetoon from SwiftUI to Core Animation](https://l.fatbobman.com/w0166-04) — Fatbobman’s Swift Weekly · Issue 166 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2026-12-14T12:02:00.956Z`
  **NeKI brief:** Compares a SwiftUI Canvas renderer with a Core Animation implementation of the same scenes on physical Apple devices. Explains where preparation happens in each implementation and flags differences in the visual workload.
- [December 2026 — Hello Developer](https://developer.apple.com/hello/december26) — iOS Dev Weekly · Issue 780 — Article · Topics: App Distribution & Store Operations · App Intents & System Surfaces · Developer Community & Business
  **Published:** `11th December 2026`
  **NeKI brief:** Routes to Apple's December developer news, including the App Store Award winners, Touch on Mac Group Lab replays, and a community profile of Yang Xu.
- [Gingham Bench: Exploring the Performance Limits of Table Components on Apple Platforms](https://l.fatbobman.com/w0165-05) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Apple Platform Ecosystem · Performance · Swift
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Publishes comparative benchmarks for live-updating native and custom table views across Apple platforms. Describes measurement setup and the limits of comparing table implementations under different tuning and configuration.
- [Agent Companion](https://agentcompanion.app/) — iOS Dev Tools · iOS Dev Tools: PreviewMD, Drew's Xcode MCP Server, ShotLingo, Echobell — Article · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **Published:** `2026-12-03T18:01:59.448Z`
  **NeKI brief:** Indexes existing Claude Code sessions locally and links terminal history to the live session for review. The documentation explains full-text search across profiles and the queue for sessions waiting on user input.
- [Building a zero-wakeup macOS capture app and cutting Core ML OCR memory by 4×](https://l.fatbobman.com/w0164-03) — Fatbobman’s Swift Weekly · Issue 164 — Article · Topics: macOS & AppKit · Performance
  **Published:** `2026-11-30T12:03:47.288Z`
  **NeKI brief:** Profiles an idle macOS screen-capture utility and an on-device OCR pipeline. Describes independent power and latency gates, lower-memory handling for large images, and which targets the implementation still misses.
- [OhMyShot](https://github.com/MMFoundation/OhMyShot) — Fatbobman’s Swift Weekly · Issue 164 — Source repository · Topics: Developer Tools · Foundation & Data Formats · Performance
  **Published:** `2026-11-30T12:03:47.288Z`
  **NeKI brief:** Documents a native macOS capture and OCR tool with local-first data handling, optional model packs, and published measurements for wakeups, memory, and capture performance.
- [Native 128-Bit Decimal Floating-Point Arithmetic](https://forums.swift.org/t/native-128-bit-decimal-floating-point-arithmetic/90827) — Those Who Swift · Issue 294 — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Introduces DecimalAnnex, a native Swift implementation of IEEE 754 decimal128 arithmetic. The author compares storage, special values, precision, and performance with other decimal libraries.
- [What if you dump an Xcode Instruments trace file into an agent?](https://www.youtube.com/watch?v=3IEere1pCdI) — SwiftLee Weekly · Issue 351 — Video · Topics: Performance · Xcode
  **Published:** `2026-11-24T15:09:34.000Z`
  **NeKI brief:** Do iOS talk on extracting stable performance findings from an Instruments trace. Chapters compare three agent prompts with structured parsing and explain the benchmark’s time and context limits.
- [Active ReviewSE-0567Relaxed floating-point operators](https://github.com/apple/swift-evolution/blob/main/proposals/0567-relaxed-floating-point-operators.md) — SwiftLee Weekly · Issue 351 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `2026-11-24T15:09:34.000Z`
  **NeKI brief:** Defines opt-in floating-point operators that allow the compiler to reassociate expressions. Examples explain the performance trade-off against bit-for-bit reproducibility.
- [What's new in Swift: November 2026 Edition](https://www.swift.org/blog/whats-new-in-swift-november-2026?ref=ioscodereview.com) — iOS Code Review · Issue 94 — Article · Topics: Objective-C & Cocoa · Performance · Swift
  **Published:** `2026-11-23T18:47:34.000Z`
  **NeKI brief:** Reports the CocoaPods cutoff for new submissions and updates, then surveys Swift package migrations, build performance diagnostics and work on compilation caching. Includes links to the relevant proposals and ecosystem announcements.
- [Scroll-driven effects in SwiftUI: phases, geometry and scroll state](https://nilcoalescing.com/blog/ScrollDrivenEffectsInSwiftUI?ref=ioscodereview.com) — iOS Code Review · Issue 94 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-11-23T18:47:34.000Z`
  **NeKI brief:** Compares scroll transitions and geometry-derived visual effects with state driven by scroll geometry and visibility. Uses carousel examples to show when a view-local effect suffices and when an Equatable value or visibility threshold limits state updates.
- [Syncnext: Real-Time Video Frame Interpolation on Apple TV](https://l.fatbobman.com/w0163-03) — Fatbobman’s Swift Weekly · Issue 163 — Article · Topics: Graphics, Media & Games · Performance · Testing
  **Published:** `2026-11-23T12:03:58.692Z`
  **NeKI brief:** Tests real-time video interpolation approaches on physical Apple TV hardware. Compares format and device constraints, optical-flow quality, and frame-time evidence for representative content.
- [Xcode Instruments: Profile, Fix, and Verify Performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler?ref=createwithswift.com) — Create with Swift · Issue 128 — Article · Topics: Developer Tools · Performance · Xcode
  **Published:** `2026-11-20T17:00:00.000Z`
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [What’s new in Swift: November 2026 Edition](https://www.swift.org/blog/whats-new-in-swift-november-2026) — Those Who Swift · Issue 293 — Article · Topics: Objective-C & Cocoa · Performance · Swift
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Reports the CocoaPods cutoff for new submissions and updates, then surveys Swift package migrations, build performance diagnostics and work on compilation caching. Includes links to the relevant proposals and ecosystem announcements.
- [What’s new in Swift: November 2026 Edition](https://l.fatbobman.com/w0162-03) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: Developer Community & Business · Objective-C & Cocoa · Swift
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Reports the CocoaPods cutoff for new submissions and updates, then surveys Swift package migrations, build performance diagnostics and work on compilation caching. Includes links to the relevant proposals and ecosystem announcements.
- [Heimdall: Managing App Store Connect Safely with AI Agents](https://l.fatbobman.com/w0162-08) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: AI Development · App Distribution & Store Operations · Developer Career & Practice
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Documents an App Store Connect and App Store Server API integration arranged by functional profiles. Describes read-only operation, write confirmation, and audit history for authorized account administration.
- [[Preview] Embedded Swift support in Swift Testing](https://forums.swift.org/t/preview-embedded-swift-support-in-swift-testing/90281) — iOS Dev Weekly · Issue 776 — Article · Topics: Performance · Swift · Testing
  **Published:** `13th November 2026`
  **NeKI brief:** Demonstrates experimental Embedded Swift support in Swift Testing on WASI and several hardware targets. The preview describes limitations around parallel tests, tests in type extensions and the values that failure messages can display.
- [Crossfade](https://crossfade.company/) — iOS Dev Tools · iOS Dev Tools: Poses, AppDrift, App Discovery Radar, Screenshot Size Validator — Article · Topics: Performance
  **Published:** `2026-11-12T17:31:04.286Z`
  **NeKI brief:** Connects coding agents to an open Figma document for inspecting selected layers and building editable screens. Includes the environment and measurement details behind the vendor's performance comparison.
- [Finally, Apple Frees us from Domains](https://www.swiftjectivec.com/finally-apple-frees-us-from-domains) — iOS Dev Weekly · Issue 775 — Article · Topics: AI Development · App Intents & System Surfaces · Performance
  **Published:** `6th November 2026`
  **NeKI brief:** Explains why the Siri AI preview is relevant to domain-specific app actions and illustrates the API model through a basketball planning app.
- [SwiftUI Performance: Find Redraws in Xcode Instruments](https://l.fatbobman.com/w0160-2) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: Performance · SwiftUI · Xcode
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Profiles a focused interaction with Instruments' SwiftUI template, then follows View Body Updates from hierarchy totals to individual durations and root causes. Distinguishes expensive updates from frequent cheap redraws and calls for repeat measurements after changes.
- [szt: An Ultra-Fast Disk Usage Analyzer Written in Swift](https://l.fatbobman.com/w0160-11) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: Developer Tools · Performance · Swift · Systems Programming
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Explains a Swift disk-usage scanner that batches filesystem metadata reads and distributes directory work across limited threads. Documents physical versus apparent size, hard-link and cloud-file handling, and a size-ranked tree constrained to the terminal.
- [Ramback](https://ramback.app/) — iOS Dev Tools · iOS Dev Tools: Simulator Broker, SwiftPieces, Appstead — Article · Topics: AI Development · Developer Tools · macOS & AppKit · Performance
  **Published:** `2026-10-29T17:30:48.266Z`
  **NeKI brief:** Groups simulators, containers, daemons and dev servers by their originating tool or agent, then stops them through native commands. Documents protected databases, builds and pins plus CLI/MCP access, useful for assessing cleanup of abandoned development processes.
- [DiskFox](https://diskfox.app/) — iOS Dev Tools · iOS Dev Tools: Simulator Broker, SwiftPieces, Appstead — Article · Topics: Developer Tools · macOS & AppKit · Performance
  **Published:** `2026-10-29T17:30:48.266Z`
  **NeKI brief:** Investigates disk growth by comparing storage scans, separating measured changes from inferred causes and recording reviewed cleanup actions. Explains local processing and regrowth monitoring, useful when large Xcode or simulator data needs evidence before removal.
- [TrimyMac](https://trimymac.com/) — iOS Dev Tools · iOS Dev Tools: Simulator Broker, SwiftPieces, Appstead — Article · Topics: Developer Tools · macOS & AppKit · Performance
  **Published:** `2026-10-29T17:30:48.266Z`
  **NeKI brief:** Describes a Mac cleanup workflow covering Xcode artifacts, package caches and duplicate files. Groups candidates for review and uses a recoverable holding area; its documented scan categories and free cleanup cap help assess fit before installing.
- [Your On-Device AI Doesn't Crash in Minute One. It Crashes at Minute Sixty](https://sairamkotha.hashnode.dev/your-on-device-ai-doesn-t-crash-in-minute-one-it-crashes-at-minute-sixty) — Those Who Swift · Issue 290 — Article · Topics: AI Development · Performance · Testing
  **Published:** `2026-10-28T21:31:01.553Z`
  **NeKI brief:** Connects growing on-device model state to jetsam diagnostics and bounded conversation budgets. Distinguishes measured memory evidence from unverified Foundation Models assumptions, and proposes sustained-device testing instead of extrapolating server KV-cache measurements.
- [AcceptedSE-0550@instrumentation attribute for functions](https://github.com/apple/swift-evolution/blob/main/proposals/0550-nosanitize-attribute.md) — SwiftLee Weekly · Issue 347 — Source repository · Topics: Developer Tools · Performance · Swift · Systems Programming
  **Published:** `2026-10-27T15:03:04.000Z`
  **NeKI brief:** Defines @instrumentation(disable:) for selectively disabling sanitizer or coverage instrumentation, with reset behavior for nested closures. Introduces moduleInstrumentation checks and explains why forced inlining conflicts with preserving an uninstrumented callee.
- [I Know My Mac](https://iknowmymac.com/) — iOS Dev Tools · iOS Dev Tools: PaletteWright, Applore, Sukuji — Article · Topics: AI Development · Developer Tools · macOS & AppKit · Performance
  **Published:** `2026-10-22T16:30:46.744Z`
  **NeKI brief:** Groups Mac helper processes by app and retains history for diagnosing memory, storage and sleep problems. Developer-focused views connect agent sessions, leftover servers and project ports, while the page documents local diagnosis and optional network features.
- [Swift Logging: Use OSLog Instead of print()](https://go.peterfriese.dev/swift-logging-use-oslog-instead-of-print?s=web&t=ext) — Not only Swift · Issue 107 — Article · Topics: Developer Tools · Performance · Security & Privacy · Swift
  **Published:** `2026-10-22`
  **NeKI brief:** Replaces print-based diagnostics with categorized Logger messages and deliberate severity levels. Shows privacy annotations, deferred formatting, Console filters, command-line streaming, and a staged migration that prioritizes error and lifecycle paths.
- [Why my Swift debouncer got 50× faster](https://ivanmagda.dev/posts/swift-debounce-runtime-investigation) — SwiftLee Weekly · Issue 346 — Article · Topics: Concurrency · Performance · Systems Programming
  **Published:** `2026-10-20T14:04:07.000Z`
  **NeKI brief:** Investigates debounce costs through task reuse, locks, clock representation, generic specialization, and inlinable helpers. Provides benchmark conditions and generated-code observations while separating aggregate implementation gains from experiments that cannot isolate individual causes.
- [ImplementedSE-0545SwiftPM Build Performance Debugging Options](https://github.com/apple/swift-evolution/blob/main/proposals/0545-build-debugging-options.md) — SwiftLee Weekly · Issue 346 — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **Published:** `2026-10-20T14:04:07.000Z`
  **NeKI brief:** Proposes SwiftPM flags for Trace Event output and task backtraces across build-running commands. The generated timing, dependency, and optional stack data is intended to diagnose parallelism, invalidation, and clean or incremental build bottlenecks.
- [Making On-Device Summaries Work for Real Issue Lengths](https://www.ioscoffeebreak.com/issue/issue77) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: AI Development · Performance
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Budgets Foundation Models prompts with runtime token counts, trims issue bodies until they fit, and caches summaries using hashes of every prompt input. Explains response headroom, cache-version invalidation, and the information lost by prefix trimming.
- [SwiftUI Profiling with Instruments: 100,000 Calendar Events](https://horacal.app/blog/swiftui-performance-profiling-instruments) — Those Who Swift · Issue 288 — Article · Topics: Developer Tools · Performance · SwiftUI
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Profiles a calendar backed by 100,000 stored events to separate database costs from repeated SwiftUI graph work. Describes snapshot preparation, viewport reduction, cache changes, and removing hover effects while distinguishing diagnostics from controlled benchmarks.
- [AcceptedSE-0553Task Identity](https://github.com/apple/swift-evolution/blob/main/proposals/0553-task-identity.md) — SwiftLee Weekly · Issue 345 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `2026-10-13T13:21:18.000Z`
  **NeKI brief:** Proposes a cheap process-unique Task.ID for tracing, structured logs, and profilers across suspension points. Useful for evaluating always-on task attribution without relying on pointer identity or expensive closure-based inspection.
- [Stop Guessing Why Your iOS App Is Slow](https://www.youtube.com/watch?v=cDtgTlDeev0&t=664s) — SwiftLee Weekly · Issue 345 — Video · Topics: AI Development · Developer Tools · Performance
  **Published:** `2026-10-13T13:21:18.000Z`
  **NeKI brief:** Introduces RocketTrace as a way to inspect Instruments traces and work with coding agents. Chapter markers cover symbols and profile builds, simulator-versus-device measurements, signpost focus, and applying suggested fixes.
- [SwiftUI Profiling with Instruments: 100,000 Calendar Events](https://l.fatbobman.com/w0157-04) — Fatbobman’s Swift Weekly · Issue 157 — Article · Topics: Performance · SwiftUI
  **Published:** `2026-10-12T12:01:33.317Z`
  **NeKI brief:** Profiles a calendar backed by 100,000 stored events to separate database costs from repeated SwiftUI graph work. Describes snapshot preparation, viewport reduction, cache changes, and removing hover effects while distinguishing diagnostics from controlled benchmarks.
- [Concurrency: Load a Screen in Steps With AsyncSequence (iOS 17+)](https://swiftwithmajid.com/2026/09/29/iterative-data-loading-in-swift?ref=ioscodereview.com) — iOS Code Review · Issue 90 — Article · Topics: Concurrency · Swift
  **Published:** `2026-10-06T19:11:26.000Z`
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Iterative data loading in Swift](https://l.fatbobman.com/w0156-02) — Fatbobman’s Swift Weekly · Issue 156 — Article · Topics: Concurrency · Health Apps · Performance
  **Published:** `2026-10-05T12:03:46.706Z`
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [⏱️ Measure the build you ship](https://en.kou-works.jp/blog/debug-build-performance-trap) — iOS CI Newsletter · Issue 94 — Article · Topics: Developer Tools · Graphics, Media & Games · Performance
  **Published:** `2026-09-30T00:00:00.000Z`
  **NeKI brief:** Compares a camera app's slow Vision processing under Xcode's Debug configuration with smooth TestFlight behavior. Useful for distinguishing debugger overhead from release performance before optimizing a frame pipeline.
- [Diagnosing ForEach performance issues in SwiftUI lazy containers](https://nilcoalescing.com/blog/DiagnosingForEachPerformanceIssuesInSwiftUILazyContainers?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Shows how to enable SwiftUI's ForEach slow-path diagnostic, interpret variable-view-count warnings in List and lazy containers, and restructure conditional or multi-view row content so lazy reuse stays predictable.
- [SwiftFairy](https://tools.nilcoalescing.com/swiftfairy) — iOS Dev Tools · iOS Dev Tools: SwiftFairy, ItsPaint, PinkDown — Article · Topics: Code Quality · Performance · Swift
  **Published:** `2026-09-24T16:20:24.417Z`
  **NeKI brief:** SwiftFairy runs local MCP checks on Swift and SwiftUI code and returns targeted findings for coding agents. Useful for inspecting the actual tool offering behind the team's introduction article and its static-review scope.
- [When Intuition Lies: Lessons from a CSV Parser](https://www.danielemargutti.com/en/2026/09/14/csv-parser-twenty-seconds) — Those Who Swift · Issue 284 — Article · Topics: Performance
  **Published:** `2026-09-17T06:08:23.173Z`
  **NeKI brief:** Profiles a 260 MB, 5.6-million-row CSV parser whose apparent I/O problem is dominated by string allocation. The measurements show how intuitive implementations can hide memory and CPU costs.
- [How to list big models cheaply: Vein vs SwiftData](https://l.fatbobman.com/w0153-03) — Fatbobman’s Swift Weekly · Issue 153 — Article · Topics: Performance · Swift · SwiftData
  **Published:** `2026-09-14T12:04:34.663Z`
  **NeKI brief:** Benchmarks large-list behavior in Vein against SwiftData, focusing on initial fetch time, memory use, and lazy field loading. Useful for evaluating how persistence-model shape affects rendering cost.
- [Vein](https://github.com/amethystsoft/vein) — Fatbobman’s Swift Weekly · Issue 153 — Source repository · Topics: Developer Tools · Swift · SwiftData
  **Published:** `2026-09-14T12:04:34.663Z`
  **NeKI brief:** Implements a cross-platform declarative database inspired by SwiftData, with lazy field loading designed to reduce initial fetch cost and memory pressure for large models and long lists.
- [4x Simulator performance with this one weird trick](https://github.com/MobAI-App/simslim) — iOS Dev Weekly · Issue 766 — Source repository · Topics: AI Development · Developer Tools · Performance
  **Published:** `4th September 2026`
  **NeKI brief:** Disables selected background daemons inside Simulator runtimes to reduce memory and run more devices per Mac. Treat its speed claims as workload-specific and review service side effects before CI use.
- [JoltPhysics](https://github.com/EvgenijLutz/JoltPhysics) — iOS Dev Tools · iOS Dev Tools: JoltPhysics, asc-cli, Xtend — Source repository · Topics: Developer Tools · Graphics, Media & Games · Performance
  **Published:** `2026-08-27T20:30:45.555Z`
  **NeKI brief:** Provides a Swift-facing package around the Jolt C++ physics engine for real-time simulation. Assess native dependency, determinism, and supported-platform trade-offs before making it an app dependency.
- [iOS 27: StateReporter](https://antongubarenko.substack.com/p/ios-27-statereporter) — Those Who Swift · Issue 281 — Article · Topics: Performance
  **Published:** `2026-08-26T20:38:31.643Z`
  **NeKI brief:** Introduces iOS 27 StateReporting for attaching concise application-state transitions and metadata to MetricKit diagnostics, helping connect hangs or hitches to the user activity that preceded them.
- [The State macro in Xcode 27](https://blakecrosley.com/blog/state-macro-xcode-27) — iOS Dev Weekly · Issue 764 — Article · Topics: Macros & Metaprogramming · Performance · Xcode
  **Published:** `21st August 2026`
  **NeKI brief:** Audits Xcode 27’s macro-backed `@State` migration, separating source-compatibility build failures from unchanged initialization semantics. It gives concrete search patterns and fixes for declaration-plus-initializer assignments, private memberwise initializers, generic inference, and macro-composition edge cases.
- [Using Top Functions Mode in Instruments to Quickly Find the Slowest Code](https://swiftdevjournal.com/posts/top-functions?ref=ioscodereview.com) — iOS Code Review · Issue 84 — Article · Topics: Performance · Swift
  **Published:** `2026-08-20T05:35:08.000Z`
  **NeKI brief:** Shows how Instruments' Top Functions mode reorders Time Profiler or CPU Profiler samples by self weight, then relates the result to the flame graph. It offers a faster first pass for locating genuinely expensive functions.
- [Using Top Functions Mode in Instruments to Quickly Find the Slowest Code](https://swiftdevjournal.com/posts/top-functions) — Those Who Swift · Issue 280 — Article · Topics: Performance · Swift · Xcode
  **Published:** `2026-08-19T20:31:22.272Z`
  **NeKI brief:** Shows how Instruments' Top Functions mode reorders Time Profiler or CPU Profiler samples by self weight, then relates the result to the flame graph. It offers a faster first pass for locating genuinely expensive functions.
- [how he used AI to make MessagePack decoding about 20% faster](https://pfandrade.me/blog/message-packable?ref=ioscodereview.com) — iOS Code Review · Issue 83 — Article · Topics: AI Development · Foundation & Data Formats · Performance · Swift
  **Published:** `2026-08-06T06:44:37.000Z`
  **NeKI brief:** Describes using Codex to integrate Swift Binary Parsing into a MessagePack decoder, then independently validating nearly 20% faster decoding and more than 60% fewer allocations. It is a human-in-the-loop optimization workflow grounded in Instruments and reproducible benchmarks.
- [keeping a Metal canvas responsive with frame reprojection](https://nilcoalescing.com/blog/KeepingCanvasInteractionsResponsiveWithFrameReprojection?ref=ioscodereview.com) — iOS Code Review · Issue 83 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2026-08-06T06:44:37.000Z`
  **NeKI brief:** Shows how Exsto keeps large Metal canvases responsive by reprojecting the last rendered frame while a newer offscreen frame is queued, then synchronising transform and texture updates with CAMetalLayer, CATransaction, overdraw, and gesture-time MSAA reduction.
- [AsyncImage Finally Gets Caching in SwiftUI](https://www.sagarunagar.com/blog/asyncimage-caching-wwdc-2026) — Those Who Swift · Issue 278 — Article · Topics: Networking · Performance · SwiftUI
  **Published:** `2026-08-05T20:00:46.292Z`
  **NeKI brief:** Explains AsyncImage’s Xcode 27 HTTP caching, including automatic URLCache behavior driven by server headers plus URLRequest and custom URLSession control. Useful for reducing repeat downloads while keeping cache policy explicit for image-heavy scrolling interfaces.
- [SwiftUI Image Caching Explained: Faster Lists and Better Performance](https://www.youtube.com/watch?v=zfEt6PLICr8) — Those Who Swift · Issue 278 — Video · Topics: Networking · Performance · SwiftUI
  **Published:** `2026-08-05T20:00:46.292Z`
  **NeKI brief:** Compares AsyncImage’s system-managed HTTP caching with an explicit image-cache layer for SwiftUI list performance. Follow the walkthrough when deciding whether server headers and URLCache are sufficient or the app needs controllable memory and disk behavior.
- [SwiftUI @ContentBuilder - Faster Type Checking in Xcode 27](https://www.sagarunagar.com/blog/swiftui-contentbuilder-xcode-27?ref=createwithswift.com) — Create with Swift · Issue 118 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-08-01T15:00:04.000Z`
  **NeKI brief:** Sagar explores SwiftUI’s ContentBuilder, showing how its unified builder model reduces type-checking overhead, improves compiler performance for complex view hierarchies, and simplifies building reusable SwiftUI APIs.
- [Building a custom DynamicProfileModifier in Foundation Models](https://artemnovichkov.com/blog/building-a-custom-dynamic-profile-modifier-in-foundation-models?ref=createwithswift.com) — Create with Swift · Issue 117 — Article · Topics: AI Development · Performance · Swift
  **Published:** `2026-07-24T15:00:34.000Z`
  **NeKI brief:** Builds a DynamicProfileModifier that switches to the on-device model, lowers temperature, caps output, and trims visible history. The article also explains modifier precedence, beta requirements, incomplete-output risk, and safe handling of commercial provider credentials.
- [The Anatomy of a Reusable SwiftUI View](https://alexanderweiss.dev/blog/2026-07-12-the-anatomy-of-a-reusable-swiftui-view) — SwiftUI Weekly · SwiftUI Weekly - Issue #238 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-07-13T20:46:02.053Z`
  **NeKI brief:** Examines how SwiftUI view responsibilities, inputs, and composition boundaries affect reuse. Useful when extracting components that remain readable, previewable, and stable under changing state.
- [SwiftUI Performance](https://livsycode.com/swiftui/the-swiftui-performance-skill) — iOS Dev Weekly · Issue 758 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `10th July 2026`
  **NeKI brief:** Introduces an agent skill for investigating SwiftUI performance through view lifecycle, rendering behavior, and measurement-oriented workflows. Follow it when giving coding agents repeatable performance diagnostics, while validating conclusions with Instruments and real app traces.
- [Modern iOS Performance Myths: Episode 1](https://www.youtube.com/watch?v=F7cvw2_m_b4) — Those Who Swift · Issue 274 — Video · Topics: Performance · Swift
  **Published:** `2026-07-08`
  **NeKI brief:** Reviews Modern iOS Performance Myths: Episode 1. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [SwiftUI: Observable macro under the hood](https://www.nsvasilev.com/posts/swiftui-observable-macro) — SwiftUI Weekly · SwiftUI Weekly - Issue #236 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2026-06-22T10:29:00.171Z`
  **NeKI brief:** Peels back SwiftUI’s Observable macro expansion, showing the generated observation machinery behind an @Observable model. Useful when diagnosing tracking behavior, deciding which properties need observation, or explaining macro-generated code to a team.
- [🚀 WWDC26: Improvements to Instruments in Xcode 27](https://youtu.be/9zjeImiYtow?si=vEN-AD55cyLIUnr4&t=1279) — iOS CI Newsletter · Issue 89 — Video · Topics: Apple Platform Ecosystem · Performance · Xcode
  **Published:** `2026-06-17T00:00:00.000Z`
  **NeKI brief:** Records WWDC26: Improvements to Instruments in Xcode 27 as a visual walkthrough relevant to Apple Platform Ecosystem and Performance. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Swift](https://antongubarenko.substack.com/p/wwdc26-swift-group-lab-q-and-a) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** Summarizes SwiftUI Group Lab questions from WWDC26, capturing practical API clarifications and design guidance that are easy to miss in session videos. Useful as a focused follow-up for current SwiftUI adoption decisions.
- [SwiftUI for Beginners](https://antongubarenko.substack.com/p/wwdc26-swiftui-for-beginners-group) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** A WWDC26 beginner-group Q&A focused on SwiftUI fundamentals and onboarding questions. Use it to identify recurring learning obstacles, while checking current API behavior in Apple's own session recordings and documentation.
- [SwiftUI Advanced](https://antongubarenko.substack.com/p/wwdc26-swiftui-group-lab-q-and-a) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** Summarizes SwiftUI Group Lab questions from WWDC26, capturing practical API clarifications and design guidance that are easy to miss in session videos. Useful as a focused follow-up for current SwiftUI adoption decisions.
- [Performance](https://antongubarenko.substack.com/p/wwdc26-power-and-performance-group) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** Summarizes WWDC26 Power and Performance Group Lab answers, giving developers a compact route to optimization guidance and measurement caveats that may not appear in session-level summaries.
- [VisionOS](https://antongubarenko.substack.com/p/wwdc26-visionos-group-lab-q-and-a) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** Collects WWDC26 visionOS Group Lab questions and answers, useful for resolving practical platform-integration details and identifying areas where direct Apple documentation or experiments remain necessary.
- [AI](https://antongubarenko.substack.com/p/wwdc26-coding-intelligence-machine) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** Summarizes WWDC26 coding-intelligence discussion, helping teams distinguish model-assisted development workflows from product runtime capabilities before adopting AI tooling in an Apple-platform codebase.
- [Icon Composer](https://antongubarenko.substack.com/p/wwdc26-icon-composer-for-beginners) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: AI Development · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** A beginner-oriented WWDC26 discussion of Icon Composer workflows and questions. Follow it for practical design-tool context, but confirm supported asset formats and platform requirements in Apple's current tooling documentation.
- [Camera and Photo](https://antongubarenko.substack.com/p/wwdc26-camera-and-photo-technologies) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** A WWDC26 camera and photo technology Q&A collecting implementation questions from developers. Use it as a topical guide to capture, processing, and media APIs, then validate specifics against Apple frameworks.
- [Whats new in SwiftUI in iOS 27](https://onmyway133.com/posts/whats-new-in-swiftui-in-ios-27) — iOS Dev Weekly · Issue 754 — Article · Topics: Foundation & Data Formats · Swift · SwiftUI
  **Published:** `12th June 2026`
  **NeKI brief:** Presents whats new in swiftui in ios 27 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Task Names in Swift ConcurrencyName Swift tasks for clearer debugging and profilingArtem Novichkov](https://artemnovichkov.com/blog/task-names-in-swift-concurrency?ref=createwithswift.com) — Create with Swift · Issue 110 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-06T14:00:23.000Z`
  **NeKI brief:** Artem explains Swift Concurrency task names, showing how to label Task, Task.detached, task groups, and SwiftUI .task calls so they’re easier to identify in LLDB, Instruments, and logs.
- [Core Data + Observation: From Property-Level Reactivity to a Freer Mental Model](https://fatbobman.com/en/posts/core-data-observation-freer-mental-model?ref=createwithswift.com) — Create with Swift · Issue 110 — Article · Topics: Core Data · Persistence & Synchronisation · Swift
  **Published:** `2026-06-06T14:00:23.000Z`
  **NeKI brief:** Explains how Core Data observation shifts from property-level change tracking toward a broader data-flow model, clarifying where SwiftUI invalidation and persistence boundaries meet.
- [Task Names In Swift Concurrency](https://artemnovichkov.com/blog/task-names-in-swift-concurrency) — Those Who Swift · Issue 269 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-04`
  **NeKI brief:** Artem explains Swift Concurrency task names, showing how to label Task, Task.detached, task groups, and SwiftUI .task calls so they’re easier to identify in LLDB, Instruments, and logs.
- [Using Xcode Instruments to optimize Swift Concurrency CodeExplore how Xcode Instruments can help you analyze, debug, and optimize your code for better app performance.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/concurrency/using-xcode-instruments-to-optimize-swift-concurrency-code?ref=ioscodereview.com) — iOS Code Review · Issue 79 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-01T16:27:14.000Z`
  **NeKI brief:** Uses Instruments’ concurrency and time-based views to correlate task execution with latency, then validates a change with a second recording. The workflow is a practical guard against optimizing async code from source inspection alone.
- [Using Xcode Instruments to optimize Swift Concurrency Code](https://www.youtube.com/watch?v=hDFOy-ynJ6I) — SwiftLee Weekly · Issue 325 — Video · Topics: Concurrency · Performance · Xcode
  **Published:** `2026-05-26T14:06:24.000Z`
  **NeKI brief:** Profiles inefficient AI-generated Swift concurrency code with Instruments' Tasks, Actors, Hangs, and Time Profiler instruments, then improves it using isolation choices, task groups, @concurrent, and a clearer understanding of suspension points.
- [🔧 Get started with Bazel persistent workers](https://adincebic.com/2026/05/10/a-practical-introduction-to-bazel.html) — iOS CI Newsletter · Issue 88 — Article · Topics: Cross-Platform & Web · Performance
  **Published:** `2026-05-18T00:00:00.000Z`
  **NeKI brief:** Examines Get started with Bazel persistent workers in the context of Cross-Platform & Web and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift.orgSwift is a general-purpose programming language built using a modern approach to safety, performance, and software design patterns.Swift.orgApple Inc.](https://www.swift.org/install/windows?ref=ioscodereview.com) — iOS Code Review · Issue 78 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Swift
  **Published:** `2026-05-16T17:59:28.000Z`
  **NeKI brief:** Examines Swift.orgSwift is a general-purpose programming language built using a modern approach to safety, performance… in the context of Cross-Platform & Web and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift Student Challenge winners](https://9to5mac.com/2026/05/07/apple-highlights-four-swift-student-challenge-apps-ahead-of-wwdc-2026?ref=ioscodereview.com) — iOS Code Review · Issue 78 — Article · Topics: AI Development · Apple Platform Ecosystem · Swift
  **Published:** `2026-05-16T17:59:28.000Z`
  **NeKI brief:** Examines Swift Student Challenge winners in the context of AI Development and Apple Platform Ecosystem. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [How to Think About Performance in iOS](https://livsycode.com/best-practices/how-to-think-about-performance-in-ios?ref=createwithswift.com) — Create with Swift · Issue 107 — Article · Topics: Architecture · Graphics, Media & Games · Performance
  **Published:** `2026-05-15T16:00:08.000Z`
  **NeKI brief:** Artem walks through iOS performance as a layered system covering metrics, architecture, UI rendering, networking, caching, memory, and CPU behavior.
- [Accelerate Framework In Swift - Complete Guide To High-Performance Computing](https://www.sagarunagar.com/blog/accelerate-framework-swift-guide) — Those Who Swift · Issue 266 — Article · Topics: Performance · Swift
  **Published:** `2026-05-13`
  **NeKI brief:** Introduces Apple's Accelerate framework through Swift examples for vector and numerical workloads. Use it when evaluating CPU-intensive computations, comparing optimized primitives with simpler code, and checking memory layout, precision, and platform availability.
- [How To Think About Performance In iOS](https://livsycode.com/best-practices/how-to-think-about-performance-in-ios) — Those Who Swift · Issue 266 — Article · Topics: Architecture · Networking · Performance
  **Published:** `2026-05-13`
  **NeKI brief:** Artem walks through iOS performance as a layered system covering metrics, architecture, UI rendering, networking, caching, memory, and CPU behavior.
- [Hokusai](https://github.com/ivantokar/hokusai) — iOS Dev Tools · iOS Dev Tools: AscBuddy, TourKit, Hokusai — Source repository · Topics: Developer Tools · Graphics, Media & Games · Performance
  **Published:** `2026-05-07T16:16:37.368Z`
  **NeKI brief:** Hokusai is a Swift or Apple-platform developer library. Follow its README and source to inspect the concrete API and workflow it provides, then verify platform, dependency, and maintenance assumptions.
- [Swift Concurrency: One await, Two Actors: A Runtime Trace](https://adjoe.io/company/engineer-blog/swift-concurrency-await-runtime-trace-executor-hops) — Those Who Swift · Issue 265 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `2026-05-06`
  **NeKI brief:** Traces how an await can move execution between actors and executors at runtime. Follow it when diagnosing latency or unexpected scheduling, using Instruments or logs to validate hops instead of inferring behavior from source order alone.
- [reached quickly](https://www.reddit.com/r/claude/comments/1soumaq/opus_47_30_in_just_5_minutes) — Those Who Swift · Issue 264 — Article · Topics: Performance
  **Published:** `2026-04-29`
  **NeKI brief:** Reviews reached quickly. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Understanding Inout Parameters In Swift - How They Work And When To Use Them](https://www.sagarunagar.com/blog/swift-inout-parameters) — Those Who Swift · Issue 264 — Article · Topics: Code Quality · Performance · Swift
  **Published:** `2026-04-29`
  **NeKI brief:** Explains Swift inout parameters, including exclusivity and mutation semantics. Follow it when reviewing APIs that borrow mutable storage, especially where escaping closures, overlapping accesses, or value-copy expectations can make a seemingly simple call unsafe.
- [Recording & Analyzing SwiftUI Instruments Traces](https://github.com/AvdLee/SwiftUI-Agent-Skill) — SwiftLee Weekly · Issue 321 — Source repository · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-04-28T14:07:22.000Z`
  **NeKI brief:** Describes A SwiftUI agent skill for better code reviews, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Yotei](https://github.com/claustrofob/Yotei) — iOS Dev Tools · iOS Dev Tools: Yotei, Pica, Revyl — Source repository · Topics: Architecture · Developer Tools · Swift
  **Published:** `2026-04-23T16:32:50.159Z`
  **NeKI brief:** Yotei is a GitHub project for Apple-platform development. Follow its README and source for the concrete problem, API surface, and integration examples, while verifying current build and platform assumptions.
- [Introducing Claude Opus 4.7](https://www.anthropic.com/news/claude-opus-4-7) — Those Who Swift · Issue 263 — Article · Topics: Performance · Personal Essays
  **Published:** `2026-04-22`
  **NeKI brief:** Reviews Introducing Claude Opus 4.7. Useful as a focused reference for evaluating the described workflow or technology, while validating current platform behavior and project-specific constraints against primary documentation.
- [Swift 6.3 ReleasedSwift is designed to be the language you reach for at every layer of the software stack. Whether you’re building embedded firmware, internet-scale services, or full-featured mobile apps, Swift delivers strong safety guarantees, performance control when you need it, and expressive language features and APIs.Swift.orgApple Inc.](https://www.swift.org/blog/swift-6.3-released?ref=ioscodereview.com) — iOS Code Review · Issue 76 — Article · Topics: Graphics, Media & Games · Swift · Testing
  **Published:** `2026-03-30T18:21:46.000Z`
  **NeKI brief:** Announces Swift 6.3 and summarizes the language, package, and tooling changes in that release. Use it to identify migration candidates, then consult the release notes and proposal links for exact compiler behavior and availability.
- [Swift.orgSwift is a general-purpose programming language built using a modern approach to safety, performance, and software design patterns.Swift.orgApple Inc.](https://www.swift.org/documentation/articles/swift-sdk-for-android-getting-started.html?ref=ioscodereview.com) — iOS Code Review · Issue 76 — Article · Topics: Cross-Platform & Web · Performance · Swift
  **Published:** `2026-03-30T18:21:46.000Z`
  **NeKI brief:** Presents getting started guide for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [iOS App Launch Process: From Tap To First Frame](https://livsycode.com/uikit/ios-app-launch-process-from-tap-to-first-frame) — Those Who Swift · Issue 259 — Article · Topics: Performance · UIKit
  **Published:** `2026-03-26`
  **NeKI brief:** Traces iOS app launch from tap to first frame. Useful for locating startup work across process, scene, and rendering phases instead of treating launch time as one opaque metric.
- [iOS auth eating your time?](https://go.clerk.com/sxkDCu7) — SwiftLee Weekly · Issue 316 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-03-24T15:03:10.000Z`
  **NeKI brief:** Presents iOS auth eating your time?, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [how to add a site](https://iosdevdirectory.com/contributing) — iOS Dev Weekly · Issue 745 — Article · Topics: Performance
  **Published:** `13th March 2026`
  **NeKI brief:** Explores add their site for them, focusing on so, whether you’ve fully migrated to mastodon or now split. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [open sourced the website itself](https://github.com/iOSDevDirectory/Website) — iOS Dev Weekly · Issue 745 — Source repository · Topics: Developer Tools · Performance
  **Published:** `13th March 2026`
  **NeKI brief:** Presents open sourced the website itself for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SwiftUI Pro](https://github.com/twostraws/SwiftUI-Agent-Skill) — SwiftUI Weekly · SwiftUI Weekly - Issue #230 — Source repository · Topics: Accessibility · Swift · SwiftUI
  **Published:** `2026-03-09T13:33:31.501Z`
  **NeKI brief:** Provides a reusable SwiftUI-focused agent skill with guidance for generating and reviewing views. Useful as a concrete prompt and workflow artifact when evaluating AI-assisted UI composition, accessibility, and maintainability in a project.
- [NSCache in Swift](https://livsycode.com/best-practices/nscache-in-swift-a-practical-guide) — Those Who Swift · Issue 256 — Article · Topics: Performance · Swift
  **Published:** `2026-03-06`
  **NeKI brief:** Artem practical guide to using NSCache in Swift, explaining how it works, when it’s preferable to dictionaries for in-memory caching, and how to use it safely to improve performance.
- [ListKit](https://github.com/Iron-Ham/Lists) — Fatbobman’s Swift Weekly · Issue 125 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **Published:** `2026-03-02T12:02:09.017Z`
  **NeKI brief:** Lists investigates UIKit diffable-data-source stalls caused by snapshot internals, then offers an alternative list approach. Use it when frequent updates cause measurable collection-view hitches and profiling points to diffing overhead.
- [Static vs Dynamic Dispatch in Swift](https://www.sagarunagar.com/blog/static-vs-dynamic-dispatch-swift) — Those Who Swift · Issue 255 — Article · Topics: Performance · Swift
  **Published:** `2026-02-25`
  **NeKI brief:** Examines Static vs Dynamic Dispatch in Swift, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Tracking Token Usage in Foundation Models](https://artemnovichkov.com/blog/tracking-token-usage-in-foundation-models) — Those Who Swift · Issue 254 — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **Published:** `2026-02-18`
  **NeKI brief:** Artem explains how to measure the tokens Foundation Models consume for instructions, prompts, tools, and full session transcripts, helping you understand context limits and optimize prompt design.
- [Copy-on-Write in Swift Explained](https://www.sagarunagar.com/blog/copy-on-write-swift) — Those Who Swift · Issue 254 — Article · Topics: Performance · Swift
  **Published:** `2026-02-18`
  **NeKI brief:** Explains copy-on-write in Swift. Useful for reasoning about value semantics, storage sharing, and when mutations trigger allocation or copying.
- [SwiftUI Foundations: Build Great Apps Q&A](https://antongubarenko.substack.com/p/swiftui-foundations-build-great-apps) — Those Who Swift · Issue 254 — Article · Topics: Foundation & Data Formats · Swift · SwiftUI
  **Published:** `2026-02-18`
  **NeKI brief:** Examines SwiftUI Foundations: Build Great Apps Q&A, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Measure App Launch Time in iOS](https://swiftdevjournal.com/posts/measure-app-launch-time) — Those Who Swift · Issue 253 — Article · Topics: Performance · Swift · Xcode
  **Published:** `2026-02-12`
  **NeKI brief:** Explains ways to measure iOS app launch time and interpret the resulting timings. Follow it when establishing a baseline, separating cold and warm launches, and connecting signposts or metrics to user-visible startup work.
- [Tiered Caching in Swift](https://kylebrowning.com/posts/tiered-caching-in-swift) — Those Who Swift · Issue 252 — Article · Topics: Performance · Swift
  **Published:** `2026-02-04`
  **NeKI brief:** Presents a tiered caching approach in Swift across faster and slower storage layers. Use it when designing cache lookup and invalidation policy, keeping source-of-truth ownership, freshness, serialization, and memory pressure behavior explicit.
- [Objectively Better, Observably Trickier](https://open.substack.com/pub/captainswiftui/p/objectively-better-observably-trickier) — Those Who Swift · Issue 252 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-02-04`
  **NeKI brief:** Discusses observable state in SwiftUI. Useful for reviewing observation ownership and the trade-offs between improved ergonomics and harder-to-see behavior.
- [The Secret to Buttery Smooth SwiftUI](https://www.swiftdifferently.com/blog/swiftui/swiftui-performance-article) — Those Who Swift · Issue 252 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2026-02-04`
  **NeKI brief:** Explores practical causes of sluggish SwiftUI rendering and techniques for reducing unnecessary work. Useful as a performance checklist before profiling view identity, expensive body computations, and state-driven update frequency with Instruments.
- [HealthKit Data Generator](https://github.com/aminbenarieb/healthkit-data-generator) — iOS Dev Tools · iOS Dev Tools: MachScope, SwiftFindRefs, HealthKit Data Generator — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-01-22T20:01:38.499Z`
  **NeKI brief:** HealthKit Data Generator creates configurable, realistic HealthKit samples for iOS development and tests, including natural-language-assisted profiles. Useful for exercising charts and analytics without manually producing device health records.
- [InlineArray in Swift - Memory Efficient Fixed-Size Arrays](https://www.sagarunagar.com/blog/inlinearray-in-swift) — SwiftLee Weekly · Issue 306 — Article · Topics: Performance · Swift
  **Published:** `2026-01-13T15:06:45.000Z`
  **NeKI brief:** Explains InlineArray in Swift - Memory Efficient Fixed-Size Arrays, focusing on the underlying Swift or Apple-platform mechanism and the implementation trade-offs relevant to production code.
- [Swift-Parsing](https://github.com/pointfreeco/swift-parsing) — iOS Dev Tools · iOS Dev Tools: Swift-Parsing, ColorsKit, SwiftUI Indie Stack — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `2025-12-25T17:35:11.361Z`
  **NeKI brief:** Swift Parsing composes small parsers into typed, reusable grammars with attention to performance and error reporting. Useful when decoding structured text or protocols where ad-hoc splitting obscures grammar and failure locations.
- [SwiftUI Indie Stack](https://github.com/cliffordh/swiftui-indie-stack) — iOS Dev Tools · iOS Dev Tools: Swift-Parsing, ColorsKit, SwiftUI Indie Stack — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2025-12-25T17:35:11.361Z`
  **NeKI brief:** SwiftUI Indie Stack is a production-oriented starter template bundling app structure, performance practices, and common SwiftUI infrastructure. Useful for comparing a curated bootstrap against assembling architecture and tooling from separate packages.
- [Exploring the Swift SDK for Android](https://www.swift.org/blog/exploring-the-swift-sdk-for-android) — Those Who Swift · Issue 246 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Swift
  **Published:** `2025-12-24`
  **NeKI brief:** Explores the Swift SDK for Android and its implications for cross-platform Swift development. Use it to understand the emerging toolchain and interoperability story, then verify supported packages, APIs, and production readiness before committing to it.
- [SwiftUI Group Still(?) Considered Harmful](https://twocentstudios.com/2025/12/12/swiftui-group-still-considered-harmful) — Those Who Swift · Issue 245 — Article · Topics: Code Quality · Swift · SwiftUI
  **Published:** `2025-12-17`
  **NeKI brief:** Explains SwiftUI Group Still(?) Considered Harmful, connecting the underlying Apple-platform mechanism to implementation choices and practical trade-offs that Swift developers can evaluate.
- [Swift Protocols as Existential Types vs. Generic Constraints](https://www.youtube.com/watch?v=-e8Ey6oTI24&t=320s) — Those Who Swift · Issue 245 — Video · Topics: Graphics, Media & Games · Objective-C & Cocoa · Swift
  **Published:** `2025-12-17`
  **NeKI brief:** Reviews Swift Protocols as Existential Types vs. Generic Constraints. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [What Settings Should You Use for Swift Concurrency?](https://www.massicotte.org/blog/what-settings) — Those Who Swift · Issue 244 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2025-12-11`
  **NeKI brief:** Asks which settings to use for Swift concurrency. Useful for auditing compiler and language-mode choices during migration and matching diagnostics to the project’s intended safety level.
- [Teaching AI to Read Xcode Builds](https://tuist.dev/blog/2025/11/27/teaching-ai-to-read-xcode-builds) — Those Who Swift · Issue 243 — Article · Topics: AI Development · Dependency Injection · Xcode
  **Published:** `2025-12-10`
  **NeKI brief:** Presents Teaching AI to Read Xcode Builds, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Swift SDK for Android, Shipathon Winners & SwiftUI Scroll Performance](https://www.youtube.com/watch?v=YCRvVfDGQuY) — Those Who Swift · Issue 243 — Video · Topics: Cross-Platform & Web · Performance · Swift
  **Published:** `2025-12-10`
  **NeKI brief:** Reviews Swift SDK for Android, Shipathon Winners & SwiftUI Scroll Performance. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Building Better SwiftUI Modifiers with onGeometryChange](https://dimillian.medium.com/beyond-geometryreader-building-better-swiftui-modifiers-with-ongeometrychange-ac976e5c9107) — Those Who Swift · Issue 242 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-11-26`
  **NeKI brief:** Examines Building Better SwiftUI Modifiers with onGeometryChange, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [LlamaBarn](https://github.com/ggml-org/LlamaBarn) — iOS Dev Tools · iOS Dev Tools: PostgresNIO, SwiftDisc, SM3 — Source repository · Topics: AI Development · Developer Tools · macOS & AppKit
  **Published:** `2025-11-13T17:02:43.035Z`
  **NeKI brief:** LlamaBarn is an Apple-platform project related to running or managing Llama models. Follow its source for concrete local-inference workflows, while verifying model formats, hardware requirements, and current API boundaries.
- [From Swift to Mojo and high-performance AI Engineering with Chris Lattner](https://newsletter.pragmaticengineer.com/p/from-swift-to-mojo-and-high-performance) — SwiftLee Weekly · Issue 297 — Podcast · Topics: AI Development · Performance · Swift
  **Published:** `2025-11-11T15:06:31.000Z`
  **NeKI brief:** Presents From Swift to Mojo and high-performance AI Engineering with Chris Lattner, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Mark Szymczyk](https://mastodon.world/@swiftdevjournal) — Fatbobman’s Swift Weekly · Issue 110 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-11-10T12:03:38.111Z`
  **NeKI brief:** Mark shows how to use instrument to profile your app, spot views with high update frequency and investigate the roots of unnecessary re-renders.
- [Find the SwiftUI Views that Update the Most Using Instruments](https://swiftdevjournal.com/posts/swiftui-frequent-view-updates) — iOS Dev Weekly · Issue 734 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `7th November 2025`
  **NeKI brief:** Mark shows how to use instrument to profile your app, spot views with high update frequency and investigate the roots of unnecessary re-renders.
- [Optimize Your App’s Speed & Efficiency: Q&A](https://antongubarenko.substack.com/p/optimize-your-apps-speed-and-efficiency) — Those Who Swift · Issue 239 — Article · Topics: Developer Career & Practice · Graphics, Media & Games · Performance
  **Published:** `2025-11-05`
  **NeKI brief:** Answers practical questions about improving app speed and efficiency. Useful for turning broad performance concerns into measurable work across launch, rendering, networking, and resource usage.
- [Optimize your app's speed and efficiency](https://www.youtube.com/watch?v=yXAQTIKR8fk) — SwiftLee Weekly · Issue 296 — Video · Topics: AI Development · Foundation & Data Formats · Performance
  **Published:** `2025-11-04T08:02:52.000Z`
  **NeKI brief:** Summarizes a Meet with Apple performance session spanning power use, Foundation Models response latency, SwiftUI responsiveness, and Snap's diagnostic tools. Useful as a map of optimization areas before consulting the corresponding primary guidance.
- [Build performance analysis for speeding up Xcode builds](https://youtu.be/9L1p0McuThM) — SwiftLee Weekly · Issue 295 — Video · Topics: Graphics, Media & Games · Performance · Xcode
  **Published:** `2025-10-28T15:02:32.000Z`
  **NeKI brief:** Shows how to investigate Xcode build performance using the Build Navigator, timing summaries, compiler flags, script phases, and clean-versus-incremental comparisons. It also covers slow SwiftUI expressions and tracking improvements across a team.
- [Build, run, debug, and test your Swift apps in Zed](https://luxmentis.org/blog/ios-and-mac-apps-in-zed) — iOS Dev Weekly · Issue 731 — Article · Topics: Objective-C & Cocoa · Performance · Product Design
  **Published:** `17th October 2025`
  **NeKI brief:** Presents build, run, debug, and test your swift apps in zed for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Foundation Models profiling with Xcode Instruments](https://artemnovichkov.com/blog/foundation-models-profiling-with-xcode-instruments) — iOS Dev Weekly · Issue 731 — Article · Topics: Foundation & Data Formats · Performance · Xcode
  **Published:** `17th October 2025`
  **NeKI brief:** Artem shows how to profile and optimize Foundation Models performance using Xcode Instruments, tracking response time, token usage and tool calls to help developers improve performance on real devices.
- [Friends 🤝](https://substack.com/profile/13130783-david-grigoryan) — Those Who Swift · Issue 236 — Article · Topics: Performance · Swift
  **Published:** `2025-10-15`
  **NeKI brief:** Reviews Friends 🤝. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Swift Profile Recorder: A Performance Profiler Requiring No System Privileges](https://l.fatbobman.com/w0106-06) — Fatbobman’s Swift Weekly · Issue 106 — Article · Topics: Performance · Swift
  **Published:** `2025-10-13T12:03:32.126Z`
  **NeKI brief:** Provides Apple’s Swift Profile Recorder package for recording profiling data from Swift programs. Follow it when instrumenting performance investigations and comparing programmatic trace capture with interactive Instruments sessions.
- [Introducing Swift Profile Recorder: Identifying Performance Bottlenecks in Production](https://www.swift.org/blog/swift-profile-recorder) — Fatbobman’s Swift Weekly · Issue 106 — Article · Topics: Cross-Platform & Web · Performance · Swift
  **Published:** `2025-10-13T12:03:32.126Z`
  **NeKI brief:** Introduces Swift Profile Recorder for capturing runtime profiling data from Swift applications. Useful for collecting reproducible performance evidence in environments where full Instruments sessions are impractical.
- [Run your entire CI/CD pipeline in AWS](https://aws.amazon.com/blogs/aws/announcing-amazon-ec2-m4-and-m4-pro-mac-instances) — iOS CI Newsletter · Issue 78 — Article · Topics: CI/CD & Automation · Performance · Testing
  **Published:** `2025-10-13T00:00:00.000Z`
  **NeKI brief:** Examines Run your entire CI/CD pipeline in AWS in the context of CI/CD & Automation and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Foundation Models Profiling with Xcode Instruments](https://l.fatbobman.com/w0105-05) — Fatbobman’s Swift Weekly · Issue 105 — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **Published:** `2025-10-06T12:03:37.161Z`
  **NeKI brief:** Shows how to profile and optimize Foundation Models performance with Xcode Instruments. Follow it when measuring model latency, resource use, and bottlenecks instead of tuning an on-device AI feature from subjective responsiveness alone.
- [TranscriptDebugMenu](https://github.com/artemnovichkov/TranscriptDebugMenu) — Fatbobman’s Swift Weekly · Issue 105 — Source repository · Topics: AI Development · Foundation & Data Formats · Performance
  **Published:** `2025-10-06T12:03:37.161Z`
  **NeKI brief:** TranscriptDebugMenu is a debug surface for inspecting Foundation Models conversations and related app state. Use it alongside Xcode Instruments when testing session prewarming, tool calls, and model-output performance in development builds.
- [Claude Code Monitor](https://www.aura-technologies.co/products/claude-code-monitor) — iOS Dev Tools · iOS Dev Tools: React-native-enriched, Darling, Aidoku — Article · Topics: Performance · Security & Privacy
  **Published:** `2025-10-02T19:15:22.078Z`
  **NeKI brief:** Claude Code Monitor is presented as a utility for observing Claude Code activity and usage. Use it as a discovery lead for agent observability, verifying supported versions, permissions, telemetry, and privacy before connecting it to development accounts.
- [Run your entire CI/CD pipeline in AWS](https://aws.amazon.com/ec2/instance-types/mac) — iOS CI Newsletter · Issue 76 — Article · Topics: CI/CD & Automation · Performance · Testing
  **Published:** `2025-10-01T00:00:00.000Z`
  **NeKI brief:** Examines Run your entire CI/CD pipeline in AWS in the context of CI/CD & Automation and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [The TCA Playbook: Debugging Large Reducers Without Losing Your Mind](https://medium.com/@wesleymatlock/the-tca-playbook-debugging-large-reducers-without-losing-your-mind-e8813c9c6eda) — Those Who Swift · Issue 233 — Article · Topics: Composable Architecture · Developer Tools · Performance
  **Published:** `2025-09-24`
  **NeKI brief:** Examines The TCA Playbook: Debugging Large Reducers Without Losing Your Mind, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [We Need to Talk About Observation](https://jaredsinclair.com/2025/09/10/observation.html) — Those Who Swift · Issue 232 — Article · Topics: Cross-Platform & Web · Developer Career & Practice · Observation & State Management
  **Published:** `2025-09-17`
  **NeKI brief:** Explains We Need to Talk About Observation, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [QuickRecorder](https://github.com/lihaoyun6/QuickRecorder) — iOS Dev Tools · iOS Dev Tools: IQListKit, Radar, HapticPlayer — Source repository · Topics: Developer Tools · Performance
  **Published:** `2025-09-04T15:31:16.101Z`
  **NeKI brief:** QuickRecorder is a lightweight macOS recorder built around ScreenCaptureKit, covering screen capture and related recording controls. Useful for examining a native capture workflow when producing reproducible demos or test evidence.
- [SBSObservation: A Swift Observation Framework Compatible with iOS 12](https://l.fatbobman.com/w0100-08) — Fatbobman’s Swift Weekly · Issue 100 — Article · Topics: Observation & State Management · Performance · Swift
  **Published:** `2025-09-01T12:03:36.183Z`
  **NeKI brief:** Provides a small Swift-macro observation framework for UIKit applications that manages observation lifetimes automatically. Follow it when comparing macro-based observation with manual notification cleanup in projects supporting older iOS versions.
- [Inspect & Optimize Image Decoding Timing in iOS](https://juniperphoton.substack.com/p/inspect-and-optimize-image-decoding) — Those Who Swift · Issue 228 — Article · Topics: Graphics, Media & Games · Performance
  **Published:** `2025-08-20`
  **NeKI brief:** Measures image-decoding timing in iOS. Useful for locating decoding work on the critical path and deciding whether image format, sizing, caching, or scheduling changes will improve responsiveness.
- [Valkey](https://github.com/valkey-io/valkey) — Fatbobman’s Swift Weekly · Issue 97 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-08-11T12:04:06.619Z`
  **NeKI brief:** Valkey is a BSD-licensed, Redis-compatible high-performance key-value store forked from Redis 7.2.4. Use it when server-side caching or queues need Redis protocol compatibility without the later Redis licensing model.
- [valkey-swift](https://github.com/valkey-io/valkey-swift) — Fatbobman’s Swift Weekly · Issue 97 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-08-11T12:04:06.619Z`
  **NeKI brief:** valkey-swift is the official Swift-concurrency client for Valkey. Use it when a server-side Swift service needs asynchronous commands against a Redis-compatible store with library-managed connection and protocol handling.
- [What Is a Mobile Platform Engineer](https://mobilesystemdesign.substack.com/p/what-is-a-mobile-platform-engineer) — Those Who Swift · Issue 225 — Article · Topics: Architecture · CI/CD & Automation · Performance
  **Published:** `2025-08-07`
  **NeKI brief:** Examines What Is a Mobile Platform Engineer, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [gpt-oss by OpenAI](https://github.com/openai/gpt-oss) — Those Who Swift · Issue 226 — Source repository · Topics: AI Development · Developer Tools · Performance
  **Published:** `2025-08-06`
  **NeKI brief:** Publishes OpenAI’s open-weight GPT models and related artifacts. Useful for inspecting model distribution and runtime integration details while keeping deployment, hardware, and licensing assumptions explicit.
- [memory monitoring tool](https://github.com/egzonpllana/MemoryProfiler) — Fatbobman’s Swift Weekly · Issue 96 — Source repository · Topics: Developer Tools · Performance
  **Published:** `2025-08-04T12:03:39.737Z`
  **NeKI brief:** MemoryProfiler helps surface abnormal memory growth during iOS navigation and interaction. Use it to reproduce a suspected leak or retained graph before escalating to Instruments, rather than relying only on one-time memory snapshots.
- [Horoscope](https://github.com/artemnovichkov/horoscope) — iOS Dev Tools · iOS Dev Tools: FreeTypeFramework, IGListKit, Horoscope — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **Published:** `2025-07-31T18:12:59.226Z`
  **NeKI brief:** Horoscope generates developer-oriented output with Apple's Foundation Models, making it a compact example of on-device model integration. Useful for inspecting prompt-to-result plumbing and the availability assumptions of current Apple AI APIs.
- [Grok 4 & Grok 4 Heavy Launch](https://x.ai/news/grok-4) — Those Who Swift · Issue 223 — Article · Topics: AI Development · Performance
  **Published:** `2025-07-16`
  **NeKI brief:** Announces Grok 4 and Grok 4 Heavy. Useful for model-release context and capability comparison, with production suitability requiring independent evaluation.
- [FluidAudio](https://github.com/FluidInference/FluidAudio) — iOS Dev Tools · iOS Dev Tools: FluidAudio, PlayCover, FlashSpace — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **Published:** `2025-07-10T20:12:55.159Z`
  **NeKI brief:** FluidAudio provides Swift audio and speech-processing components. Follow its source for concrete local inference or signal-processing workflows, while checking model requirements, performance characteristics, and supported Apple platforms.
- [Understanding and Improving SwiftUI Performance](https://medium.com/airbnb-engineering/understanding-and-improving-swiftui-performance-37b77ac61896) — SwiftLee Weekly · Issue 278 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-07-01T14:14:53.000Z`
  **NeKI brief:** Explains Understanding and Improving SwiftUI Performance, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [🚀 Speed up your launch times with this Open Source tool](https://blog.sentry.io/open-source-tool-speed-up-ios-app-launch) — iOS CI Newsletter · Issue 71 — Article · Topics: Performance
  **Published:** `2025-06-30T00:00:00.000Z`
  **NeKI brief:** Examines Speed up your launch times with this Open Source tool in the context of Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Sentry announced that they were acquiring Emerge Tools](https://blog.sentry.io/emerge-tools-is-now-a-part-of-sentry) — iOS CI Newsletter · Issue 71 — Article · Topics: Performance
  **Published:** `2025-06-30T00:00:00.000Z`
  **NeKI brief:** Summarises Sentry announced that they were acquiring Emerge Tools for Performance. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Rewriting a 12 Year Old Objective-C iOS App with Claude Code](https://twocentstudios.com/2025/06/22/vinylogue-swift-rewrite) — Those Who Swift · Issue 220 — Article · Topics: Objective-C & Cocoa · Performance · Swift
  **Published:** `2025-06-25`
  **NeKI brief:** Examines Rewriting a 12 Year Old Objective-C iOS App with Claude Code, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Swift at Apple: Migrating the Password Monitoring Service from Java](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java) — Those Who Swift · Issue 217 — Article · Topics: Performance · Security & Privacy · Swift
  **Published:** `2025-06-18`
  **NeKI brief:** Describes Apple's migration of a password-monitoring service from Java to Swift, including server-side concurrency and operational considerations. Useful as a production case study for Swift beyond client applications.
- [MMKV](https://github.com/Tencent/MMKV) — iOS Dev Tools · iOS Dev Tools: WinWinLinks, MMKV, Harmonize — Source repository · Topics: Cross-Platform & Web · Developer Tools · Performance
  **Published:** `2025-05-08T14:22:48.081Z`
  **NeKI brief:** MMKV provides fast key-value persistence backed by memory-mapped files. Follow its source for concrete serialization, synchronization, and storage behavior, then evaluate durability and cross-platform trade-offs before using it for application state.
- [How to profile a SwiftUI app's performance?](https://www.youtube.com/watch?v=Dyh-ymg-qAo) — Those Who Swift · Issue 212 — Video · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-04-30`
  **NeKI brief:** Profiles a SwiftUI app with Instruments to locate unexpected body reevaluations and slow code. The walkthrough covers collecting a representative trace, interpreting redraw behavior, and distinguishing measured bottlenecks from assumptions.
- [Why Your SwiftUI App Is Slower Than You Think](https://medium.com/@wesleymatlock/why-your-swiftui-app-is-slower-than-you-think-c3e9bb46174b) — Those Who Swift · Issue 211 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-04-24`
  **NeKI brief:** Examines SwiftUI rendering and scrolling costs behind Why Your SwiftUI App Is Slower Than You Think. Use it to identify identity, layout, and update-frequency risks before measuring regressions with Instruments on representative devices.
- [Using Instruments to profile a SwiftUI app](https://www.donnywals.com/using-instruments-to-profile-a-swiftui-app?ref=createwithswift.com) — Create with Swift · Issue 57 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-04-18T15:00:48.000Z`
  **NeKI brief:** Profiles a SwiftUI app with Instruments to connect view updates and runtime cost to measured workloads. Useful for replacing assumptions about rendering performance with trace evidence.
- [or else](https://blog.gitbutler.com/why-is-git-autocorrect-too-fast-for-formula-one-drivers) — iOS Dev Weekly · Issue 705 — Tutorial · Topics: Developer Tools · Performance
  **Published:** `28th March 2025`
  **NeKI brief:** I know I say this every time I link to information about Instruments, but it’s an underused app because it can be seen as hard to get to grips with. So I was delighted to see Apple publish this new 90-minute tutorial. From the content of the two currently…
- [Tracking Down Memory Leaks with Instruments](https://www.youtube.com/watch?v=j8y-LtRV4hM) — Those Who Swift · Issue 207 — Video · Topics: Graphics, Media & Games · Performance · Xcode
  **Published:** `2025-03-28`
  **NeKI brief:** Reproduces an older-iPad crash, enables Malloc Stack Logging, and uses Instruments' Leaks template to trace per-stroke Metal texture allocation. Reusing the texture resolves the memory growth and provides a concrete profiling workflow.
- [The Composable Architecture: How Architectural Design Decisions Influence Performance](https://www.swiftyplace.com/blog/the-composable-architecture-performance) — SwiftUI Weekly · SwiftUI Weekly - Issue #211 — Article · Topics: Architecture · Objective-C & Cocoa · Performance
  **Published:** `2025-03-25T13:30:35.672Z`
  **NeKI brief:** Examines performance implications of The Composable Architecture in SwiftUI, including reducer and view update costs. Useful for measuring architectural overhead in realistic workloads rather than assuming framework use is free or prohibitive.
- [Pull Request](https://github.com/swiftlang/swift/pull/79872) — Fatbobman’s Swift Weekly · Issue 75 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `2025-03-17T12:03:33.484Z`
  **NeKI brief:** Documents a Swift compiler use-after-free issue triggered under -Osize optimization. Use it as a regression and diagnosis reference when release-only crashes suggest optimizer behavior, rather than assuming source-level lifetime safety proves correctness.
- [Key Considerations Before Using SwiftData](https://fatbobman.com/en/posts/key-considerations-before-using-swiftdata?ref=createwithswift.com) — Create with Swift · Issue 52 — Article · Topics: Concurrency · Swift · SwiftData
  **Published:** `2025-03-14T17:00:20.000Z`
  **NeKI brief:** Evaluates SwiftData's practical limits before adoption. Use it when deciding whether its model, migration, query, or synchronization behavior fits a production persistence requirement.
- [SwiftUI Performance - How to use UIKit](https://swiftwithmajid.com/2025/03/04/swiftui-performance-how-to-use-uikit?ref=createwithswift.com) — Create with Swift · Issue 52 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-03-14T17:00:20.000Z`
  **NeKI brief:** Explains selectively replacing expensive SwiftUI portions with UIKit when profiling identifies a real rendering bottleneck. Useful as a measured interoperability fallback rather than a default architectural preference.
- [Gist](https://gist.github.com/fatbobman/d47e7d11df5ce5d3c42f032e27457eed) — Fatbobman’s Swift Weekly · Issue 74 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `2025-03-10T12:03:47.395Z`
  **NeKI brief:** Collects the article's related source snippets in one Gist for easier comparison and reuse. Use it as a companion code reference, while reading the surrounding analysis for lifecycle and concurrency rationale.
- [Designing a custom lazy list in SwiftUI with better performance](https://nilcoalescing.com/blog/CustomLazyListInSwiftUI?ref=createwithswift.com) — Create with Swift · Issue 51 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-03-07T16:16:53.000Z`
  **NeKI brief:** Constructs a custom lazy list to control virtualization and layout beyond List's built-in behavior. Useful when custom scrolling visuals or cell composition require more control than standard list styles provide.
- [Master Mobile Monitoring SwiftUI Apps](https://www.datadoghq.com/resources/mobile-monitoring-best-practices-b) — SwiftLee Weekly · Issue 259 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-02-18T15:10:59.000Z`
  **NeKI brief:** Presents Master Mobile Monitoring SwiftUI Apps, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [ZIP Foundation](https://github.com/weichsel/ZIPFoundation) — iOS Dev Tools · iOS Dev Tools: Diagnostics, ZIP Foundation, WebKit — Source repository · Topics: Developer Tools · Foundation & Data Formats · Objective-C & Cocoa
  **Published:** `2025-02-06T17:32:00.627Z`
  **NeKI brief:** Provides the public source repository for ZIP Foundation. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [The Next Chapter in Swift Build Technologies](https://www.swift.org/blog/the-next-chapter-in-swift-build-technologies) — Those Who Swift · Issue 200 — Article · Topics: Performance · Swift
  **Published:** `2025-02-05`
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [Build High-Performance Chat Experiences Without the Hassle 🛠️](https://getstream.io/tutorials/ios-chat) — iOS CI Newsletter · Issue 58 — Tutorial · Topics: AI Development · Performance
  **Published:** `2024-12-29T00:00:00.000Z`
  **NeKI brief:** Walks through integrating Stream's chat SDK into an iOS app, including message UI and networking. Useful as an implementation reference when evaluating managed real-time messaging.
- [Our Releases](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?layout=profile&ref=createwithswift.com) — Create with Swift · Issue 42 — Article · Topics: Performance · Swift
  **Published:** `2024-12-27T16:00:38.000Z`
  **NeKI brief:** Our team of creatives has also released 5 projects this year that we’re incredibly proud of. Some to guide, some to explore and some just for fun. If you missed any of them, they’re available for download:
- [Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform) — iOS Dev Tools · iOS Dev Tools: Compose Multiplatform, CoreStore, SourceKitten — Source repository · Topics: Cross-Platform & Web · Developer Tools · Performance
  **Published:** `2024-12-05T17:49:51.669Z`
  **NeKI brief:** Compose Multiplatform shares UI code across Apple and other supported platforms. Follow its repository for concrete composition, rendering, and platform-bridge patterns, while verifying current iOS support and interoperability trade-offs.
- [Swift Package Index source code](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server) — iOS Dev Weekly · Issue 687 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `15th November 2024`
  **NeKI brief:** Examines open-source, focusing on georgios recommends the point-free swift-snapshot-testing which we also use to test the rendered html output from the…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Gravatar iOS SDK](https://github.com/Automattic/Gravatar-SDK-iOS) — iOS Dev Tools · iOS Dev Tools: Gravatar iOS SDK, GRDB, NetShears — Source repository · Topics: Developer Tools · Performance
  **Published:** `2024-11-14T14:46:00.891Z`
  **NeKI brief:** Gravatar iOS SDK provides Apple-platform integration for resolving and displaying Gravatar identities. Follow its repository for concrete networking, caching, and image-rendering choices, and verify its current package compatibility.
- [📈 GitHub Actions metrics now available](https://github.blog/changelog/2024-10-31-actions-performance-metrics-in-public-preview) — iOS CI Newsletter · Issue 54 — Article · Topics: Developer Tools · Performance
  **Published:** `2024-11-03T00:00:00.000Z`
  **NeKI brief:** Examines GitHub Actions metrics now available in the context of Developer Tools and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift-CowBox](https://github.com/Swift-CowBox/Swift-CowBox) — Fatbobman’s Swift Weekly · Issue 54 — Source repository · Topics: Developer Tools · Macros & Metaprogramming · Swift
  **Published:** `2024-10-21T12:03:34.069Z`
  **NeKI brief:** Swift-CowBox uses macros and copy-on-write wrappers to provide value-like behavior for reference-backed storage. Follow it when performance-sensitive models need controlled mutation semantics without duplicating large buffers.
- [Suborbital](https://suborbital.io/) — iOS Dev Tools · iOS Dev Tools: UItesting.tools, XcodeSelectiveTesting, Suborbital — Article · Topics: Performance
  **Published:** `2024-09-19T13:14:54.513Z`
  **NeKI brief:** Suborbital provides developer tooling or infrastructure for deploying software. Follow its documentation for concrete build and deployment workflows, while checking supported runtimes and operational boundaries.
- [💨 How a single Xcode setting can speed up your builds](https://pfandrade.me/blog/swift-build-times-and-module-verification) — iOS CI Newsletter · Issue 50 — Article · Topics: Performance · Swift · Xcode
  **Published:** `2024-09-08T00:00:00.000Z`
  **NeKI brief:** Presents swift build times and module verification for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [📦 Define ownership of Swift Package Manager dependencies](https://alejandromp.com/blog/swift-package-manager-dependency-owners) — iOS CI Newsletter · Issue 49 — Article · Topics: Dependency Injection · Swift · Swift Package Manager
  **Published:** `2024-08-25T00:00:00.000Z`
  **NeKI brief:** Examines Define ownership of Swift Package Manager dependencies in the context of Dependency Injection and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Harnessing Mobile-Led Growth: The Case for Mobile App Performance](https://www.instabug.com/blog/harnessing-mobile-led-growth-the-case-for-mobile-app-performance) — iOS Dev Weekly · Issue 674 — Article · Topics: Performance · Product Design
  **Published:** `16th August 2024`
  **NeKI brief:** Presents harnessing mobile-led growth: the case for mobile app performance for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [latest update 2.0](https://touchlab.co/xcode-kotlin-2-0) — iOS Dev Tools · iOS Dev Tools: AnimationPlanner, Xcode-Kotlin, React-native-vision-camera — Article · Topics: Performance · Testing · Xcode
  **Published:** `2024-08-01T16:50:45.265Z`
  **NeKI brief:** Touchlab’s Xcode-Kotlin update describes integration changes for Kotlin development in Xcode. Follow it for concrete build and editor workflow details, while verifying toolchain compatibility independently.
- [Software Engineer, iOS @ amo](https://amo.co/jobs?ashby_jid=eea9ddcc-19e8-4faa-ab03-f0d7b544c2e9) — iOS Dev Weekly · Issue 671 — Article · Topics: Architecture · Performance
  **Published:** `26th July 2024`
  **NeKI brief:** Examines Jobs. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [List or LazyVStack: Choosing the Right Lazy Container in SwiftUI](https://fatbobman.com/en/posts/list-or-lazyvstack?ref=createwithswift.com) — Create with Swift · Issue 22 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2024-07-19T16:00:03.000Z`
  **NeKI brief:** List and LazyVStack both defer row creation, but differ in recycling, platform behavior, system affordances, and measurement costs. The comparison gives a practical choice matrix instead of assuming one lazy container is universally faster.
- [Usage](https://usage.pro/) — iOS Dev Tools · iOS Dev Tools: SemanticDiff, Usage, Astro — Article · Topics: Performance
  **Published:** `2024-07-18T14:40:09.750Z`
  **NeKI brief:** Usage is a macOS usage-monitoring utility. Follow it for concrete resource, application, or activity tracking behavior, while checking data collection, polling cost, and privacy boundaries.
- [List or LazyVStack: Choosing the Right Lazy Container in SwiftUI](https://itnext.io/list-or-lazyvstack-choosing-the-right-lazy-container-in-swiftui-27f5b8272dae) — SwiftUI Weekly · SwiftUI Weekly - Issue #194 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2024-07-15T12:03:07.308Z`
  **NeKI brief:** Compares List and LazyVStack across styling, virtualization, and behavior. Useful for selecting a scrolling container based on interaction requirements rather than default convenience.
- [Kenji Wada](https://blog.ch3cooh.jp/profile) — Fatbobman’s Swift Weekly · Issue 39 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2024-07-08T12:00:38.197Z`
  **NeKI brief:** Provides contextual background on Kenji Wada, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [Hummingbird](https://github.com/hummingbird-project/hummingbird) — Fatbobman’s Swift Weekly · Issue 38 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `2024-07-01T12:02:31.531Z`
  **NeKI brief:** Hummingbird is a modular server framework built on SwiftNIO, offering routing, request handling, and optional server components. Use it when a Swift backend needs a smaller, composable alternative to a more opinionated web framework.
- [GeometryReader: Blessing or Curse?](https://fatbobman.com/en/posts/geometryreader-blessing-or-curse?ref=createwithswift.com) — Create with Swift · Issue 19 — Article · Topics: Swift · SwiftUI
  **Published:** `2024-06-29T15:00:59.000Z`
  **NeKI brief:** GeometryReader expands to its proposal and reports container coordinates, which can create feedback loops or surprising flexible layouts. This analysis is a practical diagnostic for deciding when preference keys or custom Layout are safer.
- [The Fallacy of “Full-Stack” Observability Tools](https://www.instabug.com/blog/the-fallacy-of-full-stack-observability-tools) — iOS Dev Weekly · Issue 665 — Article · Topics: Performance
  **Published:** `14th June 2024`
  **NeKI brief:** Discover why mobile teams cannot achieve full-stack observability with a single, all-in-one solution and what they actually need to achieve true observability over their mobile apps and reliably deliver optimal performance. Learn more in this blog post.
- [Debugging Animations](https://talk.objc.io/episodes/S01E405-debugging-animations?issue=031) — Fatbobman’s Swift Weekly · Issue 32 — Article · Topics: Developer Tools · Performance · Swift
  **Published:** `2024-05-20T12:02:52.341Z`
  **NeKI brief:** This objc.io episode demonstrates debugging SwiftUI animations through focused experiments and visual inspection. Follow it when diagnosing transaction or interpolation surprises, adapting the techniques to current SDK behavior.
- [How to decide between a Set and Array in Swift?](https://www.donnywals.com/how-to-decide-between-a-set-and-array-in-swift?ref=createwithswift.com) — Create with Swift · Issue 13 — Article · Topics: Performance · Swift
  **Published:** `2024-05-17T15:00:52.000Z`
  **NeKI brief:** Array preserves order and duplicates while Set optimizes membership and uniqueness; choosing between them makes data invariants explicit instead of relying on incidental lookup behavior.
- [Boost performance with the Accelerate framework](https://getstream.io/blog/accelerate-framework) — iOS Dev Weekly · Issue 661 — Article · Topics: Concurrency · Performance
  **Published:** `17th May 2024`
  **NeKI brief:** Presents boost performance with the accelerate framework for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [AppDab](https://appdab.app/) — iOS Dev Tools · iOS Dev Tools: AppDab, MessageKit, Stats — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **Published:** `2024-05-16T13:45:55.601Z`
  **NeKI brief:** AppDab is a native App Store Connect client for shipping beta builds, updating screenshots, and submitting apps for review. Its page is a concrete lead for automating recurring distribution tasks outside the web dashboard.
- [How to avoid using AnyView in SwiftUI](https://tanaschita.com/swiftui-how-to-avoid-using-anyview?ref=createwithswift.com) — Create with Swift · Issue 7 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2024-04-05T15:00:37.000Z`
  **NeKI brief:** Shows alternatives to AnyView through generics, builders, and conditional composition. Useful for preserving static view types and avoiding type erasure where it would obscure layout or performance.
- [new Benchmarks Swift Package](https://github.com/ordo-one/package-benchmark) — iOS CI Newsletter · Issue 38 — Source repository · Topics: Performance · Swift · Swift Package Manager
  **Published:** `2024-03-24T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for new Benchmarks Swift Package, relevant to Performance and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Complementing Unit Tests with Performance Checks](https://www.swift.org/blog/benchmarks) — iOS Dev Weekly · Issue 653 — Article · Topics: Performance · Swift · Testing
  **Published:** `22nd March 2024`
  **NeKI brief:** Presents complementing unit tests with performance checks for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Adopt a User-Centric Process and Elevate Your App](https://www.instabug.com/blog/winter-2024-product-updates) — iOS Dev Weekly · Issue 649 — Article · Topics: Performance
  **Published:** `23rd February 2024`
  **NeKI brief:** Examines Winter 2024 Updates: Adopt a User-Centric Process to Elevate Your App | Luciq. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [to read the full release notes](https://github.com/actions/upload-artifact/blob/main/README.md) — iOS CI Newsletter · Issue 31 — Source repository · Topics: Developer Tools · Performance
  **Published:** `2023-12-17T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for to read the full release notes, relevant to Developer Tools and Performance. Inspect its implementation, open issues, and release state before adopting the approach.
- [Mobile Developer at Match Profiler](https://www.buscojobs.pt/mobile-developer-m-f-remote-ID-16716072) — iOS Dev Tools · 🔨 Codye, DisplayBuddy, Backup Status — Article · Topics: Performance
  **Published:** `2023-12-07T16:16:37.261Z`
  **NeKI brief:** This Buscojobs listing advertises a remote mobile-developer role. Use it as a time-sensitive hiring lead, verifying employer identity, location, contract terms, technology expectations, and application status directly with the recruiting organization.
- [Alternative to Spacer](https://david.y4ng.fr/the-alternative-to-swiftui-spacer?ref=ioscodereview.com) — iOS Code Review · Issue 60 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2023-11-23T12:38:53.000Z`
  **NeKI brief:** Examines Alternative to Spacer in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [report](https://www.macrumors.com/2023/11/07/apple-engineers-ios-18-bug-fix-focus) — Fatbobman’s Swift Weekly · Issue 6 — Article · Topics: Performance
  **Published:** `2023-11-13T22:20:44.462Z`
  **NeKI brief:** Reports on Apple's effort to focus iOS 18 development on bug fixes and performance. Use it as historical release context when interpreting stability work, while relying on official release notes and current SDK behavior for decisions.
- [Maintaining Seamless Compatibility with Apple and LLVM Compiler Technology](https://www.guardsquare.com/blog/maintaining-seamless-compatibility-with-apple-llvm-compiler-technology) — Fatbobman’s Swift Weekly · Issue 6 — Article · Topics: Performance · Systems Programming
  **Published:** `2023-11-13T22:20:44.462Z`
  **NeKI brief:** Discusses maintaining compatibility with Apple's LLVM-based compiler technology across toolchain changes. Follow it when assessing compiler-sensitive build or protection tooling and planning validation across Xcode, SDK, and optimization updates.
- [Swift Algorithms - split an array into chunks, and more](https://www.swift.org/blog/swift-algorithms?ref=ioscodereview.com) — iOS Code Review · Issue 59 — Article · Topics: Performance · Swift · Testing
  **Published:** `2023-11-09T13:26:49.000Z`
  **NeKI brief:** Examines Swift Algorithms - split an array into chunks, and more in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [A Comprehensive Guide to App Accessibility](https://getstream.io/blog/app-accessibility-guide) — Fatbobman’s Swift Weekly · Issue 4 — Article · Topics: Accessibility · Graphics, Media & Games · Performance
  **Published:** `2023-10-30T15:20:20.330Z`
  **NeKI brief:** Presents an app accessibility guide spanning semantic labeling, contrast, and assistive-technology interaction. Use it as a broad review checklist before drilling into platform-specific VoiceOver or Dynamic Type fixes.
- [Introduction to Shaders in SwiftUI: Wave Effect](https://cindori.com/developer/swiftui-shaders-wave) — Fatbobman’s Swift Weekly · Issue 4 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2023-10-30T15:20:20.330Z`
  **NeKI brief:** Builds a wave effect with SwiftUI shaders, showing how parameters flow from view state into a Metal function. Follow it when implementing GPU visuals while keeping animation inputs testable and bounded.
- [Deep Understanding of Observation - Principles, Back Porting, and Performance](https://onevcat.com/2023/08/observation-framework) — Fatbobman’s Swift Weekly · Issue 2 — Article · Topics: Core Data · Performance · Persistence & Synchronisation
  **Published:** `2023-10-16T22:30:04.937Z`
  **NeKI brief:** Explains Observation's principles, back-porting approaches, and performance implications. Follow it when migrating from older observation mechanisms and deciding where registrar-driven tracking improves update precision without obscuring model ownership.
- [ObservationBP](https://github.com/onevcat/ObservationBP) — Fatbobman’s Swift Weekly · Issue 2 — Source repository · Topics: Developer Tools · Performance
  **Published:** `2023-10-16T22:30:04.937Z`
  **NeKI brief:** ObservationBP back-ports Swift's Observation model for projects with an older deployment baseline. Use it to examine compatibility trade-offs and implementation differences before choosing a back-port over native Observation or another state-management approach.
- [Sensei](https://cindori.com/sensei) — iOS Dev Tools · Introducing Codeshare, Sensei, ProfileMe — Article · Topics: Performance
  **Published:** `2023-09-28T13:10:04.363Z`
  **NeKI brief:** Sensei provides a customizable macOS material-blur view that goes beyond NSVisualEffectView's public configuration surface. Use it when a desktop UI needs controlled materials, while isolating the visual dependency from core application logic.
- [ProfileMe](https://www.profileme.dev/) — iOS Dev Tools · Introducing Codeshare, Sensei, ProfileMe — Article · Topics: Developer Tools · Performance
  **Published:** `2023-09-28T13:10:04.363Z`
  **NeKI brief:** ProfileMe provides a profile or developer-presence page workflow. Follow it for concrete identity and portfolio presentation behavior, while distinguishing promotional context from technical resources.
- [⚡️ ETTrace: Faster performance debugging](https://swiftrocks.com/faster-performance-debugging-with-ettrace) — iOS CI Newsletter · Issue 24 — Article · Topics: Developer Tools · Performance · Swift
  **Published:** `2023-09-10T00:00:00.000Z`
  **NeKI brief:** Examines ETTrace: Faster performance debugging in the context of Developer Tools and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📱 An insight into ETTrace’s Cocoapods to SPM migration](https://www.emergetools.com/blog/posts/moving-from-cocoapods-to-swift-package-manager) — iOS CI Newsletter · Issue 19 — Article · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **Published:** `2023-07-02T00:00:00.000Z`
  **NeKI brief:** Examines An insight into ETTrace’s Cocoapods to SPM migration in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [ETTrace](https://github.com/EmergeTools/ETTrace) — iOS CI Newsletter · Issue 19 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **Published:** `2023-07-02T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for ETTrace, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [👀 Uploading link maps to Emerge](https://www.roger.ml/p/emerge-linkmaps) — iOS CI Newsletter · Issue 18 — Article · Topics: Maps & Location · Performance
  **Published:** `2023-06-18T00:00:00.000Z`
  **NeKI brief:** Examines Uploading link maps to Emerge in the context of Maps & Location and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Structural identity in SwiftUI](https://swiftwithmajid.com/2021/12/09/structural-identity-in-swiftui?ref=ioscodereview.com) — iOS Code Review · Issue 50 — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **Published:** `2023-06-09T10:49:04.000Z`
  **NeKI brief:** Explains structural identity and why conditional branches can create or destroy view state. Stable structure and explicit IDs help preserve local state, but IDs should represent domain identity rather than arbitrary indexes.
- [Parallax header effect in SwiftUI using CoordinateSpace](https://arturgruchala.com/parallax-header-effect-in-swiftui-using-coordinatespace) — iOS Dev Weekly · Issue 609 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `12th May 2023`
  **NeKI brief:** Explores Parallax header effect in SwiftUI using CoordinateSpace, focusing on they may not be as popular today as they were,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [🔍 ETTrace: A new tool to profile iOS apps](https://www.emergetools.com/blog/posts/ettrace-reliable-ios-profiling-with-flamecharts) — iOS CI Newsletter · Issue 15 — Article · Topics: Objective-C & Cocoa · Performance · Swift
  **Published:** `2023-05-07T00:00:00.000Z`
  **NeKI brief:** Examines ETTrace: A new tool to profile iOS apps in the context of Objective-C & Cocoa and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Wonderous: Build Wonders with Flutter](https://flutter.gskinner.com/wonderous) — iOS Dev Weekly · Issue 598 — Article · Topics: Accessibility · App Distribution & Store Operations · Cross-Platform & Web
  **Published:** `24th February 2023`
  **NeKI brief:** Explores Wonderous: Build Wonders with Flutter, focusing on wonderous is an open-source ios app built with flutter. it. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Flutter](https://flutter.dev/multi-platform/mobile) — iOS Dev Weekly · Issue 598 — Article · Topics: Accessibility · App Distribution & Store Operations · Cross-Platform & Web
  **Published:** `24th February 2023`
  **NeKI brief:** Explores Flutter, focusing on wonderous is an open-source ios app built with flutter. it features award-winning ux design and best practices for performance and accessibility. see. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [30,000 lines of SwiftUI in production later: We love it but you know there was going to be a “but”](https://blog.timing.is/swiftui-production-experience-problems-solutions-performance-tips) — SwiftUI Weekly · SwiftUI Weekly - Issue #129 — Article · Topics: App Distribution & Store Operations · Swift · SwiftUI
  **Published:** `2023-01-30T11:20:24.661Z`
  **NeKI brief:** Reports production SwiftUI performance problems and the remedies used to diagnose them. Useful as a field-tested checklist for investigating rendering cost, navigation behavior, and architectural friction beyond small sample projects.
- [Balance Stability, Performance, and Feature Development with Instabug](https://www.instabug.com/product/app-performance-monitoring) — iOS Dev Weekly · Issue 587 — Article · Topics: Concurrency · Performance
  **Published:** `2nd December 2022`
  **NeKI brief:** Discusses Balance Stability, Performance, and Feature Development with Instabug, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [‎Empower Apps: Behind the Scenes of SwiftUI.](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3BvZGNhc3RzLmFwcGxlLmNvbS91cy9wb2RjYXN0L2lkMTQzNzQzNTM5Mj9pPTEwMDA1ODUzMzUxNDcmdXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiI1MDE2ODcwNy0xOWU2LTQ5ZWMtYTMwZS1kMzQ1ODk4YzkzOTkiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiYmQ5NjczNjUtNWFhMC00YjM5LTk1ZjQtMmEwZWI2ODA1MmEzIiwiaWF0IjoxNjc0MDYyNTU2LjksImlzcyI6Im9yY2hpZCJ9.mFD5gTgP8ji8ehZv_6noqd5XdLWSwtu0pJF0pBQfYas) — SwiftUI Weekly · SwiftUI Weekly - Issue #121 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2022-11-21T12:42:39.000Z`
  **NeKI brief:** Features an Empower Apps episode about the engineering decisions behind a SwiftUI application. Use the production discussion to question architecture, performance, and platform trade-offs rather than treating a showcased implementation as a drop-in recipe.
- [Binary Targets in Swift Package Manager](https://www.avanderlee.com/optimization/binary-targets-swift-package-manager) — iOS CI Newsletter · Issue 3 — Article · Topics: Performance · Swift · Swift Package Manager
  **Published:** `2022-11-20T00:00:00.000Z`
  **NeKI brief:** Examines Binary Targets in Swift Package Manager in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [swift-danger](https://github.com/danger/swift) — iOS CI Newsletter · Issue 3 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2022-11-20T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for swift-danger, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [how pre-building it as a binary can certainly help improve performance](https://github.com/danger/swift/issues/476) — iOS CI Newsletter · Issue 3 — Source repository · Topics: Performance · Swift · Swift Package Manager
  **Published:** `2022-11-20T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for how pre-building it as a binary can certainly help improve performance, relevant to Performance and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [How to regenerate Xcode managed provisioning profiles](https://lapcatsoftware.com/articles/provisioning.html) — iOS CI Newsletter · Issue 2 — Article · Topics: App Distribution & Store Operations · Performance · Xcode
  **Published:** `2022-11-06T00:00:00.000Z`
  **NeKI brief:** Walks through how to regenerate Xcode managed provisioning profiles, with practical context for App Distribution & Store Operations and Performance. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [SwiftUI performance tips – martinmitrevski](https://martinmitrevski.com/2022/04/14/swiftui-performance-tips?ref=ioscodereview.com) — iOS Code Review · Issue 34 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2022-10-20T11:05:16.000Z`
  **NeKI brief:** Examines SwiftUI performance tips – martinmitrevski in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Performance-Profiling Swift on Linux](https://www.raywenderlich.com/31390549-performance-profiling-swift-on-linux-getting-started) — iOS Dev Weekly · Issue 577 — Article · Topics: Performance · Product Design · Swift
  **Published:** `23rd September 2022`
  **NeKI brief:** Explores Performance-Profiling Swift on Linux, focusing on sure, we all know how to start a profiling session. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Exploring SwiftUI Redraw Behavior with Instruments](https://holyswift.app/exploring-swiftui-redraw-behavior-with-instruments) — iOS Dev Weekly · Issue 575 — Tutorial · Topics: Performance · Swift · SwiftUI
  **Published:** `9th September 2022`
  **NeKI brief:** Explores Exploring SwiftUI Redraw Behavior with Instruments, focusing on there are plenty of articles that explain how swiftui calculates. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [plenty](https://rensbr.eu/blog/swiftui-diffing) — iOS Dev Weekly · Issue 575 — Tutorial · Topics: Performance · Swift · SwiftUI
  **Published:** `9th September 2022`
  **NeKI brief:** Explores plenty, focusing on there are plenty of articles that explain how swiftui calculates what and when to redraw its views, but for something a little. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Thread Safety in Swift](https://swiftrocks.com/thread-safety-in-swift?ref=ioscodereview.com) — iOS Code Review · Issue 29 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2022-08-11T10:30:02.000Z`
  **NeKI brief:** Examines Thread Safety in Swift in the context of Concurrency and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [SwiftUI performance tips](https://martinmitrevski.com/2022/04/14/swiftui-performance-tips) — iOS Dev Weekly · Issue 554 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `15th April 2022`
  **NeKI brief:** Examines SwiftUI performance tips – martinmitrevski in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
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
- [Better performance with canvas in SwiftUI](https://swdevnotes.com/swift/2022/better-performance-with-canvas-in-swiftui) — iOS Dev Weekly · Issue 548 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `4th March 2022`
  **NeKI brief:** Explores Better performance with canvas in SwiftUI, focusing on the article discusses enjoyed this article from eric callanan on. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Profiling binary size on iOS using Bloaty](https://asifmohd.github.io/ios/2022/02/03/bloaty-ios-introduction.html) — iOS Dev Weekly · Issue 545 — Article · Topics: Cross-Platform & Web · Developer Tools · Performance
  **Published:** `11th February 2022`
  **NeKI brief:** Examines I’ve been using this tool called Bloaty McBloatface1 to attribute the contribution of each swift module or file to our app’s binary. And it has worked out really well for me, the C. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Structural identity in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3N3aWZ0d2l0aG1hamlkLmNvbS8yMDIxLzEyLzA5L3N0cnVjdHVyYWwtaWRlbnRpdHktaW4tc3dpZnR1aS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiI0NjgyOTBiZS05YzgzLTRkMjEtOGQyMi0wYjZlZDE0MmMyN2IiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiODVjN2Q2MTItZDI1My00M2RjLTliMmYtYTJhMzgzOTM4MmM0IiwiaWF0IjoxNjc0MDYyNjE3LjUzMSwiaXNzIjoib3JjaGlkIn0.sP5fjVe1QaDdit-zNS1fkeM8DS8nqZXsf8qKsv-h1x8) — SwiftUI Weekly · SwiftUI Weekly - Issue #87 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2021-12-20T16:53:23.000Z`
  **NeKI brief:** Explains structural identity and how conditional view composition affects state lifetime and reuse. Useful for diagnosing disappearing state, unexpected transitions, and performance issues caused by changing view structure.
- [The world’s first virtualized M1 CI/CD environment on Bitrise](https://www.bitrise.io/m1-preregister) — iOS Dev Weekly · Issue 538 — Article · Topics: CI/CD & Automation · Performance · Testing
  **Published:** `17th December 2021`
  **NeKI brief:** Explores The world’s first virtualized M1 CI/CD environment on Bitrise, focusing on optimized for speed, stability, and extensibility. the performance of apple. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Monitoring HTTP Traffic with Instruments](https://www.raywenderlich.com/27390649-monitoring-http-traffic-with-instruments) — iOS Dev Weekly · Issue 537 — Article · Topics: Developer Tools · Performance · Security & Privacy
  **Published:** `10th December 2021`
  **NeKI brief:** The tutorial explains how to monitor an iOS application's HTTP traffic with Instruments and use the resulting data during network debugging.
- [Stream Releases v4.0 of its iOS Chat SDK](https://getstream.io/blog/chat-ios-sdk-v4) — iOS Dev Weekly · Issue 533 — Article · Topics: Performance · Testing
  **Published:** `12th November 2021`
  **NeKI brief:** Explains Stream Releases v4.0 of its iOS Chat SDK, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [Swift.org - API Design Guidelines](https://swift.org/documentation/api-design-guidelines?ref=ioscodereview.com) — iOS Code Review · Issue 7 — Article · Topics: Code Quality · Performance · Swift
  **Published:** `2021-09-16T10:10:03.000Z`
  **NeKI brief:** Examines API guidelines, focusing on ash furrow with a great article on the flexibility swift has around naming. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Testing your mobile app internally isn’t enough to ensure its quality](https://instabug.com/product/app-performance-monitoring) — iOS Dev Weekly · Issue 517 — Article · Topics: Graphics, Media & Games · Performance · Testing
  **Published:** `23rd July 2021`
  **NeKI brief:** Explores Testing your mobile app internally isn’t enough to ensure its quality, focusing on whether it’s a crash, slow screen transitions, slow network calls. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Find Your Next iOS Dev Job Through Hired](https://hired.com/join) — iOS Dev Weekly · Issue 497 — Article · Topics: Developer Career & Practice · Performance
  **Published:** `5th March 2021`
  **NeKI brief:** Hired brings job offers to you, so you can stop wasting your time applying. Apply to 6,000+ companies at once on the platform. 🤖
- [Profiling SwiftUI app using Instruments](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3N3aWZ0d2l0aG1hamlkLmNvbS8yMDIxLzAxLzIwL3Byb2ZpbGluZy1zd2lmdHVpLWFwcC11c2luZy1pbnN0cnVtZW50cy8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJmNDMyNzc3Ny02M2Q2LTQ1MDQtOWVkMC1lYTgwYzM4ZmVlZDUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiMjVjODkyZTUtYTM5OC00YWVmLWFkMWEtMzYzZTkzNWE1OGJhIiwiaWF0IjoxNjc0MDYyNjc5LjQ1OSwiaXNzIjoib3JjaGlkIn0.yFE0lXxlheNBniRXd2cVmx609ueoWFP89URqNlmr9lo) — SwiftUI Weekly · SwiftUI Weekly - Issue #43 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2021-01-26T13:13:48.000Z`
  **NeKI brief:** Uses Instruments to profile SwiftUI performance. Use it when a view-update or rendering problem needs measured call stacks and allocation evidence instead of intuition about declarative UI cost.
- [Find Your Next iOS Dev Job Through Vettery](https://www.vettery.com/tech) — iOS Dev Weekly · Issue 489 — Article · Topics: Developer Career & Practice · Performance
  **Published:** `8th January 2021`
  **NeKI brief:** This historical technology-jobs URL now redirects to the recruiting company’s corporate story page. It is useful only for explaining the link’s current destination; it should not be treated as technical reading or a live job listing.
- [Getting Started with Instruments](https://www.raywenderlich.com/16126261-instruments-tutorial-with-swift-getting-started) — iOS Dev Weekly · Issue 489 — Tutorial · Topics: Performance · Swift
  **Published:** `8th January 2021`
  **NeKI brief:** Covers Getting Started with Instruments, focusing on testing, diagnostics, and feedback quality. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Junda Ong wrote about three new Apple tech talks on Instruments](https://samwize.com/2020/12/24/improve-ui-performance-render-hitch) — iOS Dev Weekly · Issue 489 — Tutorial · Topics: Performance
  **Published:** `8th January 2021`
  **NeKI brief:** Explains how to improve UI performance by investigating render hitches and the frame-time work behind visible stutter. Useful for connecting Instruments measurements with concrete SwiftUI or UIKit rendering decisions.
- [Diversity in Swift](https://swift.org/blog/diversity-in-swift) — iOS Dev Weekly · Issue 487 — Article · Topics: Developer Career & Practice · Performance · Swift
  **Published:** `18th December 2020`
  **NeKI brief:** Examines 6 years ago, Swift was announced. In the years since, a thriving community has emerged around a shared passion for building and using the Swift programming language. This community. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Motion](https://github.com/b3ll/Motion) — iOS Dev Weekly · Issue 487 — Source repository · Topics: Developer Tools · Performance
  **Published:** `18th December 2020`
  **NeKI brief:** Examines Motion, focusing on performance-focused animation library from adam bell? that has to be worth checking out. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Decomposed](https://github.com/b3ll/Decomposed) — iOS Dev Weekly · Issue 487 — Source repository · Topics: Developer Tools · Performance
  **Published:** `18th December 2020`
  **NeKI brief:** Examines Decomposed, focusing on performance-focused animation library from adam bell? that has to be worth checking out. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [in terms of performance](https://www.macrumors.com/2020/11/11/m1-macbook-air-first-benchmark) — iOS Dev Weekly · Issue 482 — Article · Topics: Hardware & Devices · Performance
  **Published:** `13th November 2020`
  **NeKI brief:** Examines Apple introduced the first MacBook Air, MacBook Pro, and Mac mini with M1 Apple Silicon chips yesterday, and as of today, the first benchmark of the new chip appears to be showing. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Benchmarking Your App with MetricKit](https://www.andyibanez.com/posts/benchmarking-app-metrickit) — iOS Dev Weekly · Issue 477 — Article · Topics: Performance
  **Published:** `9th October 2020`
  **NeKI brief:** Covers Benchmarking Your App with MetricKit, focusing on testing, diagnostics, and feedback quality. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Building a Collection For SwiftUI - SwiftUI Collection Implementation](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2RlZmFnb3MuZ2l0aHViLmlvL3N3aWZ0dWlfY29sbGVjdGlvbl9wYXJ0Mi8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJkMzQ1YTcxNy0xYzRkLTRjODAtYWJmZi1jZmI4OWI2MGE0YTUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiNThkNTcwYjYtNGVlMy00ZGQ1LThlZDctYWM0YjYyZmNmYzMwIiwiaWF0IjoxNjc0MDYyNzM2Ljg0LCJpc3MiOiJvcmNoaWQifQ.xoNgXlBYcEyTzCoqCVS18e-Ckvahd1vhfiTmTTTT3s0) — SwiftUI Weekly · SwiftUI Weekly - Issue #28 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2020-09-21T17:31:43.000Z`
  **NeKI brief:** Completes the custom SwiftUI collection implementation with layout and data-handling details. Follow it when evaluating bespoke collection components and their trade-offs against built-in lazy containers.
- [Benchmarking Xcode Performance on a large Swift Project](https://maximeremenko.com/benchmarking-xcode-performance-using-swift-imac-macbook-comparison) — iOS Dev Weekly · Issue 474 — Article · Topics: Performance · Swift · Xcode
  **Published:** `18th September 2020`
  **NeKI brief:** Examines Benchmarking Xcode Performance on a large Swift Project, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Learning by experimenting with Playgrounds](https://gist.github.com/jordansinger) — iOS Dev Weekly · Issue 466 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `24th July 2020`
  **NeKI brief:** Examines Learning by experimenting with Playgrounds, focusing on i’ve been thoroughly enjoying jordan singer’s tweets recently, especially his experimentations with swiftui which he has…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [macOS.swift](https://gist.github.com/jordansinger/72a05653dde9d182b4a5e24f9d19a106) — iOS Dev Weekly · Issue 466 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `24th July 2020`
  **NeKI brief:** Examines macOS.swift, focusing on i’ve been thoroughly enjoying jordan singer’s tweets recently, especially his experimentations with swiftui which he has…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Why do mobile-first companies choose Instabug over Crashlytics](https://instabug.com/crashlytics-alternative) — iOS Dev Weekly · Issue 453 — Article · Topics: Performance
  **Published:** `24th April 2020`
  **NeKI brief:** Covers Why do mobile-first companies choose Instabug over Crashlytics, focusing on Swift and Apple-platform engineering practice. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [more information here](http://trycombine.com/posts/announcing-timelane-combine) — iOS Dev Weekly · Issue 445 — Article · Topics: Combine & Reactive Programming · Concurrency · Performance
  **Published:** `28th February 2020`
  **NeKI brief:** Examines more information here, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [iOS Performance Tips](https://www.fadel.io/blog/posts/ios-performance-tips-you-probably-didnt-know) — iOS Dev Weekly · Issue 444 — Article · Topics: Performance
  **Published:** `21st February 2020`
  **NeKI brief:** Explains iOS Performance Tips, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [Exploring SwiftUI Apple Watch Performance](https://david-smith.org/blog/2020/01/07/exploring-swiftui-apple-watch-performance) — iOS Dev Weekly · Issue 438 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `10th January 2020`
  **NeKI brief:** Examines Exploring SwiftUI Apple Watch Performance, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Performance Battle: AnyView vs Group in SwiftUI](https://nalexn.github.io/anyview-vs-group) — iOS Dev Weekly · Issue 434 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `13th December 2019`
  **NeKI brief:** Examines Performance Battle: AnyView vs Group in SwiftUI, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Caching in Swift](https://www.swiftbysundell.com/posts/caching-in-swift) — iOS Dev Weekly · Issue 419 — Article · Topics: Foundation & Data Formats · Performance · Swift
  **Published:** `30th August 2019`
  **NeKI brief:** Examines Caching in Swift, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [ZippyJSON](https://github.com/michaeleisel/ZippyJSON) — iOS Dev Weekly · Issue 419 — Source repository · Topics: Developer Tools · Foundation & Data Formats · Performance
  **Published:** `30th August 2019`
  **NeKI brief:** NSJSONSerialization is probably fast enough for 99% of cases, and I’d recommend using it whenever possible. However, if you’re often parsing a lot of JSON then the performance wins in this library from Michael Eisel might be what you need.
- [Combine vs. RxSwift: Should you switch to Combine?](https://quickbirdstudios.com/blog/combine-vs-rxswift) — iOS Dev Weekly · Issue 416 — Article · Topics: Combine & Reactive Programming · Swift · Testing
  **Published:** `9th August 2019`
  **NeKI brief:** Covers Combine vs. RxSwift: Should you switch to Combine?, focusing on Swift and Apple-platform engineering practice. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [performance testing](https://github.com/quickbirdstudios/CombineRxSwiftPerformance/blob/master/Readme.md) — iOS Dev Weekly · Issue 416 — Source repository · Topics: Combine & Reactive Programming · Performance · Testing
  **Published:** `9th August 2019`
  **NeKI brief:** Examines performance testing, focusing on so much combine content this week! we’ll finish with stefan kofler taking a balanced look comparing rxswift to combine. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [this test](https://gist.github.com/mattgallagher/eaa5d3242d83360a52c45c9706479e34) — iOS Dev Weekly · Issue 410 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `28th June 2019`
  **NeKI brief:** Examines this test, focusing on when i saw this tweet i did wonder whether we were going to find that the true cost of a great api was runtime…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Why more developers use Kumulos for Mobile App Analytics](http://go.thoughtleaders.io/1034520190621) — iOS Dev Weekly · Issue 409 — Article · Topics: Performance
  **Published:** `21st June 2019`
  **NeKI brief:** Examines Discover Optimove's Positionless Marketing Platform—an AI decisioning engine empowering marketers to execute personalized campaigns independently & at scale. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Using Instruments to profile your SwiftUI code](https://www.hackingwithswift.com/quick-start/swiftui/how-to-use-instruments-to-profile-your-swiftui-code-and-identify-slow-layouts) — iOS Dev Weekly · Issue 408 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `14th June 2019`
  **NeKI brief:** Presents a concrete implementation of profile your SwiftUI code is via Instruments. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [TORoundedButton](https://github.com/TimOliver/TORoundedButton) — iOS Dev Weekly · Issue 402 — Source repository · Topics: Developer Tools · Performance
  **Published:** `3rd May 2019`
  **NeKI brief:** Examines A high-performance button control with rounded corners for iOS. - TimOliver/TORoundedButton. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Solving duplicated / repeating cells in Table view](https://fluffy.es/solve-duplicated-cells) — iOS Dev Weekly · Issue 385 — Article · Topics: Performance
  **Published:** `4th January 2019`
  **NeKI brief:** Examines You followed a tutorial to create a simple table view, you managed to create a custom cell with some labels and images, it seems to go well. But as soon as you scroll it, you notic. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Continuous Delivery for your profile picture](https://krausefx.com/blog/continuous-delivery-for-your-profile-picture) — iOS Dev Weekly · Issue 385 — Article · Topics: CI/CD & Automation · Performance
  **Published:** `4th January 2019`
  **NeKI brief:** The article describes an automated continuous-delivery workflow for generating and deploying a profile picture.
- [Measuring Your App’s Memory Usage with Instruments](https://swiftdevjournal.com/measuring-your-apps-memory-usage-with-instruments) — iOS Dev Weekly · Issue 382 — Article · Topics: Performance · Swift
  **Published:** `14th December 2018`
  **NeKI brief:** Examines Measuring Your App’s Memory Usage with Instruments · Swift Dev Journal. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Measuring iOS scroll performance is tough](http://thisiskyle.me/posts/measuring-ios-scroll-performance-is-tough-use-this-to-make-it-simple-and-automated.html) — iOS Dev Weekly · Issue 380 — Article · Topics: Cross-Platform & Web · Performance · Testing
  **Published:** `30th November 2018`
  **NeKI brief:** Examines Measuring iOS scroll performance is tough, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Scan documents directly from your app with the Genius Scan SDK](https://www.thegrizzlylabs.com/document-scanner-sdk) — iOS Dev Weekly · Issue 373 — Article · Topics: Performance · Security & Privacy
  **Published:** `12th October 2018`
  **NeKI brief:** Profiles Scan documents directly from your app with the Genius Scan SDK, a developer tool or product relevant to Apple-platform workflows. Evaluate its integration surface, operational costs, privacy implications, and fit for the current project, then verify supported SDKs and capabilities before adoption.
- [CSProgress](https://github.com/CharlesJS/CSProgress) — iOS Dev Weekly · Issue 372 — Source repository · Topics: Developer Tools · Performance · Personal Essays
  **Published:** `5th October 2018`
  **NeKI brief:** Examines CSProgress, focusing on it’s ironic that using nsprogress to report on your long running task might actually make it slower. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Reverse Engineering Instruments’ File Format](http://jamie-wong.com/post/reverse-engineering-instruments-file-format) — iOS Dev Weekly · Issue 358 — Article · Topics: Performance
  **Published:** `29th June 2018`
  **NeKI brief:** Reverse-engineers the Instruments file format to understand how profiling data is structured. Follow it for concrete binary-format and diagnostics investigation techniques, not as a supported public API contract.
- [Xcode’s Secret Performance Tests](http://indiestack.com/2018/02/xcodes-secret-performance-tests) — iOS Dev Weekly · Issue 341 — Article · Topics: Performance · Testing · Xcode
  **Published:** `2nd March 2018`
  **NeKI brief:** Explores Xcode’s Secret Performance Tests in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [ProvisionQL](https://github.com/ealeksandrov/ProvisionQL) — iOS Dev Weekly · Issue 340 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Performance
  **Published:** `23rd February 2018`
  **NeKI brief:** Examines Quick Look plugin for mobile apps and provisioning profiles - ealeksandrov/ProvisionQL. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Lifetime Tracker](https://github.com/krzysztofzablocki/LifetimeTracker) — iOS Dev Weekly · Issue 320 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **Published:** `29th September 2017`
  **NeKI brief:** Examines Find retain cycles / memory leaks sooner. Contribute to krzysztofzablocki/LifetimeTracker development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Container like Devops for iOS development environment](https://veertu.com/getting-started-anka-trials) — iOS Dev Weekly · Issue 318 — Article · Topics: Performance · Testing
  **Published:** `15th September 2017`
  **NeKI brief:** Explores Container like Devops for iOS development environment in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Creating and Assigning Certificates and Profiles](http://martiancraft.com/blog/2017/07/demystifying-provisioning-part2) — iOS Dev Weekly · Issue 312 — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **Published:** `4th August 2017`
  **NeKI brief:** In part two of his two-part series, Cory Bohon covers in detail the process of creating and assigning certificates and signing an app. If you’re new to iOS development or want a recap of the basics, also check out part one! 😃
- [Manual Provisioning](http://martiancraft.com/blog/2017/07/manual-provisioning) — iOS Dev Weekly · Issue 310 — Article · Topics: App Distribution & Store Operations · Performance · Xcode
  **Published:** `21st July 2017`
  **NeKI brief:** Xcode 9 manual signing requires an explicit team, profile, and certificate selection, yet Xcode may still request missing certificates. Treat manual provisioning as a controlled configuration workflow and verify portal assets whenever signing behavior looks automatic.
- [Catching Leaky View Controllers Without Instruments](http://holko.pl/2017/06/26/checking-uiviewcontroller-deallocation) — iOS Dev Weekly · Issue 307 — Article · Topics: Performance
  **Published:** `30th June 2017`
  **NeKI brief:** Explores Catching Leaky View Controllers Without Instruments in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [GDPerformanceView](https://github.com/dani-gavrilov/GDPerformanceView-Swift) — iOS Dev Weekly · Issue 282 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `6th January 2017`
  **NeKI brief:** Examines GDPerformanceView, focusing on can you tell the difference between 45fps animation in your app and 60fps? well, yes, you probably can 😀 but wouldn’t it…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Real World Swift Performance](https://realm.io/news/real-world-swift-performance) — iOS Dev Weekly · Issue 273 — Article · Topics: Graphics, Media & Games · Performance · Swift
  **Published:** `21st October 2016`
  **NeKI brief:** Explores Real World Swift Performance in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [AspectFillFaceAware](https://github.com/BeauNouvelle/AspectFillFaceAware) — iOS Dev Weekly · Issue 262 — Source repository · Topics: Developer Tools · Performance
  **Published:** `5th August 2016`
  **NeKI brief:** Examines AspectFillFaceAware, focusing on this might as well be called “profilepictureimageview”, but that’s no bad thing! if you need to display a photo of…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Writing High-Performance Swift Code](https://github.com/apple/swift/blob/master/docs/OptimizationTips.rst) — iOS Dev Weekly · Issue 261 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `29th July 2016`
  **NeKI brief:** Examines Writing High-Performance Swift Code, focusing on the author’s note that hadn’t come across this document before this week and while it’s targeted mainly at developers working on the swift…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Why we put an app in the Android Play Store using Swift](https://medium.com/@ephemer/why-we-put-an-app-in-the-android-play-store-using-swift-96ac87c88dfc) — iOS Dev Weekly · Issue 259 — Article · Topics: Cross-Platform & Web · Performance · Swift
  **Published:** `15th July 2016`
  **NeKI brief:** Examines Why we put an app in the Android Play Store using Swift, focusing on can you include swift code in your android app? yes, you can. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [how they did it](https://medium.com/@ephemer/how-we-put-an-app-in-the-android-play-store-using-swift-67bd99573e3c) — iOS Dev Weekly · Issue 259 — Article · Topics: Cross-Platform & Web · Performance · Swift
  **Published:** `15th July 2016`
  **NeKI brief:** Examines how they did it, focusing on can you include swift code in your android app? yes, you can. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Beware the UIKit Visitors!](http://blog.benjamin-encz.de/post/disassembling-uikit-tintcolor-visitor) — iOS Dev Weekly · Issue 250 — Article · Topics: Performance · UIKit
  **Published:** `13th May 2016`
  **NeKI brief:** Describe the runtime inspection of UIKit tintColor propagation and the diagnostic value and limitations of relying on private implementation details.
- [Regarding Swift build time optimizations](https://medium.com/@RobertGummesson/regarding-swift-build-time-optimizations-fc92cdd91e31) — iOS Dev Weekly · Issue 249 — Article · Topics: Performance · Swift
  **Published:** `6th May 2016`
  **NeKI brief:** Summarize the measured Swift compile-time bottlenecks and concrete project/code changes, separating historical compiler behavior from current Xcode assumptions.
- [Matt Nedrich](https://spin.atomicobject.com/2016/04/26/swift-long-compile-time) — iOS Dev Weekly · Issue 249 — Article · Topics: Performance · Swift
  **Published:** `6th May 2016`
  **NeKI brief:** A case study of unusually long Swift compile times and the techniques used to isolate expensive expressions. Useful as a checklist for finding type-checking bottlenecks before restructuring code.
- [has been fixed](https://github.com/apple/swift/commit/2cdd7d64e1e2add7bcfd5452d36e7f5fc6c86a03) — iOS Dev Weekly · Issue 249 — Source repository · Topics: Developer Tools · Performance · Swift
  **Published:** `6th May 2016`
  **NeKI brief:** Provides the has been fixed source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Xcode plugin](https://github.com/RobertGummesson/BuildTimeAnalyzer-for-Xcode) — iOS Dev Weekly · Issue 249 — Source repository · Topics: Developer Tools · Performance · Xcode
  **Published:** `6th May 2016`
  **NeKI brief:** In the article I’m linking to here, Robert Gummesson has found some other performance hiccups (and workarounds) and also has a useful Xcode plugin for easily measuring compiler performance. If you’re experiencing slow build times on your project it might be…
- [Masterclass: Code signing & Provisioning profiles](http://aplus.rs/2016/masterclass-code-signing) — iOS Dev Weekly · Issue 246 — Article · Topics: App Distribution & Store Operations · Performance
  **Published:** `15th April 2016`
  **NeKI brief:** Explains Masterclass Code signing Provisioning profiles with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Dynamic Library Loading Performance in iOS 9.3](https://github.com/stepanhruda/dyld-image-loading-performance) — iOS Dev Weekly · Issue 243 — Source repository · Topics: Developer Tools · Performance
  **Published:** `25th March 2016`
  **NeKI brief:** Examines This repository originally started life as a sample project showing how slow dynamic libraries were to load. Seems like iOS 9.3 fixes the issue and now it’s a joyous thank you message to the team for fixing it. 🎉 Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Profiling your Swift compilation times](http://irace.me/swift-profiling) — iOS Dev Weekly · Issue 234 — Article · Topics: Performance · Swift
  **Published:** `22nd January 2016`
  **NeKI brief:** Explains Profiling your Swift compilation times with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Shoot the Heap](http://www.russbishop.net/shoot-the-heap) — iOS Dev Weekly · Issue 223 — Article · Topics: Performance
  **Published:** `6th November 2015`
  **NeKI brief:** Uses heap behavior and memory debugging as the subject of a practical engineering discussion. Useful for sharpening mental models around allocation and failure diagnosis, with exact runtime behavior checked against current tools.
- [SwiftGo](https://github.com/Zewo/SwiftGo) — iOS Dev Weekly · Issue 219 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `9th October 2015`
  **NeKI brief:** Provides the SwiftGo source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [libmill](https://github.com/sustrik/libmill) — iOS Dev Weekly · Issue 219 — Source repository · Topics: Concurrency · Developer Tools · Performance
  **Published:** `9th October 2015`
  **NeKI brief:** Provides the libmill source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Fighting Log Entropy](http://spin.atomicobject.com/2015/07/02/fight-logging-entropy) — iOS Dev Weekly · Issue 206 — Article · Topics: Developer Tools · Performance
  **Published:** `10th July 2015`
  **NeKI brief:** Explains Fighting Log Entropy with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [How To Use The 3 Instruments You Should Be Using](http://www.xmcgraw.com/how-to-use-the-3-instruments-you-should-be-using) — iOS Dev Weekly · Issue 183 — Article · Topics: Performance
  **Published:** `30th January 2015`
  **NeKI brief:** You are measuring your app’s performance using Instruments right? If you aren’t, or for anyone new to iOS development, David McGraw has a nice intro that covers three of the Instruments you should be using to measure performance and find problems in your apps.
- [Native navigation, web content](https://signalvnoise.com/posts/3743) — iOS Dev Weekly · Issue 175 — Article · Topics: Performance
  **Published:** `5th December 2014`
  **NeKI brief:** Explains Native navigation web content with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Form](http://www.relativewave.com/form) — iOS Dev Weekly · Issue 162 — Article · Topics: Apple Platform Ecosystem · Performance
  **Published:** `5th September 2014`
  **NeKI brief:** The former Relative Wave Form URL now redirects to Material Design guidance. Useful as redirect history; the current destination should be assessed as design documentation, not the original tool page.
- [Apples to apples](http://www.jessesquires.com/apples-to-apples-part-two) — iOS Dev Weekly · Issue 160 — Article · Topics: Performance · Swift · Testing
  **Published:** `22nd August 2014`
  **NeKI brief:** Explains Apples to apples with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Building Paper](https://www.youtube.com/watch?v=OiY1cheLpmI&feature=youtu.be) — iOS Dev Weekly · Issue 143 — Video · Topics: Graphics, Media & Games · Performance
  **Published:** `25th April 2014`
  **NeKI brief:** Collects Facebook Paper engineering sessions on contextual tutorials, maintainable UI code, spring animation, advanced gestures, and asynchronous interfaces. Useful historical context for the techniques used to keep a highly interactive app responsive.
- [System-Wide Custom Fonts on iOS](http://daringfireball.net/linked/2014/03/31/anyfont) — iOS Dev Weekly · Issue 140 — Article · Topics: Performance
  **Published:** `4th April 2014`
  **NeKI brief:** Clever use of the enterprise profiles feature of iOS to allow any compatible font to be installed onto your iOS devices. This is a good reason to start enumerating fonts in your apps instead of offering a predefined list. iWork picks up these fonts already…
- [UIColor-Pantone](https://github.com/CaptainRedmuff/UIColor-Pantone) — iOS Dev Weekly · Issue 118 — Source repository · Topics: Developer Tools · Performance
  **Published:** `1st November 2013`
  **NeKI brief:** Provides the UIColor-Pantone source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [NucliOS iOS Controls - Tools for Native iOS Applications](http://www.infragistics.com/nuclios-download) — iOS Dev Weekly · Issue 115 — Article · Topics: Performance
  **Published:** `11th October 2013`
  **NeKI brief:** Introducing your solution for a world gone BYOD (Bring Your Own Device): NucliOS. Our newest toolset delivers the core controls you need to create high performance, highly visual, totally native iPad and iPhone applications. Built with performance and style…
- [ARC vs. MRC Performance](http://mjtsai.com/blog/2013/09/10/arc-vs-mrc-performance) — iOS Dev Weekly · Issue 111 — Article · Topics: Objective-C & Cocoa · Performance
  **Published:** `13th September 2013`
  **NeKI brief:** Explains ARC vs. MRC Performance with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Why mobile web apps are slow](http://sealedabstract.com/rants/why-mobile-web-apps-are-slow) — iOS Dev Weekly · Issue 102 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Performance
  **Published:** `12th July 2013`
  **NeKI brief:** The article analyzes performance problems in mobile web applications and explains the technical reasons users experience them as slow.
- [25 iOS App Performance Tips & Tricks](http://www.raywenderlich.com/31166/25-ios-app-performance-tips-tricks) — iOS Dev Weekly · Issue 88 — Article · Topics: Objective-C & Cocoa · Performance
  **Published:** `5th April 2013`
  **NeKI brief:** Explains 25 iOS App Performance Tips Tricks with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Hookshot](https://github.com/Cue/hookshot) — iOS Dev Weekly · Issue 78 — Source repository · Topics: Developer Tools · Performance
  **Published:** `25th January 2013`
  **NeKI brief:** Provides the Hookshot source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [My Sales & Experience in the Education App Market - 2012 Report](http://blog.lescapadou.com/2012/12/my-sales-experience-in-education-app.html) — iOS Dev Weekly · Issue 73 — Article · Topics: Cross-Platform & Web · Developer Community & Business · Performance
  **Published:** `21st December 2012`
  **NeKI brief:** Examines This detailed report from L’Escapadou on their performance over the past year selling educational apps on iOS. There are some good nuggets of information in there we can all use as well and it’s always nice to hear about Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Coda and Sandboxing](http://www.panic.com/blog/2012/12/coda-and-sandboxing) — iOS Dev Weekly · Issue 72 — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **Published:** `14th December 2012`
  **NeKI brief:** Explains Coda and Sandboxing with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [iOS Controls by Infragisitcs](http://www.infragistics.com/products/ios?cm_campid=C86080A3-4E3E-E211-8268-000C295BAB59) — iOS Dev Weekly · Issue 71 — Article · Topics: Performance
  **Published:** `7th December 2012`
  **NeKI brief:** Introducing your solution for a world gone BYOD (Bring Your Own Device): NucliOS. Our newest toolset delivers the core controls you need to create high performance, highly visual, totally native iPad and iPhone applications. Built with performance and style…
- [UI Screen Shooter](https://github.com/jonathanpenn/ui-screen-shooter) — iOS Dev Weekly · Issue 71 — Source repository · Topics: Developer Tools · Localization · Performance
  **Published:** `7th December 2012`
  **NeKI brief:** Jonathan Penn with a interesting use of Instruments and UIAutomation. Write a script to navigate through your app and take screenshots at the appropriate places. Then run the script for all resolutions and localisations. This will be a huge timesaver if you…
- [Flags: very useful when debugging with Instruments](http://invasivecode.tumblr.com/post/18677362251/flags-very-useful-when-debugging-with) — iOS Dev Weekly · Issue 70 — Article · Topics: Developer Tools · Performance
  **Published:** `30th November 2012`
  **NeKI brief:** Explains Flags very useful when debugging with Instruments with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [AGImageChecker](https://github.com/angelolloqui/AGImageChecker) — iOS Dev Weekly · Issue 62 — Source repository · Topics: Developer Tools · Performance · Personal Essays
  **Published:** `5th October 2012`
  **NeKI brief:** Provides the AGImageChecker source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [An iPhone App Startup Performance Technique](http://inessential.com/2012/08/23/an_iphone_app_startup_performance_techni) — iOS Dev Weekly · Issue 57 — Article · Topics: Performance
  **Published:** `31st August 2012`
  **NeKI brief:** Explains An iPhone App Startup Performance Technique with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [The Three Keys to iPhone App Performance](http://inessential.com/2012/04/26/the_three_keys_to_iphone_app_performance) — iOS Dev Weekly · Issue 39 — Article · Topics: Performance
  **Published:** `27th April 2012`
  **NeKI brief:** Explains The Three Keys to iPhone App Performance with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [Iterative data loading in Swift](https://go.peterfriese.dev/swift-iterative-data-loading-in-swift?s=web&t=ext) — Not only Swift · Issue 106 — Article · Topics: Concurrency · Health Apps · Performance
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Apple Foundation Models: Hybrid AI with Dynamic Profiles](https://go.peterfriese.dev/what-i-am-working-on-hybrid-ai-apple-foundation-models-gemini?s=web&t=ext) — Not only Swift · Issue 101 — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **NeKI brief:** Demonstrates a LanguageModelSession.DynamicProfile router that measures prompt token requirements before choosing the on-device system model or Firebase Gemini. It includes a fallback path and illustrates keeping one session API while varying provider, context capacity, and inference cost.
- [SwiftUI's ContentBuilder explained](https://go.peterfriese.dev/swiftui-contentbuilder-explained?s=web&t=ext) — Not only Swift · Issue 101 — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI’s ContentBuilder separates result construction from validation through conditional-conformance structure, reducing type-checking work. Benchmarks connect this compiler design to practical builder performance, making it useful when diagnosing complex conditional SwiftUI content.
- [SwiftUI Redraw System In Depth](https://medium.com/@matgnt/swiftui-redraw-system-in-depth-attributes-recomputation-diffing-and-observation-66b469fdcada) — Not only Swift · Issue 88 — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of SwiftUI Redraw System In Depth. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [An Apple Intelligence-style glow effect in SwiftUI](https://livsycode.com/swiftui/an-apple-intelligence-style-glow-effect-in-swiftui) — Not only Swift · Issue 88 — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Artem demonstrates how to create an “Apple Intelligence” style glow effect in SwiftUI by applying visual effects (like blurs and overlays) to achieve a glowing UI appearance.
- [Open Symbols: SF Symbols from Popular Icon Sets](https://github.com/buzap/open-symbols) — Not only Swift · Issue 76 — Source repository · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** Provides the public source repository for Open Symbols: SF Symbols from Popular Icon Sets. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
