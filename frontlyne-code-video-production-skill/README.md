# Frontlyne — Code-Based Video Production Skill

**Edition:** 1.0  
**Research checked:** 5 December 2026  
**Purpose:** A reusable creative, educational and technical production system for original code-generated videos made specifically for Frontlyne.

## What this is

This folder is Frontlyne's video-production playbook. It gives an AI coding assistant, creative collaborator or producer a consistent standard for research, concept development, scripting, storyboarding, animation, rendering, distribution and performance review.

It is deliberately written for **Frontlyne as an independent brand**. It is not a Joshua Omole personal-brand playbook and must not inherit his personal-brand positioning, palette, services or audience.

## Frontlyne at a glance

- **Brand line:** Modern Business Intelligence for the Frontline Entrepreneur.
- **Core colours:** Black `#0A0A0A` and orange `#F27D26`.
- **Audience:** Nigeria-first frontline entrepreneurs and small-business operators, with room to extend to wider African audiences as the brand's strategy evolves.
- **Editorial starting point:** Educational / How-To.
- **Default explainer length:** Approximately 2–3 minutes when the subject needs that much room.
- **Established character:** Tobby, a young Nigerian/West African character in a Frontlyne vest. Use the approved character asset as the source of truth.
- **Primary promise:** Make business knowledge easier to understand and apply in everyday business decisions.

## Start here

1. Read [`SKILL.md`](SKILL.md), the mandatory operating instructions.
2. Read the creative brief, brand boundaries, audience context, editorial pillars and visual identity in `00-foundation/`.
3. Select a format from [`01-formats/video-format-library.md`](01-formats/video-format-library.md).
4. Verify facts using [`02-production/research-and-fact-checking.md`](02-production/research-and-fact-checking.md).
5. Use the brief, script/storyboard, scene and research templates in `03-templates/`.
6. Build with the technical stack and production workflow in `02-production/`.
7. Review the rendered result with the quality-control checklist before publishing.

## Folder map

- `00-foundation/` — brand direction, audience, voice, content strategy, visual language, Tobby, storytelling, motion and audio.
- `01-formats/` — repeatable video formats and content-series architecture.
- `02-production/` — research, workflow, code architecture, rendering, publishing and measurement.
- `03-templates/` — reusable briefs, storyboards, scene specs, research and asset registers.
- `04-research/` — synthesis of relevant evidence and a dated source library.
- `05-examples/` — a worked example treatment for a practical business explainer.
- `06-assets/` — reserved folders for approved Tobby, logos, sound, backgrounds and UI mockups.

## Important assumptions and boundaries

- The Frontlyne palette is grounded in the known brand colours `#0A0A0A` and `#F27D26`. Secondary colours and production fonts are intentionally not declared official; use current approved brand files or clearly label proposals.
- The audience is not homogeneous. The 2026 SMEDAN/GIZ digital-transformation research identifies different MSME adoption profiles and reports cost, connectivity and trust barriers. Videos should not assume every viewer has the same tools, resources or level of digital confidence.
- The 2–3 minute explainer is a starting format, not a universal performance rule. Teach the lesson in the time it needs.
- The default technical recommendation is Remotion + React + TypeScript + SVG/CSS, with Python for supporting asset/data tasks and FFmpeg for finishing. Continue using a working Python/FFmpeg pipeline where that is the better fit.
- Platform specifications and copyright rules change. Re-check them before each campaign, especially music eligibility and safe zones.
- Examples containing money or business metrics are illustrative unless expressly sourced and dated.

## Using this as an agent skill

Keep the entire `frontlyne-code-video-production-skill` folder together so that `SKILL.md` can reference supporting documents. In a folder-aware agent environment, install the folder in the appropriate skills directory. Otherwise, attach or open `SKILL.md` and the relevant references before a Frontlyne video task.

A useful invocation is:

> “Use the Frontlyne Code-Based Video Production skill. Read SKILL.md, follow the Frontlyne brand boundaries, research the subject, then use the relevant format, workflow and templates.”

## Updating the skill

Treat this as a living brand standard. Update the audience and content strategy when Frontlyne learns from its real audience. Update visual tokens only from approved brand decisions. Re-check research links and platform requirements at least quarterly and before major campaigns. Record significant changes in `INDEX.md` or the relevant reference file.
