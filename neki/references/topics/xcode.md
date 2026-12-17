# Xcode

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** Xcode, builds, signing, debugging, tooling, CI, and developer workflows.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **1519**

## Direct-source reading

- [xctrace: Parse Xcode Instruments Traces with AI Agents](https://www.avanderlee.com/ai-development/xctrace-parse-xcode-instruments-traces-with-ai-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-11-30T11:05:00+00:00`
  **NeKI brief:** Compares three agent analyses of the same Instruments trace and finds recurring export overhead and inconsistent secondary findings. Extracts and ranks the measurements with reusable code, then gives the agent a compact result to investigate.
- [Xcode MCP vs xcodebuild: Build Speed Compared - SwiftLee](https://www.avanderlee.com/ai-development/xcode-mcp-vs-xcodebuild) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-11-23T14:54:13+00:00`
  **NeKI brief:** Benchmarks Xcode MCP builds and tests against xcodebuild on one project and machine. Separates small repeated runs, full test suites, structured diagnostics and the cache effects of switching tools in the same worktree.
- [Letting Claude Code Drive Xcode: Setting Up the Xcode MCP Server](https://martiancraft.com/blog/2026/11/xcode-mcp-server-setup-guide) — MartianCraft · article catalogue
  **Published:** `2026-11-04`
  **NeKI brief:** Walks through connecting Claude Code and Claude Desktop to a running Xcode workspace via mcpbridge. Covers enabling agent access, selecting an IDE instance, and checking the active scheme, build results or SwiftUI preview through the bridge.
- [Agent hooks in Claude Code, Cursor, and Codex explained](https://www.avanderlee.com/ai-development/agent-hooks-claude-code-cursor-codex) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-11-02`
  **NeKI brief:** Explains event-driven agent hooks through a build-output filtering example and compares configuration across three coding tools. Discusses when scripts can block actions, how failure behavior and timeouts matter, and why recurring stop hooks need limits.
- [How the Xcode 27 MCP can lead to higher token costs when navigating the Simulator](https://www.avanderlee.com/ai-development/xcode-mcp-simulator-token-costs) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-10-26`
  **NeKI brief:** Compares Simulator accessibility output from Xcode’s MCP and RocketSim’s CLI, separating payload size from tool-call count and execution time. Explains the scripted benchmark’s limits and how compact hierarchies can reduce agent context consumption during navigation.
- [SwiftUI Performance: Find Redraws in Xcode Instruments - SwiftLee](https://www.avanderlee.com/swiftui/swiftui-performance-xcode-instruments) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-10-19T11:27:45+00:00`
  **NeKI brief:** Profiles a focused interaction with Instruments' SwiftUI template, then follows View Body Updates from hierarchy totals to individual durations and root causes. Distinguishes expensive updates from frequent cheap redraws and calls for repeat measurements after changes.
- [Introducing RocketTrace: Using Xcode Instruments with AI Agents - SwiftLee](https://www.avanderlee.com/ai-development/introducing-rockettrace-using-xcode-instruments-with-ai-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-10-05T07:58:25+00:00`
  **NeKI brief:** Demonstrates recording and querying Instruments analyses through RocketTrace's CLI, from compact triage to individual findings. Explains local processing, repeat-run comparisons, and a vendor benchmark whose limited trace coverage and agent reading choices constrain its conclusions.
- [Letting AI See SwiftUI - Xcode Preview MCP in Practice — Pitfalls and Hopes](https://fatbobman.com/en/posts/letting-ai-see-swiftui) — Fatbobman · article catalogue
  **Published:** `2026-09-30T14:00:00.000Z`
  **NeKI brief:** Tests Xcode's Preview rendering through MCP in an agent workflow and identifies stale screenshots and preview-device mismatches. Source fingerprinting is proposed to make visual feedback traceable to the code the agent actually edited.
- [Adjusting the hinge angle in the iPhone Duo simulator](https://nilcoalescing.com/blog/AdjustingTheHingeAngleInTheIPhoneDuoSimulator) — Nil Coalescing · article catalogue
  **Published:** `2026-09-27`
  **NeKI brief:** Shows how holding Option reveals the hinge-angle slider in the Xcode 27.1 iPhone Duo simulator. The continuous angle control helps inspect layouts between the standard open and folded presets.
- [iPhone Duo Simulator: Testing and optimizing your SwiftUI app - SwiftLee](https://www.avanderlee.com/swiftui/iphone-duo-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-09-22T10:14:40+00:00`
  **NeKI brief:** Walks through testing a SwiftUI app in the iPhone Duo simulator, including window resizing, adaptive layout, vertical controls, and hinge behavior. Use it to build a device-specific inspection checklist, then verify individual APIs against the installed SDK.
- [Moving from XCTest to Swift Testing | Kodeco](https://www.kodeco.com/53560697-moving-from-xctest-to-swift-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-09-20`
  **NeKI brief:** Guides an XCTest-to-Swift-Testing migration through translated assertions, suite structure, parameterized tests, traits, and Xcode's coding-agent assistance. Useful for planning an incremental conversion rather than a wholesale rewrite.
- [From pbxproj to xcproj - Xcode Project Configuration Gets a JSON Format](https://fatbobman.com/en/posts/from-pbxproj-to-xcproj) — Fatbobman · article catalogue
  **Published:** `2026-09-17T14:30:00.000Z`
  **NeKI brief:** Examines Xcode 27.2's JSON-based project.xcproj format, its relationship to project.pbxproj, migration behavior, backward compatibility, and likely impact on project generators such as Tuist and XcodeGen.
- [The new JSON project format in Xcode 27.2 | Sarunw](https://sarunw.com/posts/xcode-json-project-format-xcproj) — Sarunw · article catalogue
  **Published:** `2026-09-17`
  **NeKI brief:** Walks through Xcode 27.2's project.xcproj JSON structure, conversion workflow, compatibility limits, and merge-oriented benefits, helping teams judge when to move away from project.pbxproj.
- [How to export Xcode agent skills with xcrun | Sarunw](https://sarunw.com/posts/export-xcode-agent-skills) — Sarunw · article catalogue
  **Published:** `2026-09-12`
  **NeKI brief:** Documents the xcrun command for exporting Xcode 27's bundled agent skills to another directory, including a fallback when the active developer directory does not expose the agent subcommand.
- [How to free up Xcode disk space safely with an AI Agent - SwiftLee](https://www.avanderlee.com/ai-development/how-to-free-up-xcode-disk-space-safely-with-an-ai-agent) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-07-27T08:34:16+00:00`
  **NeKI brief:** Presents an audit-first Xcode cleanup skill that inventories Derived Data, simulators, runtimes, archives, and caches with stable evidence before itemised approval. It preserves distributed archives, revalidates candidates, and separates recoverable trash moves from irreversible simulator operations.
- [How to Test iOS Apps in Different Time Zones on a Physical iPhone - SwiftLee](https://www.avanderlee.com/xcode/ios-time-zone-testing-physical-iphone) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-07-20T12:27:42+00:00`
  **NeKI brief:** Compares ways to validate time-sensitive app behavior on a physical iPhone, including automatic time-zone handling and simulated location changes.
- [ARC and Memory Management in Swift | Kodeco](https://www.kodeco.com/966538-arc-and-memory-management-in-swift) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains ARC ownership and reference cycles, then uses Xcode's memory graph tools to locate and break a retain cycle.
- [Views vs. Layers, and Xcode Extensions – Podcast S06 E08 | Kodeco](https://www.kodeco.com/958-views-vs-layers-and-xcode-extensions-podcast-s06-e08) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Podcast discussion contrasting view and layer responsibilities before examining the Xcode extension APIs introduced at the time.
- [iOS 10 by Tutorials: 11 Chapters Now Available! | Kodeco](https://www.kodeco.com/946-ios-10-by-tutorials-11-chapters-now-available) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Publication update for an early-access iOS 10 book, identifying new coverage of Xcode 8 editor extensions, SiriKit, and speech recognition rather than presenting a standalone tutorial.
- [What’s New in Swift 5.2 | Kodeco](https://www.kodeco.com/9224115-what-s-new-in-swift-5-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys the Swift 5.2 changes shipped with Xcode 11.4, with emphasis on improved compiler diagnostics and syntax conveniences.
- [Advanced Apple Debugging & Reverse Engineering – Updated for Xcode 10 and iOS 12! | Kodeco](https://www.kodeco.com/9153-advanced-apple-debugging-reverse-engineering-updated-for-xcode-10-and-ios-12) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Describes the Xcode 10 and iOS 12 revision of a debugging and reverse-engineering book and outlines its added chapters; this page is a publication overview.
- [ARKit by Tutorials Updated for iOS 12 and ARKit 2! | Kodeco](https://www.kodeco.com/9038-arkit-by-tutorials-updated-for-ios-12-and-arkit-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Outlines the iOS 12, Xcode 10, and ARKit 2 revision of an ARKit book; use it to understand that edition's coverage rather than as a current ARKit guide.
- [Beginning iOS 10 Course Now Available | Kodeco](https://www.kodeco.com/869-beginning-ios-10-course-now-available) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces a beginner course built around creating an iOS 10 app with Swift 3 and Xcode 8; the page describes the course rather than supplying its lessons.
- [macOS Controls Tutorial: Part 2/2 | Kodeco](https://www.kodeco.com/760-macos-controls-tutorial-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Continues a macOS controls walkthrough with components such as NSSlider and NSImageView, using the Xcode 8.2 and Swift 3-era APIs.
- [macOS Controls Tutorial: Part 1/2 | Kodeco](https://www.kodeco.com/759-macos-controls-tutorial-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces AppKit control fundamentals through NSTextField, NSComboBox, NSButton, and related NSControl behavior.
- [macOS Development for Beginners: Part 1 | Kodeco](https://www.kodeco.com/731-macos-development-for-beginners-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Walks through creating and running a first macOS Swift application while orienting beginners to the relevant parts of Xcode.
- [Intermediate Debugging with Xcode 8 | Kodeco](https://www.kodeco.com/721-intermediate-debugging-with-xcode-8) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Demonstrates Xcode 8 debugging techniques including conditional breakpoints, breakpoint logging, debugger-console setup, and basic LLDB use.
- [New Course: Intermediate iOS Debugging | Kodeco](https://www.kodeco.com/72-new-course-intermediate-ios-debugging) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Summarizes a debugging course organized around improved breakpoints and logging, LLDB commands, and other Xcode tools; the page is the course overview.
- [Networking With URLSession Course Updated for iOS 10, Xcode 8 and Swift 3 | Kodeco](https://www.kodeco.com/705-networking-with-urlsession-course-updated-for-ios-10-xcode-8-and-swift-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Describes a URLSession course spanning JSON GET and POST requests, authentication, client architecture, and testing in the Swift 3 era.
- [What’s New in Swift 3.1? | Kodeco](https://www.kodeco.com/695-what-s-new-in-swift-3-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews the principal Swift 3.1 language changes that arrived with Xcode 8.3.
- [Scroll View School Course Updated for Swift 3 & iOS 10 in March, 2017 | Kodeco](https://www.kodeco.com/694-scroll-view-school-course-updated-for-swift-3-ios-10-in-march-2017) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Announces the Swift 3, iOS 10, and Xcode 8 revision of a scroll-view course; it is useful for identifying the course's vintage, not for current API guidance.
- [Will raywenderlich.com Books be Updated for Swift 4.2 and iOS 12? | Kodeco](https://www.kodeco.com/6775-will-raywenderlich-com-books-be-updated-for-swift-4-2-and-ios-12) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Records which publisher books were planned for Swift 4.2, iOS 12, and Xcode 10 updates and when; this is catalogue history rather than implementation guidance.
- [How To Use Git Source Control with Xcode 9 | Kodeco](https://www.kodeco.com/675-how-to-use-git-source-control-with-xcode-9) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Shows the Xcode 9 source-control workflow for commits, reverts, branches, and merges using Git integration.
- [How to Make a Game Like Candy Crush with SpriteKit and Swift: Part 3 | Kodeco](https://www.kodeco.com/58-how-to-make-a-game-like-candy-crush-with-spritekit-and-swift-part-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The Candy Crush continuation implements chain detection, swapping and SpriteKit animation. It is useful for separating board rules from visual effects, so matching logic remains testable when timing or rendering changes.
- [What’s New in Swift 5? | Kodeco](https://www.kodeco.com/55728-what-s-new-in-swift-5) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews Swift 5 language and standard-library additions. Useful for assessing whether a migration change is source-compatible, ABI-related, or a new capability requiring deliberate adoption.
- [Saving Data in iOS | Kodeco](https://www.kodeco.com/5429634-saving-data-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys iOS data-storage mechanisms and their durability trade-offs. Follow it when choosing between preferences, files, databases, and remote state, keeping storage selection tied to access patterns and recovery needs.
- [What's New in Xcode 11: Testing | Kodeco](https://www.kodeco.com/5148735-what-s-new-in-xcode-11-testing) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Xcode 11 test plans for running suites with multiple configurations. Use it to turn device, environment, and locale variation into named test-plan entries instead of duplicating schemes or hiding setup in scripts.
- [What's New in Xcode 11: Workflow | Kodeco](https://www.kodeco.com/5148647-what-s-new-in-xcode-11-workflow) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores Xcode 11 workflow changes, including multiple editors and source-control features. Useful historical context when explaining a team workflow that depends on IDE capabilities rather than project code.
- [Command Line Programs on macOS Tutorial | Kodeco](https://www.kodeco.com/511-command-line-programs-on-macos-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A macOS command-line Swift program demonstrates argument handling and process-oriented output. Follow it when building developer tools, where stdout contracts, exit status and filesystem errors matter more than GUI lifecycle.
- [iOS 10: Dynamic Xcode 8 Extensions | Kodeco](https://www.kodeco.com/4985-ios-10-dynamic-xcode-8-extensions) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces dynamic framework use by app extensions in Xcode 8. Useful for understanding the embedding and linking boundary when shared code must be available to both an iOS app and an extension target.
- [iOS 10: Visual View Debugging | Kodeco](https://www.kodeco.com/4983-ios-10-visual-view-debugging) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Xcode's visual debugging tools to inspect an application's view hierarchy at runtime. Useful when an overlap, clipping, constraint, or hidden-view issue is easier to diagnose spatially than through console output.
- [iOS 10: iMessage Sticker Packs | Kodeco](https://www.kodeco.com/4981-ios-10-imessage-sticker-packs) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds an iMessage sticker pack and its extension-based distribution surface. Useful for understanding the packaging distinction between a lightweight messaging add-on and a full interactive iMessage application.
- [iOS 10: Creating an Xcode 8 Extension | Kodeco](https://www.kodeco.com/4974-ios-10-creating-an-xcode-8-extension) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Creates an Xcode extension target and connects it to its host application's shared behavior. Useful for understanding the separate process and capability boundary that makes an extension different from another screen inside the app.
- [iOS 10: Memory Graph Debugger | Kodeco](https://www.kodeco.com/4973-ios-10-memory-graph-debugger) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses the Memory Graph Debugger to inspect object relationships and find unexpected retention. Useful when a controller or model survives longer than expected and a graph reveals the specific references keeping it alive.
- [iOS 10: Thread Sanitizer | Kodeco](https://www.kodeco.com/4972-ios-10-thread-sanitizer) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Thread Sanitizer as a runtime race detector for concurrent memory access. Useful for exposing unsafe shared-state paths that can appear correct in casual testing but fail under a different scheduling order.
- [Intermediate iOS Debugging | Kodeco](https://www.kodeco.com/4744-intermediate-ios-debugging) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers debugging tools and workflows beyond basic breakpoints for iOS development. Useful for choosing evidence from runtime state, logs, and inspection tools before proposing a fix for a symptom.
- [Beginning iOS Debugging | Kodeco](https://www.kodeco.com/4681-beginning-ios-debugging) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** An introductory debugging course builds a repeatable Xcode workflow around breakpoints, stack traces and view-hierarchy inspection. Its value is diagnostic discipline: isolate state and control flow before changing code, instead of treating symptoms as layout or lifecycle mysteries.
- [A Beginner’s Guide on Core iOS Tools | Kodeco](https://www.kodeco.com/44934446-a-beginner-s-guide-on-core-ios-tools) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A practical tour of Swift and Xcode tooling, showing how project navigation, previews and debugging fit together while building a small app. Useful for orienting newcomers to the feedback loops that make iOS iteration fast.
- [Saving Data in iOS | Kodeco](https://www.kodeco.com/4307-saving-data-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores practical persistence options for iOS applications. It helps route legacy code toward an appropriate storage layer by distinguishing structured records from settings, cached content, and user documents.
- [Sharing and Editing Swift Packages With Swift Package Manager | Kodeco](https://www.kodeco.com/4167538-sharing-and-editing-swift-packages-with-swift-package-manager) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Shares and edits Swift packages through Swift Package Manager workflows. Useful for maintaining local package development without losing the dependency graph and reproducibility of package-based integration.
- [Beginning Swift 3 | Kodeco](https://www.kodeco.com/4095-beginning-swift-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This Swift 3 course teaches language fundamentals through small iOS examples. Its current value is historical migration context: it helps identify syntax and standard-library assumptions in older code before modernizing the surrounding architecture.
- [New SwiftUI Support for MapKit in Xcode 15 | Kodeco](https://www.kodeco.com/40607811-new-swiftui-support-for-mapkit-in-xcode-15) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains the Xcode 15 MapKit SwiftUI API shift from older Map initializers to Map, Marker, Annotation, styles, and camera control. Useful before migrating map screens, especially where existing annotations need a different construction model.
- [Beginning Native tvOS Apps | Kodeco](https://www.kodeco.com/3988-beginning-native-tvos-apps) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Native tvOS development is introduced through focus-driven navigation and Apple TV-specific frameworks. It is useful for understanding why porting an iOS screen requires a new interaction model rather than only changing target settings.
- [Swift UI: Previewing Your UI in Xcode | Kodeco](https://www.kodeco.com/3849386-swift-ui-previewing-your-ui-in-xcode) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Xcode previews to iterate on SwiftUI views with sample data and configurations. Follow it to keep preview dependencies lightweight and prevent design-time scaffolding from leaking into production state.
- [SwiftLint in Depth | Kodeco](https://www.kodeco.com/38422105-swiftlint-in-depth) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Shows SwiftLint's rule configuration, command-line integration, inline disabling, and custom rule creation. Use it to separate enforceable project conventions from noisy defaults and to place lint failures where contributors can act on them.
- [Beginning iOS 10 Part 1 Getting Started | Kodeco](https://www.kodeco.com/3760-beginning-ios-10-part-1-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Starts an iOS learning path by building a simple Swift game in Xcode. Useful as an approachable map of the tools and project concepts a new developer must coordinate.
- [SwiftUI: Getting Started | Kodeco](https://www.kodeco.com/3715234-swiftui-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces SwiftUI’s declarative view model and basic state-driven rendering. Use it to orient a UIKit developer to composition, previews, and the difference between describing a view and imperatively updating one.
- [Getting Started with Xcode Cloud | Kodeco](https://www.kodeco.com/36548823-getting-started-with-xcode-cloud) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Xcode Cloud setup and automated build workflow. Useful for connecting repository changes, CI actions, test execution, and distribution steps without hand-maintaining a separate pipeline service.
- [Saving Data in iOS Course Updated for Swift 4 & iOS 11 | Kodeco](https://www.kodeco.com/362-saving-data-in-ios-course-updated-for-swift-4-ios-11) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews common iOS persistence choices, from preferences to files and databases. Its routing value is comparative: storage durability, structure, and query needs should decide the mechanism rather than convenience alone.
- [Programming in Swift | Kodeco](https://www.kodeco.com/3535-programming-in-swift) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Provides a Swift 4 and Xcode 9 hands-on learning sequence. Useful for grounding older training material in the language version it assumes before transferring an example to current Swift.
- [Testing in iOS | Kodeco](https://www.kodeco.com/3493-testing-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces practical iOS testing techniques and test-target organization. Follow it when auditing an older project’s coverage boundaries, especially the separation between deterministic logic and simulator-dependent behavior.
- [Local API Call Tutorial with WireMock and UI Tests in Xcode | Kodeco](https://www.kodeco.com/3462646-local-api-call-tutorial-with-wiremock-and-ui-tests-in-xcode) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses WireMock responses selected by launch arguments so UI tests can exercise loading, empty, and failure states without a live service. Useful for making end-to-end tests deterministic while retaining the app's real network-client integration boundary.
- [Beginning Swift 2 | Kodeco](https://www.kodeco.com/3250-beginning-swift-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Beginning Swift 2 teaches language fundamentals through small iOS programs. Its current value is migration context for old code, helping identify pre-modern syntax and standard-library assumptions before refactoring behavior.
- [Xcode Tips and Tricks | Kodeco](https://www.kodeco.com/3199-xcode-tips-and-tricks) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Collects Xcode workflow techniques for navigation, editing, debugging, and project work. Useful for improving everyday iteration speed through concrete IDE capabilities rather than external tooling.
- [Instruments Tutorial for iOS: How To Debug Memory Leaks | Kodeco](https://www.kodeco.com/3089-instruments-tutorial-for-ios-how-to-debug-memory-leaks) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Zombies, static analysis, and the Leaks instrument to locate an object-lifetime problem. Useful for following a memory issue from a crash-like symptom to evidence about which object should have been released or broken from a cycle.
- [Unit Testing Tutorial for iOS: Xcode 4 Quick Start Guide | Kodeco](https://www.kodeco.com/3064-unit-testing-tutorial-for-ios-xcode-4-quick-start-guide) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces unit testing in an older Xcode workflow, including test targets and assertions. Follow it when maintaining legacy suites and planning incremental migration toward current XCTest structure.
- [Beginning Storyboards in iOS 5 Part 1 | Kodeco](https://www.kodeco.com/3004-beginning-storyboards-in-ios-5-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The storyboard fundamentals explain scene composition, outlets and segue-driven navigation. While legacy, the material is useful for maintaining older UIKit projects and diagnosing which relationships are serialized in Interface Builder versus created at runtime.
- [Beginning Turn-Based Gaming with iOS 5 Part 1 | Kodeco](https://www.kodeco.com/3000-beginning-turn-based-gaming-with-ios-5-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This turn-based Game Center introduction models players, turns and match setup. Follow it to understand service-driven state progression, especially where local UI must wait for remote authentication or match availability.
- [Working with JSON in iOS 5 Tutorial | Kodeco](https://www.kodeco.com/2997-working-with-json-in-ios-5-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Shows a historical JSON parsing workflow for iOS, including mapping response data into application objects. It remains useful for recognizing the manual failure and type-conversion work that Codable later standardizes.
- [Beginning iCloud in iOS 5 Tutorial Part 1 | Kodeco](https://www.kodeco.com/2996-beginning-icloud-in-ios-5-tutorial-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The iCloud tutorial documents an older key-value synchronization workflow. Follow it only when maintaining legacy code: its value is in migration clues, not as a recommendation for new persistence architecture.
- [Beginning ARC in iOS 5 Tutorial Part 1 | Kodeco](https://www.kodeco.com/2992-beginning-arc-in-ios-5-tutorial-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The ARC introduction explains ownership conventions and strong references in early Swift-adjacent iOS code. It is useful when diagnosing legacy retain cycles, especially where block captures keep controllers alive unexpectedly.
- [UIKit Particle Systems in iOS 5 Tutorial | Kodeco](https://www.kodeco.com/2989-uikit-particle-systems-in-ios-5-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds particle effects with UIKit-era techniques for iOS 5. It is useful historical context for understanding emitter configuration and animation cost before SpriteKit became the standard game-oriented solution.
- [Advanced Apple Debugging & Reverse Engineering – Updated for Xcode 9 and iOS 11! | Kodeco](https://www.kodeco.com/297-advanced-apple-debugging-reverse-engineering-updated-for-xcode-9-and-ios-11) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This older debugging edition uses LLDB and runtime inspection to expose behavior beyond source breakpoints. It is useful for legacy diagnosis, with private implementation details treated as version-sensitive evidence rather than stable APIs.
- [Simple iOS App Tutorial Updated for iOS 5 | Kodeco](https://www.kodeco.com/2955-simple-ios-app-tutorial-updated-for-ios-5) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a simple iOS app using early UIKit project patterns. Follow it as legacy context for controllers, resources, and target setup when maintaining pre-modern Swift code.
- [Saving Data in iOS | Kodeco](https://www.kodeco.com/28868069-saving-data-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Presents a modern saving-data workflow for iOS, connecting models with durable storage. It is useful for checking boundaries between user data, transient UI state, and migration responsibilities.
- [Beginning Automated Testing With Xcode Part 1/2 | Kodeco](https://www.kodeco.com/2842-beginning-automated-testing-with-xcode-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Automated testing is introduced through Xcode test targets, assertions and repeatable setup. It is useful for establishing isolation and test naming before layering UI automation or asynchronous integration behavior on top.
- [Beginning Automated Testing With Xcode Part 2/2 | Kodeco](https://www.kodeco.com/2841-beginning-automated-testing-with-xcode-part-2-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The automated-testing continuation covers test doubles and broader Xcode test organization. Its routing value is isolating collaborators so failures identify a behavior under test instead of depending on network, disk or UI timing.
- [Intermediate Debugging with Xcode 4.5 | Kodeco](https://www.kodeco.com/2777-intermediate-debugging-with-xcode-4-5) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers debugger console setup, breakpoints, expressions, warnings, return values, and lifecycle-based diagnosis. Useful as a reminder that a reproducible debugging workflow starts with controlled observation rather than scattering log statements through suspected code.
- [Xcode Project and File Templates | Kodeco](https://www.kodeco.com/26582967-xcode-project-and-file-templates) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Creates Xcode project and file templates to standardize generated structure. Follow it when reducing repetitive setup, keeping template ownership and generated defaults reviewable rather than hidden in scripts.
- [Beginning Auto Layout Tutorial in iOS 7: Part 1 | Kodeco](https://www.kodeco.com/2631-beginning-auto-layout-tutorial-in-ios-7-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Auto Layout constraints and their relationship to UIKit view geometry. Useful for diagnosing a layout by inspecting constraints rather than relying on fixed frames.
- [Beginning Auto Layout Tutorial in iOS 7: Part 2 | Kodeco](https://www.kodeco.com/2630-beginning-auto-layout-tutorial-in-ios-7-part-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Continues Auto Layout with more complex constraint relationships. Useful for understanding how priorities and container changes determine a responsive interface outcome.
- [Using Swift Scripts with Xcode | Kodeco](https://www.kodeco.com/25816315-using-swift-scripts-with-xcode) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Swift scripts alongside Xcode to automate development tasks. It is useful for lightweight tooling that shares project-language types, while keeping generated outputs and script execution separate from app targets.
- [Tuist Tutorial for Xcode | Kodeco](https://www.kodeco.com/24508362-tuist-tutorial-for-xcode) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Tuist to generate and maintain Xcode projects from declarative Swift manifests. Follow it when reducing project-file drift, keeping generated output reproducible and configuration reviewable.
- [Documenting in Xcode with HeaderDoc Tutorial | Kodeco](https://www.kodeco.com/2397-documenting-in-xcode-with-headerdoc-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Documents source with HeaderDoc-style metadata in Xcode. Useful historical context for keeping API intent close to declarations before modern documentation tooling.
- [Video Tutorial: Saving Data in iOS Part 3: Working with Property Lists | Kodeco](https://www.kodeco.com/2376-video-tutorial-saving-data-in-ios-part-3-working-with-property-lists) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses property lists for structured application data and settings. It is useful for small, hierarchical values, while clarifying why plist storage is not a replacement for queryable relational persistence.
- [Supercharging Your Xcode Efficiency | Kodeco](https://www.kodeco.com/2325-supercharging-your-xcode-efficiency) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Collects concrete Xcode productivity techniques. Useful for reducing repetitive navigation, editing, and inspection friction throughout the daily development loop.
- [Xcode6-Beta5 Swift Tutorial Updates | Kodeco](https://www.kodeco.com/2316-xcode6-beta5-swift-tutorial-updates) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Documents Swift tutorial changes required by an Xcode 6 beta. It is useful historical migration evidence for identifying compiler-driven API changes instead of assuming source compatibility across toolchain updates.
- [Xcode 6 Tips and Tricks Tech Talk Video | Kodeco](https://www.kodeco.com/2228-xcode-6-tips-and-tricks-tech-talk-video) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Collects practical Xcode techniques for navigating and working in the IDE. Useful as historical context when untangling workflows that depend on editor features rather than build-system behavior.
- [Intermediate iOS Debugging | Kodeco](https://www.kodeco.com/21191818-intermediate-ios-debugging) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Provides intermediate iOS debugging practice across runtime inspection tools and workflows. Useful for escalating from a reproducible symptom to evidence about state, control flow, or memory without changing production logic prematurely.
- [iOS Unit Testing and UI Testing Tutorial | Kodeco](https://www.kodeco.com/21020457-ios-unit-testing-and-ui-testing-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Separates unit, asynchronous, interaction, UI, performance, and coverage testing concerns, with stubs and mocks for controllable inputs. Useful for choosing the smallest test layer that proves a behavior instead of treating code coverage as a quality proxy.
- [Multi-Language Support with Localization in iOS | Kodeco](https://www.kodeco.com/20755921-multi-language-support-with-localization-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds multi-language support through localized resources and runtime-aware presentation. Useful for designing localization as data and formatting infrastructure rather than a late translation pass over hard-coded user interface strings.
- [Understanding and Managing Xcode Space | Kodeco](https://www.kodeco.com/19998365-understanding-and-managing-xcode-space) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains Xcode project organization and workspace management. It helps diagnose target, group, and file-reference confusion before resorting to destructive project-file edits.
- [An Introduction to Swift Package Manager | Kodeco](https://www.kodeco.com/1993018-an-introduction-to-swift-package-manager) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Swift Package Manager is introduced through a small Swift project and dependency workflow. It is useful for understanding package manifests, targets and products before modularizing an app or migrating away from older dependency managers.
- [Multiplatform App Tutorial: SwiftUI and Xcode 12 | Kodeco](https://www.kodeco.com/19611194-multiplatform-app-tutorial-swiftui-and-xcode-12) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses a shared SwiftUI codebase while adapting scenes, toolbars, tabs, preferences, keyboard shortcuts, and state to macOS and iOS. Useful for identifying where multiplatform reuse ends and platform-specific user experience should intentionally diverge.
- [View Debugging with Xcode and Reveal Tech Talk Video | Kodeco](https://www.kodeco.com/1922-view-debugging-with-xcode-and-reveal-tech-talk-video) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Demonstrates view debugging with Xcode and Reveal to inspect hierarchy and layout at runtime. Follow it when static code inspection cannot explain misplaced or unexpectedly sized views.
- [Xcode Tips and Tricks | Kodeco](https://www.kodeco.com/19019328-xcode-tips-and-tricks) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys Xcode development tips across project navigation and debugging tasks. It is useful for identifying workflow friction, but each tip should be checked against current toolchain behavior before standardizing it.
- [View Debugging in Xcode 6 | Kodeco](https://www.kodeco.com/1879-view-debugging-in-xcode-6) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces runtime view debugging in Xcode 6. It is useful historical context for inspecting constraints and hierarchy when maintaining older UIKit interfaces and debugging visual regressions.
- [iOS Debugging Fundamentals | Kodeco](https://www.kodeco.com/18770184-ios-debugging-fundamentals) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers Xcode breakpoints, variable inspection, console output, and call stacks. Useful for building a repeatable first-pass debugging method before reaching for more specialized profiling or memory tools.
- [How To Create an Xcode Plugin: Part 1/3 | Kodeco](https://www.kodeco.com/1806-how-to-create-an-xcode-plugin-part-1-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The Xcode plugin series explores LLDB integration and app internals from the extension side. It is historical and specialized, useful mainly when maintaining old tooling or understanding why modern Xcode extensions replaced plugin injection.
- [How To Create an Xcode Plugin: Part 2/3 | Kodeco](https://www.kodeco.com/1805-how-to-create-an-xcode-plugin-part-2-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Extends an Xcode plugin with command behavior and editor integration. Useful historical context for understanding tooling extension points and their maintenance constraints.
- [How To Create an Xcode Plugin: Part 3/3 | Kodeco](https://www.kodeco.com/1803-how-to-create-an-xcode-plugin-part-3-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Finishes an Xcode plugin with further integration behavior. Useful for seeing how developer tooling automation needs a clear command surface and failure handling.
- [Xcode Simulator App Advanced | Kodeco](https://www.kodeco.com/16971076-xcode-simulator-app-advanced) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores advanced Simulator workflows such as managing devices, recording interactions, and using debugging-oriented controls. It is useful when standard run-and-tap iteration becomes slow and you need reproducible simulator state or richer inspection during development.
- [Instruments Tutorial with Swift: Getting Started | Kodeco](https://www.kodeco.com/16126261-instruments-tutorial-with-swift-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Instruments for time profiling, allocations, generation analysis, persistent-object discovery, and reference-cycle diagnosis. Useful for moving from a symptom such as memory growth or jank to a trace-backed explanation before changing application code.
- [StoreKit Testing in Xcode 12: Getting Started | Kodeco](https://www.kodeco.com/15410082-storekit-testing-in-xcode-12-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces Xcode’s local StoreKit testing configuration for exercising in-app purchases without live App Store transactions. It helps isolate entitlement, product, and failure scenarios before relying on sandbox accounts or production-like receipt flows.
- [AWS Pinpoint Tutorial for iOS: Getting Started | Kodeco](https://www.kodeco.com/148-aws-pinpoint-tutorial-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** AWS Pinpoint collects app events and analytics through an iOS SDK. It is useful for tracing event schema, upload timing and privacy boundaries, especially when analytics should not be coupled directly to view lifecycle code.
- [What’s New in Testing With Xcode 12 | Kodeco](https://www.kodeco.com/14202823-what-s-new-in-testing-with-xcode-12) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys Xcode 12 testing additions, including test plans and improved workflows for unit and UI suites. It is useful for comparing configuration-driven test execution with one-scheme setups that cannot represent device or locale matrices cleanly.
- [Adaptive Layout Tutorial in iOS 12: Getting Started | Kodeco](https://www.kodeco.com/1343912-adaptive-layout-tutorial-in-ios-12-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Adaptive Layout demonstrates size classes and constraints that let one storyboard serve orientations and devices. Follow it to reason about trait-driven layout decisions, especially where fixed assumptions otherwise create iPad or rotation regressions.
- [Xcode Server for iOS: Getting Started | Kodeco](https://www.kodeco.com/12258400-xcode-server-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Configures Xcode Server for continuous integration of iOS projects. Use it to understand how bots, schemes, signing, and repository triggers fit together, and which credentials and build settings must be made explicit for unattended builds.
- [Xcode Test Plans for iOS: Getting Started | Kodeco](https://www.kodeco.com/10212963-xcode-test-plans-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Xcode test plans to run unit and UI suites across configurations such as languages and regions. It is valuable for making localization and environment coverage declarative, reviewable, and reproducible in CI.
- ["The SwiftUI Way" book update: expanded guidance on data flow and performance](https://nilcoalescing.com/blog/TheSwiftUIWayUpdateJuly2026) — Nil Coalescing · article catalogue
  **Published:** `2026-07-14`
  **NeKI brief:** The SwiftUI Way update records changed patterns and examples as the framework evolves, making it a versioned perspective rather than a normative reference.
- [Initializing @Observable classes with the @State macro in Xcode 27](https://nilcoalescing.com/blog/InitializingObservableClassesWithTheStateMacroInXcode27) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Explains initializing an @Observable reference type through @State in current SwiftUI. Use it when a view owns an observable model and must preserve its identity across body recalculation rather than recreating it inline.
- [The hidden cost of unstable SwiftUI environment defaults](https://nilcoalescing.com/blog/UnstableDefaultEnvironmentValuesInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-07-10`
  **NeKI brief:** Diagnoses update churn caused by reference-typed default environment values and explains why stable defaults matter. Useful when environment injection unexpectedly invalidates views or changes identity.
- [Using Cursor in Xcode 27](https://www.polpiella.dev/cursor-xcode-27) — Pol Piella · article catalogue
  **Published:** `2026-06-26T00:00:00.000Z`
  **NeKI brief:** Explains installing Cursor’s agent CLI, registering it through Xcode 27’s ACP support, and selecting it for new conversations. Follow it when comparing external agent choice with Xcode’s remembered conversation-agent state.
- [Xcode 27 support in the Point-Free ecosystem](https://www.pointfree.co/blog/posts/218-xcode-27-support-in-the-point-free-ecosystem) — Point-Free · article catalogue
  **Published:** `2026-06-26T00:00:00Z`
  **NeKI brief:** Records the compatibility work needed to keep Point-Free libraries building against early Xcode 27 betas, including fixes for Swift 6.4 regressions. It illustrates the maintenance cost of evolving toolchains and the value of open-source feedback loops.
- [SwiftUI Best Practices, straight from Apple's Xcode 27 Agent Skill - SwiftLee](https://www.avanderlee.com/ai-development/swiftui-best-practices-xcode-27-agent-skill) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-16T08:23:05+00:00`
  **NeKI brief:** Turns Apple’s Xcode 27 SwiftUI guidance into an agent skill covering state flow, view composition, accessibility, and previews. The link is useful for making code-generation prompts enforce framework conventions instead of merely producing compilable views.
- [Scheduling and handling background app refresh in SwiftUI](https://nilcoalescing.com/blog/SchedulingAndHandlingBackgroundAppRefreshInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-06-10`
  **NeKI brief:** Shows how a SwiftUI app enables, schedules, handles, and tests background refresh work using Background Tasks and backgroundTask(_:action:).
- [iOS app setup for remote push notifications](https://nilcoalescing.com/blog/RemotePushSetup) — Nil Coalescing · article catalogue
  **Published:** `2026-06-10`
  **NeKI brief:** Walks through remote push notification setup, entitlements, payload handling, and testing. Useful for diagnosing why a correctly signed app still fails to receive or process pushes.
- [Using Xcode 27's Agent Skills in Claude, Codex, and Cursor - SwiftLee](https://www.avanderlee.com/ai-development/using-xcode-27s-agent-skills-in-claude-codex-and-cursor) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-09T13:58:37+00:00`
  **NeKI brief:** Demonstrates exporting Xcode 27 agent skills for Claude, Codex, and Cursor, then invoking the same reusable guidance across tools. It addresses portability and setup trade-offs when teams want consistent AI-assisted Swift development workflows.
- [Installing simulator runtimes from the command line – Donny Wals](https://www.donnywals.com/installing-simulator-runtimes-from-the-command-line) — Donny Wals · article catalogue
  **Published:** `2026-06-09T13:49:17+00:00`
  **NeKI brief:** Explains installing Xcode Simulator runtimes from the command line. Use it when CI or a fresh development machine must provision a specific runtime reproducibly instead of relying on Xcode's graphical download flow.
- [Custom environment values in SwiftUI](https://nilcoalescing.com/blog/CustomEnvironmentValuesInSwiftUI) — Nil Coalescing · article catalogue
  **Published:** `2026-06-09`
  **NeKI brief:** Compares the pre-Xcode 16 pattern for defining SwiftUI environment keys with the @Entry macro, then shows how values flow through a view hierarchy.
- [TaskLocal test traits](https://www.pointfree.co/blog/posts/209-tasklocal-test-traits) — Point-Free · article catalogue
  **Published:** `2026-06-04T00:00:00Z`
  **NeKI brief:** A Swift Testing trait can install a task-local value for an entire test or suite, eliminating repetitive `withValue` wrappers. Traits compose, but the approach still depends on task inheritance and must account for Xcode test-support build quirks.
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
- [Xcode Instruments Time Profiler: Improve performance with AI](https://www.avanderlee.com/ai-development/xcode-instruments-time-profiler-improve-performance-with-ai) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-20T09:45:14+00:00`
  **NeKI brief:** Combines Time Profiler recordings with an AI-assisted investigation loop: capture a hot stack, provide the relevant code, and validate the proposed change with another profile. It emphasizes evidence-based optimization over guessing from source alone.
- [How I use FlowDeck to let my AI agent build and run my apps – Donny Wals](https://www.donnywals.com/how-i-use-flowdeck-to-let-my-ai-agent-build-and-run-my-apps) — Donny Wals · article catalogue
  **Published:** `2026-04-17T12:43:41+00:00`
  **NeKI brief:** Describes an agent workflow that can build and run an iOS app through FlowDeck. Follow it to inspect the boundary between generated code, simulator execution, and human review before adopting agent-controlled delivery loops.
- [Network Requests Optimization using Xcode's Simulator & Agents - SwiftLee](https://www.avanderlee.com/ai-development/network-requests-optimization-using-xcodes-simulator-agents) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-14T09:06:47+00:00`
  **NeKI brief:** Combines simulator observation with agent-assisted profiling to inspect slow network requests, identify repeated work, and verify improvements. It provides a concrete loop for measuring request behavior rather than trusting perceived UI responsiveness.
- [RocketSim 15: VoiceOver Navigator & Pro Simulator Recordings - SwiftLee](https://www.avanderlee.com/xcode/rocketsim-15-voiceover-navigator-pro-simulator-recordings) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-04-07T07:30:42+00:00`
  **NeKI brief:** Covers RocketSim 15’s VoiceOver navigator and simulator recording controls, including accessibility inspection and polished capture output. The link is useful for shortening the feedback loop between VoiceOver behavior, visual review, and shareable bug evidence.
- [Xcode Build Optimization using 6 Agent Skills - SwiftLee](https://www.avanderlee.com/xcode/xcode-build-optimization-using-6-agent-skills) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-03-30T10:22:39+00:00`
  **NeKI brief:** Presents six focused agent skills for inspecting Xcode build reports, dependency graphs, and compiler hotspots. The separation turns build optimization into repeatable diagnostics while keeping proposed settings changes tied to measured bottlenecks.
- [Agent skills in Xcode: How to install and use them today – Hacking with Swift](https://www.hackingwithswift.com/articles/283/how-to-install-and-use-ai-agent-skills-in-xcode) — Hacking with Swift articles · article catalogue
  **Published:** `2026-03-11T16:30:08+00:00`
  **NeKI brief:** Shows how to install and invoke agent skills from Xcode, covering the practical workflow for Swift and Swift Testing guidance. Use it when evaluating how editor-integrated assistants should receive specialized project context.
- [VoiceOver Navigator & 120 FPS Recordings for Xcode's Simulator](https://www.avanderlee.com/xcode/voiceover-navigator-120-fps-recordings-for-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-02-24T11:11:21+00:00`
  **NeKI brief:** Shows simulator VoiceOver navigation and 120-FPS recording workflows for inspecting accessibility and animation details. The combination provides more diagnostic fidelity than screenshots when reporting focus order or motion regressions.
- [Agentic coding in Xcode | Swift with Majid](https://swiftwithmajid.com/2026/02/10/agentic-coding-in-xcode) — Swift with Majid · article catalogue
  **Published:** `2026-02-10T00:00:00+00:00`
  **NeKI brief:** Details configuring Xcode 26.3’s agentic coding support and practical habits for delegating Apple-platform work. Follow it when establishing project context, reviewing generated diffs, and keeping Xcode’s agent actions inside an auditable workflow.
- [Xcode 26.3 + Claude Agent - Model Swapping,MCP, Skills, and Adaptive Configuration](https://fatbobman.com/en/posts/xcode-263-claude) — Fatbobman · article catalogue
  **Published:** `2026-02-06T02:30:00.000Z`
  **NeKI brief:** Experiments with Claude inside Xcode 26.3 through model substitution, injected MCP tools, shared skill symlinks, environment setup, and adaptive CLAUDE.md guidance. The article distinguishes supported integration from brittle configuration techniques.
- [Agentic Coding in Xcode 26.3 with Claude Code and Codex | Swiftjective-C](https://swiftjectivec.com/Agentic-Coding-Codex-Claude-Code-in-Xcode) — Swiftjective-C · article catalogue
  **Published:** `2026-02-04T00:00:00-06:00`
  **NeKI brief:** Introduces Xcode 26.3’s built-in agent support through Claude Code and Codex. Use it for a tool-oriented comparison of in-editor conversations, command execution, and the review boundaries needed when agents modify an existing project.
- [Monitoring app performance with MetricKit | Swift with Majid](https://swiftwithmajid.com/2025/12/09/monitoring-app-performance-with-metrickit) — Swift with Majid · article catalogue
  **Published:** `2025-12-09T00:00:00+00:00`
  **NeKI brief:** Uses MetricKit diagnostics to move beyond the aggregate metrics in Xcode Organizer and build more detailed monitoring for crashes, hangs, launches, memory, energy, and terminations.
- [The 7 changes I do for every new Xcode project](https://www.avanderlee.com/xcode/the-7-changes-i-do-for-every-new-xcode-project) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-12-01T07:58:55+00:00`
  **NeKI brief:** Collects baseline project-setting decisions intended to reduce later migration debt, including Approachable Concurrency, upcoming features, and Swift 6 mode.
- [Black Friday: SwiftLee Courses & RocketSim - SwiftLee](https://www.avanderlee.com/general/black-friday-swiftlee-courses-rocketsim) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-24T10:19:24+00:00`
  **NeKI brief:** Announces time-limited discounts for RocketSim and SwiftLee courses. Keep it as historical commercial context only; the offer and pricing are inherently stale and should not drive current tooling decisions.
- [Approachable Concurrency in Swift 6.2: A Clear Guide](https://www.avanderlee.com/concurrency/approachable-concurrency-in-swift-6-2-a-clear-guide) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-17T12:11:51+00:00`
  **NeKI brief:** Breaks down the compiler settings behind Approachable Concurrency in Swift 6.2 and shows how new and existing Xcode projects opt into them.
- [XCFolder: Folder References for Xcode Asset Management - iOS Dev Tools](https://iosdev.tools/blog/xcfolder) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-11-04T02:59:00+00:00`
  **NeKI brief:** Profiles XCFolder as folder References for Xcode Asset Management. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [A Month of Marketing for Elite Hoops | Swiftjective-C](https://swiftjectivec.com/A-Month-of-Marketing-for-Elite-Hoops) — Swiftjective-C · article catalogue
  **Published:** `2025-11-04T00:00:00-06:00`
  **NeKI brief:** Marketing experiments for Elite Hoops are evaluated through concrete acquisition and engagement signals, showing how messaging changes can be iterated without guessing at demand.
- [Simulator Camera: Test your app without a physical device](https://www.avanderlee.com/xcode/simulator-camera-test-your-app-without-a-physical-device) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-11-03T18:46:15+00:00`
  **NeKI brief:** Shows how to feed camera input through Xcode’s simulator so capture flows can be tested without hardware. It highlights the simulator’s coverage boundary and the cases that still require a physical camera for validation.
- [Build performance analysis for speeding up Xcode builds - SwiftLee](https://www.avanderlee.com/optimization/analysing-build-performance-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-10-27T10:32:43+00:00`
  **NeKI brief:** Uses Xcode's build reports and timing data to identify slow compilation, then narrows work to expensive files, type checking, and dependency structure. The workflow turns an otherwise vague 'build is slow' complaint into measurable candidates.
- [How to install Xcode 26's Metal Toolchain on CI/CD](https://www.polpiella.dev/metal-toolchain-ci-cd) — Pol Piella · article catalogue
  **Published:** `2025-09-30T00:00:00.000Z`
  **NeKI brief:** Shows provisioning Xcode's Metal toolchain in CI/CD. Use it when a project compiles Metal shaders or GPU code outside a developer machine and a runner must install the matching components reproducibly.
- [Derived Data: 5 Things iOS Developers Do Wrong - SwiftLee](https://www.avanderlee.com/xcode/derived-data-5-things-ios-developers-do-wrong) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-09-29T07:10:58+00:00`
  **NeKI brief:** Explains what Derived Data contains, why deleting it is not a universal fix, and which Xcode problems stem from stale build state. The guidance helps choose targeted cleanup or diagnosis instead of masking reproducible build issues.
- [Using Observations to observe @Observable model properties – Donny Wals](https://www.donnywals.com/using-observations-to-observe-observable-model-properties) — Donny Wals · article catalogue
  **Published:** `2025-09-24T11:27:53+00:00`
  **NeKI brief:** Uses Observation tracking to react to specific model property reads rather than broad object changes. Useful for reducing unnecessary SwiftUI updates and understanding what actually establishes a dependency.
- [Should you opt-in to Swift 6.2’s Main Actor isolation? – Donny Wals](https://www.donnywals.com/should-you-opt-in-to-swift-6-2s-main-actor-isolation) — Donny Wals · article catalogue
  **Published:** `2025-09-11T13:59:33+00:00`
  **NeKI brief:** Weighs opting into Swift 6.2 default MainActor isolation, including migration benefits and accidental UI-executor work. Useful for choosing a project-wide concurrency baseline deliberately.
- [Icon Composer - Tackling Challenges](https://fatbobman.com/en/posts/icon-composer-tackling-challenges) — Fatbobman · article catalogue
  **Published:** `2025-07-16T14:30:00.000Z`
  **NeKI brief:** Documents practical Icon Composer issues around SVG imports, monochrome brightness, layer limits, design trade-offs, and final Xcode integration.
- [FlashSpace: Blazingly Fast Virtual macOS Workspace Manager - iOS Dev Tools](https://iosdev.tools/blog/flashspace) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-16T13:40:30+00:00`
  **NeKI brief:** Profiles FlashSpace as blazingly Fast Virtual macOS Workspace Manager. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Create Custom Symbols: Instant SF Symbols From Your SVGs - iOS Dev Tools](https://iosdev.tools/blog/createcustomsymbols) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-16T13:30:46+00:00`
  **NeKI brief:** Profiles Create Custom Symbols as instant SF Symbols From Your SVGs. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Safely Renaming Your Xcode Project](https://www.createwithswift.com/safely-renaming-your-xcode-project) — Create with Swift · article catalogue
  **Published:** `2025-07-10T13:00:14.000Z`
  **NeKI brief:** Renames an Xcode project by updating references, settings, and identifiers systematically, reducing broken targets, schemes, and bundle mismatches.
- [What is Approachable Concurrency in Xcode 26? – Donny Wals](https://www.donnywals.com/what-is-approachable-concurrency-in-xcode-26) — Donny Wals · article catalogue
  **Published:** `2025-07-09T11:00:33+00:00`
  **NeKI brief:** Explains Xcode 26's approachable concurrency settings and how default actor isolation changes migration ergonomics. Useful when staging strict concurrency adoption without immediately annotating every legacy declaration.
- [Sparkle: Distribution apps in- and out of the Mac App Store - SwiftLee](https://www.avanderlee.com/xcode/sparkle-distribution-apps-in-and-out-of-the-mac-app-store) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-30T09:43:46+00:00`
  **NeKI brief:** Explains integrating Sparkle updates for macOS apps while retaining Mac App Store distribution, including signing and channel differences. It helps choose an update architecture that respects each distribution path’s constraints.
- [#Playground Macro: Running Code Snippets in Xcode's canvas - SwiftLee](https://www.avanderlee.com/swift/playground-macro-running-code-snippets-in-xcodes-canvas) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-24T07:08:46+00:00`
  **NeKI brief:** Demonstrates Xcode 26's #Playground macro for running named Swift snippets in the canvas and navigating among multiple experiments.
- [Adding Icon Composer icons to Xcode](https://useyourloaf.com/blog/adding-icon-composer-icons-to-xcode) — Use Your Loaf · article catalogue
  **Published:** `2025-06-23T10:32:36+01:00`
  **NeKI brief:** Shows importing Icon Composer output into Xcode asset workflows. Use it when app-icon variants need a repeatable handoff from design composition to a buildable asset catalog.
- [Default Actor Isolation in Swift 6.2 - SwiftLee](https://www.avanderlee.com/concurrency/default-actor-isolation-in-swift-6-2) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-06-16T08:24:57+00:00`
  **NeKI brief:** Shows how Swift 6.2 default actor isolation changes unannotated code and how to opt into it during migration. The examples clarify the convenience gained and the explicit Sendable or nonisolated work still required.
- [WWDC 2025: What's new for the Apple community?](https://www.createwithswift.com/wwdc-2025-whats-new-for-the-apple-community) — Create with Swift · article catalogue
  **Published:** `2025-06-13T13:57:48.000Z`
  **NeKI brief:** Surveys WWDC 2025 changes across Liquid Glass, Icon Composer, accessibility, Apple Intelligence, Xcode, Swift, and SwiftUI. Use the cross-topic index to identify follow-up implementation areas, then consult authoritative session documentation.
- [Crafting Liquid Glass app icons with Icon Composer](https://www.createwithswift.com/crafting-liquid-glass-app-icons-with-icon-composer) — Create with Swift · article catalogue
  **Published:** `2025-06-12T13:11:29.000Z`
  **NeKI brief:** Walks through creating Liquid Glass-compatible app icons with Icon Composer. Use it when adapting assets for the new system treatment and validating how layers, materials, and icon output render in context.
- [Opting your app out of the Liquid Glass redesign with Xcode 26 – Donny Wals](https://www.donnywals.com/opting-your-app-out-of-the-liquid-glass-redesign-with-xcode-26) — Donny Wals · article catalogue
  **Published:** `2025-06-10T08:46:38+00:00`
  **NeKI brief:** Explains the Xcode 26 compatibility option for temporarily opting an app out of Liquid Glass styling. Use it to plan a staged visual migration, not as a long-term substitute for testing the redesigned system components.
- [Setting default actor isolation in Xcode 26 – Donny Wals](https://www.donnywals.com/setting-default-actor-isolation-in-xcode-26) — Donny Wals · article catalogue
  **Published:** `2025-06-10T08:00:12+00:00`
  **NeKI brief:** Shows configuring default actor isolation in Xcode 26 and the resulting compiler assumptions. Useful for making concurrency policy explicit at project scope instead of annotating declarations reactively.
- [Creating Xcode source editor extensions](https://www.createwithswift.com/creating-xcode-source-editor-extensions) — Create with Swift · article catalogue
  **Published:** `2025-05-23T14:00:01.000Z`
  **NeKI brief:** Walks through developing and distributing Xcode source editor extensions. Use it to add focused editor automation and understand the packaging, command, and distribution requirements.
- [Enabling upcoming feature flags in an SPM package – Donny Wals](https://www.donnywals.com/enabling-upcoming-feature-flags-in-an-spm-package) — Donny Wals · article catalogue
  **Published:** `2025-05-19T07:43:57+00:00`
  **NeKI brief:** SwiftPM settings can enable evolution feature flags before a language mode ships, allowing controlled experiments while risking CI divergence if package and compiler versions differ.
- [Exploring creative coding with Swift and SwiftUI](https://www.createwithswift.com/exploring-creative-coding-with-swift-and-swiftui) — Create with Swift · article catalogue
  **Published:** `2025-05-16T14:27:16.000Z`
  **NeKI brief:** Explores creative coding with Swift and SwiftUI through layered computational art techniques. Use it to connect declarative view composition with procedural visuals and interactive experimentation.
- [Testing push notifications on the iOS simulator - SwiftLee](https://www.avanderlee.com/workflow/testing-push-notifications-ios-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-05-06T07:14:06+00:00`
  **NeKI brief:** Shows a local Mac workflow for sending test push payloads to the iOS simulator, including repeatable payload triggering for teammates. It shortens feedback cycles while preserving the need for device testing of production delivery.
- [Re-indent selected code in Xcode](https://nilcoalescing.com/blog/ReindentSelectedCodeInXcode) — Nil Coalescing · article catalogue
  **Published:** `2025-05-02`
  **NeKI brief:** Xcode's editor command re-indents only the selected code, applying the current language and indentation rules without formatting unrelated lines. It is a small but practical workflow for repairing generated or conflict-resolved source safely.
- [Format long parameter lists into separate lines in Xcode](https://nilcoalescing.com/blog/FormatLongParameterListsIntoSeparateLinesInXcode) — Nil Coalescing · article catalogue
  **Published:** `2025-05-02`
  **NeKI brief:** Shows Xcode formatting support for breaking long parameter lists into readable lines. Useful for keeping generated or refactored Swift declarations reviewable without manual whitespace churn.
- [Embedding a custom font into a macOS app bundle](https://nilcoalescing.com/blog/EmbeddingACustomFontIntoAMacOSAppBundle) — Nil Coalescing · article catalogue
  **Published:** `2025-04-30`
  **NeKI brief:** Embedding a custom font requires bundling the resource and registering it with the app process before use. The macOS workflow is useful for diagnosing fonts that work in development but disappear in packaged builds.
- [My Hopes for Xcode](https://fatbobman.com/en/posts/my-hopes-for-xcode) — Fatbobman · article catalogue
  **Published:** `2025-04-16T14:30:00.000Z`
  **NeKI brief:** Argues for six directions in Xcode's evolution, including stronger Swift Package Manager support, better project organization, a more open plugin model, AI tooling, and cloud services.
- [New in Swift 6.1: Test Scoping Traits](https://www.pointfree.co/blog/posts/169-new-in-swift-6-1-test-scoping-traits) — Point-Free · article catalogue
  **Published:** `2025-04-02T00:00:00Z`
  **NeKI brief:** Explains Swift 6.1 Test Scoping Traits as a mechanism for controlling test context before and after execution. Use it when suite-level fixtures must remain isolated under concurrent Swift Testing runs.
- [See all parameter permutations in code completion in Xcode 15](https://nilcoalescing.com/blog/ParameterPermutationsInXcode15Autocomplete) — Nil Coalescing · article catalogue
  **Published:** `2025-03-31`
  **NeKI brief:** Xcode 15 code completion can expose parameter permutations for overloaded or labeled APIs, reducing trial-and-error when constructing calls. Follow it for a small tooling workflow that improves correctness at the call site.
- [Filtering logs in Xcode 15](https://nilcoalescing.com/blog/FilteringLogsInXcode15) — Nil Coalescing · article catalogue
  **Published:** `2025-03-31`
  **NeKI brief:** Xcode 15's console predicates filter logs by subsystem, category, process, or message content, making noisy concurrent output actionable. The workflow helps isolate lifecycle and networking diagnostics without changing production logging code.
- [Access colors and images from asset catalog via static properties in Xcode 15](https://nilcoalescing.com/blog/Xcode15Assets) — Nil Coalescing · article catalogue
  **Published:** `2025-03-21`
  **NeKI brief:** Reviews Xcode 15 asset-catalog changes and their impact on app resources. Useful for auditing asset pipelines when adopting newer simulator, color, and symbol tooling.
- [Check localizable strings with the accented pseudolanguage in Xcode](https://nilcoalescing.com/blog/CheckLocalizableStringsWithAccentedPseudolanguage) — Nil Coalescing · article catalogue
  **Published:** `2025-03-21`
  **NeKI brief:** Shows using Xcode's accented pseudolanguage to expose missing or hard-coded localization strings. Follow it as a practical UI test pass before translation review, especially for text assembled across multiple views.
- [Preview SwiftUI views with bindings using @Previewable](https://nilcoalescing.com/blog/PreviewSwiftUIViewsWithBindings) — Nil Coalescing · article catalogue
  **Published:** `2025-03-04`
  **NeKI brief:** Shows how Xcode 16's @Previewable macro supplies local mutable state so SwiftUI previews can exercise views that require bindings.
- [Testing remote push notifications on iOS simulator](https://nilcoalescing.com/blog/TestingRemotePushOniOSSimulator) — Nil Coalescing · article catalogue
  **Published:** `2025-03-03`
  **NeKI brief:** Explains the Xcode 14 simulator device-token support for remote push testing, including obtaining a token and sending server payloads without a physical device, .apns fixture, or simctl push command.
- [What’s new in Swift 6.1? – Donny Wals](https://www.donnywals.com/whats-new-in-swift-6-1) — Donny Wals · article catalogue
  **Published:** `2025-02-27T13:24:04+00:00`
  **NeKI brief:** Summarizes the smaller Swift 6.1 release in Xcode 16.3, including TaskGroup behavior and imported-member visibility changes.
- [Testing SceneStorage state persistence in Xcode](https://nilcoalescing.com/blog/TestingSceneStorageStatePersistenceInXcode) — Nil Coalescing · article catalogue
  **Published:** `2025-02-19`
  **NeKI brief:** Describes a repeatable simulator sequence for testing SceneStorage restoration: background the app, terminate or relaunch it, and verify state after scene recreation. The workflow avoids false positives from merely navigating away within one process.
- [Set supported platforms in file target membership options in Xcode](https://nilcoalescing.com/blog/SetSupportedPlatformsInFileTargetMembershipOptionsInXcode) — Nil Coalescing · article catalogue
  **Published:** `2025-02-19`
  **NeKI brief:** Xcode target membership can specify supported platforms per file, allowing shared projects to keep platform-specific implementations close together. The workflow is useful for diagnosing accidental compilation on an unsupported SDK.
- [Swift 6: What’s New and How to Migrate](https://www.avanderlee.com/concurrency/swift-6-migrating-xcode-projects-packages) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-17T08:53:56+00:00`
  **NeKI brief:** Explains the goals and major changes of Swift 6 and lays out an incremental migration path for Xcode projects and Swift packages.
- [Creating CarPlay apps within a SwiftUI app lifecycle](https://www.createwithswift.com/creating-carplay-apps-within-a-swiftui-app-lifecyle) — Create with Swift · article catalogue
  **Published:** `2025-02-13T14:00:03.000Z`
  **NeKI brief:** Explains integrating a CarPlay scene into a SwiftUI application's lifecycle and scene configuration. Useful when the phone UI and vehicle experience share models but require distinct connection boundaries.
- [How to develop an app for iOS](https://www.avanderlee.com/swiftui/how-to-develop-an-app-for-ios) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-02-11T08:52:36+00:00`
  **NeKI brief:** Provides a staged path from installing Xcode and choosing a project structure through building, testing, and distributing an iOS app. It is useful as a newcomer roadmap, not as a substitute for framework-specific references.
- [RocketSim 13.0: Builds Apps Faster - SwiftLee](https://www.avanderlee.com/xcode/rocketsim-simulator-tool) — Antoine van der Lee articles · article catalogue
  **Published:** `2025-01-20T13:39:25+00:00`
  **NeKI brief:** Catalogues RocketSim features such as quick builds, touch recordings, device frames, and simulator controls. The link is useful for deciding which repetitive Simulator tasks can be moved into a faster development utility.
- [Is 2025 the year to fully adopt Swift 6? – Donny Wals](https://www.donnywals.com/is-2025-the-year-to-fully-adopt-swift-6) — Donny Wals · article catalogue
  **Published:** `2025-01-09T15:02:54+00:00`
  **NeKI brief:** Full Swift 6 adoption is framed as a staged team decision: enable diagnostics, budget isolation fixes, and align dependencies before strict mode turns warnings into blocking errors.
- [Swift Tutorials: Learn Swift with Easy-to-Follow Code Examples](https://www.avanderlee.com/swift/swift-tutorials-learn-swift-code-examples) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-12-23T09:17:18+00:00`
  **NeKI brief:** Organizes Swift learning around language fundamentals, testing, concurrency, and UI examples, linking concepts to progressively larger exercises. The index is useful for routing a learner to the next missing prerequisite rather than repeating beginner material.
- [The power of previews in Xcode | Swift with Majid](https://swiftwithmajid.com/2024/11/26/the-power-of-previews-in-xcode) — Swift with Majid · article catalogue
  **Published:** `2024-11-26T00:00:00+00:00`
  **NeKI brief:** Builds reusable Xcode preview environments for SwiftUI and UIKit by combining previewable state with PreviewModifier-based setup.
- [How to automatically update build and version numbers in your app using Fastlane](https://www.polpiella.dev/bump-numbers-ci-cd) — Pol Piella · article catalogue
  **Published:** `2024-10-30T00:00:00.000Z`
  **NeKI brief:** Fastlane can derive and write build and version numbers during CI, keeping App Store submissions monotonically identifiable without manual Xcode edits. The workflow separates marketing-version policy from automated build increments.
- [Using PreviewModifier for Quick Xcode Previews | Swiftjective-C](https://swiftjectivec.com/Making-Xcode-Previews-Faster-With-PreviewModifier-in-SwiftUI) — Swiftjective-C · article catalogue
  **Published:** `2024-09-30T00:00:00-05:00`
  **NeKI brief:** Uses PreviewModifier to share expensive fixture setup, trading a small abstraction for faster and more consistent Xcode previews.
- [Building a 3D experience in visionOS: Windows](https://www.createwithswift.com/building-a-3d-experience-in-visionos-windows) — Create with Swift · article catalogue
  **Published:** `2024-09-17T13:00:05.000Z`
  **NeKI brief:** Builds a visionOS window scene, distinguishing ordinary window placement from volumes and immersive spaces in a spatial app architecture.
- [Point-Free is Xcode 16 ready](https://www.pointfree.co/blog/posts/152-point-free-is-xcode-16-ready) — Point-Free · article catalogue
  **Published:** `2024-09-12T00:00:00Z`
  **NeKI brief:** Xcode compatibility work across Point-Free libraries demonstrates why beta SDK validation and rapid dependency releases belong in an open-source maintenance workflow. The announcement is a routing lead for checking concrete compiler and framework fixes.
- [How to use EditorConfig files in Xcode](https://www.polpiella.dev/xcode-editor-config) — Pol Piella · article catalogue
  **Published:** `2024-08-22T00:00:00.000Z`
  **NeKI brief:** Configures Xcode editor behavior and project-level preferences for a consistent development environment. Useful for reducing setup drift across a team without encoding personal choices in application source.
- [Setting the Swift Language mode for an SPM Package – Donny Wals](https://www.donnywals.com/setting-the-swift-language-mode-for-an-spm-package) — Donny Wals · article catalogue
  **Published:** `2024-08-21T17:59:32+00:00`
  **NeKI brief:** An SPM package's tools version and swiftLanguageModes determine which compiler rules apply, allowing staged Swift 6 adoption but risking inconsistent settings across package targets.
- [Disabling Xcode Asset Symbol Generation](https://useyourloaf.com/blog/disabling-xcode-asset-symbol-generation) — Use Your Loaf · article catalogue
  **Published:** `2024-08-19T11:34:59+01:00`
  **NeKI brief:** Explains Xcode 16’s asset-catalog setting that disables generated Swift and Objective-C image/color symbols, especially for Swift Packages inheriting project settings. It clarifies the trade-off between compiler-checked asset names and compatibility with existing string-based access.
- [How to automatically detect memory leaks on CI/CD using UI tests](https://www.polpiella.dev/automatically-detect-memory-leaks-using-ui-tests) — Pol Piella · article catalogue
  **Published:** `2024-08-07T00:00:00.000Z`
  **NeKI brief:** Uses XCTMemoryMetric with xcodebuild’s enablePerformanceTestsDiagnostics flag to emit memory graphs for failed UI tests on physical devices, providing a CI-oriented workflow for detecting regressions without simulator-only evidence.
- [Unobtrusive and testable issue reporting](https://www.pointfree.co/blog/posts/147-unobtrusive-and-testable-issue-reporting) — Point-Free · article catalogue
  **Published:** `2024-07-23T00:00:00Z`
  **NeKI brief:** Designs issue reporting as an unobtrusive, testable dependency rather than a global crash or alert path. Useful for collecting actionable diagnostics while keeping user-facing reporting separate from feature logic.
- [Test iOS build from production Xcode on beta iOS simulators](https://nilcoalescing.com/blog/TestIOSBuildFromProductionXcodeOnBetaIOSSimulators) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Testing a production Xcode build on beta simulators separates app compatibility from adopting an unfinished toolchain. The workflow is useful for catching OS regressions while keeping release builds reproducible.
- [Check if two values of type Any are equal](https://nilcoalescing.com/blog/CheckIfTwoValuesOfTypeAnyAreEqual) — Nil Coalescing · article catalogue
  **Published:** `2024-07-14`
  **NeKI brief:** Comparing two Any values requires recovering equatable type information at runtime, with clear limits for heterogeneous values. The article helps avoid false assumptions when designing type-erased data structures.
- [Using PreviewModifier to build a previewing environment – Donny Wals](https://www.donnywals.com/using-previewmodifier-to-build-a-previewing-environment) — Donny Wals · article catalogue
  **Published:** `2024-07-10T18:18:01+00:00`
  **NeKI brief:** Uses PreviewModifier to centralize mock-data setup and other reusable dependencies for richer Xcode preview environments.
- [Inspect network traffic using the Xcode Simulator](https://www.avanderlee.com/xcode/inspect-network-traffic-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-07-08T23:00:00+00:00`
  **NeKI brief:** Compares ways to inspect Simulator network traffic, including proxy configuration and request visibility during development. The workflow helps identify malformed requests, unexpected payloads, and performance problems before server-side investigation.
- [Xcode Explicitly Built Modules](https://useyourloaf.com/blog/xcode-explicitly-built-modules) — Use Your Loaf · article catalogue
  **Published:** `2024-07-01T11:16:37+01:00`
  **NeKI brief:** Describes Xcode 16’s experimental explicit Swift module builds: Xcode discovers the import graph, builds ready dependencies ahead of targets, and can share modules with the debugger. It is a build-time experiment to measure rather than an unconditional speed fix.
- [Mixing colors in SwiftUI and Xcode 16 – Donny Wals](https://www.donnywals.com/mixing-colors-in-swiftui-and-xcode-16) — Donny Wals · article catalogue
  **Published:** `2024-06-18T18:28:22+00:00`
  **NeKI brief:** Introduces the SwiftUI color-mixing API available with Xcode 16 for blending a base color with another color on iOS 18 and macOS 15.
- [Getting started with Swift Testing](https://www.polpiella.dev/swift-testing) — Pol Piella · article catalogue
  **Published:** `2024-06-12T00:00:00.000Z`
  **NeKI brief:** Introduces Swift Testing in the Swift 6 toolchain, then maps representative XCTest cases to the macro-based test and expectation APIs.
- [@Previewable: Dynamic SwiftUI Previews Made Easy](https://www.avanderlee.com/swiftui/previewable-macro-usage-in-previews) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-06-11T07:39:09+00:00`
  **NeKI brief:** Explains how @Previewable works in Xcode 16 and uses it to make SwiftUI previews interactive without adding preview-only state to production views.
- [Modern logging with the OSLog framework in Swift – Donny Wals](https://www.donnywals.com/modern-logging-with-the-oslog-framework-in-swift) — Donny Wals · article catalogue
  **Published:** `2024-06-07T07:22:51+00:00`
  **NeKI brief:** OSLog categories and privacy annotations make production logs searchable without exposing sensitive values, turning logging into an operational interface rather than debug print output.
- [Swift Package Manager framework creation in Xcode - SwiftLee](https://www.avanderlee.com/swift/creating-swift-package-manager-framework) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-06-04T08:10:16+00:00`
  **NeKI brief:** Creates a Swift package in Xcode and covers Package.swift configuration, platform requirements, dependencies, and local development-package workflows.
- [Before WWDC 2024 - The Future Potential and Real Challenges of SwiftData](https://fatbobman.com/en/posts/before-wwdc-2024-swiftdata) — Fatbobman · article catalogue
  **Published:** `2024-05-29T00:12:00.000Z`
  **NeKI brief:** The pre-WWDC survey identifies SwiftData's missing capabilities and rough edges from real projects, turning feature requests into concrete evaluation criteria. Follow it to compare expectations with later framework changes.
- [Xcode Build Insights: Keep track of project compilation times - SwiftLee](https://www.avanderlee.com/xcode/xcode-build-insights-keep-track-of-project-compilation-times) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-05-07T11:18:19+00:00`
  **NeKI brief:** Demonstrates Xcode Build Insights for recording compilation times and locating expensive targets or files. Useful when turning an anecdotal slow-build complaint into measurable hotspots and prioritised refactoring work.
- [Testing your app's accessibility with UI Tests](https://www.createwithswift.com/testing-your-apps-accessibility-ui-tests) — Create with Swift · article catalogue
  **Published:** `2024-04-30T13:09:42.000Z`
  **NeKI brief:** Demonstrates accessibility assertions in XCTest UI tests by querying accessibility labels, traits, and values, turning VoiceOver-facing semantics into repeatable regression checks alongside normal interaction flows.
- [Solve Missing API declaration using required reason (ITMS-91053)](https://www.avanderlee.com/xcode/missing-api-declaration-required-reason-itms-91053) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-04-30T08:39:33+00:00`
  **NeKI brief:** Explains ITMS-91053 required-reason API failures and maps affected APIs to the privacy manifest declarations App Store validation expects. Useful for diagnosing archive rejection without guessing at unrelated project settings.
- [Using server-side Swift for machine learning processing](https://www.createwithswift.com/using-server-side-swift-machine-learning-processing) — Create with Swift · article catalogue
  **Published:** `2024-04-18T14:00:32.000Z`
  **NeKI brief:** Builds a Vapor server route that loads a Core ML model, performs classification, and serves a Swift client. Follow it when deciding whether inference belongs on-device or behind a Swift backend boundary.
- [Enabling upcoming feature flags for Swift using Xcode](https://www.donnywals.com/how-to-use-experimental-swift-versions-and-features-in-xcode) — Donny Wals · article catalogue
  **Published:** `2024-04-18T10:46:09+00:00`
  **NeKI brief:** Xcode can opt a target into experimental Swift features for controlled evaluation, but such flags must stay isolated from production assumptions and CI toolchain guarantees.
- [Xcode Bookmarks](https://useyourloaf.com/blog/xcode-bookmarks) — Use Your Loaf · article catalogue
  **Published:** `2024-04-01T10:44:32+01:00`
  **NeKI brief:** Explains Xcode 15 bookmarks for retaining source annotations and saved search queries as navigable project references.
- [SwiftUI Views and @MainActor](https://fatbobman.com/en/posts/swiftui-views-and-mainactor) — Fatbobman · article catalogue
  **Published:** `2024-03-28T00:12:00.000Z`
  **NeKI brief:** Explains SwiftUI View isolation and MainActor behavior under modern Swift concurrency. Useful for understanding why view code can interact with UI state safely while model work belongs elsewhere.
- [How to make sure your CI pipelines are always up to date? – Donny Wals](https://www.donnywals.com/how-to-make-sure-your-ci-pipelines-are-always-up-to-date) — Donny Wals · article catalogue
  **Published:** `2024-03-12T14:45:16+00:00`
  **NeKI brief:** Keeping CI current requires treating toolchain and action versions as maintained dependencies, with scheduled review preventing a release-day upgrade surprise.
- [Building with nightly Swift toolchains on macOS – Ole Begemann](https://oleb.net/2024/swift-toolchains) — Ole Begemann · article catalogue
  **Published:** `2024-03-05T18:54:44Z`
  **NeKI brief:** Compares ways to select nightly Swift toolchains on macOS and calls out caveats around Xcode, swift.org snapshots, and command-line selection. Use it when reproducing compiler behavior outside the default stable toolchain.
- [How the Swift compiler knows that DispatchQueue.main implies @MainActor – Ole Begemann](https://oleb.net/2024/dispatchqueue-mainactor) — Ole Begemann · article catalogue
  **Published:** `2024-02-29T18:54:47Z`
  **NeKI brief:** Traces the compiler attribute that lets DispatchQueue.main.async closures satisfy @MainActor isolation, linking source behavior to Swift compiler implementation. It helps explain why some legacy GCD code type-checks while similar queues do not.
- [Automating app releases for multiple platforms with Xcode Cloud](https://www.polpiella.dev/cross-platform-app-releases-with-xcode-cloud) — Pol Piella · article catalogue
  **Published:** `2024-02-14T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud workflows can build and distribute multiple platform targets from shared actions, with environment variables and signing settings kept per product. The setup reduces manual release drift but requires explicit artifact and credential separation.
- [Xcode Console and Unified Logging](https://useyourloaf.com/blog/xcode-console-and-unified-logging) — Use Your Loaf · article catalogue
  **Published:** `2024-02-12T10:19:16+00:00`
  **NeKI brief:** Uses Xcode's console and unified logging tools to inspect structured messages, metadata, and privacy behavior. Useful for debugging without leaving ad-hoc print statements in production paths.
- [Disabling Core Data CloudKit Logging](https://useyourloaf.com/blog/disabling-core-data-cloudkit-logging) — Use Your Loaf · article catalogue
  **Published:** `2024-02-05T13:17:02+00:00`
  **NeKI brief:** Shows how to reduce noisy Core Data and CloudKit logging during development while retaining actionable diagnostics. Useful for separating persistence debugging from unrelated framework chatter.
- [App Preview Videos Capturing using the Xcode simulator - SwiftLee](https://www.avanderlee.com/workflow/capture-ios-simulator-video-app-preview) — Antoine van der Lee articles · article catalogue
  **Published:** `2024-02-04T12:26:16+00:00`
  **NeKI brief:** Examines Create App Preview videos using App Store Connect's required specifications without the need of conversions using tools like ffmpeg. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Debug for visionOS using Xcode simulator visualizations](https://www.createwithswift.com/debug-visionos-using-xcode-simulator-visualizations) — Create with Swift · article catalogue
  **Published:** `2024-01-30T14:00:21.000Z`
  **NeKI brief:** Uses Xcode visionOS Simulator visualizations to inspect spatial layout, anchors, and interaction regions. Useful for diagnosing immersive UI when ordinary screenshots hide the 3D relationships.
- [Mobile DevOps for Enterprise that Just Works](https://blog.jacobstechtavern.com/p/mobile-devops-for-enterprise-that) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2024-01-15T17:05:49.645Z`
  **NeKI brief:** Maps enterprise mobile delivery across setup, infrastructure, build speed, and permission management. Use it to frame which operational constraints a mobile CI/CD system must solve before selecting tools or automating a workflow.
- [Enable upcoming Swift features](https://www.polpiella.dev/enable-upcoming-swift-features-in-spm) — Pol Piella · article catalogue
  **Published:** `2023-12-13T00:00:00.000Z`
  **NeKI brief:** SwiftPM can opt into upcoming language features through compiler settings, allowing a package to test migration work before a feature becomes default. The trade-off is pinning toolchains and documenting which targets share the experimental mode.
- [Symbolicate crash logs with Xcode - SwiftLee](https://www.avanderlee.com/xcode/symbolicate-crash-logs-reports) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-12-12T08:35:59+00:00`
  **NeKI brief:** Explains symbolication by matching a crash report with the exact archive's dSYM, then locating the original Swift call site. Useful when diagnosing release-only crashes whose addresses are otherwise unreadable.
- [Localization in Xcode 15](https://blog.jacobstechtavern.com/p/localisation-in-xcode-15) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2023-12-11T17:15:35.444Z`
  **NeKI brief:** Explains localization changes in Xcode 15 and the failure mode where keys appear instead of translated strings. Follow it when auditing string catalogs and build-resource configuration during an Xcode migration.
- [How to import Swift macros without using Swift Package Manager](https://www.polpiella.dev/binary-swift-macros) — Pol Piella · article catalogue
  **Published:** `2023-11-29T00:00:00.000Z`
  **NeKI brief:** Builds binary Swift macros and discusses packaging compiler plugins for consumers. Useful when distributing macro implementations without exposing source, while accounting for toolchain and platform compatibility.
- [Mastering Preview macro in Swift | Swift with Majid](https://swiftwithmajid.com/2023/10/17/mastering-preview-macro-in-swift) — Swift with Majid · article catalogue
  **Published:** `2023-10-17T00:00:00+00:00`
  **NeKI brief:** Introduces Swift's preview macro for rendering SwiftUI and UIKit components in Xcode. Useful for replacing PreviewProvider boilerplate while preserving representative preview states.
- [Adding an Info.plist file to a Swift executable](https://www.polpiella.dev/info-plist-swift-cli) — Pol Piella · article catalogue
  **Published:** `2023-10-11T00:00:00.000Z`
  **NeKI brief:** Shows a Swift command-line tool reading and modifying Info.plist data. Useful for build and release automation that needs typed manipulation instead of brittle shell text substitutions.
- [Replacing IBDesignable with Xcode Previews](https://useyourloaf.com/blog/replacing-ibdesignable-with-xcode-previews) — Use Your Loaf · article catalogue
  **Published:** `2023-10-09T13:41:35+01:00`
  **NeKI brief:** Replaces IBDesignable previews with Xcode previews for UIKit views, shortening visual iteration without Interface Builder rendering. Useful during incremental UIKit-to-SwiftUI tooling modernization.
- [Exploring CoreData - From Data Model Creation to Managed Object Instances](https://fatbobman.com/en/posts/from-data-model-construction-to-managed-object-instances-in-core-data) — Fatbobman · article catalogue
  **Published:** `2023-09-19T00:20:00.000Z`
  **NeKI brief:** Core Data's model, coordinator, context, and managed-object layers form a lifecycle pipeline rather than a single database API. Tracing those boundaries helps diagnose context faults, unsaved changes, and object access on the wrong queue.
- [Generated Asset Catalog Symbols in Objective-C | Swiftjective-C](https://swiftjectivec.com/Generated-Asset-Symbols-Objective-C) — Swiftjective-C · article catalogue
  **Published:** `2023-09-14T00:00:00-05:00`
  **NeKI brief:** Generated asset symbols make asset names compile-time references in Objective-C, reducing string typos while requiring the generated interface to stay aligned with catalog changes.
- [Xcode 15: Automated accessibility audits](https://www.polpiella.dev/xcode-15-automated-accessibility-audits) — Pol Piella · article catalogue
  **Published:** `2023-08-30T00:00:00.000Z`
  **NeKI brief:** Shows enabling Xcode 15 accessibility audits in UI tests to detect missing labels, clipped text, contrast failures, and Dynamic Type gaps. It turns an interactive audit into repeatable regression coverage during the UI test flow.
- [Xcode Debug Console Tour: Exploring All Options - SwiftLee](https://www.avanderlee.com/xcode/xcode-debug-console) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-08-08T08:28:45+00:00`
  **NeKI brief:** Tours Xcode's debug console commands, expression evaluation, and output controls for inspecting a running process. Useful for choosing lightweight runtime probes before adding permanent logging or altering code.
- [Localization testing in Xcode - SwiftLee](https://www.avanderlee.com/xcode/localization-testing-in-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-08-01T07:08:07+00:00`
  **NeKI brief:** Configures Xcode schemes and previews to test localized strings, right-to-left layouts, and longer translations. Useful for finding truncation and layout assumptions before translators or users expose them.
- [OSLog and Unified logging as recommended by Apple - SwiftLee](https://www.avanderlee.com/debugging/oslog-unified-logging) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-07-18T07:50:36+00:00`
  **NeKI brief:** Sets up OSLog categories and privacy-aware interpolation, then uses Console and Instruments to inspect signposts and messages. Useful for production diagnostics without leaking sensitive values or flooding logs.
- [Bookmark in Xcode 15 | Sarunw](https://sarunw.com/posts/bookmark-in-xcode15) — Sarunw · article catalogue
  **Published:** `2023-07-06`
  **NeKI brief:** Introduces Xcode 15 bookmarks, including naming and grouping entries in the Bookmarks navigator. This is a lightweight navigation workflow for recurring code locations that avoids scattering temporary comments through a project.
- [SwiftUI’s Bindable property wrapper explained – Donny Wals](https://www.donnywals.com/swiftuis-bindable-property-wrapper-explained) — Donny Wals · article catalogue
  **Published:** `2023-06-30T08:15:47+00:00`
  **NeKI brief:** @Bindable creates bindings into an observable model from a view that does not own it, avoiding copied state while making the model's lifetime explicit.
- [#Preview SwiftUI Views using Macros - SwiftLee](https://www.avanderlee.com/xcode/preview-swiftui-uikit-appkit-views) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-27T07:35:07+00:00`
  **NeKI brief:** Uses the #Preview macro to render SwiftUI, UIKit, and AppKit views, including wrapper setup for controller-based components. Useful for shortening visual feedback loops across mixed UI stacks.
- [Understanding mergeable libraries](https://www.polpiella.dev/understanding-mergeable-libraries) — Pol Piella · article catalogue
  **Published:** `2023-06-21T00:00:00.000Z`
  **NeKI brief:** Mergeable libraries change how Xcode can combine framework code into an app binary. The article is useful for evaluating launch and distribution trade-offs, while checking binary size and debugging implications per target.
- [Xcode Bookmarks: Save code landmarks & organize tasks](https://www.avanderlee.com/xcode/bookmarks-navigator) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-20T07:36:03+00:00`
  **NeKI brief:** Uses Xcode bookmarks to mark code landmarks and group follow-up work independently of source comments. Useful for maintaining a navigable review queue without leaving temporary TODO clutter in production files.
- [Access Images and Colors with Enum in Xcode 15 | Sarunw](https://sarunw.com/posts/swift-symbols-for-asset-catalog) — Sarunw · article catalogue
  **Published:** `2023-06-19`
  **NeKI brief:** Shows Xcode 15's generated Swift symbols for asset-catalog images and colors, contrasting the feature with R.swift and SwiftGen. Strongly typed resource access removes string lookups while naming conventions become part of the build contract.
- [Xcode Cloud: Generating and translating TestFlight test notes automatically](https://www.polpiella.dev/setting-testflight-test-notes-for-xcode-cloud-builds) — Pol Piella · article catalogue
  **Published:** `2023-06-09T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud automation generates localized TestFlight test notes through build metadata and APIs. It is useful for treating release communication as pipeline output, with authentication and locale mapping kept outside app code.
- [Little big improvements in Xcode 15 | Sarunw](https://sarunw.com/posts/little-big-improvements-xcode15) — Sarunw · article catalogue
  **Published:** `2023-06-09`
  **NeKI brief:** Collects practical Xcode 15 improvements across editing, previews, and debugging. Useful as a toolchain-upgrade checklist for changes that improve workflow without touching runtime code.
- [How to preview UIViewController in Xcode Previews | Sarunw](https://sarunw.com/posts/xcode-previews-with-uiviewcontroller) — Sarunw · article catalogue
  **Published:** `2023-06-08`
  **NeKI brief:** Wraps a UIViewController in UIViewControllerRepresentable so programmatic or storyboard controllers can render in Xcode Previews. The helper and storyboard-loading variants make UIKit previewability incremental rather than requiring a SwiftUI rewrite.
- [What’s the difference between Macros and property wrappers? – Donny Wals](https://www.donnywals.com/whats-the-difference-between-macros-and-property-wrappers) — Donny Wals · article catalogue
  **Published:** `2023-06-06T19:54:04+00:00`
  **NeKI brief:** Macros generate or transform declarations at compile time, whereas property wrappers mediate storage and access; they solve different extension points despite similar syntax.
- [Xcode Previews with UIKit and AppKit in Xcode 15 | Sarunw](https://sarunw.com/posts/xcode-previews-with-uikit-appkit-in-xcode-15) — Sarunw · article catalogue
  **Published:** `2023-06-06`
  **NeKI brief:** Explains Xcode 15's UIKit and AppKit preview support through UIViewRepresentable and UIViewControllerRepresentable wrappers. The same bridge lets teams preview existing imperative components while keeping production ownership in UIKit or AppKit.
- [How to preview UIView in Xcode Previews | Sarunw](https://sarunw.com/posts/xcode-previews-with-uiview) — Sarunw · article catalogue
  **Published:** `2023-06-05`
  **NeKI brief:** Demonstrates previewing a programmatically built UIView via UIViewRepresentable and notes lifecycle caveats around construction. This provides a focused visual feedback loop for UIKit components without adding an Interface Builder representation.
- [Find Callers of methods or variables in Xcode | Sarunw](https://sarunw.com/posts/xcode-callers) — Sarunw · article catalogue
  **Published:** `2023-05-22`
  **NeKI brief:** Uses Xcode's Call Hierarchy to inspect callers of methods, functions, or variables and trace usage through a codebase. It is a practical impact-analysis step before changing APIs or removing supposedly unused behavior.
- [Xcode Previews: What is it, and how to use it | Sarunw](https://sarunw.com/posts/xcode-previews) — Sarunw · article catalogue
  **Published:** `2023-05-04`
  **NeKI brief:** Walks through creating and opening Xcode Previews with PreviewProvider and the canvas, including preview variants and device context. It is a workflow reference for shortening visual iteration without changing runtime navigation.
- [Detecting if SwiftUI app is in Xcode Previews | Sarunw](https://sarunw.com/posts/detecting-xcode-previews) — Sarunw · article catalogue
  **Published:** `2023-05-02`
  **NeKI brief:** Detects Preview execution through Xcode's environment marker so preview-only setup or expensive integrations can be bypassed. Keep the branch scoped to tooling concerns; it should not become a substitute for dependency injection in app behavior.
- [PhotosPicker in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2023/04/25/photospicker-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2023-04-25T00:00:00+00:00`
  **NeKI brief:** Integrates PhotosPicker with SwiftUI while requesting selected assets asynchronously and respecting privacy authorization. Loading transferable data lazily avoids blocking the UI, but large images still require downsampling and cancellation.
- [Configure Launch screen in UIKit without Storyboard | Sarunw](https://sarunw.com/posts/launch-screen-without-storyboard) — Sarunw · article catalogue
  **Published:** `2023-04-25`
  **NeKI brief:** Uses the iOS 14 information-property-list launch-screen configuration to remove a UIKit storyboard dependency. The article is a practical migration checklist: move static launch appearance into plist keys, but keep runtime UI out of the launch screen contract.
- [Scheduling app releases with Xcode Cloud](https://www.polpiella.dev/scheduling-app-releases-with-xcode-cloud) — Pol Piella · article catalogue
  **Published:** `2023-04-19T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud scheduling coordinates release builds with App Store delivery windows. The guide is useful for separating build readiness from release approval, so automation does not bypass human checks for production distribution.
- [Deploying beta versions of your app to TestFlight and AppCenter using Xcode Cloud](https://www.polpiella.dev/how-to-deploy-beta-versions-of-your-app-to-testflight-and-appcenter-with-xcode-cloud) — Pol Piella · article catalogue
  **Published:** `2023-04-12T00:00:00.000Z`
  **NeKI brief:** This Xcode Cloud workflow distributes beta builds to TestFlight and App Center from one pipeline. Follow it to compare destination credentials, artifact handling and tester feedback loops without coupling them to source code.
- [How to Open using Rosetta in Xcode 14.3 | Sarunw](https://sarunw.com/posts/open-using-rosetta-in-xcode-14-3) — Sarunw · article catalogue
  **Published:** `2023-04-10`
  **NeKI brief:** Explains Xcode's Rosetta launch option for Apple-silicon Macs when simulator or binary tooling still depends on Intel translation. Treat it as a compatibility diagnostic with performance cost, not a default build setting.
- [Running Xcode on top of iPad - SwiftLee](https://www.avanderlee.com/xcode/running-xcode-on-top-of-ipad) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-04-01T06:08:36+00:00`
  **NeKI brief:** Explores using an iPad as a display or remote surface while Xcode runs on a Mac, noting input and performance limits. Useful for assessing mobile development setups before investing in hardware workflows.
- [Collecting Xcode Cloud metrics using webhooks](https://www.polpiella.dev/xcode-cloud-webhooks) — Pol Piella · article catalogue
  **Published:** `2023-03-29T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud webhooks can send build events to an external metrics collector. Use signed, idempotent ingestion with a durable event model, separating reporting failures from the CI workflow's actual build result.
- [Location Simulation in Xcode's Simulator - SwiftLee](https://www.avanderlee.com/workflow/location-simulation-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-03-28T07:33:04+00:00`
  **NeKI brief:** Configures custom GPX routes and location simulation in Xcode to exercise geofencing and map behavior. Useful for repeatable location tests that would be difficult to reproduce with manual device movement.
- [How to set Info.plist Values based on Build Configuration in Xcode | Sarunw](https://sarunw.com/posts/set-info-plist-value-per-build-configuration) — Sarunw · article catalogue
  **Published:** `2023-03-16`
  **NeKI brief:** Uses build-setting substitution and custom Info.plist entries to supply configuration-specific values. This keeps staging and production metadata out of source conditionals, but requires auditing generated plist output so missing substitutions fail visibly.
- [GitHub webhooks 🤝 Xcode Cloud](https://www.polpiella.dev/github-webhooks-and-xcode-cloud) — Pol Piella · article catalogue
  **Published:** `2023-03-15T00:00:00.000Z`
  **NeKI brief:** A GitHub webhook can initiate an Xcode Cloud build from a qualifying pull-request comment. Use authenticated event validation and narrowly defined trigger syntax, so comments cannot accidentally become a deployment control channel.
- [Performance testing in Swift using the XCTest framework | Swift with Majid](https://swiftwithmajid.com/2023/03/15/performance-testing-in-swift-using-xctest-framework) — Swift with Majid · article catalogue
  **Published:** `2023-03-15T00:00:00+00:00`
  **NeKI brief:** Builds XCTest performance measurements around repeatable blocks and baselines. Reliable results require controlled inputs and environment noise; a single fast run is not evidence of a regression fix.
- [How to whitelist files in .gitignore | Sarunw](https://sarunw.com/posts/whitelist-in-gitignore) — Sarunw · article catalogue
  **Published:** `2023-03-07`
  **NeKI brief:** Shows negation patterns in .gitignore for re-including a file beneath an ignored directory. The ordering detail is crucial: parent directories must be traversable, otherwise an apparently correct whitelist rule never reaches Git.
- [Managing multiple Xcode versions on CI using Fastlane](https://www.polpiella.dev/managing-xcode-installs-using-fastlane) — Pol Piella · article catalogue
  **Published:** `2023-03-01T00:00:00.000Z`
  **NeKI brief:** Fastlane can select the Xcode version used by CI before invoking build actions. Use an explicit version policy and image verification, keeping toolchain upgrades separate from ordinary application changes for reproducible builds.
- [How to change Command + Click behavior in Xcode | Sarunw](https://sarunw.com/posts/xcode-command-click-behavior) — Sarunw · article catalogue
  **Published:** `2023-03-01`
  **NeKI brief:** Configures Xcode's Command-click behavior to control whether symbols open definitions, documentation, or related navigation. This small workflow adjustment reduces accidental context switches during code review and source exploration.
- [Generating Images with Stable Diffusion on Apple Silicon with Core ML](https://www.createwithswift.com/generating-images-with-stable-diffusion-on-apple-silicon-with-core-ml) — Create with Swift · article catalogue
  **Published:** `2023-02-28T10:03:51.000Z`
  **NeKI brief:** Explores Stable Diffusion image generation on Apple Silicon through Core ML, Hugging Face models, command-line use, and Xcode integration. Useful for comparing local model workflows with hosted image APIs and understanding where model packaging enters an Apple-platform project.
- [How to Run code in Release build in Xcode | Sarunw](https://sarunw.com/posts/run-code-in-release-build-in-xcode) — Sarunw · article catalogue
  **Published:** `2023-02-28`
  **NeKI brief:** Runs an app with Xcode's Release configuration to expose optimization-only behavior and performance characteristics. Release diagnostics complement Debug testing, but stripped assertions and instrumentation mean failures need deliberate logging or profiling.
- [What's new in Xcode 14.3 and iOS 16.4 | Sarunw](https://sarunw.com/posts/whats-new-in-xcode-14_3-and-ios-16_4) — Sarunw · article catalogue
  **Published:** `2023-02-17`
  **NeKI brief:** Summarizes Xcode 14.3 and iOS 16.4 changes relevant to SwiftUI development. Useful as a versioned route into SDK additions and toolchain behavior when maintaining older deployment targets.
- [Xcode Multi-Cursor Editing](https://useyourloaf.com/blog/xcode-multi-cursor-editing) — Use Your Loaf · article catalogue
  **Published:** `2023-02-13T13:16:10+00:00`
  **NeKI brief:** Demonstrates Xcode’s column selection and Control-Shift-click multi-cursor editing, including keyboard-only expansion and escape to exit. It is a practical source-editing technique for applying the same identifier or declaration change across discontiguous lines.
- [ForEach Thought: Volume 1 | Swiftjective-C](https://swiftjectivec.com/ForEachThoughtVolume1) — Swiftjective-C · article catalogue
  **Published:** `2023-02-12T00:00:00-06:00`
  **NeKI brief:** Uses ChatGPT as a coding companion for a SwiftUI typewriter effect, alongside Xcode key mapping and bar-button observations. Follow it as an early example of targeted assistance that still requires developer-directed review.
- [Using App Store Connect API to trigger Xcode Cloud workflows](https://www.polpiella.dev/using-app-store-connect-api-to-trigger-xcode-cloud-workflows) — Pol Piella · article catalogue
  **Published:** `2023-02-08T00:00:00.000Z`
  **NeKI brief:** The App Store Connect API can start Xcode Cloud workflows programmatically. Use short-lived, least-privilege credentials and explicit workflow identifiers, treating API-triggered runs as auditable automation rather than hidden side effects.
- [Adding and Removing Swift Package dependencies in Xcode | Sarunw](https://sarunw.com/posts/managing-swift-package-in-xcode) — Sarunw · article catalogue
  **Published:** `2023-02-02`
  **NeKI brief:** Adds and removes Swift Package dependencies in Xcode, emphasizing package identity and target linkage so dependency changes remain reviewable.
- [Xcode Simulator Directories Exploration - SwiftLee](https://www.avanderlee.com/xcode/simulator-directories-access) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-01-31T08:45:38+00:00`
  **NeKI brief:** Maps Simulator application, data, and container directories and shows how to reach them from Finder or Terminal. Useful for inspecting persisted state and test artifacts without confusing device and host paths.
- [What is Info.plist in Xcode | Sarunw](https://sarunw.com/posts/what-is-info-plist) — Sarunw · article catalogue
  **Published:** `2023-01-31`
  **NeKI brief:** Explains Info.plist's role and location, helping diagnose configuration issues by distinguishing generated build settings from source-controlled project metadata.
- [Where is Info.plist in Xcode 13 | Sarunw](https://sarunw.com/posts/where-is-info-plist) — Sarunw · article catalogue
  **Published:** `2023-01-17`
  **NeKI brief:** Modern Xcode projects can generate Info.plist content from target settings, so a physical file may be absent while the app still receives a built plist. The distinction matters when diagnosing bundle metadata or migration scripts.
- [Xcode Cloud scripts: Fastlane and Cocoapods](https://www.polpiella.dev/xcode-cloud-scripts-fastlane-and-cocoapods) — Pol Piella · article catalogue
  **Published:** `2023-01-04T00:00:00.000Z`
  **NeKI brief:** Xcode Cloud CI scripts can install tools such as Fastlane and CocoaPods before build phases. Use pinned versions and deterministic setup, keeping scripts resilient to hosted-image changes and safe to rerun.
- [Managing multiple versions of Swift locally](https://www.polpiella.dev/managing-multiple-swift-versions-locally) — Pol Piella · article catalogue
  **Published:** `2022-12-21T00:00:00.000Z`
  **NeKI brief:** Explains installing and switching among multiple Swift toolchains and development snapshots on one machine. Use it when reproducing compiler-version behavior, testing migration paths, or isolating package failures from the active Xcode toolchain.
- [Configuring the Hosting Base Path in Xcode to Publish DocC Documentation on GitHub Pages](https://www.createwithswift.com/configuring-the-hosting-base-path-in-xcode-to-publish-docc-documenation-on-github-pages) — Create with Swift · article catalogue
  **Published:** `2022-12-20T08:27:34.000Z`
  **NeKI brief:** Explains the DocC hosting base path needed when publishing Xcode-generated documentation to GitHub Pages. Useful for avoiding broken asset and navigation URLs when documentation lives below a repository path rather than at a custom domain root.
- [How to fix "The compiler is unable to type-check this expression in reasonable time" error | Sarunw](https://sarunw.com/posts/how-to-fix-the-compiler-is-unable-to-type-check-this-expression-in-reasonable-time) — Sarunw · article catalogue
  **Published:** `2022-11-28`
  **NeKI brief:** Swift type-checking timeouts often come from deeply composed expressions and overloaded inference. Breaking a view or expression into typed intermediate values gives the compiler smaller constraints and makes the true ambiguity observable.
- [Getting started with Unit Tests in Swift - SwiftLee](https://www.avanderlee.com/swift/unit-tests-best-practices) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-11-01T08:57:10+00:00`
  **NeKI brief:** Covers unit-test isolation, naming, deterministic fixtures, and focused assertions in Swift. Useful for reducing flaky tests and making failures identify behavior rather than implementation details.
- [How to Upload dSYM to Firebase using upload_symbols_to_crashlytics and SPM | Sarunw](https://sarunw.com/posts/upload-dsym-to-firebase-with-fastlane) — Sarunw · article catalogue
  **Published:** `2022-10-23`
  **NeKI brief:** Uploads dSYM files to Firebase Crashlytics with Fastlane and SPM, preserving symbolication when Xcode build artifacts change across release configurations.
- [Missing dSYM download link in App Store Connect | Sarunw](https://sarunw.com/posts/app-store-connect-download-dsym) — Sarunw · article catalogue
  **Published:** `2022-10-19`
  **NeKI brief:** Explains the missing dSYM download path in App Store Connect, directing symbolication workflows toward archived build artifacts and automated uploads.
- [Xcode 14.0 generates wrong concurrency code for macOS targets – Ole Begemann](https://oleb.net/2022/xcode-14-mac-concurrency-bugs) — Ole Begemann · article catalogue
  **Published:** `2022-10-12T19:12:17Z`
  **NeKI brief:** Xcode 14.0 and 14.0.1 could emit incorrect Swift concurrency code for macOS 12 targets. The operational takeaway is to pin builds to Xcode 13.4.1 until 14.1, treating compiler choice as part of release risk management.
- [Alternate App Icon Configuration in Xcode - SwiftLee](https://www.avanderlee.com/swift/alternate-app-icon-configuration-in-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-10-11T07:53:11+00:00`
  **NeKI brief:** Configures alternate icons through asset catalogs and Info.plist entries, then switches them with UIApplication. Useful for implementing seasonal or user-selected icons while respecting system prompts and reset behavior.
- [Xcode 14 Single Size App Icon](https://useyourloaf.com/blog/xcode-14-single-size-app-icon) — Use Your Loaf · article catalogue
  **Published:** `2022-10-10T10:17:40+01:00`
  **NeKI brief:** Explains Xcode 14's single-size app-icon asset workflow and its scaling behavior. Follow it when updating icon catalogs and checking how source artwork is transformed for device and platform variants.
- [How to change SwiftUI Font Width | Sarunw](https://sarunw.com/posts/swiftui-font-width) — Sarunw · article catalogue
  **Published:** `2022-10-04`
  **NeKI brief:** Adjusts SwiftUI font width with modern typography APIs, preserving text style semantics while fitting constrained layouts and Dynamic Type.
- [Deadlocks in Swift explained: detecting and solving - SwiftLee](https://www.avanderlee.com/swift/deadlocks-detecting-solving) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-09-20T08:25:43+00:00`
  **NeKI brief:** Illustrates deadlocks caused by synchronous waits and lock-order cycles, then applies safer asynchronous or ordered access. Useful for diagnosing hangs that produce no crash and designing synchronization with explicit ownership.
- [How to Show/hide whitespace characters in Xcode | Sarunw](https://sarunw.com/posts/how-to-show-hide-whitespace-in-xcode) — Sarunw · article catalogue
  **Published:** `2022-09-17`
  **NeKI brief:** Shows invisible whitespace in Xcode, providing a lightweight diagnostic for indentation, trailing spaces, and formatting-sensitive source changes during reviews.
- [Enabling Concurrency warnings in Xcode 16 – Donny Wals](https://www.donnywals.com/enabling-concurrency-warnings-in-xcode) — Donny Wals · article catalogue
  **Published:** `2022-09-13T12:09:36+00:00`
  **NeKI brief:** Concurrency warnings can be enabled before adopting Swift 6 mode, creating a staged inventory of isolation work without immediately blocking every build.
- [Xcode 14 “Publishing changes from within view updates is not allowed, this will cause undefined behavior”](https://www.donnywals.com/xcode-14-publishing-changes-from-within-view-updates-is-not-allowed-this-will-cause-undefined-behavior) — Donny Wals · article catalogue
  **Published:** `2022-09-07T19:52:15+00:00`
  **NeKI brief:** Publishing observable changes during a SwiftUI view update creates a feedback cycle; moving mutation to an event or deferred task restores a valid update boundary.
- [Testing SwiftUI Bindings in Xcode Previews | Swiftjective-C](https://swiftjectivec.com/Testing-SwiftUI-Bindings-in-Xcode-Previews) — Swiftjective-C · article catalogue
  **Published:** `2022-09-01T00:00:00-05:00`
  **NeKI brief:** Previews can exercise binding-driven states with controllable sample data, making interaction variants visible before writing a full UI test.
- [Unit Test Setup And Teardown](https://useyourloaf.com/blog/unit-test-setup-and-teardown) — Use Your Loaf · article catalogue
  **Published:** `2022-08-22T12:39:29+01:00`
  **NeKI brief:** Maps XCTest’s synchronous, throwing, and async setup/teardown hooks to their execution order and failure semantics. It helps choose the narrowest lifecycle method for required preparation, asynchronous cleanup, and tests that still need XCTest-only features.
- [Faster StoreKit testing by syncing in-app purchase products](https://www.avanderlee.com/xcode/storekit-testing-syncing-configuration-file) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-08-16T07:00:00+00:00`
  **NeKI brief:** Uses StoreKit configuration synchronization to refresh local in-app-purchase products from App Store Connect, reducing manual fixture drift. Useful for faster purchase testing while keeping local products aligned with production metadata.
- [UIViewRepresentable explained to host UIView instances in SwiftUI](https://www.avanderlee.com/swiftui/integrating-swiftui-with-uikit) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-26T07:19:53+00:00`
  **NeKI brief:** Wraps a UIView inside UIViewRepresentable and coordinates make/update lifecycle methods with SwiftUI state. Useful for incremental UIKit-to-SwiftUI migration when a control has no native SwiftUI equivalent.
- [What's New in Xcode 14 Previews](https://useyourloaf.com/blog/whats-new-in-xcode-14-previews) — Use Your Loaf · article catalogue
  **Published:** `2022-07-04T11:45:51+01:00`
  **NeKI brief:** Reviews Xcode 14 preview-canvas capabilities, helping identify faster design iteration paths while keeping preview-only assumptions out of production runtime logic.
- [SwiftUI Renderers and Their Tricks - The SwiftUI Lab](https://swiftui-lab.com/swiftui-renders) — SwiftUI Lab · article catalogue
  **Published:** `2022-06-28T14:03:13+00:00`
  **NeKI brief:** Examines SwiftUI renderers and rendering behavior. Use it when visual output differs from layout expectations and compositing or drawing stages need investigation.
- [How to get AppStore Connect Team ID and Developer Portal Team ID for Fastlane actions | Sarunw](https://sarunw.com/posts/fastlane-find-team-id) — Sarunw · article catalogue
  **Published:** `2022-06-23`
  **NeKI brief:** Finds App Store Connect and Developer Portal team identifiers for Fastlane, preventing signing automation from targeting the wrong account.
- [Interface Builder Keyboard Layout Guide](https://useyourloaf.com/blog/interface-builder-keyboard-layout-guide) — Use Your Loaf · article catalogue
  **Published:** `2022-06-20T14:23:30+01:00`
  **NeKI brief:** Uses Interface Builder's keyboard layout guides to anchor controls above software keyboards, reducing hard-coded insets and improving adaptation across text-input environments.
- [What’s new in Xcode 14? – Hacking with Swift](https://www.hackingwithswift.com/articles/251/whats-new-in-xcode-14) — Hacking with Swift articles · article catalogue
  **Published:** `2022-06-16T12:13:07+00:00`
  **NeKI brief:** Xcode 14's navigation, build, and SwiftUI preview changes target iteration speed; adopting them still depends on project settings and the minimum SDK supported by the app.
- [Differences between Swift’s any and some keywords explained](https://www.donnywals.com/differences-between-swifts-any-and-some-keywords-explained) — Donny Wals · article catalogue
  **Published:** `2022-06-07T22:08:34+00:00`
  **NeKI brief:** any erases a conforming type behind an existential whereas some preserves one hidden concrete type, so the choice affects storage, specialization, and API guarantees.
- [App Icon Generator is no longer needed with Xcode 14 - SwiftLee](https://www.avanderlee.com/xcode/replacing-app-icon-generators) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-06-07T09:25:22+00:00`
  **NeKI brief:** Shows how Xcode 14's asset catalog support replaces external app-icon generator tools, including alternate icon setup. Useful for simplifying build pipelines and keeping icon variants inside the project source of truth.
- [Little big improvements in Xcode 14 | Sarunw](https://sarunw.com/posts/little-big-improvements-xcode14) — Sarunw · article catalogue
  **Published:** `2022-06-07`
  **NeKI brief:** Surveys small Xcode 14 workflow improvements, useful for finding editor and debugging changes without treating the article as current documentation.
- [7 Xcode shortcuts for a large iOS project | Sarunw](https://sarunw.com/posts/xcode-shortcuts-for-navigation) — Sarunw · article catalogue
  **Published:** `2022-05-19`
  **NeKI brief:** Use Xcode's navigation shortcuts to open symbols, reveal the current file, filter the project, move through history, jump to lines, and inspect document items. These commands reduce context-switching in large projects without changing source structure.
- [Using Swift’s concurrency system to run multiple tasks in parallel | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-concurrency-multiple-tasks-in-parallel) — Swift by Sundell · article catalogue
  **Published:** `2022-05-07`
  **NeKI brief:** Compares async let, task groups, and unstructured Tasks for parallel work. The choice depends on whether child count is fixed, dynamic, or independently managed, with cancellation and error propagation differing accordingly.
- [Creating a Custom App Launch Experience in SwiftUI with Deep Linking](https://www.createwithswift.com/creating-a-custom-app-launch-experience-in-swiftui-with-deep-linking) — Create with Swift · article catalogue
  **Published:** `2022-03-30T15:02:00.000Z`
  **NeKI brief:** Builds a custom SwiftUI launch flow that responds to deep links. Useful for separating initial routing, asynchronous preparation, and destination selection so a link can enter the app reliably without turning the root view into an unstructured sequence of flags.
- [How to fix "Unable to boot the iOS simulator" error | Sarunw](https://sarunw.com/posts/how-to-fix-unable-to-boot-the-ios-simulator) — Sarunw · article catalogue
  **Published:** `2022-03-28`
  **NeKI brief:** Treat an unable-to-boot Simulator error as environment state rather than application logic: reset or recreate the affected runtime only after checking the local simulator configuration. Keep the fix scoped, because broad resets can erase useful test state.
- [Detecting Xcode Previews](https://www.createwithswift.com/detecting-xcode-previews) — Create with Swift · article catalogue
  **Published:** `2022-03-24T16:32:00.000Z`
  **NeKI brief:** Demonstrates a custom EnvironmentValues flag backed by the process environment so SwiftUI previews can select fixture data without changing simulator or device behavior. Useful for keeping preview-only dependencies explicit and contained.
- [Getting Started with Swift AWS Lambda Runtime](https://www.createwithswift.com/tutorial-getting-started-with-swift-aws-lambda-runtime) — Create with Swift · article catalogue
  **Published:** `2022-03-22T16:41:53.000Z`
  **NeKI brief:** Introduces the Swift AWS Lambda runtime, handler structure, event decoding, and deployment boundary. Use it to separate serverless request processing from client concerns and make failures observable.
- [Using Xcode Previews for UIKit | Swiftjective-C](https://swiftjectivec.com/Using-Xcode-Previews-for-UIKit) — Swiftjective-C · article catalogue
  **Published:** `2022-03-14T00:00:00-05:00`
  **NeKI brief:** Shows UIKit views in Xcode previews, reducing iteration cost for legacy screens while preserving UIKit ownership instead of forcing an immediate SwiftUI rewrite.
- [Using Custom Build Scripts and Environment Variables in Xcode Cloud](https://www.createwithswift.com/custom-build-scripts-and-environment-variables-for-xcode-cloud) — Create with Swift · article catalogue
  **Published:** `2022-02-22T15:05:00.000Z`
  **NeKI brief:** Explains Xcode Cloud custom build scripts and environment variables for adapting CI behavior. Useful when build, test, signing, or deployment steps need controlled configuration while keeping secrets and environment-specific decisions outside the app source tree.
- [Using the Mapbox SDK for iOS with Xcode Cloud](https://www.createwithswift.com/using-the-mapbox-sdk-for-ios-with-xcode-cloud) — Create with Swift · article catalogue
  **Published:** `2022-02-17T13:47:20.000Z`
  **NeKI brief:** Explains configuring the Mapbox iOS SDK in Xcode Cloud, including credentials and build settings. Keep tokens out of logs and make hosted-runner configuration reproducible.
- [Setting up Xcode Cloud for Automated Builds, Tests and Distribution](https://www.createwithswift.com/tutorial-setting-up-xcode-cloud-for-automated-builds-tests-and-distribution) — Create with Swift · article catalogue
  **Published:** `2022-02-11T11:48:00.000Z`
  **NeKI brief:** Walks through Xcode Cloud setup for automated builds, tests, and distribution. Separate workflow triggers, signing credentials, environments, and artifact destinations so release automation remains auditable.
- [Microapps architecture in Swift. Dependency Injection. | Swift with Majid](https://swiftwithmajid.com/2022/02/02/microapps-architecture-in-swift-dependency-injection) — Swift with Majid · article catalogue
  **Published:** `2022-02-02T00:00:00+00:00`
  **NeKI brief:** Uses dependency injection between Swift package modules to keep microapp features independently testable. Explicit composition at the boundary avoids hidden globals, though the root assembly becomes responsible for wiring all capabilities.
- [Backgrounds and overlays in SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/backgrounds-and-overlays-in-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2022-01-20`
  **NeKI brief:** Compares ZStack, background, and overlay for layering SwiftUI content. Their sizing and alignment rules differ, so choosing deliberately prevents decorative views from unexpectedly changing layout or hit-testing.
- [How to quickly test apps in other languages with an Xcode scheme | Sarunw](https://sarunw.com/posts/how-to-test-apps-in-other-languages-with-xcode-scheme) — Sarunw · article catalogue
  **Published:** `2022-01-10`
  **NeKI brief:** Configures Xcode schemes to test an app in another language. Use it when localization needs quick manual validation without changing the device-wide language setting.
- [Swift Playgrounds 4 | Swiftjective-C](https://swiftjectivec.com/Swift-Playgrounds) — Swiftjective-C · article catalogue
  **Published:** `2022-01-03T00:00:00-06:00`
  **NeKI brief:** Swift Playgrounds on iPad provides a constrained code-and-preview environment, expanding learning and prototyping while differing from full Xcode project workflows.
- [Exploring Xcode Playground (Part 2)](https://fatbobman.com/en/posts/xcodeplayground2) — Fatbobman · article catalogue
  **Published:** `2021-12-31T00:12:00.000Z`
  **NeKI brief:** Xcode Playground techniques use small executable experiments to isolate framework behavior, while acknowledging their runtime differs from a full app. Follow it to reduce a layout or language question before changing production code.
- [Swift in 2021: A Year in Review - SwiftLee](https://www.avanderlee.com/general/swift-in-2021-a-year-in-review) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-12-28T10:00:05+00:00`
  **NeKI brief:** Recaps the 2021 Swift ecosystem through releases such as async/await and Xcode Cloud. Its value is historical orientation; verify all language and tooling details against current Apple and Swift documentation.
- [Exploring Xcode Playground (Part 1)](https://fatbobman.com/en/posts/xcodeplayground1) — Fatbobman · article catalogue
  **Published:** `2021-12-27T00:12:00.000Z`
  **NeKI brief:** Xcode Playgrounds isolate experiments with immediate execution and visual feedback, but their runtime differs from a full app target. Follow it for testing language or framework behavior before extrapolating to production lifecycle conditions.
- [How to generate code coverage reports in Xcode | Sarunw](https://sarunw.com/posts/how-to-generate-code-coverage-reports-in-xcode) — Sarunw · article catalogue
  **Published:** `2021-12-20`
  **NeKI brief:** Enable Xcode test coverage at the scheme level, then inspect the report by target, file, and line to find unexecuted code. Treat percentage as a diagnostic signal, not a goal: meaningful tests must still exercise behavior and failure paths.
- [Delaying an asynchronous Swift Task | Swift by Sundell](https://www.swiftbysundell.com/articles/delaying-an-async-swift-task) — Swift by Sundell · article catalogue
  **Published:** `2021-12-13`
  **NeKI brief:** Uses Task.sleep to delay async work without blocking a thread, a better fit for debounce-like operations than synchronous sleeps. The workflow still needs cancellation handling, because a delayed task may become irrelevant before its wake-up.
- [Async/await in Swift unit tests | Swift by Sundell](https://www.swiftbysundell.com/articles/asyncawait-in-swift-unit-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-11-16`
  **NeKI brief:** Adapts unit tests to async/await so assertions can await the operation directly instead of coordinating expectations manually. It reduces synchronization noise, while the discussion of added complexity helps identify tests that still need explicit eventual behavior.
- [How to create a macOS app without storyboard or xib files | Sarunw](https://sarunw.com/posts/how-to-create-macos-app-without-storyboard) — Sarunw · article catalogue
  **Published:** `2021-11-01`
  **NeKI brief:** Builds an AppKit macOS interface without a storyboard by creating the window, assigning the app delegate, and setting the content view programmatically, making lifecycle ownership explicit.
- [Using SwiftUI’s ForEach with raw values | Swift by Sundell](https://www.swiftbysundell.com/tips/using-swiftui-foreach-with-raw-values) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds ForEach content from raw values by supplying stable identity, turning strings or integers into views without inventing model types. Stability matters: changing identifiers can cause SwiftUI to recreate stateful child views.
- [Three ways to render a SwiftUI view in a playground | Swift by Sundell](https://www.swiftbysundell.com/tips/rendering-a-swiftui-view-in-a-playground) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Renders a SwiftUI view in a playground to inspect a small component without launching a full app. It is useful for isolated experiments, while device-specific environment and lifecycle behavior still need app-level verification.
- [Quickly replacing singletons with functions | Swift by Sundell](https://www.swiftbysundell.com/tips/quickly-replacing-singletons-with-functions) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Replaces singleton lookups with functions that return dependencies, creating a lightweight seam for tests and future configuration. The approach improves call-site control without forcing a large container, but shared lifetime must be decided explicitly.
- [Improved compiler errors for auto-synthesized conformances in Xcode 11 | Swift by Sundell](https://www.swiftbysundell.com/tips/improved-compiler-errors-for-auto-synthesized-conformances-in-xcode-11) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Shows clearer compiler diagnostics for failed synthesized conformances, helping locate the property blocking Codable or Equatable generation. Read the failing member first before writing unnecessary manual implementations.
- [Gathering test coverage in Xcode | Swift by Sundell](https://www.swiftbysundell.com/tips/gathering-test-coverage-in-xcode) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains Xcode’s coverage reports and command-line collection, including selecting targets and interpreting line and function percentages, to connect coverage numbers with concrete untested branches rather than treating them as a quality score.
- [Faster and more stable UI tests | Swift by Sundell](https://www.swiftbysundell.com/tips/faster-and-more-stable-ui-tests) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Improves UI tests by waiting for meaningful UI state instead of fixed delays and by limiting shared setup. Stable accessibility identifiers and deterministic launch arguments reduce flakiness more than retries.
- [Avoiding manual Codable implementations | Swift by Sundell](https://www.swiftbysundell.com/tips/avoiding-manual-codable-implementations) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Relies on Codable synthesis where the model matches the payload, avoiding hand-written encode/decode code. Custom implementations remain appropriate for schema adaptation, defaults, and backward compatibility.
- [Unit Testing | Swift by Sundell](https://www.swiftbysundell.com/basics/unit-testing) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces unit testing around deterministic behavior, isolated setup, and clear assertions. A useful test observes outcomes rather than duplicating implementation details through mocks and internal calls.
- [Using compiler directives in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/using-compiler-directives-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses compiler directives for conditional compilation, diagnostics, and source organization. Directives should express real platform or build differences, not become a substitute for modular design.
- [Testing error code paths in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/testing-error-code-paths-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds focused tests for thrown-error branches by injecting failing dependencies and asserting domain-specific errors, illustrating how error seams make recovery behavior testable without coupling tests to implementation details.
- [Swift playgrounds tips and tricks | Swift by Sundell](https://www.swiftbysundell.com/articles/swift-playgrounds-tips-tricks) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Swift playgrounds for small experiments, visual output, and API exploration without an app target. Playgrounds shorten feedback loops, while project integration and concurrency behavior still need real-target verification.
- [Review: Swift Playgrounds 3.0 for iPad | Swift by Sundell](https://www.swiftbysundell.com/articles/review-swift-playgrounds-30-for-ipad) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Reviews Swift Playgrounds on iPad as a learning and experimentation environment. It can support rapid exploration, while production projects still need full build, test, and source-control workflows.
- [Previewing SwiftUI views in landscape | Swift by Sundell](https://www.swiftbysundell.com/articles/previewing-swiftui-views-in-landscape) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Previews SwiftUI views in landscape to expose width, safe-area, and compact-height issues early. Use previews for iteration, then confirm behavior on actual devices and dynamic settings.
- [Managing dependencies using the Swift Package Manager | Swift by Sundell](https://www.swiftbysundell.com/articles/managing-dependencies-using-the-swift-package-manager) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Swift Package Manager to declare and resolve dependencies through manifests and version requirements. Pinning and update policy should balance reproducibility, security, and maintenance.
- [Handling model variants in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/handling-model-variants-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Models variants with enums or typed representations instead of loosely optional fields. Variant-aware types make rendering and serialization branches exhaustive and easier to evolve.
- [Getting the most out of Xcode Previews for SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/getting-the-most-out-of-xcode-previews) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Xcode previews with representative data and environment variants to speed UI iteration. Previews supplement, not replace, simulator and device testing of lifecycle and integration behavior.
- [Getting started with Xcode UI testing in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/getting-started-with-xcode-ui-testing-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Starts Xcode UI testing with accessibility queries, actions, and assertions tied to user-visible state. Stable identifiers and synchronization conditions are essential for reliable test runs.
- [Building a command line tool using the Swift Package Manager | Swift by Sundell](https://www.swiftbysundell.com/articles/building-a-command-line-tool-using-the-swift-package-manager) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Structure a Swift command-line tool as an executable target plus reusable library code, then define the entry point, arguments, dependencies, and installation path through Swift Package Manager. This separation keeps command parsing from consuming application logic.
- [Bindable SwiftUI list elements | Swift by Sundell](https://www.swiftbysundell.com/articles/bindable-swiftui-list-elements) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Create two-way bindings to collection elements by preserving stable identity and deriving each element binding from the collection's source of truth. Prefer SwiftUI's newer element-binding syntax when available; custom index bindings need careful mutation handling.
- [How to simulate location in Xcode and Simulator | Sarunw](https://sarunw.com/posts/how-to-simulate-location-in-xcode-and-simulator) — Sarunw · article catalogue
  **Published:** `2021-10-28`
  **NeKI brief:** Test location-dependent behavior with Simulator presets or project GPX waypoints and routes, selecting the location from Xcode's debug controls. Use deterministic coordinates and movement paths so permission, geofence, and map states can be reproduced in development and tests.
- [Xcode 13 Vary For Traits](https://useyourloaf.com/blog/xcode-13-vary-for-traits) — Use Your Loaf · article catalogue
  **Published:** `2021-10-18T14:57:06+01:00`
  **NeKI brief:** Uses Xcode trait variations to preview adaptive interfaces, making size-class and appearance combinations visible without duplicating preview definitions.
- [Inspecting HTTP Traffic With Instruments](https://useyourloaf.com/blog/inspecting-http-traffic-with-instruments) — Use Your Loaf · article catalogue
  **Published:** `2021-10-11T11:39:25+01:00`
  **NeKI brief:** Inspects HTTP traffic with Instruments. Use it when request timing, payload size, redirects, or connection behavior need measured network evidence.
- [EXC_BAD_ACCESS crash error: Understanding and solving it - SwiftLee](https://www.avanderlee.com/swift/exc-bad-access-crash) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-09-28T07:21:30+00:00`
  **NeKI brief:** Explains EXC_BAD_ACCESS as invalid memory access and routes diagnosis through Xcode sanitizers. Use it when crashes suggest lifetime, use-after-free, or unsafe-memory faults that require evidence beyond the visible stack trace.
- [Point Freebies: Swift Concurrency and More](https://www.pointfree.co/blog/posts/64-point-freebies-swift-concurrency-and-more) — Point-Free · article catalogue
  **Published:** `2021-09-15T05:00:00Z`
  **NeKI brief:** The concurrency collection routes to examples of task cancellation, isolation, and structured lifetime. Use it as a map to concrete implementations, verifying each technique against the current Swift concurrency model.
- [How to Preview a SwiftUI View with Core Data Elements in Xcode](https://fatbobman.com/en/posts/coredatainpreview) — Fatbobman · article catalogue
  **Published:** `2021-08-28T00:20:00.000Z`
  **NeKI brief:** Core Data in SwiftUI previews needs isolated stores, seeded fixtures, and deterministic context ownership. The guide helps prevent previews from touching production data or failing because a persistent container is unavailable.
- [Spell checking in Xcode | Sarunw](https://sarunw.com/posts/spell-checking-in-xcode) — Sarunw · article catalogue
  **Published:** `2021-08-02`
  **NeKI brief:** Enables Xcode spell checking and shows how to inspect, correct, add, unlearn, and bulk-handle misspellings. It is a lightweight code-quality workflow for catching prose errors in identifiers, comments, and strings before they escape into UI copy or documentation.
- [Development Assets in Xcode to enrich SwiftUI Previews](https://www.avanderlee.com/xcode/development-assets-preview-catalog) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-07-27T07:54:09+00:00`
  **NeKI brief:** Shows development asset catalogs providing preview-only resources and sample data without shipping them in production. This keeps SwiftUI previews rich while controlling bundle contents.
- [Xcode 13 Missing Info.plist](https://useyourloaf.com/blog/xcode-13-missing-info.plist) — Use Your Loaf · article catalogue
  **Published:** `2021-07-26T10:29:12+01:00`
  **NeKI brief:** Explains Xcode 13's generated Info.plist behavior. Use it when project settings replace a physical plist file and build-time keys need clear ownership.
- [Tracking Changes in the Apple Developer Documentation](https://www.createwithswift.com/tracking-changes-in-the-apple-developer-documentation) — Create with Swift · article catalogue
  **Published:** `2021-07-15T13:31:33.000Z`
  **NeKI brief:** Describes tracking Apple Developer Documentation changes as a repeatable research workflow. Use it to monitor API evolution, then verify implementation decisions against current primary documentation.
- [4 Xcode shortcuts to get back your screen space | Sarunw](https://sarunw.com/posts/xcode-shortcuts-for-space) — Sarunw · article catalogue
  **Published:** `2021-07-14`
  **NeKI brief:** Shows four Xcode shortcuts for reclaiming MacBook screen space: toggling the debug, navigator, and inspector areas, plus focusing the editor and moving between editors. It is a compact workflow reference for hiding panes during coding without repeatedly navigating menus.
- [How to manually add existing certificates to the Fastlane match | Sarunw](https://sarunw.com/posts/how-to-manually-add-existing-certificates-to-fastlane-match) — Sarunw · article catalogue
  **Published:** `2021-07-05`
  **NeKI brief:** Import an existing signing certificate and private key into fastlane match only when migrating known credentials, then verify repository encryption, team ownership, and profile linkage. Treat manual import as a controlled recovery path, not a replacement for managed certificate lifecycle discipline.
- [Xcode DocC - Getting Started](https://useyourloaf.com/blog/xcode-docc-getting-started) — Use Your Loaf · article catalogue
  **Published:** `2021-06-28T10:55:26+01:00`
  **NeKI brief:** Walks through generating DocC documentation from a Swift target and publishing navigable symbol pages. The workflow makes package APIs discoverable, while comments and article tutorials must be maintained alongside source changes.
- [Flaky tests resolving using Test Repetitions in Xcode - SwiftLee](https://www.avanderlee.com/debugging/flaky-tests-test-repetitions) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-22T06:00:00+00:00`
  **NeKI brief:** Uses Xcode test repetitions to rerun a test automatically and expose intermittent failures, with controls for count and stop conditions. It turns flaky behavior into reproducible evidence.
- [Xcode Column Breakpoints](https://useyourloaf.com/blog/xcode-column-breakpoints) — Use Your Loaf · article catalogue
  **Published:** `2021-06-21T10:52:27+01:00`
  **NeKI brief:** Explains Xcode column breakpoints. Use them when a specific expression or source column must pause execution without adding temporary logging.
- [How to use a pre-release Swift version with command-line tools | Sarunw](https://sarunw.com/posts/how-to-use-pre-release-swift-version-with-command-line-tools) — Sarunw · article catalogue
  **Published:** `2021-06-21`
  **NeKI brief:** Shows how to identify and select a downloaded Swift toolchain for command-line builds, including CI. Verify the active compiler version so Fastlane or xcodebuild does not silently fall back to Xcode's default toolchain.
- [How to use a pre-release Swift version in Xcode | Sarunw](https://sarunw.com/posts/how-to-use-pre-release-swift-version-in-xcode) — Sarunw · article catalogue
  **Published:** `2021-06-14`
  **NeKI brief:** Walks through installing an alternative Swift toolchain and selecting it inside Xcode to experiment with language features before the matching IDE release. The caveats and removal steps help keep an exploratory compiler choice from silently becoming a project-wide default.
- [What’s new in Xcode 13? – Hacking with Swift](https://www.hackingwithswift.com/articles/236/whats-new-in-xcode-13) — Hacking with Swift articles · article catalogue
  **Published:** `2021-06-10T20:22:54+00:00`
  **NeKI brief:** Summarizes Xcode 13 changes. Use it as historical context when supporting projects introduced during that toolchain transition.
- [Xcode Keyboard Shortcuts](https://useyourloaf.com/blog/xcode-keyboard-shortcuts) — Use Your Loaf · article catalogue
  **Published:** `2021-05-31T11:05:16+01:00`
  **NeKI brief:** Catalogues Xcode navigation and editing shortcuts as a repeatable code-reading workflow. The value is reduced context switching, especially when moving between symbol search, diagnostics, and test execution during investigation.
- [How to read App Name, Version, and Build Number from Info.plist | Sarunw](https://sarunw.com/posts/how-to-read-info-plist) — Sarunw · article catalogue
  **Published:** `2021-05-17`
  **NeKI brief:** Read app display name, version, and build number from the bundled Info.plist through Bundle APIs, then keep presentation formatting separate from the raw values. This avoids duplicating release metadata in source and lets diagnostics reflect the actual built artifact.
- [URLSession: Common pitfalls with background download & upload tasks](https://www.avanderlee.com/swift/urlsession-common-pitfalls-with-background-download-upload-tasks) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-05-04T07:39:17+00:00`
  **NeKI brief:** Details background URLSession constraints, including delegate ownership, identifiers, relaunch handling, and file-based transfer requirements. Foreground request code cannot simply be reused for reliable background transfers.
- [XCTUnwrap Optionals In Your Tests](https://useyourloaf.com/blog/xctunwrap-optionals-in-your-tests) — Use Your Loaf · article catalogue
  **Published:** `2021-05-03T10:21:23+01:00`
  **NeKI brief:** Uses XCTUnwrap to turn an optional test value into a required local with a useful failure instead of force-unwrapping. This keeps subsequent assertions readable and identifies missing setup at the exact test boundary.
- [4 Xcode shortcuts to boost your productivity for SwiftUI | Sarunw](https://sarunw.com/posts/xcode-shortcuts-for-swiftui) — Sarunw · article catalogue
  **Published:** `2021-04-21`
  **NeKI brief:** Collects Xcode shortcuts useful for SwiftUI editing and navigation. Use it to reduce repetitive mouse work while moving between previews, symbols, diagnostics, and running the current scheme.
- [What is the difference between Tuist init and scaffold | Sarunw](https://sarunw.com/posts/what-is-the-difference-between-tuist-init-and-scaffold) — Sarunw · article catalogue
  **Published:** `2021-03-22`
  **NeKI brief:** Choose a project-bootstrap template when creating an initial Tuist structure and a scaffold template when adding architecture-specific components later. Design attributes and generated files around that lifecycle distinction, so feature generation does not overwrite project-level configuration.
- [Tuist scaffold: How to use the Tuist template to create a new module for an ongoing project | Sarunw](https://sarunw.com/posts/tuist-scaffold) — Sarunw · article catalogue
  **Published:** `2021-03-15`
  **NeKI brief:** Use a Tuist scaffold template to generate a repeatable feature or component inside an established project, with attributes controlling names and paths. Keep the template aligned with the team's module and testing conventions so scaffolding reduces drift instead of producing generic boilerplate.
- [Mastering SwiftUI previews | Swift with Majid](https://swiftwithmajid.com/2021/03/10/mastering-swiftui-previews) — Swift with Majid · article catalogue
  **Published:** `2021-03-10T00:00:00+00:00`
  **NeKI brief:** Covers SwiftUI preview configuration for multiple states and environments. Use it when previews should expose loading, errors, localization, or dynamic-type issues before a simulator run.
- [Tuist init: How to use Tuist templates to bootstrap your project | Sarunw](https://sarunw.com/posts/tuist-init) — Sarunw · article catalogue
  **Published:** `2021-03-08`
  **NeKI brief:** Use Tuist initialization templates to bootstrap a project structure when the initial targets, manifests, and source layout should be generated consistently. Treat the generated files as owned project inputs, then adapt their dependencies and settings to the actual architecture rather than hand-editing derived output.
- [Tuist Template: What is it and how to create them | Sarunw](https://sarunw.com/posts/tuist-template) — Sarunw · article catalogue
  **Published:** `2021-03-01`
  **NeKI brief:** Define Tuist templates with explicit required or optional attributes and file or string outputs, then invoke them through the scaffold workflow. A small template contract makes repeated module creation predictable while keeping architecture-specific decisions version controlled.
- [Using App Store Connect API with Fastlane Match | Sarunw](https://sarunw.com/posts/using-app-store-connect-api-with-fastlane-match) — Sarunw · article catalogue
  **Published:** `2021-02-22`
  **NeKI brief:** Provide fastlane match with an App Store Connect API key through scoped environment-backed configuration, then use read-only signing access for routine CI lanes. Keep issuer, key identifier, and private key material out of the repository and handle encoded key content deliberately.
- [How to fix "no identity found - Command CodeSign failed with a nonzero exit code" error in Xcode | Sarunw](https://sarunw.com/posts/how-to-fix-command-codesign-failed) — Sarunw · article catalogue
  **Published:** `2021-02-20`
  **NeKI brief:** Diagnoses Xcode CodeSign identity failures by connecting the selected signing identity to installed certificates and private keys, separating target signing configuration from the codesign command symptom.
- [How to add a unit test target to a Tuist project | Sarunw](https://sarunw.com/posts/how-to-add-unit-test-target-to-tuist-project) — Sarunw · article catalogue
  **Published:** `2021-02-13`
  **NeKI brief:** Add a Tuist unit-test target by declaring its product, sources, dependencies, and host relationship in the manifest, then regenerate the project. Keep test-only dependencies out of the app target so production linkage and test setup remain independently understandable.
- [24 Quick Xcode Tips – Hacking with Swift](https://www.hackingwithswift.com/articles/229/24-quick-xcode-tips) — Hacking with Swift articles · article catalogue
  **Published:** `2021-02-12T22:05:19+00:00`
  **NeKI brief:** Collects focused Xcode productivity techniques. Use it as a desk-side reference for navigation, editing, debugging, and build workflow details that reduce routine IDE friction.
- [Xcode 12.5 Playground Access To App Types](https://useyourloaf.com/blog/xcode-12.5-playground-access-to-app-types) — Use Your Loaf · article catalogue
  **Published:** `2021-02-08T13:59:21+00:00`
  **NeKI brief:** Explains how Xcode 12.5 playgrounds can import types from an app target for focused experiments. The workflow accelerates prototyping, but target build settings and access control still constrain what the playground can reach.
- [Record iOS Simulator video as mp4 and GIF with Xcode | Sarunw](https://sarunw.com/posts/record-ios-simulator-video-and-gif-with-xcode) — Sarunw · article catalogue
  **Published:** `2021-02-04`
  **NeKI brief:** Records Simulator output as video or GIF using the built-in screen-recording commands, including its preference and caveat settings. Use it to create reproducible visual evidence for App Store previews, pull requests, issues, or documentation without adding a separate capture tool.
- [Getting Started with Tuist | Sarunw](https://sarunw.com/posts/getting-started-with-tuist) — Sarunw · article catalogue
  **Published:** `2021-01-31`
  **NeKI brief:** Use Tuist manifests as a version-controlled source of truth for Xcode project structure when generated project files create team merge friction. Keep targets, dependencies, and settings declarative, then regenerate consistently rather than manually editing the derived project.
- [Profiling SwiftUI app using Instruments | Swift with Majid](https://swiftwithmajid.com/2021/01/20/profiling-swiftui-app-using-instruments) — Swift with Majid · article catalogue
  **Published:** `2021-01-20T00:00:00+00:00`
  **NeKI brief:** Uses Instruments to profile SwiftUI performance. Use it when a view-update or rendering problem needs measured call stacks and allocation evidence instead of intuition about declarative UI cost.
- [How to fix "Skipping duplicate build file" warning in Xcode | Sarunw](https://sarunw.com/posts/how-to-fix-duplicate-references-warning) — Sarunw · article catalogue
  **Published:** `2021-01-02`
  **NeKI brief:** Resolves Xcode duplicate build-file warnings by removing repeated project references or build-phase entries, preserving a single source-of-truth membership for each compiled resource.
- [SwiftUI: Running a Mac App Without an Xcode Project · objc.io](https://www.objc.io/blog/2020/05/19/swiftui-without-an-xcodeproj) — objc.io · article catalogue
  **Published:** `2020-5-19`
  **NeKI brief:** Shows how to run a SwiftUI macOS app directly from Swift Package Manager without an Xcode project. The setup clarifies which package targets and resources are needed when keeping a small executable workflow.
- [How to fix "Build input file cannot be found" error in Xcode | Sarunw](https://sarunw.com/posts/how-to-fix-build-input-file-cannot-be-found) — Sarunw · article catalogue
  **Published:** `2020-12-14`
  **NeKI brief:** Diagnoses Xcode missing build-input errors after project-file merge conflicts by reconciling file references and build phases, rather than treating a stale project entry as a compiler failure.
- [Xcode Mark Line to improve readability using // Mark: comments](https://www.avanderlee.com/xcode/xcode-mark-line-comment) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-08T10:21:56+00:00`
  **NeKI brief:** Shows how // MARK: comments create navigable sections in Xcode, but treats a growing number of marks as a signal to split an oversized type. Useful for balancing editor navigation convenience against single-responsibility design.
- [App Launch Time: 7 tips to increase performance - SwiftLee](https://www.avanderlee.com/optimization/launch-time-performance-optimization) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-12-01T08:00:00+00:00`
  **NeKI brief:** Breaks launch latency into loading, initialization, and first-frame work, then prioritizes reductions with profiling. The tips focus on moving or deferring nonessential startup tasks.
- [Adding Views and Modifiers to the Xcode Library](https://useyourloaf.com/blog/adding-views-and-modifiers-to-the-xcode-library) — Use Your Loaf · article catalogue
  **Published:** `2020-11-30T12:57:56+00:00`
  **NeKI brief:** Adds reusable views and modifiers to Xcode's library. Use it when a team wants discoverable drag-in components while keeping their implementation in ordinary source files.
- [Multi-cursor editing in Xcode | Sarunw](https://sarunw.com/posts/multi-cursor-editing-in-xcode) — Sarunw · article catalogue
  **Published:** `2020-11-11`
  **NeKI brief:** Demonstrates Xcode's multi-cursor editing workflow for placing several insertion points and applying the same change across repeated code. It is a practical navigation and refactoring aid when a small, visually obvious edit does not warrant a broad search-and-replace.
- [Using Swift Packages in Playgrounds](https://useyourloaf.com/blog/using-swift-packages-in-playgrounds) — Use Your Loaf · article catalogue
  **Published:** `2020-10-12T16:06:57+01:00`
  **NeKI brief:** Adds Swift Package dependencies to playgrounds, useful for isolated experiments while preserving package version and module-resolution constraints during iteration.
- [Better print debugging with Xcode breakpoints | Sarunw](https://sarunw.com/posts/better-print-debugging-with-xcode-breakpoints) — Sarunw · article catalogue
  **Published:** `2020-10-12`
  **NeKI brief:** Attach an Xcode breakpoint action to log expressions, commands, or diagnostics without adding temporary print statements to source. Scope the action and continue execution automatically, so an investigation captures runtime values while leaving the repository and normal control flow clean.
- [Understanding the differences between your Core Data model and managed objects](https://www.donnywals.com/understanding-the-differences-between-your-core-data-model-and-managed-objects) — Donny Wals · article catalogue
  **Published:** `2020-10-05T09:39:16+00:00`
  **NeKI brief:** A Core Data model describes persistent schema while managed objects are context-bound runtime instances; separating them prevents mistaken assumptions about thread safety and lifecycle.
- [Overriding UserDefaults for improved productivity - SwiftLee](https://www.avanderlee.com/xcode/overriding-userdefaults-launch-arguments) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-29T07:00:00+00:00`
  **NeKI brief:** Uses Xcode scheme launch arguments to override UserDefaults at process startup, enabling repeatable flags and test configuration. Overrides stay isolated to the run.
- [What does @main do in Swift 5.3?](https://useyourloaf.com/blog/what-does-@main-do-in-swift-5.3) — Use Your Loaf · article catalogue
  **Published:** `2020-09-28T09:59:22+01:00`
  **NeKI brief:** Explains @main as the compiler-recognized entry point for an executable type, replacing boilerplate startup code. The attribute selects lifecycle conventions; it does not make arbitrary initialization safe or asynchronous by itself.
- [SwiftUI Preview Data](https://useyourloaf.com/blog/swiftui-preview-data) — Use Your Loaf · article catalogue
  **Published:** `2020-08-31T09:10:20+01:00`
  **NeKI brief:** Supplies dedicated preview data to SwiftUI, separating fixtures from production initialization so previews remain deterministic, representative, and fast to iterate.
- [Implementing the Side Menu for the iOS Mail App with SwiftUI](https://fatbobman.com/en/posts/swipecell) — Fatbobman · article catalogue
  **Published:** `2020-08-12T06:00:00.000Z`
  **NeKI brief:** Compose a SwiftUI mail-style side menu from configurable buttons and slots, then dismiss it when scrolling begins. Gesture-driven presentation needs explicit coordination with the scroll view, otherwise horizontal actions and vertical navigation compete for input.
- [Menus in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/08/05/menus-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-08-05T00:00:00+00:00`
  **NeKI brief:** SwiftUI menus compose commands and nested actions across platform surfaces. The guide is useful for keeping command intent reusable while adapting menu presentation to macOS, iPadOS and accessibility needs.
- [Launch screens in Xcode: All the options explained - SwiftLee](https://www.avanderlee.com/xcode/launch-screen) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-07-28T07:00:00+00:00`
  **NeKI brief:** Traces launch-screen options from static images to storyboards and Xcode 12's launch-screen configuration, including caching and URL-scheme considerations. Useful for auditing legacy launch assets and avoiding dynamic-content assumptions during startup.
- [Add resources to Swift packages](https://useyourloaf.com/blog/add-resources-to-swift-packages) — Use Your Loaf · article catalogue
  **Published:** `2020-07-20T10:09:29+01:00`
  **NeKI brief:** Adds resources to Swift packages and accesses them through Bundle.module. Use it when a library ships assets, localized strings, or fixtures without assuming an app bundle.
- [Using Core Data with SwiftUI 2.0 and Xcode 12 – Donny Wals](https://www.donnywals.com/using-core-data-with-swiftui-2-0-and-xcode-12) — Donny Wals · article catalogue
  **Published:** `2020-07-20T07:00:48+00:00`
  **NeKI brief:** SwiftUI app lifecycle setup can inject a persistent Core Data container through the environment, keeping view fetches context-bound and previewable.
- [SVG image assets supported in Xcode 12 | Sarunw](https://sarunw.com/posts/svg-image-assets-supported-in-xcode12) — Sarunw · article catalogue
  **Published:** `2020-07-19`
  **NeKI brief:** Explains importing SVG artwork into an Xcode asset catalog, its PDF-like vector treatment, and the format's practical limitations. Use it to align a designer handoff with asset-catalog packaging while validating rendering and platform support against the current Xcode toolchain.
- [Full-screen development with Xcode and the Simulator - SwiftLee](https://www.avanderlee.com/workflow/full-screen-xcode-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-07-07T07:00:00+00:00`
  **NeKI brief:** Configures a focused full-screen workspace with Xcode and the Simulator side by side using macOS Mission Control. Useful as a low-friction workflow adjustment for reducing visual distractions during iterative UI development.
- [SVG Assets in Xcode for Single Scale Images - SwiftLee](https://www.avanderlee.com/xcode/svg-image-assets) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-30T07:00:00+00:00`
  **NeKI brief:** Explains Xcode 12's SVG image assets as single-scale vector resources for Apple platforms, contrasting them with PDF assets and generated @1x/@2x/@3x files. Useful for simplifying scalable icon pipelines while checking asset-rendering constraints.
- [WWDC 2020: 7 Tips to prepare yourself - SwiftLee](https://www.avanderlee.com/optimization/wwdc-2020-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-06-16T07:00:00+00:00`
  **NeKI brief:** Suggests preparing for the fully online WWDC 2020 by reserving time, planning keynote and State of the Union viewing, and organizing sessions and community activities. Useful as historical event-planning context for remote conferences.
- [Easy way to detect a retain cycle in a view controller | Sarunw](https://sarunw.com/posts/easy-way-to-detect-retain-cycle-in-view-controller) — Sarunw · article catalogue
  **Published:** `2020-06-16`
  **NeKI brief:** Detect a suspected view-controller retain cycle by asserting that deinit runs after dismissal, using a symbolic breakpoint or targeted diagnostic instead of leaving print statements in source. This is a fast ownership check before escalating to Instruments for the retaining path.
- [Reclaim disk space by deleting old iOS simulators and Device Support files – Donny Wals](https://www.donnywals.com/delete-old-simulators-and-device-support-files-to-free-disk-space) — Donny Wals · article catalogue
  **Published:** `2020-05-24T12:29:14+00:00`
  **NeKI brief:** Removing obsolete simulator runtimes and device-support data recovers development storage, but the cleanup should preserve SDK versions still required for supported testing.
- [Flipping and Localizing Image Assets](https://useyourloaf.com/blog/flipping-and-localizing-image-assets) — Use Your Loaf · article catalogue
  **Published:** `2020-05-04T10:45:21+01:00`
  **NeKI brief:** Uses asset-catalog directionality and image flipping to support right-to-left interfaces without duplicating every bitmap. Mark directional assets correctly; arbitrary symbols and logos should not be mirrored.
- [Memberwise Initializers for Structure Types | Sarunw](https://sarunw.com/posts/memberwise-initializers-for-structure-types) — Sarunw · article catalogue
  **Published:** `2020-04-16`
  **NeKI brief:** Explains how stored-property defaults and access choices affect Swift's synthesized memberwise initializer. It helps preserve ergonomic struct construction while deciding which properties should remain configurable, receive defaults, or be hidden behind a custom initializer.
- [SwiftUI Previews: Validating views in different states - SwiftLee](https://www.avanderlee.com/swiftui/previews-different-states) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-04-14T07:00:00+00:00`
  **NeKI brief:** Uses SwiftUI previews to render loading, empty, populated, and error states with representative dependencies. State-focused previews reveal layout regressions before running the application.
- [Using @IBSegueAction with Tab Bar Controllers](https://useyourloaf.com/blog/using-@ibsegueaction-with-tab-bar-controllers) — Use Your Loaf · article catalogue
  **Published:** `2020-04-13T11:06:59+01:00`
  **NeKI brief:** Explains connecting tab-bar controller transitions with IBAction-style segue callbacks, preserving storyboard navigation while adding code hooks. Keep route ownership clear so callbacks do not duplicate UIKit's selection state.
- [Xcode Previews for View Controllers](https://useyourloaf.com/blog/xcode-previews-for-view-controllers) — Use Your Loaf · article catalogue
  **Published:** `2020-04-06T10:21:00+01:00`
  **NeKI brief:** Shows using Xcode previews for UIKit view controllers through a preview wrapper. This shortens visual iteration, while production lifecycle, navigation, and injected dependencies still need normal integration tests.
- [Find and copy Xcode device support files – Donny Wals](https://www.donnywals.com/find-and-copy-xcode-device-support-files) — Donny Wals · article catalogue
  **Published:** `2020-04-01T07:30:37+00:00`
  **NeKI brief:** Device-support files let older Xcode installations communicate with newer iOS versions, but copied support data must match the debugging toolchain's expectations.
- [Drag and drop in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/04/01/drag-and-drop-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-04-01T00:00:00+00:00`
  **NeKI brief:** SwiftUI drag and drop transfers item representations through explicit providers and drop handlers. Follow it to separate transferable data from destination-specific mutation and validation.
- [SF Symbols: What is it, and how to use? | Sarunw](https://sarunw.com/posts/sf-symbols-1) — Sarunw · article catalogue
  **Published:** `2020-03-17`
  **NeKI brief:** Introduces SF Symbols as text-aligned system imagery and shows configuration through fonts, weights, scales, and preferredSymbolConfiguration in UIKit and SwiftUI. Use it when symbol geometry must track surrounding typography, then confirm the desired symbol and availability for the deployment target.
- [How to create code snippets in Xcode | Sarunw](https://sarunw.com/posts/how-to-create-code-snippets-in-xcode) — Sarunw · article catalogue
  **Published:** `2020-03-12`
  **NeKI brief:** Creates and manages Xcode code snippets with placeholders, autocomplete, and drag-and-drop, turning repeated source patterns into editable local templates rather than copying fragile boilerplate between files.
- [Xcode Build Configuration Files - NSHipster](https://nshipster.com/xcconfig) — NSHipster · article catalogue
  **Published:** `2020-02-27T00:00:00-08:00`
  **NeKI brief:** Explains Xcode configuration files as a way to separate build settings from project files. Use it to route environment-specific values, shared target settings, and CI overrides into reviewable text configuration.
- [XCTest Error Handling Improvements](https://useyourloaf.com/blog/xctest-error-handling-improvements) — Use Your Loaf · article catalogue
  **Published:** `2020-02-17T11:04:16+00:00`
  **NeKI brief:** Explains XCTest error assertions that preserve thrown-error context instead of reducing failures to Boolean checks. Use it when modernizing legacy tests and ensuring diagnostics identify both the failing operation and its underlying error.
- [Testing push notifications in the Simulator with Xcode 11.4 – Donny Wals](https://www.donnywals.com/testing-push-notifications-in-the-simulator-with-xcode-11-4) — Donny Wals · article catalogue
  **Published:** `2020-02-12T08:00:46+00:00`
  **NeKI brief:** Simulator push-notification testing shortens iteration by injecting payloads locally, while production delivery, entitlement, and token behavior still need device coverage.
- [Static and Dynamic Callable Types in Swift - NSHipster](https://nshipster.com/callable) — NSHipster · article catalogue
  **Published:** `2020-02-12T00:00:00-08:00`
  **NeKI brief:** Explores Swift's `callAsFunction` feature for making type instances callable. Follow it when designing DSL-like APIs or function objects, while weighing discoverability, overload ambiguity, and whether call syntax hides important domain intent.
- [Xcode Test Plans](https://useyourloaf.com/blog/xcode-test-plans) — Use Your Loaf · article catalogue
  **Published:** `2020-01-27T10:04:16+00:00`
  **NeKI brief:** Uses Xcode test plans to select configurations, arguments, and test subsets without duplicating schemes. Plans make CI matrices explicit, while shared mutable settings should be minimized to keep runs reproducible.
- [Five tips to write better todos in Xcode – Donny Wals](https://www.donnywals.com/five-tips-to-write-better-todos-in-xcode) — Donny Wals · article catalogue
  **Published:** `2020-01-08T08:30:08+00:00`
  **NeKI brief:** Shares a workflow for organizing TODO comments in Xcode so unfinished work remains visible and actionable. Use it when shaping lightweight code-review and maintenance conventions.
- [Xcode Preview Snips | Swiftjective-C](https://swiftjectivec.com/Xcode-Preview-Snips) — Swiftjective-C · article catalogue
  **Published:** `2020-01-08T00:00:00-06:00`
  **NeKI brief:** Xcode previews can inject size category, color scheme, and layout direction to exercise accessibility, dark mode, and right-to-left layouts without repeated simulator build-and-run cycles.
- [Getting ready to publish your app on the App Store – Donny Wals](https://www.donnywals.com/getting-ready-to-publish-your-app-on-the-app-store) — Donny Wals · article catalogue
  **Published:** `2019-12-24T08:00:25+00:00`
  **NeKI brief:** App Store publication requires coordinated signing, metadata, screenshots, review requirements, and release controls, turning shipping into an operational checklist.
- [Dependency injection with Storyboards and Xcode 11 – Donny Wals](https://www.donnywals.com/dependency-injection-with-storyboards-and-xcode-11) — Donny Wals · article catalogue
  **Published:** `2019-12-23T08:00:51+00:00`
  **NeKI brief:** Storyboard dependency injection uses scene creation and preparation hooks to supply collaborators, avoiding hidden service lookups in view-controller lifecycle code.
- [Installing multiple Xcode versions with xcversion – Donny Wals](https://www.donnywals.com/installing-multiple-xcode-versions-with-xcversion) — Donny Wals · article catalogue
  **Published:** `2019-12-18T08:45:22+00:00`
  **NeKI brief:** Managing multiple Xcode versions supports project-specific SDK and compiler needs, but command-line selection and simulator compatibility must be verified per workspace.
- [Breaking an app up into modules – Donny Wals](https://www.donnywals.com/breaking-an-app-up-into-modules) — Donny Wals · article catalogue
  **Published:** `2019-12-15T08:00:44+00:00`
  **NeKI brief:** Modules isolate feature and infrastructure dependencies behind explicit package boundaries, improving build and ownership clarity while adding integration and tooling cost.
- [Using Xcode’s memory graph to find memory leaks – Donny Wals](https://www.donnywals.com/using-xcodes-memory-graph-to-find-memory-leaks) — Donny Wals · article catalogue
  **Published:** `2019-12-09T08:00:50+00:00`
  **NeKI brief:** Xcode's memory graph exposes retained-object relationships, making cycles and unexpected ownership paths inspectable before they become persistent memory growth.
- [The some keyword in Swift explained – Donny Wals](https://www.donnywals.com/opaque-result-types-and-the-some-keyword-in-swift) — Donny Wals · article catalogue
  **Published:** `2019-12-06T08:00:40+00:00`
  **NeKI brief:** Opaque result types expose a protocol contract while retaining one hidden concrete type, preserving specialization without exposing implementation details to callers.
- [Manually symbolicate crash reports | Sarunw](https://sarunw.com/posts/symbolicate-crash-reports) — Sarunw · article catalogue
  **Published:** `2019-12-05`
  **NeKI brief:** Walks through manually symbolicating an iOS crash report by locating the matching dSYM and applying the symbolication tools to unsymbolicated addresses. It is useful for diagnosing crashes when an external reporting service has not already resolved the stack frames.
- [Xcode 11 Git Stashing](https://useyourloaf.com/blog/xcode-11-git-stashing) — Use Your Loaf · article catalogue
  **Published:** `2019-11-18T10:12:26+00:00`
  **NeKI brief:** Uses Xcode's Git stash workflow to temporarily shelve changes while switching tasks. Stashes are convenient but opaque compared with focused commits; label and inspect them before applying across diverged branches.
- [Configuring projects with xcconfig – Donny Wals](https://www.donnywals.com/configuring-projects-with-xcconfig) — Donny Wals · article catalogue
  **Published:** `2019-11-13T07:00:05+00:00`
  **NeKI brief:** xcconfig files centralize build settings per configuration, avoiding target-setting drift while keeping identifiers and environment values reviewable in source control.
- [Secret Management on iOS - NSHipster](https://nshipster.com/secrets) — NSHipster · article catalogue
  **Published:** `2019-11-12T00:00:00-08:00`
  **NeKI brief:** Discusses managing secrets in iOS projects and the risks of embedding credentials in app binaries. Use it to route Keychain, build configuration, and server-mediated secret handling decisions.
- [Xcode 11 environmental overrides](https://useyourloaf.com/blog/xcode-11-environmental-overrides) — Use Your Loaf · article catalogue
  **Published:** `2019-11-11T13:33:56+00:00`
  **NeKI brief:** Shows Xcode preview environment overrides for traits such as Dynamic Type and accessibility-related settings. Follow it to exercise alternate interface conditions during development before those configurations become manual simulator-only checks.
- [Add iOS 12 support to a new Xcode 11 Project – Donny Wals](https://www.donnywals.com/add-ios-12-support-to-a-new-xcode-11-project) — Donny Wals · article catalogue
  **Published:** `2019-11-08T12:48:40+00:00`
  **NeKI brief:** Supporting an older iOS target in a newer Xcode project requires availability-aware APIs and compatible lifecycle choices, not just lowering the deployment setting.
- [Coercion of implicitly unwrappable value](https://useyourloaf.com/blog/coercion-of-implicitly-unwrappable-value) — Use Your Loaf · article catalogue
  **Published:** `2019-11-04T12:11:43+00:00`
  **NeKI brief:** Explains how implicitly unwrapped optionals can be coerced to ordinary optionals or values, and where that masks initialization bugs. Prefer making optionality explicit at boundaries rather than relying on a deferred crash.
- [Github Actions for iOS projects | Sarunw](https://sarunw.com/posts/github-actions-for-ios-projects) — Sarunw · article catalogue
  **Published:** `2019-11-04`
  **NeKI brief:** Set up iOS CI in GitHub Actions with repository workflow files that build, test, collect relevant failure artifacts, and control distribution credentials. Keep signing and TestFlight delivery isolated from ordinary validation jobs so pull-request feedback stays fast and secrets remain scoped.
- [Testing App Launch Time](https://useyourloaf.com/blog/testing-app-launch-time) — Use Your Loaf · article catalogue
  **Published:** `2019-10-28T10:29:53+00:00`
  **NeKI brief:** Measures launch performance with repeatable startup scenarios instead of subjective timing. Separate process launch, dependency initialization, and first-frame work so optimization targets correspond to user-visible delays.
- [Understanding the iOS 13 Scene Delegate – Donny Wals](https://www.donnywals.com/understanding-the-ios-13-scene-delegate) — Donny Wals · article catalogue
  **Published:** `2019-10-28T07:30:21+00:00`
  **NeKI brief:** Explains the iOS 13 scene lifecycle and how scene delegates divide responsibility from the application delegate. Use it when migrating lifecycle code or diagnosing multi-window state and connection events.
- [Take a screenshot and record a video in iOS Simulator | Sarunw](https://sarunw.com/posts/take-screenshot-and-record-video-in-ios-simulator) — Sarunw · article catalogue
  **Published:** `2019-10-24`
  **NeKI brief:** Shows the built-in Simulator workflows for capturing screenshots and recording video, without introducing external tooling. It is a concise reference for producing reproducible visual evidence during UI development, demos, and bug reports.
- [UINavigationBar changes in iOS13, Part2: UISearchController | Sarunw](https://sarunw.com/posts/uinavigationbar-changes-in-ios13-part2) — Sarunw · article catalogue
  **Published:** `2019-10-23`
  **NeKI brief:** Continues iOS 13 navigation-bar migration with appearance customization details and compatibility considerations. Use it when reconciling legacy bar properties with UINavigationBarAppearance across deployment targets.
- [MetricKit - NSHipster](https://nshipster.com/metrickit) — NSHipster · article catalogue
  **Published:** `2019-10-21T00:00:00-07:00`
  **NeKI brief:** Explains MetricKit's deferred, aggregated performance and diagnostic payloads, contrasting them with interactive profiling. Follow it when designing production telemetry that must respect device privacy and the framework's delivery cadence.
- [Xcode UI Testing Cheat Sheet – Hacking with Swift](https://www.hackingwithswift.com/articles/148/xcode-ui-testing-cheat-sheet) — Hacking with Swift articles · article catalogue
  **Published:** `2019-10-14T22:37:01+00:00`
  **NeKI brief:** Xcode UI tests locate controls through accessibility queries and synchronize on eventual UI state, making tests resilient when identifiers are explicit but brittle when timing is implicit.
- [SwiftUI Previews on macOS Catalina and Xcode 11 - NSHipster](https://nshipster.com/swiftui-previews) — NSHipster · article catalogue
  **Published:** `2019-10-14T00:00:00-07:00`
  **NeKI brief:** Explains SwiftUI previews as a fast way to inspect views under alternate environments and data states. Use that workflow to include accessibility sizes and appearances in visual checks before running full UI tests.
- [Mastering the assistant editor in Xcode 11 - SwiftLee](https://www.avanderlee.com/xcode/xcode-assistant-editor) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-10-01T07:00:32+00:00`
  **NeKI brief:** Explains Xcode 11's Assistant Editor as a second context-aware source pane and shows how editor placement and navigation changed. Useful for restoring a predictable two-editor workflow after migrating from earlier Xcode behavior.
- [5 Xcode breakpoints tips you might not yet know - SwiftLee](https://www.avanderlee.com/debugging/xcode-breakpoints-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-09-24T19:12:44+00:00`
  **NeKI brief:** Shows conditional, symbolic, exception, and action breakpoints plus logging and auto-continue behavior. These options capture state without repeatedly editing source.
- [iOS 13 - NSHipster](https://nshipster.com/ios-13) — NSHipster · article catalogue
  **Published:** `2019-09-23T00:00:00-07:00`
  **NeKI brief:** This iOS 13 tour surfaces lesser-known APIs including LinkPresentation, on-device speech recognition, WebSocket tasks, background tasks, content-type annotations and storyboard creators. Use it to identify legacy adoption points, then verify current availability and replacements.
- [UINavigationBar changes in iOS13 | Sarunw](https://sarunw.com/posts/uinavigationbar-changes-in-ios13) — Sarunw · article catalogue
  **Published:** `2019-09-19`
  **NeKI brief:** Details iOS 13 UINavigationBar appearance changes and the new appearance APIs. Follow it when a navigation bar unexpectedly changes styling after deployment and you need deterministic standard, compact, and scroll-edge configuration.
- [Scroll View Layouts With Interface Builder](https://useyourloaf.com/blog/scroll-view-layouts-with-interface-builder) — Use Your Loaf · article catalogue
  **Published:** `2019-09-16T10:02:22+01:00`
  **NeKI brief:** Builds scroll-view layouts in Interface Builder with constraints that define content size correctly. Use it when legacy UIKit screens need Dynamic Type-safe scrolling without ambiguous content or frame layout.
- [Xcode Instruments usage to improve app performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-08-20T07:00:46+00:00`
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [Editing A Swift Package](https://useyourloaf.com/blog/editing-a-swift-package) — Use Your Loaf · article catalogue
  **Published:** `2019-08-19T09:57:45+01:00`
  **NeKI brief:** Explains editing a Swift package locally while an app consumes it, supporting rapid dependency development. Use it when switching between package checkout and resolved dependency without losing reproducible project configuration.
- [Creating Swift Packages in Xcode](https://useyourloaf.com/blog/creating-swift-packages-in-xcode) — Use Your Loaf · article catalogue
  **Published:** `2019-08-12T12:21:28+01:00`
  **NeKI brief:** Creates a Swift Package in Xcode with targets and tests, establishing a modular build boundary. Package resources and access control must be configured explicitly when code moves out of the app target.
- [Xcode Source Control Accounts](https://useyourloaf.com/blog/xcode-source-control-accounts) — Use Your Loaf · article catalogue
  **Published:** `2019-08-05T10:45:41+01:00`
  **NeKI brief:** Configures Xcode source-control accounts and authentication so repository operations use the intended identity. Keep credentials scoped and verify the selected account before pushing to avoid silently attributing work incorrectly.
- [Xcode refactoring options explained with examples - SwiftLee](https://www.avanderlee.com/swift/xcode-refactoring) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-30T08:00:12+00:00`
  **NeKI brief:** Surveys Xcode refactoring commands for renaming symbols, extracting methods, and restructuring Swift code while preserving references. Tool-assisted edits reduce mechanical mistakes.
- [SwiftUI and State Management Corrections](https://www.pointfree.co/blog/posts/30-swiftui-and-state-management-corrections) — Point-Free · article catalogue
  **Published:** `2019-07-30T06:00:00Z`
  **NeKI brief:** Corrections to SwiftUI state guidance are valuable because ownership and identity mistakes can create stale or duplicated UI. The article routes readers to revised reasoning rather than preserving an obsolete pattern.
- [Unused images and resources clean up in Xcode - SwiftLee](https://www.avanderlee.com/optimization/unused-images-clean-up) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-23T07:00:01+00:00`
  **NeKI brief:** Identifies unused image assets through build outputs and asset-catalog inspection, then removes candidates safely. Cleanup reduces bundle size while requiring checks for runtime-generated names.
- [Better Storyboards with Xcode 11](https://useyourloaf.com/blog/better-storyboards-with-xcode-11) — Use Your Loaf · article catalogue
  **Published:** `2019-07-15T10:15:46+01:00`
  **NeKI brief:** Collects Xcode 11 storyboard techniques for safer UIKit composition and maintenance. Follow it when improving reusable scene structure, previewability, or constraints in a legacy storyboard-heavy project.
- [Using Xcode Previews with existing UIKit views without using SwiftUI - SwiftLee](https://www.avanderlee.com/xcode/xcode-previews) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-06-18T07:00:26+00:00`
  **NeKI brief:** Uses Xcode 11 previews for existing UIView and UIViewController types through lightweight PreviewProvider wrappers, so UIKit screens can iterate in the canvas without a SwiftUI rewrite. Useful for incremental UI modernization.
- [Conditional Compilation, Part 3: App Extensions | Dave DeLong](https://davedelong.com/blog/2019/04/09/conditional-compilation-part-3) — Dave DeLong · article catalogue
  **Published:** `2019-04-09T00:00:00+00:00`
  **NeKI brief:** Shows conditional compilation strategies for app extensions and target-specific code. Follow it when sharing Swift sources across application and extension targets without leaking unavailable APIs into a build.
- [Swift 5 Frozen enums](https://useyourloaf.com/blog/swift-5-frozen-enums) — Use Your Loaf · article catalogue
  **Published:** `2019-04-08T11:39:31+01:00`
  **NeKI brief:** Explains frozen enums and their effect on exhaustive switching and ABI resilience. Use it when maintaining libraries and deciding whether clients may rely on a closed set of cases.
- [How to test your user interface using Xcode – Hacking with Swift](https://www.hackingwithswift.com/articles/83/how-to-test-your-user-interface-using-xcode) — Hacking with Swift articles · article catalogue
  **Published:** `2019-03-29T23:43:20+00:00`
  **NeKI brief:** UI tests exercise the app through accessibility-facing interactions, catching navigation regressions that unit tests miss while costing more runtime and setup stability.
- [XcodeKit and Xcode Source Editor Extensions - NSHipster](https://nshipster.com/xcode-source-extensions) — NSHipster · article catalogue
  **Published:** `2019-03-25T00:00:00-07:00`
  **NeKI brief:** Introduces Xcode Source Editor Extensions for commands that read or transform selected source text. Use it when automating editor workflows and deciding how command input, output, and completion should be handled.
- [LocalizedError, RecoverableError, CustomNSError - NSHipster](https://nshipster.com/swift-foundation-error-protocols) — NSHipster · article catalogue
  **Published:** `2019-03-18T00:00:00-07:00`
  **NeKI brief:** Compares LocalizedError, RecoverableError, and CustomNSError for presenting and bridging failures. Use it when designing error types that need user-facing recovery guidance, NSError compatibility, or localized diagnostics.
- [Unused localized strings clean up from a Strings file - SwiftLee](https://www.avanderlee.com/xcode/unused-localized-strings) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-03-12T10:59:21+00:00`
  **NeKI brief:** Describes scanning localization files for keys no longer referenced by source and removing confirmed leftovers. Useful for keeping growing Strings resources maintainable, while recognizing that dynamic lookup needs manual review.
- [Speeding up development: a collection of tips - SwiftLee](https://www.avanderlee.com/optimization/speeding-up-development-a-collection-of-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-02-12T08:00:02+00:00`
  **NeKI brief:** Groups productivity practices around focus, automation, learning, and mastery of development tools. Useful as a workflow checklist for reducing context switching and repetitive work, not as a framework-specific optimization guide.
- [Creating Strings From Raw Text In Swift 5](https://useyourloaf.com/blog/creating-strings-from-raw-text-in-swift-5) — Use Your Loaf · article catalogue
  **Published:** `2019-02-11T10:25:44+00:00`
  **NeKI brief:** Uses Swift raw string literals to embed text containing quotes or backslashes without escape noise. Raw delimiters improve fixture readability, while interpolation and delimiter count still require deliberate syntax.
- [Character Properties in Swift 5](https://useyourloaf.com/blog/character-properties-in-swift-5) — Use Your Loaf · article catalogue
  **Published:** `2019-02-04T10:20:19+00:00`
  **NeKI brief:** Explores Unicode-aware Character properties in Swift so code can classify text without assuming ASCII bytes. This is safer for international input, though user-perceived characters may span multiple scalars.
- [Faster App Setup For Unit Tests](https://useyourloaf.com/blog/faster-app-setup-for-unit-tests) — Use Your Loaf · article catalogue
  **Published:** `2019-01-28T10:34:42+00:00`
  **NeKI brief:** Describes reducing application launch overhead for unit tests by separating test setup from full app initialization. Follow it when test suites are slow because production composition runs unnecessarily for isolated cases.
- [UI Testing Quick Guide](https://useyourloaf.com/blog/ui-testing-quick-guide) — Use Your Loaf · article catalogue
  **Published:** `2018-12-31T12:58:19+00:00`
  **NeKI brief:** Outlines XCTest UI testing around launch, queries, actions, and assertions. Stable accessibility identifiers make tests resilient; coordinate taps and timing sleeps should remain last-resort fallbacks.
- [Cheat sheet examples for Xcode and Swift development - SwiftLee](https://www.avanderlee.com/workflow/cheat-sheet-xcode-swift) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-12-26T14:24:57+00:00`
  **NeKI brief:** Collects compact references for assert/precondition/fatalError, Xcode shortcuts, and Git commands. Useful as a desk-side lookup for daily development decisions, especially distinguishing recoverable checks from deliberate process termination.
- [SwiftLee 2018 in review: Top Swift Development blog posts](https://www.avanderlee.com/swift/swiftlee-2018-in-review-top-swift-development-blog-posts) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-12-18T07:16:51+00:00`
  **NeKI brief:** Reviews SwiftLee’s 2018 readership and highlights the year’s most-read Swift development articles. Useful as a curated route into older topics, with the caveat that APIs and recommendations may reflect that release era.
- [Silencing Specific Build Warnings | Dave DeLong](https://davedelong.com/blog/2018/12/15/silencing-specific-build-warnings) — Dave DeLong · article catalogue
  **Published:** `2018-12-15T00:00:00+00:00`
  **NeKI brief:** Selective warning suppression documents an intentional exception without hiding unrelated diagnostics, preserving compiler feedback while containing noisy third-party or generated-code warnings.
- [Handling System Alerts In UI Tests](https://useyourloaf.com/blog/handling-system-alerts-in-ui-tests) — Use Your Loaf · article catalogue
  **Published:** `2018-12-10T12:43:10+00:00`
  **NeKI brief:** Handles permission and system alerts in UI tests with predicates and explicit expectations. Tests should synchronize on alert existence rather than fixed delays, reducing flakiness across simulator speeds.
- [Xcode 10 Random And Parallel Tests](https://useyourloaf.com/blog/xcode-10-random-and-parallel-tests) — Use Your Loaf · article catalogue
  **Published:** `2018-12-03T09:37:58+00:00`
  **NeKI brief:** Configures randomized and parallel XCTest execution to expose order dependencies and shared-state races. Isolation and deterministic fixtures are prerequisites before trusting failures as product regressions.
- [Speeding up with Xcode Behaviors - SwiftLee](https://www.avanderlee.com/xcode/xcode-behaviours-optimized) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-11-27T14:10:31+00:00`
  **NeKI brief:** Configures Xcode Behaviors to open issue or test navigators on failures and start debugging in a focused tab. Useful for shortening the feedback loop after builds, tests, or breakpoints without adding project code.
- [Swift Development with Visual Studio Code - NSHipster](https://nshipster.com/vscode) — NSHipster · article catalogue
  **Published:** `2018-11-19T00:00:00-08:00`
  **NeKI brief:** Explores using Visual Studio Code for Swift development and the tooling integration required outside Xcode. Use it when evaluating language-server, build, and debugging workflows for package-based Swift projects.
- [Shortcuts essentials in Xcode to speed up your workflow - SwiftLee](https://www.avanderlee.com/workflow/essential-shortcuts-xcode-workflow) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-10-16T11:04:28+00:00`
  **NeKI brief:** Demonstrates Xcode shortcuts for running without rebuilding, jumping to definitions, opening document items, and using the assistant editor. Useful for reducing mouse-driven navigation and preserving coding flow during everyday maintenance.
- [Connecting Xcode To A Running Process](https://useyourloaf.com/blog/connecting-xcode-to-a-running-process) — Use Your Loaf · article catalogue
  **Published:** `2018-10-15T11:27:45+01:00`
  **NeKI brief:** Connects Xcode's debugger to an already-running process to inspect a production-like state without relaunching. Attach debugging preserves the current session, but symbols and matching build artifacts must be available.
- [Article updates, 2018 edition | Cocoa with Love](https://www.cocoawithlove.com/blog/updating-for-2018.html) — Cocoa with Love · article catalogue
  **Published:** `2018-10-09`
  **NeKI brief:** The 2018 update log shows how a large article corpus is kept coherent across Xcode, Swift, and OS releases, with build-system regressions becoming part of maintenance cost.
- [PhotoKit’s data model – Ole Begemann](https://oleb.net/2018/photos-data-model) — Ole Begemann · article catalogue
  **Published:** `2018-09-28T15:36:36Z`
  **NeKI brief:** PhotoKit separates assets, resources, and changes, so an app should request the representation it needs rather than assume a thumbnail is the original. Understanding those layers prevents unnecessary downloads and makes authorization failures easier to handle.
- [Xcode 10 Library Tips](https://useyourloaf.com/blog/xcode-10-library-tips) — Use Your Loaf · article catalogue
  **Published:** `2018-09-24T12:23:32+01:00`
  **NeKI brief:** Surveys Xcode library features for locating code snippets, media, and interface components efficiently. Libraries speed discovery, but inserted templates should be reviewed for project conventions and availability.
- [Updating to Swift 4.2 with Xcode 10 using related sources - SwiftLee](https://www.avanderlee.com/swift/updating-swift-4-2) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-09-17T20:32:29+00:00`
  **NeKI brief:** Summarizes Swift 4.2 migration conveniences such as self in closures, #warning replacing TODO markers, enum case iteration, and random-value APIs. Useful when modernizing older code alongside Xcode 10’s migration guidance.
- [Command-click on code options and possibilities in Xcode - SwiftLee](https://www.avanderlee.com/xcode/command-click-code-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-09-10T20:13:04+00:00`
  **NeKI brief:** Explains Xcode’s Command-click menu for callers, rename-in-scope, extraction, and navigation, plus how to restore definition-jump behavior. Useful for discovering refactoring actions without leaving the editor.
- [The 2018 Macbook Pro – Ole Begemann](https://oleb.net/2018/macbook-pro) — Ole Begemann · article catalogue
  **Published:** `2018-09-07T14:59:26Z`
  **NeKI brief:** Hardware retrospectives are useful when they connect observed performance to workload, thermals, and tooling rather than benchmark numbers alone. This report provides context for deciding whether a development-machine upgrade changes actual iteration bottlenecks.
- [Debugging breakpoints as a replacement for prints - SwiftLee](https://www.avanderlee.com/debugging/debugging-breakpoints) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-07-31T12:00:53+00:00`
  **NeKI brief:** Uses reusable Xcode breakpoints, conditions, and actions as a cleaner alternative to temporary print statements. Useful for inspecting state repeatedly while keeping diagnostic code out of production sources.
- [Nullability warnings with libextobjc’s @keypath macro – Ole Begemann](https://oleb.net/2018/@keypath) — Ole Begemann · article catalogue
  **Published:** `2018-07-27T21:31:14Z`
  **NeKI brief:** The Objective-C `@keypath` macro turns a property expression into a checked key-path string, reducing typos in KVO and bindings. Nullability warnings still depend on macro expansion and declarations, so the convenience does not remove annotation work.
- [Updating Strings For Swift 4.2](https://useyourloaf.com/blog/updating-strings-for-swift-4.2) — Use Your Loaf · article catalogue
  **Published:** `2018-07-23T09:05:33+01:00`
  **NeKI brief:** Covers Swift 4.2 string API migration and Unicode-aware indexing differences. Update code around String.Index rather than assuming integer offsets, especially for localized and emoji-containing text.
- [Swift GYB - NSHipster](https://nshipster.com/swift-gyb) — NSHipster · article catalogue
  **Published:** `2018-07-09T00:00:00-07:00`
  **NeKI brief:** Explains Swift's GYB template tool for generating repetitive source code. Use it when evaluating code-generation maintenance, build integration, and the trade-off against hand-written abstractions.
- [Core Data Debugging in Xcode using launch arguments - SwiftLee](https://www.avanderlee.com/debugging/core-data-debugging-xcode) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-07-03T10:00:11+00:00`
  **NeKI brief:** Uses launch arguments and Xcode diagnostics to inspect Core Data SQL, query performance, thread-safety violations, and migration behavior. Useful for turning opaque persistence bugs into observable store-level evidence.
- [Using Xcode custom file templates with GIT - SwiftLee](https://www.avanderlee.com/workflow/xcode-custom-file-templates-git) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-26T14:00:45+00:00`
  **NeKI brief:** Stores user-defined Xcode file templates in a Git repository and shares them across a team. Useful for standardizing repetitive file structure while keeping template evolution reviewable and recoverable.
- [Upgrading To Swift 4.2](https://useyourloaf.com/blog/upgrading-to-swift-4.2) — Use Your Loaf · article catalogue
  **Published:** `2018-06-25T15:00:00+01:00`
  **NeKI brief:** Provides a compiler-upgrade workflow that surfaces language and SDK changes incrementally. Keep migration changes small and tested, since automatic fix-its may preserve compilation without preserving semantics.
- [Useful less known Xcode tips to improve your workflow - SwiftLee](https://www.avanderlee.com/workflow/useful-xcode-tips) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-19T07:00:42+00:00`
  **NeKI brief:** Collects lesser-known Xcode actions such as Edit All in Scope, custom search scopes, and filtered test or issue views. Useful for making navigation and failure triage faster without changing project configuration.
- [Enabling newly added opt-in features in Xcode 10 - SwiftLee](https://www.avanderlee.com/xcode/optin-features-xcode-10) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-06-05T20:04:39+00:00`
  **NeKI brief:** Shows Xcode 10 settings worth opting into, including code folding, incremental builds, optimization levels, faster testing, and #warning markers. Useful for tuning the development environment while understanding which changes affect build or test behavior.
- [Update to Swift 4.1 with Xcode 9.3 using related sources](https://www.avanderlee.com/swift/update-to-swift-4-1) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-03-30T09:58:40+00:00`
  **NeKI brief:** Provides a historical migration checklist for Swift 4.1 and Xcode 9.3, including related release resources. Keep it for migration-history context only; modern projects need current Swift migration documentation.
- [Replacing flatMap With compactMap](https://useyourloaf.com/blog/replacing-flatmap-with-compactmap) — Use Your Loaf · article catalogue
  **Published:** `2018-02-12T11:37:22+00:00`
  **NeKI brief:** Explains the rename from flatMap to compactMap for optional-filtering transforms, making intent clearer. Update code carefully because true flattening still belongs to flatMap and has different semantics.
- [Creating Custom Xcode Project Templates](https://useyourloaf.com/blog/creating-custom-xcode-project-templates) — Use Your Loaf · article catalogue
  **Published:** `2018-01-29T10:18:28+00:00`
  **NeKI brief:** Creates custom Xcode project templates to standardize new-target structure and metadata. Templates reduce repetitive setup, but must be maintained when build settings and platform requirements change.
- [Changing Xcode Header Comment](https://useyourloaf.com/blog/changing-xcode-header-comment) — Use Your Loaf · article catalogue
  **Published:** `2017-12-18T14:34:45+00:00`
  **NeKI brief:** Configures Xcode file-header templates so generated files use appropriate attribution and metadata. Keep headers minimal and avoid volatile details that cause unnecessary diffs or imply ownership incorrectly.
- [A view construction syntax | Cocoa with Love](https://www.cocoawithlove.com/blog/a-view-construction-syntax.html) — Cocoa with Love · article catalogue
  **Published:** `2017-12-15`
  **NeKI brief:** The proposed typed view syntax carries inherited parameters and optional configuration without parentheses or type repetition, improving composition while introducing a custom DSL that teammates must learn.
- [Advanced Swift, third edition – Ole Begemann](https://oleb.net/blog/2017/11/advanced-swift-3) — Ole Begemann · article catalogue
  **Published:** `2017-11-23T19:03:00Z`
  **NeKI brief:** The Advanced Swift edition update uses concrete collection and generics examples to expose performance and type-system trade-offs. It is useful routing context for deeper mechanisms, not a substitute for current language documentation.
- [@objc Warnings Upgrading To Swift 4](https://useyourloaf.com/blog/@objc-warnings-upgrading-to-swift-4) — Use Your Loaf · article catalogue
  **Published:** `2017-10-26T15:43:38+01:00`
  **NeKI brief:** Diagnoses Swift 4 @objc inference warnings and makes Objective-C exposure explicit. Restricting interop surface avoids accidental runtime dispatch, while required selectors must remain correctly annotated.
- [How to make Xcode take up less space – Hacking with Swift](https://www.hackingwithswift.com/articles/18/how-to-make-xcode-take-up-less-space) — Hacking with Swift articles · article catalogue
  **Published:** `2017-09-21T19:51:47+00:00`
  **NeKI brief:** Identifies Xcode storage consumers such as Derived Data, archives, and Simulator content. Use it when reclaiming disk space, while confirming targets before removing generated developer artifacts.
- [Xcode 9 Vector Images](https://useyourloaf.com/blog/xcode-9-vector-images) — Use Your Loaf · article catalogue
  **Published:** `2017-09-11T10:27:58+01:00`
  **NeKI brief:** Explains preserving vector data in asset catalogs for runtime scaling and connects that capability with accessibility improvements. It is useful when icon assets must remain crisp as surrounding Dynamic Type-driven layouts grow.
- [Customizing the file header comment and other text macros in Xcode 9 – Ole Begemann](https://oleb.net/blog/2017/07/xcode-9-text-macros) — Ole Begemann · article catalogue
  **Published:** `2017-07-20T18:58:00Z`
  **NeKI brief:** Explains Xcode text macros for file headers and templates. Use it when standardizing generated comment metadata without manually editing every new source file.
- [Adding Playgrounds to Xcode Projects](https://useyourloaf.com/blog/adding-playgrounds-to-xcode-projects) — Use Your Loaf · article catalogue
  **Published:** `2017-04-24T14:04:51+01:00`
  **NeKI brief:** Adds a playground to an Xcode project for focused experiments using project modules. It accelerates API exploration, while imports, access levels, and build configurations may differ from the main target.
- [Using 'swift package fetch' in an Xcode project | Cocoa with Love](https://www.cocoawithlove.com/blog/package-manager-fetch.html) — Cocoa with Love · article catalogue
  **Published:** `2017-01-30`
  **NeKI brief:** Explains wiring Swift Package Manager dependency fetching into an Xcode build before native integration existed, exposing the build-phase and dependency-ordering concerns involved. Follow it for historical build-system trade-offs and CI diagnosis.
- [Easier Core Data Setup with Persistent Containers](https://useyourloaf.com/blog/easier-core-data-setup-with-persistent-containers) — Use Your Loaf · article catalogue
  **Published:** `2017-01-16T13:27:14+00:00`
  **NeKI brief:** Uses NSPersistentContainer to centralize Core Data stack setup, store loading, and context access. The convenience reduces boilerplate, but merge policy and background-context behavior still require explicit application decisions.
- [Compiling a Mac OS 8 application on macOS Sierra | Cocoa with Love](https://www.cocoawithlove.com/blog/porting-from-macos8-to-sierra.html) — Cocoa with Love · article catalogue
  **Published:** `2017-01-12`
  **NeKI brief:** Porting a 1999 Mac OS 8 C++ game to modern Xcode exposes framework and toolchain assumptions, making historical compatibility a concrete exercise in isolating platform dependencies.
- [Core Data Code Generation](https://useyourloaf.com/blog/core-data-code-generation) — Use Your Loaf · article catalogue
  **Published:** `2017-01-02T13:41:20+00:00`
  **NeKI brief:** Covers Core Data managed-object code generation choices and their effect on customization and regeneration. Manual subclasses offer control, while generated code requires keeping model and source ownership aligned.
- [Split View Controller Display Modes](https://useyourloaf.com/blog/split-view-controller-display-modes) — Use Your Loaf · article catalogue
  **Published:** `2016-10-03T11:07:23+01:00`
  **NeKI brief:** Explains UISplitViewController display modes and how they adapt primary and secondary columns. Presentation policy should respond to traits, while state restoration must preserve the user's selected content.
- [_playgroundPrintHook – Ole Begemann](https://oleb.net/blog/2016/09/playground-print-hook) — Ole Begemann · article catalogue
  **Published:** `2016-09-30T18:19:00Z`
  **NeKI brief:** _playgroundPrintHook lets a type customize its Playground representation without changing ordinary description behavior. It is a focused debugging aid, not a stable interchange or logging contract.
- [Updating Cocoa with Love for Swift 3 | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/09/14/updating-cocoawithlove.html) — Cocoa with Love · article catalogue
  **Published:** `2016-09-14`
  **NeKI brief:** The Swift 3 migration records API renames and platform changes as a repeatable compatibility pass, useful for estimating modernization effort rather than treating upgrades as one edit.
- [Swift 3 Warning of Unused Result](https://useyourloaf.com/blog/swift-3-warning-of-unused-result) — Use Your Loaf · article catalogue
  **Published:** `2016-08-01T12:40:57+01:00`
  **NeKI brief:** Addresses Swift's unused-result warning by either consuming meaningful values or explicitly discarding intentionally ignored results. Suppression should be rare because result values often carry failure or state information.
- [Xcode Visual Memory Debugger](https://useyourloaf.com/blog/xcode-visual-memory-debugger) — Use Your Loaf · article catalogue
  **Published:** `2016-07-25T21:18:40+01:00`
  **NeKI brief:** Presents Xcode Visual Memory Debugger, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Enforcing modular code with frameworks in Xcode – Donny Wals](https://www.donnywals.com/enforcing-modular-code-with-frameworks-in-xcode) — Donny Wals · article catalogue
  **Published:** `2016-07-17T14:54:12+00:00`
  **NeKI brief:** Framework boundaries enforce module dependencies at compile time, improving reuse and ownership while adding build, linking, and interface-maintenance cost.
- [Parsing whitespace in an Xcode extension | Cocoa with Love](https://www.cocoawithlove.com/blog/2016/06/25/policing-whitespace.html) — Cocoa with Love · article catalogue
  **Published:** `2016-06-25`
  **NeKI brief:** A pushdown automaton parses Swift whitespace inside an Xcode source-editor extension, showing how lexical state avoids corrupting strings and comments during formatting.
- [WWDC 2016 Viewing Guide](https://useyourloaf.com/blog/wwdc-2016-viewing-guide) — Use Your Loaf · article catalogue
  **Published:** `2016-06-20T12:39:29+01:00`
  **NeKI brief:** Indexes WWDC16 sessions for focused discovery of platform changes. It is a historical routing aid; linked material must be checked for API deprecation and current availability.
- [Styling buttons using the Asset Catalog](https://useyourloaf.com/blog/styling-buttons-using-the-asset-catalog) — Use Your Loaf · article catalogue
  **Published:** `2016-03-07T20:25:03+00:00`
  **NeKI brief:** Uses asset-catalog colors and images to style buttons consistently across appearances. Centralized assets reduce drift, but control states and accessibility contrast still need explicit validation.
- [Clean derived data from Xcode, the simple way – Donny Wals](https://www.donnywals.com/clean-derived-data-from-xcode-the-simple-way) — Donny Wals · article catalogue
  **Published:** `2016-02-26T09:53:11+00:00`
  **NeKI brief:** Clearing DerivedData removes stale build artifacts that can mask project changes, but it also discards local caches and costs a full rebuild.
- [Swift Documentation Quick Guide](https://useyourloaf.com/blog/swift-documentation-quick-guide) — Use Your Loaf · article catalogue
  **Published:** `2016-02-08T12:32:54+00:00`
  **NeKI brief:** Introduces Swift documentation comments and markup for making APIs discoverable in Xcode. Write comments around caller contracts and trade-offs, not restatements of a symbol name.
- [Finding Non-localized Strings](https://useyourloaf.com/blog/finding-non-localized-strings) — Use Your Loaf · article catalogue
  **Published:** `2015-12-21T19:52:10+00:00`
  **NeKI brief:** Finds hard-coded user-facing strings before localization release, separating UI text from stable identifiers. Automated scans help coverage, but pluralization and contextual translations still need human review.
- [Creating scaled images with PDF Vectors](https://useyourloaf.com/blog/creating-scaled-images-with-pdf-vectors) — Use Your Loaf · article catalogue
  **Published:** `2015-10-19T12:12:06+01:00`
  **NeKI brief:** Uses PDF vector assets to generate crisp images at multiple scales from one source. Asset configuration matters for rendering mode and alignment; vectors do not replace accessibility labels or semantic icon choice.
- [Xcode code coverage](https://useyourloaf.com/blog/xcode-code-coverage) — Use Your Loaf · article catalogue
  **Published:** `2015-08-31T20:36:28+01:00`
  **NeKI brief:** Uses Xcode code coverage reports to find unexecuted code paths after tests run. Coverage is a signal for investigation, not a quality score; meaningful assertions matter more than percentage alone.
- [Using Identifiers to Debug Autolayout](https://useyourloaf.com/blog/using-identifiers-to-debug-autolayout) — Use Your Loaf · article catalogue
  **Published:** `2015-08-17T12:54:45+01:00`
  **NeKI brief:** Assigns identifiers to Auto Layout constraints so unsatisfiable-constraint logs point to meaningful layout rules. Diagnostic names shorten debugging, while the fix still requires resolving the competing constraints.
- [Swift Compiler Diagnostics – Ole Begemann](https://oleb.net/blog/2015/08/swift-compiler-diagnostics) — Ole Begemann · article catalogue
  **Published:** `2015-08-10T17:56:00Z`
  **NeKI brief:** Compiler diagnostics become useful when reduced to a minimal expression that reveals failed inference or a type mismatch. The article treats error messages as evidence for restructuring code, not merely obstacles to silence.
- [Swift Whole Module Optimization](https://useyourloaf.com/blog/swift-whole-module-optimization) — Use Your Loaf · article catalogue
  **Published:** `2015-07-27T20:04:43+01:00`
  **NeKI brief:** Covers Swift whole-module optimization as a release-build strategy that allows broader compiler analysis. It may improve performance, but debug iteration and build time trade-offs should guide configuration.
- [Refactoring with Storyboard References](https://useyourloaf.com/blog/refactoring-with-storyboard-references) — Use Your Loaf · article catalogue
  **Published:** `2015-07-20T21:40:10+01:00`
  **NeKI brief:** Uses storyboard references to split a large storyboard into feature-sized files while retaining segue navigation. References reduce merge conflicts, but identifiers and cross-storyboard routes need clear ownership.
- [Using the Address Sanitizer](https://useyourloaf.com/blog/using-the-address-sanitizer) — Use Your Loaf · article catalogue
  **Published:** `2015-07-13T20:53:56+01:00`
  **NeKI brief:** Uses Address Sanitizer to detect memory safety violations such as use-after-free and buffer overruns. Sanitized builds are diagnostic tools; reproduce with relevant inputs before changing ownership code.
- [Swift Standard Library.playground – Ole Begemann](https://oleb.net/blog/2015/06/swift-standard-library-playground) — Ole Begemann · article catalogue
  **Published:** `2015-06-09T15:16:00Z`
  **NeKI brief:** Exploring the standard library in a Playground makes generic algorithms and value behavior inspectable in small experiments. The workflow is useful for testing hypotheses before embedding assumptions in production code.
- [IB_DESIGNABLE Custom Views in Interface Builder](https://useyourloaf.com/blog/ib-designable-custom-views-in-interface-builder) — Use Your Loaf · article catalogue
  **Published:** `2015-06-08T21:27:34+01:00`
  **NeKI brief:** Uses IBDesignable and inspectable properties to preview custom views in Interface Builder. Design-time code must tolerate partial initialization and should not depend on runtime services or unavailable resources.
- [Incrementing Build Numbers in Xcode | Dave DeLong](https://davedelong.com/blog/2015/02/08/incrementing-build-numbers-in-xcode) — Dave DeLong · article catalogue
  **Published:** `2015-02-08T00:00:00+00:00`
  **NeKI brief:** This Xcode build-number workflow automates monotonically increasing version metadata. Follow it for legacy project maintenance, keeping versioning policy in build settings or CI rather than manually editing each release.
- [IBInspectable / IBDesignable - NSHipster](https://nshipster.com/ibinspectable-ibdesignable) — NSHipster · article catalogue
  **Published:** `2015-02-02T00:00:00-08:00`
  **NeKI brief:** IBInspectable and IBDesignable expose custom view configuration and previews in Interface Builder. Use them to shorten UIKit iteration, keeping inspectable properties simple because design-time rendering has a different runtime environment.
- [Modules and Precompiled Headers](https://useyourloaf.com/blog/modules-and-precompiled-headers) — Use Your Loaf · article catalogue
  **Published:** `2014-12-07T21:38:50+00:00`
  **NeKI brief:** Explains module imports and precompiled-header trade-offs in Objective-C build systems. Modules improve dependency clarity, while PCHs can hide broad imports and invalidate builds unexpectedly.
- [Continuous Integration With Xcode Server](https://useyourloaf.com/blog/continuous-integration-with-xcode-server) — Use Your Loaf · article catalogue
  **Published:** `2014-11-02T20:13:37+00:00`
  **NeKI brief:** Describes Xcode Server-based continuous integration as historical workflow context. CI principles endure, but the tooling integration itself should be evaluated against currently supported automation systems.
- [Xcode 6 Objective-C Modernization](https://useyourloaf.com/blog/xcode-6-objective-c-modernization) — Use Your Loaf · article catalogue
  **Published:** `2014-08-19T15:53:20+01:00`
  **NeKI brief:** Reviews Xcode modernization assistance for Objective-C syntax and API updates. Automated rewrites accelerate migration, but compiler-clean code still needs behavioral review and targeted tests.
- [Detecting Layout Problems with a Pseudolanguage](https://useyourloaf.com/blog/detecting-layout-problems-with-a-pseudolanguage) — Use Your Loaf · article catalogue
  **Published:** `2014-08-18T21:35:22+01:00`
  **NeKI brief:** Uses a pseudolanguage to expose clipped text, hard-coded widths, and missing localization flexibility. It is a fast layout stress test, while real right-to-left and translated-language testing remains necessary.
- [Self Sizing Table View Cells](https://useyourloaf.com/blog/self-sizing-table-view-cells) — Use Your Loaf · article catalogue
  **Published:** `2014-08-07T20:25:59+01:00`
  **NeKI brief:** Explains self-sizing table-view cells with Auto Layout and Interface Builder, a key mechanism for Dynamic Type. Follow it when variable text lengths should determine row height instead of relying on hard-coded dimensions.
- [Strings in Swift Updated – Ole Begemann](https://oleb.net/blog/2014/07/swift-strings-updated) — Ole Begemann · article catalogue
  **Published:** `2014-07-22T20:45:00Z`
  **NeKI brief:** The updated Swift string model reinforces Unicode-aware traversal and makes index validity depend on the exact string value. The clarification helps prevent stale-index bugs after mutation or normalization.
- [XCTestCase /XCTestExpectation / measureBlock() - NSHipster](https://nshipster.com/xctestcase) — NSHipster · article catalogue
  **Published:** `2014-07-21T00:00:00-07:00`
  **NeKI brief:** XCTestCase organizes setup, assertions, expectations and performance measurement around isolated test scenarios. Use expectations for asynchronous completion and deterministic fixtures, keeping tests focused on behavior instead of implementation timing.
- [CocoaPods - NSHipster](https://nshipster.com/cocoapods) — NSHipster · article catalogue
  **Published:** `2014-05-26T00:00:00-07:00`
  **NeKI brief:** CocoaPods resolves and integrates third-party dependencies into Xcode projects. Use declared versions and reproducible lockfiles for legacy projects, assessing package-manager migration separately from routine feature work.
- [Running Custom Clang Analyzer Builds](https://useyourloaf.com/blog/running-custom-clang-analyzer-builds) — Use Your Loaf · article catalogue
  **Published:** `2014-04-16T15:44:00+00:00`
  **NeKI brief:** Runs custom Clang Static Analyzer configurations to find memory and API misuse beyond default diagnostics. Treat findings as leads to inspect, then reproduce and prioritize based on actual execution paths.
- [Xcode Plugins - NSHipster](https://nshipster.com/xcode-plugins) — NSHipster · article catalogue
  **Published:** `2014-04-14T00:00:00-07:00`
  **NeKI brief:** Xcode plug-ins historically extended the IDE through unsupported loading mechanisms. Use this only as legacy context; prefer supported extensions, Source Editor commands and external tooling for maintainable modern workflows.
- [Format String Issue Using NSInteger](https://useyourloaf.com/blog/format-string-issue-using-nsinteger) — Use Your Loaf · article catalogue
  **Published:** `2014-04-13T21:10:00+00:00`
  **NeKI brief:** Explains format-specifier mismatches when printing NSInteger across architectures. Use the correct platform-aware format or Swift interpolation to avoid truncation and misleading diagnostics.
- [Configuration Profiles - NSHipster](https://nshipster.com/configuration-profiles) — NSHipster · article catalogue
  **Published:** `2014-04-07T00:00:00-07:00`
  **NeKI brief:** Explains iOS configuration profiles as a managed distribution mechanism for settings and restrictions. Useful for enterprise deployments where device configuration must be explicit, reviewable, and separate from app code.
- [Xcode Debugger Quick Look](https://useyourloaf.com/blog/xcode-debugger-quick-look) — Use Your Loaf · article catalogue
  **Published:** `2014-03-12T20:45:00+00:00`
  **NeKI brief:** Uses Xcode Quick Look to inspect images, views, and values while paused in the debugger. It speeds visual diagnosis, but state changes and timing issues still need reproducible breakpoints or logs.
- [Xcode Key Bindings & Gestures - NSHipster](https://nshipster.com/xcode-key-bindings-and-gestures) — NSHipster · article catalogue
  **Published:** `2013-09-30T00:00:00-07:00`
  **NeKI brief:** Xcode key bindings and gestures can reduce repetitive editing friction. Use team-neutral conventions for shared instructions and keep personalized shortcuts documented only when they affect reproducible project workflows.
- [iOS 7 - NSHipster](https://nshipster.com/ios7) — NSHipster · article catalogue
  **Published:** `2013-09-23T00:00:00-07:00`
  **NeKI brief:** This iOS 7 API tour covers Base64 data encoding, URL components, NSProgress, metadata capture, Safari Reading List, speech synthesis and distance formatting. Use it as legacy context while replacing obsolete patterns with current frameworks.
- [Xcode Snippets - NSHipster](https://nshipster.com/xcode-snippets) — NSHipster · article catalogue
  **Published:** `2013-09-02T00:00:00-07:00`
  **NeKI brief:** Xcode snippets package recurring code patterns for quick editor insertion. Use them for personal boilerplate with placeholders, keeping project-wide patterns in templates or generators where version control and review are possible.
- [Equality - NSHipster](https://nshipster.com/equality) — NSHipster · article catalogue
  **Published:** `2013-08-26T00:00:00-07:00`
  **NeKI brief:** Examines equality as a domain-modeling decision rather than a trivial operator choice. Useful for defining identity and value comparison consistently before collections, caches, and diffing rely on it.
- [Missing The Xcode Automatic Configuration Service](https://useyourloaf.com/blog/missing-the-xcode-automatic-configuration-service) — Use Your Loaf · article catalogue
  **Published:** `2013-08-04T21:17:00+00:00`
  **NeKI brief:** Discusses Xcode automatic configuration services as historical signing and provisioning workflow context. Modern signing should be verified against current Xcode behavior, with credentials and team selection treated as explicit inputs.
- [Xcode Interface Builder Tips](https://useyourloaf.com/blog/xcode-interface-builder-tips) — Use Your Loaf · article catalogue
  **Published:** `2013-06-30T20:20:00+00:00`
  **NeKI brief:** Collects Interface Builder workflow tips for constraints and visual editing. Treat generated settings as source-reviewed configuration, since design-time previews cannot prove runtime lifecycle behavior.
- [UIRefreshControl Fun and Games](https://useyourloaf.com/blog/uirefreshcontrol-fun-and-games) — Use Your Loaf · article catalogue
  **Published:** `2013-06-18T20:57:00+00:00`
  **NeKI brief:** Uses UIRefreshControl to expose pull-to-refresh with a clear begin and end lifecycle. End refreshing only after the requested data path completes, including error and cancellation cases.
- [Object Subscripting - NSHipster](https://nshipster.com/object-subscripting) — NSHipster · article catalogue
  **Published:** `2013-06-17T00:00:00-07:00`
  **NeKI brief:** Objective-C object subscripting maps bracket syntax to keyed or indexed accessor methods. Use it for concise collection access in legacy code, preserving nil and bounds behavior that callers can reason about.
- [Compiler Warnings for Objective-C Developers – Ole Begemann](https://oleb.net/blog/2013/04/compiler-warnings-for-objective-c-developers) — Ole Begemann · article catalogue
  **Published:** `2013-04-25T21:35:00Z`
  **NeKI brief:** Treats Clang warnings as a deliberate code-quality tool, explaining how stricter diagnostics catch dangerous but syntactically valid Objective-C patterns and should be enabled incrementally in legacy targets.
- [Bug Table View State Not Restored When Embedded In Navigation Controller](https://useyourloaf.com/blog/bug-table-view-state-not-restored-when-embedded-in-navigation-controller) — Use Your Loaf · article catalogue
  **Published:** `2013-04-07T21:42:00+00:00`
  **NeKI brief:** Diagnoses table-view state restoration when nested in navigation controllers by tracing containment and restoration identifiers. Fix ownership and encode paths, not the symptom with delayed scrolling.
- [Downloading Old iOS SDK Documentation](https://useyourloaf.com/blog/downloading-old-ios-sdk-documentation) — Use Your Loaf · article catalogue
  **Published:** `2013-04-05T16:08:00+00:00`
  **NeKI brief:** Explains locating archived iOS SDK documentation for maintaining legacy code. Historical docs clarify old behavior, but current deployment and security decisions should use supported documentation.
- [Xcode 4.6 Recommended Build Settings](https://useyourloaf.com/blog/xcode-4-dot-6-recommended-build-settings) — Use Your Loaf · article catalogue
  **Published:** `2013-03-03T15:26:00+00:00`
  **NeKI brief:** Records recommended Xcode 4.6 build settings as historical configuration context. Old settings should not be copied blindly; compare each to current compiler defaults and project requirements.
- [Mac Sandboxing: Location Services Access Requires Outgoing Connections – Ole Begemann](https://oleb.net/blog/2013/01/mac-sandboxing-location-services-outgoing-connections) — Ole Begemann · article catalogue
  **Published:** `2013-01-17T17:00:00Z`
  **NeKI brief:** Explains a macOS sandboxing dependency where Location Services can require outgoing-network entitlement, helping diagnose an otherwise surprising capability failure in sandboxed apps.
- [__attribute__ - NSHipster](https://nshipster.com/__attribute__) — NSHipster · article catalogue
  **Published:** `2013-01-14T00:00:00-08:00`
  **NeKI brief:** Surveys Clang __attribute__ annotations that influence diagnostics, availability, ownership, and API import behavior. Follow it when maintaining Objective-C headers or generated Swift interfaces, verifying each annotation against the active compiler and SDK.
- [#pragma - NSHipster](https://nshipster.com/pragma) — NSHipster · article catalogue
  **Published:** `2012-10-01T00:00:00-07:00`
  **NeKI brief:** Shows how #pragma directives communicate compiler-specific intent, diagnostics, and organization in Objective-C. Use it when interpreting legacy headers, distinguishing actionable warnings from editor-only grouping, and checking portability across compilers.
- [CharacterSet - NSHipster](https://nshipster.com/characterset) — NSHipster · article catalogue
  **Published:** `2012-09-17T00:00:00-07:00`
  **NeKI brief:** Explains CharacterSet as a Unicode scalar set used for trimming, filtering, and searching strings, not a collection of Swift Character values. Use it to avoid grapheme/scalar confusion in text-processing code.
- [Stop Xcode Automatic Termination](https://useyourloaf.com/blog/xcode-automatic-termination) — Use Your Loaf · article catalogue
  **Published:** `2012-08-13T21:35:00+00:00`
  **NeKI brief:** Explains Xcode's automatic termination behavior in desktop app debugging. Process lifetime during development can differ from user behavior, so shutdown and restoration logic still need explicit testing.
- [Automatic Property Synthesis with Xcode 4.4](https://useyourloaf.com/blog/property-synthesis-with-xcode-4-dot-4) — Use Your Loaf · article catalogue
  **Published:** `2012-08-01T20:10:00+00:00`
  **NeKI brief:** Explains Objective-C property synthesis behavior and its backing ivar implications. Modern code should make ownership attributes and initialization semantics explicit rather than rely on implicit compiler details.
- [Making Xcode behave](https://useyourloaf.com/blog/making-xcode-behave) — Use Your Loaf · article catalogue
  **Published:** `2012-05-28T20:13:00+00:00`
  **NeKI brief:** Collects Xcode preference and workflow adjustments for reducing editor friction. Personal configuration can speed development, but shared project settings should remain versioned and reproducible for the team.
- [Xcode Balancing Brackets For Method Calls](https://useyourloaf.com/blog/xcode-balancing-brackets-for-method-calls) — Use Your Loaf · article catalogue
  **Published:** `2012-04-27T20:18:00+00:00`
  **NeKI brief:** Explains Xcode editing support for balanced brackets and method-call syntax. Editor assistance reduces mechanical errors, but source formatting and compiler checks remain the authoritative validation.
- [Splitview controller is expected to have a master view controller](https://useyourloaf.com/blog/splitview-controller-is-expected-to-have-a-master-view-contr) — Use Your Loaf · article catalogue
  **Published:** `2012-04-06T14:58:00+00:00`
  **NeKI brief:** Diagnoses UISplitViewController configuration errors caused by missing or misordered master and detail controllers. Correct containment establishes navigation semantics before adapting appearance or layout.
- [Git branch management with Xcode](https://useyourloaf.com/blog/git-branch-management-with-xcode) — Use Your Loaf · article catalogue
  **Published:** `2012-02-29T21:19:00+00:00`
  **NeKI brief:** Uses Xcode's source-control UI for branch creation and switching. Branch operations still require understanding repository state, conflict resolution, and remote tracking beyond the graphical controls.
- [Checking Code Signing and Sandboxing Status in Code – Ole Begemann](https://oleb.net/blog/2012/02/checking-code-signing-and-sandboxing-status-in-code) — Ole Begemann · article catalogue
  **Published:** `2012-02-22T17:55:00Z`
  **NeKI brief:** Inspects signing and sandbox state at runtime for diagnostic builds, helping distinguish entitlement configuration failures from ordinary application logic errors.
- [Updating to Xcode 4.3](https://useyourloaf.com/blog/updating-to-xcode-43) — Use Your Loaf · article catalogue
  **Published:** `2012-02-17T23:10:00+00:00`
  **NeKI brief:** Treats an Xcode upgrade as a controlled migration of compiler, SDK, and build settings. Review warnings and test outputs rather than assuming a successful compile preserves runtime behavior.
- [Revisiting the App Launch Sequence on iOS – Ole Begemann](https://oleb.net/blog/2012/02/app-launch-sequence-ios-revisited) — Ole Begemann · article catalogue
  **Published:** `2012-02-09T20:20:00Z`
  **NeKI brief:** Traces the iOS app launch lifecycle to place initialization after its dependencies are available, avoiding work that blocks first presentation or assumes loaded UI too early.
- [Xcode 4.2 building for iOS 3.1.x and older devices](https://useyourloaf.com/blog/xcode-42-building-for-ios-31x-and-older-devices) — Use Your Loaf · article catalogue
  **Published:** `2012-01-10T22:44:00+00:00`
  **NeKI brief:** Discusses historical deployment support for old iOS versions in Xcode 4.2. Keep it as legacy context only; current deployment policy should follow supported SDK and security constraints.
- [Settings Radio Group Element](https://useyourloaf.com/blog/settings-radio-group-element) — Use Your Loaf · article catalogue
  **Published:** `2011-11-01T22:09:00+00:00`
  **NeKI brief:** Models mutually exclusive settings choices with a radio-group style control. The UI should bind to one typed selection value rather than maintain several independent boolean flags.
- [Disabling Clang Compiler Warnings](https://useyourloaf.com/blog/disabling-clang-compiler-warnings) — Use Your Loaf · article catalogue
  **Published:** `2011-09-20T20:48:00+00:00`
  **NeKI brief:** Explains suppressing Clang warnings and why broad suppression can hide genuine defects. Prefer fixing or narrowly annotating known cases, with a documented reason and removal condition.
- [Xcode 4 DerivedData and cleaning the build directory](https://useyourloaf.com/blog/xcode-4-deriveddata-and-cleaning-the-build-directory) — Use Your Loaf · article catalogue
  **Published:** `2011-09-14T20:56:00+00:00`
  **NeKI brief:** Explains DerivedData and build-directory cleanup for resolving stale Xcode artifacts. Cleaning is a diagnostic reset, not a substitute for understanding build-setting or dependency problems.
- [Xcode Project Modernization](https://useyourloaf.com/blog/xcode-project-modernization) — Use Your Loaf · article catalogue
  **Published:** `2011-07-28T20:40:00+00:00`
  **NeKI brief:** Modernizes an older Xcode project by reviewing build settings, compiler warnings, and source configuration. Apply changes incrementally and test archives, not merely simulator builds.
- [Hello Lion, Goodbye Xcode 3](https://useyourloaf.com/blog/hello-lion-goodbye-xcode-3) — Use Your Loaf · article catalogue
  **Published:** `2011-07-20T21:50:00+00:00`
  **NeKI brief:** Discusses the transition away from Xcode 3 as historical toolchain context. Current project decisions should rely on supported Xcode releases and documented migration paths.
- [Passing Arguments with Xcode 4](https://useyourloaf.com/blog/passing-arguments-with-xcode-4) — Use Your Loaf · article catalogue
  **Published:** `2011-07-03T22:29:00+00:00`
  **NeKI brief:** Uses Xcode scheme arguments to configure launches for development or testing without source edits. Arguments should be documented and isolated from user-persisted preferences.
- [A big weakness in Objective-C's weak typing | Cocoa with Love](https://www.cocoawithlove.com/2011/06/big-weakness-of-objective-c-weak-typing.html) — Cocoa with Love · article catalogue
  **Published:** `2011-06-30`
  **NeKI brief:** Objective-C's permissive message and type model shifts failures from compilation to runtime, motivating stronger boundaries where Swift or explicit validation can recover intent.
- [Using Xcode 4 Refactor to rename a class](https://useyourloaf.com/blog/using-xcode-4-refactor-to-rename-a-class) — Use Your Loaf · article catalogue
  **Published:** `2011-06-27T18:45:00+00:00`
  **NeKI brief:** Uses IDE refactoring to rename a class across source references rather than manual search-and-replace. Review generated diffs because string identifiers, storyboards, and external integrations may not update safely.
- [Localizing NIB files with Xcode 4](https://useyourloaf.com/blog/localizing-nib-files-with-xcode-4) — Use Your Loaf · article catalogue
  **Published:** `2011-05-10T21:23:00+00:00`
  **NeKI brief:** Localizes nib-based interfaces by separating user-facing strings and providing language-specific resources. Validate every locale with long text and right-to-left scenarios rather than relying on base-language layout.
- [Use of properties by Xcode 4 templates](https://useyourloaf.com/blog/use-of-properties-by-xcode-4-templates) — Use Your Loaf · article catalogue
  **Published:** `2011-04-26T16:13:00+00:00`
  **NeKI brief:** Explains Xcode template property declarations as historical Objective-C boilerplate context. Property ownership and visibility should be chosen from object semantics, not copied blindly from generated templates.
- [Upgrading to Xcode 4](https://useyourloaf.com/blog/upgrading-to-xcode-4) — Use Your Loaf · article catalogue
  **Published:** `2011-03-24T21:49:00+00:00`
  **NeKI brief:** Treats upgrading to Xcode 4 as a project migration with compiler, SDK, and setting changes. Archive and test results provide stronger evidence than a clean compile alone.
- [Compiler Options in Xcode - GCC or LLVM?](https://useyourloaf.com/blog/compiler-options-in-xcode-gcc-or-llvm) — Use Your Loaf · article catalogue
  **Published:** `2011-03-21T20:00:00+00:00`
  **NeKI brief:** Explains compiler-option choices between GCC and LLVM as historical toolchain context. Current projects should rely on supported compiler defaults and measured performance or diagnostic needs.
- [Xcode 4 is here and in the App Store!](https://useyourloaf.com/blog/xcode-4-is-here-and-in-the-app-store) — Use Your Loaf · article catalogue
  **Published:** `2011-03-09T22:19:00+00:00`
  **NeKI brief:** Records Xcode 4 availability as historical toolchain context. Current project setup must use supported compiler and SDK versions rather than copying legacy release workflows.
- [Using heapshots to find abandoned memory](https://useyourloaf.com/blog/using-heapshots-to-find-abandoned-memory) — Use Your Loaf · article catalogue
  **Published:** `2011-03-08T22:23:00+00:00`
  **NeKI brief:** Uses heapshot comparisons to find objects that remain allocated after a workflow finishes. The snapshots identify suspects, while ownership code and allocation backtraces confirm whether a leak exists.
- [Xcode conditional breakpoints](https://useyourloaf.com/blog/xcode-conditional-breakpoints) — Use Your Loaf · article catalogue
  **Published:** `2011-03-01T21:34:00+00:00`
  **NeKI brief:** Uses conditional breakpoints to pause only when a value or runtime condition matches, reducing debugger noise. Conditions should be side-effect-free so diagnosing code does not change behavior.
- [Xcode breakpoint actions](https://useyourloaf.com/blog/xcode-breakpoint-actions) — Use Your Loaf · article catalogue
  **Published:** `2011-02-21T20:55:00+00:00`
  **NeKI brief:** Adds breakpoint actions to log values or run debugger commands without editing source. They are diagnostic aids only and should not become hidden application behavior.
- [Xcode 4 GM seed](https://useyourloaf.com/blog/xcode-4-gm-seed) — Use Your Loaf · article catalogue
  **Published:** `2011-02-04T10:13:00+00:00`
  **NeKI brief:** Records an Xcode 4 GM seed as historical toolchain context. Legacy build issues may refer to it, but current compiler and SDK guidance must come from supported releases.
- [iOS 4.3 beta](https://useyourloaf.com/blog/ios-43-beta) — Use Your Loaf · article catalogue
  **Published:** `2011-01-12T21:37:00+00:00`
  **NeKI brief:** Records an iOS 4.3 beta as historical SDK context. It may explain legacy compatibility checks, but it is not evidence for current API or deployment decisions.
- [iOS 4.2.5 and Xcode 4 Preview 6](https://useyourloaf.com/blog/ios-425-and-xcode-4-preview-6) — Use Your Loaf · article catalogue
  **Published:** `2011-01-11T19:29:00+00:00`
  **NeKI brief:** Documents an iOS/Xcode preview release as historical compatibility context. Treat preview-specific notes as archival, not a basis for modern deployment or build configuration.
- [App Store Whitespace Validation Failure with Xcode 3.2.5](https://useyourloaf.com/blog/app-store-whitespace-validation-failure-with-xcode-325) — Use Your Loaf · article catalogue
  **Published:** `2011-01-03T11:14:00+00:00`
  **NeKI brief:** Diagnoses App Store validation failure caused by whitespace or packaging metadata. Archive validation should be part of release checks, with generated resources inspected before upload.
- [Version control for solo Mac developers | Cocoa with Love](https://www.cocoawithlove.com/2010/12/version-control-for-solo-mac-developers.html) — Cocoa with Love · article catalogue
  **Published:** `2010-12-12`
  **NeKI brief:** Solo development still benefits from disciplined commits and recoverable history, because version control is a debugging tool even without code review partners.
- [Xcode Unknown iOS detected](https://useyourloaf.com/blog/xcode-unknown-ios-detected) — Use Your Loaf · article catalogue
  **Published:** `2010-11-23T21:21:00+00:00`
  **NeKI brief:** When Xcode reports an unknown iOS version on a connected device, its installed debugging support no longer matches the device OS. Install compatible developer support or update the toolchain before trusting device debugging, symbols, or Organizer diagnostics.
- [Xcode 3.2.5 Base SDK](https://useyourloaf.com/blog/xcode-325-base-sdk) — Use Your Loaf · article catalogue
  **Published:** `2010-11-22T21:38:00+00:00`
  **NeKI brief:** Explains base SDK configuration as historical Xcode build context. Modern projects should choose supported SDK defaults and use deployment targets, not obsolete base-SDK pinning.
- [A Cocoa application for running scripts | Cocoa with Love](https://www.cocoawithlove.com/2010/11/cocoa-application-for-running-scripts.html) — Cocoa with Love · article catalogue
  **Published:** `2010-11-12`
  **NeKI brief:** A Cocoa script runner coordinates process launch, output capture, and user feedback, making shell automation approachable while requiring explicit cancellation and error reporting.
- [A deployment script for a generic Cocoa Mac application | Cocoa with Love](https://www.cocoawithlove.com/2010/11/deployment-script-for-generic-cocoa-mac.html) — Cocoa with Love · article catalogue
  **Published:** `2010-11-05`
  **NeKI brief:** A deployment script packages a generic Cocoa app reproducibly, moving signing and resource layout out of manual steps while making build assumptions inspectable.
- [Xcode Build and Analyze broken for simulator](https://useyourloaf.com/blog/xcode-build-and-analyze-broken-for-simulator) — Use Your Loaf · article catalogue
  **Published:** `2010-10-05T21:46:00+00:00`
  **NeKI brief:** Do not assume a successful Build and Analyze invocation means static analysis actually ran for the selected Simulator target. Check analyzer output and known tool limitations, because a silent platform-specific failure can create false confidence in diagnostics.
- [Minimalist Cocoa programming | Cocoa with Love](https://www.cocoawithlove.com/2010/09/minimalist-cocoa-programming.html) — Cocoa with Love · article catalogue
  **Published:** `2010-09-20`
  **NeKI brief:** Minimalist Cocoa programming emphasizes reducing framework surface and object ceremony to clarify what an app actually needs. It is useful historical context when a small feature has accumulated unnecessary infrastructure.
- [Installing multiple Xcode versions](https://useyourloaf.com/blog/installing-multiple-xcode-versions) — Use Your Loaf · article catalogue
  **Published:** `2010-09-07T21:36:00+00:00`
  **NeKI brief:** Installs multiple Xcode versions for compatibility testing without overwriting the primary toolchain. Keep command-line tools, simulators, and CI selection explicit to avoid building with the wrong version.
- [Xcode and iOS Updates](https://useyourloaf.com/blog/xcode-and-ios-updates) — Use Your Loaf · article catalogue
  **Published:** `2010-09-03T09:58:00+00:00`
  **NeKI brief:** Tracks Xcode and iOS updates as an operational reminder to test toolchain changes. Update planning should include build, test, archive, and deployment verification.
- [Setting iPhone Application Build Versions](https://useyourloaf.com/blog/setting-iphone-application-build-versions) — Use Your Loaf · article catalogue
  **Published:** `2010-08-18T20:02:00+00:00`
  **NeKI brief:** Sets application marketing and build versions through project configuration. Keep versioning deterministic in CI and ensure user-visible version semantics differ from monotonically increasing build numbers.
- [The version of iPhone OS is too old](https://useyourloaf.com/blog/the-version-of-iphone-os-is-too-old) — Use Your Loaf · article catalogue
  **Published:** `2010-08-12T20:33:00+00:00`
  **NeKI brief:** Diagnoses an unsupported iPhone OS version error as a deployment-target or device-compatibility mismatch. Confirm SDK, deployment target, and installed OS before altering application code.
- [Apple iOS SDK 4.0.2 and 3.2.2](https://useyourloaf.com/blog/apple-ios-sdk-402-and-322) — Use Your Loaf · article catalogue
  **Published:** `2010-08-11T21:17:00+00:00`
  **NeKI brief:** Records iOS SDK 4.0.2/3.2.2 releases as historical toolchain context. Use the link only to understand legacy version checks, not to guide modern deployment decisions.
- [Xcode 4 developer preview now open to all developers](https://useyourloaf.com/blog/xcode-4-developer-preview-now-open-to-all-developers) — Use Your Loaf · article catalogue
  **Published:** `2010-07-23T13:31:00+00:00`
  **NeKI brief:** Records an Xcode developer preview as historical toolchain context. Preview releases can explain old project changes but must not dictate current compiler or SDK choices.
- [More on Validate Built Product](https://useyourloaf.com/blog/more-on-validate-built-product) — Use Your Loaf · article catalogue
  **Published:** `2010-07-10T21:11:00+00:00`
  **NeKI brief:** Enable Validate Built Product as an Xcode build setting and confirm which target configurations actually run it. Treat validation as a build-time compatibility check with defined conditions, not a blanket substitute for runtime testing or signing verification.
- [Tracking background memory usage of iOS 4 apps](https://useyourloaf.com/blog/tracking-background-memory-usage-of-ios-4-apps) — Use Your Loaf · article catalogue
  **Published:** `2010-07-05T21:49:00+00:00`
  **NeKI brief:** Use Instruments VM Tracker to inspect an app's memory footprint around background transitions, then release recreatable resources before suspension. Measure actual virtual-memory categories rather than guessing from object counts, since background survival depends on process-level pressure.
- [Xcode 3.2.3 Instant Setup](https://useyourloaf.com/blog/xcode-323-instant-setup) — Use Your Loaf · article catalogue
  **Published:** `2010-06-22T20:48:00+00:00`
  **NeKI brief:** Xcode Organizer automatic device provisioning can register a test device and create team profiles without manual portal entry. Verify the selected team and resulting profile scope, because automatic setup is convenient only when its managed signing matches the intended target.
- [Requesting a new development certificate](https://useyourloaf.com/blog/requesting-a-new-development-certificate) — Use Your Loaf · article catalogue
  **Published:** `2010-06-19T11:57:00+00:00`
  **NeKI brief:** A development certificate expiry blocks new test-device installs even though already-installed apps keep running. Check certificate status in Keychain or Xcode, request a replacement through the developer portal, and regenerate dependent profiles for a complete recovery.
- [Unit Testing with OCUnit](https://useyourloaf.com/blog/unit-testing-with-ocunit) — Use Your Loaf · article catalogue
  **Published:** `2010-05-26T21:33:00+00:00`
  **NeKI brief:** Shows setting up legacy OCUnit model tests inside Xcode and explains why starting with non-UI code reduces harness complexity. Use it for historical XCTest migration context, replacing obsolete SenTestCase APIs today.
- [Fixing Xcode default development region](https://useyourloaf.com/blog/fixing-xcode-default-development-region) — Use Your Loaf · article catalogue
  **Published:** `2010-05-10T20:47:00+00:00`
  **NeKI brief:** Localized nib and strings resources need a coherent development region before adding or removing language variants. Repair the project configuration rather than repeatedly rebuilding localizations; otherwise an English locale can conflict with Xcode's default-language metadata.
- [Porting a Mac program to Windows using The Cocotron | Cocoa with Love](https://www.cocoawithlove.com/2010/04/porting-mac-program-to-windows-using.html) — Cocoa with Love · article catalogue
  **Published:** `2010-04-27`
  **NeKI brief:** Porting a Mac program with Cocotron exposes which application behavior belongs to Cocoa and which can be abstracted. Follow it to evaluate compatibility layers without assuming a shared API guarantees shared UX.
- [Converting to a Universal App (Part III)](https://useyourloaf.com/blog/converting-to-a-universal-app-part-iii) — Use Your Loaf · article catalogue
  **Published:** `2010-04-24T19:20:00+00:00`
  **NeKI brief:** Finish universal-app migration by adopting iPad-specific controls and presentation patterns after project conversion and shared-code refactoring. Treat new UI elements as different interaction models, not optional decorations layered onto an unchanged iPhone hierarchy.
- [Xcode Build Active Architecture Only](https://useyourloaf.com/blog/xcode-build-active-architecture-only) — Use Your Loaf · article catalogue
  **Published:** `2010-04-21T20:13:00+00:00`
  **NeKI brief:** Build Active Architecture Only shortens local build time by compiling just the connected or selected architecture. Keep release and archive builds configured for the full supported set, otherwise device-specific development settings can hide missing binary slices.
- [Converting to a Universal App (Part II)](https://useyourloaf.com/blog/converting-to-a-universal-app-part-ii) — Use Your Loaf · article catalogue
  **Published:** `2010-04-19T20:56:00+00:00`
  **NeKI brief:** After universal conversion, re-architect view hierarchy and navigation for iPad-specific structures such as split views instead of stretching iPhone screens. Separate shared model behavior from device presentation so larger-screen adaptations remain maintainable.
- [Xcode localization frustrations](https://useyourloaf.com/blog/xcode-localization-frustrations) — Use Your Loaf · article catalogue
  **Published:** `2010-04-10T15:05:00+00:00`
  **NeKI brief:** Use standard ISO language identifiers consistently for localized Xcode resources, but preserve a valid development region when managing the default localization. Removing or renaming it carelessly can block later locale edits and leave project metadata inconsistent.
- [Setting Xcode build version to Git commit name](https://useyourloaf.com/blog/setting-xcode-build-version-to-git-commit-name) — Use Your Loaf · article catalogue
  **Published:** `2010-04-09T15:08:00+00:00`
  **NeKI brief:** Use an Xcode run script to embed the current Git commit identifier alongside the monotonically managed build number in Info.plist. That traceability links crash reports and distributed binaries to exact source without confusing repository revision with release version.
- [Final goodbye to Subversion](https://useyourloaf.com/blog/final-goodbye-to-subversion) — Use Your Loaf · article catalogue
  **Published:** `2010-04-08T13:16:00+00:00`
  **NeKI brief:** Xcode source-control integration historically favored centralized systems even as teams migrated to Git or Mercurial. Separate IDE convenience from repository strategy: choose the workflow that supports branching and collaboration, then use external tools where Xcode support lags.
- [Converting to a Universal App (Part I)](https://useyourloaf.com/blog/converting-to-a-universal-app-part-i) — Use Your Loaf · article catalogue
  **Published:** `2010-04-07T16:17:00+00:00`
  **NeKI brief:** Convert an iPhone target to universal by adding iPad support through Xcode, then verify resources, device families, and initial layouts before deeper redesign. The automated target change creates a starting point, not a complete adaptive interface.
- [Archiving builds with Xcode Organizer](https://useyourloaf.com/blog/archiving-builds-with-xcode-organizer) — Use Your Loaf · article catalogue
  **Published:** `2010-04-04T12:50:00+00:00`
  **NeKI brief:** Archive every distributed build with its exact application binary and dSYM so later crash reports can be symbolicated. Build and Archive creates a recoverable distribution record; source control alone cannot reconstruct the compiler artifacts needed for diagnosis.
- [Xcode 3.2.2 Validate Built Product](https://useyourloaf.com/blog/xcode-322-validate-built-product) — Use Your Loaf · article catalogue
  **Published:** `2010-04-03T20:17:00+00:00`
  **NeKI brief:** Introduces Xcode's Validate Built Product checks for packaging and icon requirements, catching release errors outside normal compilation. Use it as historical build-validation context and compare current archive validation tools.
- [Using categories with core data](https://useyourloaf.com/blog/using-categories-with-core-data) — Use Your Loaf · article catalogue
  **Published:** `2010-03-23T18:34:00+00:00`
  **NeKI brief:** Use Objective-C categories to extend generated Core Data classes without losing custom methods when model files are regenerated. Keep generated and hand-written concerns separate so schema updates do not erase application behavior.
- [Multiple Xcode targets and info.plist](https://useyourloaf.com/blog/multiple-xcode-targets-and-infoplist) — Use Your Loaf · article catalogue
  **Published:** `2010-03-17T13:00:00+00:00`
  **NeKI brief:** Give each Xcode target its own resource directory and Info.plist so icons, metadata, and bundled data cannot leak between products. Explicit target membership plus a clear folder structure reduces configuration mistakes as target count grows.
- [Downloading iPhone app data with the organizer](https://useyourloaf.com/blog/downloading-iphone-app-data-with-the-organizer) — Use Your Loaf · article catalogue
  **Published:** `2010-03-16T17:36:00+00:00`
  **NeKI brief:** Use Xcode Organizer device support to download an app's sandbox data for debugging without mounting the filesystem or jailbreaking. Inspecting the actual container helps verify created files, migrations, and persisted state against assumptions made on Simulator.
- [Code signing error CSSMERR_DL_MISSING_VALUE](https://useyourloaf.com/blog/code-signing-error-cssmerr_dl_missing_value) — Use Your Loaf · article catalogue
  **Published:** `2010-03-15T21:06:00+00:00`
  **NeKI brief:** A CSSMERR_DL_MISSING_VALUE signing failure can come from Xcode selecting the wrong keychain or external certificate source. Inspect available identities and remove the conflicting token path rather than repeatedly regenerating valid iPhone signing credentials.
- [Finding memory leaks in Xcode](https://useyourloaf.com/blog/finding-memory-leaks-in-xcode) — Use Your Loaf · article catalogue
  **Published:** `2010-03-12T18:29:00+00:00`
  **NeKI brief:** Keep leak-diagnosis launch arguments ready but disabled by default: zombies expose use-after-free, malloc stack logging traces allocations, and Core Data SQL debug shows persistence work. Enable only the necessary instrumentation, since these flags alter performance and must never ship.
- [Debugging core data on the iPhone](https://useyourloaf.com/blog/debugging-core-data-on-the-iphone) — Use Your Loaf · article catalogue
  **Published:** `2010-03-11T19:36:00+00:00`
  **NeKI brief:** Enable Core Data SQL tracing through launch arguments when on-device tools do not expose persistence work. Read the emitted queries alongside slow operations to distinguish fetch design, faulting, and store-level costs before optimizing application code.
- [A sample iPhone application with complete unit tests | Cocoa with Love](https://www.cocoawithlove.com/2009/12/sample-iphone-application-with-complete.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-27`
  **NeKI brief:** The sample iPhone application connects application lifecycle, model ownership, navigation, and view setup as one complete flow. It is useful historical evidence for locating responsibilities in UIKit-era architecture.
- [A sample Mac application with complete unit tests | Cocoa with Love](https://www.cocoawithlove.com/2009/12/sample-mac-application-with-complete.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-21`
  **NeKI brief:** The complete Mac sample traces document, controller, and window coordination through an AppKit application. Follow it for a concrete lifecycle map when untangling legacy desktop code.
- [Multiple copy buffers, cursor and tab key tricks in Xcode | Cocoa with Love](https://www.cocoawithlove.com/2009/12/multiple-copy-buffers-cursor-and-tab.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-12`
  **NeKI brief:** Multiple copy buffers require explicit responder routing, pasteboard selection, and cursor state rather than assuming one global clipboard. The example helps design editor interactions with deterministic command behavior.
- [There's a Garbage Collection ninja hiding in the project templates | Cocoa with Love](https://www.cocoawithlove.com/2009/12/there-garbage-collection-ninja-hiding.html) — Cocoa with Love · article catalogue
  **Published:** `2009-12-01`
  **NeKI brief:** Garbage collection can hide leaks while leaving resource lifetime, cycles, and responsiveness unresolved. The essay helps distinguish memory reclamation from deterministic cleanup and ownership design.
- [How blocks are implemented (and the consequences) | Cocoa with Love](https://www.cocoawithlove.com/2009/10/how-blocks-are-implemented-and.html) — Cocoa with Love · article catalogue
  **Published:** `2009-10-18`
  **NeKI brief:** Understanding block implementation exposes captures, stack-to-heap copying, and retained object lifetimes beneath closure syntax. The article is useful for diagnosing legacy Objective-C retain cycles and callback ownership.
- [Building for earlier OS versions from Snow Leopard | Cocoa with Love](https://www.cocoawithlove.com/2009/09/building-for-earlier-os-versions-in.html) — Cocoa with Love · article catalogue
  **Published:** `2009-09-16`
  **NeKI brief:** Building for earlier OS versions requires separating SDK availability, deployment target, and runtime feature checks. The guidance helps prevent code that compiles on a new SDK but crashes on supported older systems.
- [An NSSplitView delegate for priority based resizing | Cocoa with Love](https://www.cocoawithlove.com/2009/09/nssplitview-delegate-for-priority-based.html) — Cocoa with Love · article catalogue
  **Published:** `2009-09-01`
  **NeKI brief:** A priority-based NSSplitView delegate allocates available width according to explicit pane importance rather than default proportional resizing. The technique helps preserve critical controls in constrained desktop windows.
- [Control and configuration of applications through Info.plist | Cocoa with Love](https://www.cocoawithlove.com/2009/08/control-and-configuration-of.html) — Cocoa with Love · article catalogue
  **Published:** `2009-08-03`
  **NeKI brief:** Control and configuration of background work requires a clear command channel rather than mutating worker state from arbitrary threads. The pattern helps preserve cancellation and configuration invariants in legacy concurrent code.
- [Custom views in Interface Builder using IBPlugins | Cocoa with Love](https://www.cocoawithlove.com/2009/07/custom-views-in-interface-builder-using.html) — Cocoa with Love · article catalogue
  **Published:** `2009-07-02`
  **NeKI brief:** Custom Interface Builder views need controlled initialization paths for archived and programmatic construction. The article helps prevent configuration that works in a nib but fails when the view is created in code.
- [What does it mean when you assign [super init] to self? | Cocoa with Love](https://www.cocoawithlove.com/2009/04/what-does-it-mean-when-you-assign-super.html) — Cocoa with Love · article catalogue
  **Published:** `2009-04-18`
  **NeKI brief:** Assigning super in Objective-C has specific initializer and message-dispatch implications, not a general shortcut for parent state. The explanation helps diagnose subclass initialization and override mistakes.
- [8 Confusing Objective-C Warnings and Errors | Cocoa with Love](https://www.cocoawithlove.com/2009/04/8-confusing-objective-c-warnings-and.html) — Cocoa with Love · article catalogue
  **Published:** `2009-04-05`
  **NeKI brief:** Confusing Objective-C warnings often reveal mismatched selectors, ownership annotations, or type conversions hidden by dynamic messaging. The examples are useful for turning compiler noise into concrete runtime-risk checks.
- [Scripted window management in Xcode | Cocoa with Love](https://www.cocoawithlove.com/2009/03/scripted-window-management-in-xcode.html) — Cocoa with Love · article catalogue
  **Published:** `2009-03-13`
  **NeKI brief:** Scripted window management in Xcode automates arrangement and focus of development tools, making workspace state repeatable. The article is useful for reducing manual context switching in multi-window workflows.
- [Interprocess communication: snooping, intercepting and subverting | Cocoa with Love](https://www.cocoawithlove.com/2009/02/interprocess-communication-snooping.html) — Cocoa with Love · article catalogue
  **Published:** `2009-02-01`
  **NeKI brief:** Interprocess communication snooping reveals messages at a boundary for debugging, but must preserve timing and privacy assumptions. Follow it when diagnosing opaque process interactions without modifying both endpoints.
- [Instance variable to synthesized property (an Xcode user script) | Cocoa with Love](https://www.cocoawithlove.com/2008/12/instance-variable-to-synthesized.html) — Cocoa with Love · article catalogue
  **Published:** `2008-12-06`
  **NeKI brief:** Synthesized Objective-C properties connect accessor methods to backing ivars, with naming and ownership decisions affecting subclass behavior. The article helps diagnose property state that appears disconnected from its expected storage.
- [Debugging tips for Objective-C programming | Cocoa with Love](https://www.cocoawithlove.com/2008/10/debugging-tips-for-objective-c.html) — Cocoa with Love · article catalogue
  **Published:** `2008-10-25`
  **NeKI brief:** Use debugger commands deliberately: print Objective-C objects, inspect raw values, map addresses back to symbols, and add data formatters where default displays obscure state. Crash-log symbolication and interactive inspection answer different diagnostic questions.
- [Hidden Xcode build, debug and template settings | Cocoa with Love](https://www.cocoawithlove.com/2008/06/hidden-xcode-build-debug-and-template.html) — Cocoa with Love · article catalogue
  **Published:** `2008-06-28`
  **NeKI brief:** Xcode behavior is shaped by build settings, scripts, launch arguments, environment variables, and template macros beyond visible target controls. Keep such customization discoverable and versioned where possible, since hidden per-user settings undermine reproducible builds.
- [mikeash.com: Making Xcode Better](https://www.mikeash.com/pyblog/making-xcode-better.html) — Mike Ash · article catalogue
  **NeKI brief:** The Xcode improvements discussion turns editor friction into concrete automation and navigation ideas. It is useful for identifying where tooling, indexing, and build feedback—not language features—limit a developer's iteration loop.
- [mikeash.com: It's a Poor Carpenter Who Blames His Tools or: Xcode Sucks Again](https://www.mikeash.com/pyblog/its-a-poor-carpenter-who-blames-his-tools-or-xcode-sucks-again.html) — Mike Ash · article catalogue
  **NeKI brief:** Toolchain failures should be reduced to a minimal project before blaming application code; Xcode behavior can vary with cache, target, and SDK state. The post is a diagnostic reminder to capture environment evidence first.
- [mikeash.com: Friday Q&A 2015-08-14: An Xcode Plugin for Unsmoothed Text](https://www.mikeash.com/pyblog/friday-qa-2015-08-14-an-xcode-plugin-for-unsmoothed-text.html) — Mike Ash · article catalogue
  **NeKI brief:** Describes an Xcode plugin that improves text rendering. Use it as historical editor-tooling context and recognize that plugin compatibility has changed across Xcode releases.
- [Understanding Xcode targets, schemes and build configurations](https://tanaschita.com/xcode-targets-schemes) — Tanaschita · article catalogue
  **NeKI brief:** Explains how Xcode targets, schemes, and build configurations divide products and runtime settings. Useful for designing multi-app or multi-environment projects without hiding configuration in ad-hoc scripts.
- [My favorite Xcode keyboard shortcuts to be more productive](https://tanaschita.com/xcode-shortcuts) — Tanaschita · article catalogue
  **NeKI brief:** Collects Xcode keyboard shortcuts for navigation, editing, and project workflows. Useful for reducing context-switching during daily maintenance without changing project configuration or source code.
- [Quick tip on how to learn Xcode keyboard shortcuts efficiently](https://tanaschita.com/xcode-quicktip-learning-shortcuts) — Tanaschita · article catalogue
  **NeKI brief:** Turns Xcode's Help menu into a shortcut lookup loop: search an action, use the shown key combination, and repeat it in daily work. A custom macOS App Shortcut for opening Help removes the only recurring friction in that practice.
- [Learn to debug iOS features that require app start from external actions in Xcode](https://tanaschita.com/xcode-debugging-app-restart) — Tanaschita · article catalogue
  **NeKI brief:** Uses Xcode's wait-for-executable scheme option to attach the debugger when deep links, universal links, quick actions, or other external events launch the app.
- [Working with Xcode configuration files](https://tanaschita.com/xcode-configuration-files) — Tanaschita · article catalogue
  **NeKI brief:** Builds debug, staging, and release environments with xcconfig files, inherited settings, and Info.plist values while avoiding duplicated configuration.
- [Creating and managing multiple app environments in Xcode](https://tanaschita.com/xcode-build-environments) — Tanaschita · article catalogue
  **NeKI brief:** Shows organizing Xcode build environments for development, staging, and production values. Useful for keeping endpoint and feature configuration explicit across schemes without scattering conditional literals.
- [Getting started with UI Testing for SwiftUI](https://tanaschita.com/testing-ui-swiftui-xctest-framework) — Tanaschita · article catalogue
  **NeKI brief:** Demonstrates UI testing SwiftUI applications with XCTest, including accessibility-driven queries and interaction assertions. Useful for testing user-visible behavior without coupling tests to implementation details.
- [How to test in-app purchases locally using StoreKit](https://tanaschita.com/testing-in-app-purchases-locally-storekit) — Tanaschita · article catalogue
  **NeKI brief:** Explains local StoreKit configuration in Xcode for simulating purchases, subscriptions, and failure cases without depending on App Store sandbox accounts.
- [Switching Swift Package Manager dependencies between versioned and local development](https://tanaschita.com/spm-quick-tip-on-switching-to-local-dev) — Tanaschita · article catalogue
  **NeKI brief:** Shows how to switch a Swift Package dependency between a versioned remote requirement and a local checkout during development. Use it to test package changes quickly while preserving a clean, reproducible dependency declaration for collaborators and CI.
- [How to add public libraries as Swift Packages to an iOS project](https://tanaschita.com/spm-add-public-packages) — Tanaschita · article catalogue
  **NeKI brief:** Adding a remote Swift package through Xcode covers version requirements and dependency updates. The guide is useful for reviewing reproducibility and supply-chain boundaries before accepting a package into an app target.
- [How to add local Swift Packages to an iOS project](https://tanaschita.com/spm-add-local-packages) — Tanaschita · article catalogue
  **NeKI brief:** Local Swift packages provide a modular dependency boundary during development. Follow it to iterate on shared code without publishing, while keeping target membership and resource ownership explicit.
- [Understanding LLDB print commands for iOS debugging with Xcode](https://tanaschita.com/lldb-understanding-print-commands) — Tanaschita · article catalogue
  **NeKI brief:** LLDB v, p and po commands inspect different representations of runtime values. Follow it to choose the right diagnostic view and avoid mistaking debugger expression behavior for application code.
- [Changing runtime state with LLDB while debugging iOS apps](https://tanaschita.com/lldb-changing-variables-while-debugging) — Tanaschita · article catalogue
  **NeKI brief:** LLDB expr can mutate variables and automate breakpoint actions during a paused run. The technique is useful for testing branches quickly, but changes are diagnostic only and must be reproduced in source or tests.
- [Understanding code signing and provisioning in iOS](https://tanaschita.com/ios-code-signing-provisioning) — Tanaschita · article catalogue
  **NeKI brief:** Code signing and provisioning connect certificates, profiles, entitlements, and bundle identifiers. The guide is useful for diagnosing build and distribution failures by separating identity, capability, and installation concerns.
- [Beginners guide to supporting VoiceOver in SwiftUI for better accessibility](https://tanaschita.com/ios-accessibility-voiceover-swiftui-guide) — Tanaschita · article catalogue
  **NeKI brief:** Introduces SwiftUI accessibility modifiers alongside Xcode's Accessibility Inspector. Follow it for a beginner-friendly route from inspecting the element tree to correcting labels, traits, and grouping in a real screen.
- [Supporting sufficient contrast accessibility with Xcode's Color Contrast Calculator](https://tanaschita.com/ios-accessibility-contrast) — Tanaschita · article catalogue
  **NeKI brief:** Demonstrates Xcode's Color Contrast Calculator for checking foreground/background combinations. Use it as a concrete visual-QA step for text and controls, especially where custom palette choices may fail low-vision contrast needs.
- [How to handle non-optional Core Data properties in Swift](https://tanaschita.com/20221114-how-to-handle-non-optional-core-data-values-in-swift) — Tanaschita · article catalogue
  **NeKI brief:** Explains handling Core Data attributes that are non-optional in Swift models despite migration or generated-code constraints. Follow it when aligning schema validation, managed-object access, and safe defaulting behavior.
- [How to create NSManagedObject subsclasses for Core Data entities in Xcode](https://tanaschita.com/20221024-how-to-create-a-managed-object-subclass-xcode-core-data) — Tanaschita · article catalogue
  **NeKI brief:** Core Data code-generation modes determine which managed-object classes Xcode owns or expects developers to maintain. Follow it to prevent generated files being overwritten and to keep model changes aligned with source extensions.
- [Agentic Coding in Xcode with Gemini CLI](https://peterfriese.dev/blog/2026/agentic-coding-xcode-geminicli) — Peter Friese articles · article catalogue
  **NeKI brief:** Connects Gemini CLI to Xcode 26.3 through Apple's MCP bridge and walks through an emoji physics example. The setup highlights version and response-format requirements that matter when using agents other than Xcode's built-in integrations.
- [Reverse-Engineering Xcode's Coding Intelligence prompt](https://peterfriese.dev/blog/2025/reveng-xcode-coding-intelligence) — Peter Friese articles · article catalogue
  **NeKI brief:** Inspects Xcode's Coding Intelligence prompt to show how project context and instructions shape generated code. The reverse-engineering perspective helps teams reason about agent inputs and reproducibility while avoiding assumptions about undocumented internals.
- [Creating custom SF Symbols using the SF Symbols app](https://peterfriese.dev/blog/2025/custom-sf-symbols) — Peter Friese articles · article catalogue
  **NeKI brief:** Creates custom SF Symbols-style artwork and integrates it with SwiftUI symbol effects. Useful when system symbols lack a domain icon, while preserving consistent scaling and state animation.
- [Essential Xcode Shortcuts for More Efficient Coding](https://peterfriese.dev/blog/2019/xcode-shortcuts) — Peter Friese articles · article catalogue
  **NeKI brief:** Xcode shortcuts are most valuable when they reduce repeated navigation and inspection rather than merely speeding text entry. The catalogue is a workflow reference for keeping code search, refactoring, and build feedback in one loop.
- [WWDC26 Recap: Siri Grows Up, Apple Intelligence Goes Everywhere, and Agents Move into Xcode](https://martiancraft.com/blog/2026/06/wwdc-26-recap-siri-grows-up-apple-intelligence-goes-everywhere-and-agents-move-Into-xcode) — MartianCraft · article catalogue
  **NeKI brief:** Summarizes WWDC26 changes across Siri, Apple Intelligence, and agentic Xcode workflows, connecting platform announcements to practical development consequences. Use it as a map of topics to verify in the corresponding Apple sessions and documentation.
- [MartianCraft on WWDC26: What Caught Our Eye](https://martiancraft.com/blog/2026/06/mc-on-wwdc26) — MartianCraft · article catalogue
  **NeKI brief:** Collects MartianCraft's WWDC26 implementation observations, including SwiftData and design changes that can be easy to miss in keynote coverage. It helps prioritize follow-up experiments while keeping the team's perspective separate from Apple API guidance.
- [What we are looking forward to from WWDC 26](https://martiancraft.com/blog/2026/06/looking-forward-to-wwdc-26) — MartianCraft · article catalogue
  **NeKI brief:** Records pre-WWDC expectations that a more capable Siri and App Intents orchestration could make cross-app actions a major developer surface. Use it as historical context for comparing predictions with the eventual platform direction.
- [Xcode 26.3: What are MCP and Agentic Development, and How Do You Get Started?](https://martiancraft.com/blog/2026/03/xcode26-3-what-is-mcp-and-agentic-development) — MartianCraft · article catalogue
  **NeKI brief:** Explains how Xcode 26.3 exposes project context to coding agents through MCP and frames the workflow beyond copy-and-paste prompts. Follow it to understand setup and trust boundaries before enabling agent access in a production project.
- [What is Vibe Coding and Should You Do It?](https://martiancraft.com/blog/2026/03/what-is-vibe-coding) — MartianCraft · article catalogue
  **NeKI brief:** Defines vibe coding as an AI-led development loop and weighs its speed against reviewability, correctness, and maintainability. The discussion is useful when establishing team rules for experiments versus code that ships.
- [How Senior iOS Engineers Are Using AI in App Development](https://martiancraft.com/blog/2026/03/how-senior-ios-engineers-are-using-ai) — MartianCraft · article catalogue
  **NeKI brief:** Contrasts productive AI uses for senior iOS engineers with unsuitable delegation, emphasizing review and engineering judgment. Follow it when defining guardrails for generated code, maintenance work, and tasks where context matters more than speed.
- [MartianCraft on WWDC 2025 - What Caught Our Eye](https://martiancraft.com/blog/2025/06/wwdc-what-caught) — MartianCraft · article catalogue
  **NeKI brief:** Summarizes WWDC25 observations spanning on-device AI, Xcode LLM tooling, SwiftUI, and Liquid Glass refinements. Follow it for an experienced triage of announcements, then replace impressions with current SDK and session details.
- [What We’re Still Talking About from WWDC 2025: Real Tools, Real Problems](https://martiancraft.com/blog/2025/06/wwdc-real-tools) — MartianCraft · article catalogue
  **NeKI brief:** Reflects on WWDC25 tooling through concrete engineering questions: whether Xcode's AI assistance is trustworthy, how Liquid Glass affects design systems, and what smarter Spotlight means for app integration. It is a useful agenda for hands-on validation.
- [WWDC 2025 Recap: A Unified Platform, a New Era of Apple OSs, and Smarter Developer Tools](https://martiancraft.com/blog/2025/06/wwdc-2025) — MartianCraft · article catalogue
  **NeKI brief:** Connects WWDC25 platform changes—Liquid Glass, unified OS releases, iPad multitasking, and Xcode intelligence—to app teams' migration concerns. Use it for orientation, then check each availability and behavior detail in Apple's session material.
- [WWDC ‘22: What’s new and notable](https://martiancraft.com/blog/2022/06/WWDC-2022) — MartianCraft · article catalogue
  **NeKI brief:** This WWDC 2022 recap distills notable platform changes into developer consequences, including SwiftUI, concurrency, and system API direction. It is a useful historical routing point when tracing why later migration guidance exists.
- [Xcode Through the Years](https://martiancraft.com/blog/2022/01/xcode-through-the-years) — MartianCraft · article catalogue
  **NeKI brief:** Reviews Xcode's evolution across its history and major workflow changes. Use it as historical context for understanding toolchain continuity and why older development practices differ from current Xcode.
- [UIKit Developing with Previews](https://martiancraft.com/blog/2021/09/uikit-previews) — MartianCraft · article catalogue
  **NeKI brief:** UIKit view controllers can be wrapped in SwiftUI representables so Xcode previews exercise real layout under size, Dynamic Type, and dark-mode variants. This creates a fast diagnostic loop without rewriting production UIKit screens.
- [WWDC 2021: What’s notable from the keynote and Platform State of the Union](https://martiancraft.com/blog/2021/06/wwdc-2021) — MartianCraft · article catalogue
  **NeKI brief:** The WWDC 2021 recap filters keynote and Platforms State of the Union announcements through likely app impact. It is useful historical context for tracing the introduction of concurrency, SwiftUI, and privacy-era API decisions.
- [Developing iOS apps with Xcode on iPad](https://martiancraft.com/blog/2019/04/developing-ios-apps-with-xcode-on-iPad) — MartianCraft · article catalogue
  **NeKI brief:** Running Xcode-like development workflows on iPad exposes limits around compilation, project tooling, and device access. This article is useful for evaluating portable development setups without confusing them with full desktop parity.
- [Notes from the margins](https://martiancraft.com/blog/2019/02/notes-from-the-margins) — MartianCraft · article catalogue
  **NeKI brief:** Shares observations from the margins of software development and Apple-platform work. Use it as reflective engineering context rather than a prescriptive API reference.
- [Where the &$!#% is Localizable.strings?!?](https://martiancraft.com/blog/2018/11/where-is-localizable-string) — MartianCraft · article catalogue
  **NeKI brief:** Explains locating and maintaining Localizable.strings resources in an iOS project. Follow it when localization files become difficult to discover or build phases silently omit the resources your app expects.
- [Creating a Corporate Directory App with SAP's Cloud Platform SDK for iOS - Part 2](https://martiancraft.com/blog/2018/06/corporate-directory-app-with-SAP-cloud-platform-part2) — MartianCraft · article catalogue
  **NeKI brief:** The directory app's second part shows generated SAP service integration continuing into screens and data flow. It is useful for inspecting how enterprise SDK abstractions affect view models and error handling.
- [Xcode 9's Manual Provisioning Changes](https://martiancraft.com/blog/2017/07/manual-provisioning) — MartianCraft · article catalogue
  **NeKI brief:** Xcode 9 manual signing requires an explicit team, profile, and certificate selection, yet Xcode may still request missing certificates. Treat manual provisioning as a controlled configuration workflow and verify portal assets whenever signing behavior looks automatic.
- [Demystifying iOS Provisioning Part 2: Creating and assigning certificates and profiles](https://martiancraft.com/blog/2017/07/demystifying-provisioning-part2) — MartianCraft · article catalogue
  **NeKI brief:** In part two of his two-part series, Cory Bohon covers in detail the process of creating and assigning certificates and signing an app. If you’re new to iOS development or want a recap of the basics, also check out part one! 😃
- [Asset Catalog Changes in Xcode 9](https://martiancraft.com/blog/2017/06/xcode9-assets) — MartianCraft · article catalogue
  **NeKI brief:** Use Xcode 9 asset-catalog options to retain vector source data and define named colors alongside images. Those metadata choices move resolution and appearance decisions into the catalog, reducing scattered runtime image and color handling.
- [Exploration Day — Solutions for Blind and Visually Impaired](https://martiancraft.com/blog/2017/06/exploration-day-two) — MartianCraft · article catalogue
  **NeKI brief:** Reviews mobile concepts for blind and visually impaired users, including tactile navigation and facial-expression feedback. Follow it for examples of accessibility ideas that change the interaction channel instead of merely annotating visual controls.
- [Demystifying iOS Provisioning Part 1: Profiles, Certificates, and Xcode (oh my!)](https://martiancraft.com/blog/2017/05/demystifying-ios-provisioning-part1) — MartianCraft · article catalogue
  **NeKI brief:** Examines In part two of his two-part series, Cory Bohon covers in detail the process of creating and assigning certificates and signing an app. If you’re new to iOS development or want a recap of the basics, also check out part o Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Going Without the Flow - Exploring Collection View Layouts](https://martiancraft.com/blog/2017/05/collection-view-layouts) — MartianCraft · article catalogue
  **NeKI brief:** Examines Master the art of building complex UICollectionView layouts with expert insights and practical examples. Explore the intricacies of custom layouts, decoration views, and self-sizin. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Using the Apple TV Siri Remote with Xcode tvOS Simulator](https://martiancraft.com/blog/2016/04/tv-remote) — MartianCraft · article catalogue
  **NeKI brief:** Connect a Siri Remote to the tvOS Simulator to exercise focus and remote input while debugging without a tethered device. Simulator interaction should still be checked against hardware, but it shortens the feedback loop for navigation behavior.
- [What is the Apple Watch good for?](https://martiancraft.com/blog/2016/04/apple-watch-good) — MartianCraft · article catalogue
  **NeKI brief:** Richard Turton takes his turn at defining what makes a good watch app. There’s been a few of these posts now and there’s definitely a consensus in the conclusions and yet still my watch remains virtually unused for anything other than the core functionality…
- [The Force Quit Fallacy](https://martiancraft.com/blog/2016/02/force-quit-2) — MartianCraft · article catalogue
  **NeKI brief:** iOS normally suspends backgrounded apps without executing code, so removing them from the switcher rarely improves battery life and makes relaunch costlier. Force-quit only to recover a misbehaving app; let the system reclaim suspended processes.
- [Using Vector Images in Xcode 6](https://martiancraft.com/blog/2014/09/vector-images-xcode6) — MartianCraft · article catalogue
  **NeKI brief:** Use vector PDFs in Xcode asset handling to reduce manually exported device-size variants. Verify which asset types and OS versions preserve vector fidelity, since vector source input does not mean every runtime use remains resolution independent.
- [How to add a new Unit Test target and OCMock to an existing XCode project — Chris Eidhof](https://chris.eidhof.nl/post/how-to-add-a-new-unit-test-target-and-ocmock-to-an) — Chris Eidhof · article catalogue
  **NeKI brief:** Documents a workaround for adding an Objective-C unit-test target and OCMock to an existing CocoaPods-based Xcode project. Treat it as version-specific historical troubleshooting, not current Xcode setup guidance.
- [CocoaPods — Chris Eidhof](https://chris.eidhof.nl/post/cocoapods) — Chris Eidhof · article catalogue
  **NeKI brief:** Provides an early introduction to CocoaPods as dependency management for Xcode projects and records the author's initial adoption experience. It is historical context; current installation and package-management choices require newer sources.

## Newsletter and related leads

- [iOS App Icon Generator](https://appicons.co/app-icon-generator) — iOS Dev Tools · iOS Dev Tools: Appbooks, SwiftUI HIG Skill, iOS App Icon Generator, Git Pushups — Article · Topics: Liquid Glass · Xcode
  **Published:** `2026-12-17T17:30:42.077Z`
  **NeKI brief:** Creates a classic Xcode AppIcon asset set from pasted or uploaded artwork in the browser. The output includes an asset manifest, while layered Liquid Glass icons require a separate Icon Composer workflow.
- [Don’t Miss These Must-Have Verification Tools for Agentic iOS App Development](https://www.natashatherobot.com/p/verification-tools-for-agentic-ios-app-development) — Those Who Swift · Issue 297 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-12-16T21:30:49.742Z`
  **NeKI brief:** Surveys iOS verification tools for coding agents, including Xcode’s MCP tools, simulator checks, accessibility review skills, and SwiftLint.
- [Control the iOS Simulator on a Mac Mini Remotely](https://www.rocketsim.app/blog/control-ios-simulator-mac-mini-remotely) — SwiftLee Weekly · Issue 354 — Article · Topics: Developer Tools · Xcode
  **Published:** `2026-12-15T15:05:07.000Z`
  **NeKI brief:** Shows how to run an interactive Simulator preview on a development Mac mini and open it from another Mac. Covers LAN setup, browser input, and when a private network is needed for remote access.
- [App Icon Generator](https://bestlatestapps.com/tools/app-icon-generator) — iOS Dev Tools · iOS Dev Tools: DuoKit, Liquid Glass Design, App Icon Generator , IPA-Decrypt — Article · Topics: Cross-Platform & Web · Testing · Xcode
  **Published:** `2026-12-10T17:30:41.100Z`
  **NeKI brief:** Builds app icons from artwork, drawn backgrounds, or system-style glyphs, with separate previews for default, dark and tinted appearances.
- [MacOS Cleaner](https://github.com/AlexTkDev/MacOSCleaner) — iOS Dev Tools · iOS Dev Tools: DuoKit, Liquid Glass Design, App Icon Generator , IPA-Decrypt — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-12-10T17:30:41.100Z`
  **NeKI brief:** Documents an open-source SwiftUI utility for macOS storage cleanup and application removal. Its README states Apple silicon and macOS requirements, preview-before-delete behavior, and use of Trash by default.
- [version 1.0 in 2016](https://blog.cocoapods.org/CocoaPods-1.0) — iOS Dev Weekly · Issue 779 — Article · Topics: Developer Career & Practice · Objective-C & Cocoa · Swift
  **Published:** `4th December 2026`
  **NeKI brief:** This release announcement introduces CocoaPods 1.0 and the maturation of dependency management for Apple-platform projects. It provides historical context for the workflows and compatibility expectations that shaped modern Swift and Objective-C package integration.
- [Drew's Xcode MCP Server](https://github.com/drewster99/drews-xcode-mcp) — iOS Dev Tools · iOS Dev Tools: PreviewMD, Drew's Xcode MCP Server, ShotLingo, Echobell — Source repository · Topics: AI Development · Apple Platform Ecosystem · Xcode
  **Published:** `2026-12-03T18:01:59.448Z`
  **NeKI brief:** Documents an Xcode MCP server under its current name and distinguishes it from the similarly named projects and the MCP integration shipped with Xcode.
- [The Best-in-Class iOS Book Series](https://www.bestinclassiosapp.com/) — SwiftLee Weekly · Issue 352 — Article · Topics: Accessibility · Combine & Reactive Programming · Product Design
  **Published:** `2026-12-01T15:07:17.000Z`
  **NeKI brief:** Routes to the freely released five-book series on accessibility, design, user experience, iOS frameworks, and development tools. The publisher page provides PDF, EPUB, and sample Xcode project downloads.
- [we're now using 79x fewer tokens than Xcode MCP for Simulator navigation](https://www.rocketsim.app/blog/testing-ai-agents-ios-simulator) — SwiftLee Weekly · Issue 352 — Tutorial · Topics: Accessibility · AI Development · Testing
  **Published:** `2026-12-01T15:07:17.000Z`
  **NeKI brief:** Benchmarks agent-driven Simulator interactions against a deterministic test app. Uses repeated labels, sparse accessibility data, and visually ambiguous screens to separate tool limitations from inconsistent model decisions.
- [SwiftUI @State Is Now a Macro in Xcode 27 - Lazy Initialization and Migration](https://www.sagarunagar.com/blog/swiftui-state-macro-xcode-27?ref=createwithswift.com) — Create with Swift · Issue 129 — Article · Topics: Macros & Metaprogramming · Swift · Xcode
  **Published:** `2026-11-27T18:00:00.000Z`
  **NeKI brief:** Explains the move from a property wrapper to an Xcode 27 SwiftUI macro for State. Examines observable reference initialization and initializer forms affected by the change.
- [Working With AGENTS.md: What I Learned](https://azamsharp.com/2026/11/12/working-with-agents-md-what-i-learned.html) — Those Who Swift · Issue 294 — Article · Topics: Cross-Platform & Web · Testing · Xcode
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Experiments with repository instructions for Codex in Xcode. Observes how the agent applies conventions when AGENTS.md changes during a conversation.
- [xcmutate: Mutation Testing for Swift](https://forums.swift.org/t/i-built-a-mutation-testing-tool-for-swift-to-check-whether-ai-written-tests-actually-test-anything/91043) — Those Who Swift · Issue 294 — Article · Topics: AI Development · Swift · Testing
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Introduces xcmutate, which changes source expressions and reruns tests to see whether they detect the behavioral change. The discussion covers screening changed code and sharing work across CI jobs.
- [SwiftUI @State Is Now a Macro in Xcode 27](https://www.sagarunagar.com/blog/swiftui-state-macro-xcode-27) — Those Who Swift · Issue 294 — Article · Topics: Macros & Metaprogramming · Swift · Xcode
  **Published:** `2026-11-25T21:32:46.071Z`
  **NeKI brief:** Explains the move from a property wrapper to an Xcode 27 SwiftUI macro for State. Examines observable reference initialization and initializer forms affected by the change.
- [What if you dump an Xcode Instruments trace file into an agent?](https://www.youtube.com/watch?v=3IEere1pCdI) — SwiftLee Weekly · Issue 351 — Video · Topics: Performance · Xcode
  **Published:** `2026-11-24T15:09:34.000Z`
  **NeKI brief:** Do iOS talk on extracting stable performance findings from an Instruments trace. Chapters compare three agent prompts with structured parsing and explain the benchmark’s time and context limits.
- [Xcode Instruments: Profile, Fix, and Verify Performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler?ref=createwithswift.com) — Create with Swift · Issue 128 — Article · Topics: Developer Tools · Performance · Xcode
  **Published:** `2026-11-20T17:00:00.000Z`
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [Blacksmith Testbox for iOS development](https://rizwan.dev/blog/2026-11-14_blacksmith-testbox-for-ios) — Those Who Swift · Issue 293 — Article · Topics: Dependency Injection · Developer Tools · Testing
  **Published:** `2026-11-18T21:45:32.263Z`
  **NeKI brief:** Exercises an iOS build and localized Simulator screenshot sweep on a persistent cloud GitHub Actions runner. Explains the use of repository setup and dependencies, a failed initial macOS configuration, and the trade-offs of shell access without Xcode’s visual tools.
- [Breakpoints Go Grey When You Turn On the Xcode Compile Cache](https://l.fatbobman.com/w0162-02) — Fatbobman’s Swift Weekly · Issue 162 — Article · Topics: Xcode
  **Published:** `2026-11-16T12:01:24.364Z`
  **NeKI brief:** Traces unresolved debug breakpoints in a Tuist and Xcode 27 setup to missing source-path mappings when compilation caching changes paths in debug information. Shows how to verify the diagnosis in LLDB.
- [Image Attachments](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0014-image-attachments-in-swift-testing-apple-platforms.md) — iOS Dev Weekly · Issue 776 — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `13th November 2026`
  **NeKI brief:** The implemented Swift Testing proposal describes attaching images to test results on Apple platforms, with report integration and examples of supported attachment inputs.
- [Poses](https://github.com/naftaly/poses) — iOS Dev Tools · iOS Dev Tools: Poses, AppDrift, App Discovery Radar, Screenshot Size Validator — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2026-11-12T17:31:04.286Z`
  **NeKI brief:** Documents a test helper that sets named hinge poses in an iPhone Duo simulator. Includes its Xcode runtime requirements, a simulator self-test and a distinction between the helper and an Apple-supported automation interface.
- [Sluice](https://sluiceapp.com/) — iOS Dev Tools · iOS Dev Tools: Poses, AppDrift, App Discovery Radar, Screenshot Size Validator — Article · Topics: macOS & AppKit · Xcode
  **Published:** `2026-11-12T17:31:04.286Z`
  **NeKI brief:** Explains a scheduled Mac cleanup workflow through a case where build data filled a release machine. Use the vendor page to identify the classes of cache and workspace data it targets.
- [Offstage Cloud](https://offstage.cloud/) — iOS Dev Tools · iOS Dev Tools: Poses, AppDrift, App Discovery Radar, Screenshot Size Validator — Article · Topics: AI Development · Security & Privacy · Testing
  **Published:** `2026-11-12T17:31:04.286Z`
  **NeKI brief:** Describes agent-initiated builds and simulator interactions on hosted Macs. Its examples include replaying a remote test run to see what happened in the simulated app.
- [The simulator is crackling again: what changed with Device Hub and how to fix it](https://skarol.dev/posts/simulator-audio-crackle) — Those Who Swift · Issue 292 — Article · Topics: Navigation & Deep Linking · Xcode
  **Published:** `2026-11-11T21:30:49.723Z`
  **NeKI brief:** Traces recurring Simulator audio crackle to per-device routing under Device Hub. Checks what survives reboot, cloning and erasing a Simulator, then presents a workaround for setting a virtual audio output on newly booted devices.
- [Showing a Bundled Help Guide in Your SwiftUI App](https://swiftdevjournal.com/posts/show-help-guide-swiftui) — Those Who Swift · Issue 292 — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **Published:** `2026-11-11T21:30:49.723Z`
  **NeKI brief:** Bundles a static HTML help guide with a SwiftUI app and resolves its start page from the app resources. Explains folder inclusion in Xcode and loading the local content in a web view on iOS or macOS.
- [apple/xcode-project-format](https://go.peterfriese.dev/swift-xcode-project-format?s=web&t=ext) — Not only Swift · Issue 110 — Article · Topics: App Intents & System Surfaces · Swift · Xcode
  **Published:** `2026-11-10`
  **NeKI brief:** Provides Apple's Swift library for reading, writing, and manipulating Xcode's JSON-based project.xcproj files. Use it to inspect the format's actual schema and supported transformations rather than reverse-engineering generated JSON.
- [Xcode Code Snippets - Automate Boilerplate with Placeholders](https://www.sagarunagar.com/blog/xcode-code-snippets-boilerplate?ref=createwithswift.com) — Create with Swift · Issue 126 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2026-11-06T17:00:00.000Z`
  **NeKI brief:** Builds reusable Xcode snippets with editable placeholders and completion shortcuts. Explains how to select a scope and track useful snippets with the team.
- [simulator-use](https://simulator-use.dev/) — iOS Dev Tools · iOS Dev Tools: Push Notification Tester, Rejection Decoder, simulator-use — Article · Topics: Accessibility · AI Development · Xcode
  **Published:** `2026-11-05T19:19:04.493Z`
  **NeKI brief:** Documents a simulator-control interface for building an app, reading accessibility labels and interacting with visible controls. Publishes benchmark context and comparisons for evaluating persistent versus per-call engine startup.
- [Xcode 27.3 adds GitHub Copilot to its built-in coding assistant](https://9to5mac.com/2026/11/03/xcode-27-3-adds-github-copilot-to-its-built-in-coding-assistant) — Those Who Swift · Issue 291 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-11-04T21:56:06.117Z`
  **NeKI brief:** Reports that the Xcode 27.3 beta adds GitHub Copilot to the built-in assistant and several task-specific skills. Notes the planned switch from XIP to Apple Encrypted Archive for later Xcode distribution.
- [SwiftUI Performance: Find Redraws in Xcode Instruments](https://l.fatbobman.com/w0160-2) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: Performance · SwiftUI · Xcode
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Profiles a focused interaction with Instruments' SwiftUI template, then follows View Body Updates from hierarchy totals to individual durations and root causes. Distinguishes expensive updates from frequent cheap redraws and calls for repeat measurements after changes.
- [Run Multiple Claude Code Agents on the Same Xcode Project](https://l.fatbobman.com/w0160-7) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: AI Development · Developer Tools · Testing · Xcode
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Demonstrates parallel coding agents silently overwriting each other’s app on a shared simulator despite separate worktrees. Uses stamped build numbers to expose the collision, then isolates simulator UDIDs and DerivedData per session.
- [Simulator Broker](https://github.com/fiveonecode/simulator-broker) — iOS Dev Tools · iOS Dev Tools: Simulator Broker, SwiftPieces, Appstead — Source repository · Topics: AI Development · CI/CD & Automation · Developer Tools · Xcode
  **Published:** `2026-10-29T17:30:48.266Z`
  **NeKI brief:** Coordinates shared iOS Simulators through purpose-based aliases and leases managed by one local broker. Documents readiness checks, device reset policies and CLI workflows, useful when parallel human, agent and CI sessions otherwise compete for simulator state.
- [NoMac](https://nomac.app/) — iOS Dev Tools · iOS Dev Tools: Simulator Broker, SwiftPieces, Appstead — Article · Topics: App Distribution & Store Operations · Security & Privacy · Testing
  **Published:** `2026-10-29T17:30:48.266Z`
  **NeKI brief:** Offers an agent-oriented cloud pipeline that creates signed iOS builds, installs them on a phone, sends them to TestFlight, and submits to the App Store. Its model avoids local Xcode and certificate handling.
- [Xcode Projects for the Command Line and Coding Agents](https://artemnovichkov.com/blog/xcode-projects-for-the-command-line-and-coding-agents) — Those Who Swift · Issue 290 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-28T21:31:01.553Z`
  **NeKI brief:** Demonstrates Apple's xcodeproj and xcprojformatter command-line tools for JSON-format projects, covering targets, synchronized groups, packages, build settings, and xcconfig files. Distinguishes raw project values from resolved settings and warns about the CocoaPods command-name collision.
- [Xcode Projects for the Command Line and Coding Agents](https://artemnovichkov.com/blog/xcode-projects-for-the-command-line-and-coding-agents?ref=ioscodereview.com) — iOS Code Review · Issue 93 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-28T16:42:00.000Z`
  **NeKI brief:** Demonstrates Apple's xcodeproj and xcprojformatter command-line tools for JSON-format projects, covering targets, synchronized groups, packages, build settings, and xcconfig files. Distinguishes raw project values from resolved settings and warns about the CocoaPods command-name collision.
- [Xcode 27 MCP: higher token costs when navigating the Simulator](https://go.peterfriese.dev/ai-xcode-27-mcp-simulator-token-costs?s=web&t=ext) — Not only Swift · Issue 108 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-28`
  **NeKI brief:** Compares Simulator accessibility output from Xcode’s MCP and RocketSim’s CLI, separating payload size from tool-call count and execution time. Explains the scripted benchmark’s limits and how compact hierarchies can reduce agent context consumption during navigation.
- [SimRun: Run iOS Apps in Independent Mac Windows](https://l.fatbobman.com/w0159-09) — Fatbobman’s Swift Weekly · Issue 159 — Article · Topics: Developer Tools · macOS & AppKit · Testing · Xcode
  **Published:** `2026-10-26T12:04:07.007Z`
  **NeKI brief:** Runs existing iOS Simulator builds in standalone Mac windows and exposes profiles, scripting, and inspection tools. The repository documents an experimental runtime requiring disabled SIP, with unsandboxed apps and behavior that differs from device testing.
- [iOS Action Extension Icon in Xcode](https://go.peterfriese.dev/tools-ios-action-extension-icon-in-xcode?s=web&t=ext) — Not only Swift · Issue 107 — Article · Topics: App Services & Extensions · Xcode
  **Published:** `2026-10-22`
  **NeKI brief:** Fixes missing Action Extension icons by connecting the extension asset catalog to ASSETCATALOG_COMPILER_APPICON_NAME in each build configuration. Explains target membership, exact asset names, an SF Symbol alternative, and why Share Extensions behave differently.
- [How to stream iOS simulator logs to your AI coding agent](https://flowdeck.studio/blog/log-streaming) — Those Who Swift · Issue 289 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-21T21:27:18.079Z`
  **NeKI brief:** Compares ways to expose simulator logs to coding agents, focusing on process scoping, startup timing, and structured output. The FlowDeck author demonstrates his CLI workflow, so assess the tool comparison with that vendor context.
- [Xcode Projects for the Command Line and Coding Agents](https://l.fatbobman.com/w0159-02) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: AI Development · Xcode
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Demonstrates Apple's xcodeproj and xcprojformatter command-line tools for JSON-format projects, covering targets, synchronized groups, packages, build settings, and xcconfig files. Distinguishes raw project values from resolved settings and warns about the CocoaPods command-name collision.
- [🛠️ GitHub’s Xcode 27 runner image is generally available](https://github.blog/changelog/2026-10-15-xcode-27-runner-image-generally-available) — iOS CI Newsletter · Issue 95 — Article · Topics: CI/CD & Automation · Xcode
  **Published:** `2026-10-18T00:00:00.000Z`
  **NeKI brief:** Announces GitHub Actions' Xcode 27 image and the xcode-27 and xcode-27-xlarge runner labels. Explains its major-toolchain image model, macOS 27 environment, and Apple Silicon-only availability for selecting compatible build infrastructure.
- [🎨 Give your Debug builds a blueprint app icon](https://github.com/MustafaNatur/blueprint) — iOS CI Newsletter · Issue 95 — Source repository · Topics: CI/CD & Automation · Developer Tools · Xcode
  **Published:** `2026-10-18T00:00:00.000Z`
  **NeKI brief:** Documents a command-line tool that converts Icon Composer files or asset-catalog icons into blueprint-style debug variants. Covers environment badges, Xcode build-configuration selection, and Vision-based tracing for flat icons while preserving source assets.
- [Xcode 27: Run the Translation Skills From Your Own Agent (Xcode 27)](https://macguru.dev/using-xcode-27s-localization-skills-over-mcp?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: AI Development · Localization · Xcode
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Shows how xcrun agent plugin path exposes Xcode’s translation skills and MCP setup to external coding agents. Explains why loading the actual localization guidance matters for catalog variations, terminology, and language-specific style rules.
- [Where did my disk go? Xcode, worktrees and AI agents](https://skarol.dev/posts/where-did-my-disk-go) — Those Who Swift · Issue 288 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Diagnoses misleading Xcode failures caused by disk exhaustion in parallel agent worktrees. Distinguishes APFS clone accounting from actual free space, then ties DerivedData, test-product, and simulator cleanup to worktree ownership.
- [Using Xcode 27's localization skills over MCP](https://macguru.dev/using-xcode-27s-localization-skills-over-mcp) — Those Who Swift · Issue 288 — Article · Topics: AI Development · Localization · Xcode
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Shows how xcrun agent plugin path exposes Xcode’s translation skills and MCP setup to external coding agents. Explains why loading the actual localization guidance matters for catalog variations, terminology, and language-specific style rules.
- [OpenDeviceHub and SimParcel](https://github.com/Mastersam07/OpenDeviceHub) — iOS Dev Weekly · Issue 771 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `9th October 2026`
  **NeKI brief:** Documents an alternative iOS Simulator window manager with per-device windows, familiar shortcuts, scaling, drag-and-drop, and an automation CLI. Explains coexistence with Xcode Device Hub and discloses accessibility, platform, and private-framework limitations.
- [SimParcel](https://github.com/vadimkatenin/SimParcel) — iOS Dev Weekly · Issue 771 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `9th October 2026`
  **NeKI brief:** Restores drag-and-drop imports into iOS simulators through a macOS app wrapping simctl. Covers media, Live Photos, contacts, app builds, push payloads, links, and Files imports, with multi-device delivery, retry queues, and Canvas-device constraints.
- [SF Symbols from the Command Line and AI Agents](https://artemnovichkov.com/blog/sf-symbols-from-the-command-line-and-ai-agents) — Those Who Swift · Issue 287 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-07T19:46:46.337Z`
  **NeKI brief:** Shows the SF Symbols 27 command-line tool searching, validating deployment availability, and exporting symbol images. Useful for scripted asset checks without opening the graphical symbols app.
- [Optimizing Claude Code's Xcode build token usage](https://danielsaidi.com/blog/2026/09/30/optimizing-claude-code-s-xcode-build-token-usage) — Those Who Swift · Issue 287 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-10-07T19:46:46.337Z`
  **NeKI brief:** Provides a Claude Code PreToolUse hook that routes simple Xcode and Swift build commands through xcsift. Guards against unsafe command rewrites and retains pipefail so compressed output does not hide build failures.
- [Swift scripts for Xcode and Xcode Cloud](https://appforce1.net/blog/swift-scripting-in-xcode) — Those Who Swift · Issue 287 — Article · Topics: CI/CD & Automation · Developer Tools · Xcode
  **Published:** `2026-10-07T19:46:46.337Z`
  **NeKI brief:** Moves release notes, icon preparation, and translation checks into repository-owned Swift scripts invoked by thin shell wrappers. Covers Xcode Cloud hook paths, host-tool SDK selection, and reusing the same automation locally.
- [Xcode MCP: When Your Agent's Preview Lies to It (Xcode 27)](https://fatbobman.com/en/posts/letting-ai-see-swiftui?ref=ioscodereview.com) — iOS Code Review · Issue 90 — Article · Topics: AI Development · Developer Tools · SwiftUI · Xcode
  **Published:** `2026-10-06T19:11:26.000Z`
  **NeKI brief:** Tests Xcode's Preview rendering through MCP in an agent workflow and identifies stale screenshots and preview-device mismatches. Source fingerprinting is proposed to make visual feedback traceable to the code the agent actually edited.
- [SwiftUI Agent Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) — SwiftLee Weekly · Issue 344 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-10-06T14:07:47.000Z`
  **NeKI brief:** Describes A SwiftUI agent skill for better code reviews, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Daniel Saidi](https://l.fatbobman.com/w0156-06) — Fatbobman’s Swift Weekly · Issue 156 — Article · Topics: AI Development · Xcode
  **Published:** `2026-10-05T12:03:46.706Z`
  **NeKI brief:** Provides a Claude Code PreToolUse hook that routes simple Xcode and Swift build commands through xcsift. Guards against unsafe command rewrites and retains pipefail so compressed output does not hide build failures.
- [Letting AI See SwiftUI: Xcode Preview MCP in Practice](https://fatbobman.com/en/posts/letting-ai-see-swiftui?ref=createwithswift.com) — Create with Swift · Issue 122 — Article · Topics: AI Development · Developer Tools · SwiftUI · Xcode
  **Published:** `2026-10-03T10:58:55.000Z`
  **NeKI brief:** Tests Xcode's Preview rendering through MCP in an agent workflow and identifies stale screenshots and preview-device mismatches. Source fingerprinting is proposed to make visual feedback traceable to the code the agent actually edited.
- [Xcode 27.1 Beta: Your App in the iPhone Duo Simulator](https://blakecrosley.com/blog/xcode-27-1-beta-iphone-duo-simulator) — Those Who Swift · Issue 286 — Article · Topics: Xcode
  **Published:** `2026-09-30T20:30:56.651Z`
  **NeKI brief:** Inspects the Xcode 27.1 beta iPhone Duo simulator, SDK APIs, display profiles, and behavior by pose. Useful as dated empirical notes for planning checks, with device behavior still requiring current validation.
- [Making Xcode and agents share incremental builds](https://sergdort.github.io/xcode-agent-incremental-builds) — Those Who Swift · Issue 286 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-09-30T20:30:56.651Z`
  **NeKI brief:** Investigates duplicated build work when an agent builds through XcodeBuildMCP and a developer then switches to Xcode. Useful for understanding shared build directories and the conditions needed for incremental reuse.
- [⏱️ Measure the build you ship](https://en.kou-works.jp/blog/debug-build-performance-trap) — iOS CI Newsletter · Issue 94 — Article · Topics: Developer Tools · Graphics, Media & Games · Performance
  **Published:** `2026-09-30T00:00:00.000Z`
  **NeKI brief:** Compares a camera app's slow Vision processing under Xcode's Debug configuration with smooth TestFlight behavior. Useful for distinguishing debugger overhead from release performance before optimizing a frame pipeline.
- [iPhone Duo Group Lab - Q&A](https://antongubarenko.substack.com/p/iphone-duo-group-lab-q-and-a) — SwiftUI Weekly · SwiftUI Weekly - Issue #241 — Article · Topics: Xcode
  **Published:** `2026-09-28T18:19:40.604Z`
  **NeKI brief:** Organizes Apple engineers' iPhone Duo group-lab answers by practical questions about layout, fold poses, vertical controls, windows, accessibility, and testing. Useful for locating edge cases to verify in the current SDK.
- [Dissecting Xcode 27’s mcpbridge: Apple Skipped swift-sdk and Built Its Own MCP Stack](https://l.fatbobman.com/w0155-04) — Fatbobman’s Swift Weekly · Issue 155 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-09-28T12:02:23.259Z`
  **NeKI brief:** Examines Xcode 27 MCP bridge binaries and proposes a three-process architecture with a JSON-RPC front end, XPC backend, and layered permission checks. Treat the reverse-engineered findings as implementation evidence, not a public API contract.
- [iPhone Duo Simulator: Testing and optimizing your SwiftUI app](https://www.avanderlee.com/swiftui/iphone-duo-simulator?ref=createwithswift.com) — Create with Swift · Issue 121 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-09-25T16:09:07.000Z`
  **NeKI brief:** Walks through testing a SwiftUI app in the iPhone Duo simulator, including window resizing, adaptive layout, vertical controls, and hinge behavior. Use it to build a device-specific inspection checklist, then verify individual APIs against the installed SDK.
- [From pbxproj to xcproj: Xcode Project Configuration Gets a JSON Format](https://fatbobman.com/en/posts/from-pbxproj-to-xcproj?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article · Topics: AI Development · Xcode
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Examines Xcode 27.2's JSON-based project.xcproj format, its relationship to project.pbxproj, migration behavior, backward compatibility, and likely impact on project generators such as Tuist and XcodeGen.
- [hinge](https://github.com/artemnovichkov/hinge?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Hinge sets an iPhone Duo simulator fold angle from the command line by compiling and caching a small helper. Useful for scripted pose checks when Device Hub's manual slider is insufficient.
- [Michael Tsai - Blog - Jumping to 27.2Jumping to 27.2Michael J. Tsai](https://mjtsai.com/blog/2026/09/17/jumping-to-27-2?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article · Topics: Testing · Xcode
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Explains Apple's unusual iOS 27.2 beta numbering alongside the iPhone Duo's 27.1 release path. Useful as dated release context when interpreting SDK and TestFlight compatibility during the transition.
- [Hinge: Set the Duo Simulator’s Fold Angle from the Command Line](https://l.fatbobman.com/w0154-07) — Fatbobman’s Swift Weekly · Issue 154 — Article · Topics: Developer Tools · Xcode
  **Published:** `2026-09-21T12:01:38.360Z`
  **NeKI brief:** Hinge exposes an iPhone Duo simulator fold-angle control to scripts and coding agents where simctl and devicectl do not provide one. Its small compiled helper supports repeatable pose testing beyond manual Device Hub interaction.
- [From pbxproj to xcproj: Xcode Project Configuration Gets a JSON Format](https://fatbobman.com/en/posts/from-pbxproj-to-xcproj?ref=createwithswift.com) — Create with Swift · Issue 120 — Article · Topics: Swift · Xcode
  **Published:** `2026-09-18T16:00:51.000Z`
  **NeKI brief:** Examines Xcode 27.2's JSON-based project.xcproj format, its relationship to project.pbxproj, migration behavior, backward compatibility, and likely impact on project generators such as Tuist and XcodeGen.
- [fullcoverage](https://github.com/Shadester/fullcoverage) — iOS Dev Tools · iOS Dev Tools: fullcoverage, XCRunway, Spek — Source repository · Topics: Cross-Platform & Web · Developer Tools · Swift
  **Published:** `2026-09-18T06:41:54.696Z`
  **NeKI brief:** Implements a Swift command-line tool that reads Xcode xcresult bundles and produces multi-file HTML coverage reports with line, branch, function, per-file, and aggregate views.
- [XCRunway](https://xcrunway.app/) — iOS Dev Tools · iOS Dev Tools: fullcoverage, XCRunway, Spek — Article · Topics: Testing · Xcode
  **Published:** `2026-09-18T06:41:54.696Z`
  **NeKI brief:** Provides a native Xcode Cloud client for iPhone, iPad, and Mac that can start workflows, monitor progress, inspect tests and logs, and download artifacts while keeping API credentials in Keychain.
- [xcode-project-format](https://github.com/apple/xcode-project-format) — iOS Dev Weekly · Issue 768 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `18th September 2026`
  **NeKI brief:** Provides Apple's Swift library for reading, writing, and manipulating Xcode's JSON-based project.xcproj files. Use it to inspect the format's actual schema and supported transformations rather than reverse-engineering generated JSON.
- [iPhone Duo for Developers: The 1.42 Problem and the SDK Gap](https://blakecrosley.com/blog/iphone-duo-for-developers) — Those Who Swift · Issue 284 — Article · Topics: Xcode
  **Published:** `2026-09-17T06:08:23.173Z`
  **NeKI brief:** Derives iPhone Duo's point dimensions and unusual aspect ratio from App Store screenshot specifications, then connects them to display shapes, Split View, Touch ID, SDK timing, and Apple's developer sessions.
- [iOS Simulator Browser Preview for Codex, Claude, and Cursor](https://www.rocketsim.app/blog/ios-simulator-browser-preview) — SwiftLee Weekly · Issue 341 — Article · Topics: Accessibility · Xcode
  **Published:** `2026-09-15T14:09:49.000Z`
  **NeKI brief:** Shows RocketSim's browser-based live view of an iOS Simulator used by a coding agent, including user takeover, accessibility-element inspection, and converting visual feedback into implementation context.
- [Headless Xcode: From Prompt to Simulator with MCP](https://artemnovichkov.com/blog/headless-xcode-from-prompt-to-simulator-with-mcp?ref=createwithswift.com) — Create with Swift · Issue 119 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-09-11T16:00:59.000Z`
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [FWC SwiftUI Skills](https://github.com/FloWritesCode/fwc-swiftui-skills) — iOS Dev Tools · iOS Dev Tools: FWC SwiftUI Skills, Unvibe, ShotSmith — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-09-10T16:30:53.656Z`
  **NeKI brief:** Collects installable agent skills for modern SwiftUI work, including iPhone Duo, current SDK guidance, and framework-specific review instructions. Inspect the individual skill boundaries before adopting them in an agent setup.
- [🔨 Visualize Xcode’s build timeline using Tuist](https://github.com/tuist/tuist/pull/12963) — iOS CI Newsletter · Issue 93 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2026-09-10T00:00:00.000Z`
  **NeKI brief:** Adds Xcode build-timeline visualization to Tuist's server workflow, exposing build activity in a form intended to reveal scheduling and duration bottlenecks. The pull request shows the implementation and review discussion.
- [Cross-platform Xcode replacement. Build and deploy iOS apps with SwiftPM on Linux, Windows, and macOS.](https://github.com/xtool-org/xtool) — iOS Dev Weekly · Issue 766 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Product Design
  **Published:** `4th September 2026`
  **NeKI brief:** Builds and deploys iOS applications through SwiftPM on macOS, Linux, and Windows as an alternative toolchain path. Evaluate signing, SDK provenance, debugging, and App Store workflow coverage before adoption.
- [Virtual Mac on iPad](https://github.com/nfzerox/VirtualMacOniPad) — iOS Dev Tools · iOS Dev Tools: Baguette, SwiftMocking, Toplify — Source repository · Topics: Developer Tools · Personal Essays · Xcode
  **Published:** `2026-09-03T17:14:44.570Z`
  **NeKI brief:** Describes running macOS and desktop tools on specific older M-series iPads and iPadOS versions. Treat it as an experimental compatibility project with substantial security, support, and device-version constraints.
- [RunnerKit](https://runnerkit.app/) — iOS Dev Tools · iOS Dev Tools: Baguette, SwiftMocking, Toplify — Article · Topics: macOS & AppKit · Xcode
  **Published:** `2026-09-03T17:14:44.570Z`
  **NeKI brief:** Provides saved Xcode build and launch configurations through a macOS menu-bar app and CLI, with logs for repeatable runs. Compare its automation and credential model with existing project tooling.
- [Headless Xcode: From Prompt To Simulator With MCP](https://artemnovichkov.com/blog/headless-xcode-from-prompt-to-simulator-with-mcp) — Those Who Swift · Issue 282 — Article · Topics: AI Development · Xcode
  **Published:** `2026-09-02T21:05:28.721Z`
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [Uploading To TestFlight From The Command Line](https://kylebrowning.com/posts/uploading-to-testflight-from-the-command-line) — Those Who Swift · Issue 282 — Article · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **Published:** `2026-09-02T21:05:28.721Z`
  **NeKI brief:** Walks through archiving, exporting, and uploading an iOS build with xcodebuild and Apple's command-line tools without Fastlane. Verify the current upload utility, signing, and authentication requirements before scripting releases.
- [Fix Sluggish SwiftUI Previews Instantly With Static Mock Data](https://sagarunagar.com/blog/fix-sluggish-xcode-swiftui-previews-mock-data) — Those Who Swift · Issue 282 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-09-02T21:05:28.721Z`
  **NeKI brief:** Uses protocol-backed static mock data to keep SwiftUI previews from waiting on production services or expensive model setup. The pattern improves iteration when preview dependencies remain deterministic and isolated.
- [Headless Xcode: From Prompt to Simulator with MCP](https://artemnovichkov.com/blog/headless-xcode-from-prompt-to-simulator-with-mcp?ref=ioscodereview.com) — iOS Code Review · Issue 85 — Article · Topics: AI Development · Xcode
  **Published:** `2026-09-01T18:37:07.000Z`
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [The Xcode 27 Agent Skills](https://livsycode.com/best-practices/the-xcode-27-agent-skills?ref=ioscodereview.com) — iOS Code Review · Issue 85 — Article · Topics: Xcode
  **Published:** `2026-09-01T18:37:07.000Z`
  **NeKI brief:** Explains the purpose and layout of Xcode 27's exported agent skills and how reusable instructions shape tool use and constraints. Verify the installation and invocation details against the current Xcode release.
- [JindoKit: Preview Dynamic Island presentations in your app](https://l.fatbobman.com/w0151-08) — Fatbobman’s Swift Weekly · Issue 151 — Article · Topics: App Services & Extensions · Developer Tools · Xcode
  **Published:** `2026-08-31T12:01:53.025Z`
  **NeKI brief:** Introduces JindoKit for previewing Dynamic Island presentations in ordinary SwiftUI views. Use it to explore presentation states while validating the result against actual WidgetKit behaviour.
- [agentic skill](https://youtu.be/rAvlt9Dvgbo?si=SUHzOy3YLZ3m-N-j&t=855) — iOS Dev Weekly · Issue 765 — Video · Topics: AI Development · Xcode
  **Published:** `28th August 2026`
  **NeKI brief:** Links to a video segment about Apple-platform agentic skills. Treat it as a discovery lead and verify tool behaviour against current primary documentation.
- [Xcode Tools Documentation](https://github.com/artemnovichkov/xcode-tools-docs) — iOS Dev Weekly · Issue 765 — Source repository · Topics: Architecture · Developer Tools · Xcode
  **Published:** `28th August 2026`
  **NeKI brief:** Collects missing or hard-to-find Xcode command-line and tool documentation in an inspectable repository, useful for discovering a workflow before validating it against Apple’s current documentation.
- [Xtend](https://getxtend.com/) — iOS Dev Tools · iOS Dev Tools: JoltPhysics, asc-cli, Xtend — Article · Topics: Developer Tools · Xcode
  **Published:** `2026-08-27T20:30:45.555Z`
  **NeKI brief:** Presents a mobile companion for accessing a Mac development environment, including remote Simulator and build workflows. Evaluate latency, security, and device-control boundaries before relying on it for development work.
- [Translation Sub-Agents Go Brrrrrrrr](https://cuteios.dev/2026/08/17/localizations-translations) — Those Who Swift · Issue 281 — Article · Topics: Localization · Xcode
  **Published:** `2026-08-26T20:38:31.643Z`
  **NeKI brief:** Describes an app-localization workflow that uses translation sub-agents to take over repetitive translation work. The article is useful for evaluating where automation can support localization while keeping terminology and final language quality under developer control.
- [The State macro in Xcode 27](https://blakecrosley.com/blog/state-macro-xcode-27) — iOS Dev Weekly · Issue 764 — Article · Topics: Macros & Metaprogramming · Performance · Xcode
  **Published:** `21st August 2026`
  **NeKI brief:** Audits Xcode 27’s macro-backed `@State` migration, separating source-compatibility build failures from unchanged initialization semantics. It gives concrete search patterns and fixes for declaration-plus-initializer assignments, private memberwise initializers, generic inference, and macro-composition edge cases.
- [July digest](https://www.swift.org/blog/whats-new-in-swift-july-2026?ref=ioscodereview.com) — iOS Code Review · Issue 84 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `2026-08-20T05:35:08.000Z`
  **NeKI brief:** Summarizes July activity across Swift releases, evolution, tooling and community workgroups, providing a routing overview rather than a single API tutorial.
- [A Change of State](https://www.createchsol.com/blog/2026-08-12-a-change-of-state.html) — Those Who Swift · Issue 280 — Article · Topics: Cross-Platform & Web · Macros & Metaprogramming · Swift
  **Published:** `2026-08-19T20:31:22.272Z`
  **NeKI brief:** Discusses a change-of-state problem in a software-development context. The piece is relevant as an engineering design note because state transitions are where UI, persistence, and asynchronous work most often need explicit coordination.
- [Using Top Functions Mode in Instruments to Quickly Find the Slowest Code](https://swiftdevjournal.com/posts/top-functions) — Those Who Swift · Issue 280 — Article · Topics: Performance · Swift · Xcode
  **Published:** `2026-08-19T20:31:22.272Z`
  **NeKI brief:** Shows how Instruments' Top Functions mode reorders Time Profiler or CPU Profiler samples by self weight, then relates the result to the flame graph. It offers a faster first pass for locating genuinely expensive functions.
- [Headless Xcode: From Prompt to Simulator with MCP](https://l.fatbobman.com/w0149-01) — Fatbobman’s Swift Weekly · Issue 149 — Article · Topics: AI Development · Xcode
  **Published:** `2026-08-17T12:03:38.576Z`
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [Gitwyn: A Git Client Designed Around the Xcode Workflow](https://l.fatbobman.com/w0148-06) — Fatbobman’s Swift Weekly · Issue 148 — Article · Topics: Developer Tools · Xcode
  **Published:** `2026-08-10T12:01:23.212Z`
  **NeKI brief:** Introduces Gitwyn, a native macOS companion that overlays Xcode with hunk staging, commit graphs, conflict resolution, branch operations and named stashes.
- [VersionedDocC: Bringing Version Management to Swift-DocC](https://l.fatbobman.com/w0148-07) — Fatbobman’s Swift Weekly · Issue 148 — Article · Topics: Apple Platform Ecosystem · Developer Career & Practice · Swift
  **Published:** `2026-08-10T12:01:23.212Z`
  **NeKI brief:** Presents VersionedDocC's orchestration of immutable release documentation, stable versioned URLs, symbol-graph API comparisons and reusable publishing workflows around the standard Swift and DocC tools.
- [Ironsmith](https://ironsmith.app/) — iOS Dev Tools · iOS Dev Tools: ConsentBus, FoundationModelsKit, Agent Island — Article · Topics: AI Development · Developer Tools · Security & Privacy
  **Published:** `2026-08-06T16:00:49.980Z`
  **NeKI brief:** Offers an open-source macOS menu-bar workflow that turns prompts into sandboxed native SwiftUI utilities, using local models or configured cloud providers and packaging each result as a runnable app.
- [Understanding code signing and provisioning in iOS](https://tanaschita.com/ios-code-signing-provisioning?ref=createwithswift.com) — Create with Swift · Issue 118 — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **Published:** `2026-08-01T15:00:04.000Z`
  **NeKI brief:** Code signing and provisioning connect certificates, profiles, entitlements, and bundle identifiers. The guide is useful for diagnosing build and distribution failures by separating identity, capability, and installation concerns.
- [SwiftUI @ContentBuilder - Faster Type Checking in Xcode 27](https://www.sagarunagar.com/blog/swiftui-contentbuilder-xcode-27?ref=createwithswift.com) — Create with Swift · Issue 118 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-08-01T15:00:04.000Z`
  **NeKI brief:** Sagar explores SwiftUI’s ContentBuilder, showing how its unified builder model reduces type-checking overhead, improves compiler performance for complex view hierarchies, and simplifies building reusable SwiftUI APIs.
- [🚨 Bitrise is retiring its Xcode 26 edge stacks](https://bitrise.io/blog/post/xcode-26-edge-stack-removal) — iOS CI Newsletter · Issue 91 — Article · Topics: CI/CD & Automation · Xcode
  **Published:** `2026-07-28T00:00:00.000Z`
  **NeKI brief:** Examines Bitrise is retiring its Xcode 26 edge stacks in the context of CI/CD & Automation and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Working with Xcode on CI](https://l.fatbobman.com/w0146-02) — Fatbobman’s Swift Weekly · Issue 146 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `2026-07-27T12:04:26.788Z`
  **NeKI brief:** Explains provisioning Xcode on macOS CI, selecting versions with DEVELOPER_DIR, running first-launch setup, and installing simulator or Metal components. It also documents authentication and stale-toolchain trade-offs that prevent a completely hands-off installer.
- [SwiftUI @ContentBuilder - Faster Type Checking in Xcode 27](https://l.fatbobman.com/w0146-05) — Fatbobman’s Swift Weekly · Issue 146 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-07-27T12:04:26.788Z`
  **NeKI brief:** Explains Xcode 27’s SwiftUI ContentBuilder unification and how it reduces result-builder type-checking work while retaining older deployment targets. Follow it when large view expressions compile slowly or custom builders duplicate SwiftUI’s behavior.
- [Test iOS apps in the simulator with Claude Code Desktop [Beta]](https://code.claude.com/docs/en/desktop-ios-simulator) — iOS Dev Weekly · Issue 760 — Article · Topics: AI Development · Developer Tools · Testing · Xcode
  **Published:** `24th July 2026`
  **NeKI brief:** Documents Claude Code Desktop's session-specific iOS Simulator pane, including requirements, manual device control, permissions, captures, policy switches, and troubleshooting. Use it to evaluate the current beta workflow and its device-isolation boundaries.
- [Rendering SwiftUI Previews with Xcode's MCP Server](https://cuteios.dev/2026/07/14/previews-and-mcp) — Those Who Swift · Issue 276 — Article · Topics: AI Development · Graphics, Media & Games · Xcode
  **Published:** `2026-07-22T20:01:13.378Z`
  **NeKI brief:** Builds a SwiftUI preview gallery by combining Xcode’s MCP server, project context, and generated preview metadata. The article maps the moving parts and current limitations, making it useful when evaluating agent-assisted preview tooling.
- [Apple’s WWDC26 AI Story Is About Control, Not Just Models](https://jonbrown.org/blog/apple-intelligence-xcode-wwdc26-platform-control) — Those Who Swift · Issue 275 — Article · Topics: AI Development · Apple Platform Ecosystem · Xcode
  **Published:** `2026-07-15`
  **NeKI brief:** Argues that Apple’s AI direction emphasizes platform control and developer tooling. Useful for strategic context when assessing how Foundation Models and Xcode capabilities shape implementation choices.
- [WWDC 2026 Developer Tools: Xcode 27, Swift, Foundation Models](https://andrew.ooo/answers/wwdc-2026-developer-tools-xcode-swift-foundation-models-june-2026) — Those Who Swift · Issue 275 — Article · Topics: Apple Platform Ecosystem · Foundation & Data Formats · Swift
  **Published:** `2026-07-15`
  **NeKI brief:** Surveys the WWDC 2026 developer-tool changes across Xcode, Swift, and Foundation Models. Use it as a release-oriented map of new workflows, then verify specific APIs, deployment requirements, and availability in Apple's current documentation.
- [Swift Bits: My Top Xcode CI Environment Variables](https://antongubarenko.substack.com/p/swift-bits-my-top-xcode-ci-environment) — Those Who Swift · Issue 275 — Article · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-07-15`
  **NeKI brief:** Collects Xcode-related environment variables that can make CI jobs more predictable and diagnosable. Follow it when hardening build scripts, while checking each variable against the project's Xcode version and the behavior of its hosted runners.
- [The hidden cost of unstable SwiftUI environment defaults](https://nilcoalescing.com/blog/UnstableDefaultEnvironmentValuesInSwiftUI?ref=ioscodereview.com) — iOS Code Review · Issue 82 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-07-14T19:04:53.000Z`
  **NeKI brief:** Diagnoses update churn caused by reference-typed default environment values and explains why stable defaults matter. Useful when environment injection unexpectedly invalidates views or changes identity.
- [Splitting Large SwiftUI Views in the Apple's way](https://emredegirmenci.substack.com/p/splitting-large-swiftui-views-in) — SwiftLee Weekly · Issue 322 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-07-14T14:06:22.000Z`
  **NeKI brief:** Explains Apple's own decomposition techniques for splitting large SwiftUI views, including state and builder boundaries. Useful for reducing oversized bodies while keeping data flow explicit, previewable, and understandable to teammates.
- [☁️ How to set a custom build number for your builds in Xcode Cloud](https://antongubarenko.substack.com/p/swift-bits-xcode-cloud-build-number) — iOS CI Newsletter · Issue 90 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2026-07-06T00:00:00.000Z`
  **NeKI brief:** Walks through how to set a custom build number for your builds in Xcode Cloud, with practical context for Swift and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Apple Acquires Award-Winning App ‘Play’In February, Apple notified the European Commission that it would be acquiring certain assets from and have the right to hire certain employees from Rabbit 3 Times, the company behind the award-winning app design tool Play. The notification was published on the European Commission’s website this week, following a four-month waiting period. Play was a Mac and iPhone app that allowed designers to prototype iPhone app interfaces using Apple’s SwiftUI frameworks, and then send them to Xcode.MacRumorsJoe Rossignol](https://www.macrumors.com/2026/06/29/apple-acquires-award-winning-app-play?ref=createwithswift.com) — Create with Swift · Issue 114 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-07-04T15:00:32.000Z`
  **NeKI brief:** Play helped designers and developers create interactive app prototypes across Mac and iPhone, then bring those ideas closer to Xcode. That makes the acquisition especially notable. Play sat in a fascinating space between design, prototyping, and SwiftUI…
- [SiteKit](https://github.com/FlineDev/SiteKit) — iOS Dev Tools · iOS Dev Tools: Apple App Store Scraper, SideScreen, SiteKit — Source repository · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-07-02T19:03:32.109Z`
  **NeKI brief:** SiteKit is an AI-first static-site generator implemented in Swift, turning structured project input into web output. Useful for exploring a native Swift publishing pipeline rather than adding a JavaScript toolchain.
- [iOS 27 SDK: 3 Major Requirements That Might Break Your App](https://blog.makwanbk.com/ios-27-sdk-3-major-requirements-that-migh-break-your-app) — SwiftLee Weekly · Issue 330 — Article · Topics: Xcode
  **Published:** `2026-06-30T14:07:37.000Z`
  **NeKI brief:** Makwan highlights three iOS 27 SDK requirements that could break older apps or block App Store submission: UIScene support, the new launch screen requirement, and the end of the Liquid Glass compatibility opt-out.
- [WWDC26: Xcode Tips and Tricks Group Lab - Q&A](https://antongubarenko.substack.com/p/wwdc26-xcode-tips-and-tricks-group) — iOS Dev Weekly · Issue 755 — Article · Topics: Apple Platform Ecosystem · Graphics, Media & Games · Xcode
  **Published:** `19th June 2026`
  **NeKI brief:** Explains WWDC26: Xcode Tips and Tricks Group Lab - Q&A, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [🚀 WWDC26: Improvements to Instruments in Xcode 27](https://youtu.be/9zjeImiYtow?si=vEN-AD55cyLIUnr4&t=1279) — iOS CI Newsletter · Issue 89 — Video · Topics: Apple Platform Ecosystem · Performance · Xcode
  **Published:** `2026-06-17T00:00:00.000Z`
  **NeKI brief:** Records WWDC26: Improvements to Instruments in Xcode 27 as a visual walkthrough relevant to Apple Platform Ecosystem and Performance. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [☁️ WWDC26: Build, deliver, and automate with Xcode Cloud](https://www.youtube.com/watch?v=sbdA41c2o88) — iOS CI Newsletter · Issue 89 — Video · Topics: Apple Platform Ecosystem · Xcode
  **Published:** `2026-06-17T00:00:00.000Z`
  **NeKI brief:** Records WWDC26: Build, deliver, and automate with Xcode Cloud as a visual walkthrough relevant to Apple Platform Ecosystem and Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Release 4.0.0 · AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill/releases/tag/4.0.0) — SwiftLee Weekly · Issue 328 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2026-06-16T14:06:32.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Release 4.0.0 · AvdLee/SwiftUI-Agent-Skill. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [add 30+ features to Xcode's Device Hub](https://www.rocketsim.app/docs/features/capturing/device-hub-support) — SwiftLee Weekly · Issue 328 — Article · Topics: Apple Platform Ecosystem · Xcode
  **Published:** `2026-06-16T14:06:32.000Z`
  **NeKI brief:** Documents add 30+ features to Xcode's Device Hub, focusing on an iOS Simulator workflow and the concrete debugging or testing decisions it enables for Apple-platform development.
- [Using Xcode 27's Agent Skills in Claude, Codex, and Cursor](https://www.avanderlee.com/ai-development/using-xcode-27s-agent-skills-in-claude-codex-and-cursor?ref=ioscodereview.com) — iOS Code Review · Issue 80 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2026-06-15T17:08:20.000Z`
  **NeKI brief:** Demonstrates exporting Xcode 27 agent skills for Claude, Codex, and Cursor, then invoking the same reusable guidance across tools. It addresses portability and setup trade-offs when teams want consistent AI-assisted Swift development workflows.
- [Foundation Models can now swap providers](https://www.techtimes.com/articles/318039/20260609/wwdc-2026-developer-tools-foundation-models-now-swaps-ai-providers-without-code-changes.htm?ref=ioscodereview.com) — iOS Code Review · Issue 80 — Article · Topics: AI Development · Foundation & Data Formats · Xcode
  **Published:** `2026-06-15T17:08:20.000Z`
  **NeKI brief:** Examines Foundation Models can now swap providers in the context of AI Development and Foundation & Data Formats. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Evaluations framework](https://app.daily.dev/posts/wwdc26-meet-the-evaluations-framework-apple-e7e4p4zb5?ref=ioscodereview.com) — iOS Code Review · Issue 80 — Article · Topics: AI Development · Apple Platform Ecosystem · Xcode
  **Published:** `2026-06-15T17:08:20.000Z`
  **NeKI brief:** Examines Evaluations framework in the context of AI Development and Apple Platform Ecosystem. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [EnableMacosAI](https://github.com/SkyBlue997/enableMacosAI) — Fatbobman’s Swift Weekly · Issue 140 — Source repository · Topics: AI Development · Developer Tools · macOS & AppKit
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** EnableMacosAI documents a workaround for making Apple Intelligence features available in unsupported macOS environments. Treat it as experimental configuration research, not a supported deployment approach or substitute for official eligibility requirements.
- [How to Use OpenCode in Xcode 27](https://redalemeden.com/derived-data/2026/how-to-use-any-harness-with-xcode-27) — iOS Dev Weekly · Issue 754 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `12th June 2026`
  **NeKI brief:** Presents how to use opencode in xcode 27 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Xcode Device Hub and the Future of RocketSim](https://www.rocketsim.app/blog/fixing-devicehub-xcode-simulator) — SwiftLee Weekly · Issue 327 — Article · Topics: Xcode
  **Published:** `2026-06-09T21:59:45.000Z`
  **NeKI brief:** Documents Xcode Device Hub and the Future of RocketSim, focusing on an iOS Simulator workflow and the concrete debugging or testing decisions it enables for Apple-platform development.
- [Enter Sandman Mode: Three Months Inside Xcode 26.3’s Agentic Coding](https://medium.com/@wesleymatlock/enter-sandman-mode-three-months-inside-xcode-26-3s-agentic-coding-cbe67ce46df9) — Those Who Swift · Issue 269 — Article · Topics: AI Development · Concurrency · Xcode
  **Published:** `2026-06-04`
  **NeKI brief:** Examines Enter Sandman Mode: Three Months Inside Xcode 26.3’s Agentic Coding, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Apple’s Hidden AI: Unlock Foundation Models on Your Mac with Apfel](https://www.youtube.com/watch?v=KlCqHP32c8M) — Those Who Swift · Issue 269 — Video · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **Published:** `2026-06-04`
  **NeKI brief:** Reviews Apple’s Hidden AI: Unlock Foundation Models on Your Mac with Apfel. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Task Names in Swift Concurrency](https://artemnovichkov.com/blog/task-names-in-swift-concurrency) — SwiftLee Weekly · Issue 326 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-02T14:07:19.000Z`
  **NeKI brief:** Artem explains Swift Concurrency task names, showing how to label Task, Task.detached, task groups, and SwiftUI .task calls so they’re easier to identify in LLDB, Instruments, and logs.
- [Using Xcode Instruments to optimize Swift Concurrency CodeExplore how Xcode Instruments can help you analyze, debug, and optimize your code for better app performance.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/concurrency/using-xcode-instruments-to-optimize-swift-concurrency-code?ref=ioscodereview.com) — iOS Code Review · Issue 79 — Article · Topics: Concurrency · Performance · Swift
  **Published:** `2026-06-01T16:27:14.000Z`
  **NeKI brief:** Uses Instruments’ concurrency and time-based views to correlate task execution with latency, then validates a change with a second recording. The workflow is a practical guard against optimizing async code from source inspection alone.
- [Xcsift](https://github.com/ldomaradzki/xcsift) — Fatbobman’s Swift Weekly · Issue 138 — Source repository · Topics: AI Development · Developer Tools · Testing
  **Published:** `2026-06-01T12:04:47.860Z`
  **NeKI brief:** xcsift condenses xcodebuild output so coding agents receive actionable build and test diagnostics instead of full verbose logs. Use it when agent context windows are consumed by compiler noise rather than failures requiring repair.
- [Using Xcode Instruments to optimize Swift Concurrency Code](https://www.youtube.com/watch?v=hDFOy-ynJ6I) — SwiftLee Weekly · Issue 325 — Video · Topics: Concurrency · Performance · Xcode
  **Published:** `2026-05-26T14:06:24.000Z`
  **NeKI brief:** Profiles inefficient AI-generated Swift concurrency code with Instruments' Tasks, Actors, Hangs, and Time Profiler instruments, then improves it using isolation choices, task groups, @concurrent, and a clearer understanding of suspension points.
- [Xcode should be decoupled from Swift versions](https://macguru.dev/xcode-should-be-decoupled-from-swift-versions) — SwiftLee Weekly · Issue 325 — Article · Topics: Apple Platform Ecosystem · Swift · Xcode
  **Published:** `2026-05-26T14:06:24.000Z`
  **NeKI brief:** Argues that Xcode and Swift version coupling creates avoidable upgrade friction. Use it as a language-toolchain compatibility perspective when planning CI matrices, migration sequencing, and package version constraints.
- [Using Xcode MCP With Claude Code](https://danielsaidi.com/blog/2026/04/30/using-xcode-mcp-with-claude-code) — Those Who Swift · Issue 267 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-05-21`
  **NeKI brief:** Describes connecting Claude Code to Xcode through Model Context Protocol. Follow it when evaluating agent-assisted build and debugging workflows, paying attention to permissions, simulator boundaries, generated changes, and human review checkpoints.
- [VibeChard](https://github.com/Maples7/VibeChard) — Fatbobman’s Swift Weekly · Issue 136 — Source repository · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2026-05-18T12:01:58.375Z`
  **NeKI brief:** VibeChard addresses parallel Xcode-agent builds colliding in DerivedData, module caches, SwiftPM caches, and Simulator state. Use it when concurrent automation needs isolated build environments rather than simply increasing worker count.
- [☁️ How to extend Xcode Cloud Workflows with shell scripts](https://cuteios.dev/2026/05/10/shell-scripts) — iOS CI Newsletter · Issue 88 — Article · Topics: Developer Tools · Xcode
  **Published:** `2026-05-18T00:00:00.000Z`
  **NeKI brief:** Walks through how to extend Xcode Cloud Workflows with shell scripts, with practical context for Developer Tools and Xcode. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [How Xcode 26's Compilation Cache Actually Works](https://watch.getcontrast.io/register/bitrise-how-to-speed-up-ios-builds-with-xcode-26-compilation-caching) — iOS Dev Tools · iOS Dev Tools: SwiftSafeUI, Northstar, Ezscreenshots — Article · Topics: Xcode
  **Published:** `2026-05-14T16:15:24.123Z`
  **NeKI brief:** This Bitrise session registration page covers techniques for improving iOS build speed with Xcode 26 compilation caching. Use it to discover CI optimization guidance, then validate recommendations against the project’s toolchain and measured build traces.
- [AI-Powered Xcode Simulator Automation (token-efficient)](https://www.youtube.com/watch?v=mD6vpokRpsU) — SwiftLee Weekly · Issue 323 — Video · Topics: AI Development · Testing · Xcode
  **Published:** `2026-05-12T14:05:49.000Z`
  **NeKI brief:** Demonstrates RocketSim's command-line and agent skill controlling an iOS Simulator through a compact accessibility-tree representation. Useful for evaluating repeatable agent-driven navigation, inspection, and simulator automation against conventional screenshot-heavy workflows.
- [iOS 26 SDK Migration Guide: What Every App Needs To Update](https://idiotswithios.com/ios-26-sdk-migration-guide-what-every-app-needs-to-update) — Those Who Swift · Issue 264 — Article · Topics: Liquid Glass · Security & Privacy · Testing
  **Published:** `2026-04-29`
  **NeKI brief:** Highlights migration areas when adopting the iOS 26 SDK, including project settings and UI changes. Use it as a checklist for an upgrade pass, then verify each required change against current Xcode release notes and API documentation.
- [Making breakpoints work with single-line code blocks](https://peterringset.dev/articles/column-breakpoints) — SwiftLee Weekly · Issue 321 — Article · Topics: Xcode
  **Published:** `2026-04-28T14:07:22.000Z`
  **NeKI brief:** Presents Making breakpoints work with single-line code blocks, with practical context for Apple-platform developers evaluating the technique, workflow, or engineering decision described on the page.
- [RocketSim's CLI is already live](https://www.rocketsim.app/docs/features/agentic-development/rocketsim-cli) — SwiftLee Weekly · Issue 320 — Article · Topics: AI Development · Xcode
  **Published:** `2026-04-21T14:11:27.000Z`
  **NeKI brief:** Explains CLI, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Package Traits in Xcode](https://www.massicotte.org/blog/package-traits-in-xcode) — iOS Dev Weekly · Issue 748 — Article · Topics: Xcode
  **Published:** `17th April 2026`
  **NeKI brief:** Introduces Swift package traits in Xcode and shows how conditional package features can avoid maintaining multiple package variants.
- [A ridiculously-lightweight push notification service](https://codakuma.com/pushy) — iOS Dev Weekly · Issue 748 — Article · Topics: App Services & Extensions · Xcode
  **Published:** `17th April 2026`
  **NeKI brief:** Examines How I made my own tiny push notification service. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Room Service](https://roomservices.pro/) — iOS Dev Tools · iOS Dev Tools: SwiftZilla, Room Service, Pica — Article · Topics: Security & Privacy · Xcode
  **Published:** `2026-04-16T16:01:26.478Z`
  **NeKI brief:** Room Service groups Xcode build data, archives, simulators, package caches, Docker state, generated folders, and login items before cleanup. Privacy mode, PIN lock, and review-first actions make it a reference for safer developer-machine housekeeping.
- [Swift](https://www.swift.org/blog/expanding-swift-ide-support?ref=ioscodereview.com) — iOS Code Review · Issue 77 — Article · Topics: AI Development · Graphics, Media & Games · Swift
  **Published:** `2026-04-15T16:20:56.000Z`
  **NeKI brief:** Examines Swift in the context of AI Development and Graphics, Media & Games. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [@samwize](https://samwize.com/2026/03/30/xcode-simulator-paste-broken-workaround?ref=ioscodereview.com) — iOS Code Review · Issue 77 — Article · Topics: AI Development · Cross-Platform & Web · Xcode
  **Published:** `2026-04-15T16:20:56.000Z`
  **NeKI brief:** Examines @samwize in the context of AI Development and Cross-Platform & Web. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Network Requests Optimization using Xcode’s Simulator & Agents](https://www.youtube.com/watch?v=Y5bd6FHA3K4) — SwiftLee Weekly · Issue 319 — Video · Topics: Xcode
  **Published:** `2026-04-14T14:07:31.000Z`
  **NeKI brief:** Uses RocketSim's background network capture to inspect JSON, headers, timing metrics, and request behavior, then exports evidence to an AI agent for identifying overfetching and bottlenecks. Useful for measurement-driven network optimization.
- [Give your AI agent eyes and hands on iOS](https://flowdeck.studio/swiftlee?code=SWIFTLEE25) — SwiftLee Weekly · Issue 319 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-04-14T14:07:31.000Z`
  **NeKI brief:** Presents Give your AI agent eyes and hands on iOS, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [read here](https://www.rocketsim.app/blog/15-voiceover-navigator-pro-xcode-simulator-recordings) — SwiftLee Weekly · Issue 319 — Article · Topics: Accessibility · Combine & Reactive Programming · Xcode
  **Published:** `2026-04-14T14:07:31.000Z`
  **NeKI brief:** Documents read here, focusing on an iOS Simulator workflow and the concrete debugging or testing decisions it enables for Apple-platform development.
- [Xcode 26.4 Simulator Paste Is Broken: Here’s the Workaround](https://samwize.com/2026/03/30/xcode-simulator-paste-broken-workaround) — iOS Dev Weekly · Issue 747 — Article · Topics: Xcode
  **Published:** `10th April 2026`
  **NeKI brief:** Examines @samwize in the context of AI Development and Cross-Platform & Web. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [little Mac app designed to keep your clipboard in sync](https://samwize.com/2026/04/04/i-vibe-coded-a-mac-app-to-fix-xcode-simulator-paste) — iOS Dev Weekly · Issue 747 — Article · Topics: Xcode
  **Published:** `10th April 2026`
  **NeKI brief:** Discusses little Mac app designed to keep your clipboard in sync, connecting the concrete app-design or engineering decision to practical considerations for Apple-platform developers.
- [CodeCleaner](https://code-cleaner.com/) — iOS Dev Tools · iOS Dev Tools: Audio-mcp, Remodex, Pippin — Article · Topics: Xcode
  **Published:** `2026-04-09T17:01:21.324Z`
  **NeKI brief:** CodeCleaner presents a tool for detecting and removing unwanted code or project clutter. Follow it for a concrete maintenance workflow, while checking its supported languages and cleanup rules before relying on it in production.
- [xcodebuild.nvim](https://github.com/wojciech-kulik/xcodebuild.nvim) — iOS Dev Tools · iOS Dev Tools: Superset, xcodebuild.nvim, Mole — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `2026-04-02T18:33:52.413Z`
  **NeKI brief:** xcodebuild.nvim integrates Xcode build actions into Neovim. Follow its source for concrete command, output, and project-discovery behavior, while verifying the required Neovim, Xcode, and environment configuration.
- [Top 10 Developer Tools Apple Introduced At WWDC25](https://fline.dev/blog/top-10-developer-tools-apple-introduced-at-wwdc25) — Those Who Swift · Issue 260 — Article · Topics: AI Development · Apple Platform Ecosystem · Foundation & Data Formats
  **Published:** `2026-04-01`
  **NeKI brief:** Examines Top 10 Developer Tools Apple Introduced At WWDC25, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Returned For RevisionSE-0479Method and Initializer Key Paths](https://github.com/apple/swift-evolution/blob/main/proposals/0479-method-and-initializer-keypaths.md) — SwiftLee Weekly · Issue 317 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-03-31T14:07:14.000Z`
  **NeKI brief:** Records Returned For RevisionSE-0479Method and Initializer Key Paths, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Returned For RevisionSE-0490Environment Constrained Shared Libraries](https://github.com/apple/swift-evolution/blob/main/proposals/0490-environment-constrained-shared-libraries.md) — SwiftLee Weekly · Issue 317 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-03-31T14:07:14.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Returned For RevisionSE-0490Environment Constrained Shared Libraries. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [ImplementedSE-0502Exclude private initialized properties from memberwise initializer](https://github.com/apple/swift-evolution/blob/main/proposals/0502-exclude-private-from-memberwise-init.md) — SwiftLee Weekly · Issue 317 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-03-31T14:07:14.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0502Exclude private initialized properties from memberwise initializer. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [ImplementedSE-0507Borrow and Mutate Accessors](https://github.com/apple/swift-evolution/blob/main/proposals/0507-borrow-accessors.md) — SwiftLee Weekly · Issue 317 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-03-31T14:07:14.000Z`
  **NeKI brief:** Records ImplementedSE-0507Borrow and Mutate Accessors, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Active ReviewSE-0523Hashable conformance for `UnownedTaskExecutor`](https://github.com/apple/swift-evolution/blob/main/proposals/0523-hashable-unownedtask-executor.md) — SwiftLee Weekly · Issue 317 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-03-31T14:07:14.000Z`
  **NeKI brief:** Records AcceptedSE-0523Hashable conformance for `UnownedTaskExecutor`, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [How To Fix Xcode Source Editor Extensions That Don’t Appear In The Editor Menu](https://adincebic.com/2026/03/15/how-to-fix-xcode-source.html) — Those Who Swift · Issue 258 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `2026-03-18`
  **NeKI brief:** Diagnoses Xcode source editor extensions that do not appear in the editor menu. Useful for checking extension targets, host integration, and activation assumptions systematically before treating a missing command as an editor or signing mystery.
- [Xcode 26 Compilation Cache](https://livsycode.com/best-practices/xcode-26-compilation-cache) — SwiftLee Weekly · Issue 315 — Article · Topics: Xcode
  **Published:** `2026-03-17T15:01:49.000Z`
  **NeKI brief:** Artem takes a look at the new Compilation Cache in Xcode 26, how it works, when it makes a real difference, and what to keep in mind before expecting it to solve all your build time problems.
- [Default Actor Isolation in Swift 6.2Use Default Actor Isolation in Swift 6.2 to run code on the @MainActor by default and smoothen your migration.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/concurrency/default-actor-isolation-in-swift-6-2?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Concurrency · Swift
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Shows how Swift 6.2 default actor isolation changes unannotated code and how to opt into it during migration. The examples clarify the convenience gained and the explicit Sendable or nonisolated work still required.
- [Should you opt-in to Swift 6.2’s Main Actor isolation? – Donny WalsSwift 6.2 comes with some interesting Concurrency improvements. One of the most notable changes is that there’s now a compiler flag that will, by default, isolate all your (implicitly nonisolated)…Donny Walsdonnywals](https://www.donnywals.com/should-you-opt-in-to-swift-6-2s-main-actor-isolation?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Weighs opting into Swift 6.2 default MainActor isolation, including migration benefits and accidental UI-executor work. Useful for choosing a project-wide concurrency baseline deliberately.
- [Swift At Scale: Building The TelemetryDeck Analytics Service](https://www.swift.org/blog/building-privacy-first-analytics-with-swift) — Those Who Swift · Issue 257 — Article · Topics: Foundation & Data Formats · Security & Privacy · Swift
  **Published:** `2026-03-11`
  **NeKI brief:** Describes building a privacy-first analytics service in Swift and the engineering choices behind it. Follow it when evaluating telemetry architecture, data minimization, and server-side Swift trade-offs without treating the service design as an app recipe.
- [Get Rid Of Your SwiftGen Dependency](https://appleboy.tech/articles/get-rid-of-your-swiftgen-dependency) — Those Who Swift · Issue 257 — Article · Topics: Localization · Swift · Xcode
  **Published:** `2026-03-11`
  **NeKI brief:** Examines Get Rid Of Your SwiftGen Dependency, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [CLAUDE.md for iOS Developers](https://www.youtube.com/watch?v=0UaqjKb3QHM&t=108s) — Those Who Swift · Issue 257 — Video · Topics: AI Development · Architecture · Graphics, Media & Games
  **Published:** `2026-03-11`
  **NeKI brief:** Builds a project-root CLAUDE.md for Swift, SwiftUI, and Xcode agents, covering architecture, build, test, and style instructions plus nested or shared configurations. Useful for comparing repository guidance loaded automatically by coding agents.
- [Notepad.exe — Your First Stop for Swift Experiments](https://l.fatbobman.com/sb-notepad) — Fatbobman’s Swift Weekly · Issue 126 — Article · Topics: Personal Essays · Swift · Xcode
  **Published:** `2026-03-09T12:02:58.691Z`
  **NeKI brief:** Presents Notepad.exe as a Mac code editor that runs Swift, Python, JavaScript, and Go files, with an on-device agent and Linux testing. Follow it when assessing lightweight cross-language development environments.
- [AcceptedSE-0509Software Bill of Materials (SBOM) Generation for Swift Package Manager](https://github.com/apple/swift-evolution/blob/main/proposals/0509-swift-sboms-via-swiftpm.md) — SwiftLee Weekly · Issue 313 — Source repository · Topics: App Distribution & Store Operations · Swift · Swift Package Manager
  **Published:** `2026-03-03T15:11:29.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0509Software Bill of Materials (SBOM) Generation for Swift Package Manager. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0515Allow `reduce` to produce noncopyable results](https://github.com/apple/swift-evolution/blob/main/proposals/0515-noncopyable-reduce.md) — SwiftLee Weekly · Issue 313 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **Published:** `2026-03-03T15:11:29.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0515Allow `reduce` to produce noncopyable results. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0516Borrowing Sequence](https://github.com/apple/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md) — SwiftLee Weekly · Issue 313 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **Published:** `2026-03-03T15:11:29.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Active ReviewSE-0516`Iterable`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [release announcement](https://forums.swift.org/t/grdb-v7-10-0-android-linux-windows-and-sqlcipher-swiftpm/84754) — Fatbobman’s Swift Weekly · Issue 124 — Article · Topics: Cross-Platform & Web · Product Design · Swift
  **Published:** `2026-02-23T12:03:12.462Z`
  **NeKI brief:** GRDB 7.10's release discussion covers Android, Linux, Windows, and SQLCipher packaging, including current SwiftPM trait limitations. Use it when planning cross-platform SQLite support and checking which dependencies Xcode still downloads unnecessarily.
- [Eraser](https://apps.apple.com/us/app/eraser-cleaner-for-xcode/id6758531046?mt=12) — iOS Dev Tools · iOS Dev Tools: FRTMProxy, LLM Checker, PicoClaw — Article · Topics: Xcode
  **Published:** `2026-02-19T20:00:59.741Z`
  **NeKI brief:** Eraser identifies and removes Xcode disk consumers such as Derived Data and build archives from a menu-bar interface. It is a concrete lead for safer visibility and cleanup of local build artifacts.
- [AcceptedSE-0504Task Cancellation Shields](https://github.com/apple/swift-evolution/blob/main/proposals/0504-task-cancellation-shields.md) — SwiftLee Weekly · Issue 311 — Source repository · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-02-17T15:07:33.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0504Task Cancellation Shields. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Returned For RevisionSE-0505Delayed Enqueuing for Executors](https://github.com/apple/swift-evolution/blob/main/proposals/0505-delayed-enqueuing.md) — SwiftLee Weekly · Issue 311 — Source repository · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-02-17T15:07:33.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for Returned For RevisionSE-0505Delayed Enqueuing for Executors. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [AcceptedSE-0506Advanced Observation Tracking](https://github.com/apple/swift-evolution/blob/main/proposals/0506-advanced-observation-tracking.md) — SwiftLee Weekly · Issue 311 — Source repository · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-02-17T15:07:33.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0506Advanced Observation Tracking. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [AcceptedSE-0508Array expression trailing closures](https://github.com/apple/swift-evolution/blob/main/proposals/0508-array-expression-trailing-closures.md) — SwiftLee Weekly · Issue 311 — Source repository · Topics: AI Development · Developer Tools · Swift
  **Published:** `2026-02-17T15:07:33.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0508Array expression trailing closures. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Measure App Launch Time in iOS](https://swiftdevjournal.com/posts/measure-app-launch-time) — Those Who Swift · Issue 253 — Article · Topics: Performance · Swift · Xcode
  **Published:** `2026-02-12`
  **NeKI brief:** Explains ways to measure iOS app launch time and interpret the resulting timings. Follow it when establishing a baseline, separating cold and warm launches, and connecting signposts or metrics to user-visible startup work.
- [Agentic Coding in Xcode 26.3 with Claude Code and Codex](https://www.swiftjectivec.com/agentic-coding-codex-claude-code-in-xcode) — Those Who Swift · Issue 253 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2026-02-12`
  **NeKI brief:** Examines Agentic Coding in Xcode 26.3 with Claude Code and Codex, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Exploring AI Driven Coding: Using Xcode 26.3 MCP Tools in Cursor, Claude Code and Codex](https://rudrank.com/exploring-xcode-using-mcp-tools-cursor-external-clients) — SwiftLee Weekly · Issue 310 — Article · Topics: AI Development · Xcode
  **Published:** `2026-02-10T15:14:11.000Z`
  **NeKI brief:** Describes Exploring AI Driven Coding: Using Xcode 26.3 MCP Tools in Cursor, Claude Code and Codex, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [An Xcode Agent Prompt: What It Signals for Combine and RxSwift](https://livsycode.com/blog/an-xcode-agent-prompt-what-it-signals-for-combine-and-rxswift) — SwiftLee Weekly · Issue 310 — Article · Topics: Combine & Reactive Programming · Swift · Xcode
  **Published:** `2026-02-10T15:14:11.000Z`
  **NeKI brief:** Presents An Xcode Agent Prompt: What It Signals for Combine and RxSwift, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Active ReviewSE-0510Introduce `Dictionary.mapValuesWithKeys`](https://github.com/apple/swift-evolution/blob/main/proposals/0510-dictionary-mapvalues-with-keys.md) — SwiftLee Weekly · Issue 310 — Source repository · Topics: Combine & Reactive Programming · Developer Tools · Swift
  **Published:** `2026-02-10T15:14:11.000Z`
  **NeKI brief:** Records Active ReviewSE-0510Introduce `Dictionary.mapValuesWithKeys`, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Active ReviewSE-0511SwiftPM Add Target Plugin Command](https://github.com/apple/swift-evolution/blob/main/proposals/0511-swiftpm-add-target-plugin.md) — SwiftLee Weekly · Issue 310 — Source repository · Topics: Combine & Reactive Programming · Developer Tools · Swift
  **Published:** `2026-02-10T15:14:11.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0511SwiftPM Add Target Plugin Command. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Claude XcodePreviews](https://github.com/Iron-Ham/Claude-XcodePreviews) — iOS Dev Tools · iOS Dev Tools: AboutKit, HelpKit, Claude XcodePreviews — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-02-05T21:03:29.009Z`
  **NeKI brief:** Describes Claude XcodePreviews, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [SwiftFindRefs](https://github.com/michaelversus/SwiftFindRefs) — iOS Dev Tools · iOS Dev Tools: MachScope, SwiftFindRefs, HealthKit Data Generator — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2026-01-22T20:01:38.499Z`
  **NeKI brief:** SwiftFindRefs searches Swift source for references to symbols. Follow its source for concrete indexing and navigation behavior, while verifying parser/compiler-version support and performance on large workspaces.
- [Xcode File Templates for iOS Development](https://www.sagarunagar.com/blog/xcode-file-templates-ios-development) — Those Who Swift · Issue 249 — Article · Topics: Xcode
  **Published:** `2026-01-14`
  **NeKI brief:** Reviews Xcode File Templates for iOS Development. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Approachable Concurrency](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md) — Those Who Swift · Issue 247 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2026-01-01`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for the vision document. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Asset Catalog Viewer](https://github.com/artemnovichkov/asset-catalog-viewer) — iOS Dev Tools · iOS Dev Tools: Swift Commit Generator, CommonSwiftUI, Asset Catalog Viewer — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Xcode
  **Published:** `2025-12-31T16:45:21.414Z`
  **NeKI brief:** Asset Catalog Viewer inspects Xcode asset catalogs and their contained resources. Follow its source for concrete catalog parsing and preview behavior, useful when auditing image, color, and app-icon assets outside Xcode.
- [How I use Codex GPT 5.2 with Xcode (My complete workflow)](https://www.youtube.com/watch?v=o4iKnSYlhBQ) — SwiftLee Weekly · Issue 303 — Video · Topics: AI Development · Personal Essays · Xcode
  **Published:** `2025-12-23T15:06:56.000Z`
  **NeKI brief:** Shows a Codex-and-Xcode workflow built around Makefile commands, xcbeautify, simulator-control tools, accessibility inspection, and Instruments. Useful for understanding how an agent can build, observe, interact with, and profile an iOS app.
- [Building iOS and Mac apps in Zed: SwiftUI Previews](https://luxmentis.org/blog/swiftui-previews-in-zed) — iOS Dev Weekly · Issue 737 — Article · Topics: Product Design · Swift · SwiftUI
  **Published:** `19th December 2025`
  **NeKI brief:** Presents building ios and mac apps in zed: swiftui previews for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SwiftUI: Supporting Apple Pay](https://medium.com/@itsuki.enjoy/swiftui-supporting-apple-pay-bbd61fc08d5c) — Those Who Swift · Issue 244 — Article · Topics: Security & Privacy · Swift · SwiftUI
  **Published:** `2025-12-11`
  **NeKI brief:** Examines SwiftUI: Supporting Apple Pay, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Teaching AI to Read Xcode Builds](https://tuist.dev/blog/2025/11/27/teaching-ai-to-read-xcode-builds) — Those Who Swift · Issue 243 — Article · Topics: AI Development · Dependency Injection · Xcode
  **Published:** `2025-12-10`
  **NeKI brief:** Presents Teaching AI to Read Xcode Builds, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [The 7 changes I do for every new Xcode project](https://youtu.be/-D_OrL6wALM?si=orRBojhwAbofQore) — SwiftLee Weekly · Issue 300 — Video · Topics: Xcode
  **Published:** `2025-12-02T15:13:04.000Z`
  **NeKI brief:** Reviews seven Xcode project settings and structural choices, including approachable concurrency, upcoming Swift features, strict concurrency, build settings, App Groups, folder organization, and package boundaries. Useful when modernizing a project's baseline configuration.
- [How to access SFSymbols directly in Xcode](https://ohmyswift.com/blog/2025/11/30/how-to-access-sfsymbols-directly-in-xcode) — SwiftLee Weekly · Issue 300 — Article · Topics: Swift · Xcode
  **Published:** `2025-12-02T15:13:04.000Z`
  **NeKI brief:** Explains How to access SFSymbols directly in Xcode, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Sourcekit-bazel-bsp](https://github.com/spotify/sourcekit-bazel-bsp) — iOS Dev Tools · iOS Dev Tools: RequestSpec, SwiftUI Popover, Sourcekit-bazel-bsp — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **Published:** `2025-11-27T20:00:44.130Z`
  **NeKI brief:** Sourcekit-bazel-bsp connects Bazel-based builds with SourceKit and the Build Server Protocol. Follow its repository for concrete editor, indexing, and build integration, while verifying toolchain-version compatibility.
- [Build Server Protocol](https://build-server-protocol.github.io/) — iOS Dev Tools · iOS Dev Tools: RequestSpec, SwiftUI Popover, Sourcekit-bazel-bsp — Article · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **Published:** `2025-11-27T20:00:44.130Z`
  **NeKI brief:** Build Server Protocol documents a protocol for communication between editors or IDEs and build servers. Follow it for a concrete integration boundary when designing language-tooling and build-system interoperability.
- [sourcekit-lsp](https://github.com/swiftlang/sourcekit-lsp) — iOS Dev Tools · iOS Dev Tools: RequestSpec, SwiftUI Popover, Sourcekit-bazel-bsp — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **Published:** `2025-11-27T20:00:44.130Z`
  **NeKI brief:** sourcekit-lsp provides language-server functionality for Swift and related source tooling. Follow its source for concrete indexing, diagnostics, completion, and editor-integration behavior, while checking current toolchain compatibility.
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol) — iOS Dev Tools · iOS Dev Tools: RequestSpec, SwiftUI Popover, Sourcekit-bazel-bsp — Article · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **Published:** `2025-11-27T20:00:44.130Z`
  **NeKI brief:** Defines the Language Server Protocol boundary between editors and language servers, covering features such as completion, go-to-definition, references, and hover documentation. Useful when evaluating editor tooling integrations and language-specific service architecture.
- [lldb-dap](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.lldb-dap) — iOS Dev Tools · iOS Dev Tools: RequestSpec, SwiftUI Popover, Sourcekit-bazel-bsp — Article · Topics: Developer Tools · Swift · Systems Programming
  **Published:** `2025-11-27T20:00:44.130Z`
  **NeKI brief:** The lldb-dap extension integrates LLDB’s Debug Adapter Protocol with Visual Studio Code. Follow it for concrete debugger and editor integration, while checking compiler, extension, and platform setup requirements.
- [Mark Szymczyk](https://mastodon.world/@swiftdevjournal) — Fatbobman’s Swift Weekly · Issue 110 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-11-10T12:03:38.111Z`
  **NeKI brief:** Mark shows how to use instrument to profile your app, spot views with high update frequency and investigate the roots of unnecessary re-renders.
- [ChatGPT in Xcode 26: There’s a Hidden Prompt!](https://youtu.be/e75mdQL-I8o) — Those Who Swift · Issue 239 — Video · Topics: Xcode
  **Published:** `2025-11-05`
  **NeKI brief:** Demonstrates ChatGPT integration in Xcode 26. Useful for examining AI-assisted editor workflows while keeping generated changes subject to repository review and platform verification.
- [Building iOS Apps Without Xcode, Using Cursor, Claude Code](https://www.youtube.com/watch?v=V7TNvf3fWTw) — Those Who Swift · Issue 238 — Video · Topics: AI Development · Xcode
  **Published:** `2025-10-29`
  **NeKI brief:** Reviews Building iOS Apps Without Xcode, Using Cursor, Claude Code. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Build performance analysis for speeding up Xcode builds](https://youtu.be/9L1p0McuThM) — SwiftLee Weekly · Issue 295 — Video · Topics: Graphics, Media & Games · Performance · Xcode
  **Published:** `2025-10-28T15:02:32.000Z`
  **NeKI brief:** Shows how to investigate Xcode build performance using the Build Navigator, timing summaries, compiler flags, script phases, and clean-versus-incremental comparisons. It also covers slow SwiftUI expressions and tracking improvements across a team.
- [Hot Reloading SwiftUI Apps](https://l.fatbobman.com/w0107-01) — Fatbobman’s Swift Weekly · Issue 107 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2025-10-20T12:02:20.057Z`
  **NeKI brief:** Demonstrates hot reloading of a running SwiftUI app without relying on Xcode previews. Follow it when shortening UI iteration cycles and evaluating the build, injection, and runtime trade-offs of live code replacement.
- [Now you can test Xcode apps and Swift packages in Zed](https://luxmentis.org/blog/test-xcode-apps-in-zed) — iOS Dev Weekly · Issue 731 — Article · Topics: Swift · Testing · Xcode
  **Published:** `17th October 2025`
  **NeKI brief:** Presents now you can test xcode apps and swift packages in zed for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Foundation Models profiling with Xcode Instruments](https://artemnovichkov.com/blog/foundation-models-profiling-with-xcode-instruments) — iOS Dev Weekly · Issue 731 — Article · Topics: Foundation & Data Formats · Performance · Xcode
  **Published:** `17th October 2025`
  **NeKI brief:** Artem shows how to profile and optimize Foundation Models performance using Xcode Instruments, tracking response time, token usage and tool calls to help developers improve performance on real devices.
- [🚨 CircleCI Xcode version deprecations](https://circleci.com/changelog/deprecation-of-eol-xcode-versions) — iOS CI Newsletter · Issue 78 — Article · Topics: Xcode
  **Published:** `2025-10-13T00:00:00.000Z`
  **NeKI brief:** Examines CircleCI Xcode version deprecations in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Foundation Models Profiling with Xcode Instruments](https://l.fatbobman.com/w0105-05) — Fatbobman’s Swift Weekly · Issue 105 — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **Published:** `2025-10-06T12:03:37.161Z`
  **NeKI brief:** Shows how to profile and optimize Foundation Models performance with Xcode Instruments. Follow it when measuring model latency, resource use, and bottlenecks instead of tuning an on-device AI feature from subjective responsiveness alone.
- [TranscriptDebugMenu](https://github.com/artemnovichkov/TranscriptDebugMenu) — Fatbobman’s Swift Weekly · Issue 105 — Source repository · Topics: AI Development · Foundation & Data Formats · Performance
  **Published:** `2025-10-06T12:03:37.161Z`
  **NeKI brief:** TranscriptDebugMenu is a debug surface for inspecting Foundation Models conversations and related app state. Use it alongside Xcode Instruments when testing session prewarming, tool calls, and model-output performance in development builds.
- [🔨 How to reduce your build times with Xcode’s compilation caching](https://bitrise.io/blog/post/accelerate-ios-builds-with-xcode-26-compilation-caching-on-bitrise) — iOS CI Newsletter · Issue 77 — Article · Topics: Xcode
  **Published:** `2025-10-06T00:00:00.000Z`
  **NeKI brief:** Walks through how to reduce your build times with Xcode’s compilation caching, with practical context for Xcode. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [What is Approachable Concurrency in Xcode 26?](https://www.youtube.com/watch?v=-YPXrXD6sqE) — Those Who Swift · Issue 234 — Video · Topics: Concurrency · Swift · Xcode
  **Published:** `2025-10-01`
  **NeKI brief:** Reviews What is Approachable Concurrency in Xcode 26?. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Integrating Firebase into Tuist Project](https://l.fatbobman.com/w0104-03) — Fatbobman’s Swift Weekly · Issue 104 — Article · Topics: Developer Career & Practice · Xcode
  **Published:** `2025-09-29T12:00:38.726Z`
  **NeKI brief:** Describes integrating Firebase into a Tuist-managed iOS project. Follow it when reviewing package and project-generation boundaries, especially for services such as Crashlytics that require consistent build-phase configuration.
- [ProjectNavigator - SwiftUI File Navigation Component](https://l.fatbobman.com/w0104-08) — Fatbobman’s Swift Weekly · Issue 104 — Article · Topics: Architecture · Swift · SwiftUI
  **Published:** `2025-09-29T12:00:38.726Z`
  **NeKI brief:** Provides a SwiftUI project-navigation view for macOS and iOS. Follow it when evaluating reusable navigation components and the trade-offs of introducing a custom hierarchy browser instead of relying solely on platform containers.
- [Localization Troubles With Swift PM](https://www.scottberrevoets.com/2025/09/19/localization-troubles-with-swift-pm) — Those Who Swift · Issue 233 — Article · Topics: Localization · Swift · Swift Package Manager
  **Published:** `2025-09-24`
  **NeKI brief:** Examines Localization Troubles With Swift PM, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [I forced myself to spend a week in Instagram instead of Xcode](https://substack.com/home/post/p-173290358) — iOS Dev Weekly · Issue 727 — Article · Topics: Testing · Xcode
  **Published:** `19th September 2025`
  **NeKI brief:** Presents i forced myself to spend a week in instagram instead of xcode for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Xcode Migrations: From Stone Age to AI Mastery](https://medium.com/qonto-way/xcode-migrations-from-stone-age-to-ai-mastery-d2590657e809) — SwiftLee Weekly · Issue 287 — Article · Topics: AI Development · Xcode
  **Published:** `2025-09-02T14:17:18.000Z`
  **NeKI brief:** Explains Xcode Migrations: From Stone Age to AI Mastery, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Claude Code](https://www.anthropic.com/claude-code) — iOS Dev Weekly · Issue 724 — Article · Topics: Xcode
  **Published:** `29th August 2025`
  **NeKI brief:** Examines Anthropic's agentic coding tool for developers. Claude Code understands your codebase, edits files, runs commands, and helps you ship faster. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — iOS Dev Weekly · Issue 724 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `29th August 2025`
  **NeKI brief:** Examines An open-source AI agent that brings the power of Gemini directly into your terminal. - google-gemini/gemini-cli. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [ChatGPT in Xcode 26: is it as good as Cursor or Claude Code?](https://www.youtube.com/watch?v=BCUjW0TkaUY) — Those Who Swift · Issue 229 — Video · Topics: AI Development · Xcode
  **Published:** `2025-08-27`
  **NeKI brief:** Compares Xcode 26's integrated ChatGPT workflow with Cursor and Claude Code from an iOS developer's perspective. Use it to identify editor-integration trade-offs and limitations rather than as a definitive tool ranking.
- [Why I'm Not Using Xcode 26's AI Chat Integration (And What Could Change My Mind)](https://www.fline.dev/why-im-not-using-xcode-26s-ai-chat-integration-and-what-could-change-my-mind) — SwiftLee Weekly · Issue 285 — Tutorial · Topics: AI Development · Developer Community & Business · Xcode
  **Published:** `2025-08-19T14:12:01.000Z`
  **NeKI brief:** Evaluates Xcode 26's AI chat integration through practical workflow limitations and desired improvements. Use it as community perspective when comparing native and external coding-agent setups.
- [Tuist’s AI Whitepaper](https://tuist.dev/blog/2025/08/11/tuist-ai-whitepaper) — Those Who Swift · Issue 227 — Article · Topics: AI Development · Swift · Testing
  **Published:** `2025-08-13`
  **NeKI brief:** Examines Tuist’s AI Whitepaper, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Working with partially generated content in Xcode previews](https://www.artemnovichkov.com/blog/working-with-partially-generated-content-in-xcode-previews) — SwiftLee Weekly · Issue 284 — Article · Topics: Xcode
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Presents Working with partially generated content in Xcode previews, with practical context for Apple-platform developers evaluating the technique, workflow, or engineering decision described on the page.
- [ImplementedSE-0459Add `Collection` conformances for `enumerated()`](https://github.com/apple/swift-evolution/blob/main/proposals/0459-enumerated-collection.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Records ImplementedSE-0459Add `Collection` conformances for `enumerated()`, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [ImplementedSE-0477Default Value in String Interpolations](https://github.com/apple/swift-evolution/blob/main/proposals/0477-default-interpolation-values.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Records ImplementedSE-0477Default Value in String Interpolations, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [ImplementedSE-0480Warning Control Settings for SwiftPM](https://github.com/apple/swift-evolution/blob/main/proposals/0480-swiftpm-warning-control.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0480Warning Control Settings for SwiftPM. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [ImplementedSE-0483`InlineArray` Type Sugar](https://github.com/apple/swift-evolution/blob/main/proposals/0483-inline-array-sugar.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Records ImplementedSE-0483`InlineArray` Type Sugar, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [ImplementedSE-0485OutputSpan: delegate initialization of contiguous memory](https://github.com/apple/swift-evolution/blob/main/proposals/0485-outputspan.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Records ImplementedSE-0485OutputSpan: delegate initialization of contiguous memory, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [ImplementedSE-0488Apply the extracting() slicing pattern more widely](https://github.com/apple/swift-evolution/blob/main/proposals/0488-extracting.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Records ImplementedSE-0488Apply the extracting() slicing pattern more widely, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [AcceptedSE-0489Improve `EncodingError` and `DecodingError`'s printed descriptions](https://github.com/apple/swift-evolution/blob/main/proposals/0489-codable-error-printing.md) — SwiftLee Weekly · Issue 284 — Source repository · Topics: Developer Tools · Foundation & Data Formats · Swift
  **Published:** `2025-08-12T18:01:44.000Z`
  **NeKI brief:** Records ImplementedSE-0489Improve `EncodingError` and `DecodingError`'s printed descriptions, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [xcode-build-server](https://github.com/SolaWing/xcode-build-server) — Fatbobman’s Swift Weekly · Issue 97 — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Xcode
  **Published:** `2025-08-11T12:04:06.619Z`
  **NeKI brief:** xcode-build-server supplies build-server-protocol data for Xcode projects so editors can understand Swift builds. Use it when integrating non-Xcode tooling such as Zed with an existing workspace and its compiler settings.
- [xcede](https://codeberg.org/luxmentis/xcede) — Fatbobman’s Swift Weekly · Issue 97 — Article · Topics: Apple Platform Ecosystem · Product Design · Swift
  **Published:** `2025-08-11T12:04:06.619Z`
  **NeKI brief:** xcede is an editor-oriented companion for Swift development outside Xcode. Use it to explore how alternative editors can connect project metadata, language services, and build-server support rather than replacing Xcode blindly.
- [Using Foundation Models Framework to Stream from External LLM Providers](https://www.natashatherobot.com/p/foundationmodels-streaming-external-llm) — Those Who Swift · Issue 226 — Article · Topics: AI Development · Foundation & Data Formats · Xcode
  **Published:** `2025-08-06`
  **NeKI brief:** Examines Using Foundation Models Framework to Stream from External LLM Providers, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [current code](https://projects.blender.org/blender/blender.git) — Fatbobman’s Swift Weekly · Issue 95 — Tutorial · Topics: Developer Tools · Graphics, Media & Games · Xcode
  **Published:** `2025-07-28T12:02:57.187Z`
  **NeKI brief:** Blender is a large open-source 3D creation suite with a mature cross-platform codebase. Use the repository as a comparison point for graphics tooling and architecture, not as a Swift or Apple UI dependency.
- [XCFolder](https://github.com/ZhgChgLi/XCFolder) — iOS Dev Tools · iOS Dev Tools: XCFolder, Mocking Star, SwiftPostgresClient — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2025-07-24T17:41:16.681Z`
  **NeKI brief:** XCFolder converts Xcode's virtual groups into real directories, aligning project structure with filesystem-based generators such as Tuist and XcodeGen. Useful for reducing project-file drift while planning a source-tree migration.
- [ChatGPT in Xcode 26: there’s a hidden prompt!](https://www.swiftwithvincent.com/blog/chatgpt-in-xcode-26-theres-a-hidden-prompt) — SwiftLee Weekly · Issue 281 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2025-07-22T14:08:43.000Z`
  **NeKI brief:** Presents ChatGPT in Xcode 26: there’s a hidden prompt!, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [⚠️ Important updates to GitHub-hosted macOS runners](https://github.blog/changelog/2025-07-11-upcoming-changes-to-macos-hosted-runners-macos-latest-migration-and-xcode-support-policy-updates) — iOS CI Newsletter · Issue 72 — Article · Topics: Developer Tools · macOS & AppKit · Testing
  **Published:** `2025-07-14T00:00:00.000Z`
  **NeKI brief:** Examines Important updates to GitHub-hosted macOS runners in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [How to use Google Gemini in Xcode 26 beta](https://zottmann.org/2025/06/13/how-to-use-google-gemini.html) — iOS Dev Weekly · Issue 717 — Article · Topics: AI Development · Cross-Platform & Web · Xcode
  **Published:** `11th July 2025`
  **NeKI brief:** Explains using Google Gemini from a developer workflow, including request setup and practical integration considerations. Use it to compare hosted-model tooling, then verify current authentication, quotas, and data-handling terms.
- [Vibe coding in Xcode 26: is it good?](https://www.swiftwithvincent.com/blog/vibe-coding-in-xcode-26-is-it-good) — SwiftLee Weekly · Issue 279 — Article · Topics: Swift · Xcode
  **Published:** `2025-07-08T13:08:44.000Z`
  **NeKI brief:** Presents Vibe coding in Xcode 26: is it good?, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [RocketSim's documentation](https://docs.rocketsim.app/features/hzQMSrSga7BGWvxdNVdwYs/simulator-camera-support/58tQ5jvevLNSnyUEA7VgAv) — SwiftLee Weekly · Issue 278 — Article · Topics: Graphics, Media & Games · Objective-C & Cocoa · Xcode
  **Published:** `2025-07-01T14:14:53.000Z`
  **NeKI brief:** Presents RocketSim's documentation, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) — iOS Dev Weekly · Issue 716 — Article · Topics: AI Development · Xcode
  **Published:** `27th June 2025`
  **NeKI brief:** Presents claude code for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Create Custom Symbols](https://github.com/jaywcjlove/create-custom-symbols) — iOS Dev Tools · iOS Dev Tools: Create Custom Symbols, MoPromoteKit, SyntaxKit — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2025-06-26T19:24:23.404Z`
  **NeKI brief:** Create Custom Symbols generates or manages custom SF Symbols-like assets. Follow its source and examples for concrete symbol construction and asset workflow, while verifying Xcode catalog and rendering compatibility.
- [what you’re looking for](https://www.massicotte.org/default-isolation-swift-6_2) — iOS Dev Weekly · Issue 715 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `20th June 2025`
  **NeKI brief:** Explains Default isolation with Swift 6.2, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Bringing On‑Device AI to Your App Using Apple’s Foundation Models](https://dimillian.medium.com/bringing-on-device-ai-to-your-app-using-apples-foundation-models-8a1df297eeaa) — Those Who Swift · Issue 219 — Article · Topics: AI Development · Foundation & Data Formats · Swift
  **Published:** `2025-06-19`
  **NeKI brief:** Discusses Bringing On-Device AI to your app: Using Apple's Foundation Models in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Essential xcodebuild Commands for iOS Developers](https://medium.com/@awasthi027.ashish/essential-xcodebuild-commands-for-ios-developers-9ff101783ce2) — Those Who Swift · Issue 195 — Article · Topics: CI/CD & Automation · Objective-C & Cocoa · Xcode
  **Published:** `2025-06-18`
  **NeKI brief:** Examines Essential xcodebuild Commands for iOS Developers, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Apple Intelligence APIs](https://alexanderlogan.co.uk/blog/wwdc25/01-apple-intelligence) — Fatbobman’s Swift Weekly · Issue 88 — Article · Topics: AI Development · Apple Platform Ecosystem · Concurrency
  **Published:** `2025-06-12T02:52:10.753Z`
  **NeKI brief:** The first part of a Foundation Models overview maps Apple Intelligence APIs relevant to app developers. Use it to orient implementation research, then cross-check model availability, privacy, and entitlement details against current Apple material.
- [Enable Apple AI](https://github.com/kanshurichard/enableAppleAI) — Fatbobman’s Swift Weekly · Issue 88 — Source repository · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2025-06-12T02:52:10.753Z`
  **NeKI brief:** EnableAppleAI collects experiments for enabling or examining Apple Intelligence features on unsupported configurations. Treat it as an exploratory and potentially fragile project; validate security, compatibility, and policy implications before use.
- [Using AI and Cursor to Localize Xcode String Catalogs](https://danielsaidi.com/blog/2025/06/08/using-ai-and-cursor-to-localize-xcode-string-catalogs) — Those Who Swift · Issue 218 — Article · Topics: AI Development · Localization · Xcode
  **Published:** `2025-06-11`
  **NeKI brief:** Examines Using AI and Cursor to Localize Xcode String Catalogs, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Build an iOS app faster than ever with xtool](https://dimillian.medium.com/build-an-ios-app-faster-than-ever-with-xtool-d6dd7780c5f7) — SwiftLee Weekly · Issue 273 — Article · Topics: Xcode
  **Published:** `2025-05-27T14:08:19.000Z`
  **NeKI brief:** Presents Build an iOS app faster than ever with xtool, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [add it to the GitHub issue](https://github.com/AvdLee/RocketSimApp/issues/607) — SwiftLee Weekly · Issue 273 — Source repository · Topics: Developer Tools · Graphics, Media & Games · Xcode
  **Published:** `2025-05-27T14:08:19.000Z`
  **NeKI brief:** Points to add it to the GitHub issue, an open-source implementation or issue with concrete code and discussion that can inform Apple-platform development decisions.
- [Testing Remote Push Notifications with iOS Simulators](https://www.tiagohenriques.dev/blog/testing-push-notifications-ios-simulators) — SwiftLee Weekly · Issue 272 — Article · Topics: App Services & Extensions · Testing · Xcode
  **Published:** `2025-05-20T14:12:58.000Z`
  **NeKI brief:** Explains Testing Remote Push Notifications with iOS Simulators, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [🧪 Xtool: A cross-platform Xcode replacement](https://forums.swift.org/t/xtool-cross-platform-xcode-replacement-build-ios-apps-on-linux-and-more/79803) — iOS CI Newsletter · Issue 68 — Article · Topics: Cross-Platform & Web · Swift · Xcode
  **Published:** `2025-05-18T00:00:00.000Z`
  **NeKI brief:** Presents xtool: cross-platform xcode replacement for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Working with Xcode configuration files](https://tanaschita.com/xcode-configuration-files?ref=createwithswift.com) — Create with Swift · Issue 60 — Article · Topics: Swift · Xcode
  **Published:** `2025-05-09T15:30:59.000Z`
  **NeKI brief:** Builds debug, staging, and release environments with xcconfig files, inherited settings, and Info.plist values while avoiding duplicated configuration.
- [SwiftUI: How to Use Custom Fonts, Colours, and Images in a Swift Package](https://dev.jeremygale.com/swiftui-how-to-use-custom-fonts-colours-and-images-in-a-swift-package) — Those Who Swift · Issue 213 — Article · Topics: Swift · Swift Package Manager · SwiftUI
  **Published:** `2025-05-07`
  **NeKI brief:** Examines SwiftUI: How to Use Custom Fonts, Colours, and Images in a Swift Package, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [its source code is open-sourced](https://github.com/onevcat/vs2x) — Fatbobman’s Swift Weekly · Issue 82 — Source repository · Topics: Developer Community & Business · Developer Tools · Xcode
  **Published:** `2025-05-05T12:02:30.935Z`
  **NeKI brief:** vs2x converts Visual Studio Code color themes into Xcode-compatible themes. Use it when adopting a familiar editor palette in Xcode while keeping the generated theme separate from project source and team build configuration.
- [XcodeBuild MCP](https://github.com/cameroncooke/XcodeBuildMCP) — iOS Dev Tools · iOS Dev Tools: GrowASO, XcodeBuild MCP, Compot — Source repository · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2025-05-01T14:50:23.226Z`
  **NeKI brief:** XcodeBuildMCP exposes Xcode build and simulator workflows through an MCP tool interface. Follow its repository for concrete automation commands and environment boundaries, while checking permission and tool-version requirements before use.
- [a starting point in the repository's readme](https://github.com/swiftlang/swift/tree/release/6.2?tab=readme-ov-file) — SwiftLee Weekly · Issue 268 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-04-22T13:40:18.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for a starting point in the repository's readme. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [his vision for the evolution of Xcode](https://fatbobman.com/en/posts/my-hopes-for-xcode?ref=createwithswift.com) — Create with Swift · Issue 57 — Article · Topics: Swift · Xcode
  **Published:** `2025-04-18T15:00:48.000Z`
  **NeKI brief:** Argues for six directions in Xcode's evolution, including stronger Swift Package Manager support, better project organization, a more open plugin model, AI tooling, and cloud services.
- [article](https://swiftrocks.com/how-im-using-ai-for-software-engineering?ref=createwithswift.com) — Create with Swift · Issue 57 — Article · Topics: AI Development · Apple Platform Ecosystem · Swift
  **Published:** `2025-04-18T15:00:48.000Z`
  **NeKI brief:** Welcome to this week's edition of our newsletter.With WWDC25 one week closer, the community is continuing to buzz with hopes and ideas for the future of developer tools. Fatbobman shares his vision for the evolution of Xcode, where AI remains a recurring…
- [Sweetpad](https://sweetpad.hyzyla.dev/) — iOS Dev Tools · iOS Dev Tools: easy-frame, Sweetpad, StoreKitHelper — Article · Topics: Swift · Xcode
  **Published:** `2025-04-11T07:56:27.598Z`
  **NeKI brief:** SweetPad integrates Swift and iOS development workflows with alternative editors and command-line tooling. Use its documentation to explore non-Xcode workflows, checking project support, simulator integration, debugging, and compatibility with the installed Swift toolchain.
- [SwiftUI - Scratch to Reveal animation - Xcode 16](https://www.youtube.com/watch?v=6h3udYETzDU) — Those Who Swift · Issue 209 — Video · Topics: Swift · SwiftUI · Xcode
  **Published:** `2025-04-09`
  **NeKI brief:** Builds a scratch-to-reveal SwiftUI effect from a mask, Canvas drawing, drag gesture, fading logic, and overlay controls. Useful for understanding how gesture paths can progressively mutate a visual reveal mask.
- [📦 Swiftly 1.0: Apple’s own Swift toolchain manager](https://www.swift.org/blog/introducing-swiftly_10) — iOS CI Newsletter · Issue 65 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2025-04-06T00:00:00.000Z`
  **NeKI brief:** This technical resource covers Swiftly 1.0 as a Swift toolchain manager. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview) — iOS Dev Weekly · Issue 706 — Article · Topics: AI Development · Xcode
  **Published:** `4th April 2025`
  **NeKI brief:** Presents claude code for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [integrated ChatGPT with Xcode](https://techcrunch.com/2024/11/14/chatgpt-can-now-read-some-of-your-macs-desktop-apps) — iOS Dev Weekly · Issue 706 — Article · Topics: AI Development · Xcode
  **Published:** `4th April 2025`
  **NeKI brief:** Examines OpenAI's ChatGPT is starting to work with other apps on your computer. On Thursday, the startup announced the ChatGPT desktop app for macOS can now read. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift 6.1 Released](https://www.swift.org/blog/swift-6.1-released) — iOS Dev Weekly · Issue 706 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `4th April 2025`
  **NeKI brief:** The community has already shared some excellent insights. If you’re looking to dive deeper, we highly recommend checking out this video by Vincent!
- [See SWT-0007](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0007-test-scoping-traits.md) — SwiftLee Weekly · Issue 265 — Source repository · Topics: AI Development · Swift · Testing
  **Published:** `2025-04-01T14:13:42.000Z`
  **NeKI brief:** Proposes Swift Testing scoping traits that use TaskLocal context to establish isolated setup and teardown behavior. Follow it when async tests need predictable per-test environment control without global mutable configuration.
- [Tracking Down Memory Leaks with Instruments](https://www.youtube.com/watch?v=j8y-LtRV4hM) — Those Who Swift · Issue 207 — Video · Topics: Graphics, Media & Games · Performance · Xcode
  **Published:** `2025-03-28`
  **NeKI brief:** Reproduces an older-iPad crash, enables Malloc Stack Logging, and uses Instruments' Leaks template to trace per-stroke Metal texture allocation. Reusing the texture resolves the memory growth and provides a concrete profiling workflow.
- [Swift + Zed](https://tgomareli.medium.com/swift-zed-%EF%B8%8F-6b08de865425) — iOS Dev Weekly · Issue 704 — Article · Topics: Swift · Xcode
  **Published:** `21st March 2025`
  **NeKI brief:** Presents swift + zed for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Custom environment values in SwiftUI](https://nilcoalescing.com/blog/CustomEnvironmentValuesInSwiftUI?ref=createwithswift.com) — Create with Swift · Issue 52 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2025-03-14T17:00:20.000Z`
  **NeKI brief:** Compares the pre-Xcode 16 pattern for defining SwiftUI environment keys with the @Entry macro, then shows how values flow through a view hierarchy.
- [What's new in Swift 6.1?](https://www.donnywals.com/whats-new-in-swift-6-1?ref=createwithswift.com) — Create with Swift · Issue 50 — Article · Topics: Swift
  **Published:** `2025-02-28T16:00:42.000Z`
  **NeKI brief:** Summarizes the smaller Swift 6.1 release in Xcode 16.3, including TaskGroup behavior and imported-member visibility changes.
- [👨‍✈️ GitHub Copilot for Xcode is now generally available](https://github.blog/changelog/2025-02-14-code-completion-in-github-copilot-for-xcode-is-now-generally-available) — iOS CI Newsletter · Issue 62 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2025-02-23T00:00:00.000Z`
  **NeKI brief:** Examines GitHub Copilot for Xcode is now generally available in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift 6: What’s New and How to Migrate](https://www.avanderlee.com/concurrency/swift-6-migrating-xcode-projects-packages?ref=createwithswift.com) — Create with Swift · Issue 49 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `2025-02-21T16:30:25.000Z`
  **NeKI brief:** Explains the goals and major changes of Swift 6 and lays out an incremental migration path for Xcode projects and Swift packages.
- [Alex Sidebar](https://alexcodes.app/) — iOS Dev Tools · iOS Dev Tools: TranslateKit, SwiftSoup, InjectionIII — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2025-02-20T19:09:31.201Z`
  **NeKI brief:** AlexCodes is a developer-focused product or service site presenting tools for software work. Use it as a discovery lead, checking its exact offerings, supported platforms, pricing, integrations, and privacy terms before incorporating it into a workflow.
- [AcceptedSE-0453InlineArray, a fixed-size array](https://github.com/apple/swift-evolution/blob/main/proposals/0453-vector.md) — SwiftLee Weekly · Issue 259 — Source repository · Topics: AI Development · Developer Tools · Swift
  **Published:** `2025-02-18T15:10:59.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for AcceptedSE-0453InlineArray, a fixed-size array. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [TranslateKit](https://github.com/FlineDev/TranslateKit) — Fatbobman’s Swift Weekly · Issue 71 — Source repository · Topics: Developer Tools · Localization · Swift
  **Published:** `2025-02-17T23:25:21.639Z`
  **NeKI brief:** TranslateKit packages localization workflows for Swift projects, including translation-oriented tooling around Xcode resources. Follow it when evaluating whether localization synchronization should live in build tooling instead of ad-hoc manual edits.
- [🍎 Running Xcode in unsupported macOS versions](https://marcelvoss.com/2025/tricking-xcode-into-running-on-an-unsupported-macos) — iOS CI Newsletter · Issue 61 — Article · Topics: Apple Platform Ecosystem · Personal Essays · Xcode
  **Published:** `2025-02-09T00:00:00.000Z`
  **NeKI brief:** Examines Running Xcode in unsupported macOS versions in the context of Apple Platform Ecosystem and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [❓ Apple has open-sourced Swift Build: Now what?](https://www.swift.org/blog/the-next-chapter-in-swift-build-technologies) — iOS CI Newsletter · Issue 61 — Article · Topics: Swift · Xcode
  **Published:** `2025-02-09T00:00:00.000Z`
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [GitHub - swiftlang/swift-build: A high-level build system based on llbuild, used by Xcode, Swift Playground, and the Swift Package ManagerA high-level build system based on llbuild, used by Xcode, Swift Playground, and the Swift Package Manager - swiftlang/swift-buildGitHubswiftlang](https://github.com/swiftlang/swift-build?ref=createwithswift.com) — Create with Swift · Issue 47 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2025-02-07T16:00:24.000Z`
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [Xcode 16: new features to know](https://www.youtube.com/watch?v=Ow0hU6bhiwo) — Those Who Swift · Issue 200 — Video · Topics: Developer Tools · Graphics, Media & Games · Xcode
  **Published:** `2025-02-05`
  **NeKI brief:** Reviews Xcode 16: new features to know. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Swift Build](https://github.com/swiftlang/swift-build) — SwiftLee Weekly · Issue 257 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2025-02-04T14:26:37.000Z`
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [llbuild](https://github.com/swiftlang/swift-llbuild) — Fatbobman’s Swift Weekly · Issue 69 — Source repository · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2025-02-03T12:01:11.391Z`
  **NeKI brief:** llbuild is the lower-level build-system engine used by Swift tooling. Use it to inspect dependency scheduling and incremental compilation foundations, while keeping its implementation role distinct from the higher-level Swift Build repository.
- [Learn to debug iOS features that require app start from external actions in Xcode](https://tanaschita.com/xcode-debugging-app-restart?ref=createwithswift.com) — Create with Swift · Issue 46 — Article · Topics: Developer Tools · Navigation & Deep Linking · Xcode
  **Published:** `2025-01-31T16:30:58.000Z`
  **NeKI brief:** Uses Xcode's wait-for-executable scheme option to attach the debugger when deep links, universal links, quick actions, or other external events launch the app.
- [DevCleaner](https://github.com/vashpan/xcode-dev-cleaner) — iOS Dev Tools · iOS Dev Tools: SwiftUIX, Vapor, DevCleaner — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `2025-01-30T15:53:21.682Z`
  **NeKI brief:** DevCleaner is a macOS tool for finding and removing development artifacts. Follow its source for concrete path discovery and cleanup rules, while verifying exactly which Xcode, simulator, and build files it can delete.
- [partnership with GitHub](https://github.blog/news-insights/product-news/github-package-registry-will-support-swift-packages) — iOS Dev Weekly · Issue 696 — Article · Topics: Developer Tools · Swift · Xcode
  **Published:** `24th January 2025`
  **NeKI brief:** Presents partnership with github for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [JFrog](https://jfrog.com/integrations/swift-repository) — iOS Dev Weekly · Issue 696 — Article · Topics: Developer Tools · Swift · Xcode
  **Published:** `24th January 2025`
  **NeKI brief:** Presents jfrog for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Cloudsmith](https://cloudsmith.com/product/formats/swift) — iOS Dev Weekly · Issue 696 — Article · Topics: Developer Tools · Swift · Xcode
  **Published:** `24th January 2025`
  **NeKI brief:** Presents cloudsmith for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Mogenerator](https://github.com/rentzsch/mogenerator) — iOS Dev Tools · iOS Dev Tools: Mogenerator, xcpretty, vscode-swift — Source repository · Topics: Core Data · Developer Tools · Objective-C & Cocoa
  **Published:** `2025-01-23T15:15:36.631Z`
  **NeKI brief:** mogenerator reads a Core Data model and generates separate machine and human subclasses for managed objects. Use it in legacy Core Data projects that need repeatable typed accessors while preserving hand-written behavior across model regeneration.
- [xcpretty](https://github.com/xcpretty/xcpretty) — iOS Dev Tools · iOS Dev Tools: Mogenerator, xcpretty, vscode-swift — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2025-01-23T15:15:36.631Z`
  **NeKI brief:** xcpretty reformats xcodebuild output into readable build, test, and failure summaries and can emit CI-friendly reports. Use it when raw compiler logs obscure the actionable failure, while retaining the original log as diagnostic evidence.
- [How a new Xcode 16 feature helped my work project eliminate 66,000 lines of code](https://blog.makwanbk.com/how-one-new-xcode-feature-helped-my-work-project-eliminate-66k-lines-of-code?ref=createwithswift.com) — Create with Swift · Issue 44 — Article · Topics: Swift · Xcode
  **Published:** `2025-01-17T16:05:04.000Z`
  **NeKI brief:** Makwan highlights how Xcode 16’s buildable folders helped streamline the author’s team project while exploring its impact and trade-offs.
- [gradle-xcodePlugin (GXP)](https://github.com/openbakery/gradle-xcodePlugin) — iOS Dev Tools · iOS Dev Tools: GXP, PullToReach, Penpot — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2025-01-09T16:27:02.930Z`
  **NeKI brief:** gradle-xcodePlugin integrates Gradle workflows with Xcode projects or builds. Follow its source for concrete cross-tool configuration and build orchestration, while checking Gradle, Xcode, and signing compatibility.
- [Xcode 16's Buildable Folders](https://blog.makwanbk.com/how-one-new-xcode-feature-helped-my-work-project-eliminate-66k-lines-of-code) — Those Who Swift · Issue 196 — Article · Topics: Developer Career & Practice · Xcode
  **Published:** `2025-01-09`
  **NeKI brief:** Makwan highlights how Xcode 16’s buildable folders helped streamline the author’s team project while exploring its impact and trade-offs.
- [Creating tiny utility apps with SwiftUI Previews](https://danielsaidi.com/blog/2025/01/04/creating-tiny-utility-apps-with-swiftui-previews-copy) — Those Who Swift · Issue 196 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `2025-01-09`
  **NeKI brief:** Examines Creating tiny utility apps with SwiftUI Previews, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [iOSDevKit - Cheat Sheets, Posters & Infographics](https://ishtiakahmed.gumroad.com/l/iOSDevKit) — Those Who Swift · Issue 196 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2025-01-09`
  **NeKI brief:** Examines iOSDevKit - Cheat Sheets, Posters & Infographics, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [🥇 How a single Xcode setting can speed up your builds](https://pfandrade.me/blog/swift-build-times-and-module-verification) — iOS CI Newsletter · Issue 58 — Article · Topics: Swift · Xcode
  **Published:** `2024-12-29T00:00:00.000Z`
  **NeKI brief:** Presents swift build times and module verification for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🥉 How to significantly improve incremental build time with xcodebuild](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201) — iOS CI Newsletter · Issue 58 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2024-12-29T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for How to significantly improve incremental build time with xcodebuild, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [Local Xcode Build Duration insights for your whole team](https://www.rocketsim.app/team-insights) — SwiftLee Weekly · Issue 251 — Article · Topics: Xcode
  **Published:** `2024-12-23T10:34:05.000Z`
  **NeKI brief:** Presents RocketSim for Teams, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Xcode Library customization with SPM plugin](https://www.artemnovichkov.com/blog/xcode-library-customization-with-spm-plugin?ref=createwithswift.com) — Create with Swift · Issue 41 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2024-12-20T16:00:23.000Z`
  **NeKI brief:** Artem explains how to customize the Xcode Library by using a Swift Package Manager demonstrating how to automate the discovery and addition of reusable UI components, such as views and modifiers, to the library.
- [Xcode Library customization with SPM plugin](https://www.artemnovichkov.com/blog/xcode-library-customization-with-spm-plugin) — SwiftLee Weekly · Issue 250 — Article · Topics: Xcode
  **Published:** `2024-12-17T10:30:53.000Z`
  **NeKI brief:** Artem explains how to customize the Xcode Library by using a Swift Package Manager demonstrating how to automate the discovery and addition of reusable UI components, such as views and modifiers, to the library.
- [Kintsugi](https://github.com/Lightricks/Kintsugi) — iOS Dev Tools · iOS Dev Tools: Wormholy, Bagbutik, Kintsugi — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2024-12-12T14:42:27.564Z`
  **NeKI brief:** Kintsugi helps resolve project.pbxproj merge conflicts by extracting each side’s changes and reapplying them through project-file editing. Use it when Xcode project conflicts are too structured for a normal text merge, then open and build the result.
- [Enhance Xcode Previews with Unit Test Coverage](https://www.emergetools.com/blog/posts/unit-test-xcode-previews) — iOS Dev Weekly · Issue 690 — Article · Topics: Testing · Xcode
  **Published:** `6th December 2024`
  **NeKI brief:** Presents enhance xcode previews with unit test coverage for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [ChatGPT + XCodeVideo’s delen met vrienden, familie en de rest van de wereldYouTube](https://youtube.com/playlist?list=PLvHc56e5L-7xgZsgvF2yL7P13lmTwNcoh&ref=ioscodereview.com) — iOS Code Review · Issue 74 — Video · Topics: Graphics, Media & Games · Xcode
  **Published:** `2024-12-04T11:30:50.000Z`
  **NeKI brief:** Records ChatGPT + XCodeVideo’s delen met vrienden, familie en de rest van de wereldYouTube as a visual walkthrough relevant to Graphics, Media & Games and Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Advent of Code Starter Template](https://github.com/swiftlang/swift-aoc-starter-example) — Fatbobman’s Swift Weekly · Issue 60 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2024-12-02T12:03:20.977Z`
  **NeKI brief:** Swift's Advent of Code starter template demonstrates a package and command-line workflow outside Xcode. Use it to bootstrap reproducible exercises and inspect the minimum project structure needed for SwiftPM-based development.
- [The power of previews in Xcode](https://swiftwithmajid.com/2024/11/26/the-power-of-previews-in-xcode?ref=createwithswift.com) — Create with Swift · Issue 38 — Article · Topics: Developer Career & Practice · Swift · Xcode
  **Published:** `2024-11-29T16:30:38.000Z`
  **NeKI brief:** Builds reusable Xcode preview environments for SwiftUI and UIKit by combining previewable state with PreviewModifier-based setup.
- [Copilot is now available in Xcode (and it’s good!)](https://www.swiftwithvincent.com/blog/copilot-is-available-in-xcode) — SwiftLee Weekly · Issue 246 — Article · Topics: AI Development · Swift · Xcode
  **Published:** `2024-11-19T12:58:52.000Z`
  **NeKI brief:** Presents Copilot is now available in Xcode (and it’s good!), focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [ChatGPT for macOS can now work with Xcode](https://dimillian.medium.com/chatgpt-for-macos-can-now-work-with-xcode-28cecc9decf7) — SwiftLee Weekly · Issue 246 — Article · Topics: AI Development · macOS & AppKit · Xcode
  **Published:** `2024-11-19T12:58:52.000Z`
  **NeKI brief:** Presents ChatGPT for macOS can now work with Xcode, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Preview SwiftUI views with bindings using @Previewable](https://nilcoalescing.com/blog/PreviewSwiftUIViewsWithBindings?ref=createwithswift.com) — Create with Swift · Issue 36 — Article · Topics: Observation & State Management · Swift · SwiftUI
  **Published:** `2024-11-15T15:53:25.000Z`
  **NeKI brief:** Shows how Xcode 16's @Previewable macro supplies local mutable state so SwiftUI previews can exercise views that require bindings.
- [Apple’s Swift Format in Xcode](https://troz.net/post/2024/swift_format) — SwiftLee Weekly · Issue 245 — Article · Topics: Swift · Xcode
  **Published:** `2024-11-12T19:03:27.000Z`
  **NeKI brief:** Presents Apple’s Swift Format in Xcode, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [swift-format](https://github.com/swiftlang/swift-format) — SwiftLee Weekly · Issue 245 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2024-11-12T19:03:27.000Z`
  **NeKI brief:** swift-format is the official Swift formatter and linter. Use it to enforce formatting consistently in local development and CI without relying on editor-specific whitespace settings.
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) — Fatbobman’s Swift Weekly · Issue 57 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2024-11-11T12:03:02.180Z`
  **NeKI brief:** SwiftFormat offers configurable source-formatting rules and a mature command-line workflow. Follow it when comparing formatter policy, rule customization, and repository integration against Apple's swift-format rather than treating formatting as purely cosmetic.
- [announcement of a new Xcode plug-in](https://github.blog/changelog/2024-10-29-github-copilot-code-completion-in-xcode-is-now-available-in-public-preview) — iOS Dev Weekly · Issue 686 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `8th November 2024`
  **NeKI brief:** Word??. This link is retained as a technical reading lead for Apple-platform development.
- [Shx Guo’s plugin](https://github.com/intitni/CopilotForXcode) — iOS Dev Weekly · Issue 686 — Source repository · Topics: AI Development · Developer Tools · Xcode
  **Published:** `8th November 2024`
  **NeKI brief:** Describes Copilot for Xcode, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Visual Studio Code Swift plugin](https://marketplace.visualstudio.com/items?itemName=sswg.swift-lang) — iOS Dev Weekly · Issue 686 — Tutorial · Topics: AI Development · Developer Community & Business · Swift
  **Published:** `8th November 2024`
  **NeKI brief:** Provides the Swift language extension for Visual Studio Code. Follow it when setting up language-server completion, diagnostics, and package workflows outside Xcode, while validating debugger and SDK limitations separately.
- [Xcode stops fetching Swift packages](https://danielsaidi.com/blog/2024/11/04/xcode-stops-fetching-swift-packages) — iOS Dev Weekly · Issue 686 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `8th November 2024`
  **NeKI brief:** Presents xcode stops fetching swift packages for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [GitHub Copilot for XcodeMicrosoft released an Xcode extension in a surprising turn of eventMediumThomas Ricouard](https://dimillian.medium.com/github-copilot-for-xcode-62931a645173?ref=ioscodereview.com) — iOS Code Review · Issue 72 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2024-11-06T11:00:17.000Z`
  **NeKI brief:** Presents GitHub Copilot for Xcode, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [GitHub Copilot for Xcode](https://dimillian.medium.com/github-copilot-for-xcode-62931a645173) — SwiftLee Weekly · Issue 244 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2024-11-05T21:06:10.000Z`
  **NeKI brief:** Presents GitHub Copilot for Xcode, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [the full event recap with a list of all announced features on GitHub’s website](https://github.blog/news-insights/product-news/universe-2024-previews-releases) — iOS CI Newsletter · Issue 54 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2024-11-03T00:00:00.000Z`
  **NeKI brief:** Summarises the full event recap with a list of all announced features on GitHub’s website for AI Development and Developer Tools. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [🐢 Why is xcodebuild so slow?](https://dimillian.medium.com/why-is-xcodebuild-slower-than-the-xcode-gui-38f3d7b0c0bc) — iOS CI Newsletter · Issue 54 — Article · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2024-11-03T00:00:00.000Z`
  **NeKI brief:** Examines Why is xcodebuild so slow? in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Word??](https://github.blog/changelog/2024-10-29-github-copilot-code-completion-in-xcode-is-now-available-in-public-preview?ref=createwithswift.com) — Create with Swift · Issue 34 — Article · Topics: AI Development · Developer Tools · Swift
  **Published:** `2024-11-01T19:30:40.000Z`
  **NeKI brief:** Word??. This link is retained as a technical reading lead for Apple-platform development.
- [🔌 Beware of this argument when using xcodebuild and plugins](https://elegantchaos.com/2024/10/11/xcodebuild-platforms-and-plugins.html) — iOS CI Newsletter · Issue 53 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `2024-10-20T00:00:00.000Z`
  **NeKI brief:** Examines Beware of this argument when using xcodebuild and plugins in the context of Cross-Platform & Web and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [formatting code across multiple lines](https://diggingdeveloper.blog/2024/10/06/til-xcode-can-format-to-multiple-lines) — iOS Dev Weekly · Issue 682 — Article · Topics: Testing · Xcode
  **Published:** `11th October 2024`
  **NeKI brief:** Presents formatting code across multiple lines for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [From Side Project to Going Indie](https://courses.avanderlee.com/p/from-side-project-to-going-indie?issue=052) — Fatbobman’s Swift Weekly · Issue 52 — Tutorial · Topics: Developer Community & Business · Swift · Xcode
  **Published:** `2024-10-07T12:03:25.369Z`
  **NeKI brief:** Provides contextual background on From Side Project to Going Indie, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [Removing 58000 lines of code using XcodeGen](https://mokacoding.com/blog/how-xcodegen-reducet-the-tdd-in-swift-codebase-by-58-000-lines) — iOS CI Newsletter · Issue 52 — Article · Topics: Apple Platform Ecosystem · Swift · Xcode
  **Published:** `2024-10-06T00:00:00.000Z`
  **NeKI brief:** Examines Removing 58000 lines of code using XcodeGen in the context of Apple Platform Ecosystem and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — iOS CI Newsletter · Issue 52 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2024-10-06T00:00:00.000Z`
  **NeKI brief:** XcodeGen generates Xcode projects from a declarative YAML or JSON specification. Use it to make targets, build settings, schemes, and dependencies reviewable text, avoiding fragile manual edits to project.pbxproj files.
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Create with Swift · Issue 30 — Video · Topics: Graphics, Media & Games · Swift · Xcode
  **Published:** `2024-10-04T16:00:37.000Z`
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [The Memory Leak: An Xcode Detective Story](https://www.emergetools.com/blog/posts/the-memory-leak-an-xcode-detective-story?ref=createwithswift.com) — Create with Swift · Issue 29 — Article · Topics: Swift · Xcode
  **Published:** `2024-09-27T15:10:02.000Z`
  **NeKI brief:** Jacob describes how he tracked down a memory leak that caused a double navigation bug in an iOS app providing a detailed breakdown of the bug and the process he went through to resolve it.
- [👨‍🔧 Detecting a memory leak in Xcode](https://www.emergetools.com/blog/posts/the-memory-leak-an-xcode-detective-story) — iOS CI Newsletter · Issue 51 — Article · Topics: Developer Tools · Xcode
  **Published:** `2024-09-23T00:00:00.000Z`
  **NeKI brief:** Jacob describes how he tracked down a memory leak that caused a double navigation bug in an iOS app providing a detailed breakdown of the bug and the process he went through to resolve it.
- [🔨 Xcode 16 support and major stack updates on Bitrise runners](https://bitrise.io/blog/post/xcode-16-is-now-available-on-bitrise-with-major-stack-updates) — iOS CI Newsletter · Issue 51 — Article · Topics: Xcode
  **Published:** `2024-09-23T00:00:00.000Z`
  **NeKI brief:** Examines Xcode 16 support and major stack updates on Bitrise runners in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Announcing Swift 6](https://www.swift.org/blog/announcing-swift-6) — iOS Dev Weekly · Issue 679 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `20th September 2024`
  **NeKI brief:** Presents announcing swift 6 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Previews in Xcode Playgrounds](https://www.neilmacy.co.uk/blog/xcode-playgrounds-previews) — iOS Dev Weekly · Issue 679 — Article · Topics: Xcode
  **Published:** `20th September 2024`
  **NeKI brief:** Presents Previews in Xcode Playgrounds, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [XcodeSelectiveTesting](https://github.com/mikeger/XcodeSelectiveTesting) — iOS Dev Tools · iOS Dev Tools: UItesting.tools, XcodeSelectiveTesting, Suborbital — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `2024-09-19T13:14:54.513Z`
  **NeKI brief:** Provides the source and change history for XcodeSelectiveTesting, relevant to Architecture and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — iOS CI Newsletter · Issue 50 — Article · Topics: CI/CD & Automation · Testing · Xcode
  **Published:** `2024-09-08T00:00:00.000Z`
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [☁️ How to set up Xcode Cloud on your project](https://darrylbayliss.net/getting-setup-with-xcode-cloud) — iOS CI Newsletter · Issue 49 — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Xcode
  **Published:** `2024-08-25T00:00:00.000Z`
  **NeKI brief:** Walks through how to set up Xcode Cloud on your project, with practical context for App Distribution & Store Operations and CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [SwiftUI for Mac 2024](https://troz.net/post/2024/swiftui-mac-2024) — iOS Dev Weekly · Issue 675 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `23rd August 2024`
  **NeKI brief:** Reviews SwiftUI for macOS in 2024, including windowing, menus, and platform-specific controls. Useful for auditing which shared views need deliberate Mac adaptations.
- [NSSpain XII 2024](https://ti.to/nsspain/2024) — iOS Dev Tools · iOS Dev Tools: Nuke, dataFude, XcodeGen — Article · Topics: Xcode
  **Published:** `2024-08-15T18:31:01.455Z`
  **NeKI brief:** NSSpain XII 2024 is a conference event page. It is event promotion rather than technical reading and should normally be excluded from the knowledge index.
- [PragmaConf](https://pragmaconference.com/) — iOS Dev Tools · iOS Dev Tools: Nuke, dataFude, XcodeGen — Article · Topics: Developer Community & Business · Xcode
  **Published:** `2024-08-15T18:31:01.455Z`
  **NeKI brief:** Provides the Pragmaconference event hub for talks and community sessions about Apple development. Use it to discover practitioner perspectives and verify session details before relying on a conference presentation.
- [Xcode-Kotlin](https://github.com/touchlab/xcode-kotlin) — iOS Dev Tools · iOS Dev Tools: AnimationPlanner, Xcode-Kotlin, React-native-vision-camera — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2024-08-01T16:50:45.265Z`
  **NeKI brief:** Xcode-Kotlin integrates Kotlin development or tooling with Xcode workflows. Follow its source for concrete project, build, and editor integration, while verifying Kotlin, Gradle, and Xcode version compatibility.
- [latest update 2.0](https://touchlab.co/xcode-kotlin-2-0) — iOS Dev Tools · iOS Dev Tools: AnimationPlanner, Xcode-Kotlin, React-native-vision-camera — Article · Topics: Performance · Testing · Xcode
  **Published:** `2024-08-01T16:50:45.265Z`
  **NeKI brief:** Touchlab’s Xcode-Kotlin update describes integration changes for Kotlin development in Xcode. Follow it for concrete build and editor workflow details, while verifying toolchain compatibility independently.
- [🤯 Automatically migrate suites from XCTest to Swift Testing](https://github.com/giginet/swift-testing-revolutionary) — iOS CI Newsletter · Issue 47 — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Automatically migrate suites from XCTest to Swift Testing, relevant to Apple Platform Ecosystem and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [swift-testing](https://github.com/apple/swift-testing) — iOS CI Newsletter · Issue 47 — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **Published:** `2024-07-28T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for new macro-based open-source proof of concept Swift package, relevant to Macros & Metaprogramming and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Using @DebugDescription in Xcode 16](https://digitalbunker.dev/debug-description-macro-xcode-16?ref=createwithswift.com) — Create with Swift · Issue 23 — Article · Topics: Developer Tools · Macros & Metaprogramming · Xcode
  **Published:** `2024-07-26T15:00:26.000Z`
  **NeKI brief:** Aryaman shows you how to create clear and informative debug output for your custom types using both the CustomDebugStringConvertible protocol and @DebugDescription macro.
- [Using @DebugDescription in Xcode 16](https://digitalbunker.dev/debug-description-macro-xcode-16) — iOS Dev Weekly · Issue 671 — Article · Topics: Developer Tools · Macros & Metaprogramming · Xcode
  **Published:** `26th July 2024`
  **NeKI brief:** Aryaman shows you how to create clear and informative debug output for your custom types using both the CustomDebugStringConvertible protocol and @DebugDescription macro.
- [ControlRoom](https://github.com/twostraws/ControlRoom) — iOS Dev Tools · iOS Dev Tools: ControlRoom, SwiftDeps, Starscream — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2024-07-25T15:18:00.048Z`
  **NeKI brief:** ControlRoom is a macOS front end for simctl that manages iOS, tvOS, and watchOS Simulator state. Use it for device launch, screenshots, deep links, permissions, or location testing without repeatedly assembling command-line invocations.
- [SwiftDeps](https://swiftdeps.com/) — iOS Dev Tools · iOS Dev Tools: ControlRoom, SwiftDeps, Starscream — Article · Topics: Architecture · Objective-C & Cocoa · Swift
  **Published:** `2024-07-25T15:18:00.048Z`
  **NeKI brief:** SwiftDeps visualizes and manages dependencies among Xcode project components, helping teams inspect architectural connections. Use it when reviewing modularization or dependency direction and when generated project structure needs a more navigable map.
- [Christopher Lawley](https://bento.me/chrislawley) — Fatbobman’s Swift Weekly · Issue 41 — Article · Topics: AI Development · Apple Platform Ecosystem · Developer Community & Business
  **Published:** `2024-07-22T12:01:42.375Z`
  **NeKI brief:** Chris Lawley's profile aggregates his developer and creative work, including Apple-platform projects and educational material. Use it as an author or product discovery page, not as a substitute for the linked technical sources.
- [Xcode 16’s Entry macro](https://www.donnywals.com/adding-values-to-the-swiftui-environment-with-xcode-16s-entry-macro) — iOS Dev Weekly · Issue 670 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `19th July 2024`
  **NeKI brief:** Presents xcode 16’s entry macro for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Using PreviewModifier to build a previewing environment](https://www.donnywals.com/using-previewmodifier-to-build-a-previewing-environment?ref=createwithswift.com) — Create with Swift · Issue 21 — Article · Topics: Dependency Injection · Swift · Xcode
  **Published:** `2024-07-12T15:17:02.000Z`
  **NeKI brief:** Uses PreviewModifier to centralize mock-data setup and other reusable dependencies for richer Xcode preview environments.
- [Kenji Wada](https://blog.ch3cooh.jp/profile) — Fatbobman’s Swift Weekly · Issue 39 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2024-07-08T12:00:38.197Z`
  **NeKI brief:** Provides contextual background on Kenji Wada, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [Rand Fishkin](https://sparktoro.com/blog/author/rand) — Fatbobman’s Swift Weekly · Issue 39 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `2024-07-08T12:00:38.197Z`
  **NeKI brief:** Provides contextual background on Rand Fishkin, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [Plotting a Path to a Package Ecosystem without Data Race Errors](https://www.swift.org/blog/ready-for-swift-6) — iOS Dev Weekly · Issue 668 — Article · Topics: Swift · Swift Package Manager · Testing
  **Published:** `5th July 2024`
  **NeKI brief:** Presents plotting a path to a package ecosystem without data race errors for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🚀 Speed up your builds by using Xcode’s explicitly built modules setting](https://bitrise.io/blog/post/demystifying-explicitly-built-modules-for-xcode) — iOS CI Newsletter · Issue 45 — Article · Topics: Xcode
  **Published:** `2024-07-01T00:00:00.000Z`
  **NeKI brief:** Examines Speed up your builds by using Xcode’s explicitly built modules setting in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚠️ GitHub-hosted macOS runners are changing their selected Xcode version](https://github.com/actions/runner-images/blob/main/images/macos/macos-14-arm64-Readme.md) — iOS CI Newsletter · Issue 45 — Source repository · Topics: Developer Tools · macOS & AppKit · Xcode
  **Published:** `2024-07-01T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for GitHub-hosted macOS runners are changing their selected Xcode version, relevant to Developer Tools and macOS & AppKit. Inspect its implementation, open issues, and release state before adopting the approach.
- [Mixing colors in SwiftUI and Xcode 16](https://www.donnywals.com/mixing-colors-in-swiftui-and-xcode-16?ref=createwithswift.com) — Create with Swift · Issue 19 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2024-06-29T15:00:59.000Z`
  **NeKI brief:** Introduces the SwiftUI color-mixing API available with Xcode 16 for blending a base color with another color on iOS 18 and macOS 15.
- [Tuist](https://tuist.io/) — iOS Dev Tools · iOS Dev Tools: Pricetag, Tuist, Snapshots — Article · Topics: Architecture · Developer Tools · Foundation & Data Formats
  **Published:** `2024-06-27T16:03:43.649Z`
  **NeKI brief:** Tuist provides project generation and automation for Xcode-based applications. Evaluate it when scaling modular projects, balancing reproducibility and abstraction against Xcode project complexity.
- [Drawing a Custom Spiral using SwiftUI's new LinePlot](https://lucasvandongen.dev/recreating_ovo_timer_in_swiftui.php) — SwiftUI Weekly · SwiftUI Weekly - Issue #191 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2024-06-17T19:22:55.398Z`
  **NeKI brief:** Recreates a timer interface with SwiftUI LinePlot and custom drawing. Useful for learning data-driven paths and animation techniques for instrument-like visualizations.
- [@Previewable: Dynamic SwiftUI Previews Made Easy](https://www.avanderlee.com/swiftui/previewable-macro-usage-in-previews?ref=createwithswift.com) — Create with Swift · Issue 17 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2024-06-14T15:15:32.000Z`
  **NeKI brief:** Explains how @Previewable works in Xcode 16 and uses it to make SwiftUI previews interactive without adding preview-only state to production views.
- [Getting started with Swift Testing](https://www.polpiella.dev/swift-testing?ref=createwithswift.com) — Create with Swift · Issue 17 — Article · Topics: Swift · Testing
  **Published:** `2024-06-14T15:15:32.000Z`
  **NeKI brief:** Introduces Swift Testing in the Swift 6 toolchain, then maps representative XCTest cases to the macro-based test and expectation APIs.
- [A New Direction for Testing in Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/swift-testing.md) — iOS Dev Weekly · Issue 665 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `14th June 2024`
  **NeKI brief:** Presents a new direction for testing in swift for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [recently accepted](https://github.com/swiftlang/swift-evolution/pull/2466) — iOS Dev Weekly · Issue 665 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `14th June 2024`
  **NeKI brief:** Presents recently accepted for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [What's new in Swift 6.0?](https://github.com/twostraws/whats-new-in-swift-6-0?issue=035) — Fatbobman’s Swift Weekly · Issue 35 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2024-06-11T12:03:15.731Z`
  **NeKI brief:** The repository collects examples demonstrating what changed in Swift 6.0. Use it for runnable language-feature examples and migration ideas, while checking the compiler version and proposal status required by each example.
- [What is New in SwiftUI After WWDC 24](https://twtr.to/d5ygM) — Fatbobman’s Swift Weekly · Issue 35 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `2024-06-11T12:03:15.731Z`
  **NeKI brief:** This shortened link points to a community resource about what changed in SwiftUI after WWDC24. Resolve and inspect the destination before relying on it, then verify version-specific claims against Apple's release notes.
- [Swift Package Manager framework creation in Xcode](https://www.avanderlee.com/swift/creating-swift-package-manager-framework?ref=createwithswift.com) — Create with Swift · Issue 16 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2024-06-07T15:00:34.000Z`
  **NeKI brief:** Creates a Swift package in Xcode and covers Package.swift configuration, platform requirements, dependencies, and local development-package workflows.
- [💨 Save CI resources by running tests before committing](https://antran.app/2024/ios_selective_testing) — iOS CI Newsletter · Issue 43 — Article · Topics: Architecture · Personal Essays · Testing
  **Published:** `2024-06-02T00:00:00.000Z`
  **NeKI brief:** Examines Save CI resources by running tests before committing in the context of Architecture and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Did you know that Xcode Previews also work with UIKit?](https://www.youtube.com/watch?v=sC0WnigbmJw) — SwiftUI Weekly · SwiftUI Weekly - Issue #187 — Video · Topics: Graphics, Media & Games · UIKit · Xcode
  **Published:** `2024-05-20T22:04:41.287Z`
  **NeKI brief:** Shows UIKit views working inside Xcode Previews. Useful for previewing hybrid screens and validating representable or legacy UIKit components alongside SwiftUI.
- [How to use custom fonts and images in a Swift Package](https://dev.jeremygale.com/swiftui-how-to-use-custom-fonts-and-images-in-a-swift-package) — SwiftUI Weekly · SwiftUI Weekly - Issue #186 — Article · Topics: Swift · Swift Package Manager · SwiftUI
  **Published:** `2024-05-15T12:55:37.453Z`
  **NeKI brief:** Explains bundling custom fonts and images in a Swift package for SwiftUI. Useful for reusable modules that must load resources through their package bundle reliably.
- [Converting Local LLMs to Core ML Models - How to Use 🤗 Exporters](https://zenn.dev/shu223/articles/coreml-exporters) — Fatbobman’s Swift Weekly · Issue 31 — Article · Topics: AI Development · Dependency Injection · Xcode
  **Published:** `2024-05-13T12:02:47.849Z`
  **NeKI brief:** Introduces exporting machine-learning models for Core ML, with attention to conversion tooling and deployment constraints. Use it to understand an end-to-end model-export workflow, verifying supported operators and runtime requirements for the target device.
- [Solve Missing API declaration using required reason (ITMS-91053)](https://www.avanderlee.com/xcode/missing-api-declaration-required-reason-itms-91053?issue=030) — Fatbobman’s Swift Weekly · Issue 30 — Article · Topics: Security & Privacy · Xcode
  **Published:** `2024-05-06T12:01:46.954Z`
  **NeKI brief:** Explains how to diagnose Apple's required-reason API declaration warning during App Store submission. Follow it when auditing privacy manifests and release errors, checking the current required-reason categories and SDK guidance.
- [📹 Challenges of Using Xcode at Scale](https://www.youtube.com/watch?v=rh7gDpvXH2I) — iOS CI Newsletter · Issue 41 — Video · Topics: Xcode
  **Published:** `2024-05-05T00:00:00.000Z`
  **NeKI brief:** Records Challenges of Using Xcode at Scale as a visual walkthrough relevant to Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Seoul iOS Meetup](https://www.meetup.com/seoul-ios-meetup) — iOS CI Newsletter · Issue 41 — Article · Topics: Xcode
  **Published:** `2024-05-05T00:00:00.000Z`
  **NeKI brief:** Examines Seoul iOS Meetup in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Xcode Bookmarks](https://useyourloaf.com/blog/xcode-bookmarks?ref=createwithswift.com) — Create with Swift · Issue 11 — Article · Topics: Swift · Xcode
  **Published:** `2024-05-03T15:00:23.000Z`
  **NeKI brief:** Explains Xcode 15 bookmarks for retaining source annotations and saved search queries as navigable project references.
- [Hot Reloading In SwiftUI](https://dasdom.dev/hot-reloading-in-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #184 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2024-04-29T19:19:04.048Z`
  **NeKI brief:** Discusses hot reloading as a response to slow or unreliable SwiftUI previews. Useful for weighing faster feedback loops during view development against the complexity and limits of runtime injection tools.
- [🚨 Upcoming App Store Connect upload requirements](https://pol.link/xcode-15-requirements) — iOS CI Newsletter · Issue 40 — Article · Topics: App Distribution & Store Operations · Xcode
  **Published:** `2024-04-21T00:00:00.000Z`
  **NeKI brief:** Examines Upcoming App Store Connect upload requirements in the context of App Distribution & Store Operations and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📹 Automatically generating release notes using Xcode Cloud](https://www.youtube.com/watch?v=ZBoBCCV5VQ8%3Futm_campaign%3DiOS+CI+Newsletter%26utm_medium%3Dweb%26utm_source%3DiOS+CI+Newsletter+Issue+40%26utm_content%3Dapr_21_24) — iOS CI Newsletter · Issue 40 — Video · Topics: Developer Community & Business · Graphics, Media & Games · Xcode
  **Published:** `2024-04-21T00:00:00.000Z`
  **NeKI brief:** Records Automatically generating release notes using Xcode Cloud as a visual walkthrough relevant to Developer Community & Business and Graphics, Media & Games. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Skip](https://skip.tools/) — iOS Dev Tools · iOS Dev Tools: Skip, AppLayouts, Firefoo — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `2024-03-21T14:02:34.735Z`
  **NeKI brief:** Skip is an Xcode plugin that translates a shared iOS app codebase for Android delivery. Use it when evaluating a cross-platform workflow that retains Swift and Xcode, while validating platform-specific UI and API boundaries.
- [🚨 Errors while archiving an app with Firebase and Xcode 15.3](https://github.com/firebase/firebase-ios-sdk/issues/12441) — iOS CI Newsletter · Issue 37 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `2024-03-10T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Errors while archiving an app with Firebase and Xcode 15.3, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [released Swift 5.10](https://www.swift.org/blog/swift-5.10-released?ref=createwithswift.com) — Create with Swift · Issue 3 — Article · Topics: Swift · Testing · Xcode
  **Published:** `2024-03-08T16:00:49.000Z`
  **NeKI brief:** Summarises What's new in Swift 5.10 for Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Swift joins Google Summer of Code 2024](https://www.swift.org/blog/swift-google-summer-of-code-2024) — iOS Dev Weekly · Issue 650 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st March 2024`
  **NeKI brief:** Presents swift joins google summer of code 2024 for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Swift-related GSoC](https://www.swift.org/gsoc2024) — iOS Dev Weekly · Issue 650 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st March 2024`
  **NeKI brief:** Presents swift-related gsoc for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Swift forums](https://forums.swift.org/c/development/gsoc/98) — iOS Dev Weekly · Issue 650 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st March 2024`
  **NeKI brief:** Presents swift forums for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Modding Plugins back into Xcode](https://bryce.co/xcode-plugin-loader) — iOS Dev Weekly · Issue 649 — Article · Topics: Xcode
  **Published:** `23rd February 2024`
  **NeKI brief:** Presents modding plugins back into xcode for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [XcodePluginLoader tool](https://github.com/brycepauken/XcodePluginLoader) — iOS Dev Weekly · Issue 649 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `23rd February 2024`
  **NeKI brief:** Presents xcodepluginloader tool for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Automating SwiftUI Accessibility Audits in Xcode 15](https://holyswift.app/xcode-15-new-feature-streamlined-accessibility-audits) — SwiftUI Weekly · SwiftUI Weekly - Issue #176 — Article · Topics: Accessibility · Swift · Xcode
  **Published:** `2024-02-12T08:54:16.360Z`
  **NeKI brief:** Examines Finding SwiftUI accessibility issues automatically in the context of Accessibility and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Screen vs View in SwiftUI](https://scottsmithdev.com/screen-vs-view-in-swiftui) — iOS Dev Weekly · Issue 647 — Article · Topics: Core Data · Swift · SwiftUI
  **Published:** `9th February 2024`
  **NeKI brief:** Contrasts screen-level composition with reusable SwiftUI views and gives naming and responsibility boundaries that help keep navigation and presentation code maintainable.
- [⬆️ How to upload dSYMs files to Sentry with Xcode Cloud](https://sowenjub.me/writes/how-to-upload-dsyms-files-to-sentry-with-xcode-cloud) — iOS CI Newsletter · Issue 34 — Article · Topics: Developer Career & Practice · Xcode
  **Published:** `2024-01-28T00:00:00.000Z`
  **NeKI brief:** Walks through how to upload dSYMs files to Sentry with Xcode Cloud, with practical context for Developer Career & Practice and Xcode. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Xcode Bookmarks](https://xcode.tips/line-bookmark) — iOS Dev Weekly · Issue 645 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `26th January 2024`
  **NeKI brief:** Presents xcode bookmarks for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Turbo Pascal](https://winworldpc.com/screenshot/c38a28c3-84c3-ba28-1011-c3a4e284a2ef/c10ab705-6138-11ea-8c4a-fa163e9022f0) — iOS Dev Weekly · Issue 645 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `26th January 2024`
  **NeKI brief:** Presents turbo pascal for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [his recent blog post](https://adamwulf.me/2024/01/removing-xcode-simulator-touch-indicators) — iOS Dev Weekly · Issue 645 — Article · Topics: Graphics, Media & Games · Xcode
  **Published:** `26th January 2024`
  **NeKI brief:** Examines I’ve been working on creating new Muse onboarding and tutorial videos, and I’m using my HandShadows Swift package to show the gestures visually during the …. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [📝 Platform-specific release notes with Xcode Cloud](https://www.finnvoorhees.com/words/platform-specific-release-notes-with-xcode-cloud) — iOS CI Newsletter · Issue 33 — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem · Xcode
  **Published:** `2024-01-14T00:00:00.000Z`
  **NeKI brief:** Summarises Platform-specific release notes with Xcode Cloud for App Distribution & Store Operations and Apple Platform Ecosystem. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Multiliner](https://github.com/aheze/Multiliner) — iOS Dev Tools · 🔨 Micro, Mackup, Multiliner — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2024-01-04T15:45:44.353Z`
  **NeKI brief:** Provides the public source repository for Multiliner. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Xcode does not have access to your shell environment](https://www.jessesquires.com/blog/2023/12/06/xcode-shell-env) — iOS Dev Weekly · Issue 640 — Article · Topics: Xcode
  **Published:** `15th December 2023`
  **NeKI brief:** This post from Jesse Squires is a helpful reminder that Xcode can’t access your environment, but there’s one more thing I would have added to the post that I’ll mention here. Don’t forget you can still set environment variables from your project’s scheme…
- [App Localizations](https://www.youtube.com/watch?v=kbgNL7VrQPo) — SwiftUI Weekly · SwiftUI Weekly - Issue #170 — Video · Topics: Graphics, Media & Games · Localization · Swift
  **Published:** `2023-12-11T13:23:19.560Z`
  **NeKI brief:** Demonstrates localizing a SwiftUI app with Xcode 15 String Catalogs, including the workflow for translating strings across languages. Useful when replacing scattered localization files with catalog-driven review and export in a modern project.
- [📹 Free Xcode Cloud course on Youtube](https://www.youtube.com/playlist?list=PLVauIwpFOVbCi4ZRVH38PmmMdsg1RmODD%3Futm_campaign%3DiOS+CI+Newsletter%26utm_medium%3Dweb%26utm_source%3DiOS+CI+Newsletter+Issue+30%26utm_content%3Ddec_03_23) — iOS CI Newsletter · Issue 30 — Video · Topics: Developer Community & Business · Xcode
  **Published:** `2023-12-03T00:00:00.000Z`
  **NeKI brief:** Records Free Xcode Cloud course on Youtube as a visual walkthrough relevant to Developer Community & Business and Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [The complete guide to Swift development in Neovim](https://wojciechkulik.pl/ios/the-complete-guide-to-ios-macos-development-in-neovim) — iOS Dev Weekly · Issue 636 — Article · Topics: macOS & AppKit · Swift · Xcode
  **Published:** `17th November 2023`
  **NeKI brief:** Presents the complete guide to swift development in neovim for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Missing Xcode run test buttons](https://paul-samuels.com/blog/2023/10/24/missing-xcode-run-test-buttons) — iOS Dev Weekly · Issue 635 — Article · Topics: Testing · Xcode
  **Published:** `10th November 2023`
  **NeKI brief:** Troubleshoots missing Xcode Run and Test controls by tracing scheme and project configuration, a focused diagnostic checklist for broken local test workflows.
- [RocketSim](https://www.rocketsim.app/) — iOS Dev Tools · 🔨 RocketSim, SwiftMessages, Dash — Article · Topics: Xcode
  **Published:** `2023-11-02T14:15:02.032Z`
  **NeKI brief:** RocketSim extends Xcode Simulator workflows with recordings, screenshots, UI inspection, network monitoring, and accessibility-oriented tooling. Use it when repetitive manual simulator evidence gathering is slowing development, while keeping its project integration scoped.
- [🪠 Automated memory leak detection on CI/CD](https://levelup.gitconnected.com/automating-memory-leak-detection-with-ci-integration-for-ios-380f08a55f0b) — iOS CI Newsletter · Issue 27 — Article · Topics: CI/CD & Automation · Developer Tools · Xcode
  **Published:** `2023-10-22T00:00:00.000Z`
  **NeKI brief:** Examines Automating Memory Leak Detection with CI Integration for iOSA solution to automate memory leak detection in… in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Working With XcodeKit <> SwiftLeeds](https://digitalbunker.dev/swift-leeds-working-with-xcodekit) — Fatbobman’s Swift Weekly · Issue 2 — Article · Topics: Spatial Computing · Swift · Xcode
  **Published:** `2023-10-16T22:30:04.937Z`
  **NeKI brief:** Shows integrating XcodeKit source-editor extensions through `XCSourceEditorCommand`. Follow it when automating source transformations inside Xcode and deciding which editor context, selection, and completion behavior the extension must handle.
- [Interoperability: Swift’s Super Power](https://speakinginswift.substack.com/p/interoperability-swifts-super-power) — Fatbobman’s Swift Weekly · Issue 2 — Article · Topics: Foundation & Data Formats · Swift · Xcode
  **Published:** `2023-10-16T22:30:04.937Z`
  **NeKI brief:** A Speaking in Swift essay explores interoperability as one of Swift's defining strengths. Follow it for community perspective on bridging and adoption, then verify compiler, ABI, and framework specifics independently.
- [Mastering Xcode Previews: Show, Edit, and Preview SwiftUI Code](https://www.swiftyplace.com/blog/xcode-previews-with-swiftui-and-uikit) — SwiftUI Weekly · SwiftUI Weekly - Issue #164 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2023-10-16T11:29:03.902Z`
  **NeKI brief:** Demonstrates Xcode Previews for SwiftUI views and UIKit components, including preview setup and editing workflow. Useful for shortening visual feedback loops when screens combine representables, legacy views, and new SwiftUI code.
- [Configuring VSCode](https://www.bryanbraun.com/2023/08/10/things-i-wish-someone-would-have-told-me-about-configuring-vscode) — iOS Dev Weekly · Issue 631 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `13th October 2023`
  **NeKI brief:** Presents configuring vscode for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SwiftFormat Automation](https://www.codewithkasetti.com/posts/swiftformat_integration_automation) — iOS Dev Weekly · Issue 630 — Article · Topics: Swift · Xcode
  **Published:** `6th October 2023`
  **NeKI brief:** Presents swiftformat automation for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [The Future of Accessing User Location in SwiftUI](https://holyswift.app/the-new-way-to-get-current-user-location-in-swiftu-tutorial) — SwiftUI Weekly · SwiftUI Weekly - Issue #162 — Tutorial · Topics: Concurrency · Swift · SwiftUI
  **Published:** `2023-10-02T11:07:38.791Z`
  **NeKI brief:** Explains Apple “recently” launched the async/await and a lot of old APIs are migrating to this new way of receiving asynchronous updates. Apple then released the AsyncSequence which is a way to continuously listen to an async str Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Swift 5.9 Released](https://www.swift.org/blog/swift-5.9-released) — iOS Dev Weekly · Issue 628 — Article · Topics: Swift · Xcode
  **Published:** `22nd September 2023`
  **NeKI brief:** Summarises Read the blog post to see what's new for Macros & Metaprogramming and Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [RemafoX](https://remafox.app/) — iOS Dev Tools · Introducing RemafoX, Statused, I18n Studio — Article · Topics: Localization · Xcode
  **Published:** `2023-09-21T12:20:19.663Z`
  **NeKI brief:** RemafoX is a macOS utility or developer product page. Follow it for the concrete workflow and integration surface described there, while requiring current documentation before relying on its technical behavior.
- [ExampleKit](https://forums.swift.org/t/in-app-libraries-for-swift-playgrounds-on-ipad/67241) — iOS Dev Weekly · Issue 627 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `15th September 2023`
  **NeKI brief:** Presents examplekit for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [project](https://github.com/toph42/ExampleKit) — iOS Dev Weekly · Issue 627 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `15th September 2023`
  **NeKI brief:** Provides the ExampleKit source for embedding Swift libraries in iPad Swift Playgrounds; inspect its package layout when sharing reusable code with playground-based clients.
- [AspirinShot](https://github.com/goodwhale/AspirinShot) — iOS Dev Tools · Introducing iOS Security Suite, AspirinShot, Arkana — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **Published:** `2023-09-14T12:30:13.346Z`
  **NeKI brief:** AspirinShot is a GitHub project for capturing or processing screenshots. Follow its README and source for concrete image-capture and output behavior, while checking supported platforms and automation constraints.
- [⚡️ ETTrace: Faster performance debugging](https://swiftrocks.com/faster-performance-debugging-with-ettrace) — iOS CI Newsletter · Issue 24 — Article · Topics: Developer Tools · Performance · Swift
  **Published:** `2023-09-10T00:00:00.000Z`
  **NeKI brief:** Examines ETTrace: Faster performance debugging in the context of Developer Tools and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [NYSwifty 2023: Getting started with Xcode Cloud](https://www.youtube.com/watch?v=5Xf5ihKvogs%3Futm_campaign%3DiOS+CI+Newsletter%26utm_medium%3Dweb%26utm_source%3DiOS+CI+Newsletter+Issue+23%26utm_content%3Daug_27_23) — iOS CI Newsletter · Issue 23 — Video · Topics: Objective-C & Cocoa · Swift · Xcode
  **Published:** `2023-08-27T00:00:00.000Z`
  **NeKI brief:** Records NYSwifty 2023: Getting started with Xcode Cloud as a visual walkthrough relevant to Objective-C & Cocoa and Swift. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [tip on filtering the Issue Navigator](https://xcode.tips/show-only-errors) — iOS Dev Weekly · Issue 624 — Article · Topics: Xcode
  **Published:** `25th August 2023`
  **NeKI brief:** It’s been a while since I wrote anything practical here, but Dominik Hauser’s recent tip on filtering the Issue Navigator inspired me to share a technique for navigating Xcode that saves me time.
- [Improve the build times of your SPM Packages and apps](https://mdb1.github.io/2023-08-18-improve-build-times-in-spm-packages-and-in-your-apps) — iOS Dev Weekly · Issue 624 — Article · Topics: Developer Tools · Swift · Xcode
  **Published:** `25th August 2023`
  **NeKI brief:** Explores Improve the build times of your SPM Packages and apps, focusing on this article from manu herrera has some great tips for. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Xcodes](https://www.xcodes.app/) — iOS Dev Tools · 🔨 Introducing OmniPrompt, Xcodes, Rollbar — Article · Topics: Xcode
  **Published:** `2023-08-24T13:00:52.825Z`
  **NeKI brief:** Xcodes provides tooling for downloading and managing Xcode versions. Follow its source and documentation for concrete toolchain-installation workflows, while checking signing, disk, and compatibility implications.
- [🔁 Chxcode: a tool to easily manage Xcode versions](https://github.com/klaaspieter/chxcode) — iOS CI Newsletter · Issue 22 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2023-08-13T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Chxcode: a tool to easily manage Xcode versions, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [an amazing article on using keyboard shortcuts to smartly open the correct version of Xcode](https://christianselig.com/2023/08/smartly-open-xcode) — iOS CI Newsletter · Issue 22 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `2023-08-13T00:00:00.000Z`
  **NeKI brief:** Examines an amazing article on using keyboard shortcuts to smartly open the correct version of Xcode in the context of Hardware & Devices and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Xcode Search Scopes](https://xcode.tips/search-scopes) — iOS Dev Weekly · Issue 621 — Article · Topics: Objective-C & Cocoa · Swift · Xcode
  **Published:** `4th August 2023`
  **NeKI brief:** Explores Xcode Search Scopes, focusing on i’m a fan of the xcode feature in this latest. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [🔐 How to pass environment variables to Xcode from the CI](https://testableapple.com/xctest-credentials-management) — iOS CI Newsletter · Issue 21 — Article · Topics: Developer Career & Practice · Testing · Xcode
  **Published:** `2023-07-31T00:00:00.000Z`
  **NeKI brief:** Walks through how to pass environment variables to Xcode from the CI, with practical context for Developer Career & Practice and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [☁️ Xcode Cloud: Using swift packages that require authentication](https://blog.eidinger.info/using-swift-packages-with-authentication-in-xcode-cloud) — iOS CI Newsletter · Issue 20 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2023-07-16T00:00:00.000Z`
  **NeKI brief:** Examines Xcode Cloud: Using swift packages that require authentication in the context of Swift and Swift Package Manager. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [an article last year](https://blog.eidinger.info/xcode-133-supports-spm-binary-dependency-in-private-github-release) — iOS CI Newsletter · Issue 20 — Article · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `2023-07-16T00:00:00.000Z`
  **NeKI brief:** Examines an article last year in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧰 SDKs and Xcode’s version management](https://alexanderweiss.dev/blog/2023-07-04-appstore-connect-manage-app-version-and-build-number) — iOS CI Newsletter · Issue 20 — Article · Topics: App Distribution & Store Operations · Developer Career & Practice · Xcode
  **Published:** `2023-07-16T00:00:00.000Z`
  **NeKI brief:** Examines Beware of Xcode's automatic version management in the context of App Distribution & Store Operations and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Where are Xcode bookmarks stored?](https://www.jessesquires.com/blog/2023/07/11/where-are-xcode-bookmarks-stored) — iOS Dev Weekly · Issue 618 — Article · Topics: Xcode
  **Published:** `14th July 2023`
  **NeKI brief:** Presents Where are Xcode bookmarks stored?, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Hotfixing widgets for iOS 17: containerBackground + padding](https://nemecek.be/blog/192/hotfixing-widgets-for-ios-17-containerbackground-padding) — SwiftUI Weekly · SwiftUI Weekly - Issue #150 — Article · Topics: Xcode
  **Published:** `2023-07-10T08:48:10.425Z`
  **NeKI brief:** Explains If you built your app that has Home Screen widgets with Xcode 15 you might notice they are broken now. Apple has introduced some big changes to widgets that you need to take into account. One issue is that instead of you Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Beware of Xcode's automatic version management](https://alexanderweiss.dev/blog/2023-07-04-appstore-connect-manage-app-version-and-build-number?ref=ioscodereview.com) — iOS Code Review · Issue 52 — Article · Topics: App Distribution & Store Operations · Developer Career & Practice · Xcode
  **Published:** `2023-07-06T18:35:01.000Z`
  **NeKI brief:** Examines Beware of Xcode's automatic version management in the context of App Distribution & Store Operations and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [osstatus.com](https://www.osstatus.com/search/results?platform=all&framework=all&search=12&ref=ioscodereview.com) — iOS Code Review · Issue 52 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `2023-07-06T18:35:01.000Z`
  **NeKI brief:** Examines osstatus.com in the context of Objective-C & Cocoa and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔨 Modifying Xcode project files programmatically](https://testableapple.com/managing-xcode-project-files-programmatically) — iOS CI Newsletter · Issue 19 — Article · Topics: Testing · Xcode
  **Published:** `2023-07-02T00:00:00.000Z`
  **NeKI brief:** Examines Modifying Xcode project files programmatically in the context of Testing and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [have created a Swift version of Xcodeproj](https://github.com/tuist/XcodeProj) — iOS CI Newsletter · Issue 19 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2023-07-02T00:00:00.000Z`
  **NeKI brief:** Examines xcodeproj, focusing on back in issue 362 i linked to xcodegen, a way to generate your project files with yaml. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [On skipping tests](https://www.wwdcnotes.com/notes/wwdc20/10164?ref=ioscodereview.com) — iOS Code Review · Issue 51 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `2023-06-22T13:14:57.000Z`
  **NeKI brief:** Examines On skipping tests in the context of Apple Platform Ecosystem and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✍️ Fastlane 2.213.0: Run Xcode 14.3 with Rosetta](https://github.com/fastlane/fastlane/releases/tag/2.213.0) — iOS CI Newsletter · Issue 18 — Source repository · Topics: CI/CD & Automation · Developer Tools · Xcode
  **Published:** `2023-06-18T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Fastlane 2.213.0: Run Xcode 14.3 with Rosetta, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [this article](https://www.roger.ml/p/run-xcodebuild-using-rosetta-xcode-14-3) — iOS CI Newsletter · Issue 18 — Article · Topics: CI/CD & Automation · Xcode
  **Published:** `2023-06-18T00:00:00.000Z`
  **NeKI brief:** Examines this article in the context of CI/CD & Automation and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Copilot for Xcode - Integrated AI Code Assistance](https://github.com/pointfreeco/swiftui-navigation) — iOS Dev Tools · 🔨 Swift Power Unleashed & More AI — Source repository · Topics: AI Development · Developer Tools · Xcode
  **Published:** `2023-06-08T13:48:24.016Z`
  **NeKI brief:** Provides the source and change history for GitHub - pointfreeco/swiftui-navigation: Tools for making SwiftUI navigation simpler, more ergonomic and more…, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [XcodeGen - Swift-based Automation with Command Line Ease](https://github.com/hmlongco/Factory) — iOS Dev Tools · 🔨 Xcode Mastery & Updated Strategy? — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2023-06-01T12:01:55.488Z`
  **NeKI brief:** Factory is a Swift dependency-injection container using property wrappers and scoped registrations for SwiftUI and UIKit. Use it when dependency overrides must be concise in previews and tests, while keeping registration ownership visible.
- [Apple Intelligence](https://bitsplitting.org/2023/05/25/apple-intelligence) — iOS Dev Weekly · Issue 611 — Article · Topics: AI Development · Xcode
  **Published:** `26th May 2023`
  **NeKI brief:** Explores Apple Intelligence, focusing on if, and it’s a huge if, apple announces anything related to ai in xcode, this is how they’ll do it. i’d also. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [🏛️ Getting your app ready for Apple silicon](https://bitrise.io/blog/post/transitioning-your-mobile-apps-from-intel-to-apple-silicon) — iOS CI Newsletter · Issue 16 — Article · Topics: Personal Essays · Xcode
  **Published:** `2023-05-21T00:00:00.000Z`
  **NeKI brief:** Examines Getting your app ready for Apple silicon in the context of Personal Essays and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🆕 GitHub Actions: macOS 13 available!](https://github.blog/changelog/2023-04-24-github-actions-macos-13-is-now-available) — iOS CI Newsletter · Issue 15 — Article · Topics: Developer Tools · macOS & AppKit · Personal Essays
  **Published:** `2023-05-07T00:00:00.000Z`
  **NeKI brief:** Examines GitHub Actions: macOS 13 available! in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Copilot for Xcode Works Okay](https://christiantietze.de/posts/2023/04/copilot-for-xcode-works) — iOS Dev Weekly · Issue 605 — Article · Topics: AI Development · Xcode
  **Published:** `14th April 2023`
  **NeKI brief:** Explores Copilot for Xcode Works Okay, focusing on talking of copilot, christian tietze tried it, too. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Filter Xcode’s Project Navigator to only show modified files](https://www.jessesquires.com/blog/2023/03/22/xcode-tip-filter-modified-files) — iOS Dev Weekly · Issue 605 — Article · Topics: Developer Tools · Xcode
  **Published:** `14th April 2023`
  **NeKI brief:** Examines Large Xcode projects can be difficult to navigate, especially when you are making a large change across a large number of files. Depending on how your projec. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift 5.8 Released](https://www.swift.org/blog/swift-5.8-released) — iOS Dev Weekly · Issue 603 — Article · Topics: Apple Platform Ecosystem · Swift · Swift Package Manager
  **Published:** `31st March 2023`
  **NeKI brief:** Presents a concrete implementation of Swift 5.8 Released!. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [✨ Using GitHub Actions to create PRs automatically](https://github.com/SwiftPackageIndex/PackageList/blob/main/.github/workflows/issues.yml) — iOS CI Newsletter · Issue 12 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `2023-03-26T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Using GitHub Actions to create PRs automatically, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [GitHub webhooks](https://docs.github.com/en/webhooks-and-events/webhooks/about-webhooks) — iOS CI Newsletter · Issue 12 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2023-03-26T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for GitHub webhooks, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [release of Fastlane 2.211.0](https://github.com/fastlane/fastlane/releases/tag/2.211.0) — iOS CI Newsletter · Issue 11 — Source repository · Topics: CI/CD & Automation · Developer Tools · Xcode
  **Published:** `2023-03-12T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for release of Fastlane 2.211.0, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [version 1.3.0](https://github.com/RobotsAndPencils/xcodes/releases/tag/1.3.0) — iOS CI Newsletter · Issue 11 — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Xcode
  **Published:** `2023-03-12T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for version 1.3.0, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [☁️ Manny’s Xcode Cloud setup](https://actuallyzach.com/blog/xcodeCloudWorkflow) — iOS CI Newsletter · Issue 11 — Article · Topics: Xcode
  **Published:** `2023-03-12T00:00:00.000Z`
  **NeKI brief:** Examines Manny’s Xcode Cloud setup in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift 5.9 Release Process](https://forums.swift.org/t/swift-5-9-release-process/63557) — iOS Dev Weekly · Issue 600 — Article · Topics: Apple Platform Ecosystem · Swift · Xcode
  **Published:** `10th March 2023`
  **NeKI brief:** Explores Swift 5.9 Release Process, focusing on talking of new swift versions, i think this is the. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Filtering debugger output in Xcode](https://www.jessesquires.com/blog/2023/03/02/xcode-tip-filter-console) — iOS Dev Weekly · Issue 600 — Article · Topics: Developer Tools · Xcode
  **Published:** `10th March 2023`
  **NeKI brief:** Examines When debugging a large project in Xcode that a large team works on, the console can get quite busy. Logs are everywhere! It can be difficult to sift through. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Source and font download](http://sensi.org/~svo/glasstty) — iOS Dev Weekly · Issue 599 — Article · Topics: Combine & Reactive Programming · Developer Tools · Xcode
  **Published:** `3rd March 2023`
  **NeKI brief:** Examines VT220 TrueType font. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Xcode Header Template for Swift PackagesIf you use Swift Package, there are 2 pesky problems whenever you create a new file.@samwize](https://samwize.com/2023/02/28/xcode-header-template-for-swift-packages?ref=ioscodereview.com) — iOS Code Review · Issue 44 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2023-03-02T12:48:03.000Z`
  **NeKI brief:** Examines Xcode Header Template for Swift PackagesIf you use Swift Package, there are 2 pesky problems whenever you… in the context of Swift and Swift Package Manager. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Sharing Xcode breakpoints across projects](https://www.jessesquires.com/blog/2023/02/21/xcode-tip-sharing-breakpoints) — iOS Dev Weekly · Issue 598 — Article · Topics: Xcode
  **Published:** `24th February 2023`
  **NeKI brief:** Examines In my previous post, I explained how to use symbolic breakpoints to discover when view controllers load their views into memory. Often breakpoints are specif. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Introducing EditKit Pro](https://digitalbunker.dev/editkit-pro) — iOS Dev Weekly · Issue 597 — Article · Topics: Developer Tools · Xcode
  **Published:** `17th February 2023`
  **NeKI brief:** Explores Introducing EditKit Pro, focusing on it’s been a while since i saw a new xcode. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [What's new in Swift - a refresher](https://www.swiftwithvincent.com/blog/discover-some-new-features-of-swift-5-7?ref=ioscodereview.com) — iOS Code Review · Issue 43 — Article · Topics: Swift · Xcode
  **Published:** `2023-02-14T12:18:23.000Z`
  **NeKI brief:** Summarises What's new in Swift - a refresher for Swift and Xcode. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [appstoreconnect-swift-sdk](https://github.com/AvdLee/appstoreconnect-swift-sdk) — iOS CI Newsletter · Issue 9 — Source repository · Topics: App Distribution & Store Operations · Swift · Xcode
  **Published:** `2023-02-12T00:00:00.000Z`
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Improving linting speed](https://github.com/steven851007/SwiftLint_build_phase_example?ref=ioscodereview.com) — iOS Code Review · Issue 42 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2023-02-02T14:07:19.000Z`
  **NeKI brief:** Provides the source and change history for Improving linting speed, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Swift package resolution and data usage](https://christiantietze.de/posts/2023/01/xcode-requires-data-connection-for-swift-package-resolution) — iOS CI Newsletter · Issue 8 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `2023-01-29T00:00:00.000Z`
  **NeKI brief:** Examines Swift package resolution and data usage in the context of Swift and Swift Package Manager. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Testing Swift command-line tools](https://blog.eidinger.info/test-your-command-line-tool-in-xcode) — iOS CI Newsletter · Issue 7 — Article · Topics: Objective-C & Cocoa · Swift · Testing
  **Published:** `2023-01-15T00:00:00.000Z`
  **NeKI brief:** Examines Testing Swift command-line tools in the context of Objective-C & Cocoa and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Auto-Completion Improvements in Xcode 14](https://www.netguru.com/blog/auto-completion-feature-improvements-in-xcode-14) — iOS Dev Weekly · Issue 591 — Article · Topics: Xcode
  **Published:** `6th January 2023`
  **NeKI brief:** It’s hard to notice features like code completion getting better over time. The more they do what’s appropriate, or you want them to do, the less you notice how good they are, so I enjoyed this post from Sebastian Wojciechowski highlighting all the new…
- [Find Problematic Auto Layout Constraints](https://xcode.tips/find-problematic-constraint) — iOS Dev Weekly · Issue 591 — Article · Topics: Systems Programming · Xcode
  **Published:** `6th January 2023`
  **NeKI brief:** If you’re anything like me, you probably don’t spend much time thinking about linkers anymore, but that doesn’t mean there’s no innovation happening in this essential part of every build! I enjoyed reading Michael Eisel’s words about lld as a nice change of…
- [Interactive Previews for your SwiftUI views](https://peterfriese.dev/posts/swiftui-previews-interactive) — iOS Dev Weekly · Issue 591 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `6th January 2023`
  **NeKI brief:** Shows interactive SwiftUI previews with mutable state and realistic user flows. Useful for exercising editing, selection, and navigation behavior in preview-driven development before writing a full UI test.
- [what](https://github.com/uliwitness/AppKitForClassic) — iOS Dev Weekly · Issue 590 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `30th December 2022`
  **NeKI brief:** Explores what, focusing on are you looking for work? there are many exciting opportunities to work with all kinds of companies over on ios dev jobs.. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Improve Debug Output](https://xcode.tips/improve-debug-output) — iOS Dev Weekly · Issue 589 — Article · Topics: Xcode
  **Published:** `16th December 2022`
  **NeKI brief:** Explores Improve Debug Output, focusing on this is a good tip from dominik hauser. these should be different colours by default. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [write up a guide](https://www.swiftdevjournal.com/replace-swift-print-statements-with-xcode-breakpoint-actions) — iOS Dev Weekly · Issue 589 — Article · Topics: Swift · Xcode
  **Published:** `16th December 2022`
  **NeKI brief:** Explores write up a guide, focusing on oh, and if you’re not familiar with breakpoint output, mark szymczyk happened to write up a guide this week, too. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Understanding XCConfig files](https://www.danijelavrzan.com/posts/2022/11/xcode-configuration) — iOS CI Newsletter · Issue 4 — Article · Topics: Xcode
  **Published:** `2022-12-04T00:00:00.000Z`
  **NeKI brief:** Explores How to manage build settings using Xcode configuration files, focusing on are you using xcconfig files? whenever i link to an. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [xcconfig files](https://www.danijelavrzan.com/posts/2022/11/xcode-configuration?ref=ioscodereview.com) — iOS Code Review · Issue 38 — Article · Topics: Xcode
  **Published:** `2022-12-01T13:37:36.000Z`
  **NeKI brief:** Explores How to manage build settings using Xcode configuration files, focusing on are you using xcconfig files? whenever i link to an. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Development Assets in Xcode to enrich SwiftUI Previews](https://www.avanderlee.com/xcode/development-assets-preview-catalog?ref=ioscodereview.com) — iOS Code Review · Issue 38 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2022-12-01T13:37:36.000Z`
  **NeKI brief:** Shows development asset catalogs providing preview-only resources and sample data without shipping them in production. This keeps SwiftUI previews rich while controlling bundle contents.
- [How Xcode 14 can increase your app size](https://www.emergetools.com/blog/posts/how-xcode14-unintentionally-increases-app-size) — iOS CI Newsletter · Issue 3 — Article · Topics: Xcode
  **Published:** `2022-11-20T00:00:00.000Z`
  **NeKI brief:** Examines How Xcode 14 can increase your app size in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [SwiftInfo](https://github.com/rockbruno/SwiftInfo/blob/master/Sources/SwiftInfoCore/Providers/IPASizeProvider.swift) — iOS CI Newsletter · Issue 3 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `2022-11-20T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for SwiftInfo, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Fixing code signing issues on Xcode 14](https://blog.codemagic.io/code-signing-issues-in-xcode-14-and-how-to-fix-them) — iOS CI Newsletter · Issue 3 — Article · Topics: App Distribution & Store Operations · Xcode
  **Published:** `2022-11-20T00:00:00.000Z`
  **NeKI brief:** Examines Fixing code signing issues on Xcode 14 in the context of App Distribution & Store Operations and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Codelime](https://onmyway133.com/codelime?ref=ioscodereview.com) — iOS Code Review · Issue 37 — Article · Topics: Graphics, Media & Games · Xcode
  **Published:** `2022-11-18T11:51:59.000Z`
  **NeKI brief:** Examines Codelime in the context of Concurrency and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [integration with DocC](https://github.com/apple/swift-evolution/blob/main/proposals/0356-swift-snippets.md) — iOS Dev Weekly · Issue 585 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `18th November 2022`
  **NeKI brief:** Explores integration with DocC, focusing on the article discusses don’t link to swift evolution proposals often,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Managing Xcode Downloads](https://furbo.org/2022/11/09/managing-xcode-downloads) — iOS Dev Weekly · Issue 584 — Article · Topics: Xcode
  **Published:** `11th November 2022`
  **NeKI brief:** Presents Managing Xcode Downloads, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [How to regenerate Xcode managed provisioning profiles](https://lapcatsoftware.com/articles/provisioning.html) — iOS CI Newsletter · Issue 2 — Article · Topics: App Distribution & Store Operations · Performance · Xcode
  **Published:** `2022-11-06T00:00:00.000Z`
  **NeKI brief:** Walks through how to regenerate Xcode managed provisioning profiles, with practical context for App Distribution & Store Operations and Performance. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Secret Management on iOS - NSHipster](https://nshipster.com/secrets?ref=ioscodereview.com) — iOS Code Review · Issue 36 — Article · Topics: Developer Career & Practice
  **Published:** `2022-11-04T13:07:52.000Z`
  **NeKI brief:** Discusses managing secrets in iOS projects and the risks of embedding credentials in app binaries. Use it to route Keychain, build configuration, and server-mediated secret handling decisions.
- [Update fastlane on your CI! 🚀](https://github.com/fastlane/fastlane/releases/tag/2.210.0) — iOS CI Newsletter · Issue 1 — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **Published:** `2022-10-23T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Update fastlane on your CI! 🚀, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [deliver](https://docs.fastlane.tools/actions/deliver) — iOS CI Newsletter · Issue 1 — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **Published:** `2022-10-23T00:00:00.000Z`
  **NeKI brief:** Examines deliver in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [pilot](http://docs.fastlane.tools/actions/pilot) — iOS CI Newsletter · Issue 1 — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **Published:** `2022-10-23T00:00:00.000Z`
  **NeKI brief:** Examines pilot in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [iTMSTransporter command line tool](https://github.com/fastlane/fastlane/issues/20371) — iOS CI Newsletter · Issue 1 — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **Published:** `2022-10-23T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for iTMSTransporter command line tool, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [Introducing ReMafoX](https://www.fline.dev/introducing-remafox-easy-app-localization) — iOS Dev Weekly · Issue 580 — Article · Topics: Localization · Xcode
  **Published:** `14th October 2022`
  **NeKI brief:** Explores Introducing ReMafoX, focusing on this new localisation tool from cihat gündüz looks great. as with any tool that tries to integrate with xcode, setup is a. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Enabling Concurrency warnings in Xcode 14](https://www.donnywals.com/enabling-concurrency-warnings-in-xcode-14) — iOS Dev Weekly · Issue 576 — Article · Topics: Concurrency · Xcode
  **Published:** `16th September 2022`
  **NeKI brief:** Explores Enabling Concurrency warnings in Xcode 14, focusing on the first sentence of this post from donny wals says it all, really. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Xcode’s refactoring options for async/await](https://blog.eidinger.info/xcodes-refactoring-options-for-asyncawait) — iOS Dev Weekly · Issue 574 — Article · Topics: Concurrency · Objective-C & Cocoa · Xcode
  **Published:** `2nd September 2022`
  **NeKI brief:** Explores Xcode’s refactoring options for async/await, focusing on is anyone else guilty of only using the xcode refactoring menu for rename…?. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Stop Xcode 14 betas draining your battery](https://blog.nihongo-app.com/stop-xcode-14-beta-from-pegging-cpu) — iOS Dev Weekly · Issue 573 — Article · Topics: Testing · Xcode
  **Published:** `26th August 2022`
  **NeKI brief:** Explores Stop Xcode 14 betas draining your battery, focusing on have you noticed your ios simulator slowing down or taking. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [SwiftUI Gauges](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3VzZXlvdXJsb2FmLmNvbS9ibG9nL3N3aWZ0dWktZ2F1Z2VzLz91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6ImZjNWNiNzAxLTM3ZDctNGExYy1iNWZlLTBmNzYwM2M3MTQ1ZiIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiJjYTVlZjAwNi1iM2VjLTQ3MmYtYjQ4MS0yMjM3ZWIxODZmYzciLCJpYXQiOjE2NzQwNjI1NTcuOTg1LCJpc3MiOiJvcmNoaWQifQ.HU7SGDICNKuXQYH6V01lTZJxlcDAqjWNWJY5a6f0utc) — SwiftUI Weekly · SwiftUI Weekly - Issue #111 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2022-08-01T20:26:06.000Z`
  **NeKI brief:** Introduces SwiftUI Gauge for progress and range values, useful for choosing a semantic control whose style can vary independently from measurement state.
- [wrote a simple tutorial covering this feature](https://finestructure.co/blog/2022/6/9/trying-new-swift-features-on-linux-via-vs-code-dev-containers) — iOS Dev Weekly · Issue 569 — Tutorial · Topics: Developer Community & Business · Product Design · Swift
  **Published:** `29th July 2022`
  **NeKI brief:** Explores wrote a simple tutorial covering this feature, focusing on of course, xcode also supports all these features! so why. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Open your terminal from Xcode](https://blog.eidinger.info/open-your-terminal-from-xcode) — iOS Dev Weekly · Issue 567 — Article · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `15th July 2022`
  **NeKI brief:** Presents Open your terminal from Xcode, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Jercy’s Awesome Xcode Behaviors repository](https://github.com/JeaSungLEE/Awesome-Xcode-Behaviors) — iOS Dev Weekly · Issue 567 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `15th July 2022`
  **NeKI brief:** I hadn’t ever used a Custom Behaviour before reading this post from Marco Eidinger that covers some useful behaviour scripts from Jercy’s Awesome Xcode Behaviors repository. I instantly wanted to use the “Open in Terminal” script, but it didn’t behave quite…
- [Swift language announcements from WWDC22](https://www.swift.org/blog/swift-language-updates-from-wwdc22) — iOS Dev Weekly · Issue 566 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `8th July 2022`
  **NeKI brief:** Explores Swift language announcements from WWDC22, focusing on it’s easy to get distracted by all the swiftui, uikit. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [X-SwiftFormat](https://github.com/ruiaureliano/X-SwiftFormat) — iOS Dev Weekly · Issue 565 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `1st July 2022`
  **NeKI brief:** Examines X-SwiftFormat, focusing on will xcode ever support native integration with swift-format? if i had to guess, i’d say it will but that it’s unlikely…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Accelerate Your iOS DevOps with Granular VM Control in Orka](https://www.macstadium.com/orka) — iOS Dev Weekly · Issue 564 — Article · Topics: Xcode
  **Published:** `24th June 2022`
  **NeKI brief:** Explores Accelerate Your iOS DevOps with Granular VM Control in Orka, focusing on orka 2.0 is now available and includes support for macos. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Swift Package Plugins and Xcode 14](https://blog.eidinger.info/xcode-integration-of-swift-package-plugins-in-xcode-14) — iOS Dev Weekly · Issue 563 — Tutorial · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `17th June 2022`
  **NeKI brief:** Explores Swift Package Plugins and Xcode 14, focusing on the article discusses wasn’t expecting apple to turn around and. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [#unavailable](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html?ref=ioscodereview.com) — iOS Code Review · Issue 25 — Article · Topics: Cross-Platform & Web · Swift · Xcode
  **Published:** `2022-06-16T10:30:01.000Z`
  **NeKI brief:** Examines #unavailable in the context of Cross-Platform & Web and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Looking into Xcode 14 beta](https://augmentedcode.io/2022/06/07/looking-into-xcode-14-beta-1) — iOS Dev Weekly · Issue 562 — Article · Topics: Xcode
  **Published:** `10th June 2022`
  **NeKI brief:** Examines It is a WWDC week and the first day is over. I am eager to see what Xcode 14 is about to bring and therefore let’s dive into Xcode’s release notes where I pick out some. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [some good tips](https://kernelpanic.me/2022/06/06/running-macos-ventura-as-a-vm) — iOS Dev Weekly · Issue 562 — Article · Topics: macOS & AppKit · Objective-C & Cocoa · Personal Essays
  **Published:** `10th June 2022`
  **NeKI brief:** Examines While Xcode 14 runs perfectly well on macOS Monterey, if you want to play with all the features, you’ll need runtime support which is only¹ available if you’re running the new macOS Ventura beta. This Twitter thread from Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [quick guide](https://paulpeelen.com/GettingStartedWithXcodeCloud) — iOS Dev Weekly · Issue 562 — Article · Topics: Personal Essays · Xcode
  **Published:** `10th June 2022`
  **NeKI brief:** Presents quick guide, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Project wide refactoring for if let](https://dev.to/vibrazy/if-let-shorthand-project-wide-refactoring-using-xcode-regex-search-replace-enh) — iOS Dev Weekly · Issue 562 — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **Published:** `10th June 2022`
  **NeKI brief:** Explores Project wide refactoring for if let, focusing on if you’re already fully switched over to swift 5.7. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Guides in Interface Builder](https://xcode.tips/ib-guides) — iOS Dev Weekly · Issue 561 — Article · Topics: Personal Essays · Xcode
  **Published:** `3rd June 2022`
  **NeKI brief:** Explores Guides in Interface Builder, focusing on if you’ve travelled to cupertino, i hope you have a. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [A gitattributes template for Xcode projects](https://samwize.com/2022/05/27/gitattributes-templatefor-xcode-projects) — iOS Dev Weekly · Issue 561 — Article · Topics: Developer Tools · Xcode
  **Published:** `3rd June 2022`
  **NeKI brief:** Examines A gitattributes template for Xcode projects, specifying how files are to be diff and merged for pbxproj file format. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift Bundler v2](https://forums.swift.org/t/swift-bundler-create-macos-apps-with-swiftpm-instead-of-xcodeprojs/56790) — iOS Dev Weekly · Issue 555 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `22nd April 2022`
  **NeKI brief:** Explores Swift Bundler v2, focusing on talking of doing a great job at informing people of. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [UINavigationBar changes in iOS 13](https://sarunw.com/posts/uinavigationbar-changes-in-ios13?ref=ioscodereview.com) — iOS Code Review · Issue 20 — Article · Topics: UIKit
  **Published:** `2022-04-07T10:47:31.000Z`
  **NeKI brief:** Details iOS 13 UINavigationBar appearance changes and the new appearance APIs. Follow it when a navigation bar unexpectedly changes styling after deployment and you need deterministic standard, compact, and scroll-edge configuration.
- [Xcodes.app](https://github.com/RobotsAndPencils/XcodesApp) — iOS Dev Weekly · Issue 552 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `1st April 2022`
  **NeKI brief:** Explores Xcodes.app, focusing on the last time i mentioned xcodes, i was still using xcinfo. that changed recently with some fantastic improvements to xcodes.app. especially in. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [latest release](https://github.com/RobotsAndPencils/XcodesApp/releases/tag/v1.3.1b11) — iOS Dev Weekly · Issue 552 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `1st April 2022`
  **NeKI brief:** Explores latest release, focusing on the last time i mentioned xcodes, i was still using xcinfo. that changed recently with some fantastic improvements to xcodes.app. especially in. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [tirelessly maintained since 2015](https://github.com/realm/SwiftLint/graphs/contributors) — iOS Dev Weekly · Issue 551 — Source repository · Topics: Developer Tools · Swift · Testing
  **Published:** `25th March 2022`
  **NeKI brief:** Explores tirelessly maintained since 2015, focusing on the article discusses don’t link to swiftlint enough in this. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Swift 5.6 Released](https://www.swift.org/blog/swift-5.6-released) — iOS Dev Weekly · Issue 550 — Article · Topics: Swift · Xcode
  **Published:** `18th March 2022`
  **NeKI brief:** Summarizes the Swift 5.6 release, including type-system changes and improved compiler interaction. It is useful historical context when tracing why a language feature or diagnostic changed, especially in codebases supporting multiple Xcode and Swift toolchains.
- [SE-0335](https://github.com/apple/swift-evolution/blob/main/proposals/0335-existential-any.md) — iOS Dev Weekly · Issue 550 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `18th March 2022`
  **NeKI brief:** Contains SE-0335, the proposal that makes existential type usage explicit with any. Consult it when modernizing protocol-typed APIs or interpreting Swift diagnostics, because it explains the language rationale, migration source changes, and intended semantic clarity.
- [Symboliser](https://briksoftware.com/products/symbolizer) — iOS Dev Weekly · Issue 550 — Article · Topics: Xcode
  **Published:** `18th March 2022`
  **NeKI brief:** The page covers “Symboliser” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Working with Xcode configuration files](https://tanaschita.com/20220221-xcode-configuration-files) — iOS Dev Weekly · Issue 547 — Article · Topics: Xcode
  **Published:** `25th February 2022`
  **NeKI brief:** Examines Learn how to manage different iOS build environments with .xcconfig files. Set up debug, staging, and release configurations, read values from Info.plist, and work with inherited v. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [New SwiftUI documentation in Xcode 13.3 Beta 1](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5maXZlc3RhcnMuYmxvZy9hcnRpY2xlcy94Y29kZS0xMy0zLWJldGEtMS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiI2YTk3ZmNmYy05ODYwLTRiNTMtYWM4MC1hZmVlNmZjMDRmMzAiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiOWE0OGI1ZTktMDA0Mi00Mzk0LTg2NzQtNzdkYzIxYjk4OTZiIiwiaWF0IjoxNjc0MDYyNjE2LjkxOSwiaXNzIjoib3JjaGlkIn0.-Ob0Ep6OEPjmpfFkATftfXOCFh4cvuOCmdXYvFRq2FU) — SwiftUI Weekly · SwiftUI Weekly - Issue #90 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2022-01-31T19:01:20.000Z`
  **NeKI brief:** Highlights the expanded SwiftUI documentation shipped with Xcode 13.3 beta, including API references and conceptual guidance. Useful for navigating framework changes and checking intended usage during SDK adoption.
- [Typos in Xcode – Never Again!](https://fbernutz.github.io/posts/2022-01-23-spelling-grammar-in-xcode?ref=ioscodereview.com) — iOS Code Review · Issue 15 — Article · Topics: Developer Tools · Xcode
  **Published:** `2022-01-27T11:57:44.000Z`
  **NeKI brief:** Examines Typos in Xcode – Never Again! in the context of Developer Tools and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [plugin for the Elgato Stream Deck](https://apps.elgato.com/plugins/org.danielkennett.xcode-streamdeck-plugin) — iOS Dev Weekly · Issue 541 — Article · Topics: Xcode
  **Published:** `14th January 2022`
  **NeKI brief:** Examines Add Xcode actions to your Stream Deck. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [made it available as open-source](https://github.com/iKenndac/xcode-streamdeck-plugin) — iOS Dev Weekly · Issue 541 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `14th January 2022`
  **NeKI brief:** Presents made it available as open-source, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [GitHub - russell-archer/StoreHelper](https://github.com/russell-archer/StoreHelper?ref=ioscodereview.com) — iOS Code Review · Issue 14 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2022-01-13T12:22:06.000Z`
  **NeKI brief:** Provides the source and change history for GitHub - russell-archer/StoreHelper, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [GitHub - russell-archer/IAPDemo](https://github.com/russell-archer/IAPDemo?ref=ioscodereview.com) — iOS Code Review · Issue 14 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **Published:** `2022-01-13T12:22:06.000Z`
  **NeKI brief:** Provides the source and change history for GitHub - russell-archer/IAPDemo, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [Automatically merging conflicts in Xcode project files](https://blog.kulman.sk/automatically-merge-xcode-project-conflicts) — iOS Dev Weekly · Issue 540 — Article · Topics: Xcode
  **Published:** `7th January 2022`
  **NeKI brief:** Explores Automatically merging conflicts in Xcode project files, focusing on the article discusses first linked to kintsugi last year in. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Using Xcode Cloud](https://blog.devgenius.io/xcode-cloud-automated-workflows-730277773c37) — iOS Dev Weekly · Issue 535 — Article · Topics: Xcode
  **Published:** `26th November 2021`
  **NeKI brief:** Explores Using Xcode Cloud, focusing on the article discusses finally got access to the xcode cloud. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [XCRemoteCache](https://engineering.atspotify.com/2021/11/16/introducing-xcremotecache-the-ios-remote-caching-tool-that-cut-our-clean-build-times-by-70) — iOS Dev Weekly · Issue 534 — Article · Topics: Xcode
  **Published:** `19th November 2021`
  **NeKI brief:** Explores XCRemoteCache, focusing on are there more ways to speed up a build than buying a new machine or enabling the new build system in xcode?. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [new extension API](http://github.com/raycast/extensions) — iOS Dev Weekly · Issue 531 — Source repository · Topics: Developer Community & Business · Developer Tools · Xcode
  **Published:** `29th October 2021`
  **NeKI brief:** Imagine being able to search and open recent Xcode projects, manage installed iOS simulators, and access developer documentation from one place. Sven Tiigi’s Raycast Xcode extension uses our new extension API to make all that possible. Of course, Raycast…
- [First time using Xcode Cloud](https://www.enekoalonso.com/articles/first-time-using-xcode-cloud) — iOS Dev Weekly · Issue 531 — Article · Topics: Xcode
  **Published:** `29th October 2021`
  **NeKI brief:** Examines Here I am, finally got access to Xcode Cloud, so let’s give it a shot and see how it works. I’ll be writing this post as I go, and learn how to use it. More. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Debugging on iOS 15 with Xcode 12](https://hybridcattt.com/blog/debugging-on-latest-ios-with-older-xcode) — iOS Dev Weekly · Issue 530 — Article · Topics: Developer Tools · Testing · Xcode
  **Published:** `22nd October 2021`
  **NeKI brief:** Explores Debugging on iOS 15 with Xcode 12, focusing on this time of year is always awkward with versions of. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [What’s new In Xcode 13 Source Editor?](https://blog.devgenius.io/whats-new-in-xcode-13-source-editor-c4b6cd8a7295) — iOS Dev Weekly · Issue 526 — Article · Topics: Swift · Xcode
  **Published:** `24th September 2021`
  **NeKI brief:** Explores What’s new In Xcode 13 Source Editor?, focusing on when xcode’s editor can understand the swift code you’ve written,. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Create compile time reminders in Xcode](https://recoursive.com/2021/09/14/create_compile_time_reminders) — iOS Dev Weekly · Issue 525 — Article · Topics: App Intents & System Surfaces · Swift · Xcode
  **Published:** `17th September 2021`
  **NeKI brief:** Explores Create compile time reminders in Xcode, focusing on this is a useful technique from robin kunde. think about. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [From Sketch to Xcode asset catalog](https://www.ralfebert.de/ios/appicon-sketch-to-xcode-asset-catalog) — iOS Dev Weekly · Issue 524 — Article · Topics: Xcode
  **Published:** `10th September 2021`
  **NeKI brief:** Explains From Sketch to Xcode asset catalog, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [SwiftUI Tools with SwiftPM](http://www.alwaysrightinstitute.com//tows) — iOS Dev Weekly · Issue 522 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `27th August 2021`
  **NeKI brief:** Explores SwiftUI Tools with SwiftPM, focusing on can you write a swiftui app without an xcode project? helge heß has a go. Follow it to assess the approach, its trade-offs, and where it fits in a current Swift or Apple-platform project.
- [Convincing Xcode to Map Vim Keys](https://bryce.co/xcode-vim-map) — iOS Dev Weekly · Issue 519 — Article · Topics: Xcode
  **Published:** `6th August 2021`
  **NeKI brief:** Shows how to map Vim-style keys inside Xcode and configure the editor for keyboard-driven work. Useful for tailoring local development workflows without changing project source or build behavior.
- [associated blog post](https://fabernovel.github.io/2021-07-22/enhance-xcode-snippets-using-git) — iOS Dev Weekly · Issue 517 — Article · Topics: Developer Tools · Xcode
  **Published:** `23rd July 2021`
  **NeKI brief:** Explores associated blog post, focusing on if you’re anything like me, you know how to add. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [What’s New in Unit Testing with Xcode 12.5?](https://qualitycoding.org/wwdc21-unit-testing) — iOS Dev Weekly · Issue 515 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `9th July 2021`
  **NeKI brief:** Explores What’s New in Unit Testing with Xcode 12.5?, focusing on the two things that stuck out for me in this. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [a project](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server) — iOS Dev Weekly · Issue 512 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `18th June 2021`
  **NeKI brief:** Examines open-source, focusing on georgios recommends the point-free swift-snapshot-testing which we also use to test the rendered html output from the…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [source code control tool of choice](https://www.git-tower.com/mac) — iOS Dev Weekly · Issue 512 — Article · Topics: Developer Tools · Xcode
  **Published:** `18th June 2021`
  **NeKI brief:** Explores source code control tool of choice, focusing on if apple had made this a standalone tool that worked. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Xcode 13 vim Mode](https://nsscreencast.com/episodes/491-xcode-13-vim) — iOS Dev Weekly · Issue 512 — Article · Topics: Graphics, Media & Games · Xcode
  **Published:** `18th June 2021`
  **NeKI brief:** Presents Xcode 13 vim Mode, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [This post from Marco Arment](https://marco.org/2021/06/03/developer-relations) — iOS Dev Weekly · Issue 510 — Article · Topics: Developer Community & Business · Objective-C & Cocoa · Swift
  **Published:** `4th June 2021`
  **NeKI brief:** Explores This post from Marco Arment, focusing on looking around twitter and the web this week, i see. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [found options to disable them](https://www.jessesquires.com/blog/2020/07/24/how-to-fix-the-incomprehensible-tabs-in-xcode-12) — iOS Dev Weekly · Issue 508 — Article · Topics: Xcode
  **Published:** `21st May 2021`
  **NeKI brief:** Examines Xcode 12 was released and it includes a change to how tabs and navigation work. In Xcode 12, the tabs have their own tabs. It makes no sense to me. I know we. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [this YouTube channel](https://www.youtube.com/channel/UCOYNV2EifmBprMdSESVEu9g/videos) — iOS Dev Weekly · Issue 505 — Video · Topics: Graphics, Media & Games · Xcode
  **Published:** `30th April 2021`
  **NeKI brief:** Explores this YouTube channel, focusing on the article discusses lost about two hours yesterday to this. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [this video introducing Project Builder](https://www.youtube.com/watch?v=EQC9vXEFWkM) — iOS Dev Weekly · Issue 505 — Video · Topics: Graphics, Media & Games · Xcode
  **Published:** `30th April 2021`
  **NeKI brief:** I lost about two hours yesterday to this tweet from Davide Di Stefano. Xcode 2 was the first version I used, but this video of Xcode 3 from Kevin Vinck took me on a delightful trip down memory lane, which ended in finding this YouTube channel and this video…
- [the video](https://vimeo.com/366398) — iOS Dev Weekly · Issue 505 — Video · Topics: Graphics, Media & Games · Xcode
  **Published:** `30th April 2021`
  **NeKI brief:** By the way, my favourite parts of the video were the warning about forgetting to save the IB file before building in Xcode and being tripped up by the text field cell inside the text field. Ah, memories!
- [iOS App Distribution & Best Practices](https://www.raywenderlich.com/books/ios-app-distribution-best-practices) — iOS Dev Weekly · Issue 504 — Article · Topics: App Distribution & Store Operations · Xcode
  **Published:** `23rd April 2021`
  **NeKI brief:** Examines Learn how to sign up for Apple Developer Program, generate the various certificates needed, configure your app and submit an app to the App Store for approval, both manually and th. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [open-source](https://github.com/Xcode-Tips/xcode-tips.github.io) — iOS Dev Weekly · Issue 500 — Source repository · Topics: Developer Tools · Hardware & Devices · Xcode
  **Published:** `26th March 2021`
  **NeKI brief:** Examines Community-run website for documenting Xcode Tips. Contribute to Xcode-Tips/xcode-tips.github.io development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [more details of the project here](https://www.jessesquires.com/blog/2021/03/22/xcode-tips-for-everyone) — iOS Dev Weekly · Issue 500 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `26th March 2021`
  **NeKI brief:** I’ve lost count of how many times I’ve linked to someone tweeting about some Xcode secret setting, keyboard shortcut, or piece of hidden UI in Xcode that I thought you’d find helpful. If only someone would put them all together into a curated, well-organised…
- [XcodeSpy targets Xcode developers](https://labs.sentinelone.com/new-macos-malware-xcodespy-targets-xcode-developers-with-eggshell-backdoor) — iOS Dev Weekly · Issue 499 — Article · Topics: Developer Tools · macOS & AppKit · Xcode
  **Published:** `19th March 2021`
  **NeKI brief:** The page covers “XcodeSpy targets Xcode developers” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Setting up a multi-platform SwiftUI project](https://blog.scottlogic.com/2021/03/04/Multiplatform-SwiftUI.html) — iOS Dev Weekly · Issue 499 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `19th March 2021`
  **NeKI brief:** Covers Setting up a multi-platform SwiftUI project, focusing on Apple UI composition and interaction design. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Mastering SwiftUI previews](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3N3aWZ0d2l0aG1hamlkLmNvbS8yMDIxLzAzLzEwL21hc3RlcmluZy1zd2lmdHVpLXByZXZpZXdzLz91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6IjBmMzM5Yzk1LTMzNjctNDhhOS1iODNhLTcxZWY3NDY2NzhjNiIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiI0NGJjYmRjNS1mZTMzLTQwNWQtYTA1My02ZWM5NDQ0YjkyYjciLCJpYXQiOjE2NzQwNjI2NzguMjMyLCJpc3MiOiJvcmNoaWQifQ.-cW0Sxekc-wVFWgUcS3VtBd3-q3F6zPpF_8T-mHrRNE) — SwiftUI Weekly · SwiftUI Weekly - Issue #50 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2021-03-15T20:06:20.000Z`
  **NeKI brief:** Covers SwiftUI preview configuration for multiple states and environments. Use it when previews should expose loading, errors, localization, or dynamic-type issues before a simulator run.
- [Kaleidoscope and the Xcode Debugger](https://blog.kaleidoscope.app/2021/02/22/xcode-debugger-integration) — iOS Dev Weekly · Issue 497 — Article · Topics: Developer Tools · Xcode
  **Published:** `5th March 2021`
  **NeKI brief:** Examines It was October 2018 when Christopher had the idea to integrate Kaleidoscope with lldb, the Xcode Debugger. Back then, he tweeted a gist that showed how to get this to work for his. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [new owners](https://blog.kaleidoscope.app/2021/01/01/hello-world) — iOS Dev Weekly · Issue 497 — Article · Topics: Xcode
  **Published:** `5th March 2021`
  **NeKI brief:** Examines In case you have been wondering who is behind Kaleidoscope, read on!. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Testing for watchOS Apps](https://jasonzurita.com/automated-testing-for-watchos-apps) — iOS Dev Weekly · Issue 496 — Article · Topics: Testing · Xcode
  **Published:** `26th February 2021`
  **NeKI brief:** Examines Testing for watchOS Apps, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Injection4Xcode](https://github.com/johnno1962/InjectionIII) — iOS Dev Weekly · Issue 494 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `12th February 2021`
  **NeKI brief:** Examines Injection4Xcode, focusing on sometimes you read a technical book to learn a practical skill that you’ll directly use in the apps you work on, and…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [and playground](https://github.com/twostraws/whats-new-in-swift-5-4) — iOS Dev Weekly · Issue 493 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `5th February 2021`
  **NeKI brief:** Examines and playground, focusing on the xcode 12.5 beta comes along with a beta of swift 5.4 too! it’s not quite async/await time yet, but that doesn’t mean…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [Profiling SwiftUI app using Instruments](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3N3aWZ0d2l0aG1hamlkLmNvbS8yMDIxLzAxLzIwL3Byb2ZpbGluZy1zd2lmdHVpLWFwcC11c2luZy1pbnN0cnVtZW50cy8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJmNDMyNzc3Ny02M2Q2LTQ1MDQtOWVkMC1lYTgwYzM4ZmVlZDUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiMjVjODkyZTUtYTM5OC00YWVmLWFkMWEtMzYzZTkzNWE1OGJhIiwiaWF0IjoxNjc0MDYyNjc5LjQ1OSwiaXNzIjoib3JjaGlkIn0.yFE0lXxlheNBniRXd2cVmx609ueoWFP89URqNlmr9lo) — SwiftUI Weekly · SwiftUI Weekly - Issue #43 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2021-01-26T13:13:48.000Z`
  **NeKI brief:** Uses Instruments to profile SwiftUI performance. Use it when a view-update or rendering problem needs measured call stacks and allocation evidence instead of intuition about declarative UI cost.
- [2021 SwiftUI Tutorial for Beginners](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyJnY9RjJvakM2VE53d3MiLCJwb3N0X2lkIjoiZjQzMjc3NzctNjNkNi00NTA0LTllZDAtZWE4MGMzOGZlZWQ1IiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6IjI1Yzg5MmU1LWEzOTgtNGFlZi1hZDFhLTM2M2U5MzVhNThiYSIsImlhdCI6MTY3NDA2MjY3OS40NiwiaXNzIjoib3JjaGlkIn0.gQ6KdqAbJ5IzVWr6SgzNiLnQWsH-sL6BCnjtKFOMUME) — SwiftUI Weekly · SwiftUI Weekly - Issue #43 — Tutorial · Topics: Swift · SwiftUI · Xcode
  **Published:** `2021-01-26T13:13:48.000Z`
  **NeKI brief:** Provides a beginner SwiftUI tutorial covering core views, modifiers, and state-driven composition. Use it for onboarding or terminology alignment, then cross-check examples against the deployment target.
- [XcodeUpdates](https://github.com/art-divin/XcodeUpdates) — iOS Dev Weekly · Issue 489 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `8th January 2021`
  **NeKI brief:** Are you tired of having to navigate through to the “More Downloads” section of the Apple developer site every time there’s a new release of Xcode? Yes, you could be using xcode-install, but if you were looking for something a bit richer, this new tool from…
- [xcode-install](https://github.com/xcpretty/xcode-install) — iOS Dev Weekly · Issue 489 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `8th January 2021`
  **NeKI brief:** Are you tired of having to navigate through to the “More Downloads” section of the Apple developer site every time there’s a new release of Xcode? Yes, you could be using xcode-install, but if you were looking for something a bit richer, this new tool from…
- [pre-compiled version available](https://github.com/art-divin/XcodeUpdates/releases/tag/1.0.1-3) — iOS Dev Weekly · Issue 489 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `8th January 2021`
  **NeKI brief:** Are you tired of having to navigate through to the “More Downloads” section of the Apple developer site every time there’s a new release of Xcode? Yes, you could be using xcode-install, but if you were looking for something a bit richer, this new tool from…
- [Experimenting with Swift async and await](https://ohmyswift.com/blog/2020/12/25/experimenting-with-swift-async-and-await-pattern-using-xcode) — iOS Dev Weekly · Issue 489 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `8th January 2021`
  **NeKI brief:** Examines Experimenting with Swift async and await, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Xcode 12.3 is available on the Mac App Store](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2FwcHMuYXBwbGUuY29tL2F6L2FwcC94Y29kZS9pZDQ5Nzc5OTgzNT9tdD0xMiZ1dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6ImUwZDA3MDRlLWU3MDItNGQzOC05YjcxLWYxNmMzODc4NGI1ZSIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiI0ODRkOGEwZi02ZTM1LTQ2ODgtOWJlYy04OTdmYWY5M2I5N2MiLCJpYXQiOjE2NzQwNjI2NzkuNzA4LCJpc3MiOiJvcmNoaWQifQ.Rnp31Lwoh2tW1CP8rFSLWGLLC-3eQlf-aop4b01WMPw) — SwiftUI Weekly · SwiftUI Weekly - Issue #39 — Article · Topics: App Distribution & Store Operations · Swift · Xcode
  **Published:** `2020-12-15T13:53:41.000Z`
  **NeKI brief:** Links to the Xcode 12.3 Mac App Store release from the historical issue. Use it only as release-history context when investigating SDK-era behavior, not as a current installation recommendation.
- [Develop Apps with SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2RldmVsb3Blci5hcHBsZS5jb20vdHV0b3JpYWxzL2FwcC1kZXYtdHJhaW5pbmc_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJlMGQwNzA0ZS1lNzAyLTRkMzgtOWI3MS1mMTZjMzg3ODRiNWUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiNDg0ZDhhMGYtNmUzNS00Njg4LTliZWMtODk3ZmFmOTNiOTdjIiwiaWF0IjoxNjc0MDYyNjc5LjcwOCwiaXNzIjoib3JjaGlkIn0.JXlAnX70EydaQCRqRSS7bqXf61jU6_5TE4c6kccdXRE) — SwiftUI Weekly · SwiftUI Weekly - Issue #39 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2020-12-15T13:53:41.000Z`
  **NeKI brief:** Apple's Develop Apps with SwiftUI training provides a structured project-based path through views, data flow, and app construction. Use it as a foundational lab sequence rather than a narrowly scoped API reference.
- [How to configure Xcode projects for different environments?](https://kocyigityunus.medium.com/how-to-configure-xcode-projects-for-different-environments-30b23ed44ee6) — iOS Dev Weekly · Issue 486 — Article · Topics: Developer Tools · Xcode
  **Published:** `11th December 2020`
  **NeKI brief:** Covers How to configure Xcode projects for different environments?, focusing on Swift tooling and build integration. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Arena 1.0](https://finestructure.co/blog/2020/10/29/arena-100) — iOS Dev Weekly · Issue 480 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `30th October 2020`
  **NeKI brief:** Examines Arena 1.0, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Benchmarking Xcode Performance on a large Swift Project](https://maximeremenko.com/benchmarking-xcode-performance-using-swift-imac-macbook-comparison) — iOS Dev Weekly · Issue 474 — Article · Topics: Performance · Swift · Xcode
  **Published:** `18th September 2020`
  **NeKI brief:** Examines Benchmarking Xcode Performance on a large Swift Project, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Navigating Xcode 12 and Tabs](https://samwize.com/2020/08/21/navigating-xcode-12-and-tabs) — iOS Dev Weekly · Issue 471 — Article · Topics: Xcode
  **Published:** `28th August 2020`
  **NeKI brief:** Examines Navigating Xcode 12 and Tabs, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [How much time a day do you waste waiting for Xcode builds?](https://blog.kulman.sk/xcode-build-times) — iOS Dev Weekly · Issue 470 — Article · Topics: macOS & AppKit · Xcode
  **Published:** `21st August 2020`
  **NeKI brief:** Measures Xcode build-time contributors and shows practical configuration and dependency changes that affect iteration speed. Follow it when profiling compile bottlenecks before applying project-wide build-setting changes.
- [BitBar](https://github.com/matryer/bitbar) — iOS Dev Weekly · Issue 470 — Source repository · Topics: Developer Tools · macOS & AppKit · Xcode
  **Published:** `21st August 2020`
  **NeKI brief:** Here’s an interesting little timewaster from Igor Kulman that adds up all the time that Xcode spends building during your day and displays it in your menu bar. The irony of this post is that if you do this, you’ll spend more time thinking about your build…
- [XCSSET Malware Infects Xcode Projects](https://blog.trendmicro.com/trendlabs-security-intelligence/xcsset-mac-malware-infects-xcode-projects-performs-uxss-attack-on-safari-other-browsers-leverages-zero-day-exploits) — iOS Dev Weekly · Issue 469 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `14th August 2020`
  **NeKI brief:** Examines XCSSET Malware Infects Xcode Projects, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [full report](https://documents.trendmicro.com/assets/pdf/XCSSET_Technical_Brief.pdf) — iOS Dev Weekly · Issue 469 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `14th August 2020`
  **NeKI brief:** Details Trend Micro's XCSSET technical findings, including malicious Xcode-project behavior and attack vectors. Use the report to review supply-chain defenses and CI isolation, while checking its historical threat context before acting.
- [Injection for Xcode](https://itunes.apple.com/app/id1380446739) — iOS Dev Weekly · Issue 466 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `24th July 2020`
  **NeKI brief:** Examines Injection for Xcode, focusing on i’ve been doing a lot of work with swiftui with this year’s beta releases, and i must say that xcode previews are so much…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details.
- [What’s New in Unit Testing?](https://qualitycoding.org/wwdc20-unit-testing) — iOS Dev Weekly · Issue 464 — Article · Topics: Apple Platform Ecosystem · Graphics, Media & Games · Testing
  **Published:** `10th July 2020`
  **NeKI brief:** Reviews the unit-testing changes presented at WWDC 2020 and connects them to practical Xcode test workflows. Follow it when maintaining older XCTest infrastructure and checking which release-era features can simplify test organization or diagnostics.
- [StoreKit Testing in Xcode](https://www.revenuecat.com/blog/storekit-testing-in-xcode) — iOS Dev Weekly · Issue 463 — Article · Topics: App Distribution & Store Operations · Testing · Xcode
  **Published:** `3rd July 2020`
  **NeKI brief:** Examines StoreKit Testing in Xcode, focusing on the building, debugging, and testing of storekit code is always stressful. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Speeding up storyboard editing](https://fluffy.es/3-steps-to-speed-up-storyboard) — iOS Dev Weekly · Issue 458 — Article · Topics: Xcode
  **Published:** `29th May 2020`
  **NeKI brief:** The storyboard editor in Xcode can certainly be a little sluggish, but there are a few things you can do to make everything flow just a little bit more smoothly. Axel Kee takes us through it.
- [Tibor Bödecs’ guide to what’s new in Swift 5.3](https://theswiftdev.com/whats-new-in-swift-5-3) — iOS Dev Weekly · Issue 456 — Article · Topics: Apple Platform Ecosystem · Swift · Xcode
  **Published:** `15th May 2020`
  **NeKI brief:** Examines Tibor Bödecs' guide to what's new in Swift 5.3, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Everything wrong with XCFrameworks](https://pyckamil.github.io/programming,/xcframework,/xcode/2020/05/09/everything-wrong-with-xcframeworks.html) — iOS Dev Weekly · Issue 456 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `15th May 2020`
  **NeKI brief:** Presents Everything wrong with XCFrameworks, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Propagating user-facing errors in Swift](https://swiftbysundell.com/articles/propagating-user-facing-errors-in-swift) — iOS Dev Weekly · Issue 456 — Tutorial · Topics: Core Data · Developer Community & Business · Swift
  **Published:** `15th May 2020`
  **NeKI brief:** Examines Propagating user-facing errors in Swift, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Loca Studio – a native Mac app to xcloc like a pro](https://www.cunningo.com/locastudio/index.html) — iOS Dev Weekly · Issue 451 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `10th April 2020`
  **NeKI brief:** Examines Loca Studio – a native Mac app to xcloc like a pro, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Xcode Build Time Optimization](https://www.onswiftwings.com/posts/build-time-optimization-part1) — iOS Dev Weekly · Issue 451 — Article · Topics: Swift · Xcode
  **Published:** `10th April 2020`
  **NeKI brief:** Examines Xcode Build Time Optimization, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [swift-format](https://github.com/apple/swift-format) — iOS Dev Weekly · Issue 450 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `3rd April 2020`
  **NeKI brief:** Examines swift-format, focusing on will xcode ever support native integration with swift-format? if i had to guess, i’d say it will but that it’s unlikely…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Manage automation tasks using Swift Package Manager](https://www.lordcodes.com/articles/manage-automation-tasks-using-spm) — iOS Dev Weekly · Issue 447 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `13th March 2020`
  **NeKI brief:** Examines Manage automation tasks using Swift Package Manager, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Another issue with SwiftPM Xcode integration](https://www.jessesquires.com/blog/another-issue-with-swiftpm-xcode-integration) — iOS Dev Weekly · Issue 446 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `6th March 2020`
  **NeKI brief:** Examines Another issue with SwiftPM Xcode integration, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Arena](https://finestructure.co/blog/2020/3/3/arena-explore-spm-packages-with-ease) — iOS Dev Weekly · Issue 446 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `6th March 2020`
  **NeKI brief:** Examines Arena, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Poes](https://github.com/AvdLee/Poes) — iOS Dev Weekly · Issue 444 — Source repository · Topics: App Services & Extensions · Developer Tools · Testing
  **Published:** `21st February 2020`
  **NeKI brief:** Examines Poes, focusing on one of the best new features of xcode 11.4 is that the new simulator can easily test remote push notifications. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Xcode’s Find Navigator & Search Scopes](https://patrickbalestra.com/blog/2020/02/09/xcode-find-navigator.html) — iOS Dev Weekly · Issue 443 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Xcode
  **Published:** `14th February 2020`
  **NeKI brief:** Examines Xcode's Find Navigator & Search Scopes, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Xcode tip: Using breakpoints as bookmarks](https://www.jessesquires.com/blog/xcode-tip-breakpoints-as-bookmarks) — iOS Dev Weekly · Issue 440 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `24th January 2020`
  **NeKI brief:** Examines Xcode tip: Using breakpoints as bookmarks, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Borland Turbo-C](https://en.wikipedia.org/wiki/Borland_Turbo_C) — iOS Dev Weekly · Issue 440 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `24th January 2020`
  **NeKI brief:** Jesse Squires with a great tip that’ll have you skipping around your Xcode projects like a pro. I’m going to show my age here, but I fondly remember the Borland Turbo-C editor’s dedicated keyboard shortcuts for setting and moving to bookmarks across source…
- [this post from Jesse Squires](https://www.jessesquires.com/blog/selecting-an-xcode-version-on-github-ci) — iOS Dev Weekly · Issue 438 — Article · Topics: Developer Tools · Xcode
  **Published:** `10th January 2020`
  **NeKI brief:** Explains selecting an Xcode version in GitHub Actions, covering runner images and reproducible CI configuration. Compare its pinning strategy with your workflow, then verify currently supported macOS and Xcode combinations.
- [CocoaPods 1.9 Beta](http://blog.cocoapods.org/CocoaPods-1.9.0-beta) — iOS Dev Weekly · Issue 435 — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **Published:** `20th December 2019`
  **NeKI brief:** Examines CocoaPods 1.9 Beta, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Open in GitHub from Xcode](https://github.com/wojteklu/xcode-open-on-github) — iOS Dev Weekly · Issue 435 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `20th December 2019`
  **NeKI brief:** This little tool from Wojtek Lukaszuk is cute. If your code is hosted on GitHub then just right-click anywhere in a source file and instantly get a sharable link to it. If you’re not using GitHub, it should be fairly easy to adapt to many other git…
- [CodePecker](https://github.com/woshiccm/Pecker) — iOS Dev Weekly · Issue 435 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `20th December 2019`
  **NeKI brief:** Examines CodePecker is a tool to detect unused Swift code. Contribute to woshiccm/Pecker development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Periphery](https://github.com/peripheryapp/periphery) — iOS Dev Weekly · Issue 435 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `20th December 2019`
  **NeKI brief:** Periphery statically analyzes Swift projects to find unused declarations and code paths. Use its report to drive cleanup reviews in large codebases, but validate dynamic dispatch, reflection, and externally referenced symbols before removal.
- [not quite up to date for Xcode 11](https://github.com/peripheryapp/periphery/issues/57) — iOS Dev Weekly · Issue 435 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `20th December 2019`
  **NeKI brief:** Examines after installing from HomeBrew on Catalina 10.15.1, I get this error when I try to run periphery: Guessing it’s something to do with code signing?. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [in his talk](https://youtu.be/iODbwD5QfrM?t=342) — iOS Dev Weekly · Issue 431 — Video · Topics: Accessibility · Xcode
  **Published:** `22nd November 2019`
  **NeKI brief:** Examines in his talk, focusing on as keith harrison points out, the new environmental overrides feature in xcode 11 is so much better for quick previews…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Faster way to download and install Xcode](https://blog.kulman.sk/faster-way-to-download-and-install-xcode) — iOS Dev Weekly · Issue 431 — Article · Topics: App Distribution & Store Operations · Xcode
  **Published:** `22nd November 2019`
  **NeKI brief:** Presents Faster way to download and install Xcode, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [xcdiff](https://github.com/bloomberg/xcdiff) — iOS Dev Weekly · Issue 428 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `1st November 2019`
  **NeKI brief:** Examines Can you imagine a situation where you have two developers working on the same Xcode project file? If you work on a team, you almost certainly can! That’s where this tool from Marcin Iwanicki, Kassem Wridan, and Adam Khaz Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Quickly selected text in an Xcode Playground](https://medium.com/@DanielTavares/quickly-open-selected-text-in-xcode-playground-for-rapid-development-mac-os-56cd07030ef9) — iOS Dev Weekly · Issue 427 — Article · Topics: Xcode
  **Published:** `25th October 2019`
  **NeKI brief:** Examines Quickly selected text in an Xcode Playground, focusing on super simple and smart little hack from daniel tavares that leverages playground and macos automator. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [The Scene Delegate in iOS 13](https://learnappmaking.com/scene-delegate-app-delegate-xcode-11-ios-13) — iOS Dev Weekly · Issue 426 — Article · Topics: Xcode
  **Published:** `18th October 2019`
  **NeKI brief:** Examines Build a native Android and iOS app free with Appy Pie's app builder. Publish to Google Play and the App Store in minutes. Prompt-driven, no dev team required. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Build and operate better iOS apps, faster](https://www.bitrise.io/features/ios-features) — iOS Dev Weekly · Issue 424 — Article · Topics: CI/CD & Automation · Testing · Xcode
  **Published:** `4th October 2019`
  **NeKI brief:** Examines Build and operate better iOS apps, faster, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Overriding status bar display settings in the iOS simulator](https://www.jessesquires.com/blog/overriding-status-bar-settings-ios-simulator) — iOS Dev Weekly · Issue 423 — Article · Topics: Xcode
  **Published:** `27th September 2019`
  **NeKI brief:** Covers Overriding status bar display settings in the iOS simulator, focusing on Apple UI composition and interaction design. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [SimulatorStatusMagic](https://github.com/shinydevelopment/SimulatorStatusMagic) — iOS Dev Weekly · Issue 423 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `27th September 2019`
  **NeKI brief:** Provides the Simulator Status Magic source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [SwiftUI by Example](https://www.hackingwithswift.com/quick-start/swiftui) — iOS Dev Weekly · Issue 422 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `20th September 2019`
  **NeKI brief:** Covers SwiftUI by Example, focusing on Apple UI composition and interaction design. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [new set of 14 videos](https://www.youtube.com/playlist?list=PLuoeXyslFTubw4NtepDCis5tTqK37zT3Q) — iOS Dev Weekly · Issue 422 — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `20th September 2019`
  **NeKI brief:** Examines new set of 14 videos, focusing on the author’s discussion of linked to this before, but since paul hudson has been through it and updated every bit of it for the xcode 11 gm seed,…. Use it as a focused research reference for related Apple-platform work, and.
- [Swift Package Manager combinations](https://jamesdempsey.net/2019/09/12/xcode-11-and-swift-package-manager-combinations) — iOS Dev Weekly · Issue 421 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `13th September 2019`
  **NeKI brief:** Examines Swift Package Manager combinations, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [ColoredConsole](https://github.com/jjrscott/ColoredConsole) — iOS Dev Weekly · Issue 418 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `23rd August 2019`
  **NeKI brief:** Examines ColoredConsole, focusing on relive the glory days of xcode 8 extensions with this really clever ligature hack from john scott. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Xcode 8 extensions](https://github.com/robbiehanson/XcodeColors) — iOS Dev Weekly · Issue 418 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `23rd August 2019`
  **NeKI brief:** Examines Relive the glory days of Xcode 8 extensions with this really clever ligature hack from John Scott. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Injecting and changing code on the fly with LLDB](https://swiftrocks.com/using-lldb-manually-xcode-console-tricks.html) — iOS Dev Weekly · Issue 416 — Article · Topics: Cross-Platform & Web · Dependency Injection · Swift
  **Published:** `9th August 2019`
  **NeKI brief:** Examines Injecting and changing code on the fly with LLDB, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Project generation](https://ppinera.es/2019/07/22/project-generation) — iOS Dev Weekly · Issue 415 — Article · Topics: Xcode
  **Published:** `2nd August 2019`
  **NeKI brief:** Examines Project generation, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [One small change for Xcode, one giant leap for productivity](http://mohsen.dev/2019/05/19/one-small-change-for-xcode-one-giant-leap-for-productivity.html) — iOS Dev Weekly · Issue 409 — Article · Topics: Cross-Platform & Web · Personal Essays · Xcode
  **Published:** `21st June 2019`
  **NeKI brief:** Examines One small change for Xcode, one giant leap for productivity, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [A first look at Xcode 11’s Swift Package Manager integration](https://wwdcbysundell.com/2019/xcode-swiftpm-first-look) — iOS Dev Weekly · Issue 407 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `7th June 2019`
  **NeKI brief:** Examines A first look at Xcode 11's Swift Package Manager integration, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Getting Started with Xcode Test Plans](https://shashikantjagtap.net/wwdc19-getting-started-with-test-plan-for-xctest) — iOS Dev Weekly · Issue 407 — Article · Topics: Apple Platform Ecosystem · Testing · Xcode
  **Published:** `7th June 2019`
  **NeKI brief:** Examines Getting Started with Xcode Test Plans, offering practical guidance on test design and automation strategy. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Review: Swift Playgrounds 3.0 for iPad](https://www.swiftbysundell.com/posts/review-swift-playgrounds-30-for-ipad) — iOS Dev Weekly · Issue 406 — Article · Topics: Swift · Xcode
  **Published:** `31st May 2019`
  **NeKI brief:** Covers Review: Swift Playgrounds 3.0 for iPad, focusing on Apple UI composition and interaction design. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Solving ambiguous constraints without rerunning your app](https://mar.codes/2019-05-28/Solving-ambiguous-constraints-without-rerunning-your-app) — iOS Dev Weekly · Issue 406 — Article · Topics: Developer Tools · Objective-C & Cocoa · Personal Essays
  **Published:** `31st May 2019`
  **NeKI brief:** Covers Solving ambiguous constraints without rerunning your app, focusing on Swift and Apple-platform engineering practice. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [this project](https://github.com/tarunon/XCTAssertAutolayout) — iOS Dev Weekly · Issue 406 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `31st May 2019`
  **NeKI brief:** Examines this project, focusing on tweak a constraint, build and run, tweak a constraint, build and run, tweak, build, tweak… there must be a better way?…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [In App visual debugger](https://github.com/indragiek/InAppViewDebugger) — iOS Dev Weekly · Issue 402 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `3rd May 2019`
  **NeKI brief:** Examines In App visual debugger, focusing on it’s probably not too much of a hassle to have a mac connected to your app so you can use reveal or the built in xcode…. Use it as a focused research reference for related Apple-platform work, and.
- [Swift 5 Released!](https://swift.org/blog/swift-5-released) — iOS Dev Weekly · Issue 397 — Article · Topics: Swift · Xcode
  **Published:** `29th March 2019`
  **NeKI brief:** Examines Swift 5 Released!, focusing on xcode 10.2 is probably already installed on your machine, and with it comes the final release of swift 5. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [AccessControlKitty](https://github.com/zoejessica/accesscontrolkitty) — iOS Dev Weekly · Issue 397 — Source repository · Topics: Developer Tools · Hardware & Devices · Xcode
  **Published:** `29th March 2019`
  **NeKI brief:** Examines Zoë Smith with the rarest of all mythical creatures, a useful Xcode source editor extension! 🦄 Install it, assign a few keyboard shortcuts and you’ll never need to type fileprivate again. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Automated Xcode Build Numbers, Early 2019 Edition](https://blog.curtisherbert.com/automated-xcode-build-numbers-early-2019-edition) — iOS Dev Weekly · Issue 397 — Article · Topics: Xcode
  **Published:** `29th March 2019`
  **NeKI brief:** Examines Thanks to a suggested edit from friend-of-the-blog Todd Heasley I can say that, for now, the automated git-based build number script I've been working on perfecting for years. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [tuist](https://github.com/tuist/tuist) — iOS Dev Weekly · Issue 391 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `15th February 2019`
  **NeKI brief:** Tuist declares Xcode projects, targets, dependencies, and automation in Swift manifests, then generates workspace artifacts. Use it to centralize large-project configuration and speed team onboarding, with generated files treated as derived output.
- [xcodeproj](https://github.com/tuist/xcodeproj) — iOS Dev Weekly · Issue 391 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `15th February 2019`
  **NeKI brief:** Examines xcodeproj, focusing on back in issue 362 i linked to xcodegen, a way to generate your project files with yaml. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Xcode in 20 Seconds](https://www.youtube.com/playlist?list=PLuoeXyslFTuYQ9Hoh42Bw8sPYMlTOV0V7) — iOS Dev Weekly · Issue 389 — Video · Topics: Graphics, Media & Games · Xcode
  **Published:** `1st February 2019`
  **NeKI brief:** Examines Xcode in 20 Seconds, focusing on paul hudson has been posting a new xcode tip every day throughout january. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Xcode Comment Spell Checker](https://github.com/velyan/Comment-Spell-Checker) — iOS Dev Weekly · Issue 381 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `7th December 2018`
  **NeKI brief:** Examines Xcode Comment Spell Checker, focusing on the author’s discussion of think it’s safe to say that the “new” xcode extensions have been a disappointment, mainly due to the restriction of…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [Xcode and LLDB Advanced Debugging](https://medium.com/@fadiderias/xcode-and-lldb-advanced-debugging-tutorial-part-1-31919aa149e0) — iOS Dev Weekly · Issue 380 — Tutorial · Topics: Developer Tools · Xcode
  **Published:** `30th November 2018`
  **NeKI brief:** Examines Xcode and LLDB Advanced Debugging, focusing on three part series of posts (part 1, part 2 and part 3) from fady derias which is sure to teach you a few things you…. Use it as a focused research reference for related Apple-platform work, and.
- [Of course it can](https://www.sicpers.info/2018/10/on-the-inevitability-of-photoshop-for-ipad) — iOS Dev Weekly · Issue 375 — Tutorial · Topics: Developer Community & Business · Xcode
  **Published:** `26th October 2018`
  **NeKI brief:** Walks through Of course it can with practical Apple-platform examples. Use it to understand the underlying workflow, identify assumptions and trade-offs, and adapt the ideas carefully while checking API availability and behavior against current SDK documentation.
- [Swift in 2018](https://www.jetbrains.com/research/devecosystem-2018/swift-objc) — iOS Dev Weekly · Issue 372 — Article · Topics: Objective-C & Cocoa · Swift · Xcode
  **Published:** `5th October 2018`
  **NeKI brief:** Explores Swift in 2018 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Improving Your Build Time in Xcode 10](https://patrickbalestra.com/blog/2018/08/27/improving-your-build-time-in-xcode-10.html) — iOS Dev Weekly · Issue 367 — Article · Topics: Apple Platform Ecosystem · Cross-Platform & Web · Xcode
  **Published:** `31st August 2018`
  **NeKI brief:** Explores Improving Your Build Time in Xcode 10 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode 10 Storyboard Changes](https://makeapppie.com/2018/08/29/xcode-10-storyboard-changes) — iOS Dev Weekly · Issue 367 — Article · Topics: Xcode
  **Published:** `31st August 2018`
  **NeKI brief:** Explores Xcode 10 Storyboard Changes in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [xcode-install](https://github.com/krausefx/xcode-install) — iOS Dev Weekly · Issue 364 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `10th August 2018`
  **NeKI brief:** Examines xcode-install, focusing on the author’s note that saw this tweet by felix krause this week and it seemed like a good idea to remind everyone that during this period of…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [Useful code completion in Xcode](https://indiestack.com/2018/07/completely-useful) — iOS Dev Weekly · Issue 363 — Article · Topics: Xcode
  **Published:** `3rd August 2018`
  **NeKI brief:** Explores Useful code completion in Xcode in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Sourcery](https://github.com/krzysztofzablocki/Sourcery) — iOS Dev Weekly · Issue 360 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `13th July 2018`
  **NeKI brief:** Sourcery parses Swift source with templates to generate repetitive implementations such as mocks, equality, or Codable support. Use it when generated boilerplate has stable conventions and the templates can be reviewed as part of source control.
- [relatively stable](https://allthings.how/ios-12-problems) — iOS Dev Weekly · Issue 359 — Article · Topics: Xcode
  **Published:** `6th July 2018`
  **NeKI brief:** Explores relatively stable in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode tip: improving the assistant editor](https://www.jessesquires.com/blog/xcode-tip-improving-assistant-editor) — iOS Dev Weekly · Issue 356 — Article · Topics: Xcode
  **Published:** `15th June 2018`
  **NeKI brief:** Explores Xcode tip: improving the assistant editor in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [git branch and clean/dirty status](https://github.com/robbyrussell/oh-my-zsh/blob/master/themes/daveverwer.zsh-theme) — iOS Dev Weekly · Issue 354 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `1st June 2018`
  **NeKI brief:** Examines git branch and clean/dirty status, focusing on nice tip from marc palmer on including various information in your terminal prompt. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [xcprojectlint: A security blanket for Xcode project files](https://github.com/americanexpress/xcprojectlint) — iOS Dev Weekly · Issue 353 — Source repository · Topics: Developer Tools · Security & Privacy · Xcode
  **Published:** `25th May 2018`
  **NeKI brief:** Examines xcprojectlint: A security blanket for Xcode project files, focusing on would you like to automate some consistency in your xcode project files with checks for settings defined at the project…. Use it as a focused research reference for related Apple-platform work, and verify version-specific.
- [Manually Run Playgrounds in Xcode](https://fluffy.es/xcode-playground-tips) — iOS Dev Weekly · Issue 352 — Article · Topics: Xcode
  **Published:** `18th May 2018`
  **NeKI brief:** Explores Manually Run Playgrounds in Xcode in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Capture video of the iOS Simulator with simctl](http://www.avanderlee.com/workflow/capture-ios-simulator-video-app-preview) — iOS Dev Weekly · Issue 351 — Article · Topics: CI/CD & Automation · Graphics, Media & Games · Xcode
  **Published:** `11th May 2018`
  **NeKI brief:** Examines Create App Preview videos using App Store Connect's required specifications without the need of conversions using tools like ffmpeg. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [large app](http://quellish.tumblr.com/post/126712999812/how-on-earth-the-facebook-ios-application-is-so) — iOS Dev Weekly · Issue 349 — Article · Topics: Xcode
  **Published:** `27th April 2018`
  **NeKI brief:** This is really cool. Over time your projects (especially if you work on a large app) are going to accumulate code which is no longer used. This tool finds that code and adds warnings to Xcode for what it finds. Sounds like a good idea to me.
- [Care and Feeding of Xcode Configurations](http://americanexpress.io/care-and-feeding-of-xcode-configurations) — iOS Dev Weekly · Issue 348 — Article · Topics: Xcode
  **Published:** `20th April 2018`
  **NeKI brief:** Explores Care and Feeding of Xcode Configurations in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [this useful repository](https://github.com/jonreid/XcodeWarnings) — iOS Dev Weekly · Issue 348 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `20th April 2018`
  **NeKI brief:** Examines this useful repository, focusing on steve kalkwarf on why xcconfig files are wonderful, and why you should use them. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Progressive Web Apps](https://en.wikipedia.org/wiki/Progressive_Web_Apps) — iOS Dev Weekly · Issue 346 — Article · Topics: Swift · Xcode
  **Published:** `6th April 2018`
  **NeKI brief:** Examines Progressive Web Apps, focusing on swift 4.1, xcode 9.3 and ios 11.3! it was a new goodies week for sure but there was one feature that kinda snuck up on us all. Use it as a focused research reference for related Apple-platform work, and.
- [Swift Static Libraries in CocoaPods 1.5](http://blog.cocoapods.org/CocoaPods-1.5.0) — iOS Dev Weekly · Issue 346 — Article · Topics: Objective-C & Cocoa · Swift · Xcode
  **Published:** `6th April 2018`
  **NeKI brief:** Explores Swift Static Libraries in CocoaPods 1.5 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [a bit of talk](https://www.theverge.com/2018/3/29/17173362/apple-swift-playgrounds-xcode-cliff-ipad-learn-to-code-education) — iOS Dev Weekly · Issue 345 — Article · Topics: Swift · Xcode
  **Published:** `30th March 2018`
  **NeKI brief:** Explores a bit of talk in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode’s Secret Performance Tests](http://indiestack.com/2018/02/xcodes-secret-performance-tests) — iOS Dev Weekly · Issue 341 — Article · Topics: Performance · Testing · Xcode
  **Published:** `2nd March 2018`
  **NeKI brief:** Explores Xcode’s Secret Performance Tests in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Edit Breakpoints in Xcode](https://medium.com/@iostechset/edit-breakpoints-in-xcode-a20b4e453598) — iOS Dev Weekly · Issue 338 — Article · Topics: App Intents & System Surfaces · Developer Tools · Xcode
  **Published:** `9th February 2018`
  **NeKI brief:** Examines Edit Breakpoints in Xcode, focusing on breakpoints are extremely powerful, but how many of us use them just to freeze the app and use the debugger? this article…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Some useful URL schemes in Xcode 9](https://cocoaengineering.com/2018/01/01/some-useful-url-schemes-in-xcode-9) — iOS Dev Weekly · Issue 336 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `26th January 2018`
  **NeKI brief:** Explores Some useful URL schemes in Xcode 9 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [quicktype](https://github.com/quicktype/quicktype-xcode) — iOS Dev Weekly · Issue 333 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `5th January 2018`
  **NeKI brief:** Examines quicktype, focusing on this xcode extension created by david siegel takes in raw json and spits out swift structs to represent the data. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Stop Xcode from constantly rebuilding your project because of @IBDesignable](http://holko.pl/2017/11/15/rebuilding-ibdesignables) — iOS Dev Weekly · Issue 327 — Article · Topics: Xcode
  **Published:** `17th November 2017`
  **NeKI brief:** Explores Stop Xcode from constantly rebuilding your project because of @IBDesignable in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode: Who’s to Blame?](http://jamesdempsey.net/2017/10/17/xcode-whos-to-blame) — iOS Dev Weekly · Issue 323 — Article · Topics: Xcode
  **Published:** `20th October 2017`
  **NeKI brief:** Explores Xcode: Who’s to Blame? in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Measuring Swift Compile Times in Xcode 9](https://www.jessesquires.com/blog/measuring-compile-times-xcode9) — iOS Dev Weekly · Issue 320 — Article · Topics: Swift · Xcode
  **Published:** `29th September 2017`
  **NeKI brief:** Explores Measuring Swift Compile Times in Xcode 9 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Snapshot now supports multiple concurrent simulators](http://fabric.io/blog/2017/8/29/fastlane-snapshot-supports-multiple-concurrent-simulators) — iOS Dev Weekly · Issue 316 — Article · Topics: CI/CD & Automation · Xcode
  **Published:** `1st September 2017`
  **NeKI brief:** Explores Snapshot now supports multiple concurrent simulators in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Swift Local Refactoring](https://swift.org/blog/swift-local-refactoring) — iOS Dev Weekly · Issue 316 — Article · Topics: Concurrency · Swift · Xcode
  **Published:** `1st September 2017`
  **NeKI brief:** Examines Swift Local Refactoring, focusing on xi ge with details on the implementation of refactoring in xcode and some information on how it can be extended. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [documentation](https://help.apple.com/xcode/mac/9.0/index.html?localePath=en.lproj) — iOS Dev Weekly · Issue 311 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `28th July 2017`
  **NeKI brief:** Examines documentation, focusing on for as long as i can remember, it has been possible to customise the new file templates in xcode but it has always been…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current.
- [Manual Provisioning](http://martiancraft.com/blog/2017/07/manual-provisioning) — iOS Dev Weekly · Issue 310 — Article · Topics: App Distribution & Store Operations · Performance · Xcode
  **Published:** `21st July 2017`
  **NeKI brief:** Xcode 9 manual signing requires an explicit team, profile, and certificate selection, yet Xcode may still request missing certificates. Treat manual provisioning as a controlled configuration workflow and verify portal assets whenever signing behavior looks automatic.
- [User Breakpoints in Xcode](https://pspdfkit.com/blog/2017/user-breakpoints-in-xcode) — iOS Dev Weekly · Issue 309 — Article · Topics: Developer Tools · Xcode
  **Published:** `14th July 2017`
  **NeKI brief:** Explores User Breakpoints in Xcode in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode Asset Catalog Improvements 🎨](https://littlebitesofcocoa.com/312-asset-catalog-improvements) — iOS Dev Weekly · Issue 306 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Examines Asset Catalogs have been around for a few Xcode releases. They're a great way for us to organize and configure graphical assets (among many other things) for our app. Today we&. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Swift for Visual Studio Code – Early Preview](https://owensd.io/2017/06/02/apous-early-preview) — iOS Dev Weekly · Issue 306 — Article · Topics: Swift · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Explores Swift for Visual Studio Code – Early Preview in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [BuildSettingExtractor and the new Xcode build system](http://jamesdempsey.net/2017/06/13/new-xcode-build-system-and-buildsettingextractor) — iOS Dev Weekly · Issue 306 — Article · Topics: Concurrency · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Explores BuildSettingExtractor and the new Xcode build system in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [BuildSettingExtractor](https://github.com/dempseyatgithub/BuildSettingExtractor) — iOS Dev Weekly · Issue 306 — Source repository · Topics: Concurrency · Developer Tools · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Examines James Dempsey’s Build Settings Extractor, focusing on i’ll push people to learn about xcconfig files at every opportunity, so i’m grateful for junda ong provided me with a…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [the original announcement](http://jamesdempsey.net/2015/01/31/generating-xcode-build-configuration-files-with-buildsettingextractor-xcodeproj-to-xcconfig) — iOS Dev Weekly · Issue 306 — Article · Topics: Concurrency · Xcode
  **Published:** `23rd June 2017`
  **NeKI brief:** Explores the original announcement in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Apple Open-Sourcing the Swift Toolchain](https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20170605/004751.html) — iOS Dev Weekly · Issue 305 — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **Published:** `16th June 2017`
  **NeKI brief:** Examines Apple Open-Sourcing the Swift Toolchain, focusing on ted kremenek lays out apple’s plans to open-source parts of the swift toolchain, including the new refactoring engine. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [CocoaDebugKit](https://github.com/Patrick-Kladek/CocoaDebugKit) — iOS Dev Weekly · Issue 303 — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **Published:** `2nd June 2017`
  **NeKI brief:** Presents CocoaDebugKit, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Xcode 8.3.1 fixes 3x larger binary bug 🎉](http://www.openradar.me/31316134) — iOS Dev Weekly · Issue 295 — Article · Topics: Xcode
  **Published:** `7th April 2017`
  **NeKI brief:** Explores Xcode 8.3.1 fixes 3x larger binary bug 🎉 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [FengNiao](https://github.com/onevcat/FengNiao) — iOS Dev Weekly · Issue 295 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `7th April 2017`
  **NeKI brief:** FengNiao scans an iOS project for image and resource references to identify unused assets. Use it as a cleanup candidate generator, then verify dynamic names and storyboard or runtime lookups before deleting anything.
- [this Apple-approved workaround](https://forums.developer.apple.com/thread/74999) — iOS Dev Weekly · Issue 294 — Article · Topics: Xcode
  **Published:** `31st March 2017`
  **NeKI brief:** Examines this Apple-approved workaround, focusing on scholarship applicants still have until sunday to submit their playground and essay. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [What’s New in Swift 3.1?](https://www.raywenderlich.com/156352/whats-new-in-swift-3-1) — iOS Dev Weekly · Issue 294 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `31st March 2017`
  **NeKI brief:** Explores What’s New in Swift 3.1? in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [iOS Continous integration: Xcode Server, Jenkins, Travis and fastlane](http://thebugcode.github.io/ios-continous-integration-choosing-a-build-server-and-tooling) — iOS Dev Weekly · Issue 292 — Article · Topics: CI/CD & Automation · Developer Tools · Xcode
  **Published:** `17th March 2017`
  **NeKI brief:** Profiles iOS Continous integration: Xcode Server, Jenkins, Travis and fastlane, a developer tool or product relevant to Apple-platform workflows. Evaluate its integration surface, operational costs, privacy implications, and fit for the current project, then verify supported SDKs and capabilities before adoption.
- [Marathon](https://github.com/JohnSundell/Marathon) — iOS Dev Weekly · Issue 292 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `17th March 2017`
  **NeKI brief:** Examines Marathon, focusing on we know that swift is intended to be usable as a scripting language, but there are some rough edges around actually using…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Swift Changes Considered Harmful](http://furbo.org/2017/02/17/swift-changes-considered-harmful) — iOS Dev Weekly · Issue 289 — Article · Topics: Swift · Xcode
  **Published:** `24th February 2017`
  **NeKI brief:** Explores Swift Changes Considered Harmful in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [sample code shouldn’t be written](http://www.openradar.me/30588620) — iOS Dev Weekly · Issue 289 — Article · Topics: Swift · Xcode
  **Published:** `24th February 2017`
  **NeKI brief:** Explores sample code shouldn’t be written in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Swift 3 migration post mortem](https://mozilla-mobile.github.io/ios/firefox/swift/core/2017/02/22/migrating-to-swift-3.0.html) — iOS Dev Weekly · Issue 289 — Article · Topics: Cross-Platform & Web · Developer Tools · Swift
  **Published:** `24th February 2017`
  **NeKI brief:** Explores Swift 3 migration post mortem in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Faster Mix-and-Match Builds with Precompiled Bridging Headers](https://swift.org/blog/bridging-pch) — iOS Dev Weekly · Issue 285 — Article · Topics: Swift · Xcode
  **Published:** `27th January 2017`
  **NeKI brief:** Examines Faster Mix-and-Match Builds with Precompiled Bridging Headers, focusing on the first beta of swift 3.1 also made an appearance this week and with it, this post on the official swift blog on how…. Use it as a focused research reference for related Apple-platform work.
- [SourceKittenSubl](https://github.com/Dan2552/SourceKittenSubl) — iOS Dev Weekly · Issue 284 — Source repository · Topics: Developer Community & Business · Developer Tools · Xcode
  **Published:** `20th January 2017`
  **NeKI brief:** Examines SourceKittenSubl, focusing on the text editing features of xcode sometimes leave you wanting more compared to some of the standalone editors like atom…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [something similar for Atom](https://atom.io/packages/autocomplete-swift) — iOS Dev Weekly · Issue 284 — Tutorial · Topics: Developer Community & Business · Swift · Xcode
  **Published:** `20th January 2017`
  **NeKI brief:** Walks through something similar for Atom with practical Apple-platform examples. Use it to understand the underlying workflow, identify assumptions and trade-offs, and adapt the ideas carefully while checking API availability and behavior against current SDK documentation.
- [Crazy Fast Builds Using distcc](https://pspdfkit.com/blog/2017/crazy-fast-builds-using-distcc) — iOS Dev Weekly · Issue 283 — Article · Topics: Swift · Xcode
  **Published:** `13th January 2017`
  **NeKI brief:** Explores Crazy Fast Builds Using distcc in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [distcc](https://github.com/distcc/distcc) — iOS Dev Weekly · Issue 283 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `13th January 2017`
  **NeKI brief:** Examines distcc, focusing on back before xcode 4.3 parallel builds was a feature built directly into xcode, but just because it’s not as easy as…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [ccache](https://pspdfkit.com/blog/2015/ccache-for-fun-and-profit) — iOS Dev Weekly · Issue 283 — Article · Topics: Swift · Xcode
  **Published:** `13th January 2017`
  **NeKI brief:** Explores ccache in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Formatter](http://roundwallsoftware.com/formatter) — iOS Dev Weekly · Issue 283 — Article · Topics: Xcode
  **Published:** `13th January 2017`
  **NeKI brief:** Explores Formatter in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Injection II, the App](http://johnholdsworth.com/injection.html) — iOS Dev Weekly · Issue 282 — Article · Topics: Cross-Platform & Web · Personal Essays · Xcode
  **Published:** `6th January 2017`
  **NeKI brief:** Explores Injection II, the App in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Injection for Xcode](https://github.com/johnno1962/injectionforxcode) — iOS Dev Weekly · Issue 282 — Source repository · Topics: Developer Tools · Personal Essays · Xcode
  **Published:** `6th January 2017`
  **NeKI brief:** Provides the Injection for Xcode source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [PlayAlways](https://github.com/insidegui/PlayAlways) — iOS Dev Weekly · Issue 281 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `16th December 2016`
  **NeKI brief:** Examines PlayAlways, focusing on guilherme rambo with a new xcode extension. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [RefactoratorApp](https://github.com/johnno1962/RefactoratorApp) — iOS Dev Weekly · Issue 279 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd December 2016`
  **NeKI brief:** Examines RefactoratorApp, focusing on it’s pretty clear that apple don’t see refactoring support for swift as any kind of priority in xcode, it’s been more…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Swift renaming plugin](https://github.com/johnno1962/Refactorator) — iOS Dev Weekly · Issue 279 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2nd December 2016`
  **NeKI brief:** Provides the Refactorator source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Better Xcode Run Script Build Phases](http://www.mokacoding.com/blog/better-build-phase-scripts) — iOS Dev Weekly · Issue 276 — Article · Topics: Xcode
  **Published:** `11th November 2016`
  **NeKI brief:** Explores Better Xcode Run Script Build Phases in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Yammer iOS App ported to Swift 3](https://medium.com/@yammereng/yammer-ios-app-ported-to-swift-3-e3496525add1) — iOS Dev Weekly · Issue 276 — Article · Topics: Swift · Xcode
  **Published:** `11th November 2016`
  **NeKI brief:** Examines Yammer iOS App ported to Swift 3, focusing on following on from last week’s news that swift 2.x will only be supported in xcode for a short while longer, let’s look at…. Use it as a focused research reference for related Apple-platform work, and.
- [simulator](https://help.apple.com/xcode/mac/8.1) — iOS Dev Weekly · Issue 274 — Article · Topics: Xcode
  **Published:** `28th October 2016`
  **NeKI brief:** Examines simulator, focusing on the author’s note that know it’s not really related to ios development, but we all want to have a quick play right? there’s a simulator…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Whole-Module Optimization in Swift 3](https://swift.org/blog/whole-module-optimizations) — iOS Dev Weekly · Issue 274 — Article · Topics: Swift · Xcode
  **Published:** `28th October 2016`
  **NeKI brief:** Examines Whole-Module Optimization in Swift 3, focusing on more from the swift blog, this time on whole-module optimisation which has been around for a while but was changed to be…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details.
- [CocoaPods 1.1](http://blog.cocoapods.org/CocoaPods-1.1.0) — iOS Dev Weekly · Issue 273 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `21st October 2016`
  **NeKI brief:** Explores CocoaPods 1.1 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Plans for Swift 4.0](https://github.com/apple/swift-evolution/blob/master/README.md) — iOS Dev Weekly · Issue 272 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `14th October 2016`
  **NeKI brief:** Examines Plans for Swift 4.0, focusing on the swift evolution readme was updated this week with an outline of the release schedule, and priorities for version 4. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Import: Xcode extension to automatically add imports](https://github.com/markohlebar/Import) — iOS Dev Weekly · Issue 272 — Source repository · Topics: Concurrency · Developer Tools · Xcode
  **Published:** `14th October 2016`
  **NeKI brief:** Examines Import: Xcode extension to automatically add imports, focusing on let’s face it, there’s a definite lack of code assistance and refactoring tools in xcode, especially when writing swift. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Memory Graph Debugger Tips](http://inessential.com/2016/09/22/memory_graph_debugger_tips) — iOS Dev Weekly · Issue 269 — Article · Topics: Developer Tools · Xcode
  **Published:** `23rd September 2016`
  **NeKI brief:** Explores Memory Graph Debugger Tips in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Compile-Time Warnings](https://blog.curtisherbert.com/compile-time-warnings) — iOS Dev Weekly · Issue 269 — Article · Topics: Xcode
  **Published:** `23rd September 2016`
  **NeKI brief:** Curtis Herbert with a cautionary tale of API deprecation with openURL:. Keith Harrison also wrote a post covering the same API this week. I’d still recommend Deploymate as a solution to this problem, but really I’d love to see Xcode tackle this problem…
- [wrote a post](http://useyourloaf.com/blog/openurl-deprecated-in-ios10) — iOS Dev Weekly · Issue 269 — Article · Topics: Xcode
  **Published:** `23rd September 2016`
  **NeKI brief:** Discusses the deprecation of openURL in iOS 10 and the move toward newer URL-opening APIs. Follow it for concrete migration context, while checking current UIApplication and scene behavior.
- [VVDocumenter](https://github.com/onevcat/VVDocumenter-Xcode) — iOS Dev Weekly · Issue 267 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `9th September 2016`
  **NeKI brief:** Provides the VVDocumenter source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Migrating Code Signing Configurations to Xcode 8](http://pewpewthespells.com/blog/migrating_code_signing.html) — iOS Dev Weekly · Issue 267 — Article · Topics: App Distribution & Store Operations · Cross-Platform & Web · Xcode
  **Published:** `9th September 2016`
  **NeKI brief:** Walks through iOS code signing, certificates, provisioning profiles, validation, and the migration from Xcode 7 signing methods to Xcode 8. Useful when supporting projects that combine automatic and manual signing across teams.
- [SwiftGen 3](http://alisoftware.github.io/news/oss/2016/09/04/swiftgen-3) — iOS Dev Weekly · Issue 267 — Article · Topics: Developer Tools · Swift · Xcode
  **Published:** `9th September 2016`
  **NeKI brief:** Explores SwiftGen 3 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [xcenv/xcenv](https://github.com/xcenv/xcenv) — iOS Dev Weekly · Issue 266 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2nd September 2016`
  **NeKI brief:** Examines xcenv/xcenv, focusing on building from the command line with projects that require different versions of xcode to compile is a little painful. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [depcheck](https://github.com/wojteklu/depcheck) — iOS Dev Weekly · Issue 265 — Source repository · Topics: Dependency Injection · Developer Tools · Swift
  **Published:** `26th August 2016`
  **NeKI brief:** Examines depcheck, focusing on wojtek lukaszuk with a cute little tool that’ll analyse your swift project for class dependencies. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Swift 3 Changes in Beta 6](https://swifting.io/blog/2016/08/17/22-swift-3-access-control-beta-6) — iOS Dev Weekly · Issue 264 — Article · Topics: Objective-C & Cocoa · Swift · Xcode
  **Published:** `18th August 2016`
  **NeKI brief:** Explores Swift 3 Changes in Beta 6 in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode’s “Copy Qualified Symbol Name” Command](http://mjtsai.com/blog/2016/08/16/xcodes-copy-qualified-symbol-name-command) — iOS Dev Weekly · Issue 264 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `18th August 2016`
  **NeKI brief:** Explores Xcode’s “Copy Qualified Symbol Name” Command in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Simultaneous Xcode 7 and Xcode 8 compatibility](http://radex.io/xcode7-xcode8) — iOS Dev Weekly · Issue 261 — Article · Topics: Swift · Xcode
  **Published:** `29th July 2016`
  **NeKI brief:** Explores Simultaneous Xcode 7 and Xcode 8 compatibility in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode Visual Memory Debugger](http://useyourloaf.com/blog/xcode-visual-memory-debugger) — iOS Dev Weekly · Issue 261 — Article · Topics: Developer Career & Practice · Developer Tools · Xcode
  **Published:** `29th July 2016`
  **NeKI brief:** Presents Xcode Visual Memory Debugger, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Xcode Playground Support](https://swift.org/blog/swift-xcode-playground-support) — iOS Dev Weekly · Issue 258 — Article · Topics: Swift · Xcode
  **Published:** `8th July 2016`
  **NeKI brief:** Examines Xcode Playground Support, focusing on kate stone on the official apple swift blog announcing that playground support is being added for versions of swift that…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Code signing guides from fastlane](https://github.com/fastlane/fastlane/tree/master/fastlane/docs/Codesigning) — iOS Dev Weekly · Issue 258 — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **Published:** `8th July 2016`
  **NeKI brief:** Examines Code signing guides from fastlane, focusing on felix krause with a set of guides covering all things code signing. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Xcode Extensions](http://www.russbishop.net/xcode-extensions) — iOS Dev Weekly · Issue 255 — Article · Topics: Xcode
  **Published:** `17th June 2016`
  **NeKI brief:** Explores Xcode Extensions in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [stops all unofficial plugins from working](https://github.com/alcatraz/Alcatraz/issues/475) — iOS Dev Weekly · Issue 255 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `17th June 2016`
  **NeKI brief:** Examines stops all unofficial plugins from working, focusing on xcode finally gets official extensions! i’ve never really been a big user of xcode plugins other than to quickly try them…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details.
- [The Clean Screen Habit](http://inessential.com/2016/06/03/the_clean_screen_habit) — iOS Dev Weekly · Issue 254 — Article · Topics: Xcode
  **Published:** `10th June 2016`
  **NeKI brief:** Explores The Clean Screen Habit in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Xcode plugin](https://github.com/RobertGummesson/BuildTimeAnalyzer-for-Xcode) — iOS Dev Weekly · Issue 249 — Source repository · Topics: Developer Tools · Performance · Xcode
  **Published:** `6th May 2016`
  **NeKI brief:** In the article I’m linking to here, Robert Gummesson has found some other performance hiccups (and workarounds) and also has a useful Xcode plugin for easily measuring compiler performance. If you’re experiencing slow build times on your project it might be…
- [Change your API endpoint/environment using Xcode Configurations](https://medium.com/@danielgalasko/change-your-api-endpoint-environment-using-xcode-configurations-in-swift-c1ad2722200e) — iOS Dev Weekly · Issue 248 — Article · Topics: Swift · Xcode
  **Published:** `29th April 2016`
  **NeKI brief:** Explains Change your API endpoint/environment using Xcode Configurations with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [Xcode Search: the Hidden Gems](http://holko.pl/2016/04/26/xcode-search) — iOS Dev Weekly · Issue 248 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `29th April 2016`
  **NeKI brief:** Explains Xcode Search the Hidden Gems with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Cloud logging for your apps, because it’s not just about crashes](https://bugfender.com/ios-remote-logger) — iOS Dev Weekly · Issue 246 — Article · Topics: Xcode
  **Published:** `15th April 2016`
  **NeKI brief:** Explains Cloud logging for your apps because it’s not just about crashes with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a.
- [Using Xcode’s Schemes to run a subset of your tests](http://artsy.github.io/blog/2016/04/06/Testing-Schemes) — iOS Dev Weekly · Issue 245 — Article · Topics: Developer Tools · Testing · Xcode
  **Published:** `8th April 2016`
  **NeKI brief:** Explains Using Xcode’s Schemes to run a subset of your tests with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical.
- [wrote about](http://qualitycoding.org/xcode-vs-appcode-testing) — iOS Dev Weekly · Issue 245 — Article · Topics: Testing · Xcode
  **Published:** `8th April 2016`
  **NeKI brief:** Explains wrote about with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Download dSYM files from iTunes Connect for bitcode apps](https://krausefx.com/blog/download-dsym-symbolication-files-from-itunes-connect-for-bitcode-ios-apps) — iOS Dev Weekly · Issue 244 — Article · Topics: Xcode
  **Published:** `1st April 2016`
  **NeKI brief:** Examines When submitting iOS apps to the App Store with Bitcode enabled, your app gets recompiled by Apple, to be optimized for specific devices and architectures. While Bitcode is optional. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [if it exists](http://daringfireball.net/linked/2015/11/12/ipad-pro-xcode) — iOS Dev Weekly · Issue 243 — Article · Topics: Xcode
  **Published:** `25th March 2016`
  **NeKI brief:** Explains if it exists with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Code Injection for Xcode](http://artsy.github.io/blog/2016/03/05/iOS-Code-Injection) — iOS Dev Weekly · Issue 241 — Article · Topics: Developer Tools · Graphics, Media & Games · Xcode
  **Published:** `11th March 2016`
  **NeKI brief:** Explains Code Injection for Xcode with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [A Case Against // MARK: Comments](http://holko.pl/2016/03/10/a-case-against-mark) — iOS Dev Weekly · Issue 241 — Article · Topics: Xcode
  **Published:** `11th March 2016`
  **NeKI brief:** Explains A Case Against MARK Comments with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode 7.3 b4, Swift 2.2](http://www.russbishop.net/xcode-7-3-b4-swift-2-2) — iOS Dev Weekly · Issue 239 — Article · Topics: Swift · Testing · Xcode
  **Published:** `26th February 2016`
  **NeKI brief:** Explains Xcode 7.3 b4 Swift 2.2 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Using Xcode Bots](http://mjtsai.com/blog/2016/02/11/using-xcode-bots) — iOS Dev Weekly · Issue 238 — Article · Topics: Personal Essays · Xcode
  **Published:** `19th February 2016`
  **NeKI brief:** Explains Using Xcode Bots with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Supercharged Search Scopes](http://indiestack.com/2016/02/supercharged-search-scopes) — iOS Dev Weekly · Issue 237 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `12th February 2016`
  **NeKI brief:** Explains Supercharged Search Scopes with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Fix Issue](https://vimeo.com/154148473) — iOS Dev Weekly · Issue 236 — Video · Topics: App Distribution & Store Operations · Graphics, Media & Games · Xcode
  **Published:** `5th February 2016`
  **NeKI brief:** Provides the linked Fix Issue video recording. Useful for following the original demonstration and speaker context, while treating it as supplementary material rather than maintained documentation.
- [VWInstantRun](https://github.com/wangshengjia/VWInstantRun) — iOS Dev Weekly · Issue 232 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `8th January 2016`
  **NeKI brief:** Provides the VWInstantRun source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Little things that can make your life easier in 2016](http://merowing.info/2015/12/little-things-that-can-make-your-life-easier-in-2016) — iOS Dev Weekly · Issue 231 — Article · Topics: Xcode
  **Published:** `1st January 2016`
  **NeKI brief:** Explains Little things that can make your life easier in 2016 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical.
- [AppCode](https://www.jetbrains.com/objc) — iOS Dev Weekly · Issue 229 — Article · Topics: Swift · Xcode
  **Published:** `18th December 2015`
  **NeKI brief:** Explains AppCode with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [KZLinkedConsole](https://github.com/krzysztofzablocki/KZLinkedConsole) — iOS Dev Weekly · Issue 228 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `11th December 2015`
  **NeKI brief:** Provides the KZLinkedConsole source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [describes the process of creating it](http://merowing.info/2015/12/writing-xcode-plugin-in-swift) — iOS Dev Weekly · Issue 228 — Article · Topics: Swift · Xcode
  **Published:** `11th December 2015`
  **NeKI brief:** Explains describes the process of creating it with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Crayons](https://github.com/Sephiroth87/Crayons) — iOS Dev Weekly · Issue 227 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `4th December 2015`
  **NeKI brief:** The GitHub repository contains Crayons, an open-source project with publicly available source code and developer documentation.
- [Storyboard References](http://www.raywenderlich.com/115697/ios-9-storyboards-tutorial-whats-new-in-storyboards) — iOS Dev Weekly · Issue 226 — Tutorial · Topics: Xcode
  **Published:** `27th November 2015`
  **NeKI brief:** Explains Storyboard References with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [LLDB-Is-It-Not](https://github.com/alloy/LLDB-Is-It-Not) — iOS Dev Weekly · Issue 226 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `27th November 2015`
  **NeKI brief:** Provides the LLDB-Is-It-Not source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Reveal-In-Github for Xcode](https://github.com/lzwjava/Reveal-In-Github) — iOS Dev Weekly · Issue 224 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `13th November 2015`
  **NeKI brief:** Provides the Reveal-In-Github for Xcode source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [A Lesson in Xcode Ghost & Third-Party Frameworks](https://possiblemobile.com/2015/11/a-lesson-in-xcode-ghost-third-party-frameworks) — iOS Dev Weekly · Issue 223 — Article · Topics: Xcode
  **Published:** `6th November 2015`
  **NeKI brief:** Explains A Lesson in Xcode Ghost Third-Party Frameworks with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [FixCode](https://github.com/neonichu/FixCode) — iOS Dev Weekly · Issue 223 — Source repository · Topics: Developer Tools
  **Published:** `6th November 2015`
  **NeKI brief:** Usually, the links in this section might give you a chuckle but you’re not coming here to find tools that are going to save you hours. This week is different, this is going to give you a laugh and save you time! 🎉
- [Swift Documentation Markup](https://itunes.apple.com/gb/book/swift-documentation-markup/id1049010423?mt=11) — iOS Dev Weekly · Issue 221 — Article · Topics: Swift · Xcode
  **Published:** `23rd October 2015`
  **NeKI brief:** Explains Swift Documentation Markup with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode Swift Snippets](https://github.com/Abizern/xcode-snippets) — iOS Dev Weekly · Issue 220 — Source repository · Topics: Core Data · Developer Tools · Xcode
  **Published:** `16th October 2015`
  **NeKI brief:** Provides the Xcode Swift Snippets source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Volkswagen](https://github.com/cezheng/Volkswagen-Xcode) — iOS Dev Weekly · Issue 220 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `16th October 2015`
  **NeKI brief:** Examines Detects when your Xcode tests are being run in a CI server, and makes them pass:see_no_evil: - cezheng/Volkswagen-Xcode. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [summary of the changes](http://www.russbishop.net/swift-2-1) — iOS Dev Weekly · Issue 217 — Article · Topics: Swift · Xcode
  **Published:** `25th September 2015`
  **NeKI brief:** Explains summary of the changes with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [XcodeGhost](http://researchcenter.paloaltonetworks.com/2015/09/novel-malware-xcodeghost-modifies-xcode-infects-apple-ios-apps-and-hits-app-store) — iOS Dev Weekly · Issue 217 — Article · Topics: App Distribution & Store Operations · Objective-C & Cocoa · Xcode
  **Published:** `25th September 2015`
  **NeKI brief:** Explains XcodeGhost with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [source has also been uploaded to GitHub](https://github.com/XcodeGhostSource/XcodeGhost) — iOS Dev Weekly · Issue 217 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Xcode
  **Published:** `25th September 2015`
  **NeKI brief:** The page covers “source has also been uploaded to GitHub” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [A Better Way to Automatically Merge Xcode Project Files](https://medium.com/@matto1990/a-better-way-to-automatically-merge-changes-in-your-xcode-project-files-3d83b3583fe4) — iOS Dev Weekly · Issue 217 — Article · Topics: Developer Tools · Xcode
  **Published:** `25th September 2015`
  **NeKI brief:** Explains A Better Way to Automatically Merge Xcode Project Files with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [Automatically resolving pbxproj merge conflicts](http://roadfiresoftware.com/2015/09/automatically-resolving-git-merge-conflicts-in-xcodes-project-pbxproj) — iOS Dev Weekly · Issue 216 — Article · Topics: Developer Tools · Xcode
  **Published:** `18th September 2015`
  **NeKI brief:** Turns out there’s a reason that pbxproj files are actually quite easy to merge as the vast majority of situations will be where multiple people have added files/resources rather than modified settings. So why not just let git know that and let it do the…
- [Managing Xcode](http://pewpewthespells.com/blog/managing_xcode.html) — iOS Dev Weekly · Issue 215 — Article · Topics: Cross-Platform & Web · Dependency Injection · Xcode
  **Published:** `11th September 2015`
  **NeKI brief:** Explains Managing Xcode with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [guide to xcconfig files](http://pewpewthespells.com/blog/xcconfig_guide.html) — iOS Dev Weekly · Issue 215 — Article · Topics: Cross-Platform & Web · Dependency Injection · Xcode
  **Published:** `11th September 2015`
  **NeKI brief:** Explains The Unofficial Guide to xcconfig files with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [overview of what’s new](http://www.russbishop.net/swift-2-beta-6) — iOS Dev Weekly · Issue 213 — Article · Topics: Swift · Xcode
  **Published:** `28th August 2015`
  **NeKI brief:** Explains overview of what’s new with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [AppCode 3.2 Release Candidate](http://blog.jetbrains.com/objc/2015/08/appcode-3-2-release-candidate) — iOS Dev Weekly · Issue 213 — Article · Topics: Swift · Xcode
  **Published:** `28th August 2015`
  **NeKI brief:** Explains AppCode 3.2 Release Candidate with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Swift Compiler Diagnostics](http://oleb.net/blog/2015/08/swift-compiler-diagnostics) — iOS Dev Weekly · Issue 211 — Article · Topics: Swift · Xcode
  **Published:** `14th August 2015`
  **NeKI brief:** Compiler diagnostics become useful when reduced to a minimal expression that reveals failed inference or a type mismatch. The article treats error messages as evidence for restructuring code, not merely obstacles to silence.
- [summary of the changes to Swift](http://russbishop.net/swift-2-beta-5) — iOS Dev Weekly · Issue 210 — Article · Topics: Personal Essays · Swift · Xcode
  **Published:** `7th August 2015`
  **NeKI brief:** Explains summary of the changes to Swift with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode Server Tutorials](http://honzadvorsky.com/articles/2015-08-04-xcs_tutorials_1_getting_started) — iOS Dev Weekly · Issue 210 — Tutorial · Topics: Xcode
  **Published:** `7th August 2015`
  **NeKI brief:** Explains Xcode Server Tutorials with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [second post on integrations](http://honzadvorsky.com/articles/2015-08-06-xcs_tutorials_2_integrations) — iOS Dev Weekly · Issue 210 — Tutorial · Topics: Xcode
  **Published:** `7th August 2015`
  **NeKI brief:** Explains second post on integrations with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Adding an iOS Container View in Xcode](http://spin.atomicobject.com/2015/07/21/ios-container-views) — iOS Dev Weekly · Issue 208 — Article · Topics: Xcode
  **Published:** `24th July 2015`
  **NeKI brief:** Examines An iOS container view allows you to create a reusable component that all of your view controllers can share. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Address Sanitizer](https://mikeash.com/pyblog/friday-qa-2015-07-03-address-sanitizer.html) — iOS Dev Weekly · Issue 206 — Article · Topics: Apple Platform Ecosystem · Cross-Platform & Web · Developer Tools
  **Published:** `10th July 2015`
  **NeKI brief:** Explains Address Sanitizer with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Dash 3](https://blog.kapeli.com/dash-3) — iOS Dev Weekly · Issue 205 — Article · Topics: Xcode
  **Published:** `3rd July 2015`
  **NeKI brief:** Explains Dash 3 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [open source annotation server](https://github.com/Kapeli/Dash-Annotations) — iOS Dev Weekly · Issue 205 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `3rd July 2015`
  **NeKI brief:** Provides the open source annotation server source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Xcode Plugin](https://github.com/omz/Dash-Plugin-for-Xcode) — iOS Dev Weekly · Issue 205 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `3rd July 2015`
  **NeKI brief:** Provides the Dash Plugin for Xcode source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [XcodeServerSDK](https://github.com/czechboy0/XcodeServerSDK) — iOS Dev Weekly · Issue 204 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `26th June 2015`
  **NeKI brief:** Provides the XcodeServerSDK source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Buildasaur](https://github.com/czechboy0/Buildasaur) — iOS Dev Weekly · Issue 204 — Source repository · Topics: Developer Tools · Swift · Xcode
  **Published:** `26th June 2015`
  **NeKI brief:** Provides the Buildasaur source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [UI Testing with Xcode 7](https://medium.com/@larcus94/ui-testing-with-xcode-7-221d16bad276) — iOS Dev Weekly · Issue 204 — Article · Topics: Developer Tools · Testing · Xcode
  **Published:** `26th June 2015`
  **NeKI brief:** Explains UI Testing with Xcode 7 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [tests from the command line with XCTest](https://krausefx.com/blog/run-xcode-7-ui-tests-from-the-command-line) — iOS Dev Weekly · Issue 204 — Article · Topics: Developer Tools · Personal Essays · Testing
  **Published:** `26th June 2015`
  **NeKI brief:** The article explains how to run Xcode 7 UI tests from the command line with XCTest for automated iOS testing workflows.
- [Swift Standard Library.playground](http://oleb.net/blog/2015/06/swift-standard-library-playground) — iOS Dev Weekly · Issue 202 — Article · Topics: Swift · Xcode
  **Published:** `12th June 2015`
  **NeKI brief:** Exploring the standard library in a Playground makes generic algorithms and value behavior inspectable in small experiments. The workflow is useful for testing hypotheses before embedding assumptions in production code.
- [SubEthaEdit](http://www.codingmonkeys.de/subethaedit) — iOS Dev Weekly · Issue 201 — Article · Topics: Xcode
  **Published:** `5th June 2015`
  **NeKI brief:** Explains SubEthaEdit with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [An @import-ant Change in Xcode](http://furbo.org/2015/05/11/an-import-ant-change-in-xcode) — iOS Dev Weekly · Issue 198 — Article · Topics: Xcode
  **Published:** `15th May 2015`
  **NeKI brief:** Explains An import-ant Change in Xcode with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [My Core Data Stack](http://martiancraft.com/blog/2015/03/core-data-stack) — iOS Dev Weekly · Issue 192 — Article · Topics: Core Data · Persistence & Synchronisation · Xcode
  **Published:** `3rd April 2015`
  **NeKI brief:** A production-oriented Core Data stack walkthrough covering setup, contexts, and persistence boundaries. Use it to compare lifecycle and concurrency choices before adopting a shared storage layer.
- [Why I don’t use PDFs for iOS assets](http://bjango.com/articles/idontusepdfs) — iOS Dev Weekly · Issue 192 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `3rd April 2015`
  **NeKI brief:** Explains Why I don’t use PDFs for iOS assets with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [Xcode Coverage](https://github.com/jonreid/XcodeCoverage) — iOS Dev Weekly · Issue 191 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `27th March 2015`
  **NeKI brief:** Provides the Xcode Coverage source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [XCActionBar](https://github.com/pdcgomes/XCActionBar) — iOS Dev Weekly · Issue 190 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `20th March 2015`
  **NeKI brief:** Provides the XCActionBar source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Xcode Compromised](http://furbo.org/2015/03/10/xcode-compromised) — iOS Dev Weekly · Issue 189 — Article · Topics: Objective-C & Cocoa · Security & Privacy · Xcode
  **Published:** `13th March 2015`
  **NeKI brief:** Explains Xcode Compromised with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [NSHipster](http://nshipster.com/swift-1.2) — iOS Dev Weekly · Issue 185 — Article · Topics: Swift · Xcode
  **Published:** `13th February 2015`
  **NeKI brief:** Explains NSHipster with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [good post on what’s new](http://david-smith.org/blog/2015/02/02/ailw-beta-5-documentation-changes) — iOS Dev Weekly · Issue 184 — Article · Topics: Xcode
  **Published:** `6th February 2015`
  **NeKI brief:** Explains good post on what’s new with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [KPRunEverywhereXcodePlugin](https://github.com/kitschpatrol/KPRunEverywhereXcodePlugin) — iOS Dev Weekly · Issue 181 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `16th January 2015`
  **NeKI brief:** Provides the KPRunEverywhereXcodePlugin source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [great tips on the same subject](http://indiestack.com/2014/12/xcode-consolation) — iOS Dev Weekly · Issue 176 — Article · Topics: Testing · Xcode
  **Published:** `12th December 2014`
  **NeKI brief:** The latest objc.io was published this week and as always, it’s a good one. This article by Peter Steinberger was my favourite from this issue though, it’s an in depth investigation into a specific bug in PSPDFKit and is fascinating to read. Daniel Jalkut…
- [The Project File](http://michele.io/the-project-file-part-1) — iOS Dev Weekly · Issue 175 — Article · Topics: Xcode
  **Published:** `5th December 2014`
  **NeKI brief:** Explains The Project File with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Continuous Integration With Xcode Server](http://useyourloaf.com/blog/2014/11/02/continuous-integration-with-xcode-server.html) — iOS Dev Weekly · Issue 171 — Article · Topics: CI/CD & Automation · Cross-Platform & Web · Xcode
  **Published:** `7th November 2014`
  **NeKI brief:** A historical Xcode Server CI setup guide showing how bots, integrations, and signing fit together. It is useful for understanding the pre-Xcode-Cloud workflow and its operational constraints.
- [UI for iOS: Filling Gaps in the UIKit Framework](http://www.telerik.com/ios-ui) — iOS Dev Weekly · Issue 170 — Article · Topics: UIKit · Xcode
  **Published:** `31st October 2014`
  **NeKI brief:** Explains UI for iOS Filling Gaps in the UIKit Framework with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [AppCode and Swift](http://blog.jetbrains.com/objc/2014/10/appcode-joins-swift-club-with-3-1-eap) — iOS Dev Weekly · Issue 170 — Article · Topics: Swift · Xcode
  **Published:** `31st October 2014`
  **NeKI brief:** Explains AppCode and Swift with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Mac OS X Resources At Your Fingertips](http://cloudbees.com/dev) — iOS Dev Weekly · Issue 167 — Article · Topics: Testing · Xcode
  **Published:** `10th October 2014`
  **NeKI brief:** Explains Mac OS X Resources At Your Fingertips with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [UIAlertController](http://nshipster.com/uialertcontroller) — iOS Dev Weekly · Issue 166 — Article · Topics: Xcode
  **Published:** `3rd October 2014`
  **NeKI brief:** UIAlertController presents alerts and action sheets with platform-consistent behavior and accessibility. Use it for short decisions or input, assigning destructive actions accurately and avoiding it as a substitute for a full workflow.
- [Emulating “Scale to Fit” using AutoLayout](http://stackoverflow.com/questions/25766747/emulating-aspect-fit-behaviour-using-autolayout-constraints-in-xcode-6) — iOS Dev Weekly · Issue 165 — Article · Topics: Xcode
  **Published:** `26th September 2014`
  **NeKI brief:** Explains Emulating Scale to Fit using AutoLayout with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Using Vector Images in Xcode 6](http://martiancraft.com/blog/2014/09/vector-images-xcode6) — iOS Dev Weekly · Issue 164 — Article · Topics: Graphics, Media & Games · Xcode
  **Published:** `19th September 2014`
  **NeKI brief:** Use vector PDFs in Xcode asset handling to reduce manually exported device-size variants. Verify which asset types and OS versions preserve vector fidelity, since vector source input does not mean every runtime use remains resolution independent.
- [Replacing Launch Images with Storyboards](http://oleb.net/blog/2014/08/replacing-launch-images-with-storyboards) — iOS Dev Weekly · Issue 161 — Article · Topics: Xcode
  **Published:** `29th August 2014`
  **NeKI brief:** Launch screen storyboards replace static image variants with adaptive layout, reducing device-specific assets. The migration must avoid app-like initialization work because the system displays the launch screen before the process is ready.
- [Auto Layout with minimum pain](https://medium.com/@NSomar/auto-layout-best-practices-for-minimum-pain-c130b2b1a0f6) — iOS Dev Weekly · Issue 161 — Article · Topics: Xcode
  **Published:** `29th August 2014`
  **NeKI brief:** Explains Auto Layout with minimum pain with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Jonathon Mah’s recent post](http://devetc.org/code/2014/07/07/auto-layout-and-views-that-wrap.html) — iOS Dev Weekly · Issue 161 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `29th August 2014`
  **NeKI brief:** This article works through Auto Layout for views whose content wraps and changes intrinsic height. It provides a concrete UIKit layout pattern for combining constraints with dynamic text without hard-coding the final view dimensions.
- [GitHub Xcode Bot Builder](https://github.com/modcloth-labs/github-xcode-bot-builder) — iOS Dev Weekly · Issue 160 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `22nd August 2014`
  **NeKI brief:** Provides the GitHub Xcode Bot Builder source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [GitDiff](https://github.com/johnno1962/GitDiff) — iOS Dev Weekly · Issue 157 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `1st August 2014`
  **NeKI brief:** Provides the GitDiff source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Xcode 6 and Testing](http://nshipster.com/xctestcase) — iOS Dev Weekly · Issue 156 — Article · Topics: Testing · Xcode
  **Published:** `25th July 2014`
  **NeKI brief:** XCTestCase organizes setup, assertions, expectations and performance measurement around isolated test scenarios. Use expectations for asynchronous completion and deterministic fixtures, keeping tests focused on behavior instead of implementation timing.
- [The Core Data stack in Swift](http://www.cimgf.com/2014/06/08/the-core-data-stack-in-swift) — iOS Dev Weekly · Issue 152 — Article · Topics: Core Data · Objective-C & Cocoa · Swift
  **Published:** `27th June 2014`
  **NeKI brief:** Explains The Core Data stack in Swift with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Mobile Designers who Code](http://www.meetup.com/Mobile-Designers-Code/events/186929152) — iOS Dev Weekly · Issue 152 — Article · Topics: Graphics, Media & Games · Xcode
  **Published:** `27th June 2014`
  **NeKI brief:** Explains Mobile Designers who Code with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Mobile Designer at MailChimp](http://mailchimp.theresumator.com/apply/4Jnpzz/DesignerMobile-Apps-Team.html) — iOS Dev Weekly · Issue 146 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `16th May 2014`
  **NeKI brief:** Explains Mobile Designer at MailChimp with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Polychromatic](https://github.com/kolinkrewinkel/Polychromatic) — iOS Dev Weekly · Issue 141 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `11th April 2014`
  **NeKI brief:** Provides the Polychromatic source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [John Chaffee also talked at the same meeting about the Mac App Store](http://vimeo.com/91584758) — iOS Dev Weekly · Issue 141 — Video · Topics: App Distribution & Store Operations · Graphics, Media & Games · Xcode
  **Published:** `11th April 2014`
  **NeKI brief:** Ken Case talking at the Seattle Xcoders meeting from earlier this year about all aspects of upgrade pricing. The talk focuses on the Mac App Store specifically but much of it is relevant in a wider context of App Store pricing in general. John Chaffee also…
- [Quick Look on UIViews](http://useyourloaf.com/blog/2014/03/12/xcode-debugger-quick-look.html) — iOS Dev Weekly · Issue 137 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `14th March 2014`
  **NeKI brief:** Explains Quick Look on UIViews with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [CocoaPods, or How I Learned to Stop Worrying and Love Objective-C Dependency Management](http://irace.me/cocoapods) — iOS Dev Weekly · Issue 136 — Article · Topics: Developer Career & Practice · Objective-C & Cocoa · Xcode
  **Published:** `7th March 2014`
  **NeKI brief:** Explains CocoaPods or How I Learned to Stop Worrying and Love Objective-C Dependency Management with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this.
- [Using CocoaPods to Modularize an iOS App](http://dev.hubspot.com/blog/architecting-a-large-ios-app-with-cocoapods) — iOS Dev Weekly · Issue 132 — Article · Topics: Architecture · Objective-C & Cocoa · Xcode
  **Published:** `7th February 2014`
  **NeKI brief:** HubSpot describes splitting a large iOS codebase into CocoaPods modules, making dependency boundaries and incremental ownership explicit. Useful when evaluating modularization costs and build-time trade-offs.
- [fui](https://github.com/dblock/fui) — iOS Dev Weekly · Issue 130 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `24th January 2014`
  **NeKI brief:** Provides the fui source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [ClangFormat Xcode Plugin](https://github.com/travisjeffery/ClangFormat-Xcode) — iOS Dev Weekly · Issue 129 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `17th January 2014`
  **NeKI brief:** Provides the ClangFormat Xcode Plugin source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [XCPretty](https://github.com/mneorr/XCPretty) — iOS Dev Weekly · Issue 124 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `13th December 2013`
  **NeKI brief:** Provides the XCPretty source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Watchdog](http://watchdogforxcode.com/faq) — iOS Dev Weekly · Issue 122 — Article · Topics: Xcode
  **Published:** `29th November 2013`
  **NeKI brief:** Explains Watchdog with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [The Build Process](http://www.objc.io/issue-6/build-process.html) — iOS Dev Weekly · Issue 120 — Article · Topics: Cross-Platform & Web · Testing · Xcode
  **Published:** `15th November 2013`
  **NeKI brief:** Explains The Build Process with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [MoarFonts](http://pitaya.ch/moarfonts) — iOS Dev Weekly · Issue 119 — Article · Topics: Graphics, Media & Games · Xcode
  **Published:** `8th November 2013`
  **NeKI brief:** Explains MoarFonts with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [iOS Snapshot Test Case](https://github.com/facebook/ios-snapshot-test-case) — iOS Dev Weekly · Issue 117 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `25th October 2013`
  **NeKI brief:** Provides the iOS Snapshot Test Case source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Documentation in Xcode 5](http://confusatory.org/post/63488534619/documentation-in-xcode-5) — iOS Dev Weekly · Issue 115 — Article · Topics: Xcode
  **Published:** `11th October 2013`
  **NeKI brief:** Explains Documentation in Xcode 5 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode 5 Plugin Template](https://github.com/kattrali/Xcode5-Plugin-Template) — iOS Dev Weekly · Issue 114 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `4th October 2013`
  **NeKI brief:** Provides the Xcode 5 Plugin Template source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [LLDB-QuickLook](https://github.com/ryanolsonk/LLDB-QuickLook) — iOS Dev Weekly · Issue 112 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `20th September 2013`
  **NeKI brief:** Provides the LLDB-QuickLook source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Easier merging of Xcode project files](http://danieltull.co.uk/blog/2013/09/05/easier-merging-of-xcode-project-files) — iOS Dev Weekly · Issue 110 — Tutorial · Topics: Developer Community & Business · Xcode
  **Published:** `6th September 2013`
  **NeKI brief:** Explains Easier merging of Xcode project files with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Mergeable XIB files](http://nilsou.com/blog/2013/08/07/xcode-5-finally-makes-interface-builder-a-viable-option-for-teams) — iOS Dev Weekly · Issue 106 — Article · Topics: Xcode
  **Published:** `9th August 2013`
  **NeKI brief:** Explains Mergeable XIB files with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [iOS Artwork Extractor](https://github.com/0xced/iOS-Artwork-Extractor) — iOS Dev Weekly · Issue 99 — Source repository · Topics: Concurrency · Developer Tools · Xcode
  **Published:** `21st June 2013`
  **NeKI brief:** Provides the iOS Artwork Extractor source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Sound Debugging](http://qnoid.com/2013/06/08/Sound-Debugging.html) — iOS Dev Weekly · Issue 98 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `14th June 2013`
  **NeKI brief:** Explains Sound Debugging with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [10.8.4 and the iOS Simulator](http://www.tuaw.com/2013/06/05/devjuice-10-8-4-and-the-ios-simulator) — iOS Dev Weekly · Issue 97 — Article · Topics: Xcode
  **Published:** `7th June 2013`
  **NeKI brief:** Explains 10.8.4 and the iOS Simulator with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Apple’s new Objective-C to Javascript Bridge](http://www.steamclock.com/blog/2013/05/apple-objective-c-javascript-bridge) — iOS Dev Weekly · Issue 94 — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Systems Programming
  **Published:** `17th May 2013`
  **NeKI brief:** Explains Apple’s new Objective-C to Javascript Bridge with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [xctool](https://github.com/facebook/xctool) — iOS Dev Weekly · Issue 92 — Source repository · Topics: Developer Tools · Testing · Xcode
  **Published:** `3rd May 2013`
  **NeKI brief:** Provides the xctool source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Alcatraz](http://mneorr.github.io/Alcatraz) — iOS Dev Weekly · Issue 91 — Article · Topics: Developer Tools · Xcode
  **Published:** `26th April 2013`
  **NeKI brief:** Explains Alcatraz with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Logging with Xcode Breakpoints](http://furbo.org/2013/04/11/logging-with-xcode-breakpoints) — iOS Dev Weekly · Issue 89 — Article · Topics: Developer Tools · Xcode
  **Published:** `12th April 2013`
  **NeKI brief:** Explains Logging with Xcode Breakpoints with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode 4.6 Recommended Build Settings](http://useyourloaf.com/blog/2013/03/03/xcode-4-dot-6-recommended-build-settings.html) — iOS Dev Weekly · Issue 84 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `8th March 2013`
  **NeKI brief:** Explains Xcode 4.6 Recommended Build Settings with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [SCStringsUtility](https://github.com/stefanceriu/SCStringsUtility) — iOS Dev Weekly · Issue 80 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `8th February 2013`
  **NeKI brief:** Provides the SCStringsUtility source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [KSImageNamed](http://ksuther.com/2013/01/22/ksimagenamed-xcode-autocomplete-for-imagenamed) — iOS Dev Weekly · Issue 79 — Article · Topics: Xcode
  **Published:** `1st February 2013`
  **NeKI brief:** Explains KSImageNamed with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [The Case Against Xcode Plugins](http://www.edgecasesshow.com/032-the-case-against-xcode-plugins.html) — iOS Dev Weekly · Issue 77 — Podcast · Topics: Cross-Platform & Web · Developer Community & Business · Xcode
  **Published:** `18th January 2013`
  **NeKI brief:** Explains The Case Against Xcode Plugins with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Halving size of iPad app with ImageOptim+ImageAlpha](http://imageoptim.com/tweetbot.html) — iOS Dev Weekly · Issue 76 — Article · Topics: Cross-Platform & Web · Developer Tools · Xcode
  **Published:** `11th January 2013`
  **NeKI brief:** Explains Halving size of iPad app with ImageOptim+ImageAlpha with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [Brand new pixel-perfect icons from Glyphish](http://www.glyphish.com/pro4) — iOS Dev Weekly · Issue 75 — Article · Topics: Xcode
  **Published:** `4th January 2013`
  **NeKI brief:** Explains Brand new pixel-perfect icons from Glyphish with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode LLDB Tutorial](http://www.cimgf.com/2012/12/13/xcode-lldb-tutorial) — iOS Dev Weekly · Issue 72 — Tutorial · Topics: Xcode
  **Published:** `14th December 2012`
  **NeKI brief:** Explains Xcode LLDB Tutorial with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode in a Nutshell](http://cocoaheads.tumblr.com/post/35711948405/xcode-in-a-nutshell) — iOS Dev Weekly · Issue 68 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `16th November 2012`
  **NeKI brief:** Explains Xcode in a Nutshell with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [MiniXcode](https://github.com/Daij-Djan/MiniXcode) — iOS Dev Weekly · Issue 59 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `14th September 2012`
  **NeKI brief:** Provides the MiniXcode source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [ColorSense for Xcode](https://github.com/omz/ColorSense-for-Xcode) — iOS Dev Weekly · Issue 59 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `14th September 2012`
  **NeKI brief:** Provides the ColorSense for Xcode source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Stop Xcode Automatic Termination](http://useyourloaf.com/blog/2012/08/13/xcode-automatic-termination.html) — iOS Dev Weekly · Issue 55 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `17th August 2012`
  **NeKI brief:** Explains Stop Xcode Automatic Termination with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Automatic Property Synthesis with Xcode 4.4](http://useyourloaf.com/blog/2012/08/01/property-synthesis-with-xcode-4-dot-4.html) — iOS Dev Weekly · Issue 53 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `3rd August 2012`
  **NeKI brief:** Explains Automatic Property Synthesis with Xcode 4.4 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Fluid](https://www.fluidui.com/editor/live) — iOS Dev Weekly · Issue 51 — Article · Topics: Xcode
  **Published:** `20th July 2012`
  **NeKI brief:** Explains Fluid with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [The Crazy Things you can do with Objective-C Dot Notation](http://www.learn-cocos2d.com/2012/06/crazy-objectivec-dot-notation) — iOS Dev Weekly · Issue 47 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `22nd June 2012`
  **NeKI brief:** Explains The Crazy Things you can do with Objective-C Dot Notation with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical.
- [How to make Xcode’s UI work for you](http://brian-webster.tumblr.com/post/22060296528/how-to-make-xcode-4s-ui-work-for-you-maybe) — iOS Dev Weekly · Issue 40 — Article · Topics: Xcode
  **Published:** `4th May 2012`
  **NeKI brief:** Explains How to make Xcode’s UI work for you with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [Easy Xcode Static Library Subprojects and Submodules](http://www.blog.montgomerie.net/easy-xcode-static-library-subprojects-and-submodules) — iOS Dev Weekly · Issue 40 — Article · Topics: Xcode
  **Published:** `4th May 2012`
  **NeKI brief:** Explains Easy Xcode Static Library Subprojects and Submodules with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [Git branch management with Xcode](http://useyourloaf.com/blog/2012/2/29/git-branch-management-with-xcode.html) — iOS Dev Weekly · Issue 31 — Article · Topics: Developer Career & Practice · Developer Tools · Xcode
  **Published:** `2nd March 2012`
  **NeKI brief:** Explains Git branch management with Xcode with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Xcode and Friends](http://boredzo.org/blog/archives/2012-02-17/xcode-and-friends) — iOS Dev Weekly · Issue 30 — Article · Topics: Objective-C & Cocoa · Xcode
  **Published:** `24th February 2012`
  **NeKI brief:** Explains Xcode and Friends with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [I’ve changed my mind about Xcode snapshots](http://tewha.net/2012/01/ive-changed-my-mind-about-xcode-snapshots) — iOS Dev Weekly · Issue 27 — Article · Topics: Xcode
  **Published:** `3rd February 2012`
  **NeKI brief:** Explains I’ve changed my mind about Xcode snapshots with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [xcodebuild-rb](https://github.com/lukeredpath/xcodebuild-rb) — iOS Dev Weekly · Issue 27 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `3rd February 2012`
  **NeKI brief:** Provides the xcodebuild-rb source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [LLVM 3.0 Release Notes](http://llvm.org/releases/3.0/docs/ReleaseNotes.html) — iOS Dev Weekly · Issue 19 — Article · Topics: Cross-Platform & Web · Systems Programming · Xcode
  **Published:** `9th December 2011`
  **NeKI brief:** Explains LLVM 3.0 Release Notes with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Simple iOS 5 UI Design Tutorial Using Storyboard in XCode 4](http://kurrytran.blogspot.com/2011/07/simple-ios-5-tutorial-using-storyboard.html) — iOS Dev Weekly · Issue 18 — Tutorial · Topics: Cross-Platform & Web · Xcode
  **Published:** `2nd December 2011`
  **NeKI brief:** Explains Simple iOS 5 UI Design Tutorial Using Storyboard in XCode 4 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a.
- [Build Doom3 on MacOSX with Xcode 4](http://fabiensanglard.net/doom3_macosx/index.php) — iOS Dev Weekly · Issue 18 — Article · Topics: Code Quality · macOS & AppKit · Xcode
  **Published:** `2nd December 2011`
  **NeKI brief:** Explains Build Doom3 on MacOSX with Xcode 4 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [Uncrustify Automator Services](https://github.com/tonyarnold/Xcode-4-Uncrustify-Automator-Services) — iOS Dev Weekly · Issue 17 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `25th November 2011`
  **NeKI brief:** Provides the Uncrustify Automator Services source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Xcode 4 Debugging Crash-Course](http://www.learn-cocos2d.com/2011/10/xcode-4-debugging-crashcourse) — iOS Dev Weekly · Issue 10 — Tutorial · Topics: Developer Community & Business · Developer Tools · Xcode
  **Published:** `7th October 2011`
  **NeKI brief:** Explains Xcode 4 Debugging Crash-Course with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [AppCode goes Beta with a 50% discount for 1.0](http://blog.jetbrains.com/objc/2011/09/appcode-goes-beta-with-a-50-discount-for-1-0) — iOS Dev Weekly · Issue 8 — Article · Topics: Xcode
  **Published:** `23rd September 2011`
  **NeKI brief:** Explains AppCode goes Beta with a 50 discount for 1.0 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [Xcode 4 DerivedData and cleaning the build directory](http://useyourloaf.com/blog/2011/9/14/xcode-4-deriveddata-and-cleaning-the-build-directory.html) — iOS Dev Weekly · Issue 8 — Article · Topics: Cross-Platform & Web · Xcode
  **Published:** `23rd September 2011`
  **NeKI brief:** Explains Xcode 4 DerivedData and cleaning the build directory with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev.
- [The part of Xcode 4 that tires me out](http://inessential.com/2011/09/02/the_part_of_xcode_4_that_tires_me_out) — iOS Dev Weekly · Issue 6 — Article · Topics: Xcode
  **Published:** `9th September 2011`
  **NeKI brief:** Explains The part of Xcode 4 that tires me out with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [Xcode 4 Colour Themes](https://github.com/jbrennan/xcode4themes) — iOS Dev Weekly · Issue 5 — Source repository · Topics: Developer Tools · Xcode
  **Published:** `2nd September 2011`
  **NeKI brief:** Provides the Xcode 4 Colour Themes source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [the super mega awesome review](http://pilky.me/view/15) — iOS Dev Weekly · Issue 1 — Article · Topics: Xcode
  **Published:** `5th August 2011`
  **NeKI brief:** Examines JNETOTO membawa konsep baru dalam dunia toto macau digital melalui situs togel modern, akses ringan, dan pengalaman online yang lebih seamless. Temukan informasi terkait togel Maca. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Show TODOs And FIXMEs As Warnings In Xcode 4](http://deallocatedobjects.com/2011/05/11/show-todos-and-fixmes-as-warnings-in-xcode-4) — iOS Dev Weekly · Issue 1 — Article · Topics: Xcode
  **Published:** `5th August 2011`
  **NeKI brief:** Demonstrates surfacing TODO and FIXME markers as Xcode warnings. Follow it for a concrete build-setting and diagnostics workflow that turns source annotations into visible maintenance work.
- [Xcode Snippet Management](https://github.com/lukeredpath/xcodesnippets) — iOS Dev Weekly · Issue 1 — Source repository · Topics: Developer Career & Practice · Developer Tools · Xcode
  **Published:** `5th August 2011`
  **NeKI brief:** Examines A command-line utility for managing Xcode 4 code snippets - lukeredpath/xcodesnippets. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Conditional Breakpoints in Xcode - Debug Specific States Faster](https://go.peterfriese.dev/swift-conditional-breakpoints-xcode?s=web&t=ext) — Not only Swift · Issue 104 — Article · Topics: Developer Community & Business · Swift · Xcode
  **NeKI brief:** Shows how Xcode breakpoint conditions pause only when a Swift expression matches a target state. Use it to reduce debugger noise while keeping conditions cheap and side-effect free.
- [Corner Concentricity in SwiftUI on iOS 26](https://go.peterfriese.dev/swiftui-concentric-rectangle?s=web&t=ext) — Not only Swift · Issue 104 — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Demonstrates iOS 26 ConcentricRectangle and containerShape for aligning nested SwiftUI corners with their container. Check availability and visual results across sizes before replacing explicit radii.
- [Headless Xcode: From Prompt to Simulator with MCP](https://go.peterfriese.dev/ai-headless-xcode-from-prompt-to-simulator-with-mcp?s=web&t=ext) — Not only Swift · Issue 102 — Article · Topics: AI Development · Xcode
  **NeKI brief:** Shows how Xcode 27’s headless MCP server can be enabled, registered per project, and combined with exported Xcode skills. The walkthrough creates files, builds, renders SwiftUI previews, and verifies simulator interaction while retaining per-agent permission approval.
- [XcodeBuildMCP](https://go.peterfriese.dev/xcodebuildmcp?s=web&t=ext) — Not only Swift · Issue 102 — Article · Topics: AI Development · Xcode
  **NeKI brief:** Open-source MCP server and CLI that exposes Xcode build, test, simulator, and project operations to coding agents. Its client configuration and direct CLI modes make it useful for comparing scripted automation with agent-mediated tool calls.
- [Missing Xcode Tools Documentation](https://go.peterfriese.dev/ai-xcode-tools-docs?s=web&t=ext) — Not only Swift · Issue 102 — Article · Topics: AI Development · Xcode
  **NeKI brief:** Community-maintained reference for Xcode’s MCP tool surface, covering bridge registration, windowed and headless workspace identifiers, schemas, recipes, and individual tool behavior. Useful for discovering available build, run, test, preview, and project-edit operations in Xcode 27 beta.
- [Making a SwiftUI sheet automatically size to fit its content](https://go.peterfriese.dev/swiftui-making-a-sheet-automatically-size?s=web&t=ext) — Not only Swift · Issue 99 — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Builds a SwiftUI sheet whose detent follows measured content instead of a fixed fraction of the screen. Use it when content-driven sizing matters, testing measurement loops, dynamic type, rotation, and interactive dismissal.
- [includes skills for Swift and SwiftUI in Xcode](https://dev.to/arshtechpro/wwdc-2026-xcode-27-ships-with-apples-own-agent-skills-what-they-are-and-how-to-use-them-3g2) — Not only Swift · Issue 98 — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Surveys the agent skills bundled with Xcode 27 and how they guide Swift, SwiftUI, testing, and Apple-framework work. Treat it as community orientation, then verify the installed skill contents and supported workflow in the actual Xcode release.
- [Xcode’s responses weren’t compatible with the MCP protocol](https://github.com/google-gemini/gemini-cli/issues/18371) — Not only Swift · Issue 94 — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Describes Xcode’s responses weren’t compatible with the MCP protocol, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [fix on our end](https://github.com/google-gemini/gemini-cli/pull/18376) — Not only Swift · Issue 94 — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Provides the public source repository for fix on our end. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [VecturaKit](https://github.com/rryam/VecturaKit) — Not only Swift · Issue 94 — Source repository · Topics: AI Development · Developer Tools · Graphics, Media & Games
  **NeKI brief:** Provides the public source repository for VecturaKit. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [agent-device](https://github.com/callstackincubator/agent-device) — Not only Swift · Issue 93 — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** This source repository covers controlling iOS and Android devices from AI agents. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Why you should stop stashing and use worktrees](https://www.marcohaber.dev/blog/git-worktrees) — Not only Swift · Issue 89 — Article · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **NeKI brief:** Discusses Why you should stop stashing and use worktrees in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Implementing chat with Firebase AI Logic on iOS](https://www.youtube.com/watch?v=AZ_JYSYUmg4) — Not only Swift · Issue 88 — Video · Topics: AI Development · Xcode
  **NeKI brief:** Builds a SwiftUI chat with Firebase AI Logic, using its Chat API for conversation history, system instructions, multimodal messages, and streamed responses. Useful for separating model context management from the interface's incremental updates.
- [17 Xcode Hacks Every iOS Developer Should Know in 2025](https://swift-pal.com/17-xcode-hacks-every-ios-developer-should-know-in-2025-1f0edb5119b8) — Not only Swift · Issue 85 — Article · Topics: AI Development · Swift · Xcode
  **NeKI brief:** Describes 17 Xcode Hacks Every iOS Developer Should Know in 2025, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [OpenAI-compatible API](https://ai.google.dev/gemini-api/docs/openai) — Not only Swift · Issue 83 — Article · Topics: AI Development · Xcode
  **NeKI brief:** Discusses OpenAI-compatible API in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
