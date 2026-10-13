# CLAUDE.md

Guidance for working in this repository.

> ## ⛔ NEVER MAKE CHANGES WITHOUT APPROVAL
> Show the plan / diff first and wait for an explicit OK. Read-only investigation is fine.

## What this repo is

A **DIO (display.io / Brandio) custom adapter for AppLovin MAX mediation**, Android, Java.
Remote: `displayio/AppLovinMediation_Java`.

> **The adapter is the product.** The `app` module is only a manual test harness for it.

### `applovin-adapter/` — the deliverable

- Single class `com.applovin.mediation.adapters.DisplayIOMediationAdapter`
  (`MediationAdapterBase` + `MaxAdViewAdapter`, `MaxInterstitialAdapter`, `MaxRewardedAdapter`).
  MAX loads it by class name, so the package and class name must not change; the consumer ProGuard
  rule keeps it.
- Init reads the server parameter `app_id` and calls `Controller.init`. The DIO placement ID comes
  from MAX as the third-party ad placement ID.
- Format is decided by the DIO placement type: interstitial / rewarded video / inline (banner,
  medium rectangle, infeed, interscroller, inline). Rewarded grants the reward from `onAdCompleted`.
- Publishers can pass a custom DIO `AdRequest` through local extras under `dioAdRequest`.
- `getSdkVersion()` and `getAdapterVersion()` both return the DIO SDK version (`Controller.getVer()`).

### `app/` — test app only

Buttons per format (banner, medium rect, infeed, rewarded, interstitial, interscroller, inline).
AppLovin SDK key and MAX ad unit IDs are constants in `MainActivity`; DIO app `7729`.

## Dependencies & build

- `com.brandio.ads:sdk` and `com.applovin:applovin-sdk` appear in both `applovin-adapter/build.gradle`
  and `app/build.gradle` — keep them identical.
- AppLovin SDK 13.6.4+ requires minSdk 24, so the test app uses minSdk 24; the adapter module keeps 21.
- `./gradlew :app:assembleDebug` to build; `./gradlew :applovin-adapter:makeAar` produces
  `applovin-adapter/outputs/adapter-applovin-<version>.aar` (release only).

## Versioning and release notes — rules

- The adapter version (`version` in `applovin-adapter/build.gradle`) **always equals the DIO SDK
  version** it is built against, three-part (e.g. `5.8.1`). Bump it on every DIO SDK update.
- On **every** update (SDK bump, fix, feature) update all three files in the same change:
  [`CHANGELOG.md`](./CHANGELOG.md) (new section for the version), [`HANDOFF.md`](./HANDOFF.md)
  (current state, open problems, next steps) and this `CLAUDE.md` (versions, rules, structure).
- Commits: Conventional Commits; **no Co-Authored-By trailer, no mention of Claude.**
