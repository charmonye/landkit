# 05_client_approval - Client Approval

## Stage Purpose

Show selected options to the client and record which direction they approved. This is the transition from hypotheses to design work.

## Compact Gate

- Entry: shortlist exists, client-facing materials are prepared, and option logic can be explained.
- Output: approval record states what was chosen, what was rejected, and what still needs clarification before documentation.
- Stop if missing: there is no recorded client decision, feedback is only in chat memory, or the next stage would need to guess the approved direction.

## Input

- `SHORTLIST.md` from `04_ai_concepts`.
- Selected images from `04_ai_concepts/03_shortlist`.
- Rationale from `BRIEF.md` and `SITE_ANALYSIS.md`.
- Presentation pack prepared for the client.

## Folders

- `01_presentation_pack` - materials sent to the client.
- `02_feedback` - voice notes, text edits, screenshots with comments.
- `03_approved_direction` - approved direction used for design documentation.

## Main Working File

- `APPROVAL_DECISION.md` - what the client approved and which options the final direction combines.

## Stage Output

- Sent client materials are recorded.
- Client feedback is stored.
- `APPROVAL_DECISION.md` is filled.
- `03_approved_direction` contains only materials that affect further design.

## Goes Next To

- `06_design_documentation` - as design assignment after approval.
- `08_final_visualization` - as stylistic and compositional reference.
- `09_delivery` - as approval history, if needed.

## Rule

If the final direction combines several AI options, record it explicitly: for example, layout from option 2, planting style from option 4, fire zone from option 6.

## Done When

- Another designer can open `APPROVAL_DECISION.md` and understand what to design.
- There is no implicit "the client probably chose this" without a record.
