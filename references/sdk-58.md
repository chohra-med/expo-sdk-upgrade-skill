# Targeting Expo SDK 58

Use this on the hop into SDK 58. Read the release notes for earlier hops even if they are only intermediate milestones. Select a stable SDK 58 patch compatible with the app and record the exact resolved package versions. The following checks are conditional on what the app uses.

## Toolchain and build configuration

- SDK 58 targets React Native 0.88 and React 19.3. The versioned Expo reference lists Android 7+, compile SDK 37, target SDK 36, iOS 16.4+ and Xcode 26.4+ for the SDK 58 reference configuration. Check actual deployment targets, installed device OS, CI image, store requirements and required iOS SDK features separately. An app or dependency can impose a higher floor.
- Use a Node line supported by the target patch and CI image. The SDK 58 notes list 22.13+ on the 22 line, 24.3+ on the 24 line and 26 or higher, with odd-numbered releases unsupported. Check the package manager and transitive native toolchain in the actual build jobs.
- Audit scripts using custom `NODE_ENV` values to select configuration. The SDK 58 CLI normalizes this to its development or production mode, including custom build types. Verify the effective environment selection, public endpoints and feature flags for each affected build and update profile. Prefer the app's separate variant selector or supported environment mechanism.
- Compare Android Release minification with the previous build. The new template enables R8 by default. Launch the minified artifact and exercise reflection- or JNI-dependent integrations where used. Investigate keep rules with the library's documented requirements and the failure in the release artifact.

[SDK 58 reference](https://docs.expo.dev/versions/v58.0.0/) · [Release notes and tooling changes](https://expo.dev/changelog/sdk-58)

## iOS scene lifecycle

- Inspect the target template, its scene manifest, root window setup and delegate wiring. For CNG, verify this in generated output. In hand-maintained projects, merge the relevant template changes without replacing custom targets and capabilities. Remove the earlier `ios.enableSceneSupport` setting if present and obsolete for the resolved SDK.
- Trace each relevant URL, user activity, quick action and lifecycle callback from the UIKit entry point through Expo and any vendor integration. Expo forwards many scene events to `ExpoAppDelegate` and its subscribers. Preserve required `super` handling and prove the installed dependency still receives events. Check for duplicate forwarding before adding a manual callback. Stable generated code can still silently omit a handler.
- Run a normal launch, a cold link, a link while running, and a background return for affected routes. Check the intended destination, exactly one action and normal fallback. Verify sandbox external return and native extensions on the appropriate build and device when used. Check rotation, resizing, splash and safe-area behavior on applicable iOS versions.

[Scene migration guide](https://expo.fyi/ios-scene-lifecycle) · [SDK 58 orientation reference](https://docs.expo.dev/versions/v58.0.0/sdk/screen-orientation/)

## React Native, Router and package behavior

- Run types early. Resolve deep React Native imports and update refs to supported instance types. Audit removed APIs in both source and dependencies. For example, replace `InteractionManager` with scheduling that preserves the required timing and cancellation semantics. Verify modal and status bar appearance after migrating removed props.
- If the app uses Expo Router, inspect custom navigators, old native tab imports, deep links, back/dismiss behavior and iOS stack header insets. Check the first interactive content under any translucent header. For web, verify intended output and hosting. SDK 58 changed the default to server rendering when `web.output` is unset, which can change deployment requirements.
- Read the versioned changelog for modules the app actually uses. Examples of changed behavior include async file writes, foreground notification presentation, and fingerprinting's default preset. Verify any upgrade-specific storage migration with an install over the previous release. Run both notification handling and presentation tests where applicable.
- For OTA, review the effective runtime strategy. The `balanced` fingerprint preset changes how a fingerprint is computed. Using fingerprints to assign the runtime version remains a separate policy choice. Verify the fingerprint inputs and runtime built for each supported platform and variant, including native patches that may need explicit representation.

[SDK 58 upgrade guide](https://expo.dev/blog/how-to-upgrade-to-sdk-58) · [SDK 58 changelog](https://expo.dev/changelog/sdk-58) · [Runtime versions](https://docs.expo.dev/eas-update/runtime-versions/)
