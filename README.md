# VPN KillSwitch — releases / релизы

Ready-to-install packages. Готовые пакеты для установки.

**[Download the latest version / Скачать актуальную версию](https://github.com/FerumXL/vpn-killswitch-releases/releases/latest)**

| | |
|---|---|
| ![Protection active](screenshots/home-armed.png) | ![VPN lost, network blocked](screenshots/home-blocked.png) |
| **Protection active / Защита активна.** Traffic only goes through the VPN. | **VPN lost / VPN потерян.** The network is blocked, listed programs are closed. |
| ![New tunnel waits for confirmation](screenshots/home-new-tunnel.png) | ![Settings](screenshots/settings-armed.png) |
| **New tunnel / Новый туннель.** Blocked until you confirm it. | **Settings / Настройки.** Tunnel, isolated clients, programs and services to close. |
| ![Journal](screenshots/journal-armed.png) | ![Notification](screenshots/notice-blocked.png) ![Notification](screenshots/notice-restored.png) |
| **Journal / Журнал событий.** | **Notifications with a sound / Уведомления со звуком.** |

The screenshots use demo data. / На снимках демонстрационные данные.

## Русский
VPN KillSwitch блокирует весь трафик вне VPN-туннеля заранее, поэтому при обрыве VPN реальный IP не утекает. Программы из списка закрываются при обрыве целиком, новый туннель блокируется до вашего подтверждения, а обновляется программа кнопкой, без отключения защиты.

1. Скачайте архив `VPN-KillSwitch-<версия>.zip` и распакуйте.
2. Новая установка: `Установить.cmd`. Уже установлена старая версия: `Обновить.cmd`.
3. Дальше обновляйтесь из программы: «О программе» → «Обновить».

Подробности в файле `ПРОЧТИ.txt` внутри архива. Программы не подписаны сертификатом Windows, поэтому SmartScreen может предупреждать.

## English
VPN KillSwitch blocks all traffic outside the VPN tunnel in advance, so the real IP does not leak when the VPN drops. Listed programs are closed completely, a new tunnel stays blocked until you confirm it, and the program updates itself with one button without switching protection off.

1. Download `VPN-KillSwitch-<version>.zip` and unzip it.
2. New installation: `Установить.cmd`. An older version is installed: `Обновить.cmd`.
3. Later updates are made from the program: About → Update.

The binaries are not signed with a Windows certificate, so SmartScreen may warn. `update.json` and its signature are used by the built-in updater.
