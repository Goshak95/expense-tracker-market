---
name: layout-check
description: Проверяет вёрстку `apps/web` на desktop (1440×900) и mobile (375×812) через Playwright MCP — открывает затронутые изменением страницы, снимает скриншоты, ищет горизонтальный скролл, вылезающие за экран элементы и ошибки в консоли, затем отчитывается таблицей «страница × экран». Используй сразу после любого изменения UI во фронтенде (`apps/web/src/**/*.tsx`, `globals.css`, `shared/ui`), перед коммитом такого изменения, а также когда пользователь просит проверить вёрстку или адаптив («проверь вёрстку», «как выглядит на мобилке», «проверь адаптив»).
argument-hint: '[маршрут …] — по умолчанию маршруты, затронутые текущим дифом'
model: sonnet
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(curl *)
  - Bash(lsof *)
  - mcp__playwright__browser_navigate
  - mcp__playwright__browser_resize
  - mcp__playwright__browser_snapshot
  - mcp__playwright__browser_take_screenshot
  - mcp__playwright__browser_evaluate
  - mcp__playwright__browser_click
  - mcp__playwright__browser_fill_form
  - mcp__playwright__browser_type
  - mcp__playwright__browser_press_key
  - mcp__playwright__browser_wait_for
  - mcp__playwright__browser_console_messages
  - mcp__playwright__browser_close
---

# Проверка вёрстки desktop + mobile

Открывает страницы фронтенда в браузере Playwright MCP в двух размерах экрана, снимает
скриншоты, **смотрит на них** и прогоняет автоматические проверки. Задача skill — поймать
сломанную вёрстку до коммита, а не задокументировать её.

## 1. Аргументы

`$ARGUMENTS` — необязательный список маршрутов (`/dashboard /login`). Не переданы — маршруты
выводятся из дифа (шаг 2).

## 2. Какие страницы проверять

Возьми изменённые файлы фронтенда — незакоммиченные и коммиты ветки относительно `master`:

```bash
git status --porcelain -- apps/web
git diff --name-only master...HEAD -- apps/web
```

Сопоставь файлы с маршрутами (слои FSD описаны в `apps/web/CLAUDE.md`):

| Что изменилось                                                                                                                                                          | Маршруты                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `views/dashboard`, `widgets/*` (кроме `auth-form-card`), `features/transaction-*`, `features/category-create`, `features/auth-logout`, `entities/*/ui`, `app/dashboard` | `/dashboard`                                                   |
| `views/login`, `features/auth-by-email`                                                                                                                                 | `/login`                                                       |
| `views/register`, `features/auth-register`                                                                                                                              | `/register`                                                    |
| `widgets/auth-form-card`, `app/(auth)`                                                                                                                                  | `/login`, `/register`                                          |
| `app/(legal)`                                                                                                                                                           | `/terms`, `/privacy`                                           |
| `shared/ui/*`, `shared/lib/*`, `app/layout.tsx`, `app/globals.css`, `app/providers.tsx`                                                                                 | все: `/login`, `/register`, `/dashboard`, `/terms`, `/privacy` |

Не уверен, где используется компонент, — найди импорты через Grep по имени слайса.
Изменения только в `api/`, `model/`, `proxy.ts`, `*.ts` без разметки вёрстку не трогают:
скажи об этом и остановись. Пути маршрутов бери из `ROUTES` в
`apps/web/src/shared/config/routes.ts`, а не из памяти.

Если изменение затрагивает диалог (`create-transaction-dialog`, `create-category-dialog`),
выпадающее меню (`user-menu`) или другое состояние, которое видно только после клика, —
проверь и его: открой и сними отдельно (шаг 5).

## 3. Предусловия

1. **Серверы.** Проверь, что подняты web и api:

   ```bash
   curl -s -o /dev/null -w '%{http_code}' http://localhost:3200/login
   curl -s -o /dev/null -w '%{http_code}' http://localhost:3201/health
   ```

   Не отвечают — **не поднимай их сам**: попроси пользователя запустить `npm run dev:web`
   и `npm run dev:api` в отдельных терминалах (и `npm run db:up`, если не поднята база) и
   остановись. Для `/login`, `/register`, `/terms`, `/privacy` достаточно одного web.

2. **Авторизация для `/dashboard`.** Без cookie `proxy.ts` уведёт на `/login`. Входи через UI
   тестовым пользователем:
   - email `layout-check@example.test`, пароль `layout-check-123`, имя `Проверка Вёрстки`;
   - сначала `/login`; вход отклонён (ошибка в `<Alert>` над формой) → один раз зарегистрируй его через
     `/register` и продолжай.

   Логин и пароль пользователя из чата или `.env` не используй. Сессия живёт 15 минут —
   редирект на `/login?reason=expired` посреди проверки означает войти заново.

3. **Данные.** Пустой список трат не показывает вёрстку строк и пагинации. Если изменение
   касается списка, а у тестового пользователя трат нет, — создай 2–3 траты (одну с длинным
   описанием) через диалог «Добавить трату». Это локальная dev-база, другие данные не трогай.

## 4. Размеры экранов

| Имя       | Ширина × высота | Что имитирует                         |
| --------- | --------------- | ------------------------------------- |
| `desktop` | 1440 × 900      | ноутбук/монитор                       |
| `mobile`  | 375 × 812       | iPhone, самая узкая из массовых ширин |

Размер задаётся `browser_resize` **до** `browser_navigate` (или перезагрузкой после ресайза),
чтобы серверная разметка и клиентские хуки посчитались под нужную ширину.

## 5. Проверка одной страницы на одном экране

Для каждой пары «маршрут × экран»:

1. `browser_resize` → `browser_navigate` на `http://localhost:3200<маршрут>` →
   `browser_wait_for` пропадания скелетонов (или 1–2 секунды, если ждать нечего).
2. Скриншот всей страницы:
   `browser_take_screenshot` с `fullPage: true`, `scale: "css"` и
   `filename: ".playwright-mcp/layout-check/<маршрут без слэшей>-<экран>.png"`
   (`/dashboard` → `dashboard-mobile.png`). MCP пишет только внутрь проекта — путь в
   scratchpad он отклонит.
3. **Открой скриншот через Read и посмотри на него.** Автопроверки не видят наложений и
   обрезанного текста — это ловит только взгляд.
4. Автопроверка через `browser_evaluate`:

   ```js
   () => {
     const vw = document.documentElement.clientWidth;
     const overflow = document.documentElement.scrollWidth - vw;
     const offenders = [...document.querySelectorAll('body *')]
       .filter((el) => {
         const r = el.getBoundingClientRect();
         return r.width > 0 && (r.right > vw + 1 || r.left < -1);
       })
       .slice(0, 10)
       .map((el) => ({
         tag: el.tagName.toLowerCase(),
         cls: (el.getAttribute('class') || '').slice(0, 80),
         text: (el.textContent || '').trim().slice(0, 40),
         right: Math.round(el.getBoundingClientRect().right),
       }));
     const smallTargets =
       vw < 768
         ? [...document.querySelectorAll('button, a, [role="button"], input, select')]
             .filter((el) => {
               const r = el.getBoundingClientRect();
               return r.width > 0 && (r.height < 32 || r.width < 32);
             })
             .slice(0, 10)
             .map((el) =>
               (el.getAttribute('aria-label') || el.textContent || el.tagName).trim().slice(0, 40),
             )
         : [];
     return { vw, overflow, offenders, smallTargets };
   };
   ```

   `overflow > 0` — горизонтальный скролл, это всегда дефект. `offenders` подсказывает,
   какой элемент его даёт. Элементы внутри намеренно скроллящихся контейнеров
   (`overflow-x-auto`) и скрытые за экраном (`sr-only`, закрытые меню) — не дефект,
   отфильтруй их по классам.

5. `browser_console_messages` — ошибки (`error`) и предупреждения о гидрации
   (`Hydration failed`, `did not match`) фиксируй в отчёте.
6. **Интерактивные состояния**, если их касается изменение: открой диалог/меню через
   `browser_snapshot` → `browser_click`, сделай скриншот `…-<экран>-<состояние>.png` и проверь,
   что диалог целиком помещается в экран на mobile, кнопки подтверждения видны без
   прокрутки страницы под ним, поля не обрезаны. Закрой его (`Escape`) перед следующим
   шагом. Ничего не отправляй и не удаляй, кроме тестовых данных из шага 3.

## 6. На что смотреть на скриншотах

- горизонтальный скролл, элементы за правым краем, сжатые в столбик слова;
- наложение элементов друг на друга, текст поверх иконок, обрезанный текст без `…`;
- длинные значения (email в меню профиля, описание траты, крупная сумма) — ломают ли строку;
- шапка и тулбар на mobile: кнопки переносятся аккуратно, а не уезжают;
- пагинация и строки списка на 375 px: сумма и кнопка удаления не выдавлены;
- формы входа/регистрации: карточка не шире экрана, поля во всю ширину, отступы от краёв;
- отступы и выравнивание на desktop: контент не растянут на 1440 px без `max-w-*`;
- пустые и skeleton-состояния не прыгают по высоте относительно загруженных.

## 7. Что делать с найденным

- **Дефект внесён текущим изменением** (видно по дифу) — исправь его в коде, соблюдая
  конвенции `apps/web/CLAUDE.md` (Tailwind-утилиты, breakpoints `sm:`/`md:`, без
  инлайн-стилей), и перепроверь **только** затронутые пары «маршрут × экран».
  Не больше двух итераций правок — дальше отчитайся и спроси.
- **Дефект был до изменения** — не чини молча, вынеси в отчёт отдельным пунктом.

## 8. Завершение

1. `browser_resize` обратно на 1440 × 900 и `browser_close`.
2. Отчёт пользователю — коротко:

   ```
   Вёрстка: /dashboard, /login

   | Маршрут    | desktop | mobile                                |
   | ---------- | ------- | ------------------------------------- |
   | /dashboard | ок      | исправлено: сумма вылезала за экран   |
   | /login     | ок      | ок                                    |

   Было до изменения: …
   Консоль: …
   Скриншоты: /Users/…/expense-tracker/.playwright-mcp/layout-check/
   ```

   Путь к скриншотам — абсолютный. Ничего не проверил (серверы не подняты, вход не удался)
   — так и скажи, не пиши «ок».
