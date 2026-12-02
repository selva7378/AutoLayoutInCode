# AutoLayoutInCode 📐

A programmatic UIKit Auto Layout showcase built with **UIKit** and **NSLayoutAnchor** as part of Paul Hudson's **100 Days of Swift** (Project 6).

AutoLayoutInCode builds five full-width, proportionally sized labels entirely in Swift code—demonstrating `translatesAutoresizingMaskIntoConstraints = false`, Visual Format Language (VFL) concepts, `safeAreaLayoutGuide` pinning, and dynamic `heightAnchor` scaling across orientations.

---

## 📱 Preview

<p align="center">
  <img src="screenshots/screenshot.png" alt="AutoLayoutInCode App Screenshot" width="300" />
</p>

---

## ✨ Features & Challenges Completed

- **Programmatic Auto Layout (`NSLayoutAnchor`)**: Creates and constrains five color-coded `UILabel` subviews in code with `translatesAutoresizingMaskIntoConstraints = false`.
- **Challenge 1 — `leadingAnchor` & `trailingAnchor`**:
  - Replaced `widthAnchor` constraints with explicit `leadingAnchor` and `trailingAnchor` edge pinning.
- **Challenge 2 — Safe Area Layout Guide**:
  - Pinned leading, trailing, and top constraints to `view.safeAreaLayoutGuide` so labels stay clear of the Dynamic Island, notch, and Home indicator in both portrait and landscape orientations.
- **Challenge 3 — Proportional 1/5th Height**:
  - Constrained each label's `heightAnchor` to `view.safeAreaLayoutGuide.heightAnchor` with `multiplier: 0.2` and `constant: -10` to account for `10pt` vertical spacing between stacked labels.

---

## 🛠 Tech Stack & Concepts

- **Language:** Swift 5
- **Framework:** UIKit
- **Key Concepts:**
  - `translatesAutoresizingMaskIntoConstraints = false`
  - `NSLayoutAnchor` (`leadingAnchor`, `trailingAnchor`, `topAnchor`, `bottomAnchor`, `heightAnchor`)
  - `view.safeAreaLayoutGuide`
  - Layout multipliers and negative spacing constants
  - Visual Format Language (VFL) fundamentals

---

## 🚀 Getting Started

### Prerequisites

- macOS with Xcode installed
- iOS Simulator or physical iOS device

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/selva7378/AutoLayoutInCode.git
   cd AutoLayoutInCode
   ```

2. **Open the project in Xcode:**
   ```bash
   open AutoLayoutInCode.xcodeproj
   ```

3. **Run the App:**
   - Select your target simulator or connected iOS device in Xcode.
   - Press `Cmd + R` to build and run (`Cmd + Left` / `Cmd + Right` in Simulator to test landscape).

---

## 📂 Project Structure

```text
AutoLayoutInCode/
├── AutoLayoutInCode.xcodeproj     # Xcode project configuration
├── AutoLayoutInCode/              # Source files
│   ├── AppDelegate.swift          # Application lifecycle delegate
│   ├── SceneDelegate.swift        # Scene lifecycle delegate
│   ├── ViewController.swift       # Programmatic Auto Layout constraints
│   ├── Base.lproj/
│   │   ├── Main.storyboard        # Root ViewController scene
│   │   └── LaunchScreen.storyboard
│   ├── Assets.xcassets            # App icon & accent color
│   └── Info.plist                 # Scene & bundle configuration
├── screenshots/                   # App screenshot for documentation
│   └── screenshot.png
└── README.md                      # Project documentation
```

---

## 👤 Author

- **Selva Ganesh** - [GitHub](https://github.com/selva7378)
