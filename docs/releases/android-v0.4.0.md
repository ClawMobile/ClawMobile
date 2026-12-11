# Android 0.4.0

Android 0.4.0 (`versionCode 19`) is the latest Android release.
Download the signed APK from the [public Android download page](https://github.com/ClawMobile/ClawMobile/releases/tag/android-latest)
and check its SHA-256 in the [APK metadata](android-companion.json).
Enrolled testers can also install it through
[Google Play](https://play.google.com/store/apps/details?id=ai.clawmobile.companion).

## What's New

- Dictate a prompt in the chat composer using Android speech recognition.
- Pair wireless debugging from **Settings → Phone control → ADB connection**.
  **Background** runs phone tasks on a separate display.
- Select on-screen controls more reliably and see usage totals for cancelled
  or failed tasks.
- Open Calendar and Contacts editors in the app you specify when more than
  one app can handle the request.

## Setup and Verification

Configure a provider in **Settings → Model**. New OpenAI and ClawMobile Beta
configurations default to GPT-6.1-Sol. Use **Chat** for text, **On screen** for
visible phone actions, and **Background** for a separate task display after
pairing. Graph & Workflow is available in Debug builds.

On Pixel 9, Chat returned the requested text, On screen opened Calculator on
the main display, and Background opened it on the task display while
ClawMobile remained on the main screen. Typed prompts remained available
after microphone access was denied.
