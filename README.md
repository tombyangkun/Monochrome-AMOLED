# Monochrome AMOLED (Android project)

A minimal Android WebView wrapper for https://monochrome.st/ with a black AMOLED presentation, immersive full-screen mode, JavaScript, DOM storage and cookie support.

## Build APK with GitHub Actions
1. Create a new empty GitHub repository.
2. Upload all files in this folder to the repository's `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build Monochrome AMOLED APK** and tap **Run workflow** (or wait for the push build).
5. Open the completed workflow run and download the `Monochrome-AMOLED-debug-apk` artifact. Extract it to get `app-debug.apk`.
6. Transfer the APK to Android and install it. Android may ask you to allow installation from the app used to open the APK.

## Important limitations
- This is a community-made wrapper, not an official Monochrome release.
- Streaming requires an internet connection and remains dependent on Monochrome and its upstream providers.
- WebView support differs from the official native mobile app. Features requiring browser File System Access APIs, native background playback, or special native integrations may not work as fully as in the official app.
- The included build is a debug APK. A production release should be signed with your own private keystore.
