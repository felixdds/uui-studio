# UUI Studio release notes

## Windows AI repair safeguards · December 14, 2026

- Studio now traces observed results through external modules, dynamic fields, nested state and asynchronous callbacks. Repair proposals can target the proven calculation while leaving unrelated writes untouched.
- For supported local record reads and writes, Windows tests can follow a saved value across an app restart. Matching record fingerprints connect the two processes. Each observation has its own trace cutoff.
- In two Windows projects, the built-in OpenAI model corrected a saved counter and a delayed weight conversion. Each approved repair changed one token. All ten follow-up checks passed. Separate trace replays rejected five unrelated edits.
- This alpha covers selected storage patterns and tested callback schedules. Mobile verification remains paused. Windows x64 build 0.2.0-alpha.1-1797282411.

[Windows Setup, portable ZIP, and SHA-256 checksums](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261214.qa064) · [AI Workspace tool reference](docs/en/ai-workspace-tools.md)

## Windows responsive verification · December 14, 2026

- The built-in AI can read explicit `Responsive` rule syntax, supported overrides, and breakpoint precedence through `uui_get_contracts` → `authoring.responsive`. The breakpoint includes its endpoint and uses the immediate parent’s available content width.
- `uui_test_app` can resize the same Windows Edge page during Website verification. It reports `layout.usableWidth` and the actual viewport for each screenshot checkpoint. The default desktop and narrow viewports are still available.
- In Relay North, the built-in OpenAI model received an English description of the desired appearance, then found the rule, saved the approved change, and verified the result. Windows tests passed 63 assertions and returned six actual images to the model. The note appeared at 699 and 700 px, disappeared at 701 px, and returned when the page was narrowed again. A separate Website also passed same-page resize verification.
- Windows x64 build `0.2.0-alpha.1-1797264654`. Mobile device acceptance remains paused.

[Windows Setup, portable ZIP, and SHA-256 checksums](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261214.qa046) · [AI Workspace tool reference](docs/en/ai-workspace-tools.md)

## Studio packaging fix · December 13, 2026

- The Studio packager now automatically excludes project-local AI conversations, approval and run records, and locally stored AI credentials from Windows Setup and the portable ZIP. Example project sources remain editable after installation.
- Tested the ordinary packager with five real examples containing 15 local AI records. The source records were unchanged, and the extracted ZIP and fresh Setup installation matched the same 2,809-file package manifest. Six packaging tests and the full 44-product contract gate passed.
- Windows x64 build `0.2.0-alpha.1-1797182230`.

[Windows Setup, portable ZIP, and SHA-256 checksums](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261213.qa037)

## Windows reliability Alpha · December 13, 2026

- The Studio designer fixes the toolbar auto-sizing feedback that repeatedly reported ResizeObserver errors. The embedded narrow preview now shows text that was clipped in Relay North.
- Website previews and AI verification use separate output directories from static export. Windows Run starts each APP from its own files, and Build can publish to a new folder if the previous output is locked.
- Failed Windows APP startup verification gives the built-in AI the underlying error, available stack details, and the evidence location. The verifier can click CheckBox controls through WebView2 pointer input. Studio restores its normal window title after a successful save, build, or run, with past errors still available in diagnostics.
- The Windows installer was tested for fresh installation, shortcut launch, opening an existing project, building and running an APP, and upgrade with the project and settings preserved. Relay North passed the built-in AI approval, Edge verification, and local preview workflow while its existing export was locked. The 44-product contract gate passed. Mobile device acceptance is paused.

[Windows x64 Setup, portable ZIP, and SHA-256 checksums](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261213)

## Website Builder Alpha · December 12, 2026

- The redesigned [UUI Studio website](https://uuistudio.com/) uses the official logo and tab icon. Its first screen includes the real designer and a four-image gallery covering the workspace, FieldKit Desk, plan approval, and verification. The workflow simulation is labeled separately. Studio’s built-in AI authored the redesign. A person approved the changes and published the static export through the hosting provider.
- The Windows build gives the built-in AI a native Website test and preview workflow. `uui_test_app` tests the saved Website in Microsoft Edge at 1280×900 and 390×844. `uui_run_app` opens its local preview after the same revision passes. `uui_apply_changes` supports approved Website page content, events, and the exact `windowTitle` setting.
- Studio’s file picker and scoped asset import support the gallery workflow. The [AI Workspace tool reference](docs/en/ai-workspace-tools.md) lists all 18 tools, their required arguments, and approval requirements.
- The branded revision passed 60 automated Edge checks. Visual review covered both widths, and the public site’s gallery and approval simulation were exercised in Chrome. The Windows build passed 44 product contracts.
- Known issue. The Studio designer can repeatedly log the same ResizeObserver notification while displaying this Website project. The diagnostic can inflate the Studio error count.

[Windows Setup, portable ZIP, static Website export, and SHA-256 checksums](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261212)

## UUI Studio 0.1.0 — Whole-window zoom and Android release builds

Batch: 2026-11-11-motion-android.1 (Windows preview).

[Installer (recommended)](https://github.com/felixdds/uui-studio/releases/download/v0.1.0-preview.20261111-motion-android.1/UUI-Studio-0.1.0-Windows-Rust-Setup.exe) · [Portable ZIP](https://github.com/felixdds/uui-studio/releases/download/v0.1.0-preview.20261111-motion-android.1/UUI-Studio-0.1.0-Windows-Rust.zip) · [SHA-256](https://github.com/felixdds/uui-studio/releases/download/v0.1.0-preview.20261111-motion-android.1/SHA256SUMS.txt)

## Fixes and features

- **Restored Windows main-window zoom in/out on opening and closing.** The title bar, border and workspace scale together while the actual window and WebView size stay unchanged. Existing speed, disabled-motion and reduced-motion settings apply. Cancelling a close does not trigger exit zoom.
- **The existing Android build dialog now offers Debug APK or Release AAB + APK.** Debug remains the default. Release uses the current project package, version, icon and dependencies, disables debugging, and creates or reuses the package's upload key.
- Build-mode and SDK-license dialogs keep a normal pointer; waiting begins after confirmation starts the actual build.
- AI is a primary button. The Windows Build menu offers the installer only; Run APP / F5 generates and starts the Windows application automatically.
- English/Chinese offline help, downloads and testing instructions are updated. Motion preflight checks and UDM/WebView responsibility boundaries are documented. Language groups, task/stage approval and contextual help remain included.

## Installation and upgrades

The installer is standalone (58,414,894 bytes); the ZIP is optional (89,303,195 bytes). Close Studio and back up projects and Data first. Fully extract the ZIP into a new directory rather than overwriting edited examples. Older downloads do not acquire this fix automatically.

**Securely back up Studio Data/Signing and its private recovery instructions; never publish signing credentials.** Missing or unreadable existing credentials stop the build instead of replacing the key. Building an AAB does not imply Google Play approval.

> **Windows SmartScreen:** This preview has no trusted code-signing certificate. Windows may show “Windows protected your PC” or “Unknown publisher.” Verify the official project Release and SHA-256 checksums. If you have verified the source and choose to trust it, use “More info → Run anyway” when Windows offers that option. Do not disable system protection. Stop and report any specific malware detection.

## Validation and limits

All 44 product contracts and positive/negative motion checks passed. Release payload hashes, six SDK inventories and source identity passed. Tests cover isolated install/uninstall, actual WebView2 AI/menu/Android-dialog behavior, a standalone Windows APP with BMI calculation/reset, and signed Android Release AAB + APK built by the packaged Studio. Actual intermediate DWM projection geometry, stable source-window dimensions and cleanup were checked.

This does not establish minimum Android10/WebView120 or iOS/iPadOS17 device acceptance, online database acceptance, or expanded Apple/Linux native support. Android remains ARM64.

[Previous release](https://github.com/felixdds/uui-studio/releases/tag/v0.1.0-preview.20261111-help-locale.1) · [1080p bilingual demo](https://github.com/felixdds/uui-studio/releases/tag/v0.1.0-preview.20261110-locale-approval.1)

```text
e38663558f6f053cbb232bcddfaba262a53695a114cfa392faf782b91cf101e5  UUI-Studio-0.1.0-Windows-Rust-Setup.exe
fc650b5f221e5a557ac40afd34ee96ea2f8fcff8a84efebf67bb3fe9d1817ad6  UUI-Studio-0.1.0-Windows-Rust.zip
```
