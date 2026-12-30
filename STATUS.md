# STATUS — MigraineDiary

> Памятка для ИИ-агентов и разработчиков. Проверено по коду 2026-12-30 (коммит до этого файла: `78e93e1`).

## Назначение
**Дневник мигрени**: записи приступов (и дней без боли), лекарства и их эффект, триггеры и симптомы, календарь, график, фильтры, аналитика, отчёты (в т.ч. краткий отчёт для врача). Всё офлайн, данные на устройстве.
Онлайн: https://finn013.github.io/MigraineDiary/ · релиз `v1.0` (2026-10-31): `MigraineDiary.html`, `.apk`, `-Setup.exe`, `-Portable.exe`.

## Стек
Один HTML-файл (~2250 строк, ~110 КБ, заголовок «Дневник мигрени — v3»), vanilla JS (~80 функций), `localStorage`, график на `<canvas>` без библиотек. Интерфейс на русском.

## Карта файлов
| Файл | Что это |
|---|---|
| `MigraineDiary.html` | **Исходник** приложения (иконки встроены `data:` URI). |
| `docs/index.html` | Копия для Pages; отличается только `<head>`: внешний apple-touch-icon, манифест, регистрация `sw.js` (~`:599–602`). |
| `docs/sw.js`, `docs/manifest.webmanifest`, `docs/icon-*.png`, `docs/apple-touch-icon.png` | PWA-обвязка. |
| `assets/icon.png` | Иконка README. |

### Ориентиры в `MigraineDiary.html`
- Ключи: данные `migraine-diary-data-v3`, legacy `-v2`, `-v1` читаются по очереди (`:1048–1049`, `loadData` `:1269`); стиль `migraine-diary-style-v3` с откатом на `-v2` (`:1050`, `:1286`).
- `normalizeImportedData` / `normalizeEntry` — нормализация любой версии данных (и при импорте).
- `saveData` `:1371`. Форма: полный/быстрый режим (`setEntryMode`), библиотеки лекарств/триггеров/симптомов (`addLibraryItem`, `renderLibrary`).
- Фильтры: `getFilteredEntries`, `matchesPeriod`.
- Аналитика: `renderStats`, `renderInsights`, `getTopByAverage`.
- График: `drawChart` `:1832` (canvas `#painChart` `:766`, перерисовка на resize `:1244`). Календарь: `renderCalendar`.
- Отчёты: `renderReports`, `buildSummaryText`, `buildDoctorReport` `:1988`.
- Темы/стиль: пресеты, свои цвета, размер текста, плотность (`applyStyleSettings`, `buildCustomPalette`).
- Экспорт/импорт JSON: `exportData` `:2163`, `importDataFromFile` `:2173`. `renderAll` `:2223`.

## Как запустить / собрать
Открыть `MigraineDiary.html`. Сборки нет. Деплой: перенести правку в `docs/index.html` (не потеряв PWA-теги), поднять версию кэша в `docs/sw.js`, push в `main` (Pages из `/docs`). APK/EXE собираются вне репозитория.

## Что готово
Весь функционал из README реализован и выпущен на всех платформах. TODO/FIXME в коде нет.

## Незавершённое / риски
- Хранение только в `localStorage` (лимит ~5 МБ на origin, и этот origin `finn013.github.io` делят все Pages-приложения Finn013). При многолетнем дневнике может упереться в лимит — кандидат на переход на IndexedDB.
- Нет синхронизации между устройствами (только экспорт/импорт JSON).
- Импорт сообщает результат через `alert` (`:2184–2186`).
- Обработчики в разметке собираются строками с `escapeJs`/`escapeHtml` — при правках шаблонов не забывать экранирование пользовательских названий (лекарства, триггеры).
- Тестов нет.

## Связанные репозитории
Шаблон как у CrystalNotes, FXManual, Tetrad, Hypervault. Общего кода нет. Возможная будущая точка интеграции — синхронизация как в CrystalNotes/Quartz (GitHub + AES-GCM).

## Соглашения
- При изменении формата данных: новый суффикс ключа (`-v4`), старый добавить в `LEGACY_KEYS`, расширить `normalizeEntry`.
- Исходник — корневой HTML; `docs/index.html` — производная копия.
- Медицинский дисклеймер («не заменяет консультацию врача») сохранять.
