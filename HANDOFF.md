# Handoff — Display.io AppLovin MAX adapter, Android 5.8.1

Status as of 2026-10-13. Changes are in the working tree, **not committed and not released**.

## What was done
- Display.io SDK 5.7.1 → 5.8.1, AppLovin SDK 13.6.2 → 13.6.4 (adapter and test app).
- Adapter version 5.7.1 → 5.8.1.
- Test app minSdk 23 → 24 (required by AppLovin SDK 13.6.4).
- `CLAUDE.md`, `CHANGELOG.md` and this file added.

## Verified
- Adapter and test app build against AppLovin 13.6.4 / DIO 5.8.1 (debug + release) — the MAX
  mediation API the adapter uses is unchanged.
- Test app: AppLovin SDK and DIO SDK (app 7729) initialize.

## Problems / not verified
- **AppLovin rejects the test app's SDK key**: `SDK key "Em8gDrZP…" is rejected by AppLovin`.
  The test account / app appears to be suspended, so MAX returns no ads and never calls the adapter
  (`onAdLoadFailed` for every format). The adapter has **not** been exercised at runtime on this
  version.
- To verify: a working AppLovin SDK key and MAX ad units with the Display.io custom network
  configured (`app_id` = DIO app ID, placement ID per ad unit). Then run interstitial, rewarded and
  banner/MREC through MAX.

## Next steps
1. Get a valid AppLovin test SDK key (new test app in the AppLovin dashboard or from whoever owns
   the account), update `MainActivity`, run all formats.
2. Release only after the runtime check: `./gradlew :applovin-adapter:makeAar`, publish to
   `https://maven.display.io/`.
3. Commit once approved.
