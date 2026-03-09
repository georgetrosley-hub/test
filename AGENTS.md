# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This repository contains **Cursor GTM Strategy**, a native iOS/SwiftUI application for Go-To-Market strategy coaching. It uses the device microphone and Apple Speech Recognition for voice pitch practice.

### Repository structure

- `Cursor GTM Strategy.xcodeproj.zip` — Zipped Xcode project file (the only committed file)
- `Cursor GTM Strategy.xcodeproj/` — Extracted project (created by update script)
- Source directories (`Cursor GTM Strategy/`, `Components/`, `Models/`, `Core/`, `Views/`, test dirs) — **Not committed to the repo**. These must be created locally or are expected to be added by the developer.

### Critical limitations on Linux Cloud VMs

This is an **iOS-only project** that **cannot be built, run, tested, or linted on Linux**:

- **Build**: Requires macOS with Xcode 26.3 and iOS 26.2 SDK. No `xcodebuild` or Swift iOS toolchain exists on Linux.
- **Run**: Requires iOS Simulator (macOS-only) or a physical iOS device.
- **Test**: Unit tests and UI tests require Xcode test runner.
- **Lint**: No SwiftLint is available, and no Swift source files are committed to the repo.

### What the update script does

The update script extracts the `.xcodeproj.zip` so the project configuration files are available for inspection and editing. This is the only automated step possible on Linux.

### Development requirements (macOS only)

- macOS with **Xcode 26.3** installed
- iOS 26.2 SDK
- Apple Developer account (team ID `C28958RR33` is configured for code signing)
- No third-party Swift package dependencies are declared

### Project targets

| Target | Type | Bundle ID |
|---|---|---|
| Cursor GTM Strategy | iOS App | `com.trosleybuilds.Cursor-GTM-Strategy` |
| Cursor GTM StrategyTests | Unit Tests | `com.trosleybuilds.Cursor-GTM-StrategyTests` |
| Cursor GTM StrategyUITests | UI Tests | `com.trosleybuilds.Cursor-GTM-StrategyUITests` |
