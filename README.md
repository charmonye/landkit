# Charmonye Landkit

Charmonye Landkit is a reusable folder kit for AI-assisted landscape design projects.

It provides:

- a clean master project template;
- local agent contracts and skills;
- stage-based project workflow;
- handoff/logging rules for agent continuity;
- prompt library and reference structure;
- reviewed delivery folder organization.

## Repository Layout

- `template/` - master template. Keep clean and reusable.
- `projects/` - real client projects copied from `template/`.
- `AGENTS.md` - root agent contract for using the kit.

## Demo Project

`projects/bulgakovo_demo/` is a filled demo used to show the workflow around stage `04_ai_concepts`.

Treat it as an in-progress example, not as a finished client project. It demonstrates context capture, shortlist logic, and handoff, while documentation and delivery remain intentionally incomplete.

## How To Start A Real Project

1. Create a short project code, for example `bulgakovo_2026`.
2. Copy `template/` to `projects/<project_code>/`.
3. Work only in `projects/<project_code>/`.
4. Open the copied `START_HERE.md`.
5. Let the agent run the kickoff flow inside the copied project folder.

## Template Rule

`template/` is not a live client project. It is the master source used to create new projects.

Do not put client photos, measurements, decisions, logs, AI generations, documentation, estimates, or delivery files into `template/`.

## Scope Boundary

This kit does not replace professional landscape design tools or studio standards. Working drawings, quantities, and implementation documentation still need to be prepared and checked in the designer's normal professional workflow, for example CAD/ArchiCAD and local studio processes.

The kit helps keep context, inputs, AI generations, decisions, checks, and reviewed delivery materials organized so the project does not depend on chat memory.

## Updating The Kit

Template changes are kit maintenance. They are separate from ordinary project work.

If a live project reveals a reusable improvement, record it in that project's `99_project_logs/WORK_LOG.md` and apply it to `template/` only after explicit confirmation.
