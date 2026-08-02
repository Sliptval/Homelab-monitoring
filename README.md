# Homelab Monitoring Stack

Мониторинг домашней инфраструктуры на Raspberry Pi 5.
Собирает метрики серверов, проверяет доступность сайтов снаружи
и присылает уведомления в Telegram при инцидентах.

**Статус:** в разработке 🚧

## Стек

| Компонент | Роль |
|---|---|
| Prometheus | сбор и хранение метрик, вычисление алертов |
| node_exporter | метрики хостов: CPU, RAM, диск, сеть |
| blackbox_exporter | внешние проверки HTTP/TCP/ICMP и срока SSL |
| Alertmanager | маршрутизация уведомлений в Telegram |
| Grafana | дашборды |

Всё разворачивается через Docker Compose, конфигурация версионируется в git.

## Железо

- Raspberry Pi 5, 8 GB RAM
- Ubuntu Server 24.04 LTS (aarch64)
- microSD 64 GB

## Прогресс

- [x] Подготовка ОС, установка Docker
- [ ] Prometheus + node_exporter
- [ ] Grafana и дашборды
- [ ] blackbox_exporter
- [ ] Правила алертов
- [ ] Уведомления в Telegram
