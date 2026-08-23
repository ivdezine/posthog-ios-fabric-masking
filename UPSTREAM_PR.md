# Draft upstream PR

Target: `PostHog/posthog-ios`, base `main`, head `ivdezine:fix/react-native-new-arch-fabric-masking`.

Status: opened as [PostHog/posthog-ios#777](https://github.com/PostHog/posthog-ios/pull/777) on 2026-08-23, after on-device validation of the patched build (internal staging build 78). The body below is the submitted text.

---

## Title

```
fix(replay): mask React Native New Architecture (Fabric) text and image views
```

## Body

### :bulb: Motivation and Context

Session replay masking matches view classes, and for React Native it only knows the old architecture classes `RCTTextView` and `RCTImageView`. React Native 0.82+ removed the old architecture, and on the New Architecture (Fabric) text renders as `RCTParagraphComponentView` and images as `RCTImageComponentView`. Neither matches, so on any current React Native app:

- Nothing rendered as text is masked. Replays record every label, balance, and merchant name in the clear even with `maskAllTextInputs` enabled; only real UIKit text inputs stay redacted.
- Images mostly get masked only through a side door: the Fabric image view embeds a `UIImageView` subclass that the generic `UIImageView` branch happens to catch. This PR makes the image view match by its component class directly.
- react-native-svg content (`RNSVGSvgView`) is not matched by anything.

We hit this in production hardening of a React Native 0.85 finance app: with both mask flags on, replays showed the full net worth screen legible. We could not find an existing issue or PR covering the Fabric classes.

The change mirrors the existing pattern exactly: three more `NSClassFromString` lookups, with `RCTParagraphComponentView` gated on `maskAllTextInputs` (like the legacy `RCTTextView`) and `RCTImageComponentView` plus `RNSVGSvgView` gated on `maskAllImages` (like the legacy `RCTImageView`). Apps without React Native are unaffected since the classes simply do not resolve.

If you would prefer to treat react-native-svg as out of scope for the core RN fix, happy to split `RNSVGSvgView` into a separate PR.

(posthog-android is not affected: it masks any `TextView`, and React Native's `ReactTextView` is a `TextView` subclass.)

### :green_heart: How did you test it?

- Reproduced the leak on device: React Native 0.85 (Expo SDK 56) app with session replay enabled, `maskAllTextInputs` and `maskAllImages` on; all rendered text was legible in recorded replays.
- Applied this change on top of 3.58.1, pinned the patched pod into the app, and validated on device (internal staging build 78, 2026-08-23) that recorded replays mask text, images, and SVG content: the same net worth flow that previously recorded fully legible now records fully redacted.
- Added `PostHogTests/PostHogReactNativeMaskingTest.swift`. The integration resolves the RN classes by name, so the suite registers plain `UIView` stubs under the real Objective-C runtime names and asserts `collectMaskableRects(in:)` returns each stub's rect under its matching flag only (and nothing with both flags off). No React Native dependency needed.
- Honest limitation: this machine cannot run `make lint` / `make test` / `make buildSdk` locally (macOS 12, Xcode 14.2, below the required 16.1), so we are relying on CI for the full suite. The patch and test mirror the surrounding code style closely.

### :pencil: Checklist

- [x] I reviewed the submitted code.
- [x] I added tests to verify the changes.
- [ ] I updated the docs if needed. (Happy to update the session replay privacy docs if you point me at the right page; the behavior change is "masking now also covers Fabric and react-native-svg views", which is what users already expect the flags to mean.)
- [x] No breaking change or entry added to the changelog.

### If releasing new changes

- [x] Changeset file added (`.changeset/fabric-replay-masking.md`, patch bump). Written by hand in the same format `pnpm changeset` generates, since this machine cannot run the toolchain.

### 🤖 Agent context

**Autonomy:** Human-driven (agent-assisted)

- Directed by @ivdezine (assign as PR assignee / DRI). Built with Claude Code (Claude Fable 5) during device validation and hardening of our app's session replay rollout.
- Decisions along the way: gated `RCTParagraphComponentView` on `maskAllTextInputs` rather than introducing a new flag, to match the legacy `RCTTextView` handling; kept `RNSVGSvgView` in scope because SVG frequently carries sensitive user content in RN apps (charts, QR codes), while offering to split it out; wrote the test with ObjC-named stub classes instead of adding a React Native dev dependency to the test bundle.
- The commit is authored by the human driver; agent assistance is disclosed in this section rather than in commit trailers.

---

## Mechanics used when opening

- Opened from `ivdezine:fix/react-native-new-arch-fabric-masking` against `PostHog/posthog-ios:main` with `gh pr create --repo PostHog/posthog-ios --base main --head ivdezine:fix/react-native-new-arch-fabric-masking`.
- The assignee could not be set via the API (outside contributors lack that permission on the upstream repo); the body names the human driver (DRI) instead, per the template's intent.
- Commit signing: the branch commit is SSH-signed and shows Verified on GitHub (ed25519 signing key registered on the ivdezine account, 2026-08-23).
