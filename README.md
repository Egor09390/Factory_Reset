# Factory_Reset

Быстрые одноблочные скрипты для полной очистки пользовательских данных, программ, Docker, логов и параллельного затирания свободного места нулями на VPS — с сохранением сети, консоли и входа по SSH.

## Использование

Откройте нужный `.txt` файл, скопируйте блок целиком, вставьте в SSH-консоль сервера и нажмите Enter.

## Доступные системы

| Система | Файл |
|---|---|
| Ubuntu 26.04 | [`Ubuntu_26_04.txt`](Ubuntu_26_04.txt) |
| Debian 12 / 13 | [`Debian.txt`](Debian.txt) |
| AlmaLinux / Rocky Linux / CentOS Stream / RHEL | [`AlmaLinux_Rocky_RHEL.txt`](AlmaLinux_Rocky_RHEL.txt) |
| Fedora Server | [`Fedora.txt`](Fedora.txt) |
| Alpine Linux | [`Alpine.txt`](Alpine.txt) |
| Arch Linux | [`Arch_Linux.txt`](Arch_Linux.txt) |
| openSUSE Leap / Tumbleweed | [`OpenSUSE.txt`](OpenSUSE.txt) |

> Если подключаетесь не под `root` и `sudo` запрашивает пароль — сначала выполните `sudo -i`, а затем вставляйте блок.
