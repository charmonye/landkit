# 01_site_survey - Site Survey, Photos, Measurements

## Stage Purpose

Capture the site as it currently exists after the visit: photos, video, field notes, problem areas, existing structures, trees, and utilities.

This is a facts stage. Do not design the final concept here.

## Compact Gate

- Entry: site visit materials exist or a missing-materials list is already known.
- Output: `PHOTO_INDEX.md` identifies key frames, and missing angles or measurements are visible.
- Stop if missing: there are no usable site visuals, no boundary/entry evidence, or no way to tell what still needs to be photographed.

## Input

- Site visit.
- Phone/camera photos and video.
- Field notes, scans, measuring tape photos.
- Designer observations: sun, shade, water, neighbors, views, noise.

## Folders

- `01_photos_raw` - all original photos, unedited and unfiltered.
- `02_photos_selected` - selected photos for analysis, AI, and presentation.
- `03_video` - site walkthrough videos, if any.
- `04_measurement_notes` - field notes, scans, tape photos, additional measurements.

## Main Working File

- `PHOTO_INDEX.md` - photo index: angle, direction, what is visible, where to use it.

## Stage Output

- Raw photos are preserved unchanged.
- Selected photos are chosen for analysis, AI, and presentation.
- `PHOTO_INDEX.md` is filled at least for key frames.
- Missing angles or measurements are known.

## Goes Next To

- `02_base_plan` - structure, boundary, entry, and measurement details.
- `03_client_context` - site observations and problem zones.
- `04_ai_concepts` - selected photos as AI inputs.

## Rules

- Do not overwrite originals.
- If photos are renamed, preserve the link to the original name in `PHOTO_INDEX.md`.
- For important photos, record angle, direction, and what is visible.
- If video is too large, keep it as raw source and create a text index of important timestamps.

## Done When

- A designer or agent can understand which photos support planning, analysis, and AI by reading `PHOTO_INDEX.md`.
- Unclear or missing angles are explicitly marked, not lost.
