# Месечни отчети – Социални мрежи (Web)

Уеб приложение за автоматично генериране на месечни PDF отчети за TikTok, Instagram и Facebook. Заменя ръчните Canva отчети, като запазва същата структура (секции/страници) чрез Google Slides шаблони.

## Технологии

- **Next.js 15** (TypeScript) + App Router
- **xlsx** – парсване на Excel/CSV
- **Google APIs** – Slides + Drive (Service Account)
- Без база данни за MVP (sessionStorage за flow; по-късно може да се добави БД)

## Поток (UX)

1. **Начало** – избор на платформа (TikTok / Instagram / Facebook).
2. **Клиент и период** – име на клиент, месец и година (период винаги 1–последно число на месеца).
3. **Upload/Import** – за TikTok: качване на Excel/CSV; за IG/FB: предвидено е импорт или API (MVP може да е файл/ръчно).
4. **Mapping** – за всяко видео/пост: линк + корица (URL или upload); визуализация на списъка.
5. **Generate** – бутон „Генерирай PDF“ → изтегляне на PDF (по избор запис в Google Drive).

## Типове отчети (конфигурируеми модули)

- **TikTok** – данни от Excel/CSV, `video_id` от URL за сдвояване.
- **Instagram** / **Facebook** – архитектурата поддържа отделни или общ (IG+FB) отчет; MVP може да започне с импорт.
- Конфигурация: `src/config/report-types.ts` – за всеки тип: `templateId`, `slotsCount`, placeholder mapping.

## Шаблони (Google Slides)

- Placeholders във форма `{{PLACEHOLDER_NAME}}`.
- За топ видеа/постове: фиксиран брой слотове (напр. 10) – `{{VIDEO_1_URL}}`, `{{VIDEO_1_VIEWS}}`, и т.н.
- Корици като изображения в placeholder позиции – за MVP може да се добави по-късно (createImage в Slides API).

## Стартиране

```bash
npm install
cp .env.example .env
# Попълни GOOGLE_SERVICE_ACCOUNT_JSON и GOOGLE_SLIDES_TEMPLATE_TIKTOK в .env
npm run dev
```

Отвори [http://localhost:3000](http://localhost:3000).

## Переменни на средата

| Променлива | Описание |
|------------|----------|
| `GOOGLE_SERVICE_ACCOUNT_JSON` | JSON на Service Account (един ред). |
| `GOOGLE_SLIDES_TEMPLATE_TIKTOK` | ID на Google Slides шаблон за TikTok. |

Шаблонът в Google Drive трябва да е **споделен с email-а на Service Account** (Editor).

## Формат на TikTok Excel/CSV

- **URL** – пълен TikTok линк: `https://www.tiktok.com/@username/video/VIDEO_ID`
- **Дата** – дата на публикация
- **Гледания**, **Харесвания**, **Коментари**, **Споделяния** – опционални колони

Имената на колоните могат да се променят в `src/config/report-types.ts` (полето `excelColumns`).

## Добавяне на Instagram/Facebook

1. Добави шаблон в Google Slides и неговия ID в `.env` и в `report-types.ts`.
2. Реализирай източник на данни (импорт CSV или Meta API).
3. Добави страница/flow в `src/app/report/instagram` (и/или `facebook`) по подобие на `report/tiktok`.
4. API route за парсване (ако е файл) и същият `/api/generate-pdf` с `context.reportType: 'instagram'`.

## Бъдещи разширения

- База данни за съхранение на отчети и клиенти.
- Запис на генерирания PDF в Google Drive папки по клиент/месец/платформа.
- Вмъкване на корици като изображения в Slides (placeholder shape → image).
- Meta APIs за автоматично теглене на органични метрики за IG/FB.
