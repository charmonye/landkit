# Technical Readiness

This file does not require installing software and does not contain commands to run. It is a map for the agent: what file types may appear in a project, what is usually done with them, and what constraints must be understood.

The designer is not expected to know what technical tools they have. The agent must infer as much as possible from accessible files, interface, and allowed environment capabilities. Ask the designer mainly about the desired result and permission to inspect or check.

## Core Principle

The agent must not promise file processing until it understands:

- what file type it is;
- what output is needed;
- whether the agent can inspect the file or available environment capabilities;
- whether a manual, service-based, or software-based workaround is needed;
- where the result should be saved and how it links to the source.

## Optional Agent Adapter Layer

Charmonye Landkit is file-first by default. It must stay usable by a designer and an AI assistant without a backend, bot, database, or custom automation.

The same folder structure can later become a working memory layer for a separate agent adapter. Such an adapter may connect the kit to Telegram, another messenger, a local desktop agent, studio automation, CAD/export tools, or a custom agent such as Claude, Hermes, or another orchestration layer.

If developed, the adapter should use the kit as its project memory and workflow contract:

- read `PROJECT_INDEX.md` to understand current status;
- read and update `99_project_logs/HANDOFF.md` and `99_project_logs/WORK_LOG.md`;
- read stage README files before acting in a stage;
- update `BRIEF.md`, `SITE_ANALYSIS.md`, `GENERATION_LOG.md`, `SHORTLIST.md`, and other stage files only when the incoming information belongs there;
- keep raw files, selected files, approvals, and delivery materials separated according to the folder rules.

This integration is optional and intentionally not implemented in the base kit. Agent adapters belong to a separate layer so studios can develop their own interface and automation without making the portable template harder to use.

Do not treat possible future adapters as a reason to add mandatory commands, scripts, APIs, or messenger-specific assumptions to the base template.

## How To Discover Technical Context

Do not ask the designer: "Which PDF/OCR/video tools do you have installed?" That is a bad question. The designer may not know.

Use this logic:

1. Understand the task: "What output is needed?"
2. Inspect project files if access is available.
3. If file or folder access is needed, ask simply: "May I inspect the folder with photos/PDFs and tell you what can be done?"
4. If the agent can test or inspect available processing paths within the allowed environment, it does so itself.
5. If no path is available, suggest an understandable workaround: export, page screenshots, upload to a familiar service, manual key-point transcription, or another file format.
6. Record the chosen project method in `99_project_logs/WORK_LOG.md`, not a technical inventory.

Ask the designer about:

- desired result;
- where the result will be used: AI, presentation, documentation, estimate;
- whether the agent may inspect a specific folder or file;
- whether the designer can provide an export, screenshot, or link if direct processing is unavailable.

Do not ask the designer unnecessarily about:

- utility names;
- specific technical packages;
- running commands;
- OCR/ASR/codec terminology.

## Photos

Typical tasks:

- review site photos after the visit;
- select photos for site analysis;
- select photos for AI generation;
- prepare lightweight copies for presentation;
- record angle, direction, and important objects.

Important:

- do not overwrite raw photos;
- store working copies separately;
- preserve source links in `01_site_survey/PHOTO_INDEX.md`;
- if compression is needed, clarify the goal first: client delivery, AI upload, archive, or presentation.

Possible approaches:

- system image viewer and export tools;
- graphic editors;
- online compression services;
- ImageMagick or analogs if already available;
- built-in AI service tools.

## Video

Typical tasks:

- store site walkthrough video as a raw source;
- select key frames;
- extract designer commentary if present;
- prepare a short fragment for discussion.

Important:

- video is usually heavy and should not be committed to git;
- the agent often needs an index, not the whole file: what is visible, important timestamps;
- if no frame extraction is available, the designer can provide screenshots of key moments.

Possible approaches:

- system video player;
- CapCut, iMovie, Clipchamp, or analogs;
- ffmpeg if already available;
- external transcription or cutting service.

## PDF

Typical tasks:

- read project documentation scope;
- review contract, proposal, estimate, drawing, or presentation;
- extract requirements, pages, and important fragments;
- create a page index for a large PDF.

Important:

- text PDFs and scanned PDFs are different tasks;
- large PDFs should not be copied wholesale into Markdown;
- every conclusion should preserve page reference;
- studio reference PDFs go to `91_references`;
- client-specific PDFs go to the relevant project folder.

Possible approaches:

- system PDF viewer;
- Adobe Acrobat, Preview on macOS, browser viewer;
- OCR in Google Drive, OneDrive, Adobe, Yandex, or other services;
- Poppler/OCR tools if already available.

## Audio And Voice Notes

Typical tasks:

- transcribe a client voice message;
- transcribe designer notes after the site visit;
- extract wishes, constraints, questions, and decisions.

Important:

- transcription may misread plant, material, and dimension names;
- facts from audio move to `BRIEF.md`, `SITE_ANALYSIS.md`, or `WORK_LOG.md`;
- uncertain items are marked as `needs_confirmation`.

Possible approaches:

- built-in messenger transcription;
- external ASR services;
- Whisper or analogs if already available;
- manual short transcription by the designer.

## Internet, Materials, And Prices

Typical tasks:

- find current materials;
- check availability and prices;
- find analogs and references;
- collect sources for estimates and implementation stages.

Important:

- prices become outdated;
- link and access date are mandatory;
- an estimated range is not a final contractor quote;
- region, delivery, and seasonality can change the cost.

## Working With Technical Constraints

1. First understand what output is needed from the file.
2. Inspect accessible files and capabilities when allowed.
3. Do not shift diagnosis to the designer.
4. If the path is unclear, offer 2-3 understandable options without technical pressure.
5. Record the chosen approach in `99_project_logs/WORK_LOG.md`.
6. If the task is impossible in the current context, state what is needed: another format, page screenshots, export, manual transcription, link, or external service.
