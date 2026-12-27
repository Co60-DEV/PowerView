<div align="center">
  <img src="presentation/slides/presentation-01.png" alt="EKF PowerView — презентация продукта и предложение о сотрудничестве" width="100%">
  <h1>EKF PowerView</h1>
  <p>
    <b>Мониторинг, учёт и анализ качества электроэнергии для приборов EKF SM‑H, SM‑E и SM‑G33H</b><br>
    Служба Windows · встроенный веб‑интерфейс · REST API · Modbus RTU поверх TCP
  </p>
  <p>
    <img alt="Версия 1.0.5 · сборка 3101" src="https://img.shields.io/badge/%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F-1.0.5%20%C2%B7%20%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0%203101-6D5EFC?style=for-the-badge">
    <img alt="Презентация · 16 слайдов · PDF" src="https://img.shields.io/badge/%D0%BF%D1%80%D0%B5%D0%B7%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-16%20%D1%81%D0%BB%D0%B0%D0%B9%D0%B4%D0%BE%D0%B2%20%C2%B7%20PDF-2563EB?style=for-the-badge">
    <img alt="Промо-ролик · 3:42 · 1080p" src="https://img.shields.io/badge/%D0%BF%D1%80%D0%BE%D0%BC%D0%BE--%D1%80%D0%BE%D0%BB%D0%B8%D0%BA-3%3A42%20%C2%B7%201080p-DB2777?style=for-the-badge">
    <img alt="Windows 10/11 · Windows Server 2016–2025" src="https://img.shields.io/badge/%D0%9E%D0%A1-Windows%2010%2F11%20%C2%B7%20Server%202016%E2%80%932025-0078D4?style=for-the-badge&amp;logo=windows&amp;logoColor=white">
    <img alt="Modbus RTU поверх TCP" src="https://img.shields.io/badge/%D0%BF%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB-Modbus%20RTU%20%D0%BF%D0%BE%D0%B2%D0%B5%D1%80%D1%85%20TCP-0F766E?style=for-the-badge">
    <img alt="REST API · 77 методов" src="https://img.shields.io/badge/REST%20API-77%20%D0%BC%D0%B5%D1%82%D0%BE%D0%B4%D0%BE%D0%B2-7C5CFF?style=for-the-badge&amp;logo=swagger&amp;logoColor=white">
    <img alt="Интерфейс · русский · 2 темы" src="https://img.shields.io/badge/%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9%20%C2%B7%202%20%D1%82%D0%B5%D0%BC%D1%8B-334155?style=for-the-badge">
  </p>
  <p>
    <a href="#презентация"><b>Презентация</b></a> ·
    <a href="#промо-ролик"><b>Промо-ролик</b></a> ·
    <a href="#скриншоты-интерфейса"><b>Скриншоты</b></a> ·
    <a href="#возможности"><b>Возможности</b></a> ·
    <a href="#состав-репозитория"><b>Состав репозитория</b></a> ·
    <a href="#версия-и-сведения-о-разработчике"><b>Разработчик</b></a>
  </p>
</div>

---

**EKF PowerView** — служба Windows для сбора, хранения и анализа данных многофункциональных измерительных приборов EKF **SM‑H, SM‑E, SM‑G33H** по протоколу **Modbus RTU поверх TCP** (через шлюз RS‑485/Ethernet). Включает встроенный веб‑интерфейс (мониторинг, аналитика, администрирование) и REST API для внешних систем.

- Платформа: **.NET 10 (LTS)**, self‑contained сборка `win-x64` (установленный .NET на целевой машине не требуется)
- ОС: Windows 10/11, Windows Server 2016/2019/2022/2025
- Хранение: **SQLite** (WAL), один файл `powerview.db`
- Интерфейс и документация — на русском языке

| 3 модели приборов | 4 блока данных | 77 методов REST API | 8 ситуаций уведомлений |
|:---:|:---:|:---:|:---:|
| EKF SM‑H, SM‑E, SM‑G33H | основные параметры, вспомогательный блок, паспорт, качество (45 показателей + 50 гармоник × 6 каналов) | в 11 группах, Swagger и встроенный справочник | Telegram и MAX: связь, аварии, устаревание данных, триггеры, события |

## Презентация

**«EKF PowerView — презентация и предложение о сотрудничестве»** — 16 слайдов 16:9 в тёмной фирменной теме: возможности версии 1.0.5, архитектура, скриншоты реального интерфейса, ценность для EKF и варианты совместной разработки.

<p align="center">
  <a href="presentation/EKF-PowerView-Presentation.pdf" title="Открыть презентацию (PDF)"><img src="presentation/presentation-sheet.png" alt="EKF PowerView — все 16 слайдов презентации" width="100%"></a>
</p>

<p align="center">
  <a href="presentation/EKF-PowerView-Presentation.pdf"><b>📄 Открыть презентацию (PDF · 16 слайдов · 8,7 МБ)</b></a><br>
  <sub>PDF также приложен к версии 1.0.5 · <a href="https://github.com/Co60-DEV/PowerView/releases/download/v1.0.5.3101/EKF-PowerView-Presentation.pdf">прямая ссылка на скачивание</a></sub>
</p>

Ключевые слайды (нажмите на слайд, чтобы открыть его в полном размере 1280×720):

| | |
|:---:|:---:|
| <a href="presentation/slides/presentation-03.png"><img src="presentation/slides/presentation-03.png" alt="Слайд 03 — Архитектура" width="100%"></a><br>**03 · Архитектура** — от прибора до готовых решений | <a href="presentation/slides/presentation-05.png"><img src="presentation/slides/presentation-05.png" alt="Слайд 05 — Мониторинг" width="100%"></a><br>**05 · Мониторинг** — все приборы на одном экране |
| <a href="presentation/slides/presentation-06.png"><img src="presentation/slides/presentation-06.png" alt="Слайд 06 — Качество электроэнергии и энергоучёт" width="100%"></a><br>**06 · Качество и энергия** — 45 показателей, 50 гармоник × 6 каналов | <a href="presentation/slides/presentation-08.png"><img src="presentation/slides/presentation-08.png" alt="Слайд 08 — Сравнение приборов и периодов" width="100%"></a><br>**08 · Аналитика** — до 20 приборов и 12 периодов, снимки в журнале |
| <a href="presentation/slides/presentation-09.png"><img src="presentation/slides/presentation-09.png" alt="Слайд 09 — Уведомления Telegram и MAX" width="100%"></a><br>**09 · Уведомления** — Telegram и MAX, 8 ситуаций, шаблоны и журнал отправок | <a href="presentation/slides/presentation-11.png"><img src="presentation/slides/presentation-11.png" alt="Слайд 11 — REST API и документация" width="100%"></a><br>**11 · Интеграции** — 77 методов REST API в 11 группах, Swagger и встроенный справочник |
| <a href="presentation/slides/presentation-12.png"><img src="presentation/slides/presentation-12.png" alt="Слайд 12 — Установка за несколько шагов" width="100%"></a><br>**12 · Развёртывание** — фирменный установщик для Windows 10/11 и Server 2016–2025 | <a href="presentation/slides/presentation-13.png"><img src="presentation/slides/presentation-13.png" alt="Слайд 13 — Кроссплатформенность и агент сбора данных" width="100%"></a><br>**13 · Дорожная карта** — Linux‑версия и агент сбора данных: следующий этап, совместная разработка |

Все 16 слайдов в PNG — в [`presentation/slides/`](presentation/slides/).

## Промо-ролик

<p align="center">
  <a href="https://github.com/Co60-DEV/PowerView/releases/download/v1.0.5.3101/EKF-PowerView-promo-1.0.5.3101.mp4" title="Смотреть промо-ролик"><img src="video/poster.jpg" alt="EKF PowerView — промо-ролик, титульный кадр" width="100%"></a>
</p>

**3:42 · 1920×1080 · 30 кадров/с · стерео.** 19 сцен по реальному интерфейсу: архитектура, мониторинг, карточка прибора (показания, графики, качество, энергия), события, триггеры, аналитика и журнал снимков, уведомления Telegram и MAX, светлая и тёмная темы, администрирование, REST API.

<p align="center">
  <a href="https://github.com/Co60-DEV/PowerView/releases/download/v1.0.5.3101/EKF-PowerView-promo-1.0.5.3101.mp4"><b>▶ Смотреть / скачать ролик (MP4 · 3:42 · 135,6 МБ)</b></a><br>
  <sub>Текст озвучки и хронометраж — <a href="video/script.md">video/script.md</a></sub>
</p>

## Скриншоты интерфейса

Реальный веб‑интерфейс EKF PowerView в тёмной и светлой темах. Остальные снимки — в [`screenshots/`](screenshots/).

| | |
|:---:|:---:|
| <img src="screenshots/dash-dark.png" alt="Мониторинг — тёмная тема" width="100%"><br><sub><b>Мониторинг</b> · тёмная тема</sub> | <img src="screenshots/dev1-overview-light.png" alt="Карточка прибора — обзор, светлая тема" width="100%"><br><sub><b>Карточка прибора · обзор</b> · светлая тема</sub> |
| <img src="screenshots/dev1-charts-dark.png" alt="Графики параметров" width="100%"><br><sub><b>Графики параметров</b> · временные ряды</sub> | <img src="screenshots/dev1-quality-dark.png" alt="Качество электроэнергии" width="100%"><br><sub><b>Качество электроэнергии</b> · последний снимок</sub> |
| <img src="screenshots/quality-harmonics-dark.png" alt="Гармонический состав" width="100%"><br><sub><b>Гармонический состав</b> · 50 гармоник × 6 каналов</sub> | <img src="screenshots/dev3-energy-dark.png" alt="Энергоучёт по интервалам" width="100%"><br><sub><b>Энергоучёт</b> · потребление по интервалам</sub> |
| <img src="screenshots/events-light.png" alt="Журнал событий" width="100%"><br><sub><b>Журнал событий</b> · светлая тема</sub> | <img src="screenshots/triggers-dark.png" alt="Триггеры и внешние вызовы" width="100%"><br><sub><b>Триггеры</b> · условия, webhook и журнал вызовов</sub> |
| <img src="screenshots/analytics-compare-dark.png" alt="Сравнение приборов и периодов" width="100%"><br><sub><b>Сравнение данных</b> · приборы × периоды</sub> | <img src="screenshots/analytics-journal-open-dark.png" alt="Журнал аналитики" width="100%"><br><sub><b>Журнал аналитики</b> · сохранённые снимки</sub> |
| <img src="screenshots/bots-scenarios-light.png" alt="Сценарии уведомлений" width="100%"><br><sub><b>Сценарии уведомлений</b> · Telegram и MAX</sub> | <img src="screenshots/api-light.png" alt="Встроенный справочник REST API" width="100%"><br><sub><b>REST API</b> · встроенный справочник</sub> |
| <img src="screenshots/admin-about-tab-dark.png" alt="О программе — тёмная тема" width="100%"><br><sub><b>О программе</b> · тёмная тема</sub> | <img src="screenshots/admin-about-tab-light.png" alt="О программе — светлая тема" width="100%"><br><sub><b>О программе</b> · светлая тема</sub> |

## Возможности

| Раздел | Что умеет |
|---|---|
| Сбор данных | Периодический опрос приборов SM‑H, SM‑E и SM‑G33H по Modbus RTU поверх TCP (через шлюз RS‑485/Ethernet): основные параметры (напряжения, токи, мощности, PF, частота, накопительные счётчики энергии), вспомогательный блок (аварии, реле, дискретные входы, время прибора), паспорт прибора (модель и ПО, настройки, уставки, служебные записи, счётчики событий) и качество электроэнергии (углы, симметричные составляющие, небаланс, отклонения, THD, 50 гармоник × 6 каналов) |
| Хранение | Локальная база SQLite: выборки, снимки качества, события, пользователи, токены, аудит, триггеры, журнал аналитики, боты и журнал уведомлений. Автоочистка по срокам хранения, резервные копии по расписанию и вручную |
| Мониторинг | Панель со всеми приборами: связь, напряжения и токи, мощность, энергия, аварии, сводка качества; автообновление (3/5/10/30 с) и пауза. Карточка прибора: обзор, графики за период, качество, энергия, события, паспорт |
| Триггеры | Настраиваемые правила по данным приборов (параметры, качество, аварии, связь, давность данных) с удержанием, повтором, паузой и уведомлением о восстановлении. При срабатывании — вызов внешнего URL (webhook, GET/POST/PUT), тестовый вызов и журнал всех вызовов |
| Уведомления | Подключение ботов Telegram и MAX, 8 ситуаций (прибор не в сети / снова в сети, аварии появились / сняты, данные устарели, триггер сработал / восстановился, новое событие журнала), сценарии с фильтрами, шаблоны с подстановками и предпросмотром, тестовая отправка и журнал отправок |
| Аналитика | Сравнение до 20 приборов и 12 периодов (до 24 серий, 100 параметров, период до 366 дней): таблицы статистики, графики, экспорт CSV. Журнал аналитики — сохранённые снимки вручную и по расписанию, с поиском, фильтрами и повторным открытием |
| Интерфейс | Две темы — тёмная и светлая — с плавным переключением, адаптивная вёрстка, автообновление, встроенный справочник REST API (77 методов) с поиском и примерами, роли admin / operator / viewer, журнал аудита |
| Безопасность | Пароли — PBKDF2‑SHA256, API‑токены хранятся как SHA‑256 хеш, токены ботов маскируются в API и журналах, принудительная смена начального пароля, разграничение прав, журнал аудита |

## Состав репозитория

```
README.md
presentation/
  EKF-PowerView-Presentation.pdf   — презентация, 16 слайдов 16:9 (PDF, 8,7 МБ)
  presentation-sheet.png           — контактный лист всех 16 слайдов
  slides/
    presentation-01.png … presentation-16.png — слайды в PNG (1280×720)
screenshots/                       — 19 снимков веб‑интерфейса (1440×900)
video/
  poster.jpg                       — постер промо‑ролика (1920×1080)
  script.md                        — сценарий, хронометраж и текст озвучки ролика
```

Промо‑ролик `EKF-PowerView-promo-1.0.5.3101.mp4` (3:42, 1920×1080, 135,6 МБ) приложен к версии **1.0.5 (сборка 3101)** — [скачать](https://github.com/Co60-DEV/PowerView/releases/download/v1.0.5.3101/EKF-PowerView-promo-1.0.5.3101.mp4).

В репозитории размещены только материалы о продукте: презентация, промо‑ролик, скриншоты и описание. Исходный код и установщик не публикуются.

## Версия и сведения о разработчике

- Версия: **1.0.5**, сборка **3101**
- ОС: Windows 10/11, Windows Server 2016/2019/2022/2025 (x64)
- Интерфейс и документация — на русском языке

### Что реализовано, а что — следующий этап

| Направление | Статус |
|---|---|
| Windows 10/11, Windows Server 2016–2025, Modbus RTU поверх TCP через шлюзы RS‑485/Ethernet | **Реализовано** в версии 1.0.5 |
| Linux‑версия сервера (systemd / Docker) | Предлагаем совместно — следующий этап |
| Агент сбора данных для удалённых объектов (Windows/Linux, COM‑порты RS‑485, Modbus RTU, локальная буферизация, передача по HTTPS) | Предлагаем совместно — следующий этап |
| Новые приборы и карты регистров EKF | Предлагаем совместно — по мере выхода моделей |

---

<div align="center">
  <p>
    <b>EKF PowerView</b> · версия 1.0.5 · сборка 3101<br>
    Разработчик — Николай Николаевич К. (Cobalt60)<br>
    <a href="https://www.co60.ru">www.co60.ru</a> · <a href="mailto:hello@co60.ru">hello@co60.ru</a> · <a href="https://github.com/Co60-DEV">github.com/Co60-DEV</a>
  </p>
  <p><sub>© 2026 · защищено авторским правом</sub></p>
</div>
