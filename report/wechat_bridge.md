# WeChat RTOS service и мост `service.wechat`

Файл: `/mirport/extracted3/firmware.bin.extracted/6E94C/vela_ap.bin` (база `0x0C000000`).
Адрес = `0x0C000000 + file_offset`.

## 1. Что найдено

| Компонент | Признак | Offset |
|---|---|---|
| WeChat RTOS service | `com.tencent.wechatrtos` | `0xA5F6C`, `0x122FEC` |
| Каталог данных RPK | `/data/quickapp/files/com.tencent.wechatrtos/` | `0x122FEC` |
| JS-фича | `service.wechat` в таблице поддерживаемых фич | `0x16FDA2` |
| JS-модуль | `jse_wechat.cpp`, нативные функции `wechat_init`, `wechat_js_invoke_function`, регистрация/снятие колбэков | `0x166418`–`0x166990` |
| RPC-фреймворк | `adam-rpc`: `adam_client_session.cpp`, `adam_client_zidl.cpp`, `adam_ecdh_client.cpp`, `adam_crypto_utils.cpp`, `adam_packer_utils.cpp`, `lz4_util.cpp`, `netcore_bridge_config.cpp`, `netcore_bridge_looper.cpp` | `0x1B8660`–`0x1B9F10` |
| Ошибка RPC | `adam rpc err:%d, cmd_type:%d` | `0x1B9A70` |

Пути сборки указывают на отдельный сервис `wechat_rtos_service` в дереве
`/home/ubuntu/bigdisk/landunji/workspace/p-eb86b9a10f134add968b750744c9cfee/`
(`0x1B8CCB`–`0x1B94EC`).

## 2. JS-мост (подтверждено по строкам)

`jse_wechat.cpp` экспортирует в JS:

- `wechat_init` (`0x1668D4`) / `wechat_uninit` (`0x16683C`);
- `wechat_js_invoke_function` (`0x166418`) — вызов функции сервиса:
  аргументы `task_id` (`0x1664EC`), `func_name` (`0x1664F4`), `request_body` (`0x166500`);
- `wechat_js_regist_callback` (`0x166700`) / `wechat_js_unregist_callback` (`0x166644`);
- колбэки `OnJsEvent` (`0x166798`) и `OnJsTask` (`0x1667EC`), асинхронные обработчики
  `async_js_event_callback` (`0x166510`) и `async_js_task_callback` (`0x1665A8`)
  с полями `event`, `event_body`, `error_code`, `resp_body`.

Имена JS-стороны: `js_invoke_function`, `js_regist_task_callback`,
`js_regist_event_callback`, `js_unregist_task_callback`, `js_unregist_event_callback`
(`0x166948`–`0x1669AC`).

**Гипотеза:** это общий диспетчер «RPK → WeChat RTOS service»: RPK вызывает
`func_name` с телом запроса, сервис отвечает задачей или событием. Набор доступных
`func_name` определяется сервисом, а не JS-движком; конкретный список функций
не декомпилирован.

## 3. Связь с оплатой

- `com.xiaomi.miwear.wxpay` (`0xA6768`) — нативное miwear-приложение для WeChat Pay:
  привязка, оплата, QR/штрихкод, BLE-обмен с телефоном
  (`wxpay_send2bt` `0xA6608`, `wxpay_request` `0xA662C`, `wxpay_data_cb` `0xA663C`),
  SDK-порт `wxpay/wxpay_sdk/port/wxpay_kv.c` (`0xA6AA0`), данные
  `/data/user/wxpay/wxpay_v1.data` (`0xA6BC4`).
- AT-интерфейс: `AT_WXPAY_INIT/START_BIND/END_BIND/UNBIND/BIND_STATUS/GET_BINDCODE/GET_PAYCODE/ADV_START/ADV_STOP/SET_TIMESTAMP_BASE`
  (`0xA67E8`–`0xA6A44`).
- В этих компонентах **нет NFC/SE-строк**: по глобальному поиску `nfc` в
  `vela_ap.bin` ни `wxpay`, ни `wechat`, ни `tencent` не встречаются рядом с NFC.
  Оплата WeChat, насколько видно из строк, идёт через QR/штрихкод и BLE, а не NFC.

## 4. Почему это важно для главного вопроса

`service.wechat` показывает архитектурный прецедент: **RPK может получить доступ
к системному сервису, если для него зарегистрирован JS-модуль и фича объявлена
в манифесте**. Для NFC такого модуля в прошивке нет (`system.nfc`/`service.nfc`
отсутствуют во всём `firmware.bin`), поэтому аналогичный путь к NFC не подтверждён.

## 5. Статус

- **Подтверждено:** наличие WeChat RTOS service, JS-моста `service.wechat`,
  RPC-фреймворка adam-rpc, каталога данных; отсутствие NFC-строк в этих компонентах.
- **Гипотеза:** семантика `wechat_js_invoke_function` как диспетчера вызовов.
- **Неизвестно:** проверяются ли подпись/пакет RPK при вызове сервиса; полный
  список вызываемых функций; может ли `func_name` добраться до нативных NFC/SE-функций.
