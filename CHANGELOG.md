# Changelog

Display.io custom adapter for AppLovin MAX, Android.

## 5.8.4

### Changed
- Built against Display.io SDK 5.8.4.

## 5.8.3

### Changed
- Built against Display.io SDK 5.8.3 and AppLovin SDK 13.7.1.
- The Display.io placement type is checked against the MAX ad format: interstitial and rewarded need an interstitial placement, ad views need a banner, infeed, interscroller or inline placement. A mismatch fails the load with `INVALID_CONFIGURATION` instead of leaving MAX waiting for a timeout.
- An ad view that fails to show reports `onAdViewAdDisplayFailed` instead of a load failure after the ad was already loaded.
- Initialization works when MAX passes no activity: the application context is used.
- Rewarded ads with a display creative now grant the reward when the close button countdown ends (Display.io SDK 5.8.3 fires completion for display interstitials). Interstitial completion never closes the ad.

### Removed
- Medium Rectangle placements are no longer supported. A MAX MREC ad unit can use a Display.io infeed placement.

## 5.8.1

### Changed
- Built against Display.io SDK 5.8.1 and AppLovin SDK 13.6.4.
- AppLovin SDK 13.6.4 requires Android API 24 (minSdk 24) in the app.
