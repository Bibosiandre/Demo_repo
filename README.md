# Demo_repo
Это репозиторий для демонстрации действующих и внедренных продуктов

This is a repository for showcasing active and deployed products.
## Face Attendance
Face Attendance — это система учёта присутствия сотрудников по IP-камерам.
Программа подключается к RTSP-потоку камеры, находит лица, распознаёт сотрудников, ведёт сессии присутствия по зонам, показывает данные на дашборде, формирует Excel-отчёты и отправляет суточные отчёты в Telegram.
<details>
  <summary><b>Основные возможности системы</b></summary>
  <ul>
    <li><b>Управление базой:</b> Добавление сотрудников и их фотографий с автоматическим созданием эмбеддингов лиц.</li>
    <li><b>Работа с видео:</b> Подключение камер по RTSP с поддержкой отдельного substream для лёгкого Live-просмотра.</li>
    <li><b>Мониторинг:</b> Live-аналитика в реальном времени с отображением рамок (bounding boxes), зон ROI и имён.</li>
    <li><b>Тайм-трекинг:</b> Автоматический учёт времени присутствия сотрудников на рабочем месте и интеллектуальное объединение коротких сессий.</li>
    <li><b>Аналитика:</b> Интерактивный дашборд с текущим присутствием сотрудников в режиме онлайн.</li>
    <li><b>Отчётность:</b> Формирование отчётов за день, неделю или кастомный период с возможностью выгрузки в Excel.</li>
    <li><b>Уведомления:</b> Telegram-бот с доступом по access-code и ежедневной автоматической отправкой отчётов в 22:00.</li>
    <li><b>Интерфейс:</b> Современный UI с полноценной поддержкой светлой и тёмной тем оформления.</li>
    <li><b>Безопасность:</b> Разграничение прав доступа с помощью ролей пользователей (admin и operator).</li>
  </ul>
</details>

<details>
  <summary>🌐 EN</summary>
  Face Attendance is an employee attendance tracking system based on IP cameras.
The software connects to the camera's RTSP stream, detects faces, recognizes employees, tracks attendance sessions by zone, displays data on a dashboard, generates Excel reports, and sends daily reports via Telegram.
  <details>
<summary><b>System Features</b></summary>
<ul>
<li><b>Database Management:</b> Add employees and their photos with automatic facial embedding generation.</li>
<li><b>Video Handling:</b> RTSP camera connectivity with support for a dedicated substream for smooth live viewing.</li>
<li><b>Monitoring:</b> Real-time live analytics displaying bounding boxes, ROI zones, and names.</li>
<li><b>Time Tracking:</b> Automatic tracking of employee workplace presence and intelligent merging of short sessions.</li>
<li><b>Analytics:</b> Interactive dashboard showing current employee presence in real time.</li>
<li><b>Reporting:</b> Report generation for daily, weekly, or custom periods with Excel export capabilities.</li>
<li><b>Notifications:</b> Telegram bot with access-code authentication and automated daily report delivery at 10:00 PM.</li>
<li><b>Interface:</b> Modern UI with full support for light and dark themes.</li>
<li><b>Security:</b> Access control based on user roles (admin and operator).</li>
</ul>
</details>
</details>

![](https://github.com/Bibosiandre/Demo_repo/blob/main/chrome_WPgiRqOg04.gif)
<h3>🛠️ Стек технологий и архитектура/Technology Stack and Architecture</h3>

<details>
  <summary>📰 <b>Веб-архитектура</b></summary>
  <ul>
    <li><b>Backend:</b> FastAPI, Uvicorn</li>
    <li><b>База данных:</b> PostgreSQL</li>
    <li><b>ORM:</b> SQLAlchemy</li>
    <li><b>Авторизация:</b> JWT (cookie), роли admin/operator</li>
  </ul>
</details>

<details>
  <summary>💻 <b>Интерфейс</b></summary>
  <ul>
    <li><b>Технологии:</b> Jinja2 templates, HTML, CSS, Vanilla JavaScript</li>
  </ul>
</details>

<details>
  <summary>👁️ <b>Компьютерное зрение и видеоаналитика</b></summary>
  <ul>
    <li><b>Базовые библиотеки:</b> PyTorch, OpenCV, NumPy</li>
    <li><b>Детекция лиц:</b> RetinaFace ResNet50</li>
    <li><b>Распознавание лиц:</b> ArcFace ResNet100 / iresnet100</li>
    <li><b>Трекинг:</b> IOU-based FaceTracker</li>
    <li><b>Видеопоток:</b> PyAV / FFmpeg (RTSP)</li>
  </ul>
</details>

<details>
  <summary>🤖 <b>Интеграция с Telegram и отчёты</b></summary>
  <ul>
    <li><b>Telegram:</b> Telegram Bot API, access-code подписка, ежедневная отправка отчётов</li>
    <li><b>Proxy для Telegram:</b> Xray-core, локальный SOCKS5 proxy</li>
    <li><b>Отчёты:</b> openpyxl, Excel</li>
  </ul>
</details>

<details>
  <summary>🖥️ <b>Окружение и аппаратные требования</b></summary>
  <ul>
    <li><b>ОС:</b> Windows</li>
    <li><b>GPU:</b> CUDA, NVIDIA RTX</li>
  </ul>
</details>



# NAS_BACKUP

NAS Backup — это система автоматического резервного копирования данных с NAS в ЦОД

Система регулярно проверяет сетевые каталоги, копирует только новые и изменённые файлы, выполняет SHA-256 проверку целостности, периодически проводит полный аудит всего массива, отслеживает зависшие процессы и отображает текущее состояние резервного копирования через веб-панель.

<details> <summary><b>Основные возможности системы</b></summary> <ul> <li><b>Инкрементальное копирование:</b> Автоматическое сравнение данных на NAS и локальном хранилище с копированием только новых и изменённых файлов.</li> <li><b>Контроль целостности:</b> SHA-256 проверка каждого реально скопированного файла с автоматической повторной попыткой при несовпадении хэшей.</li> <li><b>Полный аудит:</b> Периодическая полная проверка всех файлов источника и резервной копии с возможностью автоматического восстановления отсутствующих или повреждённых данных.</li> <li><b>Защита от удаления:</b> Удаление файла на NAS по умолчанию не приводит к удалению его резервной копии.</li> <li><b>Автоматизация:</b> Запуск инкрементального резервного копирования через Windows Task Scheduler без необходимости постоянно запущенного приложения.</li> <li><b>Отказоустойчивость:</b> Watchdog контролирует зависшие процессы, длительное отсутствие активности и аварийно завершённые Full Audit операции.</li> <li><b>Защита от конфликтов:</b> Межпроцессные блокировки предотвращают одновременную работу конфликтующих Incremental и Full Audit операций.</li> <li><b>Мониторинг:</b> Веб-панель отображает состояние системы, историю запусков, последние изменения, ошибки и прогресс полного аудита.</li> <li><b>Логирование:</b> Подробные локальные логи с автоматической очисткой устаревших записей.</li> <li><b>Сетевая работа:</b> Доступ к NAS через SMB/UNC с обработкой временной недоступности сети и повторными попытками выполнения операций.</li> </ul> </details>


<details> <summary>🌐 EN</summary>

NAS Backup is an automated data backup system for NAS devices in data centers.

The system periodically scans network directories, copies only new or modified files, verifies copied data using SHA-256, performs scheduled full integrity audits, monitors stalled processes, and provides backup status through a lightweight web dashboard.

<details> <summary><b>System Features</b></summary> <ul> <li><b>Incremental Backup:</b> Automatic comparison between NAS data and local storage with copying of only new or modified files.</li> <li><b>Integrity Verification:</b> SHA-256 verification of every copied file with automatic retry when hashes do not match.</li> <li><b>Full Audit:</b> Scheduled complete verification of source and backup files with optional automatic repair of missing or corrupted data.</li> <li><b>Deletion Protection:</b> Files deleted from the NAS are not removed from the backup by default.</li> <li><b>Automation:</b> Incremental backups are executed automatically through Windows Task Scheduler without requiring a continuously running application.</li> <li><b>Fault Tolerance:</b> A dedicated watchdog detects stalled processes, missing activity, and interrupted Full Audit operations.</li> <li><b>Concurrency Protection:</b> Inter-process locking prevents conflicting Incremental and Full Audit operations from running simultaneously.</li> <li><b>Monitoring:</b> A web dashboard displays system status, execution history, recent file changes, errors, and Full Audit progress.</li> <li><b>Logging:</b> Detailed local logging with automatic cleanup of outdated log files.</li> <li><b>Network Handling:</b> NAS access through SMB/UNC paths with retry mechanisms for temporary network failures.</li> </ul> </details> </details> <h3> 

  ![](https://github.com/Bibosiandre/Demo_repo/blob/main/1.jpg)
  
🛠️ Стек технологий и архитектура/Technology Stack and Architecture</h3> <details> <summary>💾 <b>Резервное копирование и контроль данных</b></summary> <ul> <li><b>Основная логика:</b> PowerShell</li> <li><b>Копирование и сравнение:</b> Robocopy</li> <li><b>Проверка целостности:</b> SHA-256</li> <li><b>Тип резервного копирования:</b> Incremental backup + periodic Full Audit</li> </ul> </details> <details> <summary>🌐 <b>Сетевая архитектура</b></summary> <ul> <li><b>Протокол:</b> SMB</li> <li><b>Доступ к NAS:</b> UNC paths</li> <li><b>Сетевые учётные данные:</b> Windows Credential Manager</li> <li><b>Обработка ошибок:</b> Retry-механизмы и контроль доступности NAS</li> </ul> </details> <details> <summary>⚙️ <b>Автоматизация и отказоустойчивость</b></summary> <ul> <li><b>Планировщик:</b> Windows Task Scheduler</li> <li><b>Incremental Backup:</b> автоматический запуск по расписанию</li> <li><b>Full Audit:</b> автоматический полный аудит раз в два месяца</li> <li><b>Watchdog:</b> контроль зависших и аварийно завершённых процессов</li> <li><b>Concurrency Control:</b> межпроцессные lock-механизмы</li> <li><b>Recovery:</b> автоматическое восстановление состояния после сетевых ошибок и аварийного завершения процессов</li> </ul> </details> <details> <summary>💻 <b>Веб-интерфейс и мониторинг</b></summary> <ul> <li><b>Веб-сервер:</b> IIS Static Content</li> <li><b>Интерфейс:</b> HTML, CSS, Vanilla JavaScript</li> <li><b>Хранение состояния:</b> JSON</li> <li><b>Мониторинг:</b> состояние резервного копирования, история запусков, последние изменения, ошибки и Full Audit progress</li> <li><b>Авторизация:</b> IIS Authentication / Windows users</li> </ul> </details> <details> <summary>📝 <b>Логи и служебные данные</b></summary> <ul> <li><b>Логи:</b> локальные текстовые журналы</li> <li><b>История:</b> JSON-файлы состояния и истории запусков</li> <li><b>Очистка:</b> автоматическое удаление устаревших логов</li> <li><b>Диагностика:</b> отдельные диагностические данные для Robocopy, Full Audit и Watchdog</li> </ul> </details> <details> <summary>🖥️ <b>Окружение</b></summary> <ul> <li><b>ОС:</b> Windows Server 2022</li> <li><b>Хранилище источника:</b> NAS / SMB shares</li> <li><b>Локальное хранилище:</b> NTFS-диски Windows Server</li> <li><b>Дополнительные сервисы:</b> не требуется отдельная БД, Docker, Node.js, Python или ASP.NET backend</li> </ul> </details>

