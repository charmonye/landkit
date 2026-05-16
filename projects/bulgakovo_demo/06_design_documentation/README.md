# 06_design_documentation - Working Documentation

## Stage Purpose

Produce working project documentation based on the approved direction and the studio's agreed scope for this client. This is the stage of exact decisions, not a predefined package model.

## Compact Gate

- Entry: approved direction, measured/CAD base, and documentation scope are recorded.
- Output: checked drawings/specifications match both the approved concept and the agreed documentation scope.
- Stop if missing: approval is not fixed, geometry source is unclear, or included documentation items are still undefined.

## Input

- `APPROVAL_DECISION.md` from `05_client_approval`.
- CAD source and clean plan from `02_base_plan`.
- `BRIEF.md` and `SITE_ANALYSIS.md` from `03_client_context`.
- Decisions from `00_project_admin/DECISIONS.md`.

## Folders

- `01_general_plan` - general plan.
- `02_dimension_plan` - dimension / setting-out plan.
- `03_hardscape` - paving, surfaces, paths.
- `04_planting_plan` - planting plan.
- `05_lighting_plan` - lighting.
- `06_drainage_and_levels` - drainage, stormwater, grading.
- `07_maf_and_structures` - small architectural forms, canopies, pergolas, grill zones, saunas, sheds.
- `08_materials_specification` - material schedules.

## Main Working File

- `DOCUMENTATION_CHECKLIST.md` - documentation scope agreed for this project.

## Stage Output

- Working documentation according to the agreed service scope.
- Materials and specifications, if included.
- Quantities and schedules that can be passed to estimate.
- Reviewed `DOCUMENTATION_CHECKLIST.md`.

## Goes Next To

- `07_estimate_and_phasing` - quantities, materials, structural decisions.
- `08_final_visualization` - final project, materials, planting, camera views.
- `09_delivery` - final PDFs/exports.

## Rule

AI visuals do not replace working drawings. All dimensions, quantities, and specifications must be checked against the measured/CAD plan.

## Done When

- Documentation scope matches the agreed service scope.
- The checklist records only this project's agreed items, not default studio service variants.
- All plans are consistent with each other.
- There are no unrecorded mismatches between approved concept and working drawings.
