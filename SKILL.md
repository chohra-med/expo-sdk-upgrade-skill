---
name: expo-sdk-upgrade
description: Plans, applies, and verifies incremental Expo SDK upgrades in React Native apps, including upgrades to SDK 58. Use when planning an SDK bump, rehearsing a native migration, or investigating regressions after an Expo upgrade. Use the project's release workflow for OTA-only JavaScript or bundled asset changes.
---

# Expo SDK Upgrade

Use the repository's existing conventions and package manager. Work with the Expo app, current resolved SDK, requested target and supported platforms. For a planning request, inspect the existing project and return a plan without editing, installing, generating, or building. Use this skill for apps that already use Expo. A new Expo integration has its own workflow. For an OTA-only request, use the project's update procedure and the compatibility check in [runtime and release](references/runtime-and-release.md).

**Try it in your app repository**

Place the extracted `expo-sdk-upgrade` folder in your agent's skill directory. For Codex, use `.agents/skills/` in the repository. Open the app workspace and ask for the migration you want.

> Use `$expo-sdk-upgrade` to plan our upgrade to Expo SDK 58. Identify each SDK hop, native files we maintain, and the checks that could block release. Planning only.

## 1. Plan the upgrade

- Locate the app and the lockfile that resolves it. Record the source revision and local changes, resolved Expo/React/React Native versions, package manager, toolchain, build profiles, and supported platforms. Determine who owns the native project files on each platform from the actual build workflow. Preserve tracked and untracked native work.
- Choose the intended release version. If the target is “latest”, resolve it against Expo's current stable releases and state the exact choice. For a multi-SDK upgrade, normally plan one SDK hop at a time. Read the notes and toolchain requirements for each hop, including older CLI guidance when applicable. Call out unsupported intervening dependencies or toolchains and preserve a checkpoint at each validated hop. When other changes must land first, identify their revisions and use the combined pre-upgrade state as the comparison base.
- Read [migration mechanics](references/migration.md) for dependency alignment and native ownership. For a hop **into SDK 58**, also read [SDK 58 checks](references/sdk-58.md).
- If the app uses OTA updates or the request covers release readiness, plan the applicable [runtime and release checks](references/runtime-and-release.md) now. Identify the installed binaries, runtime policy, update routing and evidence needed after the hop.
- Define the success criteria and gaps from the app's actual entry points and integrations. Identify which checks need a release build, a physical device, a provider sandbox, or existing release infrastructure. Estimate scope from that inventory. A plan-only request ends here.

## 2. Establish the baseline

Reproduce the existing CI install and relevant checks before modifying the app. Capture a usable pre-upgrade build and record failures already observed. Record its build variant, runtime and loaded bundle if updates are enabled. Use the same evidence conditions for the candidate. Keep a baseline check visibly open if the old build, tooling, fixture or device is unavailable.

## 3. Migrate one hop

Align the Expo cohort and third-party packages, apply the hop's breaking changes, then update native projects according to their ownership. When a plugin touches a changing native entry point or template, test that integration in a scratch checkout before broad changes. Review manifest, lockfile, generated changes, patches and effective build settings. Verify a clean install, existing checks, and bundles for the supported platforms. Use the first failing layer to diagnose the problem before changing another layer.

**Launch every hop before calling it green.** Green JavaScript checks cannot see a config plugin that skipped a native init call, a JSI module built for the previous React Native interface, or a dependency that calls a removed React Native API. All three passed Jest, Doctor and bundle exports on a real SDK 58 upgrade and stopped the app at launch. Run the cheap pre-launch checks, then build natively, install, launch cold, walk the main journey and read the native log, as the [device run](references/device-run.md) describes.

## 4. Verify the candidate

Use [app verification](references/verification.md) for the comparison, defect replay, and evidence template. Walk the app's relevant screens and journeys with the actual candidate, including lifecycle, navigation, links, persisted data, and changed native integrations. Test functionality and performance independently. Use release builds and matched physical devices when making performance claims. If the project uses OTA updates or the request includes release readiness, apply [runtime and release checks](references/runtime-and-release.md).

## 5. Fix, recheck, and report

Repeat failures on the exact baseline and candidate under matched conditions. Preserve the observed failure before fixing it. Make the smallest in-scope change, rebuild if inputs changed, and rerun the failing case and affected checks. Carry unresolved baseline defects with their impact and keep unexercised cases open. Report the exact validated revision and artifacts, checks and caveats, open blockers, and whether the result is ready for the requested stage. A result is ready only after a passing device run on that exact revision for each supported platform, or with the missing run listed as an open blocker. Follow the repository's existing publication workflow and the user's scope.

Project-specific evidence stays with the project. If the skill missed a decision that would have caught a failure, generalize the lesson and test it separately from the app fix.

[Expo upgrade walkthrough](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/) · [Expo's upstream upgrade skill](https://github.com/expo/skills/tree/main/plugins/expo/skills/expo-upgrade)
