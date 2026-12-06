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


# UNIVERSAL_IP_CAMERA_VIEWER

Universal IP Camera Viewer — это универсальное Windows-приложение для просмотра и диагностики IP-камер различных производителей без использования VLC, специализированного ПО производителей и устаревших браузерных плагинов.

Программа позволяет подключиться к камере по IP-адресу, автоматически определить доступные видеопотоки, выполнить авторизацию и вывести изображение. Поддерживается работа как с современными, так и с устаревшими камерами, использующими стандартные сетевые протоколы.

Основной приоритет — **ActiveCam, TRASSIR, Hikvision, HiWatch и AXIS**, однако архитектура предусматривает подключение камер других производителей. Приложение ориентировано на системных администраторов, инженеров и специалистов по обслуживанию систем видеонаблюдения на промышленных предприятиях.

<details>
<summary><b>Основные возможности программы</b></summary>
<ul>
<li><b>Автоматическое подключение:</b> Поиск доступных видеопотоков по IP-адресу камеры без необходимости заранее знать производителя, модель или URL потока.</li>
<li><b>Мультивендорность:</b> Поддержка стандартных протоколов и шаблонов подключения для ActiveCam, TRASSIR, Hikvision, AXIS, Dahua, Uniview, Reolink, Hanwha, Bosch, Vivotek и других производителей.</li>
<li><b>Обнаружение потоков:</b> Автоматическая проверка RTSP, ONVIF, HTTP/HTTPS, MJPEG и JPEG, основных и дополнительных видеопотоков.</li>
<li><b>Совместимость со старыми камерами:</b> Получение изображения напрямую через сетевые протоколы без необходимости использовать Internet Explorer, ActiveX или Adobe Flash Player.</li>
<li><b>Современная авторизация:</b> Поддержка Basic и Digest Authentication, включая MD5 и SHA-256 для совместимости с современными прошивками Hikvision.</li>
<li><b>Защита от блокировки:</b> Ограничение повторных попыток авторизации, остановка поиска при отказе доступа и предотвращение бесконечных переподключений с неверными учётными данными.</li>
<li><b>Поиск по подсетям:</b> Сканирование заданного диапазона IPv4 с поддержкой CIDR и маски сети, в том числе через маршрутизируемые VLAN.</li>
<li><b>Обнаружение ONVIF:</b> Автоматический поиск ONVIF-устройств в локальном сетевом сегменте через WS-Discovery.</li>
<li><b>Каталог камер:</b> Сохранение найденных камер, IP-адресов, пользовательских названий и индивидуальных параметров подключения.</li>
<li><b>Хранение учётных данных:</b> Возможность сохранения логина и пароля отдельной камеры с защитой через Windows DPAPI.</li>
<li><b>Импорт и экспорт:</b> Перенос каталога камер между компьютерами через JSON с пропуском уже существующих IP-адресов и возможностью защищённого экспорта паролей.</li>
<li><b>Просмотр видео:</b> Декодирование сетевых видеопотоков через FFmpeg/PyAV без установленного VLC.</li>
<li><b>Работа с изображением:</b> Полноэкранный просмотр, сохранение кадров в PNG и переключение между доступными потоками.</li>
<li><b>Веб-интерфейс:</b> Открытие страницы управления камерой во внешнем браузере.</li>
<li><b>Отказоустойчивость:</b> Контроль сетевых ошибок, тайм-аутов, состояния потоков и завершения рабочих потоков приложения.</li>
<li><b>Диагностика:</b> Журнал обнаружения устройств, попыток подключения, ошибок авторизации и состояния видеопотоков.</li>
<li><b>Интерфейс:</b> Графическое окно со скруглёнными элементами, тёмной и светлой темами, скрываемыми дополнительными настройками и встроенной справкой.</li>
<li><b>Автономность:</b> Возможность сборки приложения в единый Windows EXE без необходимости устанавливать Python или VLC на целевой компьютер.</li>
</ul>
</details>

<details>
<summary>🌐 EN</summary>

Universal IP Camera Viewer is a Windows desktop application designed for viewing and diagnosing IP cameras from different manufacturers and device generations without VLC, vendor-specific software, or deprecated browser plugins.

The application automatically discovers available video streams by IP address, handles camera authentication, and displays live video using FFmpeg-based decoding.

Its primary focus is compatibility with **ActiveCam, TRASSIR, Hikvision, HiWatch, and AXIS**, while supporting additional camera vendors through standard network protocols.

The application is intended for system administrators, network engineers, security system technicians, and industrial IT environments.

<details>
<summary><b>Application Features</b></summary>
<ul>
<li><b>Automatic Connection:</b> Discover available video streams using only the camera IP address without requiring the exact vendor, model, or stream URL.</li>
<li><b>Multi-Vendor Support:</b> Common stream profiles for ActiveCam, TRASSIR, Hikvision, AXIS, Dahua, Uniview, Reolink, Hanwha, Bosch, Vivotek, and other vendors.</li>
<li><b>Stream Discovery:</b> Automatic detection of RTSP, ONVIF, HTTP/HTTPS, MJPEG, JPEG, and primary or secondary video streams.</li>
<li><b>Legacy Camera Compatibility:</b> Direct video access through supported network protocols without relying on Internet Explorer, ActiveX, or Adobe Flash Player.</li>
<li><b>Authentication:</b> Basic and Digest authentication, including MD5 and SHA-256 compatibility for newer Hikvision firmware.</li>
<li><b>Account Lockout Protection:</b> Controlled authentication attempts, immediate stopping on rejected credentials, and prevention of endless authentication retries.</li>
<li><b>Subnet Scanning:</b> Scan custom IPv4 subnets and CIDR ranges, including reachable cameras in routed VLANs.</li>
<li><b>ONVIF Discovery:</b> Local network camera discovery using WS-Discovery.</li>
<li><b>Camera Catalog:</b> Save camera IP addresses, custom names, authentication settings, and connection parameters.</li>
<li><b>Secure Credentials:</b> Optional per-camera credential storage protected with Windows DPAPI.</li>
<li><b>Import and Export:</b> JSON-based camera catalog transfer with IP duplicate detection and optional encrypted credential export.</li>
<li><b>Video Playback:</b> FFmpeg/PyAV-based video decoding without an external VLC installation.</li>
<li><b>Image Tools:</b> Fullscreen viewing, PNG snapshots, and selection of discovered video streams.</li>
<li><b>Web Access:</b> Open camera configuration pages using the system web browser.</li>
<li><b>Fault Tolerance:</b> Network timeout handling, connection state management, and controlled background worker shutdown.</li>
<li><b>Diagnostics:</b> Connection logs, authentication errors, stream discovery results, and video playback status.</li>
<li><b>Desktop UI:</b> Rounded interface elements, dark/light themes, collapsible advanced settings, and integrated help.</li>
<li><b>Standalone Deployment:</b> Build a single Windows EXE with bundled Python and multimedia dependencies.</li>
</ul>
</details>
</details>

![](https://github.com/Bibosiandre/Univeral_IP_camera_viewer/blob/main/demo/4.JPG)

<h3>🛠️ Стек технологий и архитектура / Technology Stack and Architecture</h3>

<details>
<summary>🎥 <b>Видеопотоки и декодирование</b></summary>
<ul>
<li><b>Основной видеодвижок:</b> FFmpeg / PyAV</li>
<li><b>Видеопротоколы:</b> RTSP, RTP, HTTP/HTTPS, MJPEG</li>
<li><b>Обнаружение потоков:</b> ONVIF Media Services</li>
<li><b>Видеокодеки:</b> H.264, H.265/HEVC, MJPEG и другие кодеки, доступные в FFmpeg</li>
<li><b>Транспорт:</b> RTSP over TCP / UDP, поддерживаемые варианты HTTP-туннелирования</li>
<li><b>Обработка изображения:</b> QImage, QPixmap</li>
<li><b>Зависимости:</b> Не требуется внешний VLC</li>
</ul>
</details>

<details>
<summary>🌐 <b>Сетевая архитектура</b></summary>
<ul>
<li><b>Основная логика:</b> Python 3.12</li>
<li><b>Сетевые библиотеки:</b> Socket, Requests</li>
<li><b>Обнаружение камер:</b> ONVIF, WS-Discovery</li>
<li><b>Обмен данными:</b> SOAP/XML, HTTP/HTTPS, RTSP</li>
<li><b>Сканирование сети:</b> IPv4, CIDR, проверка доступных портов</li>
<li><b>Работа с VLAN:</b> Подключение к доступным маршрутизируемым подсетям</li>
<li><b>Альтернативные подключения:</b> Проверка типовых портов и URL видеопотоков разных производителей</li>
<li><b>Обработка ошибок:</b> Тайм-ауты, контролируемые повторные попытки, диагностика недоступных устройств</li>
</ul>
</details>

<details>
<summary>🔐 <b>Авторизация и безопасность</b></summary>
<ul>
<li><b>Методы авторизации:</b> HTTP Basic, Digest MD5/SHA-256, RTSP Digest</li>
<li><b>Запрос учётных данных:</b> Отдельное диалоговое окно при необходимости авторизации</li>
<li><b>Хранение паролей:</b> Windows DPAPI</li>
<li><b>Экспорт учётных данных:</b> AES-256-GCM</li>
<li><b>Формирование ключей:</b> PBKDF2-SHA256</li>
<li><b>Защита Hikvision:</b> Ограничение неудачных попыток входа и остановка повторных подключений при ошибках авторизации</li>
<li><b>Изоляция данных:</b> Индивидуальные учётные данные для каждой сохранённой камеры</li>
<li><b>Логирование:</b> Исключение открытого вывода паролей в диагностических сообщениях</li>
</ul>
</details>

<details>
<summary>⚙️ <b>Автоматизация и отказоустойчивость</b></summary>
<ul>
<li><b>Автопоиск:</b> Поэтапная проверка типовых потоков и ONVIF-профилей</li>
<li><b>Фоновые операции:</b> QThread, Python threading</li>
<li><b>Network Timeout:</b> Ограничение времени ожидания сетевых запросов</li>
<li><b>Connection Management:</b> Управление состоянием подключений и предотвращение наложения видеосессий</li>
<li><b>Authentication Safety:</b> Прекращение повторных запросов при отклонении учётных данных</li>
<li><b>Recovery:</b> Контролируемое восстановление соединений после сетевых ошибок</li>
<li><b>Graceful Shutdown:</b> Завершение видеопотоков и сетевых рабочих процессов при закрытии приложения</li>
<li><b>Diagnostics:</b> Отслеживание ошибок RTSP, ONVIF, HTTP и видеодекодирования</li>
</ul>
</details>

<details>
<summary>💻 <b>Графический интерфейс</b></summary>
<ul>
<li><b>GUI Framework:</b> PySide6 / Qt 6</li>
<li><b>Основной экран:</b> IP-адрес, подключение, найденные видеопотоки и изображение</li>
<li><b>Поиск по подсети:</b> Отдельная вкладка сканирования сети и обнаружения камер</li>
<li><b>Каталог камер:</b> Список сохранённых устройств с названиями и параметрами подключения</li>
<li><b>Авторизация:</b> Диалог ввода логина и пароля с возможностью сохранения</li>
<li><b>Дополнительные настройки:</b> Ручной URL потока, порты, транспорт RTSP и параметры подключения</li>
<li><b>Просмотр:</b> Видеоплеер, переключение потоков, сохранение снимков и полноэкранный режим</li>
<li><b>Веб-интерфейс:</b> Открытие камеры через системный браузер</li>
<li><b>Темы оформления:</b> Dark / Light</li>
<li><b>Справка:</b> Встроенная инструкция по работе с программой</li>
</ul>
</details>

<details>
<summary>💾 <b>Хранение данных и импорт/экспорт</b></summary>
<ul>
<li><b>База данных:</b> Не используется</li>
<li><b>Локальное хранилище:</b> JSON</li>
<li><b>Каталог:</b> Названия камер, IP-адреса и сохранённые параметры подключения</li>
<li><b>Сохранение паролей:</b> Шифрование с использованием Windows DPAPI</li>
<li><b>Импорт:</b> JSON-файлы с автоматическим пропуском существующих IP-адресов</li>
<li><b>Экспорт:</b> Передача каталога другим пользователям с возможностью шифрования учётных данных</li>
<li><b>Изображения:</b> Сохранение отдельных кадров в формате PNG</li>
<li><b>Диагностика:</b> Журнал событий и ошибок подключения</li>
</ul>
</details>

<details>
<summary>🧪 <b>Тестирование и диагностика</b></summary>
<ul>
<li><b>Тестовый фреймворк:</b> pytest</li>
<li><b>Сетевые тесты:</b> Проверка обработки RTSP, HTTP и ONVIF-запросов</li>
<li><b>Авторизация:</b> Тестирование Basic/Digest и RTSP SHA-256</li>
<li><b>Безопасность:</b> Проверка ограничений повторных попыток авторизации</li>
<li><b>Каталог:</b> Проверка сохранения камер, импорта JSON и обработки дубликатов</li>
<li><b>Сканирование:</b> Проверка расчёта подсетей и обработки сетевых ответов</li>
<li><b>Видеомодуль:</b> Проверка обработки кадров и ошибок подключения</li>
<li><b>Диагностика:</b> Отслеживание ошибок без раскрытия учётных данных</li>
</ul>
</details>

<details>
<summary>🖥️ <b>Окружение и развёртывание</b></summary>
<ul>
<li><b>ОС:</b> Windows 10/11 x64</li>
<li><b>Язык разработки:</b> Python 3.12</li>
<li><b>IDE:</b> PyCharm</li>
<li><b>Сборщик:</b> PyInstaller</li>
<li><b>Формат приложения:</b> Standalone Windows EXE</li>
<li><b>Оборудование:</b> IP-камеры с поддерживаемыми сетевыми потоками</li>
<li><b>Сетевые требования:</b> IP-доступность камер и разрешённые сетевые порты</li>
<li><b>Дополнительные сервисы:</b> Не требуется отдельная база данных, Docker, Node.js или VLC</li>
<li><b>Локальные зависимости:</b> Python, Qt и компоненты FFmpeg/PyAV включаются при сборке EXE</li>
</ul>
</details>

<details>
<summary>⚠️ <b>Ограничения совместимости</b></summary>
<ul>
<li>Программа не эмулирует ActiveX и Flash, а получает изображение через доступные сетевые протоколы.</li>
<li>Камеры, использующие исключительно закрытые протоколы, могут требовать дополнительных адаптеров или SDK производителя.</li>
<li>Сканирование других VLAN требует настроенной маршрутизации и разрешённого сетевого доступа.</li>
<li>Поддержка конкретных моделей и прошивок зависит от их протоколов, способов авторизации и видеокодеков.</li>
<li>Автоматизированные тесты не заменяют проверки на физических камерах и в реальной сети предприятия.</li>
</ul>
</details>

