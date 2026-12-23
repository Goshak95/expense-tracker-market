---
name: standup
description: Builds a detailed standup report (in Russian) of what was done yesterday in this repo — commits across all branches, PRs opened/merged, work in progress. Manual only, run as /standup.
argument-hint: '[date YYYY-MM-DD | from..to] — defaults to the previous working day'
disable-model-invocation: true
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git config *)
  - Bash(git log *)
  - Bash(git show *)
  - Bash(git branch *)
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(gh pr list *)
  - Bash(gh pr view *)
  - PowerShell(git config *)
  - PowerShell(git log *)
  - PowerShell(git show *)
  - PowerShell(git branch *)
  - PowerShell(git status *)
  - PowerShell(git diff *)
  - PowerShell(gh pr list *)
  - PowerShell(gh pr view *)
---

# Standup report

Produce a report of what the user did during the reporting period, detailed enough to read
out at a standup or paste into a status update. This skill is **read-only**: never commit,
checkout, stash, fetch or change anything.

## 1. Determine the period

- `$ARGUMENTS` is a date (`YYYY-MM-DD`) → report that day only.
- `$ARGUMENTS` is a range (`YYYY-MM-DD..YYYY-MM-DD`) → report that inclusive range.
- Empty → **yesterday**, relative to today's date from the environment. If today is Monday,
  cover Friday through Sunday, so weekend work is not lost.

Compute the dates yourself and pass explicit local boundaries to git, e.g.
`--since="2026-09-27 00:00" --until="2026-09-28 00:00"`. Don't rely on `--since=yesterday`
— it means "24 hours ago", not the calendar day.

## 2. Collect the facts

Filter by the current user: `git config user.name` (and `user.email`).

1. **Commits on every branch**, local and remote-tracking, without merge commits:

   ```
   git log --all --no-merges --author="<name>" --since="<from>" --until="<to>" \
     --date=format:"%Y-%m-%d %H:%M" --format="%h|%ad|%D|%s" --reverse
   ```

   Commits reachable from several branches are listed once — dedupe by hash.

2. **Which branch each commit belongs to**: `git branch -a --contains <hash>` (prefer the
   feature branch over `master`).

3. **What each commit actually changed**: `git show --stat --format="%B" <hash>`, and for
   non-trivial commits read the diff (`git show <hash> -- <path>`). Subjects alone are not
   enough — the report must say _what_ was built and _why_, using the commit body, the diff,
   and the matching `CHANGELOG.md` entry if there is one.

4. **Pull requests** (skip silently if `gh` is unavailable or not authenticated):

   ```
   gh pr list --author "@me" --state all --search "updated:<from>..<to>" \
     --json number,title,state,headRefName,createdAt,mergedAt,url
   ```

   Classify each as opened / merged / updated within the period.

5. **Work in progress**: `git status --short` and `git branch --show-current` — uncommitted
   changes go under "В работе", never under "Сделано".

If there are no commits and no PRs in the period, say so plainly and show the date of the
most recent commit by the user instead of inventing activity.

## 3. Write the report

Output directly in the chat, in **Russian**, in Markdown. Don't write it to a file.

```markdown
## Стендап за <день недели>, <DD.MM.YYYY>

### Сделано

**<Задача / фича — по ветке или PR>** (`<branch>`, PR #N — <статус>)

- <Что сделано, человеческим языком: какая функциональность появилась или что исправлено,
  в каком воркспейсе (web / api / shared), какие эндпоинты или экраны затронуты.>
- <Почему так — если в коммите или CHANGELOG есть обоснование.>
- Коммиты: `<hash>` <subject>, …

### Pull requests

| PR  | Название | Статус | Ветка |
| --- | -------- | ------ | ----- |

### В работе

- <Текущая ветка и незакоммиченные изменения — кратко, по файлам/областям.>

### Планы на сегодня

- <Логичное продолжение: открыть PR по готовой ветке, доделать незакоммиченное и т. п.
  Помечай как предположение.>

### Блокеры

- Нет / <если видны: упавшая проверка, конфликт с master, ветка без PR давно и т. п.>
```

Rules for the content:

- Group by task (branch / PR), not chronologically commit by commit.
- Describe outcomes, not files: "добавлен эндпоинт `GET /transactions/summary` со сводкой
  за месяц", not "изменён transactions.controller.ts".
- Include every commit of the period — nothing is dropped, but small related commits
  (formatting, typo fixes) are folded into the item they belong to.
- Don't invent motivation or results that aren't in commits, diffs, PRs or the CHANGELOG.
- Omit the "Pull requests" section when there are none; keep "Блокеры" with "Нет".
