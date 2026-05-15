# Vodomer — конфигуратор водных систем для «Гидрострой-НН»

MVP для генерации технико-коммерческих предложений (ТКП) на инженерные системы:
КНС, пожаротушение, водоснабжение/повышение давления.

## Что делает

1. Менеджер заводит клиента и проект (есть CRM-лайт по ИНН)
2. Загружает ТЗ (PDF/DOCX) — AI-парсер (мок) предзаполняет wizard
3. Проходит мульти-шаговую форму под тип системы
4. Получает подбор оборудования из каталога SKU + расчёт стоимости
5. Может вручную заменить любую позицию через combobox с поиском
6. Формирует ТКП: печатная страница + экспорт PDF/Excel

Расчёты на 9 эталонных системах сходятся с реальными xlsx-выходами архива до копейки.

## Стек

- **Next.js 15** (App Router) + **React 19** + **TypeScript**
- **Zustand** + persist (localStorage) — пока без бэкенда
- **CSS Modules** — без Tailwind
- **react-hook-form** + **zod** — формы и валидация
- **xlsx** — экспорт ТКП
- AI-абстракция (mock | OpenRouter) с заглушками для NanoBanana Pro

## Запуск

```bash
cd app
npm install
npm run dev      # http://localhost:3007
```

Дополнительно:
```bash
npm run typecheck                     # tsc --noEmit
npx tsx scripts/verify-archive.ts     # 10/10 систем должны совпадать с архивом
```

## Структура

```
vodomer/
├─ app/                    Next.js приложение
│  ├─ src/
│  │  ├─ app/              маршруты (App Router)
│  │  ├─ components/       UI-кит, layout, wizard, BOM, proposal
│  │  └─ lib/
│  │     ├─ types/         TS-контракты
│  │     ├─ catalog/       SKU (насосы, шкафы, ЧРП, коллекторы, аксессуары)
│  │     ├─ calc/          расчётный движок (гидравлика, подбор, BOM)
│  │     ├─ store/         Zustand-сторы с persist
│  │     ├─ mock/          seed-данные (8 клиентов, 4 проекта, 9 систем)
│  │     ├─ standards/     справочник СНиП/ГОСТ
│  │     ├─ ai/            SpecParser, SchemaGenerator
│  │     └─ format/        форматтеры RUB, дат, лейблов
│  └─ scripts/             verify-archive.ts
└─ docs/                   планы, отчёты, changelog
```

## Статус

MVP-демка для показа клиенту. Без бэкенда, без авторизации, без БД — данные живут
в localStorage браузера. Архитектурно подготовлено к замене Zustand-сторов на API
и подключению реального OpenRouter / NanoBanana Pro через переключатель
`NEXT_PUBLIC_AI_MODE=mock|live`.
