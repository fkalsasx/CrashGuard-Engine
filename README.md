# CrashGuard Engine

**A Windows desktop utility for game integrity checks, crash analysis, and safer recovery.**

[English](README.md) · [Türkçe](README.tr.md)

CrashGuard Engine helps you discover game installations, check file integrity, make crash evidence easier to understand, and investigate mod-related problems.

## Features

- Discovers installations for Steam, Epic Games, GOG, Xbox, EA, and Ubisoft from known launcher records, with dedicated adapters for 16 major PC games (GTA V, Cyberpunk 2077, Skyrim SE, Assetto Corsa, Baldur's Gate 3, ELDEN RING, Fallout 4, Red Dead Redemption 2, The Witcher 3, Starfield, Hogwarts Legacy, Stardew Valley, Counter-Strike 2, Palworld, Monster Hunter: World, and No Man's Sky).
- Runs read-only, cancellable game-file integrity scans.
- Parses Windows `.dmp` (`MDMP`) crash minidumps read-only to resolve the faulting module, relative offset, Access Violation details (`READ`/`WRITE`/`DEP` and NULL pointer detection), OS build/CPU architecture (`SystemInfoStream`), and direct active-mod ownership without exposing user paths.
- Classifies faulting modules across GPU drivers, DirectX/Vulkan, upscalers & frame generation (DLSS/FSR/XeSS/Streamline), anti-cheat/DRM drivers (EAC/BattlEye/Vanguard/FACEIT), overlays, Visual C++ runtimes, and mod loaders (`UE4SS`, `SMAPI`, script extenders), and flags co-loaded suspect hooks when crashes surface in generic system DLLs.
- Parses both Windows Event `1000` and Windows Error Reporting Event `1001` (`APPCRASH`/`BEX64`) records safely, ranking crash records, executable integrity results, and mod matches as evidence.
- Clearly presents severity, confidence, risk, and a verification plan.
- Requests approval and creates a recovery point before actions that change files.
- Uses a safe rollback approach when a recovery step cannot be verified.
- Includes Turkish and English interfaces.
- Verifies official Steam artwork and falls back to the CrashGuard Engine cover when an image is invalid.

## Download

Download the latest Windows 10/11 x64 build from [GitHub Releases](https://github.com/fkalsasx/CrashGuard-Engine/releases/latest).

1. Download <code>CrashGuardEngine-v1.2.0.exe</code>.
2. Verify the file against the SHA-256 value on the release page.
3. Run the executable.

The app is a standalone, single-file build and does not require a separate .NET installation.

## Safety and privacy

CrashGuard does not present missing evidence as a definitive diagnosis. Game paths, hash results, and diagnostic logs stay on your computer by default. Online research and support-package exports are started by you. You should not disable your security software.

## Recorded verification — December 9, 2026 (`v1.2.0`)

- All 181 automated tests passed (including 56-byte MDMP Access Violation & SystemInfo parsing, co-loaded suspect detection, DLSS/FSR/Anti-Cheat classification, Event 1001 WER XML safety, and 16 game adapters).
- The release build completed with zero errors.
- Packaged single-file executable startup check (`CrashGuardEngine-v1.2.0.exe`) completed cleanly.

See the [latest release notes](https://github.com/fkalsasx/CrashGuard-Engine/releases/latest) for current build details.

## Report a problem

Open an [Issue](https://github.com/fkalsasx/CrashGuard-Engine/issues) with the game name, steps to reproduce, expected result, and observed result. Do not include passwords, account credentials, or personal file contents.
