# Архитектура прошивки Xiaomi Smart Band 8 Pro (Vela AP)

## 1. Что анализировалось

- Исходный OTA-контейнер: `/mirport/firmware.bin` (44 831 205 байт).
- Распаковка: `/mirport/extracted3/firmware.bin.extracted/` (binwalk).
- Основной AP-образ: `6E94C/vela_ap.bin` (7 158 516 байт).
- Дополнительно: `456001/vela_factory.bin` (2 282 032 байта), `5EEEE1/vela_sensor.bin`,
  `7EF8C5/vela_bl.bin`, ресурсы `.res`, шрифты, RPK-пакет `243EB8F/cn.ticktick.task.release.1.20.rpk`.

## 2. Формат vela_ap.bin

| Свойство | Значение | Метод |
|---|---|---|
| Формат | Сырой образ, не ELF (`readelf -h` — wrong magic) | `readelf`, `file` |
| Архитектура | ARM, Thumb-2 (Cortex-M-подобный старт-код) | дизассемблирование `arm-none-eabi-objdump` |
| Адрес загрузки | `0x0C000000` | см. ниже |
| Размер | 7 158 516 байт (0x6D3BB4) | `stat` |

**Подтверждение базы 0x0C000000 (подтверждено):** старт-код по файловому смещению
`0x10` (`0x0C000010`) делает `ldr r0, [pc, #76]` + `bx r0`; литерал по смещению `0x60`
равен `0x0C100015` (переход на `0x0C100014`, Thumb-бит). Кроме того, в образе
встречаются 32-битные слова вида `0xC0xxxxxx`, которые точно соответствуют
`0x0C000000 + файловый_offset` строк, например `0xC04EBA0` → offset `0x4EBA0`
(`"wdog/wd_cancel.c"`), `0xC10F850` → offset `0x10F850` (`"nfc_getimg"`).
Метод: скан выровненных 32-битных слов + сверка с таблицей строковых смещений.

## 3. Общая структура образа (наблюдения по энтропии и содержимому)

- `0x000000`–~`0x56000`: код и векторы раннего загрузчика; строка версии
  `1.0.18` / `CONBINE_LTALM031_T1018_03311845_release_1051` по смещению `0x810`.
- ~`0x56000`–`0x1CB000`: преимущественно `.rodata` (строки, таблицы), в т.ч. NFC-стек,
  miwear-приложения, AIOTJS/ferry.
- `0x1523D8`: RomFS-том `NSHInitVol` (1856 байт) с init-скриптами:
  - `init.d`: `nfc_stack_bridge &`, `miwear &`, `adbd &`;
  - `rc.sysinit`: монтирование `/system`, `/data`, `kvdb`, `charger_manage`, `healthd` и др.;
  - `font_config.json`.
- `0x1CF88C`–…: длинный участок кода и данных (4+ МБ).
- `0x1CB230`–`0x1CF88C`: единственный длинный нулевой run (18 012 байт) — вероятная граница секций.

## 4. Ключевые подсистемы, найденные в vela_ap.bin

| Подсистема | Признаки | Смещения |
|---|---|---|
| NFC-стек (NXP PN54X/SN100 + SE) | `PN54X - Tml Writer Task end`, `phTmlNfc`, `SeApi_*`, `/dev/nfc_sn100` | `0x94xxx`–`0x9Cxxx` |
| NFC bridge | `nfc_stack_bridge_task`, `nfc_bridge_app_msgq_init`, `nfc_stack_bridge &` в init.d | `0x9BDB0`, `0x15251D` |
| Системное NFC-приложение | `com.xiaomi.miwear.nfccard`, `app_nfccard_register`, карточные БД и UI | `0x10D750`–`0x114xxx` |
| miwear framework | `miwear &`, `miwear_nfc_bridge_task`, `com.xiaomi.miwear.*` | `0x110D4C`, `0x11134C` |
| AIOTJS / ferry Quick App runtime | `AIOTJS`, `ferry::PackageManager`, `ajs_ext_modules_*` | `0x150000`–`0x1D0000` |
| RPK-менеджер (proxyquickapp) | `proxyquickapp/install.c`, `wearpb_handler.c`, `rpk_info.json` | `0xBAE40`–`0xBDxxx` |
| WeChat RTOS RPC | `adam-rpc`, `wechat_rtos_service` | `0x1B8xxx`–`0x1C0xxx` |

## 5. Подтверждено / гипотеза / неизвестно

- **Подтверждено:** образ грузится по `0x0C000000`; в образе есть RomFS с init-скриптами,
  запускающими `nfc_stack_bridge`, `miwear`, `adbd`; NFC-стек и AIOTJS/ferry находятся
  в одном AP-образе.
- **Гипотеза:** образ собран из нескольких независимых компонентов/библиотек
  (разные стили адресации: часть кода использует абсолютные литералы, часть —
  позиционно-независимую адресацию). Причина — отсутствие абсолютных ссылок на строки
  AIOTJS при наличии ссылок на строки других компонентов.
- **Неизвестно:** точная карта секций/сегментов и адреса загрузки отдельных библиотек
  внутри образа; формат ресурсов `.res`; полный состав системного раздела `/system`.
