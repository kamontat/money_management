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
3. Upgrade flutter to latest version: `mise upgrade --bump flutter@latest`
4. Analyze flutter project: `flutter analyze --suggestions`
5. Fix as analyze suggests
6. Build application: `./scripts/build-android.sh`
7. Install dependencies as error suggests
  - Install platform-tools: `android sdk install platform-tools`
  - List platforms: `android sdk list --all 'platforms/android-*'`
  - Install platforms: `android sdk install platforms/android-<version>`
  - List build-tools: `android sdk list --all 'build-tools/*'`
  - Install build-tools: `android sdk install build-tools/<version>`
  - List cmake: `android sdk list --all 'cmake/<version>'`
  - Install cmake: `android sdk install cmake/<version>`
  - List ndk: `android sdk list --all 'ndk/*'`
  - Install ndk: `android sdk install ndk/<version>`
8. Verify the flutter: `flutter doctor`
  - [✓] Fluter ... (important)
  - [✓] Android toolchain ... (only when build android)
    - `adb` can be missing if we use physically device instead of emulator
  - [✓] Xcode ... (only when build ios)
  - [✓] Network resources (important)
9. Re-run build: `./scripts/build-android.sh`
10. Expected output at `./target`

### Keystore for android

When you set up this repository on new machine, you might got Error: `Keystore file not set for signing config release`.

1. Download `android-upload.jks` from 1Password to `./android` path
2. Copy `./android/key-example.properties` to `./android/key.properties`
3. Enter **storePassword** and **keyPassword** from 1Password

### Upgrade

- To upgrade gradle: `./gradlew wrapper --gradle-version=<8.14>`
