# Доступ RPK-приложений к системе

## 1. Формат и установка RPK (подтверждено)

- RPK — ZIP-архив с `manifest.json`, JS/`.jsc`, ресурсами и `META-INF/CERT`.
  Пример в прошивке: `243EB8F/cn.ticktick.task.release.1.20.rpk`
  (`manifest.json`, `manifest-watch.json`, `app.js`, `app.jsc`, `pages/**`, `META-INF/CERT`, `META-INF/build.txt`).
- `META-INF/CERT` — вложенный ZIP с `hash.json`: `{"algorithm":"SHA-256","digests":{ "<файл>":"<sha256>" ...}}`.
- Установка (строки в `vela_ap.bin`, регион `0xBAE40`–`0xBDxxx`, `proxyquickapp/install.c`,
  `proxyquickapp/wearpb_handler.c`):
  - приём RPK по BT от телефона: `got rpk file at: [%s]` (`0xBAEB4`);
  - проверка отпечатка: `unexpected fingerprint length` (`0xBAEFC`),
    `fingerprint mismatch for app` (`0xBC4D8`), `fingerprint local` (`0xBC504`);
  - установка в `/data/quickapp/app/%s/%s` (`0xBC544`);
  - конфиг `/data/app/quickapp/config.json` (`0xBB3A0`), предустановленные приложения —
    `/system/quickapp/rpk_info.json` (`0xBC1D4`);
  - сервер управления: `quickapp_proxy_server_start` (`0xBBBD0`), регистрация `quickapp_register_app`
    (`0xBC42C`).

## 2. Манифест и «разрешения» (подтверждено на реальном RPK)

`manifest.json` примера (ticktick) содержит:

```json
{"package":"cn.ticktick.task","versionName":"1.20","versionCode":22,
 "minPlatformVersion":1000,"deviceTypeList":["watch"],
 "features":[{"name":"system.fetch"},{"name":"system.router"},{"name":"system.file"},
  {"name":"system.storage"},{"name":"system.network"},{"name":"system.app"},
  {"name":"system.device"},{"name":"system.audio"},{"name":"system.request"},
  {"name":"system.interconnect"}], ...}
```

- Отдельного поля `permissions` в манифесте нет. Модель доступа — **декларация фич**
  (`features`), которые проверяются фреймворком (`$app_require$`, см. раздел 6 ниже).
- В другом экземпляре RPK (WeChat RTOS) менеджер работает с `/data/quickapp/files/com.tencent.wechatrtos/`
  (`0x122FEC`), что подтверждает: RPK ставятся под свои пакеты и подписываются.
- `persist.app_capability` (`0xBA3B8`, `0xBA400`) — сохранённая «возможность приложения»
  (битовая маска), используется miwear-приложением share. Точная семантика неизвестна.

## 3. Что доступно RPK в JS (подтверждено)

Модули: `system.storage`, `alarm`, `device`, `file`, `cipher`, `brightness`, `fetch`,
`request`, `interconnect`, `audio`, `network`, `battery`, `sensor`, `vibrator`, `prompt`,
`configuration`, `record`, `media`, `router`, `app`, `db`, `settings`; сервисы
`service.health`, `service.wechat`.

- `system.file` (`0x172000`–`0x172260`): `move`, `copy`, `list`, `writeText`, `writeArrayBuffer`,
  `readText`, `readArrayBuffer`, `access`, `mkdir`, `rmdir`. **Нет `open`/`read`/`write`/`ioctl`**
  для файловых дескрипторов.
- Пути: `internal://` (`0x167A60`) → `/data/quickapp/%s/%s` (`0x167A78`),
  `package://` (`0x167AE0`) → `/data/quickapp//app/%s` (`0x167AEC`),
  корень `/data/quickapp` (`0x167AA4`).
- `system.cipher` (`0x172250`–`0x1723F0`): `rsa`, `sign`, `verify`, `digest`, `md5`, `aes`,
  `encrypt`, `decrypt` — программная криптография, не Secure Element.
- `system.interconnect` (`jse_miwear.cpp`, `0x165B80`–`0x166160`): обмен сообщениями с телефоном
  через miwear (`__miwear_create/connect/send/listen/close`).
- `exchange` (`0x166A38`): KV-хранилище `persist.*` с областями `application`/`vendor`/`global`;
  для `application` нужны `package` и `sign` (`0x166BCC`).

## 4. Ответ на главный вопрос

**Подтверждено (отрицательный результат):**

- В `firmware.bin` нет ни одной строки `system.nfc`, `@app-module/system.nfc`, `service.nfc`
  (grep по всем 44.8 МБ, 0 совпадений); нет `system.wallet/payment/card/se/ese`.
- В списке поддерживаемых фич встроенного JS-фреймворка нет NFC/SE/платёжных модулей
  (`0x16FCB7`–`0x16FDE2`).
- Нет JS-обёрток NFC (`jse_nfc`, `uv_nfc`, `nfc_module`) в образе.
- NFC/SE-доступ реализован только в нативном стеке и системном приложении
  `com.xiaomi.miwear.nfccard`, общающемся с телефоном по BT через miwear.

**Гипотеза:** сторонний RPK не может напрямую вызвать NFC/SE API, потому что такого API нет
в JS-слое; единственный путь к NFC для RPK — через системные сервисы, которых в списке фич нет.

**Неизвестно / требует дальнейшей проверки:**

1. Можно ли через `system.file` обратиться к `/dev/nfc_sn100` (в API нет `open`, но `writeText`
   может открывать путь внутри; нужна проверка валидации пути и прав устройства).
2. Может ли RPK использовать `aiot.loadLibrary` (`0x16FC6D`) для загрузки нативного кода.
3. Может ли RPK через `system.interconnect`/`exchange` выдать себя за системный сервис
   (маршрутизация miwear-сообщений, проверка package/sign).
4. Есть ли скрытые/партнёрские модули, не попавшие в строки (например, загружаемые из `/packages`
   в системном разделе).
5. Проверяются ли подписи RPK и телефонных приложений при SE-командах.

## 6. Регистрация JS-модулей AIOTJS (сводка)

- Runtime: AIOTJS, версия `1.0.0-alpha` (`0x189030`); `bootstrap_globals` (`0x167B8C`)
  выполняет `eval_binary(ctx, code_feature, code_feature_size)` (`0x167B40`) —
  JS-фреймворк фич встроен как бинарный бандл.
- Загрузчик модулей: `module_normalizer` (`0x188368`), `module_set_import_meta` (`0x188178`),
  `src/ajs_modules.cpp`; схемы имён `^@app-module\/(.+)$` (`0x1827B4`) и
  `^(system\.|service\.)(internal\.)?(.+)$` (`0x1821DA`).
- Встроенные модули: `@aiot/abort_controller`, `@aiot/bootstrap`, `@aiot/bootstrap2`,
  `@aiot/console`, `@aiot/core`, `@aiot/crypto`, `@aiot/event_target`, `@aiot/feature`,
  `@aiot/framework`, `@aiot/performance` (`0x1883F8`–`0x188474`, `0x16B646`).
- Внешние модули: `ajs_ext_modules_init` (`0x18949C`) и `ajs_ext_modules_export`
  (`0x1894E8`), лог `[AIOTJS] [%s:%d] ajs_ext_modules_init() name=%s` (`0x1894B4`);
  рядом пути `/packages` (`0x189484`), `.js` (`0x189490`), `.mjs` (`0x189494`),
  `runtime_bootstrap_internal` (`0x189534`).
- **Гипотеза:** `ajs_ext_modules_*` регистрирует внешние JS-модули из `/packages`,
  а встроенные инициализируются через `runtime_bootstrap_internal`. Точная логика
  не декомпилирована: строки AIOTJS не имеют абсолютных ссылок из кода
  (вероятно, позиционно-независимая адресация).

