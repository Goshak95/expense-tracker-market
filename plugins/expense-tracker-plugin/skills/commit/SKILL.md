---
name: commit
description: Commits the current changes to a feature branch following this repo's rules — GitHub Flow branch (never master), Conventional Commits with a Russian third-person description, workspace scope. Use whenever you are about to run `git commit` in this repo, or the user asks to commit ("закоммить", "сделай коммит", "commit в ветку").
argument-hint: '[optional hint: scope, type or what the commit is about]'
model: sonnet
effort: low
allowed-tools:
  - Read
  - Write
  - Bash(git branch *)
  - Bash(git checkout -b *)
  - Bash(git status *)
  - Bash(git diff *)
  - Bash(git add *)
  - Bash(git commit *)
  - Bash(git log *)
  - Bash(npm run lint)
  - Bash(npm run format)
  - PowerShell(git branch *)
  - PowerShell(git checkout -b *)
  - PowerShell(git status *)
  - PowerShell(git diff *)
  - PowerShell(git add *)
  - PowerShell(git commit *)
  - PowerShell(git log *)
  - PowerShell(npm run lint)
  - PowerShell(npm run format)
---

# Commit to a branch

Repo-wide rules for committing. Branching and PR flow stay in the root `CLAUDE.md`;
this skill owns everything about the commit itself.

## 1. Make sure you are on a feature branch

Run `git branch --show-current`.

- **Never commit directly to `master`.** If you are on `master`, create a branch off it first:
  `git checkout -b <type>/<kebab-case-description>`.
- Branch name: `<type>/<kebab-case-description>`, using the same `<type>` values as commits
  (see below); the description is in **English** regardless of the commit language.
  `feature/...` is also acceptable for larger, multi-commit efforts
  (e.g. `feature/main-dashboard-ui`).
- If you are already on a feature branch, commit there — don't create a new one unless the
  change is unrelated to that branch's purpose (then ask the user).

## 2. Look at what is being committed

Context:
Project status: !`git status`

- `git diff` (plus `git diff --staged` if something is already staged).
- Stage files **by path**, not `git add -A` / `git add .` — don't sweep in unrelated
  changes, `.env` files or local artifacts.
- One logical change per commit. If the diff mixes workspaces or concerns (e.g. backend
  endpoint + frontend screen), split it into separate commits — scope follows the workspace.
- If code changed, run `npm run lint` from the root before committing. After
  `npx shadcn@latest add …`, run `npm run format` first (the generator ignores `.prettierrc`).

## 3. Write the message

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
`<type>(<scope>): <description>`.

- **Type** is one of `feat`, `fix`, `refactor`, `docs`, `chore`, `test`, `style`, `perf` —
  in English, lowercase.
- **Scope** is the workspace touched: `web`, `api`, `shared`, or omitted for changes spanning
  the whole repo (root configs, CI, docs at the top level).
- **Description** is in Russian, third-person singular present tense (`добавляет`,
  `исправляет`, `убирает` — matches the style of pre-existing commits in this repo, e.g.
  `Добавляет JWT авторизацию`), lowercase, no trailing period.
- A body is optional; when used, wrap at roughly 72 columns and explain _why_, not _what_ —
  the diff already shows what changed.
- End the message with the attribution trailer from the system instructions, if one is given.

Examples:

```
feat(web): добавляет согласие с условиями на форму регистрации
fix(api): исправляет границы месяца в сводке
docs: разделяет CLAUDE.md по воркспейсам
```

Earlier commits predate the `<type>(<scope>):` prefix — keep their Russian
third-person-present style for the description, but always add the prefix going forward.

## 4. Commit

Cyrillic in inline `-m` arguments is fragile in PowerShell, so write the message to a file in
the scratchpad directory and commit with `git commit -F <file>`. Then show `git log --oneline -1`.

- Never skip hooks (`--no-verify`) and never amend a commit the user didn't ask to amend.
- **Don't push unless the user asks.** When pushing, use `git push -u origin <branch>`; if it
  fails with `Permission denied (publickey)`, use the HTTPS fallback from the
  "Pull requests" section of the root `CLAUDE.md`.
