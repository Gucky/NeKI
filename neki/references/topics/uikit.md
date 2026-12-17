# UIKit

Third-party reading leads collected from NeKI sources. The links may be useful perspectives, but are not vetted recommendations or authoritative API guidance. NeKI publishes routing metadata, not the linked articles' text.

**Scope:** UIKit view controllers, controls, lifecycle, and interoperability with SwiftUI.

- Last collected: `2026-12-17T22:04:27Z`
- Indexed links shown: **771**

## Direct-source reading

- [When "Full Screen" Is No Longer Under Your Control - Rethinking Modal Management from a Business Perspective](https://fatbobman.com/en/posts/rethinking-modal-management-from-a-business-perspective) — Fatbobman · article catalogue
  **Published:** `2026-12-17T14:00:00.000Z`
  **NeKI brief:** Derives modal or split-pane presentation from task state and available space, using a matrix and priority slots to govern overlaps. Preserves selection and drafts across resizing, and describes a UIKit coordination layer for interactive transitions and dismissal intent.
- [Size classes inside ArrangementView](https://sarunw.com/posts/arrangementview-inner-size-classes) — Sarunw · article catalogue
  **Published:** `2026-10-26`
  **NeKI brief:** Compares window and pane size classes inside ArrangementView across iOS 27.1 and 27.2. Documents a top-view inconsistency, a nested-container workaround, and matching SwiftUI/UIKit measurements across Duo poses and iPad orientations.
- [How to use layoutMarginsGuide in UIKit | Sarunw](https://sarunw.com/posts/uikit-layoutmarginsguide) — Sarunw · article catalogue
  **Published:** `2026-10-16`
  **NeKI brief:** Pins UIKit content to layoutMarginsGuide to follow device-dependent system spacing. Separates safe-area contributions from margins, explains minimum-margin overrides, and shows how preservesSuperviewLayoutMargins aligns nested views with a controller's navigation content.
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
- [Our WWDC 26 series is now free](https://www.pointfree.co/blog/posts/226-our-wwdc-26-series-is-now-free) — Point-Free · article catalogue
  **Published:** `2026-09-06T00:00:00Z`
  **NeKI brief:** Routes to a now-free ten-episode series covering new SwiftUI state and alert APIs, UIKit navigation, and SwiftData comparisons with SQLiteData. Verify each technique against its target SDK and library version.
- [Tracking value sources to prevent recursive SwiftUI updates](https://nilcoalescing.com/blog/TrackingValueSourcesToPreventRecursiveSwiftUIUpdates) — Nil Coalescing · article catalogue
  **Published:** `2026-08-04`
  **NeKI brief:** Tags binding writes with a custom SwiftUI transaction value so wrapped text views can recognise their own updates. This avoids repeated large-string comparisons, redundant layout and cursor jumps in UITextView or NSTextView representables.
- [Liquid Glass - A Field Guide to UIKit Compatibility Pitfalls](https://fatbobman.com/en/posts/liquid-glass-a-field-guide-to-uikit-compatibility-pitfalls) — Fatbobman · article catalogue
  **Published:** `2026-07-29T14:00:00.000Z`
  **NeKI brief:** Catalogues real UIKit compatibility failures around Liquid Glass in iOS 26 and 27, including bar buttons, tab bars, web views, and steppers. Use the cases to distinguish workable adaptations from framework bugs that still lack reliable fixes.
- [Using Framer to Prototype iOS Animations | Kodeco](https://www.kodeco.com/955-using-framer-to-prototype-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The workflow uses Framer as a fast visual sandbox for interaction and motion, letting designers and iOS developers tune animation timing before translating the result into production code.
- [UIKit Dynamics - Replacing Animations | Kodeco](https://www.kodeco.com/9238-uikit-dynamics-replacing-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Instead of fixed UIView keyframes, this walkthrough uses UIKit Dynamics behaviors to give view motion physically adjustable control.
- [UIKit Dynamics - Compound Behaviors | Kodeco](https://www.kodeco.com/9237-uikit-dynamics-compound-behaviors) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The example composes multiple UIKit Dynamics behaviors to produce richer motion while retaining the framework's high-level physics model.
- [Gesture Recognizers in iOS | Kodeco](https://www.kodeco.com/9225-gesture-recognizers-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The guide explains how UIGestureRecognizer turns touch sequences into reusable interaction objects, including delegate arbitration when multiple recognizers compete for the same view.
- [UIKit Dynamics - Basics | Kodeco](https://www.kodeco.com/9157-uikit-dynamics-basics) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The UIKit Dynamics primer configures gravity, collisions, fields, and attachments as behaviors on a UIDynamicAnimator, demonstrating physics-driven motion that remains adjustable without hand-authored keyframes.
- [Beginning iOS Animations | Kodeco](https://www.kodeco.com/9051-beginning-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This animation introduction combines constraint changes, view animation and custom controller transitions. It is a useful catalogue of UIKit timing and transition mechanisms, including where Auto Layout-driven motion needs layoutIfNeeded to produce deterministic results.
- [iOS Tutorial: Collection View and Diffable Data Source | Kodeco](https://www.kodeco.com/8241072-ios-tutorial-collection-view-and-diffable-data-source) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The sample replaces index-path bookkeeping with UICollectionViewDiffableDataSource and snapshots, showing how collection-view updates become declarative and less error-prone.
- [Auto Layout Tutorial in iOS: Getting Started | Kodeco](https://www.kodeco.com/811496-auto-layout-tutorial-in-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The Auto Layout walkthrough frames constraints as relationships that determine an unambiguous layout, rather than frame assignments. It remains useful for diagnosing ambiguity, compression resistance and priority conflicts in adaptive UIKit screens.
- [Expanding Cells in iOS Collection Views | Kodeco](https://www.kodeco.com/7246-expanding-cells-in-ios-collection-views) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Expanding collection-view cells show how item state drives layout updates and animated invalidation. Follow it for the mechanics of self-sizing content and selection-driven expansion, while checking modern diffable and compositional-layout equivalents.
- [macOS View Controllers Tutorial | Kodeco](https://www.kodeco.com/704-macos-view-controllers-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains AppKit view-controller responsibilities, window-controller boundaries, lifecycle, tabs, and detail screens. Useful when structuring a macOS interface so ownership of a window, its child views, and their state does not blur together.
- [Layout in iOS | Kodeco](https://www.kodeco.com/6849561-layout-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers UIKit layout choices and the constraints that determine how views adapt to their container. Useful for diagnosing a layout issue by separating a view's intrinsic content, constraints, and parent-driven geometry.
- [Context Menus Tutorial for iOS: Getting Started | Kodeco](https://www.kodeco.com/6328155-context-menus-tutorial-for-ios-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Context menus are built from actions through nested submenus, images and custom previews. Follow this when designing discoverable secondary actions, paying attention to how preview customization and menu hierarchy affect touch, pointer and accessibility behavior.
- [Eureka Tutorial – Start Building Easy iOS Forms | Kodeco](https://www.kodeco.com/605-eureka-tutorial-start-building-easy-ios-forms) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Eureka composes UIKit forms from reusable row types and validation hooks. Follow it to compare a declarative form DSL with hand-built table views, especially when dynamic sections and input lifecycle become maintenance costs.
- [Your First iOS and UIKit App | Kodeco](https://www.kodeco.com/5993-your-first-ios-and-uikit-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces UIKit by building a first iOS app with controls and navigation. Follow it when maintaining older screens, because it makes view-controller lifecycle and imperative event wiring explicit.
- [UIKit Drawing Tutorial: How to Make a Simple Drawing App | Kodeco](https://www.kodeco.com/5895-uikit-drawing-tutorial-how-to-make-a-simple-drawing-app) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a simple UIKit drawing app by tracking touch paths and rendering strokes. It clarifies input sampling, canvas state, and redraw responsibilities before adding undo, persistence, or export.
- [Exploring UIKit Internals with Hopper Disassembler | Kodeco](https://www.kodeco.com/5443810-exploring-uikit-internals-with-hopper-disassembler) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Hopper to inspect UIKit internals and disassembled symbols. Useful for exploratory debugging or education, while keeping private implementation details separate from supported API design.
- [iOS Animation Tutorial: Getting Started | Kodeco](https://www.kodeco.com/5304228-ios-animation-tutorial-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds UIKit animations by varying position, size, opacity, transforms, duration, sequencing, and easing. Useful for linking visual design intentions to the animatable properties and timing choices that make an interface feel responsive instead of merely decorative.
- [Reproducing Popular iOS Controls | Kodeco](https://www.kodeco.com/5298-reproducing-popular-ios-controls) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Breaks down the recreation of familiar iOS controls into view composition and interaction behavior. Useful when studying an existing interaction for its mechanics while avoiding a superficial copy of only its visual styling.
- [Updated Course: Intermediate iOS Animations | Kodeco](https://www.kodeco.com/528-updated-course-intermediate-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Presents intermediate UIKit animation patterns in an updated course. Follow it when reviewing transitions and timing coordination beyond simple property animations, especially in older view-controller code.
- [iOS Storyboards: Segues and More | Kodeco](https://www.kodeco.com/5055396-ios-storyboards-segues-and-more) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses storyboard references, unwind segues, dynamic table cells, parameter passing, and action synchronization across several screens. Useful for tracing how UIKit storyboards encode navigation and data flow when maintaining an existing Interface Builder application.
- [iOS Storyboards: Getting Started | Kodeco](https://www.kodeco.com/5055364-ios-storyboards-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a tab and navigation hierarchy in Interface Builder, connects scenes with segues, and resolves constraints and presentation behavior. Useful for learning the structural debugging needed when storyboard wiring and runtime controller ownership diverge.
- [iOS 11 Drag and Drop with Table and Collection Views | Kodeco](https://www.kodeco.com/5017-ios-11-drag-and-drop-with-table-and-collection-views) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Implements drag and drop in table and collection views using the system interaction APIs. Useful for understanding how a reorder or transfer operation is coordinated between the source model, destination index path, and visible cells.
- [iOS 10: Collection View Data Prefetching | Kodeco](https://www.kodeco.com/5000-ios-10-collection-view-data-prefetching) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses collection-view prefetching to begin loading content before cells become visible. Useful for improving scrolling responsiveness while keeping speculative work cancellable when the user's direction or speed changes.
- [An Introduction to Liquid Glass for iOS 26 | Kodeco](https://www.kodeco.com/49905345-an-introduction-to-liquid-glass-for-ios-26) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This Liquid Glass overview compares SwiftUI and UIKit adoption while highlighting update risks for existing interfaces. It is useful for separating visual material changes from interaction and hierarchy constraints that still require deliberate redesign.
- [iOS 10: Property Animators: Working Together | Kodeco](https://www.kodeco.com/4971-ios-10-property-animators-working-together) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Coordinates multiple UIViewPropertyAnimator instances to build a compound animation. Useful for managing independently timed visual changes without collapsing every movement into one inflexible animation block.
- [iOS 10: Property Animators: Pause, Scrub & Reverse | Kodeco](https://www.kodeco.com/4949-ios-10-property-animators-pause-scrub-reverse) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Pauses, scrubs, and reverses UIViewPropertyAnimator progress interactively. Useful for implementing gesture-driven transitions where the animation must follow a user's changing input rather than run once autonomously.
- [Drawing in iOS with Core Animation and Core Graphics | Kodeco](https://www.kodeco.com/4659-drawing-in-ios-with-core-animation-and-core-graphics) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Core Animation and Core Graphics are combined for custom drawing and layer-backed rendering. It is useful for separating immediate drawing from retained animation state, a distinction that affects performance and invalidation behavior.
- [UIKit to SwiftUI: Why Your Company Should Make the Switch | Kodeco](https://www.kodeco.com/45285288-uikit-to-swiftui-why-your-company-should-make-the-switch) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Discusses a staged UIKit-to-SwiftUI migration, including team skills and incremental adoption. Its value is organizational as well as technical: existing navigation, testing, and deployment boundaries determine where a rewrite is safe.
- [Demystifying Views in iOS | Kodeco](https://www.kodeco.com/4518-demystifying-views-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This UIKit and Interface Builder guide separates view responsibilities from view-controller responsibilities. Its diagnostic value is architectural: clearer ownership makes lifecycle, layout and event-routing bugs easier to localize.
- [Custom Controls in iOS | Kodeco](https://www.kodeco.com/4433-custom-controls-in-ios) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Custom-control techniques progress from composed UIKit views to Core Animation and Core Graphics. Follow the series to choose the least expensive implementation that still meets interaction, Interface Builder and rendering requirements.
- [Beginning iOS Animations | Kodeco](https://www.kodeco.com/4416-beginning-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers foundational iOS animation techniques and visual state changes. Useful for identifying the property, duration, and completion semantics behind a basic animated transition.
- [Swift UI: Working With UIKit | Kodeco](https://www.kodeco.com/4279893-swift-ui-working-with-uikit) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Bridges SwiftUI and UIKit views so existing controllers or controls can be reused. It is useful for incremental migration, with representable lifecycle and data synchronization kept explicit.
- [Intermediate iOS Animations | Kodeco](https://www.kodeco.com/4226-intermediate-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Develops more complex iOS animation behavior and composition. Useful for moving from isolated effects to coordinated transitions where timing, state, and interruption behavior need deliberate design.
- [SwiftUI | Kodeco](https://www.kodeco.com/4001741-swiftui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A broad SwiftUI course catalogue covering views, layout, UIKit integration, and accessibility. Use it to judge whether its curriculum fits an onboarding need, not as a focused reference for a specific SwiftUI accessibility mechanism.
- [Beginning iOS Animations | Kodeco](https://www.kodeco.com/3882-beginning-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The animation series combines constraint changes, view properties and controller transitions. It remains useful for tracing UIKit timing and layout invalidation, while its older APIs need translation before use in current projects.
- [iOS 101 with Swift 2 | Kodeco](https://www.kodeco.com/3716-ios-101-with-swift-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Presents foundational iOS development with Swift 2. Useful as historical orientation for legacy codebases, while keeping in mind that contemporary Swift and platform APIs require separate verification.
- [What’s New in watchOS 2 | Kodeco](https://www.kodeco.com/3703-what-s-new-in-watchos-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reviews watchOS 2 platform capabilities and their development implications. Useful historical context when maintaining early WatchKit code or understanding the evolution toward more independent watch apps.
- [Intermediate iOS Animation | Kodeco](https://www.kodeco.com/3270-intermediate-ios-animation) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explores intermediate UIKit animation techniques and their coordination. Useful when a transition must preserve state across interruption, chaining, or user input instead of being treated as a one-way visual effect.
- [SnapKit for iOS: Constraints in a Snap | Kodeco](https://www.kodeco.com/3225401-snapkit-for-ios-constraints-in-a-snap) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses SnapKit's DSL to define Auto Layout constraints in Swift. Useful for weighing readable programmatic constraints against Interface Builder while retaining the same layout-system semantics.
- [Supporting SwiftUI with Core Graphics | Kodeco](https://www.kodeco.com/31558295-supporting-swiftui-with-core-graphics) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Combines SwiftUI drawing with UIKit and Core Graphics for custom rendering. Use it when declarative primitives are insufficient, while keeping pixel-level drawing isolated from view state and platform bridge code.
- [UIView Tutorial for iOS: How To Make a Custom UIView in iOS 5: A 5 Star Rating View | Kodeco](https://www.kodeco.com/3115-uiview-tutorial-for-ios-how-to-make-a-custom-uiview-in-ios-5-a-5-star-rating-view) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a custom rating UIView with drawing and touch handling. Useful for understanding when a reusable control needs its own rendering and interaction model rather than styling standard UIKit components.
- [Cocos2D Tutorial for iOS: How To Drag and Drop Sprites | Kodeco](https://www.kodeco.com/3099-cocos2d-tutorial-for-ios-how-to-drag-and-drop-sprites) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Implements drag-and-drop behavior for Cocos2D sprites. Useful for connecting touch coordinates, node hit testing, and scene updates in an interactive 2D game.
- [Cocos2D Tutorial for iOS: How To Create A Mole Whacking Game: Part 1/2 | Kodeco](https://www.kodeco.com/3094-cocos2d-tutorial-for-ios-how-to-create-a-mole-whacking-game-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The Cocos2D mole game builds scene nodes, touch handling and animation as separate game concerns. It is useful for understanding scene-graph ownership, even though modern projects would use SpriteKit or SwiftUI for surrounding UI.
- [How To Integrate Cocos2D and UIKit | Kodeco](https://www.kodeco.com/3029-how-to-integrate-cocos2d-and-uikit) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Integrating Cocos2D with UIKit shows how a game scene can coexist with native controls and view-controller navigation. Follow it when defining ownership between a render loop and UIKit’s event and lifecycle systems.
- [UIKit Particle Systems in iOS 5 Tutorial | Kodeco](https://www.kodeco.com/2989-uikit-particle-systems-in-ios-5-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds particle effects with UIKit-era techniques for iOS 5. It is useful historical context for understanding emitter configuration and animation cost before SpriteKit became the standard game-oriented solution.
- [How To Create a Rotating Wheel Control with UIKit | Kodeco](https://www.kodeco.com/2953-how-to-create-a-rotating-wheel-control-with-uikit) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A rotating wheel control combines custom drawing, touch geometry and continuous value updates. Follow it to examine gesture-to-model mapping, where angle normalization and hit testing determine whether interaction feels stable.
- [iOS Animation Tutorial: Custom View Controller Presentation Transitions | Kodeco](https://www.kodeco.com/2925473-ios-animation-tutorial-custom-view-controller-presentation-transitions) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds custom view-controller transitions around animator and transitioning-delegate responsibilities, including expand, pop, dismiss, and orientation behavior. Useful for separating transition context management from animation geometry when standard UIKit presentations no longer fit the interaction.
- [How To Make A Simple Drawing App with UIKit | Kodeco](https://www.kodeco.com/2862-how-to-make-a-simple-drawing-app-with-uikit) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A UIKit drawing app maps touch locations to brush strokes and Core Graphics output. Follow it to inspect input sampling and rendering ownership, while considering undo, raster memory and high-resolution display costs.
- [Beginning Auto Layout in iOS 6: Part 1/2 | Kodeco](https://www.kodeco.com/2856-beginning-auto-layout-in-ios-6-part-1-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Beginning Auto Layout introduces constraints as relationships instead of frame assignments. Follow it for legacy layout diagnosis, especially when priorities and intrinsic content size explain why a seemingly valid interface becomes ambiguous.
- [watchOS 4 Tutorial Part 3: Animation | Kodeco](https://www.kodeco.com/285-watchos-4-tutorial-part-3-animation) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Adds animations to a watchOS app while considering the platform’s smaller display and interaction model. Use it when motion should communicate state without consuming the limited attention and rendering budget of a watch screen.
- [User Interface Customization in iOS 6 | Kodeco](https://www.kodeco.com/2847-user-interface-customization-in-ios-6) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Customizes UIKit interface appearance through supported styling mechanisms. Useful historical context for distinguishing global appearance configuration from view-specific visual state.
- [How To Make a Letter / Word Game with UIKit: Part 1/3 | Kodeco](https://www.kodeco.com/2749-how-to-make-a-letter-word-game-with-uikit-part-1-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This UIKit word-game part builds a board and keyboard around explicit game state. Follow it for the separation between rule evaluation and view updates, a pattern that remains useful in modern declarative UIs.
- [How To Make a Letter / Word Game with UIKit: Part 2/3 | Kodeco](https://www.kodeco.com/2748-how-to-make-a-letter-word-game-with-uikit-part-2-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Extends a UIKit word game with game-state and interaction logic. Useful for separating board rules from view updates before adding animations.
- [How To Make a Letter / Word Game with UIKit: Part 3/3 | Kodeco](https://www.kodeco.com/2747-how-to-make-a-letter-word-game-with-uikit-part-3-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Finishes a UIKit word game with later-stage behavior and presentation. Useful for connecting game completion rules, user feedback, and screen state.
- [Core Data: Fundamentals | Kodeco](https://www.kodeco.com/27468235-core-data-fundamentals) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Core Data fundamentals connect entities, contexts and persistent stores in a complete model. The guide is useful for separating schema, lifecycle and query concerns before layering SwiftUI observation or CloudKit synchronization.
- [UIKit Dynamics Tutorial | Kodeco](https://www.kodeco.com/2650-uikit-dynamics-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses UIKit Dynamics for gravity, collisions, and attachment behavior. Useful for modeling physics-like interaction without hand-writing frame-by-frame motion equations.
- [Spinner and Progress Bar in Swift: Getting Started | Kodeco](https://www.kodeco.com/25358187-spinner-and-progress-bar-in-swift-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds spinner and progress-bar feedback for asynchronous work. It is useful for mapping task state to user-visible progress without conflating indeterminate activity with measurable completion.
- [Video Tutorial: Common UIKit Controls | Kodeco](https://www.kodeco.com/2526-video-tutorial-common-uikit-controls) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Covers common UIKit controls and their event-driven configuration. Useful for reviewing the responsibilities of standard controls before introducing a custom component.
- [Top 5 iOS 7 Animations | Kodeco](https://www.kodeco.com/2389-top-5-ios-7-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Surveys several UIKit animation techniques from iOS 7, including transitions and property changes. Use it as historical routing context when maintaining animation code that predates modern transition APIs.
- [UIKit Dynamics Tutorial: Getting Started | Kodeco](https://www.kodeco.com/2326-uikit-dynamics-tutorial-getting-started) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces UIKit Dynamics behaviors and collision boundaries. Useful for prototyping physical interaction through declarative behaviors instead of manual animation loops.
- [Video Tutorial: iOS Animation with Swift Part 3: Transitions | Kodeco](https://www.kodeco.com/2269-video-tutorial-ios-animation-with-swift-part-3-transitions) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Demonstrates animated view transitions for changing screen content. Follow it when replacing a view hierarchy, keeping transition coordination separate from the destination controller’s business logic.
- [How To Make a Letter / Word Game with UIKit and Swift: Part 1/3 | Kodeco](https://www.kodeco.com/2187-how-to-make-a-letter-word-game-with-uikit-and-swift-part-1-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The first letter-game part builds UIKit board state and input handling around Swift. It is useful for seeing how game rules can remain separate from button and label presentation in an imperative UI.
- [How To Make a Letter / Word Game with UIKit and Swift: Part 2/3 | Kodeco](https://www.kodeco.com/2186-how-to-make-a-letter-word-game-with-uikit-and-swift-part-2-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The second letter-game part adds validation and progressive feedback to the UIKit board. Follow it to keep rule evaluation deterministic while presentation updates incrementally reflect user guesses.
- [How To Make a Letter / Word Game with UIKit and Swift: Part 3/3 | Kodeco](https://www.kodeco.com/2185-how-to-make-a-letter-word-game-with-uikit-and-swift-part-3-3) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The final letter-game part completes rounds, scoring and reset behavior. Its routing value is lifecycle separation: transient board state, game progression and UI animation should not be one mutable object.
- [Debugging UIKit Views with Reveal | Kodeco](https://www.kodeco.com/21462794-debugging-uikit-views-with-reveal) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Reveal is used to inspect UIKit view hierarchies and runtime geometry outside source-level breakpoints. It is valuable for diagnosing constraints and hidden overlays, with the caveat that tooling observations must be confirmed against supported app behavior.
- [How To Make A Simple Drawing App with UIKit and Swift | Kodeco](https://www.kodeco.com/1934-how-to-make-a-simple-drawing-app-with-uikit-and-swift) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** A UIKit drawing app manages brushes, colors and Core Graphics rendering as user input changes. Follow it to see how an editor separates gesture state from raster output, while considering undo and memory growth in production.
- [Integrating UIKit & SwiftUI | Kodeco](https://www.kodeco.com/19165608-integrating-uikit-swiftui) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Integrates SwiftUI into UIKit with UIHostingController and embeds UIKit through representable protocols and coordinators. Useful for planning incremental migration while making ownership and callback bridges explicit at each framework boundary.
- [UIKit Dynamics and Swift Tutorial: Tossing Views | Kodeco](https://www.kodeco.com/1860-uikit-dynamics-and-swift-tutorial-tossing-views) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses UIKit Dynamics to simulate tossing views with physical behavior. Follow it when motion should emerge from a physics engine, while keeping animator configuration and collision boundaries separate from view content.
- [UIKit Animation | Kodeco](https://www.kodeco.com/18411703-uikit-animation) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Introduces UIKit animation APIs for changing view properties over time. It helps select a suitable animation boundary and keep model state synchronized with the visual transition.
- [UIKit: Layout | Kodeco](https://www.kodeco.com/17344826-uikit-layout) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains UIKit layout using views, constraints, and system geometry. Follow it when debugging ambiguous or conflicting layouts, because hierarchy, intrinsic size, and constraint priority each affect the final frame.
- [How to Create an iOS Book Open Animation: Part 1 | Kodeco](https://www.kodeco.com/1719-how-to-create-an-ios-book-open-animation-part-1) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** This book-opening animation combines a custom collection-view layout with page-flip transitions. It is useful for understanding how geometry and interactive progress can drive a complex UIKit animation without baking movement into image assets.
- [How to Create an iOS Book Open Animation: Part 2 | Kodeco](https://www.kodeco.com/1718-how-to-create-an-ios-book-open-animation-part-2) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The book-opening animation finale completes page flips through custom collection-view layout and transition progress. Follow it to understand interactive geometry, where cancellation and partial progress must leave the layout coherent.
- [iOS 14 Tutorial: UICollectionView List | Kodeco](https://www.kodeco.com/16906182-ios-14-tutorial-uicollectionview-list) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a UICollectionView list with compositional layout, modern cell configuration, expandable sections, and section snapshots. Useful when migrating table-like UIKit screens to diffable collection views without giving up hierarchical disclosure behavior.
- [UIKit Fundamentals | Kodeco](https://www.kodeco.com/16124941-uikit-fundamentals) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Builds a small UIKit app to connect controls, view controllers, navigation, and project structure. Use it as a compact map of UIKit’s imperative lifecycle when evaluating a legacy screen or onboarding a SwiftUI-focused developer.
- [iOS Animation Tutorial: Introduction to Easy Animation | Kodeco](https://www.kodeco.com/1553-ios-animation-tutorial-introduction-to-easy-animation) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Uses Easy Animation for layer animations, sequences, and completion closures. Useful for comparing a convenience animation wrapper with direct Core Animation control when a product needs readable choreography but still must reason about timing and completion.
- [Easier Auto Layout: Coding Constraints in iOS 9 | Kodeco](https://www.kodeco.com/1169-easier-auto-layout-coding-constraints-in-ios-9) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The guide uses iOS 9 layout guides and anchors to replace verbose constraint construction, preserving explicit relationships while reducing boilerplate.
- [iOS Timer Tutorial | Kodeco](https://www.kodeco.com/113835-ios-timer-tutorial) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Explains Timer tolerance, background behavior, run-loop modes, stopping, and CADisplayLink for smooth visual updates. Useful for choosing a scheduling primitive based on whether work is periodic business logic or frame-synchronized presentation.
- [Pointer Interaction Tutorial for iOS: Supporting the Mouse and Trackpad | Kodeco](https://www.kodeco.com/10994775-pointer-interaction-tutorial-for-ios-supporting-the-mouse-and-trackpad) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** Adds UIKit pointer interactions and SwiftUI hover behavior, including custom pointer shapes, coordinated animations, and hover events. Useful for making iPad pointer support intentional rather than relying on default touch-era controls to behave well with a trackpad.
- [Beginning Core Data | Kodeco](https://www.kodeco.com/10794954-beginning-core-data) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The Core Data series covers entity modeling, relationships, saving, and fetching, providing a concrete baseline for evaluating persistence-layer choices.
- [Beginning iOS Animations | Kodeco](https://www.kodeco.com/10523008-beginning-ios-animations) — Kodeco / Ray Wenderlich archive · article catalogue
  **Published:** `2026-07-17`
  **NeKI brief:** The animation guide moves from property changes to transitions, giving a practical path for coordinating view motion rather than treating each effect as an isolated trick.
- [Automatic property observation in UIKit with @Observable](https://nilcoalescing.com/blog/AutomaticPropertyObservationInUIKitWithObservable) — Nil Coalescing · article catalogue
  **Published:** `2026-07-13`
  **NeKI brief:** Shows applying @Observable-style automatic property tracking outside SwiftUI, including UIKit. Use it when an imperative UI needs targeted change observation without manually maintaining a broad notification mechanism.
- [From Size Class to Available Space - Is horizontalSizeClass Still Reliable?](https://fatbobman.com/en/posts/from-size-class-to-available-space) — Fatbobman · article catalogue
  **Published:** `2026-06-17T14:00:00.000Z`
  **NeKI brief:** Explains why horizontalSizeClass is no longer a dependable width proxy once iPhone apps become freely resizable, and shifts layout decisions toward measured available space. The examples cover both SwiftUI and UIKit adaptation.
- [iOS 27: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-27-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2026-06-08T00:00:00-05:00`
  **NeKI brief:** Surveys notable UIKit additions in iOS 27 with an app-builder perspective, useful for identifying modernization opportunities before committing to broad UI rewrites.
- [Touch to Pixels: UI Pipeline Internals on iOS](https://blog.jacobstechtavern.com/p/ui-pipeline-internals) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2026-05-13T15:03:01.053Z`
  **NeKI brief:** Trace an iOS interaction from event delivery through main-thread state updates, layout, Core Animation transaction commit, render-server work, and GPU presentation. Use that pipeline to classify a hitch as input, CPU, layout, transaction, or rendering work before optimizing the wrong stage.
- [AttributedString attribute scopes](https://nilcoalescing.com/blog/AttributedStringAttributeScopes) — Nil Coalescing · article catalogue
  **Published:** `2026-04-06`
  **NeKI brief:** AttributedString attribute scopes constrain which custom and Foundation attributes are available through typed lookup. The article helps design safe rich-text transformations without stringly-typed keys or accidental scope collisions.
- [Is SwiftUI finally as fast as UIKit in iOS 26?](https://blog.jacobstechtavern.com/p/swiftui-vs-uikit) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2026-03-09T16:01:18.122Z`
  **NeKI brief:** Compare SwiftUI and UIKit performance with equivalent view hierarchies, realistic data, and measured scrolling or interaction workloads. Use profiling evidence to locate layout, diffing, or rendering bottlenecks, then bridge to UIKit only where a specific capability or performance constraint requires it.
- [2025: The Year SwiftUI Died](https://blog.jacobstechtavern.com/p/the-year-swiftui-died) — Jacob’s Tech Tavern · newsletter edition
  **Published:** `2025-11-17T16:03:10.524Z`
  **NeKI brief:** Examines SwiftUI production pain points through a 2025 retrospective, separating framework limitations from architectural misuse and identifying when teams should stabilize state, navigation, rendering, and interoperability boundaries instead of blaming declarative UI wholesale.
- [Grow on iOS 26 - Liquid Glass Adaptation in UIKit + SwiftUI Hybrid Architecture](https://fatbobman.com/en/posts/grow-on-ios26) — Fatbobman · article catalogue
  **Published:** `2025-11-12T14:12:00.000Z`
  **NeKI brief:** Documents Grow's iOS 26 Liquid Glass migration across UIKit and SwiftUI, including navigation refactors, sheet behavior, bar-button sizing, and CABackdropLayer side effects. Follow it for production integration pitfalls beyond sample code.
- [Integrating Device Camera in SwiftUI Apps](https://www.createwithswift.com/integrating-device-camera-in-swiftui-apps) — Create with Swift · article catalogue
  **Published:** `2025-10-21T12:59:53.000Z`
  **NeKI brief:** Integrates device-camera capture into a SwiftUI app through an appropriate framework bridge. Use it when a camera feature needs permission flow, capture lifecycle, and image handoff designed explicitly rather than a one-off picker.
- [iPhone 17 Screen Sizes](https://useyourloaf.com/blog/iphone-17-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2025-10-13T10:44:39+01:00`
  **NeKI brief:** Summarizes the 2025 iPhone 17 screen sizes and their display differences. Use it when checking layout assumptions, preview coverage, and responsive constraints for devices introduced with that generation.
- [Building a design system at Genius Scan | Swift by Sundell](https://www.swiftbysundell.com/articles/building-a-design-system-at-genius-scan) — Swift by Sundell · article catalogue
  **Published:** `2025-09-01`
  **NeKI brief:** Describes building a shared design system with reusable components, tokens, and constraints at Genius Scan. Useful for connecting SwiftUI component reuse to product consistency and team-scale maintenance.
- [MoPromoteKit: Modern and Beautiful Way to Promote Your Apps - iOS Dev Tools](https://iosdev.tools/blog/mopromotekit) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-18T15:01:54+00:00`
  **NeKI brief:** Profiles MoPromoteKit as modern and Beautiful Way to Promote Your Apps. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [FlipKit: Seamless 3D Flip Transitions for SwiftUI & UIKit - iOS Dev Tools](https://iosdev.tools/blog/flipkit) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-07-18T14:48:43+00:00`
  **NeKI brief:** Profiles FlipKit as seamless 3D Flip Transitions for SwiftUI & UIKit. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [iOS 26: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-26-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2025-06-10T00:00:00-05:00`
  **NeKI brief:** The UIKit additions are grouped by practical interaction improvements, offering an adoption checklist while requiring availability checks before treating them as universal APIs.
- [Tips and tricks for when using SwiftUI’s ViewBuilder | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-viewbuilder-tips-and-tricks) — Swift by Sundell · article catalogue
  **Published:** `2025-05-30`
  **NeKI brief:** Collects ViewBuilder techniques for conditional composition, custom containers, and readable APIs. Useful when designing result-builder-based components without hiding state or type constraints.
- [Using the dismiss action from the SwiftUI environment](https://nilcoalescing.com/blog/UsingTheDismissActionFromTheSwiftUIEnvironment) — Nil Coalescing · article catalogue
  **Published:** `2025-03-25`
  **NeKI brief:** Demonstrates SwiftUI's dismiss action from the environment for closing sheets, popovers, and navigation presentations. Useful for keeping dismissal owned by the presented context instead of passing imperative callbacks through reusable child views.
- [Access colors and images from asset catalog via static properties in Xcode 15](https://nilcoalescing.com/blog/Xcode15Assets) — Nil Coalescing · article catalogue
  **Published:** `2025-03-21`
  **NeKI brief:** Reviews Xcode 15 asset-catalog changes and their impact on app resources. Useful for auditing asset pipelines when adopting newer simulator, color, and symbol tooling.
- [SwiftUI Performance - How to use UIKit | Swift with Majid](https://swiftwithmajid.com/2025/03/04/swiftui-performance-how-to-use-uikit) — Swift with Majid · article catalogue
  **Published:** `2025-03-04T00:00:00+00:00`
  **NeKI brief:** Explains selectively replacing expensive SwiftUI portions with UIKit when profiling identifies a real rendering bottleneck. Useful as a measured interoperability fallback rather than a default architectural preference.
- [Tapping on Stack Views](https://useyourloaf.com/blog/tapping-on-stack-views) — Use Your Loaf · article catalogue
  **Published:** `2025-02-24T11:01:09+00:00`
  **NeKI brief:** Explains why tapping empty space in a SwiftUI stack may not trigger a gesture and how contentShape changes hit testing. Useful for reliable row and card interactions.
- [Animate UIKit views with SwiftUI animations in iOS 18](https://nilcoalescing.com/blog/AnimateUIKitViewsWithSwiftUIAnimations) — Nil Coalescing · article catalogue
  **Published:** `2025-02-19`
  **NeKI brief:** Shows how iOS 18 lets UIKit views participate in SwiftUI animation transactions, using UIViewRepresentable-backed views and the new animation bridge. Apply it when incrementally adding SwiftUI motion to an existing UIKit screen while keeping UIKit layout and lifecycle ownership.
- [SQLiteData: A SwiftData Alternative](https://www.pointfree.co/blog/posts/168-sharinggrdb-a-swiftdata-alternative) — Point-Free · article catalogue
  **Published:** `2025-02-14T17:00:00Z`
  **NeKI brief:** Introduces SharingGRDB as a SQLite-backed state-sharing approach for SwiftUI, combining persistence with observation. Useful when evaluating a relational alternative to SwiftData for shared, queryable application state.
- [IQKeyboardManager: Manage Your Keyboard in iOS with Ease - iOS Dev Tools](https://iosdev.tools/blog/iqkeyboardmanager) — iOS Dev Tools Blog · article catalogue
  **Published:** `2025-02-13T14:22:00+00:00`
  **NeKI brief:** Profiles IQKeyboardManager as manage Your Keyboard in iOS with Ease. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Provisional Authorization of User Notificatons](https://useyourloaf.com/blog/provisional-authorization-of-user-notificatons) — Use Your Loaf · article catalogue
  **Published:** `2025-02-10T10:47:19+00:00`
  **NeKI brief:** Explains provisional notification authorization, which delivers quietly before a full permission prompt. Use it when an app can demonstrate notification value without interrupting first-run onboarding.
- [Introducing UIGestureRecognizerRepresentable protocol in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2024/12/17/introducing-uigesturerecognizerrepresentable-protocol-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2024-12-17T00:00:00+00:00`
  **NeKI brief:** Introduces UIGestureRecognizerRepresentable as a focused bridge for UIKit gesture recognizers in SwiftUI. It preserves recognizer-specific behavior without wrapping an entire view controller, while coordinator updates remain essential for delegate-driven state.
- [The power of previews in Xcode | Swift with Majid](https://swiftwithmajid.com/2024/11/26/the-power-of-previews-in-xcode) — Swift with Majid · article catalogue
  **Published:** `2024-11-26T00:00:00+00:00`
  **NeKI brief:** Builds reusable Xcode preview environments for SwiftUI and UIKit by combining previewable state with PreviewModifier-based setup.
- [Automatic Trait Tracking](https://useyourloaf.com/blog/automatic-trait-tracking) — Use Your Loaf · article catalogue
  **Published:** `2024-11-11T09:42:15+00:00`
  **NeKI brief:** Explains iOS 18 UIKit automatic trait tracking: supported layout and configuration callbacks record traits accessed during execution, then invalidate the view when those traits change, removing manual trait-change registration.
- [Exploring Apple Intelligence: Writing Tools](https://www.createwithswift.com/exploring-apple-intelligence-writing-tools) — Create with Swift · article catalogue
  **Published:** `2024-11-01T19:17:12.000Z`
  **NeKI brief:** Covers Writing Tools across SwiftUI and UIKit, including intelligent animation and ecosystem integration. Use it to compare framework-specific adoption paths and identify where text-editing controls can inherit system writing assistance.
- [iPhone 16 Screen Sizes](https://useyourloaf.com/blog/iphone-16-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2024-09-16T10:44:39+01:00`
  **NeKI brief:** Records iPhone 16 point and pixel dimensions, scale factors, size classes, and safe-area insets, including the new Pro sizes and camera-control hardware. Use it as a device-layout reference when validating adaptive constraints and preview coverage.
- [Recreating Readable Content Guide Sizing in SwiftUI | Swiftjective-C](https://swiftjectivec.com/Readable-Content-Size-in-SwiftUI) — Swiftjective-C · article catalogue
  **Published:** `2024-09-15T00:00:00-05:00`
  **NeKI brief:** Recreating readable-content sizing in SwiftUI constrains line length independently of the screen, preserving legibility while requiring responsive behavior for compact widths.
- [Animating SF Symbols on iOS 18 – Donny Wals](https://www.donnywals.com/animating-sf-symbols-on-ios-18) — Donny Wals · article catalogue
  **Published:** `2024-09-04T07:38:55+00:00`
  **NeKI brief:** Uses iOS 18 SF Symbol animation APIs to express state changes through semantic symbol effects. Useful for lightweight feedback that remains aligned with the symbol's meaning and accessibility labels.
- [UIKit and the Composable Architecture](https://www.pointfree.co/blog/posts/150-uikit-and-the-composable-architecture) — Point-Free · article catalogue
  **Published:** `2024-08-15T00:00:00Z`
  **NeKI brief:** Shows how UIKit view controllers can host Composable Architecture stores while keeping state and effects outside imperative view code. The integration pattern helps migrate screens incrementally without forcing an all-at-once SwiftUI rewrite.
- [Swift Navigation: Powerful navigation tools for all Swift platforms](https://www.pointfree.co/blog/posts/149-swift-navigation-powerful-navigation-tools-for-all-swift-platforms) — Point-Free · article catalogue
  **Published:** `2024-08-05T00:00:00Z`
  **NeKI brief:** Presents composable navigation tools for Swift across Apple platforms, emphasizing state-driven routes and testable destinations. Useful when navigation logic has outgrown direct view-to-view links.
- [A preview of our upcoming UIKitNavigation library](https://www.pointfree.co/blog/posts/145-a-preview-of-our-upcoming-uikitnavigation-library) — Point-Free · article catalogue
  **Published:** `2024-06-18T00:00:00Z`
  **NeKI brief:** UIKitNavigation previews a navigation layer that makes UIKit state-driven while retaining imperative controllers. The design is useful for assessing migration seams and lifecycle ownership before depending on a beta abstraction.
- [What is new in SwiftUI after WWDC 24 | Swift with Majid](https://swiftwithmajid.com/2024/06/10/what-is-new-in-swiftui-after-wwdc24) — Swift with Majid · article catalogue
  **Published:** `2024-06-10T00:00:00+00:00`
  **NeKI brief:** Summarizes WWDC24 SwiftUI additions across scrolling, presentation, and layout, emphasizing incremental framework improvements. Use it as a routing map to focused API articles, then verify availability and behavior against the deployment target.
- [iOS 18: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-18-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2024-06-03T00:00:00-05:00`
  **NeKI brief:** The iOS 18 UIKit survey identifies framework additions worth evaluating, while availability guards and deployment targets determine whether each can enter production code.
- [Preparing your app for VoiceOver: MagicTap](https://www.createwithswift.com/preparing-your-app-for-voiceover-magictap) — Create with Swift · article catalogue
  **Published:** `2024-05-31T13:11:04.000Z`
  **NeKI brief:** Uses VoiceOver's Magic Tap gesture to expose a context-appropriate primary action, with SwiftUI and UIKit integration examples. It is valuable for media and hands-busy flows where a two-finger double-tap should do one predictable thing.
- [This is what peak UIKit looks like](https://www.pointfree.co/blog/posts/140-this-is-what-peak-uikit-looks-like) — Point-Free · article catalogue
  **Published:** `2024-05-27T00:00:00Z`
  **NeKI brief:** The peak UIKit discussion treats view controllers, state, and navigation as explicit seams rather than incidental callbacks. It is useful for evaluating imperative architecture with the same ownership and testing discipline applied to SwiftUI.
- [iPad 2024 Screen Sizes](https://useyourloaf.com/blog/ipad-2024-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2024-05-13T10:05:13+01:00`
  **NeKI brief:** Summarizes the 2024 iPad Pro and Air point/pixel sizes, scale factors, size classes, safe areas, and landscape camera changes. Keep it as a concrete geometry reference when testing adaptive layouts across the new 11- and 13-inch models.
- [Preparing your App for VoiceOver: Headers and Heading Level](https://www.createwithswift.com/preparing-your-app-for-voice-over-headers-and-heading-level) — Create with Swift · article catalogue
  **Published:** `2024-03-19T14:00:15.000Z`
  **NeKI brief:** Uses heading traits and heading levels to make VoiceOver rotor navigation useful in structured screens. The design decision is to mark real section boundaries, not every visually prominent label.
- [UIViewKit: Make Designing and Setting up UIKit Effortless - iOS Dev Tools](https://iosdev.tools/blog/uiviewkit) — iOS Dev Tools Blog · article catalogue
  **Published:** `2024-02-24T10:36:53+00:00`
  **NeKI brief:** Profiles UIViewKit as make Designing and Setting up UIKit Effortless. Use it when evaluating whether this tool or package fits an Apple-platform development, testing, or delivery workflow.
- [Exploring Property Wrappers in SwiftUI - @UIApplicationDelegateAdaptor, @AccessibilityFocusState, @FocusedObject, @FocusedValue, and @FocusedBinding](https://fatbobman.com/en/posts/exploring-swiftui-property-wrappers-4) — Fatbobman · article catalogue
  **Published:** `2024-02-07T04:00:00.000Z`
  **NeKI brief:** Explains @AccessibilityFocusState for binding SwiftUI state to the element VoiceOver should focus, alongside related focus wrappers. The mechanism is useful after navigation or validation when focus must move deliberately.
- [Preparing your App for VoiceOver: Accessibility Actions](https://www.createwithswift.com/accessibility-actions) — Create with Swift · article catalogue
  **Published:** `2023-12-19T14:00:55.000Z`
  **NeKI brief:** Shows adding named accessibility actions to SwiftUI controls so VoiceOver users can invoke secondary operations without relying on hidden gestures. The examples clarify when actions belong on a control versus separate elements.
- [Preparing your App for VoiceOver: Accessibility Value](https://www.createwithswift.com/preparing-your-app-for-voice-over-accessibility-value-3) — Create with Swift · article catalogue
  **Published:** `2023-11-14T14:00:44.000Z`
  **NeKI brief:** Demonstrates supplying an accessibility value that describes a control's current state, such as a selected setting or progress. Keeping label and value separate lets VoiceOver announce both identity and changing status clearly.
- [Adding custom gestures to an AR application with SwiftUI](https://www.createwithswift.com/adding-custom-gestures-to-an-ar-application-with-swiftui) — Create with Swift · article catalogue
  **Published:** `2023-11-10T14:59:20.000Z`
  **NeKI brief:** Adds custom gestures to an AR experience by bridging SwiftUI and UIKit through a coordinator and attaching recognizers to ARView. Useful when RealityKit interaction needs gesture-recognizer capabilities that are not expressed directly by the surrounding SwiftUI hierarchy.
- [Custom Traits and SwiftUI](https://useyourloaf.com/blog/custom-traits-and-swiftui) — Use Your Loaf · article catalogue
  **Published:** `2023-11-06T10:13:15+00:00`
  **NeKI brief:** Explains defining custom UIKit traits and allowing them to interoperate with SwiftUI's environment from iOS 17 onward. Useful for carrying app-specific presentation or configuration values across mixed UIKit and SwiftUI hierarchies.
- [Registering For Trait Changes](https://useyourloaf.com/blog/registering-for-trait-changes) — Use Your Loaf · article catalogue
  **Published:** `2023-10-30T11:37:54+00:00`
  **NeKI brief:** Replaces broad traitCollectionDidChange handling with iOS 17 registration for specific UITrait changes, then updates only the layout or configuration affected. The narrower invalidation model reduces unnecessary work while keeping adaptive UIKit behavior explicit.
- [Ensure Visual Accessibility: supporting the Large Content Viewer](https://www.createwithswift.com/ensure-visual-accessibility-supporting-the-large-content-viewer) — Create with Swift · article catalogue
  **Published:** `2023-10-26T15:40:38.000Z`
  **NeKI brief:** Explains opting controls into the Large Content Viewer so small icons can be magnified on demand. It is a targeted accommodation for compact toolbars where permanently enlarging every control would damage layout.
- [Mastering TipKit - Advanced](https://fatbobman.com/en/posts/mastering-tipkit-advance) — Fatbobman · article catalogue
  **Published:** `2023-10-25T00:12:00.000Z`
  **NeKI brief:** TipKit's advanced rules combine parameterized eligibility, event donation, invalidation, and display policy. The article is useful for diagnosing why a contextual tip remains hidden or reappears after seemingly successful user education.
- [Preparing your App for VoiceOver: use Accessibility Label](https://www.createwithswift.com/preparing-your-app-for-voiceover-use-accessibility-label) — Create with Swift · article catalogue
  **Published:** `2023-10-24T13:00:08.000Z`
  **NeKI brief:** Shows assigning concise accessibility labels that identify what an element does, rather than repeating visible decoration. The label becomes the stable VoiceOver-facing name used by navigation and UI-test queries.
- [How to copy text to the clipboard in iOS | Sarunw](https://sarunw.com/posts/how-to-copy-text-to-clipboard-in-ios) — Sarunw · article catalogue
  **Published:** `2023-10-23`
  **NeKI brief:** Uses UIPasteboard.general to write and read string data, then separates the clipboard operation from the UI that triggers it. Useful when implementing copy actions that must also support later inspection or paste flows.
- [Content Unavailable Views](https://useyourloaf.com/blog/content-unavailable-views) — Use Your Loaf · article catalogue
  **Published:** `2023-10-16T12:34:38+01:00`
  **NeKI brief:** Compares SwiftUI ContentUnavailableView with UIKit’s UIContentUnavailableConfiguration, showing how labels, descriptions, actions, and state-driven updates produce consistent empty, error, and no-results screens.
- [How to request users to review your app in UIKit | Sarunw](https://sarunw.com/posts/how-to-request-users-to-review-app-in-uikit) — Sarunw · article catalogue
  **Published:** `2023-10-16`
  **NeKI brief:** Shows SKStoreReviewController's requestReview entry point and its system-imposed limits: calls are requests, not immediate prompts, and production frequency is controlled by StoreKit. Use the guidance to choose a contextually appropriate success moment.
- [Understanding the Accessible User Interface](https://www.createwithswift.com/understanding-the-accessible-user-interface) — Create with Swift · article catalogue
  **Published:** `2023-10-05T14:33:18.000Z`
  **NeKI brief:** Explains accessible interface fundamentals for Apple-platform apps, connecting labels, traits, contrast, and Dynamic Type to usable controls. Treat accessibility as interaction design and verify with assistive technologies.
- [UIKit View Lifecycle - viewIsAppearing](https://useyourloaf.com/blog/uikit-view-lifecycle-viewisappearing) — Use Your Loaf · article catalogue
  **Published:** `2023-09-25T10:30:10+01:00`
  **NeKI brief:** Clarifies where iOS 17’s back-deployable viewIsAppearing callback fits between viewWillAppear and viewDidAppear, including why its timing gives UIKit views updated geometry and traits for appearance-dependent setup.
- [iPhone 15 Screen Sizes](https://useyourloaf.com/blog/iphone-15-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2023-09-18T10:13:22+01:00`
  **NeKI brief:** Lists iPhone 15 and Pro dimensions, resolutions, scale factors, size classes, and safe-area differences after Dynamic Island reached every model. Use the measurements to check assumptions that previously depended on the notch or the discontinued mini size.
- [How to convert between NSAttributedString and AttributedString | Sarunw](https://sarunw.com/posts/how-to-convert-between-nsattributedstring-and-attributedstring) — Sarunw · article catalogue
  **Published:** `2023-08-21`
  **NeKI brief:** Uses each type's bridging initializer to move between Foundation's NSAttributedString and Swift's AttributedString. It is useful when SwiftUI and UIKit APIs meet, but the conversion boundary should remain explicit so attribute loss is visible.
- [Vending Non-Mutating Data in SwiftUI | Swiftjective-C](https://swiftjectivec.com/Pass-Non-Mutating-Data-in-SwiftUI) — Swiftjective-C · article catalogue
  **Published:** `2023-08-07T00:00:00-05:00`
  **NeKI brief:** Passes immutable data through SwiftUI views, clarifying when value flow can replace bindings and reduce accidental mutation surfaces.
- [How to add a Toolbar in UINavigationController | Sarunw](https://sarunw.com/posts/how-to-add-toolbar-in-uikit) — Sarunw · article catalogue
  **Published:** `2023-07-24`
  **NeKI brief:** Shows the concrete UINavigationController steps for configuring toolbarItems, enabling the navigation controller’s toolbar, and placing flexible spaces or controls so a UIKit toolbar appears and lays out as intended.
- [Built-in symbol animations in UIKit controls | Sarunw](https://sarunw.com/posts/built-in-symbol-animations-in-uikit-controls) — Sarunw · article catalogue
  **Published:** `2023-06-29`
  **NeKI brief:** Uses UIButton and other UIKit controls' symbol animation property introduced with iOS 17 to opt into or out of built-in SF Symbol transitions. It provides a state-driven alternative to manually launching symbolEffect animations.
- [#Preview SwiftUI Views using Macros - SwiftLee](https://www.avanderlee.com/xcode/preview-swiftui-uikit-appkit-views) — Antoine van der Lee articles · article catalogue
  **Published:** `2023-06-27T07:35:07+00:00`
  **NeKI brief:** Uses the #Preview macro to render SwiftUI, UIKit, and AppKit views, including wrapper setup for controller-based components. Useful for shortening visual feedback loops across mixed UI stacks.
- [Animate SF Symbols with symbolEffect | Sarunw](https://sarunw.com/posts/animate-sf-symbols-with-symboleffect) — Sarunw · article catalogue
  **Published:** `2023-06-22`
  **NeKI brief:** Introduces SwiftUI's symbolEffect modifier and its trigger-driven behaviors for animating SF Symbols in iOS 17. Follow it when choosing repeat, value-change, or discrete effects instead of coordinating custom animation state.
- [How to preview UIViewController in Xcode Previews | Sarunw](https://sarunw.com/posts/xcode-previews-with-uiviewcontroller) — Sarunw · article catalogue
  **Published:** `2023-06-08`
  **NeKI brief:** Wraps a UIViewController in UIViewControllerRepresentable so programmatic or storyboard controllers can render in Xcode Previews. The helper and storyboard-loading variants make UIKit previewability incremental rather than requiring a SwiftUI rewrite.
- [What's new in SF Symbols 5 | Sarunw](https://sarunw.com/posts/whats-new-in-sf-symbols-5) — Sarunw · article catalogue
  **Published:** `2023-06-07`
  **NeKI brief:** Covers SF Symbols 5 animation capabilities, including symbolEffect behaviors and customization of layers and timing. It is a versioned design-and-implementation route for adding motion while respecting symbol rendering structure.
- [Xcode Previews with UIKit and AppKit in Xcode 15 | Sarunw](https://sarunw.com/posts/xcode-previews-with-uikit-appkit-in-xcode-15) — Sarunw · article catalogue
  **Published:** `2023-06-06`
  **NeKI brief:** Explains Xcode 15's UIKit and AppKit preview support through UIViewRepresentable and UIViewControllerRepresentable wrappers. The same bridge lets teams preview existing imperative components while keeping production ownership in UIKit or AppKit.
- [iOS 17: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-17-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2023-06-05T00:00:00-05:00`
  **NeKI brief:** The iOS 17 UIKit overview is useful for identifying adoption candidates, but every change still needs deployment-target and availability validation.
- [How to preview UIView in Xcode Previews | Sarunw](https://sarunw.com/posts/xcode-previews-with-uiview) — Sarunw · article catalogue
  **Published:** `2023-06-05`
  **NeKI brief:** Demonstrates previewing a programmatically built UIView via UIViewRepresentable and notes lifecycle caveats around construction. This provides a focused visual feedback loop for UIKit components without adding an Interface Builder representation.
- [What is contentInset in a scroll view | Sarunw](https://sarunw.com/posts/what-is-contentinset-in-scrollable-content) — Sarunw · article catalogue
  **Published:** `2023-05-18`
  **NeKI brief:** Separates UIScrollView contentInset from safe-area adjustment and explains how the inset changes where content begins and ends. The model helps diagnose unexpected padding in UIKit scrolling layouts instead of compensating with arbitrary view offsets.
- [How to use AttributedString in UIKit | Sarunw](https://sarunw.com/posts/how-to-use-attributedstring-in-uikit) — Sarunw · article catalogue
  **Published:** `2023-05-10`
  **NeKI brief:** Bridges Swift's AttributedString into UIKit controls through NSAttributedString initializers, letting modern rich-text data feed legacy labels and text views. The conversion is a useful boundary during mixed SwiftUI/UIKit migrations.
- [How to make Large size ProgressView in SwiftUI | Sarunw](https://sarunw.com/posts/progressview-size) — Sarunw · article catalogue
  **Published:** `2023-05-01`
  **NeKI brief:** Explains why SwiftUI's ProgressView does not accept UIKit-style sizing directly, then uses the control's style and frame behavior to achieve a large indicator. Useful when migrating an existing UIKit progress affordance without assuming size maps one-to-one.
- [Configure Launch screen in UIKit without Storyboard | Sarunw](https://sarunw.com/posts/launch-screen-without-storyboard) — Sarunw · article catalogue
  **Published:** `2023-04-25`
  **NeKI brief:** Uses the iOS 14 information-property-list launch-screen configuration to remove a UIKit storyboard dependency. The article is a practical migration checklist: move static launch appearance into plist keys, but keep runtime UI out of the launch screen contract.
- [Configure Different Launch screens based on URL Scheme | Sarunw](https://sarunw.com/posts/launch-screen-url-scheme) — Sarunw · article catalogue
  **Published:** `2023-04-12`
  **NeKI brief:** Configures multiple iOS 14 launch-screen definitions and selects one through URL-scheme metadata. This supports branded entry points while preserving the launch screen's static-only constraint and keeping scheme selection in configuration.
- [How to Hide Navigation Bar on Tap in UIKit | Sarunw](https://sarunw.com/posts/hide-navigation-bar-on-tap-in-uikit) — Sarunw · article catalogue
  **Published:** `2023-04-06`
  **NeKI brief:** Adds a tap gesture that toggles navigation and toolbar visibility in UIKit. The interaction is useful for immersive content, but gesture ownership and animated bar transitions must coexist with existing scroll and accessibility behavior.
- [How to Hide Toolbar on Scroll in iOS | Sarunw](https://sarunw.com/posts/hide-toolbar-on-scroll-in-uikit) — Sarunw · article catalogue
  **Published:** `2023-03-27`
  **NeKI brief:** Uses scroll callbacks to hide or reveal a UIKit toolbar as content moves. The pattern improves reading space, but requires threshold and direction handling to avoid flicker during small, noisy scroll deltas.
- [Context Menus for Tables](https://useyourloaf.com/blog/context-menus-for-tables) — Use Your Loaf · article catalogue
  **Published:** `2023-03-13T10:17:11+00:00`
  **NeKI brief:** Uses iOS 16 item-based context menus on selectable List or Table containers to vary actions with the current selection. This provides batch operations without manually inspecting selection state inside every row’s ordinary long-press menu.
- [How to Hide Navigation Bar when Keyboard is shown in UIKit | Sarunw](https://sarunw.com/posts/hide-navigation-bar-when-keyboard-appears) — Sarunw · article catalogue
  **Published:** `2023-03-13`
  **NeKI brief:** Observes keyboard notifications and adjusts UIKit navigation-bar visibility while text input is active. The workflow must restore state on every keyboard transition and account for interactive dismissal to avoid leaving bars hidden.
- [How to Play Haptic Feedback or Vibrate using UIFeedbackGenerator | Sarunw](https://sarunw.com/posts/play-haptic-feedback-using-uifeedbackgenerator) — Sarunw · article catalogue
  **Published:** `2023-03-02`
  **NeKI brief:** Uses UIFeedbackGenerator subclasses for selection, impact, and notification haptics, matching feedback type to interaction meaning. Generators provide system-tuned output, but should be prepared and triggered sparingly so feedback reinforces rather than distracts.
- [How to Hide Navigation Bar on Scroll in UIKit | Sarunw](https://sarunw.com/posts/hide-navigation-bar-on-scroll-in-uikit) — Sarunw · article catalogue
  **Published:** `2023-02-27`
  **NeKI brief:** Hides a UIKit navigation bar in response to scroll direction, recovering vertical content space. A robust implementation needs thresholds and state tracking so bounce and tiny deltas do not cause visible bar flicker.
- [Observing the content offset of a SwiftUI ScrollView | Swift by Sundell](https://www.swiftbysundell.com/articles/observing-swiftui-scrollview-content-offset) — Swift by Sundell · article catalogue
  **Published:** `2023-02-09`
  **NeKI brief:** Shows observing a SwiftUI ScrollView's content offset through preference propagation. Use it when implementing sticky headers, scroll-aware effects, or analytics without replacing ScrollView with a custom UIKit bridge.
- [iPad Customizable Toolbars](https://useyourloaf.com/blog/ipad-customizable-toolbars) — Use Your Loaf · article catalogue
  **Published:** `2023-02-06T10:20:25+00:00`
  **NeKI brief:** Explains iPadOS 16 toolbar placements for primary, secondary, leading, and trailing actions, then connects them to user-customizable toolbar configuration. Semantic placement lets the system adapt controls across iPad, iPhone, and Mac while preserving action priority.
- [Changing orientation for a single screen in SwiftUI](https://www.polpiella.dev/changing-orientation-for-a-single-screen-in-swiftui) — Pol Piella · article catalogue
  **Published:** `2023-02-01T00:00:00.000Z`
  **NeKI brief:** Presents a per-screen orientation approach for SwiftUI that bridges into UIKit, changing the supported interface orientations while a particular screen is active and restoring the app-wide policy afterward. Useful for flows such as media or camera interfaces.
- [How to use SwiftUI as UIView in Storyboard | Sarunw](https://sarunw.com/posts/swiftui-view-as-uiview-in-storyboard) — Sarunw · article catalogue
  **Published:** `2023-01-30`
  **NeKI brief:** Wraps a SwiftUI view for storyboard UIKit integration, preserving UIKit ownership while establishing a narrow hosting boundary for incremental migration.
- [How to manage Safe Area insets in Flutter | Sarunw](https://sarunw.com/posts/flutter-safe-area) — Sarunw · article catalogue
  **Published:** `2023-01-25`
  **NeKI brief:** Safe-area insets describe where system UI can obscure Flutter content, so padding should derive from the framework's inset value rather than fixed device constants. This keeps layouts resilient across notches and system bars.
- [How to use SwiftUI in Storyboard using UIHostingController subclass | Sarunw](https://sarunw.com/posts/swiftui-view-in-uikit-using-uihostingcontroller-subclass) — Sarunw · article catalogue
  **Published:** `2023-01-23`
  **NeKI brief:** Shows a custom UIHostingController subclass for placing SwiftUI in storyboard positions where IBSegueAction is unavailable, such as an initial controller, navigation root, or tab. The subclass fixes its generic root view and implements init(coder:).
- [How to use SwiftUI as UIViewController in Storyboard | Sarunw](https://sarunw.com/posts/swiftui-view-as-uiviewcontroller-in-storyboard) — Sarunw · article catalogue
  **Published:** `2023-01-19`
  **NeKI brief:** Embedding a SwiftUI view in a storyboard uses a hosting controller as the UIKit lifecycle boundary. The pattern preserves storyboard navigation while making environment injection and size negotiation explicit at the bridge.
- [Where is Info.plist in Xcode 13 | Sarunw](https://sarunw.com/posts/where-is-info-plist) — Sarunw · article catalogue
  **Published:** `2023-01-17`
  **NeKI brief:** Modern Xcode projects can generate Info.plist content from target settings, so a physical file may be absent while the app still receives a built plist. The distinction matters when diagnosing bundle metadata or migration scripts.
- [Using SwiftUI in UIKit as UIView | Sarunw](https://sarunw.com/posts/swiftui-view-as-uiview) — Sarunw · article catalogue
  **Published:** `2023-01-12`
  **NeKI brief:** A `UIHostingController` can expose SwiftUI content to UIKit, while `UIHostingConfiguration` offers a lighter cell-oriented path on newer systems. The choice depends on lifecycle ownership, sizing, and deployment targets.
- [Splash screen vs Launch screen in iOS | Sarunw](https://sarunw.com/posts/splash-screen-vs-launch-screen) — Sarunw · article catalogue
  **Published:** `2023-01-10`
  **NeKI brief:** A launch screen is a system-controlled snapshot shown while the app starts, whereas a splash screen is app content shown after launch. Keeping them separate avoids delaying readiness with branding animation.
- [Using SwiftUI in UIKit as UIViewController | Sarunw](https://sarunw.com/posts/swiftui-view-as-uiviewcontroller) — Sarunw · article catalogue
  **Published:** `2023-01-04`
  **NeKI brief:** Hosts SwiftUI inside a UIViewController, useful for UIKit coordinators that need lifecycle and presentation control around a declarative child view.
- [How to fix preferredStatusBarStyle not getting called | Sarunw](https://sarunw.com/posts/preferredstatusbarstyle-not-getting-called) — Sarunw · article catalogue
  **Published:** `2022-11-22`
  **NeKI brief:** Diagnoses preferredStatusBarStyle not being called, tracing container ownership and appearance forwarding instead of changing unrelated view code or global styling.
- [SwiftUI Button: Basic usage | Sarunw](https://sarunw.com/posts/swiftui-button-basic) — Sarunw · article catalogue
  **Published:** `2022-11-16`
  **NeKI brief:** Builds a semantic SwiftUI Button, keeping action ownership and label content separate for accessibility, testing, styling, and predictable interaction.
- [How to find a font name of a custom font in iOS | Sarunw](https://sarunw.com/posts/how-to-find-font-name-in-ios) — Sarunw · article catalogue
  **Published:** `2022-11-12`
  **NeKI brief:** Finds a font's PostScript name for iOS registration, avoiding silent fallback when custom font files use different display names.
- [How to change Status Bar text color in iOS | Sarunw](https://sarunw.com/posts/change-status-bar-text-color-in-uikit) — Sarunw · article catalogue
  **Published:** `2022-11-09`
  **NeKI brief:** Changes UIKit status-bar text appearance through the owning controller, clarifying why child views alone may not receive style callbacks.
- [How to Upload dSYM to Firebase using upload_symbols_to_crashlytics and SPM | Sarunw](https://sarunw.com/posts/upload-dsym-to-firebase-with-fastlane) — Sarunw · article catalogue
  **Published:** `2022-10-23`
  **NeKI brief:** Uploads dSYM files to Firebase Crashlytics with Fastlane and SPM, preserving symbolication when Xcode build artifacts change across release configurations.
- [How to create Rounded Corners Button in UIKit | Sarunw](https://sarunw.com/posts/uikit-rounded-corners-button) — Sarunw · article catalogue
  **Published:** `2022-09-26`
  **NeKI brief:** Creates rounded UIKit buttons with layer-backed styling, accounting for control state, dynamic content, and minimum deployment differences across supported systems.
- [Aspect Fit Layout Guide](https://useyourloaf.com/blog/aspect-fit-layout-guide) — Use Your Loaf · article catalogue
  **Published:** `2022-09-19T10:51:35+01:00`
  **NeKI brief:** Explains aspect-fit layout constraints. Use it when UIKit content must preserve proportions while fitting within changing container bounds.
- [SwiftUI List: Basic usage | Sarunw](https://sarunw.com/posts/swiftui-list-basic) — Sarunw · article catalogue
  **Published:** `2022-09-15`
  **NeKI brief:** Introduces SwiftUI List as a semantic scrolling container, separating row identity and content construction from table-style behavior across platforms.
- [iPhone 14 Screen Sizes](https://useyourloaf.com/blog/iphone-14-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2022-09-12T10:56:55+01:00`
  **NeKI brief:** Records the iPhone 14 generation’s point and pixel dimensions, scale factors, size classes, and safe-area insets, including the Dynamic Island change on Pro models. Use it when legacy device geometry still matters to adaptive layout and regression testing.
- [SF Font Expanded, Condensed, and Compressed: Three New font width styles in iOS 16 | Sarunw](https://sarunw.com/posts/sf-font-width-styles) — Sarunw · article catalogue
  **Published:** `2022-09-08`
  **NeKI brief:** Explains SF font width styles such as expanded and condensed. Use it when fitting text density while preserving the system typeface and Dynamic Type behavior.
- [How to use UIFont in SwiftUI Font | Sarunw](https://sarunw.com/posts/uifont-to-font) — Sarunw · article catalogue
  **Published:** `2022-09-06`
  **NeKI brief:** Bridges UIFont into SwiftUI Font, retaining UIKit typography choices when migrating a design system incrementally across existing screens.
- [Accessibility in SwiftUI explained for UIKit developers - SwiftLee](https://www.avanderlee.com/swiftui/accessibility-uikit-developers) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-09-05T23:00:00+00:00`
  **NeKI brief:** Maps UIKit accessibility concepts to SwiftUI modifiers for labels, traits, grouping, and adjustable controls. Useful for porting accessibility behavior deliberately instead of assuming visual SwiftUI structure is automatically semantic.
- [UIViewRepresentable explained to host UIView instances in SwiftUI](https://www.avanderlee.com/swiftui/integrating-swiftui-with-uikit) — Antoine van der Lee articles · article catalogue
  **Published:** `2022-07-26T07:19:53+00:00`
  **NeKI brief:** Wraps a UIView inside UIViewRepresentable and coordinates make/update lifecycle methods with SwiftUI state. Useful for incremental UIKit-to-SwiftUI migration when a control has no native SwiftUI equivalent.
- [Variable Color in SF Symbols 4 | Sarunw](https://sarunw.com/posts/sf-symbols-variable-color) — Sarunw · article catalogue
  **Published:** `2022-07-25`
  **NeKI brief:** Uses SF Symbols variable color rendering, choosing hierarchical layers that communicate state without shipping custom colored artwork or separate image assets.
- [UIPasteBoard's privacy change in iOS 16 | Sarunw](https://sarunw.com/posts/uipasteboard-privacy-change-ios16) — Sarunw · article catalogue
  **Published:** `2022-07-11`
  **NeKI brief:** Explains UIPasteboard privacy changes in iOS 16, helping apps avoid unexpected paste prompts through deliberate clipboard access and user actions.
- [iOS 16: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-16-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2022-06-08T00:00:00-05:00`
  **NeKI brief:** The iOS 16 UIKit overview identifies adoption candidates, while availability checks and deployment targets decide whether each feature is usable in a shipping app.
- [Send Events from SwiftUI to UIKit and Vice Versa | Swiftjective-C](https://swiftjectivec.com/Events-From-SwiftUI-to-UIKit-and-Vice-Versa) — Swiftjective-C · article catalogue
  **Published:** `2022-05-02T00:00:00-05:00`
  **NeKI brief:** Bridged SwiftUI and UIKit events need a narrow coordination boundary so state mutations and navigation do not leak across framework ownership.
- [iOS Scene Delegates and External Screens](https://useyourloaf.com/blog/ios-scene-delegates-and-external-screens) — Use Your Loaf · article catalogue
  **Published:** `2022-04-25T13:07:14+01:00`
  **NeKI brief:** Coordinates scene delegates and external screens, clarifying which window owns secondary-display content when an iOS app presents more than one scene.
- [Using Xcode Previews for UIKit | Swiftjective-C](https://swiftjectivec.com/Using-Xcode-Previews-for-UIKit) — Swiftjective-C · article catalogue
  **Published:** `2022-03-14T00:00:00-05:00`
  **NeKI brief:** Shows UIKit views in Xcode previews, reducing iteration cost for legacy screens while preserving UIKit ownership instead of forcing an immediate SwiftUI rewrite.
- [Using a SwiftUI View in a UIKit App as an individual component](https://www.createwithswift.com/using-a-swiftui-view-in-a-uikit-app-as-an-individual-component) — Create with Swift · article catalogue
  **Published:** `2022-03-03T16:00:00.000Z`
  **NeKI brief:** Shows embedding an individual SwiftUI view inside a UIKit app as a reusable component. Use a hosting controller boundary to keep ownership, sizing, and state flow explicit during incremental migration.
- [Create Dividers in UIMenu using UIKit | Swiftjective-C](https://swiftjectivec.com/Add-A-Divider-in-Context-Menu-Using-UIKit) — Swiftjective-C · article catalogue
  **Published:** `2022-02-28T00:00:00-06:00`
  **NeKI brief:** Context-menu separators group related UIKit actions, improving scanability while preserving a menu structure that matches action hierarchy and destructive-action boundaries.
- [Using a SwiftUI View in a UIKit App](https://www.createwithswift.com/using-a-swiftui-view-in-a-uikit-app) — Create with Swift · article catalogue
  **Published:** `2022-02-15T13:43:01.000Z`
  **NeKI brief:** Demonstrates integrating SwiftUI views into a UIKit application through UIHostingController. Use explicit lifecycle and data bindings when adopting SwiftUI incrementally.
- [SortComparator and SortDescriptor](https://useyourloaf.com/blog/sortcomparator-and-sortdescriptor) — Use Your Loaf · article catalogue
  **Published:** `2022-01-17T15:05:39+00:00`
  **NeKI brief:** Introduces SortComparator and SortDescriptor as composable sorting policies, making ordering reusable across collections while keeping comparison behavior separate from data models.
- [SwiftUI Gestures - DragGesture, Tap Location, and UIKit Bridge](https://fatbobman.com/en/posts/swiftuigesture) — Fatbobman · article catalogue
  **Published:** `2022-01-10T00:12:00.000Z`
  **NeKI brief:** SwiftUI gestures compose recognition, state, priority, and simultaneous behavior through modifiers rather than imperative delegates. The article is useful for diagnosing conflicts between taps, drags, and container scrolling.
- [SceneStorage For Custom Types](https://useyourloaf.com/blog/scenestorage-for-custom-types) — Use Your Loaf · article catalogue
  **Published:** `2021-12-13T10:40:02+00:00`
  **NeKI brief:** Extends SceneStorage-style restoration to custom values, highlighting codability and scope constraints when scene state is richer than primitive URL or Boolean fields.
- [What is image rendering mode in iOS | Sarunw](https://sarunw.com/posts/what-is-image-rendering-mode-in-ios) — Sarunw · article catalogue
  **Published:** `2021-12-09`
  **NeKI brief:** UIImage rendering mode determines whether pixels display as authored or as a tintable template. Set it deliberately for icons and controls; an accidental template mode can discard color detail, while original mode prevents expected tint adaptation.
- [What is a variant in SF Symbols | Sarunw](https://sarunw.com/posts/what-is-variant-in-sf-symbols) — Sarunw · article catalogue
  **Published:** `2021-12-06`
  **NeKI brief:** Use SF Symbol variants to express semantic states such as fill, slash, or circle without manually selecting unrelated symbol names. Apply symbolVariant within the view hierarchy so state presentation remains consistent with the base symbol and platform styling.
- [Editing Multiple Constraints](https://useyourloaf.com/blog/editing-multiple-constraints) — Use Your Loaf · article catalogue
  **Published:** `2021-11-29T10:35:44+00:00`
  **NeKI brief:** Shows editing several Auto Layout constraints together rather than repeatedly triggering layout work. Grouping changes makes animation and constraint-state transitions easier to reason about, especially when priorities or activation sets change.
- [How to disable dark mode in iOS | Sarunw](https://sarunw.com/posts/how-to-disable-dark-mode-in-ios) — Sarunw · article catalogue
  **Published:** `2021-11-29`
  **NeKI brief:** Compares app-wide and view-specific UIKit interface-style overrides, clarifying when Info.plist defaults, window overrides, and controller or view overrides control Dark Mode behavior.
- [What do @main, @UIApplicationMain, and @NSApplicationMain mean | Sarunw](https://sarunw.com/posts/what-do-main-uiapplicationmain-nsapplicationmain-mean) — Sarunw · article catalogue
  **Published:** `2021-11-22`
  **NeKI brief:** Explains how Swift's @main and the older UIApplicationMain or NSApplicationMain attributes establish an app entry point, clarifying the migration from generated main functions.
- [How to position an UIButton image to the right side of the text | Sarunw](https://sarunw.com/posts/how-to-position-uibutton-image-to-th-right-side-of-text.md) — Sarunw · article catalogue
  **Published:** `2021-11-18`
  **NeKI brief:** Place a UIButton image after its title using the modern configuration image placement or carefully coordinated semantic layout direction for older APIs. Keep spacing and content insets in the same approach, so right-to-left layouts do not invert a purely visual workaround.
- [How to initialize NSViewController programmatically without nib | Sarunw](https://sarunw.com/posts/how-to-initialize-nsviewcontroller-programmatically-without-nib) — Sarunw · article catalogue
  **Published:** `2021-11-11`
  **NeKI brief:** Initializes an AppKit NSViewController without a nib by overriding loadView and assigning its root view, making programmatic view-controller setup work like UIKit's code-first lifecycle.
- [How to use different fonts for different languages in an iOS application | Sarunw](https://sarunw.com/posts/how-to-use-different-fonts-for-different-languages-in-ios-application) — Sarunw · article catalogue
  **Published:** `2021-11-08`
  **NeKI brief:** Uses language-specific fonts for localized iOS content. Use it when glyph coverage or typographic conventions require different font choices per locale.
- [How to use custom fonts in WKWebView | Sarunw](https://sarunw.com/posts/how-to-use-custom-fonts-in-wkwebview) — Sarunw · article catalogue
  **Published:** `2021-11-04`
  **NeKI brief:** Loads bundled custom fonts into WKWebView by making the font resource reachable to the HTML/CSS context, keeping native asset registration separate from web-document styling.
- [Keyboard Layout Guide](https://useyourloaf.com/blog/keyboard-layout-guide) — Use Your Loaf · article catalogue
  **Published:** `2021-11-01T10:35:29+01:00`
  **NeKI brief:** Uses UIKit's keyboard layout guide to anchor controls above the keyboard without manually tracking notifications and insets. The system guide reduces timing races, while constraints still need to handle undocked and floating keyboards.
- [Using an AppDelegate with the new SwiftUI-based app lifecycle | Swift by Sundell](https://www.swiftbysundell.com/tips/using-an-app-delegate-with-swiftui-app-lifecycle) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Bridges legacy UIApplicationDelegate callbacks into a SwiftUI App lifecycle for services that still depend on them. Keep the delegate adapter thin so scene and view state remain owned by SwiftUI.
- [UIKit default arguments | Swift by Sundell](https://www.swiftbysundell.com/tips/uikit-default-arguments) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses default arguments to make UIKit convenience APIs flexible without overload proliferation. Defaults should represent the common behavior and remain source-compatible, while uncommon configuration deserves an explicit parameter or builder.
- [Generating automatic placeholders for SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/tips/swiftui-automatic-placeholders) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Generates SwiftUI placeholders from view structure. Use it when skeleton loading UI should mirror final layout without manually duplicating every row and shape.
- [Stacking views in SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/tips/stacking-views-in-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Composes SwiftUI stacks to express layout hierarchy, clarifying when container choice affects alignment, spacing, adaptive behavior, and readability.
- [Observing Combine publishers in SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/tips/observing-combine-publishers-in-swiftui-views) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Connects Combine publishers to SwiftUI view state through lifecycle-aware observation. Store cancellables with the owning model and cancel on teardown so subscriptions do not duplicate after view recreation.
- [Inline wrapping of UIKit or AppKit views within SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/tips/inline-wrapping-of-uikit-or-appkit-views-within-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Wraps a UIKit or AppKit view inline in SwiftUI through representable adapters, preserving native behavior during migration. Coordinators bridge delegates, while updates must avoid recreating imperative view state unnecessarily.
- [Importing interactive UIKit views into SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/tips/importing-interactive-uikit-views-into-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Imports interactive UIKit views into SwiftUI while retaining gestures and delegate-driven behavior. Adapter state must synchronize in both directions, especially when SwiftUI recreates the surrounding view.
- [Custom UIView backing layers | Swift by Sundell](https://www.swiftbysundell.com/tips/custom-uiview-backing-layers) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Overrides UIView's backing layer class for specialized drawing or effects without adding sublayers manually. The layer type becomes part of the view contract, so casts and rendering assumptions must stay localized.
- [Creating closure-based UI controls using UIAction | Swift by Sundell](https://www.swiftbysundell.com/tips/creating-closure-based-ui-controls-with-uiaction) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses UIAction to attach closure-based handlers to UIKit controls, replacing target-selector plumbing for simple interactions. Capture ownership carefully and keep reusable controls from embedding screen-specific behavior.
- [Building an Observable type for SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/tips/building-an-observable-type-for-swiftui-views) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds an observable model for SwiftUI so state changes drive view updates through published properties. Define ownership and main-thread delivery explicitly to avoid duplicate subscriptions or stale rendering.
- [A first look at SwiftUI’s new StateObject property wrapper | Swift by Sundell](https://www.swiftbysundell.com/tips/a-first-look-at-swiftui-stateobject) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces StateObject for owning an observable reference model across SwiftUI body recomputation. Ownership differs from ObservedObject; instantiate once at the appropriate view boundary to avoid resetting state.
- [Q&A: How can a SwiftUI Text with mixed styling be created? | Swift by Sundell](https://www.swiftbysundell.com/questions/swiftui-text-mixed-styles) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Shows composing mixed Text styles in SwiftUI while preserving one accessible textual sentence. Prefer semantic text composition over separate visual fragments that disrupt localization or VoiceOver reading order.
- [SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/basics/swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Provides a SwiftUI foundation centered on declarative views, state, and identity. The key workflow is to model changing data clearly, then let rendering derive from that state.
- [The Swift 5.1 features that power SwiftUI’s API | Swift by Sundell](https://www.swiftbysundell.com/articles/the-swift-51-features-that-power-swiftuis-api) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains Swift 5.1 language features such as result builders, opaque types, and property wrappers through the APIs they enable. The article connects syntax to framework design rather than treating features in isolation.
- [The lifecycle and semantics of a SwiftUI view | Swift by Sundell](https://www.swiftbysundell.com/articles/the-lifecycle-and-semantics-of-a-swiftui-view) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Explains SwiftUI views as transient value descriptions rather than long-lived UI objects. Store durable state in appropriate property wrappers or models, not in assumptions about a body instance.
- [Testing Swift code that uses system singletons in 3 easy steps | Swift by Sundell](https://www.swiftbysundell.com/articles/testing-swift-code-that-uses-system-singletons-in-3-easy-steps) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Creates seams around system singletons so tests can control environmental behavior without touching global process state. Thin wrappers preserve production APIs while enabling deterministic test doubles.
- [Which of the SwiftUI APIs introduced in iOS 15 are backward compatible? | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-ios15-backward-compatibility) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Addresses SwiftUI iOS 15 backward compatibility. Use it when adopting newer APIs while preserving behavior and compilation across lower deployment targets.
- [SwiftUI and UIKit interoperability - Part 2 | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-and-uikit-interoperability-part-2) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Extends SwiftUI/UIKit interoperability with representable lifecycle and coordination patterns. Bridges should translate state deliberately in both directions and avoid treating either framework as a passive wrapper.
- [SwiftUI and UIKit interoperability - Part 1 | Swift by Sundell](https://www.swiftbysundell.com/articles/swiftui-and-uikit-interoperability-part-1) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Introduces integrating SwiftUI into UIKit and UIKit views into SwiftUI for gradual migration. Clear ownership of navigation, state, and lifecycle prevents adapters from becoming hidden architecture layers.
- [Styling localized strings in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/styled-localized-strings-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds styled localized strings while retaining translator-controlled ordering and placeholders. Apply attributes after localization or use supported interpolation so styles do not break grammar in other languages.
- [Shifting paradigms in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/shifting-paradigms-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Discusses changing programming paradigms in Swift through values, protocols, and functional composition. Adopt techniques where they clarify the domain, not merely because they are stylistically fashionable.
- [Applying rounded corners to a UIKit or SwiftUI view | Swift by Sundell](https://www.swiftbysundell.com/articles/rounded-corners-uikit-swiftui) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Compares rounded-corner techniques in UIKit and SwiftUI, including clipping and masking implications. Follow it when matching visual shape, hit testing, and rendering behavior across mixed framework screens.
- [Reusable data sources in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/reusable-data-sources-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds reusable data sources by separating collection configuration from view-controller presentation. Reuse improves consistency, while cell-specific behavior and ownership must remain clear.
- [Propagating user-facing errors in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/propagating-user-facing-errors-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Maps low-level failures into user-facing errors with actionable descriptions and recovery choices. Preserve the underlying error for diagnostics while presenting stable product language.
- [Getting the most out of Xcode Previews for SwiftUI | Swift by Sundell](https://www.swiftbysundell.com/articles/getting-the-most-out-of-xcode-previews) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Uses Xcode previews with representative data and environment variants to speed UI iteration. Previews supplement, not replace, simulator and device testing of lifecycle and integration behavior.
- [Defining dynamic colors in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/defining-dynamic-colors-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Use system dynamic colors where their semantic roles fit, or create custom colors that resolve against the current trait or color scheme. Centralizing color construction keeps UIKit and SwiftUI appearances consistent across light and dark modes.
- [Custom container view controllers in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/custom-container-view-controllers-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Builds a custom UIViewController container by adding, removing, and transitioning child controllers while forwarding containment callbacks, illustrating how explicit ownership can modularize UIKit screen composition.
- [Building modern collection views in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/building-modern-collection-views-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Surveys iOS 13–14 collection-view modernization through diffable data sources, compositional layouts, and list configurations, connecting declarative snapshots and composable sections to less fragile UICollectionView code.
- [Building iPad Pro features in Swift | Swift by Sundell](https://www.swiftbysundell.com/articles/building-ipad-pro-features-in-swift) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Treat Apple Pencil input, double taps, external displays, and keyboard shortcuts as distinct iPad capabilities with tailored interaction paths. Do not infer touch behavior from Pencil input; feature-specific affordances need explicit availability and focus handling.
- [Avoiding having to recompute values within SwiftUI views | Swift by Sundell](https://www.swiftbysundell.com/articles/avoiding-swiftui-value-recomputation) — Swift by Sundell · article catalogue
  **Published:** `2021-10-30`
  **NeKI brief:** Move expensive derived values out of SwiftUI body computation by initializing stable state from inputs or placing model logic in a dedicated type. Recompute only when the real source changes, while keeping view identity and update semantics correct.
- [How to add custom fonts to iOS app | Sarunw](https://sarunw.com/posts/how-to-add-custom-fonts-to-ios-app) — Sarunw · article catalogue
  **Published:** `2021-10-25`
  **NeKI brief:** Bundle custom font files, register them in the target configuration, and verify the PostScript name before applying them in UIKit or SwiftUI. Treat font licensing and Dynamic Type behavior as part of the integration, not merely an asset-copying step.
- [Safari 15 Theme Color](https://useyourloaf.com/blog/safari-15-theme-color) — Use Your Loaf · article catalogue
  **Published:** `2021-09-27T10:28:43+01:00`
  **NeKI brief:** Explains Safari's theme-color metadata and how browser chrome derives its appearance from page configuration. It is useful for web content embedded in an app, while native navigation bars remain separately controlled.
- [How to present a Bottom Sheet in iOS 15 with UISheetPresentationController | Sarunw](https://sarunw.com/posts/bottom-sheet-in-ios-15-with-uisheetpresentationcontroller) — Sarunw · article catalogue
  **Published:** `2021-09-27`
  **NeKI brief:** Configure UISheetPresentationController with appropriate detents, selected height, scrolling expansion, grabber visibility, and dismissal rules instead of recreating a sheet manually. Treat the selected detent as presentation state, especially when content or navigation changes the sheet's practical height.
- [iPhone 13 Screen Sizes](https://useyourloaf.com/blog/iphone-13-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2021-09-20T10:52:43+01:00`
  **NeKI brief:** Records iPhone 13 display dimensions and scale information for layout and asset decisions. Prefer adaptive constraints over hard-coded sizes; the table is a reference for validating assumptions, not a design target.
- [iPad 2021 Screen Sizes](https://useyourloaf.com/blog/ipad-2021-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2021-09-17T12:18:47+01:00`
  **NeKI brief:** Summarizes 2021 iPad screen sizes and resolutions to support asset and interface testing. Device tables help reproduce edge cases, but size classes and dynamic type should drive production layout decisions.
- [Stack View Changes In iOS 15](https://useyourloaf.com/blog/stack-view-changes-in-ios-15) — Use Your Loaf · article catalogue
  **Published:** `2021-09-13T10:07:30+01:00`
  **NeKI brief:** Reviews iOS 15 stack-view behavior changes, helping diagnose layout regressions where intrinsic sizing or spacing assumptions no longer hold.
- [How to make a custom button style with UIButton.Configuration in iOS 15 | Sarunw](https://sarunw.com/posts/how-to-mark-custom-button-style-with-uibuttonconfiguration) — Sarunw · article catalogue
  **Published:** `2021-09-13`
  **NeKI brief:** Build a custom UIKit button appearance from UIButton.Configuration so title, image, padding, background, and state updates remain part of one configuration model. Use configuration update handlers for dynamic state instead of layering unrelated view mutations onto the button.
- [Button Configuration in iOS 15](https://useyourloaf.com/blog/button-configuration-in-ios-15) — Use Your Loaf · article catalogue
  **Published:** `2021-08-30T10:24:24+01:00`
  **NeKI brief:** Introduces UIButton.Configuration as a state-aware replacement for scattered title, image, and inset mutations. Configuration centralizes visual states and makes updates predictable, but custom drawing may still require a bespoke control.
- [Using UIKit Views in SwiftUI](https://fatbobman.com/en/posts/uikitinswiftui) — Fatbobman · article catalogue
  **Published:** `2021-08-23T03:12:00.000Z`
  **NeKI brief:** UIKit integration in SwiftUI wraps imperative views and controllers behind representable lifecycle methods. Follow it when platform controls or delegate APIs are needed without giving SwiftUI ownership of their state.
- [The Complete Guide to SF Symbols – Hacking with Swift](https://www.hackingwithswift.com/articles/237/complete-guide-to-sf-symbols) — Hacking with Swift articles · article catalogue
  **Published:** `2021-08-12T13:51:29+00:00`
  **NeKI brief:** SF Symbols provide semantic vector icons with weight and scale variants, keeping UI aligned with system typography while requiring availability and rendering-mode checks.
- [How to ignore safe area insets in UIKit | Sarunw](https://sarunw.com/posts/how-to-ignore-safe-area-insets-in-uikit) — Sarunw · article catalogue
  **Published:** `2021-08-04`
  **NeKI brief:** Controls UIKit scroll-view safe-area adjustment with contentInsetAdjustmentBehavior, choosing all-edge or edge-specific behavior instead of applying arbitrary content inset offsets.
- [Dynamic button configuration in iOS 15 | Sarunw](https://sarunw.com/posts/dynamic-button-configuration) — Sarunw · article catalogue
  **Published:** `2021-07-21`
  **NeKI brief:** Use UIButton configuration update handlers to derive title, color, and appearance from button state and external model changes. Keep configuration as a pure state-to-style mapping where possible, while retaining older setTitle APIs only for behavior the configuration system does not own.
- [Using UISheetPresentationController in SwiftUI 3 – Donny Wals](https://www.donnywals.com/using-uisheetpresentationcontroller-in-swiftui) — Donny Wals · article catalogue
  **Published:** `2021-06-30T07:56:54+00:00`
  **NeKI brief:** Wrapping UISheetPresentationController lets SwiftUI use UIKit detents before equivalent native APIs, but the bridge must synchronize presentation state and dismissal.
- [Presenting a bottom sheet in UIKit with UISheetPresentationController – Donny Wals](https://www.donnywals.com/presenting-a-bottom-sheet-in-uikit-with-uisheetpresentationcontroller) — Donny Wals · article catalogue
  **Published:** `2021-06-30T07:56:52+00:00`
  **NeKI brief:** UISheetPresentationController configures detents and grabber behavior through UIKit presentation APIs, reducing custom gesture code while depending on iOS 15 availability.
- [A better way to ask for a one-time user's location with the Location Button | Sarunw](https://sarunw.com/posts/location-button) — Sarunw · article catalogue
  **Published:** `2021-06-23`
  **NeKI brief:** Explains Core Location's LocationButton as a focused way to request a one-time location action while communicating the privacy-sensitive intent in the UI. The customization and caveats help decide when it is preferable to a generic permission prompt.
- [Random Lessons from the SwiftUI Digital Lounge - The SwiftUI Lab](https://swiftui-lab.com/random-lessons) — SwiftUI Lab · article catalogue
  **Published:** `2021-06-21T14:39:10+00:00`
  **NeKI brief:** Collects small SwiftUI lessons from Digital Lounge discussions, offering diagnostic ideas for unusual behavior while requiring validation because the advice is tied to an older release.
- [A new way to style UIButton with UIButton.Configuration in iOS 15 | Sarunw](https://sarunw.com/posts/new-way-to-style-uibutton-in-ios15) — Sarunw · article catalogue
  **Published:** `2021-06-17`
  **NeKI brief:** Explains iOS 15 UIButton.Configuration as a replacement for scattered title, image, inset, and background mutations, covering preset configurations and state-driven updates for consistently styled UIKit buttons.
- [WWDC Notes: What’s new in SwiftUI – Donny Wals](https://www.donnywals.com/wwdc-notes-whats-new-in-swiftui) — Donny Wals · article catalogue
  **Published:** `2021-06-09T12:18:47+00:00`
  **NeKI brief:** The SwiftUI notes emphasize incremental adoption beside UIKit and AppKit, clarifying a migration path that avoids rewriting stable screens wholesale.
- [Presenting sheets with UIKit using a UISheetPresentationController](https://www.avanderlee.com/swift/presenting-sheets-uikit-uisheetpresentationcontroller) — Antoine van der Lee articles · article catalogue
  **Published:** `2021-06-08T10:11:41+00:00`
  **NeKI brief:** Configures UIKit sheets with UISheetPresentationController detents, grabbers, and interactive dismissal. The article provides the native presentation contract for medium and large bottom sheets.
- [iOS 15: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-15-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2021-06-07T00:00:00-05:00`
  **NeKI brief:** The iOS 15 UIKit overview identifies APIs worth evaluating, but availability and deployment targets determine whether a feature can enter production.
- [How to set a screen's background color in SwiftUI | Sarunw](https://sarunw.com/posts/how-to-set-screen-background-color-in-swiftui) — Sarunw · article catalogue
  **Published:** `2021-04-19`
  **NeKI brief:** Give a SwiftUI screen background a flexible frame or place Color in a ZStack, then apply ignoresSafeArea to the background layer only. This fills system regions without extending foreground controls or text into unsafe layout areas.
- [Replicate 12 UIKit's contentMode options in SwiftUI | Sarunw](https://sarunw.com/posts/uikits-contentmode-in-swiftui) — Sarunw · article catalogue
  **Published:** `2021-04-12`
  **NeKI brief:** Map UIKit image scaling intent to SwiftUI by combining resizable images with scaledToFit or scaledToFill and a frame alignment. Add clipping only when a filled image must be cropped, because the visual scaling choice does not itself constrain overflow.
- [App Bound Domains](https://useyourloaf.com/blog/app-bound-domains) — Use Your Loaf · article catalogue
  **Published:** `2021-04-05T10:20:43+01:00`
  **NeKI brief:** Configures App-Bound Domains to constrain WKWebView navigation to declared hosts, tightening privacy and navigation policy. External links then require an intentional escape path rather than silently broadening embedded web access.
- [How to resize and position an image in UIImageView using contentMode | Sarunw](https://sarunw.com/posts/how-to-resize-and-position-image-in-uiimageview-using-contentmode) — Sarunw · article catalogue
  **Published:** `2021-03-29`
  **NeKI brief:** Use UIImageView contentMode to choose scaling versus cropping and, where appropriate, positional alignment within its bounds. Match scaleAspectFit, scaleAspectFill, or scaleToFill to the visual contract before changing constraints, because content mode does not change the view's layout size.
- [UI Testing in Swift with XCTest framework | Swift with Majid](https://swiftwithmajid.com/2021/03/18/ui-testing-in-swift-with-xctest-framework) — Swift with Majid · article catalogue
  **Published:** `2021-03-18T00:00:00+00:00`
  **NeKI brief:** XCTest UI tests exercise visible workflows even when unit-level seams are scarce. Use stable accessibility identifiers and wait for observable state, keeping the suite small enough to avoid brittle timing-dependent coverage.
- [Mastering SwiftUI previews | Swift with Majid](https://swiftwithmajid.com/2021/03/10/mastering-swiftui-previews) — Swift with Majid · article catalogue
  **Published:** `2021-03-10T00:00:00+00:00`
  **NeKI brief:** Covers SwiftUI preview configuration for multiple states and environments. Use it when previews should expose loading, errors, localization, or dynamic-type issues before a simulator run.
- [Tweaking The iOS System Fonts](https://useyourloaf.com/blog/tweaking-the-ios-system-fonts) — Use Your Loaf · article catalogue
  **Published:** `2021-03-08T13:40:34+00:00`
  **NeKI brief:** Adjusts system font traits and metrics while retaining Dynamic Type behavior. Customization should preserve text style semantics so accessibility scaling and user-selected font sizes continue to work.
- [How to resize an UIImageView to fit a container view using auto layout | Sarunw](https://sarunw.com/posts/how-to-resize-uiimageview-to-fit-container-view-using-auto-layout) — Sarunw · article catalogue
  **Published:** `2021-01-27`
  **NeKI brief:** When an image view competes with other Auto Layout content, lower its compression-resistance priority on the constrained axis instead of hard-coding dimensions. This lets the layout express which view may shrink while preserving the container's required constraints.
- [Preventing unwanted fetches when using NSFetchedResultsController and fetchBatchSize](https://www.donnywals.com/preventing-unwanted-fetches-when-using-nsfetchedresultscontroller-and-fetchbatchsize) — Donny Wals · article catalogue
  **Published:** `2021-01-18T08:45:28+00:00`
  **NeKI brief:** Fetched-results configuration can trigger more Core Data loading than expected; aligning batch size and controller behavior avoids hidden fetch cost during UI updates.
- [How to change the color of SF Symbols | Sarunw](https://sarunw.com/posts/how-to-change-color-of-sf-symbols) — Sarunw · article catalogue
  **Published:** `2021-01-04`
  **NeKI brief:** Configure SF Symbol color with tint, foreground styles, or a symbol rendering mode chosen for the intended hierarchy. Use multicolor only where the symbol supports it and the semantic state remains clear, rather than baking a fixed image for every appearance.
- [Focus management in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/12/02/focus-management-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-12-02T00:00:00+00:00`
  **NeKI brief:** Explains focus management in SwiftUI for text input and keyboard navigation. Use it when fields must become focused predictably and focus transitions should follow view state.
- [UIStackView padding | Sarunw](https://sarunw.com/posts/uistackview-padding) — Sarunw · article catalogue
  **Published:** `2020-12-02`
  **NeKI brief:** Give a UIStackView internal padding by enabling isLayoutMarginsRelativeArrangement and setting directional layout margins. This keeps arranged subviews aligned to an inset content area and avoids adding wrapper views or constraints solely to simulate stack padding.
- [Custom UIStackView spacing | Sarunw](https://sarunw.com/posts/custom-uistackview-spacing) — Sarunw · article catalogue
  **Published:** `2020-11-26`
  **NeKI brief:** Shows custom spacing between arranged UIStackView subviews. Use it when one layout gap needs different treatment without nesting additional stacks or inserting spacer views.
- [Attributed Strings with SwiftUI - The SwiftUI Lab](https://swiftui-lab.com/attributed-strings-with-swiftui) — SwiftUI Lab · article catalogue
  **Published:** `2020-11-09T16:00:41+00:00`
  **NeKI brief:** Explores attributed strings in SwiftUI text rendering. Use it when one text block needs multiple styles or links while preserving localization and dynamic typography.
- [iPhone 12 Screen Sizes](https://useyourloaf.com/blog/iphone-12-screen-sizes) — Use Your Loaf · article catalogue
  **Published:** `2020-10-19T10:39:13+01:00`
  **NeKI brief:** Records iPhone 12 display metrics for validating layout and asset assumptions. Use the values to reproduce device-specific tests, but rely on size classes and adaptive constraints in production.
- [How to save/export an image in Mac Catalyst | Sarunw](https://sarunw.com/posts/how-to-save-export-image-in-mac-catalyst) — Sarunw · article catalogue
  **Published:** `2020-09-23`
  **NeKI brief:** Export a generated UIImage by writing image data to a temporary URL and presenting a document picker for the user-selected destination. Configure the Mac Catalyst sandbox entitlement and clean up the temporary file after completion or cancellation.
- [Launching iOS Apps with a Custom URL Scheme](https://useyourloaf.com/blog/launching-ios-apps-with-a-custom-url-scheme) — Use Your Loaf · article catalogue
  **Published:** `2020-09-21T13:30:33+01:00`
  **NeKI brief:** Launches an app with a custom URL scheme, clarifying registration, parsing, and scene handoff responsibilities for deep-link behavior.
- [Diffable Data Sources Adoption with Ease - SwiftLee](https://www.avanderlee.com/swift/diffable-data-sources-adoption) — Antoine van der Lee articles · article catalogue
  **Published:** `2020-09-15T07:00:00+00:00`
  **NeKI brief:** Explains incremental adoption of diffable data sources: model Hashable identifiers, build snapshots, and apply changes declaratively. This reduces synchronization bugs in collection and table views.
- [Stack View Background Color in iOS 14](https://useyourloaf.com/blog/stack-view-background-color-in-ios-14) — Use Your Loaf · article catalogue
  **Published:** `2020-08-17T13:16:09+01:00`
  **NeKI brief:** Shows why a stack view's background may need an explicit container or layout treatment rather than relying on arranged subviews. Separating visual background ownership prevents unexpected clipping and makes spacing behavior clearer.
- [Implementing the Side Menu for the iOS Mail App with SwiftUI](https://fatbobman.com/en/posts/swipecell) — Fatbobman · article catalogue
  **Published:** `2020-08-12T06:00:00.000Z`
  **NeKI brief:** Compose a SwiftUI mail-style side menu from configurable buttons and slots, then dismiss it when scrolling begins. Gesture-driven presentation needs explicit coordination with the scroll view, otherwise horizontal actions and vertical navigation compete for input.
- [Dropping launch storyboards](https://useyourloaf.com/blog/dropping-launch-storyboards) — Use Your Loaf · article catalogue
  **Published:** `2020-08-10T15:18:13+01:00`
  **NeKI brief:** Migrates away from launch storyboards, clarifying which launch-screen constraints remain system-owned and which app UI must wait until startup.
- [Default initializer is inaccessible](https://useyourloaf.com/blog/default-initializer-is-inaccessible) — Use Your Loaf · article catalogue
  **Published:** `2020-07-27T16:26:23+01:00`
  **NeKI brief:** Diagnoses inaccessible synthesized initializers by checking member visibility and the access level of stored properties. Declaring an initializer explicitly can restore the intended module boundary without widening every property.
- [A new way to manage the back button title in iOS 14 with backButtonDisplayMode | Sarunw](https://sarunw.com/posts/new-way-to-manage-back-button-title-in-ios14) — Sarunw · article catalogue
  **Published:** `2020-07-27`
  **NeKI brief:** Explains UINavigationItem.backButtonDisplayMode and the title sources it controls, including default, generic, and minimal behavior. It helps change a pushed screen's back label through the navigation item rather than replacing the system back button.
- [Cross-promote apps with SKOverlay | Sarunw](https://sarunw.com/posts/cross-promote-apps-with-skoverlay) — Sarunw · article catalogue
  **Published:** `2020-07-10`
  **NeKI brief:** Present an SKOverlay to cross-promote an App Store app from UIKit or SwiftUI while letting StoreKit control the purchase and dismissal experience. Tie presentation to a relevant success moment, and avoid treating the overlay as a guaranteed full-screen navigation step.
- [Creating Lists with Collection View](https://useyourloaf.com/blog/creating-lists-with-collection-view) — Use Your Loaf · article catalogue
  **Published:** `2020-07-06T11:44:28+01:00`
  **NeKI brief:** Builds list-style interfaces with UICollectionView. Use it when compositional layouts, diffable data, or advanced reuse requirements exceed a table view's simpler model.
- [Using multi-colored icons in iOS 14 with SF Symbols 2 – Donny Wals](https://www.donnywals.com/using-multi-colored-icons-in-ios14-with-sf-symbols-2) — Donny Wals · article catalogue
  **Published:** `2020-06-28T10:43:20+00:00`
  **NeKI brief:** SF Symbols rendering modes support hierarchical, palette, and multicolor icon treatments, allowing semantic system artwork to match UI emphasis without separate assets.
- [How to change a UICollectionViewListCell’s separator inset – Donny Wals](https://www.donnywals.com/how-to-change-a-uicollectionviewlistcells-separator-inset) — Donny Wals · article catalogue
  **Published:** `2020-06-25T17:08:10+00:00`
  **NeKI brief:** List-cell separator insets are configured through the collection-list appearance APIs, keeping alignment consistent with custom content margins and layout direction.
- [What’s new with UICollectionView in iOS 14 – Donny Wals](https://www.donnywals.com/whats-new-with-uicollectionview-in-ios-14) — Donny Wals · article catalogue
  **Published:** `2020-06-25T16:58:27+00:00`
  **NeKI brief:** iOS 14 collection-view APIs combine list configuration, registrations, and accessories, reducing boilerplate while making availability part of adoption planning.
- [How to add a custom accessory to a UICollectionViewListCell?](https://www.donnywals.com/how-to-add-a-custom-accessory-to-a-uicollectionviewlistcell) — Donny Wals · article catalogue
  **Published:** `2020-06-24T14:08:06+00:00`
  **NeKI brief:** Custom list-cell accessories attach interactive or informational views through UICollectionView list configuration, separating row content from standardized chrome.
- [How to add accessories to a UICollectionViewListCell? – Donny Wals](https://www.donnywals.com/how-to-add-accessories-to-a-uicollectionviewlistcell) — Donny Wals · article catalogue
  **Published:** `2020-06-24T13:32:46+00:00`
  **NeKI brief:** Built-in list-cell accessories provide disclosure, checkmark, and control affordances without custom subview layout, improving consistency with platform conventions.
- [How to add custom swipe actions to a UICollectionViewListCell?](https://www.donnywals.com/how-to-add-custom-swipe-actions-to-a-uicollectionviewlistcell) — Donny Wals · article catalogue
  **Published:** `2020-06-24T13:05:39+00:00`
  **NeKI brief:** UICollectionView list swipe actions express contextual row commands using leading or trailing configurations, while destructive semantics should match confirmation and undo policy.
- [Configure collection view cells with UICollectionView.CellRegistration – Donny Wals](https://www.donnywals.com/configure-collection-view-cells-with-uicollectionview-cellregistration) — Donny Wals · article catalogue
  **Published:** `2020-06-23T22:06:00+00:00`
  **NeKI brief:** CellRegistration binds dequeue configuration to a typed closure, preventing reuse-identifier drift while concentrating model-to-cell updates in one place.
- [iOS 14: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-14-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2020-06-23T00:00:00-05:00`
  **NeKI brief:** The iOS 14 UIKit survey identifies APIs to evaluate, while availability conditions and deployment targets decide whether each can ship.
- [What is backIndicatorTransitionMaskImage | Sarunw](https://sarunw.com/posts/what-is-backindicatortransitionmaskimage) — Sarunw · article catalogue
  **Published:** `2020-06-04`
  **NeKI brief:** Explains UIKit's backIndicatorTransitionMaskImage and its role in navigation-bar back indicator transitions. Use it when customizing the back glyph without breaking transition rendering.
- [How to change a back button image | Sarunw](https://sarunw.com/posts/how-to-change-back-button-image) — Sarunw · article catalogue
  **Published:** `2020-05-31`
  **NeKI brief:** Shows changing a UINavigationBar back-button image. Use it when branding navigation while preserving hit targets, tint behavior, and standard back navigation semantics.
- [Responsive design with UIStackView | Sarunw](https://sarunw.com/posts/responsive-design-with-uistackview) — Sarunw · article catalogue
  **Published:** `2020-05-27`
  **NeKI brief:** Uses UIStackView for responsive UIKit layouts. Use it when orientation or size-class changes should reorganize content through constraints rather than separate view-controller implementations.
- [Match a view's shadow to the Sketch shadow | Sarunw](https://sarunw.com/posts/match-view-shadow-to-sketch-shadow) — Sarunw · article catalogue
  **Published:** `2020-05-20`
  **NeKI brief:** Translates Sketch blur and spread settings into UIKit shadow radius, offset, opacity, and an optional shape-based spread layer. It is useful when visual specifications cannot be matched by assigning design-tool values directly to CALayer properties.
- [How to have more than one type of cell in a Collection View – Donny Wals](https://www.donnywals.com/how-to-have-more-than-one-type-of-cell-in-a-collection-view) — Donny Wals · article catalogue
  **Published:** `2020-05-19T07:42:32+00:00`
  **NeKI brief:** Multiple collection-view cell types are selected from model identity during configuration, keeping heterogeneous layouts explicit while reuse registration remains type-safe.
- [How to set status bar style | Sarunw](https://sarunw.com/posts/how-to-set-status-bar-style) — Sarunw · article catalogue
  **Published:** `2020-05-11`
  **NeKI brief:** For UIKit status-bar changes, return the appropriate preferredStatusBarStyle from the responsible view controller and call setNeedsStatusBarAppearanceUpdate when state changes. Keep view-controller-based status-bar appearance enabled so the system consults that policy rather than a global fixed setting.
- [How to make multi-line text in UIButton | Sarunw](https://sarunw.com/posts/how-to-make-multi-line-text-in-uibutton) — Sarunw · article catalogue
  **Published:** `2020-05-06`
  **NeKI brief:** Allow a UIButton title to wrap by configuring its title label and layout constraints for multiple lines, then test with long localized strings. The button's content insets, image placement, and compression priorities determine whether the text actually receives usable width.
- [Testing UIKit accessibility in unit tests – Ole Begemann](https://oleb.net/2020/accessibility-unit-tests) — Ole Begemann · article catalogue
  **Published:** `2020-04-30T16:29:29Z`
  **NeKI brief:** Builds a UIKit unit test comparing a custom progress view's accessibility properties with UIProgressView. The pattern is useful for asserting semantic parity when replacing system controls with drop-in custom implementations.
- [How to display HTML in UILabel and UITextView | Sarunw](https://sarunw.com/posts/how-to-display-html-in-uilabel-and-uitextview) — Sarunw · article catalogue
  **Published:** `2020-04-14`
  **NeKI brief:** Converts HTML into NSAttributedString for UILabel or UITextView, then applies app styling around the rendered value when a backend supplies marked-up text without embedding a web view.
- [How to remove text from a navigation bar back button | Sarunw](https://sarunw.com/posts/how-to-remove-text-from-uinavigationbar-back-button) — Sarunw · article catalogue
  **Published:** `2020-04-08`
  **NeKI brief:** Control a pushed navigation bar's back-label through the previous controller's navigation item, using an empty backButtonTitle when the chevron should remain without text. Keep the system back behavior intact instead of replacing it with a custom gesture or button.
- [Xcode Previews for View Controllers](https://useyourloaf.com/blog/xcode-previews-for-view-controllers) — Use Your Loaf · article catalogue
  **Published:** `2020-04-06T10:21:00+01:00`
  **NeKI brief:** Shows using Xcode previews for UIKit view controllers through a preview wrapper. This shortens visual iteration, while production lifecycle, navigation, and injected dependencies still need normal integration tests.
- [How to use SF Symbols in your apps – Donny Wals](https://www.donnywals.com/how-to-use-sf-symbols-in-your-apps) — Donny Wals · article catalogue
  **Published:** `2020-04-06T07:20:17+00:00`
  **NeKI brief:** SF Symbols provide configurable system artwork that follows text weight and scale, reducing custom icon assets while requiring availability-aware symbol selection.
- [Drag and drop in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/04/01/drag-and-drop-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-04-01T00:00:00+00:00`
  **NeKI brief:** SwiftUI drag and drop transfers item representations through explicit providers and drop handlers. Follow it to separate transferable data from destination-specific mutation and validation.
- [SF Symbols: What is it, and how to use? | Sarunw](https://sarunw.com/posts/sf-symbols-1) — Sarunw · article catalogue
  **Published:** `2020-03-17`
  **NeKI brief:** Introduces SF Symbols as text-aligned system imagery and shows configuration through fonts, weights, scales, and preferredSymbolConfiguration in UIKit and SwiftUI. Use it when symbol geometry must track surrounding typography, then confirm the desired symbol and availability for the deployment target.
- [Overriding Dark Mode](https://useyourloaf.com/blog/overriding-dark-mode) — Use Your Loaf · article catalogue
  **Published:** `2020-03-09T11:21:14+00:00`
  **NeKI brief:** Overrides trait collection appearance when a screen must opt into a specific light or dark presentation. Scope the override narrowly so system appearance and accessibility settings remain respected elsewhere.
- [TextField in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/02/26/textfield-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-02-26T00:00:00+00:00`
  **NeKI brief:** Builds SwiftUI TextField bindings and configuration patterns for editable input. Use it when connecting form state, validation, keyboard behavior, and submit actions without mixing transient text with domain persistence.
- [Supporting Dark Mode In WKWebView](https://useyourloaf.com/blog/supporting-dark-mode-in-wkwebview) — Use Your Loaf · article catalogue
  **Published:** `2020-02-24T14:10:09+00:00`
  **NeKI brief:** Passes appearance information into WKWebView content so embedded pages match the native app's dark mode. Web CSS and native trait changes have separate lifecycles, requiring explicit synchronization.
- [Building ViewModels with Combine framework | Swift with Majid](https://swiftwithmajid.com/2020/02/05/building-viewmodels-with-combine-framework) — Swift with Majid · article catalogue
  **Published:** `2020-02-05T00:00:00+00:00`
  **NeKI brief:** A Combine-backed view model publishes state from asynchronous work to SwiftUI. Follow it to define cancellable ownership and loading/error transitions without letting networking details leak into the view.
- [Using UIKit views in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2020/01/29/using-uikit-views-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2020-01-29T00:00:00+00:00`
  **NeKI brief:** UIViewRepresentable bridges UIKit controls into SwiftUI through make and update phases. The article is useful for isolating imperative lifecycle and coordinator callbacks while keeping SwiftUI state as the source of truth.
- [Sign in with Apple Tutorial, Part 4: Web and Other Platforms | Sarunw](https://sarunw.com/posts/sign-in-with-apple-4) — Sarunw · article catalogue
  **Published:** `2020-01-22`
  **NeKI brief:** Extends Sign in with Apple to web or cross-platform flows. Follow it when coordinating redirect URIs, authorization-code exchange, and shared account identity across native and browser-based clients.
- [Adding Context Menus In iOS 13](https://useyourloaf.com/blog/adding-context-menus-in-ios-13) — Use Your Loaf · article catalogue
  **Published:** `2020-01-06T20:33:28+00:00`
  **NeKI brief:** Adds UIKit context menus with preview and action providers, letting the system present secondary actions on demand. Menu actions should mirror visible affordances and remain accessible to users without pointer interaction.
- [Using compositional collection view layouts in iOS 13 – Donny Wals](https://www.donnywals.com/using-compositional-collection-view-layouts-in-ios-13) — Donny Wals · article catalogue
  **Published:** `2019-12-22T08:00:14+00:00`
  **NeKI brief:** Compositional layout expresses collection sections from nested groups and items, enabling complex adaptive layouts without subclassing a custom layout engine.
- [Modern table views with diffable data sources – Donny Wals](https://www.donnywals.com/modern-table-views-with-diffable-data-sources) — Donny Wals · article catalogue
  **Published:** `2019-12-21T08:00:29+00:00`
  **NeKI brief:** Introduces diffable data sources as a snapshot-driven replacement for manually coordinated table updates. The article connects stable identifiers and snapshot application to fewer invalid-update crashes in UIKit list screens.
- [Hiding the Safe Area Layout Guide](https://useyourloaf.com/blog/hiding-the-safe-area-layout-guide) — Use Your Loaf · article catalogue
  **Published:** `2019-12-09T09:57:39+00:00`
  **NeKI brief:** Shows hiding or overriding safe-area behavior in UIKit layouts. Use it when a screen intentionally draws edge-to-edge and you need to distinguish safe-area suppression from simply ignoring constraints.
- [Manually symbolicate crash reports | Sarunw](https://sarunw.com/posts/symbolicate-crash-reports) — Sarunw · article catalogue
  **Published:** `2019-12-05`
  **NeKI brief:** Walks through manually symbolicating an iOS crash report by locating the matching dSYM and applying the symbolication tools to unsymbolicated addresses. It is useful for diagnosing crashes when an external reporting service has not already resolved the stack frames.
- [Efficiently loading images in table views and collection views – Donny Wals](https://www.donnywals.com/efficiently-loading-images-in-table-views-and-collection-views) — Donny Wals · article catalogue
  **Published:** `2019-12-04T07:30:20+00:00`
  **NeKI brief:** Efficient scrolling image loading combines caching, cancellation, and cell-identity checks so reused cells do not display stale network results.
- [Self Sizing Table View Cells In Interface Builder](https://useyourloaf.com/blog/self-sizing-table-view-cells-in-interface-builder) — Use Your Loaf · article catalogue
  **Published:** `2019-12-02T10:49:37+00:00`
  **NeKI brief:** Configures automatic row dimensions in Interface Builder using constraints that fully determine vertical content size. Ambiguous constraints or missing priorities produce clipping, so inspect fitting results with dynamic type.
- [You have to change mindset to use SwiftUI | Swift with Majid](https://swiftwithmajid.com/2019/11/19/you-have-to-change-mindset-to-use-swiftui) — Swift with Majid · article catalogue
  **Published:** `2019-11-19T00:00:00+00:00`
  **NeKI brief:** Explains the shift from imperative view mutation to state-driven SwiftUI composition. Use it when translating UIKit flows and deciding which model state, not which view reference, should drive updates.
- [Dark color cheat sheet | Sarunw](https://sarunw.com/posts/dark-color-cheat-sheet) — Sarunw · article catalogue
  **Published:** `2019-11-11`
  **NeKI brief:** Choose semantic background, label, separator, tint, and grayscale colors according to their interface roles rather than fixed RGB values. The role-based palette preserves visual hierarchy across Dark Mode and accessibility contrast settings, while custom colors still require both-mode validation.
- [The power of Closures in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2019/11/06/the-power-of-closures-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2019-11-06T00:00:00+00:00`
  **NeKI brief:** Closures connect child views to actions without exposing a parent’s entire state. Follow it to design narrow intent callbacks, avoiding child components that mutate shared models directly.
- [Dark color | Sarunw](https://sarunw.com/posts/dark-color) — Sarunw · article catalogue
  **Published:** `2019-10-28`
  **NeKI brief:** Use semantic and dynamic UIKit colors so foregrounds, backgrounds, separators, and tint adapt with the active trait collection. Apply explicit overrides only for intentional brand treatment, then verify contrast and hierarchy in both appearances rather than inverting a light palette.
- [UINavigationBar changes in iOS13, Part2: UISearchController | Sarunw](https://sarunw.com/posts/uinavigationbar-changes-in-ios13-part2) — Sarunw · article catalogue
  **Published:** `2019-10-23`
  **NeKI brief:** Continues iOS 13 navigation-bar migration with appearance customization details and compatibility considerations. Use it when reconciling legacy bar properties with UINavigationBarAppearance across deployment targets.
- [Dark Mode on iOS 13 - NSHipster](https://nshipster.com/dark-mode) — NSHipster · article catalogue
  **Published:** `2019-09-02T00:00:00-07:00`
  **NeKI brief:** Dark Mode adoption spans asset colors, semantic system colors, and trait-driven UI updates; hard-coded RGB values bypass that adaptation. The migration guidance keeps contrast and appearance changes coherent across UIKit views.
- [Custom UIHostingController | Sarunw](https://sarunw.com/posts/custom-uihostingcontroller) — Sarunw · article catalogue
  **Published:** `2019-08-27`
  **NeKI brief:** Subclass UIHostingController when a SwiftUI root view must participate in a storyboard or UIKit controller flow. Keep UIKit lifecycle and navigation ownership in the controller, while passing only the required model or callbacks into the SwiftUI root view.
- [The power of Environment in SwiftUI | Swift with Majid](https://swiftwithmajid.com/2019/08/21/the-power-of-environment-in-swiftui) — Swift with Majid · article catalogue
  **Published:** `2019-08-21T00:00:00+00:00`
  **NeKI brief:** SwiftUI Environment injects contextual values through a view hierarchy without parameter plumbing. The article is useful for system-level dependencies, but cautions against making feature-specific services invisible to tests.
- [How to use SwiftUI in UIKit | Sarunw](https://sarunw.com/posts/swiftui-in-uikit) — Sarunw · article catalogue
  **Published:** `2019-07-26`
  **NeKI brief:** Embeds SwiftUI in an existing UIKit hierarchy with UIHostingController, covering programmatic setup, storyboard creation, child-controller containment, and view sizing. Use it for incremental adoption where UIKit owns navigation, while treating the article's prototype-era binding example as historical context.
- [Creating a custom Combine Publisher to extend UIKit - SwiftLee](https://www.avanderlee.com/swift/custom-combine-publisher) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-07-02T07:00:25+00:00`
  **NeKI brief:** Builds a custom Combine Subscription and Publisher to turn UIControl events into a cancellable stream. Useful when UIKit lacks a native publisher, while making demand and cancellation responsibilities explicit.
- [Predicting Size Classes in iOS 13](https://useyourloaf.com/blog/predicting-size-classes-in-ios-13) — Use Your Loaf · article catalogue
  **Published:** `2019-07-01T09:23:07+01:00`
  **NeKI brief:** Uses trait information to predict compact or regular size-class behavior before a transition completes. Predictions can inform layout preparation, but final constraints should still respond to the delivered trait collection.
- [How to use UIKit in SwiftUI | Sarunw](https://sarunw.com/posts/uikit-in-swiftui) — Sarunw · article catalogue
  **Published:** `2019-06-30`
  **NeKI brief:** Bridge an existing UIKit control into SwiftUI with UIViewRepresentable, creating it in makeUIView and synchronizing SwiftUI state in updateUIView. Use a Coordinator for delegate or target-action callbacks, so imperative events return through bindings instead of bypassing SwiftUI ownership.
- [Browse SF Symbols on Mac | Sarunw](https://sarunw.com/posts/browse-sf-symbols) — Sarunw · article catalogue
  **Published:** `2019-06-19`
  **NeKI brief:** Use Apple's SF Symbols app to find canonical symbol names, inspect rendering variants, and verify availability before coding UIKit or SwiftUI icons. Prefer system symbol configuration over baked images so weight, scale, color, and accessibility behavior remain platform-adaptive.
- [Using Xcode Previews with existing UIKit views without using SwiftUI - SwiftLee](https://www.avanderlee.com/xcode/xcode-previews) — Antoine van der Lee articles · article catalogue
  **Published:** `2019-06-18T07:00:26+00:00`
  **NeKI brief:** Uses Xcode 11 previews for existing UIView and UIViewController types through lightweight PreviewProvider wrappers, so UIKit screens can iterate in the canvas without a SwiftUI rewrite. Useful for incremental UI modernization.
- [iOS 13: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-13-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2019-06-07T00:00:00-05:00`
  **NeKI brief:** The iOS 13 UIKit survey identifies collection, appearance, and presentation APIs to evaluate, with availability boundaries determining adoption scope.
- [Exploring the Swift standard library source code](https://useyourloaf.com/blog/exploring-the-swift-standard-library-source-code) — Use Your Loaf · article catalogue
  **Published:** `2019-05-27T10:20:50+01:00`
  **NeKI brief:** Shows how to inspect Swift Standard Library source to understand collection and language behavior beyond surface documentation. Source exploration is diagnostic context, not a promise that implementation details are stable API.
- [Using The Responder Chain](https://useyourloaf.com/blog/using-the-responder-chain) — Use Your Loaf · article catalogue
  **Published:** `2019-04-22T09:49:35+01:00`
  **NeKI brief:** Uses UIKit's responder chain to route actions without tightly coupling a view to its controller. This supports reusable controls, but the chain is implicit, so document ownership and fallback behavior.
- [UITableViewHeaderFooterView - NSHipster](https://nshipster.com/uitableviewheaderfooterview) — NSHipster · article catalogue
  **Published:** `2019-04-08T00:00:00-07:00`
  **NeKI brief:** UITableViewHeaderFooterView participates in the same reuse model as cells, so expensive header setup belongs in registration and configuration rather than every layout pass. Reuse identifiers and content updates remain separate responsibilities.
- [Text Label vs Text Field vs Text View](https://useyourloaf.com/blog/text-label-vs-text-field-vs-text-view) — Use Your Loaf · article catalogue
  **Published:** `2019-03-25T10:00:30+00:00`
  **NeKI brief:** Distinguishes UILabel, UITextField, and UITextView by interaction and editing semantics, preventing misuse of a control for the wrong text role. Choosing the native component preserves keyboard and accessibility behavior.
- [Self-sizing Child Views](https://useyourloaf.com/blog/self-sizing-child-views) — Use Your Loaf · article catalogue
  **Published:** `2019-03-11T12:59:21+00:00`
  **NeKI brief:** Explains self-sizing child views with Auto Layout and intrinsic content size. Follow it when container layouts should adapt to Dynamic Type or variable content instead of relying on fixed child frames.
- [Upside Down and Rotating iPhones](https://useyourloaf.com/blog/upside-down-and-rotating-iphones) — Use Your Loaf · article catalogue
  **Published:** `2018-11-12T13:33:08+00:00`
  **NeKI brief:** Explains orientation handling and the constraints around upside-down iPhone support. Treat rotation as a trait-and-layout event, not a manual frame rewrite, so scenes remain correct across device families.
- [Supporting New iPad Pro Models](https://useyourloaf.com/blog/supporting-new-ipad-pro-models) — Use Your Loaf · article catalogue
  **Published:** `2018-11-04T14:46:55+00:00`
  **NeKI brief:** Uses adaptive layout principles when new iPad Pro sizes arrive instead of adding device checks. Size classes, safe areas, and dynamic constraints provide a durable baseline for unfamiliar hardware.
- [Variable Width Strings](https://useyourloaf.com/blog/variable-width-strings) — Use Your Loaf · article catalogue
  **Published:** `2018-10-29T14:30:53+00:00`
  **NeKI brief:** Explains variable-width string storage and the implications for indexing and character access. Use it when low-level text processing must respect Unicode representation rather than assuming byte or scalar offsets are interchangeable.
- [Announcing Modern Auto Layout](https://useyourloaf.com/blog/announcing-modern-auto-layout) — Use Your Loaf · article catalogue
  **Published:** `2018-10-23T08:00:00+01:00`
  **NeKI brief:** Frames modern Auto Layout around anchors, safe areas, and readable constraint construction. The migration payoff is clearer layout intent, while constraint priorities still need testing under dynamic content.
- [macOS Dynamic Desktop - NSHipster](https://nshipster.com/macos-dynamic-desktop) — NSHipster · article catalogue
  **Published:** `2018-10-01T00:00:00-07:00`
  **NeKI brief:** Explains macOS Dynamic Desktop image metadata and the time-aware asset format behind it. Use it when working with appearance- or time-dependent desktop imagery and separating system integration from ordinary image loading.
- [UIFieldBehavior - NSHipster](https://nshipster.com/uifieldbehavior) — NSHipster · article catalogue
  **Published:** `2018-09-24T00:00:00-07:00`
  **NeKI brief:** UIFieldBehavior configures how UIKit's dynamic system applies forces to views, turning a field into a reusable physics influence rather than hand-updating positions. The mechanism is useful for prototyping motion while leaving collision and performance trade-offs explicit.
- [Supporting iPhone XS Max and XR](https://useyourloaf.com/blog/supporting-iphone-xs-max-and-xr) — Use Your Loaf · article catalogue
  **Published:** `2018-09-17T10:25:18+01:00`
  **NeKI brief:** Uses adaptive constraints and safe-area layout to support iPhone XS Max and XR display differences. Avoid device-name branching; test the content's actual compression and expansion behavior.
- [iOS 12 - NSHipster](https://nshipster.com/ios-12) — NSHipster · article catalogue
  **Published:** `2018-09-17T00:00:00-07:00`
  **NeKI brief:** Provides a version-scoped overview of iOS 12 APIs and platform behavior. Follow it for legacy maintenance or deployment-target migration, not as current guidance without checking modern SDK replacements.
- [Easier Scrolling With Layout Guides](https://useyourloaf.com/blog/easier-scrolling-with-layout-guides) — Use Your Loaf · article catalogue
  **Published:** `2018-08-20T09:18:22+01:00`
  **NeKI brief:** Uses layout guides to define scrollable content boundaries without manual content-size calculation. Constraint-based scrolling adapts to dynamic content, provided the chain fully determines both axes.
- [An iOS alert view with a text field and a “smart” OK button – Ole Begemann](https://oleb.net/2018/uialertcontroller-textfield) — Ole Begemann · article catalogue
  **Published:** `2018-08-13T17:33:36Z`
  **NeKI brief:** Builds a UIAlertController text-field flow with validation before enabling the confirmation action. Use it when modal input must provide immediate feedback without allowing invalid values into the next state.
- [Bug Reporting - NSHipster](https://nshipster.com/bug-reporting) — NSHipster · article catalogue
  **Published:** `2018-07-16T00:00:00-07:00`
  **NeKI brief:** Effective bug reports capture reproduction steps, environment, expected behavior and evidence. Follow this workflow to turn a vague failure into an actionable engineering artifact without prematurely diagnosing the cause.
- [Readable Width Table Views With iOS 12](https://useyourloaf.com/blog/readable-width-table-views-with-ios-12) — Use Your Loaf · article catalogue
  **Published:** `2018-07-09T11:43:01+01:00`
  **NeKI brief:** Configures table view content for readable width on larger screens. Use it when iPad layouts need controlled text measure rather than rows stretching edge to edge.
- [iOS 12: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-12-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2018-06-08T00:00:00-05:00`
  **NeKI brief:** Review UIKit platform additions as capability changes that can improve responsiveness and interaction polish, then gate adoption by deployment target. Prefer the system's newer APIs where available while retaining a defined fallback path for older iOS versions.
- [Styling with Functions: Free for Everyone!](https://www.pointfree.co/blog/posts/5-styling-with-functions-free-for-everyone) — Point-Free · article catalogue
  **Published:** `2018-05-30T09:57:03Z`
  **NeKI brief:** Styling with functions treats visual configuration as composable transformations rather than scattered modifier chains. The approach can improve reuse, while overly abstract style functions may obscure local intent.
- [Stack Views And Multi-Line Labels](https://useyourloaf.com/blog/stack-views-and-multi-line-labels) — Use Your Loaf · article catalogue
  **Published:** `2018-04-16T11:27:16+01:00`
  **NeKI brief:** Shows configuring stack views and multiline labels so intrinsic content size drives layout. Use it when text wraps under Dynamic Type and constraints must preserve readable spacing instead of clipping controls.
- [Table Swipe Actions](https://useyourloaf.com/blog/table-swipe-actions) — Use Your Loaf · article catalogue
  **Published:** `2018-03-19T09:26:16+00:00`
  **NeKI brief:** Uses UITableView swipe actions to expose contextual row operations without adding permanent controls. Destructive roles communicate risk, while confirmation and model updates remain necessary for irreversible work.
- [Quick Guide To Property Animators](https://useyourloaf.com/blog/quick-guide-to-property-animators) — Use Your Loaf · article catalogue
  **Published:** `2018-03-04T10:25:57+00:00`
  **NeKI brief:** Introduces UIViewPropertyAnimator for interruptible, scrubbable UIKit animations rather than one-shot animation blocks. The animator supports coordinated state changes, but lifecycle and cancellation decisions must be explicit.
- [More Interface Builder Tips And Tricks](https://useyourloaf.com/blog/more-interface-builder-tips-and-tricks) — Use Your Loaf · article catalogue
  **Published:** `2018-02-19T09:48:19+00:00`
  **NeKI brief:** Collects Interface Builder techniques for organizing and debugging UIKit scenes. Use it when maintaining storyboard-based applications and needing practical constraint, outlet, or preview workflows.
- [Masked And Animated Corners](https://useyourloaf.com/blog/masked-and-animated-corners) — Use Your Loaf · article catalogue
  **Published:** `2018-01-22T10:35:04+00:00`
  **NeKI brief:** Shows masking and animating rounded corners in UIKit. Follow it when custom shape transitions need predictable layer behavior and should not fight Auto Layout or offscreen-rendering performance.
- [Table View Separator Inset](https://useyourloaf.com/blog/table-view-separator-inset) — Use Your Loaf · article catalogue
  **Published:** `2017-12-11T10:04:43+00:00`
  **NeKI brief:** Explains UITableView separator insets and their alignment with cell content. Use it when legacy UIKit lists need consistent margins across grouped, plain, and readable-width layouts.
- [iOS Feature Wish: Contact Provider Extensions | Dave DeLong](https://davedelong.com/blog/2017/11/01/ios-feature-wish-contact-provider-extensions) — Dave DeLong · article catalogue
  **Published:** `2017-11-01T00:00:00+00:00`
  **NeKI brief:** This feature request describes a missing extension point for third-party contact data. Treat it as product-design analysis rather than an implementable API, checking current Contacts framework capabilities before designing an integration.
- [Supporting iPhone X](https://useyourloaf.com/blog/supporting-iphone-x) — Use Your Loaf · article catalogue
  **Published:** `2017-09-18T15:27:35+01:00`
  **NeKI brief:** Explains adapting UIKit layouts for iPhone X safe areas, insets, and screen geometry. Follow it when auditing edge-to-edge interfaces and replacing fixed assumptions about status bars or home indicators.
- [Avoiding Conflicts with System Gestures at Screen Edges](https://useyourloaf.com/blog/avoiding-conflicts-with-system-gestures-at-screen-edges) — Use Your Loaf · article catalogue
  **Published:** `2017-07-31T11:06:46+01:00`
  **NeKI brief:** Coordinates custom gestures near screen edges with system navigation gestures, avoiding accidental interception. Favor UIKit's system gesture deferral APIs over broad gesture recognizers that block expected platform behavior.
- [Changing Root View Layout Margins](https://useyourloaf.com/blog/changing-root-view-layout-margins) — Use Your Loaf · article catalogue
  **Published:** `2017-07-17T16:50:20+01:00`
  **NeKI brief:** Adjusts root-view layout margins to establish a consistent inset baseline for descendants. Margin propagation is useful for common spacing, but screens with custom safe-area needs should override deliberately.
- [iOS 11: Notable UIKit Additions | Swiftjective-C](https://swiftjectivec.com/iOS-11-Notable-UIKit-Additions) — Swiftjective-C · article catalogue
  **Published:** `2017-06-07T00:00:00-05:00`
  **NeKI brief:** Adopt UIKit additions such as drag and drop by modeling item providers and drop destinations explicitly, then gate them by availability. New interaction APIs should enhance existing flows without removing a usable fallback on earlier iOS versions.
- [Stack View Baseline Alignment Issue](https://useyourloaf.com/blog/stack-view-baseline-alignment-issue) — Use Your Loaf · article catalogue
  **Published:** `2017-05-22T13:21:58+01:00`
  **NeKI brief:** Diagnoses baseline alignment behavior in UIStackView when fonts or arranged views differ. Baseline constraints improve typography, but mixed control types may require explicit alignment or wrapper views.
- [Global Functions | Swiftjective-C](https://swiftjectivec.com/UIKit-Global-Functions) — Swiftjective-C · article catalogue
  **Published:** `2017-05-15T00:00:00-05:00`
  **NeKI brief:** UIKit global utilities provide common drawing, geometry, and transform operations without requiring a custom view abstraction for every task. Use them where their coordinate and graphics-context assumptions match, otherwise isolate custom rendering in a dedicated view layer.
- [Interface Builder Tip for Margin Constraints](https://useyourloaf.com/blog/interface-builder-tip-for-margin-constraints) — Use Your Loaf · article catalogue
  **Published:** `2017-05-08T11:40:51+01:00`
  **NeKI brief:** Uses Interface Builder margin constraints to keep child content aligned with layout margins instead of hard-coded constants. This adapts across devices, though nested containers need clear ownership of their inset policy.
- [Preserves Superview Layout Margins](https://useyourloaf.com/blog/preserves-superview-layout-margins) — Use Your Loaf · article catalogue
  **Published:** `2017-05-01T10:43:02+01:00`
  **NeKI brief:** Explains preservesSuperviewLayoutMargins for propagating a parent margin policy into child views. It reduces duplicated constraints, but custom containers should only inherit margins when their visual hierarchy truly shares the same inset.
- [Variable Height Table View Header](https://useyourloaf.com/blog/variable-height-table-view-header) — Use Your Loaf · article catalogue
  **Published:** `2017-03-20T10:36:59+00:00`
  **NeKI brief:** Builds a self-sizing table header that adapts to content and dynamic type. Header sizing uses a different layout path than cells, so constraint completeness and fitting size must be verified.
- [Extra Space When Embedding Table Views](https://useyourloaf.com/blog/extra-space-when-embedding-table-views) — Use Your Loaf · article catalogue
  **Published:** `2017-03-13T14:30:38+00:00`
  **NeKI brief:** Diagnoses unexpected space around embedded table views by tracing content insets, safe areas, and container constraints. Fix the owning inset source instead of offsetting cells with compensating constants.
- [Looking at Model-View-Controller in Cocoa | Cocoa with Love](https://www.cocoawithlove.com/blog/mvc-and-cocoa.html) — Cocoa with Love · article catalogue
  **Published:** `2017-02-28`
  **NeKI brief:** Traces Cocoa MVC from its Smalltalk roots through Apple's implementation and highlights where the pattern's boundaries become weak. Use it for architecture context when deciding whether a new feature needs clearer state or presentation separation.
- [Container View Controllers](https://useyourloaf.com/blog/container-view-controllers) — Use Your Loaf · article catalogue
  **Published:** `2017-02-27T19:21:29+00:00`
  **NeKI brief:** Explains custom container view controllers and the lifecycle forwarding they owe child controllers. Correct containment preserves appearance callbacks, rotation handling, and memory ownership rather than merely adding subviews.
- [Stack View Constraint Conflicts When Hiding Views](https://useyourloaf.com/blog/stack-view-constraint-conflicts-when-hiding-views) — Use Your Loaf · article catalogue
  **Published:** `2016-12-05T12:21:04+00:00`
  **NeKI brief:** Diagnoses stack-view conflicts caused by hiding arranged subviews that still interact with external constraints. Keep ownership clear: the stack manages arranged layout, while pinned child constraints may need priority changes.
- [Refresh Control Changes in iOS 10](https://useyourloaf.com/blog/refresh-control-changes-in-ios-10) — Use Your Loaf · article catalogue
  **Published:** `2016-11-28T16:35:53+00:00`
  **NeKI brief:** Covers the iOS 10 refresh-control API changes and integration points for scroll views. Refresh completion must follow actual data completion, otherwise the control communicates a misleading loading state.
- [Fun With Date Calculations](https://useyourloaf.com/blog/fun-with-date-calculations) — Use Your Loaf · article catalogue
  **Published:** `2016-11-21T17:02:55+00:00`
  **NeKI brief:** Uses Calendar and DateComponents for date arithmetic instead of fixed seconds. Calendar-aware calculations respect daylight saving and locale calendars, while time-zone policy must be explicit for business rules.
- [Adding Hardware Keyboard Shortcuts](https://useyourloaf.com/blog/adding-hardware-keyboard-shortcuts) — Use Your Loaf · article catalogue
  **Published:** `2016-11-14T20:40:29+00:00`
  **NeKI brief:** Adds hardware keyboard shortcuts through UIKit command APIs, making common actions accessible beyond touch. Commands need discoverable titles and conflict checks with system-reserved key combinations.
- [Local Notifications with iOS 10](https://useyourloaf.com/blog/local-notifications-with-ios-10) — Use Your Loaf · article catalogue
  **Published:** `2016-10-31T12:09:12+01:00`
  **NeKI brief:** Schedules local notifications with the UserNotifications framework and separates request content from trigger timing. Permissions, delivery conditions, and deep-link routing need handling independently from scheduling.
- [Adding Swift Convenience Initializers](https://useyourloaf.com/blog/adding-swift-convenience-initializers) — Use Your Loaf · article catalogue
  **Published:** `2016-09-12T19:49:21+01:00`
  **NeKI brief:** Adds convenience initializers in Swift classes to provide ergonomic construction paths that delegate to designated initialization. Keep all invariants in the designated initializer so alternatives cannot leave partial state.
- [Auto Layout and Alignment Rectangles](https://useyourloaf.com/blog/auto-layout-and-alignment-rectangles) — Use Your Loaf · article catalogue
  **Published:** `2016-09-05T12:38:20+01:00`
  **NeKI brief:** Explains alignment rectangles as Auto Layout's visual geometry, distinct from a view's raw bounds. Custom drawing or shadows may need adjusted rectangles to align perceived edges correctly.
- [Use High Contrast For Legibility](https://useyourloaf.com/blog/use-high-contrast-for-legibility) — Use Your Loaf · article catalogue
  **Published:** `2016-08-16T14:26:00+01:00`
  **NeKI brief:** Uses high-contrast colors and system accessibility settings to improve legibility under varied conditions. Contrast decisions should be validated with dynamic type and non-color cues, not only visual preference.
- [Slow App Startup Times](https://useyourloaf.com/blog/slow-app-startup-times) — Use Your Loaf · article catalogue
  **Published:** `2016-07-18T20:47:23+01:00`
  **NeKI brief:** Profiles slow startup by separating launch-time initialization from later work and measuring the first usable frame. Defer nonessential setup, but avoid moving required state into an unobservable background race.
- [Unregistering NSNotificationCenter Observers in iOS 9](https://useyourloaf.com/blog/unregistering-nsnotificationcenter-observers-in-ios-9) — Use Your Loaf · article catalogue
  **Published:** `2016-05-30T14:46:36+01:00`
  **NeKI brief:** Explains NotificationCenter observer lifetime rules and when removal is necessary. Block observers and long-lived registrations need explicit tokens or cleanup, even where selector observers have system-managed behavior.
- [Detecting low power mode](https://useyourloaf.com/blog/detecting-low-power-mode) — Use Your Loaf · article catalogue
  **Published:** `2016-05-23T12:26:58+01:00`
  **NeKI brief:** The article explains how an iOS application can detect Low Power Mode and use that system state in its runtime behavior.
- [Readable Width of Table View Cells](https://useyourloaf.com/blog/readable-width-of-table-view-cells) — Use Your Loaf · article catalogue
  **Published:** `2016-05-02T10:59:06+01:00`
  **NeKI brief:** Uses readable-content layout guides to limit text line length in wide table cells. This improves typography on iPad while retaining full-width selection and separators where appropriate.
- [UITextChecker - NSHipster](https://nshipster.com/uitextchecker) — NSHipster · article catalogue
  **Published:** `2016-04-25T00:00:00-07:00`
  **NeKI brief:** UITextChecker provides spelling and correction services using the system lexicon. The article is useful for language-aware input assistance, while keeping automatic replacement separate from user-approved text changes.
- [Readable Content Guides](https://useyourloaf.com/blog/readable-content-guides) — Use Your Loaf · article catalogue
  **Published:** `2016-04-18T12:24:30+01:00`
  **NeKI brief:** It’s well known that long lines of text can present problems with readability and while the phone is unlikely to have this problem, when you get to the iPad you’ll almost certainly have to consider it. I had no idea that Auto Layout included a solution for…
- [Natural Text Alignment for RTL Languages](https://useyourloaf.com/blog/natural-text-alignment-for-rtl-languages) — Use Your Loaf · article catalogue
  **Published:** `2016-04-11T14:52:42+01:00`
  **NeKI brief:** Uses natural text alignment to adapt automatically between left-to-right and right-to-left languages. Avoid hard-coded alignment when content direction should follow the user's locale.
- [Stretching, Redrawing and Positioning with contentMode](https://useyourloaf.com/blog/stretching-redrawing-and-positioning-with-contentmode) — Use Your Loaf · article catalogue
  **Published:** `2016-04-04T12:39:26+01:00`
  **NeKI brief:** Explains UIView content modes for scaling, positioning, and redrawing visual content without changing layout constraints. Content mode affects rendering only; it does not resolve intrinsic size or clipping policy.
- [Adapting Auto Layout Without Interface Builder](https://useyourloaf.com/blog/adapting-auto-layout-without-interface-builder) — Use Your Loaf · article catalogue
  **Published:** `2016-03-28T12:07:18+01:00`
  **NeKI brief:** Builds adaptive Auto Layout entirely in code, allowing conditions and reusable layout factories beyond Interface Builder. Keep constraint activation grouped so size-class transitions remain understandable.
- [Scrolling Stack Views](https://useyourloaf.com/blog/scrolling-stack-views) — Use Your Loaf · article catalogue
  **Published:** `2016-03-14T12:21:00+00:00`
  **NeKI brief:** Examines At the point of scrolling a stack view, it might be worth considering a table view/collection view. However, if you’re wanting to do it Keith Harrison has some useful tips for making it work. Useful for understanding the concrete implementation trade-offs in this Apple-platform topic before applying the technique to a production codebase.
- [Styling buttons using the Asset Catalog](https://useyourloaf.com/blog/styling-buttons-using-the-asset-catalog) — Use Your Loaf · article catalogue
  **Published:** `2016-03-07T20:25:03+00:00`
  **NeKI brief:** Uses asset-catalog colors and images to style buttons consistently across appearances. Centralized assets reduce drift, but control states and accessibility contrast still need explicit validation.
- [Goodbye Spacer Views Hello Layout Guides](https://useyourloaf.com/blog/goodbye-spacer-views-hello-layout-guides) — Use Your Loaf · article catalogue
  **Published:** `2016-02-29T12:35:16+00:00`
  **NeKI brief:** Replaces invisible spacer views with layout guides to express geometry without polluting the view hierarchy. Guides clarify nonvisual spacing, while ownership of constraints remains with the containing view.
- [Pain Free Constraints with Layout Anchors](https://useyourloaf.com/blog/pain-free-constraints-with-layout-anchors) — Use Your Loaf · article catalogue
  **Published:** `2016-02-22T12:13:40+00:00`
  **NeKI brief:** Uses NSLayoutAnchor APIs to construct typed constraints without string-like attribute pairs. Anchors prevent invalid axis combinations, while activation and priority decisions still require a coherent layout model.
- [Hiding empty table view rows](https://useyourloaf.com/blog/hiding-empty-table-view-rows) — Use Your Loaf · article catalogue
  **Published:** `2016-02-15T19:47:45+00:00`
  **NeKI brief:** Removes unused table-view separators or rows for short content lists so the UI does not imply nonexistent items. Prefer configuration that preserves real rows and accessibility semantics.
- [Proportional Spacing with Auto Layout](https://useyourloaf.com/blog/proportional-spacing-with-auto-layout) — Use Your Loaf · article catalogue
  **Published:** `2016-01-24T12:24:36+00:00`
  **NeKI brief:** Uses multiplier-based Auto Layout constraints to express proportional spacing instead of hard-coded pixels. Proportions adapt to container size, but need bounds to avoid unusable extremes.
- [Making Popovers Adapt to Size Classes](https://useyourloaf.com/blog/making-popovers-adapt-to-size-classes) — Use Your Loaf · article catalogue
  **Published:** `2015-11-30T20:11:37+00:00`
  **NeKI brief:** Configures popovers to adapt across size classes without losing the intended presentation flow. Adaptive behavior should preserve navigation and dismissal semantics when a popover becomes a full-screen presentation.
- [Split views and unexpected keyboards](https://useyourloaf.com/blog/split-views-and-unexpected-keyboards) — Use Your Loaf · article catalogue
  **Published:** `2015-11-22T20:28:46+00:00`
  **NeKI brief:** Diagnoses keyboard presentation surprises in split-view controller layouts by tracing focus and containment. Test compact and regular columns separately, since keyboard ownership can change as the split collapses.
- [Unwind segues as an alternative to delegation](https://useyourloaf.com/blog/unwind-segues-as-an-alternative-to-delegation) — Use Your Loaf · article catalogue
  **Published:** `2015-11-01T16:00:00+00:00`
  **NeKI brief:** Uses unwind segues to return through storyboard navigation without a custom delegate channel. The technique preserves navigation structure, but implicit targets can be harder to trace than explicit callbacks.
- [Adding 3D Touch Quick Actions](https://useyourloaf.com/blog/adding-3d-touch-quick-actions) — Use Your Loaf · article catalogue
  **Published:** `2015-10-05T20:44:33+01:00`
  **NeKI brief:** Adds home-screen quick actions for launching directly into a feature, with routing handled during app startup. Actions need the same validation and navigation path as normal deep links.
- [Using Size Classes to Hide Stack View Contents](https://useyourloaf.com/blog/using-size-classes-to-hide-stack-view-contents) — Use Your Loaf · article catalogue
  **Published:** `2015-09-27T18:59:18+01:00`
  **NeKI brief:** Uses size-class-aware constraints or stack-view behavior to hide secondary content on compact layouts. Hidden views must not leave conflicting external constraints, and the information hierarchy should remain accessible.
- [How to Use updateConstraints – Ole Begemann](https://oleb.net/blog/2015/08/how-to-use-updateconstraints) — Ole Begemann · article catalogue
  **Published:** `2015-08-31T21:53:00Z`
  **NeKI brief:** Presents How to Use updateConstraints, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [A Size Class Reference Guide](https://useyourloaf.com/blog/size-classes) — Use Your Loaf · article catalogue
  **Published:** `2015-08-03T19:08:43+01:00`
  **NeKI brief:** Introduces size classes as trait-based layout categories rather than device-name checks. Build variants around available space and interface context so new hardware inherits sensible behavior.
- [UIKeyCommand - NSHipster](https://nshipster.com/uikeycommand) — NSHipster · article catalogue
  **Published:** `2015-07-27T00:00:00-07:00`
  **NeKI brief:** UIKeyCommand maps hardware keyboard shortcuts to responder-chain actions on iOS. Follow it to add discoverable command behavior while ensuring shortcuts coexist with focus, menus and accessibility interactions.
- [iOS 9 Proportional Numbers](https://useyourloaf.com/blog/ios-9-proportional-numbers) — Use Your Loaf · article catalogue
  **Published:** `2015-06-29T20:24:12+01:00`
  **NeKI brief:** Uses tabular or proportional numeral font features according to whether changing numbers need alignment. Typography selection affects readability of timers and metrics without changing underlying numeric data.
- [Easier Auto Layout with Stack Views](https://useyourloaf.com/blog/easier-autolayout-with-stackviews) — Use Your Loaf · article catalogue
  **Published:** `2015-06-21T20:29:20+01:00`
  **NeKI brief:** Introduces UIStackView as a way to express repeated linear layout without managing every adjacent constraint. Stack views simplify composition, but custom spacing and performance with many children still matter.
- [iOS 9 Slide Over and Split View](https://useyourloaf.com/blog/ios-9-slide-over-and-split-view) — Use Your Loaf · article catalogue
  **Published:** `2015-06-15T17:15:08+01:00`
  **NeKI brief:** Adapts iPad interfaces for Slide Over and Split View using traits and responsive constraints. Treat width changes as normal runtime events rather than fixed device modes.
- [UIScreen bounds in iOS 8](https://useyourloaf.com/blog/uiscreen-bounds-in-ios-8) — Use Your Loaf · article catalogue
  **Published:** `2015-06-01T18:38:12+01:00`
  **NeKI brief:** Explains UIScreen bounds changes across orientation and coordinate-space behavior. Layout should use view bounds and safe areas where possible, reserving screen metrics for genuinely screen-level work.
- [Change the Width of Master View in Split View Controller](https://useyourloaf.com/blog/change-the-width-of-master-view-in-split-view-controller) — Use Your Loaf · article catalogue
  **Published:** `2015-05-25T15:15:43+01:00`
  **NeKI brief:** Customizes split-view primary-column width while respecting adaptive display modes. Width is part of navigation ergonomics, so constrain it with minimum readable content rather than one fixed pixel value.
- [Animating Autolayout Constraints](https://useyourloaf.com/blog/animating-autolayout-constraints) — Use Your Loaf · article catalogue
  **Published:** `2015-05-18T21:20:41+01:00`
  **NeKI brief:** Animates Auto Layout changes by updating constraints inside an animation block and forcing layout at the right point. Model constraints describe the end state; avoid independently animating frames that conflict with them.
- [Search bar not showing without a scope bar](https://useyourloaf.com/blog/search-bar-not-showing-without-a-scope-bar) — Use Your Loaf · article catalogue
  **Published:** `2015-04-26T21:07:06+01:00`
  **NeKI brief:** Diagnoses UISearchBar display behavior when scope-bar configuration affects layout visibility. Fix the actual search-controller containment and sizing constraints rather than compensating with arbitrary frames.
- [Useful OS X Resources for iOS Developers](https://useyourloaf.com/blog/useful-os-x-resources-for-ios-developers) — Use Your Loaf · article catalogue
  **Published:** `2015-03-09T18:21:17+00:00`
  **NeKI brief:** Curates macOS resources useful to iOS developers exploring adjacent platform APIs. Treat recommendations as discovery leads and verify current platform guidance before relying on historical material.
- [Updating to the iOS 8 Search Controller](https://useyourloaf.com/blog/updating-to-the-ios-8-search-controller) — Use Your Loaf · article catalogue
  **Published:** `2015-02-16T20:13:28+00:00`
  **NeKI brief:** Migrates search interfaces to UISearchController, separating presentation from result updating. Modern search state needs lifecycle-aware ownership so dismissal and restoration do not leave stale filters.
- [Weekly Swift 3, Interfaces and CoreData – Donny Wals](https://www.donnywals.com/weekly-swift-3-interfaces-and-coredata) — Donny Wals · article catalogue
  **Published:** `2015-02-13T09:09:35+00:00`
  **NeKI brief:** The Swift learning update connects protocol interfaces with Core Data exploration, showing how persistence concerns and type contracts influence early architecture choices.
- [Using a Launch Screen Storyboard](https://useyourloaf.com/blog/using-a-launch-screen-storyboard) — Use Your Loaf · article catalogue
  **Published:** `2014-12-24T23:02:20+00:00`
  **NeKI brief:** Uses a launch-screen storyboard for static startup visuals without executing app logic. Keep the screen simple and consistent with the first rendered view to avoid perceived launch flicker.
- [iPhone 6 Plus Pixel Peeping Follow-Up – Ole Begemann](https://oleb.net/blog/2014/12/pixel-peeping-followup) — Ole Begemann · article catalogue
  **Published:** `2014-12-17T15:51:00Z`
  **NeKI brief:** Examines Display Zoom rendering on iPhone 6 and 6 Plus, distinguishing logical point dimensions from backing-pixel buffers so UI debugging does not confuse interface scale with panel resolution.
- [Pay - NSHipster](https://nshipster.com/apple-pay) — NSHipster · article catalogue
  **Published:** `2014-12-08T00:00:00-08:00`
  **NeKI brief:** Apple Pay delegates payment authorization to system UI and tokenized payment data. Use it to reduce handling of sensitive card information, implementing merchant validation, server-side processing and clear cancellation states correctly.
- [WatchKit - NSHipster](https://nshipster.com/watchkit) — NSHipster · article catalogue
  **Published:** `2014-12-01T00:00:00-08:00`
  **NeKI brief:** WatchKit introduced watch-specific UI, lifecycle and communication patterns distinct from an iPhone app. Use this historical guide when reading legacy watch code, preferring current watchOS architecture guidance for new development.
- [iPhone 6 Plus Pixel Peeping – Ole Begemann](https://oleb.net/blog/2014/11/iphone-6-plus-screen) — Ole Begemann · article catalogue
  **Published:** `2014-11-20T00:13:00Z`
  **NeKI brief:** Presents iPhone 6 Plus Pixel Peeping, providing concrete engineering context that Apple-platform developers can use when evaluating the described technique or workflow.
- [UIPrintInteractionController - NSHipster](https://nshipster.com/uiprintinteractioncontroller) — NSHipster · article catalogue
  **Published:** `2014-11-17T00:00:00-08:00`
  **NeKI brief:** UIPrintInteractionController presents platform printing UI for documents, images and formatters. Use it to delegate printer selection and job configuration to iOS, supplying correctly sized printable content and completion handling.
- [Core Location in iOS 8 - NSHipster](https://nshipster.com/core-location-in-ios-8) — NSHipster · article catalogue
  **Published:** `2014-11-10T00:00:00-08:00`
  **NeKI brief:** Core Location authorization and background behavior changed substantially in iOS 8. Use this as legacy context, but implement current permission descriptions, accuracy choices and authorization flows from up-to-date documentation.
- [UISplitViewController - NSHipster](https://nshipster.com/uisplitviewcontroller) — NSHipster · article catalogue
  **Published:** `2014-11-03T00:00:00-08:00`
  **NeKI brief:** UISplitViewController coordinates primary and detail content across compact and regular layouts. Use it to express content hierarchy adaptively, letting the system collapse and expand rather than manually maintaining parallel navigation stacks.
- [CMDeviceMotion - NSHipster](https://nshipster.com/cmdevicemotion) — NSHipster · article catalogue
  **Published:** `2014-10-28T00:00:00-07:00`
  **NeKI brief:** CMDeviceMotion delivers fused accelerometer, gyroscope and magnetometer data for motion-aware features. Use appropriate update intervals and reference frames, stopping updates promptly to avoid battery cost and misleading sensor assumptions.
- [Inter-Process Communication - NSHipster](https://nshipster.com/inter-process-communication) — NSHipster · article catalogue
  **Published:** `2014-10-17T00:00:00-07:00`
  **NeKI brief:** Inter-process communication on Apple platforms crosses explicit boundaries such as extensions, services and URL schemes. Use the narrowest supported mechanism, validate all received data and never assume the other process is trusted.
- [UIAlertController Changes in iOS 8](https://useyourloaf.com/blog/uialertcontroller-changes-in-ios-8) — Use Your Loaf · article catalogue
  **Published:** `2014-09-05T10:23:36+01:00`
  **NeKI brief:** Covers UIAlertController as the modern replacement for deprecated alert and action-sheet APIs. Present alerts from the appropriate controller and keep actions focused on explicit recovery choices.
- [Replacing Launch Images With Storyboards – Ole Begemann](https://oleb.net/blog/2014/08/replacing-launch-images-with-storyboards) — Ole Begemann · article catalogue
  **Published:** `2014-08-28T18:47:00Z`
  **NeKI brief:** Launch screen storyboards replace static image variants with adaptive layout, reducing device-specific assets. The migration must avoid app-like initialization work because the system displays the launch screen before the process is ready.
- [iOS 8 Camera Privacy Settings](https://useyourloaf.com/blog/ios-8-camera-privacy-settings) — Use Your Loaf · article catalogue
  **Published:** `2014-07-16T21:18:01+01:00`
  **NeKI brief:** Covers camera privacy permissions and the need for a clear usage description before requesting access. Denial is a normal path; provide fallback behavior instead of treating authorization as guaranteed.
- [iOS Core Animation Advanced Techniques](https://useyourloaf.com/blog/ios-core-animation-advanced-techniques) — Use Your Loaf · article catalogue
  **Published:** `2014-06-15T21:00:00+00:00`
  **NeKI brief:** Routes to advanced Core Animation concepts such as layers, timing, and compositing. Use the techniques when UIKit-level animation is insufficient, while preserving model-layer state for interruption correctness.
- [iOS 8 - NSHipster](https://nshipster.com/ios8) — NSHipster · article catalogue
  **Published:** `2014-06-09T00:00:00-07:00`
  **NeKI brief:** This iOS 8 API tour examines LocalAuthentication, WKWebView, NSQualityOfService, HealthKit statistics, motion data and Foundation formatter additions. Use it to decode legacy code paths, verifying modern availability and privacy requirements before reuse.
- [Scroll Views Inside Scroll Views – Ole Begemann](https://oleb.net/blog/2014/05/scrollviews-inside-scrollviews) — Ole Begemann · article catalogue
  **Published:** `2014-05-21T15:55:00Z`
  **NeKI brief:** Introduces a container scroll view that coordinates multiple nested scroll, table, or collection views, separating the combined outer scroll extent from each child view's own content behavior.
- [Reading QR Codes](https://useyourloaf.com/blog/reading-qr-codes) — Use Your Loaf · article catalogue
  **Published:** `2014-05-13T12:00:00+00:00`
  **NeKI brief:** Uses camera capture metadata output to recognize QR codes in an iOS flow. Permission handling, session lifecycle, and validation of scanned payloads are required beyond simply detecting a code.
- [Parallax Scrolling – Ole Begemann](https://oleb.net/blog/2014/05/parallax-scrolling-collectionview) — Ole Begemann · article catalogue
  **Published:** `2014-05-02T15:32:00Z`
  **NeKI brief:** Implements collection-view parallax by deriving each cell image position from the scroll view's translated bounds, keeping the visible image movement synchronized with reusable-cell layout.
- [Understanding UIScrollView – Ole Begemann](https://oleb.net/blog/2014/04/understanding-uiscrollview) — Ole Begemann · article catalogue
  **Published:** `2014-04-30T17:12:00Z`
  **NeKI brief:** The article explains UIScrollView behavior and offers practical guidance for understanding scrolling and layout in iOS interfaces.
- [UIActivityViewController - NSHipster](https://nshipster.com/uiactivityviewcontroller) — NSHipster · article catalogue
  **Published:** `2014-04-21T00:00:00-07:00`
  **NeKI brief:** UIActivityViewController offers system and extension-provided sharing actions for supplied items. Use it to avoid hand-built share menus, excluding unsuitable activity types only when product requirements genuinely demand it.
- [Data Detection for Links](https://useyourloaf.com/blog/data-detection-for-links) — Use Your Loaf · article catalogue
  **Published:** `2014-04-15T21:33:00+00:00`
  **NeKI brief:** Uses data detectors to recognize links and other structured content in text without hand-written parsing. Detected output still needs validation and user-safe routing before an app opens external destinations.
- [How I Learned to Stop Worrying and Love Cocoa Auto Layout – Ole Begemann](https://oleb.net/blog/2014/03/how-i-learned-to-stop-worrying-and-love-auto-layout) — Ole Begemann · article catalogue
  **Published:** `2014-03-03T19:10:00Z`
  **NeKI brief:** Shows where Auto Layout can coexist with manual frame calculation, using constraints for adaptable structure while retaining explicit layout code where constraint systems would add unnecessary complexity.
- [Synthesized Speech From Text](https://useyourloaf.com/blog/synthesized-speech-from-text) — Use Your Loaf · article catalogue
  **Published:** `2014-01-08T17:08:00+00:00`
  **NeKI brief:** Uses speech synthesis APIs to turn text into spoken output with selectable voices and rates. Accessibility requires respecting system settings and making speech interruption or cancellation predictable.
- [Motion Effects](https://useyourloaf.com/blog/motion-effects) — Use Your Loaf · article catalogue
  **Published:** `2014-01-03T14:35:00+00:00`
  **NeKI brief:** Adds motion effects for subtle parallax based on device movement. Effects should remain optional and restrained, since motion sensitivity and accessibility settings can make decorative movement harmful.
- [UIApplicationDelegate launchOptions - NSHipster](https://nshipster.com/launch-options) — NSHipster · article catalogue
  **Published:** `2013-12-16T00:00:00-08:00`
  **NeKI brief:** Application launch options expose the cause of an iOS app startup, such as a notification or URL. The guide is useful for routing at the lifecycle boundary before scene-based APIs take over navigation responsibility.
- [Multipeer Connectivity - NSHipster](https://nshipster.com/multipeer-connectivity) — NSHipster · article catalogue
  **Published:** `2013-12-09T00:00:00-08:00`
  **NeKI brief:** Multipeer Connectivity discovers nearby peers and exchanges data over local transports. Follow it to model invitations, sessions and unreliable proximity, rather than assuming cloud-style connectivity or identity guarantees.
- [Collection View Default Gestures](https://useyourloaf.com/blog/collection-view-default-gestures) — Use Your Loaf · article catalogue
  **Published:** `2013-09-28T20:12:00+00:00`
  **NeKI brief:** Explains collection-view gesture behavior and conflicts with custom recognizers. Let default selection and scrolling win unless a custom interaction has a clear precedence and cancellation policy.
- [UIPopover arrow not repositioned correctly on rotation](https://useyourloaf.com/blog/uipopover-arrow-not-repositioned-correctly-on-rotation) — Use Your Loaf · article catalogue
  **Published:** `2013-09-27T21:12:00+00:00`
  **NeKI brief:** Diagnoses popover arrow positioning after rotation by updating source rectangles and presentation context. Rotation changes geometry, so cached anchor coordinates must not survive trait or bounds changes.
- [UIMenuController - NSHipster](https://nshipster.com/uimenucontroller) — NSHipster · article catalogue
  **Published:** `2013-07-22T00:00:00-07:00`
  **NeKI brief:** UIMenuController is a legacy UIKit API for text-selection and contextual edit actions. Use it only when maintaining older code; adopt current menu and command APIs for new context-menu behavior.
- [NSUUID /CFUUIDRef /UIDevice -uniqueIdentifier /-identifierForVendor - NSHipster](https://nshipster.com/uuid-udid-unique-identifier) — NSHipster · article catalogue
  **Published:** `2013-06-24T00:00:00-07:00`
  **NeKI brief:** UUID values provide app-generated identifiers without exposing a device-wide stable identifier. Use them for object identity and installation-scoped records, respecting platform privacy rules and never rebuilding deprecated device tracking.
- [UIRefreshControl Fun and Games](https://useyourloaf.com/blog/uirefreshcontrol-fun-and-games) — Use Your Loaf · article catalogue
  **Published:** `2013-06-18T20:57:00+00:00`
  **NeKI brief:** Uses UIRefreshControl to expose pull-to-refresh with a clear begin and end lifecycle. End refreshing only after the requested data path completes, including error and cancellation cases.
- [Checking version and device when restoring state](https://useyourloaf.com/blog/checking-version-and-device-when-restoring-state) — Use Your Loaf · article catalogue
  **Published:** `2013-06-01T21:46:00+00:00`
  **NeKI brief:** Validates app version and device context during state restoration to avoid restoring incompatible UI state. Restoration should fail safely when model schema or navigation assumptions change.
- [State Preservation and Restoration](https://useyourloaf.com/blog/state-preservation-and-restoration) — Use Your Loaf · article catalogue
  **Published:** `2013-05-21T12:00:00+00:00`
  **NeKI brief:** Introduces UIKit state preservation and restoration for rebuilding navigation after termination. Persist only stable, minimal identifiers and reconstruct transient UI from the current model state.
- [10 Things You Need to Know About Cocoa Auto Layout – Ole Begemann](https://oleb.net/blog/2013/03/things-you-need-to-know-about-cocoa-autolayout) — Ole Begemann · article catalogue
  **Published:** `2013-03-31T19:08:00Z`
  **NeKI brief:** Distills Auto Layout into constraint sufficiency, priorities, and intrinsic content size, helping developers reason about ambiguous or unsatisfiable layouts instead of treating constraints as fixed frame assignments.
- [UIAppearance - NSHipster](https://nshipster.com/uiappearance) — NSHipster · article catalogue
  **Published:** `2013-03-11T00:00:00-07:00`
  **NeKI brief:** UIAppearance applies default UIKit styling through appearance proxies before views are displayed. Use it for broad consistent theming, testing containment and lifecycle behavior rather than expecting it to override every instance property.
- [There is a Bug in the NSFetchedResultsControllerDelegate Documentation – Ole Begemann](https://oleb.net/blog/2013/02/nsfetchedresultscontroller-documentation-bug) — Ole Begemann · article catalogue
  **Published:** `2013-02-27T16:24:00Z`
  **NeKI brief:** Identifies a NSFetchedResultsController delegate documentation error around table updates, illustrating why insertion, deletion, move, and reload handling must follow the controller's actual index-path contract.
- [Apple Webpage Touch Icons](https://useyourloaf.com/blog/apple-webpage-icons) — Use Your Loaf · article catalogue
  **Published:** `2013-02-23T22:32:00+00:00`
  **NeKI brief:** Explains webpage and touch icon assets used by Apple platform browsers and home-screen shortcuts. Icons need correct sizes and metadata, while modern web manifests may add current requirements.
- [NSLocalizedString - NSHipster](https://nshipster.com/nslocalizedstring) — NSHipster · article catalogue
  **Published:** `2013-01-21T00:00:00-08:00`
  **NeKI brief:** Explains NSLocalizedString lookup through string tables, bundle context, and developer comments. Use it to review localization keys and fallback behavior in older UIKit code, then compare with current String Catalog workflows.
- [Open With Menu Duplicates](https://useyourloaf.com/blog/open-with-duplicates) — Use Your Loaf · article catalogue
  **Published:** `2013-01-01T12:24:00+00:00`
  **NeKI brief:** Diagnoses duplicate “Open With” entries as Launch Services registration state rather than application content. Reset or rebuild registrations carefully and verify the target app's document type declarations.
- [Supporting the 4-inch Retina Display](https://useyourloaf.com/blog/retina-4-support) — Use Your Loaf · article catalogue
  **Published:** `2012-12-31T15:10:00+00:00`
  **NeKI brief:** Covers adapting artwork and layout for older Retina 4-inch devices. The durable principle is adaptive design and asset scaling; device-specific branches should remain a last resort.
- [Accessing and Pretty-Printing the Elements of a CGPath – Ole Begemann](https://oleb.net/blog/2012/12/accessing-pretty-printing-cgpath-elements) — Ole Begemann · article catalogue
  **Published:** `2012-12-07T15:00:00Z`
  **NeKI brief:** Iterates CGPath elements through Core Graphics callbacks and formats their move, line, curve, and close commands, providing a practical debugging view of path geometry.
- [KVC Collection Operators - NSHipster](https://nshipster.com/kvc-collection-operators) — NSHipster · article catalogue
  **Published:** `2012-12-03T00:00:00-08:00`
  **NeKI brief:** Uses Key-Value Coding collection operators to aggregate, filter, and transform object properties without manual loops. Treat it as legacy Objective-C machinery and verify key paths, nil handling, and Swift alternatives before reuse.
- [UILocalizedIndexedCollation - NSHipster](https://nshipster.com/uilocalizedindexedcollation) — NSHipster · article catalogue
  **Published:** `2012-10-29T00:00:00-07:00`
  **NeKI brief:** Uses UILocalizedIndexedCollation to build locale-aware section indexes for large table views. Follow it when supporting legacy contact or catalog screens, verifying collation titles, section ordering, and modern list alternatives.
- [NSLinguisticTagger - NSHipster](https://nshipster.com/nslinguistictagger) — NSHipster · article catalogue
  **Published:** `2012-10-22T00:00:00-07:00`
  **NeKI brief:** Explains NSLinguisticTagger APIs for tokenization, language identification, lexical classes, and sentence boundaries. Use it for legacy text-analysis pipelines, validating locale support and replacing deprecated behavior with current Natural Language APIs where appropriate.
- [Presenting View Controllers](https://useyourloaf.com/blog/presenting-view-controllers) — Use Your Loaf · article catalogue
  **Published:** `2012-10-08T21:01:00+00:00`
  **NeKI brief:** Explains UIKit view-controller presentation and the distinction from navigation pushes. Choose presentation style based on task modality, dismissal ownership, and adaptive behavior.
- [UICollectionView - NSHipster](https://nshipster.com/uicollectionview) — NSHipster · article catalogue
  **Published:** `2012-09-24T00:00:00-07:00`
  **NeKI brief:** Introduces UICollectionView layout, data-source, and reusable-cell primitives for grid and custom collection interfaces. Follow it when maintaining UIKit screens, then verify modern diffable data sources, compositional layouts, and cell registration choices.
- [CharacterSet - NSHipster](https://nshipster.com/characterset) — NSHipster · article catalogue
  **Published:** `2012-09-17T00:00:00-07:00`
  **NeKI brief:** Explains CharacterSet as a Unicode scalar set used for trimming, filtering, and searching strings, not a collection of Swift Character values. Use it to avoid grapheme/scalar confusion in text-processing code.
- [Prototype Table View Cells Not Working With VoiceOver](https://useyourloaf.com/blog/prototype-table-view-cells-not-working-with-voiceover) — Use Your Loaf · article catalogue
  **Published:** `2012-09-07T16:20:00+00:00`
  **NeKI brief:** Reproduces an iOS 5 device-only crash in prototype table cells when VoiceOver is active. Use it to distinguish a framework accessibility bug from ordinary data-source mistakes in legacy table-view diagnostics.
- [Using Appearance Proxy To Style Apps](https://useyourloaf.com/blog/using-appearance-proxy-to-style-apps) — Use Your Loaf · article catalogue
  **Published:** `2012-08-24T15:00:00+00:00`
  **NeKI brief:** Uses UIAppearance to apply global UIKit styling at creation time. Appearance proxies are broad and implicit, so avoid using them for context-specific state or dynamic theme changes.
- [Keeping Mountain Lion Awake](https://useyourloaf.com/blog/keeping-mountain-lion-awake) — Use Your Loaf · article catalogue
  **Published:** `2012-08-09T16:50:00+00:00`
  **NeKI brief:** Discusses preventing macOS sleep for a long-running development task as historical platform tooling context. Production software should use supported power-management APIs and release assertions promptly.
- [NSCache - NSHipster](https://nshipster.com/nscache) — NSHipster · article catalogue
  **Published:** `2012-07-14T00:00:00-07:00`
  **NeKI brief:** NSCache provides memory-sensitive object caching with automatic eviction behavior. The guide is useful for avoiding unbounded dictionaries, while treating cached values as disposable and retaining a correct source of truth.
- [Formatters and Locale Changes](https://useyourloaf.com/blog/formatters-and-locale-changes) — Use Your Loaf · article catalogue
  **Published:** `2012-07-09T20:37:00+00:00`
  **NeKI brief:** Responds to locale changes when using date and number formatters so presentation stays correct for the user's settings. Cache formatters carefully and invalidate or rebuild when locale-dependent output changes.
- [Customizing Appearance With Resizable Images](https://useyourloaf.com/blog/customizing-appearance-with-resizable-images) — Use Your Loaf · article catalogue
  **Published:** `2012-07-05T20:35:00+00:00`
  **NeKI brief:** Uses resizable images and cap insets to scale UI artwork without distorting corners or borders. Asset setup should encode stretch regions clearly and be tested at extreme control sizes.
- [Storyboard Segues](https://useyourloaf.com/blog/storyboard-segues) — Use Your Loaf · article catalogue
  **Published:** `2012-06-21T11:26:00+00:00`
  **NeKI brief:** Explains storyboard segues as declarative navigation connections with identifiers and preparation hooks. Keep routing data separate from visual transitions so navigation remains testable and adaptable.
- [Using Number Formatters](https://useyourloaf.com/blog/using-number-formatters) — Use Your Loaf · article catalogue
  **Published:** `2012-06-14T23:20:00+00:00`
  **NeKI brief:** Uses NumberFormatter for locale-aware number, currency, and percentage presentation. Formatter configuration belongs at the display boundary; never use formatted strings as a substitute for numeric storage.
- [iOS 6 WWDC Keynote Updates](https://useyourloaf.com/blog/ios-6-wwdc-keynote-updates) — Use Your Loaf · article catalogue
  **Published:** `2012-06-11T20:51:00+00:00`
  **NeKI brief:** Summarizes iOS 6 keynote-era updates as historical reference material. The link can explain legacy code decisions, but current feature planning requires up-to-date Apple sources.
- [Compressing PNG Images](https://useyourloaf.com/blog/compressing-png-images) — Use Your Loaf · article catalogue
  **Published:** `2012-06-08T14:36:00+00:00`
  **NeKI brief:** Discusses PNG compression trade-offs for reducing app asset size without changing image semantics. Measure actual bundle and decode impact; aggressive compression may affect workflow or transparency behavior.
- [Programming iOS 5 by Matt Neuburg](https://useyourloaf.com/blog/programming-ios-5-by-matt-neuburg) — Use Your Loaf · article catalogue
  **Published:** `2012-05-10T22:14:00+00:00`
  **NeKI brief:** Routes to historical iOS 5 programming material for legacy-code context. Its design lessons may be useful, but APIs and recommended patterns must be checked against current platforms.
- [Static Table Views with Storyboards](https://useyourloaf.com/blog/static-table-views-with-storyboards) — Use Your Loaf · article catalogue
  **Published:** `2012-05-07T14:14:00+00:00`
  **NeKI brief:** Uses static table-view cells in storyboards for fixed settings-style content without a dynamic data source. This is suitable for small stable forms, while changing content should use model-driven cells.
- [Updating for iPad retina display](https://useyourloaf.com/blog/updating-for-ipad-retina-display) — Use Your Loaf · article catalogue
  **Published:** `2012-03-16T22:15:00+00:00`
  **NeKI brief:** Updates assets and layout for iPad Retina displays through scale-aware image resources. Use scalable assets and adaptive constraints so similar future hardware needs no device-specific rewrite.
- [initWithNibName:bundle: Breaks Encapsulation – Ole Begemann](https://oleb.net/blog/2012/01/initWithNibName-bundle-breaks-encapsulation) — Ole Begemann · article catalogue
  **Published:** `2012-01-23T18:00:00Z`
  **NeKI brief:** Shows how exposing nib names in UIViewController initialization leaks presentation details, motivating factory or subclass boundaries that preserve view-construction encapsulation.
- [UIStepper control](https://useyourloaf.com/blog/uistepper-control) — Use Your Loaf · article catalogue
  **Published:** `2012-01-04T21:07:00+00:00`
  **NeKI brief:** Uses UIStepper for bounded incremental numeric input with system-consistent controls. Pair the stepper with a clear value display and validate range changes when model constraints update.
- [UIAlertView changes in iOS 5](https://useyourloaf.com/blog/uialertview-changes-in-ios-5) — Use Your Loaf · article catalogue
  **Published:** `2011-12-14T21:27:00+00:00`
  **NeKI brief:** Explains historical UIAlertView behavior changes. New code should use UIAlertController, while legacy migration must preserve action roles and dismissal paths.
- [Tutorial: How to Sort and Group UITableView by Date – Ole Begemann](https://oleb.net/blog/2011/12/tutorial-how-to-sort-and-group-uitableview-by-date) — Ole Begemann · article catalogue
  **Published:** `2011-12-02T17:40:00Z`
  **NeKI brief:** Groups table-view records by calendar date after normalizing timestamps with an explicit calendar and time zone, separating sort keys from localized section-title presentation.
- [Creating Gesture Recognizers with Interface Builder](https://useyourloaf.com/blog/creating-gesture-recognizers-with-interface-builder) — Use Your Loaf · article catalogue
  **Published:** `2011-11-24T21:47:00+00:00`
  **NeKI brief:** Adds gesture recognizers in Interface Builder for simple view interactions. Configure delegate and conflict behavior deliberately; design-time attachment does not resolve gesture precedence automatically.
- [Mail app style Split View Controller with a sliding master view](https://useyourloaf.com/blog/mail-app-style-split-view-controller-with-a-sliding-master-v) — Use Your Loaf · article catalogue
  **Published:** `2011-11-16T21:51:00+00:00`
  **NeKI brief:** Builds a Mail-style split-view navigation pattern with a sliding master panel. Modern adaptive containers should preserve selection and accessibility when columns appear, hide, or collapse.
- [Stanford iOS development course updated for iOS 5](https://useyourloaf.com/blog/stanford-ios-development-course-updated-for-ios-5) — Use Your Loaf · article catalogue
  **Published:** `2011-11-16T21:01:00+00:00`
  **NeKI brief:** Routes to a historical Stanford iOS course updated for iOS 5. It may explain legacy concepts, but implementation details and tooling must be revalidated today.
- [iOS 5 Split View Controller Changes](https://useyourloaf.com/blog/ios-5-split-view-controller-changes) — Use Your Loaf · article catalogue
  **Published:** `2011-10-19T19:40:00+00:00`
  **NeKI brief:** Explains iOS 5 split-view controller changes as legacy UIKit navigation context. Modern adaptive split views should preserve the same core selection and containment invariants across size changes.
- [App Store notifications](https://useyourloaf.com/blog/app-store-notifications) — Use Your Loaf · article catalogue
  **Published:** `2011-10-11T20:47:00+00:00`
  **NeKI brief:** Covers App Store-related notifications as a route for tracking distribution events. External service notifications require clear ownership and verification rather than driving critical app state directly.
- [iTunes Connect App Status Update](https://useyourloaf.com/blog/itunes-connect-app-status-update) — Use Your Loaf · article catalogue
  **Published:** `2011-08-29T17:12:00+00:00`
  **NeKI brief:** Discusses historical iTunes Connect status updates as release-management context. Current store workflows and status meanings should be verified through modern App Store Connect documentation.
- [Using UIActionSheet for external actions](https://useyourloaf.com/blog/using-uiactionsheet-for-external-actions) — Use Your Loaf · article catalogue
  **Published:** `2011-08-26T18:35:00+00:00`
  **NeKI brief:** Uses UIActionSheet for external actions as historical UIKit context. Migrate new code to UIAlertController actions while preserving destructive roles and cancellation behavior.
- [Using pattern images to set background views](https://useyourloaf.com/blog/using-pattern-images-to-set-background-views) — Use Your Loaf · article catalogue
  **Published:** `2011-08-22T16:20:00+00:00`
  **NeKI brief:** Uses pattern images for repeating background visuals without scaling one bitmap across a large view. Ensure patterns maintain contrast and do not compete with primary content or accessibility settings.
- [Printing Headers and Footers with a Print Page Renderer](https://useyourloaf.com/blog/printing-headers-and-footers-with-a-print-page-renderer) — Use Your Loaf · article catalogue
  **Published:** `2011-08-08T21:47:00+00:00`
  **NeKI brief:** Uses a print page renderer to add headers and footers consistently across printed pages. Rendering code should calculate page bounds and content insets explicitly for each printer format.
- [Basic Printing with AirPrint](https://useyourloaf.com/blog/basic-printing-with-airprint) — Use Your Loaf · article catalogue
  **Published:** `2011-08-04T20:07:00+00:00`
  **NeKI brief:** Introduces basic AirPrint integration through UIKit printing controllers and formatter content. Print flows need page layout, user cancellation, and graceful handling when no printer is available.
- [Supporting older versions of iOS](https://useyourloaf.com/blog/supporting-older-versions-of-ios) — Use Your Loaf · article catalogue
  **Published:** `2011-07-13T20:16:00+00:00`
  **NeKI brief:** Explains balancing older iOS support against API availability and maintenance cost. Centralize compatibility layers and retire them when the deployment target advances.
- [Thoughts on iOS 5](https://useyourloaf.com/blog/thoughts-on-ios-5) — Use Your Loaf · article catalogue
  **Published:** `2011-06-20T19:59:00+00:00`
  **NeKI brief:** Records thoughts on iOS 5 as historical ecosystem context. It may illuminate legacy code choices, but it is not current technical guidance.
- [Searching Twitter with iOS](https://useyourloaf.com/blog/searching-twitter-with-ios) — Use Your Loaf · article catalogue
  **Published:** `2011-06-16T21:00:00+00:00`
  **NeKI brief:** Integrates a Twitter search flow as historical third-party API context. Keep vendor requests behind an adapter so authentication, rate limits, and payload changes do not spread through the app.
- [NSFileManager defaultManager is not thread safe](https://useyourloaf.com/blog/nsfilemanager-defaultmanager-is-not-thread-safe) — Use Your Loaf · article catalogue
  **Published:** `2011-06-12T18:53:00+00:00`
  **NeKI brief:** Explains FileManager thread-safety limitations in older Foundation usage. File operations should be isolated and coordinated, especially when multiple tasks read or mutate the same paths.
- [Presenting a Mac dialog sheet with visual cue effects | Cocoa with Love](https://www.cocoawithlove.com/2011/05/presenting-mac-dialog-sheet-with-visual.html) — Cocoa with Love · article catalogue
  **Published:** `2011-05-05`
  **NeKI brief:** AppKit dialog sheets combine modal flow with visual cue effects, requiring window lifecycle coordination so animation feedback does not obscure dismissal or focus behavior.
- [Stanford iOS App Development course](https://useyourloaf.com/blog/stanford-ios-app-development-course) — Use Your Loaf · article catalogue
  **Published:** `2011-04-21T18:45:00+00:00`
  **NeKI brief:** Routes to a Stanford iOS course as foundational but historical learning material. Use it for concepts, then verify APIs, tooling, and UI guidance against current documentation.
- [Objective-C Fundamentals](https://useyourloaf.com/blog/objective-c-fundamentals) — Use Your Loaf · article catalogue
  **Published:** `2011-04-09T22:36:00+00:00`
  **NeKI brief:** Introduces Objective-C fundamentals useful for maintaining interoperable or legacy iOS code. Concepts such as messaging and ownership explain behavior, but modern Swift-first APIs may be preferable for new work.
- [Interface Builder Outlet Collections](https://useyourloaf.com/blog/interface-builder-outlet-collections) — Use Your Loaf · article catalogue
  **Published:** `2011-03-28T18:49:00+00:00`
  **NeKI brief:** Uses outlet collections to connect multiple interface elements to one controller property. Collections simplify repeated configuration, while ordering and optional outlet availability must be handled safely.
- [Speeding up table view cell loading with UINib](https://useyourloaf.com/blog/speeding-up-table-view-cell-loading-with-uinib) — Use Your Loaf · article catalogue
  **Published:** `2011-02-28T22:52:00+00:00`
  **NeKI brief:** Uses UINib registration to load reusable table cells efficiently while keeping interface definitions separate. Performance still depends on cell configuration cost and avoiding repeated layout or image work.
- [Advanced drawing using AppKit | Cocoa with Love](https://www.cocoawithlove.com/2011/01/advanced-drawing-using-appkit.html) — Cocoa with Love · article catalogue
  **Published:** `2011-01-31`
  **NeKI brief:** Advanced AppKit drawing composes paths, transforms, and clipping to control raster output, trading manual geometry for predictable rendering beyond standard controls.
- [UITableView construction, drawing and management (revisited) | Cocoa with Love](https://www.cocoawithlove.com/2010/12/uitableview-construction-drawing-and.html) — Cocoa with Love · article catalogue
  **Published:** `2010-12-19`
  **NeKI brief:** UITableView performance depends on cell reuse, drawing cost, and when data management occurs, not simply on row count. The revisited construction guide offers profiling-oriented decisions for legacy UIKit lists.
- [Localizing iPhone App Settings Strings](https://useyourloaf.com/blog/localizing-iphone-app-settings-strings) — Use Your Loaf · article catalogue
  **Published:** `2010-12-17T22:59:00+00:00`
  **NeKI brief:** Localizes Settings.bundle strings so system settings screens match the app's supported languages. Keep keys stable and validate long translated labels in the actual Settings UI.
- [Localizing iPhone App Icon is not supported](https://useyourloaf.com/blog/localizing-iphone-app-icon-is-not-supported) — Use Your Loaf · article catalogue
  **Published:** `2010-12-16T22:19:00+00:00`
  **NeKI brief:** Explains that iPhone app icons are not localized like ordinary bundle strings. Branding assets should remain consistent, while localized display names and in-app labels carry language-specific content.
- [Localize iPhone Application Name](https://useyourloaf.com/blog/localize-iphone-application-name) — Use Your Loaf · article catalogue
  **Published:** `2010-12-15T20:50:00+00:00`
  **NeKI brief:** Localizes an iPhone application's display name through bundle resources rather than hard-coded UI text. Verify each locale in system surfaces where truncation and naming rules differ from in-app labels.
- [iAd Framework updates for iOS 4.2](https://useyourloaf.com/blog/iad-framework-updates-for-ios-42) — Use Your Loaf · article catalogue
  **Published:** `2010-11-27T23:18:00+00:00`
  **NeKI brief:** Records iAd framework updates as historical advertising SDK context. New integrations should use current supported services and isolate ad-provider details behind a replaceable boundary.
- [iOS 4.2 is here](https://useyourloaf.com/blog/ios-42-is-here) — Use Your Loaf · article catalogue
  **Published:** `2010-11-22T17:36:00+00:00`
  **NeKI brief:** Notes iOS 4.2 availability as historical platform context. It can explain old compatibility code, but current behavior and availability must be verified from supported documentation.
- [Back to the Mac? 12 features from iOS I'd like to see in Lion | Cocoa with Love](https://www.cocoawithlove.com/2010/11/back-to-mac-12-features-from-ios-i-like.html) — Cocoa with Love · article catalogue
  **Published:** `2010-11-20`
  **NeKI brief:** Comparing iOS interaction features with Mac conventions highlights where platform transfer improves consistency and where pointer, keyboard, and window models require different decisions.
- [A deployment script for a generic Cocoa Mac application | Cocoa with Love](https://www.cocoawithlove.com/2010/11/deployment-script-for-generic-cocoa-mac.html) — Cocoa with Love · article catalogue
  **Published:** `2010-11-05`
  **NeKI brief:** A deployment script packages a generic Cocoa app reproducibly, moving signing and resource layout out of manual steps while making build assumptions inspectable.
- [Swiping to delete rows from a table](https://useyourloaf.com/blog/swiping-to-delete-rows-from-a-table) — Use Your Loaf · article catalogue
  **Published:** `2010-10-04T22:04:00+00:00`
  **NeKI brief:** Uses table-row swipe deletion with an explicit model update and confirmation policy for destructive data. Keep the UI and data source synchronized so cancelled or failed deletes restore the row correctly.
- [Dynamically loading new rows into a table](https://useyourloaf.com/blog/dynamically-loading-new-rows-into-a-table) — Use Your Loaf · article catalogue
  **Published:** `2010-10-02T21:10:00+00:00`
  **NeKI brief:** Loads additional table rows dynamically while preserving consistent data-source updates and visible state. Batch updates must match the model changes exactly to avoid invalid table assertions.
- [A ZoomingViewController to animate a UIView to fullscreen | Cocoa with Love](https://www.cocoawithlove.com/2010/09/zoomingviewcontroller-to-animate-uiview.html) — Cocoa with Love · article catalogue
  **Published:** `2010-09-26`
  **NeKI brief:** Animating a view from its normal hierarchy to fullscreen requires preserving transforms, coordinate conversion, and restoration state. The ZoomingViewController example is useful for diagnosing jumps during custom UIKit transitions.
- [Placing iAd banners at the top of a table view](https://useyourloaf.com/blog/placing-iad-banners-at-the-top-of-a-table-view) — Use Your Loaf · article catalogue
  **Published:** `2010-09-16T19:53:00+00:00`
  **NeKI brief:** Places an ad banner with a table view as historical ad-layout context. New code should isolate provider UI and preserve content insets so optional ads do not break scrolling.
- [iOS SDK 4.2 Beta](https://useyourloaf.com/blog/ios-sdk-42-beta) — Use Your Loaf · article catalogue
  **Published:** `2010-09-15T18:29:00+00:00`
  **NeKI brief:** Records an iOS 4.2 beta as historical SDK context. Use it only to explain old compatibility code, never as current availability guidance.
- [Repeating an iOS local notification](https://useyourloaf.com/blog/repeating-an-ios-local-notification) — Use Your Loaf · article catalogue
  **Published:** `2010-09-13T19:10:00+00:00`
  **NeKI brief:** Schedules repeating local notifications with explicit calendar or interval triggers. Repetition needs cancellation and preference changes handled so outdated reminders do not persist.
- [Substituting local data for remote UIWebView requests | Cocoa with Love](https://www.cocoawithlove.com/2010/09/substituting-local-data-for-remote.html) — Cocoa with Love · article catalogue
  **Published:** `2010-09-06`
  **NeKI brief:** Substituting local data for remote UIWebView requests uses URL interception and a local response path, enabling deterministic offline rendering. The pattern helps test web-backed screens without relying on network timing.
- [iTunes 10 Toolbar Buttons](https://useyourloaf.com/blog/itunes-10-toolbar-buttons) — Use Your Loaf · article catalogue
  **Published:** `2010-09-05T20:24:00+00:00`
  **NeKI brief:** Discusses iTunes-style toolbar buttons as historical desktop UI styling context. Prefer current platform controls and semantics, keeping custom visuals from compromising accessibility or hit targets.
- [iTunes Connect App Status](https://useyourloaf.com/blog/itunes-connect-app-status) — Use Your Loaf · article catalogue
  **Published:** `2010-08-31T22:12:00+00:00`
  **NeKI brief:** Explains historical iTunes Connect app status transitions. Current distribution decisions should use App Store Connect's current states and avoid treating service status as app runtime state.
- [Popping Tabbed Navigation Controllers](https://useyourloaf.com/blog/popping-tabbed-navigation-controllers) — Use Your Loaf · article catalogue
  **Published:** `2010-08-30T16:26:00+00:00`
  **NeKI brief:** Handles navigation popping within tabbed controller hierarchies by respecting each tab's navigation stack. Restore selection and stack state deliberately instead of assuming one global back path.
- [Checking network connectivity when displaying iPhone iAds](https://useyourloaf.com/blog/checking-network-connectivity-when-displaying-iphone-iads) — Use Your Loaf · article catalogue
  **Published:** `2010-08-08T20:06:00+00:00`
  **NeKI brief:** React to connectivity changes around an ad banner instead of assuming a previously loaded ad remains actionable. Hide or refresh unavailable content when the app returns from background, so a network loss does not leave a misleading interactive surface.
- [Application Icon Troubles](https://useyourloaf.com/blog/application-icon-troubles) — Use Your Loaf · article catalogue
  **Published:** `2010-08-04T20:19:00+00:00`
  **NeKI brief:** iOS image naming conventions pair base and @2x files, while CFBundleIconFiles identifies icon families without duplicating every scale. Keep bundle metadata aligned with filenames; mismatches produce fallback icons or confusing device-specific behavior.
- [Adding Local Notifications with iOS 4](https://useyourloaf.com/blog/adding-local-notifications-with-ios-4) — Use Your Loaf · article catalogue
  **Published:** `2010-07-31T16:47:00+00:00`
  **NeKI brief:** Schedule local notifications for device-side reminders when no server-driven update is needed, and define the user action that resumes relevant app state. They complement push delivery but do not provide a background execution channel for arbitrary work.
- [iPad table backgroundView](https://useyourloaf.com/blog/ipad-table-backgroundview) — Use Your Loaf · article catalogue
  **Published:** `2010-07-21T20:24:00+00:00`
  **NeKI brief:** UITableView grouped backgrounds can render differently on iPad than on iPhone under the same default color. Set an explicit background view or color when appearance is part of the design, rather than relying on platform-specific system defaults.
- [Adding iAds to an application in an afternoon](https://useyourloaf.com/blog/adding-iads-to-an-application-in-an-afternoon) — Use Your Loaf · article catalogue
  **Published:** `2010-07-13T21:15:00+00:00`
  **NeKI brief:** Integrate iAds into a table-based app while checking API availability for an older deployment target. Keep ad-view setup and delegate behavior isolated so unavailable framework symbols or failed inventory do not disrupt the host interface.
- [Adding iOS4 Multitasking Support](https://useyourloaf.com/blog/adding-ios4-multitasking-support) — Use Your Loaf · article catalogue
  **Published:** `2010-07-04T21:34:00+00:00`
  **NeKI brief:** Support iOS multitasking by distinguishing fast app switching, local notifications, and bounded background completion. Save transient state before backgrounding and request extra execution time only for finite work, since suspension is not a guarantee of termination timing.
- [Symbol not found errors in universal apps](https://useyourloaf.com/blog/symbol-not-found-errors-in-universal-apps) — Use Your Loaf · article catalogue
  **Published:** `2010-06-21T20:01:00+00:00`
  **NeKI brief:** A symbol-not-found failure in a universal app often means a device-specific code path references APIs absent from the active runtime. Guard availability and ensure all architectures link compatible symbols, rather than relying on an iPad-only success to validate iPhone execution.
- [Using an image for the UISplitViewController popover button](https://useyourloaf.com/blog/using-an-image-for-the-uisplitviewcontroller-popover-button) — Use Your Loaf · article catalogue
  **Published:** `2010-06-14T18:34:00+00:00`
  **NeKI brief:** UISplitViewController supplies the portrait master-popover UIBarButtonItem through its delegate callback. Configure that provided item rather than replacing controller ownership, so showing and hiding the master view remains synchronized with split-view transitions.
- [Adding a settings bundle to an iPhone App](https://useyourloaf.com/blog/adding-a-settings-bundle-to-an-iphone-app) — Use Your Loaf · article catalogue
  **Published:** `2010-05-18T18:45:00+00:00`
  **NeKI brief:** Add a Settings bundle when preferences should be edited in the system Settings app, then read its registered defaults from the application. A rotation-lock example shows that the app must still observe and apply the preference at runtime.
- [Selecting images in Universal apps](https://useyourloaf.com/blog/selecting-images-in-universal-apps) — Use Your Loaf · article catalogue
  **Published:** `2010-05-13T12:21:00+00:00`
  **NeKI brief:** Select device-appropriate universal-app images through resource naming and bundle conventions instead of scattering device conditionals across views. Centralized asset selection scales better as display sizes grow and keeps image variants aligned with each platform's intended presentation.
- [iPad Gestures](https://useyourloaf.com/blog/ipad-gestures) — Use Your Loaf · article catalogue
  **Published:** `2010-05-04T21:30:00+00:00`
  **NeKI brief:** Use gesture recognizers for common tap, swipe, pinch, and rotation interactions instead of manually interpreting every touch sequence. Configure recognizer coexistence deliberately, because competing gestures can delay or cancel controls that previously received raw touches.
- [iPad Modal View Controllers](https://useyourloaf.com/blog/ipad-modal-view-controllers) — Use Your Loaf · article catalogue
  **Published:** `2010-05-03T11:43:00+00:00`
  **NeKI brief:** Present and dismiss modal view controllers from a clear owning controller, then select iPad presentation behavior that matches the available space. Universal apps must not assume an iPhone full-screen modal has the same lifecycle or visual role on iPad.
- [OBGradientView: A Simple UIView Wrapper for CAGradientLayer – Ole Begemann](https://oleb.net/blog/2010/04/obgradientview-a-simple-uiview-wrapper-for-cagradientlayer) — Ole Begemann · article catalogue
  **Published:** `2010-04-20T13:15:00Z`
  **NeKI brief:** Wraps CAGradientLayer in an OBGradientView UIView subclass, forwarding gradient properties while accepting UIColor arrays. The UIKit wrapper makes gradients autoresizable with ordinary view layout, avoiding manual layer management when a gradient should behave like a view background.
- [Application icon and image files](https://useyourloaf.com/blog/application-icon-and-image-files) — Use Your Loaf · article catalogue
  **Published:** `2010-04-05T11:44:00+00:00`
  **NeKI brief:** Plan app icon and launch-image assets by required device, scale, orientation, and App Store role rather than adding files reactively. A complete asset checklist prevents a build from working locally while missing submission or device-specific resources.
- [Creating alpha masks from text on the iPhone and Mac | Cocoa with Love](https://www.cocoawithlove.com/2009/09/creating-alpha-masks-from-text-on.html) — Cocoa with Love · article catalogue
  **Published:** `2009-09-09`
  **NeKI brief:** Creating alpha masks from text uses Core Graphics rendering and image compositing to turn glyph shapes into reusable transparency. Follow it when custom text effects need deterministic raster output.
- [Adding shadow effects to UITableView using CAGradientLayer | Cocoa with Love](https://www.cocoawithlove.com/2009/08/adding-shadow-effects-to-uitableview.html) — Cocoa with Love · article catalogue
  **Published:** `2009-08-21`
  **NeKI brief:** UITableView shadow effects require layering and clipping choices that preserve scrolling performance and cell reuse. The technique is useful for legacy UIKit styling where visual effects can accidentally trigger offscreen rendering.
- [Intercepting status bar touches on the iPhone | Cocoa with Love](https://www.cocoawithlove.com/2009/05/intercepting-status-bar-touches-on.html) — Cocoa with Love · article catalogue
  **Published:** `2009-05-19`
  **NeKI brief:** Intercepting status-bar touches requires working with UIKit's event-routing assumptions rather than adding an ordinary view. The technique is useful historical context for custom gesture behavior near system-controlled areas.
- [Easy custom UITableView drawing | Cocoa with Love](https://www.cocoawithlove.com/2009/04/easy-custom-uitableview-drawing.html) — Cocoa with Love · article catalogue
  **Published:** `2009-04-28`
  **NeKI brief:** Custom UITableView drawing can layer decoration without abandoning cell reuse, but must avoid expensive per-scroll rendering. The article helps balance visual customization against list performance in legacy UIKit.
- [Recreating UITableViewController to increase code reuse | Cocoa with Love](https://www.cocoawithlove.com/2009/03/recreating-uitableviewcontroller-to.html) — Cocoa with Love · article catalogue
  **Published:** `2009-03-22`
  **NeKI brief:** Recreating UITableViewController behavior in a custom controller exposes how table ownership, editing, and lifecycle callbacks are coordinated. Follow it when a standard controller subclass no longer fits a specialized UIKit container.
- [An Asteroids-style game in CoreAnimation, Part Two. | Cocoa with Love](https://www.cocoawithlove.com/2009/02/asteroids-style-game-in-coreanimation_22.html) — Cocoa with Love · article catalogue
  **Published:** `2009-02-22`
  **NeKI brief:** The Core Animation Asteroids follow-up explores frame updates and layer composition under an interactive workload. It is useful for understanding where rendering convenience stops and game-loop state management begins.
- [Multiple virtual pages in a UIScrollView with just 2 child views | Cocoa with Love](https://www.cocoawithlove.com/2009/01/multiple-virtual-pages-in-uiscrollview.html) — Cocoa with Love · article catalogue
  **Published:** `2009-01-23`
  **NeKI brief:** Multiple virtual UIScrollView pages manage content offsets and reusable page state to simulate a larger document. The pattern helps keep memory bounded while supporting paged navigation in legacy UIKit.
- [Multiple row selection and editing in a UITableView | Cocoa with Love](https://www.cocoawithlove.com/2009/01/multiple-row-selection-and-editing-in.html) — Cocoa with Love · article catalogue
  **Published:** `2009-01-10`
  **NeKI brief:** Multiple table-row selection and editing require consistent selection identity, edit state, and mutation ordering. The guide is useful for legacy UIKit tables where batch actions interact with user edits.
- [Heterogeneous cells in a UITableViewController | Cocoa with Love](https://www.cocoawithlove.com/2008/12/heterogeneous-cells-in.html) — Cocoa with Love · article catalogue
  **Published:** `2008-12-27`
  **NeKI brief:** Heterogeneous table cells require a data model that selects reuse identifiers and configuration paths predictably. The pattern helps avoid branching cell logic that breaks reuse or row-height calculation.
- [Sliding UITextFields around to avoid the keyboard | Cocoa with Love](https://www.cocoawithlove.com/2008/10/sliding-uitextfields-around-to-avoid.html) — Cocoa with Love · article catalogue
  **Published:** `2008-10-03`
  **NeKI brief:** Track the active text field through delegate callbacks and shift a containing view only far enough to keep it visible above the keyboard. A hidden measurement field converts keyboard overlap into a reliable layout adjustment rather than hard-coded offsets.
- [Better integration for NSViewController and NSView | Cocoa with Love](https://www.cocoawithlove.com/2008/07/better-integration-for-nsviewcontroller.html) — Cocoa with Love · article catalogue
  **Published:** `2008-07-21`
  **NeKI brief:** NSViewController loads a nib-backed view but lacks some NSWindowController-style lifecycle integration. Add explicit coordination between view loading, ownership, and embedding so outlet initialization and presentation decisions do not leak across arbitrary callers.
- [mikeash.com: Friday Q&A 2012-10-26: Fourier Transforms and FFTs](https://www.mikeash.com/pyblog/friday-qa-2012-10-26-fourier-transforms-and-ffts.html) — Mike Ash · article catalogue
  **NeKI brief:** Fourier transforms express a signal as frequency components, while FFT algorithms make that conversion practical for structured input sizes. The article connects mathematical representation to audio and image-processing workflows.
- [Quick tip on adding child view controllers programmatically in UIKit](https://tanaschita.com/uikit-adding-childview-controller) — Tanaschita · article catalogue
  **NeKI brief:** Provides a small UIViewController extension that performs containment calls, adds the child view, and constrains it to a supplied content view, reducing repetitive and error-prone programmatic UIKit composition.
- [How to combine SwiftUI and UIKit views in iOS](https://tanaschita.com/swiftui-uikit) — Tanaschita · article catalogue
  **NeKI brief:** Defines both bridge directions: UIViewRepresentable updates a UIKit view from SwiftUI state, UIViewControllerRepresentable embeds controllers, and UIHostingController puts SwiftUI into UIKit. The make/update lifecycle is the key boundary for keeping ownership and state synchronization explicit.
- [How to use SceneDelegate in SwiftUI](https://tanaschita.com/swiftui-scenedelegate) — Tanaschita · article catalogue
  **NeKI brief:** Bridges scene lifecycle behavior into SwiftUI through a scene delegate integration. Useful when an application still needs UIKit lifecycle hooks for notifications, deep links, or window coordination.
- [How to use SwiftUI Coordinators to communicate with UIKit](https://tanaschita.com/swiftui-coordinators) — Tanaschita · article catalogue
  **NeKI brief:** Uses DataScannerViewController to show how UIViewControllerRepresentable.Coordinator receives UIKit delegate callbacks and sends results back to SwiftUI, making the coordinator boundary concrete for delegate-driven integrations.
- [SF Symbols guide for SwiftUI and UIKit](https://tanaschita.com/ios-sf-symbols) — Tanaschita · article catalogue
  **NeKI brief:** Covers SF Symbols in SwiftUI and UIKit, including layers, rendering modes, scaling, and color customization. Use it to keep iconography consistent and adaptable across interfaces.
- [Implementing Password AutoFill for an iOS application](https://tanaschita.com/20220815-supporting-password-autofill-for-ios-appilcations) — Tanaschita · article catalogue
  **NeKI brief:** Password AutoFill relies on text-content types and associated domains to connect app fields with system credentials. Follow it to keep autofill configuration aligned across UIKit, SwiftUI and the website domain.
- [Firebase and the new SwiftUI 2 Application Life Cycle](https://peterfriese.dev/blog/2020/swiftui-new-app-lifecycle-firebase) — Peter Friese articles · article catalogue
  **NeKI brief:** Firebase initialization under SwiftUI's lifecycle belongs at a process-level entry point, before views request services. Keeping setup there avoids repeated configuration and makes authentication state available consistently across scene creation.
- [Xcode Through the Years](https://martiancraft.com/blog/2022/01/xcode-through-the-years) — MartianCraft · article catalogue
  **NeKI brief:** Reviews Xcode's evolution across its history and major workflow changes. Use it as historical context for understanding toolchain continuity and why older development practices differ from current Xcode.
- [UIKit Developing with Previews](https://martiancraft.com/blog/2021/09/uikit-previews) — MartianCraft · article catalogue
  **NeKI brief:** UIKit view controllers can be wrapped in SwiftUI representables so Xcode previews exercise real layout under size, Dynamic Type, and dark-mode variants. This creates a fast diagnostic loop without rewriting production UIKit screens.
- [Building a Spreadsheet Using a Compositional Layout](https://martiancraft.com/blog/2021/05/building-spreadsheet-using-compositional-layout) — MartianCraft · article catalogue
  **NeKI brief:** Uses UICollectionViewCompositionalLayout to assemble a spreadsheet-like grid with pinned row and column headers. The example shows how nested groups and supplementary items can express a complex UIKit layout without manual frame calculations.
- [Notes from the margins](https://martiancraft.com/blog/2019/02/notes-from-the-margins) — MartianCraft · article catalogue
  **NeKI brief:** Shares observations from the margins of software development and Apple-platform work. Use it as reflective engineering context rather than a prescriptive API reference.
- [Notification Handling on WatchKit](https://martiancraft.com/blog/2018/02/notification-handling-on-watchkit) — MartianCraft · article catalogue
  **NeKI brief:** WatchKit notifications are treated as a primary interaction surface, with actionable content and concise context rather than miniature app screens. The demo-oriented guidance helps validate payload handling across local and push notification paths.
- [Handling Storyboard Merge Conflicts](https://martiancraft.com/blog/2018/02/handling-storyboard-merge-conflicts) — MartianCraft · article catalogue
  **NeKI brief:** Explains Handling Storyboard Merge Conflicts, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [Working With UIViewRepresentable — Chris Eidhof](https://chris.eidhof.nl/post/view-representable) — Chris Eidhof · article catalogue
  **NeKI brief:** Examines practical UIViewRepresentable integration and ways to avoid update loops or runtime warnings when bridging UIKit into SwiftUI. Use it when designing a stable representable and coordinator boundary.
- [Task Identity — Chris Eidhof](https://chris.eidhof.nl/post/swiftui-task-identity) — Chris Eidhof · article catalogue
  **NeKI brief:** Connects SwiftUI view identity and dependency tracking to the lifetime and restart behavior of tasks. Use it when asynchronous work appears to run with stale inputs or at unexpected times.
- [Responder Chain Alternatives — Chris Eidhof](https://chris.eidhof.nl/post/responder-chain-alternative) — Chris Eidhof · article catalogue
  **NeKI brief:** Examines the responder chain as tree-based event propagation and considers simpler alternatives. Use it to compare event-routing designs and distinguish conceptual simplicity from practical ease.
- [More Interface Builder — Chris Eidhof](https://chris.eidhof.nl/post/more-interface-builder) — Chris Eidhof · article catalogue
  **NeKI brief:** Reflects on moving from code-built iOS interfaces toward more effective use of Interface Builder after learning its workflow and constraints. Use it as historical UIKit-tooling perspective; the specific tools and trade-offs predate modern SwiftUI development.
- [Lighter UIViewControllers — Chris Eidhof](https://chris.eidhof.nl/post/lighter-uiviewcontrollers) — Chris Eidhof · article catalogue
  **NeKI brief:** Collects techniques for shrinking UIViewController responsibilities by extracting data sources, domain work, service calls, and complex child interfaces. It is useful for UIKit architecture reviews, while individual patterns should be evaluated in the current codebase.
- [Intentions — Chris Eidhof](https://chris.eidhof.nl/post/intentions) — Chris Eidhof · article catalogue
  **NeKI brief:** Experiments with moving user-interaction behavior out of a conventional view controller into explicit intention-oriented components. Use it as an exploratory UIKit architecture pattern and examine the trade-offs before adopting it.
- [Functional View Controllers — Chris Eidhof](https://chris.eidhof.nl/post/functional-view-controllers) — Chris Eidhof · article catalogue
  **NeKI brief:** Presents an early work-in-progress experiment that wraps view controllers in a more functional interface. Use it as an architecture idea to study, not as a mature production recommendation.
- [Dynamic Swift — Chris Eidhof](https://chris.eidhof.nl/post/dynamic-swift) — Chris Eidhof · article catalogue
  **NeKI brief:** Examines concerns about Swift's early lack of dynamic-language features and considers ways the ecosystem might recover useful expressiveness. It is valuable as historical language-design discussion, not a description of current Swift capabilities.
- [Weeknotes № 36 — Chris Eidhof](https://chris.eidhof.nl/post/2023-36) — Chris Eidhof · article catalogue
  **NeKI brief:** A personal and technical weeknote combining late-summer family time with investigation of UIViewRepresentable. Useful as a lightweight pointer to the author's ongoing interoperability experiments.

## Newsletter and related leads

- [My Atomic Design System Journey in a Legacy UIKit App and How a Simple Blue Button Can Fool an AI Agent](https://emredegirmenci.substack.com/p/the-ai-passed-the-snapshot-test-then) — Those Who Swift · Issue 297 — Article · Topics: AI Development · Testing · UIKit
  **Published:** `2026-12-16T21:30:49.742Z`
  **NeKI brief:** Demonstrates a UIKit design-token mistake where a snapshot can pass while a price label and button use the same semantic color. Explains how checking the result after a token change exposes the coupling.
- [iOS 27.1: DeviceHinge](https://antongubarenko.substack.com/p/ios-271-devicehinge) — Those Who Swift · Issue 296 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2026-12-09T21:30:45.736Z`
  **NeKI brief:** Uses SwiftUI’s DeviceHinge environment data to respond to the physical hinge angle. Contrasts hinge-aware interaction, such as a game control, with keeping layout clear of the fold.
- [Still Using UIScreen.main for Layout? Migrating to and Validating Resizable iOS Windows](https://l.fatbobman.com/w0165-04) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: UIKit
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Explains how a UIKit migration from UIScreen.main can use the current container and traits for geometry and display scale. Covers staged validation in resizable windows and across scene changes.
- [Gingham Bench: Exploring the Performance Limits of Table Components on Apple Platforms](https://l.fatbobman.com/w0165-05) — Fatbobman’s Swift Weekly · Issue 165 — Article · Topics: Apple Platform Ecosystem · Performance · Swift
  **Published:** `2026-12-07T12:02:36.683Z`
  **NeKI brief:** Publishes comparative benchmarks for live-updating native and custom table views across Apple platforms. Describes measurement setup and the limits of comparing table implementations under different tuning and configuration.
- [list of what broke on iPhone Duo](https://skarol.dev/posts/getting-your-app-ready-for-iphone-duo?ref=ioscodereview.com) — iOS Code Review · Issue 94 — Article · Topics: Apple Platform Ecosystem · SwiftUI · UIKit
  **Published:** `2026-11-23T18:47:34.000Z`
  **NeKI brief:** Uses Lake’s UIKit and SwiftUI migration to expose fixed-phone assumptions: side safe areas, vertical controls, idiom checks and stale geometry. Supplies a three-pose audit and explains what simulator and XCUITest workflows can actually exercise.
- [How an Animation Gets to the Screen](https://l.fatbobman.com/w0163-02) — Fatbobman’s Swift Weekly · Issue 163 — Article · Topics: Swift · SwiftUI · Testing
  **Published:** `2026-11-23T12:03:58.692Z`
  **NeKI brief:** Traces animation work from app code through the Apple rendering stack. Compares UIKit, AppKit, and SwiftUI, relating the framework contracts to recordings and measurements from three platforms.
- [iOS 27.1: ReservedRegion](https://antongubarenko.substack.com/p/ios-271-reservedregion) — SwiftUI Weekly · SwiftUI Weekly - Issue #244 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2026-11-23T08:57:42.886Z`
  **NeKI brief:** Uses reserved-region geometry to keep custom SwiftUI and UIKit content away from the fold and camera cutouts. Demonstrates when the reserved-region API provides information beyond safe-area insets.
- [iOS 27.1: ReservedRegion](https://antongubarenko.substack.com/p/ios-271-reservedregion?r=21t43r) — Create with Swift · Issue 128 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2026-11-20T17:00:00.000Z`
  **NeKI brief:** Uses reserved-region geometry to keep custom SwiftUI and UIKit content away from the fold and camera cutouts. Demonstrates when the reserved-region API provides information beyond safe-area insets.
- [How SwiftUI Animates, and Where It Is Not Like UIKit](https://aleahim.com/blog/how-swiftui-animates?ref=createwithswift.com) — Create with Swift · Issue 127 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-11-13T19:00:00.000Z`
  **NeKI brief:** Compares SwiftUI, UIKit and AppKit animations using thread traces, simulator runs and physical devices. Documents platform differences when the main thread is blocked and identifies conclusions that come from measurements rather than a documented implementation contract.
- [How SwiftUI Animates, and Where It Is Not Like UIKit](https://aleahim.com/blog/how-swiftui-animates) — iOS Dev Weekly · Issue 776 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `13th November 2026`
  **NeKI brief:** Compares SwiftUI, UIKit and AppKit animations using thread traces, simulator runs and physical devices. Documents platform differences when the main thread is blocked and identifies conclusions that come from measurements rather than a documented implementation contract.
- [Active ReviewSE-0564Split continuations](https://github.com/apple/swift-evolution/blob/main/proposals/0564-split-continuations.md) — SwiftLee Weekly · Issue 349 — Source repository · Topics: Developer Tools · Personal Essays · Swift
  **Published:** `2026-11-10T15:04:19.000Z`
  **NeKI brief:** Separates waiting from resuming in a Swift continuation so cancellation and priority handlers can be scoped to the suspension. Also describes running a resumed task inline when it can stay on the same executor.
- [How SwiftUI Animates, and Where It Is Not Like UIKit](https://l.fatbobman.com/w0161-05) — Fatbobman’s Swift Weekly · Issue 161 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-11-09T12:04:05.430Z`
  **NeKI brief:** Compares SwiftUI, UIKit and AppKit animations using thread traces, simulator runs and physical devices. Documents platform differences when the main thread is blocked and identifies conclusions that come from measurements rather than a documented implementation contract.
- [Assistive Access — iOS Easy Mode, Revisited](https://www.basbroek.nl/assistive-access-revisited?ref=createwithswift.com) — Create with Swift · Issue 126 — Article · Topics: Accessibility · SwiftUI · UIKit
  **Published:** `2026-11-06T17:00:00.000Z`
  **NeKI brief:** Shows how UISupportsAssistiveAccess and a dedicated AssistiveAccess scene enable simplified app flows, including UIKit scene routing and previews. Highlights navigation icons and the limitation that third-party setup settings must remain inside the ordinary app.
- [UIKit from SwiftUI on the iPhone Duo](https://furbo.org/2026/11/03/uikit-from-swiftui-on-the-iphone-duo) — Those Who Swift · Issue 291 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-11-04T21:56:06.117Z`
  **NeKI brief:** Diagnoses displaced UIKit bar and scroll indicators in a table presented from SwiftUI on iPhone Duo. Follows the inherited SwiftUI safe area across the representable boundary and lets the UIKit controller handle the insets.
- [Pocket Casts on iPhone Duo](https://kean.blog/post/pocket-casts-iphone-duo) — iOS Dev Weekly · Issue 774 — Article · Topics: AI Development · Product Design · SwiftUI · Testing · UIKit
  **Published:** `30th October 2026`
  **NeKI brief:** Explains Pocket Casts’ adaptation to horizontal safe areas and wider player layouts. Describes agent-driven screenshot sweeps, independent finding review, and acceptance-scenario regression runs, including simulator coverage gaps and nondeterministic testing costs.
- [Nuke](https://github.com/kean/Nuke) — iOS Dev Weekly · Issue 774 — Source repository · Topics: Apple Platform Ecosystem · Developer Tools · Graphics, Media & Games
  **Published:** `30th October 2026`
  **NeKI brief:** Nuke provides image loading, caching, processing, and prefetching for Apple platforms, with UIKit and SwiftUI integrations. Use it when remote-image behavior needs explicit cache policy, progressive rendering, or processing pipelines beyond a minimal loader.
- [Pocket Casts on iPhone Duo](https://go.peterfriese.dev/swiftui-pocket-casts-on-iphone-duo?s=web&t=ext) — Not only Swift · Issue 108 — Article · Topics: AI Development · Product Design · SwiftUI · Testing · UIKit
  **Published:** `2026-10-28`
  **NeKI brief:** Explains Pocket Casts’ adaptation to horizontal safe areas and wider player layouts. Describes agent-driven screenshot sweeps, independent finding review, and acceptance-scenario regression runs, including simulator coverage gaps and nondeterministic testing costs.
- [Get your app working on iPhone Duo](https://appforce1.net/blog/get-your-app-working-on-iphone-duo) — SwiftUI Weekly · SwiftUI Weekly - Issue #243 — Article · Topics: Apple Platform Ecosystem · Product Design · SwiftUI · UIKit
  **Published:** `2026-10-27T20:11:14.716Z`
  **NeKI brief:** Proposes a bounded first Duo release: test device poses, remove screen-size assumptions, and validate vertical bars before inventing hinge features. Maps existing product needs to split layouts, arrangements, reserved regions, scene accessories, and camera APIs.
- [Every iOS Haptic Pattern, With Code](https://l.fatbobman.com/w0159-03) — Fatbobman’s Swift Weekly · Issue 159 — Article · Topics: Graphics, Media & Games · SwiftUI · UIKit
  **Published:** `2026-10-26T12:04:07.007Z`
  **NeKI brief:** Compares UIKit generators, SwiftUI sensory feedback, and custom Core Haptics timelines with runnable examples. Covers engine lifecycle, parameter curves, AHAP files, device-specific silence, and testing feedback on hardware rather than relying on the Simulator.
- [Apple Accessibility Skills](https://github.com/rgmez/apple-accessibility-skills) — Those Who Swift · Devs for Devs: The Tradeoffs Behind Modernizing an Existing iOS App — Source repository · Topics: Accessibility · Developer Tools · Swift
  **Published:** `2026-10-25T21:02:33.678Z`
  **NeKI brief:** Provides framework-specific accessibility audit skills for SwiftUI, UIKit, and AppKit. Defines severity-based findings and manual verification checklists across semantics, reading order, input methods, Dynamic Type, and visual accommodations, with localized fixes as the goal.
- [Getting your app ready for iPhone Duo: what actually broke](https://skarol.dev/posts/getting-your-app-ready-for-iphone-duo) — iOS Dev Weekly · Issue 773 — Article · Topics: Apple Platform Ecosystem · SwiftUI · UIKit
  **Published:** `23rd October 2026`
  **NeKI brief:** Uses Lake’s UIKit and SwiftUI migration to expose fixed-phone assumptions: side safe areas, vertical controls, idiom checks and stale geometry. Supplies a three-pose audit and explains what simulator and XCUITest workflows can actually exercise.
- [How We Got Duo Support in NetNewsWire](https://netnewswire.blog/2026/10/16/how-we-got-duo-support.html?ref=ioscodereview.com) — iOS Code Review · Issue 92 — Article · Topics: Hardware & Devices · UIKit
  **Published:** `2026-10-20T17:12:00.000Z`
  **NeKI brief:** Attributes NetNewsWire's iPhone Duo support to rebuilding with Xcode 27.1 while already using standard UIKit containers and size classes. Useful evidence for the maintenance benefits of native adaptive controls, with untested edge cases acknowledged.
- [Exploring _UILiquidLensView](https://livsycode.com/swiftui/exploring-_uiliquidlensview) — iOS Dev Weekly · Issue 772 — Article · Topics: Liquid Glass · UIKit
  **Published:** `16th October 2026`
  **NeKI brief:** Reconstructs the private UIKit lens through Objective-C runtime lookup, lifted-state selectors, and separate content views. A circular-menu experiment clarifies its interaction model while explicitly limiting the technique to research and prototypes.
- [iPhone Duo: Size Classes Won't Tell You About the Fold (iOS 27.1)](https://sarunw.com/posts/size-classes-on-iphone-duo?ref=ioscodereview.com) — iOS Code Review · Issue 91 — Article · Topics: Hardware & Devices · SwiftUI · UIKit
  **Published:** `2026-10-15T16:51:00.000Z`
  **NeKI brief:** Records iPhone Duo simulator size classes across poses and orientations, then distinguishes window traits from ArrangementView pane traits. Useful for diagnosing why size-class adaptation cannot detect hinge angle or reliably describe a nested pane's whole display.
- [Configuring UIKit Navigation Bars from SwiftUI](https://livsycode.com/swiftui/configuring-uikit-navigation-bars-from-swiftui) — Those Who Swift · Issue 288 — Article · Topics: Navigation & Deep Linking · SwiftUI · UIKit
  **Published:** `2026-10-14T20:03:48.235Z`
  **NeKI brief:** Introduces NavBarBridge to synchronize SwiftUI screen state with its hosting controller’s UINavigationItem. Keeps UIKit navigation and native bar behavior while exposing button state, menus, subtitles, and action context from the view.
- [iPhone Duo for iOS Developers: What Actually Changes in Your Swift Code](https://go.peterfriese.dev/swift-iphone-duo-what-changes-in-swift-code?s=web&t=ext) — Not only Swift · Issue 105 — Article · Topics: Hardware & Devices · SwiftUI · UIKit
  **Published:** `2026-10-02`
  **NeKI brief:** Surveys iPhone Duo changes to scenes, window sizing, asymmetric safe areas, and hinge-aware layouts with Swift examples. Use it as a checklist, then verify API behavior against the current SDK and device.
- [Building Fold-Aware Layouts with ArrangementView in SwiftUI](https://bleepingswift.com/blog/arrangementview-swiftui-iphone-duo) — Those Who Swift · Issue 286 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-09-30T20:30:56.651Z`
  **NeKI brief:** Demonstrates ArrangementView split and overlay styles, sizing, and fold-aware rearrangement, alongside the UIKit counterpart. Useful for deciding whether a two-part screen fits the container's primary-secondary model.
- [Effective Geometry: Layout Without UIScreen.main](https://livsycode.com/uikit/effective-geometry-layout-without-uiscreen-main) — Those Who Swift · Issue 283 — Article · Topics: UIKit
  **Published:** `2026-09-09T20:05:48.711Z`
  **NeKI brief:** Explains why UIScreen.main is wrong for resizable and multi-display UIKit windows, and uses UIWindowScene effective geometry plus change callbacks instead. Useful for migrating layout assumptions to scene-relative space.
- [NSTextTable in Swift](https://livsycode.com/uikit/nstexttable-in-swift) — Those Who Swift · Issue 281 — Article · Topics: Swift · UIKit
  **Published:** `2026-08-26T20:38:31.643Z`
  **NeKI brief:** Introduces NSTextTable and NSTextTableBlock in UIKit for creating tables inside NSAttributedString, now available to iOS developers in the iOS 27 SDK. It distinguishes rich-text tables from UITableView and shows when the text model is the appropriate layout layer.
- [Liquid Glass is not optional anymore](https://fatbobman.com/en/posts/liquid-glass-a-field-guide-to-uikit-compatibility-pitfalls?ref=ioscodereview.com) — iOS Code Review · Issue 83 — Article · Topics: Liquid Glass · UIKit · Xcode
  **Published:** `2026-08-06T06:44:37.000Z`
  **NeKI brief:** Catalogues real UIKit compatibility failures around Liquid Glass in iOS 26 and 27, including bar buttons, tab bars, web views, and steppers. Use the cases to distinguish workable adaptations from framework bugs that still lack reliable fixes.
- [iOS 27's UIBarMinimization](https://antongubarenko.substack.com/p/ios-27-uibarminimization) — iOS Code Review · Issue 83 — Article · Topics: SwiftUI · UIKit
  **Published:** `2026-08-06T06:44:37.000Z`
  **NeKI brief:** Separates UIKit navigation-bar minimisation into trigger, restoration, and safe-area decisions, then compares the corresponding SwiftUI toolbar behaviour. The examples are useful for replacing custom scroll-offset handling while the iOS 27 API remains beta.
- [Liquid Glass: A Field Guide to UIKit Compatibility Pitfalls](https://fatbobman.com/en/posts/liquid-glass-a-field-guide-to-uikit-compatibility-pitfalls?ref=createwithswift.com) — Create with Swift · Issue 118 — Article · Topics: Liquid Glass · Swift · UIKit
  **Published:** `2026-08-01T15:00:04.000Z`
  **NeKI brief:** Catalogues real UIKit compatibility failures around Liquid Glass in iOS 26 and 27, including bar buttons, tab bars, web views, and steppers. Use the cases to distinguish workable adaptations from framework bugs that still lack reliable fixes.
- [iOS27: CADisplayLink for UIWindowScene](https://antongubarenko.substack.com/p/ios27-cadisplaylink-for-uiwindowscene) — Those Who Swift · Issue 274 — Article · Topics: UIKit
  **Published:** `2026-07-08`
  **NeKI brief:** This article explains why CADisplayLink is frame-synchronized while Timer is schedule-based, then applies that distinction to visual periodic work in a UIWindowScene. It helps decide when display-refresh timing is appropriate for iOS 27 UI updates.
- [Dynamic Color Init](https://antongubarenko.substack.com/p/dynamic-color-init) — iOS Dev Weekly · Issue 757 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `3rd July 2026`
  **NeKI brief:** Shows how a shared dynamic-color initializer can keep UIKit and SwiftUI design-system colors aligned across light and dark appearances. Follow it when bridging color tokens between frameworks without duplicating trait-resolution logic.
- [_UIPortalView: From Live Mirroring to Liquid Glass-Style Effects](https://livsycode.com/uikit/exploring-_uiportalview-live-view-replication-without-copying-or-snapshots?ref=createwithswift.com) — Create with Swift · Issue 113 — Article · Topics: Graphics, Media & Games · Liquid Glass · UIKit
  **Published:** `2026-06-27T18:12:28.000Z`
  **NeKI brief:** Artem dives deep on how the private UIKit _UIPortalView mirrors live view content without duplicating view hierarchies or taking snapshots, using it as a window into how UIKit, Core Animation, and Liquid Glass-style effects compose live UI at the rendering…
- [_UIPortalView: From Live Mirroring to Liquid Glass-Style Effects](https://livsycode.com/uikit/exploring-_uiportalview-live-view-replication-without-copying-or-snapshots) — iOS Dev Weekly · Issue 756 — Article · Topics: Liquid Glass · UIKit
  **Published:** `26th June 2026`
  **NeKI brief:** Artem dives deep on how the private UIKit _UIPortalView mirrors live view content without duplicating view hierarchies or taking snapshots, using it as a window into how UIKit, Core Animation, and Liquid Glass-style effects compose live UI at the rendering…
- [SwiftUI: Observable macro under the hood](https://www.nsvasilev.com/posts/swiftui-observable-macro) — SwiftUI Weekly · SwiftUI Weekly - Issue #236 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2026-06-22T10:29:00.171Z`
  **NeKI brief:** Peels back SwiftUI’s Observable macro expansion, showing the generated observation machinery behind an @Observable model. Useful when diagnosing tracking behavior, deciding which properties need observation, or explaining macro-generated code to a team.
- [Build a Swift Terminal Developer Toolkit with TUIkit](https://www.youtube.com/watch?v=hqDurFnEJs8) — Those Who Swift · Issue 271 — Video · Topics: Developer Tools · Swift · UIKit
  **Published:** `2026-06-18`
  **NeKI brief:** Builds a Swift TUIkit terminal application with Pomodoro, Git-status, and release-tracking panels. The walkthrough covers NavigationSplitView-style composition, PulseTimer, shell commands, AppStorage persistence, and TUI-specific state-update constraints.
- [iOS 27: Notable UIKit Additions](https://www.swiftjectivec.com/ios-27-notable-uikit-additions) — Fatbobman’s Swift Weekly · Issue 140 — Article · Topics: Swift · UIKit
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** Jordan walks you through the notable UIKit additions in iOS 27, focusing on practical updates to navigation bars, bar buttons, scenes, windows, tab bars, sidebars, menus, and document launch screens.
- [EnableMacosAI](https://github.com/SkyBlue997/enableMacosAI) — Fatbobman’s Swift Weekly · Issue 140 — Source repository · Topics: AI Development · Developer Tools · macOS & AppKit
  **Published:** `2026-06-15T12:03:17.597Z`
  **NeKI brief:** EnableMacosAI documents a workaround for making Apple Intelligence features available in unsupported macOS environments. Treat it as experimental configuration research, not a supported deployment approach or substitute for official eligibility requirements.
- [killed SwiftUI](https://blog.jacobstechtavern.com/p/my-secret-plot-to-kill-swiftui) — iOS Dev Weekly · Issue 753 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `5th June 2026`
  **NeKI brief:** Examines SwiftUI’s perceived limitations and practical alternatives through a deliberately provocative argument. Useful for surfacing trade-offs and failure cases, not for adopting a blanket framework verdict.
- [SwiftUI: Refreshable Task Cancellation](https://antongubarenko.substack.com/p/swiftui-refreshable-task-cancellation) — SwiftUI Weekly · SwiftUI Weekly - Issue #232 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-04-27T08:30:04.557Z`
  **NeKI brief:** Explains how refreshable starts asynchronous work and how cancellation propagates when the user ends or repeats a refresh. Useful for making pull-to-refresh tasks idempotent, responsive, and safe against stale results.
- [Yotei](https://github.com/claustrofob/Yotei) — iOS Dev Tools · iOS Dev Tools: Yotei, Pica, Revyl — Source repository · Topics: Architecture · Developer Tools · Swift
  **Published:** `2026-04-23T16:32:50.159Z`
  **NeKI brief:** Yotei is a GitHub project for Apple-platform development. Follow its README and source for the concrete problem, API surface, and integration examples, while verifying current build and platform assumptions.
- [No, SwiftUI is not “Accessible by default”](https://mobilea11y.com/blog/swiftui-not-accessible) — SwiftLee Weekly · Issue 318 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-04-07T14:09:08.000Z`
  **NeKI brief:** Rob challenges the idea that SwiftUI automatically produces accessible apps, showing that developers still need to actively define accessibility to avoid common pitfalls.
- [OpenAI: Build For iOS And macOS](https://developers.openai.com/codex/use-cases/native-ios-macos-apps) — Those Who Swift · Issue 260 — Article · Topics: AI Development · Apple Platform Ecosystem · Testing
  **Published:** `2026-04-01`
  **NeKI brief:** Examines OpenAI: Build For iOS And macOS, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [iOS App Launch Process: From Tap To First Frame](https://livsycode.com/uikit/ios-app-launch-process-from-tap-to-first-frame) — Those Who Swift · Issue 259 — Article · Topics: Performance · UIKit
  **Published:** `2026-03-26`
  **NeKI brief:** Traces iOS app launch from tap to first frame. Useful for locating startup work across process, scene, and rendering phases instead of treating launch time as one opaque metric.
- [Building a design system at Genius Scan | Swift by SundellAn example of how to approach the task of building a design system for an app, by focusing on creating an initial set of reusable components that can be tweaked using the SwiftUI environment.Swift by Sundell](https://www.swiftbysundell.com/articles/building-a-design-system-at-genius-scan?ref=ioscodereview.com) — iOS Code Review · Issue 75 — Article · Topics: Swift · SwiftUI
  **Published:** `2026-03-17T06:28:33.000Z`
  **NeKI brief:** Describes building a shared design system with reusable components, tokens, and constraints at Genius Scan. Useful for connecting SwiftUI component reuse to product consistency and team-scale maintenance.
- [All In on Interface Builder: 10 Years Later](https://www.scottberrevoets.com/2026/03/02/all-in-on-interface-builder-10-years-later) — Those Who Swift · Issue 256 — Article · Topics: Code Quality · Swift · UIKit
  **Published:** `2026-03-06`
  **NeKI brief:** Reviews All In on Interface Builder: 10 Years Later. Useful for evaluating the described Apple-platform or software-engineering topic, with current behavior and project-specific constraints verified against primary documentation.
- [Juice It Up With UIKit Dynamics](https://whackylabs.com/swift/ios/uikit/dynamics/2026/03/02/juice-it-up-with-uikit-dynamics) — Those Who Swift · Issue 256 — Tutorial · Topics: Swift · UIKit
  **Published:** `2026-03-06`
  **NeKI brief:** Explores UIKit Dynamics for iOS interfaces. Useful for evaluating physics-based interaction and understanding how dynamic behaviors affect layout, gesture handling, and user feedback.
- [Sharing SwiftData Content Between Users](https://www.youtube.com/watch?v=t9FRldfZ8vc) — Those Who Swift · Issue 254 — Video · Topics: Swift · SwiftData · SwiftUI
  **Published:** `2026-02-18`
  **NeKI brief:** Exports selected SwiftData relationships as a custom file through UIActivityViewController, then imports them with onOpenURL and security-scoped access. The merge logic reconnects related models while preventing duplicates.
- [Community Showcase forum post](https://forums.swift.org/t/validator-a-modular-type-safe-validation-framework-for-swiftui-and-uikit/84074/1) — iOS Dev Weekly · Issue 739 — Article · Topics: Developer Community & Business · Swift · SwiftUI
  **Published:** `16th January 2026`
  **NeKI brief:** Presents community showcase forum post for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [fantastic documentation](https://space-code.github.io/validator) — iOS Dev Weekly · Issue 739 — Article · Topics: Developer Community & Business · Developer Tools · Swift
  **Published:** `16th January 2026`
  **NeKI brief:** Presents fantastic documentation for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [provided separately](https://github.com/migueldeicaza/TermKit) — iOS Dev Tools · iOS Dev Tools: SwiftTerm, Conduit, FRTMTools — Source repository · Topics: Developer Tools · Swift · UIKit
  **Published:** `2026-01-08T21:14:36.266Z`
  **NeKI brief:** TermKit supplies terminal UI or command-line components for Swift. Follow its source for concrete terminal layout and interaction abstractions, while verifying its maintenance and supported Apple platforms.
- [Override Color Scheme](https://antongubarenko.substack.com/p/swift-bits-override-color-scheme) — Those Who Swift · Issue 247 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2026-01-01`
  **NeKI brief:** Examines Override Color Scheme, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [ColorsKit](https://github.com/ckdash-git/ColorsKit) — iOS Dev Tools · iOS Dev Tools: Swift-Parsing, ColorsKit, SwiftUI Indie Stack — Source repository · Topics: Accessibility · Developer Tools · Swift
  **Published:** `2025-12-25T17:35:11.361Z`
  **NeKI brief:** Provides SwiftUI and UIKit color utilities for hex parsing, palette generation, contrast checks, and color-vision-deficiency simulation. Follow it when validating a token system or prototyping accessibility-aware colors before integrating production design assets.
- [Understanding the Responder Chain in iOS](https://dimasw.com/blog/2025/12/21/responder-chain) — Those Who Swift · Issue 246 — Article · Topics: Personal Essays · UIKit
  **Published:** `2025-12-24`
  **NeKI brief:** Explains the iOS responder chain and how events travel through UIKit objects. Useful for debugging action routing and choosing the right ownership point for input handling.
- [SwiftUI Popover](https://github.com/qusc/SwiftUI-Popover) — iOS Dev Tools · iOS Dev Tools: RequestSpec, SwiftUI Popover, Sourcekit-bazel-bsp — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2025-11-27T20:00:44.130Z`
  **NeKI brief:** SwiftUI Popover provides popover presentation components for SwiftUI. Follow its source for concrete anchoring, dismissal, and platform-specific behavior, then compare its API with current native presentation tools.
- [demo projects](https://github.com/zhangqifan/Insights) — Fatbobman’s Swift Weekly · Issue 111 — Source repository · Topics: App Distribution & Store Operations · Architecture · Liquid Glass
  **Published:** `2025-11-17T12:02:46.781Z`
  **NeKI brief:** Insights contains demo projects for applying Liquid Glass design to a production health app. Use it to inspect concrete adaptations of translucent materials, hierarchy, and interaction rather than treating WWDC design guidance as abstract theory.
- [iOS 17+ SwiftUI TextField 内存泄漏分析](https://l.fatbobman.com/w0103-01) — Fatbobman’s Swift Weekly · Issue 103 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-09-22T12:03:29.428Z`
  **NeKI brief:** Investigates an iOS 17+ SwiftUI TextField memory leak involving AFUITargetDetectionController and documents practical workarounds. Follow it when profiling text-entry screens and separating framework behavior from application retention bugs.
- [SwiftUI is Stifling your App’s Maintainability and Testability](https://l.fatbobman.com/w0101-02) — Fatbobman’s Swift Weekly · Issue 101 — Article · Topics: Code Quality · Swift · SwiftUI
  **Published:** `2025-09-08T12:03:42.721Z`
  **NeKI brief:** Argues for separating SwiftUI view responsibilities from oversized view models and connects that choice to maintainability and testability. Follow it when revisiting feature boundaries, dependency flow, and preview-friendly state ownership.
- [Swift progres: UIKit iOS 26, FoundationModels API and SPM traits](https://www.youtube.com/watch?v=Ew101hvrWJk) — Those Who Swift · Issue 230 — Video · Topics: AI Development · Foundation & Data Formats · UIKit
  **Published:** `2025-09-03`
  **NeKI brief:** Surveys Swift ecosystem changes around SwiftPM package traits, Foundation Models, UIKit in iOS 26, and proposed stat types for Swift System. Use the linked proposals and documentation to verify each evolving feature.
- [What's New in UIKit](https://sebvidal.com/blog/whats-new-in-uikit-26) — SwiftLee Weekly · Issue 285 — Article · Topics: UIKit
  **Published:** `2025-08-19T14:12:01.000Z`
  **NeKI brief:** In this 64-minute read, Seb shares an in-depth, comprehensive, and detailed analysis of all the new UIKit APIs introduced in iOS 26.
- [The Last UIKit Developer](https://dimillian.medium.com/the-last-uikit-developer-079f59e835d4) — Those Who Swift · Issue 224 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-07-24`
  **NeKI brief:** Examines The Last UIKit Developer, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Automatic Observation Tracking in UIKit and AppKit](https://steipete.me/posts/2025/automatic-observation-tracking-uikit-appkit) — iOS Dev Weekly · Issue 716 — Article · Topics: macOS & AppKit · Swift · UIKit
  **Published:** `27th June 2025`
  **NeKI brief:** Explores automatic Observation tracking in UIKit and AppKit. Use it when imperative views should react to observable model reads without manually registering broad notifications.
- [iOS 26: Notable UIKit Additions](https://www.swiftjectivec.com/ios-26-notable-uikit-additions) — SwiftLee Weekly · Issue 276 — Article · Topics: Swift · UIKit
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Surveys notable UIKit additions in iOS 26 and their practical use cases. Useful as a versioned API index when maintaining UIKit screens alongside SwiftUI migration work.
- [ImplementedSE-0456Add `Span`-providing Properties to Standard Library Types](https://github.com/apple/swift-evolution/blob/main/proposals/0456-stdlib-span-properties.md) — SwiftLee Weekly · Issue 276 — Source repository · Topics: Developer Tools · Swift · UIKit
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0456Add `Span`-providing Properties to Standard Library Types. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [ImplementedSE-0465Standard Library Primitives for Nonescapable Types](https://github.com/apple/swift-evolution/blob/main/proposals/0465-nonescapable-stdlib-primitives.md) — SwiftLee Weekly · Issue 276 — Source repository · Topics: Developer Tools · Swift · UIKit
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0465Standard Library Primitives for Nonescapable Types. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [ImplementedSE-0467MutableSpan and MutableRawSpan: delegate mutations of contiguous memory](https://github.com/apple/swift-evolution/blob/main/proposals/0467-MutableSpan.md) — SwiftLee Weekly · Issue 276 — Source repository · Topics: Developer Tools · Swift · UIKit
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Records ImplementedSE-0467MutableSpan and MutableRawSpan: delegate mutations of contiguous memory, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [ImplementedSE-0468`Hashable` conformance for `Async(Throwing)Stream.Continuation`](https://github.com/apple/swift-evolution/blob/main/proposals/0468-async-stream-continuation-hashable-conformance.md) — SwiftLee Weekly · Issue 276 — Source repository · Topics: Concurrency · Developer Tools · Swift
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Provides the linked Swift or Apple-platform source repository for ImplementedSE-0468`Hashable` conformance for `Async(Throwing)Stream.Continuation`. Use it to inspect proposal details, implementation code, or release changes directly, while checking compatibility and maintenance status before adopting it.
- [AcceptedSE-0485OutputSpan: delegate initialization of contiguous memory](https://github.com/apple/swift-evolution/blob/main/proposals/0485-outputspan.md) — SwiftLee Weekly · Issue 276 — Source repository · Topics: Developer Tools · Swift · UIKit
  **Published:** `2025-06-17T14:10:56.000Z`
  **NeKI brief:** Records ImplementedSE-0485OutputSpan: delegate initialization of contiguous memory, clarifying the proposed Swift language or standard-library mechanism and the compatibility implications developers should consider.
- [Dragula](https://github.com/mufasayc/Dragula) — Fatbobman’s Swift Weekly · Issue 89 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2025-06-16T12:01:00.435Z`
  **NeKI brief:** Dragula brings customizable drag-and-drop interactions to SwiftUI using UIKit for precise gesture behavior. Use it when standard SwiftUI reordering is insufficient and the interface needs configurable movement, drop targets, or visual feedback.
- [Sharing Content in SwiftUI with ShareLink](https://serialcoder.dev/text-tutorials/swiftui/sharing-content-in-swiftui-with-sharelink) — Those Who Swift · Issue 218 — Tutorial · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-06-11`
  **NeKI brief:** Examines Sharing Content in SwiftUI with ShareLink, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [Demystifying Picture in Picture on iOSA deep dive into using PiP mode.Artem Novichkov](https://www.artemnovichkov.com/blog/demystifying-picture-in-picture-on-ios?ref=createwithswift.com) — Create with Swift · Issue 60 — Article · Topics: Foundation & Data Formats · Graphics, Media & Games · Swift
  **Published:** `2025-05-09T15:30:59.000Z`
  **NeKI brief:** Artem provides a practical guide for implementing Picture in Picture (PiP) functionality in iOS apps from setting up a camera feed using UIKit and AVFoundation, configuring the capture session, and enabling PiP mode.
- [Loving SwiftUI, missing UIKit.](https://collin.blog/2025/04/24/loving-swiftui-missing-uikit) — SwiftUI Weekly · SwiftUI Weekly - Issue #214 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-04-28T13:32:59.660Z`
  **NeKI brief:** Reflects on SwiftUI strengths and UIKit capabilities that developers may still miss. Useful as balanced migration context when deciding where a hybrid implementation remains the lower-risk product choice.
- [The Simple Life(cycle) of a SwiftUI View in 2025](https://captainswiftui.substack.com/p/the-simple-lifecycle-of-a-swiftui) — Those Who Swift · Issue 207 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-03-28`
  **NeKI brief:** Danny dives deep into the revisited SwiftUI View Lifecycle, explaining how views behave, update, and clean up in modern SwiftUI.
- [SwiftUI Performance - How to use UIKit](https://swiftwithmajid.com/2025/03/04/swiftui-performance-how-to-use-uikit?ref=createwithswift.com) — Create with Swift · Issue 52 — Article · Topics: Performance · Swift · SwiftUI
  **Published:** `2025-03-14T17:00:20.000Z`
  **NeKI brief:** Explains selectively replacing expensive SwiftUI portions with UIKit when profiling identifies a real rendering bottleneck. Useful as a measured interoperability fallback rather than a default architectural preference.
- [Stream’s Swift SDK](https://getstream.io/chat/sdk/ios) — iOS Dev Tools · iOS Dev Tools: Swift GraphQL Codegen, HandySwiftUI, Surge — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2025-03-13T19:20:57.517Z`
  **NeKI brief:** Documents Stream’s iOS chat SDK for adding messaging experiences. Use it to assess ready-made conversation UI, client integration, and customization boundaries before building chat infrastructure yourself.
- [pre-built UI components](https://getstream.io/chat/ui-kit) — iOS Dev Tools · iOS Dev Tools: Swift GraphQL Codegen, HandySwiftUI, Surge — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `2025-03-13T19:20:57.517Z`
  **NeKI brief:** Stream's Chat UI Kit supplies prebuilt messaging interface components for iOS. Assess its customization, accessibility, state ownership, and service coupling before choosing it over an in-house chat surface.
- [Enable Multi-Finger Tap Gestures in SwiftUI](https://fatbobman.medium.com/enable-multi-finger-tap-gestures-in-swiftui-2dbfdc5c759c) — Those Who Swift · Issue 202 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-02-19`
  **NeKI brief:** Examines Enable Multi-Finger Tap Gestures in SwiftUI, emphasizing practical implementation choices and trade-offs. Use it as a focused starting point for this topic, then verify API availability, platform constraints, and production implications in current project documentation.
- [The easiest way to use SwiftUI in a UIKit app](https://www.swiftwithvincent.com/blog/the-easiest-way-to-use-swiftui-in-a-uikit-app) — SwiftUI Weekly · SwiftUI Weekly - Issue #208 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2025-02-18T13:13:57.808Z`
  **NeKI brief:** Shows a minimal path for embedding SwiftUI inside an existing UIKit application. Useful for incremental adoption, choosing hosting boundaries, and sharing navigation or dependency state across frameworks.
- [Provisional Authorization of User Notificatons](https://useyourloaf.com/blog/provisional-authorization-of-user-notificatons?ref=createwithswift.com) — Create with Swift · Issue 4 — Article · Topics: Product Design · Swift
  **Published:** `2025-02-14T16:00:59.000Z`
  **NeKI brief:** Explains provisional notification authorization, which delivers quietly before a full permission prompt. Use it when an app can demonstrate notification value without interrupting first-run onboarding.
- [ELEGNT](https://machinelearning.apple.com/research/elegnt-expressive-functional-movement) — iOS Dev Weekly · Issue 698 — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **Published:** `7th February 2025`
  **NeKI brief:** Staff iOS Engineer @ Outsmart College, Inc. – Team up with former Duolingo execs to tackle long-standing challenges in higher education! Outsmart is looking for a self-organized Staff iOS Engineer with a strong background in UIKit and SwiftUI development…
- [SwiftUIKit](https://github.com/danielsaidi/SwiftUIKit) — Fatbobman’s Swift Weekly · Issue 63 — Source repository · Topics: Swift · SwiftUI · UIKit
  **Published:** `2024-12-23T12:01:34.355Z`
  **NeKI brief:** SwiftUIKit collects reusable UIKit helpers and extensions from Daniel Saidi's ecosystem. Use it as a source of focused implementation patterns when a project needs small UIKit conveniences without adopting a large UI framework.
- [Introducing UIGestureRecognizerRepresentable protocol in SwiftUI](https://swiftwithmajid.com/2024/12/17/introducing-uigesturerecognizerrepresentable-protocol-in-swiftui?ref=createwithswift.com) — Create with Swift · Issue 41 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2024-12-20T16:00:23.000Z`
  **NeKI brief:** Introduces UIGestureRecognizerRepresentable as a focused bridge for UIKit gesture recognizers in SwiftUI. It preserves recognizer-specific behavior without wrapping an entire view controller, while coordinator updates remain essential for delegate-driven state.
- [The power of previews in Xcode](https://swiftwithmajid.com/2024/11/26/the-power-of-previews-in-xcode?ref=createwithswift.com) — Create with Swift · Issue 38 — Article · Topics: Developer Career & Practice · Swift · Xcode
  **Published:** `2024-11-29T16:30:38.000Z`
  **NeKI brief:** Builds reusable Xcode preview environments for SwiftUI and UIKit by combining previewable state with PreviewModifier-based setup.
- [Exploring Apple Intelligence: Writing ToolsUnderstand Writing Tools, powered by Apple Intelligence.Create with SwiftAntonella Giugliano](https://www.createwithswift.com/exploring-apple-intelligence-writing-tools?ref=ioscodereview.com) — iOS Code Review · Issue 73 — Article · Topics: AI Development · Swift · UIKit
  **Published:** `2024-11-20T11:14:23.000Z`
  **NeKI brief:** Covers Writing Tools across SwiftUI and UIKit, including intelligent animation and ecosystem integration. Use it to compare framework-specific adoption paths and identify where text-editing controls can inherit system writing assistance.
- [Writing Tools](https://support.apple.com/en-gb/guide/iphone/iph6f08da1d2/ios) — iOS Dev Weekly · Issue 687 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `15th November 2024`
  **NeKI brief:** Documents Apple’s Writing Tools feature for editing text with system intelligence. Use it when integrating text editing surfaces, checking supported controls, privacy behavior, and OS availability.
- [Parchment](https://github.com/rechsteiner/Parchment) — iOS Dev Tools · iOS Dev Tools: AboutKit, Swift Async Algorithms, Parchment — Source repository · Topics: Developer Tools · Objective-C & Cocoa · Swift
  **Published:** `2024-10-17T15:13:39.704Z`
  **NeKI brief:** Parchment provides a customizable paging or segmented navigation component for iOS. Follow its source for concrete page-controller, layout, and gesture behavior, while checking UIKit and Swift compatibility.
- [Animating SF Symbols on iOS 18](https://www.donnywals.com/animating-sf-symbols-on-ios-18?ref=createwithswift.com) — Create with Swift · Issue 26 — Article · Topics: Swift
  **Published:** `2024-09-06T15:00:39.000Z`
  **NeKI brief:** Uses iOS 18 SF Symbol animation APIs to express state changes through semantic symbol effects. Useful for lightweight feedback that remains aligned with the symbol's meaning and accessibility labels.
- [Hero](https://github.com/HeroTransitions/Hero) — iOS Dev Tools · iOS Dev Tools: Inject, StreamUI, Hero — Source repository · Topics: Developer Tools · UIKit
  **Published:** `2024-08-29T14:10:45.103Z`
  **NeKI brief:** Hero is a transition-animation library for iOS interfaces. Follow its source and examples to inspect concrete view-matching and animated-navigation techniques, then assess its maintenance against current UIKit APIs.
- [Tips & tricks with the iOS 18 ScrollView API](https://dimillian.medium.com/some-tips-tricks-with-the-new-ios-18-scrollview-api-95632b41bc8e) — iOS Dev Weekly · Issue 669 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `12th July 2024`
  **NeKI brief:** Presents tips & tricks with the ios 18 scrollview api for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [SwiftUI can be a bit... eager](https://www.attributedstrings.com/swiftui-can-be-a-bit-eager) — SwiftUI Weekly · SwiftUI Weekly - Issue #193 — Article · Topics: Foundation & Data Formats · Swift · SwiftUI
  **Published:** `2024-07-08T08:54:13.719Z`
  **NeKI brief:** Investigates cases where SwiftUI evaluates views or work eagerly. Useful for diagnosing unexpected initialization, expensive computations, and lifecycle assumptions in declarative hierarchies.
- [iOS 18: Notable UIKit Additions](https://www.swiftjectivec.com/ios-18-notable-uikit-additions) — iOS Dev Weekly · Issue 666 — Article · Topics: Swift · UIKit
  **Published:** `21st June 2024`
  **NeKI brief:** Presents ios 18: notable uikit additions for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [What is new in SwiftUI after WWDC 24](https://swiftwithmajid.com/2024/06/10/what-is-new-in-swiftui-after-wwdc24?ref=createwithswift.com) — Create with Swift · Issue 17 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `2024-06-14T15:15:32.000Z`
  **NeKI brief:** Summarizes WWDC24 SwiftUI additions across scrolling, presentation, and layout, emphasizing incremental framework improvements. Use it as a routing map to focused API articles, then verify availability and behavior against the deployment target.
- [iOS 18: Notable UIKit Additions](https://swiftjectivec.com/iOS-18-Notable-UIKit-Additions?ref=createwithswift.com) — Create with Swift · Issue 17 — Article · Topics: Apple Platform Ecosystem · Swift · UIKit
  **Published:** `2024-06-14T15:15:32.000Z`
  **NeKI brief:** The iOS 18 UIKit survey identifies framework additions worth evaluating, while availability guards and deployment targets determine whether each can enter production code.
- [Avoid These Common Errors When Switching from UIKit to SwiftUI](https://dev.jeremygale.com/avoid-these-common-errors-when-switching-from-uikit-to-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #187 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2024-05-20T22:04:41.287Z`
  **NeKI brief:** Catalogues common migration mistakes when moving from UIKit to SwiftUI. Useful as a review checklist for state ownership, lifecycle assumptions, and layout translation.
- [Did you know that Xcode Previews also work with UIKit?](https://www.youtube.com/watch?v=sC0WnigbmJw) — SwiftUI Weekly · SwiftUI Weekly - Issue #187 — Video · Topics: Graphics, Media & Games · UIKit · Xcode
  **Published:** `2024-05-20T22:04:41.287Z`
  **NeKI brief:** Shows UIKit views working inside Xcode Previews. Useful for previewing hybrid screens and validating representable or legacy UIKit components alongside SwiftUI.
- [SwiftUI Introspect](https://github.com/siteline/SwiftUI-Introspect) — iOS Dev Tools · iOS Dev Tools: LocationSimulator, EarlGrey 2.0, SwiftUI Introspect — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2024-05-09T15:35:40.691Z`
  **NeKI brief:** SwiftUI Introspect exposes the UIKit or AppKit backing view behind selected SwiftUI controls through version-scoped introspection. Use it for narrowly targeted platform customization when SwiftUI lacks an API, while minimizing reliance on implementation details.
- [Subscribing to SwiftData changes outside SwiftUI](https://www.finnvoorhees.com/words/subscribing-to-swiftdata-changes-outside-swiftui) — iOS Dev Weekly · Issue 659 — Article · Topics: Swift · SwiftData · SwiftUI
  **Published:** `3rd May 2024`
  **NeKI brief:** Presents subscribing to swiftdata changes outside swiftui for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [In Search of a Smooth Scroll](https://byla.lt/posts/in-search-of-smooth-scroll) — iOS Dev Weekly · Issue 655 — Article · Topics: Objective-C & Cocoa · Swift · SwiftUI
  **Published:** `5th April 2024`
  **NeKI brief:** Examines SwiftUI rendering and scrolling costs behind In Search of a Smooth Scroll. Use it to identify identity, layout, and update-frequency risks before measuring regressions with Instruments on representative devices.
- [Recreating Apple’s beautiful visionOS search bar](https://christianselig.com/2024/03/recreating-visionos-search-bar) — iOS Dev Weekly · Issue 654 — Article · Topics: Objective-C & Cocoa · Spatial Computing · Swift
  **Published:** `29th March 2024`
  **NeKI brief:** Presents recreating apple’s beautiful visionos search bar for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [Opening hyperlinks in SwiftUI](https://augmentedcode.io/2024/02/12/opening-hyperlinks-in-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #177 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2024-02-26T08:21:15.312Z`
  **NeKI brief:** Compares the mechanics of opening links from SwiftUI content with the more involved UILabel/UIKit path. Useful when deciding how link interaction should hand off to the system browser while preserving SwiftUI composition.
- [UIViewKit](https://github.com/Adobels/UIViewKit) — iOS Dev Tools · iOS Dev tools: UIViewKit, xScope, Iconic — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2024-02-08T16:15:56.765Z`
  **NeKI brief:** UIViewKit is a GitHub UIKit-related library. Follow its source and README for concrete view-building abstractions, then compare its maintenance state and design choices with current UIKit APIs.
- [Unfuddling the SwiftUI Alignment Guide API](https://benscheirman.com/2024/01/swiftui-alignment-guide.html) — SwiftUI Weekly · SwiftUI Weekly - Issue #174 — Article · Topics: Code Quality · Swift · SwiftUI
  **Published:** `2024-01-22T13:02:05.973Z`
  **NeKI brief:** Clarifies SwiftUI's alignment-guide API and the mental model behind custom alignment. Useful when nested layout requirements make default stacks insufficient and alignment closures otherwise become trial and error.
- [SwiftMessages](https://github.com/SwiftKickMobile/SwiftMessages) — iOS Dev Tools · 🔨 RocketSim, SwiftMessages, Dash — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2023-11-02T14:15:02.032Z`
  **NeKI brief:** SwiftMessages presents configurable in-app banners, cards, and modal messages using UIKit or SwiftUI. Use it when transient feedback needs queuing, layout control, and presentation styles beyond a system alert or toast.
- [Tap Gesture vs Button](https://david.y4ng.fr/tap-gesture-vs-button) — SwiftUI Weekly · SwiftUI Weekly - Issue #165 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2023-10-23T07:26:31.986Z`
  **NeKI brief:** Compares tap gestures with Button for SwiftUI interaction and explains why the semantic control is usually the better choice. Useful when balancing gesture composition, accessibility, hit testing, and action behavior.
- [Mastering Xcode Previews: Show, Edit, and Preview SwiftUI Code](https://www.swiftyplace.com/blog/xcode-previews-with-swiftui-and-uikit) — SwiftUI Weekly · SwiftUI Weekly - Issue #164 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2023-10-16T11:29:03.902Z`
  **NeKI brief:** Demonstrates Xcode Previews for SwiftUI views and UIKit components, including preview setup and editing workflow. Useful for shortening visual feedback loops when screens combine representables, legacy views, and new SwiftUI code.
- [Exploring the new Preview Macro with SwiftUI and UIKit](https://holyswift.app/exploring-the-new-preview-macro-with-swiftui-and-uikit) — SwiftUI Weekly · SwiftUI Weekly - Issue #158 — Article · Topics: Macros & Metaprogramming · Swift · SwiftUI
  **Published:** `2023-09-04T10:38:25.949Z`
  **NeKI brief:** Explains Imagine that you have several view configurations and you want to know how they look in very specific scenarios. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [AppKit vs SwiftUI: Stable vs Shiny](https://milen.me/writings/appkit-vs-swiftui-stable-vs-shiny) — iOS Dev Weekly · Issue 622 — Article · Topics: macOS & AppKit · Swift · SwiftUI
  **Published:** `11th August 2023`
  **NeKI brief:** Explores AppKit vs SwiftUI: Stable vs Shiny, focusing on every now and then, it’s worth checking back in on. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [answer to the question was from Sarah Reichelt](https://www.kodeco.com/books/macos-apprentice/v1.0/chapters/18-using-swiftui-in-appkit) — iOS Dev Weekly · Issue 622 — Article · Topics: macOS & AppKit · Swift · SwiftUI
  **Published:** `11th August 2023`
  **NeKI brief:** Explores answer to the question was from Sarah Reichelt, focusing on every now and then, it’s worth checking back in on. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [The #1 Chat API for Custom Messaging Apps](https://getstream.io/chat) — iOS Dev Weekly · Issue 616 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `30th June 2023`
  **NeKI brief:** Explores The #1 Chat API for Custom Messaging Apps, focusing on stream’s chat sdk helps you build beautiful chat applications with. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [SwiftUI](https://getstream.io/chat/sdk/swiftui) — iOS Dev Weekly · Issue 616 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `30th June 2023`
  **NeKI brief:** Presents stream for Apple-platform developers, highlighting the implementation approach and practical trade-offs. Use it as a focused starting point, then verify APIs, versions, and operational constraints against your project and current documentation.
- [30-Day Trial](https://getstream.io/try-for-free) — iOS Dev Weekly · Issue 616 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `30th June 2023`
  **NeKI brief:** Explores 30-Day Trial, focusing on stream’s chat sdk helps you build beautiful chat applications with as little code as possible. bring high-quality chat experiences to all of. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Notable UIKit Additions in iOS 17](https://www.swiftjectivec.com/ios-17-notable-uikit-additions) — iOS Dev Weekly · Issue 615 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `23rd June 2023`
  **NeKI brief:** Explores Notable UIKit Additions in iOS 17, focusing on with visionos being so dependent on swiftui, you might have. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Introspect for SwiftUI - Unleashing the Power of UIKit and AppKit in SwiftUI](https://github.com/intitni/CopilotForXcode) — iOS Dev Tools · 🔨 Swift Power Unleashed & More AI — Source repository · Topics: Swift · SwiftUI · UIKit
  **Published:** `2023-06-08T13:48:24.016Z`
  **NeKI brief:** Describes Copilot for Xcode, focusing on practical tool integration and workflow trade-offs. Use it to evaluate reproducibility, trust boundaries, and debugging steps before adopting the approach in an Xcode project.
- [How to implement a UIViewController delegate when working with SwiftUI](https://tanaschita.com/20230508-coordinators-in-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #142 — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **Published:** `2023-05-15T09:13:45.627Z`
  **NeKI brief:** Demonstrates UIViewControllerRepresentable.Coordinator forwarding UIKit delegate callbacks into SwiftUI state. Useful when wrapping delegate-driven controllers such as scanners or pickers while keeping the bridge's lifecycle and data flow explicit.
- [Apple Platforms Developer @ Cascable AB](https://cascable.se/jobs) — iOS Dev Weekly · Issue 609 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `12th May 2023`
  **NeKI brief:** Explores Apple Platforms Developer @ Cascable AB, focusing on apple platforms developer @ cascable ab – cascable is a. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Using UIHostingConfiguration Without Cell Views](https://hemi.dev/uihostingconfiguration) — iOS Dev Weekly · Issue 603 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `31st March 2023`
  **NeKI brief:** Explores Using UIHostingConfiguration Without Cell Views, focusing on the article discusses had to do a double-take when i. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Keyframe animations in SwiftUI](https://arturgruchala.com/key-frame-animations-in-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #133 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2023-03-01T21:30:35.589Z`
  **NeKI brief:** Explains how SwiftUI keyframe animations can express staged motion when ordinary implicit animation is too limited. Useful for evaluating animation timing and sequencing without falling back to UIKit animation machinery.
- [5 Techniques to Effortlessly Send Data from UIKit to SwiftUI](https://holyswift.app/best-way-to-send-data-from-uikit-to-swiftui) — SwiftUI Weekly · SwiftUI Weekly - Issue #127 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2023-01-16T08:00:00.000Z`
  **NeKI brief:** Explains Hallo vrienden en vijanden, Leo hier. Today we will explore something important while migrating to SwiftUI with a previous UIKit code base, which is how to send data from UIKit to SwiftUI. Useful when implementing this SwiftUI concern and comparing the page's concrete API and layout choices with the requirements of a production interface.
- [Accessibility in SwiftUI explained for UIKit developers - SwiftLee](https://www.avanderlee.com/swiftui/accessibility-uikit-developers?ref=ioscodereview.com) — iOS Code Review · Issue 34 — Article · Topics: Accessibility · Swift · SwiftUI
  **Published:** `2022-10-20T11:05:16.000Z`
  **NeKI brief:** Maps UIKit accessibility concepts to SwiftUI modifiers for labels, traits, grouping, and adjustable controls. Useful for porting accessibility behavior deliberately instead of assuming visual SwiftUI structure is automatically semantic.
- [Integrating SwiftUI into UIKit Apps](https://books.nilcoalescing.com/integrating-swiftui) — iOS Dev Weekly · Issue 576 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `16th September 2022`
  **NeKI brief:** Explores Integrating SwiftUI into UIKit Apps, focusing on if you read a random selection of recent community blog. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Three UIKit Protips](https://blog.steveasleep.com/three-uikit-protips) — iOS Dev Weekly · Issue 574 — Article · Topics: UIKit
  **Published:** `2nd September 2022`
  **NeKI brief:** Explores Three UIKit Protips, focusing on do lose sleep thinking about force unwrapped variables as a. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [hiding the iOS home indicator](https://danielsaidi.com/blog/2022/08/01/removing-the-home-indicator-in-swiftui) — iOS Dev Weekly · Issue 571 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `12th August 2022`
  **NeKI brief:** Shows how SwiftUI can hide the home indicator through UIKit hosting integration and environment handling. Useful for immersive media or game screens, with careful consideration of discoverability and platform review expectations.
- [Removing the iOS home indicator in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2RhbmllbHNhaWRpLmNvbS9ibG9nLzIwMjIvMDgvMDEvcmVtb3ZpbmctdGhlLWhvbWUtaW5kaWNhdG9yLWluLXN3aWZ0dWk_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJmYzVjYjcwMS0zN2Q3LTRhMWMtYjVmZS0wZjc2MDNjNzE0NWYiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiY2E1ZWYwMDYtYjNlYy00NzJmLWI0ODEtMjIzN2ViMTg2ZmM3IiwiaWF0IjoxNjc0MDYyNTU3Ljk4NSwiaXNzIjoib3JjaGlkIn0.p5jgDVjm62fq_cpWKfdi0Ss1AT7qRmjXHipLWe-K1ss) — SwiftUI Weekly · SwiftUI Weekly - Issue #111 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2022-08-01T20:26:06.000Z`
  **NeKI brief:** Shows how SwiftUI can hide the home indicator through UIKit hosting integration and environment handling. Useful for immersive media or game screens, with careful consideration of discoverability and platform review expectations.
- [Swift language announcements from WWDC22](https://www.swift.org/blog/swift-language-updates-from-wwdc22) — iOS Dev Weekly · Issue 566 — Article · Topics: Apple Platform Ecosystem · Swift · SwiftUI
  **Published:** `8th July 2022`
  **NeKI brief:** Explores Swift language announcements from WWDC22, focusing on it’s easy to get distracted by all the swiftui, uikit. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Notable UIKit Additions in iOS 16](https://www.swiftjectivec.com/ios-16-notable-uikit-additions) — iOS Dev Weekly · Issue 562 — Article · Topics: Swift · UIKit
  **Published:** `10th June 2022`
  **NeKI brief:** Surveys UIKit additions in iOS 16 beyond the headline APIs, helping teams retain a clear view of ongoing UIKit evolution. Useful when maintaining UIKit screens and deciding whether a platform release removes a custom implementation or enables a cleaner design.
- [AttributedString Attribute Scopes](https://nilcoalescing.com/blog/AttributedStringAttributeScopes?ref=ioscodereview.com) — iOS Code Review · Issue 24 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2022-06-02T10:41:20.000Z`
  **NeKI brief:** AttributedString attribute scopes constrain which custom and Foundation attributes are available through typed lookup. The article helps design safe rich-text transformations without stringly-typed keys or accidental scope collisions.
- [Send Events from SwiftUI to UIKit and Vice Versa](https://www.swiftjectivec.com/events-from-swiftui-to-uikit-and-vice-versa) — iOS Dev Weekly · Issue 557 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `6th May 2022`
  **NeKI brief:** Explores Send Events from SwiftUI to UIKit and Vice Versa, focusing on you’ll find plenty of advice that tells you how easy. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Using UITabBarAppearance for Tab Bar changes in iOS 13](https://emptytheory.com/2019/12/31/using-uitabbarappearance-for-tab-bar-changes-in-ios-13?ref=ioscodereview.com) — iOS Code Review · Issue 20 — Article · Topics: UIKit
  **Published:** `2022-04-07T10:47:31.000Z`
  **NeKI brief:** Examines Using UITabBarAppearance for Tab Bar changes in iOS 13 in the context of UIKit. Use it to understand the linked technique or tool, then validate its assumptions against the current project and primary documentation.
- [SF Symbols guide for SwiftUI and UIKit](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3RhbmFzY2hpdGEuY29tLzIwMjIwMTMxLXNmLXN5bWJvbHMtaW9zLWd1aWRlLz91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6IjZhOTdmY2ZjLTk4NjAtNGI1My1hYzgwLWFmZWU2ZmMwNGYzMCIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiI5YTQ4YjVlOS0wMDQyLTQzOTQtODY3NC03N2RjMjFiOTg5NmIiLCJpYXQiOjE2NzQwNjI2MTYuOTIsImlzcyI6Im9yY2hpZCJ9.VZLlS4nCImLT1fAswjK95Dlv2eTKkeXe7MalIR_tB-c) — SwiftUI Weekly · SwiftUI Weekly - Issue #90 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2022-01-31T19:01:20.000Z`
  **NeKI brief:** Surveys SF Symbols usage across SwiftUI and UIKit, including naming, configuration, rendering, and accessibility considerations. Useful for selecting semantic icons that scale consistently across platforms and appearance modes.
- [SwiftUI Text Field: Deep Dive](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5kZXZ0ZWNoaWUuY29tL3N3aWZ0dWlfdGV4dGZpZWxkX2RlZXBkaXZlP3V0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXIiLCJwb3N0X2lkIjoiNDY4MjkwYmUtOWM4My00ZDIxLThkMjItMGI2ZWQxNDJjMjdiIiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6Ijg1YzdkNjEyLWQyNTMtNDNkYy05YjJmLWEyYTM4MzkzODJjNCIsImlhdCI6MTY3NDA2MjYxNy41MzEsImlzcyI6Im9yY2hpZCJ9.uMIbqZJUmKbztERuh5_HSCTCGd8kO9ONRM-7vt47CkY) — SwiftUI Weekly · SwiftUI Weekly - Issue #87 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2021-12-20T16:53:23.000Z`
  **NeKI brief:** Provides a detailed look at SwiftUI TextField configuration, editing behavior, and styling. Useful for handling focus, validation, keyboard interaction, and text input edge cases in production forms.
- [Getting Started with Swift Concurrency](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD9mZWF0dXJlPXlvdXR1LmJlJnV0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXImdj1VNmxRdXN0aVRHRSIsInBvc3RfaWQiOiJjMmZkZTdjMS00NjU0LTQ2ODctYWI0MC00NWEyNTI4NTVlMDUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiOGUyZmQzNDUtYWJjYS00YTA5LThkYTMtNDE2NDVmNzA5OTJhIiwiaWF0IjoxNjc0MDYyNjE3LjcxNiwiaXNzIjoib3JjaGlkIn0.b6NKewbwPA4mJtumWudUDdzfNgnrnE7GRvN53k3htnk) — SwiftUI Weekly · SwiftUI Weekly - Issue #83 — Tutorial · Topics: Concurrency · Graphics, Media & Games · Swift
  **Published:** `2021-11-15T14:19:45.000Z`
  **NeKI brief:** Introduces Swift concurrency concepts and basic async code through practical examples. Useful for understanding async/await, task structure, and the migration mindset before applying concurrency to SwiftUI features.
- [SwiftUI under the Hood: Fonts](https://movingparts.io/fonts-in-swiftui) — iOS Dev Weekly · Issue 530 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `22nd October 2021`
  **NeKI brief:** Explores SwiftUI under the Hood: Fonts, focusing on this is a wonderfully in-depth look at fonts in swiftui. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [GitHub - theoriginalbit/PreviewView: Make use of SwiftUI Previews for UIKit!](https://github.com/theoriginalbit/PreviewView?ref=ioscodereview.com) — iOS Code Review · Issue 9 — Source repository · Topics: Developer Tools · Swift · SwiftUI
  **Published:** `2021-10-14T13:09:40.000Z`
  **NeKI brief:** Provides the source and change history for GitHub - theoriginalbit/PreviewView: Make use of SwiftUI Previews for UIKit!, relevant to Developer Tools and Swift. Inspect its implementation, open issues, and release state before adopting the approach.
- [The Complete Guide to SF Symbols by Paul Hudson](https://www.hackingwithswift.com/articles/237/complete-guide-to-sf-symbols?ref=ioscodereview.com) — iOS Code Review · Issue 9 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2021-10-14T13:09:40.000Z`
  **NeKI brief:** SF Symbols provide semantic vector icons with weight and scale variants, keeping UI aligned with system typography while requiring availability and rendering-mode checks.
- [talk](https://vimeo.com/362202970?ref=ioscodereview.com) — iOS Code Review · Issue 8 — Video · Topics: UIKit
  **Published:** `2021-09-30T11:10:38.000Z`
  **NeKI brief:** Records talk as a visual walkthrough relevant to UIKit. Use it to inspect the demonstrated workflow, then verify version-specific details with current primary sources.
- [A new way to manage the back button title in iOS 14 with backButtonDisplayMode | Sarunw](https://sarunw.com/posts/new-way-to-manage-back-button-title-in-ios14?ref=ioscodereview.com) — iOS Code Review · Issue 5 — Article
  **Published:** `2021-08-19T12:22:37.000Z`
  **NeKI brief:** Explains UINavigationItem.backButtonDisplayMode and the title sources it controls, including default, generic, and minimal behavior. It helps change a pushed screen's back label through the navigation item rather than replacing the system back button.
- [article](https://swiftwithmajid.com/2019/08/21/the-power-of-environment-in-swiftui?ref=ioscodereview.com) — iOS Code Review · Issue 3 — Article · Topics: Swift · SwiftUI
  **Published:** `2021-07-22T11:33:43.000Z`
  **NeKI brief:** SwiftUI Environment injects contextual values through a view hierarchy without parameter plumbing. The article is useful for system-level dependencies, but cautions against making feature-specific services invisible to tests.
- [changing width of columns in UISplitViewController](https://useyourloaf.com/blog/change-the-width-of-master-view-in-split-view-controller?ref=ioscodereview.com) — iOS Code Review · Issue 3 — Article · Topics: UIKit
  **Published:** `2021-07-22T11:33:43.000Z`
  **NeKI brief:** Customizes split-view primary-column width while respecting adaptive display modes. Width is part of navigation ergonomics, so constrain it with minimum readable content rather than one fixed pixel value.
- [Notable UIKit Additions in iOS 15](https://www.swiftjectivec.com/ios-15-notable-uikit-additions) — iOS Dev Weekly · Issue 511 — Article · Topics: Swift · UIKit
  **Published:** `11th June 2021`
  **NeKI brief:** Surveys lesser-known UIKit additions in iOS 15, keeping UIKit teams informed beyond the release’s headline features. Useful when revisiting older custom controls or presentation code to see whether the platform introduced a simpler supported alternative.
- [Adding a Gradient to Large Title Text in SwiftUI or UIKit](https://beckyhansmeyer.com/2021/05/22/adding-a-gradient-to-your-large-title-text-in-swiftui-or-uikit) — iOS Dev Weekly · Issue 509 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `28th May 2021`
  **NeKI brief:** Explores Adding a Gradient to Large Title Text in SwiftUI or UIKit, focusing on here’s becky hansmeyer with a great piece on creating beautiful. Follow it to assess the approach and trade-offs before applying it in a current Swift or Apple-platform project.
- [Getting Started with Combine](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD9mZWF0dXJlPXlvdXR1LmJlJnV0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXImdj1YMm0wZjJOb0IxMCIsInBvc3RfaWQiOiI3NzBkNzMwYy05ZmNkLTRlOTItYWVjNi01YTJjOGM5YjcwZjgiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiYjIzMDBmZWMtNDg2NC00YTRjLWIzM2UtN2JiZDlmNTcwMjUwIiwiaWF0IjoxNjc0MDYyNjc4LjI0MiwiaXNzIjoib3JjaGlkIn0.yG7_Fvr4s6AVhNrkvo-hVvyg2Qj5YZhIkX4eTkhsyG4) — SwiftUI Weekly · SwiftUI Weekly - Issue #56 — Tutorial · Topics: App Distribution & Store Operations · Combine & Reactive Programming · Graphics, Media & Games
  **Published:** `2021-04-26T20:19:20.000Z`
  **NeKI brief:** Introduces Combine publishers, subscribers, and operators through practical examples. Follow it when maintaining pre-concurrency SwiftUI code or bridging publisher pipelines into newer async/await boundaries.
- [Using UIKit in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyJnY9VFozLWlRNDYyUTgiLCJwb3N0X2lkIjoiY2ZmNjI0MjctMTQ0My00ODBmLTkxNjctNTg3OTQ2OTgwMTlkIiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6ImExZDI5ZjUzLTEzOWItNDQzYy04YmY0LWNjMGZhYmI3M2ZmMiIsImlhdCI6MTY3NDA2MjY3OC4zNzIsImlzcyI6Im9yY2hpZCJ9.Ms9T22gA8v-B9mg2K07lk6iROPTaS6dgk8NXZW5y1JY) — SwiftUI Weekly · SwiftUI Weekly - Issue #52 — Tutorial · Topics: Swift · SwiftUI · UIKit
  **Published:** `2021-03-29T17:21:08.000Z`
  **NeKI brief:** Demonstrates embedding UIKit components inside SwiftUI. Follow it to compare UIViewRepresentable boundaries, coordinator callbacks, and lifecycle handling when a system control has no equivalent SwiftUI API.
- [Mastering SwiftUI previews](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3N3aWZ0d2l0aG1hamlkLmNvbS8yMDIxLzAzLzEwL21hc3RlcmluZy1zd2lmdHVpLXByZXZpZXdzLz91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyIiwicG9zdF9pZCI6IjBmMzM5Yzk1LTMzNjctNDhhOS1iODNhLTcxZWY3NDY2NzhjNiIsInB1YmxpY2F0aW9uX2lkIjoiNzk0OGVhNjUtY2I2ZS00Y2Q1LTk3MmMtMzFmOGM2ZDZjZGE0IiwidmlzaXRfdG9rZW4iOiI0NGJjYmRjNS1mZTMzLTQwNWQtYTA1My02ZWM5NDQ0YjkyYjciLCJpYXQiOjE2NzQwNjI2NzguMjMyLCJpc3MiOiJvcmNoaWQifQ.-cW0Sxekc-wVFWgUcS3VtBd3-q3F6zPpF_8T-mHrRNE) — SwiftUI Weekly · SwiftUI Weekly - Issue #50 — Article · Topics: Swift · SwiftUI · Xcode
  **Published:** `2021-03-15T20:06:20.000Z`
  **NeKI brief:** Covers SwiftUI preview configuration for multiple states and environments. Use it when previews should expose loading, errors, localization, or dynamic-type issues before a simulator run.
- [Using UIKit Components in SwiftUI (Coordinators)](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy55b3V0dWJlLmNvbS93YXRjaD91dG1fY2FtcGFpZ249JTIwU3dpZnRVSSUyMFdlZWtseSZ1dG1fbWVkaXVtPWVtYWlsJnV0bV9zb3VyY2U9UmV2dWUlMjBuZXdzbGV0dGVyJnY9V29KdHJsREJseVkiLCJwb3N0X2lkIjoiZjhkYzQzOWQtNjdhOS00N2IwLWI0NzEtOTE2YzY0MWZlN2FjIiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6IjNmMDQyMTgxLWQ3NWUtNGE0ZC1hNmE5LWJjM2UwYjBlYTBkZiIsImlhdCI6MTY3NDA2MjY3OC44OTUsImlzcyI6Im9yY2hpZCJ9.61EuLk6HarMsg30D45ewI7xYWDhIoZOmzg6CjyKYvDE) — SwiftUI Weekly · SwiftUI Weekly - Issue #48 — Article · Topics: Navigation & Deep Linking · Swift · SwiftUI
  **Published:** `2021-03-01T13:49:29.000Z`
  **NeKI brief:** Demonstrates using UIKit components from SwiftUI through representable wrappers and coordinators. Use it when incrementally migrating screens while preserving delegate-driven controls and imperative lifecycle behavior.
- [Applying rounded corners to a UIKit or SwiftUI view](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3d3dy5zd2lmdGJ5c3VuZGVsbC5jb20vYXJ0aWNsZXMvcm91bmRlZC1jb3JuZXJzLXVpa2l0LXN3aWZ0dWkvP3V0bV9jYW1wYWlnbj0lMjBTd2lmdFVJJTIwV2Vla2x5JnV0bV9tZWRpdW09ZW1haWwmdXRtX3NvdXJjZT1SZXZ1ZSUyMG5ld3NsZXR0ZXIiLCJwb3N0X2lkIjoiZjQzMjc3NzctNjNkNi00NTA0LTllZDAtZWE4MGMzOGZlZWQ1IiwicHVibGljYXRpb25faWQiOiI3OTQ4ZWE2NS1jYjZlLTRjZDUtOTcyYy0zMWY4YzZkNmNkYTQiLCJ2aXNpdF90b2tlbiI6IjI1Yzg5MmU1LWEzOTgtNGFlZi1hZDFhLTM2M2U5MzVhNThiYSIsImlhdCI6MTY3NDA2MjY3OS40NiwiaXNzIjoib3JjaGlkIn0.mXwAII31JNVytCbP_7966nGHKASSmW9GR_u9UI70V2Y) — SwiftUI Weekly · SwiftUI Weekly - Issue #43 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2021-01-26T13:13:48.000Z`
  **NeKI brief:** Compares rounded-corner techniques in UIKit and SwiftUI, including clipping and masking implications. Follow it when matching visual shape, hit testing, and rendering behavior across mixed framework screens.
- [Adaptive SwiftUI views](https://fivestars.blog/swiftui/adaptive-swiftui-views.html) — iOS Dev Weekly · Issue 480 — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **Published:** `30th October 2020`
  **NeKI brief:** Examines Adaptive SwiftUI views, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Dependency Injection in SwiftUI](https://mokacoding.com/blog/swiftui-dependency-injection) — iOS Dev Weekly · Issue 480 — Article · Topics: Architecture · Swift · SwiftUI
  **Published:** `30th October 2020`
  **NeKI brief:** Examines Dependency Injection in SwiftUI, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Adapting to SwiftUI View Lifecycle](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL3F2aWsuY29tL25ld3MvYWRhcHRpbmctdG8tc3dpZnR1aS12aWV3LWxpZmVjeWNsZS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJjN2YyODU5OC04ODgxLTRiOTQtYTM0MC00MDkyYTA5NzI4NDAiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiNmQzODZmMTYtMDc2Zi00YjNkLWE4OWQtNTFmZWUwMDQ2NmM2IiwiaWF0IjoxNjc0MDYyNzM2LjgxNiwiaXNzIjoib3JjaGlkIn0.dZlOuST5A068Kq91Ms3bu42xDHIKroWb7lZq34WK0jE) — SwiftUI Weekly · SwiftUI Weekly - Issue #33 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2020-10-27T16:57:07.000Z`
  **NeKI brief:** Discusses adapting to SwiftUI's value-oriented lifecycle and repeated body evaluation. Follow it when porting imperative view-controller assumptions and deciding where initialization, side effects, and cleanup belong.
- [Building a Collection For SwiftUI - Mimicking Collections in SwiftUI](https://flight.beehiiv.net/v2/clicks/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1cmwiOiJodHRwczovL2RlZmFnb3MuZ2l0aHViLmlvL3N3aWZ0dWlfY29sbGVjdGlvbl9wYXJ0MS8_dXRtX2NhbXBhaWduPSUyMFN3aWZ0VUklMjBXZWVrbHkmdXRtX21lZGl1bT1lbWFpbCZ1dG1fc291cmNlPVJldnVlJTIwbmV3c2xldHRlciIsInBvc3RfaWQiOiJkMzQ1YTcxNy0xYzRkLTRjODAtYWJmZi1jZmI4OWI2MGE0YTUiLCJwdWJsaWNhdGlvbl9pZCI6Ijc5NDhlYTY1LWNiNmUtNGNkNS05NzJjLTMxZjhjNmQ2Y2RhNCIsInZpc2l0X3Rva2VuIjoiNThkNTcwYjYtNGVlMy00ZGQ1LThlZDctYWM0YjYyZmNmYzMwIiwiaWF0IjoxNjc0MDYyNzM2Ljg0LCJpc3MiOiJvcmNoaWQifQ.apXIfe4Xu3QOS-7F1q2so6Mm57M1vsWSNQDqeDM9DMY) — SwiftUI Weekly · SwiftUI Weekly - Issue #28 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `2020-09-21T17:31:43.000Z`
  **NeKI brief:** Begins implementing a custom SwiftUI collection by examining collection protocols and view composition. Use it to understand the abstractions needed when standard List or LazyVGrid cannot provide the required behavior.
- [Double-Edged Sword](https://mohsen.dev/2020/06/21/swiftui-double-edged-sword.html) — iOS Dev Weekly · Issue 462 — Article · Topics: Architecture · Swift · SwiftUI
  **Published:** `26th June 2020`
  **NeKI brief:** Examines Double-Edged Sword, offering practical guidance on Swift engineering practice. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [SwiftUI Grids](https://nsscreencast.com/episodes/445-swiftui-grids) — iOS Dev Weekly · Issue 462 — Article · Topics: Graphics, Media & Games · Swift · SwiftUI
  **Published:** `26th June 2020`
  **NeKI brief:** Examines SwiftUI Grids, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Integrating SwiftUI & UIKit](https://www.youtube.com/watch?v=ssz02HMEoR0) — iOS Dev Weekly · Issue 459 — Video · Topics: Swift · SwiftUI · UIKit
  **Published:** `5th June 2020`
  **NeKI brief:** Examines Integrating SwiftUI & UIKit, focusing on what happens when you hit the edge of what swiftui is capable of? uikit saves the day! or, what happens when you’ve got…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details.
- [Developing Inclusive Mobile Apps](https://www.apress.com/gp/book/9781484258132) — iOS Dev Weekly · Issue 455 — Article · Topics: Accessibility · Cross-Platform & Web · Swift
  **Published:** `8th May 2020`
  **NeKI brief:** Examines To combat the issue of online exclusion, this book covers considerations mobile developers, or anyone creating mobile experiences, can use to make mobile work better for those with. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [accessibility in SwiftUI](https://mobilea11y.com/blog/swiftui-talk) — iOS Dev Weekly · Issue 455 — Article · Topics: Accessibility · Swift · SwiftUI
  **Published:** `8th May 2020`
  **NeKI brief:** The title of this new book from Rob Whitaker is something we should all be doing. 👍 It covers the technical side of things using both UIKit and SwiftUI (as well as some other platform called Android). Inclusivity and accessibility is so much more than just…
- [Custom controls in SwiftUI](https://izakpavel.github.io/development/2019/11/28/creating-custom-views-in-swiftui.html) — iOS Dev Weekly · Issue 434 — Article · Topics: Cross-Platform & Web · Swift · SwiftUI
  **Published:** `13th December 2019`
  **NeKI brief:** Examines Custom controls in SwiftUI, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Converting an existing app to SwiftUI](https://www.racecondition.software/blog/swiftui) — iOS Dev Weekly · Issue 432 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `29th November 2019`
  **NeKI brief:** Examines Converting an existing app to SwiftUI, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Using Combine to Supplement Delegates With Publishers](https://www.iamsim.me/using-combine-to-supplement-delegates-with-publishers) — iOS Dev Weekly · Issue 424 — Article · Topics: Combine & Reactive Programming · Swift · SwiftUI
  **Published:** `4th October 2019`
  **NeKI brief:** Examines Using Combine to Supplement Delegates With Publishers, offering practical guidance on networking and asynchronous reliability. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Accessibility in SwiftUI](https://mecid.github.io/2019/09/10/accessibility-in-swiftui) — iOS Dev Weekly · Issue 421 — Article · Topics: Accessibility · Swift · SwiftUI
  **Published:** `13th September 2019`
  **NeKI brief:** Examines Accessibility in SwiftUI, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [Using UIViewRepresentable to wrap UIKit controls](https://www.appsdissected.com/missing-features-swiftui-uiviewrepresentable-wrap-uikit-controls) — iOS Dev Weekly · Issue 413 — Article · Topics: Swift · SwiftUI · UIKit
  **Published:** `19th July 2019`
  **NeKI brief:** Examines Using UIViewRepresentable to wrap UIKit controls, offering practical guidance on SwiftUI composition and layout behavior. Apply its examples to compare choices and spot edge cases, then verify historical SDK assumptions before production use.
- [(Don’t Fear) The Reaper](https://www.highcaffeinecontent.com/blog/20190522-(Dont-Fear)-The-Reaper) — iOS Dev Weekly · Issue 405 — Article · Topics: Objective-C & Cocoa · UIKit
  **Published:** `24th May 2019`
  **NeKI brief:** A really interesting question we probably won’t have an answer to for years to come is whether UIKit is the ‘Carbon’ or the ‘Cocoa’ of this transition. I think the only appropriate answer is ‘yes’. UIKit is the present, and the developer ecosystem it will…
- [Blueprint: Declarative UI construction for iOS](https://github.com/square/Blueprint) — iOS Dev Weekly · Issue 398 — Source repository · Topics: Developer Community & Business · Developer Tools · Swift
  **Published:** `5th April 2019`
  **NeKI brief:** Examines Blueprint: Declarative UI construction for iOS, focusing on are apple working on a declarative, swift only ui api for us to use in the future? maybe! but why wait for that when you…. Use it as a focused research reference for related Apple-platform work.
- [Custom View Controller Presentation Tips & Tricks](https://kylebashour.com/posts/custom-view-controller-presentation-tips) — iOS Dev Weekly · Issue 391 — Article · Topics: Developer Tools · UIKit
  **Published:** `15th February 2019`
  **NeKI brief:** The article gives practical tips and implementation considerations for presenting custom view controllers in iOS applications.
- [Coordinator: the missing pattern in UIKit](http://aplus.rs/2018/coordinator-missing-pattern-uikit) — iOS Dev Weekly · Issue 385 — Article · Topics: Navigation & Deep Linking · UIKit
  **Published:** `4th January 2019`
  **NeKI brief:** Covers Coordinator: the missing pattern in UIKit, focusing on Apple UI composition and interaction design. Use the examples to compare implementation choices, assess edge cases, and plan verification in a production codebase; confirm current SDK support before adopting this historical guidance.
- [library](https://github.com/radianttap/Coordinator) — iOS Dev Weekly · Issue 385 — Source repository · Topics: Developer Tools · Navigation & Deep Linking · UIKit
  **Published:** `4th January 2019`
  **NeKI brief:** Examines library, focusing on aleksandar vacić with a great post (and library) on how he has tried to integrated the coordinator pattern with uikit. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Porting iOS Apps to the Mac with “Marzipan”](https://pspdfkit.com/blog/2018/porting-ios-apps-to-mac-marzipan-iosmac-uikit-appkit) — iOS Dev Weekly · Issue 370 — Article · Topics: macOS & AppKit · Personal Essays · UIKit
  **Published:** `21st September 2018`
  **NeKI brief:** Explains Porting iOS Apps to the Mac with “Marzipan”, focusing on the concrete iOS or Swift implementation technique and the trade-offs relevant to production applications.
- [a new declarative UI framework](https://daringfireball.net/2018/04/scuttlebutt_regarding_ui_project) — iOS Dev Weekly · Issue 358 — Article · Topics: UIKit
  **Published:** `29th June 2018`
  **NeKI brief:** Examines It’s no longer called “Marzipan”, almost certainly isn’t coming this year, and is probably a declarative user interface API. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Icon for File with UIKit](https://indiestack.com/2018/05/icon-for-file-with-uikit) — iOS Dev Weekly · Issue 354 — Article · Topics: UIKit
  **Published:** `1st June 2018`
  **NeKI brief:** Examines There's a general consensus among many Mac and (mostly) iOS developers, that AppKit is "old and busted" and UIKit is "new and refined." I am still fairly l. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [Ease](https://github.com/roberthein/Ease) — iOS Dev Weekly · Issue 331 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `15th December 2017`
  **NeKI brief:** Examines Ease, focusing on robert-hein hooijmans just released this animation framework which makes adding spring animations a breeze. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Closures](https://github.com/vhesener/Closures) — iOS Dev Weekly · Issue 322 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `13th October 2017`
  **NeKI brief:** Examines Closures, focusing on if you ever find uikit controls annoying to use thanks to their extensive uses of target-action or delegation, this is…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Using SpriteKit to create animations in Swift](https://www.swiftbysundell.com/posts/using-spritekit-to-create-animations-in-swift) — iOS Dev Weekly · Issue 309 — Article · Topics: Graphics, Media & Games · Objective-C & Cocoa · Swift
  **Published:** `14th July 2017`
  **NeKI brief:** Explores Using SpriteKit to create animations in Swift in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [System Level Breakpoints in Swift](http://indiestack.com/2017/03/system-level-breakpoints-in-swift) — iOS Dev Weekly · Issue 293 — Article · Topics: Objective-C & Cocoa · Swift · UIKit
  **Published:** `24th March 2017`
  **NeKI brief:** Explores System Level Breakpoints in Swift in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [XestiMonitors](https://github.com/eBardX/XestiMonitors) — iOS Dev Weekly · Issue 281 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `16th December 2016`
  **NeKI brief:** Examines XestiMonitors, focusing on nsnotification code can be a little messy which is a problem that this library by j. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [Typist: Small Swift UIKit keyboard manager for iOS apps](https://github.com/totocaster/Typist) — iOS Dev Weekly · Issue 271 — Source repository · Topics: Developer Tools · Hardware & Devices · Swift
  **Published:** `7th October 2016`
  **NeKI brief:** Examines Typist: Small Swift UIKit keyboard manager for iOS apps, focusing on this library from toto tvalavadze is kinda interesting. Use it as a focused research reference for related Apple-platform work, and verify version-specific details against current documentation.
- [How to generate haptic feedback with UIFeedbackGenerator](https://www.hackingwithswift.com/example-code/uikit/how-to-generate-haptic-feedback-with-uifeedbackgenerator) — iOS Dev Weekly · Issue 267 — Article · Topics: Swift · Testing · UIKit
  **Published:** `9th September 2016`
  **NeKI brief:** Explores How to generate haptic feedback with UIFeedbackGenerator in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [The Great Swift 3 Rename](https://littlebitesofcocoa.com/243-the-great-swift-3-rename) — iOS Dev Weekly · Issue 257 — Article · Topics: Apple Platform Ecosystem · Objective-C & Cocoa · Swift
  **Published:** `1st July 2016`
  **NeKI brief:** Explores The Great Swift 3 Rename in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Ole Begemann’s comments](http://oleb.net/blog/2016/06/swift-3) — iOS Dev Weekly · Issue 257 — Article · Topics: Apple Platform Ecosystem · Swift · UIKit
  **Published:** `1st July 2016`
  **NeKI brief:** Over the last couple of years I’ve speculated several times on whether Apple would make a more Swift friendly replacement for UIKit. I think WWDC this year showed us the last piece of the puzzle that’s been creeping up on us for a while now. Why re-engineer…
- [PSTModernizer](https://github.com/PSPDFKit-labs/PSTModernizer) — iOS Dev Weekly · Issue 257 — Source repository · Topics: Developer Community & Business · Developer Tools · UIKit
  **Published:** `1st July 2016`
  **NeKI brief:** Examines PSTModernizer, focusing on what do you do when find a bug in uikit? you file a radar of course! but then what? maybe you find a workaround and fix…. Use it as a focused research reference for related Apple-platform work, and verify version-specific details.
- [New in Notifications](http://fichek.com/blog/wwdc16-notifications) — iOS Dev Weekly · Issue 256 — Article · Topics: Apple Platform Ecosystem · UIKit
  **Published:** `24th June 2016`
  **NeKI brief:** Explores New in Notifications in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [relying on those dynamic Objective-C roots](http://furbo.org/2016/05/20/adulterated-swift) — iOS Dev Weekly · Issue 252 — Article · Topics: Objective-C & Cocoa · Swift · UIKit
  **Published:** `27th May 2016`
  **NeKI brief:** Explores relying on those dynamic Objective-C roots in an Apple-platform development context, highlighting practical techniques, design decisions, or trade-offs. Use it as historical community guidance, then validate implementation details, security considerations, and current SDK behavior before applying it.
- [Render: Swift and UIKit a la React](https://github.com/alexdrone/Render) — iOS Dev Weekly · Issue 252 — Source repository · Topics: Cross-Platform & Web · Developer Tools · Swift
  **Published:** `27th May 2016`
  **NeKI brief:** Examines Render: Swift and UIKit a la React, focusing on if you like the concept of your ui being purely a function of your app’s state, but are not quite ready to go all in on…. Use it as a focused research reference for related.
- [Beware the UIKit Visitors!](http://blog.benjamin-encz.de/post/disassembling-uikit-tintcolor-visitor) — iOS Dev Weekly · Issue 250 — Article · Topics: Performance · UIKit
  **Published:** `13th May 2016`
  **NeKI brief:** Describe the runtime inspection of UIKit tintColor propagation and the diagnostic value and limitations of relying on private implementation details.
- [ImageButter](https://github.com/dollarshaveclub/ImageButter) — iOS Dev Weekly · Issue 247 — Source repository · Topics: Developer Tools · Graphics, Media & Games · UIKit
  **Published:** `22nd April 2016`
  **NeKI brief:** Provides the ImageButter source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [8th birthday of the iOS SDK](http://techcrunch.com/2008/03/06/live-blogging-apples-iphone-sdk-event) — iOS Dev Weekly · Issue 240 — Article · Topics: UIKit
  **Published:** `4th March 2016`
  **NeKI brief:** The article live-blogs Apple's iPhone SDK event and records the early developer-platform announcements around the iOS SDK.
- [MPParallaxView](https://github.com/DroidsOnRoids/MPParallaxView) — iOS Dev Weekly · Issue 224 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `13th November 2015`
  **NeKI brief:** Provides the MPParallaxView source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [TVButton](https://github.com/marmelroy/TVButton) — iOS Dev Weekly · Issue 224 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `13th November 2015`
  **NeKI brief:** Provides the TVButton source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [UIDynamics, UIKit or OpenGL? 3 Types of iOS Animations for Star Wars](https://yalantis.com/blog/uidynamics-uikit-or-opengl-3-types-of-ios-animations-for-the-star-wars) — iOS Dev Weekly · Issue 221 — Article · Topics: Developer Tools · Graphics, Media & Games · UIKit
  **Published:** `23rd October 2015`
  **NeKI brief:** Explains UIDynamics UIKit or OpenGL 3 Types of iOS Animations for Star Wars with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is.
- [UI for iOS: Filling Gaps in the UIKit Framework](http://www.telerik.com/ios-ui) — iOS Dev Weekly · Issue 219 — Article · Topics: Objective-C & Cocoa · Swift · UIKit
  **Published:** `9th October 2015`
  **NeKI brief:** Explains UI for iOS Filling Gaps in the UIKit Framework with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS.
- [Developing tvOS Apps for Apple TV](http://jamesonquave.com/blog/developing-tvos-apps-for-apple-tv-with-swift) — iOS Dev Weekly · Issue 215 — Tutorial · Topics: Personal Essays · Swift · UIKit
  **Published:** `11th September 2015`
  **NeKI brief:** Explains Developing tvOS Apps for Apple TV with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [iOS 9 UI Template for Sketch](https://github.com/philipamour/ios9-uikit) — iOS Dev Weekly · Issue 203 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `19th June 2015`
  **NeKI brief:** Examines iOS 9 UIKit for Sketch. Contribute to philipamour/ios9-uikit development by creating an account on GitHub. Follow it when evaluating the implementation choices, constraints, or workflow described on this page in an Apple-platform project.
- [The Death of Cocoa](http://nshipster.com/the-death-of-cocoa) — iOS Dev Weekly · Issue 179 — Article · Topics: Foundation & Data Formats · Objective-C & Cocoa · Swift
  **Published:** `2nd January 2015`
  **NeKI brief:** Explains The Death of Cocoa with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [GPL licensed](https://github.com/chrismiles/DynamicXray/blob/master/LICENSE.txt) — iOS Dev Weekly · Issue 146 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `16th May 2014`
  **NeKI brief:** Provides the GPL licensed source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Haneke](https://github.com/hpique/Haneke) — iOS Dev Weekly · Issue 136 — Source repository · Topics: Developer Tools · Networking · UIKit
  **Published:** `7th March 2014`
  **NeKI brief:** Provides the Haneke source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Apportable](http://www.youtube.com/watch?v=dSkhtd6L8RM) — iOS Dev Weekly · Issue 117 — Video · Topics: App Services & Extensions · Core Data · Cross-Platform & Web
  **Published:** `25th October 2013`
  **NeKI brief:** Demonstrates compiling an Objective-C iOS game for Android with Apportable and SpriteBuilder, including platform-framework mapping. Treat it as historical cross-platform tooling context rather than a current deployment recommendation.
- [UIKitLegacyDetector](https://gist.github.com/steipete/6526860) — iOS Dev Weekly · Issue 111 — Source repository · Topics: Developer Tools · Personal Essays · UIKit
  **Published:** `13th September 2013`
  **NeKI brief:** Provides the UIKitLegacyDetector source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [iOS Blur](https://github.com/JagCesar/iOS-blur) — iOS Dev Weekly · Issue 105 — Source repository · Topics: App Distribution & Store Operations · Developer Tools · UIKit
  **Published:** `2nd August 2013`
  **NeKI brief:** Provides the iOS Blur source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [UIKit Main Thread Guard](https://gist.github.com/steipete/5664345) — iOS Dev Weekly · Issue 96 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `31st May 2013`
  **NeKI brief:** Provides the UIKit Main Thread Guard source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [FlatUIKit](https://github.com/Grouper/FlatUIKit) — iOS Dev Weekly · Issue 95 — Source repository · Topics: Developer Tools · UIKit
  **Published:** `24th May 2013`
  **NeKI brief:** Provides the FlatUIKit source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [Trigonometry for Game Programming](http://www.raywenderlich.com/35866/trigonometry-for-game-programming-part-1) — iOS Dev Weekly · Issue 91 — Article · Topics: Graphics, Media & Games · UIKit
  **Published:** `26th April 2013`
  **NeKI brief:** Explains Trigonometry for Game Programming with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [UISS](https://github.com/robertwijas/UISS) — iOS Dev Weekly · Issue 84 — Source repository · Topics: Developer Community & Business · Developer Tools · UIKit
  **Published:** `8th March 2013`
  **NeKI brief:** Provides the UISS source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [UIKit Artwork Extractor](https://github.com/0xced/UIKit-Artwork-Extractor) — iOS Dev Weekly · Issue 35 — Source repository · Topics: Concurrency · Developer Tools · UIKit
  **Published:** `30th March 2012`
  **NeKI brief:** Provides the UIKit Artwork Extractor source repository, showing the implementation surface and project structure behind the featured idea. Use it to inspect concrete APIs, integration boundaries, and maintenance trade-offs before adapting the historical code to a current Apple-platform project.
- [User Interface Customization in iOS 5](http://www.raywenderlich.com/4344/user-interface-customization-in-ios-5) — iOS Dev Weekly · Issue 11 — Article · Topics: UIKit
  **Published:** `14th October 2011`
  **NeKI brief:** Explains User Interface Customization in iOS 5 with a concrete Apple-platform development perspective and examples. Use it to understand the linked technique, workflow, or design trade-off, then verify API availability and assumptions against current SDK documentation because this is a historical iOS Dev Weekly reference.
- [SwiftUI View Identity](https://www.youtube.com/watch?v=Hnxqc5b2pok) — Not only Swift · Issue 82 — Video · Topics: Swift · SwiftUI · UIKit
  **NeKI brief:** Distinguishes a SwiftUI view's transient value from its structural identity, showing how hierarchy changes affect state preservation and initializer behavior. Useful for diagnosing unexpected resets and designing stable state ownership.
