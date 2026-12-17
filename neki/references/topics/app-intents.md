# App Intents & System Surfaces

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** App Intents, App Shortcuts, Siri, Spotlight, widgets, controls, and related system surfaces.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **155**

## Direct-source reading

- [The evolution of Siri integration on iOS](https://nilcoalescing.com/blog/TheEvolutionOfSiriIntegrationOnIOS) — Nil Coalescing · article catalogue
  **Published:** `2026-12-17`
  **NeKI brief:** Traces the path from SiriKit domains and donated shortcuts through App Intents, App Shortcuts and schemas. Explains how the Siri AI developer preview adds tool intents, Spotlight-indexed entities and app skills, with different deployment constraints from existing integrations.
- [Finally, Apple Frees us from Domains | Swiftjective-C](https://swiftjectivec.com/Finally-Apple-Frees-us-from-Domains) — Swiftjective-C · article catalogue
  **Published:** `2026-11-04T00:00:00-06:00`
  **NeKI brief:** Uses a coaching app to illustrate the Siri AI developer preview's move beyond predefined domains. The example pairs custom App Intents with a Markdown App Skill that explains when to combine actions and ask follow-up questions.
- [Build Siri experiences across apps, Part 2: Content Transfer | Sarunw](https://sarunw.com/posts/build-siri-experiences-across-apps-part-2-content-transfer) — Sarunw · article catalogue
  **Published:** `2026-09-21`
  **NeKI brief:** Extends onscreen App Entity awareness into cross-app content transfer through Transferable and IntentValueRepresentation. The receiving app decides whether shared content identifies an existing entity or should become a new one.
- [Build Siri experiences across apps, Part 1: Onscreen Awareness | Sarunw](https://sarunw.com/posts/build-siri-experiences-across-apps-part-1-onscreen-awareness) — Sarunw · article catalogue
  **Published:** `2026-09-20`
  **NeKI brief:** Shows how to associate visible SwiftUI content with App Entities through NSUserActivity or view annotations, allowing Siri to resolve phrases such as 'this' against what the user currently sees.
- [Build intelligent Siri experiences, Part 2: Actions | Sarunw](https://sarunw.com/posts/build-intelligent-siri-experiences-part-2-actions) — Sarunw · article catalogue
  **Published:** `2026-09-17`
  **NeKI brief:** Connects app actions to Siri through assistant schemas, showing how App Intents conform to schema-defined intents and how supported domains determine which actions the system can understand and invoke.
- [Build intelligent Siri experiences, Part 1: App Entities | Sarunw](https://sarunw.com/posts/build-intelligent-siri-experiences-with-app-schemas) — Sarunw · article catalogue
  **Published:** `2026-09-16`
  **NeKI brief:** Introduces assistant schemas and App Entities for Siri, covering content contribution, entity resolution, searchable indexing, and the limits that determine which in-app concepts can participate in system experiences.
- [iOS 10 by Tutorials: 11 Chapters Now Available! | Kodeco](https://www.kodeco.com/946-ios-10-by-tutorials-11-chapters-now-available) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Publication update for an early-access iOS 10 book, identifying new coverage of Xcode 8 editor extensions, SiriKit, and speech recognition rather than presenting a standalone tutorial.
- [Siri Shortcuts Tutorial in iOS 12 | Kodeco](https://www.kodeco.com/6462-siri-shortcuts-tutorial-in-ios-12) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds Siri Shortcuts around user activities and suggested actions. Useful for exposing repeatable app workflows to the system without inventing a separate voice-command parser.
- [SiriKit Tutorial for iOS | Kodeco](https://www.kodeco.com/600-sirikit-tutorial-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Implements a SiriKit intent workflow for an iOS capability. Useful for mapping a voice request through resolution, confirmation, handling, and application-specific execution.
- [Speech Recognition Tutorial for iOS | Kodeco](https://www.kodeco.com/573-speech-recognition-tutorial-for-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Implements speech recognition from audio input and presents transcribed results. Useful for modeling permissions, audio capture, recognition lifecycle, and UI feedback as separate states.
- [iOS 10: Handling Interactions with SiriKit | Kodeco](https://www.kodeco.com/4998-ios-10-handling-interactions-with-sirikit) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Handles SiriKit intent interactions from resolution through confirmation and app execution. Useful for understanding the conversational lifecycle that sits between a spoken request and an app action.
- [iOS 10: Creating a SiriKit UI Extension | Kodeco](https://www.kodeco.com/4987-ios-10-creating-a-sirikit-ui-extension) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a SiriKit UI extension to present custom visual information during an intent interaction. Useful for separating the extension's constrained presentation role from the main app's execution and data ownership.
- [iOS 10: SiriKit Resolution & Confirmation | Kodeco](https://www.kodeco.com/4986-ios-10-sirikit-resolution-confirmation) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains SiriKit's resolution and confirmation phases for disambiguating an intent before execution. Useful for modeling user input that is incomplete or ambiguous without making a destructive guess in the main application flow.
- [iOS 10: Creating a SiriKit Extension | Kodeco](https://www.kodeco.com/4984-ios-10-creating-a-sirikit-extension) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Creates a SiriKit extension and connects intent handling to an app capability. Useful for mapping the required target configuration and handler responsibilities before implementing a voice-driven feature's business logic.
- [Interactive Widgets With SwiftUI | Kodeco](https://www.kodeco.com/43771410-interactive-widgets-with-swiftui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds interactive WidgetKit controls with App Intents, shared app data, timeline updates, and animation constraints. Useful for distinguishing an immediate widget action from timeline-driven refresh, and for keeping widget state synchronized with the containing app.
- [Introducing iOS 9 Search APIs | Kodeco](https://www.kodeco.com/3357-introducing-ios-9-search-apis) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces iOS search APIs for surfacing app content outside the app. Useful for recognizing the indexing and deep-link responsibilities needed when a system search result must reopen a stable piece of application state.
- [Set Up Core Spotlight with Core Data: Getting Started | Kodeco](https://www.kodeco.com/26871651-set-up-core-spotlight-with-core-data-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Indexes Core Data records in Core Spotlight so users can find app content through system search. Follow it when mapping persistent identity, searchable metadata, and reindexing behavior across updates.
- [Building an iOS App like Siri | Kodeco](https://www.kodeco.com/2422-building-an-ios-app-like-siri) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A Siri-style app combines speech recognition, audio capture and response presentation. Follow it to separate microphone permissions, recognition callbacks and conversational state, where interruptions and partial results are normal.
- [How to Make a Narrated Book Using AVSpeechSynthesizer in iOS 7 | Kodeco](https://www.kodeco.com/2411-how-to-make-a-narrated-book-using-avspeechsynthesizer-in-ios-7) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** AVSpeechSynthesizer turns text into spoken output while exposing utterance timing and voice selection. Follow it to separate narration scheduling from UI, and to account for interruption and accessibility interactions with other audio.
- [SwiftUI Charts for WidgetKit | Kodeco](https://www.kodeco.com/20591515-swiftui-charts-for-widgetkit) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Combines SwiftUI chart views with WidgetKit timelines to show compact data on the Home Screen. It clarifies the constraints of widget refresh and rendering, which differ from a continuously interactive in-app chart.
- [iOS 9 App Search Tutorial: Introduction to App Search | Kodeco](https://www.kodeco.com/1544-ios-9-app-search-tutorial-introduction-to-app-search) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Indexes app content through NSUserActivity, Core Spotlight, and web markup, then opens and removes searchable records. Useful for treating search integration as a lifecycle problem: publish identifiers, handle deep links, and revoke stale content consistently.
- [iOS 27, Your App, and Siri | Swiftjective-C](https://swiftjectivec.com/Siri-AI-for-iOS027) — Swiftjective-C · article catalogue
  **Published:** `2026-06-15T00:00:00-05:00`
  **NeKI brief:** Frames Siri AI changes in iOS 27 around the APIs an app can adopt, helping separate actionable integration work from speculative assistant behavior.
- [WWDC 2026: My predictions and wishes](https://www.avanderlee.com/wwdc/wwdc-2026-my-predictions-and-wishes) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-06-02T08:36:35+00:00`
  **NeKI brief:** Previews possible WWDC directions around Xcode agentic development, App Store Connect MCP, App Intents, and official agent tooling. Use it as a hypothesis checklist before validating announced capabilities in primary Apple sessions.
- [Create an Interactive Snippet Shortcut using App Intents | Swiftjective-C](https://swiftjectivec.com/Create-Interactive-Snippet-Shortcut-in-AppIntents) — Swiftjective-C · article catalogue
  **Published:** `2025-09-20T00:00:00-05:00`
  **NeKI brief:** Builds an interactive App Intent snippet that returns a next choice, showing how Shortcut actions can remain conversational instead of ending at a static result.
- [Open Intent in iOS 26 | Swiftjective-C](https://swiftjectivec.com/Open-Intent-Additions-iOS26-In-AppIntents) — Swiftjective-C · article catalogue
  **Published:** `2025-08-19T00:00:00-05:00`
  **NeKI brief:** Uses iOS 26 OpenIntent additions to expose an existing intent in-app, avoiding a second presentation path with subtly divergent parameters or validation.
- [Core Spotlight integration for Spotlight and internal app search](https://nilcoalescing.com/blog/CoreSpotlightIntegration) — Nil Coalescing · article catalogue
  **Published:** `2025-08-11`
  **NeKI brief:** Shows using a shared Core Spotlight index to expose app content to system Spotlight and internal search. Useful for designing one indexing pipeline with searchable attributes, stable identifiers, updates, and deletion handling across both search surfaces.
- [Donate content to Spotlight and open it using NSUserActivity](https://www.createwithswift.com/donate-content-to-spotlight-and-open-it-using-nsuseractivity) — Create with Swift · article catalogue
  **Published:** `2025-06-10T13:03:58.000Z`
  **NeKI brief:** Shows donating app content to Spotlight with NSUserActivity and reopening that content through the activity's identifier. Follow it when designing indexed deep links, keeping stable identifiers and restoration state separate from view presentation.
- [Integrating App Intents with Control Action](https://www.createwithswift.com/integrating-app-intents-with-control-action) — Create with Swift · article catalogue
  **Published:** `2025-05-29T13:00:24.000Z`
  **NeKI brief:** Shows how to expose an app operation through App Intents and Control Action for system surfaces. Use it when connecting an app's domain action to Control Center or other integrations while keeping intent parameters, authorization, and state updates explicit.
- [The re-emergence of sound interfaces with Siri and Artificial Intelligence](https://www.createwithswift.com/the-re-emergence-of-sound-interfaces-with-siri-and-artificial-intelligence) — Create with Swift · article catalogue
  **Published:** `2025-05-22T13:14:23.000Z`
  **NeKI brief:** Examines voice and sound interfaces around Siri and AI, highlighting when audio feedback complements rather than replaces visual confirmation for users.
- [Customizing an App Intent](https://www.createwithswift.com/customizing-an-app-intent) — Create with Swift · article catalogue
  **Published:** `2025-05-13T13:00:15.000Z`
  **NeKI brief:** Shows how to customize App Intents with parameters and dialogs in SwiftUI apps. Use it when exposing app actions to system surfaces while keeping user input and confirmation meaningful.
- [Creating an Intent using AppIntent and AppEnum protocols](https://www.createwithswift.com/creating-an-intent-using-appintent-and-appenum-protocols) — Create with Swift · article catalogue
  **Published:** `2025-05-06T13:02:34.000Z`
  **NeKI brief:** Builds an AppIntent with AppEnum parameters, showing how typed choices make Shortcuts configuration safer than arbitrary strings and improve discoverability.
- [Make your app content show on Spotlight](https://www.createwithswift.com/make-your-app-content-show-on-spotlight) — Create with Swift · article catalogue
  **Published:** `2025-04-11T13:03:01.000Z`
  **NeKI brief:** Shows how to index app content so it appears in Spotlight, using Apple system search integration and searchable identifiers. Follow it when exposing meaningful records beyond the app while planning updates, deletion, privacy, and deep-link behavior.
- [Integrating the Search Intent using Assistant Schemas](https://www.createwithswift.com/integrating-the-search-intent-using-assistant-schemas) — Create with Swift · article catalogue
  **Published:** `2025-03-28T14:00:00.000Z`
  **NeKI brief:** Shows exposing an app's search capability through an Assistant Schema and App Intent. Follow it when connecting existing search logic to system surfaces while keeping intent parameters and domain behavior aligned.
- [Performing your app actions with Siri through App Shortcuts Provider](https://www.createwithswift.com/performing-your-app-actions-with-siri-through-app-shortcuts-provider) — Create with Swift · article catalogue
  **Published:** `2025-03-18T14:00:04.000Z`
  **NeKI brief:** Registers app actions through AppShortcutsProvider, exposing typed intents to Siri and Shortcuts with discoverable phrases and predictable parameter resolution.
- [Creating App Intents using Assistant Schemas](https://www.createwithswift.com/creating-app-intents-using-assistant-schemas) — Create with Swift · article catalogue
  **Published:** `2025-03-07T14:08:58.000Z`
  **NeKI brief:** Uses @AssistantSchema to declare App Intents that can integrate with system and Apple Intelligence experiences. Follow it when deciding how intent parameters and metadata should expose an existing feature without duplicating business logic.
- [Take on Apple Intelligence at Unwrap Live 2025 – Hacking with Swift](https://www.hackingwithswift.com/articles/274/take-on-apple-intelligence-at-unwrap-live-2025) — Hacking with Swift articles · article catalogue
  **Published:** `2025-01-09T12:14:22+00:00`
  **NeKI brief:** Summarizes Unwrap Live material on App Intents, Image Playground, and Apple Intelligence app integration. Use it as an event-oriented route into feature possibilities, then validate platform availability and entitlement requirements in Apple documentation.
- [Exploring Apple Intelligence: Talking with Siri](https://www.createwithswift.com/exploring-apple-intelligence-talking-with-siri) — Create with Swift · article catalogue
  **Published:** `2024-11-15T14:28:23.000Z`
  **NeKI brief:** Explores the redesigned Siri experience and extending app features into Siri interactions. Follow it when mapping conversational entry points to App Intents while preserving clear, non-conversational fallbacks inside the app.
- [Using App Intents in a SwiftUI app](https://www.createwithswift.com/using-app-intents-swiftui-app) — Create with Swift · article catalogue
  **Published:** `2024-06-04T13:45:38.000Z`
  **NeKI brief:** Integrates App Intents with SwiftUI actions and entities so app capabilities become available to Shortcuts and system surfaces. Useful for designing discoverability alongside the view feature itself.
- [Creating an interactive widget with SwiftUI](https://www.createwithswift.com/creating-interactive-widget-swiftui) — Create with Swift · article catalogue
  **Published:** `2024-05-28T13:12:14.000Z`
  **NeKI brief:** Builds an interactive SwiftUI widget, routing lightweight App Intent actions through WidgetKit instead of launching the host app.
- [Getting Started With App Intents](https://useyourloaf.com/blog/getting-started-with-app-intents) — Use Your Loaf · article catalogue
  **Published:** `2024-01-29T13:26:13+00:00`
  **NeKI brief:** Introduces App Intents as Swift-defined actions and entities that feed Shortcuts, Siri, Spotlight, widgets, and the Action button. It recommends a small set of self-contained high-value shortcuts and explains where parameters and custom UI fit.
- [App Intent driven development in Swift and SwiftUI - SwiftLee](https://www.avanderlee.com/swift/app-intent-driven-development) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-09-19T07:44:37+00:00`
  **NeKI brief:** Treats App Intents as a design input rather than an afterthought, modeling app actions and entities so Siri, Shortcuts, and Spotlight can invoke them. The examples connect intent definitions to SwiftUI app behavior and discoverability.
- [The Machine Learning Landscape on iOS | Swiftjective-C](https://swiftjectivec.com/Machine-Learning-on-iOS-API-Surface-Area) — Swiftjective-C · article catalogue
  **Published:** `2023-07-26T00:00:00-05:00`
  **NeKI brief:** Surveys the breadth of iOS machine-learning APIs beyond Core ML, framing the platform as a large selection surface. Use it to identify candidate frameworks before narrowing a feature to Vision, Natural Language, Create ML, or related tools.
- [App Intents Spotlight integration using Shortcuts - SwiftLee](https://www.avanderlee.com/swiftui/app-intents-spotlight-integration-using-shortcuts) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-07-05T08:15:59+00:00`
  **NeKI brief:** Connects App Intents to Spotlight and Shortcuts by defining discoverable actions and entities. Useful for designing intent parameters and donation behavior so app capabilities become searchable system actions.
- [Create an Interactive Widget Using App Intents | Swiftjective-C](https://swiftjectivec.com/Snip-Create-A-Basic-Interactive-Widget-Using-App-Intent-Button) — Swiftjective-C · article catalogue
  **Published:** `2023-07-02T00:00:00-05:00`
  **NeKI brief:** An App Intent button gives a widget a direct system-routed action, requiring a compact intent model and a clear distinction between mutation and presentation.
- [Create a Basic Shortcut using App Intents | Swiftjective-C](https://swiftjectivec.com/Snip-Create-A-Basic-App-Intent) — Swiftjective-C · article catalogue
  **Published:** `2022-11-30T00:00:00-06:00`
  **NeKI brief:** Builds a minimal App Intent and Shortcut entry point, giving a focused starting pattern before adding entities, parameters, or richer interactive snippet output.
- [Ask Apple 2022 Q&A Related on Core Data (Part 2)](https://fatbobman.com/en/posts/core-data-of-ask-apple-2022-2) — Fatbobman · article catalogue
  **Published:** `2022-10-24T00:12:00.000Z`
  **NeKI brief:** Ask Apple Core Data answers address practical concurrency and persistence questions that surface beyond introductory samples. Follow it to compare an app's context rules with documented framework-team reasoning.
- [Mastering Dynamic Island in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2022/09/28/mastering-dynamic-island-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2022-09-28T00:00:00+00:00`
  **NeKI brief:** Covers Dynamic Island presentation with SwiftUI and ActivityKit. Use it when a Live Activity needs compact, expanded, and minimal representations.
- [Implementing iOS Notes' Document Scanning Feature with Apple's Official API](https://fatbobman.com/en/posts/docscaner) — Fatbobman · article catalogue
  **Published:** `2021-11-10T00:20:00.000Z`
  **NeKI brief:** A document-scanner implementation combines VisionKit capture with image processing and persistence boundaries. Follow it when evaluating where camera UI ends and app-owned recognition or storage begins.
- [Showcasing Core Data in Applications with Spotlight](https://fatbobman.com/en/posts/spotlight) — Fatbobman · article catalogue
  **Published:** `2021-09-22T07:00:00.000Z`
  **NeKI brief:** Spotlight integration exposes app content through searchable identifiers and metadata, with indexing lifecycle separate from UI navigation. Follow it when designing deep-link restoration from a system search result.
- [Creating a Siri Shortcut | Swiftjective-C](https://swiftjectivec.com/Create-A-Siri-Shortcut) — Swiftjective-C · article catalogue
  **Published:** `2021-03-17T00:00:00-05:00`
  **NeKI brief:** A Siri Shortcut wraps an app capability in an intent that Shortcuts can invoke, requiring a compact parameter model and deterministic execution.
- [Spotlight Search using NSUserActivity | Swiftjective-C](https://swiftjectivec.com/Spotlight-Search-User-Activity) — Swiftjective-C · article catalogue
  **Published:** `2021-01-01T00:00:00-06:00`
  **NeKI brief:** NSUserActivity exposes app content to Spotlight and continuation, requiring stable identifiers and restoration logic when the system reopens a result.
- [Spotlight search using Core Spotlight | Swiftjective-C](https://swiftjectivec.com/Spotlight-Search-Core-Spotlight) — Swiftjective-C · article catalogue
  **Published:** `2021-01-01T00:00:00-06:00`
  **NeKI brief:** Core Spotlight indexes searchable app items with metadata, enabling system discovery while requiring index updates and a deep-link route for each result.
- [Showing Maps in Widgets](https://useyourloaf.com/blog/showing-maps-in-widgets) — Use Your Loaf · article catalogue
  **Published:** `2020-12-07T12:56:19+00:00`
  **NeKI brief:** Explains rendering map snapshots for widgets instead of embedding an interactive map view. Snapshot generation preserves widget performance and policy constraints, but freshness and annotation fidelity depend on when the timeline is built.
- [WidgetKit for iOS - Getting Started](https://useyourloaf.com/blog/widgetkit-for-ios-getting-started) — Use Your Loaf · article catalogue
  **Published:** `2020-11-23T12:49:48+00:00`
  **NeKI brief:** Introduces WidgetKit timelines, entries, and providers for presenting glanceable data outside the app. Timeline refresh is system scheduled, so widgets must render from cached state and tolerate delayed updates.
- [NSUserActivity with SwiftUI - The SwiftUI Lab](https://swiftui-lab.com/nsuseractivity-with-swiftui) — SwiftUI Lab · article catalogue
  **Published:** `2020-09-10T13:21:23+00:00`
  **NeKI brief:** Uses NSUserActivity with SwiftUI for restoration, handoff, and system integration. Use it when an app state must be represented as an activity rather than an internal navigation detail.
- [Adding your app’s content to Spotlight – Donny Wals](https://www.donnywals.com/adding-your-apps-content-to-spotlight) — Donny Wals · article catalogue
  **Published:** `2020-03-23T10:05:21+00:00`
  **NeKI brief:** Core Spotlight and user activities expose app content to system search, requiring stable identifiers and deep-link restoration when a user opens a result.
- [if let: How not to use it | Sarunw](https://sarunw.com/posts/if-let-how-not-to-use-it) — Sarunw · article catalogue
  **Published:** `2019-11-02`
  **NeKI brief:** Questions optional binding used only as a disguised Boolean test and favors control flow that exposes the real intent. The contrast is useful when reviewing Swift code that unwraps a value even though its payload is never needed.
- [Implementing Siri support using NSUserActivity, intents and shortcuts - SwiftLee](https://www.avanderlee.com/swift/siri-support-nsuseractivity) — Antoine van der Lee articles · article catalogue
  **Published:** `2018-12-04T07:59:50+00:00`
  **NeKI brief:** Implements Siri entry points with NSUserActivity, shortcut donation, and handling an incoming activity, avoiding the heavier Intents extension for a simple deep-link flow. Useful for exposing app navigation and actions to Siri predictions.
- [Privacy Settings in iOS 10](https://useyourloaf.com/blog/privacy-settings-in-ios-10) — Use Your Loaf · article catalogue
  **Published:** `2016-07-04T12:52:20+01:00`
  **NeKI brief:** Explains iOS privacy permission settings and the distinction between requesting access and handling denial. Product flows need a recovery path to Settings without assuming a prompt can be shown again.
- [Edit distance and edit steps | Dave DeLong](https://davedelong.com/blog/2015/12/01/edit-distance-and-edit-steps) — Dave DeLong · article catalogue
  **Published:** `2015-12-01T00:00:00+00:00`
  **NeKI brief:** Edit distance quantifies how many insertions, deletions and replacements transform one sequence into another. Use it for fuzzy matching with a defined cost model, measuring performance before applying it to large user-facing datasets.
- [iOS 5 apple event](https://useyourloaf.com/blog/ios-5-apple-event) — Use Your Loaf · article catalogue
  **Published:** `2011-10-04T19:51:00+00:00`
  **NeKI brief:** Links an Apple event as historical platform context. It may explain legacy feature timing, but current technical claims must be verified from documentation.
- [User interface strings in Cocoa | Cocoa with Love](https://www.cocoawithlove.com/2011/04/user-interface-strings-in-cocoa.html) — Cocoa with Love · article catalogue
  **Published:** `2011-04-05`
  **NeKI brief:** Centralizing Cocoa UI strings makes localization an explicit resource lookup, but format placeholders and fallback behavior must remain consistent across languages.
- [Building configurable widgets with WidgetKit and SwiftUI](https://tanaschita.com/widgetkit-configurable-widgets-swiftui) — Tanaschita · article catalogue
  **NeKI brief:** Builds a configurable widget as a data flow: an AppIntent exposes an AppEnum or dynamic options, WidgetKit stores the selection, the provider receives it, and the SwiftUI entry renders the chosen value. Follow it when widget configuration must reflect app data.
- [Building widgets with WidgetKit and SwiftUI](https://tanaschita.com/widgetkit-building-widgets-with-swiftui) — Tanaschita · article catalogue
  **NeKI brief:** Walks through the WidgetKit extension boundary, timeline provider, entry rendering, deep-linking, interactive controls, shared storage, and timeline reloads. The useful decision is to keep widgets glanceable and schedule data explicitly instead of treating them as miniature app screens.
- [WWDC26 Recap: Siri Grows Up, Apple Intelligence Goes Everywhere, and Agents Move into Xcode](https://martiancraft.com/blog/2026/06/wwdc-26-recap-siri-grows-up-apple-intelligence-goes-everywhere-and-agents-move-Into-xcode) — MartianCraft · article catalogue
  **NeKI brief:** Summarizes WWDC26 changes across Siri, Apple Intelligence, and agentic Xcode workflows, connecting platform announcements to practical development consequences. Use it as a map of topics to verify in the corresponding Apple sessions and documentation.
- [MartianCraft on WWDC26: What Caught Our Eye](https://martiancraft.com/blog/2026/06/mc-on-wwdc26) — MartianCraft · article catalogue
  **NeKI brief:** Collects MartianCraft's WWDC26 implementation observations, including SwiftData and design changes that can be easy to miss in keynote coverage. It helps prioritize follow-up experiments while keeping the team's perspective separate from Apple API guidance.
- [What we are looking forward to from WWDC 26](https://martiancraft.com/blog/2026/06/looking-forward-to-wwdc-26) — MartianCraft · article catalogue
  **NeKI brief:** Records pre-WWDC expectations that a more capable Siri and App Intents orchestration could make cross-app actions a major developer surface. Use it as historical context for comparing predictions with the eventual platform direction.
- [What Excites Us About 2026: A MartianCraft Perspective on the Future of iOS Development](https://martiancraft.com/blog/2026/02/what-excites-us-about-2026) — MartianCraft · article catalogue
  **NeKI brief:** Highlights Apple Intelligence, Siri, and Claude Code or other LLM agents alongside platform design changes. Use it as a forward-looking shortlist of AI-related Apple development themes, not as authoritative capability documentation.
- [What We’re Still Talking About from WWDC 2025: Real Tools, Real Problems](https://martiancraft.com/blog/2025/06/wwdc-real-tools) — MartianCraft · article catalogue
  **NeKI brief:** Reflects on WWDC25 tooling through concrete engineering questions: whether Xcode's AI assistance is trustworthy, how Liquid Glass affects design systems, and what smarter Spotlight means for app integration. It is a useful agenda for hands-on validation.
- [Using the Apple TV Siri Remote with Xcode tvOS Simulator](https://martiancraft.com/blog/2016/04/tv-remote) — MartianCraft · article catalogue
  **NeKI brief:** Connect a Siri Remote to the tvOS Simulator to exercise focus and remote input while debugging without a tethered device. Simulator interaction should still be checked against hardware, but it shortens the feedback loop for navigation behavior.
- [What is the Apple Watch good for?](https://martiancraft.com/blog/2016/04/apple-watch-good) — MartianCraft · article catalogue
  **NeKI brief:** Richard Turton takes his turn at defining what makes a good watch app. There’s been a few of these posts now and there’s definitely a consensus in the conclusions and yet still my watch remains virtually unused for anything other than the core functionality…
- [The Force Quit Fallacy](https://martiancraft.com/blog/2016/02/force-quit-2) — MartianCraft · article catalogue
  **NeKI brief:** iOS normally suspends backgrounded apps without executing code, so removing them from the switcher rarely improves battery life and makes relaunch costlier. Force-quit only to recover a misbehaving app; let the system reclaim suspended processes.

## Newsletter and related leads

- [Quite Handy](https://quitehandy.app/) — iOS Dev Tools · iOS Dev Tools: Appbooks, SwiftUI HIG Skill, iOS App Icon Generator, Git Pushups — Article · Topics: App Intents & System Surfaces · Combine & Reactive Programming · Developer Tools
  **Published:** `2026-12-17T17:30:42.077Z`
  **NeKI brief:** Combines local screen markup with color sampling, contrast checks, OCR and captures on macOS. Its public guide explains keyboard triggers for drawing and spotlighting interface details during a review.
- [December 2026 — Hello Developer](https://developer.apple.com/hello/december26) — iOS Dev Weekly · Issue 780 — Article · Topics: App Distribution & Store Operations · App Intents & System Surfaces · Developer Community & Business
  **Published:** `11th December 2026`
  **NeKI brief:** Routes to Apple's December developer news, including the App Store Award winners, Touch on Mac Group Lab replays, and a community profile of Yang Xu.
- [Finally, Apple Frees us from Domains](https://go.peterfriese.dev/swift-finally-apple-frees-us-from-domains?s=web&t=ext) — Not only Swift · Issue 110 — Article · Topics: AI Development · App Intents & System Surfaces · Developer Community & Business
  **Published:** `2026-11-10`
  **NeKI brief:** Explains why the Siri AI preview is relevant to domain-specific app actions and illustrates the API model through a basketball planning app.
- [apple/xcode-project-format](https://go.peterfriese.dev/swift-xcode-project-format?s=web&t=ext) — Not only Swift · Issue 110 — Article · Topics: App Intents & System Surfaces · Swift · Xcode
  **Published:** `2026-11-10`
  **NeKI brief:** Provides Apple's Swift library for reading, writing, and manipulating Xcode's JSON-based project.xcproj files. Use it to inspect the format's actual schema and supported transformations rather than reverse-engineering generated JSON.
- [The AI Assistant Paradox: Apple Can Build the Platform, but Can It Convince Developers?](https://l.fatbobman.com/w0161-08) — Fatbobman’s Swift Weekly · Issue 161 — Article · Topics: AI Development · App Intents & System Surfaces · Combine & Reactive Programming
  **Published:** `2026-11-09T12:04:05.430Z`
  **NeKI brief:** Compares operating-system-integrated and independent AI assistants through permissions, user trust, and third-party platform incentives. Examines whether developer adoption follows naturally from platform access.
- [Finally, Apple Frees us from Domains](https://www.swiftjectivec.com/finally-apple-frees-us-from-domains) — iOS Dev Weekly · Issue 775 — Article · Topics: AI Development · App Intents & System Surfaces · Performance
  **Published:** `6th November 2026`
  **NeKI brief:** Explains why the Siri AI preview is relevant to domain-specific app actions and illustrates the API model through a basketball planning app.
- [timestamped Q&A summary](https://antongubarenko.substack.com/p/apple-intelligence-group-lab-11426) — iOS Dev Weekly · Issue 775 — Article · Topics: AI Development · App Intents & System Surfaces · Testing
  **Published:** `6th November 2026`
  **NeKI brief:** Summarizes developer questions from the November Apple Intelligence Group Lab with time references for App Intents, tool availability, error handling, testing, and localization.
- [iOS 27: App Intents TestingModern testing of IntentsAnton’s SubstackAnton Gubarenko](https://antongubarenko.substack.com/p/ios-27-app-intents-testing) — iOS Code Review · Issue 92 — Article · Topics: App Intents & System Surfaces · Testing
  **Published:** `2026-10-20T17:12:00.000Z`
  **NeKI brief:** Tests App Intents through a live app's registered definitions in a UI Testing target, rather than directly calling perform(). Covers stable entity references, query results, chained intents, and debug-only setup intents without automating Shortcuts screens.
- [iOS 27: App Intents Testing](https://l.fatbobman.com/w0158-01) — Fatbobman’s Swift Weekly · Issue 158 — Article · Topics: App Intents & System Surfaces · Testing
  **Published:** `2026-10-19T12:04:49.151Z`
  **NeKI brief:** Tests App Intents through a live app's registered definitions in a UI Testing target, rather than directly calling perform(). Covers stable entity references, query results, chained intents, and debug-only setup intents without automating Shortcuts screens.
- [Build Siri experiences across apps, Part 1: Onscreen Awareness](https://sarunw.com/posts/build-siri-experiences-across-apps-part-1-onscreen-awareness?ref=ioscodereview.com) — iOS Code Review · Issue 89 — Article · Topics: AI Development · App Intents & System Surfaces
  **Published:** `2026-09-30T17:47:06.000Z`
  **NeKI brief:** Shows how to associate visible SwiftUI content with App Entities through NSUserActivity or view annotations, allowing Siri to resolve phrases such as 'this' against what the user currently sees.
- [Build Siri experiences across apps, Part 2: Content Transfer](https://sarunw.com/posts/build-siri-experiences-across-apps-part-2-content-transfer?ref=ioscodereview.com) — iOS Code Review · Issue 89 — Article · Topics: AI Development · App Intents & System Surfaces
  **Published:** `2026-09-30T17:47:06.000Z`
  **NeKI brief:** Extends onscreen App Entity awareness into cross-app content transfer through Transferable and IntentValueRepresentation. The receiving app decides whether shared content identifies an existing entity or should become a new one.
- [Teaching Siri to talk about your favorite walks in Walk Mate](https://emredegirmenci.substack.com/p/ios-27-app-intents-journey) — iOS Dev Weekly · Issue 767 — Article · Topics: AI Development · App Intents & System Surfaces
  **Published:** `11th September 2026`
  **NeKI brief:** Builds App Intents that let Siri query and discuss a walking app's saved content. Use it to examine entity modeling and conversational surfaces, then verify iOS 27 API details independently.
- [AcceptedSE-0540Default Target Settings](https://github.com/apple/swift-evolution/blob/main/proposals/0540-default-target-settings.md) — SwiftLee Weekly · Issue 340 — Source repository · Topics: App Intents & System Surfaces · Developer Tools · Swift
  **Published:** `2026-09-08T14:05:49.000Z`
  **NeKI brief:** Adds package-level default settings that apply across SwiftPM targets while allowing target-specific additions or overrides. It reduces repeated manifest flags, especially for packages adopting upcoming language features.
- [ImplementedSE-0541Flexible Swift/C Interoperability for Packages](https://github.com/apple/swift-evolution/blob/main/proposals/0541-flexible-swift-c-interoperability-for-packages.md) — SwiftLee Weekly · Issue 340 — Source repository · Topics: App Intents & System Surfaces · Developer Tools · Swift
  **Published:** `2026-09-08T14:05:49.000Z`
  **NeKI brief:** Proposes mixed Swift and C-family sources in SwiftPM targets, bridging-header manifest support and sounder generated-header consumption for package interoperability.
- [Active ReviewSE-0548resignRemoteID for remote distributed actor references](https://github.com/apple/swift-evolution/blob/main/proposals/0548-resign-remote-id.md) — SwiftLee Weekly · Issue 340 — Source repository · Topics: App Intents & System Surfaces · Concurrency · Swift
  **Published:** `2026-09-08T14:05:49.000Z`
  **NeKI brief:** Adds resignRemoteID so a DistributedActorSystem can observe deinitialization of remote actor references and release connection-related resources. The default no-op preserves existing implementations while balancing repeated references per ID.
- [JindoKit: Preview Dynamic Island presentations in your app](https://l.fatbobman.com/w0151-08) — Fatbobman’s Swift Weekly · Issue 151 — Article · Topics: App Services & Extensions · Developer Tools · Xcode
  **Published:** `2026-08-31T12:01:53.025Z`
  **NeKI brief:** Introduces JindoKit for previewing Dynamic Island presentations in ordinary SwiftUI views. Use it to explore presentation states while validating the result against actual WidgetKit behaviour.
- [Preview Dynamic Island presentations in your app with JindoKit](https://openswiftuiproject.org/blog/preview-dynamic-island-presentations-with-jindokit) — Fatbobman’s Swift Weekly · Issue 151 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-08-31T12:01:53.025Z`
  **NeKI brief:** Describes using JindoKit to render expanded, compact, and minimal Dynamic Island states in a SwiftUI view. It can support preview workflows, but does not replace device or WidgetKit validation.
- [iOS 27, Your App, and Siri](https://www.swiftjectivec.com/siri-ai-for-ios027) — SwiftLee Weekly · Issue 329 — Article · Topics: AI Development · App Intents & System Surfaces · Swift
  **Published:** `2026-06-23T14:07:47.000Z`
  **NeKI brief:** Jordan explains how iOS 27’s new Siri intelligence can work with your app’s data, covering AppEntity, app schemas, and APIs that help Siri understand and act on what’s currently on screen.
- [iOS 27, Your App, and SiriHow do we think about Siri AI with iOS 27? Here’s how to make the most of new APIs.Jordan MorganJordan Morgan](https://www.swiftjectivec.com/siri-ai-for-ios027?ref=createwithswift.com) — Create with Swift · Issue 112 — Article · Topics: AI Development · App Intents & System Surfaces · Swift
  **Published:** `2026-06-20T15:00:55.000Z`
  **NeKI brief:** Jordan explains how iOS 27’s new Siri intelligence can work with your app’s data, covering AppEntity, app schemas, and APIs that help Siri understand and act on what’s currently on screen.
- [A Reusable Spotlight Onboarding Component In SwiftUI](https://livsycode.com/swiftui/a-reusable-spotlight-onboarding-component-in-swiftui) — Those Who Swift · Issue 263 — Article · Topics: App Intents & System Surfaces · Swift · SwiftUI
  **Published:** `2026-04-22`
  **NeKI brief:** Artem shares how to build a reusable SwiftUI spotlight onboarding component that highlights views with a rounded cutout, positions an overlay card, and supports multi-step flows using anchors and PreferenceKey.
- [SwiftMCP](https://github.com/Cocoanetics/SwiftMCP.git) — Fatbobman’s Swift Weekly · Issue 131 — Source repository · Topics: AI Development · App Intents & System Surfaces · Swift
  **Published:** `2026-04-13T12:03:12.522Z`
  **NeKI brief:** SwiftMCP uses Swift macros to build MCP servers and map App Intents into agent-callable tools. Use it when exposing existing app capabilities to agents while retaining a typed, auditable declaration of each operation.
- [a major shift in AI leadership](https://www.theguardian.com/technology/2025/dec/01/apple-ai-chief-john-giannandrea-steps-down) — Those Who Swift · Issue 252 — Article · Topics: AI Development · App Intents & System Surfaces · Apple Platform Ecosystem
  **Published:** `2026-02-04`
  **NeKI brief:** Reviews a major shift in AI leadership. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Apple Chooses Google Gemini for Siri AI](https://www.theverge.com/ai-artificial-intelligence/860989/apple-google-gemini-siri-ai-deal-what-it-means) — Those Who Swift · Issue 249 — Article · Topics: AI Development · App Intents & System Surfaces
  **Published:** `2026-01-14`
  **NeKI brief:** Reviews Apple Chooses Google Gemini for Siri AI. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Make your app visible with alternative app names](https://wesleydegroot.nl/blog/inalternativeappnames) — iOS Dev Weekly · Issue 737 — Article · Topics: App Intents & System Surfaces
  **Published:** `19th December 2025`
  **NeKI brief:** Examines With INAlternativeAppNames, you can provide alternative names for your app so that the user can find your app more easily. Example you have a agenda app. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Create Interactive Snippet Shortcut Using App Intents](https://www.swiftjectivec.com/create-interactive-snippet-shortcut-in-appintents) — Those Who Swift · Issue 233 — Article · Topics: App Intents & System Surfaces · Architecture · Dependency Injection
  **Published:** `2025-09-24`
  **NeKI brief:** Jordan shows how to build an interactive SwiftUI snippet powered by App Intents to create a responsive counter view with buttons, manage state with dependencies, and see how App Intents can add dynamic shortcuts to your app.
- [Open Intent in iOS 26](https://www.swiftjectivec.com/open-intent-additions-ios26-in-appintents) — SwiftLee Weekly · Issue 286 — Article · Topics: App Intents & System Surfaces · Swift
  **Published:** `2025-08-26T14:12:25.000Z`
  **NeKI brief:** Presents Open Intent in iOS 26, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Confirmation and Result Interactive Snippets](https://www.swiftjectivec.com/app-intents-interactive-snippets-confirm-vs-result) — SwiftLee Weekly · Issue 280 — Article · Topics: App Intents & System Surfaces · Swift
  **Published:** `2025-07-15T14:13:29.000Z`
  **NeKI brief:** Jordan explains how App Intents use confirmation and result snippets to handle user interactions, highlighting when to request user approval before running an action versus simply displaying the final outcome.
- [this post](https://superwall.com/blog/app-intents-interactive-snippets-in-ios-26) — SwiftLee Weekly · Issue 280 — Article · Topics: App Intents & System Surfaces · Swift
  **Published:** `2025-07-15T14:13:29.000Z`
  **NeKI brief:** Presents this post, focusing on an implementation idea, workflow, or trade-off for Swift and Apple-platform development. Use it to investigate the stated topic and compare its approach with the current SDK, toolchain, and project constraints.
- [Making Widgets Interactive using App Intents](https://tiagohenriques.vercel.app/blog/interactive-widgets-using-app-intents) — iOS Dev Weekly · Issue 698 — Article · Topics: App Intents & System Surfaces
  **Published:** `7th February 2025`
  **NeKI brief:** Intents are one of those technologies that started with limited uses that grew to be fundamental over time. Here’s Tiago Henriques explaining how to use them to give your app’s widget interactivity.
- [Active ReviewSE-0456Add `Span`-providing Properties to Standard Library Types](https://github.com/apple/swift-evolution/blob/main/proposals/0456-stdlib-span-properties.md) — SwiftLee Weekly · Issue 255 — Source repository · Topics: AI Development · App Intents & System Surfaces · Swift
  **Published:** `2025-01-21T15:04:24.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0456Add `Span`-providing Properties to Standard Library Types. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0457Expose attosecond representation of `Duration`](https://github.com/apple/swift-evolution/blob/main/proposals/0457-duration-attosecond-represenation.md) — SwiftLee Weekly · Issue 255 — Source repository · Topics: AI Development · App Intents & System Surfaces · Swift
  **Published:** `2025-01-21T15:04:24.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0457Expose attosecond representation of `Duration`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Active ReviewSE-0458Opt-in Strict Memory Safety Checking](https://github.com/apple/swift-evolution/blob/main/proposals/0458-strict-memory-safety.md) — SwiftLee Weekly · Issue 255 — Source repository · Topics: AI Development · App Intents & System Surfaces · Swift
  **Published:** `2025-01-21T15:04:24.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0458Opt-in Strict Memory Safety Checking. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [Bringing App Intents to your SwiftUI App](https://tiagohenriques.vercel.app/blog/bringing-app-intents-to-your-swiftui-app) — iOS Dev Weekly · Issue 695 — Article · Topics: App Intents & System Surfaces · Swift · SwiftUI
  **Published:** `17th January 2025`
  **NeKI brief:** Presents bringing app intents to your swiftui app for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Jesse Squires](https://www.jessesquires.com/blog/2024/06/29/swiftui-scene-phase) — Fatbobman’s Swift Weekly · Issue 38 — Article · Topics: App Intents & System Surfaces · Swift · SwiftUI
  **Published:** `2024-07-01T12:02:31.531Z`
  **NeKI brief:** Explains SwiftUI scenePhase transitions and how applications respond to active, inactive, and background states. Useful for pausing work, refreshing data, and handling lifecycle changes at the scene boundary.
- [the competition took a huge step forward earlier this week](https://www.youtube.com/live/DQacCB9tDaw) — iOS Dev Weekly · Issue 661 — Video · Topics: AI Development · App Intents & System Surfaces
  **Published:** `17th May 2024`
  **NeKI brief:** Examines OpenAI Spring Update – streamed live on Monday, May 13, 2024. Introducing GPT-4o, updates to ChatGPT, and more. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [the Swift Package Index received support from Apple](https://www.swift.org/blog/swift-package-index-developer-spotlight) — iOS Dev Weekly · Issue 640 — Article · Topics: App Intents & System Surfaces · Swift · Swift Package Manager
  **Published:** `15th December 2023`
  **NeKI brief:** Explores this blog post, focusing on you may have already seen the latest post on the. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Creating Shortcuts with App Intents](https://www.kodeco.com/40950083-creating-shortcuts-with-app-intents) — Fatbobman’s Swift Weekly · Issue 5 — Article · Topics: App Distribution & Store Operations · App Intents & System Surfaces · Combine & Reactive Programming
  **Published:** `2023-11-06T22:30:15.675Z`
  **NeKI brief:** Explains creating Shortcuts actions with App Intents and connecting typed app operations to system automation. Use it when exposing discoverable actions while checking entity modeling, parameter resolution, availability, and privacy boundaries.
- [Creating your first app shortcut](https://lickability.com/blog/creating-your-first-app-shortcut) — iOS Dev Weekly · Issue 634 — Article · Topics: App Intents & System Surfaces
  **Published:** `3rd November 2023`
  **NeKI brief:** The page covers “Creating your first app shortcut” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [🖥️ How to use EC2 Macs for Apple app CI/CD](https://bitrise.io/blog/post/summit-speaker-spotlight-series-aws) — iOS CI Newsletter · Issue 25 — Article · Topics: App Intents & System Surfaces · CI/CD & Automation
  **Published:** `2023-09-24T00:00:00.000Z`
  **NeKI brief:** Walks through how to use EC2 Macs for Apple app CI/CD, with practical context for App Intents & System Surfaces and CI/CD & Automation. Use it when implementing the workflow, while checking current tool and platform versions before copying the setup.
- [Create an Interactive Widget Using App Intents](https://www.swiftjectivec.com/snip-create-a-basic-interactive-widget-using-app-intent-button) — iOS Dev Weekly · Issue 617 — Article · Topics: App Intents & System Surfaces · Developer Community & Business · Swift
  **Published:** `7th July 2023`
  **NeKI brief:** Discusses Create an Interactive Widget Using App Intents in a public developer resource. Use it to compare the author's concrete workflow and trade-offs with your project constraints, and verify any platform-specific claims against current primary documentation.
- [LocationSimulator](https://github.com/Schlaubischlump/LocationSimulator) — iOS Dev Tools · 🔨 Audio Alchemy & Virtual Ventures! — Source repository · Topics: App Intents & System Surfaces · Developer Tools · Testing
  **Published:** `2023-07-06T14:06:48.701Z`
  **NeKI brief:** LocationSimulator is a macOS utility for injecting simulated locations into iOS apps and Simulator targets. Use it to exercise geofencing, map, and route states without a physical device or repeated manual coordinate changes.
- [use ChatGPT](https://www.digitaltrends.com/mobile/how-to-replace-siri-with-chatgpt-iphone) — iOS Dev Weekly · Issue 601 — Article · Topics: AI Development · App Intents & System Surfaces · Developer Tools
  **Published:** `17th March 2023`
  **NeKI brief:** Presents use ChatGPT, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [Create a Basic Shortcut using App Intents](https://www.swiftjectivec.com/snip-create-a-basic-app-intent) — iOS Dev Weekly · Issue 587 — Article · Topics: App Intents & System Surfaces · Swift
  **Published:** `2nd December 2022`
  **NeKI brief:** Explores Create a Basic Shortcut using App Intents, focusing on shortcuts are great, but if you ever wished to be. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [No Code, All Keys](https://detailspro.app/blog/no-code-all-keys-designing-swiftui-faster-with-your-keyboard) — iOS Dev Weekly · Issue 584 — Article · Topics: App Intents & System Surfaces · Hardware & Devices · Swift
  **Published:** `11th November 2022`
  **NeKI brief:** Explores keyboard-driven operation of his Details Pro iPad app, focusing on i’d also like to highlight a few recent real-world subjective. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [How to build a configurable widget with WidgetKit and SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3RhbmFzY2hpdGEuY29tLzIwMjIwOTA1LWhvdy10by1idWlsZC1hLWNvbmZpZ3VyYWJsZS13aWRnZXQtd2l0aC13aWRnZXRraXQtYW5kLXN3aWZ0dWkvP3V0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXIiLCJwb3N0X2lkIjoiZjJlMDk0NDEtYjQ5ZC00NjY2LWJkZjQtY2EwMTVlY2ZhN2IxIiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6ImVjM2FjOGE0LTVhOGEtNDNkZS1iZjc4LWMwZWI1M2YxZmVmNSIsImlhdCI6MTY3NDA2MjU1OC4wOTYsImlzcyI6Im9yY2hpZCJ9.rMp3X_sYwUx7J0iCHmj_IUI8W8XzqKIELF-qKAwhWbE) — SwiftUI Weekly · SwiftUI Weekly - Issue #114 — Article · Topics: Product Design · Swift · SwiftUI
  **Published:** `2022-09-13T16:37:55.000Z`
  **NeKI brief:** Builds a configurable WidgetKit widget with SwiftUI configuration and timeline data. Useful for connecting user-selected widget parameters to deterministic entries and previewable widget states.
- [How to build a configurable iOS widget](https://tanaschita.com/20220905-how-to-build-a-configurable-widget-with-widgetkit-and-swiftui) — iOS Dev Weekly · Issue 575 — Article · Topics: App Intents & System Surfaces · App Services & Extensions · Swift
  **Published:** `9th September 2022`
  **NeKI brief:** Builds a configurable WidgetKit widget with SwiftUI configuration and timeline data. Useful for connecting user-selected widget parameters to deterministic entries and previewable widget states.
- [first WidgetKit article](https://tanaschita.com/20220905-building-widgets-for-ios-applications-with-widgetkit-and-swiftui) — iOS Dev Weekly · Issue 575 — Article · Topics: App Intents & System Surfaces · App Services & Extensions · Swift
  **Published:** `9th September 2022`
  **NeKI brief:** Introduces building iOS widgets with WidgetKit and SwiftUI, from the widget extension through the lightweight information it presents outside the app. A practical starting point for deciding what app state belongs in a glanceable widget experience.
- [efficiently keeping widgets updated](https://codakuma.com/widgetkit-improvements) — iOS Dev Weekly · Issue 575 — Article · Topics: App Intents & System Surfaces · App Services & Extensions
  **Published:** `9th September 2022`
  **NeKI brief:** Explains practical WidgetKit reliability improvements, including using timelines and choosing when to reload widget data. Useful for designing widgets whose displayed state stays current without treating every update as an unrestricted refresh.
- [bots that can mimic human conversation](https://www.theguardian.com/technology/2022/jun/12/google-engineer-ai-bot-sentient-blake-lemoine) — iOS Dev Weekly · Issue 568 — Article · Topics: AI Development · App Intents & System Surfaces
  **Published:** `22nd July 2022`
  **NeKI brief:** Explores bots that can mimic human conversation, focusing on ai is all around us already. every time you get. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [open-source](https://github.com/WWDCNotes/Content) — iOS Dev Weekly · Issue 562 — Source repository · Topics: App Intents & System Surfaces · Apple Platform Ecosystem · Developer Tools
  **Published:** `10th June 2022`
  **NeKI brief:** Examines WWDCNotes.com content. Contribute to WWDCNotes/Content development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Create compile time reminders in Xcode](https://recoursive.com/2021/09/14/create_compile_time_reminders) — iOS Dev Weekly · Issue 525 — Article · Topics: App Intents & System Surfaces · Swift · Xcode
  **Published:** `17th September 2021`
  **NeKI brief:** Explores Create compile time reminders in Xcode, focusing on this is a useful technique from robin kunde. think about. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Circular Gestures with the 2nd Gen Siri Remote](https://dcordero.me/posts/capture_circular_gestures_on_siri_remote_2nd_generation.html) — iOS Dev Weekly · Issue 523 — Article · Topics: App Intents & System Surfaces · Cross-Platform & Web
  **Published:** `3rd September 2021`
  **NeKI brief:** Explores Circular Gestures with the 2nd Gen Siri Remote, focusing on it’s been a while since i saw anyone write about. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Spokestack - AutoML tools that put custom voice into software](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5zcG9rZXN0YWNrLmlvLz91dG1fY2FtcGFpZ249bWFrZXJfbGF1bmNoX1BBSUQmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPXN3aWZ0dWlfd2Vla2x5IiwicG9zdF9pZCI6Ijk4NTQyZmUzLTllOWYtNGZmOC05OWMwLTQ0ODc1NzNiZDY0MiIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiJlMGQxNjc5Mi0xZmY1LTRhMjEtOTg0Yy00ZTk0MThiOWEzOWUiLCJpYXQiOjE2NzQwNjI2NzcuMDEsImlzcyI6Im9yY2hpZCJ9.atUK69hH2ROd-1KMu7E8qDPRvdFtWbAB5xcDUbJ8hiU) — SwiftUI Weekly · SwiftUI Weekly - Issue #63 — Article · Topics: AI Development · App Intents & System Surfaces · Cross-Platform & Web
  **Published:** `2021-06-14T22:35:11.000Z`
  **NeKI brief:** Presents Spokestack tools for adding custom voice interfaces and models to software. Use it as a discovery lead when evaluating speech-triggered features, model training workflow, and service dependencies.
- [How to Create iOS 14 Widgets With WidgetKit](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2V4eXRlLmNvbS9ibG9nL2hvdy10by1jcmVhdGUtd2lkZ2V0cy13aXRoLXdpZGdldGtpdD91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6ImNmZjYyNDI3LTE0NDMtNDgwZi05MTY3LTU4Nzk0Njk4MDE5ZCIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiJhMWQyOWY1My0xMzliLTQ0M2MtOGJmNC1jYzBmYWJiNzNmZjIiLCJpYXQiOjE2NzQwNjI2NzguMzcyLCJpc3MiOiJvcmNoaWQifQ.oxFvSu5jv-Gz7PUZapxW-Nfadb-f5DpSLiMhaLqq2b4) — SwiftUI Weekly · SwiftUI Weekly - Issue #52 — Article · Topics: Swift · SwiftUI
  **Published:** `2021-03-29T17:21:08.000Z`
  **NeKI brief:** Builds an iOS 14 WidgetKit extension and its timeline content. Follow it to understand provider configuration, placeholder snapshots, and the constraints that distinguish widget rendering from an app scene.
- [how he got this up and running through a Siri shortcut](https://www.swiftjectivec.com/introducing-the-daily-ios) — iOS Dev Weekly · Issue 499 — Article · Topics: App Intents & System Surfaces · Personal Essays · Swift
  **Published:** `19th March 2021`
  **NeKI brief:** Introduces a daily iOS-development news format and the kinds of links it curates. Treat it as a discovery lead for primary sources rather than technical implementation guidance.
- [no idea](https://github.com/fastlane/fastlane/graphs/contributors) — iOS Dev Weekly · Issue 484 — Source repository · Topics: App Distribution & Store Operations · App Intents & System Surfaces · CI/CD & Automation
  **Published:** `27th November 2020`
  **NeKI brief:** Presents no idea, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [A Guide to All 120+ Settings URLs Supported by iOS](https://www.macstories.net/ios/a-comprehensive-guide-to-all-120-settings-urls-supported-by-ios-and-ipados-13-1) — iOS Dev Weekly · Issue 424 — Article · Topics: App Intents & System Surfaces
  **Published:** `4th October 2019`
  **NeKI brief:** Examines A few weeks ago, I came across a post on Reddit claiming that Apple had restored the ability to launch specific sections of the Settings app via Shortcuts in iOS and iPadOS 13.1. I. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [A first look at Xcode 11’s Swift Package Manager integration](https://wwdcbysundell.com/2019/xcode-swiftpm-first-look) — iOS Dev Weekly · Issue 407 — Article · Topics: Swift · Swift Package Manager · Xcode
  **Published:** `7th June 2019`
  **NeKI brief:** Examines A first look at Xcode 11's Swift Package Manager integration, offering practical guidance on Swift Package Manager integration. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Spotlight Indexing for Your App Content](https://samwize.com/2019/04/26/spotlight-indexing-for-your-app-content) — iOS Dev Weekly · Issue 401 — Article · Topics: App Intents & System Surfaces · App Services & Extensions
  **Published:** `26th April 2019`
  **NeKI brief:** Examines Spotlight Indexing for Your App Content, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Why Shortcuts Matter for Accessibility](https://www.macstories.net/stories/why-shortcuts-matter-for-accessibility) — iOS Dev Weekly · Issue 375 — Article · Topics: Accessibility · App Intents & System Surfaces
  **Published:** `26th October 2018`
  **NeKI brief:** Explores Why Shortcuts Matter for Accessibility in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Shortcuts: A New Vision for Siri and iOS Automation](https://www.macstories.net/stories/shortcuts-a-new-vision-for-siri-and-ios-automation) — iOS Dev Weekly · Issue 356 — Article · Topics: App Intents & System Surfaces · Developer Community & Business
  **Published:** `15th June 2018`
  **NeKI brief:** Examines In my Future of Workflow article from last year (published soon after the news of Apple's acquisition), I outlined some of the probable outcomes for the app. The more optimist. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Custom Intents with SiriKit on iOS 12](https://bendodson.com/weblog/2018/06/05/custom-intents-with-sirikit-ios-12) — iOS Dev Weekly · Issue 355 — Article · Topics: App Intents & System Surfaces
  **Published:** `8th June 2018`
  **NeKI brief:** The page covers “Custom Intents with SiriKit on iOS 12” for Apple-platform development or software practice. Follow it for the concrete subject and examples presented there, while verifying version-sensitive details and implementation assumptions against current primary documentation.
- [Edit Breakpoints in Xcode](https://medium.com/@iostechset/edit-breakpoints-in-xcode-a20b4e453598) — iOS Dev Weekly · Issue 338 — Article · Topics: App Intents & System Surfaces · Developer Tools · Xcode
  **Published:** `9th February 2018`
  **NeKI brief:** Examines Edit Breakpoints in Xcode, focusing on breakpoints are extremely powerful, but how many of us use them just to freeze the app and use the debugger? this article…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against.
- [Call the Next Witness: Siri](http://www.bbc.co.uk/news/technology-42663297) — iOS Dev Weekly · Issue 336 — Article · Topics: App Intents & System Surfaces
  **Published:** `26th January 2018`
  **NeKI brief:** Call the Next Witness: Siri. This link is retained as a technical reading lead for Apple-platform development.
- [full walkthrough](https://www.behance.net/gallery/55458295/iOS-Notification-Redesign-Concept) — iOS Dev Weekly · Issue 329 — Article · Topics: App Intents & System Surfaces
  **Published:** `1st December 2017`
  **NeKI brief:** Although this concept was done back in August, I recommend checking out the full walkthrough. As for whether Apple should steal this iOS notification design, I say “give this man a job.” My favorite part is the “Siri Notification Catch Up” concept feature…
- [Deep Learning for Siri’s Voice](https://machinelearning.apple.com/2017/08/06/siri-voices.html) — iOS Dev Weekly · Issue 315 — Article · Topics: AI Development · App Intents & System Surfaces · Cross-Platform & Web
  **Published:** `25th August 2017`
  **NeKI brief:** Examines Siri is a personal assistant that communicates using speech synthesis. Starting in iOS 10 and continuing with new features in iOS 11, we…. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [what text is displayed on the screen](https://machinelearning.apple.com/2017/08/02/inverse-text-normal.html) — iOS Dev Weekly · Issue 315 — Article · Topics: App Intents & System Surfaces · Cross-Platform & Web
  **Published:** `25th August 2017`
  **NeKI brief:** I also really enjoyed another of their articles posted this week on how Siri turns what it says into what text is displayed on the screen. What a fascinating team that must be to work on.
- [iOS 10 Day by Day](http://www.shinobicontrols.com/blog/ios-10-day-by-day-index) — iOS Dev Weekly · Issue 273 — Article · Topics: App Intents & System Surfaces · Apple Platform Ecosystem
  **Published:** `21st October 2016`
  **NeKI brief:** Explores iOS 10 Day by Day in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Say It Ain’t So: Implementing Speech Recognition in Your App](https://realm.io/news/tryswift-marc-brown-say-it-aint-so-implementing-speech-recognition) — iOS Dev Weekly · Issue 270 — Article · Topics: App Intents & System Surfaces · Graphics, Media & Games · Objective-C & Cocoa
  **Published:** `30th September 2016`
  **NeKI brief:** Explores Say It Ain’t So: Implementing Speech Recognition in Your App in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [SiriKit – Can you outsmart provided Intents?](https://swifting.io/blog/2016/07/18/20-sirikit-can-you-outsmart-provided-intents) — iOS Dev Weekly · Issue 260 — Article · Topics: App Intents & System Surfaces · Objective-C & Cocoa · Swift
  **Published:** `22nd July 2016`
  **NeKI brief:** Explores SiriKit – Can you outsmart provided Intents? in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Flickr’s experience with iOS 9](http://code.flickr.net/2015/11/18/flickrs-experience-with-ios-9) — iOS Dev Weekly · Issue 227 — Article · Topics: App Intents & System Surfaces · Navigation & Deep Linking · Objective-C & Cocoa
  **Published:** `4th December 2015`
  **NeKI brief:** Explains Flickr’s experience with iOS 9 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [App Search API Validation Tool](https://search.developer.apple.com/appsearch-validation-tool) — iOS Dev Weekly · Issue 214 — Article · Topics: App Intents & System Surfaces · Objective-C & Cocoa
  **Published:** `4th September 2015`
  **NeKI brief:** Explains App Search API Validation Tool with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [Benchmarking](http://nshipster.com/benchmarking) — iOS Dev Weekly · Issue 147 — Article · Topics: App Intents & System Surfaces · Objective-C & Cocoa
  **Published:** `23rd May 2014`
  **NeKI brief:** A useful benchmark controls compiler mode, inputs, warm-up and repetition before comparing implementations. Use it to answer one performance question at a time, corroborating measurements with profiling when a change affects architecture.
- [Finding relevant WWDC videos](http://www.escortmissions.com/blog/2012/7/22/finding-relevant-wwdc-videos.html) — iOS Dev Weekly · Issue 52 — Article · Topics: App Intents & System Surfaces · Apple Platform Ecosystem · Graphics, Media & Games
  **Published:** `27th July 2012`
  **NeKI brief:** Explains Finding relevant WWDC videos with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [“Tea. Earl Grey. Hot.” What Would a Siri API Look Like?](http://blog.teaapp.com/post/24212825807/tea-earl-grey-hot-what-would-a-siri-api-look-like) — iOS Dev Weekly · Issue 45 — Article · Topics: App Intents & System Surfaces
  **Published:** `8th June 2012`
  **NeKI brief:** Explains Tea. Earl Grey. Hot. What Would a Siri API Look Like with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a.
- [Siri & App Intents](https://go.peterfriese.dev/wwdc-2026-siri-app?s=newsletter&t=ext) — Not only Swift · Issue 99 — Article · Topics: App Intents & System Surfaces · Apple Platform Ecosystem
  **NeKI brief:** Deep-links to the Siri and App Intents portion of a transcript-derived WWDC 2026 change index. Use it to inventory system-surface announcements before verifying schemas, availability, and behavior in primary Apple material.
- [System APIs](https://go.peterfriese.dev/wwdc-2026-system-apis?s=newsletter&t=ext) — Not only Swift · Issue 99 — Article · Topics: App Intents & System Surfaces · Apple Platform Ecosystem
  **NeKI brief:** Deep-links to the system-API portion of a transcript-derived WWDC 2026 change index. It helps narrow a large announcement set, but each capability still needs confirmation against its framework documentation and target SDK.
- [How MiniSwift Works](https://go.peterfriese.dev/swift-how-miniswift-works?s=web&t=ext) — Not only Swift · Issue 99 — Article · Topics: App Intents & System Surfaces · Swift
  **NeKI brief:** Traces MiniSwift from Swift source through parsing, semantic analysis, WebAssembly generation, linking, and browser execution. It is useful for understanding how a compact Swift-compatible toolchain can run without Xcode or Apple’s compiler binaries.
- [Beyond Chatbots: Building Smart iOS Apps with Firebase AI Logic & Swift](https://www.youtube.com/watch?v=sfWYh-oxk8k) — Not only Swift · Issue 87 — Video · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** Live-codes Firebase AI Logic features in Swift, including JSON-schema structured output and Imagen-based image generation. The session also discusses API security, quota management, pricing choices, and forthcoming schema-annotation tooling.
- [this interview](https://www.youtube.com/watch?v=wCEkK1YzqBo) — Not only Swift · Issue 83 — Video · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** This interview with Craig Federighi and Greg Joswiak discusses Apple's new Siri and its AI capabilities. It provides first-hand product context for understanding the intended behavior and limitations of the smart-assistant features discussed by the source.
- [Where is she?](https://www.youtube.com/watch?v=wCEkK1YzqBo&t=20s) — Not only Swift · Issue 83 — Video · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** This interview with Craig Federighi and Greg Joswiak discusses Apple's new Siri and its AI capabilities. It provides first-hand product context for understanding the intended behavior and limitations of the smart-assistant features discussed by the source.
- [AI mania](https://daringfireball.net/2025/03/apple_is_delaying_the_more_personalized_siri_apple_intelligence_features) — Not only Swift · Issue 76 — Article · Topics: AI Development · App Intents & System Surfaces · Swift
  **NeKI brief:** This article covers the delayed personalized Siri Apple Intelligence features. It gives iOS and Swift developers a concrete starting point to assess the workflow, implementation boundaries, operational trade-offs, and project fit before adopting it.
- [originally brought up by Simon Willison](https://simonwillison.net/2025/Mar/8/delaying-personalized-siri) — Not only Swift · Issue 76 — Article · Topics: App Intents & System Surfaces · Swift
  **NeKI brief:** Simon Willison analyzes why personalized Siri features may be delayed, highlighting prompt injection as a security and product-design challenge. The article gives a concrete explanation of how hostile instructions in retrieved content can affect an AI assistant's behavior.
