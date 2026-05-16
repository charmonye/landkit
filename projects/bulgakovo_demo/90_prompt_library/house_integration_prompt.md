# Prompt: Integrate Real House Into Measured Plan

## Prompt Metadata

- Works best with: preparing an AI-ready base from a schematic measured plan plus a clear house photo/reference.
- Known limits: poor source photos with strong perspective or hidden roof geometry can produce distorted house substitution; this is a preprocessing prompt, not a final concept prompt.
- Revision notes: added as a bridge step when the plan needs a more realistic house before concept generation.

## Purpose

Prepare an AI-ready plan where the schematic house rectangle is replaced with a realistic top-down house based on a photo, without changing site geometry.

## Template

Use Image 1 as the unchanged base 2D plan. Preserve grid, site boundaries, scale, labels, utilities, and all object positions.

Use Image 2 as the real house reference. Replace only the existing house area on the plan with a realistic top-down / bird's-eye view of this house. The house must fit exactly within the original foundation boundaries and preserve orientation.

## Processing Policies

### 1. Absolute Background Preservation

Image 1 is the base layer. Do not redraw or improve the whole plan. Preserve:

- grid;
- technical lines;
- labels;
- site proportions;
- site boundaries;
- existing structures;
- entry;
- utilities.

### 2. Exact Substitution

Find the existing house area on the plan, usually labeled as the house. Replace only this area with the realistic house from Image 2.

The house must:

- fit inside the exact original foundation boundaries;
- preserve orientation;
- not extend outside the house outline on the plan;
- look like a physical object placed on the plan;
- cover only labels/lines directly beneath the house.

### 3. Top-Down View

The view must be strict top-down / bird's-eye architectural plan view. The camera looks directly down. The roof should visually align with the plan rectangle geometry, without facade perspective or tilt.

Do not change:

- site boundaries;
- grid;
- entry;
- fences;
- neighboring structures;
- utilities;
- labels unless they are directly covered by the house.

The result must look like a technical plan with a cleanly integrated realistic house, suitable as a base for later AI landscape concepts.

## Result Check

The option is suitable for later AI concepts if:

- the plan remains readable;
- the house did not change site scale;
- the house did not cover important technical elements outside its outline;
- the result can be used as a base layer for landscape concept generation.
