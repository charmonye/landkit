# Charmonye Landkit Agent Contract

This repository is a landscape design project kit. It contains a reusable master template and project-local agent skills for running AI-assisted landscape design work.

## Repository Layout

- `template/` - immutable master template. Do not use it as an active client project.
- `projects/` - active client projects copied from `template/`.
- root files - kit-level instructions and navigation.

## Operating Modes

### Client Project Mode

Default mode. Use this when working on a real landscape project.

Rules:

- Never write client-specific data into `template/`.
- Never treat `template/` as an active project folder.
- Create or use a project copy under `projects/<project_code>/`.
- Work only inside that copied project folder after it exists.
- Read that copied project's `AGENTS.md`, `FLOW.md`, `PROJECT_INDEX.md`, `99_project_logs/HANDOFF.md`, and `99_project_logs/WORK_LOG.md`.

### Kit Maintenance Mode

Use this only when the user explicitly asks to improve the reusable kit/template itself.

Rules:

- Template edits are allowed only after the user clearly requests kit/template changes.
- Do not mix client project work with template maintenance in the same task unless explicitly asked.
- If a client project reveals a reusable improvement, record it in that project's log and ask before changing `template/`.

## New Project Creation

When the designer asks to start a new project from the kit:

1. Choose or ask for a short `project_code`.
2. Copy `template/` to `projects/<project_code>/`.
3. Switch work context to `projects/<project_code>/`.
4. Start with that project's `START_HERE.md`.
5. Keep all project data, logs, decisions, photos, AI generations, documentation, estimates, and delivery files inside the copied project folder.

## Language Policy

Kit contracts, template instructions, skills, logs, and internal methodology are written in English.

Communicate with the designer in the language they use. If the designer writes in Russian, answer in Russian. If the designer writes in English, answer in English.

## Guardrail

If a request would modify `template/` while the agent appears to be working on a client project, stop and clarify whether the user wants kit maintenance or project work.

