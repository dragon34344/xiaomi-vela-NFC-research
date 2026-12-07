# NFC-стек Xiaomi Smart Band 8 Pro

Файл: `/mirport/extracted3/firmware.bin.extracted/6E94C/vela_ap.bin` (база `0x0C000000`).
Все смещения ниже — файловые смещения в `vela_ap.bin`; адрес = `0x0C000000 + offset`.

## 1. Аппаратный/драйверный слой (подтверждено)

| Находка | Offset | Метод |
|---|---|---|
| `/dev/nfc_sn100` — символьное устройство NFC | `0x97344` | `strings` |
| Драйвер NXP PN54X/SN100, TML (Transport Mapping Layer) | `0x97354` (`PN54X - Tml Writer Task end.`), `0x9740C`, `0x97438`, `0x97464` | `strings` |
| `phOsalNfc_*`, `phTmlNfc_*` — OSAL/TML | `0x94CE4`–`0x952C4` | `strings` |
| `libpn548ad_fw.so` — ссылка на библиотеку прошивки NFC-контроллера | `0x9576C` | `strings` |
| Конфигурация RF: `/data/app/nfc/nxp_nfc_rf.conf`, `/data/app/nfc/rfConfig_flag.txt`, `/data/app/nfc/` | `0x6F7A8`, `0x95380`, `0x953A0` | `strings` |
| AT-команды сервисного доступа: `AT^NFCINIT`, `AT^NFCDEINIT`, `AT^GETNFCCPLC`, `AT^NFCRCARD`, `AT^NFCUPDATE`, `AT^NFCDELETE_RF_FILE`, `AT^NFCSETUPLTMODE` | `0x6E8F4`–`0x6E954` | `strings` |

## 2. Secure Element (подтверждено по строкам)

- `SeApi_SeConfigure` (`0x96D0C`), `SeApi_WiredGetAtr` (`0x96D20`), `SeApi_WiredEnable`/`SeApi_WiredTransceive`
  (см. `0x9B288`, `0x9B2FC`).
- Верхний уровень (`*_upper_layer`): `SeApi_Stack_Init_upper_layer`, `SeApi_SeConfigure`,
  `SeApi_WiredEnable_upper_layer`, `SeApi_WiredTransceive_upper_layer`,
  `SeApi_Open_Tai_upper_layer`, `SeApi_Close_Tai_upper_layer`, `SeApi_Set_DefaulCard_upper_layer`,
  `SeApi_DeactiveCard_upper_layer`, `SeApi_ReadCard_upper_layer`, `SeApi_probe_sector_upper_layer`,
  `SeApi_crack_sector_upper_layer` (`0x97C00`–`0x97D88`).
- Нижний уровень (`*_lower_layer`): `SeApi_start_cardEmulation` (`0x9B204`),
  `SeApi_stop_cardEmulation` (`0x9B31C`), `SeApi_Nfc_cmd_lower_layer`, `SeApi_WiredEnable_lower_layer`,
  `SeApi_WiredTransceive_lower_layer` и др. (`0x9B058`–`0x9B3D8`).
- `nfc_start_card_emulation` / `nfc_stop_card_emulation` (`0x98924`, `0x9893C`, `0x98990`, `0x989A8`).

**Вывод:** доступ к SE и card emulation сосредоточен в нативном NFC-стеке и его верхнеуровневых
обёртках. JS-обёрток (`jse_nfc`, `uv_nfc`, `nfc_module`) в образе не найдено (поиск по строкам).

## 3. Мост и системное приложение (подтверждено по строкам)

- `nfc_stack_bridge_task` (`0x9BDB0`), `nfc_bridge_app_msgq_init` (`0x9BDF0`),
  `nfc_bridge_stack_sem_init` (`0x9BE58`), `nfc_bridge_stack_msgq_init` (`0x9BE74`).
- Запуск при старте AP: строка `nfc_stack_bridge &` в RomFS init.d (`0x15251D`, том RomFS по `0x1523D8`).
- Системное приложение: `com.xiaomi.miwear.nfccard` (`0x110D4C`), регистрация `app_nfccard_register` (`0x110D97`),
  инициализация `miwear_nfc_app_initialization` (`0x1113C0`), поток `miwear_nfc_bridge_task` (`0x11134C`).
- Межпоточное взаимодействие: `nfc_app_msg_send(&g_app_ctrl->MsgQ_App_Down, ...)` (`0x97704` и далее),
  `nfc_app_msg_send(&miwear_nfc_app_ctrl->MsgQ_App_Up, COMMAND_STATUS, resp_msg)` (`0x11240C`).
- Хранилища карт: `/data/app/nfc/nfccard.json` (`0x10FFFC`), `/data/app/nfc/nfccard_common.db` (`0x110174`),
  `/data/app/nfc/nfccard_switch.db` (`0x1101F4`).
- Команды от телефона/приложения: перечисление `Nfc_NfcID_*` (`0x110DD0`–`0x110FC4`):
  `COMMAND`, `ISSUE_CARD`, `ADD_CARD`, `DEL_CARD`, `SYNC_CARD_LIST`, `SET_DEFAULT_CARD`,
  `GET_DEFAULT_CARD`, `SET_BALANCE`, `GET_BALANCE`, `SET_CONFIG`, `CAPABILITY_SET`, `COMMAND_BATCH`,
  `GET/SET/ADD/REMOVE_CARD_SWITCHER_TIME`, `OPEN_TAI`, `CLOSE_TAI`, `PROBE_SECTOR`, `CRACK_SECTORS`.
- Канал «телефон ↔ часы»: `NFC Miwear SDK --> BT` / `BT --> NFC Miwear SDK` (`0x111BD4`, `0x111BF8`),
  SE-операции по командам `CMD_OPEN_SE` (`0x112458`), `CMD_CLOSE_SE` (`0x112490`),
  `CMD_DATA_SE` (`0x1124A8`). То есть SE-операции инициируются удалённой стороной через BT-мост.
- Строка `AID`-ов платёжных/транзитных приложений присутствует в образе (публичные идентификаторы
  приложений, не секреты). В отчёте они не приводятся: не нужны для вывода и не должны
  использоваться как инструкция.

## 4. Модель доступа

- **Подтверждено:** NFC/SE доступны только нативному системному коду (NFC-стек, bridge,
  miwear-приложение `com.xiaomi.miwear.nfccard`), общающемуся через очереди сообщений
  и BT-канал с телефоном.
- **Неизвестно:** реальные права доступа к `/dev/nfc_sn100` (режим файла задаётся драйвером;
  в образе строку не удалось связать с кодом регистрации устройства — абсолютных ссылок
  на `0x97344` не найдено). Поэтому нельзя утверждать, что другой задаче запрещено
  открыть устройство; это нужно проверять на устройстве или в коде регистрации драйвера.
- **Неизвестно:** проверяется ли подпись/личность телефонного приложения при SE-командах
  (в строках есть `CAPABILITY_SET`, `persist.app_capability`, `fingerprint`, но точная
  логика авторизации без декомпиляции не установлена).
