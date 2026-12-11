# Android Beta Testing

This guide covers Android **0.4.0** (`versionCode 19`) on the Google Play
internal testing track. See the [0.4.0 release notes](releases/android-v0.4.0.md).

## Get A Test Invitation

Apply through the
[ClawMobile waitlist](https://clawmobile.ae/#waitlist) and select the Android
feature you want to test. Invitations are issued individually and may be
limited by device compatibility and testing capacity.

Do not request, post, or exchange invitation codes in a public GitHub issue.
Each tester should receive a code privately from a ClawMobile maintainer.

## Install The Test Build

1. Enroll using the Google Play internal testing link shared by the maintainer.
2. Install ClawMobile from [Google Play](https://play.google.com/store/apps/details?id=ai.clawmobile.companion)
   with the enrolled account.
3. Confirm the app or system app details show **0.4.0**.

For the public GitHub APK, see the [download page](https://github.com/ClawMobile/ClawMobile/releases/tag/android-latest)
and verify its SHA-256 against the [published APK metadata](releases/android-companion.json).

## Activate ClawMobile Beta

1. Open **Settings**.
2. Open **Model**.
3. Select **ClawMobile Beta** as the model provider.
4. Enter the invitation code sent to you privately.
5. Tap **Activate** and wait for **ClawMobile Beta activated**.
6. Confirm that monthly usage and an access-expiry time are shown.
7. Open a chat and send a simple request.

Activation requires network access to `https://api.clawmobile.ae`. The
invitation code is redeemed once. The app clears the entered code after a
successful redemption and stores the resulting access credential in
Android-protected app storage.

## Invitation And Access Rules

- Treat the invitation code like a private credential until it is redeemed.
- A code is single-use and should be activated on the intended test device.
- Do not forward the code or include it in screenshots, logs, issues, or chat
  transcripts.
- Do not tap **Remove access**, clear app data, or uninstall the app unless a
  maintainer has arranged replacement access.
- If access expires, keep the existing access state and contact the test
  maintainer. Access may be extended without removing the saved credential.
- If activation fails, report the exact on-screen error but redact the code.

## Usage And Quota

The ClawMobile Beta settings panel shows:

- monthly requests used and the monthly request limit;
- monthly requests remaining;
- daily requests and a suggested daily guide;
- input, output, cached, and reasoning-token totals when available;
- the monthly reset time and access-expiry time.

The monthly request limit is enforced. The daily value is a usage guide rather
than a separate daily hard limit. Times are displayed in the phone's local time
when the app can parse the Gateway timestamp.

ClawMobile Beta is a hosted model path. Model-backed tasks send the task content
and relevant context needed to answer or operate the phone through the
ClawMobile Gateway and its configured model provider. Do not use private,
regulated, or production data during this preview unless you have reviewed and
accepted the applicable privacy and provider terms.

## Capability Setup

Only the model provider is required for normal app-local tasks. Additional
phone-control layers are optional:

| Capability | When to use it | Setup |
| --- | --- | --- |
| Accessibility | Screen reading and phone actions | Enable screen access in **Settings → Phone control** |
| Wireless debugging | Background tasks on a separate display | Follow **Settings → Phone control → ADB connection** |
| Shell Runtime | Termux/OpenClaw, shell tools, or advanced backend workflows | Enable backend switching and follow the optional Shell Runtime setup |

## Suggested Test Pass

1. **Chat.** Send a simple question and verify the reply.
2. **On screen.** With screen access enabled, open Calculator and verify that
   it appears on the main display.
3. **Background.** After pairing, open Calculator from a background task and
   confirm the task completes while ClawMobile stays on the main display.
4. **Voice input.** Try the microphone control and verify that the text
   composer remains available after canceling or denying permission.
5. **Calendar and Contacts.** If multiple apps can handle an editor, ask
   ClawMobile to open a draft in the selected app and verify the destination
   before saving. Use disposable sample data.

Check that task history and settings remain available after updating within
the same distribution channel. Use non-sensitive sample data and include the
exact visible error when reporting a failure.

## Report A Problem

Include:

- phone model and Android version;
- ClawMobile version;
- whether Accessibility, built-in ADB, or Shell Runtime was enabled;
- exact reproduction steps;
- expected and actual results;
- a redacted screenshot when safe;
- the visible activation, quota, or task error text.

Never include an invitation code, Gateway access credential, provider API key,
Social Recovery Key, private screenshot, or unreviewed task/runtime log.
Security-sensitive reports should follow the
[security policy](../SECURITY.md). General limitations are tracked in
[status and limitations](status-and-limitations.md).
