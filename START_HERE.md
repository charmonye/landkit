# Start Here

This template is copied into a new landscape project folder. An agent is expected to work inside the folder and guide the designer through the process.

If this file is still inside the master `template/` folder, stop before adding client data. Create a project copy first: `projects/<project_code>/`.

## What To Tell The Agent

At project start, the designer can write in their own language, for example:

```text
We are starting a new landscape project. Guide me through the start.
```

or:

```text
I have photos, measurements, and first client wishes. Review the project and tell me the next step.
```

The agent must read `AGENTS.md` and `FLOW.md`, use `skills/project-kickoff-guide/SKILL.md`, and guide the project with questions.

If this is the first time the project is opened on the designer's device, the agent must also use `skills/technical-readiness/SKILL.md` and help understand the technical context without scripts: inspect accessible files, ask permission to inspect needed folders/files, and suggest a practical processing path.

## What The Designer Should Prepare

Minimum useful inputs:

- site photos after the visit;
- measured plan or Archicad/CAD export/photo;
- questionnaire or voice/text client wishes;
- client references, if available;
- service package: express, basic, or full.

The project can still start if some inputs are missing. The agent must record gaps and say what to collect next.

## First Start Output

After the kickoff pass, these files should be filled or partially filled:

- `PROJECT_INDEX.md`;
- `00_project_admin/PROJECT_CARD.md`;
- `03_client_context/BRIEF.md`;
- `03_client_context/SITE_ANALYSIS.md`;
- `99_project_logs/HANDOFF.md`;
- `99_project_logs/WORK_LOG.md`.

The agent must also formulate:

- 3-7 site use scenarios;
- missing data list;
- technical constraints and chosen file-processing approaches, if any;
- next project stage.
