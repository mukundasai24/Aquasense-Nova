<<<<<<< HEAD
# AquaSense [The Nova] Android wrapper

This Android project packages the existing AquaSense GitHub Pages dashboard in an Android WebView. It enables JavaScript, DOM storage, and mixed HTTP/HTTPS content so the hosted HTTPS dashboard can attempt direct HTTP calls to an ESP32 on the same LAN.

## Build

The included GitHub Actions workflow builds a debug APK on GitHub-hosted Ubuntu runners. Push this project to a GitHub repository, then open Actions and run **Build AquaSense The Nova APK** (or push a commit). Download the APK from the workflow run's Artifacts section.

## Important network note

The phone and ESP32 must be on the same Wi-Fi/LAN. Android WebView settings permit mixed content, but device firmware, Wi-Fi isolation, Android versions, and browser/WebView security behavior can still affect LAN requests. Test with simulation first, then test telemetry, and only then test motor commands safely.
=======
# Aquasense-Nova
>>>>>>> dce02b0db3ef823dba0eae903d0ffe986a913c1d
