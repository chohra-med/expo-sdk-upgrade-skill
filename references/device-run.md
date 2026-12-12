# Launch the app after each hop

Install, Doctor, lint, types, Jest and bundle exports check JavaScript and package metadata. Jest mocks native modules, Doctor compares versions, and an export compiles JavaScript without loading native code. None of them runs config plugin output, a native module's binary interface or a dependency's code against the new React Native. A launch is the first check that does. Run the device run after each hop and again on the final revision. A hop without one is not validated.

## What only a launch shows

These three passed green checks (Jest 90 of 90, Doctor 19 of 20, both bundle exports) on a real SDK 55 to 58 upgrade, and each one stops the app at launch.

| Failure | Green checks saw | The launch showed | Cheap check before the build |
| --- | --- | --- | --- |
| A config plugin cannot find its insertion point in the new native template. `@react-native-firebase/app` 23.8.8 looks for the React Native start call, which SDK 58 moved from `AppDelegate.swift` to the scene delegate, so it warns and skips `FirebaseApp.configure()`. Prebuild still succeeds. | Nothing | `No Firebase App '[DEFAULT]' has been created` | Insertion check |
| A JSI module built for an older React Native interface. `react-native-nitro-modules` 0.35.4 implements `installJSIBindingsWithRuntime:`; React Native 0.88 declares only `installJSIBindingsWithRuntime:callInvoker:`. 0.37.2 implements it. | Nothing | Fatal `Failed to install Nitro` | Interface check |
| A dependency calls a React Native API the target removed. React Navigation 6 stack 6.4.1 and drawer 6.7.2 call `InteractionManager.createInteractionHandle`. | Nothing | `Cannot read property 'createInteractionHandle' of undefined`, then the error boundary | Removed API check |

## Cheap checks before the build

Run these in minutes on the candidate. They catch known failure shapes early. They do not replace the launch.

1. **Insertion check.** Generate the native projects in a scratch checkout and keep the output. Treat every plugin warning that says it skipped or could not find something as a failure. For each native SDK whose plugin edits an entry point, grep the generated file for its init call. Zero hits fails the hop.

   ```sh
   npx expo prebuild --platform ios --no-install 2>&1 | tee prebuild-ios.log
   grep -iE "skipping|unable to" prebuild-ios.log
   grep -c "FirebaseApp.configure()" ios/*/AppDelegate.swift
   ```

2. **Interface check.** List installed modules that install JSI bindings, such as Nitro modules and the libraries built on them. Record each installed version and the React Native versions its release notes support. Compare the selector the target React Native declares with the one the module implements. A module that implements only a signature the target no longer declares fails at launch. Upgrade it to a release that supports the target.

   ```sh
   grep -A1 installJSIBindingsWithRuntime node_modules/react-native/ReactCommon/react/nativemodule/core/platform/ios/ReactCommon/RCTTurboModuleWithJSIBindings.h
   grep -rn --include=*.mm "installJSIBindingsWithRuntime" node_modules/react-native-nitro-modules
   ```

3. **Removed API check.** For each API the target's release notes remove, grep the installed runtime dependencies, not only the app source: `grep -rln "createInteractionHandle" node_modules/@react-navigation`.

## The device run

1. **Build natively from the candidate.** Regenerate or update the native projects by their ownership, install pods with the project's pinned tooling, then build Release, or a development build when you need the dev client. A missing secret file is not a reason to skip: write a local stand-in outside version control, such as a placeholder Firebase config, so the plugins and the native build run.
2. **Install cold.** Uninstall any earlier build from the simulator, emulator or device, then install the new artifact.
3. **Launch and wait for the first interactive screen.** Take a screenshot.
4. **Walk the main journey.** Use the app's critical path, for example onboarding, sign-in, home and one core action. Screenshot each screen. An error boundary or a blank screen fails the run even when the process stays alive.
5. **Read the native log** for the launch and the journey. Any fatal error or unhandled JS exception fails the hop.

   ```sh
   # iOS simulator
   xcrun simctl spawn <udid> log show --last 10m --predicate 'process == "<App>"' | grep -E "Unhandled JS Exception|RCTFatal|Terminating app"
   # Android
   adb logcat -d | grep -E "FATAL EXCEPTION|ReactNativeJS"
   ```

6. **Record** the artifact, platform and OS, journey, screenshots and log lines in the [result template](verification.md).

Repeat a failure on the baseline built with the same toolchain before you call it an SDK regression. A third-party Swift compile error that the baseline build also hits under the same Xcode is a toolchain finding. If you cannot build or launch for a platform, report its device run as open with what is missing, never as passed.

[Prebuild](https://docs.expo.dev/workflow/prebuild/) · [Local production build](https://docs.expo.dev/guides/local-app-production/) · [Viewing logs](https://docs.expo.dev/workflow/logging/)
