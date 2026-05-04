# AI Landscape Design Project Template

This folder is a copyable template for running a landscape design project from site survey to client delivery, including documentation, implementation estimate, phasing, and final AI visualizations.

This master template must stay clean. Do not use it as an active client project. Real projects are created by copying this folder into `projects/<project_code>/`.

The core idea is to separate input data, working hypotheses, AI generations, approved decisions, and final deliverables. The agent must see not just a pile of images, but a decision history: source, concept, prompt, selection, and client approval.

## How To Use

1. Copy `template` into a concrete project folder.
2. Open `START_HERE.md`.
3. The agent reads `AGENTS.md`, `FLOW.md`, and `SKILLS_INDEX.md`.
4. On a new device, the agent reads `TECHNICAL_READINESS.md` and clarifies technical context without scripts or mandatory commands.
5. At kickoff, the agent uses `skills/project-kickoff-guide/SKILL.md`.
6. Fill `PROJECT_INDEX.md` and `00_project_admin/PROJECT_CARD.md`.
7. Place raw photos, measurements, questionnaires, and references into folders `01-03`.
8. Prepare the AI-ready base plan in `02_base_plan/04_ai_ready_base`.
9. Create several concept directions in `04_ai_concepts/01_concept_variants`.
10. Log prompts and outputs in `04_ai_concepts/02_generation_batches`.
11. Select client-facing options in `04_ai_concepts/03_shortlist`.
12. After approval, record the final direction in `05_client_approval/03_approved_direction`.
13. Produce working documentation in `06_design_documentation`.
14. For a full project, estimate implementation in `07_estimate_and_phasing` and produce final visualizations in `08_final_visualization`.

## Project Packages

Express project: AI sketches plus either a dimensioned general plan or a planting plan.

Basic project: AI sketches plus basic documentation: general plan, paving scheme, lighting scheme, planting plan.

Full project: AI sketches plus full working documentation, final garden visualization, material estimate, labor cost range, and implementation phasing.

## Important Rule

Do not store a single `final_final_v3.png` without context. Every visual must have:

- source base plan;
- concept;
- prompt;
- service/model;
- generation date;
- selection or rejection reason.

## Skills

The `skills/` folder contains short project-local agent skills. It is not a library of general text. Each skill is used by stage: kickoff, photos, PDF, AI concepts, documentation, presentation, web research, materials, and pricing.

## Navigation

`FLOW.md` is the main stage graph. If it is unclear where to place a file or what the next stage is, start there.
