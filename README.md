# Happ Decoder ++ — декодер VPN-подписок

Кроссплатформенная (Windows/Linux/macOS) программа на Python/Tkinter для расшифровки
подписок `happ://crypt…`, проверки серверов, экспорта конфигураций и заливки их
на OpenWrt-роутер (Podkop / NetShift).

<p align="center">
  <img width="720" alt="Расшифровка подписки" src="https://github.com/user-attachments/assets/3799f7c1-378f-4f1e-81c5-33fac450e976">
</p>
<p align="center">
  <img width="720" alt="Список серверов и проверка" src="https://github.com/user-attachments/assets/f9b19934-7684-48d6-b342-27be237e8aa7">
</p>
<p align="center">
  <img width="720" alt="Заливка на роутер" src="https://github.com/user-attachments/assets/e8bfb848-8655-4253-a3ef-cc449f518bde">
</p>

## Возможности

- **Расшифровка** ссылок `happ://add/…`, `happ://crypt3/…`, `happ://crypt4/…`, `happ://crypt5/…`
  (RSA-4096) и `incy://crypt1/…` (AES-256-GCM), а также `incy://add/…`.
- **Полностью автономно:** внешний сервис-декодер не используется — все ссылки
  расшифровываются локально, запросы к панели идут напрямую с нужными заголовками.
- **Страницы подписок:** если по ссылке открывается HTML-страница Remnawave/GEKON,
  программа сама достаёт из неё `data-panel`, расшифровывает `happSubscriptionUrl` /
  `incySubscriptionUrl` и получает конфиг от панели.
- **Протоколы:** VLESS, VMess, Trojan, Shadowsocks (+plugin), Hysteria2, TUIC, AnyTLS,
  ShadowTLS, NaïveProxy, Socks4/4a/5.
- **Маскировка клиента** как у реального приложения: Happ и INCY на Android / Android TV /
  iOS / macOS / Windows / Linux (*NIX) / FreeBSD (*NIX) — точные `User-Agent`, `X-HWID`,
  `X-Device-OS`, `X-Ver-OS`, `X-Device-Model`, `X-Device-Locale`.
  Режимы HWID: случайный / в рамках сессии / свой. По умолчанию HWID стабилен в рамках
  запуска — так панель не считает каждый запрос новым устройством и не исчерпывает слоты.
- **Сброс** создаёт новую аппаратную личность: другое устройство, платформа, модель,
  User-Agent и HWID.
- **Интерфейс:** крупная оригинальная иконка рядом с названием (без обрезки и искажений),
  адаптивная вёрстка с прокруткой вкладок — все кнопки доступны на 4K и при
  масштабировании до 250%.
- **Разбор ответов панелей:** Xray JSON, sing-box JSON, Clash/Mihomo YAML, Base64
  (std и url-safe), плюс перебор User-Agent'ов, если панель отдаёт разное разным клиентам.
- **Удаление дублей:** серверы сравниваются по каноническому ключу (протокол, адрес, порт,
  учётные данные, транспорт, TLS/REALITY), поэтому схлопываются повторы с разными именами,
  порядком параметров, `sni`/`peer`, legacy/SIP002-записью Shadowsocks, разными умолчаниями
  VMess JSON, `fp`, `packetEncoding` и т.п. В журнале видно, сколько записей было и сколько
  дублей отброшено.
- **Проверка доступности:** как в реальном клиенте/роутере — через ядро **sing-box 1.14**
  (скачивается один раз при первом запуске проверки и кэшируется в
  `%APPDATA%\HappDecoder\bin`): для каждой ссылки поднимается локальный прокси, выполняется
  настоящий протокольный хендшейк (VLESS/REALITY, VMess, Trojan, Shadowsocks, Hysteria2,
  TUIC, AnyTLS, Socks и др.) и HTTPS-запрос `generate_204` через туннель. «Жив» только тот
  сервер, туннель которого реально пропустил запрос; причина отказа берётся из журнала
  sing-box. Если ядро недоступно, статус будет «неизвестно», а не ложное «жив».
- **Проверка совместимости:** каждая ссылка валидируется под sing-box (UUID, REALITY `pbk`/`sid`,
  `flow`, транспорт, метод Shadowsocks). Несовместимые ссылки не заливаются на роутер,
  чтобы одна ошибка не ломала весь конфиг; причины видны в колонке «Проверка / совместимость».
  Экспорт sing-box проверяется штатным `sing-box check` (1.14.x).
- **Заглушки панелей:** ответы `HWID Required` / `Device Limit` (заголовки
  `x-hwid-max-devices-reached`, `x-device-limit-exceeded`, ссылка `0.0.0.0:1` с нулевым
  UUID и подпись «Превышен лимит устройств», в том числе percent-encoded и в Base64)
  распознаются и не показываются как серверы — вместо них выводится понятная причина
  и ссылка на поддержку панели.
- **Экспорт:**
  - sing-box **1.12+/1.14** — TUN `address`, `action: sniff` / `hijack-dns`, reality/utls,
    AnyTLS, Hysteria2 `server_ports` + `hop_interval`, fragment/noises;
  - Clash / Mihomo YAML;
  - QR-коды для каждого сервера.
- **OpenWrt по SSH:**
  - **Podkop 0.7.24** — `url` / `selector` / `urltest` / `outbound`;
  - **NetShift 0.9.12** — то же плюс текстовые блоки и режим
    **«подписка с HWID-подменой»** (`subscription_url` + `subscription_hwid`,
    `subscription_device_*`, `subscription_user_agent`, `subscription_update_interval`);
  - `failover_direct`, проверка журнала и процесса sing-box после перезапуска;
  - неподдерживаемые сервисом протоколы отбрасываются автоматически
    (Podkop: только vless/trojan/ss/socks4-5/hy2).

## Установка

Нужен Python 3.10+ (проверено на 3.14).

```bash
git clone https://github.com/AMarmeladov/HappDecoder.git
cd HappDecoder
pip install -r requirements.txt
python happ_gui.py
```

Для проверки прокси через Tor дополнительно нужен локальный SOCKS5 (например, Tor Browser
или `tor`), но программа работает и без него.

Для проверки доступности серверов при первом запуске скачивается ядро `sing-box 1.14.9`
с GitHub Releases (проверяется контрольная сумма) в `%APPDATA%\HappDecoder\bin`. Если
GitHub недоступен, положите `sing-box.exe` рядом с программой или укажите путь переменной
`HAPP_SINGBOX_PATH`; без ядра проверка честно показывает «неизвестно».

## Сборка .exe

```bat
build.bat
```

Готовый файл появится в `dist\HappDecoder.exe`. Или вручную:

```bat
pyinstaller --onefile --windowed --name HappDecoder --icon icon.ico ^
  --collect-all curl_cffi --collect-all certifi happ_gui.py
```

## Как пользоваться (кратко)

1. **Декодер** — вставьте `happ://…`, `incy://crypt1/…` или обычный URL страницы
   подписки, при желании включите анонимный режим и выберите клиента (Happ/INCY),
   нажмите «▶ ПОЛУЧИТЬ ССЫЛКИ». Кнопка «🔄 Сброс» полностью обновляет HWID и
   аппаратную личность для новой подписки.
2. **Ссылки и проверка** — «⚡ Проверить доступность», отметьте живые, экспортируйте
   в sing-box / Clash / QR.
3. **Роутер** — введите IP и пароль SSH, «🔌 Подключиться», выберите секции и режим
   записи, «🚀 ЗАЛИТЬ В РОУТЕР». Для NetShift доступен режим подписки с подменой HWID
   и `failover_direct`.

Настройки (устройство, HWID, параметры роутера, геометрия окна) хранятся в
`%APPDATA%\HappDecoder` и не попадают в репозиторий.

## Совместимость

| Сервис | Версия | Режимы | Протоколы |
|---|---|---|---|
| NetShift | 0.9.12 | url, selector, urltest, *_text, subscription | vless, vmess, trojan, ss, hy2, tuic, anytls, socks, naive |
| Podkop | 0.7.24 | url, selector, urltest, outbound | vless, trojan, ss, socks4/5, hy2 |

## ⚠️ Дисклеймер

Программа предназначена для работы с **вашими собственными** подписками и серверами:
резервное копирование, миграция между клиентами, диагностика и настройка собственного
роутера. Автор не поддерживает использование для обхода оплаты, получения доступа к
чужим подпискам или нарушения условий обслуживания провайдеров. Ответственность за
использование лежит на пользователе. Проверяйте правила вашего провайдера и
законодательство вашей страны.

## Лицензия

GPL-2.0 — см. [LICENSE](LICENSE). Часть логики (генератор клиентской идентичности,
имена UCI-опций, набор заголовков) портирована из
[NetShift](https://github.com/yandexru45/netshift) (GPL-2.0), совместимость с
[Podkop](https://github.com/itdoginfo/podkop) (GPL-2.0).
Ключи расшифровки `crypt5` загружаются из [happ-decryptor](https://github.com/LeeeeT/happ-decryptor).
