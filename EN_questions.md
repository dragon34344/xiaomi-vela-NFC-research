# Open Questions and Next Steps

## Priority questions of the project

1. **How does an RPK communicate with system services?**
   - Confirmed: RPKs import `@app-module/system.*`; the modules are implemented in AIOTJS;
     `system.interconnect` uses miwear messages to the phone.
   - Unknown: whether there is another channel to local services (e.g. through `exchange`,
     the `quickapp_proxy_server`, sockets).
2. **How are built-in and external JS modules registered?**
   - Confirmed: `ajs_ext_modules_init`/`ajs_ext_modules_export` (`0x18949C`, `0x1894E8`),
     the `/packages` path, `.js`/`.mjs` extensions, `runtime_bootstrap_internal`,
     `bootstrap_globals` with `eval_binary(code_feature)`.
   - Unknown: who calls `ajs_ext_modules_init` with which names; the module table format.
3. **Can a third-party RPK get access to NFC?**
   - Confirmed: there is no NFC JS module in the firmware; the feature list has no NFC;
     NFC access belongs only to the native system app and stack.
   - Unknown: escape routes (see below).
4. **Is there IPC/RPC between Quick Apps and system services?**
   - Confirmed: `exchange` (KV, scope application/vendor/global), miwear interconnect,
     the app manager proxy server.
   - Unknown: whether the proxy server or miwear routing is available to an RPK itself.
5. **What manifest and permission restrictions apply to RPKs?**
   - Confirmed: the `features` field; `$app_require$` checks; fingerprint/signature at install;
     no separate `permissions` in a real manifest.
6. **What capabilities are documented in the official Vela SDK?**
   - A comparison with public documentation is still required (not done in this session).

## Concrete next steps

- [ ] Find the code in `vela_ap.bin` that calls `ajs_ext_modules_init`: look for a module table
      (structures `{name, init, export}`) in `.data`/`.rodata`; account for possible PIC addressing
      (base register + offset) in the AIOTJS library.
- [ ] Trace path handling in `system.file` (`internal://`, `package://`, absolute paths)
      and check whether `/dev/*` is rejected.
- [ ] Determine access rights to `/dev/nfc_sn100`: find the driver registration (`register_driver`)
      or check on a device.
- [ ] Check whether an RPK can load native code through `aiot.loadLibrary`/`wasm`.
- [ ] Analyze miwear message routing: can an RPK send a message to a local app
      (rather than the phone), and are package/sign checks performed.
- [ ] Compare the feature list with the public Vela Quick App SDK documentation.
- [x] Check that `nfccard.res` contains only resources (images/fonts) and not JS code,
      and that the system NFC app has no RPK interface.
      Result: `167C2FC/nfccard.res` contains no `system.*`, `@app-module`, `$app_require$`,
      `manifest`, `require`, `.js` strings — only resource data (checked with `strings` + grep).
      The NFC app `com.xiaomi.miwear.nfccard` is registered as a native miwear app
      (`app_nfccard_register`, `0x110D97`); no RPK interface was found.
