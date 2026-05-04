# Project Workflow Graph

This file shows how folders are connected. Top-level folders `00-09` are project stages. Folders `90-99` and `skills` are support layers, not client-facing stages.

## Stage Flow

```text
START_HERE
  -> 00_project_admin
  -> 01_site_survey
  -> 02_base_plan
  -> 03_client_context
  -> 04_ai_concepts
  -> 05_client_approval
  -> 06_design_documentation
  -> 07_estimate_and_phasing
  -> 08_final_visualization
  -> 09_delivery
```

`07_estimate_and_phasing` and `08_final_visualization` are required for a full project. They may be skipped or simplified for express/basic packages if they are not included in the service scope.

## Stage Contract

| Stage | Purpose | Main Input | Main Output | Goes Next To |
|---|---|---|---|---|
| `00_project_admin` | Manage status, scope, and decisions | First contact, service package, deadlines | `PROJECT_CARD.md`, `DECISIONS.md`, current status | All stages |
| `01_site_survey` | Capture the existing site | Photos, video, field notes | `PHOTO_INDEX.md`, selected photos, missing shots list | `02_base_plan`, `03_client_context`, `04_ai_concepts` |
| `02_base_plan` | Build the measured site base | CAD/Archicad, measurements, structure photos | clean plan, AI-ready base, CAD source | `04_ai_concepts`, `06_design_documentation` |
| `03_client_context` | Explain why the project should be this way | Questionnaire, interview, references, site analysis | `BRIEF.md`, `SITE_ANALYSIS.md`, reference meaning | `04_ai_concepts`, `05_client_approval`, `06_design_documentation` |
| `04_ai_concepts` | Create and select concept directions | AI-ready base, brief, site analysis, selected photos | `GENERATION_LOG.md`, `SHORTLIST.md`, concept variants | `05_client_approval` |
| `05_client_approval` | Record the approved direction | Shortlist, presentation, client feedback | `APPROVAL_DECISION.md`, approved direction | `06_design_documentation`, `08_final_visualization` |
| `06_design_documentation` | Produce working documentation | Approval decision, CAD, clean plan | plans, specifications, `DOCUMENTATION_CHECKLIST.md` | `07_estimate_and_phasing`, `08_final_visualization`, `09_delivery` |
| `07_estimate_and_phasing` | Estimate implementation and stages | Quantities and materials from documentation | `ESTIMATE_STRUCTURE.md`, stage plan | `09_delivery` |
| `08_final_visualization` | Produce final renders from the project | approved documentation, materials, camera plan | selected renders | `09_delivery` |
| `09_delivery` | Assemble the client package | documentation, estimate, visualizations | client PDF, source exports, handoff notes | Project completion |

## Support Folders

| Folder | Purpose |
|---|---|
| `90_prompt_library` | Shared prompts for AI concepts and visualizations. Does not store client decisions. |
| `91_references` | Studio references: sample projects, prices, documentation examples, useful precedents. |
| `99_project_logs` | Working log for agent/designer. Confirmed decisions move to `00_project_admin/DECISIONS.md`. |
| `skills` | Local agent instructions. They are copied with the project and are not installed globally. |

## Stage Handoff Rule

Files do not need to be physically moved between folders if that breaks history. Usually a stage passes a recorded output to the next stage:

- index;
- selected files;
- approved decision;
- checklist;
- link to source;
- short explanation of why the file is used next.

If a derivative file is created, the original remains in place and the derivative is saved in the next stage folder.

## Context Between Sessions

Before starting work, the agent reads:

- `PROJECT_INDEX.md`;
- `99_project_logs/HANDOFF.md`;
- `99_project_logs/WORK_LOG.md`;
- README of the current stage.

After a meaningful session, the agent updates:

- `99_project_logs/HANDOFF.md` - short current state and next step;
- `99_project_logs/WORK_LOG.md` - one row about the session;
- `00_project_admin/DECISIONS.md` - only if a confirmed decision appeared.
