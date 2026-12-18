# Live2Still 📸

> **Convert Apple Live Photos to lightweight stills, reclaim your device storage, and keep 100% of your privacy.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version: v1.1](https://img.shields.io/badge/Version-v1.1-blue.svg)]()
[![Platform: iOS 26+](https://img.shields.io/badge/Platform-iOS%2026%2B-green.svg)]()
[![Swift: 5](https://img.shields.io/badge/Swift-5-orange.svg)]()
[![Tests: 68 Unit Tests](https://img.shields.io/badge/Tests-68%20Unit%20Tests-brightgreen.svg)]()
[![Privacy: Zero Tracking](https://img.shields.io/badge/Privacy-100%25%20On--Device-success.svg)]()

---

## 🌟 Why Live2Still?

Apple Live Photos pair a 3-second high-definition video (`.mov`) with every still image (`.heic`/`.jpeg`), often consuming **2x to 3x more storage** than standard still photos. Over years of photography, Live Photos silently bloat iPhone and iCloud storage.

Many photo-cleaning apps on the App Store charge recurring weekly or monthly subscriptions, show ads, or request unnecessary cloud access.

**Live2Still** is a free, MIT-licensed, native Swift/SwiftUI iOS application built to solve this safely on-device:
- **100% On-Device Processing**: Uses Apple's official `PhotoKit` locally on your iPhone. Zero telemetry, zero analytics, zero external network calls (`PrivacyInfo.xcprivacy`).
- **Accurate Key Frame & Metadata Preservation**: Exports the exact current key photo (including edits) while preserving full Exif metadata (date, location, orientation, color space, and camera settings).
- **Safe by Design**: Verifies each saved still in the Photos library before prompting to delete any original Live Photo, backed by crash-resilient journal logging.

---

## ✨ Key Features

- **🖼️ Smart Album Grid** (`LivePhotoGridView.swift`, `LivePhotoAlbumPreviewView.swift`):
  - Browse your library and filter for all Live Photos or locally available assets.
  - Tap to inspect or press-and-hold to preview Live motion before converting (`LivePhotoPlaybackView.swift`).
- **⚡ Interactive Swipe Review Queue** (`LivePhotoReviewView.swift`, `LivePhotoQueuedReviewSheet.swift`):
  - Swipe left to convert to still, swipe right to keep, or swipe down to queue for deletion.
  - Non-destructive staging queue: review every queued action in a batch confirmation sheet with multi-level undo before applying.
- **🛡️ Crash-Resilient Safety & Recovery** (`ConversionJournal.swift`, `CleanupJournalStore.swift`):
  - Atomic conversion verification ensures the still asset exists in Photos before any original removal is requested.
  - Transaction journal persists queued decisions and recovers cleanly across background expiration or app relaunches.
  - Supports both Full Library Access and Limited Photo Selection modes.
- **♿ Accessibility First** (`LivePhotoAccessibility.swift`):
  - VoiceOver labels, swipe custom actions, and Dynamic Type support across action bars and review sheets.

---

## 🏗️ Architecture

```text
Live2Still/
├── Live2Still/
│   ├── Live2StillApp.swift              # App entry point
│   ├── ContentView.swift                # Root navigation shell
│   ├── Core Domain & Stores
│   │   ├── LivePhotoConverter.swift     # PhotoKit keyframe extraction & conversion pipeline
│   │   ├── PhotoOperationCoordinator.swift # Conversion/cleanup orchestration & cancellation
│   │   ├── LocalAssetIndexStore.swift   # Local metadata caching & indexing
│   │   ├── PhotoCleanupStore.swift      # Queue state machine (Still / Keep / Delete)
│   │   ├── ConversionJournal.swift      # Atomic conversion transaction log & recovery
│   │   ├── CleanupJournalStore.swift    # Queued cleanup persistence across relaunches
│   │   └── PhotoResourceIO.swift        # Safe file I/O & image resource loading
│   ├── Views & Presentation
│   │   ├── LivePhotoRootView.swift      # Main tabs & onboarding/permission flow
│   │   ├── LivePhotoGridView.swift      # Lazy album grid with thumbnail sizing cache
│   │   ├── LivePhotoReviewView.swift    # Swipe-card deck review interface
│   │   ├── LivePhotoQueuedReviewSheet.swift # Batch queue confirmation sheet
│   │   ├── ConversionResultsView.swift  # Conversion summary & space reclaimed view
│   │   └── LivePhotoAboutViews.swift    # In-app privacy disclosure & info
│   └── PrivacyInfo.xcprivacy            # Apple Privacy Manifest (zero tracking)
├── Live2StillTests/                     # 68 unit & regression tests across 6 test suites
│   ├── CleanupAndAvailabilityTests.swift
│   ├── LoadingAndBatchTests.swift
│   ├── LocalAssetIndexPersistenceTests.swift
│   ├── PhotoKitConversionTests.swift
│   ├── RequestAndPagingTests.swift
│   └── ReviewPersistenceTests.swift
├── scripts/
│   ├── generate_app_icon.swift          # App icon asset generator
│   └── qa-verification.sh               # Physical-device QA & Instruments checklist
├── APP_STORE_CHECKLIST.md               # App Store submission & compliance checklist
├── CONTRIBUTING.md                      # Build, testing & PR guidelines
├── SECURITY.md                          # Privacy model & vulnerability reporting
└── LICENSE                              # MIT License
```

---

## 🚀 Building & Testing

### Prerequisites

- macOS Sonoma / Sequoia (or newer)
- Xcode 16+ (targeting iOS 26.0+ SDK in project config)
- iOS Simulator or physical iPhone

### Build & Run Unit Tests

```bash
# Clone the repository
git clone https://github.com/landerhe/Live2Still.git
cd Live2Still

# Run the unit test suite via xcodebuild
xcodebuild test \
  -project Live2Still.xcodeproj \
  -scheme Live2Still \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

*(Adjust the simulator device name to match an available iOS Simulator runtime in your Xcode installation, e.g. via `xcrun simctl list devices available`.)*

### Manual QA Verification Checklist

```bash
bash scripts/qa-verification.sh
```

---

## 🔒 Privacy Guarantee

Live2Still adheres to strict on-device privacy principles:
- **No Third-Party SDKs**: No Firebase, no Meta SDK, no ad networks, and no analytics.
- **No External Network Calls**: All decoding, keyframe extraction, and metadata preservation stay inside the local iOS sandbox (`PrivacyInfo.xcprivacy` declares zero tracking and zero collected data).
- **Explicit System Confirmation**: Deleting original Live Photos is strictly optional and always gated by iOS `PhotoKit` confirmation dialogs.

---

## 🗺️ Roadmap & Maintenance

Ongoing maintenance focuses on:
- Memory, CPU, and energy optimization for large PhotoKit libraries (10,000+ Live Photos)
- Expanding automated regression coverage across journal recovery and batch cancellation
- Keeping Xcode compatibility, accessibility, and App Store readiness documentation up to date

---

## 🤝 Contributing

Contributions, bug reports, and performance improvements are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## 🛡️ Security

If you discover a security or data-integrity issue (such as unsafe asset deletion paths or journal recovery edge cases), please follow the responsible disclosure process in [SECURITY.md](SECURITY.md).

---

## 🔗 Related Open-Source Projects

- **[AutoList for Facebook Marketplace](https://github.com/landerhe/marketplace_chrome_extension)** — MIT-licensed Manifest V3 Chrome Extension for bulk CSV/Excel Marketplace listing automation (650+ weekly active users).
- **[YouTube Transcript Extractor](https://github.com/landerhe/youtube-transcript-extractor)** — MIT-licensed Manifest V3 Chrome Extension to extract and batch-export YouTube transcripts (600+ weekly active users).

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
