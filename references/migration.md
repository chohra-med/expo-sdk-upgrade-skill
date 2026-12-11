# Migration mechanics

## Read the effective project first

- Identify each Expo app in a workspace, the root or app-level lockfile, and where each CLI command resolves its dependencies. Use the resolved `expo` package to determine the SDK. An old `sdkVersion` setting can be stale.
- Inspect app config, CI and build profile inputs. Compare resolved React, React Native, router, native modules, config plugins, Expo modules, and test/rendering packages. Record Node and package-manager versions where install actually runs, plus the native tools from build logs. Use the existing toolchain manager.
- For older SDKs, use the historical changelog, archived CLI or template instructions, and an isolated compatible environment. Check where each hop changes the React Native architecture, engine, module compatibility or OS support floor. SDK 55 and later require the New Architecture. Older platforms and APIs may need a dependency replacement or a scoped workaround before the next hop.
- Determine native ownership independently for iOS and Android. A generated directory can be present in Git, and an ignored directory can contain hand changes. Confirm what CI builds and what config/plugins can reproduce.

[SDK release notes](https://expo.dev/changelog) · [SDK version reference](https://docs.expo.dev/versions/latest/) · [New Architecture](https://docs.expo.dev/guides/new-architecture/)

## Align dependencies for the current hop

1. Use the project's package manager to select a compatible Expo release within the target SDK and record the lockfile's exact version. Use the **installed target Expo CLI** for `expo install --fix` where that SDK supports it. For example, with npm and an installed workspace binary, use `npm exec --no -- expo install --fix` from the Expo app. Use the corresponding local executable for other package managers. Inspect both manifest and lockfile diffs for unintended dependency movement.
2. Check vendor peer ranges, compatibility notes and shipped native/plugin code when upgrading affected integrations. Treat peer compatibility, generated code, native build and runtime delivery as separate checks. Check duplicate React/RN/native-module resolutions and adjust overrides, package-manager exclusions or patches only with evidence. For an obsolete patch, test the behavior it protected after removing it. Update Metro, Babel, TypeScript, Router and test configuration where the release notes or actual failures require changes.
3. Reinstall with the candidate lockfile in a clean environment using the repository's immutable install command. Confirm postinstall patches still apply and check the same management and runtime versions in CI. Run the project's Expo Doctor command or use an explicit Doctor version compatible with the hop. Record failed, skipped and excluded checks and their impact. A warning needs a diagnosis and a disposition even when the build succeeds.
4. Run existing lint, type and test checks. Compare test discovery and important assertions if a renderer or test runner changed. Export the JS bundle for each supported target via the version-appropriate Expo CLI and the intended public environment values. Export success establishes bundling. Native build, launch and application checks follow.

## Update native projects

| Ownership | Procedure |
| --- | --- |
| Continuous Native Generation (CNG) | Confirm config and plugins reproduce required native customizations. For SDKs with Prebuild, check the installed CLI's help. Generate the intended platform in an isolated checkout. Use clean generation only where the existing files are disposable and recoverable. For a generation-only spike, use `--no-install` where supported and review any manifest or lockfile changes before proceeding. Recreate generated native inputs after reinstalling dependencies if a later build needs them. |
| Hand-maintained native projects | Preserve the native tree and apply the relevant source-to-target native diffs. Compare the target template alongside custom app and extension targets, settings and capabilities. Update Pods and other native dependencies with the project's pinned tooling. |
| Mixed or unclear | Apply the correct procedure per platform. Compare the generated template in a scratch checkout while ownership is unresolved. Preserve the working native data. |

For a template-sensitive plugin, compare the released source and target templates and the actual generated app. Check that the plugin generates stable output when repeated, and that layering it on an existing tree adds no duplicate registration where the project uses that mode. Trace each expected callback to its consumer in the built app. Test a valid input, a non-matching input and single delivery where the event can reach multiple entry points.

Inspect the built artifacts for native settings affected by the upgrade. Depending on the app, check iOS deployment targets, extension embedding, signing and entitlements, and Android effective SDK levels, merged permissions, manifests, backup exclusions and referenced resources. Detect startup failures in the first usable screen before starting broad regression checks. Take a new development build when its native dependencies changed. Use the intended release variant to test candidate behavior and distinguish a local, ad hoc or simulator artifact from a signed distribution build.

[Continuous Native Generation](https://docs.expo.dev/workflow/continuous-native-generation/) · [Native project upgrade helper](https://docs.expo.dev/bare/upgrade/)
