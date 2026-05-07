---
name: ai-concept-generation
description: Use when preparing landscape AI concept prompts, generating multiple visual directions from a measured base plan, logging generation batches, selecting variants, and protecting geometry from AI drift.
---

# AI Concept Generation

## Goal

Generate managed concepts from measured plan, brief, site analysis, and designer logic instead of random beautiful images.

## Before Generation

1. Check for AI-ready base in `02_base_plan/04_ai_ready_base`.
2. Check `03_client_context/BRIEF.md` and `03_client_context/SITE_ANALYSIS.md`.
3. Create 3-5 written concepts in `04_ai_concepts/01_concept_variants`.
4. Fill the structure from `04_ai_concepts/CONCEPT_BRIEF_TEMPLATE.md` for each concept.
5. Prepare common inputs in `04_ai_concepts/00_common_inputs`.

## Generation

1. Run a separate batch for each concept.
2. Use prompts from `90_prompt_library` as a base, but save the actual prompt.
3. Record each batch in `04_ai_concepts/GENERATION_LOG.md`: source files, exact prompt, service/model, settings, result files, selection reason, geometry risks.
4. Check: boundaries, house, entry, permanent structures, utilities, proportions.
5. Reject options where AI broke geometry even if they look attractive.

## Selection

In `04_ai_concepts/SHORTLIST.md`, record:

- what is shown to the client;
- which elements can be used in the project;
- which elements are mood-only;
- risks and caveats.

## Review Against Source Material

Treat AI concept images as visual hypotheses until they are checked against source material.

For each useful-looking result, review:

- house and permanent structures: stayed recognizable / drifted / invented;
- site boundaries, entry, parking, and main routes: preserved / unclear / broken;
- existing trees, utilities, service access, and technical zones: preserved / hidden / removed / invented;
- measured base and proportions: plausible / needs dimension check / visibly wrong;
- client brief: supports requested scenarios / partially supports / conflicts;
- site analysis: respects sun, shade, slope, water, privacy, and neighbor constraints / unclear / conflicts;
- buildability: useful concept direction / mood-only / cannot be accepted without redesign.

Do not evaluate only by visual quality. A beautiful image can be rejected if it breaks the site, and a flawed image can still provide one useful idea.

Use precise status language:

- `source-aligned` - can move to shortlist with normal caveats;
- `direction-only` - useful idea, but geometry or source fit needs redesign;
- `mood-only` - useful atmosphere, not a project solution;
- `reject` - conflicts with source material or cannot be checked safely.

Do not call an AI result a final project, working plan, or approved design until it passes source review and designer approval.

## Output

- 3-5 written concepts.
- Filled generation log.
- Shortlist of 5-7 client-facing options.
