## Портфолио

Системный администратор: Windows/Linux-инфраструктура, сети, мониторинг
и техническая защита информации.

Администрирую Windows Server и Active Directory, Linux-серверы, сеть на MikroTik
и UserGate, виртуализацию на KVM/Libvirt. Отдельное направление — защита
информации: документы и процедуры по 152-ФЗ, СКЗИ, антивирусная защита,
резервное копирование.

Здесь выкладываю лабораторки, runbook'и и инструменты автоматизации: воспроизводимые
стенды с шагами, конфигами и разбором грабель, на которые наступил.

---

## Проекты

| Репозиторий | Что внутри | Стек |
| --- | --- | --- |
| [radar](https://github.com/SlvBz-sys/radar) | Персональная станция наблюдения: RSS/GitHub → SQLite → Obsidian, asyncio-очередь и планировщик, модули брифингов, deep-исследований, трекинга стека и учебного трека, опциональный AI-слой и SearXNG | Python 3.14, SQLite, Docker Compose, SearXNG, LLM |
| [zabbix-corp-monitoring](https://github.com/SlvBz-sys/zabbix-corp-monitoring) | Кейс внедрения Zabbix в корпоративной сети: пара десятков узлов, Windows/Linux-агенты через KSC, SNMP MikroTik, дашборды, runbook, обезличенные показатели | Zabbix, PostgreSQL, KVM/Libvirt, SNMP |
| [vipnet-admin](https://github.com/SlvBz-sys/vipnet-admin) | Администрирование ViPNet: около десятка координаторов, несколько десятков клиентов, более двух десятков площадок — ЦУС/УКЦ, ключи, деловая почта, маршрутизация, диагностика, ИБП | ViPNet, СКЗИ, Windows Server, ИБ |
| [sysadmin-experience](https://github.com/SlvBz-sys/sysadmin-experience) | Практический опыт сисадмина: зоны ответственности, разборы инцидентов, автоматизация, runbook'и, чек-листы, обезличенные проекты | Windows Server, AD, KVM/Libvirt, MikroTik, Zabbix |
| [linux-server-audit](https://github.com/SlvBz-sys/linux-server-audit) | Аудит серверов: методика read-only, обобщённые наблюдения, приоритеты исправлений, обезличенные карточки узлов | Linux, RAID, KSC, PostgreSQL, KVM |
| [windows-server-audit](https://github.com/SlvBz-sys/windows-server-audit) | Read-only аудит Windows-хостов: сборщики для базовой системы, AD/DC, Exchange, WSUS и ViPNet + Python-генератор отчётов и синтетический пример | PowerShell, Python, Windows Server, AD, Exchange, WSUS, ViPNet |
| [zabbix-monitoring-lab](https://github.com/SlvBz-sys/zabbix-monitoring-lab) | Zabbix 7.0 LTS + PostgreSQL в Docker Compose: несколько узлов, Linux-агенты, SNMP-устройство, настройка через API, установка без Docker | Zabbix, PostgreSQL, Docker Compose, Python |
| [network-lab](https://github.com/SlvBz-sys/network-lab) | Стенд «офис с филиалом» на MikroTik CHR в GNS3: VLAN и транки, NAT, firewall, DHCP/DNS, маршрутизация, бэкап конфигов, лабораторные сценарии | RouterOS, GNS3, Bash |
| [sysadmin-cheatsheets](https://github.com/SlvBz-sys/sysadmin-cheatsheets) | Рабочие шпаргалки: Linux и Ubuntu, SSH, VLAN, MikroTik, UserGate, PostgreSQL, резервное копирование, Zabbix, Active Directory, ViPNet | Linux, RouterOS, UserGate, PostgreSQL, Zabbix, AD, ViPNet |
| [docs-templates-pdn](https://github.com/SlvBz-sys/docs-templates-pdn) | Комплект обезличенных документов по 152-ФЗ: политика, согласия, приказ, модель угроз, журналы, чек-лист проверки | 152-ФЗ, ПП № 1119, приказы ФСТЭК № 21 и ФСБ № 378 |
| [zabbix-alerting-lab](https://github.com/SlvBz-sys/zabbix-alerting-lab) | Zabbix 7.0: уведомления по email через Exchange SMTP и push через self-hosted ntfy, проверки доступности сети (ICMP, DNS, HTTP/HTTPS), мониторинг UserGate UTM по SNMP, сквозная проверка и откат | Zabbix, ntfy, SNMP, UserGate, Bash |
| [ad-pki-lab](https://github.com/SlvBz-sys/ad-pki-lab) | Двухуровневый PKI на AD CS: офлайн Root CA, Issuing CA, публикация CRL/AIA по HTTP, доверие через GPO, выпуск и отзыв тестового сертификата, health-check скрипт | AD CS, Windows Server, PowerShell, PKI |
| [astra-linux-lab](https://github.com/SlvBz-sys/astra-linux-lab) | Astra Linux SE 1.8.7 на KVM/Libvirt: установка из ISO, репозитории main/extended/hotfix и обновления, апгрейд 1.7 → 1.8 через astra-console-upgrade, virsh и VNC-туннель | Astra Linux, Libvirt/KVM, virsh, Bash |
| [backup-dr-lab](https://github.com/SlvBz-sys/backup-dr-lab) | Резервное копирование и проверка восстановления: rsync-снапшоты с жёсткими ссылками, pg_dump, systemd-таймеры, RPO/RTO и runbook восстановления DC из холодного бэкапа | rsync, PostgreSQL, systemd, Bash, Libvirt |
| [network-audit](https://github.com/SlvBz-sys/network-audit) | Неинтрузивный аудит сети на Nmap: методика и границы, чек-лист находок с приоритетами, план исправлений, шаблон отчёта и безопасная обёртка с dry-run | Nmap, Bash, ИБ, отчётность |
| [obsidian-sysadmin-kit](https://github.com/SlvBz-sys/obsidian-sysadmin-kit) | Шаблоны и Bases-дашборды Obsidian для сисадмина: карточки серверов, инструкции, инциденты, планы, регламенты и `.stignore` для Syncthing | Obsidian, Bases, YAML, Syncthing |

Скриншот со стенда Zabbix — список узлов после запуска:

[![Узлы стенда в Zabbix](https://raw.githubusercontent.com/SlvBz-sys/zabbix-monitoring-lab/main/img/01-hosts.png)](https://github.com/SlvBz-sys/zabbix-monitoring-lab)

---

## Стек

- **ОС:** Windows 7/10/11, Windows Server, Ubuntu Server, Debian, Arch Linux, Alt Linux, Astra Linux
- **Службы и каталоги:** Active Directory, GPO, DNS, DHCP
- **Сети:** MikroTik RouterOS, UserGate, TP-Link, VLAN, NAT, маршрутизация, firewall
- **Виртуализация:** VMware, KVM/QEMU, Libvirt, Docker
- **Мониторинг:** Zabbix, ntfy, Prometheus + Grafana
- **Защита информации:** 152-ФЗ (ПДн), СКЗИ, ViPNet, PKI (AD CS), антивирусная защита, бэкапы
- **Автоматизация:** Bash, PowerShell, Python, systemd, rsync/Borg

---

## Как оформлены лаборатории

- `README` со схемой, адресным планом или составом стенда и пошаговой сборкой.
- Конфиги и скрипты лежат в репозитории отдельными файлами, а не цитатами в тексте.
- Раздел «Грабли» — реальные ошибки, симптом и что проверить.
- Проверка: вывод команд, API-запросы, скриншоты со стенда — не «должно работать», а «проверено, вот результат».

## Ближайшие планы

| Проект | Что дальше |
| --- | --- |
| `zabbix-corp-monitoring` | внедрить уведомления по инструкциям `zabbix-alerting-lab`, фильтрация сервисного шума Windows, обновление до 7.0.32 |
| `zabbix-monitoring-lab` | добавить ntfy и проверки доступности из `zabbix-alerting-lab`, дашборд с графиками |
| `ad-pki-lab` | прогнать инструкции на изолированном стенде, зафиксировать отклонения и дополнить скриншотами |
| `astra-linux-lab` | автоматизация установки (CIDATA/autounattend) и чек-лист приёмки ВМ |
| `network-lab` | OSPF и транзитная подсеть между R1 и R2, WireGuard до реального филиала, автотесты через RouterOS API |
| `docs-templates-pdn` | сборка `.docx` из шаблонов и карта соответствия мерам из ПП № 211 |

---

Почта: **foxexrteme229@gmail.com** · Telegram: **[@slvbez](https://t.me/slvbez)**
