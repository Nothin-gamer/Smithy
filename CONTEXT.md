# Smithy — Project Context

This file is the running memory for the Smithy project (a fork of Metrolist). Update it
after every turn. It records structure, conventions, decisions, the rebrand state and
pending work. Keep it factual and detailed.

---

## 1. Project identity

| Item | Value |
| --- | --- |
| App name (this fork) | Smithy |
| Package / application ID (this fork) | `com.smithy.music` |
| GitHub repo | `Nothin-gamer/Smithy` (remote `origin`, https://github.com/Nothin-gamer/Smithy.git) |
| Upstream project | Metrolist (`MetrolistGroup/Metrolist`, a YouTube Music client for Android, desktop and iOS) |
| Base version | `appVersion=14.2.1` (in `gradle.properties`; never bump without release work) |
| License | GPL-3.0 (see `LICENSE`) |
| Default branch | `main` |
| Root Gradle project name | `Metrolist` (`settings.gradle.kts`, not renamed yet) |
| Current PR | #1 `https://github.com/Nothin-gamer/Smithy/pull/1` (open, unmerged) |
| PR branch | Existing PR #1 head branch; keep it, do not open another PR |
| Latest commit before this turn | `70c17b5e` |
| Base at last review | `origin/main` at `90b77416` |
| Windows manager dependency | `MetrolistGroup/MetrolistManager@aa7e43b`, GPL-3.0, separate owner |

### Ownership and commit rules for this fork

- Every change must be committed (and pushed to GitHub on this repo).
- The only listed contributor must be GitHub user `Nothin-gamer`
  (`229318872+Nothin-gamer@users.noreply.github.com`). No extra authors, no co-author
  trailers, no bot signatures.
- Never add credits, attribution lines, or co-author trailers for external writing or
  coding services in commit messages, PR text, comments, or files. Keep messages short,
  factual, and in Conventional Commits form.
- Keep `CONTEXT.md` updated after every turn.
- Do not change playback or InnerTube logic until the user explicitly allows it.
- Preserve upstream license, attribution and provenance files (e.g. `LICENSE`,
  `NOTICE.md` files, `account_menu_license` string).

---

## 2. Rebrand state and platform naming

### Completed rebrands

| What | File | Current value |
| --- | --- | --- |
| App name | `shared/src/commonMain/composeResources/values/strings.xml` (`app_name`) | `Smithy` |
| Debug app name | same file (`app_name_debug`) | `Smithy Debug` |
| Android application ID | `androidApp/build.gradle.kts` | `com.smithy.music` |
| Desktop package name | `desktopApp/build.gradle.kts` | `Metrolist` on Windows, `Smithy` on Linux and macOS |
| Linux JVM launcher | `desktopApp/packaging-launchers.gradle.kts` | `bin/Smithy`, `bin/Smithy.bin`, `Smithy.cfg` |
| macOS JVM bundle | `desktopApp/build.gradle.kts` | `Smithy.app`, `Contents/MacOS/Smithy` |
| Linux AppImage entry | `desktopApp/packaging-launchers.gradle.kts` | `Exec=Smithy %u`; native AppImage runs `bin/Smithy` |
| Flatpak / AUR / Nix / Homebrew app paths | packaging recipes | Smithy paths for JVM distributions; native names unchanged |

Android notes:
- Debug builds become `com.smithy.music.debug`; benchmark builds become `com.smithy.music.benchmark`.
- The new application ID lets Smithy install beside the original Metrolist app.
- The Android `namespace` remains `com.metrolist.android`; Kotlin packages were not moved.

### Platform naming matrix (must stay consistent)

| Target | Package / launcher name | Produced names | Notes |
| --- | --- | --- | --- |
| Linux JVM (`Smithy`) | `packageName = Smithy` | `bin/Smithy`, `bin/Smithy.bin`, `lib/app/Smithy.cfg`, app dir `.../app/Smithy` | Shell wrapper sets env vars and launches `Smithy.bin`; AppImage/AUR/Flatpak follow this path. |
| macOS JVM (`Smithy`) | `packageName = Smithy` | `Smithy.app`, `Contents/MacOS/Smithy`, `Smithy.cfg` | DMG and Homebrew/Nix expect `Smithy.app`. |
| Windows ARM64 JVM (`Metrolist`) | `packageName = Metrolist` (compatibility exception) | `Metrolist.exe`, `Metrolist.cfg`, `ProductName = Metrolist`, app dir `.../app/Metrolist` | Required by the pinned Windows manager contract; UI strings remain Smithy. |
| Windows x64 native image (`Metrolist`) | Native pipeline unchanged | `Metrolist.exe`, manifest launcher `Metrolist.exe`, ZIP `Metrolist-Desktop-Windows.zip` | Do not rename; x64 native is independent of the JVM `packageName`. |
| Linux native image (AppImage) | Native pipeline unchanged | `lib/native/Metrolist`, wrapper `bin/Smithy` | Wrapper exports `METROLIST_DESKTOP_LAUNCHER="$DIR/Smithy"` and executes `lib/native/Metrolist`. |
| macOS native image (DMG) | Native pipeline unchanged | `Metrolist.app` | Kept unchanged by decision. |

Important details:
- `desktopApp/build.gradle.kts` defines `windowsPackageName = "Metrolist"` and
  `desktopPackageName = if (platform == "win") windowsPackageName else "Smithy"`, stores both
  in `extra`, and sets `nativeDistributions.packageName = desktopPackageName`. This is at
  Gradle configuration level, before Compose registers packaging tasks.
- `packaging-launchers.gradle.kts` reads `extra["windowsPackageName"]`, builds
  `windowsLauncher = "$windowsPackageName.exe"`, writes that to the Windows manifest,
  reads the Windows app directory from `.../app/$windowsPackageName`, and checks the same
  launcher file.
- `packaging-integrity.gradle.kts` reads `extra["desktopPackageName"]` and searches for
  `$desktopPackageName.cfg` (so Windows checks `Metrolist.cfg`, Linux/macOS check
  `Smithy.cfg`).
- jpackage derives the `.cfg` name from the executable base name. Never rename only the
  `.exe`; set `packageName` so the executable, config and package metadata stay matched.
- Release asset names remain `Metrolist-Desktop-Windows.zip` and
  `Metrolist-Desktop-Windows-arm64.zip` for installer/updater compatibility.

### Windows manager compatibility contract

- Manager repo: `MetrolistGroup/MetrolistManager` (public, GPL-3.0, owned by
  `MetrolistGroup`, not `Nothin-gamer`). It is pinned in
  `.github/workflows/reusable-windows-manager.yml` to
  `aa7e43b2123dc151ce1f5b17fd2f162c4c6f0cca` (HEAD of `master` at review time).
- Do not edit the manager repository. Smithy must satisfy its existing contract.
- The manager validates `install-manifest.json` with `appId = com.metrolist.desktop`,
  matching `version`/`platform: windows`/`architecture`, and requires
  `launcher = Metrolist.exe`. It rejects `Smithy.exe` with
  `Unexpected payload launcher "Smithy.exe"` before touching the installation.
- Its core also assumes `Metrolist.exe` in `Installer.LauncherPath`, extraction checks,
  replacement locking, shortcut targets, `DisplayIcon`, launch-after-install, process
  lookup (`GetProcessesByName("Metrolist")`), update shutdown validation, uninstaller
  cleanup, and its test fixtures.
- ARM64 manager builds use the same code; only architecture checks differ.
- The manager's non-executable branding also uses Metrolist names (`Metrolist.lnk`,
  `Software\Metrolist\Desktop`, `Programs\Metrolist`, display text); changing those is not
  part of Smithy's current scope.
- Smithy's desktop updater (`DesktopUpdateManager.kt`) already accepts both `Smithy.exe`
  and `Metrolist.exe` when checking a registered installation.

### Still using "Metrolist" (deliberate or not yet renamed)

| Area | Where | Current value |
| --- | --- | --- |
| Root Gradle project name | `settings.gradle.kts` | `rootProject.name = "Metrolist"` |
| Android namespace | `androidApp/build.gradle.kts` | `com.metrolist.android` |
| Shared namespace | `shared/build.gradle.kts` | `com.metrolist.shared` |
| Opus decoder namespace | `opusDecoder/build.gradle.kts` | `com.metrolist.opus` |
| Kotlin package tree | `com.metrolist.*` across modules | unchanged |
| Desktop group, main class, resource package | `desktopApp/build.gradle.kts` | `group = "com.metrolist"`, `mainClass = "com.metrolist.desktop.MainKt"`, resource package under `com.metrolist.desktop` |
| Desktop app IDs | `desktopApp/build.gradle.kts` | `com.metrolist.desktop` / nightly suffix |
| Desktop macOS bundle ID and dock name | `desktopApp/build.gradle.kts` | `bundleID = "com.metrolist.desktop"`, `dockName = "Metrolist"` |
| Desktop description/copyright/vendor | `desktopApp/build.gradle.kts` | `Metrolist`, `© 2026 Metrolist`, `MetrolistGroup` |
| Desktop URL scheme and Info.plist strings | `desktopApp/build.gradle.kts` | `metrolist`, `metrolist-auth`, Metrolist text |
| Desktop Windows cache / CDS path | `desktopApp/build.gradle.kts` | `$LOCALAPPDATA/Metrolist/cache` |
| Desktop launcher app id | `desktopApp/src/desktopMain/resources/nucleus/nucleus-app.properties` | `app.aumid=Metrolist.Desktop` |
| Desktop native image names | `scripts/desktop-native-image/package.py` | `Metrolist.exe`, `Metrolist.app`, `Metrolist` names |
| Windows compatibility root | manager / installer / native / JVM | `Metrolist` names; see matrix above |
| Linux display label | `desktopApp/packaging-launchers.gradle.kts` | `linuxAppName` still `Metrolist` / `Metrolist (nightly)` |
| Flatpak ID and metadata | `flatpak/com.metrolist.desktop.yaml`, metainfo | `com.metrolist.desktop` |
| Packaging recipes | `packaging/nix/*`, `packaging/aur/*`, `packaging/homebrew/*`, `packaging/winget/*`, `packaging/release.json` | upstream IDs/URLs; app paths updated where JVM name changed |
| AUR / Arch | `aur/` | package `metrolist-bin`; JVM launcher path `/opt/metrolist/bin/Smithy` |
| Fastlane store titles/descriptions | `fastlane/metadata/android/*` | `Metrolist` |
| iOS display/product/bundle IDs | `iosApp/Configuration/*` | `Metrolist`, `com.metrolist.MetrolistApp` |
| In-app strings not in app_name | shared `values*/strings.xml` and localized catalogs | many Metrolist references; do not edit locale files by hand (Crowdin owns them) |
| Sentry org/project | Android/desktop build and actions | `metrolistgroup`, `metrolist-kmp` |
| Test fixtures expecting upstream names | `.github/tests/*`, native tests | keep only where contract requires |

### PR #1 change summary (through this turn)

- Identity changes: app name strings, Android applicationId, desktop package handling.
- Platform packaging paths updated for Linux (`Smithy`), macOS (`Smithy.app`), Windows
  ARM64 JVM (`Metrolist.exe`), with Windows x64 native names preserved.
- Source, docs, packaging recipes, tests and CI checks updated for those names.
- Removed the PR disclosure workflow and related template/guide text so repository
  content, commits and PR metadata carry no extra credits; all commits remain authored by
  `Nothin-gamer` only.
- Removed the extra contributor symlink and its CI path entry; contributor rules remain
  in `AGENTS.md`. Removed extra tool-configuration ignores from `.gitignore` and changed
  the README sponsor row to plain "Code review on pull requests".
- Updated `CONTEXT.md` (this file).

Product features that use external model providers for lyrics translation and content
filters are app functionality and were not changed.

---

## 3. Repository layout (top level)

```
.
├── androidApp/           Android application module (Compose UI, services, widgets, Car)
├── desktopApp/           Desktop (JVM) application module using Compose Multiplatform
├── shared/               Kotlin Multiplatform module (common, Android, JVM/desktop, iOS)
├── iosApp/               Swift/Xcode host app + WidgetKit extension
├── listenTogetherProto/  JVM protobuf generation for Listen Together
├── opusDecoder/          Vendored Media3/libopus JNI decoder (Android library)
├── metroproto/           Upstream protobuf schema git submodule (do not edit here)
├── metro-wv2-helper/     C# WebView2 login helper used on Windows desktop
├── gradle/               Version catalog (libs.versions.toml), wrapper, daemon JVM props
├── docs/                 Developer and feature reference docs (see section 8)
├── packaging/            Nix, Homebrew, WinGet, AUR helpers and release.json
├── flatpak/              Flatpak manifest and metainfo
├── aur/                  Arch Linux packaging files
├── fastlane/             Android store metadata (titles, descriptions, changelogs)
├── assets/               README badges and screenshots/media assets
├── scripts/              Build, packaging, icon, translation, check and test scripts
├── skills/               Maintainer workflow notes (changelog, full-send, ponytail, unslop)
├── .github/              Workflows, composite actions, CI scripts and CI tests
├── .githooks/            commit-msg (Conventional Commits) and pre-commit checks
├── Makefile              Convenience targets (build, run, dist, flatpak, android, test, lint)
├── AGENTS.md             Contributor and code quality rules
├── README.md             Project README (upstream Metrolist content so far)
├── LICENSE               GPL-3.0
├── funding.json, SECURITY.md, crowdin.yml, lastfm.properties, flake.nix, flake.lock
├── gradle.properties     Versions (appVersion, innerTubeXVersion) and Gradle tuning
├── settings.gradle.kts   Module list and repositories
├── build.gradle.kts      Root build script (Java 25 check, ktlint, compile serialization)
└── CONTEXT.md            This file
```

Git submodules (`.gitmodules`):
- `metroproto` → https://github.com/MetrolistGroup/metroproto.git (shared protocol schema;
  coordinate changes upstream, never modify here)
- `opusDecoder/src/main/jni/libopus` → https://github.com/xiph/opus.git

---

## 4. Modules

### 4.1 Root build

`settings.gradle.kts`
- Enables Gradle Develocity plugin `com.gradle.develocity` 4.6.2 (build scans only when
  `CI` is set and the task is not a `foss` build).
- Repositories: `google()`, `mavenCentral()`, JitPack limited to groups
  `com.github.nyxiereal.glyphmind`, `com.github.MetrolistGroup.innertubex`,
  `com.github.MetrolistGroup.quackjs`.
- Optional local InnerTubeX substitution with `-PuseLocalInnerTubeX`
  (uses `../innertubex`) or `-PuseMavenLocalInnerTubeX`. They are mutually exclusive.
- `rootProject.name = "Metrolist"` (still upstream; rebrand pending).
- Includes `:shared`, `:listenTogetherProto`, `:opusDecoder`, `:androidApp`, `:desktopApp`.

Root `build.gradle.kts`
- Requires JDK 25 and at least 25.0.5.1 (CVE-2026-114938 guard). Bytecode targets 21.
- Applies ktlint 1.8.0 to all subprojects, excluding build/generated and kspCaches.
- Registers a `kotlinCompileSlot` shared service (one Kotlin compile at a time) when the
  Gradle heap is under 6 GB.
- Isolates test profiles under `build/test-data/<task>` with temp XDG dirs so tests cannot
  touch a developer's desktop profile or keyring (Linux only).

`gradle.properties`
- `org.gradle.jvmargs=-Xmx4g ...`, workers max 4, in-process Kotlin compiler,
  configuration cache and parallel builds enabled, build cache enabled.
- `appVersion=14.2.1`, `innerTubeXVersion=9470423464f7ed4de400810feb8bb3a42f2b7303`.

`gradle/libs.versions.toml`
- AGP 9.5.3, Kotlin 2.5.0, Compose 1.13.0, Nucleus 3.0.9, Media3 1.12.0-rc02,
  Room 3.0.3, Ktor 3.6.3, KSP 2.3.16, Sentry 8.69.1, protobuf-java 4.37.1, etc.

### 4.2 `androidApp` (Android application)

- Plugin: Android application (+ Compose, KSP, Sentry where applicable).
- `namespace = "com.metrolist.android"` (unchanged).
- `applicationId = "com.smithy.music"` (changed from `com.metrolist.music`).
- `compileSdk` 37 (minor 2), `targetSdk` 37, `minSdk` 24, `versionCode` 158,
  `versionName = appVersion`.
- `buildConfigField`s: `DISCORD_APP_ID`, `UPDATER_ENABLED` (true; false in `foss`),
  `BUNDLED_LANGUAGE_TAGS` (derived from resource directories).
- Flavor dimension `store`:
  - `standard`: full build (Sentry + in-app updater + install permissions).
  - `foss`: no Sentry, no updater (`UPDATER_ENABLED=false`).
- Build types:
  - `release`: minify + shrink resources, `manifestPlaceholders["appLabel"] = "@string/app_name"`,
    optional signing from env `KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
  - `debug`: `applicationIdSuffix = ".debug"`, label `@string/app_name_debug`.
  - `benchmark`: copies release, debug signing, suffix `.benchmark`.
- Source sets: `main`, `debug`, `foss`, `standard`, `standardRelease`, `sentry`,
  `benchmark`, `test`, `androidTest`.
- Manifests: `src/main/AndroidManifest.xml`, `src/standard/AndroidManifest.xml`,
  `src/benchmark/AndroidManifest.xml`, `src/standardRelease/AndroidManifest.xml`.
  App label comes from `@string/app_name` (shared Compose resources, generated Android
  catalog). Authorities such as `${applicationId}.shizuku`, `.fileprovider`,
  `.media-artwork` are built from the application ID at runtime/manifest merge.
- Custom Gradle tasks in `androidApp/build.gradle.kts`:
  - `GenerateAndroidStringsTask`: scans Kotlin/XML for referenced string keys and copies
    only those keys from each shared `values*/strings.xml` into a generated Android catalog.
  - `GenerateLauncherAliasesTask`: generates a disabled launcher-activity alias per
    picker icon artwork file (`ic_launcher_*`), avoiding one manifest entry per icon.
- Sentry config in build script (org `metrolistgroup`, project `metrolist-kmp`, disabled
  for debug/benchmark/foss; DSN from Gradle property/env/`local.properties`, empty by default).
- UI: `androidApp/src/main/kotlin/com/metrolist/android/ui/` (screens, components, theme),
  plus wrappers in `androidApp/src/main/kotlin/com/metrolist/android/viewmodels/`.
- Other Android packages: `playback/` (MusicService, PlayerConnection, ExoPlaybackPlayer,
  SystemAudioEffects), `widget/` (MiniPlayer, Playlist widget, MetrolistWidgetManager,
  Recognizer widget, turntable widget), `car/` (MetrolistCarAppService), `backup/`,
  `update/` (PrivilegedInstaller in standard/foss), `utils/`, `di/`.
- Key runtime manifest services: `com.metrolist.shared.youtube.playback.MetrolistPoTokenService`
  and `com.metrolist.android.car.MetrolistCarAppService`.

### 4.3 `desktopApp` (Desktop JVM application)

- Compose Multiplatform desktop app. Kotlin source: `desktopApp/src/jvmMain/kotlin/`.
  Resources: `desktopApp/src/desktopMain/resources/` (logo.ico/png/icns/svg,
  Nucleus properties, installer background). Tests: `desktopApp/src/jvmTest/`.
- `group = "com.metrolist"`, `version = appVersion`.
- `linuxAppId` = `com.metrolist.desktop` (or `com.metrolist.desktop.nightly` for versions
  ending in `+<hex build metadata>`). Written into `nucleus-app.properties` for Wayland.
- `mainClass = "com.metrolist.desktop.MainKt"`; `packageOfResClass =
  "com.metrolist.desktop.generated.resources"`.
- `nativeDistributions`:
  - Windows: package only via Compose/launcher scripts (no native targetFormat here).
  - macOS: `TargetFormat.Dmg`, `bundleID = "com.metrolist.desktop"`,
    minimum macOS 15.0, `dockName = "Metrolist"`, Info.plist network/Bonjour/URL scheme
    (`metrolist`, `metrolist-auth`) keys, icon `logo.icns`.
  - Linux: `Deb`, `Rpm`, `AppImage`, icon `logo.png`.
  - `windowsPackageName = "Metrolist"` (installer contract).
  - `desktopPackageName = if (platform == "win") windowsPackageName else "Smithy"`.
  - `packageName = desktopPackageName` (drives app/binary/config names).
  - `description = "Metrolist"`, `copyright = "© 2026 Metrolist"`,
    `vendor = "MetrolistGroup"` (unchanged).
- Packaging helpers live beside the build script:
  `desktopApp/packaging-integrity.gradle.kts`, `desktopApp/packaging-launchers.gradle.kts`.
- Runtime:
  - Bundled FFmpeg native libraries for audio decode; Linux uses WebKitGTK for login.
  - JVM args cap memory (`-Xms16m -Xmx384m -Xss512k -XX:+UseSerialGC ...`), add
    `-Dmetrolist.cds.cache=...`, `-Xshare:auto`, auto CDS archive, module set limited
    (java.management, java.prefs, java.sql, java.xml, jdk.unsupported, jdk.localedata,
    windows accessibility/mscapi, linux security.auth).
  - JVM error file and CDS cache paths use `METROLIST_*` env vars and
    `$LOCALAPPDATA/Metrolist/cache`, `$HOME/Library/Caches/com.metrolist.desktop`.
  - Supports `portable.txt` portable mode next to `.metrolist` data dir (documented in
    `docs/desktop.md`).
  - Linux JVM and native builds, native-image pipeline under `scripts/desktop-native-image/`
    (GraalVM Native Image with Nucleus, pinned in `scripts/graalvm-pins.json`).
- Gradle flags used by packaging: `-Pmetrolist.debug=...`,
  `-Pmetrolist.verifyPackaging=...`, `-Pmetrolist.desktop.arch=...`,
  `-Pmetrolist.desktop.javaHome=...`.
- Desktop UI code is under `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/ui/`
  (screens, components, layouts, theme), state under `.../state/` (including playback),
  window/tray/miniplayer logic in components and `ComposeTrayManager`.

### 4.4 `shared` (Kotlin Multiplatform library)

- Targets: Android library (`android { namespace = "com.metrolist.shared"; compileSdk 37
  (minor 2); minSdk 24; androidResources.enable = true }`), desktop JVM target named
  `jvm("desktop")`, and iOS `iosArm64()` + `iosSimulatorArm64()` (static framework named
  `Shared`, cinterops `playbackObservation` and `deviceCrypto`).
- Bytecode target JVM 21 for Android and desktop.
- Source sets:
  - `commonMain` — shared logic + Compose UI.
  - `commonTest` — pure Kotlin tests.
  - `androidMain`, `androidHostTest`, `androidDeviceTest` — Android actuals/tests.
  - `jvmSharedMain` (depends on `commonMain`) — HTTP/SABR, cast, Sentry scrubbing,
    playback automix/mix analysis shared by Android and desktop.
  - `jvmSharedTest`.
  - `skikoMain` (depends on `commonMain`) — Compose rendering shared setup.
  - `desktopMain` (desktop FFmpeg integration), `desktopTest`.
  - `iosMain` (iOS actuals, playback observation cinterop), `iosTest`.
- Resources: shared Compose resources under
  `shared/src/commonMain/composeResources/` (strings in `values/strings.xml`,
  translations in `values-XX/strings.xml`, licenses/NOTICE files in `files/licenses/`).
  Language list is derived from `values-*` directories, never hardcoded.
- External dependency: InnerTubeX
  (`com.github.MetrolistGroup.innertubex:innertubex:$innerTubeXVersion`), maintained in a
  separate repository. Also BeatWeave `0.10.0` for mix/beat analysis
  (`shared/.../playback/automix/`), GlyphMind for romanization, QuackJS.
- Key packages (all under `com/metrolist/shared/`):
  - `api/` — `YouTubeRepository.kt`, API operations, lyrics (`api/lyrics/` including
    provider presets, curated translation models, XML parser, translation client).
  - `youtube/` — stream extraction, PO token service, DI (`youtube/di/SharedModule.kt`).
  - `db/` — Room entities/queries, `MusicDatabase.kt`, migrations, legacy import.
  - `viewmodels/` — screen state/loading shared across platforms.
  - `ui/` — shared Compose UI, `ui/playback/PlaybackController.kt`,
    `ui/icons/` (`MetrolistIcons`, `MetrolistIconsBrand`), `ui/theme/`.
  - `settings/` — `Settings.kt`; preference keys in `constants/PreferenceKeys.kt`.
  - `cast/` (jvmSharedMain) — Chromecast/DLNA casting.
  - `discord/` — Discord RPC.
  - `backup/`, `deviceconnect/`, `listentogether/` — codecs used by Listen Together
    (protobuf generated by `listenTogetherProto`), Device Connect.
  - Room schemas in `shared/schemas/`.
- Tests: `commonTest`, `jvmSharedTest`, `desktopTest`, `androidHostTest`,
  `androidDeviceTest`, `iosTest`. Reflection-free server suites and opt-in live tests exist;
  the test policy in `AGENTS.md` keeps the suite deliberately small.

### 4.5 Other modules

- `listenTogetherProto`: `java-library` + protobuf plugin; generates JVM protobuf classes
  from `src/main/proto`. Shared Kotlin models/codecs live in `shared`; keep schema,
  generated JVM types and both codecs (`PortableMessageCodec`) synchronized.
- `opusDecoder`: Android library, `namespace = "com.metrolist.opus"`, `compileSdk` 37 (minor 2).
  Vendored Media3/libopus JNI decoder. `buildOpusJni` builds ARM ABIs only (cacheable)
  and can install its pinned NDK/CMake. Needs `opusDecoder/src/main/jni/libopus` submodule.
- `metroproto`: upstream protobuf schema submodule (`MetrolistGroup/metroproto`).
- `metro-wv2-helper`: C#/.NET WebView2 helper for the Windows desktop YouTube login flow
  (`Program.cs`, `LoginCompletion.cs`, tests).
- `iosApp`: Swift/Xcode host (`iosApp.swift`), `Configuration/` (`Info.plist`,
  `Config.xcconfig`, `iosApp.entitlements`), `Assets.xcassets`, `Casting/`, `Recognition/`,
  `MetrolistWidget/` widget extension, `iosApp.xcodeproj`.
  - `PRODUCT_NAME = Metrolist`, bundle ID `com.metrolist.MetrolistApp`, app group
    `group.com.metrolist.MetrolistApp`, `CFBundleDisplayName = Metrolist`.
  - Built with `scripts/build_ios.sh` (`--sim --run` or `--ipa` → `dist/Metrolist.ipa`);
    version metadata via `scripts/ios_version.sh`. Requires macOS + Xcode 27.1+.
  - The shared iOS Compose entry point is
    `shared/src/iosMain/kotlin/com/metrolist/shared/MainViewController.kt`.

---

## 5. Build, run and check commands

Prerequisites (from `docs/development.md`):
- JDK 25 ≥ 25.0.5.1 (Temurin recommended; Windows ARM64: Microsoft OpenJDK).
- Android SDK Platform 37.2, licenses accepted, `sdk.dir` in untracked `local.properties`.
- `git submodule update --init --recursive` and `./scripts/setup-hooks.sh`.
- `./scripts/deps.sh` can provision JDK 25 and Android SDK on Linux/macOS (rejects Windows).
- Linux desktop login needs WebKitGTK system libraries. iOS builds need macOS + Xcode 27.1+.

Commands:
```bash
./gradlew :androidApp:assembleStandardDebug
adb install -r androidApp/build/outputs/apk/standard/debug/androidApp-standard-debug.apk

./gradlew :desktopApp:run
./gradlew :desktopApp:build
./gradlew :desktopApp:createReleaseDistributable

./scripts/build_ios.sh --sim --run
./scripts/build_ios.sh --ipa

./gradlew ktlintFormat          # format changed Kotlin
./gradlew ktlintCheck           # lint check
./gradlew :shared:test...       # module-specific tests (commonTest, desktopTest, etc.)
make help                       # list Makefile targets (build, run, dist, flatpak, android-*, ios-*, test, lint)
```
- Makefile defaults: `FLATPAK_APP_ID ?= com.metrolist.desktop`,
  `FLATPAK_MANIFEST ?= flatpak/$(FLATPAK_APP_ID).yaml`.
- Gradle heap/compiler tuning docs: `docs/build-performance.md`. With < 6 GB heap only one
  Kotlin JVM target compiles at a time. Override heap in `~/.gradle/gradle.properties`.
- Hooks: `.githooks/commit-msg` enforces Conventional Commits subject format
  (`type(scope): description`, no trailing period); `.githooks/pre-commit` runs
  `git diff --cached --check` and `scripts/check_compose_resource_escapes.py --staged`.
  Enable with `./scripts/setup-hooks.sh`.
- Version rule: never bump `appVersion` unless release work is explicitly authorized.

---

## 6. GitHub Actions (`.github/workflows`)

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `ci.yml` | daily 02:00 UTC schedule, PRs to `main`, manual dispatch | Selects platform checks from changed paths (`ci_paths.py`), runs repository script/unit checks, Android (ktlint, lint, tests, debug APK on PRs), desktop Linux x64 checks/tests/integrity, iOS on macOS for relevant changes; docs-only stops after repository checks. |
| `build-android.yml` | manual dispatch (`variant`: release/debug/foss) | Builds and uploads an APK artifact. |
| `build-desktop.yml` | manual dispatch | Full desktop build (macOS x64 runner choice, Windows test signing / manager, artifacts). |
| `build-desktop-native.yml` | manual dispatch (`platform`: linux-x64, windows-x64, macos-arm64, linux-arm64) | Builds one GraalVM native-image target as an artifact (tester). |
| `build-ffmpeg-cache.yml` | push on FFmpeg paths, weekly schedule, dispatch | Warms the minimal FFmpeg cache used by desktop builds. |
| `build-ios.yml` | manual dispatch | Builds the iOS IPA. |
| `nightly.yml` | daily 03:00 UTC schedule, dispatch | Nightly prerelease packaging (uses reusable workflows; version gets `+<commit>` metadata). |
| `release.yml` | push tag `v*.*.*` | Release pipeline: gate checks, packaging, signing, checksums, publishing, cleanup. |
| `reporter-labels.yml` | issue_comment created | Applies reporter labels via `.github/scripts/reporter-labels.cjs`. |
| `update-ai-models.yml` | monthly schedule (day 1, 04:00 UTC), dispatch | Runs `scripts/update_ai_models.py` to refresh curated lyrics-translation model list. |
| `verify-aur-package.yml` | manual dispatch | Verifies the Arch packaging recipe. |
| `verify-repository-checks.yml` | manual dispatch | Verifies Flatpak manifest build (`flatpak-builder --show-manifest`) and related repository checks. |
| `reusable-android-build.yml` | workflow_call | Builds/tests Android; inputs include `flex-scheduling`, `run-verification`, `assemble`, variant. |
| `reusable-desktop-linux.yml` | workflow_call | Linux desktop packaging (AppImage via `scripts/build_appimage.sh`); inputs include verification, artifact upload, AppImage update info. |
| `reusable-desktop-macos.yml` | workflow_call | macOS DMG packaging (architectures JSON, default `["arm64","x64"]`), arch verify via `.github/scripts/verify_macos_arch.py`. |
| `reusable-desktop-native.yml` | workflow_call | Native-image build for a platform (SignPath metadata support). |
| `reusable-desktop-verify.yml` | workflow_call | Desktop verification (compile, shared-only, optional ARM64). |
| `reusable-desktop-windows.yml` | workflow_call | Windows desktop packaging (zip/installer), optional SignPath test signing; Windows launcher must be `Metrolist.exe` and the manifest launcher check enforces it. |
| `reusable-finalize-sentry.yml` | workflow_call | Finalizes Sentry release for an app version (needs `SENTRY_AUTH_TOKEN`). |
| `reusable-ios-build.yml` | workflow_call | iOS build/test shared by CI/nightly/release. |
| `reusable-windows-manager.yml` | workflow_call | Builds Windows manager installer from `MetrolistGroup/MetrolistManager@aa7e43b` for x64/arm64; validates portable payloads with the manager's `ValidatePayload` tool. |

Also in `.github/`:
- `actions/`: `cache-rust-toolchain`, `ci-changes` (path selection), `desktop-ffmpeg`,
  `generate-icons`, `prepare-android-signing`, `prepare-ci-gradle`, `prepare-linux-webview`,
  `setup-jdk`, `upload-desktop-sentry`.
- `scripts/`: `ci_paths.py`, `flatpak-paths.cjs` (+ test), `parse_changelog.sh`,
  `release_verification.py`, `reporter-labels.cjs` (+ test), `verify_macos_arch.py`.
- `tests/`: `test_ci_selection.py`, `test_desktop_launcher.py`, `test_macos_packaging.py`,
  `test_native_workflows.py`, `test_nightly_workflow.py`, `test_release_notes.py`,
  `test_release_workflows.py`, `test_repository_checks.py`.
- `pull_request_template.md` (plain PR description guidance), `ISSUE_TEMPLATE/*`,
  `FUNDING.yml`, `actionlint.yaml`.
- The former PR disclosure workflow is deleted. The extra contributor symlink and its
  CI path entry were removed. No attribution text remains in templates or contributor
  guides.

CI notes:
- Pushes to `main` start no `ci.yml`; main is verified by the daily schedule and releases.
- Draft PRs skip CI until ready for review. New runs cancel unfinished runs per PR/branch.
- ARM64 desktop, Windows JVM packaging, Arch, Flatpak and packaged launch checks run only
  via manual workflows or releases.
- Runner setup, Blacksmith scheduling, caches and release gate: `docs/build-performance.md`.
- Workflow edits: run `python3 -m unittest discover -s .github/tests` and `actionlint`.
- Linux/Windows release assets keep stable names (`Metrolist-Desktop-windows.zip`,
  `metrolist-desktop-linux-x64-<version>.AppImage`, `Metrolist.apk`,
  `Metrolist.ipa`, etc.) for updater/package-manager recipes; native images are renamed
  to those names at release time.

---

## 7. Scripts, packaging and distribution

- `scripts/` key files: `build_appimage.sh`, `build_ios.sh`, `build_linux_webview.sh`,
  `build_windows_launcher`, `build_windows_arm64_ffmpeg.ps1`, `build_windows_webview.ps1`,
  `build_windows_signing.ps1` (maps both x64 and arm64 to `Metrolist.exe`; MSIX
  `Executable="$launcher"`), `deps.sh`, `fdroid_rebuild.sh`, `setup-hooks.sh`,
  `verify_fdroid_signature.sh`, `verify_linux_credentials.py`, `check_*.py`,
  `collect_android_apks.py`, `desktop_smoke.py`, `find_unused_strings.py`,
  `generate_altstore_source.py`, `generate_badges.py`, `gen_icons.py`,
  `generate_crowdin_processor.py`, `generate_distribution.py`,
  `generate_material_symbols.py`, `propose_distribution.py`, `outline_taskbar_icons.py`,
  `ios_entitlements.py`, `ios_version.sh`, `linux-appimage-apprun.sh`, `crowdin-post-export.js`,
  `ai_models.json`, `update_ai_models.py`, `graalvm-pins.json`, `ffmpeg/`,
  `desktop-native-image/` (native image pipeline, packaging, tests), `metromem/`,
  plus matching `test_*.py` scripts.
- `packaging/`: `nix/package.nix`, `nix/darwin.nix`, `homebrew/metrolist.rb.in`,
  `winget/MetrolistGroup.Metrolist*.yaml.in`, `aur/README.md`, `release.json`
  (release URLs/checksums template for 14.2.1).
- `flatpak/`: `com.metrolist.desktop.yaml`, `com.metrolist.desktop.metainfo.xml`
  (app ID `com.metrolist.desktop`; builds committed `main` with submodules).
- `aur/`: Arch PKGBUILD files.
- `fastlane/metadata/android/<locale>/`: store titles/descriptions/changelogs; many
  locales list `Metrolist` as title.
- `docs/`: see section 8.
- Distribution facts: Linux app ID `com.metrolist.desktop` (nightly
  `com.metrolist.desktop.nightly`); AppImage installs per-user `<app ID>.desktop`;
  stable and nightly share settings/library/single-instance lock; Flatpak only through
  flatpark; no Play Store distribution; no Flathub submission.
- Windows JVM package smoke command uses `Metrolist.exe` for both JVM `native=False` and
  native `native=True`; macOS JVM uses `Smithy.app` and native macOS uses `Metrolist.app`;
  Linux uses its AppImage launcher (`bin/Smithy`).
- Android app ID docs: `docs/install/android.md` says release app ID updates the original
  13.x app in place (`com.metrolist.music`, debug `.debug`) — update after the rebrand.

---

## 8. Documentation index (`docs/`)

`README.md` maps topics:
- Setup and code map: `development.md`, `checks.md`, `strings.md`.
- Desktop: `desktop.md`, `desktop-native-image.md`, `distribution.md`.
- Rendering/accessibility: `rendering.md`, `accessibility.md`, `media-menus.md`.
- YouTube: `innertube.md`; playback: `playback.md`, `audio-cache.md`, `audio-processing.md`,
  `mix-model.md`, `offline-mode.md`.
- Platforms: `android-startup.md`, `android-tv.md`, `ios-casting.md`, `ios-opus.md`,
  `sendspin.md`, `device-connect.md`.
- Features/protocols: `listen-together.md`, `remote-api.md`, `crash-recovery.md`,
  `ai-translation-models.md`, `romanization.md`, `translation-attribution.md`.
- Releases/CI: `releasing.md`, `build-performance.md`, `dependencies.md`,
  `kotlin-reflect.md`, `test-fixtures.md`, `changelog.md`.
- Install guides: `docs/install/{README,android,ios,windows,macos,linux}.md`.
- Other root docs: `README.md`, `AGENTS.md` (contributor rules),
  `SECURITY.md`, `funding.json`, `crowdin.yml`, `lastfm.properties`.

---

## 9. Project conventions and constraints (from `AGENTS.md` and docs)

General:
- One task per PR; include all affected callers/platforms; leave unrelated changes out.
- Check `git status` first; preserve existing work; never stage/revert/format unrelated files.
- Preserve license notices, attribution and provenance.
- No hardcoded user-facing strings in Kotlin; add English only to
  `shared/src/commonMain/composeResources/values/strings.xml` and read with
  `stringResource(Res.string.<key>)` / `pluralStringResource`. Android gets a generated
  subset; desktop uses `com.metrolist.shared.generated.resources.Res`.
- Never add/remove/rename keys in `values-*/strings.xml` (Crowdin owns locale files); base
  `values/strings.xml` is English only; no foreign strings in locale files.
- Never hardcode language/country defaults; derive content language/country from settings or
  the JVM system locale; derive bundled languages from `values-*` directories.
- Never use inline fully qualified class names; use imports.
- Preference keys: define in `constants/PreferenceKeys.kt`, expose through `Settings`,
  read with `Settings.shared.<name>`.
- UI icons: use `MetrolistIcons` / `MetrolistIconsBrand` in
  `shared/src/commonMain/kotlin/com/metrolist/shared/ui/icons/`; add missing Material
  Symbols with `materialSymbol`. Keep Android resource drawables only where needed
  (notifications, widgets, launcher icons, desktop window icon, artwork/logos).
- Android resource lookups: use `stringResource()`, `colorResource()`, `painterResource()`
  (or `LocalResources.current`), not `LocalContext.current`.
- Desktop Home must exclude library/local-only sections and `FEmusic_library*` browse IDs
  (personalized recommendations and Speed Dial allowed).
- Default (Standard) player seek bars must keep the stock Material 3 `Slider`; only the
  `colors` palette may be passed.
- Listen Together schema, JVM generation, shared models and both codecs stay synchronized;
  never replace shared models with generated JVM types.
- Rejected features (do not propose/implement): Liquid Glass UI; other streaming backends;
  Play Store publication/distribution; comment sections; YouTube Shorts; music alarms;
  new-music notifications; multiple queues; Listen Together profile pictures from local
  storage without upload; Tizen TV; web/browser client; audio visualizers; custom app icons.

Tests policy:
- Tests only for parsers/decoders with fixtures, database migration/backup/restore/import,
  credential/secret storage/crypto/protocol codecs, and the reflection-free server suites
  in `shared/build.gradle.kts` plus opt-in live/LAN probes.
- No tests by default for a bug fix/feature; never tests for view models, UI state,
  navigation, menus, motion, layout, timing, haptics or polling; never mirror
  implementation; never add a new regression suite for one fix; extend existing tests.
- If a change breaks a test outside the allowed list, delete that test.
- No coded UI tests.

Commits / PRs (this fork, adjusted for ownership rules):
- Conventional Commits, e.g. `fix(player): preserve queue position`;
  branch names `<type>/<short-kebab-case-description>` (repo rule).
- PR bodies: a few factual prose sentences, no lists; reference issues with
  `fixes: #<issue>` / `resolves: #<issue>` / `related to: #<issue>`.
- Commits and PR text must contain no extra credits, names, or attribution lines (the
  former disclosure workflow and template notes are removed). All commits are authored
  only by `Nothin-gamer`.
- Never force push `main`; use `--force-with-lease` on other branches.
- Format changed Kotlin with `ktlint --format`; run relevant checks before review.

---

## 10. Key technical notes worth remembering

- Compose resources are the single source of shared UI strings for Android and desktop.
- `Settings.shared` is initialized at startup (desktop `Main.kt`, Android `MetrolistApp`);
  preferences live in `Settings.kt` with keys in `PreferenceKeys.kt`.
- Database: Room (`MusicDatabase.kt`) with schemas in `shared/schemas/`; backup/restore and
  foreign app imports (InnerTune-derived, ViMusic-derived, Kreate, SimpMusic, Prism,
  BitChord/Replay JSON, etc.) live in `shared` and are covered by tests with fixtures.
- Playback architecture: shared `ui/playback/PlaybackController.kt`; Android
  `playback/PlayerConnection.kt` + `MusicService` + ExoPlaybackPlayer; desktop
  `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/state/playback/`; iOS
  `shared/src/iosMain/.../playback/` with `playbackObservation` cinterop.
- InnerTube / YouTube: `shared/.../api/YouTubeRepository.kt` and adjacent operations;
  stream extraction under `shared/.../youtube/`; external InnerTubeX library; PO token
  background service `MetrolistPoTokenService`. Pagination/continuation rules in
  `docs/innertube.md` (cursors retain visitor, shelf cursors resume before outer cursors,
  no prefetch on first page, etc.). Do not touch until the user allows.
- Mix/Automix: blending rendered into outgoing song's PCM; Android 8+ and Linux desktop;
  BeatWeave + bundled 1.4 MB beat model; analysis queue rules in `docs/development.md`.
- Casting: `shared/src/jvmSharedMain/kotlin/com/metrolist/shared/cast/`;
  Device Connect: `docs/device-connect.md`; Listen Together: `docs/listen-together.md`.
- Remote API/MCP adapter: `docs/remote-api.md`.
- Diagnostics: Sentry DSN via `SENTRY_DSN` Gradle property/env/`local.properties`,
  compiled into shared `BuildConfig`; empty means Sentry never starts; FOSS never reports;
  builds with `+` metadata never initialize Sentry; all diagnostics must pass through
  `redactDiagnosticText` / `redactDiagnosticUrl`. Android ANR tags in `AnrReason.kt`
  (category, component, `android.*`/`com.metrolist.*` action only; no raw description).
- Android manifest placeholders: `appLabel` (`@string/app_name` for release,
  `@string/app_name_debug` for debug); authorities use `${applicationId}`.
- Target/compile SDK 37 (minor 2) on Android modules; minSdk 24; Java/Kotlin bytecode 21;
  JDK 25 required for builds (min 25.0.5.1).
- CI runners: Blacksmith (ubuntu-2604 etc.), pinned action SHAs in workflows.
- Release assets use upstream Metrolist names; renaming them affects updater, WinGet,
  Homebrew, AUR, Nix recipes and CI checks simultaneously.
- Windows packaging contract: `Metrolist.exe` and `Metrolist.cfg` for both JVM ARM64 and
  native x64; manifest `launcher` must be `Metrolist.exe`. MSIX test signing maps both
  architectures to `Metrolist.exe`. jpackage config filename follows executable basename.
- Windows manager contract details are in section 2; the manager repo must not be edited
  from this fork. Update the pinned commit only after an accepted manager change.
- Test signing script expectations: x64 native `Metrolist.exe` + helper, ARM64 JVM
  `Metrolist.exe` + helper, installer metadata `ProductName = Metrolist`.

---

## 11. Working environment notes (this workspace)

- Cloud Linux workspace; project root is this chat's folder; the Git worktree uses a shared
  object store under `/workspace/repo.git/worktrees/...`.
- Dependencies (Gradle/SDK/JDK) are not installed by default. Install only what a build
  check needs. Long jobs must be split or run in background with a log file.
- `git` has no stored credentials for direct HTTPS push; use the available GitHub
  integration for push/PR operations. That integration does not force-push, so remote
  history rewrites are not available from this workspace.
- Plain `./gradlew` cannot run here without JDK 25 + Android SDK; PowerShell,
  actionlint, and JDK are absent. Python 3.12 is available. Verify config/workflow changes
  with static checks where a full build is not possible.
- Do not touch other chats' folders/branches or shared Git config; set commit identity per
  command (`-c user.name=... -c user.email=...`) rather than editing shared config.

---

## 12. Turn log

### Turn 1 — 2026-12-30

- Explored and mapped the repository (modules, workflows, scripts, packaging, docs, rules).
- Rebranded the app name to Smithy and set the Android package ID to `com.smithy.music`;
  set the desktop package name to Smithy.
- Removed author-disclosure workflow/template/rule text from the repository (workflow file,
  PR template, issue templates, `AGENTS.md`, `docs/checks.md`, `docs/development.md`,
  `skills/full-send/SKILL.md`).
- Created and populated this `CONTEXT.md`.
- No playback or InnerTube code was touched.
- Git history note: upstream commits inherited by the fork contain co-author/session
  trailers from third parties. Rewriting that inherited history requires a force push of
  `main`, which is not permitted/available here; all new commits from this fork contain no
  such trailers and only the `Nothin-gamer` identity.

### Turn 2 — 2026-12-31 (Windows ARM64 compatibility)

- Audited the external manager `MetrolistGroup/MetrolistManager@aa7e43b`: public,
  GPL-3.0, separate owner, no write access assumed. Its manifest validation, installer,
  process, shortcut, update and uninstall code require `Metrolist.exe`.
- Decision: use Option B. Windows JVM/ARM64 packaging uses `Metrolist`; Linux and macOS
  keep `Smithy`; Windows x64 native image package remains unchanged with `Metrolist.exe`.
- Added `windowsPackageName` / `desktopPackageName` at Gradle configuration level and
  propagated them to the Windows portable manifest/app directory and integrity checks.
- Updated `.github/workflows/reusable-desktop-windows.yml` (launcher entry, ProductName,
  manifest launcher check), `scripts/build_windows_signing.ps1` (both architectures map to
  `Metrolist.exe`; MSIX executable remains dynamic), `scripts/desktop_smoke.py`,
  `scripts/test_desktop_smoke.py`, and `docs/install/windows.md`.
- Updated macOS packaging test config fixtures to `Smithy.cfg` and added a workflow/package
  contract test covering Linux/macOS Smithy names and Windows `Metrolist.exe`.
- Removed remaining disclosure/template/tooling references and the extra contributor
  symlink; kept legitimate product model-provider features and upstream code untouched.
- Recreated this detailed `CONTEXT.md` with the current state.
- Added a manager-side dynamic-launcher patch proposal during the audit (tested in a
  scratch copy only; not applied to the external repo or Smithy).

### Test status in this workspace

Executed successfully:
- `python3 -m unittest discover -s .github/tests` (60 tests)
- `python3 scripts/test_desktop_smoke.py` (15 tests)
- `python3 -m unittest discover -s scripts/desktop-native-image -p test_native_pipeline.py` (23 tests)
- `python3 scripts/test_linux_appimage_apprun.py` (10 tests, 2 skipped)
- `python3 scripts/test_build_appimage.py` (7 tests)
- `python3 scripts/test_distribution.py` (10 tests)
- `python3 scripts/test_compose_resource_escapes.py`
- `python3 scripts/test_translation_mechanics.py` (10 tests)
- `bash aur/test-recipe.sh`
- `git diff --check`

Not available here (must stay unverified until CI or a real build runs):
- JDK 25 / Android SDK / Gradle packaging build, Windows ARM64 JVM jpackage output.
- PowerShell signing script execution and MSIX bundle creation.
- Windows registry/Start Menu/process end-to-end manager tests and actual ARM64 install.
- `actionlint` (not installed).

### History and attribution note

- All commits created for this fork use only `Nothin-gamer` as author and committer,
  with Conventional Commit messages and no extra credit/attribution trailers.
- `origin/main` and its inherited upstream ancestors contain third-party commit text and
  trailers that predate this fork. Rewriting that base would require a force push of
  `main`, which is forbidden here, and the available push integration is fast-forward
  only. Do not attempt to rewrite inherited upstream history without a new user-approved
  force-push path. New branch commits must remain clean.

### Next steps

1. Push this change to the existing PR #1 branch and confirm the PR remains open and
   unmerged. Do not create another PR.
2. Check CI for Windows ARM64 payload validation and Windows test signing when runners run
   it; fix only real failures.
3. Do not start Phase 2 or touch playback/InnerTube until the user explicitly asks.
4. Keep all future repository text, commit messages, PR descriptions, and comments free of
   external credit or service attribution.
