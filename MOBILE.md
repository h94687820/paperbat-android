# Paperbat Mobile

**An offline PDF studio for Android, based on the shared Paperbat engine.**

Paperbat Mobile is the Android-focused build of [Paperbat](https://github.com/TargetZero1/paperbat), maintained in this repository on the `android-port` branch.

## Highlights

- Open PDF documents stored on the device using Android's system document picker.
- Work with documents locally; no Paperbat account is required.
- Touch-oriented viewing, page navigation, zoom presets, and page rotation controls.
- Responsive portrait and landscape layouts with Android safe-area handling.
- Long-press page-range selection in Organize Pages.
- Immersive navigation hides the Android navigation bar while keeping the status-bar area respected.
- ARM64 Android package.

## Download and install

Download the latest signed APK from this repository's **Releases** page. Install it on an ARM64 Android device. If Android asks, allow installation from the download source.

## Build

The `android-port` branch includes GitHub Actions workflows for ARM64 APK builds and signed mobile releases. The APK release workflow uses the repository's Android signing secrets; it does not require users to create signing keys.

## Privacy and connectivity

Paperbat Mobile is designed for local document work. Files selected through Android's document picker are copied into the app's private cache for processing. No Paperbat account is required.

## Source and license

- Android port: [h94687820/paperbat-android](https://github.com/h94687820/paperbat-android/tree/android-port)
- Upstream project: [TargetZero1/paperbat](https://github.com/TargetZero1/paperbat)
- License: MIT (see [LICENSE](LICENSE))

Paperbat Mobile is a community-maintained Android port and is not an official upstream desktop release. Adobe and Acrobat are trademarks of Adobe Inc.; this project is not affiliated with Adobe.