# WeChat login - final status (2026-12-01) + what to use instead

## TL;DR

1. **WeChat login is currently broken for EVERYONE** - the official app,
   the H5 client, every mod, and this patched build. 3ayx removed the
   WeChat login endpoints from `api-3acg.3ayx.net` around 2026-11-30.
   No APK change can fix that.
2. **Use phone login on the v3 build** (`v2.7.32-noupdate.3`): it is
   patched for international / Indian (+91) numbers, and the SMS login
   endpoints are alive. This is the only working login channel today.
3. The WeChat buttons stay in the app: if 3ayx restores the endpoints,
   the scan-login (QR) flow will start working again by itself, even on
   this re-signed build.

## Evidence - the backend removal (all verified 2026-12-01)

`POST` against `https://api-3acg.3ayx.net/3agame/...`, tested on **all 10
A records** of the host (106.46.24.164, 111.172.211.179, 111.174.12.214,
111.47.131.86, 111.48.138.86, 116.162.51.217, 119.36.124.138,
120.226.150.143, 123.6.122.133, 36.158.204.187):

| Endpoint | Response |
|---|---|
| `resource_manage/login_by_wx` | `404 page not found` (Gin: route not registered) |
| `resource_manage/get_wx_ticket` | `404 page not found` |
| `resource_manage/gettoken` | `404 page not found` |
| `resource_manage/login_by_phone_V2` | alive (field validation error = route exists) |
| `resource_manage/send_sms_code_v2` | alive, **accepts `area_code:"91"`** (answers "请完成验证码验证" = proceed to captcha) |
| `resource_manage/quick_login_by_phone_number` | alive (one-key, CN carriers only) |
| `version_manage/get_info` | alive (latest = 2.7.37_160794) |

Corroboration:
- the QR button gets its parameters from `APIs.getWechatLoginParamNew`,
  whose endpoint is `get_wx_ticket` (traced through the Dart AOT code) -
  dead route -> **no QR code ever appears** (exactly the reported symptom);
- the H5 client (play.3ayx.net, bundle `index-BZdAXbzs.js`) still calls
  `/3agame/resource_manage/login_by_wx` with `{platform:"wx_h5"}` and its
  base URL is the same `api-3acg.3ayx.net` -> the H5 WeChat login is
  equally dead;
- the official 2.7.37 APK (byte-identical copy obtained from
  `cg-dl.3ayx.net/.../2.7.37_160794_arm64-v8a.apk`) still contains the
  same login URLs - 3ayx removed the routes server-side without a new
  client release;
- the Brazilian "unlimited time" mod community logged in fine through
  ~Nov 28-30 2026 (YouTube comments) and the same comments from Dec 1
  report login trouble + "latest update deactivates unlimited time
  glitch" - consistent with the removal happening in that window;
- WeChat's own app id `wx6c9838146fd2cc29` is still registered (the -6
  "Incorrect signature" dialog proves WeChat still checks it) - only
  3ayx's server side is gone.

## Why the WeChat SSO button can never work on ANY re-signed build

WeChat (com.tencent.mm) reads the calling app's certificate via
PackageManager (`getPackageInfo(pkg, GET_SIGNATURES)`), MD5s it and
compares with the signature registered on open.weixin.qq.com for the app
id. A re-signed build presents a different MD5 -> errCode -6.

The original certificate is `CN=Lucers Tu, OU=3ayx, O=3ayx` (RSA-2048,
serial 01, MD5 `32a5bf5af1294ad89bf1d8d25306c64e`). The Brazilian mod
chain ("Cloud3A" v2.7.15 / "3A CLOUD UPDATE" 2.7.37, YouTube "ONETAP
CLOUD GAMING", blog cloudgaming999.blogspot.com) distributes APKs that
are genuinely modified AND validly v2-signed with this original
certificate (apksigner: "Verifies / v2: true" with the 3ayx cert) - i.e.
**that modder holds the 3ayx private signing key**. The key itself is not
published anywhere (searched: GitHub, grep.app, Chinese forums, white-
label template sources). And even a build signed with that key could no
longer log in today, because `login_by_wx` is a dead route.

## The phone login patch (v3 build)

The app's phone flows hard-code China. v3 patches two strings in the Dart
snapshot of `libapp.so` (same-length, in-place, no structural changes):

| Dart constant | before | after |
|---|---|---|
| area code used by `login_by_phone_V2`, `send_sms_code_v2`, `bind_mobile_by_sms_V2` | `"86"` | `"91"` |
| `StringUtils.phoneRegExp` (shared validator) | `^1[3456789]\d{9}$` | `^[0-9]{5,13}(?:)$` |

How to log in (v3 build):
1. Login screen (default = phone form) -> enter your 10-digit Indian
   mobile number.
2. Tap the get-code button; complete the Tencent slider captcha.
3. Enter the SMS code (6 digits) -> logged in.
4. Optional: bind the phone to the account (账号绑定) - future logins are
   equally simple.

Caveats:
- The area code is now hard-coded to +91 for this user (the app has no
  country picker; the original hard-coded 86).
- SMS delivery to India depends on 3ayx's SMS provider; the backend
  accepts the +91 request (verified up to the captcha step).
- If you need a different country code, edit
  `AREA_CODE_NEW` in `scripts/patch_apk.py` and rebuild.

## WeChat Pay note

The direct WeChat-pay button hits the same signature wall; the recharge
center's scan-to-pay (QR) option is display-a-QR based and never checked
the APK signature - but its parameter endpoint may share the same fate as
the login ones if 3ayx keeps removing WeChat routes. Phone-number
recharge flows are unaffected.

## Monitoring

If you want to know when (whether) WeChat login returns, probe:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST \
  -H 'Content-Type: application/json' -d '{}' \
  https://api-3acg.3ayx.net/3agame/resource_manage/login_by_wx
```

`404` = still dead. Anything else (400/401/200) = restored; the QR button
on the v3 build should then start working again on its own.
