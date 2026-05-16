# 90_prompt_library - Prompt Library

This folder stores reusable prompts. A library prompt can be used as a base, but `GENERATION_LOG.md` must still store the actual version sent to a service.

This is a support folder, not a project stage. It supports `04_ai_concepts` and `08_final_visualization`.

Each prompt file carries three compact metadata fields:

- `Works best with` - when to choose this prompt first;
- `Known limits` - when the prompt is likely to fail or need stronger control;
- `Revision notes` - why this version exists and how it differs from nearby variants.

## Current Prompts

- `photo_to_after_concept_prompt_v3.md` - real site photo to photorealistic after-landscaping concept.
- `base_plan_to_concept_prompt_v2.md` - recommended compact concept prompt with plan annotation/numbered-zone handling.
- `base_plan_to_concept_prompt.md` - legacy/full concept sketch prompt from measured base plan, brief, and object list.
- `house_integration_prompt.md` - AI-ready plan preparation with a realistic house integrated from photo reference.
- `object_spec_example.md` - object specification example for prompts.

## Rule

Prompts in this folder are a base, not the final command. Before generation, the agent must adapt them to the specific site, concept, object list, and client constraints.

## Do Not Store Here

- Client photos.
- Raw AI generations.
- Approved decisions for a specific project.
- Actual prompts sent to services without recording them in `04_ai_concepts/GENERATION_LOG.md`.
