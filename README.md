# HIRA — The Next Chapter

Birthday Edition Android app for HIRA / CODEWITHHIRA.

## What's included
- Dark purple birthday dashboard
- Story of Hira section
- CODEWITHHIRA links
- Local Time Capsule note (saved on this device)
- Offline assistant workspace (not a live AI model)

## Build APK
This repository includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.
1. Open the **Actions** tab.
2. Select **Build Android APK** and run the workflow, or push a commit to `main`.
3. Download the artifact named `HIRA-The-Next-Chapter-debug-apk`.
4. Extract the artifact ZIP and install `app-debug.apk` on your Android phone.

## Important
This is a starter v1.0 debug APK project, not a Play Store signed release. Live AI is not connected. Time Capsule notes are stored locally on this device. Never put private API keys in the app's HTML or a public repository.
