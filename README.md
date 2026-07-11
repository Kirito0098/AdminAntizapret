# AdminAntizapret

![Version](https://img.shields.io/badge/version-1.11.0-blue)
![Status](https://img.shields.io/badge/status-archived-red)
![License](https://img.shields.io/badge/license-MIT-green)

> ## ⚠️ Проект закрыт
>
> **AdminAntizapret больше не поддерживается.** Разработка, обновления и исправления ошибок прекращены.
>
> **Переходите на новую версию:** [**AdminPanelAZ**](https://github.com/Kirito0098/AdminPanelAZ) — полный преемник на современном стеке (FastAPI + React). Там продолжается активная разработка, расширенный функционал и актуальная документация.
>
> Этот репозиторий оставлен только для истории и уже установленных инсталляций. Новые установки **не рекомендуются**.

Веб-панель для [AntiZapret-VPN](https://github.com/GubernievS/AntiZapret-VPN) на Flask. Финальная версия — **1.11.0**.

## Почему переходить на AdminPanelAZ

[**AdminPanelAZ**](https://github.com/Kirito0098/AdminPanelAZ) — это не «ещё одна панель», а **полный преемник** AdminAntizapret: тот же сценарий (AntiZapret-VPN, OpenVPN / WireGuard / AmneziaWG), но с нуля переписанный стек, архитектура под несколько серверов и функции, которых в Flask-версии не было и не планировалось.

**AdminAntizapret** закрыт на **v1.11.0** (финальный релиз) и больше не получает обновлений. **AdminPanelAZ** — **v2.14.0+**, активные релизы, документация и поддержка.

### Что даёт переход

**Архитектура и масштаб**
- **Несколько VPN-узлов** из одной панели — отдельный управляющий сервер и сколько угодно VDS с AntiZapret через **node agent**.
- **HA (отказоустойчивость)** — группы синхронизации primary + replica, один домен, Push full, verify и авто-репликация ([Node Sync](https://github.com/Kirito0098/AdminPanelAZ/blob/main/docs/NodeSync.md)).
- В AdminAntizapret панель и VPN **жёстко привязаны к одной машине** — второй сервер, реплика или централизованное управление недоступны.

**Интерфейс и стек**
- **React SPA** вместо серверных шаблонов Flask — быстрее отклик, современный UI, удобнее на мобильных.
- **FastAPI** + REST API, health-checks, метрики Prometheus — проще интеграция и мониторинг в production.
- Профили ресурсов **Minimal / Standard / Full** — можно снизить нагрузку на слабом VDS (~411 MB стек на Full, ~148 MB в среднем за 7 дней).

**Мониторинг и NOC**
- **NOC-дашборд** — кто онлайн, город и провайдер (локальная GeoIP MaxMind), графики, состояние служб.
- **Трафик по клиентам** — расход, доля в общем объёме, лимиты, окна 1 / 7 / 30 дней (в legacy — в основном vnStat и журнал).
- **Telegram-сводки** — ежедневный/еженедельный текст и PNG-дашборд по расписанию.
- **История ресурсов** сервера за 1 / 7 / 30 дней, не только «здесь и сейчас».

**Маршрутизация**
- CIDR-списки провайдеров, пресеты, планировщик обновлений.
- **AZ-WARP** — точечная маршрутизация через Cloudflare WARP.
- Редактор файлов AntiZapret с **применением на конкретный узел**, а не только на локальный сервер.

**Безопасность**
- **2FA**, защита от перебора паролей, rate limit через Redis в multi-worker режиме.
- Роли **admin / user / observer** вместо только admin / viewer.
- Отдельная [SECURITY.md](https://github.com/Kirito0098/AdminPanelAZ/blob/main/SECURITY.md) и пошаговые гайды по HTTPS, whitelist и публикации.

**Telegram**
- Всё, что было: Login Widget, Mini App, уведомления, бэкапы в чат.
- Плюс **OpenID Connect**, полноценный **бот** (`/start`, `/link`, `/status`, …), несколько получателей, NOC-сводки и авто-отправка архивов по расписанию.

**Установка и сопровождение**
- Мастер **install-easy.sh** — домен, DuckDNS, HTTPS, порты и systemd без ручной возни.
- Три сценария: **только панель**, **панель + узел**, **только узел** — под «всё на одном VDS» и под отдельный control-plane.
- Меню `adminpanel-menu.sh`, переустановка и `--uninstall` без затрагивания AntiZapret.
- **docs/** — отдельная инструкция на каждый раздел; в AdminAntizapret — по сути README и Telegram.md.

### Сводное сравнение

| | AdminAntizapret | [AdminPanelAZ](https://github.com/Kirito0098/AdminPanelAZ) |
| --- | --- | --- |
| **Статус** | Закрыт, v1.11.0 (финал) | Активная разработка, v2.14.0+ |
| **Стек** | Flask + Jinja | FastAPI + React |
| **Серверы** | Один хост | Панель + N узлов, node agent |
| **HA** | — | Primary + replica, Node Sync |
| **NOC / GeoIP** | — | Кто онлайн, город, провайдер |
| **Трафик** | Базовый учёт | По клиентам, лимиты, 1д/7д/30д |
| **Маршруты** | Редактор, IP-списки | CIDR, пресеты, AZ-WARP |
| **2FA** | — | TOTP в профиле |
| **Роли** | admin, viewer | admin, user, observer |
| **Telegram** | Widget, Mini App | + OIDC, бот, сводки NOC |
| **Метрики** | — | Prometheus `/metrics` |
| **Установка** | Один `install.sh` | Easy + full, 3 сценария |
| **Документация** | README | `docs/` по каждому модулю |

> **Перенос данных не поддерживается.** AdminPanelAZ **не импортирует** бэкапы и базу AdminAntizapret — пользователи, журналы, трафик и настройки панели придётся настроить заново. **AntiZapret-VPN и VPN-клиенты на сервере не удаляются** — после установки новой панели выполните **Синхронизировать** на вкладке «Конфигурации».

Подробнее о возможностях: [README AdminPanelAZ](https://github.com/Kirito0098/AdminPanelAZ) · [docs/README.md](https://github.com/Kirito0098/AdminPanelAZ/blob/main/docs/README.md).

## Удаление и переход на AdminPanelAZ

**AdminPanelAZ ставится с нуля** — бэкапы и данные AdminAntizapret (пользователи, трафик, настройки, Telegram) **не переносятся** и в новой панели **не восстанавливаются**.

1. Запустите меню обслуживания:

   ```bash
   sudo /opt/AdminAntizapret/script_sh/adminpanel.sh
   ```

2. Выберите пункт **«6. Удалить AdminAntizapret»** и подтвердите действие.

3. По запросу можно удалить сертификаты HTTPS и конфигурацию Nginx. **AntiZapret-VPN и VPN-клиенты не удаляются.**

4. Установите [**AdminPanelAZ**](https://github.com/Kirito0098/AdminPanelAZ) по инструкции в его README и заново настройте панель. VPN-клиенты подтянутся через **Синхронизировать** на вкладке «Конфигурации».

## Лицензия

MIT.

## Благодарности

- [GubernievS](https://github.com/GubernievS) — [AntiZapret-VPN](https://github.com/GubernievS/AntiZapret-VPN)
- [MagicRaven01](https://github.com/MagicRaven01), [CarolusFuchs](https://github.com/CarolusFuchs), [JIEgOKOJI](https://github.com/JIEgOKOJI) — вклад в AdminAntizapret

## Поддержка

Поддержка **AdminAntizapret** прекращена. Вопросы и новые возможности — в [**AdminPanelAZ**](https://github.com/Kirito0098/AdminPanelAZ).

- Донат: [cloudtips.ru](https://pay.cloudtips.ru/p/3c6704ca)
- Telegram: [группа](https://t.me/+XJwXHTmMvUk3NTli) · [ЛС](https://t.me/Claymore0098)
