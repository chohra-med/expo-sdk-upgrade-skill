<div align="center">

<img src="docs/images/hero-light.png" alt="An agent skill for Claude Code and Codex: upgrade Expo one hop at a time, then launch it. Below, the five stations of the Casa Factory line, where this skill works at the plan station, as run on 12 Dec 2026 on pull request 30 of the open-source Expo boilerplate: plan, 3 hops and 7 checks; build, one commit per hop; test, Jest 90 of 90 green; evidence, 3 launch failures caught on a simulator; CI/CD, the 4 workflow steps ran locally first, then GitHub Actions passed on pull request 30 on Node 22. Dark mode (pull request 32) and German (pull request 33) ran the same line." width="100%">

**Your agent plans, runs and checks Expo SDK upgrades against a baseline.**

An agent skill for Claude Code and Codex that plans, applies and verifies incremental Expo SDK upgrades in React Native apps, SDK 58 included. It normally moves one SDK at a time and checks every candidate build against a baseline captured before anything changed.

It works on the line of [**Casa Factory**](https://casainnov.com/casa-factory?utm_source=github&utm_medium=readme&utm_campaign=expo-sdk-upgrade-skill), a software factory for AI coding agents. On 12 Dec 2026 its five stations (plan, build, test, evidence, CI/CD) ran three tickets on the open-source [Expo boilerplate](https://github.com/chohra-med/expo_boilerplate): [SDK 55 to 58](https://github.com/chohra-med/expo_boilerplate/pull/30), where this skill did the planning and the checks, then [dark mode](https://github.com/chohra-med/expo_boilerplate/pull/32) and [German](https://github.com/chohra-med/expo_boilerplate/pull/33).

[![license](https://img.shields.io/github/license/chohra-med/expo-sdk-upgrade-skill.svg)](LICENSE)
[![stars](https://img.shields.io/github/stars/chohra-med/expo-sdk-upgrade-skill.svg?style=social)](https://github.com/chohra-med/expo-sdk-upgrade-skill)

Created by [**Malik Chohra**](https://getwireai.com?utm_source=github&utm_medium=readme&utm_campaign=creator) · [Code Meet AI newsletter](https://codemeetai.substack.com?utm_source=github&utm_medium=readme&utm_campaign=newsletter)

Sponsored by [AI Mobile Launcher](https://aimobilelauncher.com?utm_source=github&utm_medium=readme&utm_campaign=sponsor) and [CasaInnov](https://casainnov.com?utm_source=github&utm_medium=readme&utm_campaign=sponsor)

</div>

---

## What each factory station did on the run

- **Plan:** the skill read the app and split SDK 55 to 58 into 3 hops, with 7 checks to pass before a hop counts as green.
- **Build:** one commit per hop on the upgrade branch ([PR #30](https://github.com/chohra-med/expo_boilerplate/pull/30)).
- **Test:** Jest 90 of 90 green, both bundle exports built, expo-doctor 19 of 20.
- **Evidence:** a Release build on an iPhone 17 simulator, cold launch, the main journey and the native log. This station caught the 3 launch failures the tests missed.
- **CI/CD:** GitHub Actions was off on the repo during the run, so the 4 workflow steps (install, type check, lint, tests) ran locally. Once Actions was on, the CI run on PR #30 passed on Node 22, and #30 merged the same day.

Dark mode ([PR #32](https://github.com/chohra-med/expo_boilerplate/pull/32)) and German ([PR #33](https://github.com/chohra-med/expo_boilerplate/pull/33)) went through the same five stations the same day. Both are merged.

## Start

**1. `cd` to the folder that holds your app repository, then clone.** The commands in step 2 expect the clone and the app side by side.

```bash
git clone https://github.com/chohra-med/expo-sdk-upgrade-skill.git
```

<br>

**2. Copy the skill into your agent's skill folder.** Keep the folder name `expo-sdk-upgrade`. Pick one.

Claude Code, for all your projects (run from that same folder, the parent of the clone):

```bash
mkdir -p ~/.claude/skills/expo-sdk-upgrade
cp -R expo-sdk-upgrade-skill/SKILL.md expo-sdk-upgrade-skill/references ~/.claude/skills/expo-sdk-upgrade/
```

Claude Code, for one app (run from the app repository root):

```bash
mkdir -p .claude/skills/expo-sdk-upgrade
cp -R ../expo-sdk-upgrade-skill/SKILL.md ../expo-sdk-upgrade-skill/references .claude/skills/expo-sdk-upgrade/
```

Codex (run from the app repository root):

```bash
mkdir -p .agents/skills/expo-sdk-upgrade
cp -R ../expo-sdk-upgrade-skill/SKILL.md ../expo-sdk-upgrade-skill/references .agents/skills/expo-sdk-upgrade/
```

<br>

**3. Open the app workspace and ask for the migration you want.** This is the sample prompt from `SKILL.md`:

```text
Use $expo-sdk-upgrade to plan our upgrade to Expo SDK 58. Identify each SDK hop, native files we maintain, and the checks that could block release. Planning only.
```

`$expo-sdk-upgrade` is how Codex mentions a skill. In Claude Code, send the same request without the `$`: Claude loads the skill when the request matches its description.

"Planning only" means what it says. The agent inspects the project and returns a plan, with no edits, installs, generation or builds. Drop those two words when you want it to run the upgrade.

<br>

<img src="docs/images/flow-light.png" alt="One run, five stages: plan, baseline, one hop, verify, fix and report. Stage 3 aligns dependencies, then builds and launches the app. A plan-only request ends after the plan; the next SDK hop restarts at stage 3 from a validated checkpoint." width="100%">

## What it found on a real app

The skill took the open-source [Expo boilerplate](https://github.com/chohra-med/expo_boilerplate) from SDK 55 to 58 ([PR #30](https://github.com/chohra-med/expo_boilerplate/pull/30)). The JavaScript checks looked fine: Jest 90 of 90, both bundle exports, and expo-doctor 19 of 20 (the one miss flags packages that should not be installed directly). Then a Release build on an iPhone 17 simulator would not start.

| What broke | What the native log said |
| --- | --- |
| The React Native Firebase config plugin could not find its insertion point in the SDK 58 `AppDelegate.swift`, so `FirebaseApp.configure()` never ran. | `No Firebase App '[DEFAULT]' has been created` |
| `react-native-nitro-modules` 0.35.4 does not implement the selector React Native 0.88 calls. | `Failed to install Nitro` |
| React Navigation 6 stack and drawer call `InteractionManager.createInteractionHandle`, which React Native removed. | `Cannot read property 'createInteractionHandle' of undefined` |

No JavaScript check can see these three. So the skill now builds and launches every hop before it calls the hop green, with three cheap checks before the build ([`references/device-run.md`](references/device-run.md)).

<img src="docs/images/gap-light.png" alt="What each check saw on SDK 58, Expo boilerplate PR 30. Left, the JavaScript checks run in Node with no app on a device looked fine: Jest 90 of 90 green, both bundle exports built, expo-doctor 19 of 20. Right, the device run, a Release build with a cold launch and the native log, caught 3 launch failures: Firebase never configured, Nitro modules failed to install, and createInteractionHandle is gone. Every hop now launches before it counts as green." width="100%">

With local workarounds for the three, the device run walked the whole journey on SDK 58. These are its screens. The real fixes are now three commits in PR #30 ([`b632d2e`](https://github.com/chohra-med/expo_boilerplate/commit/b632d2e) Firebase, [`2e21965`](https://github.com/chohra-med/expo_boilerplate/commit/2e21965) Nitro 0.37.2, [`641bf2a`](https://github.com/chohra-med/expo_boilerplate/commit/641bf2a) React Navigation), and a fresh Release build with them launches and walks the same journey.

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/run/01-welcome.png" alt="Welcome screen of the Expo boilerplate on SDK 58" width="200"><br><sub>Cold launch reaches the welcome screen.</sub></td>
    <td align="center" width="33%"><img src="docs/images/run/04-questionnaire-1.png" alt="Onboarding questionnaire, first question" width="200"><br><sub>Onboarding asks its first question.</sub></td>
    <td align="center" width="33%"><img src="docs/images/run/09-login-filled.png" alt="Login screen with demo credentials filled in" width="200"><br><sub>Sign-in, against a local mock API.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/run/12-home.png" alt="Home screen after sign-in" width="200"><br><sub>Home after sign-in.</sub></td>
    <td align="center" width="33%"><img src="docs/images/run/13-todos.png" alt="Todos screen with 110 active and 90 completed" width="200"><br><sub>Todos: 110 active, 90 completed.</sub></td>
    <td align="center" width="33%"><img src="docs/images/run/14-settings.png" alt="Settings screen with the Light, Dark and System theme switch" width="200"><br><sub>Settings, with the theme switch.</sub></td>
  </tr>
</table>

## Why this exists

A clean `expo install --fix` tells you the dependencies resolved, and that is all it tells you. An Expo SDK bump also moves the native projects, the OTA runtime (the version that decides which over-the-air updates an installed binary can load) and the release build. When the app breaks afterwards, you need to know which layer broke and whether it was already broken before the bump.

So the skill makes the agent do the unglamorous part first. It records what the app actually resolves, captures a baseline build and normally moves one SDK at a time. A failure counts as a regression only when it shows up on the candidate and not on the baseline under matched conditions.

## How it works

| Stage | What the agent does | Reads |
| --- | --- | --- |
| 1. Plan | Records the resolved Expo, React and React Native versions, package manager, toolchain, build profiles, platforms and who owns the native files on each platform. Normally splits a multi-SDK upgrade into one hop per SDK. A plan-only request ends here. | `migration.md`, plus `sdk-58.md` for a hop into SDK 58 |
| 2. Baseline | Reproduces the CI install and checks before touching the app, captures a usable pre-upgrade build and records the failures that already exist. | |
| 3. Migrate one hop | Aligns the Expo packages and third-party dependencies, applies the hop's breaking changes, then updates native projects by ownership: Continuous Native Generation (native folders regenerated from app config and plugins), hand-maintained, or mixed. Then builds the app natively, launches it cold, walks the main journey and reads the native log. | `migration.md`, `sdk-58.md`, `device-run.md` |
| 4. Verify | Walks the relevant screens and journeys on the actual candidate. Tests functionality and performance separately, and makes performance claims only from release builds on matched physical devices. | `verification.md`, `runtime-and-release.md` when OTA or release readiness is in scope |
| 5. Fix, recheck, report | Repeats each failure on baseline and candidate, makes the smallest in-scope fix, reruns the failing case, then reports the validated revision, checks, caveats, open blockers and readiness. | `verification.md` |

These are the skill's own stages. The banner at the top shows the factory stations around it.

The skill is one file plus five references, and the agent opens a reference only when the stage needs it:

```text
expo-sdk-upgrade/
├── SKILL.md                     the five stages and when to load each reference
└── references/
    ├── migration.md             dependency alignment and native ownership
    ├── sdk-58.md                checks for a hop into SDK 58
    ├── device-run.md            build, launch and read the native log after each hop
    ├── verification.md          test inventory, defect replay, result template
    └── runtime-and-release.md   OTA runtime compatibility and release readiness
```

## Reference

### When to use it

Use it to plan an SDK bump, rehearse a native migration or investigate a regression after an Expo upgrade. It is for apps that already use Expo.

Two cases it hands off:

- A new Expo integration has its own workflow.
- An OTA-only JavaScript or asset change goes through your project's release workflow, with the compatibility check in [`references/runtime-and-release.md`](references/runtime-and-release.md).

### What the SDK 58 checks cover

From [`references/sdk-58.md`](references/sdk-58.md). Each check applies only if your app uses the thing it checks.

| Area | What gets checked |
| --- | --- |
| Toolchain and build | React Native 0.88 and React 19.3, the supported Node lines, the CLI normalizing custom `NODE_ENV` values, R8 minification on by default in the new Android template |
| iOS scene lifecycle | Scene manifest and delegate wiring, removal of the obsolete `ios.enableSceneSupport` setting, cold link, warm link and background return |
| Router and packages | Removed React Native APIs such as `InteractionManager`, server rendering as the default when `web.output` is unset, the `balanced` fingerprint preset for OTA runtimes |

### What the report looks like

[`references/verification.md`](references/verification.md) asks for one row per platform and case. A blocked or untested case names the missing evidence and how to get it. This is the template's own example row:

| Case and expected result | Baseline result | Candidate result | Platform, artifact and fixture | Evidence and follow-up |
| --- | --- | --- | --- | --- |
| Cold app link opens the requested item exactly once | Pass | Fail before fix, pass on replay | Same phone, offline fixture, labeled baseline and rebuilt candidate | Capture launch and delivery counts for both. Rerun warm link and ordinary launch. |

### See also

- [Expo upgrade walkthrough](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/), the official guide.
- [Expo's `expo-upgrade` skill](https://github.com/expo/skills/tree/main/plugins/expo/skills/expo-upgrade), MIT licensed, by Expo. This skill was written separately and links to it from `SKILL.md`. No text is copied from it.

## License

MIT. See [LICENSE](LICENSE).

## More from Code Meet AI

**Open source:** [wireai-rn](https://github.com/chohra-med/wireai-rn) · [expo_boilerplate](https://github.com/chohra-med/expo_boilerplate) · [spec-harness-oss](https://github.com/chohra-med/spec-harness-oss) · [second-brain-starter](https://github.com/chohra-med/second-brain-starter) · [colorway-c-brand](https://github.com/chohra-med/colorway-c-brand) · [claude_design_skill](https://github.com/chohra-med/claude_design_skill)

**Products:** [AI Mobile Launcher](https://aimobilelauncher.com) · [AI Web Launcher](https://aiweblauncher.com) · [Wire AI](https://getwireai.com) · [CasaInnov](https://casainnov.com)

**Follow:** [Newsletter](https://codemeetai.substack.com) · [YouTube](https://youtube.com/@codemeetai)
