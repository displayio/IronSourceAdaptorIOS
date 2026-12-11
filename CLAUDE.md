# CLAUDE.md

Guidance for working in this repository.

## What this repo is

A **DIO (display.io / Brandio) custom adapter for IronSource LevelPlay mediation**, iOS, Objective-C.
Remote: `displayio/IronSourceAdaptorIOS`.

> **The adapter is the product.** The Xcode app target is only a manual test harness for it.

### `DDIOAdapterIronSource/` — the actual deliverable

The custom network adapter that bridges IronSource LevelPlay to the DIO SDK. This is what
ships and what changes here matter. It implements IronSource's custom-adapter protocols
(`ISBaseNetworkAdapter`, `ISBaseBanner`, `ISBaseInterstitial`, `ISBaseRewardedVideo`) and drives
`DIOSDK` placements underneath.

- `ISDIOCustomAdapter.{h,m}` — network adapter registration / init. `adapterVersion` and
  `networkSDKVersion` both return the DIOSDK version (`getSDKVersion`): the adapter version always equals the SDK version, nothing to bump.
- `ISDIOCustomInterstitial.{h,m}` — interstitial: loads a `DIOInterstitialPlacement` ad and
  maps DIO ad events to the IronSource `ISInterstitialAdDelegate`. `adDidClose` is sent only on
  `DIOAdEventOnClosed`, never on `OnAdCompleted` (completion only sends `adDidEnd`, once).
- `ISDIOCustomRewardedVideo.{h,m}` — rewarded: same flow on an interstitial (or deprecated
  rewarded-video) placement. Any creative, display included (since 4.8.3 DIOSDK fires
  `OnAdCompleted` for display when the close countdown ends); `adRewarded` fires once, on
  `OnAdCompleted`, before `adDidClose`.
- `ISDIOCustomBanner.{h,m}` — banner / infeed (300x250) / interscroller / inline: accepts only
  those placement types (interswipe excluded, as on Android; Medium Rectangle unsupported since
  4.8.3) and returns the view via `ISBannerAdDelegate`. An ad of any other `adUnitType` is finished
  and the load fails. Rejects a placement that does not match the requested
  size (banner placement in a 300x250 slot and vice versa). `adDidOpen` is posted one main-loop
  pass later, because DIOSDK marks the impression synchronously in `didMoveToWindow`, i.e. while
  LevelPlay is still handling `adDidLoadWithView`. `destroyAdWithAdData` cancels a load in flight.

All adapter state lives in instance properties: LevelPlay creates one adapter object per
instance, so file-level globals leak ads between instances.

Config keys read from LevelPlay: `dio_app_id` (app level), `dio_placement_id` (instance level).
LevelPlay custom network key: `15bfd7489`. Consent is not set by the adapter — DIOSDK reads the
IAB keys the publisher's CMP writes.

### `IronSource_iOS/` — test app only

A demo app used to manually verify the adapter (interstitial, rewarded, banner 320x50,
interscroller, infeed). **Not a shipped artifact.** Treat changes here as test scaffolding.
Real LevelPlay ad unit IDs live as constants in `ViewController.m` (`kAdUnit*`); `kAdUnitNative`
is reserved for future use.

Banner and infeed behave the same: the format button loads, its Show button displays. The main
screen has a global **Use Feed** switch under the logos (on by default):
- on — Show opens banner / infeed in `FeedViewController` (ad at row 5); interscroller always
  opens the feed;
- off — interscroller still opens the feed, Show places banner / infeed in an ad slot on the main
  screen between the last button row and the version labels, so they never cover a control.

## Dependencies & build

- Swift Package Manager only (CocoaPods removed in 4.8.3):
  `Unity-Mediation-iAds-Swift-Package` 9.8.0 (product `UnityMediationSDK`, pulls AdQuality) and
  `displayio/DIOSDK` 4.8.3.
- Two app targets/schemes with the same sources, so both published variants get tested:

| Scheme | DIOSDK product | Bundle id |
|---|---|---|
| `IronSource_iOS` | `DIOSDK` (brings `FBAudienceNetwork`) | `com.DisplayIO.IronSource-iOS` |
| `IronSource_iOS-NoFAN` | `DIOSDK-WithoutFBAudienceNetwork` | `com.DisplayIO.IronSource-iOS.nofan` |

  A source file added to the app must go into both targets.

```bash
xcodebuild -project IronSource_iOS.xcodeproj -scheme IronSource_iOS \
  -sdk iphonesimulator -configuration Debug -destination 'generic/platform=iOS Simulator' build
xcodebuild -project IronSource_iOS.xcodeproj -scheme IronSource_iOS-NoFAN \
  -sdk iphonesimulator -configuration Debug -destination 'generic/platform=iOS Simulator' build
```

Meta check for the NoFAN build: the `.app` has no `FBAudienceNetwork.framework` and the app
binary does not link it (`otool -L`).

## Things to know

- **IronSource 8+/9.x is LevelPlay only** — the legacy mediation API (`ISBannerView`,
  `[IronSource loadInterstitial]`, global delegates) was removed. The test app uses the
  LevelPlay `LPM*` classes (`LPMInterstitialAd`, `LPMBannerAdView`, `LPMInitRequest`).
  The adapter side uses the `ISBase*` custom-adapter protocols (unchanged across the bump).
- Test IDs in the app: LevelPlay appKey `2899db815` ("DIO App iOS v2"), DIO appId `7729`.
  The old app `1df03dc05` ("DIO App iOS (old)") is rejected by LevelPlay init with
  "Invalid Application" (2140) — do not switch back to it.
- LevelPlay test units ("DIO App iOS v2", DisplayIO instances with `dio_app_id` = `7729`):

| Ad unit | Ad unit ID | DIO placement |
|---|---|---|
| Interstitial | `3y98oeuomvtgj1bw` | 5197 (interstitial video) |
| Rewarded | `qfg6631ek1iqdnxg` | 5197 (interstitial video) |
| Banner (320x50) | `1eyeni5hr976t06u` | 15770 (banner video) |
| Infeed (300x250) | `fg0sfdrx050iih6q` | 5134 (infeed video) |
| IS — interscroller | `xu0a4x9dm9fa4ey2` | 7022 (interscroller video) |

- LevelPlay custom adapters are not listed in the Integration Test Suite, so the adapter version
  cannot be checked there.
- The LevelPlay account also holds an extra custom network "display.io inc" (`15c135dd5`); whether to
  remove it is undecided.
- The publishing copy of the adapter lives in `~/Desktop/iOSWork/iOSMediationAdapters/IronSource`
  (SPM product `IronSource-DIO-Adapter`, with and without Meta); sync `DDIOAdapterIronSource/`
  there when releasing. All iOS adapters are published together under one tag.
- On **every** update update [`CHANGELOG.md`](./CHANGELOG.md) and this `CLAUDE.md` in the same
  change. There is no handoff file: `HANDOFF.md` is gitignored, do not create it.
- Commits: Conventional Commits; **do not add a Co-Authored-By trailer and do not mention Claude
  in commit messages.**
