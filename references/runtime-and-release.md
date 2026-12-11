# Runtime and release checks

## When OTA updates are configured

1. Identify the update service, runtime policy, build profiles and per-platform channel or equivalent routing. Record old and new native inputs, effective runtime values, and the runtime and channel in the actual binaries. A Git branch, marketing version, runtime version and build number are different settings.
2. Build a new binary for the SDK change. Verify native compatibility before any OTA rollout. If the runtime is assigned manually, use a distinct value for incompatible native inputs. With a derived policy, confirm it actually produces a distinct value. If the project has a fingerprint check, run it on comparable inputs and the build variants that will ship. Otherwise, compare native inputs and verify the resulting effective runtime values directly. Investigate unexpected matches, differences and skipped native inputs before promotion.
3. Check what bundle the old and new builds actually load. Verify offline embedded launch and matching runtime selection after reconnect under the project's configured policy. Use an authorized staging channel or a controlled fixture where available. Confirm that the old build cannot receive an update requiring the new native runtime and that the new build can load its compatible update. Record the result by platform and artifact.
4. For a JavaScript or asset-only request, check the installed binary's platform, runtime, update routing and native compatibility. For an asset resolved by Metro, verify that the update export supplies it or that the target binary already embeds the required asset. Use the installed `expo-updates` asset verifier where supported. Changes to compiled icons, native splash resources or other native build inputs require a new binary. Route to the native build plan if the changes require a new runtime.
5. Keep an eligible known-good update for each supported runtime. Use the project's rollout or rollback procedure and verify the resulting artifact and runtime. A native regression requires a new compatible binary for distribution.

[Runtime compatibility](https://docs.expo.dev/eas-update/runtime-versions/) · [Expo Updates with EAS Build](https://docs.expo.dev/build/updates/) · [Asset selection and verification](https://docs.expo.dev/eas-update/asset-selection/)

## When release readiness is in scope

- Verify the source that actually built. Connect the reviewed candidate, merged revision, required CI results, signed artifacts, build profiles and native configuration. Rerun affected checks if merged inputs, toolchain, signatures or packaging change the verified behavior.
- Verify release artifact IDs and versions, signatures, embedded app and extensions, effective minimum OS and Android SDK settings, and intended store tooling. Record installation or update-in-place evidence on the signed staging build when applicable. Check store processing if required for the release decision.
- State the readiness level earned by the evidence. Local release-mode simulator evidence supports a local verdict. Signed staging delivery, physical-device behavior and store processing each have their own results and artifacts. Keep promotion open for unresolved critical regressions in launch, data, identity, consent, native integrations or update compatibility.
