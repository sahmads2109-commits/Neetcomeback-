# NEET Comeback — Verified Offline APK Bundle (INCRESH STUDIO)

## Included Files (Ready to Extract & Cross-Check)
- `index.html` — Complete 82-chapter NEET Comeback app with:
  - **WebView-Safe JSON Backup & Recovery:** Download JSON file + Copy JSON Text + Paste & Restore Modal + File Picker + Export & Start Fresh.
  - **Icon Rendering Fix:** Uses `neet-comeback-logo.png` as primary icon with `neet-comeback-logo.svg` fallback.
  - **IST Local Date Fix & Native Toast UI:** Replaced browser `alert()` popups with clean in-app toast banners and local timezone date handling.
- `neet-comeback-logo.png` & `neet-comeback-logo.svg` — Official NEET Comeback app icons.
- `manifest.json` — Offline standalone manifest.
- `android-icons/` — Pre-sized Android launcher PNGs (`mdpi` 48px to `xxxhdpi` 192px + `512px`) to replace any default Sketch/WebView launcher icon (`ic_launcher.png`).

## Pre-Build Cross-Check Steps
1. Extract this ZIP into a clean folder and open `index.html` in your tablet/PC browser to verify UI, chapters, and Copy/Paste JSON restore.
2. In your APK builder / Sketch project, place `index.html`, `neet-comeback-logo.png`, `neet-comeback-logo.svg`, and `manifest.json` inside `assets/`.
3. Replace the default app launcher icon (`res/mipmap-*/ic_launcher.png`) with the matching files from `android-icons/` so the phone home-screen icon matches `neet-comeback-logo.png`.
4. Sign the final APK with your own Release Keystore (instead of `TESTKEY`) before distribution.
