# Xiaomi Smart Band 8 Pro Firmware Architecture (Vela AP)

## 1. What was analyzed

- Source OTA container: `/mirport/firmware.bin` (44,831,205 bytes).
- Extraction: `/mirport/extracted3/firmware.bin.extracted/` (binwalk).
- Main AP image: `6E94C/vela_ap.bin` (7,158,516 bytes).
- Additionally: `456001/vela_factory.bin` (2,282,032 bytes), `5EEEE1/vela_sensor.bin`,
  `7EF8C5/vela_bl.bin`, `.res` resources, fonts, the RPK package
  `243EB8F/cn.ticktick.task.release.1.20.rpk`.

## 2. vela_ap.bin format

| Property | Value | Method |
|---|---|---|
| Format | Raw image, not ELF (`readelf -h` — wrong magic) | `readelf`, `file` |
| Architecture | ARM, Thumb-2 (Cortex-M-like startup code) | `arm-none-eabi-objdump` disassembly |
| Load address | `0x0C000000` | see below |
| Size | 7,158,516 bytes (0x6D3BB4) | `stat` |

**Confirmation of base 0x0C000000 (confirmed):** the startup code at file offset
`0x10` (`0x0C000010`) executes `ldr r0, [pc, #76]` + `bx r0`; the literal at offset `0x60`
is `0x0C100015` (a jump to `0x0C100014`, Thumb bit set). In addition, the image contains
32-bit words of the form `0xC0xxxxxx` that exactly equal
`0x0C000000 + file_offset` of strings, e.g. `0xC04EBA0` → offset `0x4EBA0`
(`"wdog/wd_cancel.c"`), `0xC10F850` → offset `0x10F850` (`"nfc_getimg"`).
Method: aligned 32-bit word scan cross-checked against the string-offset table.

## 3. General image layout (entropy and content observations)

- `0x000000`–~`0x56000`: early bootloader code and vectors; version string
  `1.0.18` / `CONBINE_LTALM031_T1018_03311845_release_1051` at offset `0x810`.
- ~`0x56000`–`0x1CB000`: mostly `.rodata` (strings, tables), including the NFC stack,
  miwear apps, AIOTJS/ferry.
- `0x1523D8`: RomFS volume `NSHInitVol` (1856 bytes) with init scripts:
  - `init.d`: `nfc_stack_bridge &`, `miwear &`, `adbd &`;
  - `rc.sysinit`: mounting `/system`, `/data`, `kvdb`, `charger_manage`, `healthd`, etc.;
  - `font_config.json`.
- `0x1CF88C`–…: a long region of code and data (4+ MB).
- `0x1CB230`–`0x1CF88C`: the only long zero run (18,012 bytes) — a likely section boundary.

## 4. Key subsystems found in vela_ap.bin

| Subsystem | Evidence | Offsets |
|---|---|---|
| NFC stack (NXP PN54X/SN100 + SE) | `PN54X - Tml Writer Task end`, `phTmlNfc`, `SeApi_*`, `/dev/nfc_sn100` | `0x94xxx`–`0x9Cxxx` |
| NFC bridge | `nfc_stack_bridge_task`, `nfc_bridge_app_msgq_init`, `nfc_stack_bridge &` in init.d | `0x9BDB0`, `0x15251D` |
| System NFC app | `com.xiaomi.miwear.nfccard`, `app_nfccard_register`, card DBs and UI | `0x10D750`–`0x114xxx` |
| miwear framework | `miwear &`, `miwear_nfc_bridge_task`, `com.xiaomi.miwear.*` | `0x110D4C`, `0x11134C` |
| AIOTJS / ferry Quick App runtime | `AIOTJS`, `ferry::PackageManager`, `ajs_ext_modules_*` | `0x150000`–`0x1D0000` |
| RPK manager (proxyquickapp) | `proxyquickapp/install.c`, `wearpb_handler.c`, `rpk_info.json` | `0xBAE40`–`0xBDxxx` |
| WeChat RTOS RPC | `adam-rpc`, `wechat_rtos_service` | `0x1B8xxx`–`0x1C0xxx` |

## 5. Confirmed / hypothesis / unknown

- **Confirmed:** the image is loaded at `0x0C000000`; it contains a RomFS with init
  scripts that start `nfc_stack_bridge`, `miwear`, `adbd`; the NFC stack and AIOTJS/ferry
  live in the same AP image.
- **Hypothesis:** the image is assembled from several independent components/libraries
  (different addressing styles: part of the code uses absolute literals, part uses
  position-independent addressing). The reason is the absence of absolute references
  to AIOTJS strings while strings of other components are referenced.
- **Unknown:** the exact section/segment map and load addresses of individual libraries
  inside the image; the `.res` resource format; the full contents of the `/system` partition.
