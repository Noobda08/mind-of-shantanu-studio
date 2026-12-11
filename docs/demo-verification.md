# Demonstration verification

Verified on 11 December 2026 (Asia/Calcutta) using an isolated Chromium runner.

- Historical destination tested before the account rename: https://noobda08.github.io/mind-of-shantanu-studio/
- Expected new Pages address: https://sriraj8.github.io/mind-of-shantanu-studio/ (not yet reverified)
- [Hosted-browser verification run](https://github.com/sriraj8/mind-of-shantanu-studio/actions/runs/48617893165)
- Test harness commit: 4fee2f343f09eedbc0cc6b0c93e2a5b059589e1e
- Chromium: 159.0.8154.6

## Checked journeys

1. Load the episode manifest and all four library entries.
2. Load a bundled episode.
3. Import a locally supplied synthetic episode.
4. Use manual playback without microphone permission.
5. Pause and resume.
6. Reset the renderer.
7. Reject an invalid imported episode.
8. Open Optical Study 01 and find its visible Canvas.

These are nine recorded checks because pause and resume are separate assertions. No uncaught page errors were recorded.

## Screenshot provenance

[The screenshot](screenshots/studio-synthetic-playback.jpg) was captured directly from Chromium while using locally imported fictional demonstration text. It is not generated artwork or a mockup of the application. The local file import did not upload a private script or contact a production service.

## Scope and limits

This verifies the named URL and selected desktop-browser journeys. It does not verify microphone hardware, device voices, imported narration playback, video export, accessibility compliance, mobile-device performance or every visual essay. The isolated local-source test also passed before the public-site check.

Use the renderer as an experimental creative tool. No user, audience or commercial outcomes are claimed.
