---
name: pr
description: Открывает pull request на GitHub в `master` из feature-ветки по правилам репозитория — заголовок в формате Conventional Commits с описанием на русском, тело на русском по реальному дифу, таблица эндпоинтов, раздел «Проверка» с реально запущенными lint/build. Принимает заголовок PR и ветку аргументами. Используй, когда пользователь просит открыть PR («сделай PR», «открой pull request», «создай пулл-реквест»).
argument-hint: '[title] [branch, default: master]'
allowed-tools:
  - Bash(git branch *)
  - Bash(git status *)
  - Bash(git log *)
  - Bash(git diff *)
  - Bash(git rev-parse *)
  - Bash(git ls-remote *)
  - Bash(git fetch *)
  - Bash(git push *)
  - Bash(git -c credential.helper=* push *)
  - Bash(gh pr list *)
  - Bash(gh pr view *)
  - Bash(gh pr create *)
  - PowerShell(git branch *)
  - PowerShell(git status *)
  - PowerShell(git log *)
  - PowerShell(git diff *)
  - PowerShell(git rev-parse *)
  - PowerShell(git ls-remote *)
  - PowerShell(git fetch *)
  - PowerShell(git push *)
  - PowerShell(git -c credential.helper=* push *)
  - PowerShell(gh pr list *)
  - PowerShell(gh pr view *)
  - PowerShell(gh pr create *)
---

# Создание pull request

Открывает PR из feature-ветки в `master`. Сами правила PR описаны в разделе
«Pull requests» корневого `CLAUDE.md`; этот skill — порядок действий, который их применяет.
Коммиты не входят в задачу skill — если есть незакоммиченные изменения, остановись и
предложи `/commit`.

## 1. Разбор аргументов

`$ARGUMENTS` имеет вид `[title] [branch]`:

- $0 — всё, что после ветки (или вся строка, см. выше). Может быть пустым.
- $1 — целевая ветка, по умолчанию `master`. Может быть пустым.

Примеры:

```
/pr "feat(web): добавляет фильтр транзакций по категории" feat/category-filter
/pr "feat/category-filter"
/pr "feat(web): добавляет фильтр транзакций по категории"
/pr
```

По умолчанию: нет ветки → текущая ветка (`git branch --show-current`); нет заголовка →
составить его по дифу на шаге 5.

## Подготовка
1. Проверь, что ветка готова:
  !`bash ${CLAUDE_SKILLS_DIR}/scripts/validate.sh`
2. Получи diff от базовой ветки:
  !`git diff ${ARGUMENTS:-main}..HEAD`
3. Получи список коммитов от базовой ветки:
  !`git log ${ARGUMENTS:-main}..HEAD --oneline`

## Используя данные выше заполни шаблон
Используя данные выше - заполни шаблон из [template.md](template.md).
Посмотри пример хорошего PR:
[examples/good-pr.md](examples/good-pr.md)

## Создание PR

Создай PR командой:
gh pr create \
 --title "$0 или сгенерированный title" \
 --body "заполненный шаблон" \
 --base "${ARGUMENTS:-main}"

## Правила

- Заголовок по conventional commits
- Если ветка не запушена:
  git push --set-upstream origin HEAD
