# Hardware & Devices

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** Apple hardware, peripherals, device setup, and physical-computing context.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **162**

## Direct-source reading

- [Managing scroll position in SwiftUI](https://tanaschita.com/swiftui-scroll-position) — Tanaschita · article catalogue
  **Published:** `2026-11-16`
  **NeKI brief:** Binds a photo grid to an ID-based ScrollPosition for reading the visible item and jumping to an item or edge. Stable photo IDs also give SwiftUI a way to retain context across grid reflow.
- [How to move a navigation title to the leading edge in SwiftUI | Sarunw](https://sarunw.com/posts/swiftui-toolbar-title-alignment) — Sarunw · article catalogue
  **Published:** `2026-11-12`
  **NeKI brief:** Uses toolbarTitleAlignment to position a real navigation title per screen while preserving its subtitle and VoiceOver heading. Simulator comparisons cover colliding toolbar items, collapsed large titles, and iPhone Duo's vertical bar.
- [Presenting contextual controls with SwiftUI's inspector](https://tanaschita.com/swiftui-inspector) — Tanaschita · article catalogue
  **Published:** `2026-11-09`
  **NeKI brief:** Builds a contextual inspector that adapts between a trailing column and a sheet. The author reports iOS 27.2 issues with reopening after swipe dismissal, column width, and programmatic detent changes.
- [Adapting SwiftUI layouts for iPhone Duo](https://tanaschita.com/iphone-duo-adaptive-swiftui-layouts) — Tanaschita · article catalogue
  **Published:** `2026-11-02`
  **NeKI brief:** Adapts list-detail navigation and table content to changing window space using NavigationSplitView and horizontalSizeClass. Keeps selection intact during presentation changes and distinguishes content-fitting decisions from device checks and decorative safe-area overrides.
- [Driving SwiftUI animations with the hinge angle on iPhone Duo](https://nilcoalescing.com/blog/DrivingSwiftUIAnimationsWithTheHingeAngleOnIPhoneDuo) — Nil Coalescing · article catalogue
  **Published:** `2026-10-27`
  **NeKI brief:** Maps continuous hinge-angle changes into a clamped animation progress value, with explicit closed, fully open, and non-hinge states. Explains why fold-aware layout should use reserved regions or ArrangementView instead of updating on every hinge movement.
- [Size classes inside ArrangementView](https://sarunw.com/posts/arrangementview-inner-size-classes) — Sarunw · article catalogue
  **Published:** `2026-10-26`
  **NeKI brief:** Compares window and pane size classes inside ArrangementView across iOS 27.1 and 27.2. Documents a top-view inconsistency, a nested-container workaround, and matching SwiftUI/UIKit measurements across Duo poses and iPad orientations.
- [How to use layoutMarginsGuide in SwiftUI | Sarunw](https://sarunw.com/posts/swiftui-content-margin-guide) — Sarunw · article catalogue
  **Published:** `2026-10-22`
  **NeKI brief:** Compares system-selected SwiftUI container margins with fixed padding and UIKit layoutMarginsGuide. Explains iOS 27.1 availability, asymmetric Duo margins, local GeometryProxy readings, and the distinction between content margins and safe-area insets.
- [Positioning SwiftUI views around the fold on iPhone Duo](https://nilcoalescing.com/blog/PositioningSwiftUIViewsAroundTheFoldOnIPhoneDuo) — Nil Coalescing · article catalogue
  **Published:** `2026-10-21`
  **NeKI brief:** Reworks an adaptive book grid around reserved division regions instead of letting columns cross the fold. Reading inactive regions keeps an even column count while flat, reducing item movement when fold avoidance becomes active.
- [How to use layoutMarginsGuide in UIKit | Sarunw](https://sarunw.com/posts/uikit-layoutmarginsguide) — Sarunw · article catalogue
  **Published:** `2026-10-16`
  **NeKI brief:** Pins UIKit content to layoutMarginsGuide to follow device-dependent system spacing. Separates safe-area contributions from margins, explains minimum-margin overrides, and shows how preservesSuperviewLayoutMargins aligns nested views with a controller's navigation content.
- [ArrangementView in SwiftUI: split and overlay layouts for iPhone Duo](https://nilcoalescing.com/blog/ArrangementViewInSwiftUISplitAndOverlayLayoutsForIPhoneDuo) — Nil Coalescing · article catalogue
  **Published:** `2026-10-15`
  **NeKI brief:** Walks through ArrangementView split and overlay layouts, axis restrictions, sizing preferences, and fold-aware separation. Documents simulator observations about environment propagation and explicit overlay edges, helping distinguish intended layout behavior from version-specific workarounds.
- [Adapting your app for iPhone Duo | Swift with Majid](https://swiftwithmajid.com/2026/10/14/adapting-your-app-for-iPhone-duo) — Swift with Majid · article catalogue
  **Published:** `2026-10-14T00:00:00+00:00`
  **NeKI brief:** Uses size classes, sidebar-adaptable tabs, NavigationSplitView, and AnyLayout to reuse an app across folded and unfolded displays. Offers an initial adaptation path centered on available space while preserving view identity during layout changes.
- [Set the split size of ArrangementView with splitArrangementLayoutRatio | Sarunw](https://sarunw.com/posts/splitarrangementlayoutratio) — Sarunw · article catalogue
  **Published:** `2026-10-11`
  **NeKI brief:** Demonstrates horizontal and vertical split ratios in ArrangementView, including a shared ratio for both axes. Simulator comparisons show when the fold overrides those preferences and why content still needs enough space within its allocation.
- [Size classes on iPhone Duo | Sarunw](https://sarunw.com/posts/size-classes-on-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-10-10`
  **NeKI brief:** Records iPhone Duo simulator size classes across poses and orientations, then distinguishes window traits from ArrangementView pane traits. Useful for diagnosing why size-class adaptation cannot detect hinge angle or reliably describe a nested pane's whole display.
- [Place a sheet on one side with presentationPlacement on iPhone Duo | Sarunw](https://sarunw.com/posts/presentation-placement-on-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-10-09`
  **NeKI brief:** Compares SwiftUI presentationPlacement and UIKit sheet preferredPlacement across open, partially folded, and closed Duo displays. Shows how fold avoidance overrides centering and how choosing the trailing side can move sheet actions into vertical controls.
- [Toolbar overflow and visibility priority on iPhone Duo | Sarunw](https://sarunw.com/posts/toolbar-overflow-and-visibility-priority-on-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-10-05`
  **NeKI brief:** Compares default toolbar overflow with task-focused compression on iPhone Duo, then covers a shared overflow menu, visibility priorities, and when to disable vertical bars. Useful for ordering controls under constrained space.
- [Adapt custom toolbar views for iPhone Duo | Sarunw](https://sarunw.com/posts/adapt-custom-toolbar-views-for-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-10-04`
  **NeKI brief:** Explains how custom SwiftUI and UIKit toolbar views opt into a vertical bar, adapt to fixed width, and read the vertical edge. Includes legibility checks for Reduce Transparency backgrounds.
- [Presenting SwiftUI sheets on iPhone Duo](https://nilcoalescing.com/blog/PresentingSwiftUISheetsOnIPhoneDuo) — Nil Coalescing · article catalogue
  **Published:** `2026-10-04`
  **NeKI brief:** Shows how SwiftUI sheets and their toolbars adapt across iPhone Duo displays and fold positions. Explores presentationPlacement, toolbar arrangement, and a beta issue where a large detent restored expected trailing-sheet behavior.
- [Adjusting the hinge angle in the iPhone Duo simulator](https://nilcoalescing.com/blog/AdjustingTheHingeAngleInTheIPhoneDuoSimulator) — Nil Coalescing · article catalogue
  **Published:** `2026-09-27`
  **NeKI brief:** Shows how holding Option reveals the hinge-angle slider in the Xcode 27.1 iPhone Duo simulator. The continuous angle control helps inspect layouts between the standard open and folded presets.
- [Configuring SwiftUI toolbars on iPhone Duo](https://nilcoalescing.com/blog/ConfiguringSwiftUIToolbarsOnIPhoneDuo) — Nil Coalescing · article catalogue
  **Published:** `2026-09-24`
  **NeKI brief:** Explains how standard SwiftUI containers adapt navigation, tabs, and toolbar actions into iPhone Duo's vertical bar, then covers item axis behavior and visibility priority. Useful for checking controls that overflow or need a custom representation.
- [ArrangementView - Think Before You Arrange](https://fatbobman.com/en/posts/arrangementview-think-before-you-arrange) — Fatbobman · article catalogue
  **Published:** `2026-09-23T14:00:00.000Z`
  **NeKI brief:** Examines ArrangementView as a choice about relationships between content, not merely a container swap. Its split and overlay examples help decide which presentation changes belong to the system and which app state still needs explicit design.
- [Prepare toolbar items for a vertical bar | Sarunw](https://sarunw.com/posts/prepare-toolbar-items-for-a-vertical-bar) — Sarunw · article catalogue
  **Published:** `2026-09-23`
  **NeKI brief:** Explains how toolbar item metadata determines symbol or text presentation in a vertical bar, and how axis behavior can override the default. Useful when a custom control looks right horizontally but fails in the side bar.
- [iPhone Duo Simulator: Testing and optimizing your SwiftUI app - SwiftLee](https://www.avanderlee.com/swiftui/iphone-duo-simulator) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-09-22T10:14:40+00:00`
  **NeKI brief:** Walks through testing a SwiftUI app in the iPhone Duo simulator, including window resizing, adaptive layout, vertical controls, and hinge behavior. Use it to build a device-specific inspection checklist, then verify individual APIs against the installed SDK.
- [Backporting SwiftUI APIs | Swift with Majid](https://swiftwithmajid.com/2026/09/22/backporting-swiftui-apis) — Swift with Majid · article catalogue
  **Published:** `2026-09-22T00:00:00+00:00`
  **NeKI brief:** Wraps newer iPhone Duo SwiftUI modifiers in a namespaced Backport API so call sites can support older deployment targets. Useful for evaluating availability checks and deciding whether a compatibility shim is worth maintaining.
- [Opt in to vertical bars on iPhone Duo | Sarunw](https://sarunw.com/posts/opt-in-to-vertical-bars-on-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-22`
  **NeKI brief:** Identifies which SwiftUI containers receive an iPhone Duo vertical bar and how their controls are ordered. Useful for auditing an existing navigation structure before customizing individual toolbar items.
- [Early Design Explorations for iPhone Duo Layouts | Swiftjective-C](https://swiftjectivec.com/Early-Design-Explorations-for-iPhone-Duo-Layouts) — Swiftjective-C · article catalogue
  **Published:** `2026-09-21T00:00:00-05:00`
  **NeKI brief:** Shows early Elite Hoops layout sketches for open, closed, and folded iPhone Duo poses. The design exercise explores how existing content can expand into new space without gating core features by device.
- [Sheets and fold avoidance on iPhone Duo | Sarunw](https://sarunw.com/posts/sheets-and-fold-avoidance-on-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-15`
  **NeKI brief:** Explains how sheets and system components adapt around iPhone Duo's division and occlusion regions in different poses, showing where automatic fold avoidance helps and where layouts still need review.
- [Adapting content for iPhone Duo | Sarunw](https://sarunw.com/posts/adapting-content-for-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-14`
  **NeKI brief:** Demonstrates content strategies for iPhone Duo's asymmetric displays: using different inner and outer presentations, separating media from controls across the fold, and keeping important content clear of reserved regions.
- [Adapting controls for iPhone Duo | Sarunw](https://sarunw.com/posts/adapting-controls-for-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-13`
  **NeKI brief:** Explains how navigation bars, toolbars, and tab bars move to a vertical edge on iPhone Duo, including which items belong there and how the system handles overflow.
- [Adapting your app for iPhone Duo | Sarunw](https://sarunw.com/posts/adapting-your-app-for-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-12`
  **NeKI brief:** Introduces the six iPhone Duo poses and shows how size classes, layout margins, and safe-area insets provide the first layer of adaptive behavior before adopting Duo-specific APIs.
- [iPhone Duo design principles | Sarunw](https://sarunw.com/posts/design-for-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-11`
  **NeKI brief:** Summarises Apple's iPhone Duo design guidance across closed, open, folded, tabletop, and tent poses, emphasizing side-mounted controls, fold avoidance, asymmetric content, and effective use of the inner display.
- [Backward compatibility on iPhone Duo | Sarunw](https://sarunw.com/posts/backward-compatibility-on-iphone-duo) — Sarunw · article catalogue
  **Published:** `2026-09-11`
  **NeKI brief:** Compares how existing apps behave on iPhone Duo when built with pre-iOS 27, iOS 27, and iOS 27.1 SDKs, clarifying what the system adapts automatically and when new APIs become available.
- [A guide to Apple's iPhone Duo Tech Talks | Sarunw](https://sarunw.com/posts/iphone-duo-tech-talks) — Sarunw · article catalogue
  **Published:** `2026-09-10`
  **NeKI brief:** Maps Apple's six iPhone Duo Tech Talks to design, compatibility, adaptive layouts, scenes, hinge behavior, and cameras, helping developers choose the sessions relevant to their app's adaptation work.
- [Dev Workspaces: Omar Elsayed - iOS Dev Tools](https://iosdev.tools/blog/dev-workspaces-omar-elsayed) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-03-31T08:15:09+00:00`
  **NeKI brief:** Surveys Omar Elsayed’s development workspace, including daily hardware, software, and working habits. Use it to compare practical setup choices without treating one developer’s configuration as prescriptive.
- [Dev Workspaces: Walid Sassi - iOS Dev Tools](https://iosdev.tools/blog/dev-workspaces-walid-sassi) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-03-12T13:00:00+00:00`
  **NeKI brief:** Surveys Walid Sassi’s development workspace, including daily hardware, software, and working habits. Use it to compare practical setup choices without treating one developer’s configuration as prescriptive.
- [Dev Workspaces: Tjeerd In 't Veen - iOS Dev Tools](https://iosdev.tools/blog/dev-workspaces-tjeerd-in-t-veen) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-03-04T13:00:00+00:00`
  **NeKI brief:** Surveys Tjeerd In 't Veen’s development workspace, including daily hardware, software, and working habits. Use it to compare practical setup choices without treating one developer’s configuration as prescriptive.
- [Dev Workspaces: Vlad Khambir - iOS Dev Tools](https://iosdev.tools/blog/dev-workspaces-vlad-khambir-2) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-02-25T10:00:00+00:00`
  **NeKI brief:** Surveys Vlad Khambir’s development workspace, including daily hardware, software, and working habits. Use it to compare practical setup choices without treating one developer’s configuration as prescriptive.
- [Dev Workspaces: Artem Novichkov - iOS Dev Tools](https://iosdev.tools/blog/dev-workspaces-artem-novichkov) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-02-16T12:35:27+00:00`
  **NeKI brief:** Surveys Artem Novichkov’s development workspace, including daily hardware, software, and working habits. Use it to compare practical setup choices without treating one developer’s configuration as prescriptive.
- [Welcome to "Dev Workspaces"! - Natalia Panferova - iOS Dev Tools](https://iosdev.tools/blog/dev-workspaces-natalia-panferova) — iOS Dev Tools Blog · article catalogue
  **Published:** `2026-02-05T07:06:39+00:00`
  **NeKI brief:** Presents Welcome to "Dev Workspaces"! - Natalia Panferova as an Apple-platform development resource. Use the profile to understand its concrete role, then check the linked project for current capabilities and maintenance status.
- [Surviving tvOS - An Engineering Log of an Atypical Media Player](https://fatbobman.com/en/posts/surviving-tvos) — Fatbobman · article catalogue
  **Published:** `2026-01-14T14:12:00.000Z`
  **NeKI brief:** Documents a media player's tvOS-specific focus behavior, storage limits, SwiftUI workarounds, AVPlayer tuning, and synchronization strategy. It is useful for identifying platform constraints that an enlarged-iPad mental model misses.
- [From YaoYao to Tooboo - watchOS Development Pitfalls and Practical Tips](https://fatbobman.com/en/posts/watchos-development-pitfalls-and-practical-tips) — Fatbobman · article catalogue
  **Published:** `2025-12-10T14:12:00.000Z`
  **NeKI brief:** Collects production lessons from two watch apps on phone-watch synchronization, mutual launching, abnormal restart recovery, leaks, and battery use. It highlights lifecycle and resource constraints that are difficult to expose in simple watchOS samples.
- [Usage: Keep an Eye on the Activity of Your Devices - iOS Dev Tools](https://iosdev.tools/blog/usage) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-02-13T14:20:09+00:00`
  **NeKI brief:** Profiles Usage as keep an Eye on the Activity of Your Devices. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [DisplayBuddy: Control Monitor Brightness Directly From Your Device - iOS Dev Tools](https://iosdev.tools/blog/displaybuddy) — iOS Dev Tools Blog · article catalogue
  **Published:** `2024-04-09T19:23:12+00:00`
  **NeKI brief:** Profiles DisplayBuddy as control Monitor Brightness Directly From Your Device. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Keyboard shortcuts for Export Unmodified Original in Photos for Mac – Ole Begemann](https://oleb.net/2023/photos-keyboard-shortcuts) — Ole Begemann · article catalogue
  **Published:** `2023-03-21T21:42:04Z`
  **NeKI brief:** A shell script can assign a keyboard shortcut to Photos' Export Unmodified Original command, turning a buried menu action into a repeatable workflow. The approach demonstrates targeted macOS automation while keeping the app's own export semantics intact.
- [The Vision Pro Experience: A Dive into Apple's Spatial Computing](https://martiancraft.com/blog/2024/02/the-vision-pro-experience) — MartianCraft · article catalogue
  **NeKI brief:** The Vision Pro experience report focuses on spatial interaction, immersion, and usability constraints rather than treating the headset as a larger display. It is useful product context before committing to a visionOS feature.
- [Apple Nearby Interactions and the U1 Chip - Part 1](https://martiancraft.com/blog/2023/04/nearby-interactions-part-one) — MartianCraft · article catalogue
  **NeKI brief:** Introduces Nearby Interaction with UWB-capable devices and explains how sessions provide relative distance and direction for spatial experiences. The article is a practical starting point for understanding discovery and the hardware constraints behind precision interactions.
- [More keys, more problems](https://martiancraft.com/blog/2018/04/more-keys-more-problems) — MartianCraft · article catalogue
  **NeKI brief:** The article examines how API key proliferation increases configuration, rotation, and security failure modes. It is useful when auditing mobile integrations for centralized secrets handling and least-privilege service boundaries.
- [MartianCraft Smart Mirror Project—Part 2: Software](https://martiancraft.com/blog/2017/02/smart-mirror-software) — MartianCraft · article catalogue
  **NeKI brief:** Plan a smart-mirror interface from information priorities through UI shapes, assets, APIs, and live data. Separating paper design from integration decisions prevents the physical display concept from obscuring the software's data and update architecture.
- [MartianCraft Smart Mirror Project—Part 1: Hardware](https://martiancraft.com/blog/2017/01/smart-mirror-hardware) — MartianCraft · article catalogue
  **NeKI brief:** An iPad-powered smart mirror keeps the display removable for maintenance while delivering locale-aware time, RSS, weather, and calendar modules. Define the physical enclosure, one-way mirror, power, and device-access constraints alongside the iOS UI.

## Newsletter and related leads

- [DualMac](https://dualmac.app/) — iOS Dev Tools · iOS Dev Tools: Appbooks, SwiftUI HIG Skill, iOS App Icon Generator, Git Pushups — Article · Topics: Developer Tools · Hardware & Devices
  **Published:** `2026-12-17T17:30:42.077Z`
  **NeKI brief:** Documents an iPhone and iPad client for macOS Screen Sharing over the user's network. It offers keyboard and trackpad input, including a split screen for controlling a Mac from an iPhone in portrait.
- [Quite Handy](https://quitehandy.app/) — iOS Dev Tools · iOS Dev Tools: Appbooks, SwiftUI HIG Skill, iOS App Icon Generator, Git Pushups — Article · Topics: App Intents & System Surfaces · Combine & Reactive Programming · Developer Tools
  **Published:** `2026-12-17T17:30:42.077Z`
  **NeKI brief:** Combines local screen markup with color sampling, contrast checks, OCR and captures on macOS. Its public guide explains keyboard triggers for drawing and spotlighting interface details during a review.
- [28 Claude Code Sessions on One Mac: What Stalled](https://blakecrosley.com/blog/parallel-coding-agents-one-mac-what-stalled) — Those Who Swift · Issue 296 — Article · Topics: Objective-C & Cocoa · Personal Essays
  **Published:** `2026-12-09T21:30:45.736Z`
  **NeKI brief:** Measures foreground and background workloads while 28 coding sessions share one Mac. The benchmark shows why background-priority health checks can stall under load while a foreground task still runs.
- [Safe area and content margins in SwiftUI](https://l.fatbobman.com/w0165-03) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Follows safe-area insets from the window through navigation bars, keyboard regions and view modifiers into a scroll view. Compares safeAreaPadding, safeAreaInset and contentMargins by their effects on content, backgrounds and scroll indicators.
- [PopoverRoute: Bringing Value-Based Routing to SwiftUI Popovers](https://l.fatbobman.com/w0165-07) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Provides a package that registers and presents value-based routes through SwiftUI’s native popover APIs. The source includes examples, tests, and the supported platform versions.
- [Keyclash](https://keyclash.app/) — iOS Dev Tools · iOS Dev Tools: PreviewMD, Drew's Xcode MCP Server, ShotLingo, Echobell — Article · Topics: Developer Tools · Hardware & Devices · Maps & Location
  **Published:** `2026-12-03T18:01:59.448Z`
  **NeKI brief:** Maps keyboard shortcuts used by installed Mac apps and highlights assignments shared by more than one app. The examples expose conflicts between terminal, window-manager and productivity shortcuts.
- [Some Thoughts Following a Crazy Custom Keyboards Weekend](https://danielsaidi.com/blog/2026/11/24/some-thoughts-following-the-last-crazy-weekend-of-custom-keyboards) — Those Who Swift · Issue 295 — Article · Topics: Hardware & Devices · Product Design
  **Published:** `2026-12-02T21:30:41.804Z`
  **NeKI brief:** Discusses custom iOS keyboards and the user experience of starting dictation directly in the keyboard. The maintainer reflects on platform constraints and implications for KeyboardKit.
- [KeepMacAwake](https://keepmacawake.com/) — iOS Dev Tools · iOS Dev Tools: App Store Preview Video Checker, PriceCopilot, AppScreen, Codex Desk — Article · Topics: AI Development · macOS & AppKit · Testing
  **Published:** `2026-11-26T17:30:35.647Z`
  **NeKI brief:** Controls a timed MacBook wake session for tasks such as builds and exports. The public FAQ explains the supported conditions and distinguishes keeping the computer awake from remote control of the coding agent.
- [Bring Touch to your Mac app](https://developer.apple.com/videos/play/tech-talks/111468) — iOS Dev Weekly · Issue 775 — Apple developer video · Topics: Graphics, Media & Games
  **Published:** `6th November 2026`
  **NeKI brief:** Demonstrates control tracking events and touch-specific gesture recognizers for native Mac apps. Covers touch hit targets, multi-touch interaction and scrolling, gesture exclusivity, and the touch-native app declaration.
- [Glasshand](https://glasshand.com/) — iOS Dev Tools · iOS Dev Tools: Push Notification Tester, Rejection Decoder, simulator-use — Article · Topics: AI Development · Developer Tools · Hardware & Devices
  **Published:** `2026-11-05T19:19:04.493Z`
  **NeKI brief:** Describes remotely accessing rented Apple devices from coding agents. The public page distinguishes physical iPhone interaction from hosted Mac workflows.
- [I Returned My Duo](https://go.peterfriese.dev/fun-i-returned-my-duo?s=web&t=ext) — Not only Swift · Issue 109 — Article · Topics: Hardware & Devices · Personal Essays
  **Published:** `2026-11-04`
  **NeKI brief:** Reports a personal comparison of iPhone Duo and iPhone 18 Pro Max after six days of use, with the device trade-offs that led the author to return the Duo.
- [Positioning SwiftUI Views Around the Fold on iPhone Duo](https://l.fatbobman.com/w0160-4) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Reworks an adaptive book grid around reserved division regions instead of letting columns cross the fold. Reading inactive regions keeps an even column count while flat, reducing item movement when fold avoidance becomes active.
- [Driving SwiftUI animations with the hinge angle on iPhone Duo](https://nilcoalescing.com/blog/DrivingSwiftUIAnimationsWithTheHingeAngleOnIPhoneDuo?ref=createwithswift.com) — Create with Swift · Issue 125 — Article · Topics: Graphics, Media & Games · Hardware & Devices · SwiftUI
  **Published:** `2026-10-31T17:00:00.000Z`
  **NeKI brief:** Maps continuous hinge-angle changes into a clamped animation progress value, with explicit closed, fully open, and non-hinge states. Explains why fold-aware layout should use reserved regions or ArrangementView instead of updating on every hinge movement.
- [Design the interface for functionality not familiarity](https://lapcatsoftware.com/articles/2026/10/10.html) — iOS Dev Weekly · Issue 774 — Article · Topics: Hardware & Devices · macOS & AppKit · Product Design
  **Published:** `30th October 2026`
  **NeKI brief:** Challenges touch-screen Mac design based primarily on users’ existing habits. Compares physical controls, indirect pointing, device constraints, and learned interface power, arguing that functional suitability should outweigh familiarity when choosing interaction methods.
- [How to use layoutMarginsGuide in SwiftUI](https://sarunw.com/posts/swiftui-content-margin-guide?ref=ioscodereview.com) — iOS Code Review · Issue 93 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-10-28T16:42:00.000Z`
  **NeKI brief:** Compares system-selected SwiftUI container margins with fixed padding and UIKit layoutMarginsGuide. Explains iOS 27.1 availability, asymmetric Duo margins, local GeometryProxy readings, and the distinction between content margins and safe-area insets.
- [Driving SwiftUI animations with the hinge angle on iPhone Duo](https://nilcoalescing.com/blog/DrivingSwiftUIAnimationsWithTheHingeAngleOnIPhoneDuo?ref=ioscodereview.com) — iOS Code Review · Issue 93 — Article · Topics: Graphics, Media & Games · Hardware & Devices · SwiftUI
  **Published:** `2026-10-28T16:42:00.000Z`
  **NeKI brief:** Maps continuous hinge-angle changes into a clamped animation progress value, with explicit closed, fully open, and non-hinge states. Explains why fold-aware layout should use reserved regions or ArrangementView instead of updating on every hinge movement.
- [iPad mini](https://mjtsai.com/blog/2026/10/26/ipad-mini-8th-generation?ref=ioscodereview.com) — iOS Code Review · Issue 93 — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **Published:** `2026-10-28T16:42:00.000Z`
  **NeKI brief:** Collects reactions to the updated iPad mini’s display, portability and pricing alongside absent premium features. Highlights storage-dependent chip configurations and external-display support, offering context for evaluating the small-tablet segment and its overlap with Duo hardware.
- [Driving SwiftUI animations with the hinge angle on iPhone Duo](https://go.peterfriese.dev/swiftui-driving-swiftui-animations-with-the-hinge-angle-on-iphone-duo?s=web&t=ext) — Not only Swift · Issue 108 — Article · Topics: Graphics, Media & Games · Hardware & Devices · SwiftUI
  **Published:** `2026-10-28`
  **NeKI brief:** Maps continuous hinge-angle changes into a clamped animation progress value, with explicit closed, fully open, and non-hinge states. Explains why fold-aware layout should use reserved regions or ArrangementView instead of updating on every hinge movement.
- [Happy 25th Anniversary, iPod](https://go.peterfriese.dev/history-happy-25th-anniversary-ipod?s=web&t=ext) — Not only Swift · Issue 108 — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **Published:** `2026-10-28`
  **NeKI brief:** Traces the iPod’s design and product evolution from FireWire synchronization and the mechanical wheel to flash storage and iPod touch. Useful historical context for Apple’s hardware interfaces and the eventual absorption of dedicated-player functions into other devices.
- [Positioning SwiftUI views around the fold on iPhone Duo](https://go.peterfriese.dev/swiftui-positioning-swiftui-views-around-the-fold-on-iphone-duo?s=web&t=ext) — Not only Swift · Issue 107 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-10-22`
  **NeKI brief:** Reworks an adaptive book grid around reserved division regions instead of letting columns cross the fold. Reading inactive regions keeps an even column count while flat, reducing item movement when fold avoidance becomes active.
- [Xcode 27.1 Is Final, and the Duo Ships Friday (Xcode 27.1, stable)](https://swiftwithmajid.com/2026/10/14/adapting-your-app-for-iPhone-duo?ref=ioscodereview.com) — iOS Code Review · Issue 92 — Article · Topics: Hardware & Devices · Navigation & Deep Linking · SwiftUI
  **Published:** `2026-10-20T17:12:00.000Z`
  **NeKI brief:** Uses size classes, sidebar-adaptable tabs, NavigationSplitView, and AnyLayout to reuse an app across folded and unfolded displays. Offers an initial adaptation path centered on available space while preserving view identity during layout changes.
- [How We Got Duo Support in NetNewsWire](https://netnewswire.blog/2026/10/16/how-we-got-duo-support.html?ref=ioscodereview.com) — iOS Code Review · Issue 92 — Article · Topics: Hardware & Devices · UIKit
  **Published:** `2026-10-20T17:12:00.000Z`
  **NeKI brief:** Attributes NetNewsWire's iPhone Duo support to rebuilding with Xcode 27.1 while already using standard UIKit containers and size classes. Useful evidence for the maintenance benefits of native adaptive controls, with untested edge cases acknowledged.
- [HomeView and Apple TV 4K 2026](https://l.fatbobman.com/w0158-04) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Collects HomeView launch reporting and follow-up discussion about paired-device recognition, limited third-party CarPlay apps, and shared-screen use. Useful for separating the product's developer-access constraints from competing interpretations of its household role.
- [2026 Apple TV 4K](https://mjtsai.com/blog/2026/10/13/apple-tv-4k-2026) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: Apple Platform Ecosystem · Hardware & Devices
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Pairs Apple TV 4K hardware changes with developer and user criticism of playback reliability, state restoration, promotion-heavy navigation, and pricing. Follow-up reports add Siri Remote compatibility limits and questions about the product's intended audience.
- [ArrangementView in SwiftUI: split and overlay layouts for iPhone Duo](https://nilcoalescing.com/blog/ArrangementViewInSwiftUISplitAndOverlayLayoutsForIPhoneDuo?ref=createwithswift.com) — Create with Swift · Issue 124 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-10-17T16:00:00.000Z`
  **NeKI brief:** Walks through ArrangementView split and overlay layouts, axis restrictions, sizing preferences, and fold-aware separation. Documents simulator observations about environment propagation and explicit overlay edges, helping distinguish intended layout behavior from version-specific workarounds.
- [iPhone Duo: Size Classes Won't Tell You About the Fold (iOS 27.1)](https://sarunw.com/posts/size-classes-on-iphone-duo?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: Hardware & Devices · SwiftUI · UIKit
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Records iPhone Duo simulator size classes across poses and orientations, then distinguishes window traits from ArrangementView pane traits. Useful for diagnosing why size-class adaptation cannot detect hinge angle or reliably describe a nested pane's whole display.
- [Set the split size of ArrangementView with splitArrangementLayoutRatio](https://sarunw.com/posts/splitarrangementlayoutratio?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Demonstrates horizontal and vertical split ratios in ArrangementView, including a shared ratio for both axes. Simulator comparisons show when the fold overrides those preferences and why content still needs enough space within its allocation.
- [Presenting SwiftUI sheets on iPhone Duo](https://nilcoalescing.com/blog/PresentingSwiftUISheetsOnIPhoneDuo?ref=createwithswift.com) — Create with Swift · Issue 123 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-10-09T16:00:00.000Z`
  **NeKI brief:** Shows how SwiftUI sheets and their toolbars adapt across iPhone Duo displays and fold positions. Explores presentationPlacement, toolbar arrangement, and a beta issue where a large detent restored expected trailing-sheet behavior.
- [Hoardware](https://apps.apple.com/us/app/hoardware-device-collection/id6806893785) — iOS Dev Tools · iOS Dev Tools: AppGuidelines, AI Icon Creator, Bezel — Article · Topics: Developer Tools · Hardware & Devices
  **Published:** `2026-10-08T19:10:59.212Z`
  **NeKI brief:** Catalogues Apple hardware with AppleDB model and firmware information, software-version coverage, custom fields, and iCloud synchronization. Useful for organizing a device collection and exporting its inventory as text, JSON, PDF, or images.
- [Presenting SwiftUI sheets on iPhone Duo](https://nilcoalescing.com/blog/PresentingSwiftUISheetsOnIPhoneDuo?ref=ioscodereview.com) — iOS Code Review · Issue 90 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-10-06T19:11:26.000Z`
  **NeKI brief:** Shows how SwiftUI sheets and their toolbars adapt across iPhone Duo displays and fold positions. Explores presentationPlacement, toolbar arrangement, and a beta issue where a large detent restored expected trailing-sheet behavior.
- [Backporting SwiftUI APIs](https://swiftwithmajid.com/2026/09/22/backporting-swiftui-apis?ref=createwithswift.com) — Create with Swift · Issue 122 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-10-03T10:58:55.000Z`
  **NeKI brief:** Wraps newer iPhone Duo SwiftUI modifiers in a namespaced Backport API so call sites can support older deployment targets. Useful for evaluating availability checks and deciding whether a compatibility shim is worth maintaining.
- [iPhone Duo for iOS Developers: What Actually Changes in Your Swift Code](https://go.peterfriese.dev/swift-iphone-duo-what-changes-in-swift-code?s=web&t=ext) — Not only Swift · Issue 105 — Article · Topics: Hardware & Devices · SwiftUI · UIKit
  **Published:** `2026-10-02`
  **NeKI brief:** Surveys iPhone Duo changes to scenes, window sizing, asymmetric safe areas, and hinge-aware layouts with Swift examples. Use it as a checklist, then verify API behavior against the current SDK and device.
- [SuperCmd](https://supercmd.sh/en) — iOS Dev Tools · iOS Dev Tools: DuoShot, App Availability, Asoly — Article · Topics: AI Development · Hardware & Devices · Swift
  **Published:** `2026-10-01T17:02:01.317Z`
  **NeKI brief:** SuperCmd combines a native Swift launcher with clipboard history, window management, snippets, and agents. Useful for comparing a keyboard-driven Mac workflow against plugin-heavy launcher setups.
- [iPhone Duo Simulator: Testing and optimizing your SwiftUI app](https://www.avanderlee.com/swiftui/iphone-duo-simulator?ref=createwithswift.com) — Create with Swift · Issue 121 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-09-25T16:09:07.000Z`
  **NeKI brief:** Walks through testing a SwiftUI app in the iPhone Duo simulator, including window resizing, adaptive layout, vertical controls, and hinge behavior. Use it to build a device-specific inspection checklist, then verify individual APIs against the installed SDK.
- [ArrangementView: Think Before You Arrange](https://fatbobman.com/en/posts/arrangementview-think-before-you-arrange?ref=createwithswift.com) — Create with Swift · Issue 121 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-09-25T16:09:07.000Z`
  **NeKI brief:** Examines ArrangementView as a choice about relationships between content, not merely a container swap. Its split and overlay examples help decide which presentation changes belong to the system and which app state still needs explicit design.
- [Configuring SwiftUI toolbars on iPhone Duo](https://nilcoalescing.com/blog/ConfiguringSwiftUIToolbarsOnIPhoneDuo?ref=createwithswift.com) — Create with Swift · Issue 121 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-09-25T16:09:07.000Z`
  **NeKI brief:** Explains how standard SwiftUI containers adapt navigation, tabs, and toolbar actions into iPhone Duo's vertical bar, then covers item axis behavior and visibility priority. Useful for checking controls that overflow or need a custom representation.
- [Configuring SwiftUI toolbars on iPhone Duo](https://nilcoalescing.com/blog/ConfiguringSwiftUIToolbarsOnIPhoneDuo?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Explains how standard SwiftUI containers adapt navigation, tabs, and toolbar actions into iPhone Duo's vertical bar, then covers item axis behavior and visibility priority. Useful for checking controls that overflow or need a custom representation.
- [Sheets and fold avoidance on iPhone Duo](https://sarunw.com/posts/sheets-and-fold-avoidance-on-iphone-duo?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Explains how sheets and system components adapt around iPhone Duo's division and occlusion regions in different poses, showing where automatic fold avoidance helps and where layouts still need review.
- [ArrangementView: Think Before You Arrange](https://fatbobman.com/en/posts/arrangementview-think-before-you-arrange?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Examines ArrangementView as a choice about relationships between content, not merely a container swap. Its split and overlay examples help decide which presentation changes belong to the system and which app state still needs explicit design.
- [SwiftUI: Backport the Duo APIs Without Raising Your Deployment Target (Swift 6.4, iOS 26+)](https://swiftwithmajid.com/2026/09/22/backporting-swiftui-apis?ref=ioscodereview.com) — iOS Code Review · Issue 88 — Article · Topics: Hardware & Devices · SwiftUI
  **Published:** `2026-09-24T17:39:07.000Z`
  **NeKI brief:** Wraps newer iPhone Duo SwiftUI modifiers in a namespaced Backport API so call sites can support older deployment targets. Useful for evaluating availability checks and deciding whether a compatibility shim is worth maintaining.
- [OpenClip](https://www.getopenclip.app/) — iOS Dev Tools · iOS Dev Tools: fullcoverage, XCRunway, Spek — Article · Topics: AI Development · Hardware & Devices
  **Published:** `2026-09-18T06:41:54.696Z`
  **NeKI brief:** Provides an open-source macOS floating action bar for selected text, combining built-in transformations, calculations, translation, scripts, keyboard shortcuts, and more than one hundred extensions without switching apps.
- [Notchling](https://notchling.zopcloud.zop.dev/) — iOS Dev Tools · iOS Dev Tools: fullcoverage, XCRunway, Spek — Article
  **Published:** `2026-09-18T06:41:54.696Z`
  **NeKI brief:** Presents a small macOS notch companion that doubles as a drag-and-drop file shelf and weather glance, illustrating a lightweight use of permanently visible display cutout space.
- [PostBox](https://postbox.sh/) — iOS Dev Tools · iOS Dev Tools: fullcoverage, XCRunway, Spek — Article
  **Published:** `2026-09-18T06:41:54.696Z`
  **NeKI brief:** Turns the MacBook notch into a drag-and-drop publishing surface that adapts one caption and export for multiple social platforms. Useful for evaluating local creator-workflow automation and cross-network posting claims.
- [Fide Island](https://fideisland.it.com/) — iOS Dev Tools · iOS Dev Tools: FWC SwiftUI Skills, Unvibe, ShotSmith — Article
  **Published:** `2026-09-10T16:30:53.656Z`
  **NeKI brief:** Turns the MacBook notch into a local-first control surface for media, notes, translation, calendar, files, clipboard history, and quick tools, illustrating one approach to reclaiming persistent display-cutout space.
- [Shortap](https://shortap.app/) — iOS Dev Tools · iOS Dev Tools: FWC SwiftUI Skills, Unvibe, ShotSmith — Article
  **Published:** `2026-09-10T16:30:53.656Z`
  **NeKI brief:** Adds configurable physical tap gestures to supported MacBooks, mapping left- or right-side single, double, and triple taps to built-in actions or Apple Shortcuts.
- [Capsomnia](https://capsomnia.com/) — iOS Dev Tools · iOS Dev Tools: JoltPhysics, asc-cli, Xtend — Article · Topics: AI Development · Personal Essays
  **Published:** `2026-08-27T20:30:45.555Z`
  **NeKI brief:** Presents a macOS utility that prevents sleep when the laptop lid is closed. Consider power, thermal, and security implications before using it to keep development processes running.
- [Sapphire](https://sapphire-app.tech/) — iOS Dev Tools · iOS Dev Tools: Appllama, KSCrash, Reely — Article
  **Published:** `2026-08-20T16:31:57.620Z`
  **NeKI brief:** Repurposes the MacBook notch for current activity and productivity surfaces, including an automation-oriented agent feature. Use it as a native macOS interaction-design reference; evaluate its automation permissions independently.
- [SwiftUI should become Open-Source](https://macguru.dev/swiftui-should-become-open-source) — Those Who Swift · Issue 280 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `2026-08-19T20:31:22.272Z`
  **NeKI brief:** Makes a case for opening SwiftUI's implementation and discusses how transparency could affect the ecosystem. Treat it as opinion and community perspective, useful for framing trade-offs rather than as evidence about Apple's roadmap or framework internals.
- [Keyty](https://github.com/keytyapp/keyty) — iOS Dev Tools · iOS Dev Tools: ConsentBus, FoundationModelsKit, Agent Island — Source repository · Topics: Developer Tools · Hardware & Devices
  **Published:** `2026-08-06T16:00:49.980Z`
  **NeKI brief:** Open-source macOS overlay for visualizing keyboard shortcuts, typed input, clicks and pointer activity during demos, with configurable presentation styles and local-only input processing.
- [Atoll](https://github.com/Ebullioscopic/Atoll) — iOS Dev Tools · iOS Dev Tools: Apple App Store Scraper, SideScreen, SiteKit — Source repository · Topics: Developer Tools
  **Published:** `2026-07-02T19:03:32.109Z`
  **NeKI brief:** Atoll recreates a Dynamic-Island-style surface for macOS, exposing transient status and interaction affordances around the display cutout area. Useful for experimenting with unobtrusive desktop status UI and window positioning.
- [PawPause](https://miladsafarzadeh1.github.io/PawPause-mac) — iOS Dev Tools · iOS Dev Tools: Footprint, ZMarkupParser, Lettera — Article · Topics: Developer Tools · Hardware & Devices · macOS & AppKit
  **Published:** `2026-06-18T16:02:35.381Z`
  **NeKI brief:** PawPause is a macOS utility for encouraging breaks or managing screen habits. Follow it for a concrete reminder and productivity workflow, rather than as framework implementation guidance.
- [BarDict](https://github.com/TokinoyuushaLink/BarDict) — iOS Dev Tools · iOS Dev Tools: Simtime, Sparkle 2, SwiftINI — Source repository · Topics: Developer Tools · Hardware & Devices · Objective-C & Cocoa
  **Published:** `2026-06-04T17:01:58.905Z`
  **NeKI brief:** BarDict is a macOS menu-bar dictionary application supporting MDX and MDD resources. Useful for evaluating offline dictionary lookup and packaged language assets in a compact AppKit-style utility.
- [MacPane](https://github.com/Gigaxel/macpane) — iOS Dev Tools · iOS Dev Tools: MacPane, Livable, Sherlock — Source repository · Topics: Accessibility · Developer Tools · Hardware & Devices
  **Published:** `2026-05-21T16:30:30.985Z`
  **NeKI brief:** MacPane embeds or hosts web content in native macOS panes. Follow its source and README for concrete window, web-view, and application-shell integration patterns.
- [Linker](https://linker.appmac.fr/) — iOS Dev Tools · iOS Dev Tools: SwiftSafeUI, Northstar, Ezscreenshots — Article · Topics: Hardware & Devices · Systems Programming
  **Published:** `2026-05-14T16:15:24.123Z`
  **NeKI brief:** Linker is a macOS utility for working with links or navigation. Follow its page for concrete URL-handling and menu-bar behavior, while checking supported workflows and current platform compatibility.
- [Native AI chat app — ultra-fast, privacy-first, 100+ pro features](https://l.fatbobman.com/sb-boltai) — Fatbobman’s Swift Weekly · Issue 127 — Article · Topics: AI Development · Cross-Platform & Web · Security & Privacy
  **Published:** `2026-03-16T12:04:00.245Z`
  **NeKI brief:** Presents BoltAI, a native Mac application for using ChatGPT, Claude, Gemini, and local models. Follow it when evaluating desktop AI tooling, model-provider support, and the boundary between local and hosted inference.
- [What’s in a Button?](https://belkadan.com/blog/2025/11/Whats-in-a-Button) — Those Who Swift · Issue 243 — Article · Topics: Accessibility · Hardware & Devices
  **Published:** `2025-12-10`
  **NeKI brief:** Explores implementation details behind a button. Useful for connecting Swift language and UI behavior at a low level when debugging seemingly simple control interactions.
- [Beyond Mouse & Keyboard: Blender on iPad](https://code.blender.org/2025/07/beyond-mouse-keyboard) — Those Who Swift · Issue 225 — Tutorial · Topics: Hardware & Devices
  **Published:** `2025-08-07`
  **NeKI brief:** Blender is working on a version for iPadOS with the goal of bringing its full power to a wider audience making 3D technology accessible for everyone. This shift is crucial especially for the visionOS platform where the best experiences are made of amazing 3D…
- [PlayCover](https://github.com/PlayCover/PlayCover) — iOS Dev Tools · iOS Dev Tools: FluidAudio, PlayCover, FlashSpace — Source repository · Topics: Developer Tools · Graphics, Media & Games · Hardware & Devices
  **Published:** `2025-07-10T20:12:55.159Z`
  **NeKI brief:** PlayCover runs iOS applications on macOS through a compatibility layer. Follow its source for concrete packaging, runtime, and input-mapping techniques, while treating compatibility and legal boundaries as project-specific constraints.
- [Building a Dev Tool](https://dasdom.dev/building-a-dev-tool) — Those Who Swift · Issue 216 — Article · Topics: Hardware & Devices
  **Published:** `2025-05-28`
  **NeKI brief:** Builds a development tool and discusses its implementation path. Useful as a focused example for evaluating tooling UX, local workflows, and the boundary between an app feature and a developer utility.
- [Macopy](https://macopy.kk-web.link/) — iOS Dev Tools · iOS Dev Tools: GrowASO, XcodeBuild MCP, Compot — Article · Topics: Hardware & Devices
  **Published:** `2025-05-01T14:50:23.226Z`
  **NeKI brief:** Macopy is a macOS utility for copying or managing clipboard content. Follow its page for concrete capture and paste behavior, while checking persistence, permissions, and privacy before adoption.
- [AppBeBack](https://apps.apple.com/us/app/appbeback-cmd-z-for-apps/id1317253465) — iOS Dev Tools · iOS Dev Tools: AppsMan, ErrorKit, DataScout — Article · Topics: Hardware & Devices
  **Published:** `2025-04-24T13:08:49.536Z`
  **NeKI brief:** AppBeBack remembers recently quit Mac applications and restores one app or a batch with a keyboard shortcut, reversing the close order. It is a concrete example of stateful menu-bar productivity behavior.
- [Creating tiny utility apps with SwiftUI Previews](https://danielsaidi.com/blog/2025/01/04/creating-tiny-utility-apps-with-swiftui-previews-copy) — Those Who Swift · Issue 196 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `2025-01-09`
  **NeKI brief:** Examines Creating tiny utility apps with SwiftUI Previews, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [https://keyboardkit.com/pro](https://keyboardkit.com/pro?ref=ioscodereview.com) — iOS Code Review · Issue 73 — Article · Topics: Code Quality · Hardware & Devices
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Examines Get started for free 🚀 in the context of App Distribution & Store Operations and Developer Career & Practice. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift Over Coffee](https://podcasts.apple.com/gb/podcast/swift-over-coffee/id1435076502?i=1000676386646&ref=ioscodereview.com) — iOS Code Review · Issue 73 — Podcast · Topics: Developer Community & Business · Hardware & Devices · Swift
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Examines Swift Over Coffee in the context of Developer Community & Business and Hardware & Devices. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Swift Package Index source code](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server) — iOS Dev Weekly · Issue 687 — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **Published:** `15th November 2024`
  **NeKI brief:** Examines open-source, focusing on georgios recommends the point-free swift-snapshot-testing which we also use to test the rendered html output from the…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Quickly move between changes in a file](https://www.neilmacy.co.uk/blog/keyboard-shortcut-next-change) — iOS Dev Weekly · Issue 675 — Article · Topics: Hardware & Devices
  **Published:** `23rd August 2024`
  **NeKI brief:** Examines A keyboard shortcut to quickly find the next change in Xcode. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Build Multilingual Ready Apps](https://yaacoub.github.io/articles/swift-tip/build-multilingual-ready-apps-wwdc24) — SwiftUI Weekly · SwiftUI Weekly - Issue #196 — Article · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **Published:** `2024-08-12T10:38:40.828Z`
  **NeKI brief:** Covers WWDC24 localization practices for multilingual Swift apps, including string handling and layout implications. Useful for finding hard-coded assumptions before expanding locale support.
- [but I did](https://www.youtube.com/watch?v=7UXsD7nSfDY) — iOS Dev Weekly · Issue 670 — Video · Topics: Graphics, Media & Games · Hardware & Devices · Product Design
  **Published:** `19th July 2024`
  **NeKI brief:** I didn’t think I’d watch a 20-minute video on building a keyboard, today, but I did! ⌨️
- [Rectangle](https://rectangleapp.com/) — iOS Dev Tools · iOS Dev tools: SwiftyLaunch, Rectangle, Screen Sizes — Article · Topics: Developer Career & Practice · Hardware & Devices
  **Published:** `2024-04-04T15:28:44.338Z`
  **NeKI brief:** Rectangle is a macOS window-management utility for keyboard-driven snapping and resizing. Follow its source for concrete accessibility and window-placement integration, while checking current permissions and Spaces behavior.
- [Xcode Bookmarks](https://xcode.tips/line-bookmark) — iOS Dev Weekly · Issue 645 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `26th January 2024`
  **NeKI brief:** Presents xcode bookmarks for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Turbo Pascal](https://winworldpc.com/screenshot/c38a28c3-84c3-ba28-1011-c3a4e284a2ef/c10ab705-6138-11ea-8c4a-fa163e9022f0) — iOS Dev Weekly · Issue 645 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `26th January 2024`
  **NeKI brief:** Presents turbo pascal for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Quick Search with SwiftUI Searchable](https://danielsaidi.com/blog/2023/12/20/quick-search-with-swiftui-searchable) — SwiftUI Weekly · SwiftUI Weekly - Issue #171 — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **Published:** `2023-12-25T11:04:56.488Z`
  **NeKI brief:** Shows a compact searchable SwiftUI flow with query state and filtering. Follow it when adding search to a list and deciding where debouncing, predicate construction, or empty-query behavior belongs.
- [Self-editing | Technical Writing | Google for DevelopersGoogle for Developers](https://developers.google.com/tech-writing/two/editing?ref=ioscodereview.com) — iOS Code Review · Issue 60 — Article · Topics: Hardware & Devices
  **Published:** `2023-11-23T12:38:53.000Z`
  **NeKI brief:** Examines Self-editing | Technical Writing | Google for DevelopersGoogle for Developers in the context of Hardware & Devices. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [Keyboard Cowboy](https://zenangst.github.io/app/keyboardcowboy) — iOS Dev Tools · 🔨 Introducing ClyAppIcon, Keyboard Cowboy, ASO — Article · Topics: Developer Tools · Hardware & Devices
  **Published:** `2023-10-05T14:01:05.650Z`
  **NeKI brief:** Keyboard Cowboy provides keyboard-driven launcher and automation workflows for macOS. Follow its source or documentation for concrete shortcut, script, and application-control behavior, while reviewing permissions.
- [Discovering All SwiftUI TextField Keyboard Types](https://holyswift.app/discovering-all-swiftui-textfield-keyboard-types) — SwiftUI Weekly · SwiftUI Weekly - Issue #160 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `2023-09-18T12:26:01.319Z`
  **NeKI brief:** Explains You are using SwiftUI in your new app and you need to choose the right keyboard for your TextField. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [IQKeyboardManager](https://github.com/hackiftekhar/IQKeyboardManager) — iOS Dev Tools · 🔨 Introducing Charts, IQKeyboardManager, SDWebImage — Source repository · Topics: Developer Tools · Hardware & Devices
  **Published:** `2023-08-17T12:00:28.327Z`
  **NeKI brief:** IQKeyboardManager adjusts keyboard behavior and input-field visibility in iOS interfaces. Follow its source for concrete keyboard avoidance and scrolling techniques, while checking interaction with modern UIKit and SwiftUI layouts.
- [an amazing article on using keyboard shortcuts to smartly open the correct version of Xcode](https://christianselig.com/2023/08/smartly-open-xcode) — iOS CI Newsletter · Issue 22 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `2023-08-13T00:00:00.000Z`
  **NeKI brief:** Examines an amazing article on using keyboard shortcuts to smartly open the correct version of Xcode in the context of Hardware & Devices and Xcode. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [keyboard-driven operation of his Details Pro iPad app](https://detailspro.app/blog/no-code-all-keys-designing-swiftui-faster-with-your-keyboard) — iOS Dev Weekly · Issue 610 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `19th May 2023`
  **NeKI brief:** Explores keyboard-driven operation of his Details Pro iPad app, focusing on i’d also like to highlight a few recent real-world subjective. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [this post from Neale Van Fleet on designing Audio Hijack 4](https://weblog.rogueamoeba.com/2022/09/09/the-design-of-audio-hijack-4) — iOS Dev Weekly · Issue 610 — Article · Topics: Hardware & Devices
  **Published:** `19th May 2023`
  **NeKI brief:** I’d also like to highlight a few recent real-world subjective design writing examples. I already linked to it, but Sahand Nayebaziz’s article on the keyboard-driven operation of his Details Pro iPad app was fantastic. You should also read this post from…
- [this post from Yves Jannic on not worrying too much about your app icon](https://yvz.fr/textingstory-icon-evolution) — iOS Dev Weekly · Issue 610 — Article · Topics: Hardware & Devices
  **Published:** `19th May 2023`
  **NeKI brief:** Examines TextingStory icon evolution – Yvz Digital Lab. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Introducing LicenseKit](https://danielsaidi.com/blog/2022/11/09/introducing-license-kit) — iOS Dev Weekly · Issue 585 — Article · Topics: Hardware & Devices
  **Published:** `18th November 2022`
  **NeKI brief:** Examines Daniel Saidi has been working on a two-tier licensing approach with his keyboard extension packages for a while now. KeyboardKit is free and open source, and KeyboardKitPro has more features and a commercial license. He’ Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [How to Make a Game Like Wordle in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5yYXl3ZW5kZXJsaWNoLmNvbS8zMTY2MTI2My1ob3ctdG8tbWFrZS1hLWdhbWUtbGlrZS13b3JkbGUtaW4tc3dpZnR1aS1wYXJ0LW9uZT9oc3NfY2hhbm5lbD10dy04MDg0MzI2MiZ1dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fY29udGVudD0yMDg5OTg0MjUmdXRtX21lZGl1bT1zb2NpYWwmdXRtX3NvdXJjZT10d2l0dGVyIiwicG9zdF9pZCI6ImRhYmRkNzEwLWM0MDgtNGFmYS04NDI4LTRlZGUxNWIzMmM3NSIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiJiOGViODljMC02MGFkLTQ2MjYtODY4Zi1mZWJkNDAzYTdhNzkiLCJpYXQiOjE2NzQwNjI1NTkuMTI5LCJpc3MiOiJvcmNoaWQifQ.hnLhTIeWgfOZ5bBnbKNbq0UhoAvhtPpAB7w93UZfYns) — SwiftUI Weekly · SwiftUI Weekly - Issue #104 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2022-05-23T22:33:49.000Z`
  **NeKI brief:** Builds a Wordle-style game in SwiftUI, covering tile state, guesses, keyboard input, and feedback. Useful as a concrete exercise in modeling transient game state and composing grid-based UI.
- [still want to fit in](https://imadethis.app/notch-pro) — iOS Dev Weekly · Issue 530 — Article
  **Published:** `22nd October 2021`
  **NeKI brief:** The product page presents Notch Pro and explains its utility for working with the display notch and screen layout on Mac devices.
- [Handling Keyboard & Pointer Interactions in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5yYXl3ZW5kZXJsaWNoLmNvbS8yMDg3OTkwNC1oYW5kbGluZy1rZXlib2FyZC1wb2ludGVyLWludGVyYWN0aW9ucy1pbi1zd2lmdHVpP3V0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXIiLCJwb3N0X2lkIjoiNzcwZDczMGMtOWZjZC00ZTkyLWFlYzYtNWEyYzhjOWI3MGY4IiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6ImIyMzAwZmVjLTQ4NjQtNGE0Yy1iMzNlLTdiYmQ5ZjU3MDI1MCIsImlhdCI6MTY3NDA2MjY3OC4yNDIsImlzcyI6Im9yY2hpZCJ9.KQBda0GJii5RtQ5IpDlivuTHRk_pCnLv_SgEkH4Gt_0) — SwiftUI Weekly · SwiftUI Weekly - Issue #56 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `2021-04-26T20:19:20.000Z`
  **NeKI brief:** Covers keyboard shortcuts and pointer interactions in SwiftUI across desktop-style inputs. Use it when making controls usable with hardware interaction while retaining sensible touch and accessibility behavior.
- [open-source](https://github.com/Xcode-Tips/xcode-tips.github.io) — iOS Dev Weekly · Issue 500 — Source repository · Topics: Developer Tools · Hardware & Devices · Xcode
  **Published:** `26th March 2021`
  **NeKI brief:** Examines Community-run website for documenting Xcode Tips. Contribute to Xcode-Tips/xcode-tips.github.io development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [more details of the project here](https://www.jessesquires.com/blog/2021/03/22/xcode-tips-for-everyone) — iOS Dev Weekly · Issue 500 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `26th March 2021`
  **NeKI brief:** I’ve lost count of how many times I’ve linked to someone tweeting about some Xcode secret setting, keyboard shortcut, or piece of hidden UI in Xcode that I thought you’d find helpful. If only someone would put them all together into a curated, well-organised…
- [Discoverable Key Commands](https://indiestack.com/2021/03/discoverable-key-commands) — iOS Dev Weekly · Issue 500 — Article · Topics: Hardware & Devices
  **Published:** `26th March 2021`
  **NeKI brief:** Have you ever had a situation where you’ve implemented keyboard shortcuts in your iPad app, but they’re not showing in the overlay? Even if you haven’t, this post from Daniel Jalkut will teach you something as he explains how he tracked down the problem.
- [Distributing closed-source frameworks with SPM](https://danielsaidi.com/blog/2021/02/15/distributing-closed-source-frameworks-with-spm) — iOS Dev Weekly · Issue 496 — Article · Topics: Hardware & Devices · Swift · Swift Package Manager
  **Published:** `26th February 2021`
  **NeKI brief:** Covers Distributing closed-source frameworks with SPM, focusing on Swift tooling and build integration. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [Keyboard Navigation in SwiftUI](https://pspdfkit.com/blog/2021/keyboard-navigation-in-swiftui) — iOS Dev Weekly · Issue 494 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `12th February 2021`
  **NeKI brief:** Examines Keyboard Navigation in SwiftUI, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [in terms of performance](https://www.macrumors.com/2020/11/11/m1-macbook-air-first-benchmark) — iOS Dev Weekly · Issue 482 — Article · Topics: Hardware & Devices · Performance
  **Published:** `13th November 2020`
  **NeKI brief:** Examines Apple introduced the first MacBook Air, MacBook Pro, and Mac mini with M1 Apple Silicon chips yesterday, and as of today, the first benchmark of the new chip appears to be showing. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [What’s New in KeyboardKit for iOS 14?](https://douglashill.co/whats-new-in-keyboardkit-for-ios-14) — iOS Dev Weekly · Issue 477 — Article · Topics: Developer Career & Practice · Hardware & Devices
  **Published:** `9th October 2020`
  **NeKI brief:** Details KeyboardKit’s Swift Package Manager support and its UIKit sidebar and list work for iOS 14. Useful when integrating a custom keyboard framework while evaluating package support and collection-view architecture.
- [Benchmarking Xcode Performance on a large Swift Project](https://maximeremenko.com/benchmarking-xcode-performance-using-swift-imac-macbook-comparison) — iOS Dev Weekly · Issue 474 — Article · Topics: Performance · Swift · Xcode
  **Published:** `18th September 2020`
  **NeKI brief:** Examines Benchmarking Xcode Performance on a large Swift Project, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Keyboard Avoidance for SwiftUI Views](https://www.vadimbulavin.com/how-to-move-swiftui-view-when-keyboard-covers-text-field) — iOS Dev Weekly · Issue 450 — Article · Topics: Hardware & Devices · Swift · SwiftUI
  **Published:** `3rd April 2020`
  **NeKI brief:** Examines Learn how to manage a SwiftUI view when keyboard appears. We. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Localisation using Apple glossaries](https://douglashill.co/localisation-using-apples-glossaries) — iOS Dev Weekly · Issue 450 — Article · Topics: Hardware & Devices · Localization
  **Published:** `3rd April 2020`
  **NeKI brief:** Is there a middle ground between fully custom, professional translation and pasting text into Google Translate and hoping for the best? Douglas Hill explores using Apple’s localised glossaries to localise KeyboardKit.
- [Xcode tip: Using breakpoints as bookmarks](https://www.jessesquires.com/blog/xcode-tip-breakpoints-as-bookmarks) — iOS Dev Weekly · Issue 440 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `24th January 2020`
  **NeKI brief:** Examines Xcode tip: Using breakpoints as bookmarks, offering practical guidance on Xcode tooling and development workflow. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Borland Turbo-C](https://en.wikipedia.org/wiki/Borland_Turbo_C) — iOS Dev Weekly · Issue 440 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `24th January 2020`
  **NeKI brief:** Jesse Squires with a great tip that’ll have you skipping around your Xcode projects like a pro. I’m going to show my age here, but I fondly remember the Borland Turbo-C editor’s dedicated keyboard shortcuts for setting and moving to bookmarks across source…
- [AccessControlKitty](https://github.com/zoejessica/accesscontrolkitty) — iOS Dev Weekly · Issue 397 — Source repository · Topics: Developer Tools · Hardware & Devices · Xcode
  **Published:** `29th March 2019`
  **NeKI brief:** Examines Zoë Smith with the rarest of all mythical creatures, a useful Xcode source editor extension! 🦄 Install it, assign a few keyboard shortcuts and you’ll never need to type fileprivate again. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Quickly record video from the iOS Simulator](https://github.com/alexp2ad/record-ios-simulator) — iOS Dev Weekly · Issue 386 — Source repository · Topics: Developer Tools · Graphics, Media & Games · Hardware & Devices
  **Published:** `11th January 2019`
  **NeKI brief:** The GitHub repository provides a tool for quickly recording video from the iOS Simulator, with publicly inspectable implementation and usage instructions.
- [IPShortcut](https://github.com/Instapaper/IPShortcut) — iOS Dev Weekly · Issue 386 — Source repository · Topics: Developer Tools · Hardware & Devices
  **Published:** `11th January 2019`
  **NeKI brief:** Examines Easily setup shortcuts for tables and collections for iPad Smart Keyboards. - Instapaper/IPShortcut. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [event on the 30th](https://www.theverge.com/2018/10/18/17978622/apple-october-2018-event-ipad-pro-macbook-air-date-announcement) — iOS Dev Weekly · Issue 374 — Article · Topics: Developer Community & Business · Hardware & Devices · Personal Essays
  **Published:** `19th October 2018`
  **NeKI brief:** After this week, it certainly seems possible. As you’ll have already seen, Adobe previewed “real” Photoshop running on an iPad at their Max conference on Monday. Then yesterday Apple announced their (presumably iPad focused) event on the 30th.
- [‎DevCleaner](https://itunes.apple.com/app/devcleaner/id1388020431) — iOS Dev Weekly · Issue 361 — Article · Topics: Testing
  **Published:** `20th July 2018`
  **NeKI brief:** That 4TB disk option in the new MacBook Pro is a bit 💸💸💸 isn’t it! There is another way if you’re short on disk space though. This app will find old and (potentially) unused device symbols from previous point releases of iOS that you may no longer be testing…
- [TvOSPinKeyboard](https://github.com/zattoo/tvospinkeyboard) — iOS Dev Weekly · Issue 317 — Source repository · Topics: Developer Tools · Hardware & Devices
  **Published:** `8th September 2017`
  **NeKI brief:** Examines TvOSPinKeyboard, focusing on so many tvos apps require pin authentication, but there is no standard view controller for developers to just plug in. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [The Touch Bar on your iPad](https://github.com/bikkelbroeders/TouchBarDemoApp) — iOS Dev Weekly · Issue 276 — Source repository · Topics: Developer Tools · Graphics, Media & Games · Testing
  **Published:** `11th November 2016`
  **NeKI brief:** Examines Allows you to use your macOS Touch Bar from an iPad (through USB connection) or on-screen by pressing the Fn-key. - bikkelbroeders/TouchBarDemoApp. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [demo video](https://www.youtube.com/watch?v=RZLx03OPpUU) — iOS Dev Weekly · Issue 276 — Video · Topics: Graphics, Media & Games · Testing
  **Published:** `11th November 2016`
  **NeKI brief:** Want to develop for the touch bar on-device, but don’t have a shiny new MacBook? Andreas Verhoeven and Robbert Klarenbeek have just the thing for you. I haven’t tested this myself as I still haven’t upgraded to Sierra but it looks good from the demo video.
- [Typist: Small Swift UIKit keyboard manager for iOS apps](https://github.com/totocaster/Typist) — iOS Dev Weekly · Issue 271 — Source repository · Topics: Developer Tools · Hardware & Devices · Swift
  **Published:** `7th October 2016`
  **NeKI brief:** Examines Typist: Small Swift UIKit keyboard manager for iOS apps, focusing on this library from toto tvalavadze is kinda interesting. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Xcode’s “Copy Qualified Symbol Name” Command](http://mjtsai.com/blog/2016/08/16/xcodes-copy-qualified-symbol-name-command) — iOS Dev Weekly · Issue 264 — Article · Topics: Hardware & Devices · Xcode
  **Published:** `18th August 2016`
  **NeKI brief:** Explores Xcode’s “Copy Qualified Symbol Name” Command in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Split Views and Unexpected Keyboards](http://useyourloaf.com/blog/split-views-and-unexpected-keyboards.html) — iOS Dev Weekly · Issue 226 — Article · Topics: Cross-Platform & Web · Hardware & Devices
  **Published:** `27th November 2015`
  **NeKI brief:** Examines When considering iOS split-screen multitasking it’s easy to forget some of the edge cases that your app will need to cope with. For example, what happens when the keyboard is presented from the other app when your app is Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [The Trials and Tribulations of Writing a 3rd Party iOS Keyboard](http://nuzzel.com/sharedstory/11082014/beta-blog.archagon/the_trials_and_tribulations_of_writing_a_3rd_party_ios_keyboard) — iOS Dev Weekly · Issue 172 — Article · Topics: Hardware & Devices · Objective-C & Cocoa
  **Published:** `14th November 2014`
  **NeKI brief:** Explains The Trials and Tribulations of Writing a 3rd Party iOS Keyboard with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a.
- [Iubenda](http://www.iubenda.com/en) — iOS Dev Weekly · Issue 167 — Article · Topics: Hardware & Devices · Security & Privacy
  **Published:** `10th October 2014`
  **NeKI brief:** Examines iubenda is your 360° compliance solution for global data privacy laws. Privacy policy generator, cookie consent management, ROPA, Terms and more. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [App Store Review Guidelines Updated to Consider New iOS 8 Features](http://www.macstories.net/news/app-store-review-guidelines-updated-to-consider-new-ios-8-features) — iOS Dev Weekly · Issue 162 — Article · Topics: App Distribution & Store Operations · Hardware & Devices
  **Published:** `5th September 2014`
  **NeKI brief:** Reports historical App Store review-guideline changes related to iOS 8 features. Useful for policy history and release-era context, not as a substitute for Apple’s current guidelines.
- [iOS 7 Keyboard Shortcuts](http://www.macstories.net/tutorials/a-list-of-new-ios-7-keyboard-shortcuts) — iOS Dev Weekly · Issue 119 — Tutorial · Topics: Hardware & Devices
  **Published:** `8th November 2013`
  **NeKI brief:** One of the lesser publicised improvements to iOS was the ability to better support keyboard shortcuts with the UIKeyCommand class. Better keyboard support in an iOS app is one of those things which is not going to be noticed by everyone but those people who…
- [What I Do With My iPad Part 2: Write With a Keyboard](http://prolost.com/ipadkeyboard) — iOS Dev Weekly · Issue 68 — Article · Topics: Graphics, Media & Games · Hardware & Devices
  **Published:** `16th November 2012`
  **NeKI brief:** Stu Maschwitz shows off his proof of concept video for how app switching could work on iOS when an external keyboard is in use. As iOS makes moves towards being a desktop replacement for more users I would love to see more attention paid to how it works with…
- [iOS 6: Automatic Selection of Last-Used Int’l Keyboard For Each Contact](http://www.macstories.net/news/ios-6-messages-now-automatically-selects-last-used-international-keyboard-for-each-contact) — iOS Dev Weekly · Issue 61 — Article · Topics: Hardware & Devices
  **Published:** `28th September 2012`
  **NeKI brief:** Examines More incredible attention to detail from Apple in iOS 6. This is one of those features that 90% of your user base are not even going to encounter or notice but those that do will love you forever for it. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Slow motion in the iPhone simulator](http://www.touch-code-magazine.com/slow-motion-in-the-iphone-simulator) — iOS Dev Weekly · Issue 9 — Article · Topics: Hardware & Devices
  **Published:** `30th September 2011`
  **NeKI brief:** I knew about slow motion animations on Mac OS but I did not know it worked with the iOS simulator! Every day is a school day! However, this article doesn’t mention that you need to switch on “Simulate Hardware Keyboard” from the Hardware menu before…
