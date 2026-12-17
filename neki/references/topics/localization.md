# Localization

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** String Catalogs, pluralization, translation resources, and localizable app content.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **47**

## Direct-source reading

- [Generate App Store Screenshots with RocketSim and HTML](https://www.avanderlee.com/workflow/generate-app-store-screenshots-rocketsim-html-template) — Antoine van der Lee articles · article catalogue
  **Published:** `2026-12-14T11:50:00+00:00`
  **NeKI brief:** Combines transparent RocketSim simulator captures, localized copy and one reusable HTML template to produce App Store screenshots. Renders through Playwright, validates the PNG dimensions, and stages locale and device folders for a Helm CLI upload.
- [Text + Text is deprecated in SwiftUI | Sarunw](https://sarunw.com/posts/swiftui-text-plus-deprecated) — Sarunw · article catalogue
  **Published:** `2026-12-02`
  **NeKI brief:** Replaces concatenated SwiftUI Text views with interpolation while retaining inline styling. An English and Thai example shows how a single string-catalog entry lets translators reorder text and placeholders.
- [The many faces of localizable strings in Swift | Swift with Majid](https://swiftwithmajid.com/2026/11/07/the-many-faces-of-localizable-strings-in-swift) — Swift with Majid · article catalogue
  **Published:** `2026-11-07T00:00:00+00:00`
  **NeKI brief:** Compares String, LocalizedStringKey, and LocalizedStringResource when Swift packages own their localizations. Shows how resources carry the bundle, while String Catalog symbols provide typed keys and interpolation parameters.
- [ScanTexter: Scan Text on Screen and Translate It at Once - iOS Dev Tools](https://iosdev.tools/blog/scantexter) — iOS Dev Tools Blog · article catalogue
  **Published:** `2024-02-03T21:43:46+00:00`
  **NeKI brief:** Profiles ScanTexter as scan Text on Screen and Translate It at Once. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Migrating to String Catalogs in iOS](https://tanaschita.com/ios-string-catalogs-migration) — Tanaschita · article catalogue
  **NeKI brief:** Migrating to String Catalogs converts legacy localization resources into .xcstrings while preserving keys and variants. Follow it to plan the file transition separately from product copy changes and avoid silent fallback strings.
- [How to localize plurals with Localizable.stringsdict files in iOS](https://tanaschita.com/ios-plurals-localization-strictdict) — Tanaschita · article catalogue
  **NeKI brief:** Localizable.stringsdict handles plural variants through locale-aware rules. Follow it when maintaining older localization resources, avoiding concatenated fragments that fail in languages with different grammatical categories.

## Newsletter and related leads

- [Detecting a new day in a SwiftUI app](https://roland.leth.ro/blog/tech/detecting-a-new-day-in-a-swiftui-app) — SwiftUI Weekly · SwiftUI Weekly - Issue #245 — Article · Topics: Architecture · Swift · SwiftUI
  **Published:** `2026-12-08T15:17:57.312Z`
  **NeKI brief:** Recomputes the start of the current day on foreground entry and handles significant time changes. Useful when a suspended or background-launched app may miss a midnight notification.
- [AcceptedSE-0559Add `bidiClass` to `Unicode.Scalar.Properties`](https://github.com/apple/swift-evolution/blob/main/proposals/0559-unicode-bidi-class.md) — SwiftLee Weekly · Issue 353 — Source repository · Topics: Foundation & Data Formats · Localization · Swift
  **Published:** `2026-12-08T15:04:58.000Z`
  **NeKI brief:** Proposes Unicode scalar bidiClass access for bidirectional text handling, including isolate-wrapping decisions. Explains a compact raw-value representation that accommodates future classes, its required default switch case, and why runtime Unicode data prevents back-deployment.
- [a brand new tutorials page](https://www.rocketsim.app/tutorials) — SwiftLee Weekly · Issue 352 — Tutorial · Topics: Localization
  **Published:** `2026-12-01T15:07:17.000Z`
  **NeKI brief:** Provides hands-on RocketSim Simulator tasks such as identifying controls, waiting for state changes, and replaying saved interactions. Includes command examples and guidance for setting up the CLI.
- [we're now using 79x fewer tokens than Xcode MCP for Simulator navigation](https://www.rocketsim.app/blog/testing-ai-agents-ios-simulator) — SwiftLee Weekly · Issue 352 — Tutorial · Topics: Accessibility · AI Development · Testing
  **Published:** `2026-12-01T15:07:17.000Z`
  **NeKI brief:** Benchmarks agent-driven Simulator interactions against a deterministic test app. Uses repeated labels, sparse accessibility data, and visually ambiguous screens to separate tool limitations from inconsistent model decisions.
- [GlassIntroKit: Building App Onboarding Animations with Liquid Glass and Metal](https://l.fatbobman.com/w0163-10) — Fatbobman’s Swift Weekly · Issue 163 — Article · Topics: Graphics, Media & Games · Liquid Glass · Swift
  **Published:** `2026-11-23T12:03:58.692Z`
  **NeKI brief:** Provides a SwiftUI first-launch introduction implemented with Liquid Glass and Metal across macOS and iOS. The README covers sequencing, accessibility, localization, and example app behavior.
- [Continuous localization with L10N.md](https://tuist.dev/blog/2026/11/06/continuous-localization) — SwiftLee Weekly · Issue 349 — Article · Topics: Localization
  **Published:** `2026-11-10T15:04:19.000Z`
  **NeKI brief:** Describes keeping translation instructions, commands, and generated files together in a repository with L10N.md. A Rust CLI and CI workflow create translation pull requests after source changes for people to review.
- [timestamped Q&A summary](https://antongubarenko.substack.com/p/apple-intelligence-group-lab-11426) — iOS Dev Weekly · Issue 775 — Article · Topics: AI Development · App Intents & System Surfaces · Testing
  **Published:** `6th November 2026`
  **NeKI brief:** Summarizes developer questions from the November Apple Intelligence Group Lab with time references for App Intents, tool availability, error handling, testing, and localization.
- [SwiftUI Text Interpolation Beyond Plain Strings](https://l.fatbobman.com/w0160-5) — Fatbobman’s Swift Weekly · Issue 160 — Article · Topics: Foundation & Data Formats · Localization · SwiftUI
  **Published:** `2026-11-02T12:03:05.007Z`
  **NeKI brief:** Uses Text interpolation to keep formatted numbers, live dates, styled text, and symbols inside a single localizable sentence. Explains when String variables bypass those overloads and when runtime styling calls for AttributedString instead.
- [Sukuji](https://sukuji.com/en) — iOS Dev Tools · iOS Dev Tools: PaletteWright, Applore, Sukuji — Article · Topics: AI Development · App Distribution & Store Operations · Developer Tools · Localization
  **Published:** `2026-10-22T16:30:46.744Z`
  **NeKI brief:** Turns uploaded app captures into framed store screenshots with generated headlines and downloadable size packs. Describes multilingual variants and separate iPhone, iPad and Duo outputs, useful for comparing listing-production workflows and their free-generation limits.
- [Ampersand](https://apps.apple.com/us/app/ampersand-explore-typography/id6795253024) — iOS Dev Tools · iOS Dev Tools: PaletteWright, Applore, Sukuji — Article · Topics: Developer Tools · Localization · Product Design
  **Published:** `2026-10-22T16:30:46.744Z`
  **NeKI brief:** Provides a typography browser for comparing Google Fonts through variable axes, glyphs, language coverage and metrics. Collections and editable sample text make it a practical reference tool when choosing and sharing typefaces for interface design.
- [🌍 Fail the build when a translation goes stale](https://appforce1.net/blog/fail-the-build-when-a-translation-goes-stale) — iOS CI Newsletter · Issue 95 — Article · Topics: CI/CD & Automation · Localization
  **Published:** `2026-10-18T00:00:00.000Z`
  **NeKI brief:** Implements an Xcode build-phase checker for missing or stale translations, empty values, placeholder mismatches, and literal localization keys. Includes a cached macOS Swift helper and explains limitations around plural variations and catalog diagnostic line numbers.
- [Xcode 27: Run the Translation Skills From Your Own Agent (Xcode 27)](https://macguru.dev/using-xcode-27s-localization-skills-over-mcp?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: AI Development · Localization · Xcode
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Shows how xcrun agent plugin path exposes Xcode’s translation skills and MCP setup to external coding agents. Explains why loading the actual localization guidance matters for catalog variations, terminology, and language-specific style rules.
- [Using Xcode 27's localization skills over MCP](https://macguru.dev/using-xcode-27s-localization-skills-over-mcp) — Those Who Swift · Issue 288 — Article · Topics: AI Development · Localization · Xcode
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Shows how xcrun agent plugin path exposes Xcode’s translation skills and MCP setup to external coding agents. Explains why loading the actual localization guidance matters for catalog variations, terminology, and language-specific style rules.
- [Why your fastlane snapshot screenshots are all in English(and how to check every language)](https://l.fatbobman.com/w0157-05) — Fatbobman’s Swift Weekly · Issue 157 — Article · Topics: App Distribution & Store Operations · Localization · Testing
  **Published:** `2026-10-12T12:01:33.317Z`
  **NeKI brief:** Diagnoses English-only fastlane screenshots through helper ordering, launch context, missing translations, simulator language, and persisted app settings. Describes OCR checks against the built app’s strings, including unsupported-script and unverified-image limitations.
- [In-House Over-the-Air Localizations in a Modular iOS App](https://albertodebortoli.com/2026/09/08/inover-the-air-localizations-in-a-modular-ios-app) — Those Who Swift · Issue 284 — Article · Topics: App Distribution & Store Operations · Architecture · Localization
  **Published:** `2026-09-17T06:08:23.173Z`
  **NeKI brief:** Describes an over-the-air localization system that downloads resource-bundle-shaped content so Foundation still handles locale fallback, regional variants, and plurals. It covers modular ownership, validation, rollout, and failure recovery.
- [Translation Sub-Agents Go Brrrrrrrr](https://cuteios.dev/2026/08/17/localizations-translations) — Those Who Swift · Issue 281 — Article · Topics: Localization · Xcode
  **Published:** `2026-08-26T20:38:31.643Z`
  **NeKI brief:** Describes an app-localization workflow that uses translation sub-agents to take over repetitive translation work. The article is useful for evaluating where automation can support localization while keeping terminology and final language quality under developer control.
- [SwiftUI Localization Guide — Change Language Without Restarting The App](https://www.sagarunagar.com/blog/swiftui-app-language-switching-without-restart) — Those Who Swift · Issue 270 — Article · Topics: Localization · Swift · SwiftUI
  **Published:** `2026-06-10`
  **NeKI brief:** Shows how a SwiftUI app can switch its language without restarting. Use it when evaluating runtime locale changes, while checking environment propagation, persistence, pluralization, and state refresh behavior across the app's navigation tree.
- [AscBuddy](https://ascbuddy.com/) — iOS Dev Tools · iOS Dev Tools: AscBuddy, TourKit, Hokusai — Article · Topics: App Distribution & Store Operations · Localization
  **Published:** `2026-05-07T16:16:37.368Z`
  **NeKI brief:** AscBuddy positions itself as an App Store Connect workflow tool for optimizing, launching, and growing apps. Follow it for a concrete release-and-growth workflow, while separating its product claims from Apple’s own documentation.
- [Get Rid Of Your SwiftGen Dependency](https://appleboy.tech/articles/get-rid-of-your-swiftgen-dependency) — Those Who Swift · Issue 257 — Article · Topics: Localization · Swift · Xcode
  **Published:** `2026-03-11`
  **NeKI brief:** Examines Get Rid Of Your SwiftGen Dependency, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Localization Troubles With Swift PM](https://www.scottberrevoets.com/2025/09/19/localization-troubles-with-swift-pm) — Those Who Swift · Issue 233 — Article · Topics: Localization · Swift · Swift Package Manager
  **Published:** `2025-09-24`
  **NeKI brief:** Examines Localization Troubles With Swift PM, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Using AI and Cursor to Localize Xcode String Catalogs](https://danielsaidi.com/blog/2025/06/08/using-ai-and-cursor-to-localize-xcode-string-catalogs) — Those Who Swift · Issue 218 — Article · Topics: AI Development · Localization · Xcode
  **Published:** `2025-06-11`
  **NeKI brief:** Examines Using AI and Cursor to Localize Xcode String Catalogs, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [easy-frame](https://github.com/alschmut/EasyFrameCommand) — iOS Dev Tools · iOS Dev Tools: easy-frame, Sweetpad, StoreKitHelper — Source repository · Topics: App Distribution & Store Operations · Developer Tools · Swift
  **Published:** `2025-04-11T07:56:27.598Z`
  **NeKI brief:** EasyFrameCommand is a Swift CLI that creates framed App Store screenshots from custom SwiftUI layouts. Useful for repeatable marketing-image generation that keeps device framing in source-controlled code instead of manual editing.
- [TranslateKit](https://github.com/FlineDev/TranslateKit) — Fatbobman’s Swift Weekly · Issue 71 — Source repository · Topics: Developer Tools · Localization · Swift
  **Published:** `2025-02-17T23:25:21.639Z`
  **NeKI brief:** TranslateKit packages localization workflows for Swift projects, including translation-oriented tooling around Xcode resources. Follow it when evaluating whether localization synchronization should live in build tooling instead of ad-hoc manual edits.
- [SwiftUI Navigation using the Router Pattern](https://tiagohenriques.vercel.app/blog/swiftui-navigation-router-pattern) — SwiftUI Weekly · SwiftUI Weekly - Issue #206 — Article · Topics: Foundation & Data Formats · Swift · SwiftUI
  **Published:** `2025-01-13T09:29:54.892Z`
  **NeKI brief:** Implements a router pattern for SwiftUI navigation with centralized route decisions. Useful for making deep links, modal presentation, and navigation tests deterministic while keeping views focused on rendering.
- [🧵 Automatically translate your string catalogues](https://github.com/hidden-spectrum/swift-translate) — iOS CI Newsletter · Issue 49 — Source repository · Topics: Developer Tools · Localization · Product Design
  **Published:** `2024-08-25T00:00:00.000Z`
  **NeKI brief:** Provides the source and change history for Automatically translate your string catalogues, relevant to Developer Tools and Localization. Inspect its implementation, open issues, and release state before adopting the approach.
- [How to localize plurals with Localizable.stringsdict files in iOS](https://tanaschita.com/ios-plurals-localization-strictdict?ref=createwithswift.com) — Create with Swift · Issue 12 — Article · Topics: Localization · Swift
  **Published:** `2024-05-10T15:00:28.000Z`
  **NeKI brief:** Localizable.stringsdict handles plural variants through locale-aware rules. Follow it when maintaining older localization resources, avoiding concatenated fragments that fail in languages with different grammatical categories.
- [App Localizations](https://www.youtube.com/watch?v=kbgNL7VrQPo) — SwiftUI Weekly · SwiftUI Weekly - Issue #170 — Video · Topics: Graphics, Media & Games · Localization · Swift
  **Published:** `2023-12-11T13:23:19.560Z`
  **NeKI brief:** Demonstrates localizing a SwiftUI app with Xcode 15 String Catalogs, including the workflow for translating strings across languages. Useful when replacing scattered localization files with catalog-driven review and export in a modern project.
- [RemafoX](https://remafox.app/) — iOS Dev Tools · Introducing RemafoX, Statused, I18n Studio — Article · Topics: Localization · Xcode
  **Published:** `2023-09-21T12:20:19.663Z`
  **NeKI brief:** RemafoX is a macOS utility or developer product page. Follow it for the concrete workflow and integration surface described there, while requiring current documentation before relying on its technical behavior.
- [Introducing ReMafoX](https://www.fline.dev/introducing-remafox-easy-app-localization) — iOS Dev Weekly · Issue 580 — Article · Topics: Localization · Xcode
  **Published:** `14th October 2022`
  **NeKI brief:** Explores Introducing ReMafoX, focusing on this new localisation tool from cihat gündüz looks great. as with any tool that tries to integrate with xcode, setup is a. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Validate your iOS and Android translations with Locheck](https://blog.asana.com/2021/09/locheck-open-source) — iOS Dev Weekly · Issue 525 — Article · Topics: Cross-Platform & Web · Localization · Personal Essays
  **Published:** `17th September 2021`
  **NeKI brief:** This new tool from Steve Landey will be invaluable if you have a large app with localisations. It checks for several types of bugs that are easy to miss when you’re not constantly running in all your localised languages. 👍
- [Automating App Store Screenshots](https://lickability.com/blog/automating-app-store-screenshots-with-fastlane-and-swiftui) — iOS Dev Weekly · Issue 519 — Article · Topics: App Distribution & Store Operations · CI/CD & Automation · Localization
  **Published:** `6th August 2021`
  **NeKI brief:** Whenever I mention using fastlane’s snapshot tool for App Store screenshots, I justify it by saying it’ll save you time if you have “ten screenshots for every device type in different localisations”. In reality, even if you have just two screenshots in one…
- [Natural Language Toolkit Word Counter](https://christiantietze.de/posts/2020/01/natural-language-word-counter) — iOS Dev Weekly · Issue 455 — Article · Topics: Localization
  **Published:** `8th May 2020`
  **NeKI brief:** This post from Christian Tietze is a great reminder that localisation is almost always more complicated than it first appears.
- [Localisation using Apple glossaries](https://douglashill.co/localisation-using-apples-glossaries) — iOS Dev Weekly · Issue 450 — Article · Topics: Hardware & Devices · Localization
  **Published:** `3rd April 2020`
  **NeKI brief:** Is there a middle ground between fully custom, professional translation and pasting text into Google Translate and hoping for the best? Douglas Hill explores using Apple’s localised glossaries to localise KeyboardKit.
- [Localization previews with SwiftUI](https://benoitpasquier.com/localization-swiftui-how-top-preview-localized-content) — iOS Dev Weekly · Issue 441 — Article · Topics: Localization · Swift · SwiftUI
  **Published:** `31st January 2020`
  **NeKI brief:** Examines It’s easy to forget that just because the default SwiftUI preview is just one view, you can easily add more. You can even generate them in a loop, or use something like Gala! In this article, Benoit Pasquier explores usi Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [The iOS internationalization basics I keep forgetting](https://albertodebortoli.com/2020/01/06/the-ios-internationalization-basics-i-keep-forgetting) — iOS Dev Weekly · Issue 438 — Article · Topics: Localization
  **Published:** `10th January 2020`
  **NeKI brief:** Examines I try to summarize the bare minimum one needs to know to add internationalization support to an iOS app. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Localization works… when users download your app](https://www.ibabbleon.com/iosdevweekly.html) — iOS Dev Weekly · Issue 253 — Article · Topics: Cross-Platform & Web · Localization
  **Published:** `3rd June 2016`
  **NeKI brief:** Examines The only localization company made up of ONLY translators. Every language in the App Store!. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Creating perfect App Store Screenshots](https://krausefx.com/blog/creating-perfect-app-store-screenshots-of-your-ios-app) — iOS Dev Weekly · Issue 206 — Article · Topics: App Distribution & Store Operations · Localization
  **Published:** `10th July 2015`
  **NeKI brief:** Felix Krause with a write up of the process of screenshot automation for the App Store. With multiple device resolutions, or if you do any kind of localisation, then you should be considering automation. This detailed guide will take you through how to get…
- [Deliver](https://github.com/KrauseFx/deliver) — iOS Dev Weekly · Issue 171 — Source repository · Topics: Developer Tools · Localization
  **Published:** `7th November 2014`
  **NeKI brief:** Felix Krause with a tool which can completely manage the submission process for your app delivery to iTunes Connect, including uploading metadata, release notes, screenshots, keywords, localisations and everything else. It turns a potentially tedious task…
- [AGi18n](https://github.com/angelolloqui/AGi18n) — iOS Dev Weekly · Issue 87 — Source repository · Topics: Developer Tools · Localization
  **Published:** `29th March 2013`
  **NeKI brief:** Provides the AGi18n source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Automating Strings Extraction from Storyboards for Localization](http://oleb.net/blog/2013/02/automating-strings-extraction-from-storyboards-for-localization) — iOS Dev Weekly · Issue 82 — Article · Topics: Localization
  **Published:** `22nd February 2013`
  **NeKI brief:** Explains Automating Strings Extraction from Storyboards for Localization with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly.
- [UI Screen Shooter](https://github.com/jonathanpenn/ui-screen-shooter) — iOS Dev Weekly · Issue 71 — Source repository · Topics: Developer Tools · Localization · Performance
  **Published:** `7th December 2012`
  **NeKI brief:** Jonathan Penn with a interesting use of Instruments and UIAutomation. Write a script to navigate through your app and take screenshots at the appropriate places. Then run the script for all resolutions and localisations. This will be a huge timesaver if you…
