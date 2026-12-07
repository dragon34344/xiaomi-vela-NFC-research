# Итоговый вывод

## Вопрос

Могут ли сторонние Vela Quick App (RPK) приложения Xiaomi Smart Band 8 Pro
обращаться к NFC, Card Emulation и Secure Element через официальные или
доступные системные интерфейсы?

## Ответ

**По результатам статического анализа данной прошивки — нет: доступного
сторонним RPK интерфейса к NFC/SE не обнаружено.** NFC-подсистема целиком
относится к нативному системному коду.

## Подтверждённые основания (высокая уверенность)

1. **NFC/SE реализованы нативно.** В `vela_ap.bin` есть NFC-стек NXP PN54X/SN100,
   `/dev/nfc_sn100`, `SeApi_*`, `nfc_start_card_emulation`/`nfc_stop_card_emulation`,
   `SeApi_start_cardEmulation`/`SeApi_stop_cardEmulation`, мост `nfc_stack_bridge_task`
   и системное приложение `com.xiaomi.miwear.nfccard` (`report/nfc_stack.md`).
2. **Нет JS-привязок NFC.** В образе отсутствуют `jse_nfc`, `uv_nfc`, `nfc_module`.
3. **Нет NFC в списке фич AIOTJS.** Точная таблица поддерживаемых фич
   (`0x16FCB6`–`0x16FDE2`) содержит storage/alarm/device/file/cipher/brightness/
   fetch/request/interconnect/audio/network/battery/sensor/vibrator/prompt/
   service.health/service.wechat/configuration/record/media — **без NFC/SE/платежей**.
4. **Модель доступа RPK — декларация фич.** Манифест RPK содержит `features`,
   а `$app_require$` блокирует импорт модуля, не объявленного в манифесте
   и не поддержанного платформой (`report/rpk_access.md`).
5. **Поиск по всей прошивке.** `system.nfc`, `@app-module/system.nfc`, `service.nfc`,
   `system.wallet/payment/card/se/ese` — 0 совпадений в `firmware.bin` (44.8 МБ).
6. **NFC-приложение не является RPK.** `com.xiaomi.miwear.nfccard` зарегистрировано
   как нативное miwear-приложение (`app_nfccard_register`), а `nfccard.res` не содержит
   JS-кода (только ресурсы).

## Что НЕ подтверждено (средняя/низкая уверенность)

- **Скрытый или партнёрский API.** Его отсутствие в данном образе не доказывает,
  что его нет в других сборках/каналах. В этой прошивке следов нет.
- **Права на `/dev/nfc_sn100`.** Не установлено, может ли другая задача открыть
  устройство: строку не удалось связать с кодом регистрации драйвера.
- **Обходные пути через JS:** запись в устройство через `system.file`
  (в API нет `open`/`ioctl`), `aiot.loadLibrary`, `wasm`, маршрутизация
  miwear-сообщений (например, через `miwear-server`).
- **Авторизация SE:** не декомпилировано, проверяются ли подпись/возможности
  удалённой стороны при `CMD_OPEN_SE`/`CMD_DATA_SE`/`CMD_CLOSE_SE`.

## Сравнение с WeChat/Alipay

- `com.xiaomi.miwear.wxpay` и `com.xiaomi.miwear.alipay` — нативные miwear-приложения
  с BLE-каналом к телефону и QR/штрихкодом; NFC/SE-строк в них не найдено.
- `service.wechat` (`report/wechat_bridge.md`) показывает, что RPK *может* получить
  доступ к системному сервису через JS-модуль, но для NFC такого модуля нет.
- Таким образом, «использовать NFC как метод оплаты» на этой прошивке может только
  встроенное системное приложение карт и стек; WeChat/Alipay идут другим путём,
  а сторонние RPK — не могут вовсе.

## Что могло бы изменить вывод

- Таблица регистрации AIOTJS-модулей с записью NFC (нужна декомпиляция
  позиционно-независимой части библиотеки).
- Файл `.mjs`/`.js` в `/packages` с NFC-модулем в системном разделе.
- Разрешающие права на `/dev/nfc_sn100` и рабочий raw-доступ без ioctl.
- Документированный в Vela SDK NFC-модуль для Quick App (сверка не завершена).

## Оговорки

- Анализ только статический, на одном образе прошивки; на устройстве не проверялся.
- Прошивка не модифицировалась, платёжные секреты не извлекались,
  Secure Element не обходился.
