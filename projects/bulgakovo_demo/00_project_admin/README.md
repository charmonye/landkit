# 00_project_admin - Project Administration

## Stage Purpose

This folder stores the management layer of the project: project card, status, decisions, constraints, and agreements. It is not an archive for all files. It explains what is currently happening in the project.

## Compact Gate

- Entry: first contact exists, project/site can be identified, scope source is known or explicitly missing.
- Output: `PROJECT_CARD.md` shows project frame, current stage, and scope; `DECISIONS.md` stores confirmed decisions.
- Stop if missing: there is no agreed scope source, no responsible owner, or no way to tell what stage the project is actually in.

## Input

- First client contact.
- Agreed service scope.
- Deadlines, budget frame, responsible people.
- Any confirmed project decisions.

## What To Store Here

- `PROJECT_CARD.md` - project, client, service scope, and key inputs.
- `DECISIONS.md` - confirmed decisions that affect the project.

## Stage Output

- Clear project status.
- Recorded frame: client, object, agreed scope, and constraints.
- Decisions that later stages can rely on.

## Goes Next To

- All stages `01-09`.
- Especially `03_client_context`, `05_client_approval`, and `09_delivery`.

## Done When

- Core project fields are filled.
- Service scope and current stage are clear.
- Important decisions are in `DECISIONS.md`, not hidden in chat history.
