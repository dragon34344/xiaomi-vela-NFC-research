# RPK Application Access to the System

## 1. RPK format and installation (confirmed)

- An RPK is a ZIP archive with `manifest.json`, JS/`.jsc`, resources and `META-INF/CERT`.
  Example in the firmware: `243EB8F/cn.ticktick.task.release.1.20.rpk`
  (`manifest.json`, `manifest-watch.json`, `app.js`, `app.jsc`, `pages/**`, `META-INF/CERT`, `META-INF/build.txt`).
- `META-INF/CERT` is a nested ZIP with `hash.json`: `{"algorithm":"SHA-256","digests":{ "<file>":"<sha256>" ...}}`.
- Installation (strings in `vela_ap.bin`, region `0xBAE40`–`0xBDxxx`, `proxyquickapp/install.c`,
  `proxyquickapp/wearpb_handler.c`):
  - receiving an RPK over BT from the phone: `got rpk file at: [%s]` (`0xBAEB4`);
  - fingerprint check: `unexpected fingerprint length` (`0xBAEFC`),
    `fingerprint mismatch for app` (`0xBC4D8`), `fingerprint local` (`0xBC504`);
  - installation into `/data/quickapp/app/%s/%s` (`0xBC544`);
  - config `/data/app/quickapp/config.json` (`0xBB3A0`), preinstalled apps —
    `/system/quickapp/rpk_info.json` (`0xBC1D4`);
  - management server: `quickapp_proxy_server_start` (`0xBBBD0`), registration `quickapp_register_app`
    (`0xBC42C`).

## 2. Manifest and "permissions" (confirmed on a real RPK)

The sample `manifest.json` (ticktick) contains:

```json
{"package":"cn.ticktick.task","versionName":"1.20","versionCode":22,
 "minPlatformVersion":1000,"deviceTypeList":["watch"],
 "features":[{"name":"system.fetch"},{"name":"system.router"},{"name":"system.file"},
  {"name":"system.storage"},{"name":"system.network"},{"name":"system.app"},
  {"name":"system.device"},{"name":"system.audio"},{"name":"system.request"},
  {"name":"system.interconnect"}], ...}
```

- There is no separate `permissions` field in the manifest. The access model is **feature
  declaration** (`features`), which is checked by the framework (`$app_require$`, see section 6 below).
- Another RPK instance (WeChat RTOS) is handled by the manager under
  `/data/quickapp/files/com.tencent.wechatrtos/` (`0x122FEC`), which confirms RPKs are installed
  under their own packages and are signed.
- `persist.app_capability` (`0xBA3B8`, `0xBA400`) is a stored "app capability" (bitmask)
  used by the share miwear app. Its exact semantics are unknown.

## 3. What is available to an RPK in JS (confirmed)

Modules: `system.storage`, `alarm`, `device`, `file`, `cipher`, `brightness`, `fetch`,
`request`, `interconnect`, `audio`, `network`, `battery`, `sensor`, `vibrator`, `prompt`,
`configuration`, `record`, `media`, `router`, `app`, `db`, `settings`; services
`service.health`, `service.wechat`.

- `system.file` (`0x172000`–`0x172260`): `move`, `copy`, `list`, `writeText`, `writeArrayBuffer`,
  `readText`, `readArrayBuffer`, `access`, `mkdir`, `rmdir`. **No `open`/`read`/`write`/`ioctl`**
  for file descriptors.
- Paths: `internal://` (`0x167A60`) → `/data/quickapp/%s/%s` (`0x167A78`),
  `package://` (`0x167AE0`) → `/data/quickapp//app/%s` (`0x167AEC`),
  root `/data/quickapp` (`0x167AA4`).
- `system.cipher` (`0x172250`–`0x1723F0`): `rsa`, `sign`, `verify`, `digest`, `md5`, `aes`,
  `encrypt`, `decrypt` — software cryptography, not Secure Element.
- `system.interconnect` (`jse_miwear.cpp`, `0x165B80`–`0x166160`): message exchange with the phone
  through miwear (`__miwear_create/connect/send/listen/close`).
- `exchange` (`0x166A38`): `persist.*` key-value store with `application`/`vendor`/`global` scopes;
  `application` scope requires `package` and `sign` (`0x166BCC`).

## 4. Answer to the main question

**Confirmed (negative result):**

- In `firmware.bin` there is not a single string `system.nfc`, `@app-module/system.nfc`, `service.nfc`
  (grep over all 44.8 MB, 0 matches); no `system.wallet/payment/card/se/ese`.
- The list of supported features of the embedded JS framework contains no NFC/SE/payment modules
  (`0x16FCB7`–`0x16FDE2`).
- No NFC JS wrappers (`jse_nfc`, `uv_nfc`, `nfc_module`) exist in the image.
- NFC/SE access is implemented only in the native stack and the system app
  `com.xiaomi.miwear.nfccard`, which communicates with the phone over BT through miwear.

**Hypothesis:** a third-party RPK cannot directly call NFC/SE APIs because no such API exists
in the JS layer; the only route to NFC for an RPK would be through system services, which are
not in the feature list.

**Unknown / needs further checking:**

1. Whether `system.file` can reach `/dev/nfc_sn100` (the API has no `open`, but `writeText`
   might open a path internally; path validation and device permissions must be checked).
2. Whether an RPK can use `aiot.loadLibrary` (`0x16FC6D`) to load native code.
3. Whether an RPK can impersonate a system service through `system.interconnect`/`exchange`
   (miwear message routing, package/sign checks).
4. Whether hidden/partner modules exist that are absent from the strings (for example, loaded
   from `/packages` in the system partition).
5. Whether RPK and phone-app signatures are verified for SE commands.

## 5. Unknowns

- The exact list of names passed to `ajs_ext_modules_init` and who calls it.
- Whether `aiot.loadLibrary` (`0x16FC6D`) loads native libraries or only JS modules.
- What `versions.wasm` (`0x16B701`) means: WebAssembly support or just a field name.

## 6. AIOTJS JS module registration (summary)

- Runtime: AIOTJS, version `1.0.0-alpha` (`0x189030`); `bootstrap_globals` (`0x167B8C`)
  executes `eval_binary(ctx, code_feature, code_feature_size)` (`0x167B40`) —
  the JS feature framework is embedded as a binary bundle.
- Module loader: `module_normalizer` (`0x188368`), `module_set_import_meta` (`0x188178`),
  `src/ajs_modules.cpp`; name schemes `^@app-module\/(.+)$` (`0x1827B4`) and
  `^(system\.|service\.)(internal\.)?(.+)$` (`0x1821DA`).
- Built-in modules: `@aiot/abort_controller`, `@aiot/bootstrap`, `@aiot/bootstrap2`,
  `@aiot/console`, `@aiot/core`, `@aiot/crypto`, `@aiot/event_target`, `@aiot/feature`,
  `@aiot/framework`, `@aiot/performance` (`0x1883F8`–`0x188474`, `0x16B646`).
- External modules: `ajs_ext_modules_init` (`0x18949C`) and `ajs_ext_modules_export`
  (`0x1894E8`), log `[AIOTJS] [%s:%d] ajs_ext_modules_init() name=%s` (`0x1894B4`);
  nearby paths `/packages` (`0x189484`), `.js` (`0x189490`), `.mjs` (`0x189494`),
  `runtime_bootstrap_internal` (`0x189534`).
- **Hypothesis:** `ajs_ext_modules_*` registers external JS modules from `/packages`,
  while built-ins are initialized through `runtime_bootstrap_internal`. The exact logic
  was not decompiled: AIOTJS strings have no absolute references from code
  (probably position-independent addressing).
