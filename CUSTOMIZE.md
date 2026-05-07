# Customize This Kit

This kit is meant to be adapted to your studio. Keep changes small and practical.

## What You Can Customize

- Service scopes and documentation depth.
- Folder names if your team uses different stage names.
- Project card fields.
- Client brief questions.
- Prompt templates in `90_prompt_library/`.
- Local agent skills in `skills/`.
- Reference examples in `91_references/`.

Define service scope in a way that fits your studio, but keep it as recorded project data in `PROJECT_CARD.md`, documentation checklists, and delivery notes. Do not hard-code shared `express/basic/full` package logic into the reusable template unless that naming is truly part of your studio's permanent system.

## Add Your Tools

Do not add scripts or mandatory commands to the template.

Instead, describe the tool in plain language:

- what task it helps with;
- what files it accepts;
- what output it creates;
- where the result should be saved;
- what the agent must check before using it.

Best places:

- `TECHNICAL_READINESS.md` - general tool logic and file-processing options;
- `skills/technical-readiness/SKILL.md` - how the agent should reason about tools;
- stage README files - if the tool belongs to one specific stage.

## Add A New Skill

Create a folder:

```text
skills/my-skill-name/SKILL.md
```

Keep the skill short. A good skill answers:

- when to use it;
- what inputs it needs;
- what steps the agent follows;
- what output it must create;
- what it must not do.

Then add it to `SKILLS_INDEX.md`.

## Add Studio References

Use `91_references/` for shared studio materials:

- service descriptions;
- example project PDFs;
- presentation examples;
- price rules;
- good prompts;
- brand rules.

Do not put client-specific files there. Client files belong in the copied project folder.

## Update The Template Safely

If you are working on a real client project, do not edit the master template directly.

Use this flow:

1. Record the improvement idea in the project `99_project_logs/WORK_LOG.md`.
2. Finish the client task.
3. Return to the clean template.
4. Apply the reusable improvement.
5. Update `CHANGELOG.md` if the change matters for users.
6. Bump `VERSION` when releasing a new version.

## Versioning

Use simple semantic versions:

- `0.1.0` - early usable template;
- patch version for small fixes: `0.1.1`;
- minor version for new folders, skills, or workflow changes: `0.2.0`;
- major version for breaking structure changes: `1.0.0`.
