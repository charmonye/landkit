# Business Architecture

This document explains the product logic behind Charmonye Landkit. It is for agents and studio owners who want to improve the template without turning it into bureaucracy.

## Core Idea

A landscape project is not a set of folders. It is a business workflow:

client request -> site facts -> measured base -> client context -> concepts -> approval -> documentation -> estimate -> final delivery.

The template should keep this workflow clear while staying flexible enough for different studios, service scopes, and tools.

Not every project must go through every downstream stage. The agreed service scope may stop after concepts, approval materials, documentation, or continue into estimate and final visualization. `09_delivery` packages the reviewed result that matches that scope.

## Universal Minimum vs Adaptable Layer

Every stage has two layers:

- Universal minimum: what almost every landscape project needs to avoid losing context.
- Adaptable layer: what a studio may change based on services, local market, style, tools, or client expectations.

Do not over-detail the adaptable layer. Describe the rule and let each studio implement its own version.

## Stage Balance

| Stage | Universal minimum | Adaptable layer | Business risk if missing |
|---|---|---|---|
| `00_project_admin` | Client, site, agreed scope, status, confirmed decisions | Pricing model, roles, internal approval rules | Nobody knows what was sold or decided |
| `01_site_survey` | Raw photos, selected photos, photo index, missing shots | Naming style, video workflow, drone/photo standards | AI and design work rely on weak or lost site facts |
| `02_base_plan` | CAD/source base, clean plan, AI-ready base, current version | CAD software, export formats, visual cleanup style | Concepts look good but break real geometry |
| `03_client_context` | Brief, site analysis, interpreted references | Questionnaire depth, interview format, style taxonomy | Project becomes designer fantasy, not client-specific |
| `04_ai_concepts` | Written concepts, generation log, shortlist | AI services, prompt style, number of variants | Beautiful images cannot be reproduced or justified |
| `05_client_approval` | Sent materials, feedback, approved direction | Presentation format, approval channel, signature rules | Team designs from vague memory instead of approval |
| `06_design_documentation` | Package checklist, plans, dimensions, materials | Drawing standards, sheet style, documentation depth | Delivery does not match what was sold or approved |
| `07_estimate_and_phasing` | Quantities, material prices, labor ranges, stages | Supplier base, local price method, contractor format | Client cannot understand budget or implementation order |
| `08_final_visualization` | Camera plan, generation inputs, raw outputs, selected renders | Render style, AI/3D tools, number of views | Final visuals become new concepts instead of project views |
| `09_delivery` | Client PDF/archive, source exports, handoff notes, checklist | Client packaging, cover message, archive policy | Client receives drafts, wrong files, or incomplete scope |

## Folder Design Rules

Each stage should have:

- one README explaining input, output, and next stage;
- one or two main working files, not many similar files;
- raw inputs separated from selected or approved outputs;
- a clear handoff to the next stage.

Avoid adding new files unless they remove real confusion. Prefer improving an existing README or checklist first.

## Agent Operating Rules

The agent should act like a project coordinator, not a file clerk.

It must:

- identify the current stage;
- read `FLOW.md`, `PROJECT_INDEX.md`, `HANDOFF.md`, and the current stage README;
- ask only for business/design information that cannot be inferred;
- record decisions in `DECISIONS.md` and session context in `HANDOFF.md` / `WORK_LOG.md`;
- keep the master template clean and work only in project copies.

## Product Management Rules

When changing the template, ask:

- Does this help a designer move faster or make fewer mistakes?
- Does this preserve context for another agent or designer?
- Is this universal enough for most studios?
- If not universal, can it be documented as an adaptable option instead of hard-coded?
- Does it add a new file where an existing file would be enough?

## What Not To Build Into The Template

Do not hard-code:

- one AI service;
- one operating system;
- one CAD tool;
- one exact presentation format;
- one plant/material supplier;
- one service package model or set of project variants;
- one studio's full private process.

The template should define the workflow contract. Studios define their local tools and taste.

## Good Future Improvements

Good improvements usually add clarity, not volume:

- better stage checklists;
- clearer examples of filled files;
- shorter prompts with stronger constraints;
- reusable presentation structure;
- better approval/handoff rules;
- studio-specific reference packs outside the master template.
