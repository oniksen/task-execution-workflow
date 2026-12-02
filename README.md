# task-execution-workflow

OpenCode skill: workflow for implementing a task — agree on a design document,
choose execution mode (native vs sub-agents) and review cadence, create a branch,
execute with a live TODO list, and optionally delete the design doc.

## Установка

Скопируйте каталог .opencode/skills/task-execution-workflow/ в ваш проект:

`
.opencode/skills/task-execution-workflow/SKILL.md
`

После этого скилл будет доступен в харнесе OpenCode и подхватится автоматически
по описанию, когда запрос пользователя совпадает с триггерами: реализация
фичи/задачи, написание дизайн-документа или плана, а также доработка, продолжение,
декомпозиция или исполнение уже существующего документа — в том числе созданного
другими скилами (brainstorming, writing-plans, plan mode).

## Содержимое

- SKILL.md — описание и шаги workflow.
