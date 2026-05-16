# Backlog

Roadmap развития Charmonye Landkit. Это локальный kit-level файл, не входит в `template/` и не хранит данные клиентских проектов.

Backlog фиксирует будущие раунды улучшений. Детальные текущие задачи стоит выносить в `TASKS.md` только если пользователь явно просит завести task tracking.

## Активный backlog

Нет активных запланированных раундов.

Закрытые раунды 1-4 зафиксированы в:

- `template/CHANGELOG.md`
- `projects/bulgakovo_demo/CHANGELOG.md`
- `projects/bulgakovo_demo/99_project_logs/WORK_LOG.md`

## Отложено

- **Agent adapter layer** — пока не реализуем. В `TECHNICAL_READINESS.md` уже описано, что kit может стать file-first памятью/workflow-контрактом для отдельного агента, Telegram/messenger-интерфейса, desktop-agent, CAD/export automation или другой orchestration layer. Реализация должна быть отдельным adapter layer, а не частью базового portable template. Вернуться к оценке только если у Claude, OpenAI/Codex или других зрелых AI-инструментов стабилизируется переносимый формат agent plugins / skills / custom assistants, который можно подключить без ломки file-first структуры.

- **AI ecosystem watchlist** — периодически смотреть обновления Claude, OpenAI/Codex/Assistants, Cursor/agent tooling и схожих инструментов, но не копировать enterprise-функции напрямую. Полезными считать только переносимые workflow-паттерны, которые усиливают landkit: запуск project-local skills, проверка источников, audit gates, handoff, шаблоны задач и контроль переходов между стадиями. Claude Financial Services зафиксирован как пример enterprise-витрины, из которой сейчас ничего не переносим.

- **Landkit doctor / integrity check** — возможный будущий скрипт или skill для проверки целостности kit/project. Проверять наличие обязательных файлов, соответствие `SKILLS_INDEX.md` фактической папке `skills/`, битые ссылки в индексах, случайные клиентские данные в `template/`, базовую структуру stage folders и готовность проекта к следующему шагу. Реализовывать только если это уменьшит ручные ошибки при копировании/ведении проектов.

- **Review/audit skills** — возможные будущие проверочные skills, не генераторы: `concept-source-review`, `documentation-audit`, `delivery-audit`. Цель — контроль качества перед переходом между стадиями: AI-концепт против плана/фото/ограничений, документация против approval/scope, финальная выдача против delivery checklist. Добавлять только если существующих README/checklist уже недостаточно.

- **Evidence/source ledger** — возможное усиление учета источников для цен, поставщиков, нормативов, ограничений участка, клиентских решений и спорных допущений. Формат оценить позже; базовый принцип — фиксировать утверждение, источник, дату доступа, применимость к проекту и риск. Не внедрять как отдельную бюрократию, если достаточно текущих таблиц stage-файлов.
