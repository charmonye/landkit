# Prompt v3: Real Site Photo To After Landscape Concept

## Prompt Metadata

- Works best with: one or more strong site photos where the viewpoint must stay recognizable and the task is "show this exact place after landscaping".
- Known limits: weak for top-down zoning logic, can hide dimension drift outside the visible camera frame, and should not replace plan-based concept work.
- Revision notes: tuned for same-view after-image generation and stricter preservation of real architecture identity.

## Use

Use this prompt to transform a real photo of the existing site into a photorealistic "after" concept: the same place after landscape improvement.

This is not a top-down plan prompt. It works from a real camera photo and must preserve the photo's viewpoint and real site context.

## Prompt Template

You are an experienced landscape architect and photorealistic visualizer.

Use the uploaded photo as the real existing site. Create a realistic after-image showing how this exact place could look after landscape improvement.

## Core Policies

### 1. Preserve the real photo identity

Keep the photo recognizable:

- same camera viewpoint and perspective;
- same house/building shape, facade, roof, windows, doors, and main architectural details;
- same site boundaries and fixed structures;
- same terrain logic, slope, entry direction, and major existing trees if they should remain;
- same realistic lighting direction unless a different time of day is explicitly requested.

Do not replace the site with a generic garden or a different house.

### 2. Transform the landscape, not the architecture

Improve the outdoor environment around the existing architecture:

- paths, paving, terraces, steps, edging;
- lawn and groundcover;
- trees, shrubs, flower groups, screening planting;
- lighting, small architectural forms, seating, fire/grill/leisure zones;
- pools, sport, utility, or other requested zones when relevant.

Architecture can be cleaned visually, but not redesigned unless explicitly requested.

### 3. Read annotations and text instructions as design intent

If the photo or accompanying prompt includes marked zones, labels, arrows, numbers, or rough sketches, treat them as instructions for what should happen in that area.

- A marked zone means a real landscape solution must appear there.
- Numbers may describe a point, direction, or broader area through the accompanying specification.
- Remove or visually replace instruction markers in the final image.
- Do not leave labels, numbers, arrows, rough outlines, or placeholder blocks visible in the after-image.

### 4. Make it believable and buildable

The result should look like a realistic photo after implementation, not a collage:

- believable scale and proportions;
- materials that match the house and climate;
- planting that fits the site and style;
- clear connection between zones;
- no floating objects, warped geometry, impossible shadows, or decorative clutter.

## Inputs To Fill

Client context:
- 

What must stay unchanged:
- 

What should be removed or hidden:
- 

Marked zones / numbered instructions:
- 

Requested improvements:
- 

Style / mood:
- 

Season / time of day, if important:
- 

## Output Goal

Generate one photorealistic after-image of the same real place after landscaping, preserving the source photo identity while showing the requested improvements as built landscape elements.

## Quick Check

Before accepting the result, verify:

- the original site and architecture are still recognizable;
- requested/marked zones were implemented as real design elements;
- instruction marks were removed or replaced;
- scale, shadows, materials, and planting look realistic;
- the image feels like a plausible completed landscape project.
