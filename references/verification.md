# Verify an Expo SDK upgrade

## Inventory and execute

Build the test inventory from the app's screens and navigation configuration, including entry paths provided by route groups, links and notifications. Account for platforms, flags, permissions, signed-in or anonymous states and relevant locales. For routine hops, prioritize changed features and app-critical paths. For an app-wide sweep, give every reachable screen and relevant variant an explicit observation or an access gap.

| Area | Useful checks where applicable |
| --- | --- |
| Install and lifecycle | Fresh install, in-place upgrade with populated data, cold start, background/resume, offline launch and reconnect. Verify persisted data, auth and preferences after process restart. |
| Navigation and layout | Normal entry, return to the correct stack, gestures, modals, Android system Back and contextual Back, keyboard, insets, orientation and resizing. Check accessibility focus, large text and Reduce Motion. |
| Links and authentication | Cold and warm links, protected destinations, canceled and completed sign-in, preservation of pending destinations and return from external apps. Check invalid link fallback and duplicate triggers. |
| Content and input | Populated, empty, loading and error states, refresh/retry, scroll, keyboard and validation. Verify actual values and selected items after navigation round trips. |
| WebView and integrations | Use controlled content for reproducible probes and an authorized sandbox for provider behavior. Check the real bridge message and navigation event where relevant. Check contextual Back and native Back independently, preserved state, reloads, expected origins and single side effects. Keep synthetic, embedded and live-provider results distinct. |
| Native services | Permission grant and denial, push presentation and opening, extensions, files, storage and other changed native modules. Observe the actual service and device when the check requires them. |

Run critical cases on the app's supported platforms. Verify an initial Release launch before a full sweep. Bind evidence to the installed package, build variant, source identity, platform/OS, embedded or downloaded bundle, and fixture. If a local test build changes endpoints, signing or native config, document the differences and verify the components relevant to each tested claim. Use disposable test data and clean up temporary trust, services and device settings after capture.

## Prove gestures and measure performance

- Use visible, distinct targets or fixture content. To verify swipe, zoom, drag or a tap near another control, check the actual selected item, scale or viewport **while the view is open**. Then check dismissal, restored state and neighboring inputs separately. If a generated or synthetic input appears ineffective, confirm that it reached the target or replay with a native gesture or real input before assigning an app defect.
- Set accessibility preferences before launch when the dependency reads them at startup. Verify any promised live setting changes while the app is running. Observe both intermediate motion and the final interactive state.
- Compare equivalent Release builds on the same physical phone per platform. Hold OS, fixtures, network, update source, start/cache state and thermal conditions steady. Choose repeatable workloads and acceptance budgets before measuring. Repeat enough times to characterize typical results and variability. Compare cold launch to the first interactive screen, background resume, frame hitches or overruns during fixed interactions, and peak and settled memory under sustained use. Record per-run samples and the actual metric definitions. Treat new-device or new-OS compatibility as a separate check.
- Use the existing tracing setup or platform tooling such as Instruments on iOS and Perfetto or Macrobenchmark on Android. Filter crash and frame evidence to the app process, and retain relevant OS events separately. Simulator or emulator checks can establish the specific functional result observed. Leave device performance and real provider delivery open when their prerequisites are unavailable.

[Apple responsiveness metrics](https://developer.apple.com/documentation/xcode/improving-app-responsiveness) · [Android benchmark metrics](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-metrics)

## Classify defects before fixing

1. Save the original steps, expected behavior, build/device/fixture and first failure. Save relevant redacted screenshots, logs or traces. Screenshots establish visible states. Use recordings, events or measurements for motion, callbacks and performance.
2. Repeat on the same baseline and candidate conditions. Failure on both means pre-existing for those conditions. Candidate-only failure is evidence of a regression between the revisions. Isolate the responsible change before attributing it to the SDK. With no valid baseline or input, keep classification open.
3. Determine whether the divergence is in the rendered screen, client/native state, or an external result. Fix within scope and replay the failing case, a positive control, and affected adjacent cases. Rebuild and re-identify the artifact where the fix changes build inputs.

## Result template

Use one row per platform and case. A blocked or untested case should include the missing evidence and how to obtain it. Use N/A only with a reason.

| Case and expected result | Baseline result | Candidate result | Platform, artifact and fixture | Evidence and follow-up |
| --- | --- | --- | --- | --- |
| Cold app link opens the requested item exactly once | Pass | Fail before fix, pass on replay | Same phone, offline fixture, labeled baseline and rebuilt candidate | Capture launch and delivery counts for both. Rerun warm link and ordinary launch. |
