<p align="center">
  <img src="logo.png" alt="STORM AUTO FORMAT" width="128" height="128"/>
</p>

<h1 align="center">STORM AUTO FORMAT</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_x64-3b82f6?style=for-the-badge" alt="Платформа Windows x64"/>
  <img src="https://img.shields.io/badge/%D0%A1%D1%82%D0%B5%D0%BA-C%23_%2F_.NET_8-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Стек C# / .NET 8"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-WPF_%2F_NotifyIcon-06b6d4?style=for-the-badge" alt="Интерфейс WPF / NotifyIcon"/>
  <img src="https://img.shields.io/badge/%D0%9A%D0%BE%D0%BD%D0%B2%D0%B5%D1%80%D1%82%D0%B0%D1%86%D0%B8%D1%8F-GSheet_--%3E_XLSX-10b981?style=for-the-badge" alt="Конвертация GSheet -> XLSX"/>
  <img src="https://img.shields.io/badge/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-100%25_OpenXML-f59e0b?style=for-the-badge" alt="Форматирование 100% OpenXML"/>
  <img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC_%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D0%A4%D0%BE%D0%BD_%2F_%D0%A0%D0%B0%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-ec4899?style=for-the-badge" alt="Режим работы Фон / Расписание"/>
</p>

## Описание

**STORM AUTO FORMAT** - десктопное приложение для Windows, предназначенное для автоматической фоновой конвертации и экспорта Google Таблиц (локальных файлов `.gsheet` и прямых веб-ссылок Google Sheets) в полноценный формат Microsoft Excel (`.xlsx`) со 100% сохранением исходного визуального оформления, шрифтов, цветов ячеек, формул, границ, числовых форматов и объединенных диапазонов. Программа спроектирована для непрерывной фоновой работы в системном трее Windows, поддерживает гибкое расписание выгрузки по интервалам или точным часам суток, автозапуск при входе в систему и безопасную атомарную перезапись целевых файлов без блокировок и сбоев.

## Происхождение и форки

Оригинальная архитектурная разработка на базе платформы Microsoft .NET 8 (WPF), системных интерфейсов Windows Shell / System Tray NotifyIcon, Win32 DWM (Desktop Window Manager) и серверного движка экспорта Google Sheets API. Проект собран как самодостаточное однофайловое приложение `StormAutoFormat` для архитектуры `win-x64` с поддержкой темной системной рамки окна и фоновой автономной работы.

## Описание технологического стека

- **Язык и платформа**: C# 12 на базе Microsoft .NET 8 Windows Desktop SDK (`net8.0-windows`, `win-x64`).
- **Графический интерфейс**: Windows Presentation Foundation (WPF), разметка XAML, темная современная тема UI и аппаратно-ускоренный рендеринг DWM.
- **Системные API Windows**: интеграция системного трея через Windows Forms NotifyIcon, управление автозапуском через Win32 Registry API (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`), темный заголовок окна через DWM API (`Immersive Dark Mode`) и контроль единственного экземпляра через `Mutex` и `EventWaitHandle`.
- **Сеть, парсинг и экспорт**: `System.Net.Http.HttpClient` с поддержкой сжатия GZip/Deflate, потоковый экспорт Google Sheets в формат OpenXML `.xlsx` и разбор метаданных `.gsheet` средствами `System.Text.Json`.

## Ключевые возможности

- **100% сохранение форматирования**: прямой потоковый экспорт через серверный движок Google Spreadsheets в OpenXML `.xlsx` точно переносит стили, шрифты, заливки, границы, выравнивание, формулы, числовые форматы и многостраничную структуру.
- **Поддержка файлов .gsheet и прямых ссылок**: автоматическое извлечение идентификатора `doc_id` как из локальных JSON-файлов `.gsheet` (Google Drive Desktop), так и из веб-ссылок любого формата (`/d/{id}/edit`, `?id={id}`).
- **Два режима автоматической выгрузки**: регулярное обновление по настраиваемому интервалу в минутах (1, 5, 15, 30, 60 мин или произвольное значение) либо ежедневная выгрузка строго по заданным часам суток через запятую (например, `09:00, 14:00, 18:00`).
- **Системный трей и обратный отсчет**: сворачивание в область уведомлений Windows через NotifyIcon, быстрый ручной запуск конвертации из контекстного меню трея и отображение таймера до следующего обновления.
- **Предотвращение дублирования окон**: защита от повторного запуска через глобальные системные мьютексы `Mutex` и `EventWaitHandle` с автоматическим восстановлением активного окна приложения.
- **Безопасная атомарная перезапись**: запись во временный буферный файл с последующей атомарной заменой целевого `.xlsx` защищает итоговые таблицы от повреждения при обрывах сети или отключении питания.
- **Поддержка приватных таблиц и автозапуск**: передача авторизационных заголовков Cookie / Session Token для таблиц Google Workspace с ограниченным доступом и интеграция в автозагрузку Windows через реестр `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

## Поддерживаемые платформы и форматы

- **Windows (x64, .NET 8 Desktop)**: нативное самодостаточное однофайловое приложение (`SelfContained`, `PublishSingleFile`, `win-x64`) на базе WPF с аппаратным ускорением DWM и темным заголовком окна.
- **Интеграция со средой Windows и источниками таблиц**: фоновая работа в системном трее Windows Forms NotifyIcon, автозапуск через ветку реестра `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, поддержка локальных ярлыков `.gsheet` (Google Drive Desktop) и экспорт в OpenXML `.xlsx`.

## Установка и запуск

- **Готовый инсталлятор или портативная сборка**: перейдите в раздел Releases репозитория и загрузите архив `Portable.zip` или установщик `Setup.exe`.
- **Запуск приложения**: установите программу через `Setup.exe` либо распакуйте архив `Portable.zip` и запустите единый исполняемый файл `StormAutoFormat.exe` (самодостаточная сборка `win-x64`).
- **Сборка из исходного кода**: при наличии .NET 8 SDK выполните `dotnet build` или `dotnet publish -c Release -r win-x64` в корне репозитория рядом с файлом `GSheetAutoConverter.csproj`.
- **Первоначальная настройка**: укажите путь к локальному файлу `.gsheet` или вставьте ссылку на Google Таблицу, выберите целевой путь `.xlsx` и задайте интервал либо точное расписание выгрузки.

## Благодарности

- **Программы и утилиты**: Google Drive Desktop (формат локальных ярлыков `.gsheet`) и Microsoft Excel (целевой просмотр и обработка `.xlsx`).
- **Технологии и библиотеки**: Microsoft .NET 8, Windows Presentation Foundation (WPF), Windows Forms NotifyIcon, `System.Net.Http.HttpClient`, `System.Text.Json` и Win32 DWM API.
- **Форматы и сервисы**: Google Sheets API / серверный экспорт Google Spreadsheets и стандарт OpenXML (`.xlsx`) с транспортным сжатием GZip/Deflate.
- **Дизайн-система и экосистема**: Пользователи и тестировщики экосистемы STORM SOFT, а также темная тема оформления с аппаратным ускорением DWM.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Windows-Desktop-Anwendung zur automatischen Hintergrund-Konvertierung von Google Sheets in Microsoft Excel (`.xlsx`) mit 100% Formatierungstreue.**

- **100% Formatierungserhalt**: Direkter Export ueber die Google Spreadsheets Engine nach OpenXML `.xlsx` bewahrt Schriftarten, Zellfarben, Formeln, Rahmen und verbundene Bereiche exakt.
- **Unterstuetzung fuer .gsheet-Dateien und Links**: Automatische Extraktion der `doc_id` aus lokalen `.gsheet`-JSON-Dateien (Google Drive Desktop) sowie direkten Google Sheets URLs.
- **Zwei automatische Exportmodi**: Regelmaessige Aktualisierung nach Minutenintervall oder taeglicher Export zu festen Uhrzeiten (z. B. `09:00, 14:00, 18:00`).
- **System-Tray und Einzelinstanzschutz**: Minimieren in den Windows-Infobereich per NotifyIcon mit Schnellkonvertierung, Countdown und Schutz durch globale `Mutex`- und `EventWaitHandle`-Sperren.
- **Atomares Ueberschreiben und private Tabellen**: Sicheres Schreiben ueber temporaere Pufferdateien, Windows-Autostart per Registry sowie optionaler Cookie- / Session-Token-Support fuer Google Workspace.

Laden Sie `Setup.exe` oder `Portable.zip` aus den Releases herunter, starten Sie `StormAutoFormat.exe` und waehlen Sie die `.gsheet`-Quelle, die `.xlsx`-Zieldatei sowie den Zeitplan.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Windows desktop utility for automated background conversion of Google Sheets (`.gsheet` and web links) to Microsoft Excel (`.xlsx`) with 100% layout fidelity.**

- **100% Formatting Preservation**: Direct streaming export via the Google Spreadsheets engine to OpenXML `.xlsx` preserves fonts, cell colors, formulas, borders, number formats, and merged ranges.
- **.gsheet Files and Direct URLs**: Automatically extracts `doc_id` from local `.gsheet` JSON files (Google Drive Desktop) and direct Google Sheets links of any format.
- **Dual Scheduling Modes**: Supports periodic interval updates in minutes or daily exports at exact comma-separated clock times (for example, `09:00, 14:00, 18:00`).
- **System Tray and Single-Instance Guard**: Minimizes to the Windows NotifyIcon tray with instant manual conversion, next-run countdown, and `Mutex` / `EventWaitHandle` window restoration.
- **Safe Atomic Overwrite and Private Sheets**: Writes through a temporary buffer file before replacing the target `.xlsx`, supports Windows startup via Registry, and accepts Cookie / Session Token headers.

Download `Setup.exe` or `Portable.zip` from Releases, launch `StormAutoFormat.exe`, set your `.gsheet` path or URL, choose the `.xlsx` output, and configure the schedule.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Aplicacion de escritorio para Windows que convierte automaticamente Google Sheets (`.gsheet` y enlaces web) a Microsoft Excel (`.xlsx`) en segundo plano conservando el 100% del formato.**

- **100% de fidelidad de formato**: la exportacion directa mediante el motor de Google Spreadsheets a OpenXML `.xlsx` conserva fuentes, colores, formulas, bordes y celdas combinadas.
- **Compatibilidad con archivos .gsheet y enlaces**: extrae automaticamente el `doc_id` tanto de archivos JSON locales `.gsheet` como de enlaces directos de Google Sheets.
- **Dos modos de programacion automatica**: actualizacion periodica por intervalos de minutos o exportacion diaria en horas exactas separadas por comas (por ejemplo, `09:00, 14:00, 18:00`).
- **Bandeja del sistema e instancia unica**: minimizacion en NotifyIcon de Windows con conversion rapida, cuenta regresiva y proteccion mediante `Mutex` y `EventWaitHandle`.
- **Sobrescritura atomica y hojas privadas**: escritura previa en archivo temporal para evitar corrupcion de `.xlsx`, inicio automatico en Windows y soporte de encabezados Cookie / Session Token.

Descargue `Setup.exe` o `Portable.zip` desde Releases, ejecute `StormAutoFormat.exe`, indique el archivo `.gsheet` o enlace, el destino `.xlsx` y el horario.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Application Windows pour convertir automatiquement en arriere-plan des feuilles Google Sheets (`.gsheet` et liens web) en Microsoft Excel (`.xlsx`) avec 100% de fidelite visuelle.**

- **Conservation a 100% de la mise en forme**: l'exportation directe via le moteur Google Spreadsheets vers OpenXML `.xlsx` preserve polices, couleurs, formules, bordures et cellules fusionnees.
- **Prise en charge des fichiers .gsheet et liens**: extraction automatique du `doc_id` depuis les fichiers JSON locaux `.gsheet` ou les URL Google Sheets de tout format.
- **Deux modes de planification**: mise a jour reguliere par intervalle en minutes ou export quotidien a des heures exactes (par exemple `09:00, 14:00, 18:00`).
- **Zone de notification et instance unique**: reduction dans la barre Windows via NotifyIcon, compte a rebours et protection contre les doublons par `Mutex` et `EventWaitHandle`.
- **Ecriture atomique sure et feuilles privees**: remplacement via fichier tampon temporaire, demarrage automatique Windows et en-tetes Cookie / Session Token pour Google Workspace.

Telechargez `Setup.exe` ou `Portable.zip` depuis Releases, lancez `StormAutoFormat.exe`, puis indiquez le fichier `.gsheet` ou l'URL, la cible `.xlsx` et la planification.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Applicazione desktop Windows per convertire automaticamente in background Google Fogli (`.gsheet` e link web) in Microsoft Excel (`.xlsx`) preservando il 100% dello stile.**

- **100% di fedelta di formattazione**: l'esportazione diretta tramite motore Google Spreadsheets in OpenXML `.xlsx` mantiene font, colori, formule, bordi e celle unite.
- **Supporto file .gsheet e collegamenti diretti**: estrazione automatica di `doc_id` da file JSON locali `.gsheet` e da URL Google Sheets in qualsiasi formato.
- **Due modalita di pianificazione**: aggiornamento periodico a intervalli di minuti oppure esportazione giornaliera a orari esatti separati da virgola (`09:00, 14:00, 18:00`).
- **Barra di sistema e istanza singola**: riduzione a icona tramite NotifyIcon con avvio rapido, conto alla rovescia e blocco duplicati via `Mutex` ed `EventWaitHandle`.
- **Sovrascrittura atomica e fogli privati**: scrittura su file temporaneo di buffer prima della sostituzione del file `.xlsx`, avvio automatico Windows e supporto Cookie / Session Token.

Scarica `Setup.exe` o `Portable.zip` dalla sezione Releases, avvia `StormAutoFormat.exe`, seleziona la sorgente `.gsheet` o il link, il file `.xlsx` e la pianificazione.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Aplicativo desktop Windows para conversao automatica em segundo plano de Planilhas Google (`.gsheet` e links web) para Microsoft Excel (`.xlsx`) com 100% de fidelidade visual.**

- **100% de preservacao de formatacao**: exportacao direta via motor Google Spreadsheets para OpenXML `.xlsx` mantendo fontes, cores, formulas, bordas e celulas mescladas.
- **Suporte a arquivos .gsheet e links diretos**: extracao automatica de `doc_id` de arquivos JSON locais `.gsheet` e de URLs do Google Sheets em qualquer formato.
- **Dois modos de agendamento**: atualizacao periodica em intervalos de minutos ou exportacao diaria em horarios exatos separados por virgula (`09:00, 14:00, 18:00`).
- **Bandeja do sistema e instancia unica**: minimizacao para a bandeja NotifyIcon do Windows com conversao rapida, contagem regressiva e protecao via `Mutex` e `EventWaitHandle`.
- **Sobrescrita atomica segura e planilhas privadas**: gravacao em arquivo temporario antes de substituir o `.xlsx` final, inicializacao automatica no Windows e suporte a Cookie / Session Token.

Baixe `Setup.exe` ou `Portable.zip` na secao Releases, execute `StormAutoFormat.exe` e configure a origem `.gsheet` ou link, o destino `.xlsx` e o agendamento.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Ung dung Windows tu dong chuyen doi nen Google Sheets (`.gsheet` va lien ket web) sang Microsoft Excel (`.xlsx`) voi do chinh xac dinh dang 100%.**

- **Bao toan 100% dinh dang**: xuat truc tiep qua Google Spreadsheets sang OpenXML `.xlsx`, giu nguyen phong chu, mau sac, cong thuc, duong vien va o gop.
- **Ho tro tep .gsheet va lien ket truc tiep**: tu dong trich xuat `doc_id` tu tep JSON cuc bo `.gsheet` va lien ket Google Sheets o moi dinh dang.
- **Hai che do lap lich tu dong**: cap nhat dinh ky theo so phut hoac xuat hang ngay vao cac moc gio chinh xac (vi du `09:00, 14:00, 18:00`).
- **Khay he thong va chong mo trung**: thu gon vao NotifyIcon tren Windows voi dong ho dem nguoc va bao ve cua so duy nhat bang `Mutex` va `EventWaitHandle`.
- **Ghi de nguyen tu an toan va bang rieng tu**: ghi qua tep dem tam truoc khi thay `.xlsx`, tu khoi dong cung Windows va ho tro header Cookie / Session Token.

Tai `Setup.exe` hoac `Portable.zip` tu muc Releases, chay `StormAutoFormat.exe`, chon tep `.gsheet` hoac lien ket, tep `.xlsx` dich va lich trinh.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Дэсктопная праграма для Windows для аўтаматычнай фонавай канвертацыі Google Табліц у Microsoft Excel (`.xlsx`) са 100% захаваннем стыляў і формул.**

- **100% захаванне фарматавання**: прамы экспарт праз рухавік Google Spreadsheets у OpenXML `.xlsx` дакладна пераносіць шрыфты, колеры, формулы, межы і аб'яднанні.
- **Падтрымка файлаў .gsheet і спасылак**: аўтаматычнае выманне `doc_id` з лакальных JSON-файлаў `.gsheet` і прамых спасылак Google Sheets любога фармату.
- **Два рэжымы аўтавыгрузкі**: рэгулярнае абнаўленне па інтэрвале ў хвілінах або штодзённы экспарт па дакладных гадзінах сутак праз коску.
- **Сістэмны трэй і абарона ад дублявання**: згортванне ў трэй Windows праз NotifyIcon і кантроль адзінага асобніка праз `Mutex` і `EventWaitHandle`.
- **Атамарны перазапіс і прыватныя табліцы**: запіс праз часовы буферны файл без пашкоджання `.xlsx`, аўтазапуск Windows і падтрымка Cookie / Session Token.

Спампуйце `Setup.exe` або `Portable.zip` са старонкі Releases, запусціце `StormAutoFormat.exe`, абярыце `.gsheet` ці спасылку, мэтавы `.xlsx` і расклад.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Десктопное приложение Windows для автоматической фоновой конвертации Google Таблиц (`.gsheet` и веб-ссылок) в Microsoft Excel (`.xlsx`) со 100% сохранением оформления и формул.**

- **100% сохранение форматирования**: прямой потоковый экспорт через движок Google Spreadsheets в OpenXML `.xlsx` переносит шрифты, заливки, формулы, границы и объединенные диапазоны.
- **Поддержка .gsheet и прямых ссылок**: автоматическое извлечение `doc_id` из локальных JSON-файлов `.gsheet` (Google Drive Desktop) и веб-ссылок Google Sheets любого формата.
- **Два режима расписания**: регулярное обновление по интервалу в минутах или ежедневная выгрузка строго по заданным часам суток (например, `09:00, 14:00, 18:00`).
- **Системный трей и защита от дублей**: сворачивание в NotifyIcon Windows, обратный отсчет до обновления и восстановление единственного окна через `Mutex` и `EventWaitHandle`.
- **Атомарная перезапись и приватные таблицы**: запись через временный буфер для защиты `.xlsx` от повреждения, автозапуск в реестре Windows и поддержка Cookie / Session Token.

Скачайте `Setup.exe` или `Portable.zip` из раздела Releases, запустите `StormAutoFormat.exe`, укажите `.gsheet` или ссылку, файл `.xlsx` и расписание выгрузки.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Десктопний застосунок Windows для автоматичної фонової конвертації Google Таблиць (`.gsheet` і вебпосилань) у Microsoft Excel (`.xlsx`) зі 100% збереженням стилів і формул.**

- **100% збереження форматування**: прямий експорт через рушій Google Spreadsheets у OpenXML `.xlsx` точно переносить шрифти, кольори, формули, межі та об'єднані комірки.
- **Підтримка файлів .gsheet і посилань**: автоматичне вилучення `doc_id` з локальних JSON-файлів `.gsheet` (Google Drive Desktop) і прямих вебпосилань Google Sheets будь-якого формату.
- **Два режими автовивантаження**: регулярне оновлення за інтервалом у хвилинах або щоденний експорт у точно вказані години доби через кому.
- **Системний трей і захист від дублювання**: згортання в NotifyIcon Windows зі зворотним відліком та контроль єдиного вікна через `Mutex` і `EventWaitHandle`.
- **Атомарний перезапис і приватні таблиці**: запис через тимчасовий буфер для захисту `.xlsx`, автозапуск у Windows та підтримка заголовків Cookie / Session Token.

Завантажте `Setup.exe` або `Portable.zip` із розділу Releases, запустіть `StormAutoFormat.exe`, вкажіть `.gsheet` або посилання, цільовий `.xlsx` і розклад.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**100% اسٹائل اور فارمولوں کو محفوظ رکھتے ہوئے Google Sheets کو پس منظر میں خودکار طور پر Microsoft Excel (`.xlsx`) میں تبدیل کرنے والی Windows ڈیسک ٹاپ ایپ۔**

- **100% فارمیٹنگ کا تحفظ**: Google Spreadsheets انجن کے ذریعے براہ راست OpenXML `.xlsx` میں ایکسپورٹ سے فونٹس، رنگ، فارمولے، بارڈرز اور مرج سیلز مکمل محفوظ رہتے ہیں۔
- **.gsheet فائلوں اور براہ راست لنکس کی سپورٹ**: مقامی `.gsheet` JSON فائلوں اور کسی بھی فارمیٹ کے Google Sheets ویب لنکس سے خودکار طور پر `doc_id` اخذ کرتا ہے۔
- **شیڈولنگ کے دو طریقے**: مقررہ منٹوں کے وقفے سے اپ ڈیٹ یا روزانہ مخصوص اوقات (مثلا `09:00, 14:00, 18:00`) پر خودکار ایکسپورٹ۔
- **سسٹم ٹرے اور سنگل انسٹینس تحفظ**: Windows NotifyIcon ٹرے میں مینیمائز، الٹی گنتی ٹائمر، اور `Mutex` و `EventWaitHandle` سے ڈپلیکیٹ ونڈو کی روک تھام۔
- **محفوظ ایٹامک اوور رائٹ اور پرائیویٹ شیٹس**: عارضی بفر فائل کے ذریعے محفوظ `.xlsx` تبدیلی، Windows آٹو اسٹارٹ اور Cookie / Session Token سپورٹ۔

Releases سے `Setup.exe` یا `Portable.zip` ڈاؤن لوڈ کر کے `StormAutoFormat.exe` چلائیں اور `.gsheet` فائل یا لنک، ہدف `.xlsx` اور شیڈول مقرر کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**أداة سطح مكتب لنظام Windows لتحويل جداول Google تلقائيا في الخلفية إلى Excel (`.xlsx`) مع الحفاظ على التنسيق بنسبة 100%.**

- **الحفاظ الكامل على التنسيق**: تصدير مباشر عبر محرك Google Spreadsheets إلى OpenXML `.xlsx` مع الحفاظ التام على الخطوط والألوان والصيغ والحدود والدمج.
- **دعم ملفات .gsheet والروابط**: استخراج تلقائي لمعرف `doc_id` من ملفات JSON المحلية `.gsheet` ومن روابط Google Sheets المباشرة بجميع صيغها.
- **وضعان للجدولة التلقائية**: تحديث دوري كل N دقيقة أو تصدير يومي في ساعات محددة بدقة (مثل `09:00, 14:00, 18:00`).
- **شريط النظام والنسخة الوحيدة**: تصغير إلى علبة نظام Windows مع قائمة سريعة ومنع التكرار عبر `Mutex` و`EventWaitHandle`.
- **استبدال ذري آمن ودعم الجداول الخاصة**: كتابة مؤقتة آمنة للملف ودعم رؤوس Cookie / Session Token لجداول Google Workspace المحمية.

قم بتنزيل `Setup.exe` أو `Portable.zip` من قسم Releases وشغل `StormAutoFormat.exe`، ثم حدد ملف `.gsheet` أو الرابط ومسار الحفظ `.xlsx` والجدول الزمني.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**100% लेआउट और फॉर्मूलों को सुरक्षित रखते हुए Google Sheets को Microsoft Excel (`.xlsx`) में स्वतः बैकग्राउंड में बदलने वाला Windows डेस्कटॉप ऐप।**

- **100% फॉर्मेटिंग सुरक्षा**: Google Spreadsheets इंजन से सीधे OpenXML `.xlsx` में एक्सपोर्ट होकर फॉन्ट, सेल रंग, फॉर्मूले, बॉर्डर और मर्ज सेल पूरी तरह सुरक्षित रहते हैं।
- **.gsheet फ़ाइलें और सीधे लिंक**: लोकल `.gsheet` JSON फ़ाइलों और किसी भी प्रारूप के Google Sheets वेब लिंक से स्वतः `doc_id` निकालता है।
- **दो ऑटो-शेड्यूल मोड**: तय मिनट अंतराल पर नियमित अपडेट या प्रतिदिन निश्चित समय (जैसे `09:00, 14:00, 18:00`) पर एक्सपोर्ट।
- **सिस्टम ट्रे और सिंगल-इंस्टेंस सुरक्षा**: Windows NotifyIcon ट्रे में मिनिमाइज़, काउंटडाउन टाइमर, और `Mutex` व `EventWaitHandle` द्वारा डुप्लीकेट विंडो रोकथाम।
- **सुरक्षित एटॉमिक ओवरराइट और प्राइवेट शीट**: अस्थायी बफ़र फ़ाइल से सुरक्षित `.xlsx` प्रतिस्थापन, Windows स्टार्टअप रजिस्ट्री सपोर्ट और Cookie / Session Token हेडर।

Releases से `Setup.exe` या `Portable.zip` डाउनलोड करके `StormAutoFormat.exe` चलाएँ, फिर `.gsheet` पथ या लिंक, आउटपुट `.xlsx` और शेड्यूल सेट करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**স্টাইল ও ফর্মুলা ১০০% অক্ষুণ্ণ রেখে Google Sheets থেকে Microsoft Excel (`.xlsx`)-এ স্বয়ংক্রিয় ব্যাকগ্রাউন্ড রূপান্তরের জন্য Windows ডেস্কটপ অ্যাপ।**

- **১০০% ফরম্যাটিং সংরক্ষণ**: Google Spreadsheets ইঞ্জিন থেকে সরাসরি OpenXML `.xlsx` এক্সপোর্টে ফন্ট, রঙ, ফর্মুলা, বর্ডার এবং মার্জ করা সেল হুবহু থাকে।
- **.gsheet ফাইল ও লিংক সাপোর্ট**: স্থানীয় `.gsheet` JSON ফাইল এবং যেকোনো ফরম্যাটের Google Sheets লিংক থেকে স্বয়ংক্রিয়ভাবে `doc_id` সংগ্রহ করে।
- **দুটি অটো-এক্সপোর্ট মোড**: নির্দিষ্ট মিনিটের ব্যবধানে আপডেট অথবা প্রতিদিন নির্ধারিত সময়ে (যেমন `09:00, 14:00, 18:00`) নিয়মিত রপ্তানি।
- **সিস্টেম ট্রে ও সিঙ্গেল-ইনস্ট্যান্স সুরক্ষা**: Windows NotifyIcon ট্রে মেনু, কাউন্টডাউন টাইমার এবং `Mutex` ও `EventWaitHandle` দিয়ে ডুপ্লিকেট উইন্ডো প্রতিরোধ।
- **অ্যাটমিক ওভাররাইট ও প্রাইভেট শিট**: টেম্পোরারি বাফার ফাইলের মাধ্যমে নিরাপদ `.xlsx` রিপ্লেসমেন্ট এবং Google Workspace শিটের জন্য Cookie / Session Token সাপোর্ট।

Releases থেকে `Setup.exe` বা `Portable.zip` ডাউনলোড করে `StormAutoFormat.exe` চালু করুন এবং `.gsheet` পাথ বা লিংক, আউটপুট `.xlsx` ও সময়সূচি সেট করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**Googleスプレッドシート (`.gsheet` とWebリンク) を書式・数式100%保持のままMicrosoft Excel (`.xlsx`) へバックグラウンド自動変換するWindowsアプリです。**

- **書式を100%保持**: Google SpreadsheetsエンジンからOpenXML `.xlsx` へ直接ストリーミング出力し、フォント、配色、数式、罫線、結合セルを正確に維持します。
- **.gsheetファイルとURL両対応**: ローカルの `.gsheet` JSONファイルおよび各種形式のGoogle Sheets URLから `doc_id` を自動抽出します。
- **2種類の自動スケジュール**: 分単位の定期インターバル更新、またはカンマ区切りの指定時刻 (`09:00, 14:00, 18:00` など) による毎日の自動エクスポートに対応します。
- **システムトレイ常駐と多重起動防止**: Windows NotifyIconトレイへの格納、手動即時変換、カウントダウン表示、`Mutex` と `EventWaitHandle` による単一インスタンス制御を備えます。
- **安全なアトミック上書きと非公開シート対応**: 一時バッファ経由で `.xlsx` を安全に置換し、Windowsスタートアップ登録やCookie / Session Token認証ヘッダーにも対応します。

Releasesから `Setup.exe` または `Portable.zip` を取得して `StormAutoFormat.exe` を起動し、`.gsheet` やURL、出力先 `.xlsx`、スケジュールを設定してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**一款用于 Windows 的桌面工具，可在后台自动将 Google 表格 (`.gsheet` 及网页链接) 转换为 Microsoft Excel (`.xlsx`) 并 100% 保留原有样式与公式。**

- **100% 保留原始格式**: 通过 Google Spreadsheets 服务端引擎直接流式导出为 OpenXML `.xlsx`, 完整保留字体、单元格配色、公式、边框与合并单元格。
- **支持 .gsheet 文件与网页链接**: 自动从本地 `.gsheet` JSON 文件 (Google Drive Desktop) 或任意格式的 Google Sheets 链接中提取 `doc_id`。
- **双模式自动导出调度**: 支持按分钟间隔定期刷新，或按逗号分隔的每日固定时刻 (如 `09:00, 14:00, 18:00`) 准时导出。
- **系统托盘驻留与防多开**: 通过 Windows NotifyIcon 最小化到托盘并显示倒计时，利用 `Mutex` 和 `EventWaitHandle` 实现单实例保护与窗口唤醒。
- **原子安全覆盖与私有表格支持**: 先写入临时缓冲文件再原子替换目标 `.xlsx`，支持 Windows 注册表开机自启以及 Cookie / Session Token 授权请求头。

从 Releases 下载 `Setup.exe` 或 `Portable.zip` 并运行 `StormAutoFormat.exe`，设置 `.gsheet` 路径或链接、目标 `.xlsx` 文件与调度计划即可。

</div>

</details>
