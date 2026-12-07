# Xiaomi Vela NFC Research

Статический анализ прошивки Xiaomi Smart Band 8 Pro (Xiaomi Vela / openvela):
может ли стороннее Vela Quick App (RPK) получить доступ к NFC, Card Emulation
и Secure Element.

## Главный результат

**В исследованной прошивке сторонний RPK не получает доступа к NFC/SE.**
NFC-подсистема реализована в нативном стеке и системном приложении
`com.xiaomi.miwear.nfccard`; JS-модуля NFC (`system.nfc`, `@app-module/system.nfc`,
`service.nfc`) во всей прошивке нет. Подробный разбор и оговорки см.
`report/conclusion.md`.

## Артефакты

| Артефакт | Значение |
|---|---|
| OTA-контейнер | `/mirport/firmware.bin` (44 831 205 байт), SHA-256 в `firmware/hashes.txt` |
| Распаковка | `binwalk` → `/mirport/extracted3/firmware.bin.extracted/` |
| Основной AP-образ | `vela_ap.bin` (7 158 516 байт), база загрузки **0x0C000000** |
| Дополнительные образы | `vela_factory.bin`, `vela_sensor.bin`, `vela_bl.bin` |
| Пример стороннего RPK | `cn.ticktick.task.release.1.20.rpk` |

Хэши всех артефактов: `firmware/hashes.txt`.

## Структура

```
xiaomi-vela-nfc-research/
├── README.md              этот файл
├── firmware/
│   └── hashes.txt         SHA-256 исходных и распакованных образов
├── report/
│   ├── architecture.md    структура vela_ap.bin, база загрузки, подсистемы
│   ├── nfc_stack.md       NFC-стек, SE API, bridge, системное приложение
│   ├── rpk_access.md      RPK, манифест, фичи, песочница, JS-модули
│   ├── wechat_bridge.md   WeChat RTOS service и мост service.wechat
│   └── conclusion.md      итоговый вывод и уровень уверенности
├── evidence/
│   ├── offsets.csv        находки: файл/offset/метод/статус
│   └── strings.txt        строки vela_ap.bin с offset и адресом
└── questions.md           открытые вопросы и следующие шаги
```

## Метод

- Распаковка OTA `binwalk`; идентификация образов по именам и содержимому.
- База загрузки `vela_ap.bin` = `0x0C000000`: старт-код по offset `0x10`
  ссылается на `0x0C100014`, а 32-битные слова в образе равны
  `0x0C000000 + file_offset` строк (проверено сканированием слов).
- Извлечение строк с оффсетами (`strings -t x`), дизассемблирование Thumb-2
  (`arm-none-eabi-objdump`), поиск реальных литеральных загрузок (`ldr rX, [pc, #imm]`)
  скриптом `scripts/thumbxref.py`, поиск 32-битных указателей `scripts/xref.py`.
- Список поддерживаемых JS-фич извлечён из length-prefixed таблицы строк
  встроенного JS-бандла AIOTJS (`0x16FCB6`–`0x16FDE2`).
- Разбор реального RPK как ZIP: `manifest.json`, `META-INF/CERT` (SHA-256-дайджесты).
- Перекрёстная проверка отсутствия: `grep --binary-files=text` по всему `firmware.bin`
  для `system.nfc`, `@app-module/system.nfc`, `service.nfc`, `system.wallet/payment/card/se/ese`.

## Ограничения

- Только статический анализ; на устройстве ничего не проверялось.
- Не все области декомпилированы; часть библиотеки AIOTJS адресуется
  позиционно-независимо, и таблица её модулей не восстановлена.
- Результат относится к конкретной прошивке; скрытые/партнёрские API
  не доказаны и не опровергнуты окончательно.
- Формат ресурсов `.res` не разобран.

## Безопасность

Исследование архитектурное: не извлекались платёжные секреты, ключи карт или
учётные данные; не выполнялись обход Secure Element, клонирование карт или
обход платёжной авторизации; прошивка не модифицировалась. Публичные AID
приложений в отчётах не приводятся как несущественные для вывода.
