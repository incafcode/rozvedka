# Rozvedka 6.0.0 — Тестовая сборка для реверс-инжиниринга / Reverse Engineering Challenge Build

[🇷🇺 Русский](#-русский) | [🇬🇧 English](#-english)

---

## 🇷🇺 Русский

**Описание проекта и цель релиза:** Программное обеспечение **Rozvedka (версия 6.0.0)** представляет собой инструмент для автоматизированного сбора данных с картографических сервисов, анализа клиентской базы и интеграции языковых моделей по API. Данная сборка распространяется среди ограниченного круга участников в образовательных и исследовательских целях — для практики и оценки навыков реверс-инжиниринга (обратной разработки).

**Условия вознаграждения и публикация:**
- За успешный анализ защитных механизмов и выполнение условий задания предусмотрено вознаграждение в размере **1 000 долларов США ($1 000)**.
- В ближайшее время данная задача также будет официально продублирована на специализированной платформе **crackmes.one**.

### Порядок установки и подготовки среды:
1. Выполните установку базового дистрибутива `Rozvedka-Setup-6.0.0.exe`, следуя стандартным инструкциям мастера установки.
2. Запустите исполняемый сценарий `patch.bat` и дождитесь системного уведомления о завершении процесса (**«готово»**).
3. После завершения конфигурации приложение запустится автоматически. В дальнейшем запуск осуществляется через стандартный ярлык.

### Спецификация тестовой конфигурации:
- Отключена стандартная система авторизации и проверки подписки для локального тестирования.
- Активирован встроенный пользовательский интерфейс, функционирующий автономно без обращения к внешнему веб-ресурсу.
- Поисковый модуль переведен на работу с **OpenStreetMap** (использование API-ключей не требуется).
- Предусмотрена возможность подключения пользовательского ключа **Google Places** в настройках для отображения рейтингов и отзывов.
- Модули **2ГИС** и облачной синхронизации не затронуты, так как их логика обрабатывается на стороне сервера.

### Состав пакета:
- `patcher.py` — скрипт для модификации установленного пакета `app-6.0.0.asar`.
- `ready\app-6.0.0.asar` — предварительно подготовленный архив приложения (используется при отсутствии интерпретатора Python).
- `patch.bat` — управляющий сценарий, автоматически определяющий оптимальный метод применения изменений.
- `restore.bat` — сценарий для восстановления исходного состояния файлов.
- `start.bat` — файл прямого запуска приложения.

### Технические требования и примечания:
- Наличие **Python 3.8+** требуется исключительно для работы скрипта `patcher.py`. Если Python не установлен в системе, `patch.bat` автоматически применит готовую сборку из директории `ready` без необходимости установки дополнительного ПО.
- В случае обновления приложения и изменения структуры целевых файлов корректная работа сценария не гарантируется. При возникновении конфликтов используйте `restore.bat` для отката изменений.
- В состав релиза включены **исходные материалы** для детального изучения архитектуры и логики работы приложения.

> **Контактная информация автора:** [t.me/xomatroll](https://t.me)

---

## 🇬🇧 English

**Project Overview & Purpose:** **Rozvedka (version 6.0.0)** is a software solution designed for automated map data scraping, lead generation, and custom AI integration via API. This specific build has been distributed to a select group of participants for educational and research purposes—specifically to practice and evaluate reverse engineering skills.

**Bounty Terms & Publication:**
- A reward of **$1,000 USD** is offered for successfully analyzing the protection mechanisms and completing the reverse engineering challenge.
- This challenge will also be officially mirrored on **crackmes.one** in the near future.

### Deployment & Setup Instructions:
1. Run `Rozvedka-Setup-6.0.0.exe` and follow the standard installation wizard instructions.
2. Execute `patch.bat` and wait for the completion confirmation message (**"готово" / "done"**).
3. The application will launch automatically upon completion; subsequent launches can be performed via the desktop shortcut.

### Test Environment Specifications:
- Standard authentication and subscription verification checks are bypassed for local testing.
- Enables the built-in user interface to operate autonomously without external server dependencies.
- Search functionality operates via **OpenStreetMap** (no API keys required).
- Supports integration of a personal **Google Places** API key in the settings to retrieve ratings and reviews.
- **2GIS** and cloud synchronization modules remain unaffected, as their logic is processed server-side.

### Package Contents:
- `patcher.py` — script designed to modify the installed `app-6.0.0.asar` package.
- `ready\app-6.0.0.asar` — pre-configured application archive (used if Python is not installed).
- `patch.bat` — automated script that selects the appropriate configuration method.
- `restore.bat` — utility script to revert files to their original state.
- `start.bat` — direct application launch script.

### Technical Requirements & Notes:
- **Python 3.8+** is required solely for executing `patcher.py`. If Python is not installed on the host machine, `patch.bat` will automatically deploy the pre-built file from the `ready` directory without requiring additional dependencies.
- If the application updates and target file structures change, compatibility is not guaranteed. In such cases, run `restore.bat` to revert the modifications.
- **Source materials** are included in this package to facilitate a comprehensive analysis of the application's internal architecture.

> **Author Contact:** [t.me/xomatroll](https://t.me)
