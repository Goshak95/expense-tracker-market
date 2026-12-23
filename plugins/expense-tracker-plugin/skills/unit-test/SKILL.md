---
name: unit-test
description: Пишет unit-тесты на один файл исходников, переданный аргументом, по правилам репозитория — Jest + `@nestjs/testing` для `apps/api`, Vitest + Testing Library для `apps/web`, все внешние зависимости замоканы, тесты лежат рядом с файлом и реально прогоняются. Если в воркспейсе ещё нет тест-раннера — предлагает его настроить. Используй, когда пользователь просит покрыть файл тестами («напиши тесты на …», «добавь unit-тесты для …», «покрой тестами …»).
argument-hint: '[путь к файлу]'
allowed-tools:
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - Bash(git status *)
  - Bash(npm run test *)
  - Bash(npx jest *)
  - Bash(npx vitest *)
  - Bash(npx eslint *)
  - Bash(npx prettier *)
  - PowerShell(git status *)
  - PowerShell(npm run test *)
  - PowerShell(npx jest *)
  - PowerShell(npx vitest *)
  - PowerShell(npx eslint *)
  - PowerShell(npx prettier *)
---

# Добавление unit-тестов

Покрывает unit-тестами один файл исходников. Тестируется **поведение публичного API
файла** (экспортируемые функции, методы класса, отрисовка компонента), а не его внутренности.
Сам тестируемый файл skill не меняет — ни рефакторингом «под тесты», ни исправлением
найденных багов.

## 1. Разбор аргументов

`$ARGUMENTS` — путь к файлу, от корня репозитория или абсолютный.

- $0 — путь к тестируемому файлу. Обязателен.

Примеры:

```
/unit-test apps/api/src/transactions/transactions.service.ts
/unit-test apps/web/src/features/transaction-create/model/schema.ts
/unit-test apps/web/src/entities/transaction/ui/transaction-row.tsx
```

Путь не передан → спроси, какой файл покрыть, и остановись. Файл не существует → сообщи
и остановись.

## Алгоритм выполнения

1. **Определи воркспейс** по префиксу пути: `apps/api` → `@repo/api`, `apps/web` →
   `@repo/web`, `packages/shared` → `@repo/shared`. Прочитай `CLAUDE.md` этого воркспейса
   (`apps/api/CLAUDE.md` или `apps/web/CLAUDE.md`) — в них конвенции, которые тесты должны
   проверять (проверка владельца ресурса, маппинг `Decimal` → `number`, cookie-авторизация
   и т. д.).

2. **Проверь, есть ли что тестировать.** Остановись и объясни почему, если файл:
   - уже тест (`*.spec.ts`, `*.test.ts(x)`);
   - содержит только типы/интерфейсы (`model/types.ts`, `packages/shared/src/index.ts`);
   - barrel-файл, который только реэкспортирует (`index.ts`, `server.ts` слайса);
   - Nest-модуль (`*.module.ts`), `main.ts`, конфиг, `layout.tsx` без логики.

   Если рядом уже лежит тест на этот файл — прочитай его и дополняй недостающие случаи,
   а не переписывай с нуля.

3. **Проверь тест-раннер воркспейса**: есть ли скрипт `test` в `package.json` воркспейса
   и конфиг раннера. Если нет — перейди к разделу «Настройка раннера» и вернись сюда
   только после успешной настройки.

4. **Изучи файл и его зависимости.** Прочитай файл целиком, затем всё, что он импортирует
   из проекта (сервисы, DTO, типы из `@repo/shared`, схемы). Составь список:
   - публичных функций/методов и их веток (`if`, `throw`, ранние `return`, `??`, `?.`);
   - внешних зависимостей, которые надо замокать (Prisma, `fetch`, `next/headers`,
     Server Actions, `bcrypt`, `JwtService`);
   - граничных случаев (пустой список, `null`, чужой ресурс, последняя страница пагинации,
     невалидный ввод).

5. **Напиши тесты** по правилам из разделов «Где лежат тесты», «Что тестировать по типу
   файла» и «Правила тестов».

6. **Прогони только новый файл тестов**:
   - api: `npm run test --workspace=@repo/api -- <путь к spec от apps/api>`
   - web: `npm run test --workspace=@repo/web -- <путь к test от apps/web>`

   Упал тест из-за ошибки в самом тесте — исправь тест. Упал из-за бага в тестируемом
   файле — **не подгоняй ожидание под баг**: пометь тест `it.skip` с комментарием
   `// BUG: <что не так>` и сообщи о баге в итоговом отчёте.

7. **Приведи файл тестов в порядок**: `npx prettier --write <файл тестов>` и
   `npx eslint <файл тестов>`. Ошибки линта исправь.

8. **Выведи отчёт** (см. «Итоговый отчёт»).

## Настройка раннера

Выполняется один раз на воркспейс. Установка пакетов меняет `package.json` и
`package-lock.json`, поэтому **сначала покажи пользователю план (пакеты, файлы, скрипты)
и дождись подтверждения**. Отказ → остановись.

### `apps/api` — Jest

Стандартный стек Nest.

- Пакеты: `npm install -D jest ts-jest @types/jest @nestjs/testing --workspace=@repo/api`
  (`@nestjs/testing` — той же мажорной версии, что `@nestjs/core`, сейчас 10).
- Конфиг — ключ `jest` в `apps/api/package.json`:

  ```json
  "jest": {
    "rootDir": "src",
    "testEnvironment": "node",
    "testRegex": ".*\\.spec\\.ts$",
    "transform": { "^.+\\.ts$": "ts-jest" },
    "moduleFileExtensions": ["ts", "js", "json"],
    "moduleNameMapper": {
      "^@repo/shared$": "<rootDir>/../../../packages/shared/src/index.ts"
    }
  }
  ```

- Скрипт: `"test": "jest"`.
- `tsconfig.build.json` уже исключает `**/*spec.ts` — spec-файлы в `dist` не попадут.
- В `apps/api/tsconfig.json` добавь `"types": ["jest", "node"]`, иначе `describe`/`expect`
  не будут видны TypeScript.

### `apps/web` — Vitest

Jest плохо дружит с ESM-пакетами Next 16, Vitest работает из коробки.

- Пакеты: `npm install -D vitest @vitejs/plugin-react vite-tsconfig-paths jsdom
  @testing-library/react@^16 @testing-library/dom @testing-library/user-event
  @testing-library/jest-dom --workspace=@repo/web` (React в проекте 18 — RTL 16 его
  поддерживает).
- Конфиг `apps/web/vitest.config.mts`:

  ```ts
  import react from '@vitejs/plugin-react';
  import tsconfigPaths from 'vite-tsconfig-paths';
  import { defineConfig } from 'vitest/config';

  export default defineConfig({
    plugins: [tsconfigPaths(), react()],
    test: {
      environment: 'jsdom',
      globals: true,
      setupFiles: ['./vitest.setup.ts'],
      include: ['src/**/*.test.{ts,tsx}'],
    },
  });
  ```

- `apps/web/vitest.setup.ts`: `import '@testing-library/jest-dom/vitest';` и
  `vi.mock('server-only', () => ({}));` — иначе импорт любого `server.ts` или
  `api/*.ts` падает вне Next.
- В `apps/web/tsconfig.json` добавь `"types": ["vitest/globals",
  "@testing-library/jest-dom"]`.
- Скрипт: `"test": "vitest run"`.

### Корень и документация

- В корневой `package.json` добавь `"test": "npm run test --workspaces --if-present"`.
- Проверь, что `npm run build` и `npm run lint` из корня по-прежнему проходят.
- Обнови всё, где сказано, что тест-раннера нет: таблицу команд и фразу «No test runner is
  configured yet» в корневом `CLAUDE.md`, раздел команд и чеклист перед PR в
  `.claude/docs/developer-guide.md`, `CLAUDE.md` воркспейса, раздел «Проверка» в
  `.claude/skills/pr/SKILL.md` (там появится строка `npm run test`).

## Где лежат тесты

Рядом с тестируемым файлом, тем же именем:

| Воркспейс  | Файл                            | Тест                                 |
| ---------- | ------------------------------- | ------------------------------------ |
| `apps/api` | `transactions.service.ts`       | `transactions.service.spec.ts`       |
| `apps/web` | `model/schema.ts`               | `model/schema.test.ts`               |
| `apps/web` | `ui/create-category-dialog.tsx` | `ui/create-category-dialog.test.tsx` |

Тесты из слайса FSD не экспортируются через его `index.ts`.

## Что тестировать по типу файла

### `apps/api`

- **Сервис** (`*.service.ts`) — через `Test.createTestingModule`, `PrismaService`
  подменяется объектом с `jest.fn()` только на используемые методы
  (`{ provide: PrismaService, useValue: prismaMock }`). Проверяй: что уходит в Prisma
  (`where` с `userId` — владение ресурсом), что возвращается наружу (маппинг `Decimal` →
  `number`, форма DTO), исключения (`NotFoundException`, `ConflictException`,
  `UnauthorizedException`) на чужих и отсутствующих ресурсах, расчёт пагинации и итогов.
- **Контроллер** (`*.controller.ts`) — сервис замокан; проверяй, что метод контроллера
  передаёт в сервис `userId` текущего пользователя и параметры запроса и возвращает его
  результат. Guard'ы и `ValidationPipe` здесь не проверяются.
- **DTO** (`dto/*.dto.ts`) — `plainToInstance` + `validate` из `class-validator`:
  валидный объект без ошибок, по отдельному случаю на каждое правило (пропущенное поле,
  неверный тип, граница `@Min`/`@Max`, трансформация query-строк в числа).
- **Guard / strategy / decorator** — вызывай `validate()` / `canActivate()` / фабрику
  декоратора напрямую с замоканным `ExecutionContext`.
- `bcrypt` и `JwtService` мокай, реальное хеширование в unit-тестах не нужно.

### `apps/web`

- **Zod-схема** (`model/schema.ts`) — `safeParse`: валидные данные, каждое правило
  отдельно, тексты ошибок, которые увидит пользователь.
- **Server Action / серверный запрос** (`api/*.ts`) — мокай `global.fetch`
  (`vi.stubGlobal`) и `next/headers` (`cookies()`); проверяй URL на `API_URL`,
  заголовок `Authorization` из cookie, обработку не-2xx ответов и
  `revalidatePath`/`redirect` (мок `next/cache`, `next/navigation`).
- **Route Handler** (`app/api/**/route.ts`) — вызывай экспортированный `POST` с
  `new Request(...)`, проверяй статус ответа и выставленные cookie.
- **Клиентский компонент** (`ui/*.tsx`) — `render` + `screen` + `userEvent`; Server
  Actions, которые он вызывает, мокай через `vi.mock` на модуль. Проверяй то, что видит
  пользователь: текст, состояние кнопок, ошибки валидации, вызов action с нужными данными.
- **Async Server Component** (`page.tsx`, серверные виджеты) — RTL его не отрисует.
  Не тестируй сам компонент; предложи вынести логику в функцию и остановись.

## Правила тестов

- **Никаких реальных БД, сети и cookie** — всё внешнее мокается. Тест, которому нужен
  запущенный Postgres, — не unit-тест.
- Один `describe` на файл, вложенный `describe` на каждую функцию/метод, `it` на каждый
  случай. Названия `describe`/`it` — на русском, описывают поведение:
  `it('бросает NotFoundException, если транзакция принадлежит другому пользователю')`.
- Структура Arrange / Act / Assert, пустая строка между блоками. Моки сбрасываются в
  `beforeEach` (`jest.clearAllMocks()` / `vi.clearAllMocks()`).
- Тестовые данные — фабрика в начале файла (`const makeTransaction = (overrides = {}) =>
  ({ ... })`), а не копипаста объектов по всему файлу. Типы — из `@repo/shared`
  (в `apps/api` — только `import type`).
- Проверяй результат и значимые вызовы (`toHaveBeenCalledWith`), а не количество
  внутренних вызовов, которые могут поменяться при рефакторинге.
- Не пиши snapshot-тесты и не тестируй сторонние библиотеки (Prisma, Zod, Radix).
- Стиль — как в остальном коде: `singleQuote`, `printWidth: 100`.

## Итоговый отчёт

```markdown
**Файл тестов:** `<путь>` (новый / дополнен)

**Покрытые случаи:**

- `<метод/функция>` — <перечень случаев>

**Прогон:** `<команда>` — <N passed, M skipped>

**Найденные баги:** <описание и `it.skip` с пометкой BUG; «нет», если не найдено>

**Не покрыто:** <что и почему, например async Server Component или приватная логика>
```

Если настраивался раннер — отдельной строкой перечисли установленные пакеты и изменённые
файлы конфигурации и документации. Коммит в задачу skill не входит — предложи `/commit`.
