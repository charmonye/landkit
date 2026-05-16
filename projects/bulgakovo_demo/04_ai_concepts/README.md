# 04_ai_concepts - Concepts And AI Generations

## Stage Purpose

Create several conceptual directions and AI visuals that help the client choose style and planning logic.

This is a hypotheses stage. Its goal is not a working project, but a meaningful direction choice.

For this demo project, this is the current live stage. Treat the folder as the example outcome, not as proof that later stages were completed.

## Compact Gate

- Entry: AI-ready base, brief, site analysis, and selected site visuals are available or their gaps are explicitly recorded.
- Output: logged generations, explainable concept options, and a shortlist ready for client discussion.
- Stop if missing: concepts are only images without written logic, prompts/results are not logged, or geometry drift is unmarked.

## Input

- AI-ready base from `02_base_plan/04_ai_ready_base`.
- `BRIEF.md` and `SITE_ANALYSIS.md` from `03_client_context`.
- Selected photos from `01_site_survey/02_photos_selected`.
- Prompts from `90_prompt_library`.
- Object list and constraints.

## Stage Logic

1. The designer first describes 3-5 different concepts in words.
2. Each concept gets inputs: base plan, photos, references, object list.
3. AI generates multiple options.
4. All generations are logged.
5. The designer selects 5-7 options for the client.

## Folders

- `00_common_inputs` - inputs shared by all concepts.
- `01_concept_variants` - written concept descriptions.
- `02_generation_batches` - generation batches by service/date.
- `03_shortlist` - selected images and comments for the client.

## Main Working Files

- `CONCEPT_BRIEF_TEMPLATE.md` - written concept template.
- `GENERATION_LOG.md` - generation log.
- `SHORTLIST.md` - client-facing selected options.

## Stage Output

- 3-5 written concepts.
- Raw AI outputs sorted by batch.
- `GENERATION_LOG.md` records inputs, exact prompts, service settings, results, selection reasons, and geometry risks.
- `SHORTLIST.md` contains 5-7 client options with comments.

## Goes Next To

- `05_client_approval` - shortlist and presentation pack.
- `06_design_documentation` - only after approval, through `APPROVAL_DECISION.md`.

## Rule

A concept is not an image. A concept explains zone placement, movement logic, privacy, sun, budget, and implementation sequence.

## Done When

- There are not just beautiful images, but explainable options.
- It is clear which elements of each option can be used in the final direction.
- Options with broken geometry are rejected or marked as unusable.
