# Learning Swift/SwiftUI/AI/FastAPI/Python

## Table of content

- [SwiftUI Architecture](#architecture)
- [Apple FoundationModels](#foundationmodels)
- [SwiftUI Networking](#networking)
- [HWS+ Projects](#hws-projects)
- [SwiftUI Navigation, Error Handling, Searching](#navigation-error-handling-searching)
- [My Own Projects and trying](#my-own-projects-and-trying)
- [Others](#others)
- [Python FastAPI and AI](#python-fastapi-and-ai)

## Swift/SwiftUI

## Architecture
### [SwiftUIArchitecture](https://github.com/superkookai/SwiftUIArchitect)
[https://www.swiftyplace.com/blog](https://www.swiftyplace.com/blog)
- SwiftUI Architecture (ViewModel,Model,Service)
- Sendable handling (Swift Concurrency - @MainActor,actor,nonisolated,@concurrent)
- Make Views/Previews/Testing easier
- Navigation Coordinator

[Back TOC](#table-of-content)

## FoundationModels
### [Questionable](https://github.com/superkookai/Questionable)
HWS+
-  `FoundationModels with PCC/On-Device`, make `AI-Service` for using PCC over on device, generate any Generable type, `@Generable`, `@Guide`, do some refinements generating before Quiz Question generating, save to `SwiftData`, create QuizView using QuizAttempt to wrap SavedQuiz on SwiftData, `NavigationStack with path`, `swipeAction+swipeActionsContainer`, `onDelete`, `interactiveDismissDisabled`=>prevent user dismissal eg. sheet, `accessibilityLabel`, edit `Scheme Options to simulate FoundationModels availability` 

### [MyWines-LabelReader](https://github.com/superkookai/MyWines-LabelReader)
[https://www.createchsol.com/index.html](https://www.createchsol.com/index.html)
- Image Extracting with FoundationModels (Attachment) with Vision OCR framework
- Resizing image to use with AI
- Zoom/Pan
- UIKit Camera
- @Bindable, @FocusState

### [TryImageClassificationFoundationModels](https://github.com/superkookai/TryImageClassificationFoundationModels)
- Image Extracting with FoundationModels (Attachment)

### [SnapCards](https://github.com/superkookai/SnapCards)
HWS+
- Flash cards generating from text
- FoundationModels with Schema
- Make batch of text to feed to AI
- Flash card deck navigate by index

### [DocQuery](https://github.com/superkookai/DocQuery)
HWS+
- `Foundation models` with handle `Transferable files` (pdf,jpeg,png,text) drop to View then convert to String to use in AI

### [MockingBird](https://github.com/superkookai/MockingBird)
HWS+
- macOS App `Foundation Models` with `DynamicGenerationSchema` and `Batch session`, with `Copy to Clipboard`, Slider, Picker, Menu and more. And Vibe Coding with Codex on `Global Custom Alert`

[Back TOC](#table-of-content)

## Networking
### [RequestNetworkManager](https://github.com/superkookai/RequestNetworkManager-StarterProject)
[https://www.createchsol.com/index.html](https://www.createchsol.com/index.html)
- Using NetworkManager with Endpoint, HTTPMethod, Custom URLRequest (with Headers, Encoded Body, GET/POST/PUT/DELETE) and Decoding return Data with Generic type, and custom Error

### [NetworkingProject](https://github.com/superkookai/NetworkingProject)
[https://www.swiftyplace.com/blog](https://www.swiftyplace.com/blog)
- Networking hiding complexity with Protocol and Struct (Endpoint, APIClient,Service,ViewModel), pagination(load more), search, sort, structure task 

### [NetworkingSandbox](https://github.com/superkookai/NetworkingSandbox)
HWS+
- Endpoint, HTTPMethod, HTTPBody, Request Headers dictionary, Generic Type Decoding
- SONSerialization with KeyPath
- Fetch with Attempts/Retry delay (using Recursive calling)
- Fetch with Default value if failed
- AppEnvironment - setting up for Testing/Production, baseURL, URLSession configuration

### [NetworkExample](https://github.com/superkookai/NetworkExample)
HWS+
- `NetworkMonitor` and `URLSession configuration` (can set requestCachePolicy and others)

### [NetworkMonitor](https://github.com/superkookai/NetworkReachabilityDemo)

[Back TOC](#table-of-content)
## HWS+ Projects
### [KobayashiMaru](https://github.com/superkookai/KobayashiMaru)
- Refactoring SwiftUI projects

### [UnwrapLive26](https://github.com/superkookai/UnwrapLive26)
- `Canvas`, `Timeline`, `TextRenderer`, `ScrollView Transition`

### [ChatterBox](https://github.com/superkookai/ChatterBox)
- SwiftUI Chat app with `OpenAI`

### [LesserKnownSwiftUI](https://github.com/superkookai/LesserKnownSwiftUI)
- `Compositing Group`, `Drawing Group`, How `SwiftUI view` create behind the scene

### [FiveByFive](https://github.com/superkookai/FiveByFive)
- SwiftUI Word Game with 5x5 `Grid`, `DragGesture`, `coordinateSpace`, `fixSize`, etc.

### [Screenable](https://github.com/superkookai/ScreenableA)
- macOS app Document app with `Canvas` - handle `drop files` and handle `file import`

### [NeverForget](https://github.com/superkookai/NeverForget)
- SwiftUI + `EventKit` and `AlarmKit`

### [Framed](https://github.com/superkookai/Framed)
- Photos Album with `SwiftData` - It show save image data to file/keep file path only to SwiftData and also show to delete File data saved, how to `resize full image data for thumbnail`, `navigationTile with binding`, `NavigationStack with path`.

### [high-performance-memoization](https://github.com/superkookai/high-performance-memoization)
- Cached result of high computation function in Swift

### [ShadowSteps](https://github.com/superkookai/ShadowSteps)
- `HealthKit` with watchOS 

### [GridBrowser](https://github.com/superkookai/GridBrowser)
- Build Grid browser with `WebKit`, `Grid/GridRow`, some `toolbar with glass effect`

### [Design4u](https://github.com/superkookai/Design4u)
- `fetch data`, `list`, `safeAreaInset`, `animation`, `AnyLayout`, `matchGeometryEffect`, `stechy image`, `searchable with suggestedTokens`, `navigation with path`, `sheet`, `performance` 

### [Dreamcatcher](https://github.com/superkookai/Dreamcatcher)
- UnwrapLive2025 - `AppIntent`, `AppShortcutProvider`, `AppEntity`, `Siri`, `CoreSpotlight`, `AppDependencyManager`, `ImagePlayground (sheet)` 

### [PlaygroundSandbox](https://github.com/superkookai/PlaygroundSandbox)
- `ImagePlayground (sheet)` and `ImageCreator` 

### SFSymbol
- Working with `SFSymbol`
  [SFSymbolsNew26](https://github.com/superkookai/SFSymbolsNew26) and [SFSymbolGuide](https://github.com/superkookai/SFSymbolGuide)

### [MakeTheMostOfFoundation](https://github.com/superkookai/MakeTheMostOfFoundation)
- `Date/Time`, `Measurement`, `UserDefaults/AppGroup/iCloud`, `PersonNameComponents` 

### [PracticalMacros](https://github.com/superkookai/PracticalMacros)
- Create `FreeStandingMacro` and `AttachedMacro`, adding by Local dependency/Github repo dependency 

### [IntermediateSwiftUI](https://github.com/superkookai/IntermediateSwiftUI)
1. `ButtonStyle` - many tricks with Gradient/Overlay/Stroke/StrokeBorder/Opacity
2. `ButtonStyle with Animation` - Using Protocol (Now can use Property wrapper inside ButtonStyle)
3. `PrimitiveButtonStyle` - Can control looks/feels like ButtonStyle with full control on action via configuration.trigger()
4. `ToggleStyle` with/without Animation
5. `ProgressViewStyle` with/without Animation
6. `LabelStyle` with/without Animation
7. Custom view with `HorizontalSizeClass` - Compact -> TabView, Regular -> NavigationSplitView
8. `alert`,`confirmationDialog`,`contextMenu`,`Menu`

### [CreatingPropertyWrapper](https://github.com/superkookai/CreatingPropertyWrapper) 
- Using `@propertyWrapper` and `DynamicProperty`

### [PerformanceSandbox](https://github.com/superkookai/PerformanceSandbox)
1. `Debouncer` any types with `Combine/ObservableObject` (can do Binding)
2. `DebouncedObservedObject` - Debouncing ObservableObject with Combine and using @propertyWrapper @dynamicMemberLookup for clean code on call site
3. SwiftUI Performace of ObservableObject using `EnvironmentObject/EnvironmentKey`, no @StateObject
4. SwiftUI Performace of `@Observable` object using `Environment` (same with using EnvironmentKey)
5. `LazySequence on Array` - which some operations, such as map and filter, are implemented lazily

### [LiveScribe](https://github.com/superkookai/LiveScribe)
- `TDD` for `UI Test` and `Unit Test` + Using `Swift Markdown package` to convert markdown to HTML 

### [Theremix](https://github.com/superkookai/Theremix)
- `AudioKit`, `Gesture`, `Canvas` to create Theremin 

### [SpriteViewInIOS](https://github.com/superkookai/SpriteViewInIOS)
- `SpriteView` add `SpriteKit scence in SwiftUI` 

- **PocketHocky** HWS+ Learn `SpriteKit` a lot [PocketHocky](https://github.com/superkookai/PocketHocky)

### [QRMe](https://github.com/superkookai/QRMe)
- Create `QR code image` and get/set properties [access(keyPath:) and withMutation(keyPath:)] inside @Obsevable class 

### [DesignPatterns](https://github.com/superkookai/DesignPatterns)
1. extension
2. Enumuration/Iterator
3. `KeyPath`, Key-Value-Observer (UIKit/AppKit), Using KeyPath to make Identifiable
4. `NotificationCenter` - addObserver, post, synchronous by default, asynchronous using NotificationQueue, add data with UserInfo/Object, filter sender with object
5. `Protocol` and `Protocol extension`

### [SmartBreakPoints](https://github.com/superkookai/SmarterBreakPoints)
- Talking about break points for `debugging in Xcode` 

### [CanvasTechniques](https://github.com/superkookai/CanvasTechniques)
- `Canvas` - Layers, Attach custom symbols, Multiple contexts, Multiple filters, with TimelineView, Managing environment, Pre-resolved graphics, Hatch back to CoreGraphics. 

### [Fireworks](https://github.com/superkookai/Fireworks)
- Timeline+Canvas+ParticleSystem 

### [AutoTranslate](https://github.com/superkookai/AutoTranslate)
- `Translation framework` and export to `.xcstrings` 

### [SpaceshipOperator](https://github.com/superkookai/SpaceShipOperator)
- Swift `custom operator` with `ComparisonResult` enum 

### [Quartet](https://github.com/superkookai/Quartet)
Imitate Apple News game 
1. `Decode [[String]]`
2. `String(contentOf:)` read text file to String
3. Use `.hidden` to be a placeholder space for the view
4. Use `background Rectangle` and `offset(y:)` to create `3D like` view
5. Use `ZStack` to make view `sliding transition`

### [Trixel](https://github.com/superkookai/Trixel)
- Set Game Imitate  => `LazyVGrid`, `containerRelativeFrame`, `transition`, game algorithm (eg. Array, Set, Array functions), add `.id` to Button `make transition smoothly`

### [AnimationExplorer](https://github.com/superkookai/AnimationExplorer)
- Imitate `TimingCurve` website  => `Swift Charts`, `UnitCurve.bezier`, `@ChartContentBuilder`, `series`, `overlay is the same size the view it use`, `GeometryReader`, `Alignment`, `scrollBounceBehavior(.basedOnSize)`

### [ConcurrencyLessons](https://github.com/superkookai/ConcurrencyLessons)
- HWS+ Level 5 `Concurrency` 

### [URLWatcher](https://github.com/superkookai/TryTransactionAPICombine)
- URLWatcher with `AsyncSequence/AsyncIteratorProtocol` => `Use it to sync data when some place changed, another place also update to the changed`, `Chat App` (TransactionAPI is FastAPI)  

### [ScrollSample](https://github.com/superkookai/ScrollSampler)
- `scrollTransition modifier` explain and `@Sendable transition closure` cannot capture MainActor-isolated (it is non isolated) in the closure need to do some work around, because @State cannot Sendable to the closure. (See ChatGPT pin) And using `KeyPath` and `func callAsFunction` 

### [Wanted](https://github.com/superkookai/Wanted)
- `ImageRenderer`, `render.scale`, `frame modifier` with large image, `custom font`, `tracking`, `shadow` white color, `PhotosPicker`, `listRowInsets(EdgeInsets())`, `listSectionSpacing(.compact)`, `scrollDismissesKeyboard(.interactively)`, `onChange(of:)` array, `ShareLink`, `SharePreview`, `Privacy - Photo Library Additions Usage Description` 

### [PhotoFinish](https://github.com/superkookai/PhotoFinish)
- `LazyVGrid`,`DragGesture`,`Algorithm`,`PhotosPicker`,`PhotosPickerItem+Data+UIImage+Image`,`UIImage>CGImage>cropping(to:)`,`NavigationLink`,`navigationDestionation(for:destination:)`,`max`,`min`,`clamped value inside the range` 

### [KanaQuest](https://github.com/superkookai/KanaQuest)
- Japanese Word Game, `Algorithm`,`.transition(.push(from: .trailing)) come with .id(currentPosition)`,`Spacer().frame(maxHeight: 40)`,`Grid and GridRow`,`.contentTransition(.numericText())`,`.font(.title.monospacedDigit())` 

### UnwrapLive2024 VisionOS
1. [WildGuard](https://github.com/superkookai/wildguard) Turn iPad app to VisionOS/macOS => `VisionOS on GlassEffect`,`#if os()`,`frame`,`fixedSize`,`containerRelativeFrame`,`buttonBorderShape`,`Button v onTapGesture in VisionOS is very different`,`WindowGroup(for:)`,`defaultSize`,`@Environment(\.openWindow) var openWindow`,`@Environment(\.openURL) var openURL`,`ToolbarItemGroup(placement: .bottomOrnament)`,`.ornament(attachmentAnchor: .scene(.top))`, 3D model with `RealityView`,`.defaultSize(width: 1, height: 1, depth: 0.5, in: .meters)`,`.windowStyle(.volumetric)`, Interacting with 3D model using,`rotation3DEffect`,`gesture`,`VideoPlayerComponent with AVKit`, make video be material using `VideoMaterial`,using SwiftUI view with `attachments closure`,make RealityView update with `update closure`,`ImmersiveSpace`,`@Environment(\.openImmersiveSpace) var openImmersiveSpace`,`@Environment(\.dismissImmersiveSpace) var dismissImmersiveSpace`
2. [Sandbox](https://github.com/superkookai/Sandbox) - Using Reality Composer Pro with SwiftUI VisionOS project

### HWS+Live23
1. [PhaseAnimatorAndVisualEffect](https://github.com/superkookai/PhaseAnimatorAndVisualEffect) => `phaseAnimator`, `phaseAnimator with animation closure`, `phaseAnimator with trigger`, `ToolbarItem => sharedBackgroundVisibility`, `visualEffect => effect with proxy`, `proxy.frame(in:)`, `global means coordinate of that view compare to global (screen)`, `local means coordinate on that view`
2. [Swift5.9](https://github.com/superkookai/Swift59) - `if` and `switch` expression, `AsyncStream.makeStream(of:)` 
3. **FreeStandingMacros** Example with `SymbolValidator using NSImage` then add macros SPM to project. [SymbolValidator](https://github.com/superkookai/SymbolValidator), [MacroTest](https://github.com/superkookai/MacroTest), refer to this [PracticalMacros](https://github.com/superkookai/PracticalMacros) for `FreeStandingMacro` and `AttachedMacro`
4. [SanboxSwiftUI17](https://github.com/superkookai/SandBoxSwiftUI17) - `ContentUnavailable`, `ScrollView`, `scrollTargetBehavior`, `scrollTargetLayout`, `contentMargins`, `containerRelativeFrame`, `scrollTransition`, `scrollIndicatorsFlash(onAppear:)`, `scrollIndicatorsFlash(trigger:)`, `sensoryFeedback`, `symbolEffect`, `contentTransition`, `symbolRenderingMode`, `symbolEffect work on ToolbarItem` 

### [Beatit](https://github.com/superkookai/Beatit)
- `MusicUnderstanding`, `Timeline(.animation(paused:))`, `Canvas`, `fileImporter`, `@FocusState`, `focusable`, `focused`, `focusEffectDisabled`, `onKeyPress`, `NSEvent.addLocalMonitorForEvents(matching:)`, `url.startAccessingSecurityScopedResource()`, `url.stopAccessingSecurityScopedResource()`, `AVURLAsset`, `AVAudioPlayer`, `monospacedDigit` 

### [Presently](https://github.com/superkookai/Presently)
- Select Contacts and make Notifications

### [GameNight](https://github.com/superkookai/GameNight)
- SwiftData, CoreSpotlight, AppIntents, and Siri AI (iOS27.3)
- CoreSpotlight => IndexedEntity, EntityQuery, SnippetRepresentableEntity
- AppIntents => @AppIntent(.tool), @AppEntity(.generable), .appEntityIdentifier
- SwiftData => Shared ModelContainer using `static` (Own by App)
- Siri Metadata Analyzer
- Skills Bundle

### [LetItSnow](https://github.com/superkookai/LetItSnow)
- Canva with symbol tag, why copy context, context actions order matter
- TimelineView to make Canva render over time
- How to make snow in Models => make each drop model => make array of drops model => update drops over time (call update function in TimelineView/Canva) 
- macOS MenuBarExtra, NSWindow (many propeties to explore), NSHostingView making SwiftUI view to AppKit, track mouse location with NSEvent.mouseLocation
- Adapt to iOS from mouse location to DragGesture location value

[Back TOC](#table-of-content)

## Navigation, Error Handling, Searching
### [GlobalErrorHandling](https://github.com/superkookai/GlobalErrorHandling)
- Set ShowErrorAction to `EnvironmentKey` then make it show error globally via overlay or sheet.

### Navigation in SwiftUI
1. Basic Navigation [LearnNavigation-Basic](https://github.com/superkookai/LearnNavigation-Basic)
2. Programmatic Navigation with Routing (enum) [LearnNavigation-enum](https://github.com/superkookai/LearnNavigation-enum)
3. Programmatic Navigation with Routing (Global Environment) [LearnNavigation-global-env](https://github.com/superkookai/LearnNavigation-global-env)
4. Programmatic Navigation with Routing (EnvironmentKey) [LearnNavigation-global-env-key](https://github.com/superkookai/LearnNavigation-global-env-key)
5. Programmatic TabView and Navigation with Routing [LearnNavigation-tab-nav](https://github.com/superkookai/LearnNavigation-tab-nav)

### [SearchablePlus](https://github.com/superkookai/SearchablePlusDemo)
- `searchable`,tokens,searchSuggestions,searchCompletion,searchScopes,searchToolbarBehavior,matches function in Model,Dictionary(grouping:by:) 
### [AlertNConfirmation](https://github.com/superkookai/AlertsNConfirmation-StarterProject)
- Stewart Lynch iOS27 `Alert` and `ConfirmationDialog` 

### [CustomTabView](https://github.com/superkookai/EnumTabViews-CustomTabBars-EnumTabViewsComplete)
 Stewart Lynch
 
### [ToolbarTabBar](https://github.com/superkookai/ToolbarTabBar)
Stewart Lynch 
- ToolbarTabBar for OS27

### [CustomBinding](https://github.com/superkookai/CustomBindings-starterProject)
Stewart Lynch
- Custom `Binding` with Optional Value 

### [NavigationTransitioniOS27](https://github.com/superkookai/NavigationTransitionsiOS27)
Stewart Lynch
- Automatic => Normally slide left to right
- Zoom => using `.matchedTransitionSource(id: destination.id, in: transitionNamespace)` with `.navigationTransition(.zoom(sourceID: destination.id, in: transitionNamespace))`
- Sheet/FullscreenCover => Normally slide up
- Sheet/FullscreenCover Crossfade => using `.navigationTransition(.crossFade)`
- Sheet/FullscreenCover can use `.presentationDetents()`, `.presentationBackground()` and others
- FullscreenCover + Crossfade + .presentationBackground() => Can create custom Alert another way from using `.ovelay
 
[Back TOC](#table-of-content)

## My Own Projects and trying
### [PiggySpending](https://github.com/superkookai/PiggySpending)
- SwiftUI/SwiftData/Notification/GeminiAI/Custom alert/Custom fullScreenCover/Global Alert/Custom Chart/Chart frameworks/etc.

### [Piggy](https://github.com/superkookai/Piggy)
- SwiftUI with `Firebase(Auth,Firestore,Storage)`/`Notification`/`Real time Chat`/etc. (Made before PiggySpending)

### [AIPlaybookMe](https://github.com/superkookai/AIPlaybookMe)
- This is trying AI from Swift AI Playbook of Pual Hudson

### [KNetworking](https://github.com/superkookai/KNetworking)
- `Swift Package Library` [by myself] for `Networking with REST API` Using Endpoint, URLRequest, URLSession, Generic, Decoding/Encoding, GET/POST/PUT/DELETE 

### [CameraFromAV](https://github.com/superkookai/CameraFromAV)

### AppleMusicLikeDetailView
- [AppleMusicLikeDetailView](https://github.com/superkookai/AppleMusicLikeDetailView) `Extract color from image` to use as background color or `Using image blur` as the background => or [ReusableArtworkBackgroundWithCache](https://github.com/superkookai/ReusableArtworkBackgroundWithCache) with `actor` to `cache` background
 
### [TryFromBlogs](https://github.com/superkookai/TryFromBlogs)
- Custom Container API `ForEach(subviews:content:)`, `Group(subviews:transform:)`, `ForEach(sections:content:)`
- Scroll-driven effects `scrollTransition(_:axis:transition:)`, `visualEffect(_:)`, `onScrollGeometryChange(for:of:action:)`, `onScrollVisibilityChange(threshold:_:)`
- SwiftUI Way Note (see SwiftUIWay.md)
- Adaptive Layout with `containerRelativeFrame`
- Response to Geometry Change using `onGeometryChange(for:of:action:)` and using `horizontalSizeClass` environment, both trigger difference layouts in AdaptiveView (using AnyLayout inside AdaptiveView to avoid structure if/else)
- Custom Binding with `subscript get-set`. Binding closure (get-set) => SwiftUI need to create new Binding closure every time the body re-evaluating.
- Adding CardScanView using VisionKit `VNDocumentCameraViewController` to scan Name card edge-to-edge, and can scan multiple cards in batch. Also add select Scan in Landscape/Protrait. And this section also have `LockOrientation.md` and `NormalizeToLandcape.md` -- (This section created by Gemini Neon)
- PhotoCardImporter using `DetectDocumentSegmentationRequest` from Vision framework to detect edge-to-edge from photos. Also have manual rotate button.
- FoundationModels from SwiftAIPlaybook (HWS)

[Back TOC](#table-of-content)

## Others

### [AppleWalletAnimation](https://github.com/superkookai/AppleWalletCardAnimation)
- KavSoft `onGeometryChange`, `onScrollGeometryChange`, `visualEffect`, `capture list of Values in Sendable Closure`, `sheet` presentations.

### [KeyChainSwiftUI](https://github.com/superkookai/KeyChainSwiftUI)
- Noah using `KeyChain` in SwiftUI (created @propertywrapper)

### [HorizontalScrollCalendar](https://github.com/superkookai/HorizontalScrollCalendar)

### [BlossomMovie](https://github.com/superkookai/BlossomMovie)
From Freecodecamp
- SwiftUI with MovieAPI, `NavigationPath`, `YouTubePlayerKit`, `Search Youtube with Google API`

### [HotCoffee](https://github.com/superkookai/HotCoffeeMV-GlobalStore)
- Showing how to do Global store (`@Obsevable` inject to `Environment/Environment key`), using HTTPClient and MockHTTPClient by using `Protocol`

### [MovieApp](https://github.com/superkookai/MoviesApp)
- Using Closures in Child view to pass actions from Parent view

### [Honeymoon](https://github.com/superkookai/Honeymoon)
- `Deck of cards` with Gesture/Animation/Transition/Sound/Haptics/ViewModifier 

### UIKitWithSwiftUI
1. [UIKit with SwiftUI using UIHostingController](https://github.com/superkookai/UIKitwithSwiftUI)
2. [UIKIt with SwiftUI using UIHostingController with Observable object to pass value](https://github.com/superkookai/UIKitwithSwiftUI-pass-value)
3. [Embed UIKit to SwiftUI with UIViewRepresentable](https://github.com/superkookai/UIKitwithSwiftUI-uikit-to-swiftui)
4. [UIKit with delegate in SwiftUI using UIViewRepresentable](https://github.com/superkookai/UIKitwithSwiftUI-uikit-delegate)
5. [SwiftUI view in UIKit UITableViewCell using UIHostingConfiguration](https://github.com/superkookai/UIKitwithSwiftUI-Swiftui-UITableViewCell)
6. [UIKit Preview using UIViewControllerRepresentable](https://github.com/superkookai/UIKitwithSwiftUI-uikit-preview)

[Back TOC](#table-of-content)

## Python FastAPI and AI

### [MoneyTransactionsFastAPI](https://github.com/superkookai/MoneyTransactionsFastAPI)
- FastAPI => `auth`, `routers`, `database Sqlalchemy with Sqlite, Postgres, MySQL`, `Encryption` 

### [GeminiFlashSmart](https://github.com/superkookai/GeminiFlashSmart) 
- Call Gemini API with FastAPI use **FlashSmartX** to be client (iOS) 

### [BMI Calculator](https://superkookai.github.io/bmi-calculator/)
- Create Github Pages with Gemini Canvas

[Back TOC](#table-of-content)
