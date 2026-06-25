# StylishBottomBar — Flutter Widget Presentation by Nkem Vincent Nweke

An animated, customizable bottom navigation bar package for Flutter that replaces the standard `BottomNavigationBar` with multiple built-in animation styles and embedded FAB support.

**Package:** [stylish_bottom_bar ^1.1.1](https://pub.dev/packages/stylish_bottom_bar)

---

## Run Instructions

```bash
flutter pub get
flutter run
```

Tested on Flutter on Android and Linux desktop emulator.

---

## The Three Attributes

### 1. `barAnimation` (BarAnimation enum)
Passed to `AnimatedBarOptions`, this single property controls the entire animation style of the selected tab. Swapping it requires changing **one line** — no custom `AnimationController` needed. See the five styles demonstrated below.

### 2. `iconStyle` (IconStyle enum)
Controls how the icon behaves when a tab is selected. `IconStyle.animated` makes the icon transition smoothly to the `selectedIcon`; `IconStyle.simple` swaps without animation; `IconStyle.Default` uses the package default. Paired with `selectedIcon` on each `BottomBarItem`, this determines the visual polish of each tap.

### 3. `fabLocation` (StylishBarFabLocation enum)
Docks a `FloatingActionButton` directly into the navigation bar with a notch cutout. Set to `.center` or `.end` on the `StylishBottomBar`, and match with `FloatingActionButtonLocation.centerDocked` / `.endDocked` on the `Scaffold`. This removes the need for a separate FAB overlay.

---

## Animation Styles

| blink | drop |
|:---:|:---:|
| ![blink](screenshots/blink.png) | ![drop](screenshots/drop.png) |
| **blink** — icon fades in with a color fill | **drop** — icon drops down into position |

| fade | liquid |
|:---:|:---:|
| ![fade](screenshots/fade.png) | ![liquid](screenshots/liquid.png) |
| **fade** — smooth opacity transition | **liquid** — ink bubble fills behind icon |

| transform3D |
|:---:|
| ![transform3D](screenshots/transform3D.png) |
| **transform3D** — icon scales and morphs when selected |

---

## Source

Package by [Samrat Saha](https://pub.dev/packages/stylish_bottom_bar) on pub.dev.
