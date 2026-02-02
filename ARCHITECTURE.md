# Архитектура – Месечни отчети (Web)

## Обзор

Приложението е модулно: всеки **Report Type** (TikTok, Instagram, Facebook или IG+FB) е конфигурируем модул с общ flow и общ API за генериране на PDF.

## Конфигурационен модел

Файл: `src/config/report-types.ts`

За всеки report type:

- **id** – идентификатор (tiktok, instagram, facebook, instagram_facebook)
- **label** – име в UI
- **templateId** – ID на Google Slides шаблон (от env)
- **slotsCount** – брой слотове за топ видеа/постове (напр. 10)
- **placeholders** – mapping: clientName, month, year, slotCoverPrefix, slotUrlPrefix, slotStatsPrefix
- **excelColumns** – (за TikTok) имена на колони за Excel/CSV

Алтернативата „Instagram + Facebook общ отчет“ се поддържа чрез `instagram_facebook` с един шаблон.

## Поток на данни (TikTok MVP)

```
1. Потребител избира TikTok → /report/tiktok
2. Стъпка 1: Въвежда клиент + месец/година → sessionStorage
3. Стъпка 2: Качва Excel/CSV → POST /api/parse-tiktok → връща items (video_id, url, date, stats)
4. Стъпка 3: Mapping – преглед на видеа, опционално корица (URL) за всяко
5. Стъпка 4: Генерирай PDF → POST /api/generate-pdf с context + items → отговор: PDF binary
```

Период винаги: 1-во до последно число на избрания месец (филтрира се при парсване).

## Екрани и маршрути

| Маршрут | Описание |
|---------|----------|
| `/` | Home – избор на платформа (TikTok / IG / FB) |
| `/report/tiktok` | Flow за TikTok: 4 стъпки (клиент+период, upload, mapping, generate) |

За IG/FB: създава се `/report/instagram`, `/report/facebook` с аналогичен flow; източникът на данни може да е файл или (по-късно) API.

## API

| Метод | Път | Описание |
|-------|-----|----------|
| POST | `/api/parse-tiktok` | FormData: file, month, year. Връща `{ items }` – списък от VideoPostItem. |
| POST | `/api/generate-pdf` | JSON: `GenerateReportPayload` (context, items). Връща PDF файл (application/pdf). |

## Данни

- **VideoPostItem** – id (video_id за TikTok), url, date, views, likes, comments, shares, coverImageUrl (опц.)
- **ReportContext** – reportType, clientName, month, year
- MVP: без БД; състоянието на flow е в sessionStorage. По-късно: клиенти и отчети в БД, session ID за потоците.

## Google Slides → PDF

1. Копиране на шаблон (Drive API `files.copy`) с име „Клиент – Месец Година“.
2. Замяна на текст в цялата презентация (Slides API `presentations.batchUpdate` с `replaceAllText`) за:
   - {{CLIENT_NAME}}, {{MONTH}}, {{YEAR}}
   - За всеки слот 1..N: {{VIDEO_n_URL}}, {{VIDEO_n_VIEWS}}, и т.н.
3. Експорт на копието като PDF (Drive API `files.export`, mimeType application/pdf).
4. Връщане на PDF като отговор от API (download).

Корици като изображения: в бъдеще – намиране на shape по placeholder име и вмъкване с `createImage` + URL/base64.

## Добавяне на база данни (по-късно)

- Таблици: clients, report_sessions, report_generated_files.
- При „Генерирай“ – запис на метаданни и (по избор) file_id в Drive; линк за преглед/изтегляне.
- Клиент и месец могат да се избират от списък от БД вместо само свободен текст.

## Добавяне на IG/FB

- Конфиг вече съществува за instagram, facebook, instagram_facebook.
- Нов източник на данни: CSV импорт с колони (url, date, engagement…) или Meta Graph API за органични метрики.
- Нов UI flow в `src/app/report/instagram` (и/или facebook) – същите 4 стъпки, различен upload/parse API ако е нужно.
- `/api/generate-pdf` вече приема `context.reportType` и използва съответния templateId и placeholders.
