# Music Lab 3.1.0 — UI Refresh

## Updates
- Redesigned the Home dashboard with a premium, mobile-first visual style.
- Added instrument and learning-tool tiles for quick access.
- Added a compact mobile bottom navigation bar.
- Kept the full desktop navigation for larger screens.
- Added landscape layout behavior for compact-height devices.
- Enabled full-sensor orientation in AndroidManifest.
- Applied Android system-bar insets to the WebView to prevent status/navigation bar overlap on newer Android versions.
- Updated Android app version to 3.1.0 (versionCode 4).

## Validation
- AndroidManifest.xml parsed successfully.
- Inline JavaScript passed `node --check`.
- APK build/device testing still required.
