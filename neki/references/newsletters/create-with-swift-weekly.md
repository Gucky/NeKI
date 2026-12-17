# Create with Swift Weekly

Third-party source index. It provides source attribution and routing metadata, not republished article content. Verify article conclusions independently before applying them.

- Archive: [https://www.createwithswift.com/](https://www.createwithswift.com/)
- Last collected: `2026-12-17T22:04:27Z`
- Indexed entries: **84**

## [Issue 131](https://www.createwithswift.com/weekly-newsletter-issue-131)

- Published: `2026-12-11T17:30:00.000Z`

**Topics:** Developer Community & Business · Objective-C & Cocoa · Security & Privacy · Swift · SwiftUI · Testing

**Sections:** The Community · Broadside Newspaper · Tags

**NeKI brief:** Reports on the opening of Apple's Berlin Developer Center and highlights layout overflow, navigation-bar visibility, and undo management in SwiftUI.

**Selected links:**
- [How to hide the navigation bar on scroll in SwiftUI](https://sarunw.com/posts/swiftui-hide-navigation-bar-on-scroll?ref=createwithswift.com) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Tests navigation-bar minimization and restoration on scroll, including the interaction with a principal search field and a minimized tab bar. Shows how to keep the top safe area stable as the navigation bar disappears.
- [Prevent layout overflow with a minimum frame width in SwiftUI](https://nilcoalescing.com/blog/PreventLayoutOverflowWithAMinimumFrameWidthInSwiftUI?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Diagnoses a scaled-to-fill header image that widens its parent stack and pushes sibling text beyond the screen. Uses a zero minimum-width frame to report the proposed width to the stack and clips the image separately.
- [Supporting undo and redo in SwiftUI](https://tanaschita.com/swiftui-undo-redo?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Makes a color edit reversible with the environment's UndoManager. Calling the same model method during undo registers its inverse as redo, and manager notifications refresh the availability of custom controls.

## [Issue 130](https://www.createwithswift.com/weekly-newsletter-issue-130)

- Published: `2026-12-04T17:00:00.000Z`

**Topics:** AI Development · App Distribution & Store Operations · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** The Community · CueFlip · Tags

**NeKI brief:** Marks Apple's 2026 App Store Awards and links to examples of SwiftUI picker presentation, on-device OCR tooling, and changes to the SwiftUI search tab.

**Selected links:**
- [Mastering Pickers in SwiftUI: Every Style, With Examples](https://mzeeshan.me/blog/mastering-swiftui-pickers?ref=createwithswift.com) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Demonstrates how SwiftUI Picker changes shape with styles such as wheel, menu, segmented, and navigation link, including the selection and tagging code shared across those examples.
- [On-Device Text Recognition with OCRTool in iOS 27](https://www.appcoda.com/ocrtool?ref=createwithswift.com) — Article · Topics: AI Development · Foundation & Data Formats · Swift
  **NeKI brief:** Builds a book-cover reader that gives a Foundation Models session on-device Vision OCR. Explains how OCRTool contributes recognized text to a follow-up model operation.
- [How the SwiftUI search tab changed in iOS 27](https://sarunw.com/posts/swiftui-search-tab-ios-27?ref=createwithswift.com) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Compares a search-role tab on iOS 26.5 and 27.2. Shows how searchTabSelection restores the separate search control and changes focus, and how a prominent tab can take that control's position.

## [Issue 129](https://www.createwithswift.com/weekly-newsletter-issue-129)

- Published: `2026-11-27T18:00:00.000Z`

**Topics:** Accessibility · AI Development · Macros & Metaprogramming · Swift · SwiftUI · Xcode

**Sections:** Napoli Developer Meetup #11 · The Community · BasicClips

**NeKI brief:** Reports on a Naples developer meetup and covers SwiftUI State's macro-backed implementation, team guardrails for coding agents, and categorical chart styling.

**Selected links:**
- [SwiftUI @State Is Now a Macro in Xcode 27 - Lazy Initialization and Migration](https://www.sagarunagar.com/blog/swiftui-state-macro-xcode-27?ref=createwithswift.com) — Article · Topics: Macros & Metaprogramming · Swift · Xcode
  **NeKI brief:** Explains the move from a property wrapper to an Xcode 27 SwiftUI macro for State. Examines observable reference initialization and initializer forms affected by the change.
- [Agentic Engineering in Teams: Building Practices People Can Trust](https://livsycode.com/best-practices/agentic-engineering-in-teams-building-practices-people-can-trust?ref=createwithswift.com) — Article · Topics: AI Development · Code Quality · Swift
  **NeKI brief:** Uses a passing but hard-to-review agent-authored pull request to motivate explicit work boundaries, review ownership, and evidence that covers the intended behavior.
- [Distinctive patterns for categorical data in Swift Charts](https://nilcoalescing.com/blog/DistinctivePatternsForCategoricalDataInSwiftCharts?ref=createwithswift.com) — Article · Topics: Accessibility · Swift
  **NeKI brief:** Builds tiled line, dot and checkerboard fills for Swift Charts and applies them through the foreground-style scale so the legend matches. Resolves each style against Differentiate Without Color while retaining the category's color.

## [Issue 128](https://www.createwithswift.com/weekly-newsletter-issue-128)

- Published: `2026-11-20T17:00:00.000Z`

**Topics:** App Distribution & Store Operations · Graphics, Media & Games · Performance · Swift · SwiftUI · Xcode

**Sections:** The Community · Gate Genius · Tags

**NeKI brief:** Notes the App Store Award finalists and collects practical guides to measuring performance, avoiding reserved regions on iPhone Duo, and extracting image subjects.

**Selected links:**
- [Xcode Instruments: Profile, Fix, and Verify Performance](https://www.avanderlee.com/debugging/xcode-instruments-time-profiler?ref=createwithswift.com) — Article · Topics: Developer Tools · Performance · Xcode
  **NeKI brief:** Uses Instruments Time Profiler to record call stacks, identify hot methods, and verify optimizations against measured samples. The workflow favors profiling representative workloads over guessing.
- [iOS 27.1: ReservedRegion](https://antongubarenko.substack.com/p/ios-271-reservedregion?r=21t43r) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Uses reserved-region geometry to keep custom SwiftUI and UIKit content away from the fold and camera cutouts. Demonstrates when the reserved-region API provides information beyond safe-area insets.
- [Removing Image Backgrounds with the Vision Framework - Preserve Size and Multiple Subjects](https://mzeeshan.me/blog/remove-image-background-vision-framework-swift?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Uses Vision foreground instance masks to remove an image background. Shows how to isolate selected subjects and keep the original image bounds when composing the transparent result.

## [Issue 127](https://www.createwithswift.com/weekly-newsletter-issue-127)

- Published: `2026-11-13T19:00:00.000Z`

**Topics:** Developer Community & Business · macOS & AppKit · Swift · SwiftUI · Testing · UIKit

**Sections:** The Community · Platen · Tags

**NeKI brief:** Highlights sign language interpretation on Apple TV and links to SwiftUI glass containers, fixed sizing, animation behavior, and community Group Lab notes.

**Selected links:**
- [What is GlassEffectContainer in SwiftUI and how to use it](https://sarunw.com/posts/swiftui-glasseffectcontainer?ref=createwithswift.com) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Demonstrates grouping custom Liquid Glass shapes with GlassEffectContainer. Compares proximity blending, explicit glassEffectUnion grouping, and matched-geometry or materialize transitions, with tested spacing observations scoped to iOS 27.
- [How SwiftUI Animates, and Where It Is Not Like UIKit](https://aleahim.com/blog/how-swiftui-animates?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** Compares SwiftUI, UIKit and AppKit animations using thread traces, simulator runs and physical devices. Documents platform differences when the main thread is blocked and identifies conclusions that come from measurements rather than a documented implementation contract.
- [Apple Intelligence Group Lab 11/5/26 — Q&A](https://antongubarenko.substack.com/p/apple-intelligence-group-lab-11526) — Article · Topics: AI Development · Developer Community & Business · Testing
  **NeKI brief:** Community notes from Apple’s group lab summarize tool-intent opt-in, choosing among exposed actions, background execution, and testing. Includes questions on skill composition, privacy, and Foundation Models.
- [The effect of fixedSize() on view sizing and layout in SwiftUI](https://nilcoalescing.com/blog/TheEffectOfFixedSizeOnViewSizingAndLayoutInSwiftUI?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains fixedSize as an unspecified size proposal and shows how text, flexible shapes and stacks resolve their ideal sizes. Uses axis-specific examples to preserve wrapped text and demonstrates when an inflexible child overflows its parent.
- [iPhone Duo Group Lab 10/15/26 — Q&A](https://antongubarenko.substack.com/p/iphone-duo-group-lab-101526-q-and) — Article · Topics: Testing
  **NeKI brief:** Summarizes an iPhone Duo Group Lab with questions on vertical bars, scrolling, reserved regions, right-to-left layouts, and where arrangement views help.

## [Issue 126](https://www.createwithswift.com/weekly-newsletter-issue-126)

- Published: `2026-11-06T17:00:00.000Z`

**Topics:** App Distribution & Store Operations · App Intents & System Surfaces · Developer Community & Business · Swift · Testing · Xcode

**Sections:** The Community · Puntokus · Tags

**NeKI brief:** Introduces the Siri AI Developer Preview and points to Xcode snippets, Assistive Access, subscription-retention messages, and an interview about an indie puzzle app.

**Selected links:**
- [Xcode Code Snippets - Automate Boilerplate with Placeholders](https://www.sagarunagar.com/blog/xcode-code-snippets-boilerplate?ref=createwithswift.com) — Article · Topics: Swift · Testing · Xcode
  **NeKI brief:** Builds reusable Xcode snippets with editable placeholders and completion shortcuts. Explains how to select a scope and track useful snippets with the team.
- [Assistive Access — iOS Easy Mode, Revisited](https://www.basbroek.nl/assistive-access-revisited?ref=createwithswift.com) — Article · Topics: Accessibility · SwiftUI · UIKit
  **NeKI brief:** Shows how UISupportsAssistiveAccess and a dedicated AssistiveAccess scene enable simplified app flows, including UIKit scene routing and previews. Highlights navigation icons and the limitation that third-party setup settings must remain inside the ordinary app.
- [Retention Messaging in App Store Subscriptions](https://livsycode.com/best-practices/retention-messaging-in-app-store-subscriptions?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Describes configuring App Store retention messages by language and subscription context. Distinguishes a static message from responding to a real-time retention request.
- [How a Misread Picture on a Bus Became Puntokus](https://womenlovetech.com/puntokus-puzzle-game-solo-developer?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Graphics, Media & Games · Swift
  **NeKI brief:** Interviews the solo developer of Puntokus about turning an observation on public transport into a puzzle mechanic and getting the game to an App Store release.

## [Issue 125](https://www.createwithswift.com/weekly-newsletter-issue-125)

- Published: `2026-10-31T17:00:00.000Z`

**Topics:** Accessibility · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI · Testing

**Sections:** The Community · Toastie · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Pairs community articles on scalable custom fonts, App Attest, advanced optional operations, and hinge-driven animation. The issue distinguishes effects tied to physical folding from layout adaptation while showcasing current independent-app design experiments.

**Selected links:**
- [Dynamic Type for Custom Fonts in SwiftUI - A 4-Line Fix](https://www.sagarunagar.com/blog/swiftui-custom-fonts-dynamic-type?ref=createwithswift.com) — Article · Topics: Accessibility · Product Design · SwiftUI
  **NeKI brief:** Builds a custom-font modifier that combines ScaledMetric with fixedSize to avoid double scaling. Compares the built-in relativeTo alternative, named typography styles, accessibility-size layout changes, font registration, and manual verification.
- [Interesting ways of using Swift optionals](https://www.swiftbysundell.com/articles/interesting-ways-of-using-swift-optionals?ref=createwithswift.com) — Article · Topics: Functional Programming · Swift
  **NeKI brief:** Explores Optional.take(), direct enum switching with a nil case, and map/flatMap chains that avoid nested unwrapping. Builds a reusable isNil(or:) predicate to express state checks while keeping optional-handling code concise.
- [Apple App Attest in iOS Development](https://livsycode.com/best-practices/apple-app-attest-in-ios-development?ref=createwithswift.com) — Article · Topics: Architecture · Networking · Security & Privacy
  **NeKI brief:** Separates App Attest’s initial key attestation from later request assertions, with verification kept on the server. Covers one-time challenges, payload hashes, increasing counters, key reuse, unsupported environments, and the distinction from user authentication and TLS.
- [Driving SwiftUI animations with the hinge angle on iPhone Duo](https://nilcoalescing.com/blog/DrivingSwiftUIAnimationsWithTheHingeAngleOnIPhoneDuo?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · Hardware & Devices · SwiftUI
  **NeKI brief:** Maps continuous hinge-angle changes into a clamped animation progress value, with explicit closed, fully open, and non-hinge states. Explains why fold-aware layout should use reserved regions or ArrangementView instead of updating on every hinge movement.

## [Issue 124](https://www.createwithswift.com/weekly-newsletter-issue-124)

- Published: `2026-10-17T16:00:00.000Z`

**Topics:** Combine & Reactive Programming · Concurrency · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI

**Sections:** The Community · Keepsweeper · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Three community articles explain adaptive ArrangementView layouts, automatic cancellation through view tasks, and dedicated Assistive Access experiences. The issue places those implementation choices alongside shared-home device announcements and preparation for foldable-app testing.

**Selected links:**
- [Assistive Access — iOS Easy Mode, Revisited](https://www.basbroek.nl/assistive-access-revisited?ref=createwithswift.com) — Article · Topics: Accessibility · SwiftUI · UIKit
  **NeKI brief:** Shows how UISupportsAssistiveAccess and a dedicated AssistiveAccess scene enable simplified app flows, including UIKit scene routing and previews. Highlights navigation icons and the limitation that third-party setup settings must remain inside the ordinary app.
- [ArrangementView in SwiftUI: split and overlay layouts for iPhone Duo](https://nilcoalescing.com/blog/ArrangementViewInSwiftUISplitAndOverlayLayoutsForIPhoneDuo?ref=createwithswift.com) — Article · Topics: Hardware & Devices · SwiftUI
  **NeKI brief:** Walks through ArrangementView split and overlay layouts, axis restrictions, sizing preferences, and fold-aware separation. Documents simulator observations about environment propagation and explicit overlay edges, helping distinguish intended layout behavior from version-specific workarounds.
- [SwiftUI .task vs .onAppear - Async Work Done Right](https://www.sagarunagar.com/blog/swiftui-task-vs-onappear?ref=createwithswift.com) — Article · Topics: Concurrency · SwiftUI
  **NeKI brief:** Replaces manually tracked onAppear tasks with task(id:) for view-owned loading and debounced search. Covers cooperative cancellation, changing request inputs, repeat appearances, and work whose lifetime must belong to a model instead.

## [Issue 123](https://www.createwithswift.com/weekly-newsletter-issue-123)

- Published: `2026-10-09T16:00:00.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · Security & Privacy · Swift · SwiftUI

**Sections:** The Community · Hue9 · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Follow opaque types beyond SwiftUI, sheet placement on foldable displays, and key paths as concise collection transforms. The issue also highlights redundant accessibility cues in an indie puzzle and upcoming App Store screenshot preparation.

**Selected links:**
- [Using Swift’s ‘some’ keyword beyond SwiftUI](https://www.swiftbysundell.com/articles/using-swifts-some-keyword-beyond-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses opaque result types to hide complex concrete generic return types while preserving a single underlying type. The examples show where some improves API boundaries outside SwiftUI and where ordinary protocol values behave differently.
- [Replacing Closures with Key Paths - Cleaner Swift Code](https://www.sagarunagar.com/blog/replacing-closures-with-key-paths-swift?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Shows where key-path literals replace property-reading closures in collection transformations and predicates. Explains the limits for stored key paths, computed values, and two-argument comparisons, plus the trade-off of adding custom sorting or negation helpers.
- [Presenting SwiftUI sheets on iPhone Duo](https://nilcoalescing.com/blog/PresentingSwiftUISheetsOnIPhoneDuo?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows how SwiftUI sheets and their toolbars adapt across iPhone Duo displays and fold positions. Explores presentationPlacement, toolbar arrangement, and a beta issue where a large detent restored expected trailing-sheet behavior.

## [Issue 122](https://www.createwithswift.com/weekly-newsletter-issue-122)

- Published: `2026-10-03T10:58:55.000Z`

**Topics:** AI Development · Graphics, Media & Games · Hardware & Devices · SwiftUI · Xcode

**Sections:** The Community · Nachoz · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Highlights an early iPhone Duo music prototype, then routes to Xcode Preview MCP, Swift Charts hexagonal heatmaps, and backported SwiftUI APIs. Also profiles an indie media app and a local design talk.

**Selected links:**
- [Letting AI See SwiftUI: Xcode Preview MCP in Practice](https://fatbobman.com/en/posts/letting-ai-see-swiftui?ref=createwithswift.com) — Article · Topics: AI Development · Developer Tools · SwiftUI · Xcode
  **NeKI brief:** Tests Xcode's Preview rendering through MCP in an agent workflow and identifies stale screenshots and preview-device mismatches. Source fingerprinting is proposed to make visual feedback traceable to the code the agent actually edited.
- [Visualising data with a hexagonal heatmap in Swift Charts](https://nilcoalescing.com/blog/VisualisingDataWithAHexagonalHeatmapInSwiftCharts?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · SwiftUI
  **NeKI brief:** Builds a Swift Charts heatmap from earthquake data using axial hexagonal coordinates and a symmetric logarithmic color scale. Useful when a rectangular grid obscures geographic boundaries or uneven spatial density.
- [Backporting SwiftUI APIs](https://swiftwithmajid.com/2026/09/22/backporting-swiftui-apis?ref=createwithswift.com) — Article · Topics: Hardware & Devices · SwiftUI
  **NeKI brief:** Wraps newer iPhone Duo SwiftUI modifiers in a namespaced Backport API so call sites can support older deployment targets. Useful for evaluating availability checks and deciding whether a compatibility shim is worth maintaining.

## [Issue 121](https://www.createwithswift.com/weekly-newsletter-issue-121)

- Published: `2026-09-25T16:09:07.000Z`

**Topics:** Combine & Reactive Programming · Graphics, Media & Games · Swift · SwiftUI · Testing · Xcode

**Sections:** Napoli Developer Meetup #10 · The Community · Tinker

**NeKI brief:** Collects early iPhone Duo simulator and layout reading after the Xcode 27.1 beta, alongside Swift Charts material. Useful as a dated route to several independent implementation perspectives and the publisher's own weekly articles.

**Selected links:**
- [SwiftUI Charts: Dynamic MaskingMasking the chart rightAnton’s SubstackAnton Gubarenko](https://antongubarenko.substack.com/p/swiftui-charts-dynamic-masking) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses a moving mask over Swift Charts to keep values before a selected point prominent while dimming the remainder. The technique preserves the full dataset and avoids rebuilding chart marks for each interaction.
- [Configuring SwiftUI toolbars on iPhone Duo](https://nilcoalescing.com/blog/ConfiguringSwiftUIToolbarsOnIPhoneDuo?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains how standard SwiftUI containers adapt navigation, tabs, and toolbar actions into iPhone Duo's vertical bar, then covers item axis behavior and visibility priority. Useful for checking controls that overflow or need a custom representation.
- [iPhone Duo Simulator: Testing and optimizing your SwiftUI app](https://www.avanderlee.com/swiftui/iphone-duo-simulator?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** Walks through testing a SwiftUI app in the iPhone Duo simulator, including window resizing, adaptive layout, vertical controls, and hinge behavior. Use it to build a device-specific inspection checklist, then verify individual APIs against the installed SDK.
- [ArrangementView: Think Before You Arrange](https://fatbobman.com/en/posts/arrangementview-think-before-you-arrange?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Examines ArrangementView as a choice about relationships between content, not merely a container swap. Its split and overlay examples help decide which presentation changes belong to the system and which app state still needs explicit design.

## [Issue 120](https://www.createwithswift.com/weekly-newsletter-issue-120)

- Published: `2026-09-18T16:00:51.000Z`

**Topics:** Accessibility · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** RevenueCat Shipaton IRL × Naples - by Create with Swift · The Community · Cibby

**NeKI brief:** Pairs Xcode 27.2's JSON project format with reusable PreviewModifier previews, iPhone Duo design guidance, and Swift Charts sunburst diagrams, alongside the publication's own community and design articles.

**Selected links:**
- [Building a sunburst diagram in Swift Charts](https://nilcoalescing.com/blog/BuildingASunburstDiagramInSwiftCharts?ref=createwithswift.com) — Article · Topics: Accessibility · Objective-C & Cocoa · Swift
  **NeKI brief:** Builds a hierarchical sunburst visualization as nested Swift Charts sectors, aligning child angles with their parent groups. It is useful when choosing data normalization, angular marks, labels, and interaction for multilevel proportions.
- [From pbxproj to xcproj: Xcode Project Configuration Gets a JSON Format](https://fatbobman.com/en/posts/from-pbxproj-to-xcproj?ref=createwithswift.com) — Article · Topics: Swift · Xcode
  **NeKI brief:** Examines Xcode 27.2's JSON-based project.xcproj format, its relationship to project.pbxproj, migration behavior, backward compatibility, and likely impact on project generators such as Tuist and XcodeGen.
- [Designing for iPhone Duo - HIG Guide in 5 Minutes](https://www.sagarunagar.com/blog/iphone-duo-human-interface-guidelines?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Condenses Apple's iPhone Duo guidance into size-class adaptation, side-mounted bars, fold displacement, safe regions, and ArrangementView split or overlay containers, with emphasis on designing for space rather than enumerating poses.
- [Reusable SwiftUI Previews with PreviewModifier](https://livsycode.com/swiftui/reusable-swiftui-previews-with-previewmodifier?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows how PreviewModifier centralizes mock services, sample data, and in-memory ModelContainer setup so multiple SwiftUI previews can reuse one prepared environment without duplicating configuration code.

## [Issue 119](https://www.createwithswift.com/weekly-newsletter-issue-119)

- Published: `2026-09-11T16:00:59.000Z`

**Topics:** AI Development · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** RevenueCat Shipaton IRL x Naples - by Create with Swift · The Community · ARC-24

**NeKI brief:** Curates headless Xcode and MCP workflows, multimodal Foundation Models input, and SwiftUI concentric corner radii alongside the publication's own community, environmental-design, MapKit overlay, and Metal-shader pieces.

**Selected links:**
- [Headless Xcode: From Prompt to Simulator with MCP](https://artemnovichkov.com/blog/headless-xcode-from-prompt-to-simulator-with-mcp?ref=createwithswift.com) — Article · Topics: AI Development · Swift · Xcode
  **NeKI brief:** Walks through Xcode 27's xcrun mcp-server, its separate service and project permission gates, exported Apple agent skills, headless previews, and simulator verification. It also identifies the beta tooling and administrator-account constraints.
- [Building AI features using Foundation Models. Multimodal input.](https://swiftwithmajid.com/2026/09/01/building-ai-features-using-foundation-models-multimodal-input?ref=createwithswift.com) — Article · Topics: AI Development · Foundation & Data Formats · Swift
  **NeKI brief:** Demonstrates image input with the Foundation Models framework and connects it to structured generation and tool-driven workflows. Check model availability, prompt limits, and privacy behavior for the target OS before adoption.
- [SwiftUI concentricCornerRadii in iOS 27](https://www.sagarunagar.com/blog/swiftui-concentriccornerradii-ios-27?ref=createwithswift.com) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Explains GeometryProxy's concentricCornerRadii APIs for retrieving container-derived per-corner values in local coordinates, including nil handling and when custom Canvas or Path drawing needs those values instead of ConcentricRectangle.

## [Issue 118](https://www.createwithswift.com/weekly-newsletter-issue-118)

- Published: `2026-08-01T15:00:04.000Z`

**Topics:** App Distribution & Store Operations · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI · UIKit

**Sections:** The Community · Toplify · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Curates UIKit Liquid Glass compatibility, iOS signing and provisioning, Xcode 27 ContentBuilder type-checking and UIBarMinimization. Use the issue to compare platform-migration concerns spanning runtime UI behaviour, distribution and compiler performance.

**Selected links:**
- [Liquid Glass: A Field Guide to UIKit Compatibility Pitfalls](https://fatbobman.com/en/posts/liquid-glass-a-field-guide-to-uikit-compatibility-pitfalls?ref=createwithswift.com) — Article · Topics: Liquid Glass · Swift · UIKit
  **NeKI brief:** Catalogues real UIKit compatibility failures around Liquid Glass in iOS 26 and 27, including bar buttons, tab bars, web views, and steppers. Use the cases to distinguish workable adaptations from framework bugs that still lack reliable fixes.
- [Understanding code signing and provisioning in iOS](https://tanaschita.com/ios-code-signing-provisioning?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Performance · Security & Privacy
  **NeKI brief:** Code signing and provisioning connect certificates, profiles, entitlements, and bundle identifiers. The guide is useful for diagnosing build and distribution failures by separating identity, capability, and installation concerns.
- [SwiftUI @ContentBuilder - Faster Type Checking in Xcode 27](https://www.sagarunagar.com/blog/swiftui-contentbuilder-xcode-27?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Sagar explores SwiftUI’s ContentBuilder, showing how its unified builder model reduces type-checking overhead, improves compiler performance for complex view hierarchies, and simplifies building reusable SwiftUI APIs.
- [iOS 27: UIBarMinimizationControl navigation bar during scroll in UIKitAnton’s SubstackAnton’s Substack](https://antongubarenko.substack.com/p/ios-27-uibarminimization) — Article · Topics: SwiftUI · UIKit
  **NeKI brief:** Separates UIKit navigation-bar minimisation into trigger, restoration, and safe-area decisions, then compares the corresponding SwiftUI toolbar behaviour. The examples are useful for replacing custom scroll-offset handling while the iOS 27 API remains beta.

## [Issue 117](https://www.createwithswift.com/weekly-newsletter-issue-117)

- Published: `2026-07-24T15:00:34.000Z`

**Topics:** AI Development · App Distribution & Store Operations · Performance · Swift · SwiftUI

**Sections:** The Community · AppScout · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Curates implementations for Foundation Models utilities, a dynamic-profile economy mode, and an adaptive non-modal SwiftUI panel. The edition is useful for comparing model-session controls and rotation-aware presentation patterns before checking beta API availability.

**Selected links:**
- [Building a custom DynamicProfileModifier in Foundation Models](https://artemnovichkov.com/blog/building-a-custom-dynamic-profile-modifier-in-foundation-models?ref=createwithswift.com) — Article · Topics: AI Development · Performance · Swift
  **NeKI brief:** Builds a DynamicProfileModifier that switches to the on-device model, lowers temperature, caps output, and trims visible history. The article also explains modifier precedence, beta requirements, incomplete-output risk, and safe handling of commercial provider credentials.
- [Building adaptive non-modal panels in SwiftUI](https://nilcoalescing.com/blog/BuildingAdaptiveNonModalPanelsInSwiftUI?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a custom SwiftUI panel that changes from a bottom sheet to an edge-aligned panel using measured scene geometry, custom Layout, preferences, and detents. The drag implementation preserves scrolling by combining gestures deliberately.
- [Foundation Models Utilities](https://livsycode.com/swift/foundation-models-utilities?ref=createwithswift.com) — Article · Topics: AI Development · Swift · Swift Package Manager
  **NeKI brief:** Surveys Apple's experimental Foundation Models Utilities package: hosted Chat Completions models, transcript dropping, rolling windows, summarisation, and runtime-loaded skills. It also makes the context-loss and platform-version trade-offs explicit before these patterns stabilise.

## [Issue 116](https://www.createwithswift.com/weekly-newsletter-issue-116)

- Published: `2026-07-17T15:00:19.000Z`

**Topics:** Accessibility · Concurrency · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI

**Sections:** The Community · Plates · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Issue 116 curates accessibility and concurrency practice: Voice Control naming, Dynamic Type layout, and checked versus unsafe continuations, alongside a workout-log product example. Use it to route readers toward accessible SwiftUI and safer callback-to-async migration decisions.

**Selected links:**
- [10 Tips for Building iOS Apps That Handle Dynamic Type Well](https://mobilea11y.com/blog/good-dynamic-type?ref=createwithswift.com) — Article · Topics: Accessibility · Swift · SwiftUI
  **NeKI brief:** Rob shares practical guidelines for building Dynamic Type-friendly SwiftUI interfaces, covering adaptive layouts, scalable UI elements, and thoughtful tradeoffs for larger accessibility text sizes.
- [Continuation vs CheckedContinuation vs UnsafeContinuation in Swift](https://livsycode.com/swift/continuation-vs-checkedcontinuation-vs-unsafecontinuation-in-swift?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Artem dives deep into Continuation API, showing how it differs from CheckedContinuation and UnsafeContinuation, and when each is the right tool for bridging callback-based code to async/await.
- [Voice Control](https://wesleydegroot.nl/blog/voice-control?ref=createwithswift.com) — Article · Topics: Accessibility · Swift · SwiftUI
  **NeKI brief:** Wesley explores Voice Control support in SwiftUI, covering how accessibility labels, input labels, and thoughtful control naming enable reliable Voice Control interactions.

## [Issue 115](https://www.createwithswift.com/weekly-newsletter-issue-115)

- Published: `2026-07-10T15:00:44.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · macOS & AppKit · Observation & State Management · Swift · SwiftUI

**Sections:** The Community · oh my hours · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Issue 115 connects updated Apple Figma kits with Image Playground sheets, dependency-stable custom bindings, crossFade navigation, and adaptable sheets. It is a focused reading queue for translating current design resources into performant SwiftUI interactions.

**Selected links:**
- [Image Playground Sheet in SwiftUI](https://livsycode.com/swiftui/image-playground-sheet-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Artem shows how to present Apple’s Image Playground experience in SwiftUI using the new sheet-based API, handling image generation, user interaction, and the generated results.
- [SwiftUI .crossFade Navigation Transition in iOS 27](https://www.sagarunagar.com/blog/swiftui-crossfade-navigation-transition?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Sagar explores SwiftUI’s new crossFade navigation transition, showing how to apply it and when it’s a better fit than zoom transitions for smooth, context-independent navigation.
- [https://www.figma.com/community/file/1651309003795292092/ios-and-ipados-27](https://www.figma.com/community/file/1651309003795292092/ios-and-ipados-27?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Developer Community & Business · Swift
  **NeKI brief:** Apple has updated its official Figma UI kits for iOS, iPadOS, and macOS 27, giving designers and developers a refreshed set of components, styles, materials, and templates that reflect the latest platform updates. The new kits are useful for creating more…
- [https://www.figma.com/community/file/1651309434229735362/macos-27](https://www.figma.com/community/file/1651309434229735362/macos-27?ref=createwithswift.com) — Article · Topics: Developer Community & Business · macOS & AppKit · Swift
  **NeKI brief:** https://www.figma.com/community/file/1651309434229735362/macos-27. This link is retained as a technical reading lead for Apple-platform development.
- [Custom bindings in SwiftUI: closures vs subscripts](https://nilcoalescing.com/blog/CustomBindingsInSwiftUIClosuresVsSubscripts?ref=createwithswift.com) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Compares closure-based and subscript-based custom Bindings in SwiftUI, including how each expresses read and write access. Use it when designing reusable bindings and choosing an approach that keeps transformations clear, composable, and maintainable.

## [Issue 114](https://www.createwithswift.com/weekly-newsletter-issue-114)

- Published: `2026-07-04T15:00:32.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · Liquid Glass · Swift · SwiftUI · Xcode

**Sections:** The Community · PackGoat · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Issue 114 surveys SwiftUI-adjacent practice through Play's prototyping acquisition, view-owned loading state, iOS 27 submission requirements, and Liquid Glass modifier ordering. Use it to route current design-to-code and platform-migration investigations without treating commentary as API authority.

**Selected links:**
- [Apple Acquires Award-Winning App ‘Play’In February, Apple notified the European Commission that it would be acquiring certain assets from and have the right to hire certain employees from Rabbit 3 Times, the company behind the award-winning app design tool Play. The notification was published on the European Commission’s website this week, following a four-month waiting period. Play was a Mac and iPhone app that allowed designers to prototype iPhone app interfaces using Apple’s SwiftUI frameworks, and then send them to Xcode.MacRumorsJoe Rossignol](https://www.macrumors.com/2026/06/29/apple-acquires-award-winning-app-play?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Play helped designers and developers create interactive app prototypes across Mac and iPhone, then bring those ideas closer to Xcode. That makes the acquisition especially notable. Play sat in a fascinating space between design, prototyping, and SwiftUI…
- [iOS 27 SDK: 3 Major Requirements That Might Break Your App](https://blog.makwanbk.com/ios-27-sdk-3-major-requirements-that-migh-break-your-app?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Liquid Glass · Swift
  **NeKI brief:** Makwan highlights three iOS 27 SDK requirements that could break older apps or block App Store submission: UIScene support, the new launch screen requirement, and the end of the Liquid Glass compatibility opt-out.
- [Rotating Liquid Glass in SwiftUI without breaking the shape](https://livsycode.com/swiftui/liquid-glass-rotating?ref=createwithswift.com) — Article · Topics: Liquid Glass · Swift · SwiftUI
  **NeKI brief:** Artem explains how modifier order affects rotated Liquid Glass views in SwiftUI, and why applying rotation after the glass effect can break the intended shape instead of rotating the effect cleanly with the content.

## [Issue 113](https://www.createwithswift.com/weekly-newsletter-issue-113)

- Published: `2026-06-27T18:12:28.000Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Graphics, Media & Games · Liquid Glass · Swift · SwiftUI

**Sections:** The Community · Gotcha · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Issue 113 routes to actor isolation internals, AsyncImage request and cache controls, private UIKit portal mirroring, and item-driven SwiftUI presentations. It is useful for concurrency reasoning, image loading policies, rendering experimentation, and state-derived dialogs.

**Selected links:**
- [AsyncImage improvements in iOS 27](https://nilcoalescing.com/blog/AsyncImageImprovementsInSwiftUIOnIOS27?ref=createwithswift.com) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Covers iOS 27 AsyncImage improvements for loading behavior and presentation. Useful when replacing custom image loaders, while checking cache, cancellation, and failure semantics against the deployment target.
- [_UIPortalView: From Live Mirroring to Liquid Glass-Style Effects](https://livsycode.com/uikit/exploring-_uiportalview-live-view-replication-without-copying-or-snapshots?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · Liquid Glass · UIKit
  **NeKI brief:** Artem dives deep on how the private UIKit _UIPortalView mirrors live view content without duplicating view hierarchies or taking snapshots, using it as a window into how UIKit, Core Animation, and Liquid Glass-style effects compose live UI at the rendering…
- [Actors in Swift: The Problem They Solve and How it Works](https://www.swiftdifferently.com/blog/swift/concurrency/how-actors-work?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Omar explains why Swift actors exist, how actor isolation protects shared mutable state, and what happens under the hood.
- [SwiftUI's new item based presentations in iOS 27](https://www.sagarunagar.com/blog/swiftui-item-based-alert-confirmation-dialog?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Sagar covers iOS 27’s new item-based alerts and confirmation dialogs in SwiftUI, where optional item or error state can drive presentation directly without extra Boolean flags or synchronization bugs.

## [Issue 112](https://www.createwithswift.com/weekly-newsletter-issue-112)

- Published: `2026-06-20T15:00:55.000Z`

**Topics:** App Intents & System Surfaces · Developer Community & Business · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** The Community · Unwind · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Issue 112 contrasts SwiftUI’s prominent tab role with floating-action conventions, then covers native reordering, drag containers, and sidebar-adaptable TabView navigation. It helps evaluate intent-driven tab hierarchy and adaptive interaction layouts across iPhone and iPad.

**Selected links:**
- [iOS 27, Your App, and SiriHow do we think about Siri AI with iOS 27? Here’s how to make the most of new APIs.Jordan MorganJordan Morgan](https://www.swiftjectivec.com/siri-ai-for-ios027?ref=createwithswift.com) — Article · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** Jordan explains how iOS 27’s new Siri intelligence can work with your app’s data, covering AppEntity, app schemas, and APIs that help Siri understand and act on what’s currently on screen.
- [New SwiftUI APIs for reordering and drag and drop on iOS 27](https://nilcoalescing.com/blog/NewSwiftUIAPIsForReorderingAndDragAndDropOniOS27?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explores iOS 27 reorder and drag-container APIs for SwiftUI collections. Useful for implementing movable content with explicit drop configuration instead of manually translating gesture coordinates.
- [Adaptive TabView Layouts with .tabViewStyle(.sidebarAdaptable) in SwiftUI](https://livsycode.com/swiftui/adaptive-tabview-layouts-with-tabviewstyle-sidebaradaptable-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Artem shows how `.tabViewStyle(.sidebarAdaptable) helps SwiftUI apps adapt navigation across iPhone and iPad, switching from a bottom tab bar to a sidebar-style layout without building separate navigation structures.
- [SwiftUI's New .prominent Tab in iOS 27 Is Not a Floating Action Button](https://www.sagarunagar.com/blog/swiftui-prominent-tab-is-not-a-floating-action-button?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Sagar shares why SwiftUI’s new .prominent tab role should be used to highlight important destinations, not as a replacement for floating action buttons, toolbar actions, or “add” buttons.

## [Issue 110](https://www.createwithswift.com/weekly-newsletter-issue-110)

- Published: `2026-06-06T14:00:23.000Z`

**Topics:** Concurrency · Core Data · Graphics, Media & Games · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Beer with Swift - WWDC26 Special Edition · The Community · MyDoors

**NeKI brief:** Issue 110 highlights Apple-platform craft through task names for concurrency debugging, SwiftUI sensoryFeedback, and Core Data Observation property tracking, framed by design-award examples. Use it to route profiling, haptics, and persistence-reactivity follow-up research.

**Selected links:**
- [Task Names in Swift ConcurrencyName Swift tasks for clearer debugging and profilingArtem Novichkov](https://artemnovichkov.com/blog/task-names-in-swift-concurrency?ref=createwithswift.com) — Article · Topics: Concurrency · Performance · Swift
  **NeKI brief:** Artem explains Swift Concurrency task names, showing how to label Task, Task.detached, task groups, and SwiftUI .task calls so they’re easier to identify in LLDB, Instruments, and logs.
- [Core Data + Observation: From Property-Level Reactivity to a Freer Mental Model](https://fatbobman.com/en/posts/core-data-observation-freer-mental-model?ref=createwithswift.com) — Article · Topics: Core Data · Persistence & Synchronisation · Swift
  **NeKI brief:** Explains how Core Data observation shifts from property-level change tracking toward a broader data-flow model, clarifying where SwiftUI invalidation and persistence boundaries meet.

## [Issue 109](https://www.createwithswift.com/weekly-newsletter-issue-109)

- Published: `2026-05-29T16:00:08.000Z`

**Topics:** Apple Platform Ecosystem · Concurrency · Developer Community & Business · Graphics, Media & Games · Security & Privacy · Swift

**Sections:** Beer with Swift - WWDC26 Special Edition · The Community · Burnit

**NeKI brief:** Issue 109 pairs Keychain query CRUD with structured-versus-unstructured task lifetimes and a safeAreaBar floating-card fallback. It is useful for investigating secret storage, cancellation ownership, and compatibility-aware SwiftUI edge layouts.

**Selected links:**
- [Working with the Keychain in iOS](https://tanaschita.com/ios-keychain-secure-data-storage?ref=createwithswift.com) — Article · Topics: Persistence & Synchronisation · Security & Privacy · Swift
  **NeKI brief:** Explains storing sensitive iOS data in Keychain and the accessibility choices that affect availability. Use it when designing credential persistence, selecting protection classes, and separating secrets from ordinary app storage.
- [A floating card using safeAreaBarBuilding a floating card component using iOS 26’s safeAreaBar with an iOS 18 fallbackCodakuma](https://codakuma.com/floating-safe-area-bar?ref=createwithswift.com) — Article · Topics: Combine & Reactive Programming · Swift · SwiftUI
  **NeKI brief:** Shaun shows how to build a reusable floating bottom card in SwiftUI using safeAreaBar on iOS 26, with an iOS 18 fallback that combines safeAreaInset, material, and a gradient fade to keep scrolling content readable behind it.
- [Who’s Going to WWDC26?Add your flights • See who’s coming](https://flighty.app/wwdc26?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Developer Community & Business · Swift
  **NeKI brief:** As every year, Flighty is bringing back its community map so you can add your flights, see who’s flying in from around the world, and maybe even spot a few familiar faces on your route!
- [Swift Task Lifecycle Management - Structured vs Unstructured Concurrency](https://www.sagarunagar.com/blog/swift-task-lifecycle-management?ref=createwithswift.com) — Article · Topics: Concurrency · Developer Career & Practice · Swift
  **NeKI brief:** Sagar explains Swift task lifecycle management by comparing structured and unstructured concurrency, showing how choices like async let, TaskGroup, SwiftUI’s .task, Task, and Task.detached affect cancellation, errors, memory, and UI.

## [Issue 108](https://www.createwithswift.com/weekly-newsletter-issue-108)

- Published: `2026-05-22T16:00:37.000Z`

**Topics:** Accessibility · AI Development · Apple Platform Ecosystem · Graphics, Media & Games · Swift · SwiftUI

**Sections:** Beer with Swift - WWDC26 Special Edition · The Community · Introspect

**NeKI brief:** Issue 108 links availability annotations for retiring convenience APIs, programmatic SwiftUI scrolling, and a CoreText EPUB renderer that handles CJK vertical text. It gives a concrete research path for API lifecycle, scroll state, and custom text layout.

**Selected links:**
- [Modern SwiftUI APIs for programmatic scrolling](https://nilcoalescing.com/blog/ModernSwiftUIAPIsForProgrammaticScrolling?ref=createwithswift.com) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Uses modern SwiftUI scrolling APIs to observe visible items, target positions, and programmatic movement. Useful for replacing preference-key workarounds with typed scroll coordination.
- [From WebView to CoreText: Building a Native EPUB Reader for iOS](https://chang-jui-lin.github.io/Yuedu-reader/2026/05/20/from-webview-to-coretext?ref=createwithswift.com) — Article · Topics: Developer Tools · Graphics, Media & Games · Swift
  **NeKI brief:** Chang-Jui shares the journey behind Yuedu Reader, an open source EPUB reader for iOS, and why supporting CJK vertical writing made a custom CoreText rendering engine unavoidable.
- [Deprecating your own convenience API](https://swiftwithmajid.com/2026/05/19/deprecating-your-own-convenience-api?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Explains deprecating a convenience API with migration messages and replacement paths. Use it when evolving an internal or public Swift interface while keeping callers compiling and making the preferred alternative discoverable.
- [Beer with Swift - WWDC26 Special Edition](https://luma.com/y95acvdw?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** Don’t miss the chance to keep the excitement going beyond the mothership, join us around Cupertino on the 9th of June for a special WWDC26 edition of our Create Beer with Swift! This is your chance to connect with fellow Swift enthusiasts, discuss Apple's…

## [Issue 107](https://www.createwithswift.com/weekly-newsletter-issue-107)

- Published: `2026-05-15T16:00:08.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · macOS & AppKit · Performance · Swift · SwiftUI

**Sections:** The Community · Touch Time · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Issue 107 combines macOS toolbar customization and fixedSize layout diagnosis with layered iOS performance analysis. Its links also cover whether structured or unstructured tasks own cancellation, errors, memory, and UI lifetime.

**Selected links:**
- [A guide to macOS window toolbar styles in SwiftUI](https://nilcoalescing.com/blog/AGuideToMacOSToolbarStylesInSwiftUI?ck_subscriber_id=2978342081) — Article · Topics: Combine & Reactive Programming · Swift · SwiftUI
  **NeKI brief:** Natalia covers all the modifiers you need to customize the macOS window toolbar in SwiftUI, from layout styles to title and background visibility.
- [How to Think About Performance in iOS](https://livsycode.com/best-practices/how-to-think-about-performance-in-ios?ref=createwithswift.com) — Article · Topics: Architecture · Graphics, Media & Games · Performance
  **NeKI brief:** Artem walks through iOS performance as a layered system covering metrics, architecture, UI rendering, networking, caching, memory, and CPU behavior.
- [Finally found a use case for .fixedSize](https://www.swiftdifferently.com/blog/swiftui/fixedsize-usecase?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Omar explains how .fixedSize(horizontal: false, vertical: true) solves a tricky card height layout problem in a horizontal scroll view.

## [Issue 60](https://www.createwithswift.com/weekly-newsletter-issue-60)

- Published: `2025-05-09T15:30:59.000Z`

**Topics:** AI Development · Graphics, Media & Games · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** This Week · Beer with Swift - Naples - May Edition · The Community

**NeKI brief:** Routes readers to Apple's Develop in Swift machine-learning tutorials for iOS and complements them with local community activity and current project links. Useful for finding a structured starting point for evaluating Apple framework-based ML capabilities in an app.

**Selected links:**
- [Demystifying Picture in Picture on iOSA deep dive into using PiP mode.Artem Novichkov](https://www.artemnovichkov.com/blog/demystifying-picture-in-picture-on-ios?ref=createwithswift.com) — Article · Topics: Foundation & Data Formats · Graphics, Media & Games · Swift
  **NeKI brief:** Artem provides a practical guide for implementing Picture in Picture (PiP) functionality in iOS apps from setting up a camera feed using UIKit and AVFoundation, configuring the capture session, and enabling PiP mode.
- [SwiftData Predicates For Parent RelationshipsHow do you write SwiftData predicates to query for parent relationships.Use Your Loaf - iOS Development News & Tips](https://useyourloaf.com/blog/swiftdata-predicates-for-parent-relationships?ref=createwithswift.com) — Article · Topics: Persistence & Synchronisation · Swift · SwiftData
  **NeKI brief:** Builds a #Predicate over an optional SwiftData relationship by comparing the parent’s persistentModelID, then extends the pattern to multiple parent IDs. This is useful when CloudKit-compatible optional relationships must still support parameterized child queries.
- [Working with Xcode configuration files](https://tanaschita.com/xcode-configuration-files?ref=createwithswift.com) — Article · Topics: Swift · Xcode
  **NeKI brief:** Builds debug, staging, and release environments with xcconfig files, inherited settings, and Info.plist values while avoiding duplicated configuration.

## [Issue 59](https://www.createwithswift.com/weekly-newsletter-issue-59)

- Published: `2025-05-02T15:00:54.000Z`

**Topics:** App Services & Extensions · Developer Community & Business · Graphics, Media & Games · Health Apps · Swift · SwiftUI

**Sections:** This Week · The Community · Mela

**NeKI brief:** Uses Swift 6.1 as a release checkpoint and highlights community explanation of its practical improvements, alongside current platform reading. It helps teams identify language changes worth evaluating while keeping release summaries distinct from validated migration requirements for a codebase.

**Selected links:**
- [Mela](https://9to5mac.com/2025/05/01/apple-app-store-guidelines-external-links?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** In response to this update, major developers are already making adjustments to their apps and prominent players are sharing resources or updating their guides to allow users to purchase or subscribe to content outside of the App Store in the US storefront.
- [The Underground Wrapper Scene10 SwiftUI Property Wrappers and Values You Probably Don’t Know… But ShouldCaptain SwiftUIDanny Bolella](https://captainswiftui.substack.com/p/the-underground-wrapper-scene?ref=createwithswift.com) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Danny explores lesser-known SwiftUI property wrappers beyond the commonly used @State, @Binding, and @ObservedObject, sharing some of his favorites.
- [What’s new in Swift 6.1?Trailing commas in lists, metatype key paths, diagnostic groups, and more.Hacking with SwiftPaul Hudson twostraws](https://www.hackingwithswift.com/articles/276/whats-new-in-swift-6-1?ref=createwithswift.com) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Summarizes Swift 6.1 language and concurrency additions with migration context. Useful as a release index before evaluating compiler diagnostics and standard-library changes in an existing codebase.
- [SwiftUI Label and Button Style View Modifiers](https://useyourloaf.com/blog/swiftui-label-and-button-style-view-modifiers?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows convenient SwiftUI extensions around Label and Button styles. Use it to centralize repeated control styling without duplicating modifier chains across feature views.
- [Three Indie Marketing Tips from my Deep Dish 2025 Talk](https://www.swiftjectivec.com/three-key-takeaways-from-my-deep-dish-swift-talk-on-indie-marketing?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Jordan shares the three tips for effective marketing strategies for Indie app developers from his recent Deep Dish Swift 2025 talk.
- [Silvio](https://gloria.social/@rizzi?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Developed by Silvio with a clean, intuitive interface, the app makes gathering and preserving all your favorite recipes easy. Whether you import from websites, scan your grandparents' stained recipe cards with OCR, or follow new dishes through RSS feeds from…

## [Issue 58](https://www.createwithswift.com/weekly-newsletter-issue-58)

- Published: `2025-04-25T15:00:38.000Z`

**Topics:** Accessibility · Concurrency · Graphics, Media & Games · Health Apps · Swift · SwiftUI

**Sections:** This Week · The Community · Tapotron

**NeKI brief:** Centers accessibility as a product responsibility and pairs that theme with community material on mobile design impact, map overlays, and Metal shader work. Useful for bringing inclusion into routine engineering and design review instead of treating it as an occasional compliance task.

**Selected links:**
- [Fostering An Accessibility Culture — Smashing MagazineWhile there’s no definitive playbook for building an accessibility culture, Dani shares lessons from his experience in shaping it through habits rather than mandates.Smashing MagazineDaniel Devesa Derksen-Staats](https://www.smashingmagazine.com/2025/04/fostering-accessibility-culture?ref=createwithswift.com) — Article · Topics: Accessibility · Swift
  **NeKI brief:** In his recent article, Daniel presents a compelling argument for this shift, showing his journey and demonstrating how even small, consistent practices can foster a culture where inclusion becomes an inherent part of everyday workflows.
- [Using singletons in Swift 6](https://www.donnywals.com/using-singletons-in-swift-6?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Revisits singleton state under Swift 6 concurrency checking, including isolation and Sendable implications. Useful for deciding whether a shared instance is safe or should become an injected actor-owned dependency.
- [Why Conditional View Modifiers are a Bad IdeaA SwiftUI anti-pattern](https://www.objc.io/blog/2021/08/24/conditional-view-modifiers?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Shows why conditionally applying modifiers can change view identity and produce surprising layout or state behavior. The alternatives make the trade-off between type-safe composition and stable runtime structure explicit.

## [Issue 57](https://www.createwithswift.com/weekly-newsletter-issue-57)

- Published: `2025-04-18T15:00:48.000Z`

**Topics:** Accessibility · AI Development · Graphics, Media & Games · Performance · Swift · SwiftUI

**Sections:** This Week · The Community · Creating MCP Servers in Swift

**NeKI brief:** Combines Xcode's possible AI evolution with concrete community leads on building MCP servers in Swift and profiling a SwiftUI app with Instruments. It is a useful bridge between toolchain discussion and actionable investigation of automation and performance workflows.

**Selected links:**
- [article](https://swiftrocks.com/how-im-using-ai-for-software-engineering?ref=createwithswift.com) — Article · Topics: AI Development · Apple Platform Ecosystem · Swift
  **NeKI brief:** Welcome to this week's edition of our newsletter.With WWDC25 one week closer, the community is continuing to buzz with hopes and ideas for the future of developer tools. Fatbobman shares his vision for the evolution of Xcode, where AI remains a recurring…
- [Using Instruments to profile a SwiftUI app](https://www.donnywals.com/using-instruments-to-profile-a-swiftui-app?ref=createwithswift.com) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Profiles a SwiftUI app with Instruments to connect view updates and runtime cost to measured workloads. Useful for replacing assumptions about rendering performance with trace evidence.
- [his vision for the evolution of Xcode](https://fatbobman.com/en/posts/my-hopes-for-xcode?ref=createwithswift.com) — Article · Topics: Swift · Xcode
  **NeKI brief:** Argues for six directions in Xcode's evolution, including stronger Swift Package Manager support, better project organization, a more open plugin model, AI tooling, and cloud services.
- [Creating MCP Servers in SwiftLearn how to create a Model Context Protocol server in SwiftArtem Novichkov](https://www.artemnovichkov.com/blog/creating-mcp-servers-in-swift?ref=createwithswift.com) — Article · Topics: AI Development · Swift
  **NeKI brief:** Artem explains how to create an MCP server (Model Context Protocol) that can be used to connect LLMs model with the tools that we use everyday using the Swift programming language.

## [Issue 56](https://www.createwithswift.com/weekly-newsletter-issue-56)

- Published: `2025-04-11T15:33:31.000Z`

**Topics:** App Intents & System Surfaces · Apple Platform Ecosystem · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI

**Sections:** This Week · The Community · AppJournal

**NeKI brief:** Surveys pre-WWDC discussion about AI-assisted development and Xcode, then links to community work on environmental design choices, SwiftUI overlays, and Metal shader control. It is a planning-oriented issue, not evidence that anticipated developer-tool features are confirmed.

**Selected links:**
- [How to inspect .ipa files and secure your iOS app from common mistakesImprove your app security with 3 simple rulesArtem Novichkov](https://www.artemnovichkov.com/blog/how-to-inspect-ipa-files?ref=createwithswift.com) — Article · Topics: Security & Privacy · Swift
  **NeKI brief:** In this original article, Artem provides a comprehensive guide on examining the contents of iOS application packages (.ipa files) and highlights common security pitfalls to avoid.
- [SwiftUI Alert Guide + Code Examples](https://www.avanderlee.com/swiftui/swiftui-alert-presenting?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds SwiftUI alerts from state, including dynamic messages, multiple actions, and reusable error presentation. The patterns clarify how presentation state should be modeled so alerts do not race with view updates.
- [WWDC25 wishesThe World Wide Developers Conference, the largest event in the Apple development world, is just around the corner. Today, I’m excited to share my wishes for the upcoming WWDC 25, which is expected to be unveiled in two months.Swift with MajidMajid Jabrayilov](https://swiftwithmajid.com/2025/04/08/wwdc25-wishes?ref=createwithswift.com) — Article · Topics: AI Development · Apple Platform Ecosystem · Swift
  **NeKI brief:** Collects community wishes for WWDC25 across Swift, SwiftUI, and Apple developer tooling. Use it as historical context for comparing anticipated and delivered platform changes, not as a prediction of API availability or product direction.
- [Text concatenation vs Text interpolation in SwiftUI](https://nilcoalescing.com/blog/TextConcatenationVsTextInterpolationInSwiftUI?ref=createwithswift.com) — Article · Topics: Localization · Swift · SwiftUI
  **NeKI brief:** Contrasts concatenating Text views with interpolating values into localized strings. Useful for preserving localization and formatting semantics when constructing styled SwiftUI copy.
- [Swift 6.1 ReleasedSwift 6.1 is now available!Swift.orgApple Inc.](https://www.swift.org/blog/swift-6.1-released?ref=createwithswift.com) — Article · Topics: Developer Community & Business · Graphics, Media & Games · Swift
  **NeKI brief:** The community has already shared some excellent insights. If you’re looking to dive deeper, we highly recommend checking out this video by Vincent!

## [Issue 55](https://www.createwithswift.com/weekly-newsletter-issue-55)

- Published: `2025-04-04T15:49:40.000Z`

**Topics:** AI Development · Concurrency · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** This Week · The Community · Wheels

**NeKI brief:** Tracks the expansion of Apple Intelligence language availability, including EU access, alongside community reading on mobile design impact, map overlays, and Metal shaders. Useful for distinguishing feature-availability news from the separate engineering work needed to adopt platform capabilities.

**Selected links:**
- [Swiftdata Architecture Patterns And PracticesBlog about iOS development and musings on technologyAzamSharpMohammad Azam](https://azamsharp.com/2025/03/28/swiftdata-architecture-patterns-and-practices.html?ref=createwithswift.com) — Article · Topics: Architecture · Objective-C & Cocoa · Swift
  **NeKI brief:** Using a practical example, Mohammad shows how to build scalable SwiftData apps in SwiftUI, covering model structure, business logic, DTOs, testing, previews, CloudKit integration, and strategies to future-proof your architecture.
- [Documenting your code with DocC](https://swiftwithmajid.com/2025/04/01/documenting-your-code-with-docc?ref=createwithswift.com) — Article · Topics: Accessibility · Swift · Xcode
  **NeKI brief:** Uses DocC to document modular Swift packages, where separate targets need navigable symbols and tutorials. The workflow turns documentation into a distributable module artifact, making API contracts discoverable instead of relying on repository context.
- [Modern URL construction in Swift](https://www.swiftbysundell.com/articles/modern-url-construction-in-swift?ref=createwithswift.com) — Article · Topics: Foundation & Data Formats · Swift
  **NeKI brief:** Builds URLs with modern Foundation components rather than string concatenation. Use it when paths, query items, and percent encoding must remain correct under optional or user-provided values.
- [Implementing Task timeout with Swift Concurrency](https://www.donnywals.com/implementing-task-timeout-with-swift-concurrency?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** A timeout races work against a sleeping task and cancels the loser, giving structured callers a bounded result; cancellation only works if the operation cooperatively checks it.
- [ModelActor is Just Weird](https://www.massicotte.org/model-actor?ref=createwithswift.com) — Article · Topics: Concurrency · Swift · SwiftData
  **NeKI brief:** In this article, Matt shows his journey in understanding how the ModelActor protocol and how Swift Data deals with concurrency in the system.

## [Issue 54](https://www.createwithswift.com/weekly-newsletter-issue-54)

- Published: `2025-03-28T17:14:20.000Z`

**Topics:** AI Development · Concurrency · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** This Week · The Community · touch grass

**NeKI brief:** Uses the newly announced developer event as a planning checkpoint and pairs it with community material on mobile-design impact, SwiftUI map overlays, and Metal shader parameters. It helps schedule learning and announcement triage without presenting event speculation as API fact.

**Selected links:**
- [Custom transition for fullScreenCover in SwiftUI](https://livsycode.com/swiftui/custom-transition-for-fullscreencover-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Artem shows how to implement custom transitions for fullScreenCover in SwiftUI with visual examples, for more dynamic and visually appealing full-screen presentations.
- [SwiftUI Default Scroll Anchor](https://useyourloaf.com/blog/swiftui-default-scroll-anchor?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Configures a default scroll anchor so newly inserted or resized content settles at a chosen edge. Useful for chat and feed layouts where preserving the visible context matters.
- [The Simple Life(cycle) of a SwiftUI View in 2025Revisiting an Elementary Topic... Half a Decade LaterCaptain SwiftUIDanny Bolella](https://captainswiftui.substack.com/p/the-simple-lifecycle-of-a-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Danny dives deep into the revisited SwiftUI View Lifecycle, explaining how views behave, update, and clean up in modern SwiftUI.
- [Await multiple async tasks in Swift](https://swiftwithmajid.com/2025/03/24/awaiting-multiple-async-tasks-in-swift?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains Swift async let for concurrently starting multiple child tasks and awaiting their results. Use it when parallel work has fixed structure and needs clear cancellation and error propagation.

## [Issue 53](https://www.createwithswift.com/weekly-newsletter-issue-53)

- Published: `2025-03-21T16:00:34.000Z`

**Topics:** App Distribution & Store Operations · App Intents & System Surfaces · Concurrency · Graphics, Media & Games · Swift · SwiftUI

**Sections:** This Week · The Community · UNHINGED

**NeKI brief:** Curates community reading around Siri and App Intents, SwiftUI, and Vision Framework work, while retaining links on sustainable mobile design, map overlays, and Metal shaders. A useful scan for teams identifying adjacent platform areas to investigate with primary documentation.

## [Issue 52](https://www.createwithswift.com/weekly-newsletter-issue-52)

- Published: `2025-03-14T17:00:20.000Z`

**Topics:** Graphics, Media & Games · Performance · Persistence & Synchronisation · Spatial Computing · Swift · SwiftUI

**Sections:** This Week · The Community · GrowPal

**NeKI brief:** Uses Apple's Vision Pro Metallica immersive concert as a spatial-media watchpoint, alongside community links on mobile design choices, iOS 26 map overlays, and Metal shader customization. It helps separate product-experience inspiration from confirmed implementation guidance.

**Selected links:**
- [Rendering Pixel Art with SwiftUI](https://twocentstudios.com/2025/03/10/pixel-art-swift-ui?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Chris explores how to display pixel art crisply in SwiftUI, ensuring sharp edges without unwanted blurring for game assets but also for low-resolution graphics.
- [Custom environment values in SwiftUI](https://nilcoalescing.com/blog/CustomEnvironmentValuesInSwiftUI?ref=createwithswift.com) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Compares the pre-Xcode 16 pattern for defining SwiftUI environment keys with the @Entry macro, then shows how values flow through a view hierarchy.
- [SwiftUI Performance - How to use UIKit](https://swiftwithmajid.com/2025/03/04/swiftui-performance-how-to-use-uikit?ref=createwithswift.com) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Explains selectively replacing expensive SwiftUI portions with UIKit when profiling identifies a real rendering bottleneck. Useful as a measured interoperability fallback rather than a default architectural preference.
- [Key Considerations Before Using SwiftData](https://fatbobman.com/en/posts/key-considerations-before-using-swiftdata?ref=createwithswift.com) — Article · Topics: Concurrency · Swift · SwiftData
  **NeKI brief:** Evaluates SwiftData's practical limits before adoption. Use it when deciding whether its model, migration, query, or synchronization behavior fits a production persistence requirement.
- [Understanding structural identity in SwiftUI](https://tanaschita.com/swiftui-structural-identity?ref=createwithswift.com) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Explains how SwiftUI uses view type and hierarchy position as structural identity to decide what persists and redraws. Follow it when conditional branches unexpectedly reset state or trigger more updates than expected.

## [Issue 51](https://www.createwithswift.com/weekly-newsletter-issue-51)

- Published: `2025-03-07T16:16:53.000Z`

**Topics:** App Intents & System Surfaces · Developer Tools · Graphics, Media & Games · Performance · Swift · SwiftUI

**Sections:** This Week · The Community · MD Vinyl

**NeKI brief:** Pairs news of Apple's Bali Developer Academy with the MD Vinyl community project and technical reading on sustainable mobile design, map overlays, and Metal shaders. It is useful for connecting developer-education context to examples of current app and graphics work.

**Selected links:**
- [Designing a custom lazy list in SwiftUI with better performance](https://nilcoalescing.com/blog/CustomLazyListInSwiftUI?ref=createwithswift.com) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Constructs a custom lazy list to control virtualization and layout beyond List's built-in behavior. Useful when custom scrolling visuals or cell composition require more control than standard list styles provide.
- [Synchronous Work](https://www.massicotte.org/synchronous-work?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Matt delves into the trade-offs between synchronous and asynchronous execution, emphasizing the importance of understanding when and how to use each approach effectively, highlighting the trade-offs between efficiency and complexity when deciding whether to…
- [Understanding the Bindable property wrapper in SwiftUI](https://tanaschita.com/swiftui-observation-bindable?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Clarifies that an @Observable model can be read directly by a child view, but a child needing writable bindings must introduce @Bindable around that model. The wrapper exposes projected properties such as $model.name without reverting to ObservableObject ownership patterns.

## [Issue 50](https://www.createwithswift.com/weekly-newsletter-issue-50)

- Published: `2025-02-28T16:00:42.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · Security & Privacy · Spatial Computing · Swift · SwiftUI

**Sections:** This Week · The Community · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions

**NeKI brief:** Marks the newsletter's first fifty issues while curating community reading on the environmental cost of mobile design, iOS 26 map overlays, and configurable Metal shaders. It serves as a retrospective routing point rather than a framework tutorial or release note.

**Selected links:**
- [Music recognition with ShazamKitBring music recognition to your apps with ShazamKitArtem Novichkov](https://www.artemnovichkov.com/blog/music-recognition-with-shazam-kit?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Artem shows how to integrate ShazamKit into iOS apps, explaining the setup process, microphone permissions, and implementation of music recognition using SHManagedSession and SHLibrary, along with practical SwiftUI examples for displaying recognized songs.
- [Quick guide on home screen quick actions for SwiftUI](https://tanaschita.com/ios-home-screen-quick-actions?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Implements Home Screen quick actions in SwiftUI. Use it when a shortcut should launch directly into an app task while keeping scene activation and routing state explicit.
- [What's new in Swift 6.1?](https://www.donnywals.com/whats-new-in-swift-6-1?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Summarizes the smaller Swift 6.1 release in Xcode 16.3, including TaskGroup behavior and imported-member visibility changes.
- [Animatable Protocol: Taming Unruly SwiftUI Animations](https://fatbobman.com/en/posts/animatable-protocol-taming-unruly-swiftui-animation?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses Animatable to control interpolation of custom SwiftUI values. Use it when a complex view animates discontinuously and needs a deliberate animatable-data representation.
- [An Ode to Swift Enums: The View Models That Could](https://www.swiftjectivec.com/swift-enums-as-lighweight-view-models?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Jordan discusses utilizing Swift enumerations as lightweight view models in iOS development, illustrating how enums can manage related values efficiently and emphasizing enums’ versatility beyond traditional uses.

## [Issue 49](https://www.createwithswift.com/weekly-newsletter-issue-49)

- Published: `2025-02-21T16:30:25.000Z`

**Topics:** Concurrency · Developer Community & Business · Graphics, Media & Games · Maps & Location · Swift · SwiftUI

**Sections:** Published this week · Napoli Meetup - Second Edition · From the community

**NeKI brief:** Combines Apple Developer Academy and Naples meetup news with community links including GoalKit, mobile-design environmental impact, SwiftUI map overlays, and Metal shaders. Useful for readers who want local learning opportunities alongside concrete current Apple-platform project ideas.

**Selected links:**
- [Swift 6: What’s New and How to Migrate](https://www.avanderlee.com/concurrency/swift-6-migrating-xcode-projects-packages?ref=createwithswift.com) — Article · Topics: Concurrency · Swift · Xcode
  **NeKI brief:** Explains the goals and major changes of Swift 6 and lays out an incremental migration path for Xcode projects and Swift packages.
- [Yielding and debouncing in Swift Concurrency](https://swiftwithmajid.com/2025/02/18/yielding-and-debouncing-in-swift-concurrency?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains yielding and debouncing techniques with Swift concurrency, showing how tasks can cooperate and suppress redundant work. Follow it for search, input, or event pipelines where cancellation, scheduling fairness, and latest-value behavior must be explicit.

## [Issue 4 · 2025-02-14](https://www.createwithswift.com/template-weekly-newsletter-issue-4)

- Published: `2025-02-14T16:00:59.000Z`

**Topics:** Combine & Reactive Programming · Concurrency · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Speculative Spatial Design Canvas · From the community

**Selected links:**
- [How combine lists of Strings into natural and localized sentences in Swift](https://www.polpiella.dev/join-list-of-strings?ref=createwithswift.com) — Article · Topics: Combine & Reactive Programming · Swift
  **NeKI brief:** Explains using ListFormatter or formatted instead of joined for natural, localized lists of strings. Use it when composing human-readable sentences that must respect locale grammar and punctuation.
- [Provisional Authorization of User Notificatons](https://useyourloaf.com/blog/provisional-authorization-of-user-notificatons?ref=createwithswift.com) — Article · Topics: Product Design · Swift
  **NeKI brief:** Explains provisional notification authorization, which delivers quietly before a full permission prompt. Use it when an app can demonstrate notification value without interrupting first-run onboarding.
- [Mastering SwiftUI Scrolling: Implementing Custom Paging](https://fatbobman.com/en/posts/mastering-swiftui-scrolling-implementing-custom-paging?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Implements custom SwiftUI paging behavior for scrolling content. Use it when system paging is insufficient and snapping, offsets, and selection state require coordinated control.
- [Speculative Spatial Design Canvas](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Article · Topics: Spatial Computing · Swift
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.
- [Task Cancellation in Swift Concurrency](https://swiftwithmajid.com/2025/02/11/task-cancellation-in-swift-concurrency?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Demonstrates cooperative task cancellation in Swift, including checking cancellation and stopping asynchronous work promptly. Useful for preventing stale network or search results from continuing after a view disappears.

## [Issue 47](https://www.createwithswift.com/weekly-newsletter-issue-47)

- Published: `2025-02-07T16:00:24.000Z`

**Topics:** Concurrency · Cross-Platform & Web · Graphics, Media & Games · Swift · Swift Package Manager · SwiftUI

**Sections:** Published this week · From the community · Art of Fauna

**NeKI brief:** Frames Swift as a cross-platform language, then pairs that perspective with community work on environmentally aware mobile design, iOS 26 map overlays, and custom Metal shader parameters. It is a concise route into portability questions alongside practical SwiftUI and GPU exploration.

**Selected links:**
- [The Next Chapter in Swift Build TechnologiesSwift continues to grow in popularity as a cross-platform language supporting a wide variety of use cases, with support on a variety of embedded devices, form factors that encompass wearables to server, and a wide variety of operating systems. As Swift expands, there’s value in investing in matching cross-platform build tools that provide a powerful, consistent, and flexible experience across the ecosystem.Swift.orgApple Inc.](https://www.swift.org/blog/the-next-chapter-in-swift-build-technologies?ref=createwithswift.com) — Article · Topics: Concurrency · Cross-Platform & Web · Swift
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [GitHub - swiftlang/swift-build: A high-level build system based on llbuild, used by Xcode, Swift Playground, and the Swift Package ManagerA high-level build system based on llbuild, used by Xcode, Swift Playground, and the Swift Package Manager - swiftlang/swift-buildGitHubswiftlang](https://github.com/swiftlang/swift-build?ref=createwithswift.com) — Source repository · Topics: Developer Tools · Swift · Swift Package Manager
  **NeKI brief:** This commitment led Apple to open-sourcing Swift Build, a build engine that offers a comprehensive set of build rules for constructing Swift projects.
- [Drawing maps with Swift Charts](https://www.artemnovichkov.com/blog/drawing-maps-with-swift-charts?ref=createwithswift.com) — Article · Topics: Maps & Location · Swift
  **NeKI brief:** Artem shows how developers merge location-based data with the Swift Chart framework to create insightful data visualizations.
- [Mastering TaskGroups in Swift](https://swiftwithmajid.com/2025/02/04/mastering-task-groups-in-swift?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Uses task groups to fan out dynamic child work, collect results, and propagate cancellation. Useful for concurrent aggregation where the number of operations is known only at runtime.
- [Understand Photo Storage Model on Apple’s Photos app and PhotosKit](https://juniperphoton.substack.com/p/understand-photo-storage-model-on?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Weichao provides an in-depth look at how photos are stored and managed on iOS, particularly focusing the PHAsset class provided by the PhotosKit framework.

## [Issue 46](https://www.createwithswift.com/weekly-newsletter-issue-46)

- Published: `2025-01-31T16:30:58.000Z`

**Topics:** Graphics, Media & Games · Persistence & Synchronisation · Product Design · Swift · SwiftData · SwiftUI

**Sections:** Published this week · From the community · Crackle

**NeKI brief:** Connects Apple's hands-on work around Apple Intelligence, visionOS, and App Intents with community reading on iOS 26 map overlays and parameterized Metal shaders. Useful as a compact lead list for current platform experimentation and graphics implementation techniques.

**Selected links:**
- [Learn to debug iOS features that require app start from external actions in Xcode](https://tanaschita.com/xcode-debugging-app-restart?ref=createwithswift.com) — Article · Topics: Developer Tools · Navigation & Deep Linking · Xcode
  **NeKI brief:** Uses Xcode's wait-for-executable scheme option to attach the debugger when deep links, universal links, quick actions, or other external events launch the app.
- [Filtering SwiftData Models Using Enum](https://azamsharp.com/2025/01/23/filtering-swiftdata-models-using-enum.html?ref=createwithswift.com) — Article · Topics: Cross-Platform & Web · Swift · SwiftData
  **NeKI brief:** Azam explains how to filter SwiftData models using enum values, overcoming query limitations with raw values, while providing code examples and highlighting enums’ benefits.
- [SwiftUI Button Image When Pressed](https://useyourloaf.com/blog/swiftui-button-image-when-pressed?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses SwiftUI state and button styles to swap or animate an image while a button is pressed. Useful for immediate tactile feedback without manually tracking touch events.

## [Issue 45](https://www.createwithswift.com/weekly-newsletter-issue-45)

- Published: `2025-01-24T16:00:10.000Z`

**Topics:** App Distribution & Store Operations · Developer Tools · Graphics, Media & Games · macOS & AppKit · Swift · SwiftUI

**Sections:** Published this week · From the community · Scandys

**NeKI brief:** Combines EU App Store trader-status context with a technical introduction to design systems as reusable components, standards, and guidelines. Use the design-system material to establish shared UI contracts; verify regulatory submission requirements directly with current Apple documentation.

**Selected links:**
- [How to check if a modifier key is pressed when clicking on a menu bar item in macOS apps](https://www.polpiella.dev/menu-bar-modifier-key?ref=createwithswift.com) — Article · Topics: macOS & AppKit · Swift
  **NeKI brief:** AppKit exposes modifier flags on a menu-bar click, while SwiftUI supplies the menu-bar scene and content. Combining both lets an app offer alternate commands without duplicating menu items or relying on a fragile global key monitor.
- [Reducing Motion of Animations](https://useyourloaf.com/blog/reducing-motion-of-animations?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Shows respecting Reduce Motion preferences in animated interfaces. Use it when custom transitions or effects need an accessible reduced-motion alternative rather than assuming animation is always appropriate.

## [Issue 44](https://www.createwithswift.com/weekly-newsletter-issue-44)

- Published: `2025-01-17T16:05:04.000Z`

**Topics:** Concurrency · Graphics, Media & Games · macOS & AppKit · Swift · SwiftUI · Xcode

**Sections:** Published this week · From the community · PhotonCam

**NeKI brief:** Routes to SwiftUI TabView styles across iOS and iPadOS, including sidebar-linked tabs and grouped sections. Use it when navigation must adapt across form factors, keeping tab identity, selection state, and sidebar hierarchy aligned rather than merely changing visual style.

**Selected links:**
- [Solving “Main actor-isolated property can not be referenced from a Sendable closure” in Swift](https://www.donnywals.com/solving-main-actor-isolated-property-can-not-be-referenced-from-a-sendable-closure-in-swift?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Diagnoses the compiler error caused by accessing main-actor-isolated state from a Sendable closure and presents isolation-aware fixes. Use it when migrating Swift concurrency code, choosing capture strategies, and preserving actor boundaries rather than silencing diagnostics.
- [How a new Xcode 16 feature helped my work project eliminate 66,000 lines of code](https://blog.makwanbk.com/how-one-new-xcode-feature-helped-my-work-project-eliminate-66k-lines-of-code?ref=createwithswift.com) — Article · Topics: Swift · Xcode
  **NeKI brief:** Makwan highlights how Xcode 16’s buildable folders helped streamline the author’s team project while exploring its impact and trade-offs.
- [Add launch at login setting to a macOS app](https://nilcoalescing.com/blog/LaunchAtLoginSetting?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Demonstrates registering a macOS app as a login item with SMAppService. Use it to implement an explicit launch-at-login setting while keeping user control and system preferences aligned.

## [Issue 43](https://www.createwithswift.com/weekly-newsletter-issue-43)

- Published: `2025-01-10T16:30:02.000Z`

**Topics:** Graphics, Media & Games · Hardware & Devices · macOS & AppKit · Personal Essays · Swift · SwiftUI

**Sections:** Published this week · From the community · TabTab

**NeKI brief:** Highlights SwiftUI confirmation dialogs for presenting consequential actions and onKeyPress for keyboard-driven interaction. Use it to make destructive choices explicit and add hardware-key shortcuts without bypassing focus, discoverability, or the platform's standard action semantics.

**Selected links:**
- [How to keep your macOS app's menu bar item running after quitting the app](https://www.polpiella.dev/keep-menu-bar-running-after-quitting-app?ref=createwithswift.com) — Article · Topics: macOS & AppKit · Personal Essays · Swift
  **NeKI brief:** Explains keeping a macOS menu-bar utility available after closing ordinary windows. Use it when separating an app's activation policy, status item, and termination behavior.
- [Codable conformance for Swift enums](https://nilcoalescing.com/blog/CodableConformanceForSwiftEnums?ref=createwithswift.com) — Article · Topics: Foundation & Data Formats · Swift
  **NeKI brief:** Explains synthesized and custom Codable conformance for Swift enums, including manual implementations for complex cases. Use it when serialized representations need compatibility beyond automatic coding keys.
- [Adopting Swift 6 across the app codebase](https://swiftwithmajid.com/2025/01/07/adopting-swift6-across-the-app-codebase?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Describes a staged approach to adopting Swift 6 across an existing app, including strict concurrency diagnostics and incremental remediation. Useful for planning migration work by ownership boundary, measuring warning debt, and keeping delivery possible during the transition.

## [Issue 42](https://www.createwithswift.com/weekly-newsletter-issue-42-2024-wrap-up)

- Published: `2024-12-27T16:00:38.000Z`

**Topics:** Accessibility · App Intents & System Surfaces · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI

**Sections:** Our most read articles of the year · Conferences · Create with Swift Napoli Meetup

**NeKI brief:** Collects iOS 18 dark and tinted app-icon preparation with a SwiftUI Sign in with Apple integration. Use it to review Home Screen asset variants and authentication entry points together, while keeping icon rendering validation and credential lifecycle handling as separate implementation concerns.

**Selected links:**
- [Our Releases](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?layout=profile&ref=createwithswift.com) — Article · Topics: Performance · Swift
  **NeKI brief:** Our team of creatives has also released 5 projects this year that we’re incredibly proud of. Some to guide, some to explore and some just for fun. If you missed any of them, they’re available for download:
- [Desina02](https://www.desina.it/ospiti/imaginary-institute?ref=createwithswift.com) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Desina02, DesignFAO, iOSDevUK, Swift Conf, Swift Heroes, Swift Leeds
- [Swift Heroes](https://swiftheroes.com/swiftheroes-2024/speaker/LJWKMQ?ref=createwithswift.com) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Desina02, DesignFAO, iOSDevUK, Swift Conf, Swift Heroes, Swift Leeds

## [Issue 41](https://www.createwithswift.com/weekly-newsletter-issue-41)

- Published: `2024-12-20T16:00:23.000Z`

**Topics:** Graphics, Media & Games · Objective-C & Cocoa · Swift · Swift Package Manager · SwiftUI · Xcode

**Sections:** Published this week · Create with Swift on Bluesky · From the community

**NeKI brief:** Highlights SwiftUI form text fields and their customization for structured user input. Use it when building data-entry flows that need appropriate keyboard behavior, labels, and validation feedback, rather than treating a text field as a self-validating storage mechanism.

**Selected links:**
- [Xcode Library customization with SPM plugin](https://www.artemnovichkov.com/blog/xcode-library-customization-with-spm-plugin?ref=createwithswift.com) — Article · Topics: Swift · Swift Package Manager · Xcode
  **NeKI brief:** Artem explains how to customize the Xcode Library by using a Swift Package Manager demonstrating how to automate the discovery and addition of reusable UI components, such as views and modifiers, to the library.
- [Introducing UIGestureRecognizerRepresentable protocol in SwiftUI](https://swiftwithmajid.com/2024/12/17/introducing-uigesturerecognizerrepresentable-protocol-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** Introduces UIGestureRecognizerRepresentable as a focused bridge for UIKit gesture recognizers in SwiftUI. It preserves recognizer-specific behavior without wrapping an entire view controller, while coordinator updates remain essential for delegate-driven state.
- [SwiftUI Button: Custom Styles, Variants, and Best Practices](https://www.avanderlee.com/swiftui/swiftui-button-styles?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds reusable ButtonStyle implementations and shows how role, pressed state, and environment values influence rendering. It helps centralize interaction design while retaining SwiftUI’s accessibility and hit-testing behavior.
- [Noncopyable types in Swift](https://nilcoalescing.com/blog/NoncopyableTypesInSwift?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Explains noncopyable Swift types and ownership restrictions. Use it when a resource must have unique lifetime semantics and accidental copying would be invalid or expensive.
- [Basic Apple Guy](https://basicappleguy.com/basicappleblog/ugly-christmas-sweater-wallpapers-mac-edition?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Check out these festive Ugly Christmas Sweater Wallpapers (Mac Edition) from Basic Apple Guy to help you complete the Christmas decoration of your Apple devices! 🎄 We’ll be back with our next newsletter next week, and after that, we’ll kick off the new year…

## [Issue 40](https://www.createwithswift.com/weekly-newsletter-issue-40)

- Published: `2024-12-13T16:30:39.000Z`

**Topics:** AI Development · App Distribution & Store Operations · Concurrency · Graphics, Media & Games · Swift · SwiftUI

**Sections:** Published this week · Create with Swift on Bluesky · From the community

**NeKI brief:** Routes to SwiftUI Form selection patterns, including choosing values through controls suited to the data model. It is useful when a settings or data-entry screen needs a typed selection contract; keep the selected value, validation, and persistence boundary explicit.

**Selected links:**
- [Creating ML models with Create ML](https://www.artemnovichkov.com/blog/create-ml?ref=createwithswift.com) — Article · Topics: AI Development · Swift
  **NeKI brief:** Artem show how to build custom machine learning models for iOS using Create ML, with a practical example of creating a multilingual sentiment analyzer with no extensive coding required.
- [Concurrency Step-by-Step: Reading from Storage](https://www.massicotte.org/step-by-step-reading-from-storage?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Matt offers a step-by-step guide to handling concurrent data storage operations in Swift, focusing on common challenges and best practices explaining how to properly manage data access across different threads while maintaining type safety.
- [How to change your app's business model from paid to freemium using StoreKit](https://www.polpiella.dev/paid-app-to-freemium?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Shows changing an app's business model from paid upfront to freemium using StoreKit's AppTransaction API. Follow it when planning migration logic and entitlement checks, then verify transaction semantics, customer communication, and App Store policy requirements.
- [Understanding opaque types in Swift](https://tanaschita.com/swift-opaque-types?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Explains opaque result types and their distinction from existential protocol values. Use it when an API should hide a concrete type while preserving compile-time specialization and identity guarantees.

## [Issue 39](https://www.createwithswift.com/weekly-newsletter-issue-39)

- Published: `2024-12-06T17:05:35.000Z`

**Topics:** AI Development · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI · Testing

**Sections:** Published this week · Create with Swift on Bluesky · From the community

**NeKI brief:** Highlights Vision person segmentation for creating masks that isolate people in images. Use it when an app needs foreground extraction or compositing, then design for imperfect masks, processing cost, and clear user feedback rather than treating segmentation as a universally exact cutout.

**Selected links:**
- [SwiftUI matched geometry effect in a custom segmented control](https://nilcoalescing.com/blog/CustomSegmentedControlWithMatchedGeometryEffect?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · Testing
  **NeKI brief:** Builds a segmented control with matchedGeometryEffect so the selection indicator moves between segments. Useful for coordinated SwiftUI transitions while keeping selection state separate from animation identity.
- [Mastering TextEditor in SwiftUI: Features, Limitations, and Tips](https://www.artemnovichkov.com/blog/mastering-text-editor-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Artem explores in depth the SwiftUI’s TextEditor view. It covers essential features, its limitations, and offers practical tips for effective implementation.
- [Text field enhancements in SwiftUI](https://swiftwithmajid.com/2024/12/03/text-field-enhancements-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Covers newer SwiftUI TextField capabilities. Use it when text input needs richer editing behavior, formatting, or platform integration beyond a basic bound string.
- [make coding fun](https://forums.swift.org/t/advent-of-code-2024/76301?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** make coding fun. This link is retained as a technical reading lead for Apple-platform development.
- [official website](https://www.naoenomoto.com/works/mist?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** You can discover the full story and inspiration behind MIST on the official website, where the creative process and unique vision are detailed.

## [Issue 38](https://www.createwithswift.com/weekly-newsletter-issue-38)

- Published: `2024-11-29T16:30:38.000Z`

**Topics:** App Intents & System Surfaces · Graphics, Media & Games · Objective-C & Cocoa · Swift · SwiftUI · Xcode

**Sections:** Published this week · From the community · Coffe Book

**NeKI brief:** Points to SwiftUI searchSuggestions for real-time filtering, suggestions, and recent queries, plus accessibility properties for RealityKit entities. This is a compact route for improving discoverability in both conventional and spatial interfaces while preserving accessible labels and navigation context.

**Selected links:**
- [Time-Based View Updates in SwiftUI](https://digitalbunker.dev/time-based-view-updates-in-swiftui?ref=createwithswift.com) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** In this article Aryaman shares how to use the TimeLineView container to programmatically update a SwiftUI View following a specific schedule.
- [Supporting universal links in a SwiftUI application](https://tanaschita.com/ios-universal-links-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Universal Links connect web URLs to SwiftUI navigation through associated domains and application callbacks. Follow it to trace website, entitlement and routing configuration as one end-to-end contract.
- [The power of previews in Xcode](https://swiftwithmajid.com/2024/11/26/the-power-of-previews-in-xcode?ref=createwithswift.com) — Article · Topics: Developer Career & Practice · Swift · Xcode
  **NeKI brief:** Builds reusable Xcode preview environments for SwiftUI and UIKit by combining previewable state with PreviewModifier-based setup.

## [Issue 37](https://www.createwithswift.com/weekly-newsletter-issue-37)

- Published: `2024-11-22T16:00:12.000Z`

**Topics:** App Services & Extensions · Graphics, Media & Games · Maps & Location · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Create with Swift at SwiftLeeds · From the community

**NeKI brief:** Combines visionOS enterprise camera access with SwiftUI bottom sheets and custom presentation detents. Use it to explore permission-gated camera features and adaptable sheet sizing, treating the required enterprise entitlement and user-facing fallback behavior as first-class design constraints.

**Selected links:**
- [Updating your apps with silent push notifications](https://www.donnywals.com/updating-your-apps-with-silent-push-notifications?ref=createwithswift.com) — Article · Topics: App Services & Extensions · Swift · Testing
  **NeKI brief:** Silent pushes can request background refresh without user interruption, but delivery is best-effort and needs a fallback for stale app data.
- [Integrating Live Activity and Dynamic Island in iOS: A Complete Guide](https://canopas.com/integrating-live-activity-and-dynamic-island-in-i-os-a-complete-guide?ref=createwithswift.com) — Article · Topics: App Services & Extensions · Swift
  **NeKI brief:** In this first part of a two articles series, Radhika covers in detail the essentials of Live Activities and Dynamic Island showing the setting up, updating, and ending process of an activity.
- [Deep Dive into Environment in SwiftUI](https://azamsharp.com/2024/11/18/deep-dive-into-environment-in-swiftui.html?ref=createwithswift.com) — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** Mohammad describes in detail the SwiftUI’s environment explaining how it facilitates the sharing of state across views. It begins by exploring the scope and injection of environment objects within the view hierarchy, delves into their behavior during view…
- [did you know that you can create screensavers with Swift??????](https://digitalbunker.dev/creating-a-macos-screensaver-in-swiftui?ref=createwithswift.com) — Article · Topics: Developer Tools · macOS & AppKit · Swift
  **NeKI brief:** And as a curiosity... did you know that you can create screensavers with Swift??????

## [Issue 36](https://www.createwithswift.com/weekly-newsletter-issue-36)

- Published: `2024-11-15T15:53:25.000Z`

**Topics:** AI Development · App Distribution & Store Operations · App Intents & System Surfaces · Concurrency · Graphics, Media & Games · Swift

**Sections:** Published this week · From the community · PalettePal

**NeKI brief:** Focuses on gesture-interface design and Vision hand-pose detection, covering both interaction conflicts and anatomical landmarks used for recognition. It is useful when prototyping touchless or gesture-rich flows; keep gesture ownership, discoverability, and system-gesture competition explicit in the design.

**Selected links:**
- [Preview SwiftUI views with bindings using @Previewable](https://nilcoalescing.com/blog/PreviewSwiftUIViewsWithBindings?ref=createwithswift.com) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Shows how Xcode 16's @Previewable macro supplies local mutable state so SwiftUI previews can exercise views that require bindings.
- [MainActor usage in Swift explained to dispatch to the main thread](https://www.avanderlee.com/swift/mainactor-dispatch-main-thread?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Clarifies that MainActor isolation expresses UI-thread access but does not make every operation globally synchronous. Examples contrast annotating declarations, hopping with MainActor.run, and avoiding unnecessary main-thread work.

## [Issue 35](https://www.createwithswift.com/weekly-newsletter-issue-35)

- Published: `2024-11-08T16:05:59.000Z`

**Topics:** Concurrency · Graphics, Media & Games · Networking · Swift · SwiftUI · Xcode

**Sections:** Published this week · From the community · Wake Wise

**NeKI brief:** Links a SwiftUI screen-capture protection modifier with Vision face detection and overlay drawing. Use it as a discovery bundle for sensitive-content handling and image analysis, while validating capture-protection limits and consent requirements in the actual platform and product context.

**Selected links:**
- [How to Use URLSession with Async/Await for Network Requests in Swift](https://www.avanderlee.com/concurrency/urlsession-async-await-network-requests-in-swift?ref=createwithswift.com) — Article · Topics: Concurrency · Networking · Swift
  **NeKI brief:** Builds URLSession requests with async/await, HTTP validation, decoding, and typed error handling without third-party networking frameworks. The sequence provides a concrete baseline for deciding where retries and cancellation belong.
- [Exploring SwiftUI: Playing with Image Playground](https://www.rudrank.com/exploring-swiftui-image-playground?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Rudrank explores the new Image Playground feature which enables customizable image generation directly within SwiftUI apps.
- [A new home for Pixelmator - Pixelmator BlogToday we have some important news to share: the Pixelmator Team plans to join Apple.Pixelmator BlogPixelmator Team](https://www.pixelmator.com/blog/2024/11/01/a-new-home-for-pixelmator?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Pixelmator, the popular image editing app, has signed an agreement to be acquired by Apple, now pending regulatory approval.Is this move a hint at a future where creative professionals may have a fully integrated, Apple-first alternative to Adobe’s suite—one…

## [Issue 34](https://www.createwithswift.com/weekly-newsletter-issue-34)

- Published: `2024-11-01T19:30:40.000Z`

**Topics:** AI Development · Concurrency · Graphics, Media & Games · Swift · SwiftUI · Testing

**Sections:** Published this week · From the community · Word??

**NeKI brief:** Collects Vision saliency analysis for finding attention-grabbing image regions, alongside Apple Intelligence and new-Mac context. The technical route is useful for image composition or cropping features: evaluate saliency output against the product's visual goal rather than assuming it identifies semantic importance.

**Selected links:**
- [Introducing Swift Testing. Basics.](https://swiftwithmajid.com/2024/10/22/introducing-swift-testing-basics?ref=createwithswift.com) — Article · Topics: Macros & Metaprogramming · Swift · Testing
  **NeKI brief:** Introduces Swift Testing's test declarations, expectations, and setup model. Useful as a migration starting point when replacing XCTest boilerplate while keeping behavioral assertions readable.
- [Custom Views in UIMenu](https://sebvidal.com/blog/custom-views-in-uimenu?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Seb discusses how to use private APIs in UIMenu on iOS, providing code examples for creating interactive custom menu elements and headers. Even if using these undocumented APIs in apps can lead to App Store rejections, this article remains an interesting read.
- [Improve your app's UX with SwiftUI's task view modifier](https://peterfriese.dev/blog/2024/delay-task-modifier?ref=createwithswift.com) — Article · Topics: Product Design · Swift · SwiftUI
  **NeKI brief:** Implements a delayed task modifier that cancels prior work when the input changes. Useful for debounced search and validation, where task identity and cancellation prevent stale results.
- [a public repository](https://github.com/edvilme/What-Word?ref=createwithswift.com) — Source repository · Topics: Accessibility · Developer Tools · Swift
  **NeKI brief:** This project highlights how advanced device features can significantly enhance accessibility for people with communication challenges. The project is currently a work in progress, and a public repository is available to show how some of the app features are…
- [Word??](https://github.blog/changelog/2024-10-29-github-copilot-code-completion-in-xcode-is-now-available-in-public-preview?ref=createwithswift.com) — Article · Topics: AI Development · Developer Tools · Swift
  **NeKI brief:** Word??. This link is retained as a technical reading lead for Apple-platform development.

## [Issue 33](https://www.createwithswift.com/weekly-newsletter-issue-33)

- Published: `2024-10-25T15:15:21.000Z`

**Topics:** Accessibility · App Distribution & Store Operations · Graphics, Media & Games · Swift · SwiftUI · Testing

**Sections:** Published this week · From the community · Sim Daltonism

**NeKI brief:** Highlights accessible Swift Charts through labels, descriptions, and AXChartDescriptor, alongside current App Store trader-status obligations. Follow the chart material when visual data needs VoiceOver structure; verify store-compliance details directly with current Apple policy before acting.

**Selected links:**
- [Swift Testing basics explained](https://www.donnywals.com/swift-testing-basics-explained?ref=createwithswift.com) — Article · Topics: Swift · Testing
  **NeKI brief:** Swift Testing replaces XCTest ceremony with traits, expectations, and async tests, shifting suite design toward declarative metadata and explicit required setup.
- [Conditional SwiftUI Accessibility Labels](https://useyourloaf.com/blog/conditional-swiftui-accessibility-labels?ref=createwithswift.com) — Article · Topics: Accessibility · Swift · SwiftUI
  **NeKI brief:** Shows conditionally composing SwiftUI accessibility labels when a view's meaning changes with state. This avoids announcing stale or contradictory text and keeps the spoken contract aligned with what the control currently does.

## [Issue 32](https://www.createwithswift.com/weekly-newsletter-issue-32)

- Published: `2024-10-18T15:00:03.000Z`

**Topics:** Developer Tools · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI · Testing

**Sections:** Published this week · Create with Swift Napoli Meetup · From the community

**NeKI brief:** Pairs Apple Pay's evolving product surface with a focused Natural Language example: use NLEmbedding to compare semantic distance and explore synonyms. It is a useful reading bundle when assessing text similarity features while keeping payment-product announcements separate from API decisions.

**Selected links:**
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [How to keep Date’s microseconds precision in Swift](https://augmentedcode.io/2024/09/23/how-to-keep-dates-microseconds-precision-in-swift?ref=createwithswift.com) — Article · Topics: Foundation & Data Formats · Swift
  **NeKI brief:** In this article, Toomas explains how to maintain microsecond precision when working with Date and DateFormatter objects in Swift.
- [ID cards to everyone's wallets](https://learn.wallet.apple/id?ref=createwithswift.com) — Article · Topics: Developer Tools · Swift
  **NeKI brief:** Apple Pay recently turned 10 years old. The service that promised to revolutionize digital payments has evolved over time and expanded into other offshoots such as Tap to Pay and Tap to Cash.
- [Mango Baby](https://machinelearning.apple.com/research/depth-pro?ref=createwithswift.com) — Article · Topics: Objective-C & Cocoa · Swift
  **NeKI brief:** Mango Baby. This link is retained as a technical reading lead for Apple-platform development.

## [Issue 31](https://www.createwithswift.com/weekly-newsletter-issue-31)

- Published: `2024-10-11T15:30:29.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · Observation & State Management · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Published this week · A week of Conferences · From the community

**NeKI brief:** Routes to practical Apple-platform learning around the Swift Student Challenge, live Speech transcription, SwiftUI map overlays, and parameterized Metal shaders. Use it to discover small, concrete experiments that connect app ideas with framework capabilities rather than treating the event announcement as implementation guidance.

**Selected links:**
- [UserDefaults and Observation in SwiftUI: How to Achieve Precise Responsiveness](https://fatbobman.com/en/posts/userdefaults-and-observation?ref=createwithswift.com) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Observation does not automatically make UserDefaults changes precise inside SwiftUI. The @ObservableDefaults approach bridges key reads and writes into tracked properties, avoiding broad invalidation while retaining UserDefaults persistence semantics.
- [ObservableDefaults library](https://github.com/fatbobman/ObservableDefaults?ref=createwithswift.com) — Source repository · Topics: Developer Tools · Observation & State Management · Swift
  **NeKI brief:** Fatbobman explores the challenges of integrating UserDefaults with the new Observation framework and introduces the ObservableDefaults library, a custom solution that allows properties to react to external changes in real-time while reducing unnecessary view…
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Graphics, Media & Games · Swift · SwiftUI
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [How to listen for property changes in an @Observable class using AsyncStreams](https://www.polpiella.dev/observable-property-changes?ref=createwithswift.com) — Article · Topics: Concurrency · Observation & State Management · Swift
  **NeKI brief:** AsyncStream can bridge Observation changes into an async consumer, replacing ObservableObject publishers while preserving cancellation and backpressure decisions. The comparison clarifies when a stream should be scoped to a task and when direct observation is simpler.
- [Beware UserDefaults: a tale of hard to find bugs, and lost data](https://christianselig.com/2024/10/beware-userdefaults?ref=createwithswift.com) — Article · Topics: Persistence & Synchronisation · Swift
  **NeKI brief:** Christian discusses unexpected and hard-to-debug issues developers might encounter when using UserDefaults suggesting possible solutions.

## [Issue 30](https://www.createwithswift.com/weekly-newsletter-issue-30)

- Published: `2024-10-04T16:00:37.000Z`

**Topics:** Graphics, Media & Games · Spatial Computing · Swift · SwiftUI · Testing · Xcode

**Sections:** Published this week · From the community · Booket: Reading Tracker

**NeKI brief:** Curates RealityKit physics-joint samples with SwiftUI color mixing, spatial app-icon depth, and immersive-space construction. Use it to identify follow-up material for physical simulation and spatial presentation, keeping experimental sample exploration separate from a production architecture or availability decision.

**Selected links:**
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Graphics, Media & Games · Swift · Xcode
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [Implementing Shared With You in SwiftUI](https://digitalbunker.dev/shared-with-you?ref=createwithswift.com) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Aryaman explains in detail how to implement Shared with You, a feature introduced in iOS 16 that allows users to view content shared via Messages directly within the app.
- [SwiftUI Environment](https://nilcoalescing.com/blog/SwiftUIEnvironment?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains environment propagation and dependency lookup in SwiftUI. Useful for deciding which shared values belong in environment keys versus explicit view inputs.

## [Issue 29](https://www.createwithswift.com/weekly-newsletter-issue-29)

- Published: `2024-09-27T15:10:02.000Z`

**Topics:** Developer Community & Business · Developer Tools · Graphics, Media & Games · Observation & State Management · Swift · SwiftUI

**Sections:** Published this week · From the community · QReate

**NeKI brief:** Frames the early Swift/Java interoperability prototype alongside SwiftUI blend modes, zoom navigation transitions, and mesh gradients. Use it to distinguish cross-platform language experimentation from production UI techniques, then investigate the selected rendering and navigation articles for concrete integration details.

**Selected links:**
- [How to build a Safari extension with SwiftUI](https://www.polpiella.dev/safari-extensions-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a Safari extension with SwiftUI and the Safari extension APIs, covering message exchange between content and host contexts. Useful for keeping extension UI declarative while respecting process boundaries.
- [The Memory Leak: An Xcode Detective Story](https://www.emergetools.com/blog/posts/the-memory-leak-an-xcode-detective-story?ref=createwithswift.com) — Article · Topics: Swift · Xcode
  **NeKI brief:** Jacob describes how he tracked down a memory leak that caused a double navigation bug in an iOS app providing a detailed breakdown of the bug and the process he went through to resolve it.
- [Mastering container views in SwiftUI. Basics.](https://swiftwithmajid.com/2024/09/24/mastering-container-views-in-swiftui-basics?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Introduces SwiftUI container APIs for reading and arranging child content without flattening it into ad-hoc tuples. The pattern enables reusable layout primitives, but generic content shape and customization points need deliberate limits.
- [Introduction to Communication Patterns in SwiftUI](https://azamsharp.com/2024/09/22/introduction-to-communication-patterns-in-swiftui.html?ref=createwithswift.com) — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** Mohammad explores different ways for SwiftUI views to communicate, such as closures, bindings, and @Environment objects through practical examples and discussing the pros and cons of each method.
- [GitHub - swiftlang/swift-javaContribute to swiftlang/swift-java development by creating an account on GitHub.GitHubswiftlang](https://github.com/swiftlang/swift-java?ref=createwithswift.com) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** The Swift team has open-sourced early work on Swift/Java interoperability. The project includes JavaKit and jextract-swift, allowing Swift to use Java libraries and Java to call Swift. It's an early prototype aimed at expanding Swift's versatility across…

## [Issue 28](https://www.createwithswift.com/weekly-newsletter-issue-28)

- Published: `2024-09-20T16:00:04.000Z`

**Topics:** Graphics, Media & Games · macOS & AppKit · Personal Essays · Spatial Computing · Swift · Xcode

**Sections:** Published this week · Spatial Interaction Playgrounds for visionOS · From the community

**NeKI brief:** Curates visionOS windows and volumes, iPhone Camera Control, and Xcode 16 tool updates after the annual OS releases. Use it to route release-era evaluation toward spatial scene architecture, hardware interaction, and developer-tool adoption instead of treating the newsletter as a compatibility reference.

**Selected links:**
- [Spatial Interaction Playgrounds for visionOS](https://imaginaryinstitute.gumroad.com/l/spatialinteractionsplaygrounds?ref=createwithswift.com) — Tutorial · Topics: Swift
  **NeKI brief:** They have made the project used to demonstrate the concepts covered in the workshop on our Gumroad page. You can download it for free and have access to the complete source code, which is extensively commented on to support you in starting to develop your…
- [Exploring Core Graphics: Extract Prominent and Unique Colors from UIImage](https://www.rudrank.com/exploring-core-graphics-extract-prominent-unique-colors-uiimage?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · Swift
  **NeKI brief:** Rudrank Riyam shows how he used Core Graphics to extract the prominent and unique colors from an image so you can use them to create effects like the mesh gradient on Apple Music.

## [Issue 27](https://www.createwithswift.com/weekly-newsletter-issue-27)

- Published: `2024-09-16T07:30:39.000Z`

**Topics:** Graphics, Media & Games · Security & Privacy · Spatial Computing · Swift · SwiftData · SwiftUI

**Sections:** Published this week · From the community · Habit Tracker

**NeKI brief:** Uses introductory visionOS samples as entry points for SwiftUI shapes, RealityKit entities, multiple windows, volumes, and immersive spaces, while featuring Translation availability checks. Follow it when scoping a spatial prototype and deciding which supported language pairs can reach a translation workflow.

**Selected links:**
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.

## [Issue 26](https://www.createwithswift.com/weekly-newsletter-issue-26)

- Published: `2024-09-06T15:00:39.000Z`

**Topics:** AI Development · App Intents & System Surfaces · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Speculative Spatial Canvas Updates · From the community

**NeKI brief:** Links Apple Intelligence action resources with Vision barcode recognition, visionOS healthcare context, SF Symbol motion, and SwiftUI hover patterns. Use it to explore where system actions and visual recognition can support a task flow, while validating privacy, availability, and domain constraints separately.

**Selected links:**
- [Global Sheets Pattern in SwiftUI](https://azamsharp.com/2024/08/18/global-sheets-pattern-swiftui.html?ref=createwithswift.com) — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **NeKI brief:** Mohammad Azam discusses how to simplify sheet management for apps that require multiple sheets across different screens by centralizing their logic.
- [Custom hover effects in SwiftUI](https://swiftwithmajid.com/2024/09/03/custom-hover-effects-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses SwiftUI hover-effect APIs to customize pointer or visionOS focus feedback instead of layering gesture hacks. Effects should communicate targeting without stealing interaction, and platform availability must be isolated in the view design.
- [Storing two types in the same variable using Either](https://www.swiftwithvincent.com/blog/storing-two-types-in-the-same-variable-using-either?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Vincent shows you how to handle heterogeneous data by using the Either enum allowing a variable to store values of two different types.
- [Speculative Spatial Canvas Updates](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Article · Topics: Swift · Testing
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.
- [an article](https://blog.viditb.com/action-centered-design?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** an article. This link is retained as a technical reading lead for Apple-platform development.
- [Animating SF Symbols on iOS 18](https://www.donnywals.com/animating-sf-symbols-on-ios-18?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Uses iOS 18 SF Symbol animation APIs to express state changes through semantic symbol effects. Useful for lightweight feedback that remains aligned with the symbol's meaning and accessibility labels.

## [Issue 25](https://www.createwithswift.com/weekly-newsletter-issue-25)

- Published: `2024-08-30T15:00:43.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · macOS & AppKit · Persistence & Synchronisation · Swift · SwiftUI

**Sections:** Published this week · Create with Swift - Napoli Meetup · From the community

**NeKI brief:** Collects Vision image analysis, Speech transcription, and Natural Language classification articles with SwiftData and SwiftUI geometry discussions. Use it to plan an on-device content-processing feature by separating recognition output, model persistence, layout measurement, and user-facing flow decisions.

**Selected links:**
- [PolPiella](https://www.polpiella.dev/scrollable-zstack?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** A ZStack with offset children can report a smaller layout size than its visually displaced content, so ScrollView stops too early. Measuring the union of child bounds restores scrolling while preserving the overlap effect.
- [Considerations for Using Codable and Enums in SwiftData Models](https://fatbobman.com/en/posts/considerations-for-using-codable-and-enums-in-swiftdata-models?ref=createwithswift.com) — Article · Topics: Foundation & Data Formats · Swift · SwiftData
  **NeKI brief:** SwiftData stores Codable structs and enums through generated persistence representations, which affects predicates, migrations, and queryability. The examples expose where convenient model types become opaque storage and when a normalized property is safer.
- [Tracking geometry changes in SwiftUI](https://swiftwithmajid.com/2024/08/13/tracking-geometry-changes-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses SwiftUI's geometry-change APIs to observe layout movement without a UIKit bridge. The focused callback is preferable to constantly rebuilding on preference changes, but geometry remains tied to the view's coordinate-space and layout timing.
- [GitHub repository](https://github.com/knotbin/memento?ref=createwithswift.com) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** It is important to highlight that the project is open source and you can follow its development on its GitHub repository.

## [Issue 24](https://www.createwithswift.com/weekly-newsletter-issue-24)

- Published: `2024-08-02T16:00:42.000Z`

**Topics:** Developer Community & Business · Graphics, Media & Games · macOS & AppKit · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Create with Swift - Napoli Meetup · From the community

**NeKI brief:** Routes readers to RealityView rendering across Apple platforms and Translation framework sessions in SwiftUI, with complementary DocC, mesh-gradient, and image-tiling reading. Use it to separate spatial content setup, language availability, documentation, and visual composition into focused follow-up topics.

**Selected links:**
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [Exploring SwiftUI: Animating MeshGradient on Text in iOS 18](https://www.rudrank.com/exploring-swiftui-animating-meshgradient-text-ios-18?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Rudrank experimented with the new MeshGradient released in iOS18. In this article he shows how to animate and mask it on a text.
- [How to Tile Images in SwiftUI](https://fatbobman.com/en/posts/how-to-tile-images-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a tiled image effect by controlling repeat geometry and clipping in SwiftUI. Useful for backgrounds and texture-like surfaces where repeatedly scaling one bitmap would lose the intended visual rhythm.
- [Checker](https://blog.viditb.com/action-centered-design?ref=createwithswift.com) — Article · Topics: Product Design · Swift
  **NeKI brief:** an article. This link is retained as a technical reading lead for Apple-platform development.
- [the interest form](https://airtable.com/appdaAgCSYdwA8wch/shruZ80n2BqwLHbO1?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Let us know if you are interested in participating by filling out the interest form!

## [Issue 23](https://www.createwithswift.com/weekly-newsletter-issue-23)

- Published: `2024-07-26T15:00:26.000Z`

**Topics:** Concurrency · Graphics, Media & Games · Maps & Location · Performance · Swift · SwiftUI

**Sections:** Published this week · Create with Swift - Napoli Meetup · From the community

**NeKI brief:** Curates SwiftUI time formatting, Sound Analysis for live buffers, and SF Symbol effects, alongside Xcode debugging and concurrency reading. It is a compact discovery point for turning sensor or media input into formatted feedback and semantic interface motion.

**Selected links:**
- [Using @DebugDescription in Xcode 16](https://digitalbunker.dev/debug-description-macro-xcode-16?ref=createwithswift.com) — Article · Topics: Developer Tools · Macros & Metaprogramming · Xcode
  **NeKI brief:** Aryaman shows you how to create clear and informative debug output for your custom types using both the CustomDebugStringConvertible protocol and @DebugDescription macro.
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [Create with Swift - Napoli Meetup](https://airtable.com/appdaAgCSYdwA8wch/shruZ80n2BqwLHbO1?ref=createwithswift.com) — Article · Topics: Developer Community & Business · Swift
  **NeKI brief:** Let us know if you are interested in participating by filling out the interest form!
- [Async await in Swift: The Full Toolkit](https://www.emergetools.com/blog/posts/swift-async-await-the-full-toolkit?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Jacob explains various concurrency tools available in Swift including both theoretical explanations and practical examples to demonstrate how and when to use them.
- [Customizing the appearance of symbol images in SwiftUI](https://nilcoalescing.com/blog/CustomizingTheAppearanceOfSymbolImagesInSwiftUI?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Demonstrates SwiftUI symbol rendering modes, palettes, and hierarchical styles. Useful for making SF Symbols communicate emphasis and state without exporting separate tinted assets.

## [Issue 22](https://www.createwithswift.com/weekly-newsletter-issue-22)

- Published: `2024-07-19T16:00:03.000Z`

**Topics:** Graphics, Media & Games · macOS & AppKit · Objective-C & Cocoa · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the community · Mindr

**NeKI brief:** Connects RealityKit particle emitters, ImageRenderer snapshots, and widget deep links with community guidance on scroll visibility and lazy containers. Use it when a SwiftUI feature needs both visual output and navigation context, while keeping rendering, list behavior, and destination state separate.

**Selected links:**
- [Blend Modes in SwiftUI](https://digitalbunker.dev/blend-modes-in-swiftui?ref=createwithswift.com) — Article · Topics: Developer Tools · Swift · SwiftUI
  **NeKI brief:** Aryaman explores the different blend modes available in SwiftUI, showing visual examples, explaining their purposes, and demonstrating how to implement them in SwiftUI.
- [List or LazyVStack: Choosing the Right Lazy Container in SwiftUI](https://fatbobman.com/en/posts/list-or-lazyvstack?ref=createwithswift.com) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** List and LazyVStack both defer row creation, but differ in recycling, platform behavior, system affordances, and measurement costs. The comparison gives a practical choice matrix instead of assuming one lazy container is universally faster.
- [Mastering ScrollView in SwiftUI. Scroll Visibility](https://swiftwithmajid.com/2024/07/16/mastering-scrollview-in-swiftui-scroll-visibility?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses onScrollTargetVisibilityChange and onScrollVisibilityChange to react to visible identifiers or individual view visibility. These APIs support lazy loading and playback policies, but visibility thresholds and scroll target configuration determine what counts as visible.
- [Why macOS Development is Perfect for Indie DevelopersLearn from the experiences of a successful macOS app developer and gain the confidence to dive into creating your own Mac applications.SwiftLeeAntoine van der Lee](https://www.avanderlee.com/swiftui/macos-development-powerful-utilities?ref=createwithswift.com) — Article · Topics: macOS & AppKit · Swift · SwiftUI
  **NeKI brief:** Describes macOS utility opportunities, lifecycle differences, and distribution considerations learned from shipping indie apps. It is useful for evaluating a Mac companion product where desktop capabilities can justify a separate target.

## [Issue 21](https://www.createwithswift.com/weekly-newsletter-issue-21)

- Published: `2024-07-12T15:17:02.000Z`

**Topics:** App Distribution & Store Operations · Graphics, Media & Games · Product Design · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the community · glur

**NeKI brief:** Uses Apple's new visionOS sample projects as a route into shared targets, volumes, particle emitters, and immersive media, then pairs spatial audio and hover effects with preview and scroll-phase workflows. Follow the selected links for concrete implementation rather than relying on the summary.

**Selected links:**
- [Using PreviewModifier to build a previewing environment](https://www.donnywals.com/using-previewmodifier-to-build-a-previewing-environment?ref=createwithswift.com) — Article · Topics: Dependency Injection · Swift · Xcode
  **NeKI brief:** Uses PreviewModifier to centralize mock-data setup and other reusable dependencies for richer Xcode preview environments.
- [Mastering ScrollView in SwiftUI. Scroll Phases](https://swiftwithmajid.com/2024/07/02/mastering-scrollview-in-swiftui-scroll-phases?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Uses scroll-phase callbacks to distinguish tracking, deceleration, and idle states in SwiftUI. That state machine supports responsive effects or deferred work, but expensive reactions should be gated so every phase update stays cheap.
- [Check if your app has a newer version on the App Store using Swift](https://www.polpiella.dev/newer-version-lookup?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Checking the App Store for a newer version compares the store's semantic version against the installed bundle version, then turns that result into an optional user prompt. The workflow must tolerate network failure and avoid interrupting normal launches.
- [available on GitHub](https://github.com/joogps/Glur?ref=createwithswift.com) — Source repository · Topics: Developer Tools · Swift
  **NeKI brief:** In the app description, the developer Johnny explains that a glur is a type of visual effect that adds a Gaussian blur and that's exactly what the glur app does. It applies a progressive blur to images, and you can adjust parameters such as radius, offset…

## [Issue 20](https://www.createwithswift.com/template-weekly-newsletter-issue-20)

- Published: `2024-07-05T15:00:56.000Z`

**Topics:** Apple Platform Ecosystem · Developer Community & Business · Graphics, Media & Games · Swift · SwiftUI · Testing

**Sections:** Published this week · From the community · Strolly

**NeKI brief:** Curates NavigationSplitView, Lock Screen widgets, gestures, and Swift Testing alongside macOS SwiftUI and custom picker reading. Use it to compare platform-adaptive navigation and system-managed widget surfaces with the test and interaction techniques needed to support them.

**Selected links:**
- [Mastering the Swift Testing Framework](https://fatbobman.com/en/posts/mastering-the-swift-testing-framework?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift · Testing
  **NeKI brief:** Swift Testing replaces XCTest's class-and-method conventions with traits, parameterized cases, and expression-based expectations. The walkthrough is valuable for mapping setup, discovery, and failure reporting onto a modern Swift-native test suite.
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Swift · SwiftUI
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.

## [Issue 19](https://www.createwithswift.com/template-weekly-newsletter-issue-19)

- Published: `2024-06-29T15:00:59.000Z`

**Topics:** Accessibility · Developer Community & Business · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the community · push

**NeKI brief:** Brings together SwiftUI multi-step animation, VoiceOver rotors, and TipKit eligibility with community GeometryReader and navigation-transition analysis. Useful for planning accessible, state-driven interface behavior while treating the Vision Pro regional expansion discussion as product context, not implementation guidance.

**Selected links:**
- [Mixing colors in SwiftUI and Xcode 16](https://www.donnywals.com/mixing-colors-in-swiftui-and-xcode-16?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI · Xcode
  **NeKI brief:** Introduces the SwiftUI color-mixing API available with Xcode 16 for blending a base color with another color on iOS 18 and macOS 15.
- [SwiftUI Hero Animations with NavigationTransition](https://peterfriese.dev/blog/2024/hero-animation?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift · SwiftUI
  **NeKI brief:** Recreates an App Store-style hero transition with SwiftUI's NavigationTransition APIs, tying source and destination identity to the animation. The example is a practical reference for coordinating navigation state with matched visual elements.
- [GeometryReader: Blessing or Curse?](https://fatbobman.com/en/posts/geometryreader-blessing-or-curse?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** GeometryReader expands to its proposal and reports container coordinates, which can create feedback loops or surprising flexible layouts. This analysis is a practical diagnostic for deciding when preference keys or custom Layout are safer.

## [Issue 18](https://www.createwithswift.com/weekly-newsletter-issue-18)

- Published: `2024-06-21T15:00:36.000Z`

**Topics:** App Distribution & Store Operations · Apple Platform Ecosystem · Combine & Reactive Programming · Developer Community & Business · Graphics, Media & Games · Swift

**Sections:** Published this week · From the community · Up Ahead

**NeKI brief:** Pairs Core Image conversion, dark and tinted app-icon preparation, and App Store marketing tools with community reading on TextRenderer and Translation. Use it to route from post-WWDC platform changes toward image pipelines, asset variants, localized text effects, or distribution work.

**Selected links:**
- [Creating Stunning Dynamic Text Effects with TextRender](https://fatbobman.com/en/posts/creating-stunning-dynamic-text-effects-with-textrender?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** TextRenderer exposes per-run layout and drawing so SwiftUI text can animate custom effects without replacing the text engine. The techniques help separate typographic measurement from visual decoration when diagnosing clipping or baseline drift.
- [Free, on-device translations with the Swift Translation API](https://www.polpiella.dev/swift-translation-api?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** Uses Apple's translation APIs from Swift to request and present translated content. Useful for designing language workflows that handle availability, user consent, and asynchronous translation results explicitly.
- [WWDC Notes](https://wwdcnotes.github.io/WWDCNotes/documentation/wwdcnotes/wwdc24?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **NeKI brief:** We are still looking into this year's WWDC which was jam-packed with exciting announcements and innovative new features and frameworks.
- [contributing](https://wwdcnotes.github.io/WWDCNotes/documentation/wwdcnotes/contributing?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Developer Tools · Swift
  **NeKI brief:** We are still looking into this year's WWDC which was jam-packed with exciting announcements and innovative new features and frameworks.
- [Use cases for self, Self and Self.self in Swift](https://nilcoalescing.com/blog/UseCasesForSelfInSwift?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Self, self, and Self.self refer to different type, instance, and metatype contexts in Swift. The examples are useful for diagnosing generic factory code and avoiding accidental dynamic dispatch or instance capture.

## [Issue 17](https://www.createwithswift.com/weekly-newsletter-issue-17)

- Published: `2024-06-14T15:15:32.000Z`

**Topics:** Apple Platform Ecosystem · Graphics, Media & Games · Swift · SwiftUI · Testing · UIKit

**Sections:** From the community · Small Choices, Big Impact: The Environmental Cost of Mobile Design Decisions · Creating overlays on a map in a SwiftUI app in iOS 26

**NeKI brief:** Collects early WWDC24 migration reading on Swift 6, SwiftUI, Swift Testing, Previewable, UIKit navigation, and Human Interface Guidelines. It is a conference-triage issue for identifying relevant release areas before validating API availability, behavior, and migration steps with Apple sources.

**Selected links:**
- [What is new in SwiftUI after WWDC 24](https://swiftwithmajid.com/2024/06/10/what-is-new-in-swiftui-after-wwdc24?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **NeKI brief:** Summarizes WWDC24 SwiftUI additions across scrolling, presentation, and layout, emphasizing incremental framework improvements. Use it as a routing map to focused API articles, then verify availability and behavior against the deployment target.
- [iOS 18: Notable UIKit Additions](https://swiftjectivec.com/iOS-18-Notable-UIKit-Additions?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift · UIKit
  **NeKI brief:** The iOS 18 UIKit survey identifies framework additions worth evaluating, while availability guards and deployment targets determine whether each can enter production code.
- [Getting started with Swift Testing](https://www.polpiella.dev/swift-testing?ref=createwithswift.com) — Article · Topics: Swift · Testing
  **NeKI brief:** Introduces Swift Testing in the Swift 6 toolchain, then maps representative XCTest cases to the macro-based test and expectation APIs.
- [@Previewable: Dynamic SwiftUI Previews Made Easy](https://www.avanderlee.com/swiftui/previewable-macro-usage-in-previews?ref=createwithswift.com) — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **NeKI brief:** Explains how @Previewable works in Xcode 16 and uses it to make SwiftUI previews interactive without adding preview-only state to production views.
- [What's new in Swift 6.0?](https://www.hackingwithswift.com/articles/269/whats-new-in-swift-6?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Surveys Swift 6 language and concurrency changes with migration-oriented examples. Useful as a release overview before selecting specific compiler diagnostics or APIs to adopt.
- [Using iOS 18’s new TabView with a sidebar](https://www.donnywals.com/using-ios-18s-new-tabview-with-a-sidebar?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Explains the iOS 18 TabView sidebar presentation and its navigation behavior. Useful for adapting tab navigation across compact and regular size classes without maintaining separate navigation models.

## [Issue 16](https://www.createwithswift.com/template-weekly-newsletter-issue-16)

- Published: `2024-06-07T15:00:34.000Z`

**Topics:** App Intents & System Surfaces · Developer Community & Business · Graphics, Media & Games · Swift · Swift Package Manager · SwiftUI

**Sections:** Published this week · From the community · Squircle

**NeKI brief:** Curates WWDC-week implementation reading around App Intents in SwiftUI, visionOS hover and button design, locale-aware Text formatting, and Metal shader parameters. Use it to choose a focused starting point across system actions, spatial UI, presentation, and graphics rather than as API documentation.

**Selected links:**
- [Swift Package Manager framework creation in Xcode](https://www.avanderlee.com/swift/creating-swift-package-manager-framework?ref=createwithswift.com) — Article · Topics: Swift · Swift Package Manager · Xcode
  **NeKI brief:** Creates a Swift package in Xcode and covers Package.swift configuration, platform requirements, dependencies, and local development-package workflows.
- [Kavsoft](https://www.youtube.com/@Kavsoft?ref=createwithswift.com) — Video · Topics: Swift
  **NeKI brief:** Kavsoft presents a clean and intuitive onboarding implementation that utilizes the same style as native iOS apps, making it both familiar and effective for users.
- [Bad practice: not using a ButtonStyle](https://www.swiftwithvincent.com/blog/bad-practice-not-using-a-buttonstyle?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Vincent explains the importance of using ButtonStyle to customize button appearances for code reusability and readability.

## [Issue 15](https://www.createwithswift.com/template-weekly-newsletter-issue-15)

- Published: `2024-05-31T15:00:03.000Z`

**Topics:** Accessibility · Developer Community & Business · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Speculative Spatial Canvas Updates · From the community

**NeKI brief:** Uses Apple Design Award finalists as a product-quality study set, directing developers to examine interaction, accessibility, and visual decisions in shipped apps rather than abstract design advice.

**Selected links:**
- [How to create custom @Environment values in SwiftUI](https://tanaschita.com/swiftui-custom-environment-values?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Defines custom SwiftUI environment keys and values for shared dependencies or configuration. Useful when a value should flow through a view tree while remaining overridable in previews and tests.
- [Jogo](https://www.avanderlee.com/swift/chatgpt-code-generation-prompts?ref=createwithswift.com) — Article · Topics: AI Development · Swift
  **NeKI brief:** Presents five prompt patterns for generating Swift code, then stresses supplying context, constraints, and tests so output can be reviewed. Useful as a practical checklist for making AI-assisted coding reproducible rather than speculative.
- [Speculative Spatial Canvas Updates](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Article · Topics: Graphics, Media & Games · Spatial Computing · Swift
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.
- [Scenes types in a SwiftUI Mac app](https://nilcoalescing.com/blog/ScenesTypesInASwiftUIMacApp?ref=createwithswift.com) — Article · Topics: macOS & AppKit · Swift · SwiftUI
  **NeKI brief:** Compares SwiftUI scene types for macOS applications, including windows, menus, and settings. Useful for choosing lifecycle and presentation boundaries before adding imperative AppKit plumbing.
- [Removing components from a Date in Swift](https://www.polpiella.dev/removing-information-from-a-date-in-swift?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Calendar and DateComponents can rebuild a Date while removing selected components, but timezone and calendar semantics remain part of the result. The article avoids brittle timestamp arithmetic and makes the intended civil-time transformation explicit.

## [Issue 14](https://www.createwithswift.com/weekly-newsletter-issue-14)

- Published: `2024-05-24T15:00:59.000Z`

**Topics:** Apple Platform Ecosystem · Developer Community & Business · Graphics, Media & Games · Product Design · Swift · SwiftUI

**Sections:** Published this week · From the community · Wins

**NeKI brief:** Covers the WWDC24 Apple Developer Forums refresh and engineer access, useful for teams planning how to ask reproducible platform questions and follow official answers during the conference cycle.

**Selected links:**
- [Programmatic navigation in SwiftUI with NavigationPath and navigationDestination](https://www.donnywals.com/programmatic-navigation-in-swiftui-with-navigationpath-and-navigationdestination?ref=createwithswift.com) — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **NeKI brief:** Builds programmatic navigation with NavigationPath and navigationDestination, keeping route state explicit and codable. Useful for deep links and multi-step flows that exceed direct NavigationLink composition.
- [Discovering app features with TipKit. Customizations.](https://swiftwithmajid.com/2024/05/21/discovering-app-features-with-tipkit-customizations?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Covers TipKit customization points for styling and presenting feature tips while retaining framework eligibility logic. Keep visual treatment aligned with the host UI; customization should clarify discovery rather than override persisted tip state.
- [Auto-convert JSON snake case to Swift camel case properties](https://nilcoalescing.com/blog/AutoConvertJsonSnakeCaseToSwiftCamelCaseProperties?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** JSONDecoder's convertFromSnakeCase strategy maps wire keys to Swift naming conventions, reducing repetitive CodingKeys while retaining explicit exceptions. The article is useful for auditing where automatic conversion changes names unexpectedly.

## [Issue 13](https://www.createwithswift.com/weekly-newsletter-issue-13)

- Published: `2024-05-17T15:00:52.000Z`

**Topics:** Accessibility · Concurrency · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the community · Classifier

**NeKI brief:** Centers Global Accessibility Awareness Day with inclusion-oriented developer reading, helping teams connect accessibility practice to ongoing product decisions, testing, and design review rather than a once-a-year compliance exercise.

**Selected links:**
- [Refactoring to TipKit from AppStorage and Custom Views in SwiftUI](https://swiftjectivec.com/Refactoring-TipKit-SwiftUI-From-Appstorage?ref=createwithswift.com) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Moving TipKit state out of AppStorage replaces custom persistence and presentation logic with framework-managed eligibility, but migration must preserve user-facing dismissal behavior.
- [How to decide between a Set and Array in Swift?](https://www.donnywals.com/how-to-decide-between-a-set-and-array-in-swift?ref=createwithswift.com) — Article · Topics: Performance · Swift
  **NeKI brief:** Array preserves order and duplicates while Set optimizes membership and uniqueness; choosing between them makes data invariants explicit instead of relying on incidental lookup behavior.
- [Discovering app features with TipKit. Basics.](https://swiftwithmajid.com/2024/05/07/discovering-app-features-with-tipkit-basics?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Introduces TipKit's basic Tip definition and presentation flow for teaching discoverable app features. The framework handles eligibility and persistence, so app code should describe the tip and avoid manually replaying dismissed education.

## [Issue 12](https://www.createwithswift.com/weekly-newsletter-issue-12)

- Published: `2024-05-10T15:00:28.000Z`

**Topics:** Developer Tools · Graphics, Media & Games · Localization · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Speculative Spatial Canvas · From the community

**NeKI brief:** Routes developers to Apple's Pathways resource collection and Figma templates, useful for finding structured learning material and design assets without treating either as a substitute for implementation guidance.

**Selected links:**
- [Speculative Spatial Canvas](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Tutorial · Topics: Product Design · Spatial Computing · Swift
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.
- [Creating Settings Screen in SwiftUI With AppStorage](https://holyswift.app/using-userdefaults-to-persist-in-swiftui?ref=createwithswift.com) — Article · Topics: Persistence & Synchronisation · Swift · SwiftUI
  **NeKI brief:** Leonardo discusses how to use the AppStorage property wrapper in SwiftUI to create a persistent user settings screen and include best practices for managing data efficiently.
- [How to localize plurals with Localizable.stringsdict files in iOS](https://tanaschita.com/ios-plurals-localization-strictdict?ref=createwithswift.com) — Article · Topics: Localization · Swift
  **NeKI brief:** Localizable.stringsdict handles plural variants through locale-aware rules. Follow it when maintaining older localization resources, avoiding concatenated fragments that fail in languages with different grammatical categories.
- [Using your Personal Voice (along with system and novelty voices) in an iOS app](https://bendodson.com/weblog/2024/04/03/using-your-personal-voice-in-an-ios-app?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Ben provides a comprehensive guide on how to use the AVSpeechSynthesizer to implement various voice options, including system, novelty, and the user's personal voice.
- [Inspectors in SwiftUI](https://swiftwithmajid.com/2024/04/30/inspectors-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Introduces SwiftUI inspectors as adaptive panels for editing or inspecting selected content on supported platforms. The pattern keeps secondary controls contextual, while size, presentation, and platform availability require graceful fallbacks.
- [design templates for Figma](https://www.figma.com/@apple?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** design templates for Figma. This link is retained as a technical reading lead for Apple-platform development.

## [Issue 11](https://www.createwithswift.com/weekly-newsletter-issue-11)

- Published: `2024-05-03T15:00:23.000Z`

**Topics:** Accessibility · Security & Privacy · Spatial Computing · Swift · Testing · Xcode

**Sections:** Published this week · Workshop: Designing User Experiences for Apple Vision Pro · From the community

**NeKI brief:** Highlights RealityKit visionOS sample apps for particle simulation and related spatial-development reading, giving developers concrete entry points for examining Apple's rendering, interaction, asset, and scene-management examples.

**Selected links:**
- [How to add a privacy manifest file to your app for required reason API usage?](https://www.donnywals.com/how-to-add-a-privacy-manifest-file-to-your-app-for-required-reason-api-usage?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Security & Privacy · Swift
  **NeKI brief:** A privacy manifest declares required-reason API use for review tooling, so entries must match actual calls and remain maintained as dependencies change.
- [Safely unwrap optional values in SwiftUI bindings](https://www.polpiella.dev/safely-unwrap-optional-value-in-swiftui-binding?ref=createwithswift.com) — Article · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** SwiftUI's Binding initializer can project an optional model value into a non-optional control only while the source exists. The pattern keeps editing code simple, but the view must define what happens when the optional becomes nil.
- [Xcode Bookmarks](https://useyourloaf.com/blog/xcode-bookmarks?ref=createwithswift.com) — Article · Topics: Swift · Xcode
  **NeKI brief:** Explains Xcode 15 bookmarks for retaining source annotations and saved search queries as navigable project references.
- [fully developed using the Swift](https://www.theverge.com/2024/4/30/24144183/arc-browser-windows-launch-features-availability?ref=createwithswift.com) — Article · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** On another interesting turn of events, the browser Arc, fully developed using the Swift language, released its Windows version this week. What makes it interesting is that the tools they used are fully open-source and available on GitHub. Why not take a look…
- [fully open-source and available on GitHub](https://github.com/thebrowsercompany/swift-winrt?ref=createwithswift.com) — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **NeKI brief:** On another interesting turn of events, the browser Arc, fully developed using the Swift language, released its Windows version this week. What makes it interesting is that the tools they used are fully open-source and available on GitHub. Why not take a look…

## [Issue 10](https://www.createwithswift.com/weekly-newsletter-issue-10)

- Published: `2024-04-26T15:00:27.000Z`

**Topics:** Graphics, Media & Games · Objective-C & Cocoa · Persistence & Synchronisation · Swift · SwiftData · SwiftUI

**Sections:** Published this week · Speculative Spatial Canvas · From the community

**NeKI brief:** Uses Apple's Let Loose event announcement as a product-platform watchpoint, helping developers separate hardware-event expectations from confirmed SDK changes, release notes, and later documentation.

**Selected links:**
- [Speculative Spatial Canvas](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Article · Topics: Spatial Computing · Swift
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.
- [Content margins in SwiftUI](https://swiftwithmajid.com/2024/04/23/content-margins-in-swiftui?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Explains SwiftUI content margins as a separate layout tool from the safe area, showing where margin modifiers place content and how that distinction affects edge-to-edge screens.

## [Issue 9](https://www.createwithswift.com/weekly-newsletter-issue-9)

- Published: `2024-04-19T15:00:58.000Z`

**Topics:** AI Development · App Distribution & Store Operations · Developer Community & Business · Graphics, Media & Games · Objective-C & Cocoa · Swift

**Sections:** Published this week · Workshop: Creating Apps for visionOS · From the community

**NeKI brief:** Combines Swift Heroes conference context with app-icon design discussion, directing readers toward community learning and visual product craft rather than presenting a single framework tutorial.

**Selected links:**
- [Bar Chart creation using Swift Charts](https://www.avanderlee.com/swift-charts/bar-chart-creation-using-swift-charts?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Builds a bar chart with Swift Charts by mapping model values to BarMark and configuring axes, labels, and styling. Useful as a concrete starting point for data-driven chart views.
- [Get started with StoreKit 2 for iOS](https://tanaschita.com/20231002-storekit-2-overview?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** StoreKit 2 product loading and purchases are introduced through async APIs and verified transactions. Follow it to separate entitlement state from paywall UI and to keep verification on the trusted path.
- [Workshop: Creating Apps for visionOS](https://www.eventbrite.it/e/creating-apps-for-visionos-tickets-859327330177?aff=oddtdtcreator&ref=createwithswift.com) — Tutorial · Topics: Spatial Computing · Swift
  **NeKI brief:** The one-day workshop will happen in Naples, Italy on the 25th of May and will only have 10 spots available.
- [look at the event page with the detailed program of the workshop](https://www.eventbrite.it/e/creating-apps-for-visionos-tickets-859327330177?ref=createwithswift.com) — Tutorial · Topics: Spatial Computing · Swift
  **NeKI brief:** If you want to know more about this opportunity, have a look at the event page with the detailed program of the workshop and answers to the most common questions.

## [Issue 8](https://www.createwithswift.com/weekly-newsletter-issue-8)

- Published: `2024-04-12T15:00:48.000Z`

**Topics:** App Services & Extensions · Graphics, Media & Games · Objective-C & Cocoa · Observation & State Management · Swift · SwiftUI

**Sections:** Published this week · From the community · Barcodes

**NeKI brief:** Prepares for WWDC24 with community attendance and event context, useful for organizing an announcement-review workflow before official sessions, documentation, sample code, and practical migration guidance become available.

**Selected links:**
- [Deep linking for local notifications in SwiftUI](https://swiftwithmajid.com/2024/04/09/deep-linking-for-local-notifications-in-swiftui?ref=createwithswift.com) — Article · Topics: App Services & Extensions · Navigation & Deep Linking · Swift
  **NeKI brief:** Connects local-notification payloads to SwiftUI navigation so a tap can open a specific feature or screen. The workflow separates notification delivery from route interpretation, which keeps deep links testable and avoids hard-coded presentation in handlers.
- [Getting Started With Observation Framework in SwiftUI](https://www.avanderlee.com/swiftui/identifiable-protocol-object-identifier?ref=createwithswift.com) — Tutorial · Topics: Observation & State Management · Swift · SwiftUI
  **NeKI brief:** Compares stable model identifiers with ObjectIdentifier-based identity in SwiftUI. Useful for understanding how ForEach diffing behaves and why identity must remain stable when rows are updated or reordered.
- [SwiftHeroes](https://swiftheroes.com/2024?ref=createwithswift.com) — Article · Topics: Apple Platform Ecosystem · Swift
  **NeKI brief:** Next week Flora Damiano will present “Crafting Better App Icons” at SwiftHeroes in Turin, Italy. She will share her process and insights on creating app icons for various Apple platforms.

## [Issue 7](https://www.createwithswift.com/weekly-newsletter-issue-7)

- Published: `2024-04-05T15:00:37.000Z`

**Topics:** Accessibility · Apple Platform Ecosystem · Graphics, Media & Games · Security & Privacy · Swift · SwiftUI

**Sections:** Published this week · From the community · Vinyls

**NeKI brief:** Follows WWDC special-event invitations and community preparation, serving as a planning snapshot for developers deciding whether in-person sessions, labs, and remote materials fit their learning goals.

**Selected links:**
- [How to avoid using AnyView in SwiftUI](https://tanaschita.com/swiftui-how-to-avoid-using-anyview?ref=createwithswift.com) — Article · Topics: Performance · Swift · SwiftUI
  **NeKI brief:** Shows alternatives to AnyView through generics, builders, and conditional composition. Useful for preserving static view types and avoiding type erasure where it would obscure layout or performance.
- [Identifiable protocol in SwiftUI explained with code examples](https://www.avanderlee.com/swiftui/identifiable-protocol-object-identifier?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Compares stable model identifiers with ObjectIdentifier-based identity in SwiftUI. Useful for understanding how ForEach diffing behaves and why identity must remain stable when rows are updated or reordered.

## [Issue 6](https://www.createwithswift.com/weekly-newsletter-issue-6)

- Published: `2024-03-29T16:00:49.000Z`

**Topics:** Apple Platform Ecosystem · Graphics, Media & Games · Maps & Location · Objective-C & Cocoa · Swift · SwiftUI

**Sections:** Published this week · Workshop: Creating Apps for visionOS · From the community

**NeKI brief:** Frames WWDC24 dates and participation logistics alongside developer resources, helping teams schedule announcement triage and learning time without mistaking event news for implementation documentation or current API commitments.

**Selected links:**
- [Building async button in SwiftUI](https://swiftwithmajid.com/2024/03/26/building-async-button-in-swiftui?ref=createwithswift.com) — Article · Topics: Concurrency · Swift · SwiftUI
  **NeKI brief:** Builds an async-aware Button abstraction around Swift concurrency, including in-flight state and completion behavior. It centralizes disabling and progress feedback, preventing duplicate taps while leaving cancellation and error presentation to the caller.
- [How to use Swift's logging API](https://tanaschita.com/swift-logging-api?ref=createwithswift.com) — Article · Topics: Persistence & Synchronisation · Security & Privacy · Swift
  **NeKI brief:** Uses Logger for structured Swift logging, separating privacy and subsystem decisions from ad-hoc print output so diagnostics remain filterable in production.
- [Building a searchable map with SwiftUI and MapKit](https://www.polpiella.dev/mapkit-and-swiftui-searchable-map?ref=createwithswift.com) — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **NeKI brief:** Builds a searchable map component with MapKit and SwiftUI's iOS 17 APIs, connecting query results to map annotations. Useful for prototyping location search while evaluating state flow, selection, and map camera updates.
- [Apple Developer](https://www.youtube.com/@AppleDeveloper/playlists?ref=createwithswift.com) — Video · Topics: AI Development · Swift
  **NeKI brief:** Records Apple DeveloperHello and welcome to the official Apple Developer YouTube channel.YouTube as a visual walkthrough relevant to Apple Platform Ecosystem and Graphics, Media & Games. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [Workshop: Creating Apps for visionOS](https://www.eventbrite.it/e/creating-apps-for-visionos-tickets-859327330177?aff=oddtdtcreator&ref=createwithswift.com) — Tutorial · Topics: Spatial Computing · Swift
  **NeKI brief:** The one-day workshop will happen in Naples, Italy on the 25th of May and will only have 10 spots available.
- [look at the event page with the detailed program of the workshop](https://www.eventbrite.it/e/creating-apps-for-visionos-tickets-859327330177?ref=createwithswift.com) — Tutorial · Topics: Spatial Computing · Swift
  **NeKI brief:** If you want to know more about this opportunity, have a look at the event page with the detailed program of the workshop and answers to the most common questions.

## [Issue 5](https://www.createwithswift.com/weekly-newsletter-issue-5)

- Published: `2024-03-22T16:00:01.000Z`

**Topics:** Accessibility · Developer Tools · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · Workshop: Creating Apps for visionOS · From the community

**NeKI brief:** Tracks the iOS 17.4.1 maintenance release and related platform updates, reminding developers to distinguish security or stability follow-up releases from feature-oriented SDK planning.

**Selected links:**
- [Optionals in Swift explained: 5 things you should know](https://www.avanderlee.com/swift/optionals-in-swift-explained-5-things-you-should-know?ref=createwithswift.com) — Article · Topics: Architecture · Swift · Testing
  **NeKI brief:** Walks through optional binding, map/flatMap, nil coalescing, and optional chaining with contrasting examples. Useful for choosing explicit failure handling instead of piling force unwraps into production code.
- [Global actors in Swift](https://swiftwithmajid.com/2024/03/12/global-actors-in-swift?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Explains global actors as a way to serialize access across multiple types, extending actor isolation beyond one instance. This is appropriate for shared domains such as UI state, but overuse can turn unrelated work into a needless serialization bottleneck.
- [Workshop: Creating Apps for visionOS](https://www.eventbrite.it/e/creating-apps-for-visionos-tickets-859327330177?aff=oddtdtcreator&ref=createwithswift.com) — Tutorial · Topics: Spatial Computing · Swift
  **NeKI brief:** The one-day workshop will happen in Naples, Italy on the 25th of May and will only have 10 spots available.
- [look at the event page with the detailed program of the workshop](https://www.eventbrite.it/e/creating-apps-for-visionos-tickets-859327330177?ref=createwithswift.com) — Tutorial · Topics: Spatial Computing · Swift
  **NeKI brief:** If you want to know more about this opportunity, have a look at the event page with the detailed program of the workshop and answers to the most common questions.

## [Issue 4 · 2024-03-15](https://www.createwithswift.com/weekly-newsletter-issue-4)

- Published: `2024-03-15T16:00:42.000Z`

**Topics:** App Distribution & Store Operations · Developer Community & Business · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the community · Focushaus

**NeKI brief:** Collects early Vision Pro review perspectives after one month of real-world use, useful for product teams evaluating spatial-computing assumptions, comfort, and practical adoption rather than API mechanics.

**Selected links:**
- [providing support for tracking expenses on Apple payment services](https://techcrunch.com/2024/03/06/apple-releases-a-new-api-to-fetch-transactions-from-apple-card-and-apple-cash?guccounter=2&ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Also, did you notice that Apple has been releasing updates in many of their services, APIs and technologies this month? From providing support for tracking expenses on Apple payment services with FinanceKit to updates to App Store Connect and also news about…
- [updates to App Store Connect](https://9to5mac.com/2024/03/05/apple-rolls-out-new-analytics-data-for-developers-through-app-store-connect?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Also, did you notice that Apple has been releasing updates in many of their services, APIs and technologies this month? From providing support for tracking expenses on Apple payment services with FinanceKit to updates to App Store Connect and also news about…
- [news about the next generation of CarPlay](https://www.macrumors.com/2024/03/13/apple-next-generation-carplay-recap?ref=createwithswift.com) — Article · Topics: App Distribution & Store Operations · Swift
  **NeKI brief:** Also, did you notice that Apple has been releasing updates in many of their services, APIs and technologies this month? From providing support for tracking expenses on Apple payment services with FinanceKit to updates to App Store Connect and also news about…
- [Everything you need to know about Swift 5.10](https://www.donnywals.com/everything-you-need-to-know-about-swift-5-10?ref=createwithswift.com) — Article · Topics: Concurrency · Swift
  **NeKI brief:** Surveys Swift 5.10 language and concurrency changes with practical migration context. Useful as a release overview when maintaining projects across compiler and SDK transitions.

## [Issue 3](https://www.createwithswift.com/weekly-newsletter-issue-3)

- Published: `2024-03-08T16:00:49.000Z`

**Topics:** Developer Tools · Graphics, Media & Games · Security & Privacy · Spatial Computing · Swift · Testing

**Sections:** Published this week · From the community · Mercury Weather

**NeKI brief:** Uses the iOS 17.4 release as a routing point for new system capabilities, including podcast transcription and platform changes, before teams decide which release features affect their apps.

**Selected links:**
- [released Swift 5.10](https://www.swift.org/blog/swift-5.10-released?ref=createwithswift.com) — Article · Topics: Swift · Testing · Xcode
  **NeKI brief:** Summarises What's new in Swift 5.10 for Swift. Use it to identify the relevant changes and follow its primary links before relying on version-sensitive details.
- [Tundsdev channel on YouTube](https://www.youtube.com/@tundsdev/videos?ref=createwithswift.com) — Video · Topics: Graphics, Media & Games · Swift · SwiftData
  **NeKI brief:** Lately, anytime someone asks us about how to start learning Swift Data the first thing that comes to mind is tundsdev YouTube channel.

## [Issue 2](https://www.createwithswift.com/weekly-newsletter-issue-2)

- Published: `2024-03-01T16:10:00.000Z`

**Topics:** Apple Platform Ecosystem · Graphics, Media & Games · Product Design · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the community · Splitscreen

**NeKI brief:** Connects the Swift 6 release schedule to developer discussion and current platform reading, offering a compact checkpoint for teams planning language adoption and concurrency-migration learning.

**Selected links:**
- [visionOS ornaments in SwiftUI](https://swiftwithmajid.com/2024/01/30/visionos-ornaments-in-swiftui?ref=createwithswift.com) — Article · Topics: Product Design · Swift · SwiftUI
  **NeKI brief:** Explains visionOS ornaments as system-integrated controls attached around a window or scene rather than ordinary content overlays. They provide platform-consistent utility, but app logic should not depend on ornament placement being identical elsewhere.
- [Extensions in Swift: How and when to use them](https://www.avanderlee.com/swift/extensions?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Shows extensions for grouping protocol conformances and related behavior while warning against hiding core state or creating oversized catch-all files. Useful for deciding when an extension improves cohesion versus scattering implementation.
- [post](https://forums.swift.org/t/swift-6-0-release-process/70220?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** post. This link is retained as a technical reading lead for Apple-platform development.
- [Mastering Model3D View](https://imaginaryinstitute.gumroad.com/l/speculative-spatial-design-canvas?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** This pivotal update introduces groundbreaking advancements to the Spatial Enablers Framework and the Spatial Computing Education Matrix, empowering you to unlock new immersive learning and design dimensions.

## [Issue 1](https://www.createwithswift.com/create-with-swift-newsletter-issue-1)

- Published: `2024-02-23T14:59:16.000Z`

**Topics:** Accessibility · Developer Community & Business · Graphics, Media & Games · Spatial Computing · Swift · SwiftUI

**Sections:** Published this week · From the Community · GlanceBar

**NeKI brief:** Launch issue of the redesigned newsletter, pairing Swift 6 release-process discussion with practical developer reading; useful for following language evolution while separating official roadmap signals from community interpretation.

**Selected links:**
- [Introducing SwiftUI on visionOS](https://swiftwithmajid.com/2024/01/23/introducing-swiftui-on-visionOS?ref=createwithswift.com) — Article · Topics: Swift · SwiftUI
  **NeKI brief:** Maps SwiftUI scene and layout concepts onto visionOS, where windows and spatial presentation differ from iPhone screens. Start with platform scenes and ornaments, keeping content adaptive instead of assuming a single rectangular viewport.
- [Show interest](https://airtable.com/appdaAgCSYdwA8wch/pagdvF6N67x9wYCHu/form?ref=createwithswift.com) — Article · Topics: Swift
  **NeKI brief:** Show interest. This link is retained as a technical reading lead for Apple-platform development.
