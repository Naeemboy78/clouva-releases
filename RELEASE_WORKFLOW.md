# Clouva Future Release Workflow

Follow this checklist whenever publishing a new version (for example, `v1.0.1`) without overwriting or deleting previous releases.

## 1. Build & Independently Verify Signed Release APKs
1. Build release APKs from the private Android project (`C:\NAEVO CLOUD`) preserving `com.naevo.cloud` and `naevo-release.jks`.
2. Stage ONLY the signed release APKs (`universal`, `arm64-v8a`, `armeabi-v7a`) into `C:\portfolio\release-assets\clouva-v<VERSION>\`.
3. Verify each APK with Android SDK tools (`aapt2 dump badging` and `apksigner verify --print-certs`) to confirm:
   - Package ID remains `com.naevo.cloud`
   - `versionName` and `versionCode` incremented properly
   - Signing certificate SHA-256 remains `e2475f80f46c24a0f777d7e6f0db7f2b6f6ded062c527c29728430c6ed719066`
   - Individual APK size is well under GitHub Releases' 2 GiB per-asset limit
4. Never stage debug APKs, `.jks` keystores, `keystore.properties`, `local.properties`, or credentials.

## 2. Generate Checksums & Release Notes
1. Generate `SHA256SUMS.txt` using `Get-FileHash -Algorithm SHA256`.
2. Write accurate `RELEASE_NOTES.md` covering real changes, APK variants, Android compatibility, and installation instructions.

## 3. Publish a New GitHub Release (Preserve Older Releases)
Run the reusable release script from `C:\portfolio`:

```powershell
.\scripts\publish-clouva-release.ps1 -Version "1.0.1"
```

- Always create a **new** tag (`v1.0.1`).
- **Never** delete or overwrite earlier releases (`v1.0.0`, etc.).
- Attach all 3 APK variants, `SHA256SUMS.txt`, and `RELEASE_NOTES.md`.

## 4. Verify Anonymous Downloads
Download each new asset anonymously (no GitHub auth headers) and confirm:
- HTTP `200` with valid ZIP/APK binary header (`PK`) — not an HTML error page
- Exact byte size matches local artifact
- Recalculated SHA-256 matches `SHA256SUMS.txt`
- `apksigner verify` passes

## 5. Update Portfolio & Redeploy
1. Update `apkRelease` in `C:\portfolio\src\data\projects.ts` with the new version, sizes, SHA-256 hashes, release notes, and verified GitHub Release asset URLs.
2. Run `npm.cmd run lint && npm.cmd run build` and deploy via `wrangler.cmd pages deploy out --project-name shafiur-naeem --branch main --commit-dirty=true`.
3. Test all 3 live download buttons on `https://shafiur-naeem.pages.dev/projects/clouva/`.
