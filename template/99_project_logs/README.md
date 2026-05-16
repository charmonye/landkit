# 99_project_logs - Project Logs

Agents and designers use this folder to record work progress, problems, hypotheses, and technical notes.

Logs do not replace `DECISIONS.md`: logs may contain draft thinking, while the decision log contains confirmed decisions only.

This is a support folder, not a project stage. Logs may be updated at any stage.

## Required Minimum

- `HANDOFF.md` - short current context for the next agent run.
- `WORK_LOG.md` - chronology of meaningful work sessions.

These two files are required if an agent runs the project. They are not for reporting; they help the agent restore context after several days.

## When To Update

Update after a meaningful session:

- new files appeared;
- current stage changed;
- a decision was made or prepared;
- a risk or gap was found;
- a file-processing approach was selected;
- the next step was defined.

Do not update after a tiny edit that does not change context.

## What To Write In The Log

- What was done in the session.
- Which files were reviewed or updated.
- Which gaps were discovered.
- Which technical constraints exist.
- Next step.
- Which decisions should move to `DECISIONS.md`.

## What Moves To `DECISIONS.md`

- Confirmed client decisions.
- Service scope changes.
- Decisions affecting layout, cost, materials, or timeline.
- Temporary decisions that must be checked later.

## Compactness Rule

`HANDOFF.md` must stay short. If it grows, move old details to `WORK_LOG.md` and keep only the current state in handoff.
