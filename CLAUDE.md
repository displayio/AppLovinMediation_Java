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
- The DIO placement type must match the MAX format, checked before the request: interstitial and
  rewarded need an `INTERSTITIAL` placement, ad views need `BANNER`, `INFEED`, `INTERSCROLLER` or
  `INLINE` (`AD_VIEW_TYPES`). A mismatch fails the load with `INVALID_CONFIGURATION`. Medium
  Rectangle is unsupported since 5.8.3.
- `onAdCompleted`: interstitial ignores it (only `onClosed` hides the ad); rewarded grants the reward
  from it. Since DIO SDK 5.8.3 display interstitials fire it when the close button countdown ends.
- Ad view display failure goes to `onAdViewAdDisplayFailed`, never to a load-failure callback.
- `initialize` uses the application context when MAX passes no activity.
- Publishers can pass a custom DIO `AdRequest` through local extras under `dioAdRequest`.
- `getSdkVersion()` and `getAdapterVersion()` both return the DIO SDK version (`Controller.getVer()`).

### `app/` — test app only

Buttons per format (banner, infeed, rewarded, interstitial, interscroller, inline).
AppLovin SDK key and MAX ad unit IDs are constants in `MainActivity`; DIO app `7729`.

## Dependencies & build

- `com.brandio.ads:sdk` and `com.applovin:applovin-sdk` appear in both `applovin-adapter/build.gradle`
  and `app/build.gradle` — keep them identical.
- Current versions: DIO SDK 5.8.3 · AppLovin SDK 13.7.1 · adapter 5.8.3.
- AppLovin SDK 13.6.4+ requires minSdk 24, so the test app uses minSdk 24; the adapter module keeps 21.
- `./gradlew :app:assembleDebug` to build; `./gradlew :applovin-adapter:makeAar` produces
  `applovin-adapter/outputs/adapter-applovin-<version>.aar` (release only).

## Versioning and release notes — rules

- The adapter version (`version` in `applovin-adapter/build.gradle`) **always equals the DIO SDK
  version** it is built against, three-part (e.g. `5.8.1`). Bump it on every DIO SDK update.
- On **every** update (SDK bump, fix, feature) update both files in the same change:
  [`CHANGELOG.md`](./CHANGELOG.md) (new section for the version) and this `CLAUDE.md` (versions,
  rules, structure). There is no handoff file: `HANDOFF.md` is gitignored, do not create it.
- Commits: Conventional Commits; **no Co-Authored-By trailer, no mention of Claude.**

## Runtime testing — not possible right now

- AppLovin rejects the test app's SDK key (`SDK key ... is rejected by AppLovin`): the test account
  appears suspended, MAX returns no ads and never calls the adapter. There are no working MAX ad
  units with the Display.io custom network.
- Releases are verified by build only: the adapter and test app build (debug + release) and the
  release AAR keeps `DisplayIOMediationAdapter` with its original name and all MAX entry points.
- To test at runtime: a valid AppLovin SDK key and MAX ad units with the Display.io custom network
  (`app_id` = DIO app ID, placement ID per ad unit) for interstitial, rewarded and banner.
