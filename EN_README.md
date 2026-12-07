# Xiaomi Vela NFC Research

Static analysis of the Xiaomi Smart Band 8 Pro firmware (Xiaomi Vela / openvela):
can a third-party Vela Quick App (RPK) access NFC, Card Emulation and Secure Element?

## Main result

**In the studied firmware, a third-party RPK does not get access to NFC/SE.**
The NFC subsystem is implemented in the native stack and the system app
`com.xiaomi.miwear.nfccard`; there is no NFC JS module (`system.nfc`,
`@app-module/system.nfc`, `service.nfc`) anywhere in the firmware. For the detailed
analysis and caveats see `report/EN_conclusion.md`.

## Artifacts

| Artifact | Value |
|---|---|
| OTA container | `/mirport/firmware.bin` (44,831,205 bytes), SHA-256 in `firmware/hashes.txt` |
| Extraction | `binwalk` → `/mirport/extracted3/firmware.bin.extracted/` |
| Main AP image | `vela_ap.bin` (7,158,516 bytes), load base **0x0C000000** |
| Additional images | `vela_factory.bin`, `vela_sensor.bin`, `vela_bl.bin` |
| Third-party RPK sample | `cn.ticktick.task.release.1.20.rpk` |

Hashes of all artifacts: `firmware/hashes.txt`.

## Structure

```
xiaomi-vela-nfc-research/
├── README.md             this file (Russian original)
├── EN_README.md          English translation
├── firmware/
│   └── hashes.txt        SHA-256 of source and extracted images
├── report/
│   ├── architecture.md   vela_ap.bin layout, load base, subsystems
│   ├── nfc_stack.md      NFC stack, SE API, bridge, system app
│   ├── rpk_access.md     RPK, manifest, features, sandbox, JS modules
│   ├── wechat_bridge.md  WeChat RTOS service and service.wechat bridge
│   └── conclusion.md     final conclusion and confidence levels
├── evidence/
│   ├── offsets.csv       findings: file/offset/method/status
│   └── strings.txt       vela_ap.bin strings with offset and address
└── questions.md          open questions and next steps
```

## Method

- Unpacking the OTA container with `binwalk`; identifying images by name and content.
- `vela_ap.bin` load base = `0x0C000000`: the startup code at offset `0x10`
  references `0x0C100014`, and 32-bit words in the image equal
  `0x0C000000 + file_offset` of strings (verified by word scanning).
- Extracting strings with offsets (`strings -t x`), Thumb-2 disassembly
  (`arm-none-eabi-objdump`), finding real literal loads (`ldr rX, [pc, #imm]`)
  with `scripts/thumbxref.py`, finding 32-bit pointers with `scripts/xref.py`.
- The list of supported JS features was extracted from the length-prefixed string
  table of the embedded AIOTJS JS bundle (`0x16FCB6`–`0x16FDE2`).
- Parsing a real RPK as a ZIP: `manifest.json`, `META-INF/CERT` (SHA-256 digests).
- Cross-checking absence: `grep --binary-files=text` over the whole `firmware.bin`
  for `system.nfc`, `@app-module/system.nfc`, `service.nfc`, `system.wallet/payment/card/se/ese`.

## Limitations

- Static analysis only; nothing was verified on a device.
- Not all areas were decompiled; part of the AIOTJS library is position-independent,
  and its module table was not recovered.
- The result applies to this specific firmware; hidden/partner APIs have
  neither been proven nor conclusively disproven.
- The `.res` resource format was not parsed.

## Safety

This is architectural research: no payment secrets, card keys or credentials were
extracted; no Secure Element bypass, card cloning or payment-authorization bypass
was performed; the firmware was not modified. Public application AIDs are not
quoted in the reports because they are irrelevant to the conclusion.
