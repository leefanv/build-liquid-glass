# Liquid Glass in SwiftUI (and the UIKit names)

APIs checked against Apple's documentation on 2026-12-17. The iOS 26 snippets here type-check with Xcode 26.2 (iOS 26.2 SDK). iOS 27 APIs are marked and were checked against the documentation only.

## Start from the system

Standard components get Liquid Glass automatically when the app is built with the iOS 26 SDK or later: tab bars, toolbars and navigation bars, sheets, popovers, menus, search fields, and the knobs of sliders and toggles while they are touched. Build with those first. The glass APIs below are for your own controls.

Custom backgrounds on tab bars, toolbars and split views can cover the system glass and the scroll edge effect. Remove them (`.toolbarBackground`, custom `UINavigationBarAppearance` backgrounds) before adding glass of your own.

## The API

| API | Since | What it does |
|---|---|---|
| `glassEffect(_ glass: Glass = .regular, in shape: some Shape = DefaultGlassEffectShape())` | 26.0 | Draws the material behind a view. The default shape is a capsule. |
| `Glass.regular`, `.clear`, `.identity` | 26.0 | Regular blurs and adjusts luminosity (use it for text). Clear is highly translucent, for controls over photos and video. Identity draws no glass. |
| `.tint(_:)`, `.interactive(_:)` on `Glass` | 26.0 | Return modified copies. `interactive()` adds the press response that glass buttons have. |
| `GlassEffectContainer(spacing:content:)` | 26.0 | Renders several glass shapes together so they can merge and morph. Shapes closer than `spacing` start to blend. |
| `glassEffectID(_:in:)` | 26.0 | Ties a glass shape to an identity in a `@Namespace` for morphing during animated changes. |
| `glassEffectUnion(id:namespace:)` | 26.0 | Merges shapes with the same ID into one piece of glass at rest. |
| `glassEffectTransition(_:)` | 26.0 | `.matchedGeometry` (default), `.materialize` or `.identity` for glass that appears or disappears. |
| `.buttonStyle(.glass)`, `.buttonStyle(.glassProminent)` | 26.0 | Glass button styles, comparable to `.bordered` and `.borderedProminent`. The `GlassButtonStyle(_:)` initializer that takes a `Glass` value is iOS 26.1. |
| `ToolbarSpacer(_:placement:)` | 26.0 (not tvOS/watchOS) | Breaks toolbar items into separate glass groups, fixed or flexible. |
| `sharedBackgroundVisibility(_:)` on toolbar content | 26.0 (not tvOS/watchOS) | `.hidden` takes an item out of the shared glass group. |
| `scrollEdgeEffectStyle(_:for:)` | 26.0 | Configures the scroll edge effect that keeps bar content legible over scrolling content. |
| `backgroundExtensionEffect()` | 26.0 | Mirrors and blurs a view into the area under a sidebar or inspector. |
| `tabBarMinimizeBehavior(_:)` | iOS 26.0 | `.automatic`, `.never`, `.onScrollDown`, `.onScrollUp`. |
| `tabViewBottomAccessory(content:)` | iOS 26.0 | Accessory above the tab bar (Music's mini player). `isEnabled:` variant is iOS 26.1. |
| `Tab(role: .search)` | iOS 18.0 | On iOS 26 it sits on its own piece of glass at the trailing end. |
| `TabRole.prominent` | 27.0 | One prominent tab, placed in a separate trailing position. |
| `visibilityPriority(_:)` on toolbar content | iOS 27.0, macOS 26.1 | Keeps important toolbar items visible as space shrinks. |
| `ToolbarOverflowMenu` | iOS 27.0 | Sends secondary toolbar actions straight to the overflow menu. |
| `EnvironmentValues.accessibilityReduceTransparency` | iOS 13.0 | True when Reduce Transparency is on. |

`glassEffect` and the container are listed for iOS, iPadOS, Mac Catalyst, macOS, tvOS and watchOS 26.0. visionOS uses its own system glass for windows and is not on that list.

## Basic use and modifier order

```swift
Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect()

Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect(in: .rect(cornerRadius: 16))

Label("Share", systemImage: "square.and.arrow.up")
    .padding()
    .glassEffect(.regular.tint(.orange).interactive())
```

Apply `glassEffect` after padding, frame and other modifiers that change how the view looks. It captures the view as it is at that point, and the glass fills those bounds.

## Containers, morphing and unions

```swift
struct EditTools: View {
    @State private var isExpanded = false
    @Namespace private var glassNamespace

    var body: some View {
        GlassEffectContainer(spacing: 20) {
            HStack(spacing: 20) {
                Button {
                    withAnimation { isExpanded.toggle() }
                } label: {
                    Image(systemName: "pencil")
                        .font(.system(size: 24))
                        .frame(width: 56, height: 56)
                }
                .buttonStyle(.plain)
                .glassEffect(.regular.interactive())
                .glassEffectID("pencil", in: glassNamespace)

                if isExpanded {
                    Image(systemName: "eraser.fill")
                        .font(.system(size: 24))
                        .frame(width: 56, height: 56)
                        .glassEffect()
                        .glassEffectID("eraser", in: glassNamespace)
                }
            }
        }
    }
}
```

- Morphing only happens during animated changes, so wrap the state change in `withAnimation`.
- A new shape within the container's spacing of an existing one grows out of it (`.matchedGeometry`). For shapes that appear farther away, Apple recommends `.glassEffectTransition(.materialize)`.
- If the container's spacing is larger than the stack's spacing, the shapes look joined even at rest.

Merge separate views into one piece of glass all the time:

```swift
@Namespace private var namespace
let symbols = ["cloud.bolt.rain.fill", "sun.rain.fill", "moon.stars.fill", "moon.fill"]

var body: some View {
    GlassEffectContainer(spacing: 20) {
        HStack(spacing: 20) {
            ForEach(symbols.indices, id: \.self) { index in
                Image(systemName: symbols[index])
                    .frame(width: 80, height: 80)
                    .font(.system(size: 36))
                    .glassEffect()
                    .glassEffectUnion(id: index < 2 ? "weather" : "night", namespace: namespace)
            }
        }
    }
}
```

## Buttons

```swift
Button("Cancel") { dismiss() }
    .buttonStyle(.glass)

Button("Save") { save() }
    .buttonStyle(.glassProminent)
```

One prominent button per group. When several glass buttons sit together, put them in one `GlassEffectContainer`.

## Toolbars

Use the system toolbar. Items in the same group share one piece of glass; `ToolbarSpacer` splits groups, and `sharedBackgroundVisibility(.hidden)` gives one item its own glass.

```swift
struct DocumentView: View {
    var body: some View {
        NavigationStack {
            ScrollView { DocumentBody() }
                .navigationTitle("Draft")
                .toolbar {
                    ToolbarItemGroup(placement: .topBarTrailing) {
                        Button("Undo", systemImage: "arrow.uturn.backward") {}
                        Button("Redo", systemImage: "arrow.uturn.forward") {}
                    }
                    ToolbarSpacer(.fixed, placement: .topBarTrailing)
                    ToolbarItem(placement: .topBarTrailing) {
                        Button("Done", systemImage: "checkmark") {}
                            .buttonStyle(.glassProminent)
                    }
                    ToolbarItemGroup(placement: .bottomBar) {
                        Button("Bold", systemImage: "bold") {}
                        Button("Italic", systemImage: "italic") {}
                        Spacer()
                        Button("Share", systemImage: "square.and.arrow.up") {}
                    }
                }
        }
    }
}
```

HIG toolbar rules (checked 2026-12-17):

- Group items by function and keep the number of groups small. Navigation and critical actions (Done, Close, Save) get their own familiar group.
- Give the one main action (Done, Submit) the prominent style, at the trailing end.
- Use the standard Back and Close symbols, not buttons labeled "Back" or "Close". Keep the title short (about 15 characters).
- Make the corners of custom items concentric with the bar.
- Let the scroll edge effect keep the bar legible; don't paint a solid bar background.

On iOS 27, add `visibilityPriority(_:)` and `ToolbarOverflowMenu` behind `if #available(iOS 27.0, *)` when the deployment target is lower.

Build a custom floating toolbar only when the system bar can't do the job, for example when a panel of sliders has to open attached to the bar, or the tools sit inside a canvas or map. A `.bottomBar` group already gets glass on iOS 26 and the standard bar on iOS 18 with no fallback code, so making older versions match iOS 26 is no reason to go custom.

A custom floating toolbar is one capsule of glass with plain buttons on it:

```swift
GlassEffectContainer {
    HStack(spacing: 4) {
        ForEach(tools) { tool in
            Button { selected = tool } label: {
                Image(systemName: tool.symbol)
                    .frame(width: 44, height: 44)
            }
            .buttonStyle(.plain)
            .foregroundStyle(selected == tool ? Color.accentColor : .primary)
        }
    }
    .padding(.horizontal, 6)
    .glassEffect(.regular.interactive())
}
```

Keep hit targets at least 44 by 44 points. Tint the selected tool's symbol, not the whole bar.

## Tab bars

```swift
TabView {
    Tab("Home", systemImage: "house.fill") {
        NavigationStack { HomeView() }
    }
    Tab("Library", systemImage: "square.stack.fill") {
        NavigationStack { LibraryView() }
    }
    Tab(role: .search) {
        NavigationStack { SearchResults() }
    }
}
.searchable(text: $query)
.tabBarMinimizeBehavior(.onScrollDown)
.tabViewBottomAccessory {
    MiniPlayer() // read \.tabViewBottomAccessoryPlacement: .expanded or .inline
}
```

Tabs are for moving between sections, not for actions. Keep the bar visible as people go deeper, use single-word labels and filled SF Symbols, and keep it monochrome over colorful content. Don't hide or disable a tab whose section is empty; explain inside it why nothing is there.

## Cards and content

Cards in a list are content: give them a standard material, not glass.

```swift
.background(.regularMaterial, in: .rect(cornerRadius: 20))
```

A single card floating over a bright photo can be clear glass with a 35% black dimming layer on the photo, the amount the HIG suggests:

```swift
ZStack(alignment: .bottom) {
    Image("zermatt")
        .resizable()
        .scaledToFill()
        .overlay(.black.opacity(0.35))
        .ignoresSafeArea()
    VStack(alignment: .leading, spacing: 6) {
        Text("Zermatt, Switzerland").font(.title2.bold())
        Text("High altitude, reliable snow").font(.subheadline)
    }
    .foregroundStyle(.white)
    .padding(20)
    .frame(maxWidth: .infinity, alignment: .leading)
    .glassEffect(.clear, in: .rect(cornerRadius: 28))
    .padding()
}
```

## Availability fallback (iOS 18 and earlier)

```swift
extension View {
    @ViewBuilder
    func glassOrMaterial<S: Shape>(in shape: S) -> some View {
        if #available(iOS 26.0, *) {
            self.glassEffect(.regular, in: shape)
        } else {
            self.background(.ultraThinMaterial, in: shape)
        }
    }

    @ViewBuilder
    func glassButtonStyleIfAvailable() -> some View {
        if #available(iOS 26.0, *) {
            self.buttonStyle(.glass)
        } else {
            self.buttonStyle(.bordered)
        }
    }
}
```

Add `macOS 26.0`, `watchOS 26.0` and so on to `#available` for multiplatform targets. Morphing has no material equivalent; on older systems let views appear without it.

## Reduce Transparency and the iOS 27 slider

Apple's guidance for `accessibilityReduceTransparency`: when it is true, UI backgrounds "should not be semi-transparent; they should be opaque." System glass handles it. For custom glass:

```swift
@Environment(\.accessibilityReduceTransparency) private var reduceTransparency

var body: some View {
    content
        .padding()
        .modifier(GlassOrSolid(solid: reduceTransparency))
}

struct GlassOrSolid: ViewModifier {
    let solid: Bool
    func body(content: Content) -> some View {
        if solid {
            content.background(Color(.secondarySystemBackground), in: .capsule)
        } else {
            content.glassEffect()
        }
    }
}
```

iOS 27 adds a Liquid Glass slider (Settings > Appearance > Liquid Glass) from "ultraclear" to "fully tinted". Apps using the system material follow it without code changes. Test custom elements at both ends of the slider, with Reduce Transparency, with Increase Contrast and in dark mode. Text that only works at the clearest setting fails for someone.

Building with the iOS 27, iPadOS 27, macOS 27 or tvOS 27 SDK ignores the `UIDesignRequiresCompatibility` Info.plist key. With the iOS 26 SDK, setting it to YES still runs the app in compatibility mode.

## Performance

- Many glass effects outside containers, or too many containers, cost rendering time. Limit the number of glass effects on screen and group neighbors in one container.
- Don't stack glass on glass. A glass button on a glass card should become a plain button on that card.

## UIKit names

| SwiftUI | UIKit |
|---|---|
| `glassEffect` | `UIVisualEffectView` with `UIGlassEffect` (iOS 26.0) |
| `GlassEffectContainer` | `UIGlassContainerEffect` (iOS 26.0) |
| `sharedBackgroundVisibility(.hidden)` | `UIBarButtonItem.hidesSharedBackground` (iOS 26.0) |
| `tabBarMinimizeBehavior` | `UITabBarController.tabBarMinimizeBehavior` |
| `tabViewBottomAccessory` | `UITabBarController.bottomAccessory` (`UITabAccessory`), `setBottomAccessory(_:animated:)` |

## Sources

- Apple: `glassEffect(_:in:)`, `Glass`, `GlassEffectContainer`, `glassEffectID(_:in:)`, `glassEffectUnion(id:namespace:)`, `GlassEffectTransition`, glass button styles, `ToolbarSpacer`, `sharedBackgroundVisibility(_:)`, `scrollEdgeEffectStyle(_:for:)`, `backgroundExtensionEffect()`, `TabRole.prominent`, `visibilityPriority(_:)`, `ToolbarOverflowMenu`, `accessibilityReduceTransparency`: https://developer.apple.com/documentation/swiftui
- Apple, SwiftUI updates (June 2025, June 2026, September 2026): https://developer.apple.com/documentation/updates/swiftui
- Apple, "Applying Liquid Glass to custom views": https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views
- Apple, "Adopting Liquid Glass": https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass
- Apple, `UIDesignRequiresCompatibility`: https://developer.apple.com/documentation/bundleresources/information-property-list/uidesignrequirescompatibility
- Apple HIG, Materials, Toolbars, Tab bars: https://developer.apple.com/design/human-interface-guidelines/materials
- Apple UIKit: `UIGlassEffect`, `UIGlassContainerEffect`, `UIBarButtonItem.hidesSharedBackground`: https://developer.apple.com/documentation/uikit
- Liquid Glass Design, "SwiftUI Liquid Glass": https://liquidglassdesign.com/blog/swiftui-liquid-glass
- Liquid Glass Design, "Liquid Glass tab bar and navigation bar": https://liquidglassdesign.com/blog/liquid-glass-tab-bar
- Liquid Glass Design, "Liquid Glass card design": https://liquidglassdesign.com/blog/liquid-glass-card
- Liquid Glass Design, "Liquid Glass accessibility": https://liquidglassdesign.com/blog/liquid-glass-accessibility
