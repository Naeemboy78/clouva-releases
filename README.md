# Clouva — Official Public Releases

Official public APK distribution repository for **Clouva**, an Android cloud backup application with Telegram integration developed by **Shafiur Rahman Naeem**.

- **Portfolio & Product Overview:** https://shafiur-naeem.pages.dev/projects/clouva/
- **Latest Releases:** https://github.com/Naeemboy78/clouva-releases/releases
- **Contact:** shafiurnaeem@gmail.com

> This repository hosts public release information and verified, signed APK binaries only. Application source code is maintained separately in a private repository.

## Choosing the Right APK

| Variant | Architecture | Best For |
|---|---|---|
| **Universal APK** | `arm64-v8a` + `armeabi-v7a` | **Recommended** for most Android users |
| **ARM64 APK** | `arm64-v8a` | Modern 64-bit Android smartphones (smaller download) |
| **ARMv7a APK** | `armeabi-v7a` | Legacy 32-bit ARM Android 10+ devices |

## Verifying Downloads

Every release includes `SHA256SUMS.txt` and `RELEASE_NOTES.md`. Verify your downloaded APK on Windows PowerShell or Linux/macOS before installing:

```powershell
# Windows PowerShell
Get-FileHash .\clouva-v1.0.0-universal-release.apk -Algorithm SHA256
```

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
```

## Technical Identity
- **Package ID:** `com.naevo.cloud`
- **Minimum Android Version:** Android 10 (API 29)
- **Target Android Version:** Android 15 (API 35)
- **Signing Certificate SHA-256:** `e2475f80f46c24a0f777d7e6f0db7f2b6f6ded062c527c29728430c6ed719066`
