# AnimeRes VR — UI Starter (v0.1)

This is the first native Android interface foundation for AnimeRes VR.

## Included
- Native Android home/launcher screen with rounded app icons.
- Separate floating WebView windows for web apps.
- Dragging a window by its title bar.
- Window controls: back, reload, close.
- A bottom dock and a simple calm desktop visual style.

## Not included yet
This is **not** a complete VR/AR system. It does not yet implement camera passthrough, stereoscopic rendering, head tracking, hand tracking, PlayStation controller mapping, real spatial anchors, or an AI avatar. The visual desktop is a 2D Android layer and must be adapted and tested with the Shinecon headset.

## Build
Open this folder in Android Studio, or upload the project contents as a ZIP to a CI pipeline with Android SDK + JDK 17.
The output APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

Package: `com.animeres.vr`
Version: `0.1.0`
