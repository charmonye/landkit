# 02_base_plan - Measured Plan And AI-Ready Base

## Stage Purpose

Create the accurate site base: CAD/Archicad source, clean plan for design work, and AI-ready version for concept generation.

This is the geometry stage. AI may help visually prepare the plan, but it must not change dimensions or permanent object positions.

## Compact Gate

- Entry: measurements, sketch, or CAD source exist; key site geometry and permanent objects are identifiable.
- Output: one current clean plan, one current AI-ready base, and a clear source of geometry truth.
- Stop if missing: dimensions are unverified, boundaries/house position are unclear, or AI-ready files replaced the measured source.

## Input

- Measurements and CAD/Archicad files.
- Structure and boundary photos from `01_site_survey`.
- Field notes and utility clarifications.
- Scope data from `00_project_admin`.

## Folders

- `01_cad_source` - Archicad/DWG/PLN/other CAD source files.
- `02_exports_raw` - raw exports: PDF, JPG, PNG, SVG.
- `03_clean_plan` - cleaned plans for design work.
- `04_ai_ready_base` - plan versions prepared for AI generation.

## Stage Output

- CAD source is preserved as the geometry source of truth.
- Clean plan is ready for design and discussion.
- AI-ready base is ready for `04_ai_concepts`.
- Current plan version is recorded.

## AI-Ready Base Requirements

- Site boundaries, scale, house, permanent structures, entry, and utilities are preserved.
- Extra technical labels are removed only if they interfere with generation.
- Clear labels are added if AI must account for them.
- For real structures, prepare a version with visually integrated house/sauna photos when useful, without distorting geometry.
- Each version has a clear number: `base_plan_v01`, `base_plan_v02`.

## Risk

AI often breaks dimensions while making the image prettier. The AI-ready base is for concept and presentation work, but final documentation must return to the CAD/measured plan.

## Goes Next To

- `04_ai_concepts` - AI-ready base.
- `06_design_documentation` - CAD source and clean plan.
- `08_final_visualization` - approved project plan after documentation.

## Done When

- There is one clear current clean plan version.
- There is one clear current AI-ready base version.
- It is clear which file is the source of dimensions for working documentation.
