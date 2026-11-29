# Агенты в репозитории сайта smmorbita.ru

Публичная оболочка СММ ШКОЛЫ: https://smmorbita.ru. Код сайта — этот репозиторий.

Рядом, отдельными репозиториями:

- API школы и исходная копия оболочки `web/`: https://github.com/Paulos99/smmorbita-platform (private)
- Игра «ШТАБ» и старый стенд форматов: https://github.com/Paulos99/smm-stand

Общего модуля нет. Связь описана в `specs/000-current-state/spec.md`.

Общие правила команды: репозиторий `Paulos99/grokbot-handover`, файл `AGENTS.md` и конституция `.specify/memory/constitution.md`. В этом проекте те же принципы записаны в `.specify/memory/constitution.md`.

## Перед задачей

1. Прочитать `graphify-out/GRAPH_REPORT.md`.
2. Прочитать `specs/000-current-state/spec.md` и спеку той фичи, которую берёте в работу.
3. Для вопроса по коду смотреть граф: `graphify query`, `graphify path`, `graphify explain` (правило `.cursor/rules/graphify.mdc`).

## Новая работа

Только так, по шагам, каждый шаг смотреть перед следующим:

`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`

`specs/000-current-state/tasks.md` — реестр долгов, не очередь на implement.

## После крупных правок кода

Пересобрать граф из корня:

```bash
graphify update .
```

Полная пересборка кода без ключа LLM:

```bash
GRAPHIFY_BACKEND=none graphify extract . --code-only
graphify cluster-only . --no-label
```

Семантика markdown и картинок в этой среде не строилась: нет ключа модели. Не подставлять другой ключ в репозиторий. Кэш и маркер с путём машины не коммитить.

## Выкладка

Pages берёт весь корень `main`, не отдельную папку сборки. `index.html` не подменять. Новые служебные папки не добавлять в `SHELL` внутри `sw.js`. `build.py` здесь не запускать.

Секреты не коммитить.
