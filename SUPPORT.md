# Support & Troubleshooting / Destek

## Verifying a Release Checksum (Windows PowerShell)

Before running a downloaded executable from [GitHub Releases](https://github.com/fkalsasx/CrashGuard-Engine/releases/latest), compare its SHA-256 hash against the checksum listed on the release page:

```powershell
Get-FileHash .\CrashGuardEngine-v1.1.0.exe -Algorithm SHA256
```

Do not run the file if the hash does not match, and do not disable your antivirus or security software.

## Getting Help

1. Check existing [Issues](https://github.com/fkalsasx/CrashGuard-Engine/issues) to see if your game or launcher issue is already tracked.
2. Open a new issue using the **Bug report** or **Game adapter request** form.
3. Include the CrashGuard Engine version, Windows version, game name, launcher, expected behavior, and observed behavior.
4. Redact personal Windows usernames, account credentials, or unrelated file contents before attaching logs or screenshots.

For security-sensitive reports, see [SECURITY.md](SECURITY.md).
