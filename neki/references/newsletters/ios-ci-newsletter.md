# iOS CI Newsletter

Third-party source index. It provides source attribution and routing metadata, not republished article content. Verify article conclusions independently before applying them.

- Archive: [https://www.ioscinewsletter.com/](https://www.ioscinewsletter.com/)
- Last collected: `2026-12-17T22:04:27Z`
- Indexed entries: **96**

## [Issue 99](https://ioscinewsletter.com/issues/99)

- Published: `2026-12-06T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Performance · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · Get Grok Ultra for free and fix your PR checks

**NeKI brief:** Covers public-repository Actions policy and Bitrise's incident response, then links to dSYM matching, profiling evidence for coding agents, and Blackbox's release workflow.

**Selected links:**
- [⏱️ Let agents fix your app’s performance](https://www.avanderlee.com/ai-development/xctrace-parse-xcode-instruments-traces-with-ai-agents) — Article · Topics: AI Development · Performance · Xcode
  **NeKI brief:** Compares three agent analyses of the same Instruments trace and finds recurring export overhead and inconsistent secondary findings. Extracts and ranks the measurements with reusable code, then gives the agent a compact result to investigate.
- [🔍 Find the right dSYM for an iOS crash](https://www.theswift.dev/posts/match-an-ios-crash-frame-to-the-right-dsym) — Article · Topics: Objective-C & Cocoa · Swift
  **NeKI brief:** Uses the binary image UUID from an iOS crash report to find the matching dSYM before symbolication. Demonstrates how a symbol file from the wrong build can still yield a plausible but incorrect function name.
- [🔑 Check your Bitrise credentials after the November incident](https://bitrise.io/artex-incident-report) — Article · Topics: Security & Privacy
  **NeKI brief:** Presents Bitrise's timeline and defensive response to its October–November incident. Identifies the affected credentials and the checks Bitrise asked customers to make.
- [🔒 Check your public repo’s GitHub Actions triggers](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo) — Source repository · Topics: Developer Tools · Personal Essays
  **NeKI brief:** Records the default restriction on pull_request_target in affected public repositories and points to the applicable workflow policy. Useful for investigating why a previously running fork check stopped.
- [🧩 How Blackbox ships updates](https://helm-app.com/changelog/shipped-with-helm-blackbox) — Article · Topics: App Distribution & Store Operations · Testing
  **NeKI brief:** Interviews Blackbox's developer about release routines, team coordination, and using a dedicated App Store workflow to ship updates.

## [Issue 98](https://ioscinewsletter.com/issues/98)

- Published: `2026-11-25T00:00:00.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · Objective-C & Cocoa · Personal Essays · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Highlights the CocoaPods submission deadline, developer cache cleanup, self-hosted Mac CI, and two service closures. Includes Depop's Swift Testing migration.

**Selected links:**
- [🧹 Reclaim disk space with Plonge](https://github.com/mattt/plonge) — Source repository · Topics: AI Development · Developer Tools · Personal Essays
  **NeKI brief:** Explains a developer-cache discovery and cleanup tool, including how it uses running-agent information when deciding which paths may still be in use.
- [🏗️ Tuist takes CI down to the metal](https://tuist.dev/blog/2026/11/04/runners) — Article · Topics: Graphics, Media & Games · Networking · Personal Essays
  **NeKI brief:** Explains Tuist's choice to manage a colocated Mac runner fleet and cache, with separate CI integrations and trade-offs against rented infrastructure.
- [Migrating 10,000 tests from XCTest to Swift Testing](https://engineering.depop.com/from-xctest-to-swift-testing-migrating-10-000-unit-tests-at-depop-4bc0b438eb12) — Article · Topics: AI Development · Swift · Testing
  **NeKI brief:** Describes Depop's migration of roughly 10,000 unit tests using a syntax-based converter and portable assertions. Covers in-process parallelism, data races, and the CI failures the team saw during rollout.
- [⏰ Reminder: CocoaPods trunk goes read-only on December 2](https://blog.cocoapods.org/CocoaPods-Specs-Repo) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Announces the CocoaPods Specs repository move toward read-only operation. Useful for assessing dependency-resolution and supply-chain implications in projects that still rely on CocoaPods.
- [🍋 Lemon Squeezy is winding down](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Describes the wind-down and migration paths for stores, including the geographic limitations of Stripe Managed Payments and the need for another provider in unsupported markets.

## [Issue 97](https://ioscinewsletter.com/issues/97)

- Published: `2026-11-08T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · App Intents & System Surfaces · CI/CD & Automation · Combine & Reactive Programming · Developer Community & Business · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Covers Siri preview testing, configurable App Store retention messages, two age-rating fields, and using event hooks in coding-agent workflows.

**Selected links:**
- [🪝 Make recurring agent tasks automatic with hooks](https://www.avanderlee.com/ai-development/agent-hooks-claude-code-cursor-codex) — Article · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Explains event-driven agent hooks through a build-output filtering example and compares configuration across three coding tools. Discusses when scripts can block actions, how failure behavior and timeouts matter, and why recurring stop hooks need limits.
- [💬 Turn Slack and Teams conversations into pull requests](https://github.blog/changelog/2026-11-06-github-copilot-in-slack-and-teams-is-generally-available) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Records how the generally available GitHub integration turns a Slack or Teams thread into an issue, change, or pull request. Identifies the collaboration surface where requests begin.
- [🚀 Helm 2.4 is here!](https://helm-app.com/changelog/helm-2-4) — Article · Topics: App Distribution & Store Operations · Testing
  **NeKI brief:** Summarizes changes to Helm's App Store Connect workflow including variant testing, custom product pages, release controls, and support for team roles.

## [Issue 96](https://ioscinewsletter.com/issues/96)

- Published: `2026-10-24T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Community & Business · Swift · SwiftUI · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Shows how a solo developer coordinates content releases, accessibility checks, localization reviews, and App Store nominations. Adds review-policy and subscription updates alongside a repeatable workflow for exporting screenshots from real SwiftUI components.

**Selected links:**
- [🤖 Automate App Store screenshots with Claude Code](https://roland.leth.ro/blog/tech/automating-app-store-screenshots-with-claude-code) — Article · Topics: AI Development · App Distribution & Store Operations · CI/CD & Automation · SwiftUI
  **NeKI brief:** Builds marketing screenshots from real SwiftUI components and isolated in-memory fixtures inside a debug-only exporter. Explains window-based rendering for UIKit-backed controls, fixed device canvases, launch-argument automation, and the maintenance cost of custom screen compositions.
- [🧩 Shipped with Helm: Art of Fauna](https://helm-app.com/changelog/shipped-with-helm-art-of-fauna) — Article · Topics: Accessibility · App Distribution & Store Operations · Developer Career & Practice
  **NeKI brief:** Describes an indie release process built around calendar-led content updates and early App Store feature nominations. Combines accessibility audits, incremental TestFlight releases, native-speaker localization checks, and a deliberately small release toolset.

## [Issue 95](https://ioscinewsletter.com/issues/95)

- Published: `2026-10-18T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Release automation must adapt to screenshot-resource deprecation and the App Asset Library. This issue adds hosted Xcode runner updates, project-editing command-line tools, build-time translation checks, and distinct debug icons to the CI workflow.

**Selected links:**
- [🤖 Work with Xcode projects from the command line](https://artemnovichkov.com/blog/xcode-projects-for-the-command-line-and-coding-agents) — Article · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Demonstrates Apple's xcodeproj and xcprojformatter command-line tools for JSON-format projects, covering targets, synchronized groups, packages, build settings, and xcconfig files. Distinguishes raw project values from resolved settings and warns about the CocoaPods command-name collision.
- [🎨 Give your Debug builds a blueprint app icon](https://github.com/MustafaNatur/blueprint) — Source repository · Topics: CI/CD & Automation · Developer Tools · Xcode
  **NeKI brief:** Documents a command-line tool that converts Icon Composer files or asset-catalog icons into blueprint-style debug variants. Covers environment badges, Xcode build-configuration selection, and Vision-based tracing for flat icons while preserving source assets.
- [Helm CLI](https://helm-app.com/features/helm-cli) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation
  **NeKI brief:** Describes helm-asc installation through the Mac app, structured JSON output with --agent, and shared App Store Connect credentials. Covers terminal release workflows and makes the Helm Pro requirement explicit before evaluating automation integration.
- [🛠️ GitHub’s Xcode 27 runner image is generally available](https://github.blog/changelog/2026-10-15-xcode-27-runner-image-generally-available) — Article · Topics: CI/CD & Automation · Xcode
  **NeKI brief:** Announces GitHub Actions' Xcode 27 image and the xcode-27 and xcode-27-xlarge runner labels. Explains its major-toolchain image model, macOS 27 environment, and Apple Silicon-only availability for selecting compatible build infrastructure.
- [🌍 Fail the build when a translation goes stale](https://appforce1.net/blog/fail-the-build-when-a-translation-goes-stale) — Article · Topics: CI/CD & Automation · Localization
  **NeKI brief:** Implements an Xcode build-phase checker for missing or stale translations, empty values, placeholder mismatches, and literal localization keys. Includes a cached macOS Swift helper and explains limitations around plural variations and catalog diagnostic line numbers.

## [Issue 94](https://ioscinewsletter.com/issues/94)

- Published: `2026-09-30T00:00:00.000Z`

**Topics:** Accessibility · CI/CD & Automation · Developer Tools · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Examines small manual CI tasks that can be automated, then links runner-version enforcement, generated SDK pull requests, build-performance measurement, and accessibility audits. Useful for reviewing operational friction in an iOS delivery pipeline.

**Selected links:**
- [opens a pull request for us](https://github.com/AvdLee/appstoreconnect-swift-sdk/pull/349) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Shows an automated App Store Connect SDK specification update as a concrete pull request. Useful for seeing the generated diff and review boundary in a workflow that checks upstream API specs and proposes changes.
- [🧚 SwiftFairy reviews Swift code for coding agents](https://nilcoalescing.com/blog/IntroducingSwiftFairy) — Article · Topics: AI Development · Code Quality · Swift
  **NeKI brief:** Introduces a Mac tool that exposes Swift and SwiftUI static review through a local MCP server, attaching findings to source lines. Useful as a concrete example of targeted agent feedback and its limits relative to build and runtime checks.
- [⏱️ Measure the build you ship](https://en.kou-works.jp/blog/debug-build-performance-trap) — Article · Topics: Developer Tools · Graphics, Media & Games · Performance
  **NeKI brief:** Compares a camera app's slow Vision processing under Xcode's Debug configuration with smooth TestFlight behavior. Useful for distinguishing debugger overhead from release performance before optimizing a frame pipeline.
- [🔎 Catch accessibility issues with XCTest](https://tanaschita.com/ios-accessibility-automated-audits) — Article · Topics: Accessibility · Testing
  **NeKI brief:** Adds XCTest accessibility audits to a SwiftUI UI test to catch missing descriptions, contrast problems, and clipped text. Useful for establishing automated coverage while still checking interactions that require manual assistive-technology testing.
- [📁 Xcode projects get a new JSON format](https://fatbobman.com/en/posts/from-pbxproj-to-xcproj) — Article · Topics: Xcode
  **NeKI brief:** Examines Xcode 27.2's JSON-based project.xcproj format, its relationship to project.pbxproj, migration behavior, backward compatibility, and likely impact on project generators such as Tuist and XcodeGen.
- [🚨 GitHub is enforcing minimum versions for self-hosted runners](https://github.blog/changelog/2026-09-28-self-hosted-runner-version-enforcement-date-has-moved) — Article · Topics: Developer Tools
  **NeKI brief:** Records the revised GitHub Actions minimum-version enforcement date for self-hosted runners. Useful as dated operational context for CI teams that must monitor runner registration and upgrade policies.

## [Issue 93](https://ioscinewsletter.com/issues/93)

- Published: `2026-09-10T00:00:00.000Z`

**Topics:** AI Development · App Distribution & Store Operations · CI/CD & Automation · Performance · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects CI/CD updates on scalable Mac runners, App Store submission feedback, GitHub secret blocking, Tuist build-timeline visualization, and using an iOS Simulator inside agentic coding tools.

**Selected links:**
- [🔨 Visualize Xcode’s build timeline using Tuist](https://github.com/tuist/tuist/pull/12963) — Source repository · Topics: Developer Tools · Xcode
  **NeKI brief:** Adds Xcode build-timeline visualization to Tuist's server workflow, exposing build activity in a form intended to reveal scheduling and duration bottlenecks. The pull request shows the implementation and review discussion.
- [🤖 The iOS Simulator in Cursor, Claude Code and Codex](https://www.avanderlee.com/ai-development/the-ios-simulator-inside-cursor-claude-code-and-codex) — Article · Topics: AI Development · Performance
  **NeKI brief:** Shows how keeping a live iOS Simulator beside an agentic editor shortens the prompt, run, and review loop for interface work. It also frames visual inspection and performance evidence as continuing developer responsibilities.
- [Helm for App Store Connect](https://helm-app.com/changelog/helm-ios-feedback) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Describes Helm 2.3.1's iOS workflow for opening TestFlight screenshot and crash feedback and turning it into tasks, plus macOS support for updated social-media age-rating declarations and new model choices.
- [🔐 Block merging PRs that contain secrets](https://github.blog/changelog/2026-09-09-block-pull-requests-with-exposed-secrets-from-merging) — Article · Topics: Developer Tools
  **NeKI brief:** Explains GitHub's repository-ruleset option for blocking pull-request merges when secret scanning finds an unresolved alert, and distinguishes the merge-time rule from push protection.

## [Issue 92](https://ioscinewsletter.com/issues/92)

- Published: `2026-08-23T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Dependency Injection · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects CI-adjacent reading on EU distribution terms, Swift package registries, generating promotional assets from XCUITest, and trimming SwiftPM dependency graphs with traits. The edition is a routing starting point for delivery and package-maintenance work.

**Selected links:**
- [SwiftNavigation](https://github.com/pointfreeco/swift-navigation) — Source repository · Topics: Dependency Injection · Developer Tools · Swift
  **NeKI brief:** Introduces Point-Free’s cross-platform, state-driven navigation package, with SwiftUI and UIKit modules, binding tools, case studies, and deep-linkable state. It is useful when moving UIKit navigation from imperative actions to a model that stays synchronized with presentations.
- [🎥 Using an automation to generate promotional assets](https://thosewhoswift.substack.com/p/devs-for-devs-from-xcuitest-to-promo) — Article · Topics: Swift · Testing
  **NeKI brief:** Treats App Store screenshots and promo videos as reproducible build output: launch exact SwiftUI state, operate capture through XCUITest, compose in Remotion, and verify inputs with manifests and hashes.
- [✂️ Using traits to reduce the number of transitive dependencies](https://www.pointfree.co/blog/posts/216-trait-ifying-our-libraries-to-reduce-transitive-dependencies) — Article · Topics: Dependency Injection · Swift
  **NeKI brief:** Applies SwiftPM traits to make optional library features opt-in, using SwiftNavigation as the test case. Follow it when reducing transitive dependencies while weighing package configuration complexity against smaller builds.

## [Issue 91](https://ioscinewsletter.com/issues/91)

- Published: `2026-07-28T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Performance · Security & Privacy · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on New Age Rating Declaration Questions in App Store Connect, New Pull Request Metrics in the GitHub API, and Bitrise is retiring its Xcode 26 edge stacks. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📈 New Pull Request Metrics in the GitHub API](https://github.blog/changelog/2026-07-07-add-review-cycles-and-time-to-adoption-phases-in-the-usage-api) — Article · Topics: AI Development · Code Quality · Developer Tools
  **NeKI brief:** Examines New Pull Request Metrics in the GitHub API in the context of AI Development and Code Quality. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✍️ Understanding Code Signing and Provisioning](https://tanaschita.com/ios-code-signing-provisioning) — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **NeKI brief:** Code signing and provisioning connect certificates, profiles, entitlements, and bundle identifiers. The guide is useful for diagnosing build and distribution failures by separating identity, capability, and installation concerns.
- [🚨 Bitrise is retiring its Xcode 26 edge stacks](https://bitrise.io/blog/post/xcode-26-edge-stack-removal) — Article · Topics: CI/CD & Automation · Xcode
  **NeKI brief:** Examines Bitrise is retiring its Xcode 26 edge stacks in the context of CI/CD & Automation and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [❓ New Age Rating Declaration Questions in App Store Connect](https://helm-app.com/changelog/helm-ios-feedback) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Describes Helm 2.3.1's iOS workflow for opening TestFlight screenshot and crash feedback and turning it into tasks, plus macOS support for updated social-media age-rating declarations and new model choices.

## [Issue 90](https://ioscinewsletter.com/issues/90)

- Published: `2026-07-06T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Swift · Swift Package Manager · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Shipped with Helm: one sec!, Swift Package Index joins Apple, and How Warp runs their CI/CD pipelines. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [☁️ How to set a custom build number for your builds in Xcode Cloud](https://antongubarenko.substack.com/p/swift-bits-xcode-cloud-build-number) — Article · Topics: Swift · Testing · Xcode
  **NeKI brief:** Walks through how to set a custom build number for your builds in Xcode Cloud, with practical context for Swift and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [👀 How Warp runs their CI/CD pipelines](https://namespace.so/customers/warp) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines How Warp runs their CI/CD pipelines in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🤖 Safari now has an MCP!](https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers) — Article · Topics: AI Development · CI/CD & Automation
  **NeKI brief:** Examines Safari now has an MCP! in the context of AI Development and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧐 What you need to know about Git LFS](https://www.scottberrevoets.com/2026/07/01/how-github-handles-git-lfs) — Article · Topics: Developer Tools · Testing
  **NeKI brief:** Examines What you need to know about Git LFS in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Shipped with Helm: one sec!](https://helm-app.com/changelog/shipped-with-helm-one-sec) — Article
  **NeKI brief:** Examines Shipped with Helm: one sec! in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 89](https://ioscinewsletter.com/issues/89)

- Published: `2026-06-17T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · Apple Platform Ecosystem · CI/CD & Automation · Performance · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Automate your App Store Connect workflows with Helm’s new CLI!, Make use of Xcode 27’s Agent Skills anywhere, and WWDC26: Improvements to Instruments in Xcode 27. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🤖 Make use of Xcode 27’s Agent Skills anywhere](https://www.avanderlee.com/ai-development/using-xcode-27s-agent-skills-in-claude-codex-and-cursor) — Article · Topics: AI Development · Apple Platform Ecosystem · Xcode
  **NeKI brief:** Demonstrates exporting Xcode 27 agent skills for Claude, Codex, and Cursor, then invoking the same reusable guidance across tools. It addresses portability and setup trade-offs when teams want consistent AI-assisted Swift development workflows.
- [🚀 WWDC26: Improvements to Instruments in Xcode 27](https://youtu.be/9zjeImiYtow?si=vEN-AD55cyLIUnr4&t=1279) — Video · Topics: Apple Platform Ecosystem · Performance · Xcode
  **NeKI brief:** Records WWDC26: Improvements to Instruments in Xcode 27 as a visual walkthrough relevant to Apple Platform Ecosystem and Performance. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [☁️ WWDC26: Build, deliver, and automate with Xcode Cloud](https://www.youtube.com/watch?v=sbdA41c2o88) — Video · Topics: Apple Platform Ecosystem · Xcode
  **NeKI brief:** Records WWDC26: Build, deliver, and automate with Xcode Cloud as a visual walkthrough relevant to Apple Platform Ecosystem and Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [🚀 Automate your App Store Connect workflows with Helm’s new CLI!](https://helm-app.com/changelog/helm-2-3-helm-cli) — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem
  **NeKI brief:** Examines Automate your App Store Connect workflows with Helm’s new CLI! in the context of App Distribution & Store Operations and Apple Platform Ecosystem. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [❓ WWDC26: App Store Connect Group Lab](https://www.youtube.com/watch?v=QPWPgSjg9Kc) — Video · Topics: App Distribution & Store Operations · Apple Platform Ecosystem
  **NeKI brief:** Records WWDC26: App Store Connect Group Lab as a visual walkthrough relevant to App Distribution & Store Operations and Apple Platform Ecosystem. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.

## [Issue 88](https://ioscinewsletter.com/issues/88)

- Published: `2026-05-18T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on How to let your agents interact with Xcode’s Simulator, How to extend Xcode Cloud Workflows with shell scripts, and GitHub Actions macos-latest image is changing. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [⚠️ GitHub Actions macos-latest image is changing](https://github.blog/changelog/2026-05-14-github-actions-upcoming-image-migrations) — Article · Topics: Developer Tools · macOS & AppKit · Testing
  **NeKI brief:** Examines GitHub Actions macos-latest image is changing in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📲 How to let your agents interact with Xcode’s Simulator](https://www.avanderlee.com/ai-development/ai-powered-xcode-simulator-automation-token-efficient) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Shows a token-efficient simulator automation loop that uses focused CLI actions and AI agents instead of repeatedly transmitting full UI state. The approach helps balance reproducibility, context cost, and coverage in agent-driven UI testing.
- [☁️ How to extend Xcode Cloud Workflows with shell scripts](https://cuteios.dev/2026/05/10/shell-scripts) — Article · Topics: Developer Tools · Xcode
  **NeKI brief:** Walks through how to extend Xcode Cloud Workflows with shell scripts, with practical context for Developer Tools and Xcode. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🔧 Get started with Bazel persistent workers](https://adincebic.com/2026/05/10/a-practical-introduction-to-bazel.html) — Article · Topics: Cross-Platform & Web · Performance
  **NeKI brief:** Examines Get started with Bazel persistent workers in the context of Cross-Platform & Web and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 87](https://ioscinewsletter.com/issues/87)

- Published: `2026-04-22T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Community & Business · Graphics, Media & Games · Personal Essays · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Luca: A Decentralized Tool and Skills Manager and A skill that helps you monitor your PRs. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🍼 A skill that helps you monitor your PRs](https://skills.sh/openai/codex/babysit-pr) — Article
  **NeKI brief:** Examines A skill that helps you monitor your PRs in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 Luca: A Decentralized Tool and Skills Manager](https://albertodebortoli.com/2026/04/13/luca-a-decentralized-tool-and-skills-manager-for-the-ai-augmented-developer-workflow) — Article · Topics: AI Development
  **NeKI brief:** Examines Luca: A Decentralized Tool and Skills Manager in the context of AI Development. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 86](https://ioscinewsletter.com/issues/86)

- Published: `2026-03-31T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Community & Business · Performance · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on AI Productivity Paradox Report by Faros AI, OpenAI Codex, and Cursor BugBot. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🏃‍♂️ Improve your app’s build times using this new AI agent](https://www.avanderlee.com/xcode/xcode-build-optimization-using-6-agent-skills) — Article · Topics: AI Development · Testing · Xcode
  **NeKI brief:** Presents six focused agent skills for inspecting Xcode build reports, dependency graphs, and compiler hotspots. The separation turns build optimization into repeatable diagnostics while keeping proposed settings changes tied to measured bottlenecks.
- [🔍 How fast can each CI/CD service build your app?](https://blog.codemagic.io/build-speed-benchmark-comparison) — Article · Topics: CI/CD & Automation · Concurrency
  **NeKI brief:** Examines How fast can each CI/CD service build your app? in the context of CI/CD & Automation and Concurrency. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [AI Productivity Paradox Report by Faros AI](https://www.faros.ai/blog/ai-software-engineering) — Article · Topics: AI Development
  **NeKI brief:** Examines AI Productivity Paradox Report by Faros AI in the context of AI Development. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [OpenAI Codex](https://developers.openai.com/codex/pricing) — Article · Topics: AI Development
  **NeKI brief:** Examines OpenAI Codex in the context of AI Development. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [CodeRabbit](https://www.coderabbit.ai/pricing) — Article · Topics: AI Development
  **NeKI brief:** Examines CodeRabbit in the context of AI Development. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [CodeAnt AI](https://www.codeant.ai/pricing) — Article · Topics: AI Development
  **NeKI brief:** Examines CodeAnt AI in the context of AI Development. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Qodo](https://www.qodo.ai/pricing) — Article · Topics: AI Development
  **NeKI brief:** Examines Qodo in the context of AI Development. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Macroscope](https://docs.macroscope.com/pricing) — Article · Topics: Macros & Metaprogramming
  **NeKI brief:** Examines Macroscope in the context of Macros & Metaprogramming. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Cursor BugBot](https://cursor.com/pricing) — Article
  **NeKI brief:** Examines Cursor BugBot in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Claude Review](https://claude.com/pricing) — Article
  **NeKI brief:** Examines Claude Review in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Greptile](https://www.greptile.com/pricing) — Article
  **NeKI brief:** Examines Greptile in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Graphite](https://graphite.com/pricing) — Article
  **NeKI brief:** Examines Graphite in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 84](https://ioscinewsletter.com/issues/84)

- Published: `2025-12-31T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on check out our latest post on the Helm blog, GitHub’s Platform fee explained, and How monday.com cut their CI build times in half. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🤖 How to use the Subprocess Swift Package to run commands from Swift](https://swiftdevjournal.com/posts/subprocess) — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Walks through how to use the Subprocess Swift Package to run commands from Swift, with practical context for Developer Tools and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [✂️ How monday.com cut their CI build times in half](https://tuist.dev/case-studies/monday) — Article · Topics: Architecture · CI/CD & Automation
  **NeKI brief:** Examines How monday.com cut their CI build times in half in the context of Architecture and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🪝 How the new App Store Connect webhooks can power your automations](https://en.zhgchg.li/posts/zrealm-dev/app-store-connect-api-webhook-automate-ci-cd-workflows-seamlessly-7c0974856393) — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem
  **NeKI brief:** Examines How the new App Store Connect webhooks can power your automations in the context of App Distribution & Store Operations and Apple Platform Ecosystem. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Mark Szymczyk](https://mastodon.world/@swiftdevjournal) — Article · Topics: Swift · Swift Package Manager
  **NeKI brief:** Mark shows how to use instrument to profile your app, spot views with high update frequency and investigate the roots of unnecessary re-renders.
- [🐙 GitHub’s Platform fee explained](https://cloud.namespace.so/pd3382pdfrpeq/updates/github-pricing-dec16-2025) — Article · Topics: Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Examines GitHub’s Platform fee explained in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [check out our latest post on the Helm blog](https://helm-app.com/changelog/helm-2025-past-present-future) — Article · Topics: Testing
  **NeKI brief:** Examines check out our latest post on the Helm blog in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 83](https://ioscinewsletter.com/issues/83)

- Published: `2025-12-16T00:00:00.000Z`

**Topics:** Accessibility · CI/CD & Automation · macOS & AppKit · Performance · Personal Essays · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Fastlane alternative - Codemagic CLI tools, Install mobile apps from CI artifacts, and Automated Accessibility testing with UI Tests. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Fastlane alternative - Codemagic CLI tools](https://github.com/codemagic-ci-cd/cli-tools/tree/master) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Fastlane alternative - Codemagic CLI tools, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🧪 Automated Accessibility testing with UI Tests](https://github.com/Steady5063/iOS-Automated-Accessibility-Example-Lib) — Source repository · Topics: Accessibility · Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for Automated Accessibility testing with UI Tests, relevant to Accessibility and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🎥 [FREE WEBINAR] Running iOS Automated Tests on Real Devices](https://streamyard.com/watch/6UKiHuAgBQb7) — Article · Topics: CI/CD & Automation · Personal Essays · Testing
  **NeKI brief:** Examines FREE WEBINAR] Running iOS Automated Tests on Real Devices in the context of CI/CD & Automation and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🎩 Install mobile apps from CI artifacts](https://shopify.engineering/shopify-tophat-mobile-developer-testing) — Article · Topics: Testing
  **NeKI brief:** Examines Install mobile apps from CI artifacts in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🇪🇺 Bitrise has opened a Data Center in the European Union](https://bitrise.io/blog/post/our-eu-data-center-is-live-with-next-gen-hardware) — Article
  **NeKI brief:** Examines Bitrise has opened a Data Center in the European Union in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 82](https://ioscinewsletter.com/issues/82)

- Published: `2025-12-01T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Swift · Swift Package Manager · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on How could AI understand Xcode build logs?, xcsift, and Workshop] How to improve your SwiftUI app’s performance with Xcode…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [xcsift](https://github.com/ldomaradzki/xcsift) — Source repository · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** xcsift condenses xcodebuild output so coding agents receive actionable build and test diagnostics instead of full verbose logs. Use it when agent context windows are consumed by compiler noise rather than failures requiring repair.
- [🤖 How could AI understand Xcode build logs?](https://tuist.dev/blog/2025/11/27/teaching-ai-to-read-xcode-builds) — Article · Topics: AI Development · Xcode
  **NeKI brief:** Presents Teaching AI to Read Xcode Builds, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [📦 A list of ready-to-use GitHub Actions workflows for Swift Packages](https://danielsaidi.com/blog/2025/11/26/improving-swift-package-scripts-with-github-action-workflows) — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Examines A list of ready-to-use GitHub Actions workflows for Swift Packages in the context of Developer Tools and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⏭️ Skip unnecessary CI/CD runs with Git Hooks](https://useyourloaf.com/blog/format-swift-with-a-git-commit-hook) — Article · Topics: CI/CD & Automation · Developer Tools · Personal Essays
  **NeKI brief:** Uses Xcode’s bundled swift-format with repository or parent-directory configuration, then runs it from a pre-commit hook over staged Swift files. The workflow makes formatting automatic while retaining --no-verify as an explicit emergency escape hatch.

## [Issue 81](https://ioscinewsletter.com/issues/81)

- Published: `2025-11-24T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Developer Tools · Objective-C & Cocoa · Personal Essays · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Fastlane alternative - Codemagic CLI tools, WEBINAR RECORDING] Automate your app’s releases with AWS, and set up code and instructions in this amazing example project. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Fastlane alternative - Codemagic CLI tools](https://github.com/codemagic-ci-cd/cli-tools/tree/master) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Fastlane alternative - Codemagic CLI tools, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🎥 [WEBINAR RECORDING] Automate your app’s releases with AWS](https://streamyard.com/watch/WfUTdS8snB6i) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Summarises FREE WEBINAR] Automate your app’s releases with AWS for Developer Tools. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [set up code and instructions in this amazing example project](https://github.com/sebsto/amplify-ios-getting-started/tree/main) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for set up code and instructions in this amazing example project, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🚀 Set up iOS CI/CD on Azure DevOps](https://brightinventions.pl/blog/first-ios-ci-in-azure-devops) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Set up iOS CI/CD on Azure DevOps in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 80](https://ioscinewsletter.com/issues/80)

- Published: `2025-11-10T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Performance · Swift · SwiftUI · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Level up your iOS CI/CD: top tips for success, This is how Back Market made their iOS clean builds 40% faster, and FREE WEBINAR] Automate your app’s releases with AWS. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Level up your iOS CI/CD: top tips for success](https://bitrise.io/whitepapers/level-up-your-ios-game-tips-for-speeding-up-your-continuous-integration) — Article · Topics: CI/CD & Automation · Graphics, Media & Games
  **NeKI brief:** Discusses Save Time on Every Build and Test Run in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [💨 This is how Back Market made their iOS clean builds 40% faster](https://engineering.backmarket.com/back-market-x-tuist-part-i-why-we-moved-our-ios-project-to-tuist-f161cf914700) — Article
  **NeKI brief:** Examines This is how Back Market made their iOS clean builds 40% faster in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🎥 [FREE WEBINAR] Automate your app’s releases with AWS](https://streamyard.com/watch/WfUTdS8snB6i) — Article · Topics: Developer Tools
  **NeKI brief:** Summarises FREE WEBINAR] Automate your app’s releases with AWS for Developer Tools. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [👀 A sneak peek into RightMove’s CI/CD set up](https://bitrise.io/blog/post/behind-the-scenes-rightmove-mobile-transformation-with-bitrise) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines A sneak peek into RightMove’s CI/CD set up in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🆕 What’s new in GitHub Actions](https://github.blog/changelog/2025-11-06-new-releases-for-github-actions-november-2025) — Article · Topics: Developer Tools
  **NeKI brief:** Summarises What’s new in GitHub Actions for Developer Tools. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.

## [Issue 79](https://ioscinewsletter.com/issues/79)

- Published: `2025-11-02T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · How I set up Helm’s CI/CD

**NeKI brief:** Collects this edition’s CI/CD reading on How this app saved $4000+ every month with self-hosted CI/CD Runners, How to speed up your app’s builds, and Improvements to review submissions in App Store Connect. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🚀 How to speed up your app’s builds](https://www.avanderlee.com/optimization/analysing-build-performance-xcode) — Article · Topics: CI/CD & Automation · Performance · Xcode
  **NeKI brief:** Uses Xcode's build reports and timing data to identify slow compilation, then narrows work to expensive files, type checking, and dependency structure. The workflow turns an otherwise vague 'build is slow' complaint into measurable candidates.
- [🎥 Speed up your CI/CD pipelines with Selective Testing](https://www.youtube.com/watch?v=U1fJQRbq-TY) — Video · Topics: CI/CD & Automation · Swift · Testing
  **NeKI brief:** Records Speed up your CI/CD pipelines with Selective Testing as a visual walkthrough relevant to CI/CD & Automation and Swift. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [📈 spmgraph: A CLI tool to Visualize your Swift Dependency Graph](https://github.com/getyourguide/spmgraph) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for spmgraph: A CLI tool to Visualize your Swift Dependency Graph, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [🖥️ How this app saved $4000+ every month with self-hosted CI/CD Runners](https://jeffverkoeyen.com/blog/2025/10/17/SelfHostingMacMinis) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines How this app saved $4000+ every month with self-hosted CI/CD Runners in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🤩 Improvements to review submissions in App Store Connect](https://9to5mac.com/2025/10/29/apple-adds-new-app-store-submission-and-marketing-features-will-phase-out-promo-codes-in-2026) — Tutorial · Topics: App Distribution & Store Operations · Developer Community & Business
  **NeKI brief:** Examines Improvements to review submissions in App Store Connect in the context of App Distribution & Store Operations and Developer Community & Business. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 78](https://ioscinewsletter.com/issues/78)

- Published: `2025-10-13T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · SwiftLeeds 2025

**NeKI brief:** Collects this edition’s CI/CD reading on Run your entire CI/CD pipeline in AWS, CircleCI Xcode version deprecations, and How to test Swift CLIs using GitHub Actions. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Run your entire CI/CD pipeline in AWS](https://aws.amazon.com/blogs/aws/announcing-amazon-ec2-m4-and-m4-pro-mac-instances) — Article · Topics: CI/CD & Automation · Performance · Testing
  **NeKI brief:** Examines Run your entire CI/CD pipeline in AWS in the context of CI/CD & Automation and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 How to test Swift CLIs using GitHub Actions](https://www.ioscoffeebreak.com/issue/issue59) — Article · Topics: Developer Tools · Swift · Testing
  **NeKI brief:** Walks through how to test Swift CLIs using GitHub Actions, with practical context for Developer Tools and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🚨 CircleCI Xcode version deprecations](https://circleci.com/changelog/deprecation-of-eol-xcode-versions) — Article · Topics: Xcode
  **NeKI brief:** Examines CircleCI Xcode version deprecations in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🐙 GitHub Dependabot upcoming deprecations](https://github.blog/changelog/2025-10-07-upcoming-changes-to-github-dependabot-pull-request-comment-commands) — Article · Topics: Developer Tools
  **NeKI brief:** Examines GitHub Dependabot upcoming deprecations in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 77](https://ioscinewsletter.com/issues/77)

- Published: `2025-10-06T00:00:00.000Z`

**Topics:** AI Development · CI/CD & Automation · Combine & Reactive Programming · Developer Tools · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · How do you automate your app’s release process?

**NeKI brief:** Collects this edition’s CI/CD reading on Use your SwiftUI Previews as Snapshot Tests!, How to reduce your build times with Xcode’s compilation caching, and Start formatting your CI/CD output with AI in mind. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Use your SwiftUI Previews as Snapshot Tests!](https://screenshotbot.io/blog/swiftui-previews-and-prefire-free-snapshot-tests) — Article · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** Examines Use your SwiftUI Previews as Snapshot Tests! in the context of Swift and SwiftUI. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [xcsift](https://github.com/ldomaradzki/xcsift) — Source repository · Topics: AI Development · CI/CD & Automation · Developer Tools
  **NeKI brief:** xcsift condenses xcodebuild output so coding agents receive actionable build and test diagnostics instead of full verbose logs. Use it when agent context windows are consumed by compiler noise rather than failures requiring repair.
- [🐙 Use GitHub Copilot directly from the Terminal](https://github.blog/changelog/2025-09-25-github-copilot-cli-is-now-in-public-preview) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Examines Use GitHub Copilot directly from the Terminal in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Anthropic’s very popular Claude Code](https://www.claude.com/product/claude-code) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Examines Anthropic’s very popular Claude Code in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🎥 CI/CD for iOS Developers webinar recording](https://streamyard.com/ik659maf7b32) — Article · Topics: CI/CD & Automation · Combine & Reactive Programming
  **NeKI brief:** Examines CI/CD for iOS Developers webinar recording in the context of CI/CD & Automation and Combine & Reactive Programming. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔨 How to reduce your build times with Xcode’s compilation caching](https://bitrise.io/blog/post/accelerate-ios-builds-with-xcode-26-compilation-caching-on-bitrise) — Article · Topics: Xcode
  **NeKI brief:** Walks through how to reduce your build times with Xcode’s compilation caching, with practical context for Xcode. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [If you’re interested in the code that I used for the webinar, check out this step by step guide that I put together.](https://pol.link/ci-cd-for-ios-workshop) — Tutorial · Topics: CI/CD & Automation
  **NeKI brief:** Examines If you’re interested in the code that I used for the webinar, check out this step by step guide that I put… in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧠 Start formatting your CI/CD output with AI in mind](https://ldomaradzki.com/blog/stop-wasting-context-build-output) — Article · Topics: AI Development · CI/CD & Automation
  **NeKI brief:** Examines Start formatting your CI/CD output with AI in mind in the context of AI Development and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 76](https://ioscinewsletter.com/issues/76)

- Published: `2025-10-01T00:00:00.000Z`

**Topics:** AI Development · CI/CD & Automation · Foundation & Data Formats · Performance · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · Helm 2.0 is here!

**NeKI brief:** Collects this edition’s CI/CD reading on Run your entire CI/CD pipeline in AWS, this update post we have written, and Is your project ready to scale?. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Run your entire CI/CD pipeline in AWS](https://aws.amazon.com/ec2/instance-types/mac) — Article · Topics: CI/CD & Automation · Performance · Testing
  **NeKI brief:** Examines Run your entire CI/CD pipeline in AWS in the context of CI/CD & Automation and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚖️ Is your project ready to scale?](https://tuist.dev/blog/2025/09/22/scale) — Article · Topics: Dependency Injection · Swift · Testing
  **NeKI brief:** Examines Is your project ready to scale? in the context of Dependency Injection and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💪 How to install Xcode 26’s Metal Toolchain on CI/CD](https://www.polpiella.dev/metal-toolchain-ci-cd) — Article · Topics: CI/CD & Automation · Graphics, Media & Games · Xcode
  **NeKI brief:** Shows provisioning Xcode's Metal toolchain in CI/CD. Use it when a project compiles Metal shaders or GPU code outside a developer machine and a runner must install the matching components reproducibly.
- [🧠 Profile your Foundation Models calls in Xcode 26](https://artemnovichkov.com/blog/foundation-models-profiling-with-xcode-instruments) — Article · Topics: AI Development · Foundation & Data Formats · Performance
  **NeKI brief:** Artem shows how to profile and optimize Foundation Models performance using Xcode Instruments, tracking response time, token usage and tool calls to help developers improve performance on real devices.
- [💪 ReleaseTools: A lightweight alternative to Fastlane written entirely in Swift](https://elegantchaos.com/2025/09/26/release-tools.html) — Article · Topics: CI/CD & Automation · Cross-Platform & Web · Swift
  **NeKI brief:** Summarises ReleaseTools: A lightweight alternative to Fastlane written entirely in Swift for CI/CD & Automation and Cross-Platform & Web. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [this update post we have written](https://helm-app.com/changelog/helm-2-0) — Article
  **NeKI brief:** Examines this update post we have written in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 75](https://ioscinewsletter.com/issues/75)

- Published: `2025-09-21T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Graphics, Media & Games · macOS & AppKit · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · Apple’s 26 release is finally here!

**NeKI brief:** Collects this edition’s CI/CD reading on Fastlane alternative - Codemagic CLI tools, Use Diagnostics to improve user support and debug faster, and blog post about my debugging process. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🚀 Fastlane alternative - Codemagic CLI tools](https://github.com/codemagic-ci-cd/cli-tools/tree/master) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Fastlane alternative - Codemagic CLI tools, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [💪 Use Diagnostics to improve user support and debug faster](https://www.avanderlee.com/debugging/introducing-diagnostics-improved-debugging-and-user-support) — Article · Topics: Concurrency · Developer Tools
  **NeKI brief:** Describes collecting structured user diagnostics—logs, context, and app state—to give an AI agent enough evidence to reproduce a bug. The workflow connects an in-app report to faster triage without requiring a live debugger session.
- [blog post about my debugging process](https://www.polpiella.dev/how-i-fix-bugs-in-my-apps) — Article · Topics: Concurrency · Developer Tools
  **NeKI brief:** Describes an evidence-first bug-fixing workflow that captures reproduction, narrows the failing path, and adds regression coverage. Useful as a practical debugging process rather than a framework recipe.
- [✨ Build your command-line tools in Swift](https://swifttoolkit.dev/posts/argument-parser-gems-2) — Article · Topics: Swift
  **NeKI brief:** Examines Build your command-line tools in Swift in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [👋 macOS 13 GitHub-hosted images are closing down](https://github.blog/changelog/2025-09-05-github-actions-ai-labeler-and-moderator-with-the-github-models-inference-api) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Examines Automatically triage and moderate GitHub issues in the context of AI Development and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚠️ Node 20 will soon be deprecated on GitHub Actions](https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Node 20 will soon be deprecated on GitHub Actions in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 74](https://ioscinewsletter.com/issues/74)

- Published: `2025-09-10T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Career & Practice · Developer Tools · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · Apple Event week!

**NeKI brief:** Collects this edition’s CI/CD reading on How to generate GitHub Actions workflows automatically, Sam Deane, and An all-you-need GitHub Action for building Swift projects. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🤖 How to generate GitHub Actions workflows automatically](https://elegantchaos.com/2025/08/28/action-builder.html) — Article · Topics: Cross-Platform & Web · Developer Tools · Swift
  **NeKI brief:** Walks through how to generate GitHub Actions workflows automatically, with practical context for Cross-Platform & Web and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [📦 An all-you-need GitHub Action for building Swift projects](https://brightdigit.com/tutorials/swift-build) — Tutorial · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Explains using the swift-build GitHub Action to run Swift Package Manager builds and tests on macOS and Linux. Use it as a compact cross-platform CI starting point before adding caching, matrices, or release artifacts.
- [swift-build](https://github.com/brightdigit/swift-build) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for swift-build, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [🧰 Automating Swift binary releases using GitHub Actions](https://www.ioscoffeebreak.com/issue/issue58) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** Summarises Automating Swift binary releases using GitHub Actions for Developer Tools and Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [🐙 Automatically triage and moderate GitHub issues](https://github.blog/changelog/2025-09-05-github-actions-ai-labeler-and-moderator-with-the-github-models-inference-api) — Article · Topics: AI Development · Developer Career & Practice · Developer Tools
  **NeKI brief:** Examines Automatically triage and moderate GitHub issues in the context of AI Development and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 72](https://ioscinewsletter.com/issues/72)

- Published: `2025-07-14T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · AI writes code Fast, CI/CD keeps it Safe

**NeKI brief:** Collects this edition’s CI/CD reading on Fastlane alternative - Codemagic CLI tools, Important updates to GitHub-hosted macOS runners, and Uploading your app to TestFlight using GitHub Actions. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [✨ How to build delight Swift CLIs](https://swifttoolkit.dev/posts/terminal-utilities) — Article · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Walks through how to build delight Swift CLIs, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🚀 Fastlane alternative - Codemagic CLI tools](https://github.com/codemagic-ci-cd/cli-tools/tree/master) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Fastlane alternative - Codemagic CLI tools, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [⚠️ Important updates to GitHub-hosted macOS runners](https://github.blog/changelog/2025-07-11-upcoming-changes-to-macos-hosted-runners-macos-latest-migration-and-xcode-support-policy-updates) — Article · Topics: Developer Tools · macOS & AppKit · Testing
  **NeKI brief:** Examines Important updates to GitHub-hosted macOS runners in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🏷️ Uploading your app to TestFlight using GitHub Actions](https://nowham.dev/posts/github_actions_testflight) — Article · Topics: App Distribution & Store Operations · Developer Tools · Testing
  **NeKI brief:** Examines Uploading your app to TestFlight using GitHub Actions in the context of App Distribution & Store Operations and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 A decentralized CLI tool manager](https://albertodebortoli.com/2025/07/13/how-to-implement-a-decentralised-cli-tool-manager) — Article · Topics: CI/CD & Automation · Swift
  **NeKI brief:** Examines A decentralized CLI tool manager in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✂️ How Duolingo deleted 1% of their code using this Open Source tool](https://blog.sentry.io/an-open-source-sdk-for-finding-dead-code) — Article
  **NeKI brief:** Examines How Duolingo deleted 1% of their code using this Open Source tool in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 71](https://ioscinewsletter.com/issues/71)

- Published: `2025-06-30T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · Why filing Apple Feedback is not a waste of time

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic makes Apple M2 machines available, even on the free tier!, How to set up a Swift Package registry, and Getting started with Apple’s Docker alternative. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📦 How to set up a Swift Package registry](https://albertodebortoli.com/2025/06/06/how-to-setup-a-swift-package-registry-in-artifactory) — Article · Topics: Concurrency · Swift · Swift Package Manager
  **NeKI brief:** Walks through how to set up a Swift Package registry, with practical context for Concurrency and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🫙 Getting started with Apple’s Docker alternative](https://swifttoolkit.dev/posts/container) — Article · Topics: Apple Platform Ecosystem · Product Design · Swift
  **NeKI brief:** Examines Getting started with Apple’s Docker alternative in the context of Apple Platform Ecosystem and Product Design. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Container](https://github.com/apple/container) — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Product Design
  **NeKI brief:** Apple Container provides container tooling for macOS development environments. Use it when isolating builds or services on Apple Silicon, while checking runtime constraints and image compatibility before replacing existing VM or CI workflows.
- [🧪 How to run Unit Tests on CI/CD](https://nowham.dev/posts/github_actions_unit_tests) — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **NeKI brief:** Walks through how to run Unit Tests on CI/CD, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Codemagic makes Apple M2 machines available, even on the free tier!](https://codemagic.io/start) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Speed up your launch times with this Open Source tool](https://blog.sentry.io/open-source-tool-speed-up-ios-app-launch) — Article · Topics: Performance
  **NeKI brief:** Examines Speed up your launch times with this Open Source tool in the context of Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Sentry announced that they were acquiring Emerge Tools](https://blog.sentry.io/emerge-tools-is-now-a-part-of-sentry) — Article · Topics: Performance
  **NeKI brief:** Summarises Sentry announced that they were acquiring Emerge Tools for Performance. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.

## [Issue 70](https://ioscinewsletter.com/issues/70)

- Published: `2025-06-15T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · Apple Platform Ecosystem · CI/CD & Automation · Performance · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · Must-watch WWDC Developer Tools sessions

**NeKI brief:** Collects this edition’s CI/CD reading on iOS CI Newsletter - Issue #70. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

## [Issue 68](https://ioscinewsletter.com/issues/68)

- Published: `2025-05-18T00:00:00.000Z`

**Topics:** CI/CD & Automation · Cross-Platform & Web · Developer Tools · Security & Privacy · Swift · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · My WWDC Wishlist

**NeKI brief:** Collects this edition’s CI/CD reading on How Secure Is Your Mobile CI/CD Pipeline?, How to analyze your app’s bundle size with Tuist, and Xtool: A cross-platform Xcode replacement. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🧪 Xtool: A cross-platform Xcode replacement](https://forums.swift.org/t/xtool-cross-platform-xcode-replacement-build-ios-apps-on-linux-and-more/79803) — Article · Topics: Cross-Platform & Web · Swift · Xcode
  **NeKI brief:** Presents xtool: cross-platform xcode replacement for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🔐 CodeQL now supports Swift 6.1](https://github.blog/changelog/2025-05-14-codeql-support-for-swift-6-1-in-version-2-21-2) — Article · Topics: Developer Tools · Security & Privacy · Swift
  **NeKI brief:** Examines CodeQL now supports Swift 6.1 in the context of Developer Tools and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [GitHub’s Code Scanning feature](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql) — Source repository · Topics: Developer Tools · Security & Privacy · Swift
  **NeKI brief:** Provides the source and change history for GitHub’s Code Scanning feature, relevant to Developer Tools and Security & Privacy. Inspect its implementation, open issues, and release state before adopting the approach.
- [2.21.2 of CodeQL](https://codeql.github.com/docs/codeql-overview/codeql-changelog/codeql-cli-2.21.2) — Source repository · Topics: Developer Tools · Security & Privacy · Swift
  **NeKI brief:** Provides the source and change history for 2.21.2 of CodeQL, relevant to Developer Tools and Security & Privacy. Inspect its implementation, open issues, and release state before adopting the approach.
- [🪝How to use Git Hooks for iOS projects](https://nowham.dev/posts/git_hooks) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Walks through how to use Git Hooks for iOS projects, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [How Secure Is Your Mobile CI/CD Pipeline?](https://appcircle.io/blog/mobile-ci-cd-security-top-5-best-practices) — Article · Topics: CI/CD & Automation · Security & Privacy
  **NeKI brief:** Examines How Secure Is Your Mobile CI/CD Pipeline? in the context of CI/CD & Automation and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 How to analyze your app’s bundle size with Tuist](https://tuist.dev/blog/2025/05/15/bundle-size-analysis) — Article
  **NeKI brief:** Walks through how to analyze your app’s bundle size with Tuist, with practical context for Apple-platform engineering. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.

## [Issue 67](https://ioscinewsletter.com/issues/67)

- Published: `2025-05-04T00:00:00.000Z`

**Topics:** Apple Platform Ecosystem · CI/CD & Automation · Cross-Platform & Web · Developer Community & Business · Personal Essays · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · Automating Multiplatform App Releases

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic makes Apple M2 machines available, even on the free tier!, FREE Webinar: Automating Multiplatform App Releases, and How does an app like Netflix write Unit Tests?. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🎥 FREE Webinar: Automating Multiplatform App Releases](https://streamyard.com/watch/BwQ2t4Q5aCkk) — Article · Topics: Apple Platform Ecosystem · CI/CD & Automation
  **NeKI brief:** Summarises FREE Webinar: Automating Multiplatform App Releases for Apple Platform Ecosystem and CI/CD & Automation. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [💨 Speed up your CI/CD pipelines by running Unit Tests in parallel](https://nowham.dev/posts/parallelize_unit_tests) — Article · Topics: CI/CD & Automation · Personal Essays · Testing
  **NeKI brief:** Examines Speed up your CI/CD pipelines by running Unit Tests in parallel in the context of CI/CD & Automation and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Codemagic makes Apple M2 machines available, even on the free tier!](https://codemagic.io/start) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🆓 Draft Pull Requests are now available in all repositories](https://github.blog/changelog/2025-05-01-draft-pull-requests-are-now-available-in-all-repositories) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Draft Pull Requests are now available in all repositories in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 66](https://ioscinewsletter.com/issues/66)

- Published: `2025-04-20T00:00:00.000Z`

**Topics:** AI Development · App Distribution & Store Operations · CI/CD & Automation · Developer Community & Business · Developer Tools · Swift

**Sections:** Stay up to date with the latest iOS CI/CD news · Enter the Automation MCP Server era!

**NeKI brief:** Collects this edition’s CI/CD reading on Level Up Your iOS Code Reviews: Best Practices for High-Quality…, the Model Context Protocol, a new standard for providing context…, and ChatGPT. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [this tutorial on how to build an MCP Server in Swift](https://www.artemnovichkov.com/blog/creating-mcp-servers-in-swift) — Tutorial · Topics: AI Development · Swift
  **NeKI brief:** Artem explains how to create an MCP server (Model Context Protocol) that can be used to connect LLMs model with the tools that we use everyday using the Swift programming language.
- [🤖 Interacting with Bitrise from an AI Assistant](https://bitrise.io/blog/post/chat-with-your-builds-ci-and-more-introducing-the-bitrise-mcp-server) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Examines Interacting with Bitrise from an AI Assistant in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [ready-to-use MCP Servers](https://github.com/modelcontextprotocol/servers) — Source repository · Topics: AI Development · Developer Community & Business · Developer Tools
  **NeKI brief:** Provides the source and change history for ready-to-use MCP Servers, relevant to AI Development and Developer Community & Business. Inspect its implementation, open issues, and release state before adopting the approach.
- [Linear](https://github.com/jerhadf/linear-mcp-server) — Source repository · Topics: AI Development · Developer Community & Business · Developer Tools
  **NeKI brief:** Provides the source and change history for Linear, relevant to AI Development and Developer Community & Business. Inspect its implementation, open issues, and release state before adopting the approach.
- [Filesystem](https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem) — Source repository · Topics: AI Development · Developer Community & Business · Developer Tools
  **NeKI brief:** Provides the source and change history for Filesystem, relevant to AI Development and Developer Community & Business. Inspect its implementation, open issues, and release state before adopting the approach.
- [GitHub](https://github.com/modelcontextprotocol/servers/blob/main/src/github) — Source repository · Topics: AI Development · Developer Community & Business · Developer Tools
  **NeKI brief:** Provides the source and change history for GitHub, relevant to AI Development and Developer Community & Business. Inspect its implementation, open issues, and release state before adopting the approach.
- [Slack](https://github.com/modelcontextprotocol/servers/blob/main/src/slack) — Source repository · Topics: AI Development · Developer Community & Business · Developer Tools
  **NeKI brief:** Provides the source and change history for Slack, relevant to AI Development and Developer Community & Business. Inspect its implementation, open issues, and release state before adopting the approach.
- [🍎 Can your AI Assistant help you with App Store Connect issues?](https://github.com/JoshuaRileyDev/app-store-connect-mcp-server) — Source repository · Topics: AI Development · App Distribution & Store Operations · Developer Tools
  **NeKI brief:** Provides the source and change history for Can your AI Assistant help you with App Store Connect issues?, relevant to AI Development and App Distribution & Store Operations. Inspect its implementation, open issues, and release state before adopting the approach.
- [Level Up Your iOS Code Reviews: Best Practices for High-Quality Pull Requests](https://appcircle.io/blog/ios-code-review-practices-for-efficient-pull-requests) — Article · Topics: Code Quality
  **NeKI brief:** Examines Level Up Your iOS Code Reviews: Best Practices for High-Quality Pull Requests in the context of Code Quality. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🤖 Interacting with GitHub Actions from an AI Assistant](https://github.com/ko1ynnky/github-actions-mcp-server) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** Provides the source and change history for Interacting with GitHub Actions from an AI Assistant, relevant to AI Development and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🚀 Is fastlane the right tool for Mobile Automation in 2025?](https://tuist.dev/blog/2025/04/15/automation-in-swift-projects) — Article · Topics: CI/CD & Automation · Swift
  **NeKI brief:** Examines Is fastlane the right tool for Mobile Automation in 2025? in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [the Model Context Protocol, a new standard for providing context to LLMs](https://www.anthropic.com/news/model-context-protocol) — Article · Topics: AI Development
  **NeKI brief:** Discusses Model Context Protocol in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [📦 Inspect and secure your app’s .ipa files](https://www.artemnovichkov.com/blog/how-to-inspect-ipa-files) — Article
  **NeKI brief:** In this original article, Artem provides a comprehensive guide on examining the contents of iOS application packages (.ipa files) and highlights common security pitfalls to avoid.

## [Issue 65](https://ioscinewsletter.com/issues/65)

- Published: `2025-04-06T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Product Design · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · How to use GitHub Actions as CI/CD for your Swift projects

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic makes Apple M2 machines available, even on the free tier!, Webinar recording, and Workflow that runs unit tests on all available platforms on every…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Webinar recording](https://streamyard.com/asubu9a35gcn) — Article · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Examines Webinar recording in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Workflow that runs unit tests on all available platforms on every push to main and every push to a Pull Request targetting the main branch](https://github.com/polpielladev/reading-time/blob/main/.github/workflows/main.yml) — Source repository · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Workflow that runs unit tests on all available platforms on every push to main and every push to a Pull…, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Workflow that runs when on every new tag with a Semver version as the name that compiles executables for each available platform and creates a GitHub release.](https://github.com/polpielladev/reading-time/blob/main/.github/workflows/release.yml) — Source repository · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Workflow that runs when on every new tag with a Semver version as the name that compiles executables for each…, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [📦 Swiftly 1.0: Apple’s own Swift toolchain manager](https://www.swift.org/blog/introducing-swiftly_10) — Article · Topics: Swift · Testing · Xcode
  **NeKI brief:** This technical resource covers Swiftly 1.0 as a Swift toolchain manager. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [🚀 How to automate App Store screenshot generation for macOS apps](https://www.jessesquires.com/blog/2025/03/24/automate-perfect-mac-screenshots) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Community & Business
  **NeKI brief:** Walks through how to automate App Store screenshot generation for macOS apps, with practical context for App Distribution & Store Operations and CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🐙 GitHub Copilot code review now has Swift support](https://github.blog/changelog/2025-04-04-copilot-code-review-now-generally-available) — Article · Topics: AI Development · Code Quality · Developer Tools
  **NeKI brief:** Examines GitHub Copilot code review now has Swift support in the context of AI Development and Code Quality. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Static Linux SDKs](https://www.swift.org/documentation/articles/static-linux-getting-started.html) — Article · Topics: Cross-Platform & Web · Product Design · Swift
  **NeKI brief:** Examines Static Linux SDKs in the context of Cross-Platform & Web and Product Design. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚙️ How to Cross-Compile Swift projects to other platforms](https://khanwinter.com/2025-03-29-Cross-Compiling-Swift) — Article · Topics: Product Design · Swift
  **NeKI brief:** Walks through how to Cross-Compile Swift projects to other platforms, with practical context for Product Design and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Codemagic makes Apple M2 machines available, even on the free tier!](https://codemagic.io/start) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [the Vapor team built an action that uses Swiftly under the hood and that installs any version of Swift you want as part of your GitHub Actions workflows](https://github.com/vapor/swiftly-action) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for the Vapor team built an action that uses Swiftly under the hood and that installs any version of Swift you…, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [✂️ How Duolingo reduced 70% of their manual regression tests using AI](https://blog.duolingo.com/reduced-regression-testing) — Article · Topics: AI Development · Testing
  **NeKI brief:** Examines How Duolingo reduced 70% of their manual regression tests using AI in the context of AI Development and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 64](https://ioscinewsletter.com/issues/64)

- Published: `2025-03-23T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Developer Tools · Macros & Metaprogramming · Swift · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 📦 FREE Webinar: CI/CD for Swift Packages

**NeKI brief:** Collects this edition’s CI/CD reading on Discover the Top 10 Best Practices in App Distribution, follow me on your social media of choice, and FREE Webinar: CI/CD for Swift Packages. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📦 FREE Webinar: CI/CD for Swift Packages](https://streamyard.com/watch/62AzM2xGJ2hB) — Article · Topics: CI/CD & Automation · Swift · Swift Package Manager
  **NeKI brief:** Examines FREE Webinar: CI/CD for Swift Packages in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 How to build an iOS app using fastlane](https://nowham.dev/posts/build_app_with_fastlane) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Walks through how to build an iOS app using fastlane, with practical context for CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Discover the Top 10 Best Practices in App Distribution](https://appcircle.io/blog/10-best-practices-in-app-distribution-for-testing) — Article · Topics: CI/CD & Automation · Testing
  **NeKI brief:** Examines Discover the Top 10 Best Practices in App Distribution in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚨 Upcoming breaking changes in GitHub Actions](https://github.blog/changelog/2025-03-20-notification-of-upcoming-breaking-changes-in-github-actions) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines Upcoming breaking changes in GitHub Actions in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🪝 Writing git hooks in Swift](https://swifttoolkit.dev/posts/git-hooks) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** Examines Writing git hooks in Swift in the context of Developer Tools and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [follow me on your social media of choice](https://bento.me/pol) — Article
  **NeKI brief:** Examines follow me on your social media of choice in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 63](https://ioscinewsletter.com/issues/63)

- Published: `2025-03-09T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on set_github_release, we created a PR in the Fastlane repository, and An introduction to fastlane for iOS developers. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📺 Turning your Swift command-line apps into beautiful macOS apps](https://www.swiftyplace.com/blog/building-macos-utiltiy-apps) — Article · Topics: CI/CD & Automation · macOS & AppKit · Swift
  **NeKI brief:** Examines Turning your Swift command-line apps into beautiful macOS apps in the context of CI/CD & Automation and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [set_github_release](https://preview.convertkit-mail2.com/click/dpheh0hzhm/aHR0cHM6Ly9kb2NzLmZhc3RsYW5lLnRvb2xzL2FjdGlvbnMvc2V0X2dpdGh1Yl9yZWxlYXNlLw==) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Summarises set_github_release for CI/CD & Automation and Developer Tools. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [🚀 An introduction to fastlane for iOS developers](https://nowham.dev/posts/into_to_fastlane) — Article · Topics: CI/CD & Automation · Developer Community & Business
  **NeKI brief:** Examines An introduction to fastlane for iOS developers in the context of CI/CD & Automation and Developer Community & Business. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [we created a PR in the Fastlane repository](https://preview.convertkit-mail2.com/click/dpheh0hzhm/aHR0cHM6Ly9naXRodWIuY29tL2Zhc3RsYW5lL2Zhc3RsYW5lL3B1bGwvMjk0NzU=) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines we created a PR in the Fastlane repository in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 62](https://ioscinewsletter.com/issues/62)

- Published: `2025-02-23T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on appstoreconnect-swift-sdk, Check for new ASC API versions automatically, and Test on all available platforms. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [appstoreconnect-swift-sdk](https://github.com/AvdLee/appstoreconnect-swift-sdk) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Check for new ASC API versions automatically:](https://github.com/AvdLee/appstoreconnect-swift-sdk/blob/master/.github/workflows/sync_asc_api.yml) — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Check for new ASC API versions automatically, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [👨‍✈️ GitHub Copilot for Xcode is now generally available](https://github.blog/changelog/2025-02-14-code-completion-in-github-copilot-for-xcode-is-now-generally-available) — Article · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Examines GitHub Copilot for Xcode is now generally available in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Test on all available platforms:](https://github.com/AvdLee/appstoreconnect-swift-sdk/blob/master/.github/workflows/ci.yml) — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Test on all available platforms, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [🧪 Exploring built-in fastlane actions](https://nowham.dev/posts/useful_built_ins) — Article · Topics: CI/CD & Automation · Developer Community & Business
  **NeKI brief:** Examines Exploring built-in fastlane actions in the context of CI/CD & Automation and Developer Community & Business. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [EU’s Digital Markets Act](https://digital-markets-act.ec.europa.eu/index_en) — Article · Topics: Developer Tools
  **NeKI brief:** Examines EU’s Digital Markets Act in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🛸 Emerge tools CLI is available](https://www.emergetools.com/blog/posts/the-emerge-cli) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Emerge tools CLI is available in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🖥️ Bitrise makes M4 Pro runners available](https://bitrise.io/blog/post/introducing-m4-pro-mac-mini-on-bitrise-more-power-speed-efficiency-for-your-ci-cd) — Article
  **NeKI brief:** Examines Bitrise makes M4 Pro runners available in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 61](https://ioscinewsletter.com/issues/61)

- Published: `2025-02-09T00:00:00.000Z`

**Topics:** CI/CD & Automation · macOS & AppKit · Objective-C & Cocoa · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Ready to use UI components for Swift CLIs, Swift beyond Apple app development for some time now, and Running Xcode in unsupported macOS versions. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🍎 Running Xcode in unsupported macOS versions](https://marcelvoss.com/2025/tricking-xcode-into-running-on-an-unsupported-macos) — Article · Topics: Apple Platform Ecosystem · Personal Essays · Xcode
  **NeKI brief:** Examines Running Xcode in unsupported macOS versions in the context of Apple Platform Ecosystem and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [❓ Apple has open-sourced Swift Build: Now what?](https://www.swift.org/blog/the-next-chapter-in-swift-build-technologies) — Article · Topics: Swift · Xcode
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [I would recommend reading this article](https://tuist.dev/blog/2025/02/03/swift-build) — Article · Topics: Swift
  **NeKI brief:** Examines I would recommend reading this article in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔧 Ready to use UI components for Swift CLIs](https://swifttoolkit.dev/posts/noora-package) — Article · Topics: Swift
  **NeKI brief:** Examines Ready to use UI components for Swift CLIs in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift beyond Apple app development for some time now](http://youtube.com/watch?v=LBYFHS8jFKk) — Video · Topics: Swift
  **NeKI brief:** Presents Pol Piella's SwiftLeeds talk on building command-line applications with Swift, using a MusicKit-powered MusiCLI example, Swift Argument Parser, and a SwiftUI view launched from the terminal. Useful for practical server-side and CLI context.

## [Issue 60](https://ioscinewsletter.com/issues/60)

- Published: `2025-01-28T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on The Tuist Swift Package Manager Registry, Package Registry, and How to use Git Flow as your branching strategy. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [👨‍✈️ Give Copilot context about your repository](https://github.blog/changelog/2025-01-21-custom-repository-instructions-are-now-available-for-copilot-on-github-com-public-preview) — Article · Topics: AI Development · Developer Tools
  **NeKI brief:** Examines Give Copilot context about your repository in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 The Tuist Swift Package Manager Registry](https://tuist.dev/blog/2025/01/22/announcing-tuist-registry) — Article · Topics: Apple Platform Ecosystem · Swift · Swift Package Manager
  **NeKI brief:** Examines The Tuist Swift Package Manager Registry in the context of Apple Platform Ecosystem and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Package Registry](https://github.com/swiftlang/swift-package-manager/blob/main/Documentation/PackageRegistry/PackageRegistryUsage.md) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Provides the source and change history for Package Registry, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.

## [Issue 59](https://ioscinewsletter.com/issues/59)

- Published: `2025-01-13T00:00:00.000Z`

**Topics:** CI/CD & Automation · macOS & AppKit · Swift · Swift Package Manager · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Automatically check if a new version of your Swift Package…, Advanced tips to use fastlane like a pro, and How to work with JSON Web Tokens in Swift. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🔐 How to work with JSON Web Tokens in Swift](https://swiftonserver.com/2025/jwt-kit) — Article · Topics: Swift
  **NeKI brief:** Walks through how to work with JSON Web Tokens in Swift, with practical context for Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [⛓️‍💥 Automatically check if a new version of your Swift Package introduces breaking changes](https://www.adyen.com/knowledge-hub/swift-api-diff) — Article · Topics: Swift · Swift Package Manager
  **NeKI brief:** Presents preventing accidental api breaks for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🧪 Advanced tips to use fastlane like a pro](https://nowham.dev/posts/intermediate_fastlane) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Advanced tips to use fastlane like a pro in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💪 Struggling to get back into a routine after the break? Check out this article](https://david-smith.org/blog/2025/01/10/accomplish-one-thing) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Struggling to get back into a routine after the break? Check out this article in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [make sure you read this article!](https://newsletter.pragmaticengineer.com/p/how-ai-will-change-software-engineering) — Article · Topics: AI Development
  **NeKI brief:** Presents This article from The Pragmatic Engineer, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.

## [Issue 58](https://ioscinewsletter.com/issues/58)

- Published: `2024-12-29T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · Architecture · CI/CD & Automation · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🥇 How a single Xcode setting can speed up your builds

**NeKI brief:** Collects this edition’s CI/CD reading on Build High-Performance Chat Experiences Without the Hassle 🛠️, If you’re interested in learning a bit more about what this means…, and How a single Xcode setting can speed up your builds. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Build High-Performance Chat Experiences Without the Hassle 🛠️](https://getstream.io/tutorials/ios-chat) — Tutorial · Topics: AI Development · Performance
  **NeKI brief:** Walks through integrating Stream's chat SDK into an iOS app, including message UI and networking. Useful as an implementation reference when evaluating managed real-time messaging.
- [🥇 How a single Xcode setting can speed up your builds](https://pfandrade.me/blog/swift-build-times-and-module-verification) — Article · Topics: Swift · Xcode
  **NeKI brief:** Presents swift build times and module verification for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🥉 How to significantly improve incremental build time with xcodebuild](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201) — Source repository · Topics: Developer Tools · Xcode
  **NeKI brief:** Provides the source and change history for How to significantly improve incremental build time with xcodebuild, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [If you’re interested in learning a bit more about what this means for Helm, make sure you check out the full blog post.](https://helm-app.com/changelog/helm-2024-past-present-future) — Article
  **NeKI brief:** Examines If you’re interested in learning a bit more about what this means for Helm, make sure you check out the full… in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 57](https://ioscinewsletter.com/issues/57)

- Published: `2024-12-17T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Build High-Performance Chat Experiences Without the Hassle 🛠️, How using Tuist cache helped reduce build times by 65%, and How to make the fastlane developer experience nicer. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Build High-Performance Chat Experiences Without the Hassle 🛠️](https://getstream.io/tutorials/ios-chat) — Tutorial · Topics: AI Development · Performance
  **NeKI brief:** Walks through integrating Stream's chat SDK into an iOS app, including message UI and networking. Useful as an implementation reference when evaluating managed real-time messaging.
- [🚀 How to make the fastlane developer experience nicer](https://nowham.dev/posts/nicer-fastlane) — Article · Topics: CI/CD & Automation · Developer Community & Business
  **NeKI brief:** Walks through how to make the fastlane developer experience nicer, with practical context for CI/CD & Automation and Developer Community & Business. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [💾 How using Tuist cache helped reduce build times by 65%](https://tuist.dev/blog/2024/12/16/trendyol) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines How using Tuist cache helped reduce build times by 65% in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📬 How to build a serverless email delivery system with Swift](https://swifttoolkit.dev/posts/serverless-email-deploy) — Article · Topics: Swift
  **NeKI brief:** Walks through how to build a serverless email delivery system with Swift, with practical context for Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [💬 GitHub incidents will now have associated dicussions](https://github.blog/changelog/2024-12-11-incidents-will-now-post-in-community-discussions) — Article · Topics: Developer Community & Business · Developer Tools
  **NeKI brief:** Examines GitHub incidents will now have associated dicussions in the context of Developer Community & Business and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📸 An insight into OpenAI’s snapshot testing](https://www.emergetools.com/blog/posts/openai-on-mobile-development-previews-and-snapshot-testing) — Article · Topics: AI Development · Testing
  **NeKI brief:** Examines An insight into OpenAI’s snapshot testing in the context of AI Development and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✂️ Find and remove unused code with Periphery](https://adamwulf.me/2024/12/finding-unused-code-with-periphery) — Article
  **NeKI brief:** Presents Finding unused code with Periphery, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.

## [Issue 56](https://ioscinewsletter.com/issues/56)

- Published: `2024-12-02T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic makes Apple M2 machines available, even on the free tier!, this article on Antoine’s blog, and A practical example on how to cut your app’s size in half. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [appstoreconnect-swift-sdk](https://github.com/AvdLee/appstoreconnect-swift-sdk) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [🚀 How to generate authentication tokens for the App Store Connect API using Swift](https://bootstragram.com/blog/jwt-tokens-app-store-connect-api-swift) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Walks through how to generate authentication tokens for the App Store Connect API using Swift, with practical context for App Distribution & Store Operations and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Codemagic makes Apple M2 machines available, even on the free tier!](https://codemagic.io/start) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✂️ A practical example on how to cut your app’s size in half](https://ericsspace.com/articles/how-to-reduce-tpbank-appsize-by-half) — Article · Topics: Cross-Platform & Web
  **NeKI brief:** Examines A practical example on how to cut your app’s size in half in the context of Cross-Platform & Web. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [this article on Antoine’s blog](https://www.avanderlee.com/optimization/contingent-pricing-for-in-app-subscriptions) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Explains StoreKit contingent pricing for offering a subscription price conditioned on another purchase, including eligibility and configuration boundaries. It is useful for evaluating retention offers without implementing ad-hoc discount logic.
- [🕵️‍♂️ Automate memory leak discovery using GitHub Actions](https://www.amanjeet.me/discovering-ios-memory-leaks-part-three) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Automate memory leak discovery using GitHub Actions in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Use Bitrise on Amazon Web Services](https://bitrise.io/blog/post/bitrise-on-aws-benefits-of-using-a-cloud-native-mobile-ci-cd-solution) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Use Bitrise on Amazon Web Services in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 55](https://ioscinewsletter.com/issues/55)

- Published: `2024-11-17T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Career & Practice · Developer Tools · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Product for Engineers: Flex your product muscles, P.S.: The slides for my talk at this year’s Do iOS are now…, and Automating repository tasks with the GitHub CLI from GitHub…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🐙 Automating repository tasks with the GitHub CLI from GitHub Actions Workflows](https://www.polpiella.dev/how-to-use-the-github-cli-from-github-actions-workflows) — Article · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** GitHub CLI commands in Actions can create and update issues or pull requests using the workflow token, making repository automation reproducible. The setup must scope permissions explicitly so convenience does not become an over-privileged CI credential.
- [appstoreconnect-swift-sdk](https://github.com/AvdLee/appstoreconnect-swift-sdk) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [✍️ Step-by-step guide to automating app code signing using fastlane match](https://www.polpiella.dev/automate-code-signing-with-fastlane-match) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Performance
  **NeKI brief:** fastlane match stores signing certificates and provisioning profiles in a shared encrypted repository, allowing local and CI builds to resolve the same identities. The operational trade-off is central secret management and disciplined repository access.
- [fastlane match](https://docs.fastlane.tools/actions/match) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation
  **NeKI brief:** Examines fastlane match in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⏭️ Bumping a Swift Package’s version using Fastlane](https://nowham.dev/posts/fastlane-version-bump) — Article · Topics: CI/CD & Automation · Swift · Swift Package Manager
  **NeKI brief:** Examines Bumping a Swift Package’s version using Fastlane in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 Bitrise Release Management is now CI agnostic!](https://bitrise.io/blog/post/bitrise-release-management-introduces-ci-agnostic-distribution-tool-for-testing-and-releasing-to-stores) — Article · Topics: CI/CD & Automation · Developer Career & Practice · Testing
  **NeKI brief:** Summarises Bitrise Release Management is now CI agnostic! for CI/CD & Automation and Developer Career & Practice. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [🚨 GitHub Actions list of upcoming breaking changes](https://github.blog/changelog/2024-11-05-notice-of-breaking-changes-for-github-actions) — Article · Topics: Developer Tools
  **NeKI brief:** Examines GitHub Actions list of upcoming breaking changes in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [P.S.: The slides for my talk at this year’s Do iOS are now available!](https://speakerdeck.com/polpielladev/do-ios-24-ship-your-app-on-a-friday-dot-dot-dot-and-enjoy-your-weekend) — Article
  **NeKI brief:** Examines P.S.: The slides for my talk at this year’s Do iOS are now available! in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 54](https://ioscinewsletter.com/issues/54)

- Published: `2024-11-03T00:00:00.000Z`

**Topics:** AI Development · CI/CD & Automation · Developer Tools · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic makes Apple M2 machines available, even on the free tier!, the full event recap with a list of all announced features on…, and Set build and version number automatically on CI/CD. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [the full event recap with a list of all announced features on GitHub’s website](https://github.blog/news-insights/product-news/universe-2024-previews-releases) — Article · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Summarises the full event recap with a list of all announced features on GitHub’s website for AI Development and Developer Tools. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [⏭️ Set build and version number automatically on CI/CD](https://www.polpiella.dev/bump-numbers-ci-cd) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Objective-C & Cocoa
  **NeKI brief:** Fastlane can derive and write build and version numbers during CI, keeping App Store submissions monotonically identifiable without manual Xcode edits. The workflow separates marketing-version policy from automated build increments.
- [🐢 Why is xcodebuild so slow?](https://dimillian.medium.com/why-is-xcodebuild-slower-than-the-xcode-gui-38f3d7b0c0bc) — Article · Topics: AI Development · Developer Tools · Xcode
  **NeKI brief:** Examines Why is xcodebuild so slow? in the context of AI Development and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Codemagic makes Apple M2 machines available, even on the free tier!](https://codemagic.io/start) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚨 Important update to Bitrise’s App Secrets API](https://bitrise.io/blog/post/important-updates-changes-to-app-secrets-api) — Article · Topics: Testing
  **NeKI brief:** Examines Important update to Bitrise’s App Secrets API in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📈 GitHub Actions metrics now available](https://github.blog/changelog/2024-10-31-actions-performance-metrics-in-public-preview) — Article · Topics: Developer Tools · Performance
  **NeKI brief:** Examines GitHub Actions metrics now available in the context of Developer Tools and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚝 How to build the perfect release train](https://www.runway.team/blog/how-to-build-the-perfect-mobile-release-train) — Article
  **NeKI brief:** Walks through how to build the perfect release train, with practical context for Apple-platform engineering. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.

## [Issue 53](https://ioscinewsletter.com/issues/53)

- Published: `2024-10-20T00:00:00.000Z`

**Topics:** Architecture · CI/CD & Automation · Cross-Platform & Web · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Releases so easy your work will never pile up, The best way to install Ruby + Fastlane on CI/CD, and How to significantly improve incremental build time with xcodebuild. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [👀 How to significantly improve incremental build time with xcodebuild](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201) — Source repository · Topics: Developer Tools · Xcode
  **NeKI brief:** Provides the source and change history for How to significantly improve incremental build time with xcodebuild, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [🔌 Beware of this argument when using xcodebuild and plugins](https://elegantchaos.com/2024/10/11/xcodebuild-platforms-and-plugins.html) — Article · Topics: Cross-Platform & Web · Xcode
  **NeKI brief:** Examines Beware of this argument when using xcodebuild and plugins in the context of Cross-Platform & Web and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 The best way to install Ruby + Fastlane on CI/CD](https://www.polpiella.dev/install-ruby-and-gems-on-ci-cd) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Pinning Ruby and gem versions locally and in GitHub Actions removes a hidden source of Fastlane drift. The workflow makes the toolchain reproducible by sharing version files and installing dependencies before signing or release steps.
- [Releases so easy your work will never pile up](https://get.runway.team/build-or-ship) — Article
  **NeKI brief:** Summarises Releases so easy your work will never pile up for Apple-platform engineering. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [📦 Are Android apps smaller than iOS apps?](https://www.emergetools.com/blog/posts/are-android-apps-really-that-much-smaller-than-ios) — Article · Topics: Cross-Platform & Web
  **NeKI brief:** Examines Are Android apps smaller than iOS apps? in the context of Cross-Platform & Web. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 52](https://ioscinewsletter.com/issues/52)

- Published: `2024-10-06T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic makes Apple M2 machines available, even on the free tier!, A new version of the App Store Connect API is live!, and Removing 58000 lines of code using XcodeGen. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🚀 A new version of the App Store Connect API is live!](https://github.com/AvdLee/appstoreconnect-swift-sdk/releases/tag/3.5.0) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for A new version of the App Store Connect API is live!, relevant to App Distribution & Store Operations and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Removing 58000 lines of code using XcodeGen](https://mokacoding.com/blog/how-xcodegen-reducet-the-tdd-in-swift-codebase-by-58-000-lines) — Article · Topics: Apple Platform Ecosystem · Swift · Xcode
  **NeKI brief:** Examines Removing 58000 lines of code using XcodeGen in the context of Apple Platform Ecosystem and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 Converting Fastlane lanes to shell scripts](https://danielsaidi.com/blog/2024/10/03/replacing-fastlane-with-shell-scripts) — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **NeKI brief:** Examines Converting Fastlane lanes to shell scripts in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 How to edit Swift Packages from the command line](https://www.andrea-scuderi.com/blog/edit-swift-package-from-command-line) — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Walks through how to edit Swift Packages from the command line, with practical context for Developer Tools and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — Source repository · Topics: Developer Tools · Xcode
  **NeKI brief:** XcodeGen generates Xcode projects from a declarative YAML or JSON specification. Use it to make targets, build settings, schemes, and dependencies reviewable text, avoiding fragile manual edits to project.pbxproj files.
- [Codemagic makes Apple M2 machines available, even on the free tier!](https://codemagic.io/start) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🕵️‍♂️ Find out when a bug was introduced using git](https://artandscienceofcoding.com/devrecipes/git/bisect) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Find out when a bug was introduced using git in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 51](https://ioscinewsletter.com/issues/51)

- Published: `2024-09-23T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Objective-C & Cocoa · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 👨‍🔧 Detecting a memory leak in Xcode

**NeKI brief:** Collects this edition’s CI/CD reading on Releases so easy your work will never pile up, Detecting a memory leak in Xcode, and Xcode 16 support and major stack updates on Bitrise runners. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [👨‍🔧 Detecting a memory leak in Xcode](https://www.emergetools.com/blog/posts/the-memory-leak-an-xcode-detective-story) — Article · Topics: Developer Tools · Xcode
  **NeKI brief:** Jacob describes how he tracked down a memory leak that caused a double navigation bug in an iOS app providing a detailed breakdown of the bug and the process he went through to resolve it.
- [🎨 Styling terminal output in Swift executables](https://swifttoolkit.dev/posts/terminal-colors) — Article · Topics: Developer Community & Business · Developer Tools · Swift
  **NeKI brief:** Examines Styling terminal output in Swift executables in the context of Developer Community & Business and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [I have spoken about in the past](https://www.youtube.com/watch?v=LBYFHS8jFKk) — Video · Topics: Developer Community & Business · Developer Tools · Swift
  **NeKI brief:** Presents Pol Piella's SwiftLeeds talk on building command-line applications with Swift, using a MusicKit-powered MusiCLI example, Swift Argument Parser, and a SwiftUI view launched from the terminal. Useful for practical server-side and CLI context.
- [📱 Install older simulator runtimes on CI/CD](https://testableapple.com/install-ios-simulator-runtimes) — Article · Topics: CI/CD & Automation · Objective-C & Cocoa · Testing
  **NeKI brief:** Examines Install older simulator runtimes on CI/CD in the context of CI/CD & Automation and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔨 Xcode 16 support and major stack updates on Bitrise runners](https://bitrise.io/blog/post/xcode-16-is-now-available-on-bitrise-with-major-stack-updates) — Article · Topics: Xcode
  **NeKI brief:** Examines Xcode 16 support and major stack updates on Bitrise runners in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 Using Traits to annotate and customize test behaviour](https://www.avanderlee.com/swift-testing/using-traits-to-annotate-and-customize-test-behavior) — Article · Topics: Swift · Testing
  **NeKI brief:** Introduces Swift Testing traits for tags, bug links, time limits, and conditional execution, demonstrating how metadata and runtime policies can be attached declaratively to individual tests or suites.
- [Releases so easy your work will never pile up](https://get.runway.team/build-or-ship) — Article
  **NeKI brief:** Summarises Releases so easy your work will never pile up for Apple-platform engineering. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.

## [Issue 50](https://ioscinewsletter.com/issues/50)

- Published: `2024-09-08T00:00:00.000Z`

**Topics:** Architecture · Developer Tools · Product Design · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 💨 How a single Xcode setting can speed up your builds

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, this great tutorial, and I have Open-Sourced the code for the demo project I used during…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💨 How a single Xcode setting can speed up your builds](https://pfandrade.me/blog/swift-build-times-and-module-verification) — Article · Topics: Performance · Swift · Xcode
  **NeKI brief:** Presents swift build times and module verification for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [📦 How to test your Swift executables](https://swifttoolkit.dev/posts/testing-commands-mockable) — Article · Topics: Developer Tools · Swift · Testing
  **NeKI brief:** Walks through how to test your Swift executables, with practical context for Developer Tools and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [this great tutorial](https://www.kodeco.com/40047657-docc-tutorial-for-swift-automating-publishing-with-github-actions) — Tutorial · Topics: Developer Tools · Swift
  **NeKI brief:** This DocC tutorial wires documentation generation and publishing into GitHub Actions. It is valuable for treating API docs as a reproducible artifact, with CI doing the consistency work instead of relying on a developer’s local Xcode archive.
- [✅ The benefits of automating code style checks](https://otavio.cc/swiftlint) — Article · Topics: Code Quality · Swift
  **NeKI brief:** Examines The benefits of automating code style checks in the context of Code Quality and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 GitHub-hosted Linux and Windows ARM64 runners are now available](https://github.blog/changelog/2024-09-03-github-actions-arm64-linux-and-windows-runners-are-now-generally-available) — Article · Topics: Architecture · Developer Tools · Product Design
  **NeKI brief:** Examines GitHub-hosted Linux and Windows ARM64 runners are now available in the context of Architecture and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [I have Open-Sourced the code for the demo project I used during the workshop](https://github.com/polpielladev/zip-finder) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for I have Open-Sourced the code for the demo project I used during the workshop, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🔨 Create multiple variants of your apps using XCConfig files](https://blog.egesucu.com.tr/xcconfig-how-to-create-app-variants-e98ede9dd5f7) — Article
  **NeKI brief:** Examines Create multiple variants of your apps using XCConfig files in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 49](https://ioscinewsletter.com/issues/49)

- Published: `2024-08-25T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Releases so easy your work will never pile up, 2019 study by Canadian researchers revealed a disconnect between…, and Further research from Peking University in 2018 explored the…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🚀 How to write and deploy Swift AWS Lambdas](https://www.polpiella.dev/developer-guide-to-swift-aws-lambdas) — Article · Topics: Apple Platform Ecosystem · Performance · Swift
  **NeKI brief:** Builds Swift AWS Lambda handlers and discusses deployment, event decoding, and runtime constraints. Useful for evaluating serverless Swift while separating cloud lifecycle concerns from application UI code.
- [☁️ How to set up Xcode Cloud on your project](https://darrylbayliss.net/getting-setup-with-xcode-cloud) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Xcode
  **NeKI brief:** Walks through how to set up Xcode Cloud on your project, with practical context for App Distribution & Store Operations and CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [turn this feature on and get alerts when you accidentally leak secrets in your repo](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/introduction/about-secret-scanning) — Source repository · Topics: Developer Tools · Security & Privacy · Testing
  **NeKI brief:** Provides the source and change history for turn this feature on and get alerts when you accidentally leak secrets in your repo, relevant to Developer Tools and Security & Privacy. Inspect its implementation, open issues, and release state before adopting the approach.
- [🧵 Automatically translate your string catalogues](https://github.com/hidden-spectrum/swift-translate) — Source repository · Topics: Developer Tools · Localization · Product Design
  **NeKI brief:** Provides the source and change history for Automatically translate your string catalogues, relevant to Developer Tools and Localization. Inspect its implementation, open issues, and release state before adopting the approach.
- [📦 Define ownership of Swift Package Manager dependencies](https://alejandromp.com/blog/swift-package-manager-dependency-owners) — Article · Topics: Dependency Injection · Swift · Swift Package Manager
  **NeKI brief:** Examines Define ownership of Swift Package Manager dependencies in the context of Dependency Injection and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔐 GitHub secret scanning now scans non-code sources](https://github.blog/changelog/2024-08-16-secret-scanning-for-non-code-github-surfaces-is-now-generally-available) — Article · Topics: Developer Tools
  **NeKI brief:** Examines GitHub secret scanning now scans non-code sources in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚨 FlyCI Runners to be discontinued on September 30th](https://flyci.net/blog/flyci-discontinue-macos-runners) — Article · Topics: Developer Tools · macOS & AppKit
  **NeKI brief:** Examines FlyCI Runners to be discontinued on September 30th in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Releases so easy your work will never pile up](https://get.runway.team/build-or-ship) — Article
  **NeKI brief:** Summarises Releases so easy your work will never pile up for Apple-platform engineering. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Further research from Peking University in 2018 explored the correlation between update frequency and app ratings in the Google Play Store](https://arxiv.org/pdf/1707.06022) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Examines Further research from Peking University in 2018 explored the correlation between update frequency and app… in the context of Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [CI Wingman feature](https://flyci.net/docs) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Automatically fix your failing CI/CD builds in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 48](https://ioscinewsletter.com/issues/48)

- Published: `2024-08-11T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, I would suggest you use the 25 free hours of Xcode Cloud you get…, and a tool like fastlane. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [I would suggest you use the 25 free hours of Xcode Cloud you get with the subscription to automate uploading and distributing your apps for external testing](https://www.polpiella.dev/how-to-deploy-beta-versions-of-your-app-to-testflight-and-appcenter-with-xcode-cloud) — Article · Topics: App Distribution & Store Operations · Testing · Xcode
  **NeKI brief:** This Xcode Cloud workflow distributes beta builds to TestFlight and App Center from one pipeline. Follow it to compare destination credentials, artifact handling and tester feedback loops without coupling them to source code.
- [🪠 Automatically detect memory leaks on CI/CD](https://www.polpiella.dev/automatically-detect-memory-leaks-using-ui-tests) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Uses XCTMemoryMetric with xcodebuild’s enablePerformanceTestsDiagnostics flag to emit memory graphs for failed UI tests on physical devices, providing a CI-oriented workflow for detecting regressions without simulator-only evidence.
- [🧰 Releasing Swift Binaries with GitHub Actions](https://swifttoolkit.dev/posts/releasing-with-gh-actions) — Article · Topics: Developer Tools · Product Design · Swift
  **NeKI brief:** Examines Releasing Swift Binaries with GitHub Actions in the context of Developer Tools and Product Design. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [a tool like fastlane](https://docs.fastlane.tools/getting-started/ios/screenshots) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines a tool like fastlane in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [as Rudrank shows in this article](https://www.rudrank.com/exploring-indie-life-learning-aso-app-store-optimization-for-keywords) — Article
  **NeKI brief:** Examines as Rudrank shows in this article in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🖼️ Automatically create PRs to optimize images](https://www.emergetools.com/newsletter/july-2024) — Article
  **NeKI brief:** Examines Automatically create PRs to optimize images in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 47](https://ioscinewsletter.com/issues/47)

- Published: `2024-07-28T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Relax, you can roll back your mobile release, Quick and Nimble, and Automatically fix your failing CI/CD builds. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🤯 Automatically migrate suites from XCTest to Swift Testing](https://github.com/giginet/swift-testing-revolutionary) — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **NeKI brief:** Provides the source and change history for Automatically migrate suites from XCTest to Swift Testing, relevant to Apple Platform Ecosystem and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [swift-testing](https://github.com/apple/swift-testing) — Source repository · Topics: Apple Platform Ecosystem · Swift · Testing
  **NeKI brief:** Provides the source and change history for new macro-based open-source proof of concept Swift package, relevant to Macros & Metaprogramming and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Line](https://line.me/en) — Article · Topics: CI/CD & Automation · Swift · Testing
  **NeKI brief:** Examines Line in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧪 How to build and run tests for an iOS app using GitHub Actions](https://brightinventions.pl/blog/ios-build-run-tests-github-actions) — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **NeKI brief:** Walks through how to build and run tests for an iOS app using GitHub Actions, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🪄 Automatically fix your failing CI/CD builds](https://flyci.net/docs) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines Automatically fix your failing CI/CD builds in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🏃 Why you need CI/CD as an Indie Dev](https://www.rudrank.com/exploring-indie-life-reducing-friction-by-ci-cd) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation
  **NeKI brief:** Examines Why you need CI/CD as an Indie Dev in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Quick and Nimble](https://github.com/Quick/Nimble) — Source repository · Topics: AI Development · Concurrency · Testing
  **NeKI brief:** Provides the public source repository for Nimble. Inspect its implementation, examples, and issue history to evaluate integration boundaries and maintenance trade-offs before depending on it in an Apple-platform project.
- [🔐 How to get the checksum of a file using Swift](https://www.polpiella.dev/get-checksum) — Article · Topics: Swift
  **NeKI brief:** A cross-platform Swift checksum helper streams file bytes into a cryptographic hash instead of loading the whole file into memory. The design keeps verification bounded for large artifacts while making algorithm choice an explicit interoperability decision.
- [🧰 How to compile your Swift executables for different platforms](https://swifttoolkit.dev/posts/building-swift-executables) — Article · Topics: Swift
  **NeKI brief:** Walks through how to compile your Swift executables for different platforms, with practical context for Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Relax, you can roll back your mobile release](https://get.runway.team/fix-rollbacks-for-mobile) — Article
  **NeKI brief:** Summarises Relax, you can roll back your mobile release for Apple-platform engineering. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.

## [Issue 46](https://ioscinewsletter.com/issues/46)

- Published: `2024-07-14T00:00:00.000Z`

**Topics:** CI/CD & Automation · macOS & AppKit · Objective-C & Cocoa · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, Detecting flaky tests using Tuist, and Vulnerabilities found in CocoaPods. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [😱 Vulnerabilities found in CocoaPods](https://www.evasec.io/blog/eva-discovered-supply-chain-vulnerabities-in-cocoapods) — Article · Topics: Concurrency · Objective-C & Cocoa · Security & Privacy
  **NeKI brief:** Examines Vulnerabilities found in CocoaPods in the context of Concurrency and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [😥 Release tooling and knowledge is way too distributed](https://www.runway.team/blog/your-mobile-teams-knowledge-and-release-tooling-is-way-too-distributed) — Article · Topics: Testing
  **NeKI brief:** Summarises Release tooling and knowledge is way too distributed for Testing. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [🧪 Detecting flaky tests using Tuist](https://tuist.io/blog/2024/07/10/detecting-flaky-tests) — Article · Topics: Testing
  **NeKI brief:** Examines Detecting flaky tests using Tuist in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Orta’s blog post explaining the patches](http://blog.cocoapods.org/CocoaPods-Trunk-RCEs-2023) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Examines Orta’s blog post explaining the patches in the context of Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💰 Free CI/CD for your side projects](https://jacobbartlett.substack.com/p/0-to-deploy-free-ci-with-fastlane) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Free CI/CD for your side projects in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 45](https://ioscinewsletter.com/issues/45)

- Published: `2024-07-01T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on You didn't become an engineer to herd cats, Reduce your app’s binary size with a simple trick, and Speed up your builds by using Xcode’s explicitly built modules…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [⚠️ GitHub-hosted macOS runners are changing their selected Xcode version](https://github.com/actions/runner-images/blob/main/images/macos/macos-14-arm64-Readme.md) — Source repository · Topics: Developer Tools · macOS & AppKit · Xcode
  **NeKI brief:** Provides the source and change history for GitHub-hosted macOS runners are changing their selected Xcode version, relevant to Developer Tools and macOS & AppKit. Inspect its implementation, open issues, and release state before adopting the approach.
- [📖 A guide to the App Store Connect API](https://www.runway.team/blog/a-hitchhikers-guide-to-the-app-store-connect-api) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation
  **NeKI brief:** Examines A guide to the App Store Connect API in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Speed up your builds by using Xcode’s explicitly built modules setting](https://bitrise.io/blog/post/demystifying-explicitly-built-modules-for-xcode) — Article · Topics: Xcode
  **NeKI brief:** Examines Speed up your builds by using Xcode’s explicitly built modules setting in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [You didn't become an engineer to herd cats](https://get.runway.team/collab-herding-cats-made-easier) — Article
  **NeKI brief:** Examines You didn't become an engineer to herd cats in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✂️ Reduce your app’s binary size with a simple trick](https://docs.emergetools.com/docs/optimize-icons) — Article
  **NeKI brief:** Examines Reduce your app’s binary size with a simple trick in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 44](https://ioscinewsletter.com/issues/44)

- Published: `2024-06-16T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on The whys and hows of setting up a release manager rotation, Become an Xcode Cloud expert!, and How GitHub reduced testing time for iOS apps with new runner…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [💨 Automating manual tasks when creating a version on App Store Connect](https://www.runway.team/blog/apply-promotional-text-and-whats-new-notes-to-new-versions-in-swift-using-the-app-store-connect-api) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Examines Automating manual tasks when creating a version on App Store Connect in the context of App Distribution & Store Operations and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧐 How GitHub reduced testing time for iOS apps with new runner features](https://github.blog/2024-06-03-how-github-reduced-testing-time-for-ios-apps-with-new-runner-features) — Article · Topics: CI/CD & Automation · Developer Tools · Testing
  **NeKI brief:** Examines How GitHub reduced testing time for iOS apps with new runner features in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [The whys and hows of setting up a release manager rotation](https://www.runway.team/blog/the-whys-and-hows-of-setting-up-a-release-manager-rotation) — Article
  **NeKI brief:** Summarises The whys and hows of setting up a release manager rotation for Apple-platform engineering. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [🚨 CircleCI is deprecating their Intel macOS runners](https://discuss.circleci.com/t/macos-intel-support-deprecation-in-january-2024/48718) — Article · Topics: macOS & AppKit
  **NeKI brief:** Examines CircleCI is deprecating their Intel macOS runners in the context of macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 43](https://ioscinewsletter.com/issues/43)

- Published: `2024-06-02T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · macOS & AppKit · Personal Essays · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, Save CI resources by running tests before committing, and XcodeSelectiveTesting. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💨 Save CI resources by running tests before committing](https://antran.app/2024/ios_selective_testing) — Article · Topics: Architecture · Personal Essays · Testing
  **NeKI brief:** Examines Save CI resources by running tests before committing in the context of Architecture and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [XcodeSelectiveTesting](https://github.com/mikeger/XcodeSelectiveTesting) — Source repository · Topics: Architecture · Testing · Xcode
  **NeKI brief:** Provides the source and change history for XcodeSelectiveTesting, relevant to Architecture and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [Periphery](https://github.com/peripheryapp/periphery) — Source repository · Topics: AI Development · Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Periphery statically analyzes Swift projects to find unused declarations and code paths. Use its report to drive cleanup reviews in large codebases, but validate dynamic dispatch, reflection, and externally referenced symbols before removal.
- [Bagbutik](https://github.com/MortenGregersen/Bagbutik) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Bagbutik, relevant to App Distribution & Store Operations and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [✂️ Find and remove unused code with Periphery](https://samwize.com/2024/05/30/remove-unused-code-with-periphery) — Article · Topics: AI Development · Objective-C & Cocoa
  **NeKI brief:** Examines Find and remove unused code with Periphery in the context of AI Development and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [scheduled GitHub actions workflow that checks if a new version of the App Store Connect API’s Open API spec is available](https://github.com/MortenGregersen/Bagbutik/blob/10.3.0/.github/workflows/check-for-new-spec.yml) — Source repository · Topics: App Distribution & Store Operations · Developer Tools
  **NeKI brief:** Provides the source and change history for scheduled GitHub actions workflow that checks if a new version of the App Store Connect API’s Open API spec is…, relevant to App Distribution & Store Operations and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [📹 Block’s macOS runner migration from in-house to AWS](https://www.youtube.com/watch?v=i-pQwwCZyxs) — Video
  **NeKI brief:** Records Block’s macOS runner migration from in-house to AWS as a visual walkthrough relevant to Apple-platform engineering. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.

## [Issue 42](https://ioscinewsletter.com/issues/42)

- Published: `2024-05-19T00:00:00.000Z`

**Topics:** CI/CD & Automation · macOS & AppKit · Swift · Swift Package Manager · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on Swift Package Indexing, Build a Swift Package with the Swift 6 language mode, and 15th of March, the Swift language team created the release branch…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📦 Build a Swift Package with the Swift 6 language mode](https://www.polpiella.dev/swift-6-language-mode) — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **NeKI brief:** Enabling Swift 6 language mode in a package means selecting a development toolchain and surfacing strict concurrency diagnostics during builds. The article presents this as an incremental migration gate, not a one-line compiler-version upgrade.
- [15th of March, the Swift language team created the release branch for Swift 6](https://forums.swift.org/t/swift-6-0-release-process/70220) — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **NeKI brief:** post. This link is retained as a technical reading lead for Apple-platform development.
- [making snapshots from this branch regularly available for download](https://www.swift.org/download) — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **NeKI brief:** Examines making snapshots from this branch regularly available for download in the context of Objective-C & Cocoa and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [👀 How to monitor Xcode Build times with RocketSim](https://www.avanderlee.com/xcode/xcode-build-insights-keep-track-of-project-compilation-times) — Article · Topics: Navigation & Deep Linking · Xcode
  **NeKI brief:** Demonstrates Xcode Build Insights for recording compilation times and locating expensive targets or files. Useful when turning an anecdotal slow-build complaint into measurable hotspots and prioritised refactoring work.
- [Swift Package Indexing](https://podcasts.apple.com/us/podcast/43-now-im-worried-our-metrics-arent-correct-with/id1654567329?i=1000653584114) — Podcast · Topics: Developer Community & Business · Swift · Swift Package Manager
  **NeKI brief:** Examines Swift Package Indexing in the context of Developer Community & Business and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🐌 Why does fetching SPM packages take so long?](https://ahmdyasser.medium.com/why-fetching-packages-using-swift-package-manger-takes-too-much-time-138982a0fba5) — Article · Topics: Swift · Swift Package Manager
  **NeKI brief:** Examines Why does fetching SPM packages take so long? in the context of Swift and Swift Package Manager. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 41](https://ioscinewsletter.com/issues/41)

- Published: `2024-05-05T00:00:00.000Z`

**Topics:** Architecture · CI/CD & Automation · macOS & AppKit · Security & Privacy · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on an article on the topic, Finding and deleting dead code using ReaperAI, and Periphery. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [✂️ Finding and deleting dead code using ReaperAI](https://www.emergetools.com/reaperai) — Article · Topics: AI Development · Objective-C & Cocoa
  **NeKI brief:** Examines Finding and deleting dead code using ReaperAI in the context of AI Development and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Periphery](https://github.com/peripheryapp/periphery) — Source repository · Topics: AI Development · Developer Tools
  **NeKI brief:** Periphery statically analyzes Swift projects to find unused declarations and code paths. Use its report to drive cleanup reviews in large codebases, but validate dynamic dispatch, reflection, and externally referenced symbols before removal.
- [an article on the topic](https://www.donnywals.com/how-to-add-a-privacy-manifest-file-to-your-app-for-required-reason-api-usage) — Article · Topics: Security & Privacy
  **NeKI brief:** A privacy manifest declares required-reason API use for review tooling, so entries must match actual calls and remain maintained as dependencies change.
- [📹 Challenges of Using Xcode at Scale](https://www.youtube.com/watch?v=rh7gDpvXH2I) — Video · Topics: Xcode
  **NeKI brief:** Records Challenges of Using Xcode at Scale as a visual walkthrough relevant to Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Seoul iOS Meetup](https://www.meetup.com/seoul-ios-meetup) — Article · Topics: Xcode
  **NeKI brief:** Examines Seoul iOS Meetup in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 40](https://ioscinewsletter.com/issues/40)

- Published: `2024-04-21T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Graphics, Media & Games · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · CI/CD providers latest software versions

**NeKI brief:** Collects this edition’s CI/CD reading on London Tech Leaders and AppCircle about The Future of Mobile…, Using Danger with Swift on CI, and Danger. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Danger](https://github.com/danger/danger) — Source repository · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Danger, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [📹 Automatically generating release notes using Xcode Cloud](https://www.youtube.com/watch?v=ZBoBCCV5VQ8%3Futm_campaign%3DiOS+CI+Newsletter%26utm_medium%3Dweb%26utm_source%3DiOS+CI+Newsletter+Issue+40%26utm_content%3Dapr_21_24) — Video · Topics: Developer Community & Business · Graphics, Media & Games · Xcode
  **NeKI brief:** Records Automatically generating release notes using Xcode Cloud as a visual walkthrough relevant to Developer Community & Business and Graphics, Media & Games. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [🚀 Using Danger with Swift on CI](https://swiftunwrap.com/article/dangerswift) — Article · Topics: CI/CD & Automation · Swift
  **NeKI brief:** Examines Using Danger with Swift on CI in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚨 Upcoming App Store Connect upload requirements](https://pol.link/xcode-15-requirements) — Article · Topics: App Distribution & Store Operations · Xcode
  **NeKI brief:** Examines Upcoming App Store Connect upload requirements in the context of App Distribution & Store Operations and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📱 A comparison of top iOS beta app distribution](https://www.instabug.com/blog/comparison-between-top-beta-app-distribution-tools) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Examines A comparison of top iOS beta app distribution in the context of Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [distribution service AppCenter is scheduled for retirement on the 31st of March of 2025](https://learn.microsoft.com/en-gb/appcenter/retirement) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Examines distribution service is scheduled for retirement on the 31st of March of 2025 in the context of Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 39](https://ioscinewsletter.com/issues/39)

- Published: `2024-04-07T00:00:00.000Z`

**Topics:** Apple Platform Ecosystem · CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Swift Package Manager

**Sections:** Stay up to date with the latest iOS CI/CD news · 🤩 AppCircle: The ultimate replacement for AppCenter (Sponsored)

**NeKI brief:** Collects this edition’s CI/CD reading on Automatic Swift Package releases with GitHub Actions, Secret scanning now detects secrets in GitHub wikis, and Roundup of all updates to GitHub-hosted runners. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🚀 Automatic Swift Package releases with GitHub Actions](https://www.polpiella.dev/multi-platform-swift-package-releases-with-github-actions) — Article · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** A tag-triggered GitHub Actions workflow can build and publish a Swift package for several platforms from one release definition. Matrix jobs improve coverage, while artifact naming and signing credentials must remain deterministic.
- [🔐 Secret scanning now detects secrets in GitHub wikis](https://github.blog/changelog/2024-04-03-secret-scanning-now-detects-secrets-in-github-wikis) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Secret scanning now detects secrets in GitHub wikis in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🆕 Roundup of all updates to GitHub-hosted runners](https://github.blog/changelog/2024-04-02-whats-new-for-github-actions-hosted-runners) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Roundup of all updates to GitHub-hosted runners in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 38](https://ioscinewsletter.com/issues/38)

- Published: `2024-03-24T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Performance · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🚨 AppCenter is getting retired… now what?

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, distribution service is scheduled for retirement on the 31st of…, and the top pre-production and beta app distribution tools. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [new Benchmarks Swift Package](https://github.com/ordo-one/package-benchmark) — Source repository · Topics: Performance · Swift · Swift Package Manager
  **NeKI brief:** Provides the source and change history for new Benchmarks Swift Package, relevant to Performance and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [🌟 Tuist’s CI migration to Codemagic](https://blog.codemagic.io/how-tuist-migrated-from-github-actions-to-codemagic-for-faster-and-more-reliable-ci) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Tuist’s CI migration to Codemagic in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [the top pre-production and beta app distribution tools](https://www.runway.team/blog/comparing-the-top-pre-production-and-beta-app-distribution-tools) — Article
  **NeKI brief:** Examines Comparing build distribution services in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚨 How to access the new ASC analytic reports](https://www.polpiella.dev/analytics-reports-api-app-store-connect) — Article
  **NeKI brief:** App Store Connect analytics reports are generated asynchronously through an API request, then downloaded and parsed after processing completes. The workflow separates report job polling from data ingestion and treats schema changes as a compatibility concern.
- [distribution service is scheduled for retirement on the 31st of March of 2025](https://learn.microsoft.com/en-gb/appcenter/retirement) — Article · Topics: Objective-C & Cocoa
  **NeKI brief:** Examines distribution service is scheduled for retirement on the 31st of March of 2025 in the context of Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [✂️ Making your apps smaller with dynamic frameworks](https://www.emergetools.com/blog/posts/make-your-ios-app-smaller-with-dynamic-frameworks) — Article
  **NeKI brief:** Examines Making your apps smaller with dynamic frameworks in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 37](https://ioscinewsletter.com/issues/37)

- Published: `2024-03-10T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 👀 Does your CI/CD service support Xcode 15.3?

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, the Swift.org blog, and Everything you need to know about Swift 5.10. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [appstoreconnect-swift-sdk](http://github.com/AvdLee/appstoreconnect-swift-sdk) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [I updated this week to include all new changes](https://github.com/AvdLee/appstoreconnect-swift-sdk/pull/262) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for I updated this week to include all new changes, relevant to App Distribution & Store Operations and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [💨 Building DocC automatically using GitHub Actions](https://danielsaidi.com/blog/2024/03/10/automating-docc-for-a-swift-package-with-github-actions) — Article · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Examines Building DocC automatically using GitHub Actions in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [feel free to check out the latest article on my blog](https://www.polpiella.dev/how-to-generate-swift-interfaces-from-pkl-files-with-spm-plugins) — Article · Topics: Swift · Swift Package Manager · Testing
  **NeKI brief:** An SPM build-tool plugin can transform Pkl configuration models into Swift interfaces during the build, keeping generated types aligned with configuration schemas. The trade-off is adding a toolchain dependency and making generation failures part of compilation.
- [🚨 Errors while archiving an app with Firebase and Xcode 15.3](https://github.com/firebase/firebase-ios-sdk/issues/12441) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **NeKI brief:** Provides the source and change history for Errors while archiving an app with Firebase and Xcode 15.3, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [Pkl (pronounced Pickle)](https://github.com/apple/pkl) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for Pkl (pronounced Pickle), relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [the Swift.org blog](https://www.swift.org/blog/swift-5.10-released) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Summarises What's new in Swift 5.10 for Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [⚙️ Configuration as code using Pkl](https://appforce1.net/blog/configuration-as-code) — Article
  **NeKI brief:** Examines Configuration as code using Pkl in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Everything you need to know about Swift 5.10](https://www.donnywals.com/everything-you-need-to-know-about-swift-5-10) — Article · Topics: Swift
  **NeKI brief:** Surveys Swift 5.10 language and concurrency changes with practical migration context. Useful as a release overview when maintaining projects across compiler and SDK transitions.

## [Issue 36](https://ioscinewsletter.com/issues/36)

- Published: `2024-02-25T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Objective-C & Cocoa · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 👀 The Swift 6 release process

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, The Swift 6 release process, and An unofficial App Store Connect status page. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Automatic multiplatform app releases with Xcode Cloud](https://www.polpiella.dev/cross-platform-app-releases-with-xcode-cloud) — Article · Topics: App Distribution & Store Operations · Cross-Platform & Web · Xcode
  **NeKI brief:** Xcode Cloud workflows can build and distribute multiple platform targets from shared actions, with environment variables and signing settings kept per product. The setup reduces manual release drift but requires explicit artifact and credential separation.
- [⚙️ How to deploy apps with Codemagic and GitHub Actions](https://blog.codemagic.io/deploy-your-app-to-app-store-with-codemagic-cli-tools-and-github-actions) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Walks through how to deploy apps with Codemagic and GitHub Actions, with practical context for CI/CD & Automation and Developer Tools. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🤩 An unofficial App Store Connect status page](https://www.runway.team/is-app-store-connect-down) — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem
  **NeKI brief:** Examines An unofficial App Store Connect status page in the context of App Distribution & Store Operations and Apple Platform Ecosystem. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [this awesome article](https://blog.eidinger.info/why-and-how-to-adopt-actionscheckoutv3-in-your-github-action-workflow) — Article · Topics: Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Examines actions/checkout GitHub action updated! in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [👀 The Swift 6 release process](https://forums.swift.org/t/swift-6-0-release-process/70220) — Article · Topics: Swift
  **NeKI brief:** post. This link is retained as a technical reading lead for Apple-platform development.
- [🛑 Deprecation of widely used GitHub Actions actions](https://github.blog/changelog/2024-02-13-deprecation-notice-v1-and-v2-of-the-artifact-actions) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Deprecation of widely used GitHub Actions actions in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [upload](https://github.com/actions/upload-artifact) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for @actions/upload-artifact (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [download artifacts](https://github.com/actions/download-artifact) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for actions/download-artifact, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.

## [Issue 35](https://ioscinewsletter.com/issues/35)

- Published: `2024-02-11T00:00:00.000Z`

**Topics:** Accessibility · CI/CD & Automation · Developer Tools · macOS & AppKit · Objective-C & Cocoa · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🧰 Compile and distribute your iOS SDK as a pre-compiled xcframework

**NeKI brief:** Collects this edition’s CI/CD reading on Codemagic CI/CD for mobile teams, Compile and distribute your iOS SDK as a pre-compiled xcframework, and Finding SwiftUI accessibility issues automatically. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Codemagic CI/CD for mobile teams](https://codemagic.io/start) — Article · Topics: CI/CD & Automation · Testing · Xcode
  **NeKI brief:** Examines Codemagic CI/CD for mobile teams in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧐 Finding SwiftUI accessibility issues automatically](https://holyswift.app/xcode-15-new-feature-streamlined-accessibility-audits) — Article · Topics: Accessibility · Swift · Testing
  **NeKI brief:** Examines Finding SwiftUI accessibility issues automatically in the context of Accessibility and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🆕 GitHub-hosted macOS Sonoma runners are now available!](https://github.blog/changelog/2024-01-30-github-actions-macos-14-sonoma-is-now-available) — Article · Topics: Developer Tools · macOS & AppKit · Personal Essays
  **NeKI brief:** Examines GitHub-hosted macOS Sonoma runners are now available! in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔐 More keys added to GitHub’s secret scanning](https://github.blog/changelog/2024-02-06-secret-scanning-adds-validity-checks-for-stripe-telegram-sendgrid-and-more) — Article · Topics: Developer Tools
  **NeKI brief:** Examines More keys added to GitHub’s secret scanning in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧰 Compile and distribute your iOS SDK as a pre-compiled xcframework](https://krausefx.com/blog/how-to-automaticallycompile-and-distribute-your-ios-sdk-as-a-pre-compiled-xcframework) — Article · Topics: CI/CD & Automation · Objective-C & Cocoa
  **NeKI brief:** Examines Compile and distribute your iOS SDK as a pre-compiled xcframework in the context of CI/CD & Automation and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 34](https://ioscinewsletter.com/issues/34)

- Published: `2024-01-28T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Objective-C & Cocoa · Swift · Swift Package Manager · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · ☁️ Xcode Cloud workshop coming soon

**NeKI brief:** Collects this edition’s CI/CD reading on Introducing Rollbacks by Runway, this awesome article by Jon Porter and David Pierce at The Verge, and How to upload dSYMs files to Sentry with Xcode Cloud. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [⬆️ How to upload dSYMs files to Sentry with Xcode Cloud](https://sowenjub.me/writes/how-to-upload-dsyms-files-to-sentry-with-xcode-cloud) — Article · Topics: Developer Career & Practice · Xcode
  **NeKI brief:** Walks through how to upload dSYMs files to Sentry with Xcode Cloud, with practical context for Developer Career & Practice and Xcode. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Introducing Rollbacks by Runway](https://www.runway.team/rollbacks) — Article
  **NeKI brief:** Examines Introducing Rollbacks by Runway in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 33](https://ioscinewsletter.com/issues/33)

- Published: `2024-01-14T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Dependency Injection · Developer Tools · Security & Privacy · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · ‼️ New requirements for apps with third-party dependencies

**NeKI brief:** Collects this edition’s CI/CD reading on Introducing Rollbacks by Runway, Platform-specific release notes with Xcode Cloud, and Scalable iOS CI. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📝 Platform-specific release notes with Xcode Cloud](https://www.finnvoorhees.com/words/platform-specific-release-notes-with-xcode-cloud) — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem · Xcode
  **NeKI brief:** Summarises Platform-specific release notes with Xcode Cloud for App Distribution & Store Operations and Apple Platform Ecosystem. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Introducing Rollbacks by Runway](https://www.runway.team/rollbacks) — Article
  **NeKI brief:** Examines Introducing Rollbacks by Runway in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Scalable iOS CI](https://albertodebortoli.com/2024/01/03/scalable-continuous-integration-for-ios) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Scalable iOS CI in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🎓 GitHub Actions certifications](https://github.blog/2024-01-08-github-certifications-are-generally-available) — Article · Topics: Developer Tools
  **NeKI brief:** Examines GitHub Actions certifications in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 32](https://ioscinewsletter.com/issues/32)

- Published: `2023-12-31T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Macros & Metaprogramming · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🥇 Improving the build time of SPM packages

**NeKI brief:** Collects this edition’s CI/CD reading on Introducing Rollbacks by Runway, Improving the build time of SPM packages, and Setting up SwiftFormat in your projects. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🥉 Automatic memory leak detection on CI/CD](https://levelup.gitconnected.com/automating-memory-leak-detection-with-ci-integration-for-ios-380f08a55f0b) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines Automating Memory Leak Detection with CI Integration for iOSA solution to automate memory leak detection in… in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🥉 A new approach to testing in Swift](https://forums.swift.org/t/a-new-approach-to-testing-in-swift/67425) — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **NeKI brief:** Examines A new macro-based approach to testing in Swift in the context of Macros & Metaprogramming and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🥈 Setting up SwiftFormat in your projects](https://www.codewithkasetti.com/posts/swiftformat_integration_automation) — Article · Topics: Swift
  **NeKI brief:** Presents swiftformat automation for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Introducing Rollbacks by Runway](https://www.runway.team/rollbacks) — Article
  **NeKI brief:** Examines Introducing Rollbacks by Runway in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🥇 Improving the build time of SPM packages](https://www.manu.show/2023-08-18-improve-build-times-in-spm-packages-and-in-your-apps) — Article
  **NeKI brief:** Examines Making your builds faster in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 31](https://ioscinewsletter.com/issues/31)

- Published: `2023-12-17T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Macros & Metaprogramming · Objective-C & Cocoa · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · ☁️ 25 hours of Xcode Cloud now included with the Apple Developer Program

**NeKI brief:** Collects this edition’s CI/CD reading on Introducing Rollbacks by Runway, latest issue of iOS Dev Weekly, and Configure your GitHub repositories using yaml files. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📦 Distributing Swift macros using CocoaPods](https://www.polpiella.dev/cocoapods-swift-macros) — Article · Topics: Macros & Metaprogramming · Objective-C & Cocoa · Swift
  **NeKI brief:** Details distributing a Swift macro through CocoaPods, including packaging constraints for compiler plugins. Use it when a macro package must support consumers outside SwiftPM and the distribution model changes build integration.
- [to read the full release notes](https://github.com/actions/upload-artifact/blob/main/README.md) — Source repository · Topics: Developer Tools · Performance
  **NeKI brief:** Provides the source and change history for to read the full release notes, relevant to Developer Tools and Performance. Inspect its implementation, open issues, and release state before adopting the approach.
- [✨ Using Emerge Tools on CI/CD to optimise your app’s size](https://blog.codemagic.io/optimising-ios-app-size-emerge-tools-ci-cd) — Article · Topics: CI/CD & Automation · Combine & Reactive Programming
  **NeKI brief:** Examines Using Emerge Tools on CI/CD to optimise your app’s size in the context of CI/CD & Automation and Combine & Reactive Programming. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Introducing Rollbacks by Runway](https://www.runway.team/rollbacks) — Article
  **NeKI brief:** Examines Introducing Rollbacks by Runway in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [latest issue of iOS Dev Weekly](https://iosdevweekly.com/issues/640) — Article · Topics: Testing
  **NeKI brief:** Examines latest issue of iOS Dev Weekly in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚙️ Configure your GitHub repositories using yaml files](https://www.roger.ml/p/syncing-github-repository-settings) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Configure your GitHub repositories using yaml files in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 A new version of the artifacts action is out!](https://github.blog/changelog/2023-12-14-github-actions-artifacts-v4-is-now-generally-available) — Article · Topics: Developer Tools
  **NeKI brief:** Examines A new version of the artifacts action is out! in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [actions/upload-artifact](https://github.com/actions/upload-artifact) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for @actions/upload-artifact (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [actions/download-artifact](https://github.com/actions/download-artifact) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for actions/download-artifact, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.

## [Issue 30](https://ioscinewsletter.com/issues/30)

- Published: `2023-12-03T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Macros & Metaprogramming · Swift · Swift Package Manager · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🔨 How to import Swift macros without using Swift Package Manager

**NeKI brief:** Collects this edition’s CI/CD reading on Introducing Rollbacks by Runway, How to import Swift macros without using Swift Package Manager, and Self-hosted vs fully managed CI/CD solutions. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🔨 How to import Swift macros without using Swift Package Manager](https://www.polpiella.dev/binary-swift-macros) — Article · Topics: Macros & Metaprogramming · Swift · Swift Package Manager
  **NeKI brief:** Builds binary Swift macros and discusses packaging compiler plugins for consumers. Useful when distributing macro implementations without exposing source, while accounting for toolchain and platform compatibility.
- [📦 Use Swift SDKs to cross-compile Swift packages to Linux](https://www.polpiella.dev/swift-sdks) — Article · Topics: Product Design · Swift · Swift Package Manager
  **NeKI brief:** Explains using Swift SDKs to cross-compile packages for Linux and other targets. Use it when separating SDK availability from compiler compatibility in a multi-platform Swift package pipeline.
- [📹 Free Xcode Cloud course on Youtube](https://www.youtube.com/playlist?list=PLVauIwpFOVbCi4ZRVH38PmmMdsg1RmODD%3Futm_campaign%3DiOS+CI+Newsletter%26utm_medium%3Dweb%26utm_source%3DiOS+CI+Newsletter+Issue+30%26utm_content%3Ddec_03_23) — Video · Topics: Developer Community & Business · Xcode
  **NeKI brief:** Records Free Xcode Cloud course on Youtube as a visual walkthrough relevant to Developer Community & Business and Xcode. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [✨ How and why to use Bazel to build your iOS projects](https://blog.codemagic.io/bazel-how-i-learned-to-stop-worrying-and-love-building-systems) — Article · Topics: Testing
  **NeKI brief:** Examines How and why to use Bazel to build your iOS projects in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Introducing Rollbacks by Runway](https://www.runway.team/rollbacks) — Article
  **NeKI brief:** Examines Introducing Rollbacks by Runway in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 29](https://ioscinewsletter.com/issues/29)

- Published: `2023-11-19T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Macros & Metaprogramming · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🔮 A (very) early look at the future of testing in Swift

**NeKI brief:** Collects this edition’s CI/CD reading on on my blog this week, A (very) early look at the future of testing in Swift, and new macro-based open-source proof of concept Swift package. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [on my blog this week](https://www.polpiella.dev/core-data-migration-app-group) — Article · Topics: Core Data · Performance · Persistence & Synchronisation
  **NeKI brief:** Moving a Core Data store into an App Group container combines a filesystem relocation with model loading and coordinated migration. The sequence must preserve the old store until a successful copy and open have been verified.
- [🔮 A (very) early look at the future of testing in Swift](https://www.polpiella.dev/swift-testing) — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **NeKI brief:** Introduces Swift Testing in the Swift 6 toolchain, then maps representative XCTest cases to the macro-based test and expectation APIs.
- [new macro-based open-source proof of concept Swift package](https://github.com/apple/swift-testing) — Source repository · Topics: Macros & Metaprogramming · Swift · Testing
  **NeKI brief:** Provides the source and change history for new macro-based open-source proof of concept Swift package, relevant to Macros & Metaprogramming and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [🔙 Deploy iOS apps safely with instant rollbacks](https://www.runway.team/blog/introducing-rollbacks-by-runway) — Article
  **NeKI brief:** Examines Deploy iOS apps safely with instant rollbacks in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📏 Keeping an eye on your app size](https://engineering.atspotify.com/2023/11/the-what-why-and-how-of-mastering-app-size) — Article
  **NeKI brief:** Examines Keeping an eye on your app size in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 28](https://ioscinewsletter.com/issues/28)

- Published: `2023-11-05T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Foundation & Data Formats · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🚀 Making your Swift tools available on Windows

**NeKI brief:** Collects this edition’s CI/CD reading on Making your Swift tools available on Windows, Fastlane officially moves to the Mobile Native Foundation, and Stellar: The idea of Swift replacement for Fastlane. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🎉 Fastlane officially moves to the Mobile Native Foundation](https://github.com/MobileNativeFoundation/discussions/discussions/194) — Source repository · Topics: CI/CD & Automation · Developer Tools · Foundation & Data Formats
  **NeKI brief:** Provides the source and change history for Fastlane might be moving to Mobile Native Foundation!, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Breeze](https://github.com/swift-sprinter/Breeze) — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Breeze, relevant to Developer Community & Business and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🚀 Making your Swift tools available on Windows](https://www.polpiella.dev/running-swift-on-widnows-with-gha) — Article · Topics: Personal Essays · Swift
  **NeKI brief:** GitHub Actions can exercise a Swift package on Windows, exposing filesystem, Foundation, and path assumptions hidden by macOS CI. A matrix job turns portability into a repeatable test rather than a late release surprise.
- [⭐️ Stellar: The idea of Swift replacement for Fastlane](https://albertodebortoli.com/2023/10/29/the-idea-of-a-fastlane-replacement) — Article · Topics: CI/CD & Automation · Swift
  **NeKI brief:** Examines Stellar: The idea of Swift replacement for Fastlane in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📹 [NSLondon] Serverless in Swift Like a Breeze](https://www.youtube.com/watch?v=D4qSv_fhQIo&t=4s) — Video · Topics: Developer Community & Business · Swift
  **NeKI brief:** Records NSLondon] Serverless in Swift Like a Breeze as a visual walkthrough relevant to Developer Community & Business and Swift. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [🚴 Behind the scenes of the Glovo iOS app](https://tuist.io/blog/2023/11/03/glovo) — Article
  **NeKI brief:** Examines Behind the scenes of the Glovo iOS app in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 27](https://ioscinewsletter.com/issues/27)

- Published: `2023-10-22T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Performance · Security & Privacy · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 💡 Adding an Info.plist file to a Swift executable

**NeKI brief:** Collects this edition’s CI/CD reading on Adding an Info.plist file to a Swift executable, Automated memory leak detection on CI/CD, and 1Password + CI/CD. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🪠 Automated memory leak detection on CI/CD](https://levelup.gitconnected.com/automating-memory-leak-detection-with-ci-integration-for-ios-380f08a55f0b) — Article · Topics: CI/CD & Automation · Developer Tools · Xcode
  **NeKI brief:** Examines Automating Memory Leak Detection with CI Integration for iOSA solution to automate memory leak detection in… in the context of Developer Tools and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔐 1Password + CI/CD](https://blog.1password.com/1password-service-accounts) — Article · Topics: CI/CD & Automation · Security & Privacy
  **NeKI brief:** Examines 1Password + CI/CD in the context of CI/CD & Automation and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📹 [NSSpain] Why CI/CD won’t save your mobile team](https://vimeo.com/865678854) — Video · Topics: CI/CD & Automation · Graphics, Media & Games
  **NeKI brief:** Records NSSpain] Why CI/CD won’t save your mobile team as a visual walkthrough relevant to CI/CD & Automation and Graphics, Media & Games. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [💡 Adding an Info.plist file to a Swift executable](https://www.polpiella.dev/info-plist-swift-cli) — Article · Topics: Swift
  **NeKI brief:** Shows a Swift command-line tool reading and modifying Info.plist data. Useful for build and release automation that needs typed manipulation instead of brittle shell text substitutions.

## [Issue 26](https://ioscinewsletter.com/issues/26)

- Published: `2023-10-08T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Developer Tools · Performance · Swift · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🎉 M1 GitHub-hosted runners publicly available!

**NeKI brief:** Collects this edition’s CI/CD reading on M1 GitHub-hosted runners publicly available!, mitigated by CI/CD providers like Bitrise, and Makefiles for iOS developers. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** SwiftFormat offers configurable source-formatting rules and a mature command-line workflow. Follow it when comparing formatter policy, rule customization, and repository integration against Apple's swift-format rather than treating formatting as purely cosmetic.
- [📦 Makefiles for iOS developers](https://arturgruchala.com/lost-art-of-makefile) — Article · Topics: Swift
  **NeKI brief:** Examines Makefiles for iOS developers in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 The ultimate guide to SwiftFormat](https://www.codewithkasetti.com/posts/swiftformat_integration_automation) — Article · Topics: Swift
  **NeKI brief:** Presents swiftformat automation for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [🎉 M1 GitHub-hosted runners publicly available!](https://github.blog/changelog/2023-10-02-github-actions-apple-silicon-m1-macos-runners-are-now-available-in-public-beta) — Article · Topics: Developer Tools · macOS & AppKit
  **NeKI brief:** Examines M1 GitHub-hosted runners publicly available! in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔍 Understanding the impact of analytics frameworks](https://www.emergetools.com/blog/posts/comparing-top-analytics-sdks-for-ios) — Article
  **NeKI brief:** Examines Understanding the impact of analytics frameworks in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 25](https://ioscinewsletter.com/issues/25)

- Published: `2023-09-24T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Macros & Metaprogramming · Swift · Swift Package Manager · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🚀 How to set up Swift on Linux using swiftly

**NeKI brief:** Collects this edition’s CI/CD reading on How to set up Swift on Linux using swiftly, Swift Server Workgroup (SSWG), and swiftly. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [swiftly](https://github.com/swift-server/swiftly) — Source repository · Topics: Developer Tools · Product Design · Swift
  **NeKI brief:** Swiftly installs, selects, and updates Swift toolchains from the command line. Use it when CI or local development must switch compiler releases predictably without manually managing toolchain bundles and PATH configuration.
- [📦 Swift Package template](https://github.com/mattmassicotte/PackageTemplate) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Provides the source and change history for Swift Package template, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [accessibility audits in Xcode 15](https://www.polpiella.dev/xcode-15-automated-accessibility-audits) — Article · Topics: Accessibility · Swift · Xcode
  **NeKI brief:** Shows enabling Xcode 15 accessibility audits in UI tests to detect missing labels, clipped text, contrast failures, and Dynamic Type gaps. It turns an interactive audit into repeatable regression coverage during the UI test flow.
- [new network request permissions for Swift Package plugins](https://www.polpiella.dev/network-requests-in-swift-package-plugins) — Article · Topics: Accessibility · Swift · Swift Package Manager
  **NeKI brief:** Swift 5.9 package plugins can perform network requests under explicit build-tool constraints. Follow it to understand capability declarations and reproducibility risks before making a build depend on remote data.
- [🚀 How to set up Swift on Linux using swiftly](https://www.polpiella.dev/setting-up-swift-on-linux-ci-cd-using-swiftly) — Article · Topics: Product Design · Swift
  **NeKI brief:** Swiftly pins and installs a chosen Swift toolchain on Linux runners before SwiftPM builds execute. This makes CI versions reproducible and exposes portability failures independently from the developer's local Xcode installation.
- [Swift Server Workgroup (SSWG)](https://www.swift.org/sswg) — Article · Topics: Product Design · Swift
  **NeKI brief:** The Swift Server Workgroup coordinates ecosystem efforts for server-side Swift. Use it to discover supported libraries and governance context, not as an implementation reference.
- [🖥️ How to use EC2 Macs for Apple app CI/CD](https://bitrise.io/blog/post/summit-speaker-spotlight-series-aws) — Article · Topics: App Intents & System Surfaces · CI/CD & Automation
  **NeKI brief:** Walks through how to use EC2 Macs for Apple app CI/CD, with practical context for App Intents & System Surfaces and CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🧪 A new macro-based approach to testing in Swift](https://forums.swift.org/t/a-new-approach-to-testing-in-swift/67425) — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **NeKI brief:** Examines A new macro-based approach to testing in Swift in the context of Macros & Metaprogramming and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [actions/checkout](https://github.com/actions/checkout) — Source repository · Topics: Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for @actions/checkout (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [actions/upload-artifact](https://github.com/actions/upload-artifact) — Source repository · Topics: Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for @actions/upload-artifact (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [this article](https://blog.eidinger.info/why-and-how-to-adopt-actionscheckoutv3-in-your-github-action-workflow) — Article · Topics: Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Examines actions/checkout GitHub action updated! in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🎉 Swift 5.9 is out!](https://www.swift.org/blog/swift-5.9-released) — Article · Topics: Swift
  **NeKI brief:** Summarises Read the blog post to see what's new for Macros & Metaprogramming and Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [⚠️ Time to update your GitHub Actions](https://github.blog/changelog/2023-09-22-github-actions-transitioning-from-node-16-to-node-20) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Time to update your GitHub Actions in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 24](https://ioscinewsletter.com/issues/24)

- Published: `2023-09-10T00:00:00.000Z`

**Topics:** Accessibility · App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Performance · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🚀 Automated accessibility testing

**NeKI brief:** Collects this edition’s CI/CD reading on Issue 24, Automated accessibility testing, and ETTrace: Faster performance debugging. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🚀 Automated accessibility testing](https://www.polpiella.dev/xcode-15-automated-accessibility-audits) — Article · Topics: Accessibility · Testing · Xcode
  **NeKI brief:** Shows enabling Xcode 15 accessibility audits in UI tests to detect missing labels, clipped text, contrast failures, and Dynamic Type gaps. It turns an interactive audit into repeatable regression coverage during the UI test flow.
- [⚡️ ETTrace: Faster performance debugging](https://swiftrocks.com/faster-performance-debugging-with-ettrace) — Article · Topics: Developer Tools · Performance · Swift
  **NeKI brief:** Examines ETTrace: Faster performance debugging in the context of Developer Tools and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💻 How to set up self-hosted GHA runners](https://www.manu.show/2023-09-03-self-hosted-gha-runners) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Walks through how to set up self-hosted GHA runners, with practical context for CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [✅ Get ASC app status updates on Slack](https://www.roger.ml/p/launching-statused) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation
  **NeKI brief:** Examines Get ASC app status updates on Slack in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 23](https://ioscinewsletter.com/issues/23)

- Published: `2023-08-27T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 💀 Finding dead code in your app with Reaper

**NeKI brief:** Collects this edition’s CI/CD reading on Xcode Cloud scripts: Fastlane and Cocoapods, Xcode Cloud: Generating and translating TestFlight test notes…, and Collecting Xcode Cloud metrics using webhooks. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Xcode Cloud scripts: Fastlane and Cocoapods](https://www.polpiella.dev/xcode-cloud-scripts-fastlane-and-cocoapods) — Article · Topics: CI/CD & Automation · Objective-C & Cocoa · Xcode
  **NeKI brief:** Xcode Cloud CI scripts can install tools such as Fastlane and CocoaPods before build phases. Use pinned versions and deterministic setup, keeping scripts resilient to hosted-image changes and safe to rerun.
- [Xcode Cloud: Generating and translating TestFlight test notes automatically](https://www.polpiella.dev/setting-testflight-test-notes-for-xcode-cloud-builds) — Article · Topics: App Distribution & Store Operations · Testing · Xcode
  **NeKI brief:** Xcode Cloud automation generates localized TestFlight test notes through build metadata and APIs. It is useful for treating release communication as pipeline output, with authentication and locale mapping kept outside app code.
- [NYSwifty 2023: Getting started with Xcode Cloud](https://www.youtube.com/watch?v=5Xf5ihKvogs%3Futm_campaign%3DiOS+CI+Newsletter%26utm_medium%3Dweb%26utm_source%3DiOS+CI+Newsletter+Issue+23%26utm_content%3Daug_27_23) — Video · Topics: Objective-C & Cocoa · Swift · Xcode
  **NeKI brief:** Records NYSwifty 2023: Getting started with Xcode Cloud as a visual walkthrough relevant to Objective-C & Cocoa and Swift. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [GitHub webhooks 🤝 Xcode Cloud](https://www.polpiella.dev/github-webhooks-and-xcode-cloud) — Article · Topics: Developer Tools · Xcode
  **NeKI brief:** A GitHub webhook can initiate an Xcode Cloud build from a qualifying pull-request comment. Use authenticated event validation and narrowly defined trigger syntax, so comments cannot accidentally become a deployment control channel.
- [Collecting Xcode Cloud metrics using webhooks](https://www.polpiella.dev/xcode-cloud-webhooks) — Article · Topics: Xcode
  **NeKI brief:** Xcode Cloud webhooks can send build events to an external metrics collector. Use signed, idempotent ingestion with a durable event model, separating reporting failures from the CI workflow's actual build result.
- [Scheduling app releases with Xcode Cloud](https://www.polpiella.dev/scheduling-app-releases-with-xcode-cloud) — Article · Topics: Xcode
  **NeKI brief:** Xcode Cloud scheduling coordinates release builds with App Store delivery windows. The guide is useful for separating build readiness from release approval, so automation does not bypass human checks for production distribution.
- [💀 Finding dead code in your app with Reaper](https://www.emergetools.com/blog/posts/dead-code-detection-with-reaper) — Article
  **NeKI brief:** Examines Finding dead code in your app with Reaper in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Reaper](https://docs.emergetools.com/docs/reaper) — Article
  **NeKI brief:** Examines Reaper in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔍 How do symbols affect app size?](https://mfaani.com/posts/devtools/optimizing-app-size/how-can-i-inspect-the-size-impact-of-symbols-in-an-app-binary) — Article
  **NeKI brief:** Examines How do symbols affect app size? in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💨 Making your builds faster](https://www.manu.show/2023-08-18-improve-build-times-in-spm-packages-and-in-your-apps) — Article
  **NeKI brief:** Examines Making your builds faster in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 22](https://ioscinewsletter.com/issues/22)

- Published: `2023-08-13T00:00:00.000Z`

**Topics:** CI/CD & Automation · Dependency Injection · Developer Tools · Hardware & Devices · Swift · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🔁 Chxcode: a tool to easily manage Xcode versions

**NeKI brief:** Collects this edition’s CI/CD reading on as a scheduled GitHub Actions workflow that would run every Friday…, an initial article on how you can set up scheduled Swift AWS lambdas, and Chxcode: a tool to easily manage Xcode versions. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🎉 GitHub’s CodeQL and Dependabot now support Swift](https://blog.eidinger.info/github-embraces-swift-and-provides-code-analysis-security-alerts-and-dependency-updates-for-swift-projects) — Article · Topics: Developer Tools · Security & Privacy · Swift
  **NeKI brief:** Examines GitHub’s CodeQL and Dependabot now support Swift in the context of Developer Tools and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [as a scheduled GitHub Actions workflow that would run every Friday at noon and invoke a Swift CLI](https://www.polpiella.dev/scheduling-tweets-with-github-actions-and-swift) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** A Swift command scheduled by GitHub Actions automates social posting on a cron-like trigger. Follow it to see secret handling, time-zone assumptions and idempotency concerns in a small operational workflow.
- [🔁 Chxcode: a tool to easily manage Xcode versions](https://github.com/klaaspieter/chxcode) — Source repository · Topics: Developer Tools · Xcode
  **NeKI brief:** Provides the source and change history for Chxcode: a tool to easily manage Xcode versions, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [an amazing article on using keyboard shortcuts to smartly open the correct version of Xcode](https://christianselig.com/2023/08/smartly-open-xcode) — Article · Topics: Hardware & Devices · Xcode
  **NeKI brief:** Examines an amazing article on using keyboard shortcuts to smartly open the correct version of Xcode in the context of Hardware & Devices and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔨 Create Pull Requests automatically using Fastlane](https://mdb1.github.io/2023-08-12-use-fastlane-to-create-prs) — Article · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines Create Pull Requests automatically using Fastlane in the context of CI/CD & Automation and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [an initial article on how you can set up scheduled Swift AWS lambdas](https://www.polpiella.dev/scheduled-swift-aws-lambdas) — Article · Topics: Swift
  **NeKI brief:** Scheduled Swift Lambdas use CloudWatch events to run work independently of user requests. Follow it to model idempotent recurring jobs, with time zones, failures and permissions handled by the deployment configuration.
- [📸 Automatic screenshot generation with Fastlane](https://tanaschita.com/20230724-fastlane-screenshots-ios) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Fastlane automates localized App Store screenshots through repeatable simulator runs. Follow it to keep devices, schemes and locale data deterministic, turning a manual release artifact into a checked pipeline output.
- [the snapshot action](https://docs.fastlane.tools/actions/snapshot) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines the snapshot action in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚨 CloudWatch dashboards and alarms on Mac instances](https://albertodebortoli.com/2023/08/06/cloudwatch-dashboards-and-alarms-on-mac-instances) — Article
  **NeKI brief:** Examines CloudWatch dashboards and alarms on Mac instances in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 21](https://ioscinewsletter.com/issues/21)

- Published: `2023-07-31T00:00:00.000Z`

**Topics:** CI/CD & Automation · Dependency Injection · Swift · Swift Package Manager · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 📦 Committing SPM dependencies to source control

**NeKI brief:** Collects this edition’s CI/CD reading on website, Committing SPM dependencies to source control, and an article on the solution we came up with at the time. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🧰 How to create a binary framework from a Swift Package](https://blog.eidinger.info/why-is-it-so-damn-difficult-to-create-a-binary-framework-for-your-swift-package) — Article · Topics: Objective-C & Cocoa · Swift · Swift Package Manager
  **NeKI brief:** Walks through how to create a binary framework from a Swift Package, with practical context for Objective-C & Cocoa and Swift. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [🔐 How to pass environment variables to Xcode from the CI](https://testableapple.com/xctest-credentials-management) — Article · Topics: Developer Career & Practice · Testing · Xcode
  **NeKI brief:** Walks through how to pass environment variables to Xcode from the CI, with practical context for Developer Career & Practice and Testing. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Qonto](https://qonto.com/en) — Article · Topics: CI/CD & Automation · Testing
  **NeKI brief:** Examines Qonto in the context of CI/CD & Automation and Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [this amazing article about secrets](https://nshipster.com/secrets) — Article · Topics: Xcode
  **NeKI brief:** Discusses managing secrets in iOS projects and the risks of embedding credentials in app binaries. Use it to route Keychain, build configuration, and server-mediated secret handling decisions.
- [💨 Tuist + CodeMagic: Optimising iOS app builds](https://blog.codemagic.io/ios-app-caching-using-tuist-and-codemagic) — Article
  **NeKI brief:** Examines Tuist + CodeMagic: Optimising iOS app builds in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [an article on the solution we came up with at the time](https://www.polpiella.dev/safely-pinning-spm-depedencies-to-exact-versions) — Article · Topics: Dependency Injection
  **NeKI brief:** Exact Swift Package dependency pins make builds reproducible and reviewable. The article is useful for weighing update control against security freshness, especially when lockfile changes need deliberate dependency review.
- [website](https://www.polpiella.dev/speaking) — Article
  **NeKI brief:** Examines website in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 20](https://ioscinewsletter.com/issues/20)

- Published: `2023-07-16T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Career & Practice · Swift · SwiftUI · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · ☁️ Xcode Cloud: Using swift packages that require authentication

**NeKI brief:** Collects this edition’s CI/CD reading on Xcode Cloud: Using swift packages that require authentication, an article last year, and Connect to your EC2 instances from the CLI. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [☁️ Xcode Cloud: Using swift packages that require authentication](https://blog.eidinger.info/using-swift-packages-with-authentication-in-xcode-cloud) — Article · Topics: Swift · Swift Package Manager · Xcode
  **NeKI brief:** Examines Xcode Cloud: Using swift packages that require authentication in the context of Swift and Swift Package Manager. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [an article last year](https://blog.eidinger.info/xcode-133-supports-spm-binary-dependency-in-private-github-release) — Article · Topics: Developer Tools · Objective-C & Cocoa · Xcode
  **NeKI brief:** Examines an article last year in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧰 SDKs and Xcode’s version management](https://alexanderweiss.dev/blog/2023-07-04-appstore-connect-manage-app-version-and-build-number) — Article · Topics: App Distribution & Store Operations · Developer Career & Practice · Xcode
  **NeKI brief:** Examines Beware of Xcode's automatic version management in the context of App Distribution & Store Operations and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [highlight this PR](https://github.com/fastlane/fastlane/pull/20956) — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for highlight this PR, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [EC2macConnector](https://github.com/albertodebortoli/EC2macConnector) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for EC2macConnector, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [🚀 New Fastlane version](https://github.com/fastlane/fastlane/releases/tag/2.214.0) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for New Fastlane version, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [💻 Connect to your EC2 instances from the CLI](https://albertodebortoli.com/2023/07/05/easy-connection-to-aws-mac-instances-with-ec2macconnector) — Article · Topics: Swift
  **NeKI brief:** Examines Connect to your EC2 instances from the CLI in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 19](https://ioscinewsletter.com/issues/19)

- Published: `2023-07-02T00:00:00.000Z`

**Topics:** CI/CD & Automation · Dependency Injection · Developer Tools · Objective-C & Cocoa · Swift · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🧰 Understanding mergeable libraries

**NeKI brief:** Collects this edition’s CI/CD reading on Apple’s Argument Parser, Understanding mergeable libraries, and This GitHub Action helps you keep SPM dependencies up to date!. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Apple’s Argument Parser](https://github.com/apple/swift-argument-parser) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** swift-argument-parser declares command-line options, arguments, subcommands, validation, and help in typed Swift definitions. Use it when a developer tool needs discoverable CLI behavior without manually parsing argv or maintaining usage text separately.
- [have created a Swift version of Xcodeproj](https://github.com/tuist/XcodeProj) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** Examines xcodeproj, focusing on back in issue 362 i linked to xcodegen, a way to generate your project files with yaml. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [🤩 Ready to use build utilities for your Swift scripts](https://github.com/onmyway133/Swiftlane) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Ready to use build utilities for your Swift scripts, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [🔨 Modifying Xcode project files programmatically](https://testableapple.com/managing-xcode-project-files-programmatically) — Article · Topics: Testing · Xcode
  **NeKI brief:** Examines Modifying Xcode project files programmatically in the context of Testing and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📦 This GitHub Action helps you keep SPM dependencies up to date!](https://github.com/MarcoEidinger/swift-package-dependencies-check) — Source repository · Topics: Dependency Injection · Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Provides the source and change history for This GitHub Action helps you keep SPM dependencies up to date!, relevant to Dependency Injection and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [📱 An insight into ETTrace’s Cocoapods to SPM migration](https://www.emergetools.com/blog/posts/moving-from-cocoapods-to-swift-package-manager) — Article · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **NeKI brief:** Examines An insight into ETTrace’s Cocoapods to SPM migration in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [ETTrace](https://github.com/EmergeTools/ETTrace) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **NeKI brief:** Provides the source and change history for ETTrace, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [🧰 Understanding mergeable libraries](https://www.polpiella.dev/understanding-mergeable-libraries) — Article · Topics: Apple Platform Ecosystem
  **NeKI brief:** Mergeable libraries change how Xcode can combine framework code into an app binary. The article is useful for evaluating launch and distribution trade-offs, while checking binary size and debugging implications per target.

## [Issue 18](https://ioscinewsletter.com/issues/18)

- Published: `2023-06-18T00:00:00.000Z`

**Topics:** CI/CD & Automation · Maps & Location · Performance · Personal Essays · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 📦 Try new SPM features with version-specific manifests

**NeKI brief:** Collects this edition’s CI/CD reading on Try new SPM features with version-specific manifests, Mobile DevOps Summit is back!, and Uploading link maps to Emerge. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📦 Try new SPM features with version-specific manifests](https://www.polpiella.dev/version-specific-package-manifests) — Article · Topics: Apple Platform Ecosystem · Macros & Metaprogramming · Swift
  **NeKI brief:** Version-specific Package.swift manifests let a package expose different configurations to different Swift toolchains. Follow it for compatibility planning, keeping divergence minimal so package behavior remains understandable across versions.
- [✍️ Fastlane 2.213.0: Run Xcode 14.3 with Rosetta](https://github.com/fastlane/fastlane/releases/tag/2.213.0) — Source repository · Topics: CI/CD & Automation · Developer Tools · Xcode
  **NeKI brief:** Provides the source and change history for Fastlane 2.213.0: Run Xcode 14.3 with Rosetta, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [in this article](https://sarunw.com/posts/open-using-rosetta-in-xcode-14-3) — Article · Topics: CI/CD & Automation · Personal Essays · Xcode
  **NeKI brief:** Explains Xcode's Rosetta launch option for Apple-silicon Macs when simulator or binary tooling still depends on Intel translation. Treat it as a compatibility diagnostic with performance cost, not a default build setting.
- [👀 Uploading link maps to Emerge](https://www.roger.ml/p/emerge-linkmaps) — Article · Topics: Maps & Location · Performance
  **NeKI brief:** Examines Uploading link maps to Emerge in the context of Maps & Location and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [this article](https://www.roger.ml/p/run-xcodebuild-using-rosetta-xcode-14-3) — Article · Topics: CI/CD & Automation · Xcode
  **NeKI brief:** Examines this article in the context of CI/CD & Automation and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📱 Comparing build distribution services](https://www.runway.team/blog/comparing-the-top-pre-production-and-beta-app-distribution-tools) — Article · Topics: Testing
  **NeKI brief:** Examines Comparing build distribution services in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Understanding iOS CI/CD](https://tanaschita.com/20230529-continuous-integration-and-delivery-for-ios) — Article · Topics: CI/CD & Automation
  **NeKI brief:** CI/CD concepts are mapped onto an iOS workflow covering tests, signing and distribution. Follow it to separate build verification from release promotion, with credentials and environment configuration treated as pipeline inputs.

## [Issue 17](https://ioscinewsletter.com/issues/17)

- Published: `2023-06-11T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · Apple Platform Ecosystem · CI/CD & Automation · Developer Community & Business · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · ☁️ Xcode Cloud: Setting TestFlight test notes

**NeKI brief:** Collects this edition’s CI/CD reading on Xcode Cloud: Setting TestFlight test notes, available for free on the WWDCNotes site, and make sure to add it to the site. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [☁️ Xcode Cloud: Setting TestFlight test notes](https://www.polpiella.dev/setting-testflight-test-notes-for-xcode-cloud-builds) — Article · Topics: App Distribution & Store Operations · Testing · Xcode
  **NeKI brief:** Xcode Cloud automation generates localized TestFlight test notes through build metadata and APIs. It is useful for treating release communication as pipeline output, with authentication and locale mapping kept outside app code.
- [available for free on the WWDCNotes site](https://www.wwdcnotes.com/notes/wwdc23/10117) — Article · Topics: App Distribution & Store Operations · Apple Platform Ecosystem
  **NeKI brief:** Summarises available for free on the WWDCNotes site for App Distribution & Store Operations and Apple Platform Ecosystem. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [make sure to add it to the site](https://www.wwdcnotes.com/what-s-missing) — Article · Topics: Apple Platform Ecosystem
  **NeKI brief:** Examines make sure to add it to the site in the context of Apple Platform Ecosystem. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 16](https://ioscinewsletter.com/issues/16)

- Published: `2023-05-21T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Personal Essays · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🔁 Airbnb’s CI/CD migration to AWS

**NeKI brief:** Collects this edition’s CI/CD reading on Airbnb’s CI/CD migration to AWS, Running GitHub Actions workflows locally, and Act. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🏛️ Getting your app ready for Apple silicon](https://bitrise.io/blog/post/transitioning-your-mobile-apps-from-intel-to-apple-silicon) — Article · Topics: Personal Essays · Xcode
  **NeKI brief:** Examines Getting your app ready for Apple silicon in the context of Personal Essays and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🤯 Running GitHub Actions workflows locally](https://grantisom.com/2023/05/15/using-act-to.html) — Article · Topics: Cross-Platform & Web · Developer Tools · Personal Essays
  **NeKI brief:** Examines Running GitHub Actions workflows locally in the context of Cross-Platform & Web and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Act](https://github.com/nektos/act) — Source repository · Topics: Developer Tools · Personal Essays
  **NeKI brief:** Provides the source and change history for Act, relevant to Developer Tools and Personal Essays. Inspect its implementation, open issues, and release state before adopting the approach.
- [this amazing article](https://bogo.wtf/arm64-to-sim.html) — Article · Topics: Cross-Platform & Web · Objective-C & Cocoa
  **NeKI brief:** Examines this amazing article in the context of Cross-Platform & Web and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📱 Edit GitHub Actions workflows from your phone](https://github.blog/changelog/2023-05-11-edit-workflow-files-on-github-mobile) — Article · Topics: Cross-Platform & Web · Developer Tools
  **NeKI brief:** Examines Edit GitHub Actions workflows from your phone in the context of Cross-Platform & Web and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [@actions/checkout (v2)](https://github.com/actions/checkout) — Source repository · Topics: Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for @actions/checkout (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [@actions/upload-artifact (v2)](https://github.com/actions/upload-artifact) — Source repository · Topics: Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for @actions/upload-artifact (v2), relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [If you want a fast and easy way of updating the version for these built-in actions on all your workflows, make sure you check out this article](https://blog.eidinger.info/why-and-how-to-adopt-actionscheckoutv3-in-your-github-action-workflow) — Article · Topics: Developer Tools · Testing
  **NeKI brief:** Examines actions/checkout GitHub action updated! in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [❗️ Node 12 will no longer be allowed in GitHub Actions](https://github.blog/changelog/2023-05-04-github-actions-all-actions-will-run-on-node16-instead-of-node12) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Node 12 will no longer be allowed in GitHub Actions in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 15](https://ioscinewsletter.com/issues/15)

- Published: `2023-05-07T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Performance · Swift · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · 🔁 GitHub Actions workflow side effects

**NeKI brief:** Collects this edition’s CI/CD reading on Swift Heroes, GitHub Actions workflow side effects, and ETTrace: A new tool to profile iOS apps. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [🆕 GitHub Actions: macOS 13 available!](https://github.blog/changelog/2023-04-24-github-actions-macos-13-is-now-available) — Article · Topics: Developer Tools · macOS & AppKit · Personal Essays
  **NeKI brief:** Examines GitHub Actions: macOS 13 available! in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔒 Try GitHub’s new code-scanning support for Swift now!](https://forums.swift.org/t/beta-testers-wanted-get-a-sneak-peek-at-github-s-code-scanning-support-for-swift/64632) — Article · Topics: Developer Tools · Security & Privacy · Swift
  **NeKI brief:** Examines Try GitHub’s new code-scanning support for Swift now! in the context of Developer Tools and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [including Apple themselves](https://www.swift.org/continuous-integration) — Article · Topics: CI/CD & Automation · Swift
  **NeKI brief:** Examines including Apple themselves in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔍 ETTrace: A new tool to profile iOS apps](https://www.emergetools.com/blog/posts/ettrace-reliable-ios-profiling-with-flamecharts) — Article · Topics: Objective-C & Cocoa · Performance · Swift
  **NeKI brief:** Examines ETTrace: A new tool to profile iOS apps in the context of Objective-C & Cocoa and Performance. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [ETTrace](https://github.com/EmergeTools/ETTrace) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Performance
  **NeKI brief:** Provides the source and change history for ETTrace, relevant to Developer Tools and Objective-C & Cocoa. Inspect its implementation, open issues, and release state before adopting the approach.
- [📖 The ultimate guide to Jenkins for iOS](https://www.roger.ml/p/jenkins-ios-setup) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines The ultimate guide to Jenkins for iOS in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift Heroes](https://swiftheroes.com/2023) — Article · Topics: Swift
  **NeKI brief:** Examines Swift Heroes in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🔁 GitHub Actions workflow side effects](https://www.polpiella.dev/github-action-workflows-side-effects) — Article · Topics: Developer Tools
  **NeKI brief:** Workflow-completion events can trigger dependent GitHub Actions jobs without coupling every concern to one pipeline. Use webhook filtering and idempotent handlers, guarding against loops, duplicate delivery and unintended write-side effects.

## [Issue 14](https://ioscinewsletter.com/issues/14)

- Published: `2023-04-23T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Objective-C & Cocoa · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · ☁️ Deploying beta versions using Xcode Cloud

**NeKI brief:** Collects this edition’s CI/CD reading on you can download my slides, Deploying beta versions using Xcode Cloud, and Installing and managing Swift toolchains with Swiftly. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [☁️ Deploying beta versions using Xcode Cloud](https://www.polpiella.dev/how-to-deploy-beta-versions-of-your-app-to-testflight-and-appcenter-with-xcode-cloud) — Article · Topics: App Distribution & Store Operations · Testing · Xcode
  **NeKI brief:** This Xcode Cloud workflow distributes beta builds to TestFlight and App Center from one pipeline. Follow it to compare destination credentials, artifact handling and tester feedback loops without coupling them to source code.
- [🏉 A behind-the-scenes look into Rugby’s latest update](https://swiftyfinch.github.io/en/2023-04-22-rugby-remastered) — Article · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **NeKI brief:** Examines A behind-the-scenes look into Rugby’s latest update in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💡A technical guide to Mobile CI/CD](https://wolfia.com/blog/streamlining-mobile-app-development) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines A technical guide to Mobile CI/CD in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🧰 Installing and managing Swift toolchains with Swiftly](https://github.com/swift-server/swiftly) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** Swiftly installs, selects, and updates Swift toolchains from the command line. Use it when CI or local development must switch compiler releases predictably without manually managing toolchain bundles and PATH configuration.
- [🍕 Should you use CI/CD as an indie dev?](https://blog.codemagic.io/deep-dish-swift-2023) — Article · Topics: CI/CD & Automation · Swift
  **NeKI brief:** Examines Should you use CI/CD as an indie dev? in the context of CI/CD & Automation and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 Fastlane 2.212.2 is out!](https://github.com/fastlane/fastlane/releases/tag/2.212.2) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Fastlane 2.212.2 is out!, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [one of my contributions which makes deliver’s verify_only option work out of the box again by using altool instead of the iTunes Transporter](https://github.com/fastlane/fastlane/pull/20738) — Source repository · Topics: CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for one of my contributions which makes deliver’s verify_only option work out of the box again by using altool…, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Swift Server Work Group](https://swift.org/sswg) — Article · Topics: Swift
  **NeKI brief:** Examines Swift Server Work Group in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [📑 Linting your documentation on CI](https://getstream.io/blog/linting-documentation-with-vale) — Article · Topics: Developer Community & Business
  **NeKI brief:** Examines Linting your documentation on CI in the context of Developer Community & Business. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 13](https://ioscinewsletter.com/issues/13)

- Published: `2023-04-09T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Systems Programming · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 📦 Automating Swift command line tool releases

**NeKI brief:** Collects this edition’s CI/CD reading on Automating Swift command line tool releases, chatty, and Using the -why_load linker flag to reduce app size. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [📦 Automating Swift command line tool releases](https://www.polpiella.dev/automating-swift-package-releases-with-github-actions) — Article · Topics: Architecture · Developer Tools · Swift
  **NeKI brief:** Demonstrates automating Swift package releases with GitHub Actions, including tagging and publishing steps. Use it when making package distribution repeatable and keeping release credentials and versioning inside CI boundaries.
- [chatty](https://github.com/polpielladev/chatty-cli) — Source repository · Topics: Architecture · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for chatty, relevant to Architecture and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [🤯 Using the -why_load linker flag to reduce app size](https://asifmohd.github.io/ios/2023/03/30/reducing-ios-app-size-using-linker.html) — Article · Topics: Cross-Platform & Web · Developer Tools · Systems Programming
  **NeKI brief:** Examines Using the -why_load linker flag to reduce app size in the context of Cross-Platform & Web and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [💻 Tartelet: An app to manage self-hosted ephemeral GitHub runners](https://shape.dk/news-and-knowledge/tartelet) — Article · Topics: Developer Tools
  **NeKI brief:** Examines Tartelet: An app to manage self-hosted ephemeral GitHub runners in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Tartelet](https://github.com/shapehq/tartelet/wiki/Installing-Tartelet) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for Tartelet, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.

## [Issue 12](https://ioscinewsletter.com/issues/12)

- Published: `2023-03-26T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Swift Package Manager · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🚨 New minimum Xcode version for App Store submissions

**NeKI brief:** Collects this edition’s CI/CD reading on Swift Heroes, make sure you book your early bird tickets, and GitHub updated their RSA SSH host key. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [✨ Using GitHub Actions to create PRs automatically](https://github.com/SwiftPackageIndex/PackageList/blob/main/.github/workflows/issues.yml) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Provides the source and change history for Using GitHub Actions to create PRs automatically, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [GitHub webhooks](https://docs.github.com/en/webhooks-and-events/webhooks/about-webhooks) — Source repository · Topics: Developer Tools · Xcode
  **NeKI brief:** Provides the source and change history for GitHub webhooks, relevant to Developer Tools and Xcode. Inspect its implementation, open issues, and release state before adopting the approach.
- [issue comment webhook to trigger an Xcode Cloud build](https://www.polpiella.dev/github-webhooks-and-xcode-cloud) — Article · Topics: Developer Tools · Xcode
  **NeKI brief:** A GitHub webhook can initiate an Xcode Cloud build from a qualifying pull-request comment. Use authenticated event validation and narrowly defined trigger syntax, so comments cannot accidentally become a deployment control channel.
- [❗️ GitHub updated their RSA SSH host key](https://github.blog/2023-03-23-we-updated-our-rsa-ssh-host-key) — Article · Topics: Developer Tools · Security & Privacy
  **NeKI brief:** Examines GitHub updated their RSA SSH host key in the context of Developer Tools and Security & Privacy. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift Heroes](https://swiftheroes.com/2023) — Article · Topics: Swift
  **NeKI brief:** Examines Swift Heroes in the context of Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚡️ M1 macOS runners now available on CircleCI](https://circleci.com/blog/m1-mac-resource-class) — Article · Topics: Developer Tools
  **NeKI brief:** Examines M1 macOS runners now available on CircleCI in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 11](https://ioscinewsletter.com/issues/11)

- Published: `2023-03-12T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · macOS & AppKit · Swift · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · 🔀 Managing multiple versions of Xcode using Fastlane

**NeKI brief:** Collects this edition’s CI/CD reading on Managing multiple versions of Xcode using Fastlane, release of Fastlane 2.211.0, and 12-core GitHub-hosted macOS runners. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [release of Fastlane 2.211.0](https://github.com/fastlane/fastlane/releases/tag/2.211.0) — Source repository · Topics: CI/CD & Automation · Developer Tools · Xcode
  **NeKI brief:** Provides the source and change history for release of Fastlane 2.211.0, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [version 1.3.0](https://github.com/RobotsAndPencils/xcodes/releases/tag/1.3.0) — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Xcode
  **NeKI brief:** Provides the source and change history for version 1.3.0, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [🔀 Managing multiple versions of Xcode using Fastlane](https://www.polpiella.dev/managing-xcode-installs-using-fastlane) — Article · Topics: CI/CD & Automation · Xcode
  **NeKI brief:** Fastlane can select the Xcode version used by CI before invoking build actions. Use an explicit version policy and image verification, keeping toolchain upgrades separate from ordinary application changes for reproducible builds.
- [☁️ Manny’s Xcode Cloud setup](https://actuallyzach.com/blog/xcodeCloudWorkflow) — Article · Topics: Xcode
  **NeKI brief:** Examines Manny’s Xcode Cloud setup in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [🚀 How to build custom Fastlane actions](https://www.runway.team/blog/how-to-build-custom-fastlane-action-and-plugin) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Walks through how to build custom Fastlane actions, with practical context for CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Runway’s blog](https://www.runway.team/blog) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines Runway’s blog in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [⚡️ 12-core GitHub-hosted macOS runners](https://github.blog/2023-03-01-github-actions-introducing-faster-github-hosted-x64-macos-runners) — Article · Topics: Developer Tools · macOS & AppKit
  **NeKI brief:** Examines 12-core GitHub-hosted macOS runners in the context of Developer Tools and macOS & AppKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 10](https://ioscinewsletter.com/issues/10)

- Published: `2023-02-26T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Foundation & Data Formats · Swift · Swift Package Manager

**Sections:** Stay up to date with the latest iOS CI/CD news · Safely depending on exact versions of Swift Packages

**NeKI brief:** Collects this edition’s CI/CD reading on Safely depending on exact versions of Swift Packages, Pull Request, and the release of version 2.212.1 of Fastlane. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Safely depending on exact versions of Swift Packages](https://www.polpiella.dev/safely-pinning-spm-depedencies-to-exact-versions) — Article · Topics: Dependency Injection · Swift · Swift Package Manager
  **NeKI brief:** Exact Swift Package dependency pins make builds reproducible and reviewable. The article is useful for weighing update control against security freshness, especially when lockfile changes need deliberate dependency review.
- [migrating to using an App Store Connect API key as your authentication method going forward](https://www.polpiella.dev/fastlane-appstore-connect-api-and-github-actions) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** App Store Connect API keys let Fastlane and GitHub Actions authenticate without an interactive Apple ID session. Use encrypted, scoped credentials and rotation, ensuring CI logs never expose issuer, key ID or private key material.
- [Fastlane iOS developer guide](https://tanaschita.com/20230213-fastlane-ios-developer-guide) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation
  **NeKI brief:** Fastlane organizes testing, signing and App Store delivery into repeatable lanes. The guide is useful for making release steps explicit, with credentials and environment-specific configuration kept out of source control.
- [Pull Request](https://github.com/fastlane/fastlane/pull/21073) — Source repository · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for Pull Request, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [the release of version 2.212.1 of Fastlane](https://github.com/fastlane/fastlane/releases/tag/2.212.1) — Source repository · Topics: CI/CD & Automation · Developer Tools · Swift
  **NeKI brief:** Provides the source and change history for the release of version 2.212.1 of Fastlane, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Fastlane might be moving to Mobile Native Foundation!](https://github.com/MobileNativeFoundation/discussions/discussions/194) — Source repository · Topics: CI/CD & Automation · Developer Tools · Foundation & Data Formats
  **NeKI brief:** Provides the source and change history for Fastlane might be moving to Mobile Native Foundation!, relevant to CI/CD & Automation and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Quickstart CI/CD by Runway](https://www.runway.team/blog/introducing-quickstart-ci-cd-by-runway) — Article · Topics: CI/CD & Automation · Cross-Platform & Web
  **NeKI brief:** Examines Quickstart CI/CD by Runway in the context of CI/CD & Automation and Cross-Platform & Web. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 9](https://ioscinewsletter.com/issues/9)

- Published: `2023-02-12T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · Using App Store Connect API to trigger Xcode Cloud workflows

**NeKI brief:** Collects this edition’s CI/CD reading on Using App Store Connect API to trigger Xcode Cloud workflows, appstoreconnect-swift-sdk, and GitHub merge queues are now on public beta. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Using App Store Connect API to trigger Xcode Cloud workflows](https://www.polpiella.dev/using-app-store-connect-api-to-trigger-xcode-cloud-workflows) — Article · Topics: App Distribution & Store Operations · Swift · Xcode
  **NeKI brief:** The App Store Connect API can start Xcode Cloud workflows programmatically. Use short-lived, least-privilege credentials and explicit workflow identifiers, treating API-triggered runs as auditable automation rather than hidden side effects.
- [appstoreconnect-swift-sdk](https://github.com/AvdLee/appstoreconnect-swift-sdk) — Source repository · Topics: App Distribution & Store Operations · Swift · Xcode
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [GitHub’s documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for GitHub’s documentation, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Beautifying your CI’s test results](https://testableapple.com/beautifying-xctest-results) — Article · Topics: Testing
  **NeKI brief:** Examines Beautifying your CI’s test results in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [How big open-source projects handle CI/CD](https://rudrank.blog/open-source-ios-projects) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines How big open-source projects handle CI/CD in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [GitHub merge queues are now on public beta](https://github.blog/changelog/2023-02-08-pull-request-merge-queue-public-beta) — Article · Topics: Developer Tools · Testing
  **NeKI brief:** Examines Pull request merge queue (public beta) | GitHub ChangelogPull request merge queue (public beta)The GitHub Blog in the context of Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [xcpretty](https://github.com/xcpretty/xcpretty) — Source repository · Topics: Developer Tools · Testing
  **NeKI brief:** xcpretty reformats xcodebuild output into readable build, test, and failure summaries and can emit CI-friendly reports. Use it when raw compiler logs obscure the actionable failure, while retaining the original log as diagnostic evidence.
- [Tips for creating good pull requests](https://www.danijelavrzan.com/posts/2023/02/create-pull-request) — Article
  **NeKI brief:** Examines Tips for creating good pull requests in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 8](https://ioscinewsletter.com/issues/8)

- Published: `2023-01-29T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Tools · Swift · Swift Package Manager · SwiftUI · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news · Scheduling tweets using GitHub Actions

**NeKI brief:** Collects this edition’s CI/CD reading on Scheduling tweets using GitHub Actions, Saving money when using GitHub Actions, and xcmonkey. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Swift package resolution and data usage](https://christiantietze.de/posts/2023/01/xcode-requires-data-connection-for-swift-package-resolution) — Article · Topics: Swift · Swift Package Manager · Xcode
  **NeKI brief:** Examines Swift package resolution and data usage in the context of Swift and Swift Package Manager. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [xcmonkey](https://github.com/alteral/xcmonkey) — Source repository · Topics: CI/CD & Automation · Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for xcmonkey, relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [Scheduling tweets using GitHub Actions](https://www.polpiella.dev/scheduling-tweets-with-github-actions-and-swift) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** A Swift command scheduled by GitHub Actions automates social posting on a cron-like trigger. Follow it to see secret handling, time-zone assumptions and idempotency concerns in a small operational workflow.
- [Saving money when using GitHub Actions](https://blog.eidinger.info/save-money-when-using-github-actions-for-ios-cicd) — Article · Topics: Developer Tools · Objective-C & Cocoa
  **NeKI brief:** Examines Saving money when using GitHub Actions in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [using binary targets instead to reduce dependency sizes](https://www.avanderlee.com/swift/binary-targets-swift-package-manager) — Article · Topics: Swift · Swift Package Manager
  **NeKI brief:** Configures binary targets in Swift Package Manager using artifacts or XCFrameworks, including checksum and distribution concerns. Useful for shipping prebuilt proprietary code while understanding portability and cache trade-offs.

## [Issue 7](https://ioscinewsletter.com/issues/7)

- Published: `2023-01-15T00:00:00.000Z`

**Topics:** CI/CD & Automation · Developer Community & Business · Graphics, Media & Games · Swift · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news · Using App Store Connect API keys in Fastlane

**NeKI brief:** Collects this edition’s CI/CD reading on Using App Store Connect API keys in Fastlane, Stress testing iOS apps, and xcmonkey. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Using App Store Connect API keys in Fastlane](https://www.polpiella.dev/fastlane-appstore-connect-api-and-github-actions) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** App Store Connect API keys let Fastlane and GitHub Actions authenticate without an interactive Apple ID session. Use encrypted, scoped credentials and rotation, ensuring CI logs never expose issuer, key ID or private key material.
- [Running audio/video UI tests on CI](https://www.kubilayerdogan.net/xctest-fixing-audio-video-ui-tests-on-your-ci-cd) — Article · Topics: Graphics, Media & Games · Personal Essays · Testing
  **NeKI brief:** Examines Running audio/video UI tests on CI in the context of Graphics, Media & Games and Personal Essays. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Testing Swift command-line tools](https://blog.eidinger.info/test-your-command-line-tool-in-xcode) — Article · Topics: Objective-C & Cocoa · Swift · Testing
  **NeKI brief:** Examines Testing Swift command-line tools in the context of Objective-C & Cocoa and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [xcmonkey](https://github.com/alteral/xcmonkey) — Source repository · Topics: Developer Tools · Testing
  **NeKI brief:** Provides the source and change history for xcmonkey, relevant to Developer Tools and Testing. Inspect its implementation, open issues, and release state before adopting the approach.
- [Stress testing iOS apps](https://testableapple.com/note-36) — Article · Topics: Testing
  **NeKI brief:** Examines Stress testing iOS apps in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 6](https://ioscinewsletter.com/issues/6)

- Published: `2023-01-01T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Objective-C & Cocoa · Swift · Systems Programming · Testing

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Managing multiple Swift versions, Mobile app testing tips, and Code signing and XCFrameworks. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Code signing and XCFrameworks](https://mtldoc.com/swift/2022/12/23/xcframework-code-signing) — Article · Topics: App Distribution & Store Operations · Swift · Systems Programming
  **NeKI brief:** Examines Code signing and XCFrameworks in the context of App Distribution & Store Operations and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Authorising App Store Connect API requests](https://tanaschita.com/20221226-authorizing-app-store-connect-api-requests) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** App Store Connect API authorization combines an API key with a signed JWT. Follow it to understand issuer, audience and expiration claims, while keeping the private key in a protected automation environment.
- [App Store Connect API](https://tanaschita.com/20221128-app-store-connect-api-quide) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** The App Store Connect API automates metadata and release operations through authenticated requests. Follow it to identify which manual portal tasks can become repeatable jobs, while respecting rate limits and role permissions.
- [Managing multiple Swift versions](https://www.polpiella.dev/managing-multiple-swift-versions-locally) — Article · Topics: Swift
  **NeKI brief:** Explains installing and switching among multiple Swift toolchains and development snapshots on one machine. Use it when reproducing compiler-version behavior, testing migration paths, or isolating package failures from the active Xcode toolchain.
- [New version of Bitrise Insights is out!](https://bitrise.io/blog/post/insights-v2-is-here-and-heres-what-to-expect) — Article · Topics: CI/CD & Automation
  **NeKI brief:** Examines New version of Bitrise Insights is out! in the context of CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 5](https://ioscinewsletter.com/issues/5)

- Published: `2022-12-18T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Foundation & Data Formats · macOS & AppKit · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Code signing and provisioning explained, MarkCodable reports, and MarkCodable. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Getting started with Xcode Cloud](https://www.kodeco.com/36548823-getting-started-with-xcode-cloud) — Tutorial · Topics: Personal Essays · Testing · Xcode
  **NeKI brief:** Introduces Xcode Cloud setup and automated build workflow. Useful for connecting repository changes, CI actions, test execution, and distribution steps without hand-maintaining a separate pipeline service.
- [MarkCodable reports](https://trycombine.com/posts/using-markcodable-to-generate-reports) — Article · Topics: Combine & Reactive Programming · Developer Tools · Foundation & Data Formats
  **NeKI brief:** Examines MarkCodable reports in the context of Combine & Reactive Programming and Developer Tools. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Code signing and provisioning explained](https://tanaschita.com/20221212-code-signing-and-provisioning-for-ios) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** Code signing and provisioning connect certificates, profiles, entitlements and bundle identifiers. The guide is useful for diagnosing build and distribution failures by separating identity, capability and installation concerns.
- [MarkCodable](https://github.com/MarkCodable/MarkCodable) — Source repository · Topics: Developer Tools · Foundation & Data Formats
  **NeKI brief:** Provides the source and change history for MarkCodable, relevant to Developer Tools and Foundation & Data Formats. Inspect its implementation, open issues, and release state before adopting the approach.
- [GitHub issue about the availability of macOS 13 GitHub-hosted runners](https://github.com/actions/runner-images/issues/6426) — Source repository · Topics: Developer Tools
  **NeKI brief:** Provides the source and change history for GitHub issue about the availability of macOS 13 GitHub-hosted runners, relevant to Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.

## [Issue 4](https://ioscinewsletter.com/issues/4)

- Published: `2022-12-04T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · Developer Tools · Swift · Swift Package Manager · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on GitHub Action workflow metrics, App Store Connect API guide, and this project. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [this project](https://github.com/AvdLee/appstoreconnect-swift-sdk) — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **NeKI brief:** Examines this project, focusing on the app store connect api is available and documented! straight away, antoine van der lee jumped into action and started…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [App Store Connect API guide](https://tanaschita.com/20221128-app-store-connect-api-quide) — Article · Topics: App Distribution & Store Operations
  **NeKI brief:** The App Store Connect API automates metadata and release operations through authenticated requests. Follow it to identify which manual portal tasks can become repeatable jobs, while respecting rate limits and role permissions.
- [Understanding XCConfig files](https://www.danijelavrzan.com/posts/2022/11/xcode-configuration) — Article · Topics: Xcode
  **NeKI brief:** Explores How to manage build settings using Xcode configuration files, focusing on are you using xcconfig files? whenever i link to an. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Repeato 🤝 Bitrise](https://blog.bitrise.io/post/the-repeato-bitrise-verified-step-codeless-ui-testing-for-mobile-apps) — Article · Topics: Testing
  **NeKI brief:** Examines Repeato 🤝 Bitrise in the context of Testing. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [GitHub Action workflow metrics](https://www.polpiella.dev/collecting-gihub-actions-workflow-metrics-with-swift) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** A Swift command-line tool can collect GitHub Actions metrics through asynchronous API requests. Use pagination, rate-limit handling and stable aggregation, keeping the reporting tool independent of any individual workflow's success.

## [Issue 3](https://ioscinewsletter.com/issues/3)

- Published: `2022-11-20T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · Objective-C & Cocoa · Performance · Swift · Swift Package Manager · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Binary Targets in Swift Package Manager, swift-danger, and how pre-building it as a binary can certainly help improve…. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [swift-danger](https://github.com/danger/swift) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** Provides the source and change history for swift-danger, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [how pre-building it as a binary can certainly help improve performance](https://github.com/danger/swift/issues/476) — Source repository · Topics: Performance · Swift · Swift Package Manager
  **NeKI brief:** Provides the source and change history for how pre-building it as a binary can certainly help improve performance, relevant to Performance and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [SwiftInfo](https://github.com/rockbruno/SwiftInfo/blob/master/Sources/SwiftInfoCore/Providers/IPASizeProvider.swift) — Source repository · Topics: Developer Tools · Swift · Xcode
  **NeKI brief:** Provides the source and change history for SwiftInfo, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [Fixing code signing issues on Xcode 14](https://blog.codemagic.io/code-signing-issues-in-xcode-14-and-how-to-fix-them) — Article · Topics: App Distribution & Store Operations · Xcode
  **NeKI brief:** Examines Fixing code signing issues on Xcode 14 in the context of App Distribution & Store Operations and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Binary Targets in Swift Package Manager](https://www.avanderlee.com/optimization/binary-targets-swift-package-manager) — Article · Topics: Performance · Swift · Swift Package Manager
  **NeKI brief:** Examines Binary Targets in Swift Package Manager in the context of Performance and Swift. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [How Xcode 14 can increase your app size](https://www.emergetools.com/blog/posts/how-xcode14-unintentionally-increases-app-size) — Article · Topics: Xcode
  **NeKI brief:** Examines How Xcode 14 can increase your app size in the context of Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Gaining confidence in your release process](https://www.polpiella.dev/testing-your-release-pipeline-using-fastlane) — Article · Topics: CI/CD & Automation · Testing
  **NeKI brief:** Fastlane is used to test release automation before production distribution. Follow it to exercise signing, metadata and artifact steps in a controlled lane, where pipeline failures become repeatable test cases.
- [Making App Store Connect better](https://lapcatsoftware.com/articles/crappstoreconnect2.html) — Article · Topics: App Distribution & Store Operations · Cross-Platform & Web
  **NeKI brief:** Examines Making App Store Connect better in the context of App Distribution & Store Operations and Cross-Platform & Web. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [a pretty neat browser extension](https://github.com/lapcat/AppStoreConnect) — Source repository · Topics: App Distribution & Store Operations · Developer Tools
  **NeKI brief:** Provides the source and change history for a pretty neat browser extension, relevant to App Distribution & Store Operations and Developer Tools. Inspect its implementation, open issues, and release state before adopting the approach.
- [Assets and application size](https://sowenjub.me/writes/how-i-made-my-app-73-percent-ligther) — Article
  **NeKI brief:** Examines Assets and application size in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.

## [Issue 2](https://ioscinewsletter.com/issues/2)

- Published: `2022-11-06T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Tools · Objective-C & Cocoa · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on Do iOS Conference, Twitter, and How to regenerate Xcode managed provisioning profiles. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [How to regenerate Xcode managed provisioning profiles](https://lapcatsoftware.com/articles/provisioning.html) — Article · Topics: App Distribution & Store Operations · Performance · Xcode
  **NeKI brief:** Walks through how to regenerate Xcode managed provisioning profiles, with practical context for App Distribution & Store Operations and Performance. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [actions/checkout GitHub action updated!](https://blog.eidinger.info/why-and-how-to-adopt-actionscheckoutv3-in-your-github-action-workflow) — Article · Topics: Developer Tools · Objective-C & Cocoa · Testing
  **NeKI brief:** Examines actions/checkout GitHub action updated! in the context of Developer Tools and Objective-C & Cocoa. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [App Store connect dSYMs](https://sarunw.com/posts/app-store-connect-download-dsym) — Article · Topics: App Distribution & Store Operations · Xcode
  **NeKI brief:** Explains the missing dSYM download path in App Store Connect, directing symbolication workflows toward archived build artifacts and automated uploads.

## [Issue 1](https://ioscinewsletter.com/issues/1)

- Published: `2022-10-23T00:00:00.000Z`

**Topics:** App Distribution & Store Operations · CI/CD & Automation · Developer Community & Business · Developer Tools · Testing · Xcode

**Sections:** Stay up to date with the latest iOS CI/CD news

**NeKI brief:** Collects this edition’s CI/CD reading on register on the conference’s site, Update fastlane on your CI! 🚀, and deliver. Use it to trace the linked tooling and delivery practices before applying them to an automation pipeline.

**Selected links:**
- [Update fastlane on your CI! 🚀](https://github.com/fastlane/fastlane/releases/tag/2.210.0) — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for Update fastlane on your CI! 🚀, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [deliver](https://docs.fastlane.tools/actions/deliver) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines deliver in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [pilot](http://docs.fastlane.tools/actions/pilot) — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Examines pilot in the context of App Distribution & Store Operations and CI/CD & Automation. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [iTMSTransporter command line tool](https://github.com/fastlane/fastlane/issues/20371) — Source repository · Topics: App Distribution & Store Operations · CI/CD & Automation · Developer Tools
  **NeKI brief:** Provides the source and change history for iTMSTransporter command line tool, relevant to App Distribution & Store Operations and CI/CD & Automation. Inspect its implementation, open issues, and release state before adopting the approach.
- [Dora metrics](https://www.leanix.net/en/wiki/vsm/dora-metrics) — Article
  **NeKI brief:** Examines Dora metrics in the context of Apple-platform engineering. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Collecting project’s metrics](https://vimeo.com/showcase/9831667/video/751286701) — Video · Topics: Graphics, Media & Games
  **NeKI brief:** Records Collecting project’s metrics as a visual walkthrough relevant to Graphics, Media & Games. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
