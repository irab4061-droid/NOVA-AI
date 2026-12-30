# NOVA AI

Starter Android project for the NOVA AI assistant.

## Current starter features
- Android app shell named NOVA AI
- Tap-to-talk speech recognition using Android's installed speech service
- Text-to-speech response
- GitHub Actions workflow to build and upload a debug APK

## Important limitations
This is a starter build, not the complete assistant described in the master specification.
It does not yet include the exact always-on "Nova" wake-word engine, Gemini/Claude integration,
device automation, messaging actions, routines, or a production signing configuration.
Speech recognition uses the Android system service and may require an internet connection.

## Build
The GitHub Actions workflow runs `gradle assembleDebug` on pushes to `main` or manually
from the Actions tab. Download the artifact named `NOVA-AI-debug-apk`.
