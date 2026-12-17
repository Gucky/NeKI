# Fatbobman’s Swift Weekly

Third-party source index. It provides source attribution and routing metadata, not republished article content. Verify article conclusions independently before applying them.

- Archive: [https://weekly.fatbobman.com/archive](https://weekly.fatbobman.com/archive)
- Last collected: `2026-12-17T22:04:27Z`
- Indexed entries: **166**

## [Issue 166](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-166)

- Published: `2026-12-14T12:02:00.956Z`

**Topics:** Developer Tools · Graphics, Media & Games · macOS & AppKit · Performance · Swift · SwiftUI

**Sections:** After the Moat Collapses: The Reverse-Engineering Frenzy and Its Commercial… · This Week’s Sponsor · Original

**NeKI brief:** Questions how AI-assisted reverse engineering changes incentives for compatibility projects and who bears the commercial risk. Reading covers Kotlin-to-Swift APIs, compiler performance, SwiftUI rendering, alarm scheduling, calendar changes, and isolated development environments.

**Selected links:**
- [A Few Reflections on Learning and Building with AI Agents Over the Past Few Months](https://fatbobman.com/en/posts/learning-and-building-with-ai-agents) — Article · Topics: AI Development · Architecture · Swift
  **NeKI brief:** Describes learning Swift through project-specific agent experiments, using Swift packages to enforce architecture boundaries, and verifying behavior across tests and devices. A folding-screen layout feedback loop illustrates the value of investigating an apparent simulator issue.
- [Swift Export Goes Beta: A Swift API for Your Shared Kotlin Code](https://l.fatbobman.com/w0166-01) — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Swift
  **NeKI brief:** Describes the Kotlin 2.5 Swift export beta, including how suspend functions, flows, and sealed classes map into Swift. Useful when assessing migration away from Objective-C interop.
- [My Swift Package With 200~ Structs, NO Logics (YET) Took More than 5 (sometimes 10) Minutes To Build!](https://l.fatbobman.com/w0166-02) — Article · Topics: Performance · Swift · Swift Package Manager
  **NeKI brief:** Profiles a slow build in a package with many compiler-synthesized conformances, checks what the compilation batch labels actually identify, and compares one change to the synthesized coding path with the original build.
- [Why I Am Moving Typetoon from SwiftUI to Core Animation](https://l.fatbobman.com/w0166-04) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Compares a SwiftUI Canvas renderer with a Core Animation implementation of the same scenes on physical Apple devices. Explains where preparation happens in each implementation and flags differences in the visual workload.
- [simbox: Run Apple Simulators and Toolchains Near-Natively on Linux](https://l.fatbobman.com/w0166-07) — Article · Topics: Dependency Injection · Developer Tools · Product Design
  **NeKI brief:** Documents experimental tooling for replaying and comparing an iOS Simulator build between a Mac worker and Linux runtime. Distinguishes paired-Mac builds, fixture tests, and current physical-device coverage.
- [Community Profile](https://developer.apple.com/news/community-profile-yang-xu) — Article · Topics: Developer Community & Business · Performance · Swift
  **NeKI brief:** Profiles the independent developer behind Fatbobman’s Blog and Swift Weekly, including how his SwiftUI and Core Data projects grew into bilingual developer education.
- [terminal-mac: A Standalone macOS Inside Your Terminal, Built as an Isolated Desktop for AI Agents](https://l.fatbobman.com/w0166-08) — Article · Topics: AI Development · Developer Tools · Product Design
  **NeKI brief:** Documents an early-release macOS guest workflow that streams an isolated desktop into a terminal on Apple silicon, including the boundary between the macOS host, the guest helper, and the viewer.
- [ViewModifier.Content Is a Placeholder, Not Your View](https://l.fatbobman.com/w0166-03) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses nested instances of a SwiftUI modifier to show that Content represents a scoped placeholder. Discusses an experimental change in OpenSwiftUI and distinguishes that experiment from the framework behavior observed in the example.
- [Shipping one of the first AlarmKit apps: what the docs don’t tell you](https://l.fatbobman.com/w0166-05) — Article · Topics: App Distribution & Store Operations · Testing
  **NeKI brief:** Describes AlarmKit integration problems encountered while shipping a calendar-alarm app, from provisioning to stable alarm identity and reconciliation. The author also reports how they tested idempotence and handled the live alarm budget.
- [Detecting a new day in a SwiftUI app](https://l.fatbobman.com/w0166-06) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Recomputes the start of the current day on foreground entry and handles significant time changes. Useful when a suspended or background-launched app may miss a midnight notification.

## [Issue 165](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-165)

- Published: `2026-12-07T12:02:36.683Z`

**Topics:** Apple Platform Ecosystem · Navigation & Deep Linking · Objective-C & Cocoa · Performance · Swift · SwiftUI

**Sections:** It Turns Out SwiftUI Was Once Considered for Open Source · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Recounts a Swiftsonic panel discussion about early attempts to open SwiftUI’s implementation. Recommendations cover Swift expression syntax, deterministic iCloud merges, adaptive layout, live-table benchmarks, and value-driven navigation.

**Selected links:**
- [Gingham Bench: Exploring the Performance Limits of Table Components on Apple Platforms](https://l.fatbobman.com/w0165-05) — Article · Topics: Apple Platform Ecosystem · Performance · Swift
  **NeKI brief:** Publishes comparative benchmarks for live-updating native and custom table views across Apple platforms. Describes measurement setup and the limits of comparing table implementations under different tuning and configuration.
- [Some Thoughts on Development: Engineering Governance for Medium and Large AI-Driven Projects (Part 1)](https://l.fatbobman.com/w0165-06) — Article · Topics: AI Development · Architecture · Developer Career & Practice
  **NeKI brief:** Discusses failure modes observed when coding agents work on larger codebases and ways to constrain decisions during planning. This first part focuses on engineering governance before implementation and calibration.
- [PopoverRoute: Bringing Value-Based Routing to SwiftUI Popovers](https://l.fatbobman.com/w0165-07) — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **NeKI brief:** Provides a package that registers and presents value-based routes through SwiftUI’s native popover APIs. The source includes examples, tests, and the supported platform versions.
- [Safe area and content margins in SwiftUI](https://l.fatbobman.com/w0165-03) — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **NeKI brief:** Follows safe-area insets from the window through navigation bars, keyboard regions and view modifiers into a scroll view. Compares safeAreaPadding, safeAreaInset and contentMargins by their effects on content, backgrounds and scroll indicators.
- [Scaffolding: Organizing Navigation into Composable Flows](https://l.fatbobman.com/w0165-08) — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **NeKI brief:** Provides feature-owned coordinators and typed routes for composing SwiftUI stacks, sheets, tabs, and split views across feature boundaries.
- [The power and limitations of using Swift statements as expressions](https://l.fatbobman.com/w0165-01) — Article · Topics: Swift
  **NeKI brief:** Shows how if and switch expressions simplify returns, assignments, and choosing errors to throw. Swift 6.4 examples expose limits on using them as arguments, applying try await, and inferring a common type for a nil branch.
- [iCloud Key-Value Store Sync: Merge Rules That Keep Data Safe](https://l.fatbobman.com/w0165-02) — Article · Topics: Graphics, Media & Games · Testing
  **NeKI brief:** Designs deterministic merge rules for game progress stored in NSUbiquitousKeyValueStore. Shows how pure merge functions, tie-breakers, and tests address independent edits and externally delivered updates.
- [Apple 移动应用孵⁠化⁠基⁠金](https://www.apple.com.cn/newsroom/2025/03/apple-accelerates-support-for-coding-education-in-China-with-new-RMB-30million-donation) — Article · Topics: Apple Platform Ecosystem · Developer Community & Business
  **NeKI brief:** Announces the Apple Mobile App Incubation Fund and describes its support for developer training and mentorship in China. Supplies the background for the later application announcement.
- [Still Using UIScreen.main for Layout? Migrating to and Validating Resizable iOS Windows](https://l.fatbobman.com/w0165-04) — Article · Topics: UIKit
  **NeKI brief:** Explains how a UIKit migration from UIScreen.main can use the current container and traits for geometry and display scale. Covers staged validation in resizable windows and across scene changes.
- [Apple 应用孵化器二期招募开始啦](https://l.fatbobman.com/w0165-09) — Article · Topics: Testing
  **NeKI brief:** Publishes the second Apple App Incubator intake, including eligibility for small Apple-platform teams with a published or testable product and the application and selection process.

## [Issue 164](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-164)

- Published: `2026-11-30T12:03:47.288Z`

**Topics:** Concurrency · Developer Tools · macOS & AppKit · Objective-C & Cocoa · Performance · Swift

**Sections:** My Code, My Rules · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Reflects on using concrete code and writing to convey engineering intent to coding agents. Related reading covers HTTP RPC with distributed actors, a Swift optimizer diagnosis, macOS capture performance, accessible charts, recurring dates, and cross-platform tools.

**Selected links:**
- [ActorRPC](https://github.com/elementary-swift/actor-rpc) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** Documents CovalentRPC, the project previously called ActorRPC. Shows protocol-defined service calls over HTTP and states that its alpha API and wire format require a Swift snapshot and may change.
- [A ‘Weak’ Too Far: Debugging a Swift Miscompilation](https://l.fatbobman.com/w0164-02) — Article · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** Investigates a release-only crash involving weak capture in an AppKit closure. Compares optimized and unoptimized compiler output and reports how the author isolated the optimizer behavior.
- [OhMyShot](https://github.com/MMFoundation/OhMyShot) — Source repository · Topics: Developer Tools · Foundation & Data Formats · Performance
  **NeKI brief:** Documents a native macOS capture and OCR tool with local-first data handling, optional model packs, and published measurements for wakeups, memory, and capture performance.
- [Flocon: Giving AI Assistants a Window into Your App at Runtime](https://l.fatbobman.com/w0164-07) — Article · Topics: AI Development · Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Presents a desktop debugger and app SDKs for observing a development app’s network calls, timeline, database state, and crashes. Covers local app inspection and simulated network conditions.
- [FloconSwift](https://github.com/openflocon/FloconSwift) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Documents the Swift SDK that connects a developer’s iOS or macOS app to Flocon’s desktop debugger. Lists supported platforms and diagnostic surfaces for Swift applications.
- [SAGA: When AI Makes Cross-Language Porting a New Technical Option](https://l.fatbobman.com/w0164-09) — Article · Topics: AI Development · Objective-C & Cocoa · Swift
  **NeKI brief:** Describes a Swift shader compiler and GPU runtime for targets including Metal, Vulkan, Direct3D, and browser WebGPU. The project lists current shader formats, host support, and benchmark conditions.
- [Building a zero-wakeup macOS capture app and cutting Core ML OCR memory by 4×](https://l.fatbobman.com/w0164-03) — Article · Topics: macOS & AppKit · Performance
  **NeKI brief:** Profiles an idle macOS screen-capture utility and an on-device OCR pipeline. Describes independent power and latency gates, lower-memory handling for large images, and which targets the implementation still misses.
- [Distinctive patterns for categorical data in Swift Charts](https://l.fatbobman.com/w0164-04) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses repeating fills to distinguish Swift Charts categories for people who cannot rely on color differences. Routes dynamic behavior through SwiftUI’s Differentiate Without Color setting.
- [Kido: Running macOS Command-Line Tools on ARM64 Linux](https://l.fatbobman.com/w0164-08) — Article · Topics: Objective-C & Cocoa · Personal Essays · Product Design
  **NeKI brief:** Describes disposable Darwin guests for running macOS command-line binaries on supported Apple silicon and ARM64 Linux hosts. Introduces the runtime model and host constraints.
- [Kido](https://github.com/kido-sh/kido) — Source repository · Topics: Dependency Injection · Developer Tools · Personal Essays
  **NeKI brief:** Documents the Kido CLI and source repository, including how container images start Darwin micro-VMs and the platform prerequisites for running them.
- [ActorRPC: An Experiment with Swift Distributed Actors over HTTP](https://l.fatbobman.com/w0164-01) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Introduces the renamed CovalentRPC experiment with an Embedded Swift browser client and a Swift distributed actor on a server. The discussion covers the limits of the current proof of concept and the design of its HTTP transport.
- [swift-rrule: Parsing and Evaluating iCalendar Recurrence Rules in Swift](https://l.fatbobman.com/w0164-06) — Article · Topics: Foundation & Data Formats · Swift
  **NeKI brief:** Provides a Swift library that parses RFC 5545 recurrence rules, enumerates dates, generates localized descriptions, and converts supported cases to Foundation recurrence rules.
- [accompanying article](https://nshipster.com/cron-and-calendar-recurrencerule) — Article · Topics: Foundation & Data Formats · Swift
  **NeKI brief:** Uses Thanksgiving and Easter rules to compare cron day-field matching with Foundation's Calendar.RecurrenceRule and iCalendar RRULE. Shows why a first-Sunday rule behaves differently from cron step syntax, and where an external calendar calculation is still needed.

## [Issue 163](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-163)

- Published: `2026-11-23T12:03:58.692Z`

**Topics:** App Distribution & Store Operations · Hardware & Devices · Liquid Glass · macOS & AppKit · Swift · SwiftUI

**Sections:** macOS for the Masses, or macOS for Developers? · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Examines friction between macOS permission prompts and agent workflows, including the idea of isolated development guests. The issue also covers animation rendering, iPhone Duo layouts, tvOS frame interpolation, store submissions, and Darwin experiments.

**Selected links:**
- [How an Animation Gets to the Screen](https://l.fatbobman.com/w0163-02) — Article · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** Traces animation work from app code through the Apple rendering stack. Compares UIKit, AppKit, and SwiftUI, relating the framework contracts to recordings and measurements from three platforms.
- [Syncnext: Real-Time Video Frame Interpolation on Apple TV](https://l.fatbobman.com/w0163-03) — Article · Topics: Graphics, Media & Games · Performance · Testing
  **NeKI brief:** Tests real-time video interpolation approaches on physical Apple TV hardware. Compares format and device constraints, optical-flow quality, and frame-time evidence for representative content.
- [SwiftUI Liquid Glass: glassEffect, containers and morphing](https://l.fatbobman.com/w0163-05) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Collects SwiftUI APIs for custom Liquid Glass effects, including grouping, identity-based morphing, and runtime availability. Distinguishes custom surfaces from standard system controls that already apply the material.
- [GlassIntroKit: Building App Onboarding Animations with Liquid Glass and Metal](https://l.fatbobman.com/w0163-10) — Article · Topics: Graphics, Media & Games · Liquid Glass · Swift
  **NeKI brief:** Provides a SwiftUI first-launch introduction implemented with Liquid Glass and Metal across macOS and iOS. The README covers sequencing, accessibility, localization, and example app behavior.
- [earlier open-source repository](https://github.com/twoyi/twoyi) — Source repository · Topics: Cross-Platform & Web · Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Documents the older, discontinued Twoyi Android-container project. Useful as historical context for the distinction between that open-source codebase and the current product.
- [SwiftUI ArrangementView for iPhone Duo Layouts](https://l.fatbobman.com/w0163-04) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows how an iPhone Duo recipe layout can use ArrangementView for split and overlay presentations. Explains the required OS version and why the primary and secondary views get different roles.
- [Twoyi: Running Android on iPhone and iPad](https://l.fatbobman.com/w0163-11) — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Personal Essays
  **NeKI brief:** Describes a current commercial runtime that hosts a separate Android environment in an app. The product page differentiates its mobile and browser offerings and reports its own demonstration conditions.
- [I gave Claude a Mac mini…](https://l.fatbobman.com/w0163-06) — Article · Topics: Testing
  **NeKI brief:** Describes separating local iOS coding from remote simulator work on another Mac. Discusses how queueing, selective test runs, and headless tool access affected the author’s workflow.
- [App Store Compliance Playbook: A Pre-Submission Checklist for App Review](https://l.fatbobman.com/w0163-08) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Provides a cross-store pre-submission checklist and scripts with explicit boundaries for automation and human review. Routes to checks for common submission rejection causes.
- [I used AI agent skills to make five iOS screenshot sets](https://l.fatbobman.com/w0163-07) — Article · Topics: AI Development · App Distribution & Store Operations
  **NeKI brief:** Compares two App Store screenshot authoring workflows across five app editions. Describes how raw simulator captures, per-image control, and strip-wide previews fit together.
- [SiliconForest: Running Open-Source Darwin on Apple Silicon](https://l.fatbobman.com/w0163-09) — Article · Topics: Personal Essays · Product Design
  **NeKI brief:** Documents an early Darwin-based operating-system project running on one Apple silicon Mac. Describes the supporting components and limits of its initial unmodified-app demonstrations.

## [Issue 162](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-162)

- Published: `2026-11-16T12:01:24.364Z`

**Topics:** App Distribution & Store Operations · Developer Community & Business · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** Putting “Better” Before “Faster” · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Argues for using coding agents to raise the quality of a product through small, verified steps. Selections cover the Shopify migration, debugging compilation caches, the Swift project digest, SwiftUI inspectors and glass effects, authorship, and developer tools.

**Selected links:**
- [How we rebuilt the Shopify app in 12 weeks](https://l.fatbobman.com/w0162-01) — Article · Topics: Cross-Platform & Web · Swift · Testing
  **NeKI brief:** Describes Shopify’s migration from React Native to Swift and Kotlin and the review, simulator, and test workflows used to validate agent-generated code across a large app.
- [What’s new in Swift: November 2026 Edition](https://l.fatbobman.com/w0162-03) — Article · Topics: Developer Community & Business · Objective-C & Cocoa · Swift
  **NeKI brief:** Reports the CocoaPods cutoff for new submissions and updates, then surveys Swift package migrations, build performance diagnostics and work on compilation caching. Includes links to the relevant proposals and ecosystem announcements.
- [What is GlassEffectContainer in SwiftUI and how to use it](https://l.fatbobman.com/w0162-04) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Demonstrates grouping custom Liquid Glass shapes with GlassEffectContainer. Compares proximity blending, explicit glassEffectUnion grouping, and matched-geometry or materialize transitions, with tested spacing observations scoped to iOS 27.
- [Yardlet: A Native Multi-Agent Workspace Built with Swift](https://l.fatbobman.com/w0162-07) — Article · Topics: Personal Essays · Swift · SwiftUI
  **NeKI brief:** Documents a native Mac workspace for running multiple coding-agent CLIs side by side while leaving the underlying agent loops and settings in place. The project publishes its own test conditions for memory consumption.
- [Heimdall: Managing App Store Connect Safely with AI Agents](https://l.fatbobman.com/w0162-08) — Article · Topics: AI Development · App Distribution & Store Operations · Developer Career & Practice
  **NeKI brief:** Documents an App Store Connect and App Store Server API integration arranged by functional profiles. Describes read-only operation, write confirmation, and audit history for authorized account administration.
- [Presenting contextual controls with SwiftUI’s inspector](https://l.fatbobman.com/w0162-05) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a contextual inspector that adapts between a trailing column and a sheet. The author reports iOS 27.2 issues with reopening after swipe dismissal, column width, and programmatic detent changes.
- [technical comparison of nine desktop coding agent tools](https://yardlet.app/blog/what-agent-apps-add.html) — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Swift
  **NeKI brief:** Compares how desktop agent apps report status, collect output, and persist after setup. Links observations to dated source commits or documentation and discloses the author’s involvement in one product.
- [Breakpoints Go Grey When You Turn On the Xcode Compile Cache](https://l.fatbobman.com/w0162-02) — Article · Topics: Xcode
  **NeKI brief:** Traces unresolved debug breakpoints in a Tuist and Xcode 27 setup to missing source-path mappings when compilation caching changes paths in debug information. Shows how to verify the diagnosis in LLDB.
- [Trust and Authorship](https://l.fatbobman.com/w0162-06) — Article · Topics: AI Development · Graphics, Media & Games
  **NeKI brief:** Examines how disclosure of AI assistance affects credit and trust in creative work. Uses examples from publishing and indie games to ask what readers expect from an author.

## [Issue 161](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-161)

- Published: `2026-11-09T12:04:05.430Z`

**Topics:** Developer Tools · Persistence & Synchronisation · Swift · SwiftUI · Testing · UIKit

**Sections:** Reflections on Judging a Student Mobile App Competition · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Reflects on the expanding range of student app builders and the importance of first-hand user research. Technical selections cover SwiftPM version resolution, server-sent events, SwiftData rollback, image decoding, animation and layout, and choice of cross-platform stack.

**Selected links:**
- [vapor-sse](https://github.com/kylebrowning/vapor-sse) — Source repository · Topics: Developer Tools · Foundation & Data Formats · Swift
  **NeKI brief:** Documents the renamed swift-sse package for Vapor and Hummingbird. Explains the package traits and release-specific framework, Swift toolchain, and platform requirements.
- [How SwiftUI Animates, and Where It Is Not Like UIKit](https://l.fatbobman.com/w0161-05) — Article · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** Compares SwiftUI, UIKit and AppKit animations using thread traces, simulator runs and physical devices. Documents platform differences when the main thread is blocked and identifies conclusions that come from measurements rather than a documented implementation contract.
- [Skip, Day, and Rust: Why I’d Still Choose Swift and Kotlin](https://l.fatbobman.com/w0161-07) — Article · Topics: AI Development · Cross-Platform & Web · Swift
  **NeKI brief:** Evaluates Swift, Kotlin, and Rust for mobile projects as AI changes porting costs. Weighs portability against integration, verification, and the long-term burden of maintaining a lower-level stack.
- [The AI Assistant Paradox: Apple Can Build the Platform, but Can It Convince Developers?](https://l.fatbobman.com/w0161-08) — Article · Topics: AI Development · App Intents & System Surfaces · Combine & Reactive Programming
  **NeKI brief:** Compares operating-system-integrated and independent AI assistants through permissions, user trust, and third-party platform incentives. Examines whether developer adoption follows naturally from platform access.
- [MockMini: A Minimalist Network Proxy Core Built with C and Swift](https://l.fatbobman.com/w0161-09) — Article · Topics: Developer Tools · Swift · Testing
  **NeKI brief:** Documents a small C and Swift network-proxy core and the boundary of its supported transports. The project describes its packet processing, sanitizer checks, and fuzz testing.
- [Allowing Multiple Major Versions of a Package](https://l.fatbobman.com/w0161-01) — Article · Topics: Swift · Swift Package Manager
  **NeKI brief:** Proposes resolving more than one major version of a Swift package when disjoint requirements meet in a dependency graph. Discusses module aliasing, Swift-only scope for the initial design, and an opt-in implementation.
- [Server-Sent Events in Vapor](https://l.fatbobman.com/w0161-02) — Article · Topics: Networking · Swift
  **NeKI brief:** Implements an event stream in Vapor with HTTP responses that remain open for one-way progress updates. Covers the Server-Sent Events wire format and the client’s reconnect behavior.
- [SwiftData rollback after a failed save](https://l.fatbobman.com/w0161-03) — Article · Topics: Dependency Injection · Swift · SwiftData
  **NeKI brief:** Centralizes SwiftData failed-save rollback so pending edits cannot leak into a later save. Explains the shared-context trade-off, processPendingChanges before rollback in injected failures, and task-local failure flags that isolate parallel tests.
- [Why I stopped letting Apple’s ImageIO open huge PSDs: a fast native PSB reader in Swift 6](https://l.fatbobman.com/w0161-04) — Article · Topics: Swift
  **NeKI brief:** Builds a specialized Swift reader for very large RGB Photoshop documents and measures it against ImageIO. It limits work to the flattened pixels and reads or downsamples rows without holding a full-resolution image in memory.
- [The role of layout priority in SwiftUI containers](https://l.fatbobman.com/w0161-06) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Distinguishes how stacks allocate space by priority from how ZStack derives its own size. Shows custom Layout access to subview priorities and explains why lazy containers, list rows, and ViewThatFits follow different sizing or selection policies.

## [Issue 160](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-160)

- Published: `2026-11-02T12:03:05.007Z`

**Topics:** App Distribution & Store Operations · macOS & AppKit · Performance · Swift · SwiftUI · Xcode

**Sections:** The Case of the Rapidly Disappearing Disk Space · Recent Recommendations · Tools

**NeKI brief:** Uses runaway temporary files and retained backup snapshots to explain storage risks in agent workflows. Reading spans Swift optionals, SwiftUI performance and fold layouts, compatible dependency-injection APIs, isolated verification environments, and Mac packaging tools.

**Selected links:**
- [Run Multiple Claude Code Agents on the Same Xcode Project](https://l.fatbobman.com/w0160-7) — Article · Topics: AI Development · Developer Tools · Testing · Xcode
  **NeKI brief:** Demonstrates parallel coding agents silently overwriting each other’s app on a shared simulator despite separate worktrees. Uses stamped build numbers to expose the collision, then isolates simulator UDIDs and DerivedData per session.
- [SwiftyDMG: A Native SwiftUI App for Creating DMG Images](https://l.fatbobman.com/w0160-9) — Article · Topics: App Distribution & Store Operations · Developer Tools · macOS & AppKit · SwiftUI
  **NeKI brief:** Provides a SwiftUI disk-image packaging workspace with draggable Finder layout, custom artwork, and detailed build logs. The repository explains Finder services and the packaging libraries, while separating current features from planned signing and reusable presets.
- [SwiftUI Performance: Find Redraws in Xcode Instruments](https://l.fatbobman.com/w0160-2) — Article · Topics: Performance · SwiftUI · Xcode
  **NeKI brief:** Profiles a focused interaction with Instruments' SwiftUI template, then follows View Body Updates from hierarchy totals to individual durations and root causes. Distinguishes expensive updates from frequent cheap redraws and calls for repeat measurements after changes.
- [szt: An Ultra-Fast Disk Usage Analyzer Written in Swift](https://l.fatbobman.com/w0160-11) — Article · Topics: Developer Tools · Performance · Swift · Systems Programming
  **NeKI brief:** Explains a Swift disk-usage scanner that batches filesystem metadata reads and distributes directory work across limited threads. Documents physical versus apparent size, hard-link and cloud-file handling, and a size-ranked tree constrained to the terminal.
- [Interesting Ways of Using Swift Optionals](https://l.fatbobman.com/w0160-1) — Article · Topics: Functional Programming · Swift
  **NeKI brief:** Explores Optional.take(), direct enum switching with a nil case, and map/flatMap chains that avoid nested unwrapping. Builds a reusable isNil(or:) predicate to express state checks while keeping optional-handling code concise.
- [iOS 27: Now Playing Framework](https://l.fatbobman.com/w0160-3) — Article · Topics: App Services & Extensions · Graphics, Media & Games
  **NeKI brief:** Models Now Playing metadata, playback snapshots, and remote commands in the same observable player representation. Explains session activation and teardown, the boundary with legacy Media Player APIs, and separate extensions for playback on external devices.
- [SwiftUI Text Interpolation Beyond Plain Strings](https://l.fatbobman.com/w0160-5) — Article · Topics: Foundation & Data Formats · Localization · SwiftUI
  **NeKI brief:** Uses Text interpolation to keep formatted numbers, live dates, styled text, and symbols inside a single localizable sentence. Explains when String variables bypass those overloads and when runtime styling calls for AttributedString instead.
- [Positioning SwiftUI Views Around the Fold on iPhone Duo](https://l.fatbobman.com/w0160-4) — Article · Topics: Hardware & Devices · SwiftUI
  **NeKI brief:** Reworks an adaptive book grid around reserved division regions instead of letting columns cross the fold. Reading inactive regions keeps an even column count while flat, reducing item movement when fold avoidance becomes active.
- [PreviewMD: Quick Look and Markdown Reader for macOS](https://l.fatbobman.com/w0160-10) — Article · Topics: Developer Tools · macOS & AppKit
  **NeKI brief:** Combines native macOS document handling and Quick Look with a bundled offline Markdown renderer. The repository describes source/preview synchronization, local export workflows, test commands, and the boundary between Swift system integration and web presentation.
- [Applying for an ICP Filing Exemption for Apps on China’s App Store](https://l.fatbobman.com/w0160-8) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Documents one developer’s ICP filing exception request for a mainly local-data app on China’s App Store. Walks through support contact, app-specific declarations, signed PDF submission, and approval limits without presenting the outcome as a general exemption.

## [Issue 159](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-159)

- Published: `2026-10-26T12:04:07.007Z`

**Topics:** Concurrency · Cross-Platform & Web · macOS & AppKit · Personal Essays · Swift · Testing

**Sections:** When Apps Are No Longer Tied to a Specific Operating System · Recent Recommendations · Tools

**NeKI brief:** Compares compatibility layers, simulator-hosted apps, and hidden virtual machines as routes across operating-system boundaries. Further reading examines haptics, audio concurrency, nested hosting-view teardown, realtime voice tool contracts, and measured agent-context overhead.

**Selected links:**
- [Why Tuist should build the harness on top of compute](https://l.fatbobman.com/w0159-07) — Article · Topics: AI Development · CI/CD & Automation · Developer Community & Business · Developer Tools
  **NeKI brief:** Argues that Tuist’s opportunity lies in an agent experience above interchangeable compute, informed by build and test data. Proposes native mobile workflows, proactive flaky-test repair, and bring-your-own-model access as a product direction rather than an implemented contract.
- [The remote development mirage](https://pepicrft.me/blog/remote-development-mirage) — Article · Topics: AI Development · CI/CD & Automation · Developer Community & Business · Developer Tools
  **NeKI brief:** Questions remote-development sandboxes by separating provider billing incentives from developers’ local tooling and artifact needs. Identifies build-farm scaling and organization-run agents as stronger uses for rented compute, presenting a developer’s perspective on the trade-offs.
- [The automation graph agents need](https://pepicrft.me/blog/the-automation-graph-agents-need) — Article · Topics: AI Development · Architecture · CI/CD & Automation · Developer Tools
  **NeKI brief:** Proposes a dependency graph that tells coding agents which validation, context, and human reviews follow a change. Extends build-style fingerprinting to reusable decisions and explores fetching only the affected repository slice across providers.
- [SimRun: Run iOS Apps in Independent Mac Windows](https://l.fatbobman.com/w0159-09) — Article · Topics: Developer Tools · macOS & AppKit · Testing · Xcode
  **NeKI brief:** Runs existing iOS Simulator builds in standalone Mac windows and exposes profiles, scripting, and inspection tools. The repository documents an experimental runtime requiring disabled SIP, with unsandboxed apps and behavior that differs from device testing.
- [Running Mac apps on Cutefish](https://l.fatbobman.com/w0159-01) — Article · Topics: Cross-Platform & Web · macOS & AppKit · Systems Programming
  **NeKI brief:** Describes Cutefish’s reimplementation of macOS interfaces for running unchanged graphical Mac apps on Linux. Covers Mach-O loading, AppKit and SwiftUI compatibility experiments, measured rendering costs, and limitations around Apple services and App Store distribution.
- [Every iOS Haptic Pattern, With Code](https://l.fatbobman.com/w0159-03) — Article · Topics: Graphics, Media & Games · SwiftUI · UIKit
  **NeKI brief:** Compares UIKit generators, SwiftUI sensory feedback, and custom Core Haptics timelines with runnable examples. Covers engine lifecycle, parameter curves, AHAP files, device-specific silence, and testing feedback on hardware rather than relying on the Simulator.
- [macOS/iOS Audio Ducking and Smooth Mixing: AVFoundation Pipelines and Concurrency Pitfalls](https://l.fatbobman.com/w0159-04) — Article · Topics: Concurrency · Graphics, Media & Games · Swift
  **NeKI brief:** Builds speech-aware audio ducking with fast attenuation, slower recovery, and generation-token debounce across utterance gaps. Connects that mixer to iOS audio-session competition and main-actor state handling, with separate macOS lifecycle considerations.
- [Mac Android Subsystem: Bringing Android Apps to the Mac Desktop](https://l.fatbobman.com/w0159-10) — Article · Topics: Cross-Platform & Web · macOS & AppKit · Systems Programming
  **NeKI brief:** Integrates Android apps into individual macOS windows by combining LineageOS, QEMU, and Apple’s Hypervisor framework. The repository explains app launchers, notification and clipboard bridges, virtual displays, build layout, and the absence of Google services.
- [How I built Live Voice: one tool contract, six realtime voice providers](https://l.fatbobman.com/w0159-06) — Article · Topics: AI Development · Architecture · Cross-Platform & Web · Security & Privacy
  **NeKI brief:** Shares one tool schema across iOS, Android, and a hosted voice relay while adapting differing audio rates and function-call formats. Describes effect-based confirmations and undo, bounded relay messages, entitlement checks, and provider-specific vision behavior.
- [My Claude Code loads 39.6k tokens before I type anything — here’s where they go](https://l.fatbobman.com/w0159-08) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Audits one Claude Code session’s startup context, separating loaded instructions from deferred tools and cached billing. Shows how to measure memory, skill, and agent overhead before deduplicating rules, adding path scopes, and trimming descriptions.
- [A Dismantled NSHostingView Can Still Create Its View Again](https://l.fatbobman.com/w0159-05) — Article · Topics: macOS & AppKit · Observation & State Management · SwiftUI
  **NeKI brief:** Diagnoses nested NSHostingView content being recreated after its outer representable is dismantled, stealing a shared terminal view. Uses a minimal reproduction to justify explicit hosting-view teardown and recoverable ownership based on live windows.

## [Issue 158](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-158)

- Published: `2026-10-19T12:04:49.151Z`

**Topics:** App Intents & System Surfaces · Persistence & Synchronisation · Swift · SwiftData · Testing · Xcode

**Sections:** Who Is the Real Threat to AI-Relay Apps? · Recent Recommendations · Tools

**NeKI brief:** The editorial asks which product value survives when foundation-model providers absorb wrapper-app features. Recommendations connect system-level intent testing, structured project editing, summary evaluation, Assistive Access, and explicit CloudKit sharing through SwiftDataSync.

**Selected links:**
- [iOS 27: App Intents Testing](https://l.fatbobman.com/w0158-01) — Article · Topics: App Intents & System Surfaces · Testing
  **NeKI brief:** Tests App Intents through a live app's registered definitions in a UI Testing target, rather than directly calling perform(). Covers stable entity references, query results, chained intents, and debug-only setup intents without automating Shortcuts screens.
- [Xcode Projects for the Command Line and Coding Agents](https://l.fatbobman.com/w0159-02) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Demonstrates Apple's xcodeproj and xcprojformatter command-line tools for JSON-format projects, covering targets, synchronized groups, packages, build settings, and xcconfig files. Distinguishes raw project values from resolved settings and warns about the CocoaPods command-name collision.
- [yomado: A Virtual Workspace for AI Agents](https://l.fatbobman.com/w0158-08) — Article · Topics: AI Development · macOS & AppKit
  **NeKI brief:** Creates macOS virtual displays for visual coding-agent workflows and moves selected app windows with restoration checks. Documents shared keyboard focus, private-API compatibility risks, and the unverified boundary around working with physical monitors switched off.
- [SwiftDataSync: Building CloudKit Sync and Sharing for SwiftData Apps](https://l.fatbobman.com/w0158-10) — Article · Topics: Persistence & Synchronisation · SwiftData
  **NeKI brief:** Connects an app-owned SwiftData store to private and shared CloudKit zones with CKSyncEngine and a durable outbox. Keeps record mapping, merge policy, and revoked-share recovery explicit in the app's adapter instead of reflecting arbitrary models.
- [HomeView and Apple TV 4K 2026](https://l.fatbobman.com/w0158-04) — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **NeKI brief:** Collects HomeView launch reporting and follow-up discussion about paired-device recognition, limited third-party CarPlay apps, and shared-screen use. Useful for separating the product's developer-access constraints from competing interpretations of its household role.
- [2026 Apple TV 4K](https://mjtsai.com/blog/2026/10/13/apple-tv-4k-2026) — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **NeKI brief:** Pairs Apple TV 4K hardware changes with developer and user criticism of playback reliability, state restoration, promotion-heavy navigation, and pricing. Follow-up reports add Siri Remote compatibility limits and questions about the product's intended audience.
- [Comparing On-Device and Private Cloud Compute Summaries](https://l.fatbobman.com/w0158-05) — Article · Topics: AI Development · Testing
  **NeKI brief:** Compares trimmed on-device summaries with full-text Private Cloud Compute using fixed baselines, sentence checks, and pairwise model judging. A short-issue control separates model preference from benefits attributed to preserving late conclusions.
- [Making On-Device Summaries Work for Real Issue Lengths](https://www.ioscoffeebreak.com/issue/issue77) — Article · Topics: AI Development · Performance
  **NeKI brief:** Budgets Foundation Models prompts with runtime token counts, trims issue bodies until they fit, and caches summaries using hashes of every prompt input. Explains response headroom, cache-version invalidation, and the information lost by prefix trimming.
- [iPhone Use: Let AI Assistants Control a Real iPhone over USB](https://l.fatbobman.com/w0158-07) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Exposes WebDriverAgent-based iPhone control over USB through a local MCP service and live screen widget. The README explains signing prerequisites, connection reuse, compact observations, screenshot fallback, and safeguards against replaying uncertain actions.
- [Sill: Control Mac Windows from Your iPhone or iPad](https://l.fatbobman.com/w0158-09) — Article · Topics: macOS & AppKit · Networking
  **NeKI brief:** Streams a Mac window or desktop to iPhone and iPad using ScreenCaptureKit, HEVC, and direct encrypted connections. Documents pairing, remote input, optional virtual displays, and limits including no audio and a Mac that must remain awake.
- [some View? without parentheses in Swift 6.4](https://l.fatbobman.com/w0158-03) — Article · Topics: Swift
  **NeKI brief:** Explains Swift 6.4's parsing change for optional opaque and existential types, including some P? and any P?. Covers the remaining parentheses requirement for protocol compositions and compatibility with existing type spellings.
- [SE-0521](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0521-improved-optional-opaque-and-any.md) — Source repository · Topics: Swift
  **NeKI brief:** Defines optional opaque and existential syntax without outer parentheses, including nested optionals and protocol suppressions. Explains why protocol compositions still need grouping and how interface-file spelling preserves compatibility with older compilers.
- [Assistive Access — iOS Easy Mode, Revisited](https://l.fatbobman.com/w0158-06) — Article · Topics: Accessibility
  **NeKI brief:** Shows how UISupportsAssistiveAccess and a dedicated AssistiveAccess scene enable simplified app flows, including UIKit scene routing and previews. Highlights navigation icons and the limitation that third-party setup settings must remain inside the ordinary app.

## [Issue 157](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-157)

- Published: `2026-10-12T12:01:33.317Z`

**Topics:** CI/CD & Automation · Concurrency · Graphics, Media & Games · Performance · Swift · SwiftUI

**Sections:** When Build in Public Goes Back Underground · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Lower cloning costs change the risks of sharing unfinished indie products. The issue pairs that discussion with work ownership beyond task lifetime, calendar performance, localized screenshot verification, and tools that expose verifiable dependency and UI feedback.

**Selected links:**
- [Why your fastlane snapshot screenshots are all in English(and how to check every language)](https://l.fatbobman.com/w0157-05) — Article · Topics: App Distribution & Store Operations · Localization · Testing
  **NeKI brief:** Diagnoses English-only fastlane screenshots through helper ordering, launch context, missing translations, simulator language, and persisted app settings. Describes OCR checks against the built app’s strings, including unsupported-script and unverified-image limitations.
- [Redlamp: A Native RAW Editor Built by a Photography Enthusiast with AI](https://l.fatbobman.com/w0157-06) — Article · Topics: AI Development · Graphics, Media & Games · macOS & AppKit
  **NeKI brief:** Describes an AI-assisted native RAW editor whose sidecar files preserve originals and whose rendering stays on the Mac. Contrasts rapid interface implementation with the harder task of validating colour processing, camera compatibility, and image quality.
- [long wanted more tools that fit the way he prefers to work](https://redlamp.app/blog/why-im-building-redlamp) — Article · Topics: AI Development · Graphics, Media & Games · macOS & AppKit
  **NeKI brief:** Describes an AI-assisted native RAW editor whose sidecar files preserve originals and whose rendering stays on the Mac. Contrasts rapid interface implementation with the harder task of validating colour processing, camera compatibility, and image quality.
- [InnoDI: Turning the Dependency Graph into a Verifiable Build Artifact](https://l.fatbobman.com/w0157-08) — Article · Topics: Architecture · Dependency Injection · Macros & Metaprogramming
  **NeKI brief:** Provides macro-generated dependency containers with explicit wiring, local diagnostics, required build validation, and graph artifacts for cross-module checks. The README distinguishes stable releases from development APIs and explains why deferred dependencies still cannot form ownership cycles.
- [SimAgentation: Annotate the iOS Simulator in Your Browser and Hand the Work to AI](https://l.fatbobman.com/w0157-09) — Article · Topics: AI Development · Developer Tools · Testing
  **NeKI brief:** Connects browser annotations on a simulator to coding agents using accessibility elements, screenshots, and MCP tools. An optional SDK adds source locations; private Xcode frameworks and inaccessible custom drawing define important integration limits.
- [SwiftUIComponents](https://github.com/shial4/SwiftUIComponents) — Source repository · Topics: Cross-Platform & Web · SwiftUI
  **NeKI brief:** Provides caller-owned SwiftUI components, including a calendar with range selection, custom day builders, event dots, and calendar-aware date generation. The repository includes runnable Apple and Android examples and documents Skip Fuse compatibility boundaries.
- [Skip Fuse](https://skip.dev/docs/modules/skip-fuse-ui) — Article · Topics: Cross-Platform & Web · SwiftUI
  **NeKI brief:** Explains how native Swift views bridge through JNI into SkipUI and Jetpack Compose. Documents state synchronization, retained Android composition boundaries, and specific API limitations, helping assess which shared SwiftUI interfaces require platform-specific treatment.
- [The Task Is Not the Unit of Work: Ownership, Isolation, and Cancellation Beyond async/await](https://l.fatbobman.com/w0157-02) — Article · Topics: Architecture · Concurrency
  **NeKI brief:** Separates presentation, task, resource, and product-operation lifetimes before choosing Swift concurrency primitives. Uses uploads, shared sessions, search cancellation, and purchases to show why actors and structured task trees cannot decide ownership or cancellation semantics.
- [SwiftUI Profiling with Instruments: 100,000 Calendar Events](https://l.fatbobman.com/w0157-04) — Article · Topics: Performance · SwiftUI
  **NeKI brief:** Profiles a calendar backed by 100,000 stored events to separate database costs from repeated SwiftUI graph work. Describes snapshot preparation, viewport reduction, cache changes, and removing hover effects while distinguishing diagnostics from controlled benchmarks.
- [AnnotateIt: Closing the Loop from Annotation to Create ML Training on Mac](https://l.fatbobman.com/w0157-07) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Walks from reviewed bounding-box annotations through local Create ML detector training to predictions on new images or video. Explains image-only training datasets, preserved splits, validation checks, and the distinction between detector training and video inference.
- [Revisiting “Split Isolation”](https://l.fatbobman.com/w0157-01) — Article · Topics: Concurrency
  **NeKI brief:** Examines partially actor-isolated non-Sendable types and why sending self into a main-actor task exposes unsafe boundaries. Weighs whole-type isolation against intentional secondary functionality and temporary Swift 6 migration constraints.

## [Issue 156](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-156)

- Published: `2026-10-05T12:03:46.706Z`

**Topics:** AI Development · App Distribution & Store Operations · Swift · SwiftUI · Testing · Xcode

**Sections:** Original · Recent Recommendations · Tools

**NeKI brief:** Google Cloud support is assessed as ecosystem maintenance rather than proof of a server-side revolution. Reading emphasizes progressive data loading, transform mathematics, concise agent inputs, automated accessibility checks, and reviews grounded in requirements and runtime evidence.

**Selected links:**
- [How to reduce token usage in Claude Code, Codex, and Cursor](https://l.fatbobman.com/w0156-04) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Analyzes agent session traces to identify repeated context and costly tool patterns, then applies concise operating rules and a hook to reduce token use. Useful for measuring agent workflow changes rather than guessing from a single prompt.
- [Daniel Saidi](https://l.fatbobman.com/w0156-06) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Provides a Claude Code PreToolUse hook that routes simple Xcode and Swift build commands through xcsift. Guards against unsafe command rewrites and retains pipefail so compressed output does not hide build failures.
- [Some Thoughts on Development - Code Review](https://l.fatbobman.com/w0156-07) — Article · Topics: AI Development · Code Quality
  **NeKI brief:** Argues that people should review specifications and runtime evidence while independent agents inspect code. Demonstrates recorded decisions, bounded review loops, regression evidence, and explicit unresolved findings through the author’s Prowl workflow.
- [WWDC 2027 Wishlist](https://l.fatbobman.com/w0156-08) — Article · Topics: Apple Platform Ecosystem · Product Design
  **NeKI brief:** Collects concrete platform requests, including clearer SwiftUI and UIKit direction, local device synchronization, scoped photo access, and simpler app workflows. Useful as developer product feedback and design criticism, with requested features clearly distinguished from available APIs.
- [Iterative data loading in Swift](https://l.fatbobman.com/w0156-02) — Article · Topics: Concurrency · Health Apps · Performance
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Argent: Let AI Coding Assistants Participate in App Runtime and Verification](https://l.fatbobman.com/w0156-09) — Article · Topics: AI Development · Developer Tools · Testing
  **NeKI brief:** Provides agent-driven simulator and device interaction, deterministic replay, visual comparisons, runtime inspection, and native profiling. The repository describes platform coverage and identifies opt-out telemetry and proprietary helper binaries alongside Apache-licensed source.
- [Using Swift’s ‘some’ keyword beyond SwiftUI](https://l.fatbobman.com/w0156-01) — Article · Topics: Swift
  **NeKI brief:** Uses opaque result types to hide complex concrete generic return types while preserving a single underlying type. The examples show where some improves API boundaries outside SwiftUI and where ordinary protocol values behave differently.
- [Swift SDK](https://cloud.google.com/blog/topics/developers-practitioners/introducing-the-server-side-cloud-swift-sdk) — Article · Topics: Networking · Swift
  **NeKI brief:** Introduces Google's server-side Swift client libraries through SwiftPM setup, Application Default Credentials, async requests, and paginated sequences. Explains the shared authentication and retry packages, and why administrative Cloud credentials belong on servers rather than inside iOS apps.
- [Modifier Order Is Matrix Order](https://l.fatbobman.com/w0156-03) — Article · Topics: Graphics, Media & Games · SwiftUI
  **NeKI brief:** Measures SwiftUI transform chains against affine-matrix predictions and rendered pixels. Explains how modifier order and frame placement change anchors, then isolates offset rounding that later scale effects amplify; evidence is limited to ImageRenderer.
- [Automating accessibility audits for SwiftUI apps with XCTest](https://l.fatbobman.com/w0156-05) — Article · Topics: Accessibility · Testing
  **NeKI brief:** Adds XCTest accessibility audits to a SwiftUI UI test to catch missing descriptions, contrast problems, and clipped text. Useful for establishing automated coverage while still checking interactions that require manual assistive-technology testing.

## [Issue 155](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-155)

- Published: `2026-09-28T12:02:23.259Z`

**Topics:** AI Development · Graphics, Media & Games · macOS & AppKit · Swift · SwiftUI · Xcode

**Sections:** The Month iPhone Duo Gives Developers · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Frames the short iPhone Duo preparation window around simulator limits and real-device feedback, then collects Swift concurrency, background-task, Xcode MCP, and drawing-tool reading. Useful for planning first-pass adaptation without overfitting to simulated hardware.

**Selected links:**
- [Dissecting Xcode 27’s mcpbridge: Apple Skipped swift-sdk and Built Its Own MCP Stack](https://l.fatbobman.com/w0155-04) — Article · Topics: AI Development · Swift · Xcode
  **NeKI brief:** Examines Xcode 27 MCP bridge binaries and proposes a three-process architecture with a JSON-RPC front end, XPC backend, and layered permission checks. Treat the reverse-engineered findings as implementation evidence, not a public API contract.
- [SwiftFairy: A SwiftUI Review Tool That Keeps Agents from Forgetting What They’ve Read](https://l.fatbobman.com/w0155-13) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Introduces SwiftFairy's local MCP review of agent-written Swift and SwiftUI, with line-specific findings and repair guidance. Useful as a concrete static-review workflow while keeping build and runtime validation separate.
- [Part 1](https://calcopilot.app/blog/posts/running-ios-background-tasks-reliably-part1) — Article · Topics: AI Development · App Services & Extensions · Personal Essays
  **NeKI brief:** Documents lessons learned while pursuing reliable iOS background-task execution in iOS 26. The article focuses on the practical reliability gap between scheduling background work and getting it to run consistently, which is useful when designing refresh and deferred-processing workflows.
- [withTaskCancellationShield: Swift 6.4 new feature](https://l.fatbobman.com/w0155-02) — Article · Topics: Swift
  **NeKI brief:** Explains Swift 6.4 task cancellation shields for cleanup that must continue despite an already-cancelled task, then examines availability on older OS versions. Useful for separating cancellation state from the lifetime of required finalization work.
- [Running iOS Background Tasks Reliably, Part 2](https://l.fatbobman.com/w0155-03) — Article · Topics: App Services & Extensions · Personal Essays
  **NeKI brief:** Describes a wake-ping worker added after BGTaskScheduler activity declined when an app went unopened. The case study shows the reliability and privacy trade-offs of prompting background sync from outside the device.
- [Ronnie W.](https://l.fatbobman.com/w0155-08) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Investigates macOS 27 toolbar regrouping when ToolbarSpacer no longer separates controls as expected. Useful for diagnosing navigation-island placement and checking whether a customizable toolbar needs explicit item identities.
- [PaintKit: A Swift Raster Drawing and Image Processing Engine](https://l.fatbobman.com/w0155-12) — Article · Topics: Graphics, Media & Games · Swift
  **NeKI brief:** Presents PaintKit, the Swift raster engine extracted from ItsPaint, with drawing, blending, selections, undo, text, and image encoding. Useful for assessing a reusable native drawing core independently of the app interface.
- [Anton Gubarenko](https://l.fatbobman.com/w0155-09) — Article · Topics: Graphics, Media & Games
  **NeKI brief:** Collects Apple engineers' answers from an iPhone Duo group lab on poses, responsive layout, vertical bars, accessibility, and testing. Useful as a question-led route to platform guidance that still needs checking against current Apple documentation.
- [Part 2](https://l.fatbobman.com/w0155-10) — Article · Topics: Graphics, Media & Games
  **NeKI brief:** Continues the iPhone Duo group-lab questions with answers about adaptive layouts, fold postures, windows, camera occlusion, and simulator tooling. Useful for checking edge cases that a single open-versus-closed layout test can miss.
- [Apple Watch brings distributed system headaches to your app](https://l.fatbobman.com/w0155-05) — Article
  **NeKI brief:** Uses an iPhone and Apple Watch app to illustrate disconnected replicas, local edits, and delayed reconciliation. Useful for treating Watch connectivity as a distributed-state problem instead of assuming a reliable live channel.
- [Antoine van der Lee](https://l.fatbobman.com/w0155-07) — Article
  **NeKI brief:** Walks through iPhone Duo simulator use, resizable SwiftUI layout, ArrangementView, reserved regions, hinge state, and vertical controls. Useful as a broad adaptation checklist before testing a specific screen in each pose.
- [Sarunw](https://l.fatbobman.com/w0155-11) — Article
  **NeKI brief:** Explains how SwiftUI chooses icon and text representations when toolbar items move to iPhone Duo's vertical bar, and when axis behavior overrides that choice. Useful for auditing custom toolbar controls across orientations.

## [Issue 154](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-154)

- Published: `2026-09-21T12:01:38.360Z`

**Topics:** Cross-Platform & Web · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI · Xcode

**Sections:** A “Native” Debate Over SwiftUI Animation · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Uses a debate over SwiftUI animation to compare app-process sampling with Core Animation presentation, then routes to crash diagnostics, iPhone Duo sheets, and Vapor 5. Useful as a dated bundle of implementation questions and source links.

**Selected links:**
- [Hinge: Set the Duo Simulator’s Fold Angle from the Command Line](https://l.fatbobman.com/w0154-07) — Article · Topics: Developer Tools · Xcode
  **NeKI brief:** Hinge exposes an iPhone Duo simulator fold-angle control to scripts and coding agents where simctl and devicectl do not provide one. Its small compiled helper supports repeatable pose testing beyond manual Device Hub interaction.
- [How SwiftUI animation works](https://l.fatbobman.com/w0154-03) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Traces SwiftUI animation from state changes through transactions and sampled values to Core Animation presentation, using OpenSwiftUI as an explanatory implementation. Useful when debugging interruption and frame updates beyond the surface animation modifier.
- [What’s New in Vapor 5 Beta](https://blog.vapor.codes/posts/whats-new-in-vapor-5-beta) — Article · Topics: Macros & Metaprogramming · Swift
  **NeKI brief:** Walks through Vapor 5 beta's revised APIs, Swift HTTP Types integration, service lifecycle, configuration, and experimental route macros. Useful for estimating migration work beyond the headline release announcement.
- [Enriched Markdown: Cross-Platform Markdown Rendering and Editing Without a WebView](https://l.fatbobman.com/w0154-08) — Article · Topics: Cross-Platform & Web · Graphics, Media & Games
  **NeKI brief:** Enriched Markdown renders and edits rich text with native platform components while retaining Markdown output, including a Swift SDK for iOS. Useful when weighing a native editor against a WebView-based approach.
- [iOS 27: CrashReportExtension Framework](https://l.fatbobman.com/w0154-02) — Article
  **NeKI brief:** Explains CrashReportExtension as a way to inspect a failed app from a separate process, where crash analysis is safer than inside a corrupted signal handler. Useful for planning richer diagnostic reports without assuming normal app APIs remain usable after a crash.
- [How we built Devin’s Mac](https://l.fatbobman.com/w0154-01) — Article · Topics: AI Development
  **NeKI brief:** Describes the virtualized macOS infrastructure behind Devin's cloud agent, including how remote machines can compile and exercise Apple-platform apps. Useful for understanding permissions, simulator access, and feedback loops that local agents take for granted.
- [Vapor 5 Beta Released](https://l.fatbobman.com/w0154-06) — Article · Topics: Developer Community & Business
  **NeKI brief:** Announces Vapor 5's first beta after a broad architectural rewrite and points to the migration material. Use it as release context before evaluating the more detailed API changes and Swift toolchain requirements.
- [Sheets and fold avoidance on iPhone Duo](https://l.fatbobman.com/w0154-05) — Article
  **NeKI brief:** Shows how system sheets change placement and size across iPhone Duo poses while avoiding the fold. Useful for spotting cases where custom controls or presentation choices still put interaction in the crease.

## [Issue 153](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-153)

- Published: `2026-09-14T12:04:34.663Z`

**Topics:** App Distribution & Store Operations · Graphics, Media & Games · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** The Opportunities and Challenges of iPhone Duo · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Assesses iPhone Duo's native-development opportunity and cross-platform adaptation pressure, then curates Swift 6.4 debugging and Hashable changes, SwiftData scaling, screenshot automation, scoped state, SwiftMusic, and Homebrew 7.

**Selected links:**
- [How to list big models cheaply: Vein vs SwiftData](https://l.fatbobman.com/w0153-03) — Article · Topics: Performance · Swift · SwiftData
  **NeKI brief:** Benchmarks large-list behavior in Vein against SwiftData, focusing on initial fetch time, memory use, and lazy field loading. Useful for evaluating how persistence-model shape affects rendering cost.
- [Vein](https://github.com/amethystsoft/vein) — Source repository · Topics: Developer Tools · Swift · SwiftData
  **NeKI brief:** Implements a cross-platform declarative database inspired by SwiftData, with lazy field loading designed to reduce initial fetch cost and memory pressure for large models and long lists.
- [SwiftUI iPhone Duo Skill](https://github.com/FloWritesCode/fwc-swiftui-skills/tree/main/skills/swiftui-iphone-duo) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Packages Apple's iPhone Duo layout and API guidance into a coding-agent skill covering adaptive SwiftUI, system bars, fold regions, and current SDK limitations. Useful as implementation context that still needs primary-source verification.
- [SwiftMusic: Declaring Music in Swift](https://l.fatbobman.com/w0153-12) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Introduces SwiftMusic's declarative model for patterns, sounds, result builders, modifiers, beat-domain events, and render plans. It clarifies that audio output and editing remain responsibilities of the host application.
- [Abstracting SwiftUI state with scopes](https://l.fatbobman.com/w0153-06) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Develops a scoped approach to SwiftUI state that combines local values, environment dependencies, and observable models while remaining controllable from previews, navigation flows, and external callers.
- [ScopedState](https://github.com/auramagi/swift-scoped-state) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Implements statically declared SwiftUI state scopes that connect local view state to external observable sources while supporting controlled setup for previews, navigation, and testing.
- [MusicPlaygournd](https://github.com/1amageek/MusicPlaygournd) — Source repository · Topics: Developer Tools · Graphics, Media & Games · Swift
  **NeKI brief:** Provides a native macOS live editor built on SwiftMusic, demonstrating how a host can turn declarative music events and render plans into an interactive composition and playback environment.
- [Module Tracking in Swift Debug Info](https://l.fatbobman.com/w0153-01) — Article · Topics: Swift
  **NeKI brief:** Explains Swift 6.3 and 6.4 module tracking in debug information, including more precise LLDB module loading, smaller dSYM bundles, and task-tree inspection for debugging structured concurrency.
- [Artem Mirzabekian](https://l.fatbobman.com/w0153-11) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Introduces ArrangementView for expressing the relationship between two SwiftUI content regions so the system can choose split or overlay presentation based on space and fold geometry.
- [Florian Schweizer](https://l.fatbobman.com/w0153-07) — Article
  **NeKI brief:** Argues that iPhone Duo adaptation should begin with available space and native adaptive containers rather than device detection, while documenting current simulator and SDK limits for testing fold-specific behavior.
- [New Hashable conformances in Swift 6.4](https://l.fatbobman.com/w0153-02) — Article · Topics: Swift
  **NeKI brief:** Details the Swift 6.4 Hashable conformances added by SE-0514 and SE-0523 for Dictionary.Keys, CollectionOfOne, EmptyCollection, and UnownedTaskExecutor, including the source-compatibility consequence for custom conformances.
- [Transition or ContentTransition](https://l.fatbobman.com/w0153-05) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Distinguishes SwiftUI transition, which animates insertion and removal, from contentTransition, which animates changes inside a stable view. Its examples make the hierarchy-versus-content decision concrete.
- [Sagar Unagar](https://l.fatbobman.com/w0153-09) — Article · Topics: Testing
  **NeKI brief:** Condenses Apple's iPhone Duo design guidance into size-class adaptation, side-mounted system bars, fold displacement, safe areas, and split or overlay arrangement containers.
- [Jordan Morgan](https://l.fatbobman.com/w0153-10) — Article · Topics: Graphics, Media & Games
  **NeKI brief:** Summarises Apple's iPhone Duo developer talks across adaptive layouts, system bars, safe areas, cameras, multiple displays, and multitasking, providing a quick route into the topics most apps need first.
- [Homebrew 7: The Release That Says Goodbye to Intel](https://l.fatbobman.com/w0153-13) — Article
  **NeKI brief:** Reviews Homebrew 7's faster installs, stronger sandboxing, vulnerability database, native macOS app, support-tier changes, and end of macOS Catalina support, including implications for Intel Macs and CI environments.

## [Issue 152](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-152)

- Published: `2026-09-07T12:03:43.098Z`

**Topics:** Core Data · Objective-C & Cocoa · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** When the Mac mini’s Price Is No Longer Mini · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Collects Swift project updates, Embedded Swift and multiplatform experiments, Simulator Bluetooth work, SwiftUI reordering, Swift Charts, and Core Data inspection tools. Treat each linked implementation as a separate compatibility decision.

**Selected links:**
- [Reorder all the things in SwiftUI](https://l.fatbobman.com/w0152-06) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Shows drag-to-reorder behavior for SwiftUI lists, stacks, grids, and custom layouts. Use it to compare container-specific mechanics and interaction feedback rather than assuming List's move support generalizes everywhere.
- [CoreDataBrowser: Quickly Inspect Local Data in the Simulator](https://l.fatbobman.com/w0152-08) — Article · Topics: Core Data · Developer Tools · Persistence & Synchronisation
  **NeKI brief:** Introduces a Simulator utility for inspecting Core Data stores and pairs its App Store listing with public source. Evaluate schema safety and whether inspection can remain read-only for production-like data.
- [source code is publicly available](https://github.com/kyletaylor94/CoreDataBrowser) — Source repository · Topics: Core Data · Objective-C & Cocoa · Persistence & Synchronisation
  **NeKI brief:** CoreDataBrowser provides tooling for browsing Core Data stores. Follow its source for concrete persistence inspection and debugging workflows, while checking schema, migration, and read/write safety boundaries.
- [Building a sunburst diagram in Swift Charts](https://l.fatbobman.com/w0152-07) — Article · Topics: Objective-C & Cocoa · Swift
  **NeKI brief:** Builds a hierarchical sunburst visualization as nested Swift Charts sectors, aligning child angles with their parent groups. It is useful when choosing data normalization, angular marks, labels, and interaction for multilevel proportions.
- [OpenSwiftUI on ESP32-C3](https://l.fatbobman.com/w0152-03) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Demonstrates an Embedded Swift experiment that runs OpenSwiftUI-style measured stacks and button-driven state updates on an ESP32-C3. Treat it as a constrained-platform prototype rather than general SwiftUI compatibility.
- [Multiplatform Swift, with C++ dependencies via XCFramework, apt and vcpkg](https://l.fatbobman.com/w0152-04) — Article · Topics: Dependency Injection · Swift · Systems Programming
  **NeKI brief:** Builds one Swift package around a C++ dependency across macOS, Linux, and Windows using XCFramework, apt, and vcpkg respectively. It exposes the packaging trade-offs behind a nominally shared API.
- [BLESwift 2.0](https://github.com/kylebrowning/BLESwift) — Source repository · Topics: Developer Tools · Swift · Testing
  **NeKI brief:** Provides Swift 6.2 async and actor-isolated CoreBluetooth APIs, AsyncSequence scanning, typed GATT operations, multicast notifications, background restoration, and Simulator transport. Check supported Apple platforms and real-device parity before adoption.
- [The End of Swift Talk](https://l.fatbobman.com/w0152-01) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains why objc.io ended Swift Talk after 500 episodes while retaining the existing catalogue. It is useful as community and resource-lifecycle context, not as a technical migration guide.
- [What’s new in Swift: August 2026 Edition](https://l.fatbobman.com/w0152-02) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Rounds up August 2026 Swift work across web and Windows support, Embedded Swift, package registries, testing proposals, and ownership-oriented language changes. Use the digest to locate primary project discussions and proposals.
- [Iterable](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Introduces Iterable for borrowing, potentially throwing iteration over noncopyable or nonescapable values. Its Span-based iterator addresses cases that Sequence cannot model without copying or consuming elements.
- [Connecting two iOS simulators over BLE](https://l.fatbobman.com/w0152-05) — Article · Topics: Swift · Testing
  **NeKI brief:** Works around the Simulator's missing CoreBluetooth transport by connecting two simulated apps through host-side BLESwift support. Evaluate how the test path differs from real radios, permissions, restoration, and timing.

## [Issue 151](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-151)

- Published: `2026-08-31T12:01:53.025Z`

**Topics:** App Intents & System Surfaces · App Services & Extensions · Developer Tools · macOS & AppKit · Swift · SwiftUI

**Sections:** Just a Few Keystrokes · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Collects Swift closure-capture diagnostics, realistic background-task scheduling, accessible Swift Charts, direct macOS distribution, and Kotlin Multiplatform to SwiftUI bridging. Treat the issue as curated discovery rather than normative guidance.

**Selected links:**
- [Building an accessible calendar chart with Swift Charts](https://l.fatbobman.com/w0151-04) — Article · Topics: Accessibility · Developer Tools · Swift
  **NeKI brief:** Builds a calendar-style Swift Charts visualization with attention to accessible representation of repeated weekdays and chart data. Use it when visual density must remain understandable to assistive technologies.
- [JindoKit: Preview Dynamic Island presentations in your app](https://l.fatbobman.com/w0151-08) — Article · Topics: App Services & Extensions · Developer Tools · Xcode
  **NeKI brief:** Introduces JindoKit for previewing Dynamic Island presentations in ordinary SwiftUI views. Use it to explore presentation states while validating the result against actual WidgetKit behaviour.
- [Consuming SKIE Flows in SwiftUI](https://l.fatbobman.com/w0151-06) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains consuming Kotlin Flow values in SwiftUI through SKIE when Kotlin Multiplatform owns shared business logic. It is useful for examining bridging and observation boundaries between the two ecosystems.
- [Preview Dynamic Island presentations in your app with JindoKit](https://openswiftuiproject.org/blog/preview-dynamic-island-presentations-with-jindokit) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Describes using JindoKit to render expanded, compact, and minimal Dynamic Island states in a SwiftUI view. It can support preview workflows, but does not replace device or WidgetKit validation.
- [Swift Charts Beyond the Basics](https://books.nilcoalescing.com/swift-charts-beyond-the-basics) — Article · Topics: Swift
  **NeKI brief:** Introduces a book on advanced Swift Charts work. It is a reading-resource lead rather than a precise API reference.
- [Mac App Direct Distribution, DMG Signing & Notarization Guide](https://l.fatbobman.com/w0151-05) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Walks through direct macOS distribution with Developer ID signing, DMG creation, notarization, stapling, and Gatekeeper validation. Use it as a release-process checklist while verifying current Apple requirements.
- [Why Swift is introducing a warning for weak captures within nested closures](https://l.fatbobman.com/w0151-01) — Article · Topics: Developer Career & Practice · Swift
  **NeKI brief:** Explains why nested closure capture lists can still retain an object strongly through an outer closure, and why Swift is adding a warning for that pattern. Use it to review ownership intentionally rather than adding weak captures mechanically.
- [Running iOS Background Tasks Reliably](https://l.fatbobman.com/w0151-02) — Article · Topics: App Services & Extensions · Personal Essays
  **NeKI brief:** Documents the practical unreliability of iOS background-task scheduling and the value of telemetry from real devices. It helps separate a submitted BGTask request from any assumption that work will run on a fixed schedule.
- [Sarunw’s How-to Series Returns](https://l.fatbobman.com/w0151-07) — Article · Topics: Apple Platform Ecosystem
  **NeKI brief:** Notes Sarunw's return to publishing practical Apple-platform articles. It is source-news context rather than an implementation guide.

## [Issue 150](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-150)

- Published: `2026-08-24T12:03:48.210Z`

**Topics:** Developer Tools · Persistence & Synchronisation · Swift · Swift Package Manager · SwiftData · SwiftUI

**Sections:** AI Wanted to Give Up. The Human Didn’t. · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Uses a kernel-debugging story to examine when humans must override an agent's 'unsolvable' judgement, then collects practical leads on package registries, CoreBluetooth cancellation, CloudKit, OCR and Swift tools.

**Selected links:**
- [ArcBLEKit](https://github.com/ilawsonlu/ArcBLEKit) — Source repository · Topics: Concurrency · Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Provides a zero-dependency Swift Concurrency package for BLE central apps on iOS 14 and macOS 11 onward. Its cancellable scanning, connection, GATT, notification, timeout, reconnect, and write-backpressure APIs show how to contain CoreBluetooth delegate complexity.
- [Amethyst Vein: An Open-Source, Cross-Platform Local Persistence Framework with SwiftData-Style APIs](https://l.fatbobman.com/w0150-6) — Article · Topics: Cross-Platform & Web · Swift · SwiftData
  **NeKI brief:** Presents Vein, an open-source local-first ORM with SwiftData-like macros, model containers, queries, migrations, and a SQLite/SQLCipher backend across Apple platforms, Linux, Android, and Windows. Use it to assess a shared Swift persistence layer rather than assuming SwiftData portability.
- [DynamicNotch: Building Polished Notch and Screen-Edge Interactions for macOS](https://l.fatbobman.com/w0150-7) — Article · Topics: Swift · Swift Package Manager · SwiftUI
  **NeKI brief:** Offers a macOS Swift package for notch-aware SwiftUI surfaces and AppKit-backed floating edge windows. It centralizes clipping, hit testing, safe-area and multi-display geometry, placement, and compact-notch reservations while leaving product state and interaction policy to the host app.
- [SwiftTUI: Building Terminal Interfaces the SwiftUI Way](https://l.fatbobman.com/w0150-8) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Provides a beta Swift framework that maps SwiftUI-style views, state, focus, gestures, layout, and animation onto terminal cells. It supports native macOS, Linux, and Windows binaries plus browser/WASI and native-host variants, with partial redraws and TTY-free frame testing.
- [Handling CoreBluetooth Timeouts and Task Cancellation Correctly](https://l.fatbobman.com/w0150-2) — Article · Topics: Concurrency
  **NeKI brief:** Explains wrapping CoreBluetooth delegate callbacks in Swift concurrency while resolving timeout, cancellation, and concurrent-completion races. It distinguishes cancelling a Swift task from ending the underlying Bluetooth operation and uses ArcBLEKit to demonstrate a safer API design.
- [What Is CloudKit? Apple’s Backend Explained](https://l.fatbobman.com/w0150-3) — Article · Topics: Persistence & Synchronisation
  **NeKI brief:** Introduces CloudKit through containers, record schemas, private/shared/public databases, and the choice between direct APIs, Core Data, and SwiftData. It also frames Apple-platform focus, iCloud dependency, schema migration, and infrastructure-control limits before treating it as a backend choice.
- [6 ways to promote your app without spending a penny](https://l.fatbobman.com/w0150-5) — Article
  **NeKI brief:** Suggests six no-spend discovery tactics for independent apps, including showcases, cross-promotion, community participation, mailing lists, public building, and App Store optimization. It pairs the channels with time costs and cautions that community promotion requires honest, rule-respecting participation.

## [Issue 149](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-149)

- Published: `2026-08-17T12:03:38.576Z`

**Topics:** AI Development · App Distribution & Store Operations · Graphics, Media & Games · Swift · SwiftUI · Xcode

**Sections:** Who Is the Slower App Review Process Actually Stopping? · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Connects App Review fraud pressure with current reading on ContentBuilder, headless Xcode MCP, monotonic clocks, reproducible promo assets, AI-era engineering judgment, and precise SwiftUI glyph layout. One linked engineering article is access-restricted.

**Selected links:**
- [From XCUITest to Promo Video](https://l.fatbobman.com/w0149-04) — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Testing
  **NeKI brief:** Treats screenshots and promo videos as reproducible build artifacts: launch into exact SwiftUI state, drive capture with XCUITest, compose with Remotion, and bind inputs through manifests and hashes. It exposes where automation paid off.
- [Headless Xcode: From Prompt to Simulator with MCP](https://l.fatbobman.com/w0149-01) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [iOS 26: Data Detector](https://l.fatbobman.com/w0149-02) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Shows how the Swift-native DataDetector replaces NSTextCheckingResult-style branching with typed matches for links, contacts, calendar events, addresses, and other semantic objects. The examples make the migration from NSDataDetector concrete.
- [GlyphKit: Precise Glyph Layout in SwiftUI with Vector Outlines](https://l.fatbobman.com/w0149-07) — Article · Topics: Accessibility · Swift · SwiftUI
  **NeKI brief:** Renders font glyph outlines into SwiftUI with tight-path or baseline-aligned sizing for point-precise fixed cells. The repository documents sizing modes, requirements, and integration for interfaces where ordinary Text metrics introduce unwanted space.
- [Why Soft Skills Matter More Than Technical Skills in the Age of AI](https://l.fatbobman.com/w0149-06) — Article · Topics: AI Development
  **NeKI brief:** Argues that domain understanding, communication, critical thinking, collaboration, and responsibility become more differentiating as AI lowers the cost of producing code. It is useful for evaluating the human review and product-judgment layer around generated implementations.
- [urgent question](https://mjtsai.com/blog/2026/08/14/tabcontrol-scam-and-the-app-review-queue) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Documents a Mac App Store extension whose imagery, ratings, reviews, and behavior show multiple fraud signals, then connects the example to review-queue pressure. It provides concrete evidence for judging whether per-submission review catches repeat abuse.
- [Measuring Elapsed Time in Swift with ContinuousClock](https://l.fatbobman.com/w0149-03) — Article · Topics: Swift
  **NeKI brief:** Contrasts wall-clock Date measurements with ContinuousClock and SuspendingClock, then builds Duration-based helpers for errors, deadlines, and human formatting. It explains when suspension should or should not count toward elapsed time.

## [Issue 148](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-148)

- Published: `2026-08-10T12:01:23.212Z`

**Topics:** AI Development · Concurrency · Developer Tools · Swift · SwiftUI · Xcode

**Sections:** Apple Intelligence Has Passed Chinese Government Review and Is Coming to China · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Surveys protocol isolation, multi-state SwiftUI previews, concentric button shapes, AI-assisted development, Xcode-oriented Git tooling, versioned DocC publishing and Swift Subprocess 1.0.

**Selected links:**
- [Concentric Buttons with OS 27’s SwiftUI APIs](https://l.fatbobman.com/w0148-04) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Builds a custom SwiftUI button border from GeometryProxy.concentricCornerRadii, including container-shape requirements, nil fallback behavior and the limitation that ButtonBorderShape remains closed.
- [VersionedDocC: Bringing Version Management to Swift-DocC](https://l.fatbobman.com/w0148-07) — Article · Topics: Apple Platform Ecosystem · Developer Career & Practice · Swift
  **NeKI brief:** Presents VersionedDocC's orchestration of immutable release documentation, stable versioned URLs, symbol-graph API comparisons and reusable publishing workflows around the standard Swift and DocC tools.
- [Swift, AI, and the future of software development](https://l.fatbobman.com/w0148-05) — Article · Topics: AI Development · Swift
  **NeKI brief:** Reflects on how LLM-assisted development trades repetitive coding for architecture work while risking skill atrophy, dopamine-driven prompting and unrealistic claims about current AI capabilities.
- [Gitwyn: A Git Client Designed Around the Xcode Workflow](https://l.fatbobman.com/w0148-06) — Article · Topics: Developer Tools · Xcode
  **NeKI brief:** Introduces Gitwyn, a native macOS companion that overlays Xcode with hunk staging, commit graphs, conflict resolution, branch operations and named stashes.
- [Swift Subprocess 1.0](https://l.fatbobman.com/w0148-08) — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **NeKI brief:** Documents the cross-platform swift-subprocess package for launching processes with Swift Concurrency, including streamed I/O, process configuration and an optional Foundation integration trait.
- [An Even Closer Look at Protocols and Global Actors](https://l.fatbobman.com/w0148-01) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Compares whole-protocol, per-requirement and conformance-level global-actor isolation, showing how each choice changes protocol usability and where nonisolated conformances preserve flexibility.
- [Preview Multiple SwiftUI View States with #Preview(arguments:)](https://l.fatbobman.com/w0148-03) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses Xcode 27's #Preview(arguments:) macro to model several named business states as selectable Canvas variants while keeping environment configuration separate from view-state data.

## [Issue 147](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-147)

- Published: `2026-08-03T12:02:34.944Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · Liquid Glass · Swift · SwiftUI · UIKit

**Sections:** Hot Tea or Iced Coffee · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Highlights UIKit compatibility traps around Liquid Glass, a clean-room experiment mapping Apple's rendering layers, and investigations into fixedSize and LazyVStack layout behaviour. Follow it for practical UI diagnostics backed by reproducible examples.

**Selected links:**
- [Memo Property: Reusing More Stateful Business Logic for SwiftUI Views](https://l.fatbobman.com/w0147-04) — Article · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** MemoProperty explores packaging reusable, stateful business logic for SwiftUI views without forcing each view to recreate ownership machinery. Inspect it when repeated observable workflows need a small composable boundary rather than another full view model.
- [TaskProperty](https://github.com/vanvoorden/TaskProperty) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** TaskProperty is a focused experiment for attaching asynchronous, stateful work to SwiftUI views. Use the source to examine task lifetime, cancellation, and reusable ownership semantics before adopting the pattern in production UI code.
- [The Map, Drawn Twice](https://l.fatbobman.com/w0147-01) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Maps responsibilities across Core Graphics, Core Text, Core Image, Core Animation, and SwiftUI by rendering the same scenes through Apple APIs and a clean-room engine. The paired output makes framework boundaries and hidden behavior easier to compare.
- [One Model Object, Multiple Editing Flows: The Missing Layer Between Model and UI](https://l.fatbobman.com/w0147-05) — Article · Topics: Combine & Reactive Programming · Swift · SwiftUI
  **NeKI brief:** Proposes a shared reactive projection layer when one model object participates in several independent editing flows. The approach aims to avoid duplicated view models while preserving per-flow validation, drafts, and commit behavior.
- [Finally found a use case for .fixedSize](https://l.fatbobman.com/w0147-02) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses a concrete SwiftUI layout failure to explain when fixedSize preserves a view’s ideal size and when that choice causes overflow or compression elsewhere. It helps replace name-based avoidance with deliberate layout negotiation.
- [Swift on Windows: A Year of Refinement](https://l.fatbobman.com/w0147-08) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Reviews a year of production Swift-on-Windows refinements, including runtime builds, dependency-chain work, and deployment friction. It is useful for assessing Swift portability from operational evidence rather than assuming Linux or Apple-platform workflows transfer unchanged.
- [Agent Island](https://l.fatbobman.com/w0147-07) — Article
  **NeKI brief:** Agent Island is an open-source desktop companion that surfaces Claude Code and Codex session state and turn alerts without product telemetry. Evaluate it when parallel agent work needs visible status outside terminal windows.
- [Apple External Display Support Lookup](https://l.fatbobman.com/w0147-06) — Article
  **NeKI brief:** Provides a model-specific lookup for Apple Silicon Mac external-display limits, including port, resolution, refresh-rate, and valid configuration details traced to Apple specifications. Use it for hardware planning while rechecking current model documentation before purchase.

## [Issue 146](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-146)

- Published: `2026-07-27T12:04:26.788Z`

**Topics:** CI/CD & Automation · Concurrency · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** It’s Not That the Models Are Slower—The Tasks Have Become Bigger · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Connects broader AI-agent task scope with the need for verifiable objectives, then highlights CoreBluetooth custom executors, Xcode CI management, risk-based GitHub Actions and adaptive SwiftUI layouts. Follow it for workflow and concurrency trade-offs.

**Selected links:**
- [Building adaptive non-modal panels in SwiftUI](https://l.fatbobman.com/w0146-04) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Builds a detent-based, non-modal SwiftUI panel that moves from the bottom edge in portrait to a side edge in wider layouts. It covers geometry-driven detents, dragging, and keeping the underlying content interactive.
- [SwiftUI @ContentBuilder - Faster Type Checking in Xcode 27](https://l.fatbobman.com/w0146-05) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Explains Xcode 27’s SwiftUI ContentBuilder unification and how it reduces result-builder type-checking work while retaining older deployment targets. Follow it when large view expressions compile slowly or custom builders duplicate SwiftUI’s behavior.
- [tswift: A Lightweight Swift Runtime Built with Rust](https://l.fatbobman.com/w0146-06) — Article · Topics: Dependency Injection · Objective-C & Cocoa · Swift
  **NeKI brief:** The tswift repository experiments with a lightweight Swift environment for the browser backed by Rust. Use it to inspect which language and runtime pieces are required for portable execution, without assuming parity with Apple’s production toolchain.
- [Bluetooth without the delegate dance](https://l.fatbobman.com/w0146-01) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Introduces BLESwift and a companion CLI as async/await interfaces over CoreBluetooth’s delegate model. Use it to study actor ownership, asynchronous discovery, cancellation, and testable Bluetooth workflows before replacing an existing delegate implementation.
- [Working with Xcode on CI](https://l.fatbobman.com/w0146-02) — Article · Topics: Objective-C & Cocoa · Xcode
  **NeKI brief:** Explains provisioning Xcode on macOS CI, selecting versions with DEVELOPER_DIR, running first-launch setup, and installing simulator or Metal components. It also documents authentication and stale-toolchain trade-offs that prevent a completely hands-off installer.
- [Squeeze every last bit of value out of GitHub Actions](https://l.fatbobman.com/w0146-03) — Article · Topics: Developer Tools
  **NeKI brief:** Audits GitHub Actions spending by removing flaky reruns, choosing cheaper runners for non-Apple work, retiring obsolete jobs, and tightening caches. The useful lesson is to measure effective validation per minute instead of merely shortening every job.

## [Issue 145](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-145)

- Published: `2026-07-20T12:01:22.890Z`

**Topics:** AI Development · App Distribution & Store Operations · Graphics, Media & Games · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** When Inspiration Outruns the Results · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [getting nowhere with Apple](https://lapcatsoftware.com/articles/2026/7/6.html) — Article · Topics: App Distribution & Store Operations · Cross-Platform & Web
  **NeKI brief:** Diagnoses an App Store Connect login loop by comparing request cookies and finding a missing `dc` session cookie. Follow it for a focused example of browser-level debugging when server behavior contradicts apparent authentication state.

## [Issue 144](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-144)

- Published: `2026-07-13T12:04:48.165Z`

**Topics:** Apple Platform Ecosystem · Combine & Reactive Programming · Macros & Metaprogramming · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #144 · When Every Data Write Comes at a New Price

**NeKI brief:** Examines the real cost of data writes through Swift macros, dependency injection, Swift Package Manager, and SwiftUI persistence patterns. Use this issue to compare architectural seams and identify where abstraction or observation adds measurable work to a data-heavy app.

## [Issue 143](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-143)

- Published: `2026-07-06T12:03:13.020Z`

**Topics:** AI Development · App Distribution & Store Operations · Graphics, Media & Games · Product Design · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #143 · When Linux Becomes “Air”: Containers, Agents, and a “Desktop War” That No…

**Selected links:**
- [Swift Algorithms & Data Structures](https://waynewbishop.github.io/swift-algorithms) — Article · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** Collects Swift algorithms and data-structure examples in runnable form, making it useful for comparing standard-library techniques, complexity trade-offs, and interview-style implementations before introducing custom utilities.

## [Issue 142](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-142)

- Published: `2026-06-29T12:03:26.222Z`

**Topics:** Graphics, Media & Games · Liquid Glass · Objective-C & Cocoa · Swift · SwiftUI · Systems Programming

**Sections:** SPI Joins Apple, and Swift Moves Toward Self-Hosting · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [patch-swift](https://github.com/patch-release/patch-swift) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** patch-swift explores compiling Swift to WebAssembly and hot-updating views through dynamic replacement and serializable descriptions. Use it to study the toolchain and runtime constraints behind a SwiftUI-like web update model.
- [must be buildable using only a C++ host toolchain](https://forums.swift.org/t/dropping-the-requirement-for-c-only-bootstrapping/87739/3) — Article · Topics: Swift · Systems Programming
  **NeKI brief:** Provides the announcement and context for retiring C++-only bootstrapping of the Swift compiler. Use it when tracking the staged migration of parser, AST, type-checker, and mandatory optimization infrastructure.
- [必须能够仅使用 C++ 宿主工具链构建编译器](https://forums.swift.org/t/dropping-the-requirement-for-c-only-bootstrapping) — Article · Topics: Swift · Systems Programming
  **NeKI brief:** Discusses removing Swift's requirement for a compiler that bootstraps solely from a C++ host toolchain. Follow it for compiler-development implications, including the possibility of moving formerly C++-constrained subsystems into Swift.

## [Issue 141](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-141)

- Published: `2026-06-22T12:02:40.587Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Objective-C & Cocoa · Swift · SwiftUI · Testing

**Sections:** Is Anyone Else Excited by Swift’s Progress as a Language? · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Tracks Swift 6.4 concurrency progress alongside KernelKit, Embedded Swift, the iOS UI pipeline, SwiftUI internals, conversion architecture, SwiftOS, and Loupe. It helps readers connect language evolution with low-level platform experiments and practical debugging tools.

## [Issue 140](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-140)

- Published: `2026-06-15T12:03:17.597Z`

**Topics:** Apple Platform Ecosystem · Graphics, Media & Games · macOS & AppKit · Performance · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #140 · WWDC 26: AI Watched It for You — Now What?

**Selected links:**
- [Using Xcode 27’s Agent Skills in Claude, Codex, and Cursor](https://www.avanderlee.com/ai-development/using-xcode-27s-agent-skills-in-claude-codex-and-cursor) — Article · Topics: AI Development · Swift · Xcode
  **NeKI brief:** Demonstrates exporting Xcode 27 agent skills for Claude, Codex, and Cursor, then invoking the same reusable guidance across tools. It addresses portability and setup trade-offs when teams want consistent AI-assisted Swift development workflows.
- [EnableMacosAI](https://github.com/SkyBlue997/enableMacosAI) — Source repository · Topics: AI Development · Developer Tools · macOS & AppKit
  **NeKI brief:** EnableMacosAI documents a workaround for making Apple Intelligence features available in unsupported macOS environments. Treat it as experimental configuration research, not a supported deployment approach or substitute for official eligibility requirements.
- [Skill](https://github.com/superwall/skills) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** Superwall Skills packages Apple developer-update summaries and an assistant-facing skill for fast onboarding. Use it when an agent needs curated WWDC context, while verifying implementation decisions against official session or API sources.
- [WWDC Quick Look](https://wwdc-quick-look.swiftgg.team/articles) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** WWDC Quick Look provides a community index of Apple developer announcements and session takeaways. Use it for fast discovery across topics, treating every summary as a pointer to the authoritative session or documentation.
- [Container 1.0](https://github.com/apple/container) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Apple Container provides container tooling for macOS development environments. Use it when isolating builds or services on Apple Silicon, while checking runtime constraints and image compatibility before replacing existing VM or CI workflows.
- [Swift](https://antongubarenko.substack.com/p/wwdc26-swift-group-lab-q-and-a) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Summarizes SwiftUI Group Lab questions from WWDC26, capturing practical API clarifications and design guidance that are easy to miss in session videos. Useful as a focused follow-up for current SwiftUI adoption decisions.
- [SwiftUI for Beginners](https://antongubarenko.substack.com/p/wwdc26-swiftui-for-beginners-group) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** A WWDC26 beginner-group Q&A focused on SwiftUI fundamentals and onboarding questions. Use it to identify recurring learning obstacles, while checking current API behavior in Apple's own session recordings and documentation.
- [SwiftUI Advanced](https://antongubarenko.substack.com/p/wwdc26-swiftui-group-lab-q-and-a) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Summarizes SwiftUI Group Lab questions from WWDC26, capturing practical API clarifications and design guidance that are easy to miss in session videos. Useful as a focused follow-up for current SwiftUI adoption decisions.
- [Performance](https://antongubarenko.substack.com/p/wwdc26-power-and-performance-group) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Summarizes WWDC26 Power and Performance Group Lab answers, giving developers a compact route to optimization guidance and measurement caveats that may not appear in session-level summaries.
- [VisionOS](https://antongubarenko.substack.com/p/wwdc26-visionos-group-lab-q-and-a) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Collects WWDC26 visionOS Group Lab questions and answers, useful for resolving practical platform-integration details and identifying areas where direct Apple documentation or experiments remain necessary.
- [AI](https://antongubarenko.substack.com/p/wwdc26-coding-intelligence-machine) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Summarizes WWDC26 coding-intelligence discussion, helping teams distinguish model-assisted development workflows from product runtime capabilities before adopting AI tooling in an Apple-platform codebase.
- [Icon Composer](https://antongubarenko.substack.com/p/wwdc26-icon-composer-for-beginners) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** A beginner-oriented WWDC26 discussion of Icon Composer workflows and questions. Follow it for practical design-tool context, but confirm supported asset formats and platform requirements in Apple's current tooling documentation.
- [Camera and Photo](https://antongubarenko.substack.com/p/wwdc26-camera-and-photo-technologies) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** A WWDC26 camera and photo technology Q&A collecting implementation questions from developers. Use it as a topical guide to capture, processing, and media APIs, then validate specifics against Apple frameworks.
- [What’s New in SwiftData for iOS 27](https://azamsharp.com/2026/06/12/whats-new-in-swiftdata.html) — Article · Topics: Cross-Platform & Web · Swift · SwiftData
  **NeKI brief:** Mohammad covers what’s new in SwiftData for iOS 27, showing how enum predicates, sectioned queries, compound predicates, the new .codable attribute, and ResultsObserver remove common workarounds.
- [What is new in SwiftUI after WWDC26](https://swiftwithmajid.com/2026/06/08/what-is-new-in-swiftui-after-wwdc26) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Summarizes SwiftUI additions after WWDC 2026. Use it to discover relevant new layout, rendering, and system-integration capabilities before narrowing to one feature and reading its authoritative API documentation.
- [SwiftUI’s @State is now a macro](https://livsycode.com/swiftui/swiftuis-state-is-now-a-macro) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI's newer macro-based state capabilities and their effect on view-state declarations. Use it when evaluating whether an existing property-wrapper pattern can be simplified without changing ownership or lifecycle semantics.
- [Keeping Up With Swift Forums Using Codex](https://alejandromp.com/development/blog/keeping-up-with-swift-forums-using-codex) — Article · Topics: Swift
  **NeKI brief:** Builds a daily Swift Forums monitoring workflow in which a Swift CLI stores and synchronizes forum data while Codex summarizes new context. Use it as a pattern for separating deterministic collection from AI interpretation.
- [(Some) Unanswered Swift Group Questions](https://www.massicotte.org/blog/wwdc26-unanswered-qa) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** Collects Swift Group questions that remained unanswered around WWDC26, making uncertainty visible instead of implying unsupported behavior. Useful for identifying topics that need direct documentation or reproducible experiments.
- [What’s new in Swift 6.4 at WWDC26](https://onmyway133.com/posts/whats-new-in-swift-6.4-at-wwdc26) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** Surveys Swift 6.4 changes announced around WWDC26, grouping language and toolchain developments for practitioners. Use it as a release-note map and verify proposal status, syntax, and availability in Swift.org sources.
- [iOS 27: Notable UIKit Additions](https://www.swiftjectivec.com/ios-27-notable-uikit-additions) — Article · Topics: Swift · UIKit
  **NeKI brief:** Jordan walks you through the notable UIKit additions in iOS 27, focusing on practical updates to navigation bars, bar buttons, scenes, windows, tab bars, sidebars, menus, and document launch screens.
- [Custom scroll layouts with swipe actions in SwiftUI on iOS 27](https://nilcoalescing.com/blog/CustomScrollLayoutsWithSwipeActionsInSwiftUIOnIOS27) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows custom scroll layouts combined with swipe actions in SwiftUI on iOS 27. Use it when list-like interactions need nonstandard geometry without giving up contextual swipe affordances.
- [Using Claude with Apple Foundation Models](https://artemnovichkov.com/blog/using-claude-with-apple-foundation-models) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** Artem shows how Claude can be used into Apple’s Foundation Models framework on iOS 27, using the same LanguageModelSessionAPI to switch between on-device models and Claude.
- [SwiftUI’s New .prominent Tab in iOS 27 Is Not a Floating Action Button](https://www.sagarunagar.com/blog/swiftui-prominent-tab-is-not-a-floating-action-button) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Sagar shares why SwiftUI’s new .prominent tab role should be used to highlight important destinations, not as a replacement for floating action buttons, toolbar actions, or “add” buttons.
- [Installing simulator runtimes from the command line](https://www.donnywals.com/installing-simulator-runtimes-from-the-command-line) — Article · Topics: Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Explains installing Xcode Simulator runtimes from the command line. Use it when CI or a fresh development machine must provision a specific runtime reproducibly instead of relying on Xcode's graphical download flow.
- [iOS/MacOS: Apple Beta Doc Retriever](https://github.com/0Itsuki0/iOS-MacOS_AppleBetaDocRetriever) — Source repository · Topics: Developer Tools
  **NeKI brief:** AppleBetaDocRetriever collects iOS and macOS beta documentation for offline or searchable reference. Use it when beta APIs change quickly and you need a local comparison aid, while treating Apple's live documentation as authoritative.
- [Swift at Apple: Migrating the TrueType Hinting Interpreter](https://www.swift.org/blog/migrating-truetype-hinting-to-swift) — Article · Topics: Swift
  **NeKI brief:** Describes Apple’s migration of the security-sensitive TrueType hinting interpreter from C to memory-safe Swift, including a reported average performance improvement and published source. It is useful evidence for evaluating incremental systems-code rewrites rather than assuming safety costs speed.

## [Issue 139](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-139)

- Published: `2026-06-09T12:03:24.234Z`

**Topics:** Apple Platform Ecosystem · Core Data · Graphics, Media & Games · Networking · Persistence & Synchronisation · Swift

**Sections:** First Impressions of WWDC 2026: In Line with Expectations, but More Pragmatic · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**Selected links:**
- [A Vision for Networking in Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/networking.md) — Source repository · Topics: Apple Platform Ecosystem · Networking · Swift
  **NeKI brief:** Swift's networking vision analyzes overlapping responsibilities among URLSession, Network.framework, SwiftNIO, and related clients. Follow it when designing an abstraction that should align with the language ecosystem's planned consolidation.
- [Swift HTTP API Proposal](https://github.com/apple/swift-http-api-proposal) — Source repository · Topics: Apple Platform Ecosystem · Networking · Swift
  **NeKI brief:** The Swift HTTP API proposal explores a common foundation for HTTP types and behavior across client and server libraries. Use it to track interoperable networking direction before committing a new cross-library adapter.

## [Issue 138](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-138)

- Published: `2026-06-01T12:04:47.860Z`

**Topics:** Concurrency · Developer Tools · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** Stability > New Features · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**Selected links:**
- [Xcsift](https://github.com/ldomaradzki/xcsift) — Source repository · Topics: AI Development · Developer Tools · Testing
  **NeKI brief:** xcsift condenses xcodebuild output so coding agents receive actionable build and test diagnostics instead of full verbose logs. Use it when agent context windows are consumed by compiler noise rather than failures requiring repair.

## [Issue 137](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-137)

- Published: `2026-05-25T12:03:50.192Z`

**Topics:** Developer Community & Business · Developer Tools · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI

**Sections:** From Community Guidepost to Ecosystem Cornerstone: Dave Verwer’s New Chapter · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [SwiftScript](https://github.com/Cocoanetics/SwiftScript) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** SwiftScript is an experimental embeddable interpreter that parses and executes Swift ASTs with SwiftSyntax rather than invoking swiftc. Use it to study interpreter architecture and dynamic scripting trade-offs in a Swift-hosted environment.

## [Issue 136](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-136)

- Published: `2026-05-18T12:01:58.375Z`

**Topics:** Apple Platform Ecosystem · Developer Tools · macOS & AppKit · Networking · Swift · Xcode

**Sections:** The Vanishing WWDC Wishlists · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [VibeChard](https://github.com/Maples7/VibeChard) — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** VibeChard addresses parallel Xcode-agent builds colliding in DerivedData, module caches, SwiftPM caches, and Simulator state. Use it when concurrent automation needs isolated build environments rather than simply increasing worker count.

## [Issue 135](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-135)

- Published: `2026-05-11T12:02:41.178Z`

**Topics:** AI Development · Concurrency · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI

**Sections:** CocoaPods Is on Its Way Out, but SwiftPM’s Story Is Just Entering Chapter Two · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [Chris Eidhof](https://m.objc.io/@chris) — Tutorial · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [WatchLink](https://github.com/tareksabry1337/WatchLink) — Source repository · Topics: Cross-Platform & Web · Developer Tools
  **NeKI brief:** WatchLink explores Watch connectivity over ordinary network protocols, allowing the peer to be an iPhone, Android device, or other IP endpoint. Use it when a watch feature should not depend on a proprietary phone-pairing transport.

## [Issue 134](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-134)

- Published: `2026-05-04T12:03:54.604Z`

**Topics:** Concurrency · Graphics, Media & Games · Maps & Location · Swift · SwiftUI · Xcode

**Sections:** Getting AI from Handy to Heartfelt · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [KadrUI](https://github.com/SteliyanH/kadr-ui) — Source repository · Topics: Developer Tools · Graphics, Media & Games · Swift
  **NeKI brief:** KadrUI supplies SwiftUI editing components such as multi-track timelines, inspectors, overlays, and keyframe editing. Use it when a video or motion-editing product needs a structured editor surface rather than isolated custom controls.

## [Issue 133](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-133)

- Published: `2026-04-27T12:03:24.228Z`

**Topics:** Concurrency · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI · Testing

**Sections:** Swift Concurrency is Gaining Broader Adoption · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [open source](https://github.com/toprakdeviren/msf) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** msf open-sources a compiler frontend with lexer, parser, and semantic-analysis code. Use it as an educational route through language-tooling architecture, not as a drop-in replacement for the production Swift compiler.

## [Issue 132](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-132)

- Published: `2026-04-20T12:03:00.641Z`

**Topics:** Accessibility · Developer Community & Business · Objective-C & Cocoa · Swift · SwiftUI · UIKit

**Sections:** From OpenSwiftUI to DanceUI: Another Way to Dive into SwiftUI · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [Modern Swift Library Architecture](https://coenttb.com/en/blog/4-1-the-swift-package) — Article · Topics: Architecture · Foundation & Data Formats · Swift
  **NeKI brief:** Describes a layered Swift package ecosystem spanning primitives, standards, and foundations. Use it to study package-boundary design and dependency layering when a growing library family needs more than one monolithic module.
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Community & Business · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.
- [DanceUI](https://github.com/bytedance/DanceUI) — Source repository · Topics: Developer Community & Business · Swift · SwiftUI
  **NeKI brief:** DanceUI is ByteDance's open-source exploration of reimplementing SwiftUI concepts. Use it to inspect alternative declarative-UI architecture and rendering decisions, without assuming behavior matches Apple's private implementation.

## [Issue 131](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-131)

- Published: `2026-04-13T12:03:12.522Z`

**Topics:** AI Development · App Intents & System Surfaces · macOS & AppKit · Swift · SwiftUI · Testing

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #131 · Copyright Walls Demolished by Vibe Coding, and the Developer’s New Moat

**Selected links:**
- [Ignite](https://github.com/twostraws/Ignite) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Ignite is a Swift web framework inspired by SwiftUI-style APIs. Use it to evaluate declarative server-rendered site composition in Swift, while separating its design experiment from claims about an official SwiftUI implementation.
- [SwiftMCP](https://github.com/Cocoanetics/SwiftMCP.git) — Source repository · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** SwiftMCP uses Swift macros to build MCP servers and map App Intents into agent-callable tools. Use it when exposing existing app capabilities to agents while retaining a typed, auditable declaration of each operation.

## [Issue 130](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-130)

- Published: `2026-04-06T12:03:03.974Z`

**Topics:** Architecture · Localization · Navigation & Deep Linking · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Apple’s Rare Concession: When Critical Vulnerabilities Meet the “Update… · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [presentation repository](https://github.com/onevcat/2026-let-s-vision) — Source repository · Topics: AI Development · Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Hosts WWDC-related Slidev material together with raw research and AI collaboration traces. Use it to inspect how a technical talk's claims were assembled and how agent-assisted research can remain reviewable.

## [Issue 129](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-129)

- Published: `2026-03-30T12:03:55.935Z`

**Topics:** Liquid Glass · macOS & AppKit · Performance · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** A Wall Away, Worlds Apart · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [Conduit](https://github.com/christopherkarani/Conduit) — Source repository · Topics: AI Development · Developer Career & Practice · Developer Tools
  **NeKI brief:** Conduit is a unified SDK for working with multiple LLM providers. Use it when an application needs provider substitution behind one interface, while keeping model-specific capabilities and cost differences visible to callers.
- [Colony](https://github.com/christopherkarani/Colony) — Source repository · Topics: AI Development · Developer Career & Practice · Developer Tools
  **NeKI brief:** Colony is an agent runtime built around Apple Foundation Models. Use it to explore agent orchestration on-device, especially where tool execution, memory, and model-session lifecycle need a framework-level boundary.
- [The SwiftUI Way](https://books.nilcoalescing.com/the-swiftui-way) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** The SwiftUI Way targets experienced developers with production patterns and anti-patterns informed by SwiftUI framework experience. Use it when evaluating a complex view architecture rather than looking up an isolated control API.

## [Issue 128](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-128)

- Published: `2026-03-23T12:02:22.360Z`

**Topics:** Concurrency · Core Data · Networking · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Is My App Stuck in Review? · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**Selected links:**
- [Core Data Evolution](https://github.com/fatbobman/CoreDataEvolution) — Source repository · Topics: Core Data · Persistence & Synchronisation · Swift
  **NeKI brief:** CoreDataEvolution experiments with bringing ModelActor-like concurrency structure to Core Data. Use it when modernizing a Core Data stack while retaining its model and store, especially to centralize context ownership and serialized mutations.
- [participate here](https://forums.swift.org/t/prospective-vision-networking) — Article · Topics: Developer Community & Business · Networking · Swift
  **NeKI brief:** The Swift networking vision discussion collects community feedback on simplifying overlapping APIs across URLSession, Network.framework, SwiftNIO, and HTTP clients. Follow it when a networking abstraction decision depends on the ecosystem's future direction.
- [blog post](https://mjtsai.com/blog/2026/03/20/updates-to-vibe-coding-apps-rejected-from-the-app-store) — Article
  **NeKI brief:** Examines App Store rejections involving vibe-coded apps and their update behavior. Use it to frame review and compliance risks around generated code, not as a replacement for Apple's current review guidelines.

## [Issue 127](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-127)

- Published: `2026-03-16T12:04:00.245Z`

**Topics:** App Distribution & Store Operations · Concurrency · Developer Tools · Persistence & Synchronisation · Security & Privacy · Swift

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #127 · Apple at 50 and Me at 51

**Selected links:**
- [Native AI chat app — ultra-fast, privacy-first, 100+ pro features](https://l.fatbobman.com/sb-boltai) — Article · Topics: AI Development · Cross-Platform & Web · Security & Privacy
  **NeKI brief:** Presents BoltAI, a native Mac application for using ChatGPT, Claude, Gemini, and local models. Follow it when evaluating desktop AI tooling, model-provider support, and the boundary between local and hosted inference.
- [ASC CLI](https://github.com/rudrankriyam/App-Store-Connect-CLI) — Source repository · Topics: AI Development · App Distribution & Store Operations · Developer Tools
  **NeKI brief:** App-Store-Connect-CLI automates App Store Connect tasks from the command line, including subscription-related setup. Use it to replace repetitive portal configuration with reviewable scripts, while treating credentials and destructive commands carefully.

## [Issue 126](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-125-cbb)

- Published: `2026-03-09T12:02:58.691Z`

**Topics:** Hardware & Devices · macOS & AppKit · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** MacBook Neo: The Starting Point of Apple’s Return to Campus · This Week’s Sponsor · Original

**Selected links:**
- [Notepad.exe — Your First Stop for Swift Experiments](https://l.fatbobman.com/sb-notepad) — Article · Topics: Personal Essays · Swift · Xcode
  **NeKI brief:** Presents Notepad.exe as a Mac code editor that runs Swift, Python, JavaScript, and Go files, with an on-device agent and Linux testing. Follow it when assessing lightweight cross-language development environments.
- [vChewing Input Method](https://vchewing.github.io/README.html) — Article · Topics: Cross-Platform & Web · Developer Tools · Swift
  **NeKI brief:** vChewing documents a Chinese input method built for Apple platforms, including its user-facing behavior and project context. Follow it as a case study in text-input engineering, not as a general Swift UI tutorial.
- [IMKSwift](https://github.com/vChewing/IMKSwift) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** IMKSwift provides a Swift 6-oriented, @MainActor-isolated base controller for InputMethodKit sessions. Use it when modernizing macOS input methods and avoiding the concurrency hazards inherited from IMKInputController-style callbacks.
- [FOSDEM](https://swiftlang.github.io/event-fosdem) — Article · Topics: Developer Community & Business · Developer Tools · Swift
  **NeKI brief:** Collects Swift DevRoom talks from FOSDEM 2025 in one searchable programme and video index. Use the recordings to compare implementation techniques and ecosystem direction, then follow the referenced repositories or proposals when a talk informs production design.
- [SE-0506](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0506-advanced-observation-tracking.md) — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **NeKI brief:** SE-0506 advances observation tracking for more precise dependency detection and update control. Follow it when SwiftUI or Observation invalidates too broadly and a feature needs explicit understanding of what reads drive recomputation.

## [Issue 125](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-125)

- Published: `2026-03-02T12:02:09.017Z`

**Topics:** AI Development · macOS & AppKit · Objective-C & Cocoa · Personal Essays · Swift · Xcode

**Sections:** OpenClaw Is Impressive — I Just Don’t Really Need It (Yet) · This Week’s Sponsor · Recent Recommendations

**Selected links:**
- [ListKit](https://github.com/Iron-Ham/Lists) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **NeKI brief:** Lists investigates UIKit diffable-data-source stalls caused by snapshot internals, then offers an alternative list approach. Use it when frequent updates cause measurable collection-view hitches and profiling points to diffing overhead.
- [in-depth reverse engineering work](https://github.com/wh1te4ever/super-tart-vphone-writeup) — Source repository · Topics: Developer Community & Business · Developer Tools · Personal Essays
  **NeKI brief:** Documents reverse engineering around vphone-related components in Apple platform firmware. Use it as technical research context for virtual-phone experiments, not as production guidance or an endorsement of unsupported platform modification.
- [SE-0508](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0508-array-expression-trailing-closures.md) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SE-0508 removes the special restriction that prevented array and dictionary type expressions from being followed by trailing closures. Use it to understand a small syntax change that improves consistency in generic and closure-heavy declarations.
- [Notepad.exe — A Notepad for Developers](https://l.fatbobman.com/sb-notepad) — Article
  **NeKI brief:** Presents Notepad.exe as a Mac code editor that runs Swift, Python, JavaScript, and Go files, with an on-device agent and Linux testing. Follow it when assessing lightweight cross-language development environments.

## [Issue 124](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-124)

- Published: `2026-02-23T12:03:12.462Z`

**Topics:** AI Development · App Distribution & Store Operations · Cross-Platform & Web · Observation & State Management · Swift · Testing

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #124 · The Spring Festival Gala, Robots, AI, and LLMs

**Selected links:**
- [release announcement](https://forums.swift.org/t/grdb-v7-10-0-android-linux-windows-and-sqlcipher-swiftpm/84754) — Article · Topics: Cross-Platform & Web · Product Design · Swift
  **NeKI brief:** GRDB 7.10's release discussion covers Android, Linux, Windows, and SQLCipher packaging, including current SwiftPM trait limitations. Use it when planning cross-platform SQLite support and checking which dependencies Xcode still downloads unnecessarily.

## [Issue 123](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-123)

- Published: `2026-02-16T02:00:16.941Z`

**Topics:** App Intents & System Surfaces · Concurrency · Developer Tools · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Wishing Everyone a Happy Year of the Horse! · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Covers modern iOS project setup, post-Git code hosting, Swift copy-on-write behavior, and Spotlight indexing. Use it to revisit repository architecture and value semantics while considering how searchable metadata becomes part of an app's user experience.

## [Issue 122](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-122)

- Published: `2026-02-09T12:02:48.843Z`

**Topics:** Architecture · macOS & AppKit · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** Xcode Enters the Agent Era · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**NeKI brief:** Explores Xcode 26.3 agent capabilities, macOS screen-recording development, iOS on-demand resources, and pitfalls when creating Observation infrastructure. Follow it when evaluating agent-assisted workflows alongside packaging, capture, and state-update constraints.

**Selected links:**
- [Mark Szymczyk](https://mastodon.world/@swiftdevjournal) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Mark shows how to use instrument to profile your app, spot views with high update frequency and investigate the roots of unnecessary re-renders.

## [Issue 121](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-121)

- Published: `2026-02-02T12:03:11.621Z`

**Topics:** Concurrency · Cross-Platform & Web · Developer Career & Practice · macOS & AppKit · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #121 · Shifting Light, Unchanging Haystacks

**Selected links:**
- [Swift Concurrency](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) — Source repository · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Provides focused agent guidance for Swift concurrency work. Use it to give coding agents project-relevant rules around isolation, Sendable boundaries, and async tests before they propose or edit concurrent Swift code.
- [Core Data](https://github.com/AvdLee/Core-Data-Agent-Skill) — Source repository · Topics: Core Data · Persistence & Synchronisation · Swift
  **NeKI brief:** Provides focused agent guidance for Core Data tasks. Use it to constrain an agent around contexts, threading, migrations, and persistence boundaries before it modifies an existing Core Data stack.
- [Need to debug HTTPS on your iPhone?](https://l.fatbobman.com/sb-proxyman) — Article · Topics: Developer Tools
  **NeKI brief:** Presents Proxyman as a native cross-platform HTTP debugging proxy for capturing, inspecting, and mocking HTTP and HTTPS traffic. Follow it when comparing request-inspection workflows across Apple and other development environments.

## [Issue 120](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-120)

- Published: `2026-01-26T12:03:41.562Z`

**Topics:** Architecture · Composable Architecture · Objective-C & Cocoa · Swift · SwiftUI · Testing

**Sections:** Skip Goes Open Source: A High-Stakes Bet from “Selling Tools” to “Selling Trust” · 📢 Sponsor Fatbobman’s Swift Weekly · Original

**Selected links:**
- [meta-swift-examples](https://github.com/swift-embedded-linux/meta-swift-examples) — Source repository · Topics: Developer Tools · Product Design · Swift
  **NeKI brief:** meta-swift-examples provides a Dockerized Yocto environment and scripts for building Swift on embedded Linux. Use it to explore cross-compilation reproducibly, while budgeting for long full-image builds and Yocto-specific expertise.
- [meta-swift](https://github.com/jeremy-prater/meta-swift) — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **NeKI brief:** meta-swift is the Yocto layer that packages Swift toolchains for embedded Linux builds. Use it when an appliance or device target needs Swift 6.1-era support within an existing Yocto distribution.
- [making its core engine, skipstone, completely free and open source](https://skip.dev/blog/skip-is-free) — Article
  **NeKI brief:** Announces Skip as free and open source, enabling shared Swift and SwiftUI code to target additional platforms through translation. Useful for evaluating cross-platform reach, with platform-specific behavior still requiring verification.

## [Issue 119](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-119)

- Published: `2026-01-19T12:01:40.101Z`

**Topics:** Apple Platform Ecosystem · Developer Career & Practice · Graphics, Media & Games · Performance · Swift · SwiftUI

**Sections:** Building AI Moats: Anthropic’s Crackdown and the Apple-Google Alliance · This Week’s Sponsor · Recent Recommendations

**Selected links:**
- [Access-level modifiers on import declarations](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0409-access-level-on-imports.md) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SE-0409 adds access-level modifiers to imports so public APIs do not accidentally leak implementation dependencies. Use it when library modules need tighter dependency boundaries and clearer source-level visibility intent.

## [Issue 118](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-118)

- Published: `2026-01-12T12:03:07.042Z`

**Topics:** Developer Tools · macOS & AppKit · Objective-C & Cocoa · Persistence & Synchronisation · Security & Privacy · Swift

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #118 · An AT Life Isn’t Necessarily Better Than an MT One

**Selected links:**
- [type-driven design](https://swiftology.io/collections/type-driven-design) — Article · Topics: Functional Programming · Swift
  **NeKI brief:** Uses type-driven design to encode domain invariants in Swift, offering patterns for making invalid states harder to represent while weighing stronger modeling against API complexity and migration cost.

## [Issue 117](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-117)

- Published: `2026-01-05T12:00:41.394Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Concurrency · Developer Career & Practice · Swift · SwiftUI

**Sections:** 2026: When AI Fades into the Workflow, Are You Ready? · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**NeKI brief:** Surveys 2026 AI workflow changes with Claude Code usage, indie marketing, StoreKit, Skip's roadmap, and a Swift concurrency manual. It is useful for separating durable engineering practices from rapidly changing tools, business experiments, and platform-specific automation.

## [Issue 116](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-116)

- Published: `2025-12-22T12:00:58.366Z`

**Topics:** Concurrency · Developer Community & Business · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** Swift, SwiftUI & SwiftData: A Mature 2025 · 📢 Sponsor Fatbobman’s Swift Weekly · Event

**Selected links:**
- [Sensei](https://cindori.com/sensei) — Article
  **NeKI brief:** Sensei provides a customizable macOS material-blur view that goes beyond NSVisualEffectView's public configuration surface. Use it when a desktop UI needs controlled materials, while isolating the visual dependency from core application logic.
- [technical article](https://oskargroth.com/blog/reverse-engineering-nsvisualeffectview) — Article
  **NeKI brief:** Reverse-engineers `NSVisualEffectView` behavior to expose how macOS visual effects are composed. Use it to understand implementation boundaries before relying on undocumented appearance details in a production AppKit interface.
- [Fatbobman reader-exclusive 10% off link](https://l.fatbobman.com/iosconfsg2026) — Article
  **NeKI brief:** Provides the public schedule and discount entry point for iOS Conf SG 2026. This is an event lead rather than technical reading, so it is useful only for identifying conference programming, not as an implementation reference.

## [Issue 115](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-115)

- Published: `2025-12-15T12:01:14.054Z`

**Topics:** AI Development · Apple Platform Ecosystem · Concurrency · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** A Sunday Incident · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [swift-openapi-generator](https://github.com/apple/swift-openapi-generator) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** Generates type-safe Swift client and server interfaces from OpenAPI descriptions, separating schema-driven transport code from application logic. Use it when a REST contract should drive refactors and reduce manual endpoint decoding.

## [Issue 114](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-114)

- Published: `2025-12-08T12:00:58.751Z`

**Topics:** App Intents & System Surfaces · Developer Community & Business · Developer Tools · Foundation & Data Formats · Swift · SwiftUI

**Sections:** Unearthing “Silent Experts” · 📢 Sponsor Fatbobman’s Swift Weekly · Recent Recommendations

**Selected links:**
- [MarkdownView](https://github.com/LiYanan2004/MarkdownView) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** MarkdownView renders richer Markdown in SwiftUI, including mixed text and image layouts, selectable content, and interaction hooks. Use it when AttributedString's built-in Markdown support is too limited for a document-reading surface.
- [RichText](https://github.com/LiYanan2004/RichText) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** RichText supplies interactive, styled rich-text components for SwiftUI beyond ordinary Text rendering. Use it when links, mixed media, selection, or fine-grained text actions need an explicit view-layer solution.
- [Type-Driven Design with Swift](https://swiftology.io/collections/type-driven-design) — Article · Topics: Swift
  **NeKI brief:** Uses type-driven design to encode domain invariants in Swift, offering patterns for making invalid states harder to represent while weighing stronger modeling against API complexity and migration cost.

## [Issue 113](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-113)

- Published: `2025-12-01T12:03:23.979Z`

**Topics:** Cross-Platform & Web · macOS & AppKit · Personal Essays · Swift · SwiftUI · Xcode

**Sections:** When Android Phones “Force-Compat” with AirDrop · This Week’s Sponsor · Recent Recommendations

**NeKI brief:** Connects Android-to-iOS AirDrop interoperability with dual-platform development, Skip, Trendyol's macOS farm, SwiftUI Previews, Associated Domains debugging, and visual data-race explanations. Use it to compare cross-platform delivery with concrete Apple build and networking diagnostics.

**Selected links:**
- [Native macOS AI Client: GPT, Claude, Gemini & Local Models](https://l.fatbobman.com/boltai-week-en) — Article · Topics: AI Development
  **NeKI brief:** Describes BoltAI as a native Mac client that brings hosted and local language models into a desktop workflow. Follow it when comparing developer-oriented AI assistants and the trade-offs of keeping model interaction on-device.
- [Mac 原生 AI 客户端：聚合 GPT、Claude、Gemini 及本地最新模型](https://l.fatbobman.com/sb-boltai) — Article · Topics: AI Development
  **NeKI brief:** Presents BoltAI, a native Mac application for using ChatGPT, Claude, Gemini, and local models. Follow it when evaluating desktop AI tooling, model-provider support, and the boundary between local and hosted inference.
- [🚀 立即试用 BoltAI!](https://l.fatbobman.com/sb-boltai-zh) — Article · Topics: AI Development
  **NeKI brief:** Presents BoltAI, a native Mac application for using ChatGPT, Claude, Gemini, and local models. Follow it when evaluating desktop AI tooling, model-provider support, and the boundary between local and hosted inference.

## [Issue 112](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-112)

- Published: `2025-11-24T12:01:09.147Z`

**Topics:** AI Development · Concurrency · Foundation & Data Formats · Persistence & Synchronisation · Swift · SwiftData

**Sections:** When AI Makes “Seeing Is Believing” Impossible · This Week’s Sponsor · Recent Recommendations

**Selected links:**
- [Need to debug HTTPS on your iPhone?](https://l.fatbobman.com/sb-proxyman) — Article · Topics: Developer Tools
  **NeKI brief:** Presents Proxyman as a native cross-platform HTTP debugging proxy for capturing, inspecting, and mocking HTTP and HTTPS traffic. Follow it when comparing request-inspection workflows across Apple and other development environments.
- [imessage-kit](https://github.com/photon-hq/imessage-kit) — Source repository · Topics: Developer Tools
  **NeKI brief:** iMessageKit explores message-style interfaces on Apple platforms despite iMessage itself lacking a public automation API. Use it as a UI and data-model reference, not as evidence that third-party apps can access system conversations.

## [Issue 111](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-111)

- Published: `2025-11-17T12:02:46.781Z`

**Topics:** Concurrency · Liquid Glass · Objective-C & Cocoa · Swift · SwiftUI · Testing

**Sections:** Homebrew 5.0: Parallel Downloads, MCP Integration, and Intel’s Final Countdown · Recent Recommendations · Tools

**Selected links:**
- [demo projects](https://github.com/zhangqifan/Insights) — Source repository · Topics: App Distribution & Store Operations · Architecture · Liquid Glass
  **NeKI brief:** Insights contains demo projects for applying Liquid Glass design to a production health app. Use it to inspect concrete adaptations of translucent materials, hierarchy, and interaction rather than treating WWDC design guidance as abstract theory.
- [UniFFI](https://mozilla.github.io/uniffi-rs/latest) — Article · Topics: Developer Tools · Swift · Testing
  **NeKI brief:** UniFFI generates language bindings from Rust components, including Swift-facing APIs. Use it when sharing performant or security-sensitive core logic across platforms while keeping the generated Swift boundary explicit and testable.
- [Chris Eidhof](https://m.objc.io/@chris) — Article · Topics: Dependency Injection · Swift · SwiftUI
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Homebrew had released version 5.0](https://brew.sh/2025/11/12/homebrew-5.0.0) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Homebrew 5.0 documents the package manager's new parallel download behavior and release changes. Use it when diagnosing changed brew-upgrade behavior or evaluating how local developer-tool installations may become faster and more concurrent.
- [Zettelkasten](https://en.wikipedia.org/wiki/Zettelkasten) — Article · Topics: Concurrency · Swift
  **NeKI brief:** The Zettelkasten article explains a linked-note method for retaining and recombining ideas. Use it to design durable technical research notes and cross-references, while adapting the workflow to the project's actual review needs.

## [Issue 110](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0110)

- Published: `2025-11-10T12:03:38.111Z`

**Topics:** Concurrency · Cross-Platform & Web · Performance · Swift · SwiftUI · Xcode

**Sections:** Skip Fuse Now Free for Indie Devs! · Recent Recommendations · Tools

**NeKI brief:** Highlights Skip Fuse becoming free for indie developers and surveys Swift Android cross-compilation, SwiftData architecture refinement, Tuist migration, and Language Discovery personalization. Follow it when weighing shared-code economics against project-generation and persistence complexity.

**Selected links:**
- [Mark Szymczyk](https://mastodon.world/@swiftdevjournal) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Mark shows how to use instrument to profile your app, spot views with high update frequency and investigate the roots of unnecessary re-renders.

## [Issue 109](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0109)

- Published: `2025-11-03T12:02:55.598Z`

**Topics:** AI Development · Cross-Platform & Web · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #109 · Dangerous but Fortunate — Twice!

**Selected links:**
- [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) — Article · Topics: Apple Platform Ecosystem · Cross-Platform & Web · Swift
  **NeKI brief:** The Dev Containers extension adds reproducible container-backed development environments to Visual Studio Code. Use it when comparing local toolchain isolation and onboarding workflows, while separating container setup from Swift package or Xcode build behavior.
- [The Swift Android Setup I Always Wanted](https://dev.to/swiftstream/the-swift-android-setup-i-always-wanted-285d) — Article · Topics: Cross-Platform & Web · Swift
  **NeKI brief:** Describes a Swift-on-Android setup combining Swift Stream IDE, swift-android-sdk, and JNIKit to build native libraries. Use it when evaluating Android targets that retain Swift source but require NDK and Java interop boundaries.

## [Issue 108](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0108)

- Published: `2025-10-27T12:02:17.397Z`

**Topics:** Combine & Reactive Programming · Concurrency · Cross-Platform & Web · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Swift Officially Releases Android SDK · Recent Recommendations · Tools

**Selected links:**
- [porting to the Android platform](https://github.com/OpenSwiftUIProject/OpenSwiftUI/issues?q=is%3Aissue+label%3A%22platform%3A+Android%22) — Source repository · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** This OpenSwiftUI issue view tracks Android-platform work and compatibility questions in an open-source SwiftUI reimplementation. Follow it to assess cross-platform progress and limitations, not as evidence about Apple's private SwiftUI implementation.
- [AsyncBroadcastSequence](https://forums.swift.org/t/swift-async-algorithms-proposal-broadcast-previously-shared/61210) — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** Proposes AsyncBroadcastSequence for sharing async values among consumers with cached history, backpressure, and lifecycle policy. Follow it when one producer must fan out events without reimplementing a Combine-style relay.
- [AsyncCombine](https://github.com/will-lumley/AsyncCombine) — Source repository · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** AsyncCombine bridges familiar Combine-style concepts into Swift concurrency, including relay-like state sharing. Use it to compare an interim async stream abstraction with the proposed AsyncBroadcastSequence and choose explicit buffering semantics.

## [Issue 107](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0107)

- Published: `2025-10-20T12:02:20.057Z`

**Topics:** Combine & Reactive Programming · Concurrency · Developer Community & Business · Swift · SwiftUI · Testing

**Sections:** A Trip to the Apple Store for Repairs · Recent Recommendations · Tools

**Selected links:**
- [Hot Reloading SwiftUI Apps](https://l.fatbobman.com/w0107-01) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Demonstrates hot reloading of a running SwiftUI app without relying on Xcode previews. Follow it when shortening UI iteration cycles and evaluating the build, injection, and runtime trade-offs of live code replacement.
- [swift-subprocess](https://github.com/swiftlang/swift-subprocess) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** swift-subprocess modernizes launching and interacting with child processes through Swift concurrency. Use it for scripts and tools that need structured stdin, stdout, cancellation, and exit-status handling beyond Foundation's older Process API.

## [Issue 106](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0106)

- Published: `2025-10-13T12:03:32.126Z`

**Topics:** AI Development · Foundation & Data Formats · Objective-C & Cocoa · Performance · Swift · SwiftUI

**Sections:** Qualcomm Acquires Arduino: The Wheel of History Turns · Recent Recommendations · Tools

**Selected links:**
- [How to Integrate OpenSwiftUI into Your Project](https://l.fatbobman.com/w0106-02) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Documents integration steps for OpenSwiftUI, an open-source implementation of Apple’s SwiftUI concepts. Follow it when exploring compatibility boundaries and understanding which framework assumptions a non-Apple implementation must reproduce.
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.
- [Performing Search with SwiftData in a SwiftUI app](https://l.fatbobman.com/w0106-04) — Article · Topics: Objective-C & Cocoa · Swift · SwiftData
  **NeKI brief:** Demonstrates combining SwiftData queries with SwiftUI’s searchable modifier to implement app search. Follow it when connecting query predicates, search state, and result presentation without duplicating a second in-memory data source.
- [SwiftUI Toggle with Dynamic Image Overlay](https://l.fatbobman.com/w0106-05) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows how to attach a persistent image overlay to a SwiftUI Toggle and update it with interaction state. Follow it when designing expressive controls while preserving a clear relationship between visual feedback and the underlying Boolean value.
- [Foundation Models Playgrounds](https://l.fatbobman.com/w0106-08) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** Collects playground examples for Apple’s Foundation Models framework. Follow it when quickly exploring model APIs and isolating sample behavior before integrating the framework into a production feature.
- [Introducing Swift Profile Recorder: Identifying Performance Bottlenecks in Production](https://www.swift.org/blog/swift-profile-recorder) — Article · Topics: Cross-Platform & Web · Performance · Swift
  **NeKI brief:** Introduces Swift Profile Recorder for capturing runtime profiling data from Swift applications. Useful for collecting reproducible performance evidence in environments where full Instruments sessions are impractical.
- [iOS 26: Foundation Model Framework - Code-Along Q&A](https://l.fatbobman.com/w0106-03) — Article · Topics: Foundation & Data Formats
  **NeKI brief:** Presents a code-along introduction to the iOS 26 Foundation Models framework. Follow it when mapping model APIs to a concrete app workflow and identifying which platform assumptions need testing on supported devices and SDKs.
- [Swift Profile Recorder: A Performance Profiler Requiring No System Privileges](https://l.fatbobman.com/w0106-06) — Article · Topics: Performance · Swift
  **NeKI brief:** Provides Apple’s Swift Profile Recorder package for recording profiling data from Swift programs. Follow it when instrumenting performance investigations and comparing programmatic trace capture with interactive Instruments sessions.
- [RichText: A SwiftUI Component for Free Text and View Mixing](https://l.fatbobman.com/w0106-07) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Provides a supplementary SwiftUI TextView with richer text selection and declarative native-view embedding. Follow it when standard Text does not meet selection or UIKit-interoperability needs and those trade-offs are acceptable.
- [Do Job Silently](https://l.fatbobman.com/w0106-01) — Article · Topics: App Services & Extensions
  **NeKI brief:** Examines how background computation and data processing affect modern mobile applications. Follow it when reasoning about silent jobs, scheduling, and the user-visible consequences of moving work away from interactive execution.

## [Issue 105](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0105)

- Published: `2025-10-06T12:03:37.161Z`

**Topics:** AI Development · Concurrency · Foundation & Data Formats · Performance · Swift · Testing

**Sections:** Sora 2: A Great Model, but Not Necessarily a Great Business · Recent Recommendations · Tools

**Selected links:**
- [Foundation Models Profiling with Xcode Instruments](https://l.fatbobman.com/w0105-05) — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **NeKI brief:** Shows how to profile and optimize Foundation Models performance with Xcode Instruments. Follow it when measuring model latency, resource use, and bottlenecks instead of tuning an on-device AI feature from subjective responsiveness alone.
- [TranscriptDebugMenu](https://github.com/artemnovichkov/TranscriptDebugMenu) — Source repository · Topics: AI Development · Foundation & Data Formats · Performance
  **NeKI brief:** TranscriptDebugMenu is a debug surface for inspecting Foundation Models conversations and related app state. Use it alongside Xcode Instruments when testing session prewarming, tool calls, and model-output performance in development builds.
- [The File Importer in SwiftUI](https://l.fatbobman.com/w0105-04) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Demonstrates SwiftUI’s file importer flow for selecting files from the system document browser. Follow it when wiring URL-based input, security-scoped access, and user-facing failure handling around imported content.
- [Testing Private Members in Swift with @_private](https://l.fatbobman.com/w0105-06) — Article · Topics: Swift · Testing
  **NeKI brief:** Explains using Swift’s @_private(sourceFile:) facility to test otherwise private members. Follow it when weighing test visibility against encapsulation and keeping source-file coupling explicit in a Swift test strategy.
- [Swift Configuration - Unified Configuration Management](https://l.fatbobman.com/w0105-07) — Article · Topics: Developer Career & Practice · Swift
  **NeKI brief:** Provides Apple’s Swift Configuration package for reading application configuration. Follow it when separating configuration sources from code and reviewing typed, cross-platform configuration loading in Swift projects.
- [Adopting Liquid Glass: Experiences and Pitfalls](https://l.fatbobman.com/w0105-03) — Article · Topics: Liquid Glass
  **NeKI brief:** Reflects on adopting Liquid Glass and the practical pitfalls encountered while updating for iOS 26.1 and iPadOS 26.1. Follow it when validating design-system changes against real layouts and interaction behavior.
- [AsyncItemProvider - Timing-Safe Async Loading](https://l.fatbobman.com/w0105-08) — Article · Topics: Concurrency
  **NeKI brief:** Provides a Swift Concurrency interface for NSItemProvider. Follow it when bridging callback-based item loading into async workflows while keeping cancellation, type conversion, and provider failure behavior visible.

## [Issue 104](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0104)

- Published: `2025-09-29T12:00:38.726Z`

**Topics:** AI Development · App Distribution & Store Operations · macOS & AppKit · Swift · SwiftUI · Testing

**Sections:** Apple is Preparing for System-Level MCP Support · Recent Recommendations · Tools

**Selected links:**
- [ProjectNavigator - SwiftUI File Navigation Component](https://l.fatbobman.com/w0104-08) — Article · Topics: Architecture · Swift · SwiftUI
  **NeKI brief:** Provides a SwiftUI project-navigation view for macOS and iOS. Follow it when evaluating reusable navigation components and the trade-offs of introducing a custom hierarchy browser instead of relying solely on platform containers.
- [9TO5Mac’s report](https://9to5mac.com/2025/09/22/macos-tahoe-26-1-beta-1-mcp-integration) — Article · Topics: AI Development · macOS & AppKit
  **NeKI brief:** Reports beta evidence of MCP-related integration in macOS Tahoe. Use it only as an early signal for system-level agent support, then validate actual APIs, availability, and permissions against Apple's released documentation.
- [Implementing Drag and Drop with the SwiftUI Modifiers](https://l.fatbobman.com/w0104-02) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Demonstrates implementing drag and drop with SwiftUI modifiers. Follow it when wiring transferable data, drop destinations, and interaction feedback while keeping the feature’s state transitions explicit.
- [Integrating Firebase into Tuist Project](https://l.fatbobman.com/w0104-03) — Article · Topics: Developer Career & Practice · Xcode
  **NeKI brief:** Describes integrating Firebase into a Tuist-managed iOS project. Follow it when reviewing package and project-generation boundaries, especially for services such as Crashlytics that require consistent build-phase configuration.
- [Adopting the New Window Controls in iPadOS 26](https://l.fatbobman.com/w0104-01) — Article · Topics: macOS & AppKit
  **NeKI brief:** Shows how iPadOS 26 window controls and a macOS-like menu bar change the windowing experience. Follow it when adapting multiwindow layouts and deciding which controls belong to the system chrome versus the app interface.
- [How I QA iOS Apps](https://l.fatbobman.com/w0104-05) — Article · Topics: Testing
  **NeKI brief:** Describes a practical QA process for iOS applications. Follow it when shaping manual and exploratory test coverage, release checklists, and the boundary between repeatable verification and ad hoc device testing.
- [chaos monkey](https://en.wikipedia.org/wiki/Chaos_engineering) — Article · Topics: Testing
  **NeKI brief:** Introduces the resilience-testing discipline of deliberately injecting disruptive conditions. Use it to turn informal iOS stress checks—rotation, backgrounding, rapid input, and network loss—into repeatable failure scenarios with observable recovery criteria.
- [App Store Optimization: Real-world Best Practices](https://l.fatbobman.com/w0104-06) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Collects App Store Optimization practices for improving an app’s visibility and acquisition. Follow it when connecting store metadata, screenshots, and positioning to release planning without confusing marketing signals with product quality.
- [Benjamin Button Reviews macOS](https://l.fatbobman.com/w0104-04) — Article · Topics: Liquid Glass · Testing
  **NeKI brief:** Reviews macOS through the Benjamin Button utility’s perspective and feature set. Follow it as a product-oriented macOS observation, not as a technical implementation guide or platform reference.
- [sample project](https://github.com/JuniperPhoton/CornerMarginSample) — Source repository · Topics: Developer Tools
  **NeKI brief:** CornerMarginSample demonstrates layout behavior around corner and margin changes. Use it as a visual test fixture when comparing SwiftUI layout effects across OS versions instead of inferring geometry from screenshots alone.
- [GitHub Markdown Shortcuts](https://l.fatbobman.com/w0104-07) — Article · Topics: Developer Tools
  **NeKI brief:** Shows Markdown shortcuts that streamline GitHub pull-request writing. Follow it when reducing review friction through consistent formatting, reusable structure, and clearer communication of implementation changes.

## [Issue 103](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0103)

- Published: `2025-09-22T12:03:29.428Z`

**Topics:** Concurrency · Graphics, Media & Games · Liquid Glass · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Swift 6.2 Is Here · Recent Recommendations · Tools

**Selected links:**
- [Feature Flags in Swift](https://l.fatbobman.com/w0103-03) — Article · Topics: Combine & Reactive Programming · Swift · Testing
  **NeKI brief:** Shows how Swift feature flags can vary behavior across Debug, TestFlight, and App Store configurations. Follow it when designing compile-time or runtime switches that keep release behavior explicit and testable.
- [edge-agent: A Swift Runtime Platform for Edge Computing](https://l.fatbobman.com/w0103-07) — Article · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** Provides infrastructure for deploying robotics and edge-AI workloads with Swift-oriented tooling. Follow it when evaluating Swift beyond conventional app targets and considering deployment, device, and operational constraints for edge systems.
- [The Northern Stars of Liquid Glass](https://l.fatbobman.com/w0103-04) — Article · Topics: Liquid Glass · Objective-C & Cocoa
  **NeKI brief:** Summarizes Liquid Glass guidance around hierarchy, harmony, and consistency from Apple’s Human Interface Guidelines. Follow it when evaluating whether a visual treatment supports structure and usability rather than merely adding translucency.
- [iOS 17+ SwiftUI TextField 内存泄漏分析](https://l.fatbobman.com/w0103-01) — Article · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** Investigates an iOS 17+ SwiftUI TextField memory leak involving AFUITargetDetectionController and documents practical workarounds. Follow it when profiling text-entry screens and separating framework behavior from application retention bugs.
- [new features](https://www.swift.org/blog/swift-6.2-released) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Swift 6.2 is here with improvements that make coding smoother and faster. It delivers improved performance, faster build times, enhanced tools, and early WebAssembly support, making Swift easier and more reliable for developers.
- [SwiftUI TextField Memory Leak on iOS 17+ - Analysis](https://l.fatbobman.com/w0103-10) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Investigates an iOS 17+ SwiftUI TextField memory leak involving AFUITargetDetectionController and documents practical workarounds. Follow it when profiling text-entry screens and separating framework behavior from application retention bugs.
- [Zettelkasten for Programmers: Processing Swift Actor Usage Advice in Depth](https://l.fatbobman.com/w0103-02) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Uses a Zettelkasten-style reading of Swift actor guidance to extract concurrency lessons and caveats. Follow it when comparing actor recommendations critically and turning broad advice into explicit isolation decisions for a codebase.
- [iOS Application Rendering: A Deep Dive](https://l.fatbobman.com/w0103-06) — Article · Topics: Graphics, Media & Games · Maps & Location
  **NeKI brief:** Documents a personal investigation into how iOS renders application content. Follow it when studying rendering stages, compositing assumptions, and the boundary between observable UIKit behavior and implementation details that may change.

## [Issue 102](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0102)

- Published: `2025-09-15T12:03:30.479Z`

**Topics:** Cross-Platform & Web · Developer Tools · Liquid Glass · macOS & AppKit · Swift · SwiftUI

**Sections:** Have You Completed Your Liquid Glass Adaptation? · Recent Recommendations · Tools

**Selected links:**
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.
- [OpenAttributeGraph](https://github.com/OpenSwiftUIProject/OpenAttributeGraph) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenAttributeGraph documents an open implementation of SwiftUI-style dependency tracking and attribute propagation. Use it to investigate why state changes invalidate views, while treating it as a learning model rather than Apple's private framework source.
- [JNIKit](https://github.com/swifdroid/jni-kit) — Source repository · Topics: Cross-Platform & Web · Developer Tools · Swift
  **NeKI brief:** JNIKit provides Swift-friendly bindings for Android JNI interaction. Use it when a Swift Android library must call Java or Kotlin APIs, keeping conversion and reference-lifetime rules isolated from application code.
- [Swift-Build GitHub Action](https://l.fatbobman.com/w0102-07) — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Provides a GitHub Action for building and testing Swift packages across platforms. Follow it when setting up matrix-based package validation and comparing CI workflows for Linux, macOS, and other supported targets.
- [detailed introduction](https://brightdigit.com/tutorials/swift-build) — Tutorial · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Explains using the swift-build GitHub Action to run Swift Package Manager builds and tests on macOS and Linux. Use it as a compact cross-platform CI starting point before adding caching, matrices, or release artifacts.
- [Should you opt-in to Swift 6.2's Main Actor isolation?](https://l.fatbobman.com/w0102-02) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains Swift 6.2’s main-actor isolation changes and the compiler option that makes default isolation more explicit. Follow it when planning concurrency migrations and measuring how UI isolation affects existing nonisolated code.
- [Understanding SwiftUI's TimelineView: A Deep Dive](https://l.fatbobman.com/w0102-09) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explores SwiftUI TimelineView and TimelineSchedule internals for time-driven view updates. Follow it when reasoning about scheduled refresh behavior and choosing an explicit timeline strategy instead of an uncontrolled timer.
- [The Swift Android Setup I Always Wanted](https://l.fatbobman.com/w0102-05) — Article · Topics: Cross-Platform & Web · Swift
  **NeKI brief:** Describes a Swift 6 Android setup using the Android NDK and JNIKit to bridge Swift code into Android. Follow it when evaluating cross-platform Swift experiments and the build and interop costs behind them.
- [AppKitUI](https://l.fatbobman.com/w0102-08) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Provides an AppKit UI toolkit that simplifies creating and managing NSView content with Swift. Follow it when evaluating reusable macOS UI abstractions that complement SwiftUI without hiding AppKit ownership and lifecycle details.
- [We Need to Talk About Observation](https://l.fatbobman.com/w0102-01) — Article · Topics: Combine & Reactive Programming · Observation & State Management
  **NeKI brief:** Challenges common assumptions about Swift Observation and its runtime behavior. Follow it when auditing observable state propagation, invalidation boundaries, and the differences between conceptual model ownership and what a framework actually tracks.
- [Date Range picker in SwiftUI](https://l.fatbobman.com/w0102-03) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a SwiftUI date-range picker for selecting constrained periods when the standard control does not match the product requirement. Follow it when designing calendar selection state, validation, and custom interaction affordances.
- [深入理解 SwiftUI 的 TimelineView](https://l.fatbobman.com/w0102-04) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explores SwiftUI TimelineView and its TimelineSchedule mechanisms for time-driven view updates. Follow it when implementing clocks, periodic refreshes, or scheduled visual changes without manually wiring an unrestricted timer.

## [Issue 101](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0101)

- Published: `2025-09-08T12:03:42.721Z`

**Topics:** Concurrency · Cross-Platform & Web · Developer Tools · macOS & AppKit · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #101 · From Open Platform to Controlled Ecosystem: Google Announces Android Developer…

**Selected links:**
- [OpenAttributeGraph](https://github.com/OpenSwiftUIProject/OpenAttributeGraph) — Source repository · Topics: Dependency Injection · Swift · SwiftUI
  **NeKI brief:** OpenAttributeGraph documents an open implementation of SwiftUI-style dependency tracking and attribute propagation. Use it to investigate why state changes invalidate views, while treating it as a learning model rather than Apple's private framework source.
- [Subprocess](https://l.fatbobman.com/w0101-07) — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **NeKI brief:** Provides Swift Subprocess as a cross-platform package for spawning processes from Swift. Follow it when replacing platform-specific process-launch code and reviewing argument handling, output capture, and portability requirements.
- [Automating Swift Binary Releases Using GitHub Actions](https://l.fatbobman.com/w0101-04) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** Shows how GitHub Actions can build and publish Swift command-line tools automatically when a new tag is pushed. Follow it when designing a release pipeline with reproducible triggers, artifact generation, and package distribution steps.
- [SwiftUI is Stifling your App’s Maintainability and Testability](https://l.fatbobman.com/w0101-02) — Article · Topics: Code Quality · Swift · SwiftUI
  **NeKI brief:** Argues for separating SwiftUI view responsibilities from oversized view models and connects that choice to maintainability and testability. Follow it when revisiting feature boundaries, dependency flow, and preview-friendly state ownership.
- [Need to debug HTTPS on your iPhone?](https://l.fatbobman.com/sb-proxyman) — Article · Topics: Developer Tools
  **NeKI brief:** Presents Proxyman as a native cross-platform HTTP debugging proxy for capturing, inspecting, and mocking HTTP and HTTPS traffic. Follow it when comparing request-inspection workflows across Apple and other development environments.
- [When should you use an actor?](https://l.fatbobman.com/w0101-01) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains when Swift actors are appropriate for protecting shared mutable state and when they add unnecessary isolation. Follow it to distinguish data-race safety from broader architectural questions about ownership, synchronization, and performance.
- [How Large is That File?](https://l.fatbobman.com/w0101-03) — Article
  **NeKI brief:** Investigates how macOS file sizes can diverge because extended attributes are counted differently across tools and system versions. Follow it when diagnosing filesystem-size discrepancies involving metadata, APFS, and Finder-style reporting.
- [Swift Default Value in String Interpolations](https://l.fatbobman.com/w0101-05) — Article · Topics: Swift
  **NeKI brief:** Explains Swift 6.2’s support for default values inside string interpolation when interpolated optionals are nil. Follow it when simplifying user-facing formatting while keeping fallback behavior explicit and localized.

## [Issue 100](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-0100)

- Published: `2025-09-01T12:03:36.183Z`

**Topics:** Concurrency · Core Data · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** For This Journey, and for My Future Self · Recent Recommendations · Tools

**Selected links:**
- [CoreDataEvolution](https://github.com/fatbobman/CoreDataEvolution) — Source repository · Topics: Concurrency · Core Data · Persistence & Synchronisation
  **NeKI brief:** CoreDataEvolution experiments with bringing ModelActor-like concurrency structure to Core Data. Use it when modernizing a Core Data stack while retaining its model and store, especially to centralize context ownership and serialized mutations.
- [similar implementation](https://l.fatbobman.com/w0100-09) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Provides an open-source observation implementation inspired by SwiftUI’s model, useful for studying how observable state can be reconstructed outside Apple’s framework. Follow it for experimental architecture comparison, not API compatibility guarantees.
- [@ViewBuilder Usage Explained with Code Examples](https://l.fatbobman.com/w0100-03) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains how the SwiftUI @ViewBuilder result builder creates compact declarative view code and improves readability. Follow it when reviewing builder constraints or deciding how to structure conditional and composed view content.
- [Forcing a View Reload in SwiftUI](https://l.fatbobman.com/w0100-06) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI’s id modifier can force a view subtree to rebuild when state-driven identity changes. Follow it when diagnosing stale local state, while treating forced reloads as a targeted workaround rather than default architecture.
- [Discussion on SwiftData’s ModelActor](https://l.fatbobman.com/w0100-04) — Article · Topics: Concurrency · Swift · SwiftData
  **NeKI brief:** Examines why SwiftData’s ModelActor can feel surprising and where its isolation model complicates persistence design. Follow it when reviewing actor boundaries, model-container ownership, and concurrency assumptions in SwiftData code.
- [SBSObservation: A Swift Observation Framework Compatible with iOS 12](https://l.fatbobman.com/w0100-08) — Article · Topics: Observation & State Management · Performance · Swift
  **NeKI brief:** Provides a small Swift-macro observation framework for UIKit applications that manages observation lifetimes automatically. Follow it when comparing macro-based observation with manual notification cleanup in projects supporting older iOS versions.
- [Creating Amazing Loading Animations with SF Symbols](https://l.fatbobman.com/w0100-05) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Demonstrates loading animations built with SF Symbols rather than custom image assets. Follow it when designing lightweight progress feedback and evaluating symbol animation choices for clarity, performance, and platform consistency.
- [Adapting Toolbar Elements to the Liquid Glass Design System](https://l.fatbobman.com/w0100-07) — Article · Topics: Liquid Glass · Objective-C & Cocoa
  **NeKI brief:** Shows how to adapt toolbar elements to the Liquid Glass design system in iOS 26. Follow it when reviewing toolbar hierarchy, material treatment, and compatibility decisions for updated Apple-platform navigation chrome.
- [Building a Design System at Genius Scan](https://l.fatbobman.com/w0100-02) — Article
  **NeKI brief:** Shows how Genius Scan approached a design system through reusable components configured with the SwiftUI environment. Follow it when structuring shared UI primitives that need consistent defaults without sacrificing feature-level customization.

## [Issue 99](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-099)

- Published: `2025-08-25T12:03:32.117Z`

**Topics:** Apple Platform Ecosystem · Combine & Reactive Programming · Developer Tools · Graphics, Media & Games · Swift · SwiftUI

**Sections:** The Future is Coming: Humanoid Robot Games · Recent Recommendations · Books

**Selected links:**
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.

## [Issue 98](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-098)

- Published: `2025-08-18T12:03:30.201Z`

**Topics:** AI Development · Foundation & Data Formats · Navigation & Deep Linking · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #98 · I Almost Lost Patton (My Dog)

**Selected links:**
- [swift-argument-parser](https://github.com/apple/swift-argument-parser) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** swift-argument-parser declares command-line options, arguments, subcommands, validation, and help in typed Swift definitions. Use it when a developer tool needs discoverable CLI behavior without manually parsing argv or maintaining usage text separately.
- [STTextView](https://github.com/krzyzanowskim/STTextView) — Source repository · Topics: Developer Tools · Objective-C & Cocoa
  **NeKI brief:** STTextView is a TextKit 2-based text editor that exposes the practical gaps encountered in Apple's newer text system. Use it when building editor-like macOS UI and needing a tested reference for selection, layout, and editing behavior.

## [Issue 97](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-097)

- Published: `2025-08-11T12:04:06.619Z`

**Topics:** AI Development · Apple Platform Ecosystem · Concurrency · Foundation & Data Formats · macOS & AppKit · Swift

**Sections:** Apple Permanently Closes Its First Store in China · Original · Recent Recommendations

**Selected links:**
- [xcode-build-server](https://github.com/SolaWing/xcode-build-server) — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Xcode
  **NeKI brief:** xcode-build-server supplies build-server-protocol data for Xcode projects so editors can understand Swift builds. Use it when integrating non-Xcode tooling such as Zed with an existing workspace and its compiler settings.
- [xcede](https://codeberg.org/luxmentis/xcede) — Article · Topics: Apple Platform Ecosystem · Product Design · Swift
  **NeKI brief:** xcede is an editor-oriented companion for Swift development outside Xcode. Use it to explore how alternative editors can connect project metadata, language services, and build-server support rather than replacing Xcode blindly.
- [Valkey](https://github.com/valkey-io/valkey) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** Valkey is a BSD-licensed, Redis-compatible high-performance key-value store forked from Redis 7.2.4. Use it when server-side caching or queues need Redis protocol compatibility without the later Redis licensing model.
- [valkey-swift](https://github.com/valkey-io/valkey-swift) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** valkey-swift is the official Swift-concurrency client for Valkey. Use it when a server-side Swift service needs asynchronous commands against a Redis-compatible store with library-managed connection and protocol handling.

## [Issue 96](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-096)

- Published: `2025-08-04T12:03:39.737Z`

**Topics:** Concurrency · macOS & AppKit · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** Xcode 26 beta 4: If We're Going Down, We're Going Down Together · Original · Recent Recommendations

**Selected links:**
- [sample app](https://github.com/trozware/swiftui-mac-2025) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This sample app collects macOS SwiftUI 2025 features and implementation notes, including new icon formats and native controls. Use it as a runnable compatibility reference when adopting current macOS-specific SwiftUI APIs.
- [memory monitoring tool](https://github.com/egzonpllana/MemoryProfiler) — Source repository · Topics: Developer Tools · Performance
  **NeKI brief:** MemoryProfiler helps surface abnormal memory growth during iOS navigation and interaction. Use it to reproduce a suspected leak or retained graph before escalating to Instruments, rather than relying only on one-time memory snapshots.

## [Issue 95](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-095)

- Published: `2025-07-28T12:02:57.187Z`

**Topics:** Concurrency · Graphics, Media & Games · Persistence & Synchronisation · Swift · SwiftUI · Xcode

**Sections:** Blender is Developing an iPad Version · Original · Recent Recommendations

**Selected links:**
- [current code](https://projects.blender.org/blender/blender.git) — Tutorial · Topics: Developer Tools · Graphics, Media & Games · Xcode
  **NeKI brief:** Blender is a large open-source 3D creation suite with a mature cross-platform codebase. Use the repository as a comparison point for graphics tooling and architecture, not as a Swift or Apple UI dependency.
- [Uncertain](https://github.com/mattt/Uncertain) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Uncertain models values with explicit uncertainty rather than pretending sensor, location, or network-derived inputs are exact. Use it when an API must carry confidence or variance through decisions instead of collapsing ambiguous data prematurely.
- [native version](https://projects.blender.org/blender/blender/issues/142346) — Article · Topics: Foundation & Data Formats
  **NeKI brief:** Provides contextual background on native version, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 94](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-094)

- Published: `2025-07-21T12:02:54.857Z`

**Topics:** Concurrency · macOS & AppKit · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #94 · F1: A Great Movie, An Even Greater Business

**Selected links:**
- [Writing a macOS Finder "action" Extension with Swift 6 Concurrency](https://cmsj.net/2025/05/23/finder-action-swift6.html) — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **NeKI brief:** Shows a macOS Finder action extension that bridges synchronous system callbacks into Swift 6 concurrency. Use it when adapting callback-based extension points while preserving correct actor isolation and completion timing.
- [Chris Jones](https://cmsj.net/author/chris-jones.html) — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **NeKI brief:** Provides contextual background on Chris Jones, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 93](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-093)

- Published: `2025-07-14T12:00:31.261Z`

**Topics:** AI Development · CI/CD & Automation · Liquid Glass · Macros & Metaprogramming · Swift · SwiftUI

**Sections:** A Dimmer Liquid Glass and the Disappearance of Apple Intelligence · Original · Recent Recommendations

**Selected links:**
- [The magic of Animatable values in SwiftUI](https://swiftwithmajid.com/2025/07/08/introducing-animatable-macro-in-swiftui) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI's @Animatable macro as a way to synthesize animatable-data handling for custom views. Use it when complex values should interpolate correctly without maintaining a fragile manual AnimatableData implementation.
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.

## [Issue 92](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-092)

- Published: `2025-07-07T12:01:56.119Z`

**Topics:** Cross-Platform & Web · macOS & AppKit · Macros & Metaprogramming · Performance · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #92 · High Temperatures and Strange Atmospheric Phenomena

**Selected links:**
- [Chris Eidhof](https://m.objc.io/@chris) — Article · Topics: Dependency Injection · Swift · SwiftUI
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Asperitas](https://en.wikipedia.org/wiki/Asperitas_(cloud)) — Article
  **NeKI brief:** Provides contextual background on Asperitas, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [糙面云](https://zh.wikipedia.org/wiki/%E7%B3%99%E9%9D%A2%E4%BA%91) — Article
  **NeKI brief:** Provides contextual background on 糙面云, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 91](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-091)

- Published: `2025-06-30T12:02:56.397Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Cross-Platform & Web · Swift · SwiftUI · Xcode

**Sections:** Swift’s Multi-Platform Strategy Requires Collective Effort · Original · Recent Recommendations

**Selected links:**
- [Swift.org has now officially launched an Android Workgroup](https://www.swift.org/android-workgroup) — Article · Topics: Cross-Platform & Web · Developer Community & Business · Swift
  **NeKI brief:** Swift.orgSwift is a general-purpose programming language built using a modern approach to safety, performance, and software design patterns.Swift.orgApple Inc.. This link is retained as a technical reading lead for Apple-platform development.
- [内存优化篇](https://antongubarenko.substack.com/p/memory-efficiency-in-ios-reducing) — Article
  **NeKI brief:** Provides a structured iOS memory-optimization route through usage assessment, diagnostic tools, and mitigation techniques. Use it when building an investigation plan for warnings, leaks, or termination under resource pressure.

## [Issue 90](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-090)

- Published: `2025-06-23T12:02:42.068Z`

**Topics:** AI Development · Concurrency · Foundation & Data Formats · Graphics, Media & Games · Swift · SwiftUI

**Sections:** You Only Realize Its Value Once It’s Gone · Original · Recent Recommendations

**Selected links:**
- [swift-async-algorithms](https://github.com/apple/swift-async-algorithms) — Source repository · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** swift-async-algorithms adds reusable asynchronous sequence operators and utilities for Swift concurrency. Use it when async/await code needs throttling, merging, buffering, or other stream composition without reintroducing a full Combine pipeline.

## [Issue 89](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-089)

- Published: `2025-06-16T12:01:00.435Z`

**Topics:** AI Development · Apple Platform Ecosystem · Liquid Glass · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** WWDC 2025: A Return to Pragmatism · Recent Recommendations · Tools

**Selected links:**
- [StructuredQueries](https://github.com/pointfreeco/swift-structured-queries) — Source repository · Topics: Developer Tools · Swift · SwiftData
  **NeKI brief:** StructuredQueries builds SQL with typed Swift structure while preserving SQL's expressive power. Use it when query composition needs compiler assistance but hiding relational behavior behind an ORM would make performance or migrations opaque.
- [SharingGRDB](https://github.com/pointfreeco/sharing-grdb) — Source repository · Topics: Developer Tools · Swift · SwiftData
  **NeKI brief:** SharingGRDB combines shared observable state with GRDB-backed SQLite persistence. Use it when SwiftUI features need low deployment targets and direct SQL control, noting that it does not provide mature cross-device synchronization.
- [Dragula](https://github.com/mufasayc/Dragula) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Dragula brings customizable drag-and-drop interactions to SwiftUI using UIKit for precise gesture behavior. Use it when standard SwiftUI reordering is insufficient and the interface needs configurable movement, drop targets, or visual feedback.

## [Issue 88](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-088)

- Published: `2025-06-12T02:52:10.753Z`

**Topics:** Apple Platform Ecosystem · Liquid Glass · macOS & AppKit · Swift · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #88 · WWDC 2025 Developer Special Edition

**Selected links:**
- [Apple Intelligence APIs](https://alexanderlogan.co.uk/blog/wwdc25/01-apple-intelligence) — Article · Topics: AI Development · Apple Platform Ecosystem · Concurrency
  **NeKI brief:** The first part of a Foundation Models overview maps Apple Intelligence APIs relevant to app developers. Use it to orient implementation research, then cross-check model availability, privacy, and entitlement details against current Apple material.
- [Enable Apple AI](https://github.com/kanshurichard/enableAppleAI) — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** EnableAppleAI collects experiments for enabling or examining Apple Intelligence features on unsupported configurations. Treat it as an exploratory and potentially fragile project; validate security, compatibility, and policy implications before use.
- [Opting Your App Out of the Liquid Glass Redesign with Xcode 26](https://www.donnywals.com/opting-your-app-out-of-the-liquid-glass-redesign-with-xcode-26) — Article · Topics: Liquid Glass · Xcode
  **NeKI brief:** Explains the Xcode 26 compatibility option for temporarily opting an app out of Liquid Glass styling. Use it to plan a staged visual migration, not as a long-term substitute for testing the redesigned system components.
- [Setting Default Actor Isolation in Xcode 26](https://www.donnywals.com/setting-default-actor-isolation-in-xcode-26) — Article · Topics: Concurrency · Xcode
  **NeKI brief:** Shows configuring default actor isolation in Xcode 26 and the resulting compiler assumptions. Useful for making concurrency policy explicit at project scope instead of annotating declarations reactively.
- [parts here](https://alexanderlogan.co.uk/blog/wwdc25/02-apple-intelligence-tools) — Article · Topics: AI Development · Apple Platform Ecosystem · Foundation & Data Formats
  **NeKI brief:** Alex explains how developers can enhance on-device large language models with custom Swift tools letting their apps invoke system APIs or services (like HealthKit or network calls) and feed the real results back into the AI for richer responses.
- [What’s New with SwiftUI 26](https://dimillian.medium.com/whats-new-with-swift-26-f17e98b07c87) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Surveys SwiftUI 26 changes from a practitioner's perspective. Use it as a discovery index for APIs worth evaluating, then confirm behavior and availability in the official SDK documentation before committing a migration.
- [What Is New in SwiftUI after WWDC 25](https://swiftwithmajid.com/2025/06/10/what-is-new-in-swiftui-after-wwdc25) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Summarizes post-WWDC 2025 SwiftUI changes in one implementation-oriented overview. Use it to triage adoption opportunities across layout, rendering, and system integration before following specific APIs into primary documentation.
- [Discussion on Flutter’s Support for Liquid Glass](https://github.com/flutter/flutter/issues/170310) — Source repository · Topics: Cross-Platform & Web · Developer Tools · Liquid Glass
  **NeKI brief:** This Flutter issue discusses support for Apple's Liquid Glass redesign and related platform integration concerns. Follow the thread for cross-platform implementation constraints and status, not as a guarantee of shipped Flutter behavior.
- [Updates to Apple’s On-Device and Server Foundation Language Models](https://machinelearning.apple.com/research/apple-foundation-models-2025-updates) — Article · Topics: Foundation & Data Formats · Objective-C & Cocoa
  **NeKI brief:** Apple's research update describes the Foundation Models family and 2025 model changes. Use it for technical model context and capability boundaries, while relying on platform documentation for app-facing APIs and availability.
- [All New Frameworks Presented at WWDC 25](https://blog.eidinger.info/all-new-frameworks-presented-at-wwdc25) — Article · Topics: Apple Platform Ecosystem · Objective-C & Cocoa
  **NeKI brief:** Catalogues frameworks introduced at WWDC 2025. Use it as a broad inventory for technology scouting, then prioritize a concrete use case and consult the corresponding primary API documentation.
- [Marco Eidinger](https://hashnode.com/@MarcoEidinger) — Article · Topics: Apple Platform Ecosystem · Objective-C & Cocoa
  **NeKI brief:** Marco Eidinger's Hashnode profile collects articles and experiments around developer tooling and Apple-platform technologies. Use it as an author index for related posts, evaluating each individual article rather than treating the profile as a single technical source.
- [iOS 26: Notable UIKit Additions](https://www.swiftjectivec.com/ios-26-notable-uikit-additions) — Article · Topics: Swift · UIKit
  **NeKI brief:** Surveys notable UIKit additions in iOS 26 and their practical use cases. Useful as a versioned API index when maintaining UIKit screens alongside SwiftUI migration work.
- [WebView Is Finally Coming to SwiftUI](https://danielsaidi.com/blog/2025/06/10/webview-is-finally-coming-to-swiftui) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Discusses the emerging native SwiftUI web-view direction and its implications for replacing representable wrappers. Useful for migration planning, while verifying availability and behavior against the target SDK.
- [Create Immersive Backgrounds in SwiftUI with backgroundExensionEffect](https://nilcoalescing.com/blog/BackgroundExtensionEffectInSwiftUI) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI's backgroundExtensionEffect for extending a visual background beyond a view's ordinary bounds. Use it when designing immersive layered interfaces and needing a deliberate alternative to ad-hoc safe-area or blur tricks.
- [Automatic Observation Tracking in UIKit and AppKit: The Feature Apple Forgot to Mention](https://steipete.me/posts/2025/automatic-observation-tracking-uikit-appkit) — Article · Topics: macOS & AppKit · UIKit
  **NeKI brief:** Explores automatic Observation tracking in UIKit and AppKit. Use it when imperative views should react to observable model reads without manually registering broad notifications.
- [Crafting Liquid Glass app icons with Icon Composer](https://www.createwithswift.com/crafting-liquid-glass-app-icons-with-icon-composer) — Article · Topics: Liquid Glass · Swift
  **NeKI brief:** Walks through creating Liquid Glass-compatible app icons with Icon Composer. Use it when adapting assets for the new system treatment and validating how layers, materials, and icon output render in context.
- [WWDC 2025 Group Lab Transcript](https://gist.github.com/samhenrigold) — Source repository · Topics: Apple Platform Ecosystem · Developer Tools
  **NeKI brief:** Provides a concrete technical reference through WWDC 2025 Group Lab Transcript, useful for examining the surrounding design, tooling, or ecosystem discussion before choosing an implementation direction.
- [How to Observe Model Changes in iOS 26](https://onmyway133.com/posts/how-to-observe-model-changes-in-ios-26) — Article
  **NeKI brief:** Explains observing model changes with APIs available in iOS 26, focusing on practical state-update behavior. Use it to compare observation approaches, then verify isolation, deployment, and lifecycle details against current SDK documentation.
- [Virtualizing macOS 26 Tahoe](https://eclecticlight.co/2025/06/11/virtualising-macos-26-tahoe) — Article · Topics: macOS & AppKit
  **NeKI brief:** Examines virtualizing macOS Tahoe and the practical changes around the new release. Use it when assessing test or CI environments that depend on virtual machines and need version-specific constraints.
- [macOS Tahoe Brings a New Disk Image Format](https://eclecticlight.co/2025/06/12/macos-tahoe-brings-a-new-disk-image-format) — Article · Topics: macOS & AppKit
  **NeKI brief:** Explains Tahoe's new disk-image format and its operational implications. Use it when build, test, packaging, or virtualization workflows manipulate disk images and may need compatibility planning across macOS releases.
- [Cook up 3D charts with Swift Charts](https://www.artemnovichkov.com/blog/cook-up-3d-charts-with-swift-charts) — Article · Topics: Swift
  **NeKI brief:** Demonstrates creating three-dimensional charts with Swift Charts, covering data mapping, axes, and interactive presentation. Useful for exploring spatial analytics on Apple platforms while considering readability, camera or gesture behavior, and fallbacks for non-3D contexts.
- [Sketching, Composing, and… Failing? My App Icon Experience with Apple’s New Tool Icon Composer](https://www.simplykyra.com/blog/sketching-composing-and-failing-my-app-icon-experience-with-apples-new-tool-icon-composer) — Article
  **NeKI brief:** Uses Sketching, Composing, and Failing? My App Icon Experience with Apple’s New Tool Icon Composer as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 87](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-087)

- Published: `2025-06-07T12:01:11.599Z`

**Topics:** Apple Platform Ecosystem · macOS & AppKit · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** Swift: New Design, New Case Study, New Experience · Originals · Recent Recommendations

**Selected links:**
- [case study](https://www.swift.org/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java) — Article · Topics: Developer Community & Business · Security & Privacy · Swift
  **NeKI brief:** Describes Apple's migration of a password-monitoring service from Java to Swift, including server-side concurrency and operational considerations. Useful as a production case study for Swift beyond client applications.
- [DataScoutCompanion](https://github.com/alex566/DataScoutCompanion) — Source repository · Topics: Developer Tools · Swift · SwiftData
  **NeKI brief:** DataScoutCompanion is an open-source companion for inspecting application data during development. Use it when debugging data flows needs a dedicated in-app inspection surface rather than scattered temporary logging statements.

## [Issue 86](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-086)

- Published: `2025-06-02T12:03:07.832Z`

**Topics:** Composable Architecture · Graphics, Media & Games · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI

**Sections:** Arc, Dia, TCA and SwiftUI · Recent Recommendations · Tools

**Selected links:**
- [open letter to Arc users](https://browsercompany.substack.com/p/letter-to-arc-members-2025) — Article · Topics: Composable Architecture · Developer Community & Business · Objective-C & Cocoa
  **NeKI brief:** Explains the Browser Company's 2025 decision and communication to Arc members. Useful historical context for assessing product continuity, migration expectations, and risks when relying on a fast-changing developer tool.

## [Issue 85](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-085)

- Published: `2025-05-26T12:01:23.043Z`

**Topics:** Apple Platform Ecosystem · Developer Tools · Product Design · Swift · SwiftUI · Xcode

**Sections:** Have You Registered for WWDC 2025 Group Labs Yet? · Original · Recent Recommendations

**Selected links:**
- [ImmutableData-FoodTruck](https://github.com/Swift-ImmutableData/ImmutableData-FoodTruck) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** ImmutableData-FoodTruck is a migration tutorial showing incremental adoption of immutable-data patterns in a sample app. Use it to study a staged refactor rather than attempting to convert an existing mutable model all at once.

## [Issue 84](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-084)

- Published: `2025-05-19T12:00:44.196Z`

**Topics:** Apple Platform Ecosystem · Developer Career & Practice · Objective-C & Cocoa · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Awaiting WWDC 2025 with Serenity · Original · Recent Recommendations

**Selected links:**
- [App Review-safe Swift implementation](https://github.com/sebjvidal/_UIContextMenuAccessoryView-Demo) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Demonstrates an App Review-safe Swift approach to context-menu accessory UI inspired by Messages. Use it to understand the public-API boundary and avoid shipping private UIKit techniques that merely reproduce system visuals.
- [MenuWithAView](https://github.com/Aeastr/MenuWithAView) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** MenuWithAView adds custom accessory content to SwiftUI context menus based on public implementation techniques. Use it when menu actions need richer inline visual context, while testing behavior across menu presentation environments.
- [SwiftGG 在 GitHub 上的仓库](https://github.com/SwiftGGTeam/the-swift-programming-language-in-chinese) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Maintains a Chinese translation of The Swift Programming Language with contribution workflows in its repository. Use it as a localized learning and translation-maintenance resource, not as the canonical source for evolving language semantics.
- [discussion thread](https://mjtsai.com/blog/2025/05/15/sqlite-databases-in-app-group-containers-dont) — Article · Topics: Persistence & Synchronisation
  **NeKI brief:** Investigates SQLite databases placed in App Group containers and the cross-process coordination risks involved. Use it when an app and extension share persistence, especially to validate locking, WAL behavior, and migration strategy.

## [Issue 83](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-083)

- Published: `2025-05-12T12:02:48.422Z`

**Topics:** macOS & AppKit · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI · Testing

**Sections:** Don't Let Vibe Coding Hinder Your Technical Growth · Original · Recent Recommendations

**Selected links:**
- [Chris Eidhof](https://m.objc.io/@chris) — Article · Topics: Developer Career & Practice · Swift · SwiftUI
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [LogUI](https://eclecticlight.co/2025/03/14/browse-your-macs-log-with-logui) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Shows how LogUI opens multiple views over unified macOS logs with independent searches and filters. Use it when application launch noise makes Console difficult to navigate and parallel focused log queries speed diagnosis.
- [SwiftPamphletApp](https://github.com/ming1016/SwiftPamphletApp) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SwiftPamphletApp is an Apple-ecosystem knowledge-management app combining technical material, notes, and curated reading. Use it as a product reference for personal developer-information organization rather than a framework tutorial.

## [Issue 82](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-082)

- Published: `2025-05-05T12:02:30.935Z`

**Topics:** Concurrency · Graphics, Media & Games · macOS & AppKit · Swift · SwiftUI · Xcode

**Sections:** Apple Pays the Price for Its Arrogance · Original · Recent Recommendations

**Selected links:**
- [Test Scoping Traits](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0007-test-scoping-traits.md) — Source repository · Topics: Concurrency · Swift · Testing
  **NeKI brief:** Proposes Swift Testing scoping traits that use TaskLocal context to establish isolated setup and teardown behavior. Follow it when async tests need predictable per-test environment control without global mutable configuration.
- [its source code is open-sourced](https://github.com/onevcat/vs2x) — Source repository · Topics: Developer Community & Business · Developer Tools · Xcode
  **NeKI brief:** vs2x converts Visual Studio Code color themes into Xcode-compatible themes. Use it when adopting a familiar editor palette in Xcode while keeping the generated theme separate from project source and team build configuration.
- [withValue](https://github.com/pointfreeco/swift-concurrency-extras/blob/main/Sources/ConcurrencyExtras/LockIsolated.swift) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** LockIsolated wraps mutable state behind a lock, but separate get and set operations do not make read-modify-write atomic. Use it to study why a single locked mutation closure is safer than exposing individual synchronized accessors.
- [Metatype Keypaths](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0438-metatype-keypath.md) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SE-0438 introduces key paths rooted at metatypes for referring to static members. Use it when generic code needs a type-level projection, while verifying compiler support and syntax in the project's targeted Swift release.

## [Issue 81](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-081)

- Published: `2025-04-28T00:00:42.290Z`

**Topics:** Core Data · Cross-Platform & Web · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** The Chrome Paradox: Could DOJ’s Antitrust Remedy Create OpenAI’s Next Monopoly? · Original · Recent Recommendations

**Selected links:**
- [ErrorKit](https://github.com/FlineDev/ErrorKit) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** ErrorKit is an Apple-platform error presentation layer that turns failures into user-facing alerts, sheets, or notifications while keeping error handling composable. The source helps evaluate a centralized approach to reporting errors across SwiftUI and UIKit flows.
- [SharingGRDB](https://github.com/pointfreeco/sharing-grdb) — Source repository · Topics: Developer Tools · Swift · SwiftData
  **NeKI brief:** SharingGRDB combines shared observable state with GRDB-backed SQLite persistence. Use it when SwiftUI features need low deployment targets and direct SQL control, noting that it does not provide mature cross-device synchronization.
- [GRDB](https://github.com/groue/GRDB.swift) — Source repository · Topics: Core Data · Swift · SwiftData
  **NeKI brief:** GRDB.swift is a SQLite toolkit offering query interfaces, migrations, observations, and record mapping. Use it when an app needs transparent relational persistence and reactive database changes without SwiftData's deployment and sync assumptions.

## [Issue 80](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-080)

- Published: `2025-04-21T12:00:29.052Z`

**Topics:** AI Development · Apple Platform Ecosystem · Graphics, Media & Games · Swift · SwiftUI · Xcode

**Sections:** Shorter Validity, Longer Shelf Life · Originals · Recent Recommendations

**Selected links:**
- [update](https://github.com/swiftfiddle/swiftregex) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SwiftRegex converts traditional regular expressions into Swift RegexBuilder expressions with live preview and debugging support. Use it to migrate opaque pattern strings into typed, composable Swift regex code while comparing matching behavior.
- [SC-081v3 proposal](https://groups.google.com/a/groups.cabforum.org/g/servercert-wg/c/9768xgUUfhQ?pli=1) — Article · Topics: Security & Privacy
  **NeKI brief:** Provides contextual background on SC-081v3 proposal, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [SC-081v3 提案](https://groups.google.com/a/groups.cabforum.org/g/servercert-wg/c/9768xgUUfhQ) — Article
  **NeKI brief:** Provides contextual background on SC-081v3 提案, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 79](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-079)

- Published: `2025-04-14T12:01:43.772Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Persistence & Synchronisation · Swift · SwiftData · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #79 · Microsoft Tightens Plugin Restrictions, Google Pushes for the Cloud and What's…

**Selected links:**
- [swift-markdown](https://github.com/swiftlang/swift-markdown) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** swift-markdown parses and constructs Markdown using a typed document tree and Visitor traversal. Use it when a tool must transform Markdown structurally rather than applying fragile string replacements to source text.
- [UBI](https://github.com/houseabsolute/ubi) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** ubi installs precompiled command-line tool binaries from GitHub releases rather than building them locally. Use it when developer-tool setup must be fast and repeatable across machines, while checking release provenance and platform artifacts.
- [Need to debug HTTPS on your iPhone?](https://l.fatbobman.com/sb-proxyman) — Article · Topics: Developer Tools
  **NeKI brief:** Presents Proxyman as a native cross-platform HTTP debugging proxy for capturing, inspecting, and mocking HTTP and HTTPS traffic. Follow it when comparing request-inspection workflows across Apple and other development environments.
- [AdventureX 2025 Now Open for Global Applications](https://adventure-x.org/en) — Article · Topics: Personal Essays
  **NeKI brief:** Provides contextual background on AdventureX 2025 Now Open for Global Applications, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [AdventureX 2025 解除报名的年龄限制](https://adventure-x.org/zh) — Article
  **NeKI brief:** Provides contextual background on AdventureX 2025 解除报名的年龄限制, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 78](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-078)

- Published: `2025-04-07T12:02:43.842Z`

**Topics:** Developer Career & Practice · macOS & AppKit · Observation & State Management · Swift · SwiftUI · Testing

**Sections:** Do Not Market Driver-Assistance as Autonomous Driving · Original · Recent Recommendations

**Selected links:**
- [Test Scoping Traits](https://www.pointfree.co/blog/posts/169-new-in-swift-6-1-test-scoping-traits) — Article · Topics: Code Quality · Swift · Testing
  **NeKI brief:** Explains Swift 6.1 Test Scoping Traits as a mechanism for controlling test context before and after execution. Use it when suite-level fixtures must remain isolated under concurrent Swift Testing runs.
- [a fatal accident](https://www.newsweek.com/chinese-driverless-car-chief-breaks-silence-after-first-fatal-crash-2054333) — Article
  **NeKI brief:** Provides contextual background on a fatal accident, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [AdventureX 2025](https://adventure-x.org/zh) — Article
  **NeKI brief:** Provides contextual background on AdventureX 2025 解除报名的年龄限制, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 77](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-077)

- Published: `2025-03-31T12:01:19.151Z`

**Topics:** AI Development · Objective-C & Cocoa · Performance · Swift · SwiftUI · Testing

**Sections:** The Rise of MCP and Apple's AI Framework Vision · Original · Recent Recommendations

**NeKI brief:** Introduces MCP as a tool-communication standard and pairs Apple's AI framework direction with SwiftUI environment guidance, TCA performance analysis, custom Swift Testing descriptions, and ModelActor concurrency. Use it to assess agent integration without losing architectural and test discipline.

## [Issue 76](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-076)

- Published: `2025-03-24T12:01:29.089Z`

**Topics:** AI Development · Apple Platform Ecosystem · Developer Tools · Macros & Metaprogramming · Swift · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #76 · Photographing My Fur Babies

**Selected links:**
- [mcp-swift-sdk](https://github.com/loopwork-ai/mcp-swift-sdk) — Source repository · Topics: AI Development · Apple Platform Ecosystem · Swift
  **NeKI brief:** mcp-swift-sdk implements Model Context Protocol server and client concepts in Swift. Use it when exposing Apple-platform data or app capabilities to an agent through typed tools rather than maintaining a bespoke JSON protocol.
- [iMCP](https://github.com/loopwork-ai/iMCP) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** iMCP is a macOS MCP server that brokers access to local calendar, contacts, messages, reminders, and weather data. Use it to inspect permission-aware system-data tool design before connecting an agent to personal information.
- [Chris Eidhof](https://m.objc.io/@chris) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.

## [Issue 75](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-075)

- Published: `2025-03-17T12:03:33.484Z`

**Topics:** Concurrency · Persistence & Synchronisation · Swift · SwiftData · SwiftUI · Testing

**Sections:** OpenAI Appeals to the US Government: Competitive Concerns Over DeepSeek · Original · Recent Recommendations

**Selected links:**
- [Pull Request](https://github.com/swiftlang/swift/pull/79872) — Source repository · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** Documents a Swift compiler use-after-free issue triggered under -Osize optimization. Use it as a regression and diagnosis reference when release-only crashes suggest optimizer behavior, rather than assuming source-level lifetime safety proves correctness.
- [Artificial Intelligence Action Plan](https://www.whitehouse.gov/briefings-statements/2025/02/public-comment-invited-on-artificial-intelligence-action-plan) — Article · Topics: AI Development · Security & Privacy
  **NeKI brief:** Provides contextual background on Artificial Intelligence Action Plan, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 74](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-074)

- Published: `2025-03-10T12:03:47.395Z`

**Topics:** CI/CD & Automation · Performance · Swift · SwiftUI · UIKit · Xcode

**Sections:** The Cycle of Expectation and Disappointment: Apple's AI Dilemma and Resilience · Original · Recent Recommendations

**Selected links:**
- [Gist](https://gist.github.com/fatbobman/d47e7d11df5ce5d3c42f032e27457eed) — Source repository · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** Collects the article's related source snippets in one Gist for easier comparison and reuse. Use it as a companion code reference, while reading the surrounding analysis for lifecycle and concurrency rationale.
- [XCFolder](https://github.com/ZhgChgLi/XCFolder) — Source repository · Topics: CI/CD & Automation · Developer Career & Practice · Xcode
  **NeKI brief:** XCFolder converts Xcode's virtual groups into real directories, aligning project structure with filesystem-based generators such as Tuist and XcodeGen. Useful for reducing project-file drift while planning a source-tree migration.
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.

## [Issue 73](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-073)

- Published: `2025-03-04T01:25:29.647Z`

**Topics:** Composable Architecture · Concurrency · Developer Career & Practice · Swift · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #73 · Experiencing the Passion of Apple Developers at the Carnival

**Selected links:**
- [sample code](https://github.com/artemnovichkov/ShazamKitExample) — Source repository · Topics: Concurrency · Developer Career & Practice · Developer Tools
  **NeKI brief:** ShazamKitExample demonstrates music recognition with ShazamKit's modern async APIs. Use it to trace recognition-result flow without manually coordinating AVAudioEngine callbacks, then adapt audio capture and permissions to the product's needs.

## [Issue 72](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-072)

- Published: `2025-02-24T12:03:49.550Z`

**Topics:** Concurrency · Developer Career & Practice · Developer Community & Business · Swift · SwiftUI · Testing

**Sections:** Beyond X: The Swift Community Embraces Mastodon and Bluesky · Original · Recent Recommendations

**Selected links:**
- [ViewInspector](https://github.com/nalexn/ViewInspector) — Source repository · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** ViewInspector enables runtime inspection of SwiftUI view hierarchies in tests. Use it when asserting view structure or extracting state that normal UI tests cannot observe, while keeping tests resilient to intentional implementation changes.
- [Snapshot Testing](https://github.com/pointfreeco/swift-snapshot-testing) — Source repository · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** SnapshotTesting can launch UI tests with a specified content-size category, making large accessibility sizes reproducible in image assertions. Follow it to catch Dynamic Type layout regressions that ordinary interaction tests may miss.
- [discussion and consideration](https://forums.swift.org/t/social-presence-outside-twitter/74968) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Discusses where Swift developers can maintain technical community presence beyond Twitter, including discoverability and conversation trade-offs. Follow it when choosing channels for project support, announcements, or contributor communication.
- [blog post](https://www.massicotte.org/leverage) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Argues for withholding beta feedback and participation as leverage in response to Apple's platform decisions. This is an opinion and community-policy perspective, useful for understanding developer sentiment rather than implementation guidance.
- [Things](https://culturedcode.com/things) — Article · Topics: Developer Career & Practice · Swift
  **NeKI brief:** Things is a polished task-management app for Mac, iPhone, and iPad, organized around planning, projects, and daily actions. Use it as a product reference when evaluating information hierarchy, cross-device workflows, and the interaction quality expected from native productivity software.

## [Issue 71](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-071)

- Published: `2025-02-17T23:25:21.639Z`

**Topics:** Cross-Platform & Web · Developer Community & Business · Localization · Swift · SwiftUI · Xcode

**Sections:** Building Android Apps with Swift · Original · Recent Recommendations

**Selected links:**
- [Swift on Android Community Workgroup](https://forums.swift.org/t/swift-on-android-working-group/77780) — Article · Topics: Cross-Platform & Web · Developer Community & Business · Swift
  **NeKI brief:** Tracks the Swift on Android working group's scope and coordination. Use it to distinguish language/runtime portability from UIKit availability when assessing a shared Swift codebase for Android targets.
- [ViewList](https://github.com/OpenSwiftUIProject/OpenSwiftUI/tree/main/Sources/OpenSwiftUICore/View/Input) — Source repository · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** Points directly into OpenSwiftUI's input-related view sources rather than its repository root. Use it to inspect how an open implementation models input plumbing when debugging or comparing SwiftUI behavior.
- [OpenGraph](https://github.com/OpenSwiftUIProject/OpenGraph) — Source repository · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** OpenGraph is an OpenSwiftUI-adjacent graph implementation to study alongside view construction and dependency propagation. Follow it when investigating how declarative UI state can be represented and traversed outside Apple's closed framework.
- [Sharing GRDB](https://github.com/pointfreeco/sharing-grdb) — Source repository · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** SharingGRDB combines shared observable state with GRDB-backed SQLite persistence. Use it when SwiftUI features need low deployment targets and direct SQL control, noting that it does not provide mature cross-device synchronization.
- [MLX Swift](https://github.com/ml-explore/mlx-swift) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** MLX Swift exposes Apple's MLX machine-learning array and model APIs to Swift applications on Apple Silicon. Useful for evaluating local inference pipelines that need native Swift integration rather than a Python-only runtime.
- [MLX-Outil project](https://github.com/rudrankriyam/MLX-Outil) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** MLX-Outil provides utilities around Apple's MLX machine-learning ecosystem for Swift or Apple-platform experiments. Follow it when evaluating local model tooling, checking supported models, performance, and API stability before production adoption.
- [TranslateKit](https://github.com/FlineDev/TranslateKit) — Source repository · Topics: Developer Tools · Localization · Swift
  **NeKI brief:** TranslateKit packages localization workflows for Swift projects, including translation-oriented tooling around Xcode resources. Follow it when evaluating whether localization synchronization should live in build tooling instead of ad-hoc manual edits.

## [Issue 70](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-070)

- Published: `2025-02-10T12:03:37.248Z`

**Topics:** Apple Platform Ecosystem · Developer Tools · Spatial Computing · Swift · SwiftUI · Testing

**Sections:** Feedback and Communication · Recent Recommendations · 反馈与交流

**NeKI brief:** Collects the SwiftUI @State initialization compatibility fix, ControlGroup, geographic charts, TaskGroup techniques, and parameterized Swift Testing. It offers a focused checklist for version-specific UI behavior, structured concurrency, and scalable test-case generation.

## [Issue 69](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-069)

- Published: `2025-02-03T12:01:11.391Z`

**Topics:** Concurrency · Cross-Platform & Web · macOS & AppKit · Swift · Swift Package Manager · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #69

**Selected links:**
- [Swift Build](https://github.com/swiftlang/swift-build) — Source repository · Topics: Swift · Swift Package Manager · Xcode
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [llbuild](https://github.com/swiftlang/swift-llbuild) — Source repository · Topics: Swift · Swift Package Manager · Xcode
  **NeKI brief:** llbuild is the lower-level build-system engine used by Swift tooling. Use it to inspect dependency scheduling and incremental compilation foundations, while keeping its implementation role distinct from the higher-level Swift Build repository.

## [Issue 68](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-068)

- Published: `2025-01-27T01:05:46.208Z`

**Topics:** macOS & AppKit · Observation & State Management · Swift · Swift Package Manager · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #68

**Selected links:**
- [SE-0292](https://forums.swift.org/t/se-0292-package-registry-service/42623) — Article · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** SE-0292 defines a package-registry protocol and service model for SwiftPM dependencies. Follow it when designing package distribution, authentication, and version-resolution infrastructure beyond Git URL fetching.

## [Issue 67](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-067)

- Published: `2025-01-20T12:03:32.506Z`

**Topics:** Developer Tools · Navigation & Deep Linking · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Selected links:**
- [Navigator](https://github.com/hmlongco/Navigator) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Navigator provides a SwiftUI navigation abstraction centered on route-driven presentation. Use it to compare centralized routing decisions with native NavigationStack state when complex flows need testable deep-link handling.
- [project](https://github.com/arrinal/ios-clean-architecture-project) — Source repository · Topics: Architecture · Objective-C & Cocoa · Swift
  **NeKI brief:** Offers a concrete iOS Clean Architecture project layout rather than a conceptual diagram. Follow it to inspect boundaries between presentation, domain, and data layers and judge the ceremony against a real app.
- [backend service](https://github.com/arrinal/sample-service-swift-vapor) — Source repository · Topics: Architecture · Developer Tools · Swift
  **NeKI brief:** Pairs a Swift service example with Vapor, making the repository useful for tracing request handling and application-layer separation. Follow it when comparing server-side Swift structure with client architecture conventions.

## [Issue 66](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-066)

- Published: `2025-01-13T12:03:44.635Z`

**Topics:** Concurrency · Objective-C & Cocoa · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**NeKI brief:** Explains SwiftUI Preview internals in Xcode 16, then covers Swift 6 concurrency adoption, Codable enums, typed throws, and SwiftData CRUD through ModelActor. Use it to align preview tooling with safer models, explicit errors, and actor-isolated persistence.

## [Issue 65](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-065)

- Published: `2025-01-06T12:02:39.656Z`

**Topics:** AI Development · Concurrency · Foundation & Data Formats · macOS & AppKit · Persistence & Synchronisation · Swift

**Selected links:**
- [SE-0364](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0364-retroactive-conformance-warning.md) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SE-0364 proposes warnings for retroactive protocol conformances that can conflict with future declarations. Use it to understand library-evolution hazards and compiler diagnostics when extending types you do not own.
- [MongoKitten](https://github.com/orlandos-nl/MongoKitten) — Source repository · Topics: Developer Tools · Foundation & Data Formats · Swift
  **NeKI brief:** MongoKitten provides a pure-Swift MongoDB driver built on SwiftNIO. Follow it when evaluating asynchronous document-database access, connection lifecycle, and how a Swift server maps BSON operations into application models.
- [The new airport](https://en.wikipedia.org/wiki/Dalian_Jinzhouwan_International_Airport) — Article
  **NeKI brief:** Provides contextual background on The new airport, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 64](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-064)

- Published: `2024-12-30T12:03:06.510Z`

**Topics:** App Intents & System Surfaces · Apple Platform Ecosystem · Cross-Platform & Web · Graphics, Media & Games · Swift · SwiftUI

**NeKI brief:** Discusses Swift 6 @MainActor annotation limits and @State behavior in view modifiers, alongside TabView changes, Genmoji rendering outside rich text, and Metal dissolve effects. Follow it when modernizing UI while checking isolation, text support, and visual performance.

## [Issue 63](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-063)

- Published: `2024-12-23T12:01:34.355Z`

**Topics:** Combine & Reactive Programming · Concurrency · Objective-C & Cocoa · Swift · SwiftUI · UIKit

**Selected links:**
- [The latest research results announced by Professor Chen Gang's team in China](https://www.stdaily.com/web/gdxw/2024-11/29/content_266525.html) — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Testing
  **NeKI brief:** Provides contextual background on The latest research results announced by Professor Chen Gang's team in China, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [SwiftUIKit](https://github.com/danielsaidi/SwiftUIKit) — Source repository · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** SwiftUIKit collects reusable UIKit helpers and extensions from Daniel Saidi's ecosystem. Use it as a source of focused implementation patterns when a project needs small UIKit conveniences without adopting a large UI framework.
- [53-year-old Towana Looney underwent a gene-edited pig kidney transplant at NYU Langone Health](https://nyulangone.org/news/gene-edited-pig-kidney-gives-living-donor-new-lease-life) — Article
  **NeKI brief:** Provides contextual background on 53-year-old Towana Looney underwent a gene-edited pig kidney transplant at NYU Langone Health, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 62](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-062)

- Published: `2024-12-16T12:01:20.048Z`

**Topics:** AI Development · Core Data · Macros & Metaprogramming · Spatial Computing · Swift · SwiftUI

**Sections:** 展望未来：打造出色的 visionOS App (线下）

**Selected links:**
- [focus areas](https://forums.swift.org/t/swift-language-focus-areas-heading-into-2025/76611) — Article · Topics: Concurrency · Developer Community & Business · Swift
  **NeKI brief:** Records Swift language focus areas heading into 2025, including concurrency adoption concerns. Follow it for roadmap context when prioritizing migration work and interpreting which language friction the core team considers material.
- [vision document](https://github.com/hborla/swift-evolution/blob/approachable-concurrency-vision/visions/approachable-concurrency.md) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** The approachable-concurrency vision frames migration barriers and proposed defaults for making isolation easier to adopt. Use it to connect compiler diagnostics and project settings with a staged Swift 6 concurrency rollout.

## [Issue 61](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-061)

- Published: `2024-12-09T12:00:43.829Z`

**Topics:** Composable Architecture · Concurrency · Developer Tools · Persistence & Synchronisation · Swift · SwiftUI

**Selected links:**
- [TCA](https://github.com/pointfreeco/swift-composable-architecture) — Source repository · Topics: Architecture · Composable Architecture · Swift
  **NeKI brief:** The Composable Architecture structures feature state, actions, reducers, dependencies, and tests around explicit unidirectional flow. Use the repository and migration material to evaluate operational trade-offs before adopting or upgrading TCA in a production app.
- [Sharing](https://github.com/pointfreeco/swift-sharing) — Source repository · Topics: Composable Architecture · Developer Tools · Swift
  **NeKI brief:** Sharing provides `@Shared` state with persistence strategies spanning app storage, files, memory, and external stores. Follow it when routing shared SwiftUI/UIKit state while keeping observation and persistence concerns explicit.

## [Issue 60](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-060)

- Published: `2024-12-02T12:03:20.977Z`

**Topics:** Concurrency · macOS & AppKit · Personal Essays · Swift · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #60

**Selected links:**
- [SnapshotPreviews](https://github.com/EmergeTools/SnapshotPreviews) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** SnapshotPreviews captures SwiftUI previews as image artifacts for repeatable visual comparison. Follow it when preview states need regression coverage in CI without driving the full application UI.
- [Advent of Code Starter Template](https://github.com/swiftlang/swift-aoc-starter-example) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** Swift's Advent of Code starter template demonstrates a package and command-line workflow outside Xcode. Use it to bootstrap reproducible exercises and inspect the minimum project structure needed for SwiftPM-based development.
- [Advent of Code 2024](https://forums.swift.org/t/advent-of-code-2024/76301) — Article · Topics: Swift
  **NeKI brief:** make coding fun. This link is retained as a technical reading lead for Apple-platform development.

## [Issue 59](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-059)

- Published: `2024-11-25T12:07:17.910Z`

**Topics:** Core Data · Graphics, Media & Games · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**NeKI brief:** Focuses on SwiftData and Core Data transactions, SwiftUI Environment state, staged spring physics, TimelineView updates, and interactive bottom sheets. It helps compare consistency guarantees with animation and presentation patterns in responsive, data-driven interfaces.

## [Issue 58](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-058)

- Published: `2024-11-18T12:00:36.117Z`

**Topics:** App Services & Extensions · Concurrency · Graphics, Media & Games · Personal Essays · Swift · SwiftUI

**Selected links:**
- [OpenGraph](https://github.com/OpenSwiftUIProject/OpenGraph) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenGraph is an OpenSwiftUI-adjacent graph implementation to study alongside view construction and dependency propagation. Follow it when investigating how declarative UI state can be represented and traversed outside Apple's closed framework.
- [Chris Eidhof](https://m.objc.io/@chris) — Article
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.

## [Issue 57](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-057)

- Published: `2024-11-11T12:03:02.180Z`

**Topics:** Core Data · Persistence & Synchronisation · Spatial Computing · Swift · SwiftData · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #57

**Selected links:**
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** SwiftFormat offers configurable source-formatting rules and a mature command-line workflow. Follow it when comparing formatter policy, rule customization, and repository integration against Apple's swift-format rather than treating formatting as purely cosmetic.
- [swift-format](https://github.com/swiftlang/swift-format) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** swift-format is the official Swift formatter and linter. Use it to enforce formatting consistently in local development and CI without relying on editor-specific whitespace settings.
- [Being Sendable with SwiftData](https://brightdigit.com/tutorials/swiftdata-sendable?issue=057) — Tutorial · Topics: Concurrency · Swift · SwiftData
  **NeKI brief:** Explains Sendable boundaries around SwiftData models and persistence access. Use it when concurrency checking exposes non-Sendable model crossings and you need to decide where actors or value projections belong.

## [Issue 56](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-056)

- Published: `2024-11-04T12:02:30.932Z`

**Topics:** Combine & Reactive Programming · Concurrency · Developer Community & Business · Personal Essays · Swift · SwiftUI

**Selected links:**
- [HandySwiftUI](https://github.com/FlineDev/HandySwiftUI) — Source repository · Topics: Combine & Reactive Programming · Swift · SwiftUI
  **NeKI brief:** HandySwiftUI collects reusable features not yet present in SwiftUI, providing pragmatic modifiers and components. Useful for surveying gaps that teams repeatedly fill locally, while checking each helper against current SDK APIs.
- [Type-Driven Design with Swift](https://swiftology.io/collections/type-driven-design?issue=056) — Article · Topics: Developer Community & Business · Swift · Testing
  **NeKI brief:** This Swiftology collection gathers type-driven design material for modeling domain rules with compiler-checked types. Use it to explore stronger invariants and API boundaries, balancing abstraction costs against the application's actual complexity.
- [ProtobufKit](https://github.com/OpenSwiftUIProject/ProtobufKit) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** ProtobufKit explores Protocol Buffers integration in the OpenSwiftUI ecosystem. Use it when evaluating generated message models and serialization boundaries for SwiftUI-oriented applications.

## [Issue 55](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-055)

- Published: `2024-10-28T12:01:03.159Z`

**Topics:** Macros & Metaprogramming · Personal Essays · Swift · SwiftUI · Testing · Xcode

**NeKI brief:** Uses KeyPath as an entry point to Swift's underused type machinery, then examines SwiftUI view contracts, macros in business code, AnyView optimization, and Cursor-assisted iOS development. Use it to balance expressive abstractions with measurable runtime and workflow costs.

## [Issue 54](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-054)

- Published: `2024-10-21T12:03:34.069Z`

**Topics:** Concurrency · Core Data · Persistence & Synchronisation · Security & Privacy · Swift · SwiftData

**Selected links:**
- [Swift-CowBox](https://github.com/Swift-CowBox/Swift-CowBox) — Source repository · Topics: Developer Tools · Macros & Metaprogramming · Swift
  **NeKI brief:** Swift-CowBox uses macros and copy-on-write wrappers to provide value-like behavior for reference-backed storage. Follow it when performance-sensitive models need controlled mutation semantics without duplicating large buffers.
- [report](https://www.theregister.com/2024/10/15/apples_security_cert_lifespan) — Article · Topics: Developer Tools · Security & Privacy
  **NeKI brief:** Uses report as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.
- [significant change](https://github.com/cabforum/servercert/pull/553) — Source repository · Topics: Developer Tools · Security & Privacy
  **NeKI brief:** Provides a concrete technical reference through significant change, useful for examining the surrounding design, tooling, or ecosystem discussion before choosing an implementation direction.

## [Issue 53](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-053)

- Published: `2024-10-14T12:03:14.201Z`

**Topics:** Architecture · Dependency Injection · Persistence & Synchronisation · Spatial Computing · Swift · SwiftUI

**Selected links:**
- [@ObservableDefaults](https://github.com/fatbobman/ObservableDefaults) — Source repository · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Fatbobman explores the challenges of integrating UserDefaults with the new Observation framework and introduces the ObservableDefaults library, a custom solution that allows properties to react to external changes in real-time while reducing unnecessary view…
- [Chris Eidhof](https://m.objc.io/@chris) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Presents chris eidhof for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.

## [Issue 52](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-052)

- Published: `2024-10-07T12:03:25.369Z`

**Topics:** Accessibility · Swift · Swift Package Manager · SwiftUI · UIKit · Xcode

**Selected links:**
- [From Side Project to Going Indie](https://courses.avanderlee.com/p/from-side-project-to-going-indie?issue=052) — Tutorial · Topics: Developer Community & Business · Swift · Xcode
  **NeKI brief:** Provides contextual background on From Side Project to Going Indie, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 51](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-051)

- Published: `2024-09-30T12:03:12.145Z`

**Topics:** Core Data · Developer Career & Practice · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Selected links:**
- [plugin](https://marketplace.visualstudio.com/items?itemName=sswg.swift-lang) — Article · Topics: Swift · Xcode
  **NeKI brief:** Provides the Swift language extension for Visual Studio Code. Follow it when setting up language-server completion, diagnostics, and package workflows outside Xcode, while validating debugger and SDK limitations separately.

## [Issue 50](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-050)

- Published: `2024-09-23T12:01:40.607Z`

**Topics:** Concurrency · Objective-C & Cocoa · Observation & State Management · Swift · Swift Package Manager · SwiftUI

**Sections:** 原创 · 近期推荐

**NeKI brief:** Reviews compatibility failures after major Apple OS updates and adds Swift Charts data binning, ANSI terminal styling, SwiftUI navigation bindings, and SwiftPM snippets. Follow it for a practical mix of upgrade resilience, developer tooling, and state-driven navigation.

## [Issue 49](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-049)

- Published: `2024-09-16T12:02:59.111Z`

**Topics:** Macros & Metaprogramming · Observation & State Management · Persistence & Synchronisation · Swift · SwiftData · Testing

**NeKI brief:** Covers Core Data property-name constraints, Observable versus ObservableObject, SwiftData expressions in iOS 18, and the emerging Swift Testing framework. Use it to audit model naming, observation migration, query portability, and test architecture before adopting new APIs.

## [Issue 48](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-048)

- Published: `2024-09-09T19:00:20.827Z`

**Topics:** Developer Tools · Graphics, Media & Games · Performance · Spatial Computing · Swift · SwiftUI

**NeKI brief:** Marks Apple Watch's tenth anniversary while exploring custom SwiftUI hover effects, AirDrop custom-model transfer challenges, LockedCameraCapture bundle-size reduction, and visionOS surgery interfaces. It helps connect platform strategy with concrete interaction, packaging, and spatial-computing constraints.

## [Issue 47](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-047)

- Published: `2024-09-02T12:02:38.571Z`

**Topics:** Apple Platform Ecosystem · Performance · Personal Essays · Spatial Computing · Swift · Testing

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #47

**Selected links:**
- [Jacob Bartlett](https://jacobbartlett.substack.com/p/impress-at-job-interviews-by-decompiling) — Article · Topics: Spatial Computing
  **NeKI brief:** Provides contextual background on Jacob Bartlett, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 46](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-046)

- Published: `2024-08-26T12:02:20.946Z`

**Topics:** Apple Platform Ecosystem · CI/CD & Automation · macOS & AppKit · Swift · SwiftUI · Xcode

**NeKI brief:** Argues that Swift 6 concurrency safety requires more than a warning-free build, then surveys EditorConfig in Xcode, SwiftUI for Mac, Xcode Cloud, and Swift WebAssembly. Use it to define stronger correctness criteria across local, cloud, and cross-platform builds.

## [Issue 45](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-045)

- Published: `2024-08-20T12:01:25.629Z`

**Topics:** App Distribution & Store Operations · Foundation & Data Formats · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**NeKI brief:** Pairs discussion of China's single-player game momentum with Codable enums in SwiftData, global SwiftUI sheets, emoji standard complexity, and generated asset symbols. Follow it when designing persistence models and UI infrastructure that must survive evolving content and tooling.

## [Issue 44](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-044)

- Published: `2024-08-12T12:00:20.465Z`

**Topics:** CI/CD & Automation · Concurrency · Developer Tools · Personal Essays · Swift · SwiftUI

**Selected links:**
- [https://gitbook.swiftgg.team/swift](https://gitbook.swiftgg.team/swift) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** Uses https://gitbook.swiftgg.team/swift as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 43](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-043)

- Published: `2024-08-05T12:03:06.818Z`

**Topics:** Concurrency · Developer Tools · Objective-C & Cocoa · Personal Essays · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #43

**Selected links:**
- [https://gitbook.swiftgg.team/swift](https://gitbook.swiftgg.team/swift) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** Uses https://gitbook.swiftgg.team/swift as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 42](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-042)

- Published: `2024-07-29T12:01:51.552Z`

**Topics:** Concurrency · Persistence & Synchronisation · Swift · SwiftData · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #42

**Selected links:**
- [Jin Yong](https://en.wikipedia.org/wiki/Jin_Yong) — Article
  **NeKI brief:** Provides contextual background on Jin Yong, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [The Heaven Sword and Dragon Saber](https://en.wikipedia.org/wiki/The_Heaven_Sword_and_Dragon_Saber) — Article
  **NeKI brief:** Provides contextual background on The Heaven Sword and Dragon Saber, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 41](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-041)

- Published: `2024-07-22T12:01:42.375Z`

**Topics:** Apple Platform Ecosystem · Objective-C & Cocoa · Spatial Computing · Swift · SwiftUI · Xcode

**Selected links:**
- [Christopher Lawley](https://bento.me/chrislawley) — Article · Topics: AI Development · Apple Platform Ecosystem · Developer Community & Business
  **NeKI brief:** Chris Lawley's profile aggregates his developer and creative work, including Apple-platform projects and educational material. Use it as an author or product discovery page, not as a substitute for the linked technical sources.
- [Infinite4Pager](https://github.com/fatbobman/Infinite4Pager) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Infinite4Pager implements looping pager behavior for SwiftUI, including the index-management concerns of wrapping content. Follow it when evaluating infinite carousels and the state synchronization they require.
- [Let's VisionOS](https://letsvisionos24.swiftgg.team/en) — Article · Topics: Spatial Computing · Swift
  **NeKI brief:** Let’s VisionOS 2024 is a Beijing event focused on visionOS and Apple-platform development. Use it to find historical conference material and community perspectives, not as current API documentation or a direct implementation tutorial.
- [Hangzhou](https://en.wikipedia.org/wiki/Hangzhou) — Article
  **NeKI brief:** Provides contextual background on Hangzhou, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [播客](https://sspai.typlog.io/episodes/122) — Article
  **NeKI brief:** Provides contextual background on 播客, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 40](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-040)

- Published: `2024-07-15T12:03:03.137Z`

**Topics:** Apple Platform Ecosystem · CI/CD & Automation · Localization · Swift · SwiftUI · Testing

**NeKI brief:** Examines autonomous taxis and employment while providing concrete SwiftUI List versus LazyVStack guidance, common SwiftUI pitfalls, the Entry macro, and mobile deployment pipelines. Use it to relate performance and macro choices to release engineering and product scale.

## [Issue 39](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-039)

- Published: `2024-07-08T12:00:38.197Z`

**Topics:** Code Quality · Graphics, Media & Games · Objective-C & Cocoa · Swift · Testing · Xcode

**Selected links:**
- [Kenji Wada](https://blog.ch3cooh.jp/profile) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Provides contextual background on Kenji Wada, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [Rand Fishkin](https://sparktoro.com/blog/author/rand) — Article · Topics: Objective-C & Cocoa · Xcode
  **NeKI brief:** Provides contextual background on Rand Fishkin, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 38](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-038)

- Published: `2024-07-01T12:02:31.531Z`

**Topics:** Apple Platform Ecosystem · Core Data · Observation & State Management · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #38

**Selected links:**
- [Hummingbird](https://github.com/hummingbird-project/hummingbird) — Source repository · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** Hummingbird is a modular server framework built on SwiftNIO, offering routing, request handling, and optional server components. Use it when a Swift backend needs a smaller, composable alternative to a more opinionated web framework.
- [Jesse Squires](https://www.jessesquires.com/blog/2024/06/29/swiftui-scene-phase) — Article · Topics: App Intents & System Surfaces · Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI scenePhase transitions and how applications respond to active, inactive, and background states. Useful for pausing work, refreshing data, and handling lifecycle changes at the scene boundary.

## [Issue 37](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-037)

- Published: `2024-06-24T12:02:46.417Z`

**Topics:** Apple Platform Ecosystem · Performance · Persistence & Synchronisation · Personal Essays · Swift · SwiftUI

**NeKI brief:** Surveys SwiftUI TextRenderer effects, onGeometryChange, SwiftData versus Realm performance, and the Swift Translation API. It helps evaluate rendering and localization features with attention to measurement, data-layer trade-offs, and on-device language capabilities.

## [Issue 36](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-036)

- Published: `2024-06-17T12:00:46.941Z`

**Topics:** Apple Platform Ecosystem · Developer Community & Business · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Selected links:**
- [Louie Mantia, Jr](https://lmnt.me/intro) — Article · Topics: Apple Platform Ecosystem
  **NeKI brief:** Provides contextual background on Louie Mantia, Jr, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 35](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-035)

- Published: `2024-06-11T12:03:15.731Z`

**Topics:** Apple Platform Ecosystem · Composable Architecture · Concurrency · Graphics, Media & Games · Swift · SwiftUI

**Selected links:**
- [What's new in Swift 6.0?](https://github.com/twostraws/whats-new-in-swift-6-0?issue=035) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** The repository collects examples demonstrating what changed in Swift 6.0. Use it for runnable language-feature examples and migration ideas, while checking the compiler version and proposal status required by each example.
- [What is New in SwiftUI After WWDC 24](https://twtr.to/d5ygM) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** This shortened link points to a community resource about what changed in SwiftUI after WWDC24. Resolve and inspect the destination before relying on it, then verify version-specific claims against Apple's release notes.
- [老司机技术](https://github.com/SwiftOldDriver/iOS-Weekly) — Source repository · Topics: App Distribution & Store Operations · Apple Platform Ecosystem · Developer Tools
  **NeKI brief:** Indexes Chinese iOS development reading and project links in a repository-friendly format. Use it as a discovery route for community material, then verify each linked source independently before relying on it.

## [Issue 34](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-034)

- Published: `2024-06-03T12:02:33.250Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #34

**NeKI brief:** Previews WWDC 2024 through expected Swift 6, SwiftUI, SwiftData, visionOS, and AI changes, while evaluating SwiftData's first-year gaps and workarounds. It also examines AttributeGraph debugging, macOS scene types, WeatherKit, and strict concurrency adoption.

## [Issue 33](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-033)

- Published: `2024-05-27T12:03:17.240Z`

**Topics:** Apple Platform Ecosystem · Developer Community & Business · Objective-C & Cocoa · Swift · SwiftUI · UIKit

**Selected links:**
- [Ignite](https://github.com/twostraws/Ignite) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Ignite is a Swift web framework inspired by SwiftUI-style APIs. Use it to evaluate declarative server-rendered site composition in Swift, while separating its design experiment from claims about an official SwiftUI implementation.

## [Issue 32](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-032)

- Published: `2024-05-20T12:02:52.341Z`

**Topics:** Accessibility · Developer Tools · Persistence & Synchronisation · Swift · SwiftUI · Testing

**Selected links:**
- [Debugging Animations](https://talk.objc.io/episodes/S01E405-debugging-animations?issue=031) — Article · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** This objc.io episode demonstrates debugging SwiftUI animations through focused experiments and visual inspection. Follow it when diagnosing transaction or interpolation surprises, adapting the techniques to current SDK behavior.
- [@LiveModel in SwiftData](https://patstechweblog.com/posts/2-live-model?issue=031) — Article · Topics: Swift · SwiftData · SwiftUI
  **NeKI brief:** The article explores a SwiftData `@LiveModel` pattern for keeping model-backed UI current. Follow it when separating observation updates from persistence operations and checking whether a custom wrapper adds value beyond native model observation.
- [Reducing iOS Test execution time with Selective Testing](https://levelup.gitconnected.com/reducing-ios-test-execution-time-with-selective-testing-384879e5f243?issue=031) — Article · Topics: Concurrency · Swift · Testing
  **NeKI brief:** Explains selective testing as a way to shorten iOS test feedback cycles by choosing affected tests. Use it to discuss CI optimization, validating its heuristics against the project's dependency graph and failure-reporting needs.
- [Backend APIs: Constant evolution but tethered to the past](https://blog.thomasdurand.fr/story/2024-05-12-backend-api-tethered-to-the-past?issue=031) — Article · Topics: Testing
  **NeKI brief:** Examines how backend APIs accumulate compatibility constraints while continuing to evolve. Follow it when deciding whether a client-facing contract should preserve legacy shapes, introduce versioning, or migrate incrementally.
- [Craftsmanship & Consideration](https://www.david-smith.org/blog/2024/05/15/craftsmanship-and-consideration?issue=031) — Article · Topics: Testing
  **NeKI brief:** David Smith reflects on software craftsmanship and consideration for users and teammates. Use it as engineering-practice perspective that complements, but does not replace, concrete accessibility, quality, or review standards.
- [新的辅助功能](https://www.apple.com.cn/newsroom/2024/05/apple-announces-new-accessibility-features-including-eye-tracking) — Article · Topics: Accessibility
  **NeKI brief:** Uses 新的辅助功能 as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 31](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-031)

- Published: `2024-05-13T12:02:47.849Z`

**Topics:** AI Development · Composable Architecture · Developer Community & Business · Objective-C & Cocoa · Swift · SwiftUI

**Selected links:**
- [Converting Local LLMs to Core ML Models - How to Use 🤗 Exporters](https://zenn.dev/shu223/articles/coreml-exporters) — Article · Topics: AI Development · Dependency Injection · Xcode
  **NeKI brief:** Introduces exporting machine-learning models for Core ML, with attention to conversion tooling and deployment constraints. Use it to understand an end-to-end model-export workflow, verifying supported operators and runtime requirements for the target device.
- [How to train your first machine learning model and run it inside your iOS app via CoreML](https://krausefx.com/blog/how-to-train-your-first-machine-learning-model-and-run-it-inside-your-ios-app-via-coreml?issue=031) — Article · Topics: AI Development · Developer Community & Business
  **NeKI brief:** Walks through training a first machine-learning model with Create ML and embedding it in an iOS app through Core ML. Follow it to understand the model-conversion, packaging, and on-device inference workflow.
- [Exporters](https://github.com/huggingface/exporters) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** Hugging Face Exporters converts trained models into deployment-oriented formats and artifacts. Follow it when an iOS ML pipeline needs a reproducible handoff from training output to Core ML or other runtime packaging.
- [Migrating from CocoaPods to Tuist at Playtomic](https://dev.to/playtomic/migrating-from-cocoapods-to-tuist-at-playtomic-26ed?issue=031) — Article · Topics: Architecture · Composable Architecture · Objective-C & Cocoa
  **NeKI brief:** Describes a production migration from CocoaPods to Tuist, including project-generation and dependency-management implications. Follow it when planning a build-system transition and identifying CI or target-configuration risks.
- [Turning AirPods into a Fitness Tracker to Fight Cancer](https://richarddas.com/blog/turning-airpods-into-fitness-trackers-to-fight-cancer?issue=031) — Article · Topics: AI Development
  **NeKI brief:** Describes an experimental health-research project using AirPods-derived signals for fitness or cancer-related analysis. Use it as interdisciplinary product and sensing context, not as validated medical guidance or a ready-made HealthKit design.
- [100 Push-Ups a Day Challenge](https://www.cancerresearchuk.org/get-involved/find-an-event/100-push-ups-a-day-challenge) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Provides contextual background on 100 Push-Ups a Day Challenge, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 30](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-030)

- Published: `2024-05-06T12:01:46.954Z`

**Topics:** Composable Architecture · Objective-C & Cocoa · Persistence & Synchronisation · Security & Privacy · Swift · SwiftData

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #30

**Selected links:**
- [Automerge Swift](https://github.com/automerge/automerge-swift) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** Automerge Swift brings CRDT-based document synchronization to Swift. Use it when offline-first collaboration requires mergeable edits and conflict resolution rather than last-write-wins persistence.
- [Solve Missing API declaration using required reason (ITMS-91053)](https://www.avanderlee.com/xcode/missing-api-declaration-required-reason-itms-91053?issue=030) — Article · Topics: Security & Privacy · Xcode
  **NeKI brief:** Explains how to diagnose Apple's required-reason API declaration warning during App Store submission. Follow it when auditing privacy manifests and release errors, checking the current required-reason categories and SDK guidance.
- [How to add a privacy manifest file to your app for required reason API usage?](https://www.donnywals.com/how-to-add-a-privacy-manifest-file-to-your-app-for-required-reason-api-usage?issue=030) — Tutorial · Topics: Graphics, Media & Games · Security & Privacy
  **NeKI brief:** Uses How to add a privacy manifest file to your app for required reason API usage? as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.
- [The Curious Case of Apple's Third-Party SDK List for Privacy Manifests](https://www.jessesquires.com/blog/2024/04/29/sdk-privacy-manifests?issue=030) — Tutorial · Topics: Graphics, Media & Games · Security & Privacy
  **NeKI brief:** Uses The Curious Case of Apple's Third-Party SDK List for Privacy Manifests as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.
- [Designing a Swift Library with Data-Race Safety](https://rhonabwy.com/2024/04/29/designing-a-swift-library-with-data-race-safety?issue=030) — Article · Topics: Security & Privacy · Swift
  **NeKI brief:** Discusses designing a Swift library whose public API remains safe under strict concurrency checking. Follow it when auditing Sendable constraints, isolation boundaries, and documentation obligations exposed to downstream package clients.
- [The Composable Architecture: My 3 Year Experience](https://rodschmidt.com/posts/composable-architecture-experience?issue=030) — Article · Topics: Architecture · Composable Architecture · Objective-C & Cocoa
  **NeKI brief:** A three-year TCA retrospective surfaces production trade-offs that API introductions omit, including architectural discipline and maintenance cost. Use it to evaluate long-lived team fit rather than reading it as a generic framework endorsement.
- [The Composable Architecture (TCA)](https://github.com/pointfreeco/swift-composable-architecture) — Source repository · Topics: Architecture · Composable Architecture · Objective-C & Cocoa
  **NeKI brief:** The Composable Architecture structures feature state, actions, reducers, dependencies, and tests around explicit unidirectional flow. Use the repository and migration material to evaluate operational trade-offs before adopting or upgrading TCA in a production app.
- [SwiftIO Playground Kit](https://madmachine.io/products/swiftio-playground-kit?issue=030) — Article · Topics: Swift · Testing
  **NeKI brief:** Uses SwiftIO Playground Kit as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 29](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-029)

- Published: `2024-04-29T12:02:14.611Z`

**Topics:** AI Development · Concurrency · Foundation & Data Formats · Objective-C & Cocoa · Swift · SwiftUI

**Selected links:**
- [MLX](https://github.com/ml-explore/mlx) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** MLX is Apple's research-oriented array and machine-learning framework for Apple Silicon, exposing unified CPU/GPU memory concepts. Useful for evaluating local model experiments outside a Python-only workflow.
- [Converting Codable Models To CSV](https://digitalbunker.dev/converting-codable-models-to-csv?issue=029) — Article · Topics: Developer Tools · Foundation & Data Formats · Swift
  **NeKI brief:** Shows mapping Codable models into CSV rows, including the column-order and value-conversion decisions serialization requires. Follow it when exporting Swift domain data for reports or interoperability rather than JSON APIs.
- [Dispatching to the Main thread with MainActor in Swift](https://www.donnywals.com/dispatching-to-the-main-thread-with-mainactor-in-swift?issue=029) — Article · Topics: Concurrency · Foundation & Data Formats · Swift
  **NeKI brief:** Compares dispatching work to the main actor with older main-queue patterns in Swift concurrency. Use it to clarify isolation boundaries and diagnostics, then adapt the examples to the project's strict-concurrency settings.
- [Content Margins in SwiftUI](https://swiftwithmajid.com/2024/04/23/content-margins-in-swiftui?issue=029) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows how SwiftUI content margins affect layout inside scrollable or container views. Use it to reason about spacing ownership and platform-specific defaults, verifying modifier availability and interaction in the target OS.
- [Initializing @MainActor type from a non-isolated context in Swift](https://augmentedcode.io/2024/04/22/initializing-mainactor-type-from-a-non-isolated-context-in-swift?issue=029) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains the isolation error that appears when constructing a MainActor type from a nonisolated context. Use it to reason about initialization boundaries and choose an explicit actor hop instead of weakening annotations.
- [How the Swift compiler knows that DispatchQueue.main implies @MainActor](https://oleb.net/2024/dispatchqueue-mainactor?issue=029) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains how the compiler recognizes `DispatchQueue.main` and infers `@MainActor` isolation. Use it to diagnose surprising concurrency diagnostics and understand when closure context preserves or loses main-actor guarantees.
- [OpenELM](https://huggingface.co/apple/OpenELM) — Article · Topics: AI Development
  **NeKI brief:** Apple's OpenELM model repository provides pretrained language-model artifacts and documentation for research use. Follow it when evaluating on-device language-model experiments, checking licenses, memory needs, and conversion paths before shipping anything.
- [Ferret-UI](https://arxiv.org/abs/2404.05719) — Article · Topics: AI Development
  **NeKI brief:** Ferret-UI studies grounded mobile-interface understanding with multimodal language models. Follow it for research context on extracting actionable UI structure from screenshots and interaction traces, distinct from ordinary OCR.

## [Issue 28](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-028)

- Published: `2024-04-22T12:30:52.866Z`

**Topics:** Composable Architecture · Concurrency · Core Data · Persistence & Synchronisation · Swift · SwiftData

**Selected links:**
- [SwiftIO Playground Kit](https://madmachine.io/products/swiftio-playground-kit?issue=028) — Article · Topics: Swift
  **NeKI brief:** Uses SwiftIO Playground Kit as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 27](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-027)

- Published: `2024-04-15T22:00:50.399Z`

**Topics:** AI Development · Persistence & Synchronisation · Spatial Computing · Swift · SwiftUI · Xcode

**Selected links:**
- [Ferret-UI: Grounded Mobile UI Understanding with Multimodal LLMs](https://arxiv.org/abs/2404.05719) — Article · Topics: AI Development · Objective-C & Cocoa
  **NeKI brief:** Ferret-UI studies grounded mobile-interface understanding with multimodal language models. Follow it for research context on extracting actionable UI structure from screenshots and interaction traces, distinct from ordinary OCR.
- [HandVector](https://github.com/XanderXu/HandVector) — Source repository · Topics: Developer Tools · Spatial Computing
  **NeKI brief:** HandVector provides hand-pose data structures and utilities for visionOS or spatial interaction experiments. Use it when prototyping gesture input and deciding how tracked joints should cross application boundaries.

## [Issue 26](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-026)

- Published: `2024-04-08T22:00:36.243Z`

**Topics:** Apple Platform Ecosystem · Objective-C & Cocoa · Spatial Computing · Swift · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #26

**Selected links:**
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Community & Business · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.
- [Let's VisionOS 2024](https://letsvisionos24.swiftgg.team/en) — Article · Topics: AI Development · Spatial Computing · Swift
  **NeKI brief:** Let’s VisionOS 2024 is a Beijing event focused on visionOS and Apple-platform development. Use it to find historical conference material and community perspectives, not as current API documentation or a direct implementation tutorial.
- [Swift Server Workgroup](https://www.swift.org/sswg) — Article · Topics: Cross-Platform & Web · Swift
  **NeKI brief:** The Swift Server Workgroup coordinates ecosystem efforts for server-side Swift. Use it to discover supported libraries and governance context, not as an implementation reference.
- [Swift for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=sswg.swift-lang) — Article · Topics: Cross-Platform & Web · Swift
  **NeKI brief:** Provides the Swift language extension for Visual Studio Code. Follow it when setting up language-server completion, diagnostics, and package workflows outside Xcode, while validating debugger and SDK limitations separately.

## [Issue 25](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-025)

- Published: `2024-04-01T22:00:13.872Z`

**Topics:** App Distribution & Store Operations · Concurrency · Developer Community & Business · Spatial Computing · Swift · SwiftUI

**Selected links:**
- [Adwaita for Swift](https://github.com/AparokshaUI/adwaita-swift) — Source repository · Topics: Apple Platform Ecosystem · Developer Community & Business · Swift
  **NeKI brief:** Adwaita for Swift applies SwiftUI-like declarative ideas to GTK-based Linux applications. Use it when assessing how much view composition can be shared across Apple and Linux UI targets.
- [XReality Zone](https://xreality.zone/en) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Provides contextual background on XReality Zone, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 24](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-024)

- Published: `2024-03-25T22:01:11.274Z`

**Topics:** Accessibility · Persistence & Synchronisation · Swift · SwiftData · SwiftUI · Xcode

**Selected links:**
- [Let's VisionOS 2024](https://letsvisionos24.swiftgg.team/en) — Article · Topics: Spatial Computing · Swift · SwiftData
  **NeKI brief:** Let’s VisionOS 2024 is a Beijing event focused on visionOS and Apple-platform development. Use it to find historical conference material and community perspectives, not as current API documentation or a direct implementation tutorial.

## [Issue 23](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-023)

- Published: `2024-03-18T22:00:43.468Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Security & Privacy · Spatial Computing · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #23

**Selected links:**
- [OpenSwiftUI](https://github.com/OpenSwiftUIProject/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** OpenSwiftUI is a community reimplementation useful for studying declarative view behavior and framework boundaries. Follow it for comparative exploration, not as a drop-in substitute for Apple's implementation guarantees.
- [Let's VisionOS](https://letsvisionos24.swiftgg.team/cn) — Article · Topics: Spatial Computing · Swift · SwiftData
  **NeKI brief:** Uses Let's VisionOS as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.

## [Issue 22](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-022)

- Published: `2024-03-11T22:00:11.596Z`

**Topics:** Graphics, Media & Games · Objective-C & Cocoa · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Selected links:**
- [strict concurrency for global variables](https://github.com/apple/swift-evolution/blob/main/proposals/0412-strict-concurrency-for-global-variables.md) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** The strict-concurrency proposal addresses global-variable isolation and data-race diagnostics. Follow it when auditing shared mutable state and deciding which globals need actor isolation, Sendable wrappers, or removal.

## [Issue 21](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-021)

- Published: `2024-03-04T22:00:16.297Z`

**Topics:** Architecture · Composable Architecture · Concurrency · Objective-C & Cocoa · Spatial Computing · Swift

**Selected links:**
- [SnapshotPreviews](https://github.com/EmergeTools/SnapshotPreviews-iOS) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** SnapshotPreviews-iOS provides a UIKit-oriented snapshot workflow for preview-like visual verification. Use it when UIKit screens need deterministic image comparisons alongside SwiftUI preview coverage.

## [Issue 20](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-020)

- Published: `2024-02-26T22:00:30.721Z`

**Topics:** Core Data · Persistence & Synchronisation · Security & Privacy · Swift · SwiftData · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #20

**Selected links:**
- [release process](https://forums.swift.org/t/swift-6-0-release-process/70220) — Article · Topics: Developer Community & Business · Objective-C & Cocoa · Swift
  **NeKI brief:** post. This link is retained as a technical reading lead for Apple-platform development.

## [Issue 19](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-019)

- Published: `2024-02-19T22:00:33.358Z`

**Topics:** Accessibility · Observation & State Management · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Selected links:**
- [Swift Algorithms](https://github.com/apple/swift-algorithms) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Swift Algorithms packages focused sequence and collection operations that complement the standard library. Follow it when a transformation is common enough to reuse but specific enough not to justify an app-local implementation.

## [Issue 18](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-018)

- Published: `2024-02-05T22:00:25.061Z`

**Topics:** App Intents & System Surfaces · Macros & Metaprogramming · Observation & State Management · Spatial Computing · Swift · SwiftUI

**Selected links:**
- [XReality Zone](https://xreality.zone/en) — Article · Topics: Spatial Computing
  **NeKI brief:** Provides contextual background on XReality Zone, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 17](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-017)

- Published: `2024-01-29T22:00:15.485Z`

**Topics:** CI/CD & Automation · Observation & State Management · Spatial Computing · Swift · SwiftUI · Testing

**Selected links:**
- [官网](https://letsvisionos24.swiftgg.team/cn/index.html) — Article · Topics: Cross-Platform & Web · Spatial Computing · Swift
  **NeKI brief:** Uses 官网 as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.
- [official website](https://letsvisionos24.swiftgg.team/en) — Article · Topics: Spatial Computing · Swift
  **NeKI brief:** Let’s VisionOS 2024 is a Beijing event focused on visionOS and Apple-platform development. Use it to find historical conference material and community perspectives, not as current API documentation or a direct implementation tutorial.

## [Issue 16](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-016)

- Published: `2024-01-22T22:00:38.257Z`

**Topics:** App Distribution & Store Operations · Core Data · Persistence & Synchronisation · Spatial Computing · Swift · SwiftData

**Selected links:**
- [Let's visionOS 2024](https://letsvisionos24.swiftgg.team/en) — Article · Topics: Developer Community & Business · Objective-C & Cocoa · Swift
  **NeKI brief:** Let’s VisionOS 2024 is a Beijing event focused on visionOS and Apple-platform development. Use it to find historical conference material and community perspectives, not as current API documentation or a direct implementation tutorial.

## [Issue 15](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-015)

- Published: `2024-01-15T22:00:34.609Z`

**Topics:** Core Data · Graphics, Media & Games · Observation & State Management · Persistence & Synchronisation · Spatial Computing · Swift

**Selected links:**
- [Flora Damiano](https://www.behance.net/FloraDamiano) — Article · Topics: Macros & Metaprogramming · Observation & State Management · Swift
  **NeKI brief:** Flora Damiano's portfolio showcases visual and interaction design work. Use it as a design reference when discussing visual language, illustration, and product presentation rather than as an engineering source.

## [Issue 14](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-014)

- Published: `2024-01-08T22:00:24.366Z`

**Topics:** Core Data · Developer Tools · Performance · Persistence & Synchronisation · Swift · SwiftData

**NeKI brief:** Reviews iOS 17.3 beta boot-loop risk and Apple Vision Pro launch concerns, then covers Core Data relationships, SwiftData pending changes, AnyView performance, and Stable Diffusion in Swift. Use it to balance platform stability with ambitious data and ML features.

## [Issue 13](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-013)

- Published: `2024-01-01T22:00:14.862Z`

**Topics:** Performance · Persistence & Synchronisation · Swift · SwiftData · SwiftUI · Systems Programming

**NeKI brief:** Summarizes 2023's standout posts and the author's blog evolution, with technical coverage of Swift-C++ interoperability, AsyncPhoto, App Store distribution, and compiler type-inference performance. Follow it for retrospective priorities and concrete examples of Swift optimization boundaries.

## [Issue 12](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-012)

- Published: `2023-12-25T22:00:09.856Z`

**Topics:** Objective-C & Cocoa · Observation & State Management · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Selected links:**
- [Build Your First App with SwiftUI and SwiftData](https://www.hackingwithswift.com/articles/263/build-your-first-app-with-swiftui-and-swiftdata) — Article · Topics: Swift · SwiftData · SwiftUI
  **NeKI brief:** Walks through a complete SwiftUI and SwiftData app, connecting model declaration, queries, and view updates. Use it as a baseline for checking persistence wiring before introducing custom architecture.
- [How to Play Spatial Video On iOS 17.2](https://xreality.zone/zh/posts/how-to-play-spatial-video-on-ios-17-2) — Tutorial · Topics: Developer Community & Business · Graphics, Media & Games · Swift
  **NeKI brief:** Demonstrates playing spatial video on iOS 17.2 and discusses the media and device prerequisites involved. Use it to investigate immersive-video playback paths while verifying format support and availability against current Apple APIs.
- [Quick Search with SwiftUI Searchable](https://danielsaidi.com/blog/2023/12/20/quick-search-with-swiftui-searchable) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Shows a compact searchable SwiftUI flow with query state and filtering. Follow it when adding search to a list and deciding where debouncing, predicate construction, or empty-query behavior belongs.
- [SwiftData Deleting Data](https://useyourloaf.com/blog/swiftdata-deleting-data) — Article · Topics: Graphics, Media & Games · Swift · SwiftData
  **NeKI brief:** Explains SwiftData deletion semantics and the need to mutate the model context deliberately. Use it when implementing destructive actions, save timing, and UI refresh behavior around removed objects.
- [Integrating Haptic Feedback In SwiftUI Projects](https://serialcoder.dev/text-tutorials/swiftui/integrating-haptic-feedback-in-swiftui-projects) — Tutorial · Topics: Swift · SwiftData · SwiftUI
  **NeKI brief:** Shows how to trigger haptic feedback from SwiftUI interactions by bridging to the appropriate UIKit feedback generators. Follow it when adding tactile confirmation while keeping feedback timing, accessibility, and device capability checks explicit.

## [Issue 11](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-011)

- Published: `2023-12-18T22:00:30.856Z`

**Topics:** AI Development · Apple Platform Ecosystem · Cross-Platform & Web · Objective-C & Cocoa · Swift · Testing

**Selected links:**
- [Testing network calls using URLProtocol](https://arturgruchala.com/testing-network-calls-using) — Article · Topics: Cross-Platform & Web · Swift · Testing
  **NeKI brief:** Uses URLProtocol interception to test network calls without a live server. Follow it when isolating request construction, response decoding, and error handling in deterministic XCTest cases.
- [Mobile UI testing with Maestro (Swift version)](https://paul-samuels.com/blog/2023/12/13/mobile-ui-testing-with-maestro-swift) — Article · Topics: AI Development · Swift · Testing
  **NeKI brief:** Introduces Maestro-based mobile UI testing for Swift applications, using declarative flows to exercise screens and interactions. Use it when comparing black-box coverage and setup cost with XCTest or XCUITest in a CI pipeline.
- [Mastering the ‘Final’ Keyword in Swift: A Comprehensive Guide for Optimized Coding](https://holyswift.app/mastering-the-final-keyword-in-swift-a-comprehensive-guide-for-optimized-coding) — Article · Topics: Swift
  **NeKI brief:** Explains Swift's final keyword, including dispatch and inheritance implications. Follow it when deciding whether sealing classes or members can clarify design intent or enable optimization, while measuring behavior instead of applying final mechanically.
- [In-Depth Guide to iCloud Documents: Fundamental Setup and File Operations](https://itnext.io/in-depth-guide-to-icloud-documents-fundamental-setup-and-file-operations-62cc4d9610de) — Article
  **NeKI brief:** Walks through iCloud document setup and file operations, including coordination around cloud-backed URLs. Use it to reason about NSFileCoordinator, ubiquitous-item state, conflict handling, and lifecycle errors in a document-based app.
- [Should you add final to all your Swift classes?](https://samwize.com/2023/12/15/should-you-add-final-to-all-your-swift-classes) — Article · Topics: Swift
  **NeKI brief:** Examines the trade-offs of marking Swift classes final, including dispatch, inheritance, and API design. Useful for making intentional extensibility decisions rather than applying final mechanically.

## [Issue 10](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-010)

- Published: `2023-12-11T22:00:36.607Z`

**Topics:** Macros & Metaprogramming · Objective-C & Cocoa · Spatial Computing · Swift · SwiftUI · Xcode

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #10

**Selected links:**
- [Distributing a Swift Macro using CocoaPods](https://www.polpiella.dev/cocoapods-swift-macros) — Article · Topics: Macros & Metaprogramming · Objective-C & Cocoa · Swift
  **NeKI brief:** Details distributing a Swift macro through CocoaPods, including packaging constraints for compiler plugins. Use it when a macro package must support consumers outside SwiftPM and the distribution model changes build integration.
- [SFSafariViewController in SwiftUI: Open webpages in-app](https://www.avanderlee.com/swiftui/sfsafariviewcontroller-open-webpages-in-app) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Wraps SFSafariViewController in UIViewControllerRepresentable so SwiftUI can present an authenticated, in-app browser while retaining Safari's security model. Useful when a web flow should not leave the app context.
- [Injecting code in result builders](https://trycombine.com/posts/an-example-of-using-arbitrary-code-in-result-builders) — Article · Topics: Combine & Reactive Programming · Dependency Injection
  **NeKI brief:** Demonstrates injecting arbitrary code into result builders and explains how builder transformation rules affect control flow. Use it when designing custom DSLs and checking whether generated component structure remains readable and type-checkable.
- [Introduction to Kotlin for Swift developers - protocols, extensions & generics](https://tanaschita.com/20231205-kotlin-for-swift-developers-part-3) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Compares Kotlin and Swift through protocols, extensions, and generics. Follow it when onboarding a developer across both ecosystems and identifying which language concepts transfer directly versus those that require different type-system or runtime assumptions.
- [series of tutorials](https://tanaschita.com/tags/beyond-ios) — Tutorial · Topics: Swift
  **NeKI brief:** Uses series of tutorials as a practical reference for Apple-platform development, surfacing implementation constraints and workflow trade-offs worth checking before applying the idea in production code.
- [From viewWillAppear to viewIsAppearing - Perfecting Your iOS View Transitions](https://ohmyswift.com/blog/2023/12/01/from-viewwillappear-to-viewisappearing-perfecting-your-ios-view-transitions) — Article · Topics: Swift
  **NeKI brief:** Explains the transition from viewWillAppear to viewIsAppearing and the timing differences relevant to layout and appearance updates. Follow it when modernizing UIKit lifecycle code that depends on final geometry or trait state.

## [Issue 9](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-009)

- Published: `2023-12-03T22:00:35.768Z`

**Topics:** Concurrency · macOS & AppKit · Maps & Location · Observation & State Management · Swift · SwiftUI

**Selected links:**
- [Using Observation framework outside of SwiftUI](https://nilcoalescing.com/blog/ObservationFrameworkOutsideOfSwiftUI) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Uses withObservationTracking to observe selected properties of an @Observable class without requiring a SwiftUI view. It demonstrates a focused bridge for model, service, or test code that needs change notifications without broad invalidation.
- [Know your tools](https://khorbushko.github.io/article/2023/11/26/Know-your-tools.html) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Surveys the everyday tools and diagnostics that support Swift development and debugging. Use it as a checklist for improving feedback loops around builds, source inspection, runtime logs, and repeatable project maintenance.
- [Mastering MapKit in SwiftUI. Basics](https://swiftwithmajid.com/2023/11/28/mastering-mapkit-in-swiftui-basics) — Article · Topics: Maps & Location · Swift · SwiftUI
  **NeKI brief:** Introduces MapKit's SwiftUI map composition and annotation model. Use it when moving from imperative map delegates to state-driven regions, content, and selection handling.
- [Exploring SwiftUI Link](https://kyleye.top/posts/explore-swiftui-link) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explores SwiftUI's Link view and how it composes destinations with declarative content. Follow it when deciding between system link behavior, explicit buttons, and custom navigation while preserving platform semantics and accessibility.
- [Create an AsyncStream from withObservationTracking() function](https://nilcoalescing.com/blog/AsyncStreamFromWithObservationTrackingFunc) — Article · Topics: Apple Platform Ecosystem · Concurrency · Swift
  **NeKI brief:** Builds an AsyncStream from withObservationTracking to bridge observation changes into async sequences. Follow it when an async consumer needs cancellation-aware updates from an observation-based model.
- [Apple’s use of AppKit, Catalyst, Swift and SwiftUI in macOS Sonoma](https://blog.timac.org/2023/1128-state-of-appkit-catalyst-swift-swiftui-mac) — Article · Topics: macOS & AppKit · Swift · SwiftUI
  **NeKI brief:** Surveys AppKit, Catalyst, Swift, and SwiftUI capabilities on macOS, highlighting interoperability boundaries. Useful for choosing a platform strategy when an app spans native macOS and shared UI code.
- [Create Your Own Step Counter SwiftUI App in 5 Minutes](https://holyswift.app/create-your-own-step-counter-swiftui-app-in-5-minutes) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a small step-counter app in SwiftUI, connecting motion-related data with observable view state. Use it to trace permission, sensor, and update-flow concerns before extracting production-grade health or fitness architecture.
- [107: 好，买了，破费](https://weakself.dev/episodes/107) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Provides contextual background on 107: 好，买了，破费, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 8](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-008)

- Published: `2023-11-27T22:10:19.997Z`

**Topics:** macOS & AppKit · Objective-C & Cocoa · Product Design · Spatial Computing · Swift · SwiftUI

**Selected links:**
- [Using Swift SDKs to cross-compile Swift packages to Linux](https://www.polpiella.dev/swift-sdks) — Article · Topics: Product Design · Swift · Swift Package Manager
  **NeKI brief:** Explains using Swift SDKs to cross-compile packages for Linux and other targets. Use it when separating SDK availability from compiler compatibility in a multi-platform Swift package pipeline.
- [Checking Out Assistive Access](https://www.swiftjectivec.com/assisstive-access-on-ios-swift) — Article · Topics: AI Development · Swift
  **NeKI brief:** Introduces Assistive Access on iOS and the design constraints it creates for simplified experiences. Follow it when reviewing whether an app's navigation, controls, and content remain usable in an accessibility-focused system mode.
- [Swift JSON/Model Library Research](https://juejin.cn/post/7303741790674731045) — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa · Swift
  **NeKI brief:** Researches Swift JSON and model libraries, comparing approaches to decoding, mapping, and model generation. Use it as an ecosystem survey before selecting a serialization dependency, then verify maintenance, performance, and API compatibility directly.
- [完蛋！我被 OpenAI 新闻包围了！](https://justinyan.me/post/5835) — Article · Topics: AI Development · Spatial Computing
  **NeKI brief:** Reflects on the rapid flow of OpenAI news and surrounding developer-platform changes. Use it as ecosystem context for separating durable technical capabilities from announcement-driven assumptions before planning an Apple app integration.

## [Issue 7](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-007)

- Published: `2023-11-20T22:20:48.455Z`

**Topics:** AI Development · Developer Tools · Graphics, Media & Games · Macros & Metaprogramming · Swift · SwiftUI

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #7

**Selected links:**
- [Debugging SwiftUI views: what caused that change?](https://www.avanderlee.com/swiftui/debugging-swiftui-views) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Shows techniques for identifying which state change caused a SwiftUI view update. Follow it when body recomputation is surprising and you need instrumentation before optimizing layout or observation.
- [Introducing Inferno: Metal shaders for SwiftUI](https://www.hackingwithswift.com/articles/262/introducing-inferno-metal-shaders-for-swiftui) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Introduces Inferno's Metal shader effects for SwiftUI and the API boundary between declarative views and GPU code. Follow it when evaluating shader-driven visuals, performance, and fallback behavior.
- [Inferno](https://github.com/twostraws/Inferno) — Source repository · Topics: Developer Tools · Graphics, Media & Games · Swift
  **NeKI brief:** Inferno is a SwiftUI-focused learning and example repository from Paul Hudson. Useful as a code-reading route for modern view composition, provided examples are checked against the target SDK.
- [creating custom shaders](https://www.youtube.com/watch?v=EgzWwgRpUuw) — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Builds Metal shaders for SwiftUI effects including recoloring, animated gradients, waves, loupe distortion, and custom transitions. The examples show how fragment shaders receive view-relative data and drive GPU-rendered visual changes.
- [Shader course](https://www.hackingwithswift.com/plus/advanced-swiftui/how-to-create-metal-shaders-for-swiftui-part-1) — Tutorial · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Introduces a course workflow for creating Metal shaders used by SwiftUI, from shader functions to view integration. Use it to structure GPU-effect experiments while keeping parameter flow, performance, and fallback behavior testable.
- [Macro Bonanza](https://www.pointfree.co/blog/posts/121-macro-bonanza) — Article · Topics: Macros & Metaprogramming · Performance · Swift
  **NeKI brief:** Surveys Swift macro capabilities through concrete generation examples. Use it to compare attached and freestanding macro designs before introducing generated declarations into a production module.
- [Questions about the data to create LLMs for embeddings](https://rhonabwy.com/2023/11/15/questions-about-the-data-to-create-llms-for-embeddings) — Article · Topics: AI Development · Architecture · Swift
  **NeKI brief:** Raises practical questions about collecting and preparing data for embedding-oriented language models. Follow it when designing retrieval datasets and evaluating provenance, chunking, quality, and privacy rather than treating embeddings as a drop-in search feature.
- [ObservationBP](https://github.com/winddpan/ObservationBP) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** ObservationBP back-ports Swift's Observation model for projects that cannot yet use the native deployment baseline. Follow it when weighing compatibility against maintenance and behavioral differences from the current framework implementation.

## [Issue 6](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-006)

- Published: `2023-11-13T22:20:44.462Z`

**Topics:** Composable Architecture · Performance · Spatial Computing · Swift · SwiftUI · Systems Programming

**Selected links:**
- [PEP 730 – Adding iOS as a supported platform](https://peps.python.org/pep-0730) — Article · Topics: App Distribution & Store Operations · Architecture · Objective-C & Cocoa
  **NeKI brief:** PEP 730 proposes adding iOS as a supported Python platform and outlines packaging and runtime considerations. Follow it when evaluating Python components in an iOS toolchain, distinguishing language support from native framework and App Store constraints.
- [The Complete Guide to JSON Web Tokens (JWT) Authentication in iOS](https://azamsharp.com/2023/11/07/complete-guide-jwt-authentication.html) — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** Walks through JWT authentication concepts and an iOS client integration path. Use it to review token storage, request authorization, refresh handling, and expiry failure modes before shipping a networked app.
- [Let's xrOS](https://github.com/XRealityZone/Let-us-xrOS) — Source repository · Topics: Developer Tools
  **NeKI brief:** Let-us-xrOS collects examples and learning material for visionOS development. Use it as a practical discovery route for spatial APIs and project structure, then verify deployment requirements and framework behavior against Apple's documentation.
- [Maintaining Seamless Compatibility with Apple and LLVM Compiler Technology](https://www.guardsquare.com/blog/maintaining-seamless-compatibility-with-apple-llvm-compiler-technology) — Article · Topics: Performance · Systems Programming
  **NeKI brief:** Discusses maintaining compatibility with Apple's LLVM-based compiler technology across toolchain changes. Follow it when assessing compiler-sensitive build or protection tooling and planning validation across Xcode, SDK, and optimization updates.
- [report](https://www.macrumors.com/2023/11/07/apple-engineers-ios-18-bug-fix-focus) — Article · Topics: Performance
  **NeKI brief:** Reports on Apple's effort to focus iOS 18 development on bug fixes and performance. Use it as historical release context when interpreting stability work, while relying on official release notes and current SDK behavior for decisions.
- [XReality Zone](https://xreality.zone/en) — Article · Topics: Developer Community & Business
  **NeKI brief:** Provides contextual background on XReality Zone, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.

## [Issue 5](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-005)

- Published: `2023-11-06T22:30:15.675Z`

**Topics:** App Distribution & Store Operations · Foundation & Data Formats · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Selected links:**
- [The Absolute Minimum Every Software Developer Must Know About Unicode in 2023 (Still No Excuses!)](https://tonsky.me/blog/unicode) — Article · Topics: Foundation & Data Formats · Swift · SwiftData
  **NeKI brief:** Explains Unicode fundamentals and common misconceptions that still cause text-processing bugs. Use it when reviewing Swift string handling, normalization, grapheme boundaries, and serialization across user-visible content and external systems.
- [https://github.com/thebrowsercompany/swift-winrt](https://github.com/thebrowsercompany/swift-winrt) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** On another interesting turn of events, the browser Arc, fully developed using the Swift language, released its Windows version this week. What makes it interesting is that the tools they used are fully open-source and available on GitHub. Why not take a look…
- [example](https://github.com/thebrowsercompany/windows-samples) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** Collects Windows sample projects that accompany experiments with Swift and WinRT interoperability. Follow it for concrete API-binding and build examples, while keeping platform-specific assumptions isolated from portable Swift package code.
- [Creating Shortcuts with App Intents](https://www.kodeco.com/40950083-creating-shortcuts-with-app-intents) — Article · Topics: App Distribution & Store Operations · App Intents & System Surfaces · Combine & Reactive Programming
  **NeKI brief:** Explains creating Shortcuts actions with App Intents and connecting typed app operations to system automation. Use it when exposing discoverable actions while checking entity modeling, parameter resolution, availability, and privacy boundaries.
- [2023 年每个软件开发者都必须知道的关于 Unicode 的最基本的知识（仍然不准找借口！）](https://blog.xinshijiededa.men/unicode) — Article · Topics: Foundation & Data Formats · Swift · SwiftData
  **NeKI brief:** Provides a Chinese-language treatment of Unicode basics and the pitfalls of assuming characters map directly to bytes or code points. Follow it as complementary reading when internationalized Swift text behavior needs careful validation.
- [Swift, meet WinRT](https://speakinginswift.substack.com/p/swift-meet-winrt) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Introduces Swift interoperation with Windows Runtime and the ABI concerns behind projecting WinRT APIs. Use it to understand cross-platform binding work and the boundary between generated Swift interfaces and platform-specific runtime contracts.
- [Promotional offers: Increase App Revenue using discounts](https://www.avanderlee.com/optimization/promotional-offers-increase-app-revenue-using-discounts) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Compares App Store promotional offer mechanisms and the eligibility or configuration work behind discounts. Useful for designing subscription promotions that are technically valid and measurable rather than merely changing displayed prices.
- [Advanced SwiftUI Animations – Part 7: PhaseAnimator](https://swiftui-lab.com/swiftui-animations-part7) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explores another advanced SwiftUI animation experiment, focusing on coordinated transitions and animatable state. Useful for understanding interpolation behavior beyond straightforward implicit animations.

## [Issue 4](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-004)

- Published: `2023-10-30T15:20:20.330Z`

**Topics:** Accessibility · Graphics, Media & Games · Objective-C & Cocoa · Performance · Swift · SwiftUI

**Selected links:**
- [A Comprehensive Guide to App Accessibility](https://getstream.io/blog/app-accessibility-guide) — Article · Topics: Accessibility · Graphics, Media & Games · Performance
  **NeKI brief:** Presents an app accessibility guide spanning semantic labeling, contrast, and assistive-technology interaction. Use it as a broad review checklist before drilling into platform-specific VoiceOver or Dynamic Type fixes.
- [Introduction to Shaders in SwiftUI: Wave Effect](https://cindori.com/developer/swiftui-shaders-wave) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Builds a wave effect with SwiftUI shaders, showing how parameters flow from view state into a Metal function. Follow it when implementing GPU visuals while keeping animation inputs testable and bounded.
- [Preparing your App for VoiceOver: use Accessibility Label](https://www.createwithswift.com/preparing-your-app-for-voiceover-use-accessibility-label) — Article · Topics: Accessibility · Swift
  **NeKI brief:** Shows assigning concise accessibility labels that identify what an element does, rather than repeating visible decoration. The label becomes the stable VoiceOver-facing name used by navigation and UI-test queries.
- [Domenico De Luca](https://www.createwithswift.com/author/domenicodeluca) — Article · Topics: Accessibility · Swift
  **NeKI brief:** Domenico De Luca's author page collects accessibility-focused Apple-platform articles. Use it as a route to related implementation material, but open individual posts before relying on a specific API or design recommendation.
- [Using Core Bluetooth to estimate distance](https://buildersbox.corp-sansan.com/entry/2023/08/04/120104) — Article · Topics: Accessibility
  **NeKI brief:** Explores estimating distance with Core Bluetooth signal data, including the limitations of treating RSSI as a precise measurement. Follow it when prototyping proximity features and communicating uncertainty in the UI.
- [Swift on Server Tour](https://blog.kevinzhow.com/posts/why-swift-on-server/zh) — Article · Topics: Swift
  **NeKI brief:** Introduces the rationale and ecosystem behind Swift on the server, including framework and deployment considerations. Follow it when comparing server-side Swift with other stacks and separating language reuse from operational maturity.
- [Mastering TipKit: Basics](https://itnext.io/mastering-tipkit-basics-dcccfdbc9927) — Article
  **NeKI brief:** Introduces TipKit's core model for defining, displaying, and controlling contextual tips in an app. Useful when planning discoverability prompts with eligibility rules and dismissals instead of ad hoc overlays.

## [Issue 3](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-003)

- Published: `2023-10-23T22:30:20.902Z`

**Topics:** Graphics, Media & Games · Macros & Metaprogramming · Personal Essays · Swift · SwiftUI · Testing

**Sections:** Fatbobman's Swift Weekly · Fatbobman's Swift Weekly #3

**Selected links:**
- [SwiftSyntax](https://github.com/apple/swift-syntax) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SwiftSyntax provides the parsing and syntax-tree APIs behind Swift source tooling and macros. Use it as the canonical implementation route when a project must inspect or generate Swift code structurally.
- [Running Stable Diffusion with Core ML on iOS smoothly](https://zenn.dev/shu223/articles/coreml-stable-diffusion) — Article · Topics: Graphics, Media & Games · Personal Essays
  **NeKI brief:** Describes running Stable Diffusion with Core ML on iOS and the optimization constraints involved in local inference. Use it to investigate model conversion, memory pressure, and device performance before adopting generative image features.
- [Apple’s use of Swift and SwiftUI in iOS 17](https://blog.timac.org/2023/1019-state-of-swift-and-swiftui-ios17) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Reviews Swift and SwiftUI changes around iOS 17 with implementation context. Use it to orient migration work and identify which new APIs affect deployment targets or existing view architecture.
- [On Launching your Indie App: Part 1](https://www.swiftjectivec.com/on-launching-your-indie-app) — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Swift
  **NeKI brief:** Reflects on launching an independent app, including product scope, marketing, and release realities. Use it as practitioner context when planning an indie product beyond implementation alone.
- [Being a good citizen in the land of SwiftSyntax](https://www.pointfree.co/blog/posts/116-being-a-good-citizen-in-the-land-of-swiftsyntax) — Article · Topics: Swift
  **NeKI brief:** Explains how SwiftSyntax-based tools should coexist with the compiler ecosystem and its conventions. Follow it when building source transforms that need stable parsing, diagnostics, and respectful package integration.
- [discussion](https://forums.swift.org/t/macro-adoption-concerns-around-swiftsyntax/66588) — Article · Topics: Macros & Metaprogramming · Swift
  **NeKI brief:** Discusses SwiftSyntax adoption concerns around macro development, including dependency size and version coupling. Useful when deciding whether a macro's build and maintenance costs fit a project.
- [On Launching your Indie App: Part 2](https://www.swiftjectivec.com/on-launching-your-indie-app-part-2) — Article · Topics: Swift
  **NeKI brief:** Continues a practical account of launching an indie app, covering product and distribution decisions beyond implementation. Follow it when planning release operations and recognizing the non-code constraints that shape a sustainable app launch.

## [Issue 2](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-002)

- Published: `2023-10-16T22:30:04.937Z`

**Topics:** Core Data · Persistence & Synchronisation · Spatial Computing · Swift · SwiftData · Xcode

**Sections:** Weekly Comment · Originals · Recent Selections

**Selected links:**
- [Working With XcodeKit <> SwiftLeeds](https://digitalbunker.dev/swift-leeds-working-with-xcodekit) — Article · Topics: Spatial Computing · Swift · Xcode
  **NeKI brief:** Shows integrating XcodeKit source-editor extensions through `XCSourceEditorCommand`. Follow it when automating source transformations inside Xcode and deciding which editor context, selection, and completion behavior the extension must handle.
- [Interoperability: Swift’s Super Power](https://speakinginswift.substack.com/p/interoperability-swifts-super-power) — Article · Topics: Foundation & Data Formats · Swift · Xcode
  **NeKI brief:** A Speaking in Swift essay explores interoperability as one of Swift's defining strengths. Follow it for community perspective on bridging and adoption, then verify compiler, ABI, and framework specifics independently.
- [ObservationBP](https://github.com/onevcat/ObservationBP) — Source repository · Topics: Developer Tools · Performance
  **NeKI brief:** ObservationBP back-ports Swift's Observation model for projects with an older deployment baseline. Use it to examine compatibility trade-offs and implementation differences before choosing a back-port over native Observation or another state-management approach.
- [Deep Understanding of Observation - Principles, Back Porting, and Performance](https://onevcat.com/2023/08/observation-framework) — Article · Topics: Core Data · Performance · Persistence & Synchronisation
  **NeKI brief:** Explains Observation's principles, back-porting approaches, and performance implications. Follow it when migrating from older observation mechanisms and deciding where registrar-driven tracking improves update precision without obscuring model ownership.
- [Designing for spatial computing: from iOS and iPadOS to visionOS](https://www.createwithswift.com/designing-for-visionos-shifting-from-ios-and-ipados) — Article · Topics: Spatial Computing · Swift
  **NeKI brief:** Discusses adapting interface design from iOS and iPadOS to visionOS, including spatial context and interaction expectations. Use it when assessing which existing layouts can transfer and where a dedicated spatial composition is required.

## [Issue 1](https://weekly.fatbobman.com/p/fatbobmans-swift-weekly-001)

- Published: `2023-10-09T14:00:25.178Z`

**Topics:** Core Data · Objective-C & Cocoa · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** New Beginning · Originals · Recent Selections

**Selected links:**
- [Using Core Data and Swift Data side by side](https://www.polpiella.dev/core-data-and-swift-data) — Article · Topics: Core Data · Swift · SwiftData
  **NeKI brief:** Compares running Core Data and SwiftData side by side, focusing on model and persistence boundaries during migration. Follow it when incrementally adopting SwiftData without rewriting an established store all at once.
- [SwiftDataKit](https://github.com/fatbobman/SwiftDataKit) — Source repository · Topics: Core Data · Swift · SwiftData
  **NeKI brief:** SwiftDataKit exposes lower-level Core Data access for SwiftData-backed models. Use it when a migration needs framework escape hatches, persistent-history operations, or APIs not surfaced by SwiftData alone.
- [Thinking in SwiftUI (2023)](https://www.objc.io/books/thinking-in-swiftui) — Article · Topics: Core Data · Swift · SwiftUI
  **NeKI brief:** Thinking in SwiftUI teaches the framework's state, identity, layout, and rendering mental models. Use it when a recurring SwiftUI bug indicates a conceptual mismatch rather than an isolated API issue.
- [Demystifying AttributeGraph Behind SwiftUI](https://kyleye.top/posts/demystify-attributegraph-1) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Investigates SwiftUI update behavior through AttributeGraph internals and debugging observations. Use it to form performance hypotheses about dependency propagation, while treating the implementation details as private and version-sensitive rather than supported API.
- [How async/await works internally in Swift](https://swiftrocks.com/how-async-await-works-internally-in-swift) — Tutorial · Topics: Concurrency · Developer Community & Business · Swift
  **NeKI brief:** Explains how Swift async/await is implemented internally through continuations, tasks, and runtime scheduling. Follow it to build a mental model for suspension and overhead, while keeping implementation details distinct from supported concurrency APIs.
- [此处](https://objccn.io/products/thinking-in-swiftui-2023) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** This Chinese-language product page presents the 2023 edition of Thinking in SwiftUI. Use it to discover translated book material and scope, while relying on the book or current Apple documentation for detailed guidance.
- [OpenSwiftUI](https://github.com/Kyle-Ye/OpenSwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Kyle Ye's OpenSwiftUI work offers a research implementation for studying SwiftUI and AttributeGraph-like behavior. Follow it for comparative experiments and internals-oriented learning, not as a compatibility promise for production Apple-platform code.
- [Advanced SwiftUI Animations – Part 6: CustomAnimation](https://swiftui-lab.com/swiftui-animations-part6) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Explores advanced SwiftUI animation composition and transition timing through concrete experiments. Useful for understanding phase, interpolation, and coordination limits beyond basic withAnimation calls.
- [iPhone 15 Pro / Apple Vision Pro 上的空间视频，到底是什么？](https://xreality.zone/zh/posts/what-is-spatial-video-on-iphone-15-pro-and-apple-vision-pro) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Introduces spatial video captured on iPhone 15 Pro and viewed on Apple Vision Pro, covering the format's stereoscopic intent. Use it to orient media-pipeline decisions while validating capture, playback, and conversion support in current frameworks.
- [XRealityZone](https://xreality.zone/en) — Tutorial · Topics: Developer Community & Business
  **NeKI brief:** Provides contextual background on XReality Zone, useful for understanding the surrounding product, policy, or ecosystem issue before drawing technical or business conclusions.
- [摸鱼周报](https://github.com/zhangferry/iOSWeeklyLearning) — Source repository · Topics: Developer Tools
  **NeKI brief:** iOSWeeklyLearning organizes Chinese iOS learning notes and project links in a repository. Follow it as a community discovery index, then verify each linked technical source and its currency before applying an implementation pattern.
- [【详细攻略】用英国公司注册苹果开发者账号](https://blog.imjp.uk/uk-apple-dev) — Article · Topics: Concurrency
  **NeKI brief:** Describes registering an Apple Developer account through a UK company structure. Use it only as administrative context when evaluating account setup; verify current enrollment, identity, tax, and legal requirements with Apple and relevant authorities.
- [如何开设英国公司](https://blog.imjp.uk/uk-company) — Article
  **NeKI brief:** Explains practical considerations for establishing a UK company, included as an indie-developer business resource. Treat it as jurisdiction-specific background and verify all legal, tax, and banking details with current professional advice.
- [如何注册 Wise 企业账号](https://blog.imjp.uk/wise-bank) — Article
  **NeKI brief:** Discusses setting up a Wise business account in the context of running an international company. Use it as anecdotal operational guidance only, checking eligibility, fees, compliance, and current terms directly with Wise.
