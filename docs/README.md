# Vodomer — конфигуратор водных систем

MVP-демка для ООО «Гидрострой-НН». Принимает ТЗ, рассчитывает системы (КНС / Пожаротушение / ВНС), формирует ТКП и спецификацию.

## Навигация
- [Дизайн MVP](plans/2026-05-13-vodomer-mvp-design.md) — архитектура, типы, моки, расчёты
- [Журнал изменений](development/changelog.md)
- [Дневные отчёты](reports/)

## Стек
- Next.js 15 (App Router) + TypeScript
- CSS Modules + CSS Variables
- Zustand (state), Zod (валидация), react-hook-form (формы)
- xlsx (экспорт), react-to-print / html2pdf (PDF)
- AI-абстракция (mock | OpenRouter live)

## Локация
`/app/` внутри текущего рабочего каталога `vodomer/`.

## Источник данных
Архив `AI.rar` в корне — 4 пары вход/выход. Все моки сделаны 1:1 с архивом, чтобы расчёты сходились с реальными xlsx-выходами.
