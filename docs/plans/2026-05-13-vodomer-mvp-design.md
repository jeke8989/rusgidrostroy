# Vodomer MVP — дизайн-документ

Дата: 2026-05-13
Статус: ✅ согласован, в работе

## Цель
Кликабельная демка для клиента: загрузка ТЗ → AI-парсинг (мок) → мульти-форма по системам (КНС/Пожарка/ВНС) → подбор оборудования из каталога → ТКП с экспортом PDF/Excel.

## Стек
- **Next.js 15** (App Router) + **TypeScript** + **CSS Modules**
- Локация: `./app/` внутри `vodomer/`
- State: Zustand (легче Redux для MVP)
- Формы: react-hook-form + zod
- Экспорт: xlsx (Excel), react-to-print + html2pdf-js (PDF)
- AI: интерфейс с двумя реализациями (mock | OpenRouter), переключатель `NEXT_PUBLIC_AI_MODE`

## Бренд / дизайн
- Заказчик: **ООО «Гидрострой-НН»**
- Светлая тема, акцент `#0F8DC2` (голубой)
- Карточки `--radius:14px`, тонкие тени, графитовые тексты
- Шрифт системный (Inter / system-ui)

## Модель данных

### Client (отдельная CRUD-сущность, CRM-лайт)
```ts
type Client = {
  id: string;                     // uuid
  inn: string;                    // натуральный ключ
  kpp?: string; ogrn?: string;
  shortName: string;              // ПАО «Акрон»
  fullName: string;
  legalForm: 'OOO'|'AO'|'PAO'|'ZAO'|'IP'|'BUDG'|'OTHER';
  legalAddress: string; postAddress?: string;
  bankAccount?: { bik, account, corrAccount, bankName };
  contacts: Contact[];            // несколько лиц
  tags?: string[];                // 'промышленное'|'жилищное'|'муниципальное'
  note?: string;
  createdAt, updatedAt;
}
```

### Project
```ts
type Project = {
  id, name, status: 'draft'|'in_progress'|'ready'|'sent'|'won'|'lost';
  clientId: string;               // FK на Client
  primaryContactId?: string;
  object: { name, region?, address?, projectCode? };
  terms: {
    leadTimeWeeks, vatPct, prepaymentPct, warrantyMonths,
    basis: 'EXW'|'FCA'|'DAP'|'CIP', validityDays,
    currency: 'RUB'|'USD', usdRate?
  };
  systems: SystemConfig[];
  createdAt, updatedAt;
}
```

### SystemConfig (полиморфный)
```ts
type SystemType = 'KNS' | 'FIRE' | 'VNS';
type SystemConfig =
  | KnsSystemConfig
  | FireSystemConfig
  | VnsSystemConfig;

interface BaseSystem {
  id, projectId, type, name,
  status: 'draft'|'calculated'|'in_proposal',
  computed?: ComputedResults,
  bom?: BomItem[],
  totalCost?: number
}

interface KnsSystemConfig extends BaseSystem {
  type: 'KNS';
  data: KnsData;  // см. ниже
}
// и т.д. для FIRE, VNS
```

### Каталог (SKU) — те же модели, что в xlsx архива
- 15-20 насосов: NBW 65-40-250, NBW 200-150-400, WILO NSPG CF50/400, CNP 150WQ180-20-18.5, CV 90-2, SP-2MQHRC, НП25 АРЕОПАГ, ОНВ-50/24, TD65-20G12, и т.д.
- 10 шкафов: ШУФ-223-11к, ШУФС-223-75к, ЩУН-КНС-МАКС, ШУЧ-111/213/113
- ЧРП: PDES0011D-4T, PDES04D0K-4T
- Доп: газоанализатор Хоббит-Т-202, поплавки Овен 10м, датчики давления SP100, блок-боксы, коллекторы, сильфонные муфты

## Расчётный движок (мок, детерминированный)
- `lib/calc/hydraulics.ts` — потери Дарси-Вейсбаха, скорость, Re
- `lib/calc/pumpSelect.ts` — фильтр по типу/среде/Q/H → ранжирование по бренду и цене
- `lib/calc/reservoir.ts` — объём пожарного запаса (Q×t), приёмная камера (СП 32)
- `lib/calc/spec.ts` — сборка BOM из подобранного насоса + ШУ + коллектора + аксессуаров
- `lib/calc/cost.ts` — итог с учётом скидок (40/45/50/30)

**Гарантия:** диапазоны Qmin..Qmax и Hmin..Hmax в каталоге нарезаны так, что для входов из архива возвращается ровно та модель, что в xlsx.

## Структура страниц
```
/                              Dashboard (KPI, последние проекты, топ-клиенты)
/clients                       Список клиентов
/clients/new                   Создать клиента
/clients/[id]                  Карточка клиента
/clients/[id]/edit             Редактирование
/projects                      Список проектов (фильтр по клиенту, статусу)
/projects/new                  Создать проект (выбор клиента или + новый)
/projects/[id]                 Карточка проекта (системы внутри)
/projects/[id]/upload          Drop-zone ТЗ → AI-парсинг → форма
/projects/[id]/systems/new     Выбор типа системы
/projects/[id]/systems/[sid]   Wizard (9 шагов под тип)
/projects/[id]/proposal        Сводное ТКП + экспорт
/catalog                       Каталог SKU
/standards                     Справочник СНиП/ГОСТ
/settings/company              Реквизиты Гидрострой-НН
```

## Wizard — 9 шагов (общая канва, поля разные)
1. Назначение и среда
2. Гидравлический режим (Q, H, неравномерность)
3. Конструктив (корпус / помещение / блок-бокс)
4. Внешние подключения (трубы, кабели, источник)
5. Насосное оборудование
6. Автоматика и управление (ШУ, ЧРП, защиты, диспетчеризация)
7. Безопасность и комплектация
8. Подбор и расчёт (анимация → результат)
9. Превью спецификации (BOM, ТТХ, схема, итог)

Конфиги шагов — `lib/systems/kns.config.ts`, `fire.config.ts`, `vns.config.ts`.

## Моки

### Клиенты (8)
| # | Клиент | ИНН (мок) | Тип | Тэг |
|---|---|---|---|---|
| 1 | ПАО «Акрон» (Великий Новгород) | 5321029508 | PAO | промышленное |
| 2 | ООО «ПСК СПЕЦГАЗ» | 7700000002 | OOO | жилищное |
| 3 | ООО «АкваПром Технологии» | 7700000003 | OOO | промышленное |
| 4 | ООО «МеталлТехСервис» | 7700000004 | OOO | промышленное |
| 5 | ОАО «Тюменский НХК» | 7700000005 | AO | промышленное / лид |
| 6 | ООО «Стройинвест НН» | 7700000006 | OOO | жилищное |
| 7 | ПАО «Газпром нефтехим Салават» | 7700000007 | PAO | промышленное |
| 8 | ИП Иванов А.А. | 770000000888 | IP | мелкий |

### Проекты (4) и системы (9)
| Проект | Клиент | Системы | Σ закупки |
|---|---|---|---|
| П-1: Дорогобуж АКВМ + 552А | ПАО Акрон | 2 пожарки | 2 186 703 ₽ |
| П-2: Саров ЖК Западная | ПСК СПЕЦГАЗ | КНС хоз-быт + ЛНС ливневка | 3 470 124.8 ₽ |
| П-3: Завод водоподготовки | АкваПром Технологии | 5 систем (осадок/промывка/подача/флотошлам/дренаж) | 3 462 391.8 ₽ |
| П-4: Цех гидроиспытаний | МеталлТехСервис | насос ЧРП TD65 | 88 441.1 ₽ |

**Итого: 9 207 660.7 ₽** — KPI на дашборде.

## AI-абстракция
```ts
// lib/ai/parser.ts
interface SpecParser { parseSpec(file: File, hint?: SystemType): Promise<ParsedSpec> }
// MockSpecParser — по имени файла подсовывает заранее заготовленный пресет
// OpenRouterSpecParser — реальный LLM-парсинг (claude-sonnet / gpt-4o-mini)

// lib/ai/imagen.ts
interface SchemaGenerator { generateSchema(prompt: string): Promise<string> }
// MockSchemaGenerator — готовые SVG-плейсхолдеры
// NanoBananaGenerator — генерация через OpenRouter
```

Переключение: `NEXT_PUBLIC_AI_MODE=mock|live`. Ключ `OPENROUTER_API_KEY` — только в `.env.local`, никогда не в коде.

## Документы на выход
1. **ТКП** (HTML→PDF) — печатная страница: шапка с лого, реквизиты обеих сторон, описание систем, спецификация, итог, срок действия
2. **Спецификация Excel** — 1:1 формат архива
3. **Email** (мок-модалка «Письмо отправлено ✓»)

## Принципы реализации
- Wizard — конфиг-driven (декларативно)
- Расчётный модуль чисто отделён от UI (UI вызывает `compute(config)`)
- Все моки — детерминированные, расчёты сходятся с архивом
- Авто-сохранение всех форм в localStorage
- Нормативные подсказки (СНиПы) у нетривиальных полей
