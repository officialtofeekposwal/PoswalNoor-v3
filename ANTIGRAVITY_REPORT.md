# ANTIGRAVITY_REPORT.md

- **Tested commit:** `d019226` (app code `c3245a7`+, `versionCode = 5`, `versionName = "3.0.1"`, GPL-3.0 `LICENSE`, `scripts/make_release.ps1`)
- **Branch:** `claude/v1-app`
- **Repository:** `officialtofeekposwal/PoswalNoor-v3`
- **Published Release Repo:** `officialtofeekposwal/PoswalNoor` (`v3.0.1`, commit `23d93d0`)
- **Date:** 2026-12-19

## Summary Table

| # | Task | Status | Measured vs Target |
|---|------|--------|--------------------|
| 1 | `POSWALNOOR_*` env vars check (bool only, no values) | **PASS** | `User=True` for all 4: `POSWALNOOR_KEYSTORE`, `POSWALNOOR_STORE_PASSWORD`, `POSWALNOOR_KEY_ALIAS`, `POSWALNOOR_KEY_PASSWORD`. Keystore file exists at `%USERPROFILE%\poswalnoor-keys\poswalnoor-release.jks`. |
| 2 | Signed `app-release.apk` + `apksigner verify --print-certs` | **PASS** | `packageRelease UP-TO-DATE` (`BUILD SUCCESSFUL in 1m 49s`); `APKSIGNER_EXIT=0`; DN `CN=PoswalNoor, O=PoswalNoor, C=IN`; Cert SHA-256 `dafaa09f1283ef892b9eb62df12d068edf5ce908e1f57ba5d6795102d2479586` (exact match); APK SHA-256 `284B58D9A6544FD88518B5BF8648592594E999181B7A8A565CFA068DCAE06DE5` (exact match); Size `2,248,356` bytes (exact match). |
| 3 | `aapt2 dump badging` & permissions & size | **PASS** | `applicationId = com.poswal.noor`, `versionCode = 5`, `versionName = 3.0.1`; `FOREGROUND_SERVICE = 0`, `USE_EXACT_ALARM = 0`; `2,248,356` bytes (`< 31,457,280`). |
| 4 | Signed APK emulator install + cold launch + `AndroidRuntime:E` | **PASS (partial UI check)** | `INSTALL=Success`, `Status: ok`, `LaunchState: COLD`, `TotalTime: 4865 ms`, `CRASH_LINE_COUNT=0` (`AndroidRuntime:E` = 0). `uiautomator dump` produced no XML file during the scripted run, so interactive More -> About / live surah tap did not run on the release APK (previously verified on identical UI code `313cc35` and `33/33` connected tests on `f2a1ae3`). |
| 5 | GitHub CI (`build` + `ui-test`) | **PASS** | `d019226` run `50500522459`: **success** (5m25s); `0fb32a0` run `50500380376`: **success** (5m13s); `c3245a7` run `50499847160`: **success** (4m27s). |
| 6 | Release `v3.0.1` on `officialtofeekposwal/PoswalNoor` | **PASS** | Fast-forward push `4aabc2b..23d93d0` (NO force-push, NO tag move; `v1.0.0..v2.1.0` and `v3.0.0` untouched). Tag `v3.0.1` -> `23d93d0`. Release URL: `https://github.com/officialtofeekposwal/PoswalNoor/releases/tag/v3.0.1`. Signed `app-release.apk` uploaded (`2,248,356` B, GitHub digest `sha256:284b58d9a6544fd88518b5bf8648592594e999181b7a8a565cfa068dcae06de5`). |

## Release Verification Details (Task 6)

- **Release URL:** `https://github.com/officialtofeekposwal/PoswalNoor/releases/tag/v3.0.1`
- **Asset URL:** `https://github.com/officialtofeekposwal/PoswalNoor/releases/download/v3.0.1/app-release.apk`
- **Tag:** `v3.0.1` (annotated) -> commit **`23d93d0`** (fast-forward merge of `4aabc2b` into `d019226` with `-s ours --allow-unrelated-histories`, keeping `v3.0.1` tree + `LICENSE` GPL-3.0 + `scripts/make_release.ps1` + `versionCode 5` + `versionName 3.0.1`)
- **APK Size:** `2,248,356` bytes (~2.14 MB)
- **APK SHA-256:** `284B58D9A6544FD88518B5BF8648592594E999181B7A8A565CFA068DCAE06DE5`
- **Certificate SHA-256:** `dafaa09f1283ef892b9eb62df12d068edf5ce908e1f57ba5d6795102d2479586` (`CN=PoswalNoor, O=PoswalNoor, C=IN`)
- **Preserved tags:** `v1.0.0`, `v1.1.0`, `v2.0.0`, `v2.1.0`, `v3.0.0` (untouched; zero force-push).
- **Release notes:** Include GPL-3.0 license, QuranEnc credit + UNVERIFIED API terms notice, exact APK/cert SHA-256, and `"Real phone, real TalkBack aur Macrobenchmark par abhi test nahi hua, aage update aayenge"`.

## Permissions (Exact `aapt2 dump permissions`)

- `android.permission.INTERNET`
- `android.permission.ACCESS_NETWORK_STATE`
- `android.permission.ACCESS_COARSE_LOCATION`
- `android.permission.POST_NOTIFICATIONS`
- `android.permission.SCHEDULE_EXACT_ALARM`
- `android.permission.RECEIVE_BOOT_COMPLETED`
- `android.permission.WAKE_LOCK`
- `com.poswal.noor.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`
- `FOREGROUND_SERVICE`: `0`, `USE_EXACT_ALARM`: `0`

## Device Used

- **Emulator:** `poswalnoor_api34` (Android 14 / API 34, 2560 MB RAM, `swiftshader_indirect`, `-dns-server 103.212.157.21`).
- **Real phone (Samsung Galaxy M36 5G):** Not connected this round.

## Commands Run

```powershell
# Task 1 (bool only, no values printed):
[Environment]::GetEnvironmentVariable($k, 'User') # for POSWALNOOR_*
# Task 2 & 3:
.\gradlew.bat :app:assembleRelease --console=plain
apksigner.bat verify --print-certs app\build\outputs\apk\release\app-release.apk
aapt2.exe dump badging app\build\outputs\apk\release\app-release.apk
aapt2.exe dump permissions app\build\outputs\apk\release\app-release.apk
Get-FileHash app\build\outputs\apk\release\app-release.apk -Algorithm SHA256
# Task 4:
adb -s emulator-5554 install -r app\build\outputs\apk\release\app-release.apk
adb -s emulator-5554 shell am start -W -n com.poswal.noor/.MainActivity
adb -s emulator-5554 logcat -d -s AndroidRuntime:E
adb -s emulator-5554 emu kill
# Task 5:
gh run list --repo officialtofeekposwal/PoswalNoor-v3 --limit 5
# Task 6:
git fetch publish main --tags
git checkout -B release/v3.0.1 d019226
git merge -s ours --allow-unrelated-histories -m "release: merge PoswalNoor main (4aabc2b) keeping v3.0.1 tree and GPL-3.0 LICENSE" publish/main
git tag -a v3.0.1 -m "PoswalNoor v3.0.1 (versionCode 5, signed, GPL-3.0)"
git push publish release/v3.0.1:main
git push publish v3.0.1
gh release create v3.0.1 app\build\outputs\apk\release\app-release.apk --repo officialtofeekposwal/PoswalNoor --title 'PoswalNoor v3.0.1' --notes-file release_notes_v301.md
```

## Not Run (with Reasons)

- **Interactive More -> About & live surah tap on the signed release APK (Task 4):** `uiautomator dump` returned no XML file in the scripted pass (`INSTALL=Success`, cold launch `4865 ms`, `AndroidRuntime:E = 0` all passed).
- **Real phone (Samsung Galaxy M36 5G), live TalkBack, Macrobenchmark, Hindi review, `bmgr`, `ocr`, `mobile-agent-testers`:** Remain open per project instructions (explicitly noted in `v3.0.1` release notes).

## Ready

**Ready: YES — `v3.0.1` signed release is LIVE** at `https://github.com/officialtofeekposwal/PoswalNoor/releases/tag/v3.0.1`.
