# NFC Stack of the Xiaomi Smart Band 8 Pro

File: `/mirport/extracted3/firmware.bin.extracted/6E94C/vela_ap.bin` (base `0x0C000000`).
All offsets below are file offsets in `vela_ap.bin`; address = `0x0C000000 + offset`.

## 1. Hardware/driver layer (confirmed)

| Finding | Offset | Method |
|---|---|---|
| `/dev/nfc_sn100` — NFC character device | `0x97344` | `strings` |
| NXP PN54X/SN100 driver, TML (Transport Mapping Layer) | `0x97354` (`PN54X - Tml Writer Task end.`), `0x9740C`, `0x97438`, `0x97464` | `strings` |
| `phOsalNfc_*`, `phTmlNfc_*` — OSAL/TML | `0x94CE4`–`0x952C4` | `strings` |
| `libpn548ad_fw.so` — NFC controller firmware library reference | `0x9576C` | `strings` |
| RF configuration: `/data/app/nfc/nxp_nfc_rf.conf`, `/data/app/nfc/rfConfig_flag.txt`, `/data/app/nfc/` | `0x6F7A8`, `0x95380`, `0x953A0` | `strings` |
| AT service commands: `AT^NFCINIT`, `AT^NFCDEINIT`, `AT^GETNFCCPLC`, `AT^NFCRCARD`, `AT^NFCUPDATE`, `AT^NFCDELETE_RF_FILE`, `AT^NFCSETUPLTMODE` | `0x6E8F4`–`0x6E954` | `strings` |

## 2. Secure Element (confirmed by strings)

- `SeApi_SeConfigure` (`0x96D0C`), `SeApi_WiredGetAtr` (`0x96D20`), `SeApi_WiredEnable`/`SeApi_WiredTransceive`
  (see `0x9B288`, `0x9B2FC`).
- Upper layer (`*_upper_layer`): `SeApi_Stack_Init_upper_layer`, `SeApi_SeConfigure`,
  `SeApi_WiredEnable_upper_layer`, `SeApi_WiredTransceive_upper_layer`,
  `SeApi_Open_Tai_upper_layer`, `SeApi_Close_Tai_upper_layer`, `SeApi_Set_DefaulCard_upper_layer`,
  `SeApi_DeactiveCard_upper_layer`, `SeApi_ReadCard_upper_layer`, `SeApi_probe_sector_upper_layer`,
  `SeApi_crack_sector_upper_layer` (`0x97C00`–`0x97D88`).
- Lower layer (`*_lower_layer`): `SeApi_start_cardEmulation` (`0x9B204`),
  `SeApi_stop_cardEmulation` (`0x9B31C`), `SeApi_Nfc_cmd_lower_layer`, `SeApi_WiredEnable_lower_layer`,
  `SeApi_WiredTransceive_lower_layer`, etc. (`0x9B058`–`0x9B3D8`).
- `nfc_start_card_emulation` / `nfc_stop_card_emulation` (`0x98924`, `0x9893C`, `0x98990`, `0x989A8`).

**Conclusion:** SE access and card emulation are concentrated in the native NFC stack and
its upper-layer wrappers. No JS wrappers (`jse_nfc`, `uv_nfc`, `nfc_module`) were found
in the image (string search).

## 3. Bridge and system app (confirmed by strings)

- `nfc_stack_bridge_task` (`0x9BDB0`), `nfc_bridge_app_msgq_init` (`0x9BDF0`),
  `nfc_bridge_stack_sem_init` (`0x9BE58`), `nfc_bridge_stack_msgq_init` (`0x9BE74`).
- Started at AP boot: the string `nfc_stack_bridge &` in RomFS init.d (`0x15251D`, RomFS volume at `0x1523D8`).
- System app: `com.xiaomi.miwear.nfccard` (`0x110D4C`), registration `app_nfccard_register` (`0x110D97`),
  initialization `miwear_nfc_app_initialization` (`0x1113C0`), thread `miwear_nfc_bridge_task` (`0x11134C`).
- Inter-thread communication: `nfc_app_msg_send(&g_app_ctrl->MsgQ_App_Down, ...)` (`0x97704` and later),
  `nfc_app_msg_send(&miwear_nfc_app_ctrl->MsgQ_App_Up, COMMAND_STATUS, resp_msg)` (`0x11240C`).
- Card stores: `/data/app/nfc/nfccard.json` (`0x10FFFC`), `/data/app/nfc/nfccard_common.db` (`0x110174`),
  `/data/app/nfc/nfccard_switch.db` (`0x1101F4`).
- Commands from the phone/app: the `Nfc_NfcID_*` enum (`0x110DD0`–`0x110FC4`):
  `COMMAND`, `ISSUE_CARD`, `ADD_CARD`, `DEL_CARD`, `SYNC_CARD_LIST`, `SET_DEFAULT_CARD`,
  `GET_DEFAULT_CARD`, `SET_BALANCE`, `GET_BALANCE`, `SET_CONFIG`, `CAPABILITY_SET`, `COMMAND_BATCH`,
  `GET/SET/ADD/REMOVE_CARD_SWITCHER_TIME`, `OPEN_TAI`, `CLOSE_TAI`, `PROBE_SECTOR`, `CRACK_SECTORS`.
- Phone ↔ watch channel: `NFC Miwear SDK --> BT` / `BT --> NFC Miwear SDK` (`0x111BD4`, `0x111BF8`),
  SE operations on command: `CMD_OPEN_SE` (`0x112458`), `CMD_CLOSE_SE` (`0x112490`),
  `CMD_DATA_SE` (`0x1124A8`). That is, SE operations are initiated by the remote side through the BT bridge.
- Strings of payment/transit application AIDs are present in the image (public application
  identifiers, not secrets). They are not quoted in the report: they are not needed for the
  conclusion and must not be used as instructions.

## 4. Access model

- **Confirmed:** NFC/SE are accessible only to native system code (the NFC stack, the bridge,
  the miwear app `com.xiaomi.miwear.nfccard`), which communicates through message queues
  and the BT channel with the phone.
- **Unknown:** the actual access rights to `/dev/nfc_sn100` (the file mode is set by the driver;
  the string could not be linked to the device registration code in the image — no absolute
  references to `0x97344` were found). Therefore it cannot be claimed that another task is
  forbidden to open the device; this must be checked on a device or in the driver registration code.
- **Unknown:** whether the signature/identity of the phone app is verified for SE commands
  (the strings mention `CAPABILITY_SET`, `persist.app_capability`, `fingerprint`, but the exact
  authorization logic was not established without decompilation).
