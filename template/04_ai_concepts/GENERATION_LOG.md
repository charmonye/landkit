# AI Generation Log

Use one quick index row per batch, then add a detailed section for the batch below. The index helps navigation; the detailed section preserves the exact generation context.

## Batch Index

| Date | Batch | Concept | Service / model | Result files | Selected for shortlist? | Notes |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

## Example Entry

### Batch `2026-05-05 / 01`

- Concept: family yard with central lawn, screened utility edge, and pool aligned to the sunniest area
- Goal: test whether the annotated measured plan can produce one realistic client-facing concept without breaking house scale
- Service / model: example - GPT Image 1
- Source files:
  - Base plan version: `02_base_plan/04_ai_ready_base/base_plan_v03.png`
  - Selected photos: `01_site_survey/02_photos_selected/photo_03.jpg`, `photo_07.jpg`
  - References: `03_client_context/03_preferences_references/ref_modern_paths.jpg`
  - Object specification: `90_prompt_library/object_spec_example.md`
- Exact prompt:

```text
Use the uploaded measured plan as a strict site framework. Preserve boundaries, house position, gate, parking logic, and existing birch trees. Create one realistic top-down landscape concept for a family yard with a round pool, screened utility zone, children's play area, and connected leisure terrace. Keep the pool in the sunniest open zone, keep utility objects near the boundary, and connect all zones with believable paths and planting. Style: restrained modern-natural, light paving, lawn, birch-compatible planting, no oversized objects, no fantasy lighting.
```

- Settings:
  - aspect ratio: `1536x1024`
  - quality / mode: `high`
  - seed / variation control: `n/a`
  - additional notes: `one image per prompt, no in-image labels`

#### Results

| File | Status | Selected / rejected reason | Geometry risks |
|---|---|---|---|
| `batch01_option_a.png` | shortlisted | strongest zone logic, believable path network, readable pool placement | house terrace slightly widened, parking canopy too deep |
| `batch01_option_b.png` | keep for reference | useful planting mood, but weaker functional zoning | pool too close to house, gate drifted |
| `batch01_option_c.png` | reject | attractive image but layout lost utility zone logic | house footprint enlarged, boundary softened |

- Decision for next stage: use `batch01_option_a.png` in shortlist and rerun once with tighter terrace geometry
- Logged by: agent

## Entry Template

### Batch `YYYY-MM-DD / xx`

- Concept:
- Goal:
- Service / model:
- Source files:
  - Base plan version:
  - Selected photos:
  - References:
  - Object specification:
- Exact prompt:

```text

```

- Settings:
  - aspect ratio:
  - quality / mode:
  - seed / variation control:
  - additional notes:

#### Results

| File | Status | Selected / rejected reason | Geometry risks |
|---|---|---|---|
|  | shortlisted / keep for reference / reject |  |  |

- Decision for next stage:
- Logged by:
