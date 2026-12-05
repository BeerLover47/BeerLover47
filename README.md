# 👋 Владислав (`@BeerLover47`)

Начинающий DevOps / системный инженер. Работаю с Linux, реляционными базами данных (PostgreSQL), мониторингом и автоматизацией рутины, сейчас перехожу к Python и бэкенду.

---

## 🛠️ Стек

### Системы, скрипты и код
<p align="left">
  <a href="#"><img src="https://img.shields.io/badge/Linux-Ubuntu_24.04_LTS-1E232A?style=for-the-badge&logo=ubuntu&logoColor=E95420&labelColor=161B22" alt="Ubuntu"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Bash-5.2%2B-1E232A?style=for-the-badge&logo=gnu-bash&logoColor=4EAA25&labelColor=161B22" alt="Bash"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Python-3.12-1E232A?style=for-the-badge&logo=python&logoColor=3776AB&labelColor=161B22" alt="Python"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Git-VCS-1E232A?style=for-the-badge&logo=git&logoColor=F05032&labelColor=161B22" alt="Git"/></a>
  <a href="#"><img src="https://img.shields.io/badge/WSL2-Ubuntu-1E232A?style=for-the-badge&logo=linux&logoColor=FCC624&labelColor=161B22" alt="WSL2"/></a>
</p>

### Базы данных
<p align="left">
  <a href="#"><img src="https://img.shields.io/badge/PostgreSQL-16-1E232A?style=for-the-badge&logo=postgresql&logoColor=4169E1&labelColor=161B22" alt="PostgreSQL"/></a>
  <a href="#"><img src="https://img.shields.io/badge/SQL-ANSI_Standard-1E232A?style=for-the-badge&logo=sqlite&logoColor=00599C&labelColor=161B22" alt="SQL"/></a>
</p>

### Мониторинг и веб
<p align="left">
  <a href="#"><img src="https://img.shields.io/badge/Prometheus-v2.54%2B-1E232A?style=for-the-badge&logo=prometheus&logoColor=E6522C&labelColor=161B22" alt="Prometheus"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Grafana-v11%2B-1E232A?style=for-the-badge&logo=grafana&logoColor=F46800&labelColor=161B22" alt="Grafana"/></a>
  <a href="#"><img src="https://img.shields.io/badge/GoAccess-TUI_%26_Web-1E232A?style=for-the-badge&logo=nginx&logoColor=009639&labelColor=161B22" alt="GoAccess"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Nginx-1.24%2B-1E232A?style=for-the-badge&logo=nginx&logoColor=009639&labelColor=161B22" alt="Nginx"/></a>
</p>

---

## 📌 Проекты

### 🐘 [PostgreSQL Bootcamp & Notes](https://github.com/BeerLover47/postgresql-bootcamp)
Решения практических задач и личные шпаргалки по PostgreSQL 16 (89 SQL-скриптов и 10 конспектов):
* Все виды соединений (`INNER`, `LEFT`, `FULL`, `Self-Join`), CTE, рекурсивные запросы (`WITH RECURSIVE` на примере обхода графа).
* Изменение данных (`INSERT`/`UPDATE`/`DELETE`), генерация рядов (`generate_series`), представления (`VIEW` и `MATERIALIZED VIEW`).
* Индексы B-Tree (обычные, функциональные, составные, частичные), чтение планов выполнения (`EXPLAIN ANALYZE`).
* Агрегация (`GROUP BY`, `HAVING`), целостность данных (`CHECK`, `SEQUENCE`), транзакции, уровни изоляции и разбор дедлоков.

### 🛠️ [Bash DevOps Toolkit](https://github.com/BeerLover47/linux-system-monitor)
Набор из 9 автономных утилит системного администрирования и мониторинга на чистом Bash:
* **Работа с диском:** генератор тестовых файлов (`fallocate`), нагрузочный тест диска с контролем свободного места (порог 1 ГБ) и 3 режима очистки.
* **Логи Nginx:** генератор логов в Combined Log Format, парсинг и фильтрация на AWK, сборка отчётов в GoAccess.
* **Мониторинг:** связка Prometheus + Node Exporter + Grafana, стресс-тесты (`stress`, `iperf3`) и самописный экспортер метрик под Nginx.

### 🔋 [WattPeek](https://github.com/BeerLover47/WattPeek)
Небольшая кроссплатформенная утилита (Windows / Linux) на Rust для отслеживания заряда беспроводной периферии:
* Читает уровень заряда устройств по USB-донглам (включая работу через `hidraw` и правила `udev` в Linux).
* Умеет тихо жить в системном трее (`--tray`) и поднимать окно по повторному запуску.

---

## 🔭 Чем занимаюсь сейчас

* Прокачиваю **Python** и основы бэкенда (работа с БД, асинхронность, API).
* Дальше по плану — **Docker** и **CI/CD** пайплайны под Junior DevOps / SRE задачи.
