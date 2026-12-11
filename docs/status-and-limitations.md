# Project Status And Limitations

ClawMobile is in public preview for real Android devices. The Android app now
includes an app-local runtime for everyday tasks, shared content, token
visibility, trusted-agent messaging, and optional phone-control capabilities.

The Termux/OpenClaw Shell Runtime remains available for advanced users who need
OpenClaw parity, shell-backed tools, remote debugging, or repeatable CLI setup.

Selected Android testers can use the invitation-based ClawMobile Beta model
provider. This hosted path requires network access, has access-expiry and usage
limits, and processes model-backed task content through the ClawMobile Gateway
and its configured model provider.

An iOS app is also available on the
[App Store](https://apps.apple.com/app/id6787042935). The iOS
version focuses on the app-local mobile-agent and shared-content experience; it
does not expose the Android-specific Accessibility, ADB, app-control, or
demo-recording capabilities.

## Android 0.4.0 Modes

- **Chat** handles conversation and model requests without phone actions.
- **On screen** requires Accessibility screen access.
- **Background** requires wireless debugging pairing. It uses a separate task
  display, and wireless debugging may need to be re-enabled after a reboot or
  a network change.
- Voice input uses the device's Android speech recognition service and asks for
  microphone access when selected.
- ClawMobile Beta quotas and access expiry still apply. Report an expired
  invitation or quota error to the maintainer without sharing credentials.

## Archived Backend

The older DroidRun/MobileRun backend has been archived and is no longer updated
on `main`. Historical files remain available on the
`legacy-full-backend-archive` branch.
