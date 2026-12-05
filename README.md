# 5K Coach

A personal iPhone and Apple Watch app for getting to 5K with run/walk intervals: a week-by-week
plan ending in a non-stop 5K, an interval timer with spoken "Run" and "Walk" cues, GPS distance
and pace, and an optional Claude coach that builds the plan and reviews each run.

It started as a web app (PWA); since 5 Dec 2026 it is iPhone only. The web app's screens are
gone from this repository (history keeps them).

## Layout

- `ios/`: the native app. `App` (iPhone), `Watch`, and `CoachCore`, the Swift package with the
  plan, cue, GPS and storage logic, and its tests. `project.yml` is the XcodeGen project.
  Building and signing happen on GitHub's Macs: see [ios/SETUP.md](ios/SETUP.md).
- `audio/`: the voice clips, bundled into the app (`python tools/make-cues.py` remakes them:
  NZ neural voice "Molly" via edge-tts and ffmpeg; `--voice` to change).
- `js/`: the original logic in JavaScript (`plan.js`, `audio.js`, `gps.js`, `store.js`, and the
  coach's prompts in `ai.js`). CoachCore is tested against fixtures made from it:
  `node tools/make-fixtures.mjs` writes them to `ios/CoachCore/Tests/CoachCoreTests/Fixtures`.

## Builds

- **iOS** (`.github/workflows/ios.yml`): a compile check on every push touching `ios/` or
  `audio/`; Run workflow to sign and upload to TestFlight; and a monthly re-upload so the
  TestFlight build never reaches its 90-day expiry.
- **CoachCore** (`.github/workflows/coachcore.yml`): the Swift package's tests, when its code, the
  fixtures' JavaScript or the clips change.

## Data

Runs and the plan are kept on the phone. Settings → **Import from the web app** reads the old
web app's Settings → Export data file and replaces what's on the iPhone. The Claude API key never
leaves the device except to call `api.anthropic.com`.

**Apple Watch:** start the Watch workout as usual. If it keeps pausing during walk breaks, turn
off Auto-Pause for running (Watch app on iPhone → Workout).
