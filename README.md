# Релизы Steer и SteerUI

Здесь можно скачать ядро Steer и его интерфейс SteerUI для OpenWrt. Каталог `version.json` содержит версии и контрольные суммы пакетов.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/releases/issues) · [CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Криптовалюта](#поддержать-проект)

## Установка на роутер

Для загрузки зависимостей нужен доступ к репозиториям OpenWrt. Если используете `steer-box-connector`, [проверьте совместимость](#другие-пакеты) до обновления ядра.

1. Подключитесь по SSH. Выполните `grep '^DISTRIB_ARCH=' /etc/openwrt_release`. В [релизе Steer 2.8.4](https://github.com/splify2/releases/releases/tag/steer-v2.8.4) выберите `steer-core` с этой архитектурой.
2. Для интерфейса в LuCI скачайте `luci-app-steer` из [релиза SteerUI 0.3.0](https://github.com/splify2/releases/releases/tag/steerui-v0.3.0).
3. Скопируйте пакеты в `/tmp` на роутере. Выберите команды для своего менеджера пакетов. Примеры для `x86_64` и SteerUI `0.3.0-r1`.

```sh
# OpenWrt 25.12
apk update
apk add --allow-untrusted /tmp/steer-core-2.8.4-1_x86_64.apk /tmp/luci-app-steer-0.3.0-r1.apk
```

```sh
# OpenWrt 24.10 или 23.05
opkg update
opkg install /tmp/steer-core-2.8.4-1_x86_64.ipk /tmp/luci-app-steer_0.3.0-r1_all.ipk
```

Проверьте `steer version`. В LuCI откройте **Сервисы → SteerUI**. [Настройка ядра без LuCI](https://github.com/splify2/steer/blob/main/docs/guide.md).

**Android.** Пакеты `steer-core-*.apk` и `luci-app-steer-*.apk` предназначены для OpenWrt. В `version.json` нет ссылки на SteerUI Mobile для Android.

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/releases/issues) укажите ссылку на релиз, имя файла и текст ошибки скачивания.

## Поддержать проект

[CloudTips](https://pay.cloudtips.ru/p/fb925110)

<details>
<summary>Донаты в криптовалюте</summary>

**Bitcoin (BTC)**

`bc1q0d2j8zgrfnr33j83y9hza3mk0py8xtpzg5wxxv`

<img src="docs/img/donate-btc.png" width="144" alt="QR для Bitcoin (BTC)">

**TON и USDT в сети TON**

`UQA_zsyjS1uVC4r0aGfCiY6skZvMsqeeUb7K425eq42KYVai`

<img src="docs/img/donate-ton.png" width="144" alt="QR для TON и USDT в сети TON">

В кошельке выберите Toncoin (TON) или USDT. Отправляйте USDT только в сети TON. Ethereum и Tron для этого адреса не подходят.

**Только ETH в сети Ethereum**

`0xD6dc71Eba770A4527a94FBa9D369cf6f2B2CFB15`

<img src="docs/img/donate-eth.png" width="144" alt="QR для ETH в сети Ethereum">

</details>

## Как читать каталог

В [version.json](version.json) найдите значение `products.steer.stable` и запись с таким `version` в `products.steer.versions[]`. Поле `changelog` ведёт к описанию изменений, `source` к исходному релизу. В `assets[]` у каждого файла есть `name`, размер `size` в байтах, `sha256` и адреса `urls`. Первый адрес ведёт на GitHub Releases этого репозитория.

Для проверки ядра сравните результат команды со значением `sha256` для этого имени файла. SteerUI лежит в том же каталоге, продукт `steerui`. Ветка `steerui-dist` осталась для обновления панели с версий до 0.3.0, новые версии туда не кладутся.

```sh
sha256sum steer-core-2.8.4-1_x86_64.apk
sha256sum luci-app-steer-0.3.0-r1.apk
```

- [Каталог на GitHub](https://raw.githubusercontent.com/splify2/releases/main/version.json) · [копия на сайте](https://splify2.github.io/releases/version.json) · [зеркало](https://cdn.jsdelivr.net/gh/splify2/releases@main/version.json)
- [История версий](changelogs) · [Все релизы](https://github.com/splify2/releases/releases)

## Другие пакеты

- [steer-box-connector 2.0.5](https://github.com/splify2/steer-box-connector/releases/tag/v2.0.5) требует `steer-core` той же версии. Перед обновлением ядра проверьте зависимости коннектора.
- Для сети нод Steer есть [релиз xsteer 2.0.0](https://github.com/splify2/xsteer/releases/tag/v2.0.0). Значение `products.xsteer.stable` в общем каталоге осталось на 1.4.3.
- [Прежняя панель](https://github.com/splify2/splify2), [Andromeda](https://github.com/splify2/andromeda) и [клиент для Windows](https://github.com/splify2/splify2-desktop) перечислены для пользователей старых версий. Проект переходит на SteerUI.

## Для разработчиков

[Скрипт публикации](scripts/publish.py) формирует записи `changelogs/<проект>/<версия>.md` и обновляет каталог. Локальная проверка из корня репозитория выполняется командой `python3 scripts/check.py`.

## Лицензия

В корне репозитория нет общей лицензии. Для [Steer](https://github.com/splify2/steer/blob/main/LICENSE) действует GPL-3.0. Для [SteerUI](https://github.com/splify2/luci-app-steer/blob/main/LICENSE) тоже GPL-3.0.
