# 3A-UpdateStop

Keeping the preferred old version of **3A Cloud Gaming (3A云游)** alive: the
force-update popup after login is removed and update checking is permanently
disabled.

- Original APK: `3A CLOUD GAMING UPDATE.apk` (Git LFS) — `com.sayx.sagame`
  **2.7.32 (160749)**, Flutter (Dart 3.6.0), 10 DEX, 49 native libs
- Patched APK: see release **[v2.7.32-noupdate.2](https://github.com/skyro777/3A-UpdateStop/releases/tag/v2.7.32-noupdate.2)**

> The first release (`v2.7.32-noupdate`) **crashed on launch** and has been
> deleted. Details in the post-mortem below.

## Download

| File | What |
|---|---|
| [`3A-CLOUD-GAMING-2.7.32-NOUPDATE.apk`](https://github.com/skyro777/3A-UpdateStop/releases/download/v2.7.32-noupdate.2/3A-CLOUD-GAMING-2.7.32-NOUPDATE.apk) | Patched, signed, ready to install |
| `release-sha256.txt` | published alongside the APK |

## Install

1. **Uninstall the previous build first** (the original app *and* the broken
   first patched build, if installed). This build is re-signed (the original
   signing key is not available), so Android refuses in-place updates, and a
   stale hot-patch cache from an old install would also be a problem. A clean
   install also clears any cached update-check response.
2. Install the APK, allow installs from unknown sources.
3. Log in. The update popup that used to appear right after login
   (“发现新版本 V2.7.36 / 抢先体验”) must no longer appear.

## What is patched (2 ZIP entries out of 6,952)

| File | Change | Why |
|---|---|---|
| `lib/arm64-v8a/libapp.so` | `version_manage/get_info` → `version_manage/get_inf0` | This is the **only data source** of the post-login update popup. The Dart code (`game_3a/dialog/upgrade/upgrade_dialog.dart`) shows the dialog only when the `POST /3agame/version_manage/get_info` response says a newer version exists. With the endpoint broken the request fails exactly like the offline case (the server returns a clean 404), and the dialog is never triggered. |
| `classes8.dex` | `version_manage/get_hotfix_info` → `...get_hotfix_inf0` | The app ships a native hot-patch engine (`nc.*` / `com.hotpatch.SoPatchLoader`, initialised in `CloudGame.attachBaseContext`, polled right after first login) that can bsdiff-replace `libapp.so` from the server on every launch. With this URL broken it can never revert the patch above. |

**Deliberately NOT patched anymore** (v1 did, and it caused the crash — and
the spoofing was pointless anyway): the version values. The manifest keeps
`versionName 2.7.32` / `versionCode 160749`, the Dart constants and
`BuildConfig.VERSION_NAME` keep their original values. The app reports its
real version to 3A's servers exactly like the genuine build — this is the
safest option for login compatibility (`login_by_wx` and every other API
request carries the version from `PackageInfo`).

Everything else in the APK is byte-identical to the original, including all
49 native libraries (kept 16 KiB page-aligned, `extractNativeLibs=false`
preserved), all resources and all other DEX files.

## Post-mortem: why the first patched build crashed

The first patch also rewrote the string `"2.7.32"` → `"9.9.99"` inside
`classes8.dex` (`BuildConfig.VERSION_NAME`) using a blind byte search. DEX
string tables must be **sorted by UTF-16 code point order**; `'9'` (U+0039)
sorts after `'2'` (U+0032), so the patched string jumped past its neighbour
`"200"` in the sorted table:

```
W com.sayx.sagam: Zip open failed: Failure to verify dex file
  '.../base.apk!classes8.dex': Out-of-order string_ids: '9.9.99' then '200'
E AndroidRuntime: java.lang.ClassNotFoundException:
  Didn't find class "com.sayx.sagame.CloudGame"
```

Android's `DexFileVerifier` rejected the whole `classes8.dex` (which contains
the `CloudGame` Application class), so the process died on every launch.

Fixes in v2 of the patcher (`scripts/patch_apk.py`):

- the DEX patch is applied only after **parsing the real `string_ids`
  table** and locating the target string by pool index (no blind search);
- the replacement is proven to preserve the sorted order against **both
  neighbours** before a single byte is written;
- after patching, the **entire string table (59,838 entries)** is re-parsed
  and re-validated;
- the CI pipeline runs **`dexdump`** (the same ART `libdexfile` verifier the
  device uses) over every DEX file and aborts the release if any of them
  fails to verify.

## Login status (2026-12-01) - IMPORTANT

**WeChat login is currently dead for EVERYONE** - official app, H5 client,
every mod, and this build. Around 2026-11-30, 3ayx removed the WeChat
login routes from their backend (verified on all 10 IPs of
api-3acg.3ayx.net):

- `POST /3agame/resource_manage/login_by_wx` -> 404 (route removed)
- `POST /3agame/resource_manage/get_wx_ticket` -> 404 (this is where the
  扫码登录/QR button gets its parameters -> **the QR code never appears**)
- `POST /3agame/resource_manage/gettoken` -> 404

The 微信登录 (SSO) button additionally can never work on a re-signed build:
WeChat (com.tencent.mm) checks the calling APK's certificate MD5 against
the one registered on the WeChat Open Platform for app id
`wx6c9838146fd2cc29` (3ayx's `CN=Lucers Tu, O=3ayx`,
MD5 `32a5bf5af1294ad89bf1d8d25306c64e`) and rejects mismatches with
errCode -6. The Brazilian "unlimited time" mods pass that check only
because their author holds 3ayx's leaked private key - and even they
cannot complete a fresh login now that `login_by_wx` is a dead route.

### Solution: international phone login (+91) - v3 build

`v2.7.32-noupdate.3` patches the app's hard-coded China-only phone login
into an international one:

| Dart constant | before | after |
|---|---|---|
| area code in `login_by_phone_V2` / `send_sms_code_v2` / `bind_mobile_by_sms_V2` | `"86"` | `"91"` |
| `StringUtils.phoneRegExp` (shared validator) | `^1[3456789]\d{9}$` | `^[0-9]{5,13}(?:)$` |

Both backend endpoints are alive and accept `area_code:"91"` (verified
up to the captcha step). To log in: enter your 10-digit Indian mobile
number on the default login form, complete the Tencent slider captcha,
enter the SMS code. No WeChat needed.

If 3ayx ever restores the WeChat routes, the 扫码登录 button will start
working again **by itself** on this build (the QR flow never depended on
the APK signature - the backend supplies the signature string).

Full analysis: [docs/wechat-login-solution.md](docs/wechat-login-solution.md)

### WeChat Pay

Same situation: the direct WeChat-pay button is signature-checked; the
扫码支付 (QR payment) option is display-a-QR based and signature-free,
but shares the backend-removal risk. Phone-based recharge is unaffected.

### How the update flow works (analysis findings)

- The version check is a `POST https://api-3acg.3ayx.net/3agame/version_manage/get_info`
  with `{"platform_type": 1}` (found via blutter string analysis + confirmed
  by probing the endpoint).
- The server **always** returns the latest version info regardless of the
  client's reported version (`version: "2.7.36_160783"`, `is_mandatory`,
  `title: "发现新版本"`, `contents`, APK `url`) — the comparison is done
  client-side in Dart.
- The popup is `UpgradeDialog` with buttons `抢先体验` / `立即安装` / `下次再说`
  (`下次再说` is hidden when the server marks the update mandatory).
- A separate, harmless `version_update` message type exists in the in-app
  message center (list item, not a modal).
- The native hot-patch engine polls
  `POST .../version_manage/get_hotfix_info` with
  `{"versionTag": "2.7.32_160749", "userId": ...}` right after the first
  login and can replace `libapp.so` from `filesDir/app_patched/` — hence the
  second patch.

## Reproducing

Workflows in `.github/workflows/` (all heavy work runs in GitHub Actions, not
locally):

| Workflow | Purpose |
|---|---|
| `apk-reconnaissance.yml` | APK metadata/structure inventory |
| `3a-cloud-gaming-update-full-decompile.yml` | JADX Java + apktool smali/resources + native inventory |
| `blutter-analysis.yml` | String-level analysis of the Flutter AOT payload (`libapp.so`) |
| `patch-and-release.yml` | Runs `scripts/patch_apk.py` (v2) on the original LFS APK, signs with `ci/3amod.keystore`, verifies (apksigner / zipalign / aapt / **dexdump on every DEX** / byte-diff) and publishes the GitHub release |

The patcher (`scripts/patch_apk.py`) is fully deterministic — the release APK
is bit-for-bit reproducible from this repository.

```bash
# local reproduction
python3 scripts/patch_apk.py "3A CLOUD GAMING UPDATE.apk" patched-unsigned.apk
apksigner sign --ks ci/3amod.keystore --ks-pass pass:3AUpdateStop!2025 \
  --ks-key-alias 3amod --out patched-signed.apk patched-unsigned.apk
# structural verification with ART's own verifier (same as on-device)
dexdump -l plain patched-unsigned.apk  # or extract classes*.dex first
```

## Files

```
3A CLOUD GAMING UPDATE.apk   original APK (Git LFS, sha256 e06059bf...955cb)
Screenshot_20261116-113510.jpg  the original update popup
log.txt                       adb logcat of the v1 crash (out-of-order string_ids)
scripts/patch_apk.py          the surgical patcher (v2, sort-safe)
scripts/apk_diff_report.py    independent CI verification
ci/3amod.keystore             release signing key (throwaway, for this mod only)
```
