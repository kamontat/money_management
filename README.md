# YAMM - Money Management

Yet Another Money Management application.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

### Prerequisite

1. [mise](http://mise.jdx.dev/) commandline

### Set up

1. You might need to trust mise config: `mise trust`
2. Install all tools using mise: `mise install`
3. Install Android SDK Tools:
  - Install platform-tools: `android sdk install platform-tools`
  - List platforms: `android sdk list --all 'platforms/android-*'`
  - Install platforms: `android sdk install platforms/android-<version>`
  - List build-tools: `android sdk list --all 'build-tools/*'`
  - Install build-tools: `android sdk install build-tools/<version>`
  - List cmake: `android sdk list --all 'cmake/<version>'`
  - Install cmake: `android sdk install cmake/<version>`
  - List ndk: `android sdk list --all 'ndk/*'`
  - Install ndk: `android sdk install ndk/<version>`
4. Verify the result: `android sdk list`, output should contains following
  - `platforms/android-*`
  - `build-tools/*`
  - `cmake/*`
  - `ndk/*`
  - `cmd-tools/*`
5. Agree Android license: `flutter doctor --android-licenses`
6. Verify the flutter: `flutter doctor`
  - [✓] Fluter ... (important)
  - [✓] Android toolchain ... (only when build android)
    - `adb` can be missing if we use physically device instead of emulator
  - [✓] Xcode ... (only when build ios)
  - [✓] Network resources (important)
