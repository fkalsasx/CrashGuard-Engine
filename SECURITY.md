# Security Policy

CrashGuard Engine is a Windows desktop utility for read-only game integrity checks, `.dmp` (`MDMP`) minidump analysis, and approval-gated recovery.

## Reporting a Vulnerability

Use the repository's **Security → Advisories → Report a vulnerability** option when private reporting is available. If it is unavailable, open a minimal issue asking for a private contact route without disclosing exploit steps, raw crash dumps containing personal data, or credentials.

Include the release version (for example `v1.1.0`), Windows version, reproduction steps, and potential impact.

## Release Integrity & Boundaries

- Always download releases only from [GitHub Releases](https://github.com/fkalsasx/CrashGuard-Engine/releases) and verify the executable against the published SHA-256 checksum before running.
- Never disable Windows Defender or other security software to run CrashGuard Engine.
- Integrity scans and `MDMP` minidump parsing operate read-only by default. File-modifying recovery actions require explicit user approval and create a recovery point first.
- Game paths, hashes, and diagnostic logs stay local unless you explicitly trigger online research or export a support package.
