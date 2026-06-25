# StylishBottomBar 
## Flutter Widget Presentation by Nkem Vincent Nweke
**Email:** [n.nweke@alustudent.com](n.nweke@alustudent.com)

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
| <img width="524" height="768" alt="image" src="https://github.com/user-attachments/assets/b107e13a-8bcd-457c-b344-68efb2795a3a" /> | <img width="524" height="768" alt="image" src="https://github.com/user-attachments/assets/127a3922-5aaa-461a-a2cf-aed1978d2672" /> |
| **blink** - icon fades in with a color fill | **drop** - icon drops down into position |

| fade | liquid |
|:---:|:---:|
| <img width="524" height="768" alt="image" src="https://github.com/user-attachments/assets/829ace80-2e0b-45ac-9ce4-8fbce5cbd9fe" /> | <img width="524" height="768" alt="image" src="https://github.com/user-attachments/assets/cbd36928-70db-4583-a278-7383fd2d6447" />
 |
| **fade** - smooth opacity transition | **liquid** - ink bubble fills behind icon |

| transform3D |
|:---:|
| <img width="524" height="768" alt="image" src="https://github.com/user-attachments/assets/f0208755-164e-459a-89e3-7597cf75f9c2" /> |
| **transform3D** - icon scales and morphs when selected |

---

## Source

Package by [Samrat Saha](https://pub.dev/packages/stylish_bottom_bar) on pub.dev.

## Thank you!!!
