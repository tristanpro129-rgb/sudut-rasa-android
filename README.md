# Sudut Rasa Android WebView

This Android wrapper loads the deployed Sudut Rasa website in a WebView:
https://sudut-rasa-polsri.vercel.app

## Build in GitHub Actions (no laptop build required)
1. Create a GitHub repository named `sudut-rasa-android`.
2. Upload the contents of this folder to the repository root (including `.github`).
3. Open the repository's **Actions** tab.
4. Select **Build Sudut Rasa APK** and press **Run workflow** (or wait for the push build).
5. Open the completed run and download the `sudut-rasa-apk` artifact ZIP. Extract `app-debug.apk` and install it on Android.

This is an unsigned debug APK for personal/testing installation. The app requires internet access and always loads the live website, so website changes appear without rebuilding the APK.
