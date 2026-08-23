# posthog-ios Fabric session replay masking fix

A standalone record of a small patch to [posthog-ios](https://github.com/PostHog/posthog-ios) that fixes session replay masking for React Native apps running the New Architecture (Fabric).

## The bug

posthog-ios decides what to redact in session replay screenshots by matching view classes, and for React Native it only knows the old architecture classes: `RCTTextView` and `RCTImageView`.

React Native 0.82+ removed the old architecture entirely. On the New Architecture (Fabric), text renders as `RCTParagraphComponentView` and images as `RCTImageComponentView`. Neither matches, so:

- Nothing rendered as text is masked. Session replays record every label, balance, amount, and merchant name in the clear, even with `maskAllTextInputs` enabled. Only real UIKit text inputs (such as `UITextField`) stay masked.
- Images mostly still get masked, but only through a side door: the Fabric image view embeds a `UIImageView` subclass that the generic `UIImageView` branch happens to catch.

react-native-svg content (`RNSVGSvgView`) is not matched by anything either.

As of 2026-08-23 the bug is present on upstream `main` (latest release 3.69.8), and we found no existing issue or PR covering it.

posthog-android is not affected: it masks any `TextView`, and React Native's `ReactTextView` is a `TextView` subclass.

## The fix

About 26 lines in `PostHog/Replay/PostHogReplayIntegration.swift`:

- Resolve three more classes by name: `RCTParagraphComponentView`, `RCTImageComponentView`, and `RNSVGSvgView` (the integration already uses `NSClassFromString` for the legacy classes, so an app without React Native is unaffected).
- Mask `RCTParagraphComponentView` under `maskAllTextInputs`, matching how the legacy `RCTTextView` is handled.
- Mask `RCTImageComponentView` and `RNSVGSvgView` under `maskAllImages`, matching the legacy `RCTImageView`.

The patch also adds `PostHogTests/PostHogReactNativeMaskingTest.swift`, which registers plain `UIView` stubs under the real Objective-C runtime names and asserts that `collectMaskableRects` picks each class up under its matching flag only. No React Native dependency is needed in the test bundle.

## Where the fix lives

| Artifact | Location |
|---|---|
| Upstream PR | [PostHog/posthog-ios#777](https://github.com/PostHog/posthog-ios/pull/777) |
| Upstream PR branch (rebased on posthog-ios `main`) | [`ivdezine/posthog-ios` branch `fix/react-native-new-arch-fabric-masking`](https://github.com/ivdezine/posthog-ios/tree/fix/react-native-new-arch-fabric-masking) |
| Production pin used by our app (patch applied to 3.58.1) | [`ivdezine/posthog-ios` tag `3.58.1-amanah.1`](https://github.com/ivdezine/posthog-ios/releases/tag/3.58.1-amanah.1) |
| The patch itself | [`posthog-ios-fabric-masking.patch`](posthog-ios-fabric-masking.patch) in this repo |
| Draft of the upstream PR | [`UPSTREAM_PR.md`](UPSTREAM_PR.md) in this repo |

## Applying the patch

From a posthog-ios checkout:

```
git am posthog-ios-fabric-masking.patch
```

Or, for a CocoaPods app that needs the fix today, pin the pod to the patched tag (the podspec version stays `3.58.1`, so it satisfies the `~> 3.58.1` constraint declared by `posthog-react-native-session-replay`):

```ruby
pod 'PostHog', :git => 'https://github.com/ivdezine/posthog-ios.git', :tag => '3.58.1-amanah.1'
```

## Upstream status

The fix was submitted upstream as [PostHog/posthog-ios#777](https://github.com/PostHog/posthog-ios/pull/777) on 2026-08-23, after validating the patched build on device (in line with PostHog's contribution policy of proving changes end to end). [`UPSTREAM_PR.md`](UPSTREAM_PR.md) preserves the submitted body.

## Background

Found during device validation of the Amanah Budget iOS app (React Native 0.85, Expo SDK 56): session replays showed the entire net worth screen fully legible despite `maskAllTextInputs` and `maskAllImages` both being on. The exposure was limited to our internal staging build; masking is decided in native code, so the fix ships in a binary, not over the air.

## License

posthog-ios is MIT licensed. The patch in this repo modifies that code and is offered under the same MIT terms (see [LICENSE](LICENSE)).
