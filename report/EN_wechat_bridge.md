# WeChat RTOS Service and the `service.wechat` Bridge

File: `/mirport/extracted3/firmware.bin.extracted/6E94C/vela_ap.bin` (base `0x0C000000`).
Address = `0x0C000000 + file_offset`.

## 1. What was found

| Component | Evidence | Offset |
|---|---|---|
| WeChat RTOS service | `com.tencent.wechatrtos` | `0xA5F6C`, `0x122FEC` |
| RPK data directory | `/data/quickapp/files/com.tencent.wechatrtos/` | `0x122FEC` |
| JS feature | `service.wechat` in the supported-feature table | `0x16FDA2` |
| JS module | `jse_wechat.cpp`, native functions `wechat_init`, `wechat_js_invoke_function`, callback registration/removal | `0x166418`–`0x166990` |
| RPC framework | `adam-rpc`: `adam_client_session.cpp`, `adam_client_zidl.cpp`, `adam_ecdh_client.cpp`, `adam_crypto_utils.cpp`, `adam_packer_utils.cpp`, `lz4_util.cpp`, `netcore_bridge_config.cpp`, `netcore_bridge_looper.cpp` | `0x1B8660`–`0x1B9F10` |
| RPC error | `adam rpc err:%d, cmd_type:%d` | `0x1B9A70` |

The build paths point to a separate `wechat_rtos_service` in the tree
`/home/ubuntu/bigdisk/landunji/workspace/p-eb86b9a10f134add968b750744c9cfee/`
(`0x1B8CCB`–`0x1B94EC`).

## 2. JS bridge (confirmed by strings)

`jse_wechat.cpp` exports to JS:

- `wechat_init` (`0x1668D4`) / `wechat_uninit` (`0x16683C`);
- `wechat_js_invoke_function` (`0x166418`) — calling a service function:
  arguments `task_id` (`0x1664EC`), `func_name` (`0x1664F4`), `request_body` (`0x166500`);
- `wechat_js_regist_callback` (`0x166700`) / `wechat_js_unregist_callback` (`0x166644`);
- callbacks `OnJsEvent` (`0x166798`) and `OnJsTask` (`0x1667EC`), asynchronous handlers
  `async_js_event_callback` (`0x166510`) and `async_js_task_callback` (`0x1665A8`)
  with fields `event`, `event_body`, `error_code`, `resp_body`.

JS-side names: `js_invoke_function`, `js_regist_task_callback`,
`js_regist_event_callback`, `js_unregist_task_callback`, `js_unregist_event_callback`
(`0x166948`–`0x1669AC`).

**Hypothesis:** this is a generic dispatcher "RPK → WeChat RTOS service": an RPK calls
`func_name` with a request body, and the service responds with a task or event. The set of
available `func_name` values is defined by the service, not by the JS engine; the concrete
function list was not decompiled.

## 3. Relation to payments

- `com.xiaomi.miwear.wxpay` (`0xA6768`) is a native miwear app for WeChat Pay:
  binding, payment, QR/barcode, BLE exchange with the phone
  (`wxpay_send2bt` `0xA6608`, `wxpay_request` `0xA662C`, `wxpay_data_cb` `0xA663C`),
  SDK port `wxpay/wxpay_sdk/port/wxpay_kv.c` (`0xA6AA0`), data
  `/data/user/wxpay/wxpay_v1.data` (`0xA6BC4`).
- AT interface: `AT_WXPAY_INIT/START_BIND/END_BIND/UNBIND/BIND_STATUS/GET_BINDCODE/GET_PAYCODE/ADV_START/ADV_STOP/SET_TIMESTAMP_BASE`
  (`0xA67E8`–`0xA6A44`).
- These components contain **no NFC/SE strings**: in the global `nfc` search of
  `vela_ap.bin`, neither `wxpay`, `wechat` nor `tencent` appear next to NFC.
  As far as the strings show, WeChat payment goes through QR/barcode and BLE, not NFC.

## 4. Why this matters for the main question

`service.wechat` demonstrates an architectural precedent: **an RPK can access a system
service if a JS module is registered for it and the feature is declared in the manifest**.
No such module exists for NFC in this firmware (`system.nfc`/`service.nfc` are absent from
the entire `firmware.bin`), so an analogous route to NFC is not confirmed.

## 5. Status

- **Confirmed:** the presence of the WeChat RTOS service, the `service.wechat` JS bridge,
  the adam-rpc framework, and the data directory; the absence of NFC strings in these components.
- **Hypothesis:** the semantics of `wechat_js_invoke_function` as a call dispatcher.
- **Unknown:** whether the RPK package/signature is verified when the service is invoked;
  the full list of callable functions; whether `func_name` can reach native NFC/SE functions.
