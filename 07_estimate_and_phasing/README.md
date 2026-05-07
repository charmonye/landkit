# 07_estimate_and_phasing - Estimate And Implementation Phasing

## Stage Purpose

Prepare implementation calculation: materials, labor, cost ranges, and stage sequence. This stage is required only when estimate/phasing is included in the agreed service scope.

## Compact Gate

- Entry: estimate/phasing is in scope, and quantities/specifications are available or their gaps are listed.
- Output: dated price structure, labor ranges, and implementation stages are understandable to the client and studio.
- Stop if missing: quantities are not grounded in documentation, prices have no date/source, or the estimate is being presented as a final contractor quote.

## Input

- Quantities and schedules from `06_design_documentation`.
- Material specifications.
- Current price sources.
- Phasing and budget decisions from `BRIEF.md` and `DECISIONS.md`.

## Folders

- `01_quantities` - project quantities.
- `02_materials_prices` - material prices by calculation date.
- `03_work_prices` - labor and cost ranges.
- `04_stage_plan` - implementation sequence.

## Main Working File

- `ESTIMATE_STRUCTURE.md` - calculation structure: materials, labor, stages, price sources.

## Stage Output

- Materials table with price date and source.
- Labor table with cost range.
- Implementation stage plan.
- Assumptions and risks list.

## Goes Next To

- `09_delivery` - if estimate/phasing is included in the delivery scope.
- `00_project_admin/DECISIONS.md` - if the estimate changes design decisions.

## Rule

Prices become outdated. Every calculation must include date and source. If a price is approximate, mark it as an estimated range, not a final contractor proposal.

## Done When

- It is clear which prices are current for which date.
- Materials and labor are separated.
- The client can understand implementation sequence and budget range.
