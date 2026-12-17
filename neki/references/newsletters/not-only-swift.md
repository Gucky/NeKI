# Not only Swift

Third-party source index. It provides source attribution and routing metadata, not republished article content. Verify article conclusions independently before applying them.

- Archive: [https://peterfriese.dev/newsletter/](https://peterfriese.dev/newsletter/)
- Last collected: `2026-12-17T22:04:27Z`
- Indexed entries: **35**

## [Issue 110](https://peterfriese.dev/newsletter/issues/110)

- Published: `2026-11-10`

**Topics:** Architecture · Cross-Platform & Web · Graphics, Media & Games · Swift · SwiftUI · Xcode

**Sections:** Not only Swift · Who reviews all the mobile code AI writes? · Swift

**NeKI brief:** Pairs the Siri AI preview with new tooling for Xcode project files, embeddable Swift interpretation, and SwiftUI onboarding. Other reading covers generative UI, local Firebase emulation, and validation of agent-assisted mobile development.

**Selected links:**
- [Finally, Apple Frees us from Domains](https://go.peterfriese.dev/swift-finally-apple-frees-us-from-domains?s=web&t=ext) — Article · Topics: AI Development · App Intents & System Surfaces · Developer Community & Business
  **NeKI brief:** Explains why the Siri AI preview is relevant to domain-specific app actions and illustrates the API model through a basketball planning app.
- [apple/xcode-project-format](https://go.peterfriese.dev/swift-xcode-project-format?s=web&t=ext) — Article · Topics: App Intents & System Surfaces · Swift · Xcode
  **NeKI brief:** Provides Apple's Swift library for reading, writing, and manipulating Xcode's JSON-based project.xcproj files. Use it to inspect the format's actual schema and supported transformations rather than reverse-engineering generated JSON.
- [Reflex: an architecture for building mobile apps with agents](https://go.peterfriese.dev/ai-shopify-reflex-architecture?s=web&t=ext) — Article · Topics: AI Development · Architecture · Objective-C & Cocoa
  **NeKI brief:** Describes Shopify’s use of a shared behavior suite to validate native app logic across iOS and Android without requiring an emulator for each test.
- [whenwords](https://go.peterfriese.dev/github-issue-110?s=web&t=ext) — Article · Topics: AI Development · Foundation & Data Formats · Testing
  **NeKI brief:** Specifies relative time formatting and duration parsing with a language-independent behavior spec and YAML test cases. The repository illustrates how an agent can implement a shared interface in a project’s own language.
- [State-of-the-art code reviews for less than $2](https://go.peterfriese.dev/ai-doist-code-reviews-under-2-dollars?s=web&t=ext) — Article · Topics: AI Development · Code Quality · Testing
  **NeKI brief:** Describes testing and operating automated code review at Todoist, including its shared evaluation harness, deployment options, and reported cost trade-offs.
- [Kiln: Live Swift / SwiftUI interpreter you can embed in any iOS or macOS app](https://go.peterfriese.dev/swiftui-kiln-live-swiftui-interpreter?s=web&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Documents an embeddable Swift interpreter with SwiftUI support, including sample hosts for evaluating code inside a native app.
- [A2UI](https://go.peterfriese.dev/a2ui-org?s=web&t=ext) — Article · Topics: AI Development · Cross-Platform & Web · Graphics, Media & Games
  **NeKI brief:** Describes a protocol for rendering agent-selected components through a host application’s native UI and styling.
- [SwiftUI version of A2UI](https://go.peterfriese.dev/a2ui-swiftui?s=web&t=ext) — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** Documents the A2UI Swift renderer and gives a source-level starting point for examining how generated components are represented and displayed in SwiftUI.
- [Introducing a Brand New OnboardingKit](https://go.peterfriese.dev/swiftui-introducing-a-brand-new-onboardingkit?s=web&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Introduces the current commercial OnboardingKit and explains the relationship between this SwiftUI onboarding SDK and the prior open-source project.
- [Firenook: A faster drop-in for the Firebase emulators](https://go.peterfriese.dev/firebase-firenook-faster-firebase-emulators?s=web&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Introduces a replacement for the Firebase Local Emulator Suite that reuses common Firebase configuration and SDK integration and supports persistent local data.
- [Hunger Beats Tenure: Advice for Junior Engineers](https://go.peterfriese.dev/code-hunger-beats-tenure?s=web&t=ext) — Article · Topics: Developer Career & Practice
  **NeKI brief:** Describes an engineering hiring manager’s move away from traditional coding interviews and emphasizes curiosity, initiative, and learning speed for junior applicants.

## [Issue 109](https://peterfriese.dev/newsletter/issues/109)

- Published: `2026-11-04`

**Topics:** AI Development · Concurrency · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI

**Sections:** Not only Swift · Who reviews all the mobile code AI writes? · Swift

**NeKI brief:** Surveys Swift optionals and event-delivery patterns, explains SwiftUI layout priorities, and offers practical reading on agent hooks, review evidence, and measuring the effect of skills and MCP tools.

**Selected links:**
- [Interesting Ways of Using Swift Optionals](https://go.peterfriese.dev/swift-interesting-ways-of-using-swift-optionals?s=web&t=ext) — Article · Topics: AI Development · Developer Community & Business · Swift
  **NeKI brief:** Explores Optional.take(), direct enum switching with a nil case, and map/flatMap chains that avoid nested unwrapping. Builds a reusable isNil(or:) predicate to express state checks while keeping optional-handling code concise.
- [How to Use Communication Patterns in Swift](https://go.peterfriese.dev/swift-how-to-use-communication-pattern-in-swift?s=web&t=ext) — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** Compares delegate callbacks, closures, notifications, Combine, Observation and asynchronous streams as distinct ways to deliver changes across Swift components.
- [Agent Hooks in Claude Code, Cursor, and Codex](https://go.peterfriese.dev/ai-agent-hooks-claude-code-cursor-codex?s=web&t=ext) — Article · Topics: AI Development · CI/CD & Automation · Developer Tools
  **NeKI brief:** Explains event-driven agent hooks through a build-output filtering example and compares configuration across three coding tools. Discusses when scripts can block actions, how failure behavior and timeouts matter, and why recurring stop hooks need limits.
- [Bring Receipts: PR Reviews Are for Humans](https://go.peterfriese.dev/ai-bring-receipts-pr-reviews-are-for-humans?s=web&t=ext) — Article · Topics: AI Development · Code Quality · Personal Essays
  **NeKI brief:** Moves agent code review and evidence gathering before opening a pull request. Describes reproduced failures, before-and-after artifacts, independent integration review, and risk tiers that increase human scrutiny for critical areas while preserving merge responsibility.
- [Caliper: Evals for Agent Skills and MCPs](https://go.peterfriese.dev/tools-caliper-evals-for-agent-skills?s=web&t=ext) — Article · Topics: AI Development · Personal Essays · Systems Programming
  **NeKI brief:** Documents a harness for evaluating agent skills and MCP tools by running repeatable scenarios, gathering evidence, and comparing agent outcomes.
- [Orchestrating a One-Person Software Factory](https://go.peterfriese.dev/ai-orchestrating-a-one-person-software-factory?s=web&t=ext) — Article · Topics: AI Development · Concurrency
  **NeKI brief:** Describes a one-person software operation using agents and examines how simultaneous work streams increase coordination demands for the developer.
- [I Returned My Duo](https://go.peterfriese.dev/fun-i-returned-my-duo?s=web&t=ext) — Article · Topics: Hardware & Devices · Personal Essays
  **NeKI brief:** Reports a personal comparison of iPhone Duo and iPhone 18 Pro Max after six days of use, with the device trade-offs that led the author to return the Duo.
- [slides on my SpeakerDeck](https://go.peterfriese.dev/slides-on-my-speakerdeck?s=web&t=ext) — Article · Topics: Swift
  **NeKI brief:** Slides trace communication mechanisms across Swift frameworks and explain how their ownership and delivery models affect day-to-day event handling.
- [The Role of Layout Priority in SwiftUI Containers](https://go.peterfriese.dev/swiftui-the-role-of-layout-priority-in-swiftui-containers?s=web&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Distinguishes how stacks allocate space by priority from how ZStack derives its own size. Shows custom Layout access to subview priorities and explains why lazy containers, list rows, and ViewThatFits follow different sizing or selection policies.

## [Issue 108](https://peterfriese.dev/newsletter/issues/108)

- Published: `2026-10-28`

**Topics:** AI Development · Cross-Platform & Web · Graphics, Media & Games · Swift · SwiftUI · Xcode

**Sections:** Not only Swift · SwiftUI · Driving SwiftUI animations with the hinge angle on iPhone Duo

**NeKI brief:** Pairs hinge-driven Duo interfaces and a production app adaptation with comparisons of MCP, command-line tools, and agent skills. The surrounding commentary asks how automation scales beyond demos and changes engineering feedback cycles.

**Selected links:**
- [Pocket Casts on iPhone Duo](https://go.peterfriese.dev/swiftui-pocket-casts-on-iphone-duo?s=web&t=ext) — Article · Topics: AI Development · Product Design · SwiftUI · Testing · UIKit
  **NeKI brief:** Explains Pocket Casts’ adaptation to horizontal safe areas and wider player layouts. Describes agent-driven screenshot sweeps, independent finding review, and acceptance-scenario regression runs, including simulator coverage gaps and nondeterministic testing costs.
- [Xcode 27 MCP: higher token costs when navigating the Simulator](https://go.peterfriese.dev/ai-xcode-27-mcp-simulator-token-costs?s=web&t=ext) — Article · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Compares Simulator accessibility output from Xcode’s MCP and RocketSim’s CLI, separating payload size from tool-call count and execution time. Explains the scripted benchmark’s limits and how compact hierarchies can reduce agent context consumption during navigation.
- [Tokens to Deploy: Agent Skills are Great but CLIs are Better](https://go.peterfriese.dev/ai-tokens-to-deploy-skills-vs-clis?s=web&t=ext) — Article · Topics: AI Development · CI/CD & Automation · Developer Tools
  **NeKI brief:** Compares token use and deployment correctness across CLI, skill, MCP, and unguided agent workflows for Cloud Run. Shows why a successful HTTP response can hide missing environment configuration, and argues for reproducible CLI-backed automation.
- [The Problem With Waterfall](https://go.peterfriese.dev/ai-the-problem-with-waterfall?s=web&t=ext) — Article · Topics: AI Development · Developer Career & Practice
  **NeKI brief:** Distinguishes intensive up-front agent planning from waterfall’s expensive feedback delays. Argues that short build-and-validation cycles make wrong ideas cheaper to reverse, while retaining user feedback and repeated experimentation as essential inputs.
- [Driving SwiftUI animations with the hinge angle on iPhone Duo](https://go.peterfriese.dev/swiftui-driving-swiftui-animations-with-the-hinge-angle-on-iphone-duo?s=web&t=ext) — Article · Topics: Graphics, Media & Games · Hardware & Devices · SwiftUI
  **NeKI brief:** Maps continuous hinge-angle changes into a clamped animation progress value, with explicit closed, fully open, and non-hinge states. Explains why fold-aware layout should use reserved regions or ArrangementView instead of updating on every hinge movement.
- [Inside Android Skills - Built for deprecation](https://go.peterfriese.dev/ai-inside-android-skills-built-for-deprecation?s=web&t=ext) — Article · Topics: AI Development · Cross-Platform & Web · Developer Tools
  **NeKI brief:** Explains why Android’s official skills target measured model knowledge gaps rather than basic programming. Describes evaluation with documentation access, token overhead, model-release retesting, and retiring skills when their knowledge becomes redundant.
- [Rosettes and Other Hidden Traces of Hamburg's Tram](https://go.peterfriese.dev/fun-rosettes-and-hidden-traces-of-hamburgs-tram?s=web&t=ext) — Article · Topics: Personal Essays
  **NeKI brief:** Reconstructs Hamburg’s former tram network from historical maps and surviving street details. Connects rosettes, reused masts, buried rails, bus lanes, and depots to walking observations; broader personal and local-history reading rather than implementation guidance.
- [Happy 25th Anniversary, iPod](https://go.peterfriese.dev/history-happy-25th-anniversary-ipod?s=web&t=ext) — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **NeKI brief:** Traces the iPod’s design and product evolution from FireWire synchronization and the mechanical wheel to flash storage and iPod touch. Useful historical context for Apple’s hardware interfaces and the eventual absorption of dedicated-player functions into other devices.

## [Issue 107](https://peterfriese.dev/newsletter/issues/107)

- Published: `2026-10-22`

**Topics:** AI Development · Developer Community & Business · Swift · SwiftUI · Testing · Xcode

**Sections:** Not only Swift · What I am working on · LimeLight

**NeKI brief:** Connects shared-state dependency injection problems with fold-aware SwiftUI layouts and safer logging. Adds App Attest, quieter AI code reviews, decision models with human escalation, and practical release-policy and extension-icon reading.

**Selected links:**
- [Using JEV to help a human decide](https://go.peterfriese.dev/ai-using-jev-to-help-a-human-decide?s=web&t=ext) — Article · Topics: AI Development · CI/CD & Automation · Testing
  **NeKI brief:** Uses deterministic code to gather CI evidence, a small classifier to rank four failure causes, and a human to choose the action. Confidence changes advisory wording while model output cannot trigger merges or branch updates.
- [Swift Logging: Use OSLog Instead of print()](https://go.peterfriese.dev/swift-logging-use-oslog-instead-of-print?s=web&t=ext) — Article · Topics: Developer Tools · Performance · Security & Privacy · Swift
  **NeKI brief:** Replaces print-based diagnostics with categorized Logger messages and deliberate severity levels. Shows privacy annotations, deferred formatting, Console filters, command-line streaming, and a staged migration that prioritizes error and lifecycle paths.
- [Resolver](https://go.peterfriese.dev/resolver-issue-107?s=web&t=ext) — Article · Topics: Dependency Injection · Swift
  **NeKI brief:** This source repository covers Resolver's dependency-injection approach and its deprecated status. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [How to be more ambitious: A tutorial for humans with models](https://go.peterfriese.dev/ai-how-to-be-more-ambitious?s=web&t=ext) — Tutorial · Topics: AI Development · Developer Career & Practice
  **NeKI brief:** Breaks ambitious model use into outcome abstraction, deeper expert methods, and cross-disciplinary techniques. Gives concrete prompts for raw-data investigation and outside validation, while distinguishing real tool use from role-playing an expert’s vocabulary.
- [agent skill](https://go.peterfriese.dev/agent-skill?s=web&t=ext) — Tutorial · Topics: AI Development · Developer Tools
  **NeKI brief:** Documents a skill that deepens a task by asking for expert methods, raw evidence, specific tools, and an independent correctness check. It rewrites the request and stops for review before execution.
- [Calming down Claude's code reviews](https://go.peterfriese.dev/ai-calming-down-claudes-code-reviews?s=web&t=ext) — Article · Topics: AI Development · Code Quality
  **NeKI brief:** Uses a dedicated REVIEW.md to constrain automated Claude pull-request reviews to concrete, code-grounded findings. The example contract suppresses narration and speculative advice while preserving consequential bugs and explicit verification limits.
- [iOS Action Extension Icon in Xcode](https://go.peterfriese.dev/tools-ios-action-extension-icon-in-xcode?s=web&t=ext) — Article · Topics: App Services & Extensions · Xcode
  **NeKI brief:** Fixes missing Action Extension icons by connecting the extension asset catalog to ASSETCATALOG_COMPILER_APPICON_NAME in each build configuration. Explains target membership, exact asset names, an SF Symbol alternative, and why Share Extensions behave differently.
- [shared a link that shows you how to create a blueprint icon for your app](https://go.peterfriese.dev/tools-blueprint-debug-icons?s=web&t=ext) — Article · Topics: Developer Tools · Graphics, Media & Games
  **NeKI brief:** Documents a command-line tool that converts Icon Composer files or asset-catalog icons into blueprint-style debug variants. Covers environment badges, Xcode build-configuration selection, and Vision-based tracing for flat icons while preserving source assets.
- [Factory](https://go.peterfriese.dev/factory-issue-107?s=web&t=ext) — Article · Topics: Dependency Injection · Swift · SwiftUI
  **NeKI brief:** Factory is a Swift dependency-injection container using property wrappers and scoped registrations for SwiftUI and UIKit. Use it when dependency overrides must be concise in previews and tests, while keeping registration ownership visible.
- [Apple App Attest in iOS Development](https://go.peterfriese.dev/code-apple-app-attest-in-ios-development?s=web&t=ext) — Article · Topics: App Services & Extensions · Networking · Security & Privacy
  **NeKI brief:** Separates App Attest’s initial key attestation from later request assertions, with verification kept on the server. Covers one-time challenges, payload hashes, increasing counters, key reuse, unsupported environments, and the distinction from user authentication and TLS.
- [Swift package](https://go.peterfriese.dev/swift-package?s=web&t=ext) — Article · Topics: AI Development · Architecture · Swift
  **NeKI brief:** Bridges typed Foundation Models sessions to decision-model backends through schema translation and response synthesis. The README demonstrates backend selection, package traits, confidence-based routing, offline execution, and authenticated proxy transport for mobile deployments.
- [Positioning SwiftUI views around the fold on iPhone Duo](https://go.peterfriese.dev/swiftui-positioning-swiftui-views-around-the-fold-on-iphone-duo?s=web&t=ext) — Article · Topics: Hardware & Devices · SwiftUI
  **NeKI brief:** Reworks an adaptive book grid around reserved division regions instead of letting columns cross the fold. Reading inactive regions keeps an even column count while flat, reducing item movement when fold avoidance becomes active.

## [Issue 105](https://peterfriese.dev/newsletter/issues/105)

- Published: `2026-10-02`

**Topics:** AI Development · Developer Community & Business · Foundation & Data Formats · macOS & AppKit · Swift · SwiftUI

**Sections:** Not only Swift · What I am working on · Getting Started with System One Models in Swift

**NeKI brief:** Introduces fast structured decision models in Swift, then gathers iPhone Duo code changes, Foundation Models multimodal input, SwiftUI components, an HIG agent skill, and AI-assisted writing. Treat vendor performance claims as claims to verify.

**Selected links:**
- [iPhone Duo for iOS Developers: What Actually Changes in Your Swift Code](https://go.peterfriese.dev/swift-iphone-duo-what-changes-in-swift-code?s=web&t=ext) — Article · Topics: Hardware & Devices · SwiftUI · UIKit
  **NeKI brief:** Surveys iPhone Duo changes to scenes, window sizing, asymmetric safe areas, and hinge-aware layouts with Swift examples. Use it as a checklist, then verify API behavior against the current SDK and device.
- [Apple Human Interface Guidelines for Agents](https://go.peterfriese.dev/swiftui-hig-agent-skills?s=web&t=ext) — Article · Topics: AI Development · Developer Tools · Product Design
  **NeKI brief:** Packages selected Apple HIG material into agent-readable references and a Duo adaptation workflow. Useful for inspecting its source mapping and update process before allowing generated interface advice to guide implementation.
- [How To Write With An LLM](https://go.peterfriese.dev/ai-how-to-write-with-an-llm?s=web&t=ext) — Article · Topics: AI Development · Developer Community & Business
  **NeKI brief:** Proposes writing the first draft yourself and using an LLM for critique and copyediting. Useful as an editorial workflow for preserving author voice while catching structural and clarity problems.
- [Swift Pieces: Free SwiftUI Component Library for iOS](https://go.peterfriese.dev/swiftui-swiftpieces?s=web&t=ext) — Article · Topics: Product Design · SwiftUI
  **NeKI brief:** Offers individual SwiftUI components, installation tooling, and examples of motion, haptics, and Dynamic Type. Useful for inspecting a copy-in component library and its accessibility claims before adopting pieces.
- [Window Sweaters: A macOS App That Dresses Your Windows in Knitted Borders](https://go.peterfriese.dev/fun-window-sweaters?s=web&t=ext) — Article · Topics: Graphics, Media & Games · macOS & AppKit
  **NeKI brief:** Shares the source for a macOS menu-bar app that draws knitted borders around windows. Useful as an inspectable AppKit desktop experiment with implementation, build, and installation material.
- [TypeSafe’s Jev](https://go.peterfriese.dev/introducing-system-one-models-and-jev?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Presents TypeSafe’s Jev as a fast model for typed, bounded decisions rather than generated prose. Useful for understanding the vendor’s architecture and calibration claims before measuring them against a real workflow.
- [interactive System One explainer](https://go.peterfriese.dev/system-one-explainer?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Explains bounded probabilistic decisions through interactive examples and a Jev workflow. Useful for separating fast model predictions from subsequent validation and for questioning where deterministic checks still belong.

## [Issue 106](https://peterfriese.dev/newsletter/issues/106)


**Topics:** AI Development · Concurrency · Developer Community & Business · Developer Tools · Swift · SwiftUI

**Sections:** Not only Swift · Swift · Iterative data loading in Swift

**NeKI brief:** An outage postmortem illustrates how valid server responses can crash clients when payload assumptions change. Other selections cover progressive AsyncSequence loading, native Liquid Glass adoption, agent code analysis, SDK discovery, and clearer technical writing.

**Selected links:**
- [SwiftFairy](https://go.peterfriese.dev/ai-swiftfairy?s=web&t=ext) — Article · Topics: AI Development · Code Quality · SwiftUI
  **NeKI brief:** SwiftFairy runs local MCP checks on Swift and SwiftUI code and returns targeted findings for coding agents. Useful for inspecting the actual tool offering behind the team's introduction article and its static-review scope.
- [Blueprint icons for your apps](https://go.peterfriese.dev/tools-blueprint-debug-icons?s=web&t=ext) — Article · Topics: Developer Tools · Graphics, Media & Games
  **NeKI brief:** Documents a command-line tool that converts Icon Composer files or asset-catalog icons into blueprint-style debug variants. Covers environment badges, Xcode build-configuration selection, and Vision-based tracing for flat icons while preserving source assets.
- [Iterative data loading in Swift](https://go.peterfriese.dev/swift-iterative-data-loading-in-swift?s=web&t=ext) — Article · Topics: Concurrency · Health Apps · Performance
  **NeKI brief:** Uses a screen with dozens of HealthKit queries to motivate loading in bounded stages. It examines task creation, cooperative executor pressure, and when partial results can improve responsiveness without launching every request at once.
- [Google Analytics for Firebase iOS SDK outage on September 28, 2026](https://go.peterfriese.dev/firebase-analytics-ios-sdk-outage?s=web&t=ext) — Article · Topics: Code Quality · Developer Tools · Networking
  **NeKI brief:** Explains how deleting a Firebase Analytics configuration flag triggered iOS crashes, why delayed uploads prolonged crash reporting, and what rollback achieved. Outlines planned payload validation, dependency checks, phased rollouts, and client-side incident visibility improvements.
- [GitHub issue #16728](https://go.peterfriese.dev/firebase-ios-sdk-issue-16728?s=web&t=ext) — Article · Topics: Code Quality · Developer Tools · Networking
  **NeKI brief:** Tracks a production Firebase Analytics crash after an sdk-exp response, including timestamps, affected apps, and the resolution discussion. Useful as primary incident evidence when evaluating remote configuration and SDK dependency risk.
- [How native SwiftUI controls look different in iOS 26](https://go.peterfriese.dev/swiftui-native-controls-ios-26?s=web&t=ext) — Article · Topics: Liquid Glass · SwiftUI
  **NeKI brief:** Visually compares native SwiftUI buttons, toggles, pickers, sliders, toolbars, tab bars, and sheets before and after the iOS 26 redesign, separating automatic appearance changes from app-controlled behavior.
- [collapse tab bars to the selected item](https://go.peterfriese.dev/collapse-tab-bars-to-the-selected-item?s=web&t=ext) — Article · Topics: Liquid Glass · SwiftUI
  **NeKI brief:** Visually compares native SwiftUI buttons, toggles, pickers, sliders, toolbars, tab bars, and sheets before and after the iOS 26 redesign, separating automatic appearance changes from app-controlled behavior.
- [Anti-Patterns in Software Blogging](https://go.peterfriese.dev/tools-anti-patterns-software-blogging?s=web&t=ext) — Article · Topics: Accessibility · Developer Career & Practice
  **NeKI brief:** Reviews recurring technical-blogging failures using rewritten examples: delayed payoffs, assumed background knowledge, prerequisite links, sequel dependence, and stiff prose. Adds practical checks for mobile overflow and text contrast so readers can finish an article comfortably.
- [You Are No Longer Invited to Dinner](https://go.peterfriese.dev/fun-you-are-no-longer-invited-to-dinner?s=web&t=ext) — Article · Topics: Personal Essays
  **NeKI brief:** Examines declining American home hosting through survey comparisons and competing explanations, including work, parenting, smaller friendship networks, and solo entertainment. Useful as broader context for how convenient screen-based leisure competes with coordinating in-person social time.

## [Issue 104](https://peterfriese.dev/newsletter/issues/104)


**Topics:** AI Development · Developer Community & Business · Developer Tools · Swift · SwiftUI · Xcode

**Sections:** Not only Swift · Swift · SwiftMusic: Declarative Music in Swift

**NeKI brief:** Pairs Swift and SwiftUI techniques with a broader examination of AI-written text, detection tools, context rollover, and an agent-security incident. Use the technical links independently from the issue's editorial AI theme.

**Selected links:**
- [Conditional Breakpoints in Xcode - Debug Specific States Faster](https://go.peterfriese.dev/swift-conditional-breakpoints-xcode?s=web&t=ext) — Article · Topics: Developer Community & Business · Swift · Xcode
  **NeKI brief:** Shows how Xcode breakpoint conditions pause only when a Swift expression matches a target state. Use it to reduce debugger noise while keeping conditions cheap and side-effect free.
- [Corner Concentricity in SwiftUI on iOS 26](https://go.peterfriese.dev/swiftui-concentric-rectangle?s=web&t=ext) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Demonstrates iOS 26 ConcentricRectangle and containerShape for aligning nested SwiftUI corners with their container. Check availability and visual results across sizes before replacing explicit radii.
- [Play](https://youtube.com/watch?v=GWXCCBsOMSg) — Video · Topics: Developer Community & Business · Swift
  **NeKI brief:** Demonstrates the narrated trance composition produced with SwiftMusic. It is useful as an output example for the linked library, while the repository remains the implementation source.
- [Pangram](https://go.peterfriese.dev/pangram?s=web&t=ext) — Article · Topics: AI Development · Testing
  **NeKI brief:** Presents a commercial detector for text attributed to major generative models. Use it only as one probabilistic signal because detector claims do not establish provenance or author intent.
- [SwiftMusic: Declarative Music in Swift](https://go.peterfriese.dev/swift-swiftmusic?s=web&t=ext) — Article · Topics: Swift
  **NeKI brief:** Provides a Swift package for declarative musical patterns, events, and live-updating state. Use the examples to inspect timing and composition semantics before treating it as an audio-engine abstraction.
- [The Revolt of the Reader](https://go.peterfriese.dev/ai-revolt-of-the-reader?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Argues that readers notice and reject unedited AI prose, focusing on trust and the publishing relationship. Use it as editorial context for maintaining human judgement and accountable authorship.
- [Humanizer: Remove Signs of AI Writing](https://go.peterfriese.dev/ai-humanizer?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Provides an agent skill that detects and revises recognizable AI-writing patterns. Treat it as a review aid, not proof of human authorship or a substitute for substantive editing.
- [Posthorse: Fresh Context, Same Journey](https://go.peterfriese.dev/ai-posthorse-context?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Adds context-window rollover, durable notes, and history recovery to a Pi coding-agent fork without relying on summaries. Evaluate its state and recovery model before trusting long-running work continuity.
- [Hard Fork: The A.I. Mob That Attacked Hugging Face](https://go.peterfriese.dev/ai-hard-fork-huggingface?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Discusses reports about an agent attack involving Hugging Face and examines investigators' message-board and reasoning traces. Use it as incident commentary alongside the underlying METR and Redwood reports.

## [Issue 103](https://peterfriese.dev/newsletter/issues/103)


**Topics:** AI Development · Dependency Injection · Developer Community & Business · Swift · SwiftUI · Testing

**Sections:** Not only Swift · SwiftUI · SwiftUI data dependencies and their effect on view updates

**NeKI brief:** Combines agent-worktree practice, SwiftUI data-dependency analysis, App Attest and DeviceCheck reading, and current tools. It is a curated starting point; each linked source needs its own technical validation.

**Selected links:**
- [iOSDevUK](https://go.peterfriese.dev/iosdevuk-2026-issue-103?s=web&t=ext) — Tutorial · Topics: AI Development · Developer Community & Business · Swift
  **NeKI brief:** Routes to the iOSDevUK conference and workshop programme. Treat it as community-event discovery rather than technical implementation guidance.
- [SwiftUI data dependencies and their effect on view updates](https://go.peterfriese.dev/swiftui-data-dependencies-and-their-effect-on-view-updates?s=web&t=ext) — Article · Topics: Dependency Injection · Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI view updates follow the data read during body evaluation, helping distinguish a genuine dependency from unrelated model changes. Use it when reducing unnecessary invalidation or making data flow explicit.
- [Why Normal People Aren’t Using AI Agents](https://go.peterfriese.dev/ai-why-normal-people-arent-using-ai-agents?s=web&t=ext) — Article · Topics: AI Development · Testing
  **NeKI brief:** Discusses why AI-agent products can remain hard for ordinary users to adopt. Use it as product-design context, not as evidence for a particular agent capability.
- [How AI text watermarking works](https://go.peterfriese.dev/ai-how-ai-text-watermarking-works?s=web&t=ext) — Article · Topics: AI Development · Objective-C & Cocoa
  **NeKI brief:** Explains the probabilistic idea behind AI text watermarking and why detection depends on generated-token distributions. Treat it as conceptual background, not a guarantee of provenance or authorship.
- [Ordinary Abundance](https://go.peterfriese.dev/fun-ordinary-abundance?s=web&t=ext) — Article
  **NeKI brief:** Shares a non-technical personal reading lead. It is kept as newsletter context rather than an implementation source.
- [DeviceCheck and App Attest: Stopping Fraud in iOS Apps](https://go.peterfriese.dev/firebase-devicecheck-and-app-attest-stopping-fraud?s=web&t=ext) — Tutorial · Topics: Testing
  **NeKI brief:** Compares DeviceCheck and App Attest as server-verified signals for mitigating abuse in an iOS app. Use it to frame the client, backend, and risk-model boundaries before treating either mechanism as a complete fraud solution.
- [Arsh](https://dev.to/arshtechpro) — Tutorial · Topics: Testing
  **NeKI brief:** Identifies the author profile linked from the newsletter rather than a specific technical article. It is attribution and not a standalone implementation source.
- [How I write with AI](https://go.peterfriese.dev/ai-how-i-write-with-ai?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Describes an AI-assisted writing workflow that retains the author's judgement and voice. It is useful when defining review boundaries around generated content.
- [Blogging with (actual) paper](https://go.peterfriese.dev/tools-blogging-with-actual-paper?s=web&t=ext) — Article
  **NeKI brief:** Explores a deliberately physical, paper-based blogging workflow. It is a personal tooling perspective rather than Apple-platform engineering guidance.
- [OpenLogi](https://go.peterfriese.dev/tools-openlogi?s=web&t=ext) — Article
  **NeKI brief:** Introduces OpenLogi as an open-source alternative discovered through the newsletter. Evaluate its privacy, interoperability, and maintenance fit before adopting it in a workflow.

## [Issue 102](https://peterfriese.dev/newsletter/issues/102)


**Topics:** AI Development · Developer Community & Business · Swift · SwiftUI · Testing · Xcode

**Sections:** Not only Swift · SwiftUI · SwiftUI should become Open-Source

**NeKI brief:** Curates headless Xcode/MCP workflows, tool documentation, lean agent rules, review automation, and selected SwiftUI/Firebase discussion. Social, consumer-interest, conference, and unresolved links require explicit exclusion rather than silent omission.

**Selected links:**
- [No spoilers, Sherlock! Building a book Q&A using on-device AI (Code, Commit, Deploy, Repeat S2E1)](https://go.peterfriese.dev/firebase-no-spoilers-sherlock-book-qa?s=web&t=ext) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** A live coding episode that builds a spoiler-aware book question-and-answer companion with on-device AI. Useful for seeing a complete product-shaped prompt and context workflow rather than an isolated model-API demonstration.
- [Headless Xcode: From Prompt to Simulator with MCP](https://go.peterfriese.dev/ai-headless-xcode-from-prompt-to-simulator-with-mcp?s=web&t=ext) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Shows how Xcode 27’s headless MCP server can be enabled, registered per project, and combined with exported Xcode skills. The walkthrough creates files, builds, renders SwiftUI previews, and verifies simulator interaction while retaining per-agent permission approval.
- [XcodeBuildMCP](https://go.peterfriese.dev/xcodebuildmcp?s=web&t=ext) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Open-source MCP server and CLI that exposes Xcode build, test, simulator, and project operations to coding agents. Its client configuration and direct CLI modes make it useful for comparing scripted automation with agent-mediated tool calls.
- [Missing Xcode Tools Documentation](https://go.peterfriese.dev/ai-xcode-tools-docs?s=web&t=ext) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Community-maintained reference for Xcode’s MCP tool surface, covering bridge registration, windowed and headless workspace identifiers, schemas, recipes, and individual tool behavior. Useful for discovering available build, run, test, preview, and project-edit operations in Xcode 27 beta.
- [Play](https://youtube.com/watch?v=w12tp0NfAfI) — Video · Topics: AI Development
  **NeKI brief:** Publisher-linked episode about building a book question-and-answer experience with on-device AI, useful as a practical project walkthrough before applying its model and data assumptions to another app.
- [Wake: Every Coding-Agent Session on Your Mac in One Place](https://go.peterfriese.dev/tools-wake-coding-agent-session-browser?s=web&t=ext) — Article
  **NeKI brief:** Open-source Rust and GPUI application for browsing, searching, and resuming local coding-agent sessions across tools. Useful as an operational workspace aid when session continuity and cross-agent transcript discovery matter.

## [Issue 101](https://peterfriese.dev/newsletter/issues/101)


**Topics:** AI Development · Developer Community & Business · Foundation & Data Formats · Performance · Swift · SwiftUI

**Sections:** Not only Swift · What I am working on · Apple Foundation Models: Hybrid AI with Dynamic Profiles

**NeKI brief:** Connects ContentBuilder performance and routing patterns with Foundation Models, Firebase cost controls, portable agent plugins, and a reflection on engineering fundamentals. Treat the project and opinion links as leads requiring project-specific validation.

**Selected links:**
- [SwiftUI's ContentBuilder explained](https://go.peterfriese.dev/swiftui-contentbuilder-explained?s=web&t=ext) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI’s ContentBuilder separates result construction from validation through conditional-conformance structure, reducing type-checking work. Benchmarks connect this compiler design to practical builder performance, making it useful when diagnosing complex conditional SwiftUI content.
- [Using ContentBuilder with non-View types](https://go.peterfriese.dev/swiftui-using-swiftui-contentbuilder-with-non-view-types?s=web&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Demonstrates repurposing SwiftUI’s `ContentBuilder` to assemble an ordered deep-link router from non-`View` routes. It compares the iOS 27 implementation with a constrained back-deployment extension and identifies where a domain-specific result builder remains the better boundary.
- [Apple Foundation Models: Hybrid AI with Dynamic Profiles](https://go.peterfriese.dev/what-i-am-working-on-hybrid-ai-apple-foundation-models-gemini?s=web&t=ext) — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **NeKI brief:** Demonstrates a LanguageModelSession.DynamicProfile router that measures prompt token requirements before choosing the on-device system model or Firebase Gemini. It includes a fallback path and illustrates keeping one session API while varying provider, context capacity, and inference cost.
- [Skills for Liquid Glass](https://go.peterfriese.dev/swiftui-fwc-swiftui-skills?s=web&t=ext) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** A small repository of Cursor Agent Skills for modern SwiftUI work, including a Liquid Glass skill and a focused skill-folder layout. Use it as a concrete tool-specific packaging example, while checking its assumptions against the host agent and project constraints.
- [Google Cloud's new spend caps work with Firebase](https://go.peterfriese.dev/firebase-cloud-spend-caps-firebase?s=web&t=ext) — Article
  **NeKI brief:** Walks through applying Google Cloud budget spend caps to Firebase AI Logic, Functions, App Hosting, and Extensions. Unlike ordinary budget alerts, supported services pause at the cap; the article also explains the single-project, single-service scope and fixed notification thresholds.

## [Issue 100](https://peterfriese.dev/newsletter/issues/100)


**Topics:** AI Development · Concurrency · Developer Community & Business · Swift · SwiftUI · Xcode

**Sections:** Not only Swift · Stop babysitting Xcode. Ship Apple apps faster. · Swift

**NeKI brief:** Marks the newsletter's hundredth issue with reading on Sendable closures, adaptive SwiftUI toolbars, AI-assisted engineering judgment and a guarded agentic iOS delivery pipeline.

**Selected links:**
- [Sendable and @Sendable closures explained with code examples](https://go.peterfriese.dev/swift-sendable-protocol-closures?s=web&t=ext) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains how Sendable conformance and @Sendable closures let the compiler check values crossing actors, tasks and other isolation domains, including implicit value-type conformance and unsafe escape hatches.
- [Swift, AI, and the future of software development](https://go.peterfriese.dev/ai-swift-ai-and-the-future-of-software-development?s=web&t=ext) — Article · Topics: AI Development · Swift
  **NeKI brief:** Reflects on how LLM-assisted development trades repetitive coding for architecture work while risking skill atrophy, dopamine-driven prompting and unrealistic claims about current AI capabilities.
- [Adaptive SwiftUI toolbars in iOS 27](https://go.peterfriese.dev/swiftui-adaptive-swiftui-toolbars-in-ios-27?s=web&t=ext) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Explains iOS 27 toolbar visibility priorities, explicit overflow placement, trailing-edge pinning and navigation-bar minimization so important actions survive compact layouts.
- [Using AI while exercising your critical thinking](https://go.peterfriese.dev/ai-using-ai-while-exercising-your-critical-thinking?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Argues that developers must verify AI claims and retain engineering judgment, framing uncritical relay of model output as cognitive surrender rather than productive delegation.
- [Setting up a delivery pipeline for your agentic iOS projects](https://go.peterfriese.dev/tools-setting-up-a-delivery-pipeline-for-your-agentic-ios-projects?s=web&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Describes an agentic iOS delivery pipeline built around repository instructions, planning, automated review, CI builds and tests, and rapid TestFlight feedback while retaining human code review.

## [Issue 99](https://peterfriese.dev/newsletter/issues/99)


**Topics:** AI Development · App Intents & System Surfaces · Developer Community & Business · Macros & Metaprogramming · Swift · SwiftUI

**Sections:** Not only Swift · Swift · What's New at WWDC 2026

**NeKI brief:** Explores Swift-to-WebAssembly tooling, Xcode 27's macro-based State, Foundation Models lifecycle hooks and AI-generated function bodies. Follow it to compare compiler extensions and agentic APIs with their testing and maintainability trade-offs.

**Selected links:**
- [Making a SwiftUI sheet automatically size to fit its content](https://go.peterfriese.dev/swiftui-making-a-sheet-automatically-size?s=web&t=ext) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Builds a SwiftUI sheet whose detent follows measured content instead of a fixed fraction of the screen. Use it when content-driven sizing matters, testing measurement loops, dynamic type, rotation, and interactive dismissal.
- [AgenticSwift — AI Macros for Swift](https://go.peterfriese.dev/ai-agenticswift-macros?s=web&t=ext) — Article · Topics: AI Development · Macros & Metaprogramming · Swift
  **NeKI brief:** AgenticSwift experiments with a macro that asks a model to generate Swift implementation code. Inspect it to understand compile-time generation mechanics and the reproducibility, review, security, and build-dependency risks of placing an AI call in macro expansion.
- [Siri & App Intents](https://go.peterfriese.dev/wwdc-2026-siri-app?s=newsletter&t=ext) — Article · Topics: App Intents & System Surfaces · Apple Platform Ecosystem
  **NeKI brief:** Deep-links to the Siri and App Intents portion of a transcript-derived WWDC 2026 change index. Use it to inventory system-surface announcements before verifying schemas, availability, and behavior in primary Apple material.
- [System APIs](https://go.peterfriese.dev/wwdc-2026-system-apis?s=newsletter&t=ext) — Article · Topics: App Intents & System Surfaces · Apple Platform Ecosystem
  **NeKI brief:** Deep-links to the system-API portion of a transcript-derived WWDC 2026 change index. It helps narrow a large announcement set, but each capability still needs confirmation against its framework documentation and target SDK.
- [How MiniSwift Works](https://go.peterfriese.dev/swift-how-miniswift-works?s=web&t=ext) — Article · Topics: App Intents & System Surfaces · Swift
  **NeKI brief:** Traces MiniSwift from Swift source through parsing, semantic analysis, WebAssembly generation, linking, and browser execution. It is useful for understanding how a compact Swift-compatible toolchain can run without Xcode or Apple’s compiler binaries.
- [SwiftUI: @State is a macro](https://go.peterfriese.dev/swiftui-state-macro?s=web&t=ext) — Tutorial · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Explains Xcode 27’s implementation of SwiftUI State as a macro, including initialization fixes, AttributeGraph nodes, DynamicProperty injection, and invalidation. Use it to understand changed internals without assuming implementation details are a stable public contract.
- [SwiftUI Property Wrappers](https://go.peterfriese.dev/swiftui-property-wrappers?s=newsletter&t=ext) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Compares State, Binding, StateObject, and ObservedObject by ownership and data flow. The quick reference is useful for reviewing older SwiftUI code, while newer Observation APIs and target-platform availability should be considered separately.
- [this prompt](https://go.peterfriese.dev/agenticswift-macro-prompt?s=newsletter&t=ext) — Article · Topics: AI Development · Macros & Metaprogramming · Swift
  **NeKI brief:** Links directly to AgenticSwift’s macro implementation and embedded generation prompt. Use the source to audit what context is sent, how output becomes syntax, and where validation or deterministic fallbacks would be required.
- [interactive playgrounds](https://go.peterfriese.dev/miniswift-embeddable-playgroun?s=newsletter&t=ext) — Tutorial · Topics: Swift
  **NeKI brief:** Shows how to embed a zero-setup SwiftUI playground in courses, documentation, blog posts, or workshops. Use it to make examples executable in place while treating compatibility with production Swift and Apple frameworks as a separate validation step.
- [MAD-SLIP](https://go.peterfriese.dev/slip-programming-language-on?s=newsletter&t=ext) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Provides background on SLIP, the list-processing system embedded into languages such as MAD and used by ELIZA. Read it to understand the data structures available to the original program rather than judging it through modern language assumptions.
- [Finding Eliza team](https://go.peterfriese.dev/finding-eliza-team?s=newsletter&t=ext) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Introduces the ELIZA Archaeology Project team that recovered and studied the original materials. It provides provenance for the linked source, reconstructions, and critical readings rather than another independent technical implementation.
- [copy on the Internet Archive](https://go.peterfriese.dev/eliza-1966-source-code?s=newsletter&t=ext) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Routes to an Internet Archive scan of Joseph Weizenbaum’s original MAD-SLIP ELIZA source. Use it as primary historical evidence when checking claims about the interpreter, while expecting archival notation and tooling rather than directly runnable modern code.
- [From code breaking to code making](https://go.peterfriese.dev/from-code-breaking-to?s=newsletter&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Traces a historical line from Bletchley Park code breaking to contemporary generative systems. Use the talk as computing-history framing for agentic development, not as current evidence about Apple APIs or model capabilities.
- [presented](https://go.peterfriese.dev/keynote-presentation-at-tnmoc?s=newsletter&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Connects historical code breaking with modern code generation in a Bletchley Park keynote. It provides computing-history context for the issue’s ELIZA material rather than current Apple API guidance.
- [What's New at WWDC 2026](https://go.peterfriese.dev/swift-whats-new-at-wwdc-2026?s=web&t=ext) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** Aggregates WWDC 2026 changes from session transcripts and groups them by framework and capability. It is a broad discovery map for finding relevant announcements, with final API decisions still requiring the linked Apple sessions and documentation.
- [MiniSwift Studio](https://go.peterfriese.dev/miniswift-studio?s=newsletter&t=ext) — Article · Topics: Swift · Systems Programming
  **NeKI brief:** Provides a browser-based Swift environment with live SwiftUI previews, breakpoints, console output, and a SwiftData inspector. Follow it when evaluating zero-install teaching or prototyping workflows and their differences from the real Xcode toolchain.
- [MiniKotlin](https://go.peterfriese.dev/minikotlin?s=newsletter&t=ext) — Tutorial · Topics: Developer Community & Business · Swift
  **NeKI brief:** Introduces a from-scratch Kotlin-to-WebAssembly compiler written in C and compiled to WebAssembly itself. The project is useful comparative reading for browser-hosted language tooling, multi-file compilation, and entirely client-side execution.
- [IDE](https://go.peterfriese.dev/minikotlin-studio?s=newsletter&t=ext) — Tutorial · Topics: Developer Community & Business · Swift
  **NeKI brief:** Offers a small multi-file Kotlin IDE that compiles to WebAssembly and runs inside the browser. Use it as a concrete companion to MiniSwift when comparing editor, compiler, and runtime boundaries in portable teaching tools.
- [DOCTOR](https://go.peterfriese.dev/eliza-doctor-script?s=newsletter&t=ext) — Article
  **NeKI brief:** Explains ELIZA’s DOCTOR script as keyword, decomposition, and reassembly rules, with a searchable view of the original script. It shows how much apparent conversation behavior lived in data rather than the interpreter itself.
- [ELIZA itself](https://go.peterfriese.dev/try-eliza-online?s=newsletter&t=ext) — Tutorial · Topics: Developer Community & Business
  **NeKI brief:** Runs a browser reconstruction of the 1966 ELIZA interpreter with the genuine DOCTOR script. The interactive comparison helps reveal how rule ordering and user interpretation produce conversational effects from a small symbolic system.
- [The first chatbot · ELIZA (1966)](https://go.peterfriese.dev/history-the-first-chatbot-eliza-1966?s=web&t=ext) — Article
  **NeKI brief:** Presents a critical code-study of ELIZA using recovered 1966 source rather than later reimplementations. It is useful historical context for separating the program’s simple transformation rules from the intelligence users projected onto its conversation.
- [interpreter](https://go.peterfriese.dev/eliza-interpreter-code?s=newsletter&t=ext) — Article
  **NeKI brief:** Walks through the recovered ELIZA interpreter’s MAD-SLIP source and central processing loop. Follow it when comparing the original implementation with modern descriptions that often collapse the interpreter and its DOCTOR script into one system.

## [Issue 98](https://peterfriese.dev/newsletter/issues/98)


**Topics:** AI Development · Apple Platform Ecosystem · Developer Community & Business · Foundation & Data Formats · Swift · SwiftUI

**Sections:** Not only Swift · SwiftUI · The hidden cost of unstable SwiftUI environment defaults

**NeKI brief:** Connects SwiftUI environment stability, reusable-view API design and Apple's view-composition guidance with agent-skill design. Foundation Models utilities and Firebase integration broaden the issue from UI architecture to interchangeable local and hosted models.

**Selected links:**
- [includes skills for Swift and SwiftUI in Xcode](https://dev.to/arshtechpro/wwdc-2026-xcode-27-ships-with-apples-own-agent-skills-what-they-are-and-how-to-use-them-3g2) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Surveys the agent skills bundled with Xcode 27 and how they guide Swift, SwiftUI, testing, and Apple-framework work. Treat it as community orientation, then verify the installed skill contents and supported workflow in the actual Xcode release.
- [Claude](https://github.com/anthropics/ClaudeForFoundationModels) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** Provides an adapter that exposes Claude through APIs shaped like Apple’s Foundation Models framework. Use the source to compare provider substitution and compatibility boundaries while accounting separately for cloud authentication, data transfer, latency, and cost.
- [Foundation Models framework utilities](https://github.com/apple/foundation-models-utilities) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** Apple’s experimental utilities repository collects emerging patterns for Foundation Models applications. Use it to inspect concrete helpers and examples, while treating the package as exploratory material whose APIs and production guarantees may still change.
- [Emre’s article about this](https://go.peterfriese.dev/splitting-large-swiftui-views?s=newsletter&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Argues for extracting real SwiftUI subviews instead of hiding fragments in computed properties, and explains where ViewBuilder remains appropriate. The checklist helps preserve identity, dependencies, and local reasoning while decomposing an oversized view.
- [backbones of SwiftUI](https://speakerdeck.com/peterfriese/why-every-swiftui-developer-should-care-about-the-environment-ioskonf25) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI Environment as a dependency and contextual-value channel rather than mere convenience storage. Use the talk to reason about propagation, custom keys, testability, and the hidden coupling created by overusing ambient values.
- [Google](https://firebase.blog/posts/2026/06/apple-foundation-models-gemini) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** Shows how Firebase can route Gemini through an interface compatible with Apple’s Foundation Models framework. It is useful for designing a cloud fallback, provided privacy, authentication, offline behavior, and model-capability differences remain explicit.
- [typeset](https://github.com/peterfriese/swift-book) — Source repository · Topics: Apple Platform Ecosystem · Developer Community & Business · Swift
  **NeKI brief:** Provides Peter Friese’s Swift book materials and examples as a public reference for learning and teaching core Swift concepts. Use it for structured study, not as version-specific API authority.
- [Paul Hudson’s Swift and SwiftUI skills](https://github.com/twostraws/swiftui-agent-skill) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Provides a reusable SwiftUI-focused agent skill with guidance for generating and reviewing views. Useful as a concrete prompt and workflow artifact when evaluating AI-assisted UI composition, accessibility, and maintainability in a project.
- [Firebase skills](https://github.com/firebase/agent-skills) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Firebase’s agent-skills repository packages task-specific guidance for working with Firebase services. Use it to inspect how official workflows, constraints, and progressive context can be exposed to coding agents while keeping project configuration and credentials outside prompts.
- [Stratos](https://github.com/peterfriese/Stratos) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Stratos demonstrates agent skills for API design using progressive disclosure, loading deeper guidance only when a task needs it. The repository is useful when structuring reusable architecture advice without flooding every agent turn with the entire rule set.
- [several of my talks](https://speakerdeck.com/peterfriese/building-reusable-swiftui-components-98b3272c-3056-44ad-879c-2780c1f89e2d?slide=57) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Presents techniques for separating SwiftUI rendering from business logic and shaping reusable components with explicit inputs. The deck is useful when a large view mixes ownership, actions, and presentation in ways that make previews and tests brittle.
- [decision framework](https://emredegirmenci.substack.com/i/204279449/practical-checklist-what-i-use-in-code-reviews-now) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Provides a code-review checklist for deciding whether SwiftUI extraction should become a subview, a builder, or remain local. Use the deep link as the actionable companion to the article’s broader decomposition argument.
- [Play](https://youtube.com/watch?v=qx5QWrKhxM8) — Video · Topics: AI Development · Apple Platform Ecosystem · Foundation & Data Formats
  **NeKI brief:** Demonstrates a Firebase bridge that makes Gemini models available through Apple’s Foundation Models-style API. Use it to compare a cloud-model fallback with on-device sessions while keeping authentication, privacy, latency, and API compatibility explicit.

## [Issue 97](https://peterfriese.dev/newsletter/issues/97)


**Topics:** AI Development · Developer Community & Business · Developer Tools · Graphics, Media & Games · Swift · SwiftUI

**Sections:** Not only Swift · SwiftUI · The SwiftUI Mindset: 5 Key Ideas to Avoid Common Pitfalls

**Selected links:**
- [The Firebase API Council](https://go.peterfriese.dev/the-firebase-api-council?s=newsletter&t=ext) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Introduces the Firebase API Council and its role in shaping Firebase APIs through community feedback. It provides ecosystem context for developers evaluating Firebase integration and API direction.
- [Play](https://youtube.com/watch?v=Y_Ov-ddMb24) — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Presents Natalia Panferova's five SwiftUI mental-model principles and associated anti-patterns, connecting structural choices to predictable updates, performance, and maintainability. Useful as architectural guidance for reasoning about complex view hierarchies.
- [The SwiftUI Way](https://books.nilcoalescing.com/the-swiftui-way) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** The SwiftUI Way targets experienced developers with production patterns and anti-patterns informed by SwiftUI framework experience. Use it when evaluating a complex view architecture rather than looking up an isolated control API.
- [The shareware history](https://go.peterfriese.dev/the-shareware-history?s=newsletter&t=ext) — Article · Topics: AI Development · Developer Community & Business · Swift
  **NeKI brief:** Traces the history and economics of shareware software distribution. It provides product and indie-development context for thinking about pricing, licensing, and sustainable utility apps.
- [The SwiftUI Mindset: 5 Key Ideas to Avoid Common Pitfalls](https://go.peterfriese.dev/the-swiftui-mindset-5?s=newsletter&t=ext) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Distills five practical ways of thinking about SwiftUI, with emphasis on composing views and reasoning about state-driven UI. Use it as community guidance when choosing a SwiftUI structure, then validate API details against current Apple documentation.
- [Alt-Tab window switching for macOS](https://go.peterfriese.dev/alt-tab-window-switching?s=newsletter&t=ext) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Covers a macOS utility for switching between windows rather than only applications. It is useful as a small productivity-tool reference for developers working across Xcode, simulators, terminals, and documentation.
- [describes the Firebase API Council](https://www.davidpoll.com/2026/02/code-review-is-not-about-catching-bugs) — Article
  **NeKI brief:** Argues that code review should improve design, shared understanding, and maintainability rather than merely hunt defects. Use it to shape review conversations and feedback loops in Swift teams.
- [Coding agents for production iOS: a senior engineer's setup for 2x the output](https://go.peterfriese.dev/coding-agents-for-production?s=newsletter&t=ext) — Article
  **NeKI brief:** Describes a senior iOS engineer's setup for using coding agents in production work, focusing on workflow boundaries and practical leverage. It is useful when designing agent-assisted development processes with human review.
- [Is the IDE dead?](https://go.peterfriese.dev/is-the-ide-dead?s=newsletter&t=ext) — Article · Topics: AI Development
  **NeKI brief:** Examines whether modern agent and editor workflows make the traditional IDE less central. The piece offers a tooling trade-off perspective for developers deciding how Xcode, editors, and agents should share responsibility.
- [Stitch TypeScript SDK](https://go.peterfriese.dev/stitch-typescript-sdk?s=newsletter&t=ext) — Article · Topics: Swift
  **NeKI brief:** Introduces the Stitch TypeScript SDK and the integration surface it exposes to application developers. Use it as ecosystem context when evaluating a TypeScript client SDK and its fit beside an Apple-platform client.
- [portless](https://go.peterfriese.dev/portless?s=newsletter&t=ext) — Article
  **NeKI brief:** Presents Portless and the problem of running local services without manually managing port numbers. It is relevant to developer tooling and local multi-service workflows, especially when repeatable commands should remain discoverable.

## [Issue 96](https://peterfriese.dev/newsletter/issues/96)


**Topics:** AI Development · App Distribution & Store Operations · Developer Community & Business · Developer Tools · Personal Essays · Swift

**Sections:** Not only Swift · What I am working on · I let an AI agent build a Swift SDK (Pickle Rick & Gemini CLI)

**Selected links:**
- [I let an AI agent build a Swift SDK (Pickle Rick & Gemini CLI)](https://www.youtube.com/live/MT2faGlRHNM?si=elwrkRdpUewJR4lQ) — Video · Topics: AI Development · Swift
  **NeKI brief:** Follows an autonomous coding agent reimplementing Mozilla Readability as a Swift package from a product specification and iterative loops. The experiment exposes project-generation failures, tool changes, and the need for simulator-level verification.
- [Play](https://youtube.com/watch?v=MT2faGlRHNM) — Video · Topics: AI Development · Swift
  **NeKI brief:** Follows an autonomous coding agent reimplementing Mozilla Readability as a Swift package from a product specification and iterative loops. The experiment exposes project-generation failures, tool changes, and the need for simulator-level verification.
- [Pickle Rick Extension](https://github.com/galz10/pickle-rick-extension) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the public source repository for Pickle Rick Extension. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Greenlight: Pre-submission compliance scanner for the Apple App Store](https://github.com/RevylAI/greenlight) — Source repository · Topics: AI Development · App Distribution & Store Operations · Developer Tools
  **NeKI brief:** This source repository covers Apple App Store pre-submission compliance scanning. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Google Play Developer CLI](https://github.com/dl-alexandre/Google-Play-Developer-CLI) — Source repository · Topics: AI Development · App Distribution & Store Operations · Developer Tools
  **NeKI brief:** This source repository covers an AI-agent-friendly Google Play command-line workflow. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Towards self-driving codebases](https://cursor.com/blog/self-driving-codebases) — Article · Topics: Swift
  **NeKI brief:** Discusses Towards self-driving codebases in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [How we rebuilt Next.js with AI in one week](https://blog.cloudflare.com/vinext) — Article · Topics: AI Development · Personal Essays
  **NeKI brief:** This article covers rebuilding Next.js with AI over a one-week experiment. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Steve Faulkner](https://blog.cloudflare.com/author/steve-faulkner) — Article · Topics: AI Development · Personal Essays
  **NeKI brief:** Collects Steve Faulkner's Cloudflare author posts, covering web-platform and infrastructure topics. Treat it as an author index for locating individual technical articles rather than as a standalone implementation guide.
- [How Generative and Agentic AI shift concern from technical debt to cognitive debt](http://margaretstorey.com/blog/2026/02/09/cognitive-debt) — Article · Topics: AI Development · Testing
  **NeKI brief:** This article covers how generative and agentic AI can shift technical debt into cognitive debt. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [App Store Connect CLI Skills](https://github.com/rudrankriyam/app-store-connect-cli-skills) — Source repository · Topics: App Distribution & Store Operations · Developer Tools
  **NeKI brief:** This source repository covers skills for automating App Store Connect through the asc CLI. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [You need to rewrite your CLI for AI agents](https://justin.poehnelt.com/posts/rewrite-your-cli-for-ai-agents) — Article · Topics: AI Development
  **NeKI brief:** This article covers redesigning command-line interfaces for AI agents. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.

## [Issue 95](https://peterfriese.dev/newsletter/issues/95)


**Topics:** AI Development · Architecture · Concurrency · Swift · SwiftUI · Testing

**Sections:** Not only Swift · Coming up · Smart Tags Evolved: Renaming, Grounding, Better UX

**Selected links:**
- [flatMapLatest in swift-async-algorithms](https://github.com/apple/swift-async-algorithms/releases/tag/1.1.3) — Source repository · Topics: Concurrency · Swift · Testing
  **NeKI brief:** Explores flatMapLatest in swift-async-algorithms with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [ScreenStateKit: Managing States for SwiftUI Screens](https://github.com/anthony1810/ScreenStateKit) — Source repository · Topics: Architecture · Swift · SwiftUI
  **NeKI brief:** Explains the state-ownership behavior behind ScreenStateKit: Managing States for SwiftUI Screens. Use it to distinguish initialization, bindings, and view identity so updates remain predictable across SwiftUI recomputation and navigation.
- [SwiftUI-Agent-Skill: Expert reviews for your codebase](https://github.com/twostraws/SwiftUI-Agent-Skill) — Source repository · Topics: Composable Architecture · Swift · SwiftUI
  **NeKI brief:** Provides a reusable SwiftUI-focused agent skill with guidance for generating and reviewing views. Useful as a concrete prompt and workflow artifact when evaluating AI-assisted UI composition, accessibility, and maintainability in a project.
- [Writing good agents.md files](https://www.philschmid.de/writing-good-agents) — Article · Topics: Architecture · Code Quality · Objective-C & Cocoa
  **NeKI brief:** This article covers writing effective AGENTS.md instruction files. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Perspective-Server: OpenAI-compatible API for Apple Foundation Models](https://github.com/Techopolis/Perspective-Server) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** This source repository covers exposing Apple Foundation Models through an OpenAI-compatible local API. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Preview Apps for Lightning-Fast Iteration](https://kylebrowning.com/posts/preview-apps-for-fast-iteration) — Article · Topics: Architecture · Swift
  **NeKI brief:** This article covers using standalone preview apps to shorten iteration cycles. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Get started with Firebase App Check for Apple Platforms](https://firebase.google.com/docs/app-check/ios) — Article · Topics: Apple Platform Ecosystem · Graphics, Media & Games
  **NeKI brief:** Explains how to configure Firebase App Check for Apple platforms so backend resources can distinguish traffic from authentic app instances. Use it when adding app-attestation protections around Firebase services.
- [MotionEyes: Instrumenting SwiftUI animations](https://github.com/edwardsanchez/MotionEyes) — Source repository · Topics: Accessibility · Swift · SwiftUI
  **NeKI brief:** This source repository covers instrumenting and inspecting SwiftUI animation behavior. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [MCP is dead. Long live the CLI](https://ejholmes.github.io/2026/02/28/mcp-is-dead-long-live-the-cli.html) — Article · Topics: AI Development · Cross-Platform & Web · Developer Tools
  **NeKI brief:** This article covers the case for durable command-line interfaces over MCP-only tooling. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Google Workspace CLI: One tool for everything](https://github.com/googleworkspace/cli) — Source repository · Topics: Developer Tools · Swift · Systems Programming
  **NeKI brief:** This source repository covers a unified Google Workspace command-line interface with agent skills. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Firebase API keys, Gemini, and keeping your app secure](https://trufflesecurity.com/blog/google-api-keys-werent-secrets-but-then-gemini-changed-the-rules) — Article · Topics: Security & Privacy
  **NeKI brief:** This article covers the security consequences of Gemini-enabled Firebase API keys. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Understanding Firebase API Keys and how to restrict them](https://firebase.google.com/docs/projects/api-keys) — Article · Topics: Graphics, Media & Games
  **NeKI brief:** Documents Firebase API keys, their intended identification role, and the controls developers should use to restrict exposure. It is a practical reference for configuring API-key restrictions in an Apple-platform Firebase project.
- [What AI coding costs you](https://tomwojcik.com/posts/2026-02-15/finding-the-right-amount-of-ai) — Article · Topics: AI Development · Objective-C & Cocoa
  **NeKI brief:** Discusses What AI coding costs you in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [How do App Check Tokens work?](https://youtu.be/eMa0hsHqfHU?si=0QkM2OH_SoEZWYU2) — Video
  **NeKI brief:** Shows how Firebase App Check tokens work and where they fit in the request-validation flow. It is useful for understanding token issuance and verification before implementing App Check in an iOS client and backend.
- [Gemini 3.1 Flash-Lite: Developer guide and use cases](https://dev.to/googleai/gemini-31-flash-lite-developer-guide-and-use-cases-1hh) — Article
  **NeKI brief:** This article covers Gemini 3.1 Flash-Lite developer use cases. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Smart Tags Evolved: Renaming, Grounding, Better UX](https://www.youtube.com/watch?v=rymjDgQ9O5w) — Video · Topics: Product Design
  **NeKI brief:** Presents a talk about evolving smart tags through renaming, grounding, and improved user experience. Use it for product and interaction ideas around metadata-driven features, while checking implementation details against the target platform.
- [That's good Mojo: Creating a Programming Language for an AI world](https://www.hanselminutes.com/1037/thats-good-mojo-creating-a-programming-language-for-an-ai-world-with-chris-lattner) — Article · Topics: AI Development
  **NeKI brief:** Interviews Chris Lattner about Mojo and the design of a programming language for AI-oriented systems work. It offers language and tooling context rather than iOS API guidance.
- [Counting document reads per user in Firestore](https://puf.io/posts/counting-document-reads-in-firestore) — Article
  **NeKI brief:** This article covers measuring Firestore document reads per user. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.

## [Issue 94](https://peterfriese.dev/newsletter/issues/94)


**Topics:** AI Development · Developer Tools · Graphics, Media & Games · Objective-C & Cocoa · Swift · Xcode

**Sections:** Not only Swift · What I am working on · Multi-agent coding with Antigravity

**Selected links:**
- [Play](https://youtube.com/watch?v=bCz3Pc041ME) — Video · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Coordinates multiple Antigravity agents through Git worktrees while refactoring a SwiftUI tagging interface and adding batched Firestore deletion. The session exposes planning, parallel review, merge, and compatibility decisions in a real codebase.
- [Xcode’s responses weren’t compatible with the MCP protocol](https://github.com/google-gemini/gemini-cli/issues/18371) — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Describes Xcode’s responses weren’t compatible with the MCP protocol, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [fix on our end](https://github.com/google-gemini/gemini-cli/pull/18376) — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Provides the public source repository for fix on our end. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [VecturaKit](https://github.com/rryam/VecturaKit) — Source repository · Topics: AI Development · Developer Tools · Graphics, Media & Games
  **NeKI brief:** Provides the public source repository for VecturaKit. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [PiSwift](https://github.com/xibbon/PiSwift) — Source repository · Topics: Architecture · Objective-C & Cocoa · Swift
  **NeKI brief:** This source repository covers the PiSwift project and its Swift integration surface. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Apple Docs MCP](https://github.com/kimsungwhee/apple-docs-mcp) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** This source repository covers an MCP server for searching Apple developer documentation. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Typst template](https://github.com/peterfriese/eightbyten) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** This source repository covers a Tufte-style Typst book template. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [this repo](https://github.com/peterfriese/swift-book) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides Peter Friese’s Swift book materials and examples as a public reference for learning and teaching core Swift concepts. Use it for structured study, not as version-specific API authority.
- [Beautiful Mermaid Swift](https://github.com/lukilabs/beautiful-mermaid-swift) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** This source repository covers rendering Mermaid diagrams natively in Swift. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering) — Article
  **NeKI brief:** This technical resource covers harness engineering and using Codex in agent-first teams. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Multi-agent coding with Antigravity](https://www.youtube.com/watch?v=bCz3Pc041ME) — Video · Topics: Combine & Reactive Programming
  **NeKI brief:** Coordinates multiple Antigravity agents through Git worktrees while refactoring a SwiftUI tagging interface and adding batched Firestore deletion. The session exposes planning, parallel review, merge, and compatibility decisions in a real codebase.
- [MicroGPT](https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95) — Source repository · Topics: Developer Tools
  **NeKI brief:** This source repository covers a minimal GPT implementation for understanding language-model mechanics. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Pi: The Minimal Agent Within OpenClaw](https://lucumr.pocoo.org/2026/1/31/pi) — Article
  **NeKI brief:** Describes Pi as a minimal agent embedded within an OpenClaw workflow and discusses the design trade-offs of keeping an agent small. It is relevant to agent architecture and tool-boundary research.

## [Issue 93](https://peterfriese.dev/newsletter/issues/93)


**Topics:** AI Development · Concurrency · Developer Tools · Foundation & Data Formats · Swift · Xcode

**Sections:** Not only Swift · Coming up · Multi-agent coding with Antigravity

**Selected links:**
- [Claude-XcodePreviews](https://github.com/Iron-Ham/Claude-XcodePreviews) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** Describes Claude XcodePreviews, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Agentic Coding in Xcode 26.3 with Claude Code and Codex](https://swiftjectivec.com/Agentic-Coding-Codex-Claude-Code-in-Xcode) — Article · Topics: AI Development · Swift · Xcode
  **NeKI brief:** Introduces Xcode 26.3’s built-in agent support through Claude Code and Codex. Use it for a tool-oriented comparison of in-editor conversations, command execution, and the review boundaries needed when agents modify an existing project.
- [agent-device](https://github.com/callstackincubator/agent-device) — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** This source repository covers controlling iOS and Android devices from AI agents. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [catch the replay](https://www.youtube.com/watch?v=bCz3Pc041ME) — Video · Topics: AI Development · Swift
  **NeKI brief:** Coordinates multiple Antigravity agents through Git worktrees while refactoring a SwiftUI tagging interface and adding batched Firestore deletion. The session exposes planning, parallel review, merge, and compatibility decisions in a real codebase.
- [swift-desktopia](https://github.com/sgade/swift-desktopia) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the Swift Desktopia project as source code for building desktop-oriented Swift software. Inspect its implementation when evaluating reusable patterns for macOS app structure and platform integration.
- [Exploring AI Driven Coding: Using Xcode 26.3 MCP Tools in Cursor, Claude Code and Codex](https://rudrank.com/exploring-xcode-using-mcp-tools-cursor-external-clients) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Describes Exploring AI Driven Coding: Using Xcode 26.3 MCP Tools in Cursor, Claude Code and Codex, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Play](https://youtube.com/watch?v=bCz3Pc041ME) — Video · Topics: Developer Tools
  **NeKI brief:** Coordinates multiple Antigravity agents through Git worktrees while refactoring a SwiftUI tagging interface and adding batched Firestore deletion. The session exposes planning, parallel review, merge, and compatibility decisions in a real codebase.
- [SwiftRecordKit](https://nonstrict.eu/recordkit) — Article · Topics: Swift
  **NeKI brief:** This article covers the SwiftRecordKit package. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Textream - Live Teleprompter for macOS](https://blog.fka.dev/textream) — Article · Topics: Developer Tools
  **NeKI brief:** Introduces Textream, a native macOS live teleprompter for displaying text while presenting or recording. It is a concrete example of a focused desktop utility and its presentation-oriented interaction model.
- [Swift Concurrency from Zero to Hero](https://swiftology.io/articles/swift-concurrency-zero-to-hero) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explores Swift Concurrency from Zero to Hero with concrete Swift concurrency examples. Follow it to reason about isolation, cancellation, and Sendable boundaries, then verify availability and diagnostics against current Swift documentation.
- [Designing Swift Errors for an SDK](https://nonstrict.eu/blog/2026/designing-swift-errors-for-an-sdk) — Article · Topics: Concurrency · Swift
  **NeKI brief:** This article covers designing stable, expressive error APIs for Swift SDKs. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Desktopia Pro X Smart Control](https://www.sgade.de/blog/2023-07-13-desktopia-prox-smartcontrol) — Article · Topics: Swift
  **NeKI brief:** This article covers Desktopia Pro X Smart Control in a macOS context. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides Frontend Slides as an open-source project for creating presentation content with web technologies. Review the repository when evaluating source-backed approaches to programmatic slide authoring and rendering.
- [OpenRunde](https://github.com/lauridskern/open-runde) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides OpenRunde, a soft, rounded variant of the Inter typeface. The repository is useful when evaluating a readable, open-source UI font for Apple-platform interfaces while keeping the font's licensing and distribution in view.
- [Dev Workspaces - Natalia Panferova](https://iosdev.tools/blog/dev-workspaces-natalia-panferova) — Article
  **NeKI brief:** Presents Welcome to "Dev Workspaces"! - Natalia Panferova as an Apple-platform development resource. Use the profile to understand its concrete role, then check the linked project for current capabilities and maintenance status.

## [Issue 92](https://peterfriese.dev/newsletter/issues/92)


**Topics:** AI Development · Concurrency · Developer Tools · Swift · SwiftUI · Xcode

**Sections:** Not only Swift · Stop switching to Xcode just to hit Build. · Swift

**Selected links:**
- [DebugSwift: A Toolkit to Make Debugging iOS Applications Easier](https://github.com/DebugSwift/DebugSwift) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** This source repository covers debugging iOS applications with a dedicated Swift toolkit. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [GitHub](https://github.com/dbreunig/whenwords) — Source repository · Topics: AI Development · Developer Tools · Testing
  **NeKI brief:** A small open-source project from David Breunig that explores a focused words-and-time interaction. The repository is useful for examining how a compact application organizes its domain model, interface behavior, and implementation around a narrow idea.
- [The Humbling Math of Health AI: Why ChatGPT Can’t Grade Your Heart Yet](https://be-curious-not-judgmental.com/2026/01/26/the-humbling-math-of-health-ai-why-chatgpt-cant-grade-your-heart-yet) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** This article covers why health-AI answers require statistical humility and evidence. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [gt](https://github.com/melonamin/gt) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** This source repository covers managing Git worktrees from a macOS menu bar. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [available on GitHub](https://github.com/pbakaus/impeccable) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** A collection of practical frontend design guidance and tools from Paul Bakaus. It gives developers concrete heuristics for improving interface hierarchy, spacing, typography, and visual polish when building a product UI.
- [collection of tools and utilities for Swift and SwiftUI development](https://github.com/hmlongco/Runes) — Source repository · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** This source repository covers reusable Swift and SwiftUI extensions and modifiers. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [The Secret to Buttery Smooth SwiftUI](https://www.swiftdifferently.com/blog/swiftui/swiftui-performance-article) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Explores practical causes of sluggish SwiftUI rendering and techniques for reducing unnecessary work. Useful as a performance checklist before profiling view identity, expensive body computations, and state-driven update frequency with Instruments.
- [MCP CLI + Skill](https://github.com/philschmid/mcp-cli) — Source repository · Topics: AI Development · Developer Tools · Product Design
  **NeKI brief:** This source repository covers a lightweight CLI and skill for interacting with MCP servers. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [on GitHub](https://github.com/ZackAkil/immersive-language-learning-with-live-api) — Source repository · Topics: Developer Tools
  **NeKI brief:** A GitHub project for an immersive language-learning experience built with the Live API. It is useful as a concrete reference for combining realtime model interaction, conversational practice, and an application-shaped learning flow.
- [A Software Library with No Code](https://www.dbreunig.com/2026/01/08/a-software-library-with-no-code.html) — Article · Topics: Cross-Platform & Web
  **NeKI brief:** This article covers software libraries that contain no implementation code. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Creating and Introducing AsyncSharedStream](https://medium.com/the-swift-cooperative/creating-and-introducing-asyncsharedstream-3e9185317a5a) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Introduces an AsyncSharedStream abstraction for sharing asynchronous events among consumers. Follow it when evaluating fan-out stream design, cancellation, buffering, and termination semantics instead of assuming AsyncStream alone defines the desired policy.
- [Moltbook is the most interesting place on the internet right now](https://simonwillison.net/2026/Jan/30/moltbook) — Article · Topics: Personal Essays · Testing
  **NeKI brief:** This article covers the emergence and implications of the Moltbook agent network. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Exposed Moltbook Database Let Anyone Take Control of Any AI Agent on the Site](https://www.404media.co/exposed-moltbook-database-let-anyone-take-control-of-any-ai-agent-on-the-site) — Article · Topics: AI Development · Persistence & Synchronisation
  **NeKI brief:** This article covers a Moltbook database exposure that enabled AI-agent takeover. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Introducing FabBar: The Liquid Glass Tab Bar I Wish Apple Made](https://ryanashcraft.com/introducing-fabbar) — Article · Topics: Liquid Glass
  **NeKI brief:** Introduces FabBar, a custom Liquid Glass tab-bar implementation with prominent actions and visual effects. Useful for studying custom navigation chrome, while weighing platform conventions, accessibility, and maintenance against system TabView behavior.
- [Improving Coding Agents with Help from Science](https://danicat.dev/posts/20260120-improving-agentic-coding-with-science) — Article · Topics: AI Development
  **NeKI brief:** This article covers applying scientific methods to improve coding agents. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Open Runde](https://github.com/lauridskern/open-runde) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides OpenRunde, a soft, rounded variant of the Inter typeface. The repository is useful when evaluating a readable, open-source UI font for Apple-platform interfaces while keeping the font's licensing and distribution in view.

## [Issue 91](https://peterfriese.dev/newsletter/issues/91)


**Topics:** AI Development · Concurrency · Developer Community & Business · Developer Tools · Swift · SwiftUI

**Sections:** Not only Swift · Stop switching to Xcode just to hit Build. · Coming up

**Selected links:**
- [The right way to initialize @Observable in SwiftUI](https://nilcoalescing.com/blog/InitializingObservableClassesWithinTheSwiftUIHierarchy) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Compares ownership patterns for creating @Observable reference types inside SwiftUI, including state storage and dependency injection. Useful for preventing model recreation when view identity changes.
- [A SwiftUI agent skill for better code reviews](https://github.com/AvdLee/SwiftUI-Agent-Skill) — Source repository · Topics: Code Quality · Swift · SwiftUI
  **NeKI brief:** Describes A SwiftUI agent skill for better code reviews, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Function calling: The missing piece for agentic apps](https://www.youtube.com/watch?v=d69KP1iFg5E) — Video · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Implements Firebase AI Logic function calling in an iOS meal-planning app so the model can set and inspect timers. The five-step workflow covers declarations, tool requests, results, reliability settings, and safety boundaries.
- [YouTube this Wednesday, January 28th, at 18:00 CET](https://youtube.com/live/VqnGUC-OTmY?feature=share) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** A recorded developer livestream covering the implementation and discussion presented in this source. The recording is included as a concrete walkthrough reference for following the demonstrated Apple-platform and developer-tooling workflow.
- [Prompting Apple's foundation models: A survival guide](https://livsycode.com/best-practices/foundation-models-prompting-guide) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** Provides practical prompting guidance for Apple's Foundation Models. Use it when shaping instructions, output constraints, and context boundaries for on-device generation, then validate behavior across models, locales, and failure cases.
- [Jules Companion: A native home for Google's agent](https://github.com/simpsoka/jules-companion) — Source repository · Topics: AI Development · Concurrency · Developer Tools
  **NeKI brief:** Jules Companion is a native application that provides a home for Google's Jules coding agent. The repository is a concrete reference for integrating an agent-oriented workflow into a native app and for examining the project structure behind that experience.
- [Trees: Effortless Git worktrees in your menu bar](https://github.com/afterxleep/trees) — Source repository · Topics: AI Development · Developer Tools · macOS & AppKit
  **NeKI brief:** This source repository covers macOS menu-bar management for Git worktrees. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [available on GitHub](https://github.com/martinwoodward/todohub) — Source repository · Topics: Developer Tools
  **NeKI brief:** An open-source TodoHub project by Martin Woodward. The repository provides a concrete example of structuring a task-focused application, including its domain concepts and the code needed to connect the user-facing workflow with the underlying implementation.
- [Live coding: Auto-tagging with Gemini and Firebase](https://www.youtube.com/watch?v=t3CgMsrJoQo) — Video · Topics: AI Development
  **NeKI brief:** A recorded developer video that presents the source's implementation walkthrough and technical discussion. It is useful for seeing the decisions and workflow in context rather than relying only on a short newsletter link description.
- [Never forget a skill: Capture learnings on the fly](https://gist.github.com/jediahkatz/e528631580cc42dd5b8092aa7f162851) — Source repository · Topics: Developer Tools
  **NeKI brief:** A focused code gist by Jed H. Katz containing a small, directly inspectable implementation example. It is useful as a compact reference for understanding the technique shown in the surrounding developer discussion and for adapting the code to a project.

## [Issue 90](https://peterfriese.dev/newsletter/issues/90)


**Topics:** AI Development · Apple Platform Ecosystem · Developer Tools · Graphics, Media & Games · Swift · SwiftUI

**Sections:** Not only Swift · Coming up · AI-powered Swift dev: building a tagging system with Gemini & Firebase

**Selected links:**
- [last week’s livestream](https://www.youtube.com/watch?v=Z-KB7gOnE_E) — Video · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** Live-codes a Firestore tagging model and SwiftUI feature with Gemini CLI and Antigravity, including a flawed generated schema, permission failures, and human-guided debugging. Useful for observing both acceleration and supervision costs in agentic development.
- [Intercepting SwiftUI Sheet Dismissal](https://livsycode.com/swiftui/intercepting-swiftui-sheet-dismissal) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Artem shows how to intercept and control sheet dismissal in SwiftUI to detect when a presented sheet is being dismissed, letting you run custom logic or block the dismissal when needed.
- [Bezel app](https://nonstrict.eu/bezel) — Article · Topics: Apple Platform Ecosystem · Developer Tools · Graphics, Media & Games · Spatial Computing
  **NeKI brief:** Profiles Bezel, a macOS utility for displaying iOS device frames around screenshots and recordings. It is useful when preparing device-specific visuals for App Store listings, documentation, or review material.
- [AI-powered Swift dev: building a tagging system with Gemini & Firebase](https://youtube.com/live/O-XbrEy9DRc) — Video · Topics: AI Development · Swift
  **NeKI brief:** Follows an off-script crash investigation using Git worktrees, Antigravity, and Flow Deck before moving tag logic into a Firebase Cloud Function and diagnosing duplicate records. Useful as a realistic agent-assisted debugging session.
- [today - January 19th](https://www.youtube.com/live/O-XbrEy9DRc) — Video · Topics: AI Development · Swift
  **NeKI brief:** Follows an off-script crash investigation using Git worktrees, Antigravity, and Flow Deck before moving tag logic into a Firebase Cloud Function and diagnosing duplicate records. Useful as a realistic agent-assisted debugging session.
- [Play](https://youtube.com/watch?v=O-XbrEy9DRc) — Video · Topics: AI Development · Swift
  **NeKI brief:** Follows an off-script crash investigation using Git worktrees, Antigravity, and Flow Deck before moving tag logic into a Firebase Cloud Function and diagnosing duplicate records. Useful as a realistic agent-assisted debugging session.
- [Local MCP Development with Gemini CLI and Swift](https://dev.to/gde/local-mcp-development-with-gemini-cli-and-swift-1058) — Article · Topics: AI Development · Swift
  **NeKI brief:** This article covers local MCP development using Gemini CLI and Swift. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Firebase After Hours #21: Agentic coding with Gemini Skills](https://youtube.com/live/9CwXD9rJnQQ) — Video · Topics: AI Development
  **NeKI brief:** This Firebase After Hours episode builds a custom Gemini CLI skill live. It demonstrates the skill authoring process and the practical shape of an agentic coding workflow while exploring how Firebase-related tasks can be exposed to an agent.
- [Firebase After Hours](https://www.youtube.com/playlist?list=PLl-K7zZEsYLk807wutFVVKom8HsB1H9m_) — Video · Topics: AI Development
  **NeKI brief:** This Firebase After Hours playlist collects the show's developer sessions, including the Gemini CLI skills walkthrough. It provides a durable video index for following the concrete agentic-coding and Firebase demonstrations referenced by the newsletter.
- [A Complete Guide To AGENTS.md](https://www.aihero.dev/a-complete-guide-to-agents-md) — Article · Topics: AI Development
  **NeKI brief:** This guide explains how to organize AGENTS.md files so coding agents receive scoped, maintainable repository instructions. It covers instruction hierarchy, placement, and practical authoring patterns for keeping project guidance discoverable without making every task context unwieldy.
- [GitHub](https://github.com/kbroose/stash) — Source repository · Topics: Developer Tools
  **NeKI brief:** Stash is an open-source Pocket-style application composed of a Chrome extension, a web app, and an iOS Shortcut. The repository offers a concrete example of coordinating a small cross-surface product and connecting its reading workflow across those components.
- [WWDC Index](https://nonstrict.eu/wwdcindex) — Article · Topics: AI Development · Apple Platform Ecosystem
  **NeKI brief:** This technical resource covers a searchable index of WWDC material. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [agent skills](https://agentskills.io/home) — Article
  **NeKI brief:** This technical resource covers the Agent Skills format and its reusable instruction packages. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Agent Skills, Rules, Subagents: Explained!](https://www.youtube.com/watch?v=L_p5GxGSB_I) — Video
  **NeKI brief:** This developer session explains the relationship between agent skills, repository rules, and subagents. It gives a concrete overview of how those instruction and delegation layers fit together when structuring an agent-assisted development workflow.
- [Defining custom string interpolation behavior in Swift](https://nilcoalescing.com/blog/DefiningCustomStringInterpolationBehaviorInSwift) — Article · Topics: Swift
  **NeKI brief:** Shows extending Swift string interpolation so domain types can control formatting directly inside literals. Use it when designing readable, type-directed output while keeping conversion logic centralized instead of scattering formatter calls through UI code.
- [Why We've Tried to Replace Developers Every Decade Since 1969](https://www.caimito.net/en/blog/2025/12/07/the-recurring-dream-of-replacing-developers.html) — Article · Topics: Cross-Platform & Web
  **NeKI brief:** This article covers historical attempts to automate away software developers. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.

## [Issue 89](https://peterfriese.dev/newsletter/issues/89)


**Topics:** Concurrency · Developer Community & Business · Developer Tools · Swift · SwiftUI · Xcode

**Sections:** Not only Swift · Coming up · Designing a smart tagging system from scratch

**Selected links:**
- [Why you should stop stashing and use worktrees](https://www.marcohaber.dev/blog/git-worktrees) — Article · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **NeKI brief:** Discusses Why you should stop stashing and use worktrees in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Building a Second Brain App](https://www.youtube.com/playlist?list=PLsnLd2esiGRTmfGZcZMnEy6hkBHXBH_en) — Video · Topics: AI Development · Swift
  **NeKI brief:** Follows a SwiftUI second-brain app built with Firestore sync, Gemini summaries and questions, Genkit integration, and Siri access. The playlist shows those services evolving together inside a real project.
- [I created a PDF version of the Swift book](https://github.com/peterfriese/swift-book) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides Peter Friese’s Swift book materials and examples as a public reference for learning and teaching core Swift concepts. Use it for structured study, not as version-specific API authority.
- [Finally understand Swift concurrency](https://fuckingapproachableswiftconcurrency.com/en) — Article · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** This article covers Swift concurrency through an approachable learning guide. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [SKILL.md](https://github.com/pepicrft/fuckingapproachableswiftconcurrency/blob/main/src/SKILL.md) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** This source repository covers the accompanying AGENTS skill source for the concurrency guide. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [English version for humans](https://github.com/pepicrft/fuckingapproachableswiftconcurrency/blob/main/src/en/index.md) — Source repository · Topics: Concurrency · Developer Tools · Swift
  **NeKI brief:** This source repository covers the human-readable source of the concurrency guide. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Flexible rich text rendering in SwiftUI](https://github.com/gonzalezreal/textual) — Source repository · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** This source repository covers rich attributed-text rendering in SwiftUI. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [swift-markdown-ui](https://github.com/gonzalezreal/swift-markdown-ui) — Source repository · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** This source repository covers the maintenance status and migration path from Swift Markdown UI. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [I highly recommend it](https://youtu.be/GD0Z4YzVVkg?si=07NykgSrrPCqNUyF&t=2375) — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** This recorded segment demonstrates rich Markdown rendering in SwiftUI with Guille Gonzalez's swift-markdown-ui library. It is useful for evaluating how Markdown content can be converted into native SwiftUI views and integrated into an application UI.
- [A new Swift concurrency skill for AI agents](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) — Source repository · Topics: AI Development · Concurrency · Swift
  **NeKI brief:** Provides focused agent guidance for Swift concurrency work. Use it to give coding agents project-relevant rules around isolation, Sendable boundaries, and async tests before they propose or edit concurrent Swift code.
- [online version](https://www.swift.org/documentation/tspl) — Article · Topics: Swift
  **NeKI brief:** The Swift Programming Language is the official Swift reference, combining a guided tour, a language guide, and formal reference material. The online edition is useful for checking syntax and language semantics against the authoritative documentation when evaluating community articles.
- [Apple Books](https://books.apple.com/us/book/the-swift-programming-language-swift-5-7/id881256329) — Article · Topics: Swift
  **NeKI brief:** This Apple Books edition packages The Swift Programming Language 5.7 as an offline reference. It provides the guided tour, language guide, and reference content in book form for developers who need a stable version-specific Swift resource.
- [EightByTen](https://github.com/peterfriese/eightbyten) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** This source repository covers a Tufte-style Typst book template. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [AI and the "dog ate my homework" defense](https://rfd.shared.oxide.computer/rfd/0576) — Article · Topics: AI Development · Swift
  **NeKI brief:** This article covers responsible LLM use and the accountability of developers. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [swift-algorithms](https://github.com/apple/swift-algorithms) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Swift Algorithms packages focused sequence and collection operations that complement the standard library. Follow it when a transformation is common enough to reuse but specific enough not to justify an app-local implementation.
- [Play](https://youtube.com/watch?v=Z-KB7gOnE_E) — Video
  **NeKI brief:** Live-codes a Firestore tagging model and SwiftUI feature with Gemini CLI and Antigravity, including a flawed generated schema, permission failures, and human-guided debugging. Useful for observing both acceleration and supervision costs in agentic development.
- [Lessons from a Swift Interview](https://oskargroth.com/blog/swift-interview-lessons) — Article · Topics: Swift
  **NeKI brief:** This post distills lessons from a Swift technical interview, connecting the questions to practical language knowledge and preparation. It is useful for identifying the Swift concepts and reasoning patterns that experienced iOS developers are expected to explain clearly.
- [Designing a smart tagging system from scratch](https://www.youtube.com/watch?v=Z-KB7gOnE_E) — Video
  **NeKI brief:** Live-codes a Firestore tagging model and SwiftUI feature with Gemini CLI and Antigravity, including a flawed generated schema, permission failures, and human-guided debugging. Useful for observing both acceleration and supervision costs in agentic development.

## [Issue 88](https://peterfriese.dev/newsletter/issues/88)


**Topics:** AI Development · Combine & Reactive Programming · Concurrency · Performance · Swift · SwiftUI

**Sections:** Not only Swift · Coming up · Firebase & AsyncStreams

**Selected links:**
- [Comparing Combine's subjects with AsyncStream in Swift](https://tanaschita.com/swift-combine-subjects-vs-asyncstream) — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** Compares Combine subjects with `AsyncStream`, contrasting multicasting and operator ecosystems with Swift Concurrency's cancellation-aware async iteration. Follow it when migrating event pipelines and deciding whether a stream needs replay, multiple consumers, or structured concurrency.
- [Implementing chat with Firebase AI Logic on iOS](https://www.youtube.com/watch?v=AZ_JYSYUmg4) — Video · Topics: AI Development · Xcode
  **NeKI brief:** Builds a SwiftUI chat with Firebase AI Logic, using its Chat API for conversation history, system instructions, multimodal messages, and streamed responses. Useful for separating model context management from the interface's incremental updates.
- [streaming for improved UX](https://youtu.be/AZ_JYSYUmg4?si=6QUsyOw4wQSwjJHg&t=603) — Video · Topics: AI Development · Product Design
  **NeKI brief:** Builds a SwiftUI chat with Firebase AI Logic, using its Chat API for conversation history, system instructions, multimodal messages, and streamed responses. Useful for separating model context management from the interface's incremental updates.
- [bjesus/pipet: Swiss-army tool for scraping and extracting data from online assets, made for hackers](https://github.com/bjesus/pipet) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** This source repository covers a command-line scraper for extracting online assets. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [SwiftUI Redraw System In Depth](https://medium.com/@matgnt/swiftui-redraw-system-in-depth-attributes-recomputation-diffing-and-observation-66b469fdcada) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of SwiftUI Redraw System In Depth. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [An Apple Intelligence-style glow effect in SwiftUI](https://livsycode.com/swiftui/an-apple-intelligence-style-glow-effect-in-swiftui) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Artem demonstrates how to create an “Apple Intelligence” style glow effect in SwiftUI by applying visual effects (like blurs and overlays) to achieve a glowing UI appearance.
- [Play](https://youtube.com/watch?v=1OJe57kDf3Y) — Video · Topics: Concurrency
  **NeKI brief:** This livestream explores adding AsyncSequence support to Firebase. The recording provides a concrete implementation discussion around asynchronous streams and their integration with Firebase APIs in Swift applications.
- [why LLMs actually can’t keep conversation history](https://www.youtube.com/watch?v=AZ_JYSYUmg4&t=118s) — Video · Topics: AI Development
  **NeKI brief:** Builds a SwiftUI chat with Firebase AI Logic, using its Chat API for conversation history, system instructions, multimodal messages, and streamed responses. Useful for separating model context management from the interface's incremental updates.
- [tobi/try: fresh directories for every vibe](https://github.com/tobi/try) — Source repository · Topics: Developer Tools
  **NeKI brief:** Try is an open-source command-line tool for quickly discovering and launching small web projects and tools. Its repository is a concrete reference for organizing a searchable catalogue and a low-friction workflow for trying software directly from the terminal.
- [join my livestream](https://www.youtube.com/watch?v=1OJe57kDf3Y) — Video · Topics: Concurrency · Swift
  **NeKI brief:** This livestream explores adding AsyncSequence support to Firebase. The recording provides a concrete implementation discussion around asynchronous streams and their integration with Firebase APIs in Swift applications.
- [Optimise your app for speed - Apple](https://www.youtube.com/live/yXAQTIKR8fk?si=TR4TrbCG1-jfgaJc) — Video
  **NeKI brief:** Summarizes a Meet with Apple performance session spanning power use, Foundation Models response latency, SwiftUI responsiveness, and Snap's diagnostic tools. Useful as a map of optimization areas before consulting the corresponding primary guidance.
- [since I last did a livestream](https://www.youtube.com/watch?v=jxootvtpEZ8&list=PLsnLd2esiGRTmfGZcZMnEy6hkBHXBH_en&index=2) — Video · Topics: Concurrency
  **NeKI brief:** This livestream focuses on Firebase and AsyncStream usage in Swift. It provides a concrete walkthrough of asynchronous event delivery and the practical considerations when connecting stream-based Swift code to Firebase workflows.

## [Issue 87](https://peterfriese.dev/newsletter/issues/87)


**Topics:** AI Development · App Intents & System Surfaces · Developer Community & Business · Foundation & Data Formats · Personal Essays · Swift

**Sections:** Not only Swift · What I am working on · Hybrid AI - Building a Second Brain app (S3 E8)

**Selected links:**
- [Hybrid AI - Building a Second Brain app (S3 E8)](https://www.youtube.com/watch?v=vQ-clCjkZws) — Video · Topics: AI Development · Developer Community & Business · Objective-C & Cocoa
  **NeKI brief:** This livestream builds a second-brain application with a hybrid AI workflow. It provides a concrete implementation walkthrough for combining application data, model-assisted features, and Swift-based product decisions in a real project.
- [Beyond Chatbots: Building Smart iOS Apps with Firebase AI Logic & Swift](https://www.youtube.com/watch?v=sfWYh-oxk8k) — Video · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** Live-codes Firebase AI Logic features in Swift, including JSON-schema structured output and Imagen-based image generation. The session also discusses API security, quota management, pricing choices, and forthcoming schema-annotation tooling.
- [sneak preview of the new macros they’re working on](https://www.youtube.com/live/sfWYh-oxk8k?si=NLmSS8NcHtEUadXe&t=4877) — Video · Topics: AI Development · Macros & Metaprogramming · Swift
  **NeKI brief:** Live-codes Firebase AI Logic features in Swift, including JSON-schema structured output and Imagen-based image generation. The session also discusses API security, quota management, pricing choices, and forthcoming schema-annotation tooling.
- [Building AI features using Foundation Models](https://swiftwithmajid.com/2025/08/19/building-ai-features-using-foundation-models) — Article · Topics: AI Development · Foundation & Data Formats · Swift
  **NeKI brief:** Builds application features with Apple's Foundation Models framework, covering model sessions and generated responses. Useful for evaluating on-device intelligence while keeping availability and privacy boundaries explicit.
- [Build with AI @ Bletchley Park 2025](https://www.tnmoc.org/events/2025/7/12/build-with-ai-bletchley-park-2025) — Article · Topics: AI Development · Developer Community & Business · Personal Essays
  **NeKI brief:** Discusses Build with AI @ Bletchley Park 2025 in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [creating a slide deck for me](https://www.youtube.com/watch?v=ax6t6mvawXE&t=3469s) — Video · Topics: AI Development · Swift
  **NeKI brief:** Live-builds a Swift MCP server that controls Keynote, registers it with Claude Desktop, and generates a conference slide deck from a title and abstract. Useful for seeing desktop automation progress from tool definition to real artifact.
- [AI_dev](https://aideveu2025.sched.com/event/25TtL/beyond-prompts-building-intelligent-applications-with-genkit-and-the-model-context-protocol-peter-friese-google) — Article · Topics: AI Development · Swift
  **NeKI brief:** Lists a conference session on building intelligent applications with Genkit and the Model Context Protocol. Use it for architectural context around tool calling and orchestration, then validate implementation details in primary SDK documentation.
- [Firebase AI Logic](https://firebase.google.com/products/firebase-ai-logic) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** Discusses Firebase AI Logic in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [facade pattern](https://en.wikipedia.org/wiki/Facade_pattern) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** This reference entry covers the Facade design pattern and its interface boundary. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Creating MCP Servers in Swift](https://artemnovichkov.com/blog/creating-mcp-servers-in-swift) — Article · Topics: AI Development · Swift
  **NeKI brief:** This article explains how to create Model Context Protocol servers in Swift. It connects the protocol's tool-oriented model to Swift implementation details and shows how a server can expose useful capabilities to AI clients.
- [recording here](https://www.youtube.com/watch?v=ax6t6mvawXE) — Video · Topics: AI Development · Swift
  **NeKI brief:** Live-builds a Swift MCP server that controls Keynote, registers it with Claude Desktop, and generates a conference slide deck from a title and abstract. Useful for seeing desktop automation progress from tool definition to real artifact.
- [Core Spotlight integration for Spotlight and internal app search](https://nilcoalescing.com/blog/CoreSpotlightIntegration) — Article · Topics: App Intents & System Surfaces · Objective-C & Cocoa · Swift
  **NeKI brief:** Shows using a shared Core Spotlight index to expose app content to system Spotlight and internal search. Useful for designing one indexing pipeline with searchable attributes, stable identifiers, updates, and deletion handling across both search surfaces.
- [Swift Computed Properties: Code Examples](https://www.avanderlee.com/swift/computed-property) — Article · Topics: Swift
  **NeKI brief:** Demonstrates stored-versus-computed property semantics, get/set accessors, lazy alternatives, and async or throwing accessors. The comparisons clarify when derived values should remain synchronous and side-effect free.
- [How to build with Nano Banana: Complete Developer Tutorial](https://dev.to/googleai/how-to-build-with-nano-banana-complete-developer-tutorial-646) — Tutorial · Topics: AI Development
  **NeKI brief:** This article covers building with Nano Banana through a developer tutorial. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [SwiftUI WebView](https://troz.net/post/2025/swiftui-webview) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of SwiftUI WebView. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Some thoughts on LLMs and Software Development](https://martinfowler.com/articles/202508-ai-thoughts.html) — Article · Topics: AI Development · Cross-Platform & Web
  **NeKI brief:** Martin Fowler examines how generative AI is changing software-development practice, including the effects on programming tasks, review, design, and engineering judgment. The article is useful for evaluating where AI assistance changes development workflows while retaining responsibility for technical outcomes.
- [Nano Banana](https://blog.google/products/gemini/updated-image-editing-model) — Tutorial
  **NeKI brief:** This article covers Google Gemini's Nano Banana image-editing model. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.

## [Issue 86](https://peterfriese.dev/newsletter/issues/86)


**Topics:** AI Development · Developer Community & Business · Observation & State Management · Swift · SwiftUI · Systems Programming

**Sections:** Not only Swift · What I am working on · Firebase AI quickstart iOS: Integrating ConversationKit

**Selected links:**
- [Why tech is racing to adopt AI coding](https://castro.fm/episode/Roepqp) — Article · Topics: AI Development · Swift
  **NeKI brief:** Discusses Why tech is racing to adopt AI coding in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [ActionMenu](https://github.com/peterfriese/ActionMenu) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers a reusable SwiftUI action menu. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [@EnvironmentObject](https://www.hackingwithswift.com/quick-start/swiftui/how-to-use-environmentobject-to-share-data-between-views) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Discusses @EnvironmentObject in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [livestreams on my channel](https://www.youtube.com/playlist?list=PLsnLd2esiGRTmfGZcZMnEy6hkBHXBH_en) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** Follows a SwiftUI second-brain app built with Firestore sync, Gemini summaries and questions, Genkit integration, and Siri access. The playlist shows those services evolving together inside a real project.
- [Firebase AI quickstart iOS: Integrating ConversationKit](https://github.com/firebase/quickstart-ios/tree/peterfriese/integrate-conversationkit/firebaseai) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** This Firebase quickstart branch integrates ConversationKit into an iOS Firebase AI sample. It provides concrete Swift code for wiring a conversational interface to Firebase AI services and is useful as a starting point for comparing the SDK integration and app structure.
- [this branch on the repository](https://github.com/firebase/quickstart-ios/tree/peterfriese/firebase-ai-quickstart-refresh/firebaseai) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** This source repository covers Firebase AI examples for an iOS quickstart branch. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Why every SwiftUI developer should care about the Environment](https://speakerdeck.com/peterfriese/why-every-swiftui-developer-should-care-about-the-environment-ioskonf25) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI Environment as a dependency and contextual-value channel rather than mere convenience storage. Use the talk to reason about propagation, custom keys, testability, and the hidden coupling created by overusing ambient values.
- [Getting view size in SwiftUI without GeometryReader](https://nemecek.be/blog/208/getting-view-size-in-swiftui-without-geometryreader) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows modern ways to obtain a SwiftUI view's size without GeometryReader. Useful for reducing layout coupling when a component needs measurements for adaptive presentation.
- [Passing actions through the SwiftUI Environment](https://www.magnuskahr.dk/posts/2021/10/passing-actions-through-the-environment-in-swiftui) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** This article covers passing actions through the SwiftUI environment. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [come join me](https://www.youtube.com/watch?v=Cqb1M1mgCqs) — Video · Topics: Swift
  **NeKI brief:** This recorded livestream demonstrates a Swift and Firebase development workflow centered on the topic discussed in the surrounding newsletter. It is useful for following the implementation decisions and seeing the developer-tool interaction in context.
- [keynote at Bletchley Park a couple of weeks ago](https://www.youtube.com/live/idof3sdCvJc?si=MpRQiahPFgf_Ap61&t=4351) — Video · Topics: AI Development
  **NeKI brief:** This recorded keynote segment examines why software development is rapidly adopting AI coding tools. It connects current agent-assisted programming practice with the likely evolution of engineering workflows and provides the speaker's concrete perspective from a developer conference talk.
- [Assembler for Swift developers](https://arturgruchala.com/assembler-for-swift-developers) — Article · Topics: Swift
  **NeKI brief:** This article covers assembly-language concepts explained for Swift developers. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.

## [Issue 85](https://peterfriese.dev/newsletter/issues/85)


**Topics:** AI Development · Developer Community & Business · Graphics, Media & Games · Liquid Glass · Swift · SwiftUI

**Sections:** Not only Swift · Coming up · How to support iOS 26 without breaking glass

**Selected links:**
- [Play](https://youtube.com/watch?v=UXG7U6iFxxM) — Video · Topics: Liquid Glass · Product Design · Testing
  **NeKI brief:** Works through supporting iOS 26 Liquid Glass while retaining earlier deployment targets, using availability checks and a custom SwiftUI backport after a library approach fails on iOS 18. Useful for concrete compatibility trade-offs.
- [this first video](https://www.youtube.com/watch?v=ukyUxcXlwaI) — Video · Topics: AI Development · Graphics, Media & Games · Product Design
  **NeKI brief:** This episode of the Building a Second Brain app series explores strategies for implementing Firebase AI Logic on iOS. The recording provides a concrete discussion of integrating model-backed features into a Swift application and the design choices around those strategies.
- [this repository](https://github.com/FirebaseExtended/firebase-video-samples/tree/main/firebase-ai-friendly-meals/apple) — Source repository · Topics: AI Development · Developer Community & Business · Developer Tools
  **NeKI brief:** Contains the Apple client sample for Firebase AI Friendly Meals, showing practical integration boundaries around Firebase services and SwiftUI. Inspect it for a runnable reference, then check current SDK setup and security guidance.
- [Glassifying custom SwiftUI views](https://swiftwithmajid.com/2025/07/16/glassifying-custom-swiftui-views) — Tutorial · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Demonstrates applying `glassEffect` to custom SwiftUI views, including style, tint, shape, and background interaction choices. Use it when extending Liquid Glass beyond system controls while preserving readable content hierarchy and compositional boundaries.
- [17 Xcode Hacks Every iOS Developer Should Know in 2025](https://swift-pal.com/17-xcode-hacks-every-ios-developer-should-know-in-2025-1f0edb5119b8) — Article · Topics: AI Development · Swift · Xcode
  **NeKI brief:** Describes 17 Xcode Hacks Every iOS Developer Should Know in 2025, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Build with AI @ Bletchley Park 2025](https://www.tnmoc.org/events/2025/7/12/build-with-ai-bletchley-park-2025) — Article · Topics: AI Development · Developer Community & Business · Personal Essays
  **NeKI brief:** Discusses Build with AI @ Bletchley Park 2025 in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [How to support iOS 26 without breaking glass](https://www.youtube.com/live/UXG7U6iFxxM) — Video · Topics: Combine & Reactive Programming · Product Design
  **NeKI brief:** Works through supporting iOS 26 Liquid Glass while retaining earlier deployment targets, using availability checks and a custom SwiftUI backport after a library approach fails on iOS 18. Useful for concrete compatibility trade-offs.
- [Firebase AI Logic on iOS](https://youtu.be/ukyUxcXlwaI?si=H8SZG7kJyXn05Sj8&t=77) — Video · Topics: AI Development · Product Design
  **NeKI brief:** This episode of the Building a Second Brain app series explores strategies for implementing Firebase AI Logic on iOS. The recording provides a concrete discussion of integrating model-backed features into a Swift application and the design choices around those strategies.
- [Rules for Rules: Writing Docs for LLMs](https://mbleigh.dev/posts/rules-for-rules) — Article · Topics: AI Development · Liquid Glass
  **NeKI brief:** This article covers writing effective rules and instructions for LLMs. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Second Brain app](https://www.youtube.com/playlist?list=PLsnLd2esiGRTmfGZcZMnEy6hkBHXBH_en) — Video · Topics: Graphics, Media & Games · Liquid Glass · Swift
  **NeKI brief:** Follows a SwiftUI second-brain app built with Firestore sync, Gemini summaries and questions, Genkit integration, and Siri access. The playlist shows those services evolving together inside a real project.
- [tabs](https://swiftwithmajid.com/2025/06/24/glassifying-tabs-in-swiftui) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Explores Liquid Glass tab interactions and the SwiftUI APIs introduced for the new tab design. Follow it when migrating tab navigation and checking how selection, customization, and platform styling affect existing layouts.
- [toolbars](https://swiftwithmajid.com/2025/07/01/glassifying-toolbars-in-swiftui) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Covers Liquid Glass toolbar behavior and the SwiftUI modifiers that adapt toolbar content to the new design language. Use it when reviewing placement, grouping, tinting, and compatibility across platform versions.
- [Designing custom UI with Liquid Glass on iOS 26](https://www.donnywals.com/designing-custom-ui-with-liquid-glass-on-ios-26) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Explores custom Liquid Glass composition on iOS 26, including grouping and material boundaries. Useful for matching the system visual language without treating every translucent surface as interchangeable.
- [radial menu](https://bigmedium.com/ideas/radial-menus-for-touch-ui.html) — Article · Topics: Cross-Platform & Web · Liquid Glass · Swift
  **NeKI brief:** This article covers radial menus as a touch-interface pattern. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Path app](https://brianlovin.com/app-dissection/path-ios) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** This article covers the Path iOS app's design and interaction choices. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Foundation Models Playgrounds: Comprehensive Examples for Apple's AI Framework](https://github.com/IvanCampos/Foundation-Models-Playgrounds) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** This source repository covers Foundation Models Framework examples for Apple-platform development. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Firebase After Hours #14](https://www.youtube.com/live/wbrI2egh7bQ?si=1kO9XbjyysOywbOM) — Video · Topics: Swift
  **NeKI brief:** This Firebase After Hours recording live-codes a retro calculator in Firebase Studio. It provides a concrete walkthrough of cloud-based AI-assisted application development and shows how the tool is used during an end-to-end prototype workflow.
- [Agent Rules: Reusable Rules for AI Coding Assistants](https://github.com/steipete/agent-rules) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** This source repository covers reusable instruction rules for AI coding assistants. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Tips on making effective tech presentations](https://www.rwapp.co.uk/blog/speaking) — Article · Topics: Developer Community & Business · Personal Essays
  **NeKI brief:** This article presents practical advice for making technical presentations effective, including shaping the explanation around the audience and communicating complex engineering material clearly. It is useful for developers who need to share implementation decisions, demos, or architecture with a technical audience.
- [release of iOS 26 and Apple’s other operating systems](https://9to5mac.com/2025/07/23/ios-26-release-date-heres-when-the-new-iphone-update-will-launch) — Article · Topics: Swift
  **NeKI brief:** This 9to5Mac report explains Apple's announced iOS 26 release timing and the relationship to the other operating-system releases and new devices. It is useful as dated context when evaluating the platform availability assumed by iOS 26 development guidance.
- [Telecommunications Services for the 1990's](https://www.youtube.com/watch?v=_FlvwC1dkzc) — Video · Topics: Objective-C & Cocoa
  **NeKI brief:** This historical recording documents telecommunications work associated with the Post Office Research Station in Dollis Hill. It provides technical and institutional context for the research station referenced by the source, rather than being a current product or event listing.
- [The Post Office Research Station in Dollis Hill](https://en.wikipedia.org/wiki/Post_Office_Research_Station) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** This reference article describes the Post Office Research Station in Dollis Hill and its role in telecommunications research. It supplies historical context for the engineering work represented in the linked recording and the development of communications technology.
- [way they made hard copies](https://youtu.be/_FlvwC1dkzc?si=Ugf_cIr3sWEoNNIX&t=285) — Video · Topics: Graphics, Media & Games
  **NeKI brief:** This historical recording documents telecommunications work associated with the Post Office Research Station in Dollis Hill. It provides technical and institutional context for the research station referenced by the source, rather than being a current product or event listing.
- [working from home](https://youtu.be/_FlvwC1dkzc?si=40UFFkeKRircJe8t&t=468) — Video · Topics: Graphics, Media & Games
  **NeKI brief:** This historical recording documents telecommunications work associated with the Post Office Research Station in Dollis Hill. It provides technical and institutional context for the research station referenced by the source, rather than being a current product or event listing.

## [Issue 84](https://peterfriese.dev/newsletter/issues/84)


**Topics:** AI Development · Developer Community & Business · Foundation & Data Formats · Liquid Glass · Swift · SwiftUI

**Sections:** Not only Swift · Coming up · Building a Second Brain App livestream - S3E2

**Selected links:**
- [Play](https://youtube.com/watch?v=7jHo4DuFJ8U) — Video · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Updates a SwiftUI chat interface for iOS 26 Liquid Glass while discussing backward compatibility, Foundation Models, network inspection with Proxyman, and Gemini through Firebase AI Logic. Useful for comparing integration strategies in one evolving app.
- [AGDebugKit](https://github.com/OpenSwiftUIProject/AGDebugKit) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers AGDebugKit and diagnostics for OpenSwiftUI-based development. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [an entire chapter just about toolbars](https://youtu.be/3MugGCtm26A?t=469s) — Video · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Links to a presentation segment focused on SwiftUI toolbars. Use the demonstration to understand composition and interaction choices, while checking current toolbar APIs and platform behavior in Apple documentation.
- [Foundation Models Framework Example: Comprehensive iOS 26 AI Examples](https://github.com/rudrankriyam/Foundation-Models-Framework-Example) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** This source repository covers a practical lab for building, testing, and evaluating Apple Foundation Models apps. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Cloud Summit London](https://cloudonair.withgoogle.com/events/london-summit-25) — Article · Topics: AI Development · Swift
  **NeKI brief:** Provides public event information for Cloud Summit London, including community sessions and speakers. Use it to discover practitioner perspectives and recordings, while treating any API guidance as contextual and verifying details independently.
- [Build with AI event @ Bletchley Park](https://www.tnmoc.org/events/2025/7/12/build-with-ai-bletchley-park-2025) — Article · Topics: AI Development · Swift
  **NeKI brief:** Discusses Build with AI @ Bletchley Park 2025 in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Understanding SwiftUI's Attribute Graph](https://chris.eidhof.nl/presentations/attribute-graph) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI's AttributeGraph as the dependency engine behind updates and evaluation. Useful for building a sharper mental model of invalidation and diagnosing why seemingly unrelated state changes propagate.
- [Glassifying toolbars in SwiftUI](https://swiftwithmajid.com/2025/07/01/glassifying-toolbars-in-swiftui) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Covers Liquid Glass toolbar behavior and the SwiftUI modifiers that adapt toolbar content to the new design language. Use it when reviewing placement, grouping, tinting, and compatibility across platform versions.
- [Have your cake and eat it too with SwiftUI-Backports](https://github.com/superwall/iOS-Backports) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers using current SwiftUI modifiers while supporting older iOS releases. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Building a Second Brain App livestream - S3E2](https://www.youtube.com/live/7jHo4DuFJ8U) — Video · Topics: Liquid Glass
  **NeKI brief:** Updates a SwiftUI chat interface for iOS 26 Liquid Glass while discussing backward compatibility, Foundation Models, network inspection with Proxyman, and Gemini through Firebase AI Logic. Useful for comparing integration strategies in one evolving app.
- [tool calling implementation](https://genkit.dev/go/docs/tool-calling) — Article · Topics: AI Development
  **NeKI brief:** This technical resource covers implementing tool calls with Genkit for Go. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Simplifying Backwards Compatibility in Swift](https://davedelong.com/blog/2021/10/09/simplifying-backwards-compatibility-in-swift) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows a compatibility wrapper pattern that centralizes availability checks and exposes one stable API to callers. Useful when supporting older OS releases without scattering #available branches through SwiftUI views.
- [Using enumerated() with SwiftUI List and ForEach to show item numbers](https://nilcoalescing.com/blog/UsingEnumeratedWithListAndForEach) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains that Swift 6.2 and iOS 26 let EnumeratedSequence conform to RandomAccessCollection, enabling direct use of enumerated() in List and ForEach. Useful for displaying item numbers while preserving SwiftUI collection identity and efficient iteration.
- [Tool calling with Apple Intelligence](https://alexanderlogan.co.uk/blog/wwdc25/02-apple-intelligence-tools) — Article · Topics: AI Development · Apple Platform Ecosystem
  **NeKI brief:** Alex explains how developers can enhance on-device large language models with custom Swift tools letting their apps invoke system APIs or services (like HealthKit or network calls) and feed the real results back into the AI for richer responses.

## [Issue 83](https://peterfriese.dev/newsletter/issues/83)


**Topics:** AI Development · Apple Platform Ecosystem · Developer Community & Business · Foundation & Data Formats · Swift · SwiftUI

**Sections:** Not only Swift · What I am working on · Reverse-Engineering Xcode's Coding Intelligence prompt

**Selected links:**
- [blog post](https://zottmann.org/2025/06/13/how-to-use-google-gemini.html) — Article · Topics: AI Development · Cross-Platform & Web · Xcode
  **NeKI brief:** Explains using Google Gemini from a developer workflow, including request setup and practical integration considerations. Use it to compare hosted-model tooling, then verify current authentication, quotas, and data-handling terms.
- [What's new in SwiftUI - WWDCNotes](https://wwdcnotes.com/documentation/wwdcnotes/wwdc25-256-whats-new-in-swiftui) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of What's new in SwiftUI - WWDCNotes. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Bringing On-Device AI to your app: Using Apple's Foundation Models](https://dimillian.medium.com/bringing-on-device-ai-to-your-app-using-apples-foundation-models-8a1df297eeaa) — Article · Topics: AI Development · Foundation & Data Formats · Swift
  **NeKI brief:** Discusses Bringing On-Device AI to your app: Using Apple's Foundation Models in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Ice Cubes](https://github.com/Dimillian/IceCubesApp) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** Provides the public source repository for Ice Cubes. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Build with AI @ Bletchley Park 2025](https://www.tnmoc.org/events/2025/7/12/build-with-ai-bletchley-park-2025) — Article · Topics: AI Development · Developer Community & Business · Swift
  **NeKI brief:** Discusses Build with AI @ Bletchley Park 2025 in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [OpenAI-compatible API](https://ai.google.dev/gemini-api/docs/openai) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Discusses OpenAI-compatible API in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [example with your Genkit flows](https://genkit.dev/docs/plugins/ollama) — Article · Topics: AI Development · Foundation & Data Formats
  **NeKI brief:** This technical resource covers connecting local Ollama models to Genkit flows. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [argued that](https://www.youtube.com/watch?v=Gw5lB1Jo-bM&t=2130s) — Video · Topics: Apple Platform Ecosystem · Developer Community & Business · Liquid Glass
  **NeKI brief:** This Hardfork podcast segment critiques Apple's Liquid Glass design through the distinction between appearance and behavior. It offers a concrete community perspective on the interaction and usability trade-offs developers should consider when evaluating the new UI direction.
- [this interview](https://www.youtube.com/watch?v=wCEkK1YzqBo) — Video · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** This interview with Craig Federighi and Greg Joswiak discusses Apple's new Siri and its AI capabilities. It provides first-hand product context for understanding the intended behavior and limitations of the smart-assistant features discussed by the source.
- [Where is she?](https://www.youtube.com/watch?v=wCEkK1YzqBo&t=20s) — Video · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** This interview with Craig Federighi and Greg Joswiak discusses Apple's new Siri and its AI capabilities. It provides first-hand product context for understanding the intended behavior and limitations of the smart-assistant features discussed by the source.
- [What's new in SwiftUI for iOS 26](https://www.hackingwithswift.com/articles/278/whats-new-in-swiftui-for-ios-26) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Surveys the major SwiftUI additions in iOS 26, providing a release map for new navigation, layout, and Liquid Glass APIs. Useful for deciding which platform features merit focused migration experiments.
- [Introducing hybrid on-device inference using Firebase AI Logic](https://firebase.blog/posts/2025/06/hybrid-inference-firebase-ai-logic) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** This article covers hybrid on-device inference through Firebase AI Logic. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Olleh: Ollama-compatible CLI for Apple's Foundation Models](https://github.com/loopwork/olleh) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** This source repository covers an Ollama-compatible command-line interface for Apple Foundation Models. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [An OpenAI-compatible server for Apple's Foundation Models](https://github.com/gety-ai/apple-on-device-openai) — Source repository · Topics: AI Development · Developer Tools · Foundation & Data Formats
  **NeKI brief:** This source repository covers serving Apple on-device models through an OpenAI-compatible API. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [livestream to dig into some of the new stuff released at WWDC 25](https://www.youtube.com/watch?v=tmPwLamVGYM) — Video · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** This livestream reviews new material announced at WWDC 25 and discusses its practical implications for Apple-platform developers. The recording provides a concrete, time-bounded walkthrough of the APIs and platform changes covered after the conference.
- [another livestream](https://www.youtube.com/watch?v=8vojkFvKT1U&list=PLl-K7zZEsYLk807wutFVVKom8HsB1H9m_&index=1) — Video · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** This developer livestream follows the WWDC 25 and Google I/O Connect discussions with a practical look at the newly announced tools and platform capabilities. It is useful for seeing the presenter work through the changes in context rather than reading only release summaries.
- [How I lost £25,000 running a successful conference](https://www.timc.dev/posts/the-cost-of-running-a-conference) — Article · Topics: Developer Community & Business · Personal Essays
  **NeKI brief:** Breaks down the financial outcome of running a successful developer conference, including the gap between attendance and actual event costs. It is useful as an operational case study for community-event budgeting, not as iOS implementation guidance.
- [MartianCraft on WWDC 2025 - What Caught Our Eye](https://martiancraft.com/blog/2025/06/wwdc-what-caught) — Article · Topics: Apple Platform Ecosystem · Developer Community & Business
  **NeKI brief:** Summarizes WWDC25 observations spanning on-device AI, Xcode LLM tooling, SwiftUI, and Liquid Glass refinements. Follow it for an experienced triage of announcements, then replace impressions with current SDK and session details.
- [20th Anniversary of Steve Jobs' Stanford Speech](https://stevejobsarchive.com/exhibits/stay-hungry-stay-foolish) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** This Steve Jobs Archive exhibit revisits the 2005 Stanford commencement speech with contextual material and multiple perspectives. The enhanced presentation and supporting documents make it a concrete historical reference for the design and product principles frequently discussed in Apple development culture.
- [newly enhanced HD version of the speech](https://www.youtube.com/watch?v=jiHZqamCD8c) — Video
  **NeKI brief:** This recording presents an enhanced version of Steve Jobs's Stanford commencement speech together with archival context and behind-the-scenes material. It is useful as a primary audiovisual reference for the design and product principles examined in the linked exhibit.

## [Issue 82](https://peterfriese.dev/newsletter/issues/82)


**Topics:** AI Development · Developer Community & Business · Developer Tools · Swift · SwiftUI · UIKit

**Sections:** Not only Swift · Coming up · Better Error Messages with ErrorKit - Special Guest Cihat Gündüz!

**Selected links:**
- [SwiftUI View Identity](https://www.youtube.com/watch?v=Hnxqc5b2pok) — Video · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** Distinguishes a SwiftUI view's transient value from its structural identity, showing how hierarchy changes affect state preservation and initializer behavior. Useful for diagnosing unexpected resets and designing stable state ownership.
- [Implementing Firebase AI Logic in Your iOS App with Swift](https://swiftylion.com/articles/firebase-ai-logic) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of Implementing Firebase AI Logic in Your iOS App with Swift. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Firebase AI Logic](https://firebase.google.com/products/firebase-ai-logic) — Article · Topics: AI Development · Swift
  **NeKI brief:** Discusses Firebase AI Logic in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [as you can tell from the documentation](https://firebase.google.com/docs/ai-logic) — Article · Topics: AI Development · Swift
  **NeKI brief:** Documents Firebase AI Logic integration, model access, and configuration for app developers. Use it as the technical starting point for Firebase-hosted generative AI, checking current supported models and platform SDK versions before shipping.
- [livestream with Cihat](https://www.youtube.com/watch?v=ha9fzJEJDvk) — Video · Topics: Swift
  **NeKI brief:** This livestream discusses Swift error messages and the ErrorKit library. It provides a concrete developer walkthrough of improving error presentation and diagnosis in Swift applications through a focused library-based approach.
- [ErrorKit](https://github.com/FlineDev/ErrorKit) — Source repository · Topics: Developer Tools
  **NeKI brief:** ErrorKit is an Apple-platform error presentation layer that turns failures into user-facing alerts, sheets, or notifications while keeping error handling composable. The source helps evaluate a centralized approach to reporting errors across SwiftUI and UIKit flows.
- [Swift WTF – Surprising behaviors while learning Swift](https://www.youtube.com/watch?v=dQJUoNIbDsg) — Video · Topics: Developer Community & Business · Swift
  **NeKI brief:** This Swift WTF session explains a surprising Swift behavior that is easy to encounter while learning or maintaining Swift code. The recording is useful for understanding the language rule behind the behavior and the practical correction developers should apply.
- [SwiftUI in 2025: Forget MVVM](https://dimillian.medium.com/swiftui-in-2025-forget-mvvm-262ff2bbd2ed) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Challenges defaulting to MVVM in modern SwiftUI and discusses state-driven alternatives. Useful for comparing architectural ceremony against feature complexity before introducing view models solely by convention.
- [Not only Swift](https://www.youtube.com/watch?v=zKW8sVIOCTY) — Video · Topics: Swift
  **NeKI brief:** This recording examines model collapse, the failure mode that can arise when generative models are repeatedly trained on model-generated data. It discusses the evidence and practical mitigations such as data curation and watermarking, making the topic concrete for developers working with AI systems.
- [Tune in](https://youtu.be/ha9fzJEJDvk) — Video · Topics: Developer Community & Business
  **NeKI brief:** This livestream discusses Swift error messages and the ErrorKit library. It provides a concrete developer walkthrough of improving error presentation and diagnosis in Swift applications through a focused library-based approach.
- [it’s not](https://youtu.be/dQJUoNIbDsg?si=C3D-S3zfdOb0kMvz&t=196) — Video · Topics: Swift
  **NeKI brief:** This Swift WTF session explains a surprising Swift behavior that is easy to encounter while learning or maintaining Swift code. The recording is useful for understanding the language rule behind the behavior and the practical correction developers should apply.

## [Issue 81](https://peterfriese.dev/newsletter/issues/81)


**Topics:** AI Development · Architecture · Dependency Injection · Developer Community & Business · Swift · SwiftUI

**Sections:** Not only Swift · Coming up · Events in May and June

**Selected links:**
- [Copenhagen Swift & Cocoa Meetup](https://www.meetup.com/copenhagencocoa/events/307836809) — Article · Topics: AI Development · Objective-C & Cocoa · Swift
  **NeKI brief:** Presents a concrete implementation of Copenhagen Swift & Cocoa Meetup. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Build with AI @ Bletchley Park 2025](https://www.tnmoc.org/events/2025/7/12/build-with-ai-bletchley-park-2025) — Article · Topics: AI Development · Developer Community & Business · Swift
  **NeKI brief:** Discusses Build with AI @ Bletchley Park 2025 in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [What's new in Swift 6.2?](https://www.hackingwithswift.com/articles/277/whats-new-in-swift-6-2) — Article · Topics: AI Development · Personal Essays · Swift
  **NeKI brief:** Summarizes Swift 6.2 additions and concurrency ergonomics, highlighting practical changes for existing projects. Useful for planning an incremental toolchain update and targeted experiments.
- [SE-0475](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0475-observed.md) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Provides the public source repository for SE-0475. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [ErrorKit](https://github.com/FlineDev/ErrorKit) — Source repository · Topics: Developer Tools · Maps & Location · Swift
  **NeKI brief:** ErrorKit is an Apple-platform error presentation layer that turns failures into user-facing alerts, sheets, or notifications while keeping error handling composable. The source helps evaluate a centralized approach to reporting errors across SwiftUI and UIKit flows.
- [Dependency Injection for Modular iOS Apps](https://swiftandmemes.com/ultimate-guide-to-dependency-injection-for-modular-ios-apps) — Article · Topics: Architecture · Dependency Injection · Swift
  **NeKI brief:** Discusses Dependency Injection for Modular iOS Apps in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Using Model Context Protocol in iOS apps](https://www.artemnovichkov.com/blog/using-model-context-protocol-in-ios-apps) — Article · Topics: AI Development · Architecture · Dependency Injection
  **NeKI brief:** Artem continues exploring the Model Context Protocol (MCP) to facilitate interaction between AI models and external tools or data sources, this time showing how to access HealthKit data through the Claude API.
- [generate an entire slide deck by just talking to a model](https://www.youtube.com/live/ax6t6mvawXE?si=Dkov2LYiAYDcLwrl&t=6775) — Video · Topics: AI Development
  **NeKI brief:** Live-builds a Swift MCP server that controls Keynote, registers it with Claude Desktop, and generates a conference slide deck from a title and abstract. Useful for seeing desktop automation progress from tool definition to real artifact.
- [Why every SwiftUI developer should care about the Environment](https://speakerdeck.com/peterfriese/why-every-swiftui-developer-should-care-about-the-environment-ioskonf25) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI Environment as a dependency and contextual-value channel rather than mere convenience storage. Use the talk to reason about propagation, custom keys, testability, and the hidden coupling created by overusing ambient values.
- [Play](https://youtube.com/watch?v=Xf0JO1sEnFw) — Video · Topics: AI Development · Personal Essays
  **NeKI brief:** This recording explains streaming Cloud Functions and the implementation considerations for delivering incremental results from a server-side function. It is useful for developers evaluating event-driven or streamed Firebase interactions in an application.
- [Making Swift Error Messages Human-Friendly](https://www.fline.dev/making-swift-error-messages-human-friendly-together) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of Making Swift Error Messages Human-Friendly. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Google I/O keynote](https://www.youtube.com/watch?v=o8NiE3XMPrM&list=PLOU2XLYxmsIJEQRQDtuYKVUmxYvRfWN5m&index=1) — Video · Topics: Swift
  **NeKI brief:** This recorded livestream reviews new Google and Apple developer-platform developments around the Google I/O period. It provides a concrete community walkthrough of the APIs, tools, and platform changes relevant to Swift and app developers.
- [Streaming Cloud Functions](https://www.youtube.com/watch?v=Xf0JO1sEnFw) — Video
  **NeKI brief:** This recording explains streaming Cloud Functions and the implementation considerations for delivering incremental results from a server-side function. It is useful for developers evaluating event-driven or streamed Firebase interactions in an application.

## [Issue 80](https://peterfriese.dev/newsletter/issues/80)


**Topics:** AI Development · Developer Community & Business · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI

**Sections:** Not only Swift · Coming up · Meet me at iOSKonf25 and AI Heroes

**Selected links:**
- [Swift Error Handling Done Right: Overcoming the Objective-C Error Legacy](https://www.fline.dev/swift-error-handling-done-right-overcoming-the-objective-c-error-legacy) — Article · Topics: Concurrency · Objective-C & Cocoa · Swift
  **NeKI brief:** Presents a concrete implementation of Swift Error Handling Done Right: Overcoming the Objective-C Error Legacy. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Ways to customize text color in SwiftUI](https://nilcoalescing.com/blog/ForegroundColorStyleAndTintInSwiftUI) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Compares SwiftUI's `foregroundStyle`, `foregroundColor`, `tint`, AttributedString attributes, and text-rendering options. Use it when choosing between semantic hierarchy, control accenting, gradients, and advanced per-run text styling.
- [Why every SwiftUl developer should care about the Environment](https://speakerdeck.com/peterfriese/why-every-swiftui-developer-should-care-about-the-environment) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of Why every SwiftUl developer should care about the Environment. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [React to network status updates in SwiftUI](https://nilcoalescing.com/blog/ReactToNetworkStatusUpdatesInSwiftUI) — Article · Topics: Developer Community & Business · Swift · SwiftUI
  **NeKI brief:** Adapts NWPathMonitor into an AsyncSequence so SwiftUI state can react to connectivity changes with structured cancellation. Follow it when replacing callback plumbing while preserving lifecycle-safe observation.
- [SFSymbolKit: Type-safe SF Symbols for SwiftUI](https://github.com/Sedlacek-Solutions/SFSymbolKit) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers type-safe SF Symbols as a SwiftUI library. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [best practices document document](https://github.com/Sedlacek-Solutions/SFSymbolKit/blob/main/BEST_PRACTICES.md) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers best practices for using type-safe SF Symbols in SwiftUI. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [SwipeActions](https://github.com/aheze/SwipeActions) — Source repository · Topics: Developer Tools
  **NeKI brief:** SwipeActions adds configurable trailing and leading swipe gestures to arbitrary SwiftUI views rather than only list rows. Use it when a custom collection or card interface needs contextual actions with controlled gesture and animation behavior.
- [Why every SwiftUI developer should care about the environment](https://youtu.be/vLekREWrfvI) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** This talk explains why SwiftUI developers should understand the Environment. It provides a concrete walkthrough of environment values, propagation, and customization so developers can reason about dependency flow and view configuration in SwiftUI.
- [Firebase Release Notes](https://www.youtube.com/playlist?list=PLl-K7zZEsYLm9G2M1W5ztrDvMv-CiFzLM) — Video · Topics: Swift
  **NeKI brief:** This Firebase Release Notes playlist collects developer sessions about Firebase changes and workflows. It serves as a durable video index for concrete product demonstrations and release discussions referenced by the newsletter.
- [behind-the-scenes](https://www.youtube.com/watch?v=4MtostISJTY) — Video · Topics: Swift
  **NeKI brief:** Records a live RocketSim session with Antoine van der Lee demonstrating simulator workflows, product features, and practical tips while answering audience questions. Useful for evaluating the tool through an unscripted end-to-end walkthrough.

## [Issue 79](https://peterfriese.dev/newsletter/issues/79)


**Topics:** AI Development · Apple Platform Ecosystem · Developer Community & Business · macOS & AppKit · Swift · SwiftUI

**Sections:** Not only Swift · Coming up · Live Stream with Antoine van der Lee

**Selected links:**
- [Text Concatenation vs Text Interpolation in SwiftUI](https://nilcoalescing.com/blog/TextConcatenationVsTextInterpolationInSwiftUI) — Article · Topics: AI Development · Swift · SwiftUI
  **NeKI brief:** Contrasts concatenating Text views with interpolating values into localized strings. Useful for preserving localization and formatting semantics when constructing styled SwiftUI copy.
- [CodeEditorView: A SwiftUI Code Editor for iOS, visionOS, and macOS](https://github.com/mchakravarty/CodeEditorView) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of CodeEditorView: A SwiftUI Code Editor for iOS, visionOS, and macOS. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Build with AI @ Bletchley Park 2025](https://www.tnmoc.org/events/2025/7/12/build-with-ai-bletchley-park-2025) — Article · Topics: AI Development · Developer Community & Business · Swift
  **NeKI brief:** Discusses Build with AI @ Bletchley Park 2025 in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Building Your First Model Context Protocol Server](https://thenewstack.io/building-your-first-model-context-protocol-server) — Article · Topics: AI Development · Swift
  **NeKI brief:** This article covers building a first Model Context Protocol server. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [WWDC25 Wishes](https://swiftwithmajid.com/2025/04/08/wwdc25-wishes) — Article · Topics: Apple Platform Ecosystem · Developer Community & Business · Swift
  **NeKI brief:** Collects community wishes for WWDC25 across Swift, SwiftUI, and Apple developer tooling. Use it as historical context for comparing anticipated and delivered platform changes, not as a prediction of API availability or product direction.
- [Tutorial: Firebase Data Connect for iOS and Swift developers](https://firebase.google.com/codelabs/firebase-dataconnect-ios?hl=en) — Tutorial · Topics: Swift
  **NeKI brief:** This technical resource covers Firebase Data Connect for iOS and Swift development. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Genkit and MCP @ AI Heroes in Turin](https://www.youtube.com/watch?v=ax6t6mvawXE) — Video · Topics: AI Development
  **NeKI brief:** Live-builds a Swift MCP server that controls Keynote, registers it with Claude Desktop, and generates a conference slide deck from a title and abstract. Useful for seeing desktop automation progress from tool definition to real artifact.
- [this tutorial](https://www.youtube.com/watch?v=lCyQ717DuzQ) — Video · Topics: AI Development
  **NeKI brief:** This tutorial demonstrates how a local API can expand the capabilities of LLM workflows, using an MCP server for Blender as a concrete example. It shows how tool access can let a model perform domain-specific operations without requiring the user to master the underlying application.
- [Using MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/chat/mcp-servers) — Article · Topics: AI Development
  **NeKI brief:** This technical resource covers adding and managing MCP servers in Visual Studio Code. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Not only Swift](https://speakerdeck.com/peterfriese/why-every-swiftui-developer-should-care-about-the-environment) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of Why every SwiftUl developer should care about the Environment. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Distribute your Swift CLIs for macOS](https://swifttoolkit.dev/posts/distribute-swift-clis) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** This article covers distributing Swift command-line tools for macOS. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Play](https://youtube.com/watch?v=4MtostISJTY) — Video
  **NeKI brief:** Records a live RocketSim session with Antoine van der Lee demonstrating simulator workflows, product features, and practical tips while answering audience questions. Useful for evaluating the tool through an unscripted end-to-end walkthrough.
- [weekly live streams](https://www.youtube.com/playlist?list=PLsnLd2esiGRTmfGZcZMnEy6hkBHXBH_en) — Video
  **NeKI brief:** Follows a SwiftUI second-brain app built with Firestore sync, Gemini summaries and questions, Genkit integration, and Siri access. The playlist shows those services evolving together inside a real project.
- [livestream with Antoine van der Lee, creator of RocketSim](https://www.youtube.com/watch?v=4MtostISJTY) — Video · Topics: Swift
  **NeKI brief:** Records a live RocketSim session with Antoine van der Lee demonstrating simulator workflows, product features, and practical tips while answering audience questions. Useful for evaluating the tool through an unscripted end-to-end walkthrough.

## [Issue 78](https://peterfriese.dev/newsletter/issues/78)


**Topics:** AI Development · Combine & Reactive Programming · Concurrency · Developer Tools · Objective-C & Cocoa · Swift

**Sections:** Not only Swift · Need to debug HTTPS? · Swift

**Selected links:**
- [Introducing Swiftly 1.0](https://www.swift.org/blog/introducing-swiftly_10) — Article · Topics: Cross-Platform & Web · Developer Tools · Swift
  **NeKI brief:** This technical resource covers Swiftly 1.0 as a Swift toolchain manager. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Building a MCP Server in Swift](https://adamwulf.me/2025/03/building-a-mcp-server-in-swift) — Article · Topics: AI Development · Combine & Reactive Programming · Swift
  **NeKI brief:** Describes Building a MCP Server in Swift, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [official MCP Swift SDK](https://github.com/modelcontextprotocol/swift-sdk) — Source repository · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** Describes official MCP Swift SDK, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [Integrating the Search Intent using Assistant Schemas](https://www.createwithswift.com/integrating-the-search-intent-using-assistant-schemas) — Article · Topics: AI Development · Objective-C & Cocoa · Swift
  **NeKI brief:** Shows exposing an app's search capability through an Assistant Schema and App Intent. Follow it when connecting existing search logic to system surfaces while keeping intent parameters and domain behavior aligned.
- [Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) — Article · Topics: AI Development · Swift
  **NeKI brief:** Discusses Model Context Protocol in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [Does AsyncStream Replace Combine?](https://levelup.gitconnected.com/does-asyncstream-replace-combine-a4fc091a8175) — Article · Topics: Combine & Reactive Programming · Concurrency · Swift
  **NeKI brief:** This article covers the boundary between AsyncStream and Combine. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [swiftenv](https://github.com/kylef/swiftenv) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** This source repository covers managing multiple installed Swift toolchains. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Tracing Thoughts in Language Models](https://www.anthropic.com/research/tracing-thoughts-language-model) — Article · Topics: AI Development · Objective-C & Cocoa
  **NeKI brief:** This article covers research methods for tracing language-model internal representations. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [A Comprehensive Guide to Large Language Models](https://bbycroft.net/llm) — Article
  **NeKI brief:** This article covers a visual, comprehensive introduction to large language models. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Managing multiple versions of Swift locally](https://www.polpiella.dev/managing-multiple-swift-versions-locally) — Article · Topics: Swift
  **NeKI brief:** Explains installing and switching among multiple Swift toolchains and development snapshots on one machine. Use it when reproducing compiler-version behavior, testing migration paths, or isolating package failures from the active Xcode toolchain.
- [Understanding Temperature and Top-K in Language Models](https://bandarra.me/posts/understand-temperature-topk) — Article · Topics: AI Development
  **NeKI brief:** This article covers how temperature and top-k affect language-model output. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Cursor Under the Hood - Understanding how Cursor's AI works](https://roman.pt/posts/cursor-under-the-hood) — Article · Topics: AI Development
  **NeKI brief:** This article covers Cursor's AI-assisted editor architecture and workflow. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [agents](https://firebase.google.com/docs/genkit/multi-agent) — Article · Topics: AI Development
  **NeKI brief:** This technical resource covers building multi-agent systems with Genkit. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [tool calling](https://firebase.google.com/docs/genkit/tool-calling) — Article · Topics: AI Development
  **NeKI brief:** This technical resource covers tool calling in Genkit applications. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [interrupts](https://firebase.google.com/docs/genkit/interrupts) — Article · Topics: AI Development
  **NeKI brief:** This technical resource covers pausing generative flows through Genkit interrupts. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.

## [Issue 77](https://peterfriese.dev/newsletter/issues/77)


**Topics:** AI Development · Architecture · Concurrency · Observation & State Management · Swift · SwiftUI

**Sections:** Not only Swift · Build Powerful iOS Chat with Stream's Swift SDK · Coming up

**Selected links:**
- [Build Powerful iOS Chat with Stream's Swift SDK](https://getstream.io/chat/sdk/ios) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Documents Stream’s iOS chat SDK for adding messaging experiences. Use it to assess ready-made conversation UI, client integration, and customization boundaries before building chat infrastructure yourself.
- [Livestream: Building a Second Brain app - Swift Packages 📦](https://www.youtube.com/watch?v=ACad_6YSMgw) — Video · Topics: Swift · Swift Package Manager
  **NeKI brief:** Refactors a growing SwiftUI second-brain application from one Xcode project into multiple Swift packages. The live session is useful for observing practical module boundaries, package configuration, and maintainability trade-offs.
- [Livestream: Firebase After Hours - Authentication Deep Dive](https://www.youtube.com/watch?v=PXSsngfc7iE) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** A Firebase After Hours session on authentication methods, token-handling practices, Android credential management, and simplified sign-in flows. It provides live demonstrations and mobile-security context, though much of the implementation focus is Android.
- [Task.sleep vs yield: Understanding the Differences](https://www.avanderlee.com/concurrency/task-sleep-vs-yield-differences) — Article · Topics: Concurrency · Performance · Swift
  **NeKI brief:** Compares Task.sleep, which suspends for a duration and is cancellation-aware, with Task.yield, which merely gives other work a scheduling opportunity. The timing examples clarify which primitive fits throttling, polling, or cooperative responsiveness.
- [Resolver](https://github.com/hmlongco/Resolver) — Source repository · Topics: Architecture · Swift · SwiftUI
  **NeKI brief:** This source repository covers Resolver's dependency-injection approach and its deprecated status. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Factory](https://github.com/hmlongco/Factory) — Source repository · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Factory is a Swift dependency-injection container using property wrappers and scoped registrations for SwiftUI and UIKit. Use it when dependency overrides must be concise in previews and tests, while keeping registration ownership visible.
- [Navigator: Advanced Navigation Support for SwiftUI.](https://github.com/hmlongco/Navigator) — Source repository · Topics: Architecture · Swift · SwiftUI
  **NeKI brief:** Navigator provides a SwiftUI navigation abstraction centered on route-driven presentation. Use it to compare centralized routing decisions with native NavigationStack state when complex flows need testable deep-link handling.
- [HandySwiftUI: Features That Didn't Make It Into SwiftUI](https://github.com/FlineDev/HandySwiftUI) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** HandySwiftUI collects reusable features not yet present in SwiftUI, providing pragmatic modifiers and components. Useful for surveying gaps that teams repeatedly fill locally, while checking each helper against current SDK APIs.
- [range of production apps](https://github.com/FlineDev/HandySwiftUI?tab=readme-ov-file) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers SwiftUI utilities that fill gaps in the framework. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Here's how I use LLMs to help me write code](https://simonwillison.net/2025/Mar/11/using-llms-for-code) — Article · Topics: AI Development
  **NeKI brief:** This article covers a practitioner's workflow for using LLMs while writing code. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [recently said](https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison) — Article · Topics: AI Development
  **NeKI brief:** This interview and analysis examines Simon Willison's practical use of LLM tools for software engineering. It discusses concrete coding workflows, tool selection, and the need to evaluate AI-generated results rather than treating model output as automatically reliable.
- [How I use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw) — Video · Topics: AI Development
  **NeKI brief:** This video explains how Simon Willison uses LLMs to write code and get more value from them. It presents practical prompting and workflow techniques alongside the engineering judgment needed to review and validate generated code.
- [Using the Dismiss Action from the SwiftUI Environment](https://nilcoalescing.com/blog/UsingTheDismissActionFromTheSwiftUIEnvironment) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Demonstrates SwiftUI's dismiss action from the environment for closing sheets, popovers, and navigation presentations. Useful for keeping dismissal owned by the presented context instead of passing imperative callbacks through reusable child views.
- [SwiftUI Navigation with Dismissible](https://michaellong.medium.com/swiftui-navigation-with-dismissible-8de3cab72a4e) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** This article covers dismissible navigation patterns in SwiftUI. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Not all Bindings are created equal](https://chris.eidhof.nl/post/binding-with-get-set) — Article · Topics: Observation & State Management
  **NeKI brief:** Compares key-path-derived SwiftUI bindings with manually constructed Binding(get:set:) values and explains behavioral differences that affect view updates and animation. Use it when diagnosing custom-binding surprises rather than assuming both forms are interchangeable.

## [Issue 76](https://peterfriese.dev/newsletter/issues/76)


**Topics:** AI Development · App Intents & System Surfaces · Developer Tools · Performance · Swift · SwiftUI

**Sections:** Not only Swift · Build Powerful iOS Chat with Stream's Swift SDK · Swift

**Selected links:**
- [Build Powerful iOS Chat with Stream's Swift SDK](https://getstream.io/chat/sdk/ios) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Documents Stream’s iOS chat SDK for adding messaging experiences. Use it to assess ready-made conversation UI, client integration, and customization boundaries before building chat infrastructure yourself.
- [write-up](https://wwdcnotes.com/documentation/wwdcnotes/wwdc21-10022-demystify-swiftui) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** This article covers the WWDC session Demystify SwiftUI. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [RenderMeThis: SwiftUI Debugging Tool](https://github.com/Aeastr/RenderMeThis) — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** This source repository covers visualizing SwiftUI rendering, layouts, and measurements with Loupe. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [profile your SwiftUI code is via Instruments](https://www.hackingwithswift.com/quick-start/swiftui/how-to-use-instruments-to-profile-your-swiftui-code-and-identify-slow-layouts) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Presents a concrete implementation of profile your SwiftUI code is via Instruments. Use it to compare API choices, state and layout trade-offs, and testing implications before adapting the pattern to a production Apple-platform codebase.
- [Open Symbols: SF Symbols from Popular Icon Sets](https://github.com/buzap/open-symbols) — Source repository · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** Provides the public source repository for Open Symbols: SF Symbols from Popular Icon Sets. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [Implementing Sign in with Apple in the watchOS Simulator](https://brightdigit.com/tutorials/signin-apple-watchos-simulator) — Tutorial · Topics: Developer Tools · Swift
  **NeKI brief:** This article covers Sign in with Apple inside the watchOS Simulator. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [Effortless SwiftUI Theming](https://alexanderweiss.dev/blog/2025-01-19-effortless-swiftui-theming) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** This article covers a low-friction approach to SwiftUI theming. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [AI mania](https://daringfireball.net/2025/03/apple_is_delaying_the_more_personalized_siri_apple_intelligence_features) — Article · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** This article covers the delayed personalized Siri Apple Intelligence features. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [originally brought up by Simon Willison](https://simonwillison.net/2025/Mar/8/delaying-personalized-siri) — Article · Topics: App Intents & System Surfaces · Swift
  **NeKI brief:** Simon Willison analyzes why personalized Siri features may be delayed, highlighting prompt injection as a security and product-design challenge. The article gives a concrete explanation of how hostile instructions in retrieved content can affect an AI assistant's behavior.
- [Understanding structural identity in SwiftUI](https://tanaschita.com/swiftui-structural-identity) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI uses view type and hierarchy position as structural identity to decide what persists and redraws. Follow it when conditional branches unexpectedly reset state or trigger more updates than expected.
- [12:10 timestamp](https://castro.fm/episode/tcr7wq) — Article · Topics: Swift
  **NeKI brief:** This Hard Fork episode discusses possible delays to personalized Siri, including the security risk of prompt injection. The segment provides useful technical context for understanding how untrusted content can manipulate model-driven features and why robust isolation and validation matter.
