# Minecraft Java Launcher

An open-source, modular **Minecraft: Java Edition** launcher for Android (minSdk 26 / Android 8.0+, targetSdk 35, compileSdk 36) built with **Kotlin**, **Jetpack Compose + Material 3**, **Clean Architecture + MVVM**, **Hilt**, **Room**, **Kotlin Coroutines + StateFlow**, **OkHttp / Retrofit**, and **Kotlinx Serialization**.

Licensed under the [Apache License 2.0](LICENSE). See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for third-party attributions and runtime/service notices.

---

## Architecture & Module Map (29 Gradle Modules)

- **`:app`** — Single-activity Compose + Material 3 navigation shell (`MainActivity`), Custom Tabs OAuth callback handler (`OAuthCallbackActivity`), and isolated `:game` process activity (`GameActivity`).
- **`:core:*`**
  - `:core:common` — `AppResult<T>`, `AppError`, `ErrorCategory`, `JsonConfig`, `SafeArchiveExtractor` (ZipSlip protection).
  - `:core:logging` — `LauncherLogger` with live ring buffer (`Console` stream), file rotation, and crash capture.
  - `:core:security` — Android Keystore AES-256-GCM `CredentialVault` for encrypted OAuth tokens (never stored in Room, logs, or plaintext prefs).
  - `:core:filesystem` — `LauncherDirectoryManager` managing isolated instance roots, versions, libraries, assets, natives, and runtimes.
  - `:core:network` — `DownloadEngine` with SHA-1/SHA-256/SHA-512 verification, cancellation, retries, and progress reporting.
  - `:core:database` — Room database (`LauncherDatabase`) storing non-secret account metadata, instance configs, version index, and installed Modrinth items.
  - `:core:runtime` — `JavaRuntimeManager`, CPU ABI probe, archive importer (`.tar.xz`, `.tar.gz`, `.zip`), and `NativeRuntimeBridge` (`libmclauncher_exec.so` `JLI_Launch` JNI source in `core/runtime/src/main/cpp/`).
  - `:core:graphics` — `RendererBackend` (`GL4ES`, `LTW`, `VIRGL`, `ZINK`), `GraphicsCapabilityProbe`, `AndroidInputDispatcher` (GLFW key/mouse/gamepad mapping), and `VirtualControlsOverlay`.
- **`:domain:*`** — Pure Kotlin models, repository contracts, `VersionInheritanceResolver`, `LoaderCompatibilityValidator`, and `LaunchCommandBuilder`.
- **`:data:*`** — Implementations for Microsoft / Ely.by (`authlib-injector`) / Local accounts (`data:account`), Mojang manifests (`data:minecraft`), isolated instances + `.mrpack` import/export (`data:instance`), Fabric & Forge installers (`data:modloader`), Modrinth v2 API + dependency resolution (`data:modrinth`), and `MinecraftLaunchEngineImpl` (`data:runtime`).
- **`:feature:*`** — Jetpack Compose screens & ViewModels for `home`, `accounts`, `versions`, `instances`, `modrinth`, `javamanager`, `settings`, and `console`.

---

## Build & Configuration

### Prerequisites
- JDK 17+ (project verified with Android Studio JBR / OpenJDK 25)
- Android SDK Platform 36 (`compileSdk = 36`, `minSdk = 26`, `targetSdk = 35`)
- Gradle 9.1.0 Wrapper (`./gradlew` / `.\gradlew.bat`)

### OAuth Client IDs (Required for Online Accounts)
OAuth client IDs are intentionally **not** hardcoded. Pass them in `gradle.properties` or via `-P` Gradle flags at build time:

```properties
MICROSOFT_CLIENT_ID=your-azure-public-client-id
ELYBY_CLIENT_ID=your-elyby-oauth-client-id
```

Redirect URIs registered in `AndroidManifest.xml` (`OAuthCallbackActivity`):
- Microsoft: `mclauncher://oauth/microsoft`
- Ely.by: `mclauncher://oauth/elyby`

### Release Signing
Copy `release-signing.properties.example` to `release-signing.properties` (gitignored) or set `MCLAUNCHER_KEYSTORE_PATH`, `MCLAUNCHER_KEYSTORE_PASSWORD`, `MCLAUNCHER_KEY_ALIAS`, and `MCLAUNCHER_KEY_PASSWORD`. If omitted, `assembleRelease` falls back to debug signing for local verification.

### Gradle Commands (Windows PowerShell)
```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"

# Run all JVM & Android unit tests
.\gradlew.bat :core:common:test :domain:account:test :domain:minecraft:test :domain:modloader:test :domain:instance:test :domain:modrinth:test :domain:launcher:test testDebugUnitTest

# Compile instrumentation tests & run Android Lint
.\gradlew.bat :app:compileDebugAndroidTestKotlin lintDebug

# Build Debug & R8-minified Release APKs
.\gradlew.bat assembleDebug assembleRelease
```

Verified APK outputs:
- Debug: `app/build/outputs/apk/debug/app-debug.apk`
- Release (R8 minified + resource shrunk): `app/build/outputs/apk/release/app-release.apk`

---

## Known Limitations & Native Runtime Notes

1. **NDK / CMake Native Build**: The C++ JNI launcher (`core/runtime/src/main/cpp/mclauncher_exec.cpp` + `CMakeLists.txt`) is included, but `core/runtime/build.gradle.kts` does not wire `externalNativeBuild` by default because Android NDK/CMake may not be installed on all build hosts. Without NDK compilation of `libmclauncher_exec.so` and bundled GL4ES/VirGL/Zink/LWJGL native `.so` libraries in `jniLibs/arm64-v8a`, `NativeRuntimeBridge` safely detects the missing native bridge and `MinecraftLaunchEngineImpl` reports `ErrorCategory.NATIVE_LIBRARY_FAILURE` with diagnostic details rather than crashing.
2. **Legacy Forge Processors**: Forge 1.13+ installer JARs requiring desktop post-install processor execution need an active compatible Java runtime; the launcher extracts `install_profile.json` and `version.json`, downloads declared libraries, and warns cleanly when desktop-only processors require runtime execution.
3. **On-Device Gameplay Verification**: Unit tests (using MockWebServer, Room in-memory/temp files, MockK, and Turbine), Android Lint, AndroidTest compilation, `assembleDebug`, and R8 `assembleRelease` have all been executed and verified. Live on-device `GameActivity` rendering and real Minecraft JAR execution require an ARM64 Android device with NDK-compiled native libraries (`libmclauncher_exec.so` + GL translation `.so`s) and an imported/downloaded Android OpenJDK runtime.
