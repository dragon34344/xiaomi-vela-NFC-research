# Final Conclusion

## Question

Can third-party Vela Quick App (RPK) applications on the Xiaomi Smart Band 8 Pro access
NFC, Card Emulation and Secure Element through official or otherwise available system interfaces?

## Answer

**According to the static analysis of this firmware — no: no interface to NFC/SE was found
that is available to third-party RPKs.** The NFC subsystem belongs entirely to native system code.

## Confirmed grounds (high confidence)

1. **NFC/SE are implemented natively.** `vela_ap.bin` contains the NXP PN54X/SN100 NFC stack,
   `/dev/nfc_sn100`, `SeApi_*`, `nfc_start_card_emulation`/`nfc_stop_card_emulation`,
   `SeApi_start_cardEmulation`/`SeApi_stop_cardEmulation`, the `nfc_stack_bridge_task` bridge,
   and the system app `com.xiaomi.miwear.nfccard` (`report/nfc_stack.md`).
2. **No NFC JS bindings.** `jse_nfc`, `uv_nfc`, `nfc_module` are absent from the image.
3. **No NFC in the AIOTJS feature list.** The exact supported-feature table
   (`0x16FCB6`–`0x16FDE2`) contains storage/alarm/device/file/cipher/brightness/
   fetch/request/interconnect/audio/network/battery/sensor/vibrator/prompt/
   service.health/service.wechat/configuration/record/media — **without NFC/SE/payment**.
4. **The RPK access model is feature declaration.** An RPK manifest contains `features`,
   and `$app_require$` blocks importing a module that is not declared in the manifest
   and not supported by the platform (`report/rpk_access.md`).
5. **Whole-firmware search.** `system.nfc`, `@app-module/system.nfc`, `service.nfc`,
   `system.wallet/payment/card/se/ese` — 0 matches in `firmware.bin` (44.8 MB).
6. **The NFC app is not an RPK.** `com.xiaomi.miwear.nfccard` is registered as a native
   miwear app (`app_nfccard_register`), and `nfccard.res` contains no JS code (resources only).

## What is NOT confirmed (medium/low confidence)

- **Hidden or partner API.** Its absence in this image does not prove it does not exist in
  other builds/channels. There are no traces in this firmware.
- **Permissions on `/dev/nfc_sn100`.** It is not established whether another task can open
  the device: the string could not be linked to the driver registration code.
- **JS escape routes:** writing to the device through `system.file` (the API has no
  `open`/`ioctl`), `aiot.loadLibrary`, `wasm`, miwear message routing (e.g. via `miwear-server`).
- **SE authorization:** it was not decompiled whether the signature/capabilities of the
  remote side are checked for `CMD_OPEN_SE`/`CMD_DATA_SE`/`CMD_CLOSE_SE`.

## Comparison with WeChat/Alipay

- `com.xiaomi.miwear.wxpay` and `com.xiaomi.miwear.alipay` are native miwear apps with
  a BLE channel to the phone and QR/barcode; no NFC/SE strings were found in them.
- `service.wechat` (`report/wechat_bridge.md`) shows that an RPK *can* access a system service
  through a JS module, but no such module exists for NFC.
- Thus, on this firmware only the built-in system card app and stack can "use NFC as a payment
  method"; WeChat/Alipay take a different path, and third-party RPKs cannot use it at all.

## What could change the conclusion

- An AIOTJS module registration table with an NFC entry (requires decompiling the
  position-independent part of the library).
- An `.mjs`/`.js` file in `/packages` with an NFC module in the system partition.
- Permissive rights on `/dev/nfc_sn100` and working raw access without ioctl.
- An NFC Quick App module documented in the Vela SDK (comparison not completed).

## Caveats

- Static analysis only, on a single firmware image; not verified on a device.
- The firmware was not modified, payment secrets were not extracted,
  and the Secure Element was not bypassed.
