# Release Checklist

Use this checklist before publishing a ClawMobile branch or creating a release
tag.

## Code And Tests

- [ ] `cd openclaw-plugin-mobile-ui && npm run build`
- [ ] `cd openclaw-plugin-mobile-ui && npm run test:trace-induction`
- [ ] `git diff --check`
- [ ] Confirm the branch is based on the intended `main` commit.

## Public Repository Hygiene

- [ ] `logs/`, `recordings/`, `rec_*/`, token proxy captures, and local test
      artifacts are not tracked.
- [ ] No API keys, Telegram bot tokens, chat IDs, private screenshots, typed
      personal text, or generated traces are committed.
- [ ] Public docs point to the public repository URL, not private dev-only URLs.
- [ ] Public commits, pull requests, and docs do not expose private repository
      URLs, branches, commit IDs, or internal release records.
- [ ] Internal companion contracts and implementation notes are not included in
      public docs.
- [ ] The default entry point is the Android app-local runtime, with
      Termux/OpenClaw documented as the optional Shell Runtime.
- [ ] Archived DroidRun/MobileRun backend files are not presented as the active
      install path.

## Documentation

- [ ] `README.md` quick start is current.
- [ ] `docs/android-companion-app.md` matches the current Android app-local
      runtime and optional capability setup.
- [ ] `docs/android-beta-testing.md` matches the current invitation, quota,
      expiry, testing, and reporting flow.
- [ ] `installer/INSTALL.md` matches the recommended install path.
- [ ] `installer/FAQ.md` covers common invitation, quota, Termux, Telegram, ADB,
      model key, and generated-skill failures.
- [ ] `SECURITY.md` and `CONTRIBUTING.md` are present.
- [ ] `CHANGELOG.md` includes the release summary.
- [ ] The public website describes the Android app-local runtime as the
      recommended default and Termux/OpenClaw as the optional Shell Runtime.
- [ ] The website waitlist includes an Android beta application path and links
      to the current privacy policy.
- [ ] The privacy policy accurately describes ClawMobile Beta invitation
      redemption, hosted Gateway/model processing, access credentials, usage
      records, retention, and relevant third-party processors before codes are
      issued.

## Android App Release

### Source and testing

- [ ] Set Android `versionName` in the Android source repository and confirm the
      Play workflow's next `versionCode`.
- [ ] Smoke test Chat, On screen, and Background on a paired device. Check voice
      input, Settings, Share, Social, and completion notifications as applicable.
- [ ] When testing ClawMobile Beta, redeem a fresh invitation under
      **Settings → Model → ClawMobile Beta**. Refresh usage, run a task, and
      confirm the invitation code clears after redemption.
- [ ] Share invitation codes privately.
- [ ] Smoke test Shell Runtime setup when the release changes Termux/OpenClaw.
- [ ] Tag the verified source in the Android source repository.

### Google Play internal testing

- [ ] Verify that the Play workflow built and verified the signed AAB and uploaded
      it to the intended track.
- [ ] Record the published `versionName` and `versionCode` in the internal
      testing notes.

### Public GitHub APK

- [ ] Build and verify the signed APK and record its filename and SHA-256.
- [ ] Upload the APK and matching `ClawMobile-update.json` to
      `android-latest` in the public ClawMobile repository.
- [ ] Verify the Release page, direct APK link, version, and checksum.
- [ ] Update the Android download guides, release notes, and
      `docs/releases/android-companion.json` in Dev and public. Check that the
      APK metadata matches the actual GitHub asset and that the testing guide
      identifies the build available on Play.

## ClawMobile Runtime Release

- [ ] Create the public repository tag for the runtime release, for example
      `v0.5.1`.
- [ ] Cover the install path, relevant runtime changes, and known limitations in
      the release notes.
- [ ] Test the one-command bootstrap from a clean Termux environment when
      possible.
