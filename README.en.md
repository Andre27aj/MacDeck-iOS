<div align="center">

<sub>[Français](README.md) · **English**</sub>

<img src="MacDeck/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" alt="MacDeck" width="128">

# MacDeck iOS

**The SwiftUI app that turns your iPhone or iPad into a Stream Deck for your Mac.**

<br>

<img src="https://img.shields.io/badge/iOS_/_iPadOS-16+-007AFF?logo=apple&logoColor=white" alt="iOS 16+">
<img src="https://img.shields.io/badge/Swift-5.9-F05138?logo=swift&logoColor=white" alt="Swift 5.9">
<img src="https://img.shields.io/badge/SwiftUI-native-0A84FF" alt="SwiftUI">
<img src="https://img.shields.io/badge/XcodeGen-project.yml-8B5CF6" alt="XcodeGen">

</div>

---

> [!WARNING]
> **This repository contains the first version of the app.** The up-to-date version is in the [`ios/` folder of the MacDeck repository](https://github.com/Andre27aj/MacDeck/tree/master/ios). It adds **pairing by code**, **URL buttons** and the **Base / En cours** (Base / Running) sections.
>
> The current MacDeck server requires a pairing token, which this version doesn't send: **use `MacDeck/ios`** for a new installation.

## 🧩 The ecosystem

| Repository | Contents | For |
|---|---|---|
| [MacDeck](https://github.com/Andre27aj/MacDeck) | Mac server, PWA and the **up-to-date iOS app** (`ios/`) | macOS + every client |
| **MacDeck-iOS** *(here)* | First version of the iOS app | iPhone / iPad |
| [MacDeck-Windows](https://github.com/Andre27aj/MacDeck-Windows) | Equivalent server for PC | Windows 10/11 |

## ✨ Features

| | |
|---|---|
| 📡 **Automatic discovery** | Finds the Mac through Bonjour, with no IP to type |
| 🎚️ **Volume and brightness** | Vertical touch sliders |
| 🔇 **Mute** | Sound and microphone separately, with visual feedback |
| ⏯️ **Media** | Play/pause, next/previous, current title and artist |
| 🚀 **App grid** | Launch any app with one tap; green outline if it's already open |
| ⚙️ **System page** | Lock, display sleep, screenshot, dark mode, Mission Control, Do Not Disturb, sleep, Trash, Spotlight, Cmd+Tab, Cmd+Q |
| 🧠 **Automatic profiles** | Shortcuts adapt to the active app (Figma, Xcode, Safari) |
| 🔋 **Mac battery** | Shown in real time |
| 📳 **Haptic feedback** | A vibration for every action |
| 📐 **Portrait and landscape** | Layout adapted to iPhone and iPad |

## 🚀 Install

**On the Mac:** start the [MacDeck](https://github.com/Andre27aj/MacDeck) server (`npm install && npm start`).

**On the iPhone / iPad:**

```bash
git clone https://github.com/Andre27aj/MacDeck-iOS.git
cd MacDeck-iOS
brew install xcodegen
xcodegen generate
open MacDeck.xcodeproj
```

1. Plug in your iPhone or iPad and select it as the destination.
2. In *Signing & Capabilities*, choose your **Team**. A free Apple account is enough to install on your own devices.
3. Run with **⌘R**.

If Bonjour doesn't find the Mac (separate networks, VPN…), tap ⚙️ and enter its IP by hand.

## 🎛️ Usage

- **Change page**: swipe left or right, or tap the **Apps** / **Système** (System) tabs.
- **Customize the grid** (✏️): display name, exact name of the macOS app (`Figma`, `Google Chrome`…) and a fallback SF Symbol icon.

## 🏗️ How it works

```
iPhone / iPad (SwiftUI)  ── HTTP ──▶  Mac (Node.js server, port 3000)  ── osascript / pmset ──▶  macOS
```

The app polls `/system/status` every 5 seconds to stay in sync. Each button sends a `POST` request.

## 🗂️ Structure

```
MacDeck-iOS/
├── project.yml               # XcodeGen spec (generates the .xcodeproj)
└── MacDeck/
    ├── MacDeckApp.swift      # Entry point
    ├── ContentView.swift     # Layout, orientation
    ├── LeftPanel.swift       # Volume, brightness, media
    ├── MutePanel.swift       # Sound / microphone mute
    ├── DeckGrid.swift        # App grid
    ├── PagedDeckView.swift   # Apps / System tabs + swipe
    ├── SystemPage.swift      # System actions
    ├── AppEditorView.swift   # Grid editor
    ├── AppProfiles.swift     # Per-app profiles
    ├── AppProfilePage.swift  # Shortcuts for the active profile
    ├── ViewModel.swift       # Global state
    ├── APIClient.swift       # HTTP client + models
    └── ServiceDiscovery.swift# Bonjour / mDNS
```

## ⚠️ Limitations

- The iPhone and the Mac must be on the **same local network**.
- The app is installed through Xcode: it isn't on the App Store.

## 📄 License

MIT, see [LICENSE](LICENSE).
