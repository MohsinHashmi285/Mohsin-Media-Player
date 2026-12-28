# Mohsin Media Player (Android starter project)

This is a basic Android WebView app with a dark local/URL media player interface.

## Build APK
The included GitHub Actions workflow runs on pushes to `main` and can also be started manually:
Actions -> Build Mohsin Media Player APK -> Run workflow.

The APK is uploaded as the `Mohsin-Media-Player-APK` artifact.

## Current scope
- Local audio/video selection through Android's file picker
- Direct audio/video URL playback where supported by Android WebView
- Basic seek, playback speed and fullscreen controls

This is an initial WebView-based version, not a full native media app. Background playback, advanced equalizer, subtitle support, media library scanning, and robust streaming formats are not implemented in this starter build.
