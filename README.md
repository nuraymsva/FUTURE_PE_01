# FUTURE_PE_01: AI Website Copy Generator for Local Businesses

**Internship:** Future Interns, Prompt Engineering Track
**Task:** 1

## Overview
This project builds a structured prompt system that generates conversion-focused,
website-ready copy for local businesses: homepage copy, service page content, and
call-to-action (CTA) sections, with tone adapted to the type of business.

## Business Chosen
**Orxideya Beauty Studio**, a premium beauty salon with a bridal focus in Baku,
Azerbaijan. All copy was written as if for a real client, using only facts from
the client brief (`docs/client-brief.md`).

## Tools Used
- ChatGPT (copy generation and testing)
- Claude (guidance on prompt structure and evaluation)
- GitHub (documentation and delivery)

## Prompt Logic
Every prompt uses the same five-part structure:
1. **Role:** the expertise and writing style the model should take on
2. **Context:** the client brief, including confirmed facts only
3. **Task:** what exactly to produce
4. **Constraints:** what to avoid (invented facts, medical claims, clichés,
   superlatives) and what to require (a concrete benefit per section)
5. **Output format:** an exact structure so the copy is website-ready

Key principles:
- **Facts first:** the model may use only confirmed details; where details are
  missing, a fixed fallback line is required instead of guessing.
- **Test, evaluate, improve:** each prompt was run, the output was checked
  against a list of problems, and the prompt was revised. Notes are in
  `docs/notes.md`.
- **Human edit:** the final copy files are human-edited versions of the AI
  output, as in a real client project.
- **Reusable:** the client brief and the tone profile are separate blocks, so
  the same structure works for other businesses.

## Repository Structure
- `docs/client-brief.md`: confirmed information about the client
- `docs/notes.md`: test results, problems found, and decisions
- `prompts/01-homepage-prompt-v1.md`, `02-homepage-prompt-v2.md`: homepage prompts
- `prompts/03-services-prompt-v1.md`: services page prompt
- `prompts/04-cta-prompt-v1.md`: CTA prompt (booking, contact, trust, urgency, location)
- `prompts/05-tone-adaptation-template.md`: reusable template for tone adaptation
- `outputs/homepage-copy-*.md`, `services-copy-*.md`, `cta-copy-*.md`: raw AI
  outputs (`v1`, `v2`) and final human-edited versions (`final`)
- `outputs/tone-adaptation/`: tone demos for a cafe, a clinic, and an agency
- `prototype-lumiere/`: early prompt tests using a fictional client

## Tone Adaptation
The same template was run with three tone profiles: friendly (cafe), professional
and calm (clinic), and professional and confident (agency). The cafe, clinic, and
agency are fictional and used only to show how the tone changes.

## Project History
**Prototype phase** (`prototype-lumiere/`): the prompts were first developed and
tested with a fictional client to refine the prompt structure.

**Final deliverables** (`prompts/`, `outputs/`, `docs/`): built for the real
client, Orxideya Beauty Studio.
