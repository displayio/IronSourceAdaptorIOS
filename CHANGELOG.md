# Changelog

Display.io custom adapter for Unity LevelPlay (ironSource), iOS.

## 4.8.4

### Changed
- The adapter reports the DIO SDK version as its own version (it was a hard-coded constant), like the other Display.io adapters. Published together with DIOSDK 4.8.4.

## 4.8.3

### Changed
- Built against DIOSDK 4.8.3 and LevelPlay 9.8.0.
- Rewarded accepts display creatives too. DIOSDK 4.8.3 reports completion for display interstitials when the close button countdown ends, so the reward is granted then.
- Banner accepts only banner, infeed, interscroller and inline placements (it used to reject only interstitial and rewarded placements and let every other type through). An ad of an unexpected type is released and the load fails, instead of handing LevelPlay a view without a size.

### Removed
- Medium Rectangle placements. A 300x250 LevelPlay banner uses a Display.io infeed placement.

### Test app
- CocoaPods removed, dependencies come from Swift Package Manager. Two schemes: `IronSource_iOS` (DIOSDK with Meta Audience Network) and `IronSource_iOS-NoFAN` (DIOSDK-WithoutFBAudienceNetwork).

## 4.8.1

### Added
- Rewarded video. The reward is granted once, after the ad has been watched to the end and before the ad closes; closing early grants nothing.
- Rewarded slots only accept video and audio creatives. Any other creative is reported to LevelPlay as no fill, so users never sit through an ad that cannot reward them.

### Changed
- Built against DIOSDK 4.8.1 and IronSourceSDK (LevelPlay) 9.6.1.0.
- The adapter reports its own version to LevelPlay instead of the DIOSDK version.
- A banner placement now has to match the requested ad size (320x50 banner vs 300x250 infeed / medium rectangle); a mismatch fails the load instead of rendering the wrong size.

### Fixed
- Interstitial: LevelPlay received "ad closed" as soon as the video finished, while the ad was still on screen, so the app could resume behind it. "Closed" is now sent only when the user closes the ad.
- Interstitial: a show failure before the ad was displayed was never reported.
- Banner and infeed: the impression reached LevelPlay before the load, so apps saw "displayed" before "loaded".
- A banner destroyed while it was still loading was delivered anyway and counted an impression.
- Destroying a displayed banner reported a spurious "screen dismissed" event.
- Several banner or interstitial instances shared one ad object and could close or replace each other's ads.
