# Android App

The ClawMobile Android app is the recommended phone-native interface for
ClawMobile. It includes an app-local runtime for everyday tasks, shared
content, token visibility, and trusted-agent messaging. Termux/OpenClaw remains
available as an optional Shell Runtime for users who want shell-backed tools and
full OpenClaw workflows.

Install Android **0.4.0** (`versionCode 19`) from the
[public Android download page](https://github.com/ClawMobile/ClawMobile/releases/tag/android-latest). The
[published APK metadata](releases/android-companion.json) records the download
URL and SHA-256. Enrolled testers can also install 0.4.0 through
[Google Play](https://play.google.com/store/apps/details?id=ai.clawmobile.companion).

When updating an existing release-signed installation, install over it without
uninstalling to retain local settings, task history, skills, and saved beta access.
An earlier debug-signed test APK may require uninstalling first. Uninstalling
clears local app data; invited testers should arrange replacement access with a
maintainer before doing so.

## ClawMobile Beta Access

ClawMobile Beta is an invitation-based model option for selected testers. It is
not required when you configure another supported model provider.

If you received a code:

1. Open **Settings → Model**.
2. Select **ClawMobile Beta** as the model provider.
3. Enter the invitation code and tap **Activate**.
4. Wait for **ClawMobile Beta activated**.
5. Confirm that the page shows monthly usage and an access-expiry time.
6. Open a chat and send a simple test request.

Invitation codes are single-use. Redeem the code only on the device you intend
to test, do not share it, and do not include it in screenshots or issue
reports. After activation, avoid **Remove access**, clearing app data, or
uninstalling the app unless a maintainer has arranged a replacement code.

Access can be extended by the test administrator. If access expires, keep the
saved access state and contact the maintainer before removing it. See the
[Android beta testing guide](android-beta-testing.md) for quota, testing, and
reporting details. To request an invitation, use the
[ClawMobile waitlist](https://clawmobile.ae/#waitlist); do not post invitation
codes or access credentials in a public GitHub issue.

## What It Adds

- App-local task execution without requiring Termux setup.
- Optional Shell Runtime setup for Termux/OpenClaw users.
- Runtime status for model access, local tools, Accessibility, ADB,
  and optional shell services.
- A task chat UI for sending requests to the active phone runtime.
- Task completion notifications when long-running work finishes after you leave
  the app.
- Share-sheet intake for text, URLs, images, and files from other apps.
- A Social view for messaging trusted contacts.
- Optional Accessibility-based screen reading and phone actions with Android
  consent.
- Optional built-in ADB for stronger taps, swipes, key events, focused text
  input, and supported diagnostics after Android debugging is authorized.
- A terminal/debug surface for setup logs, runtime logs, and shell commands when
  Shell Runtime is used.

## Social And Trusted Contacts

The Social tab lets ClawMobile devices talk to each other through trusted
contacts:

- Create an Agent ID for this phone and share that public ID with people you trust.
- Add another ClawMobile device by its shared Agent ID and a local label.
- Exchange messages with trusted contacts from a conversation-style UI.
- Messages from unknown senders are filtered from the app UI by default.
- Keep the Recovery Key private. It is shown when a new Agent ID is generated
  or explicitly revealed, and restores the same Agent ID on another device.

## Runtime Modes

The app supports two runtime modes:

1. **App-local runtime:** built into the Android app. It can run tasks, use
   app-local tools, process shared content, and
   communicate with trusted agents.
2. **Shell Runtime:** an optional Termux/OpenClaw backend connected through SSH
   setup and the local runtime protocol.

The app-local runtime is the recommended starting point. The Shell Runtime is
useful for users who need full OpenClaw compatibility, terminal access, or
shell-backed skills.

The local HTTP interface used by the Shell Runtime is an implementation detail.
It is not a stable public API; prefer the Android app or the `clawmobile` CLI
unless you are working on the runtime itself.

## What Still Runs In Termux

Termux is only required for Shell Runtime mode. In that mode, Termux hosts:

- the OpenClaw gateway and ClawMobile runtime
- the local companion HTTP server
- package installs, setup scripts, and runtime start commands
- the OpenClaw workspace and installed skills
- generated-skill artifacts, logs, and runtime state

The Android app controls and observes that optional local service through SSH
and HTTP.

## Recommended Setup Flow

1. Install the build for your distribution channel.
2. Configure a provider in **Settings → Model**.
3. For phone tasks, open **Settings → Phone control** and grant screen access.
4. To use **Background**, open **ADB connection** and follow the wireless
   debugging pairing steps. Keep Wi-Fi and wireless debugging enabled.
5. Configure the optional Shell Runtime if you use Termux/OpenClaw.

## Android 0.4.0

- **Chat** handles conversation and model requests without phone actions.
- **On screen** runs phone actions on the main display with screen access enabled.
- **Background** uses a separate task display after wireless debugging is paired.

The chat composer supports optional Android speech recognition. Canceling voice
input or denying microphone access leaves typed prompts available. New app-local
OpenAI and ClawMobile Beta setups default to GPT-6.1-Sol.

See the [0.4.0 release notes](releases/android-v0.4.0.md) for the release scope
and tested modes.

## Safe Testing And Support

When reporting a problem, include:

- phone model and Android version;
- ClawMobile version;
- the steps you performed;
- expected and actual results;
- whether Accessibility, built-in ADB, or Shell Runtime was enabled;
- a redacted screenshot when it is safe to share.

Do not include invitation codes, access credentials, provider keys, private
task content, recovery keys, or unreviewed runtime logs. Read the
[security policy](../SECURITY.md) and
[status and limitations](status-and-limitations.md) before sharing traces,
screenshots, or generated skills.
