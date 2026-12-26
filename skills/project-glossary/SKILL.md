---
name: "project-glossary"
description: "Create, consult and maintain a project's Markdown glossary. Use when setting up or maintaining any project, or when a term is ambiguous, corrected, missing or stale."
---
 
# Project glossary
 
Create, use and maintain a plain Markdown glossary of what people mean in the project.
 
## Review rule: before any glossary write, including creation
 
Propose exactly one conceptual change. Explain why, identify the target file, show the exact diff (the entire new file for creation), and wait for a human to read and explicitly approve that diff. Apply only the approved diff. If it changes, seek fresh review and approval.
 
No automatic, blanket or batch approvals. Adding a term and revising an existing meaning require separate rounds, even under one heading.
 
A general request to set up or maintain a project, a standing instruction, an auto-accept mode, or another agent's agreement is not approval of a diff. Subagents may gather evidence and draft a proposal, but must not write to the glossary. In an unattended run, report the proposal and leave the file unchanged.
 
## When this applies in a project
 
- **Project setup:** Look for an existing glossary. If none exists, propose one as part of setup, following "Start small". If no meaning is well supported yet, say so and wait until one is. Do not invent a term to fill the file.
- **After the glossary is created:** If the project has an instructions file (such as `CLAUDE.md` or `AGENTS.md`), offer to add one line that points to the glossary, so later sessions find it. Show that edit separately.
- **Ordinary work:** Consult the glossary, as described below.
- **Project maintenance:** When reviewing or updating project docs, check whether glossary entries still match current usage and evidence. Propose the single most useful change first.
 
## Start small
 
Find and read the existing glossary. Preserve its conventions, IDs and links. If none exists, propose a location, a title, a short scope statement and just one well-supported meaning.
 
## Choose useful terms
 
Prioritize recurring shorthand, local meanings and distinctions that change decisions. Check actual usage against current documentation, examples and observed behavior. A matching name alone is insufficient. If sources conflict, flag the uncertainty and ask for clarification.
 
## Protect sources
 
Cite the strongest evidence the intended audience may access. For external sharing, use only verified public sources and material cleared for release. Exclude private details, links and metadata, including from examples. If the exact diff contains restricted information, review it privately with an authorized human. Approval to edit is not permission to publish.
 
## Conceptual model
 
Use the [W3C SKOS Reference](https://www.w3.org/TR/skos-reference/) (Simple Knowledge Organization System, §§5, 7–8) as the conceptual model. Formal SKOS data are RDF triples. This Markdown layout is a local convention, not a SKOS serialization.
 
- Heading → `skos:prefLabel`: at most one preferred name per concept per language.
- Alternative label → `skos:altLabel`: another name for the same concept.
- Definition → `skos:definition`: what distinguishes the concept.
- Scope note → `skos:scopeNote`: where or when the meaning applies.
- Related → `skos:related`: a distinct associated concept, neither broader nor narrower.
 
Give each meaning its own bullet and stable, unique ID, even when meanings share a heading. Keep the ID when wording changes. Omit unused optional fields.
 
```markdown
## Preferred label
- **ID:** `stable-id` · **Scope note:** Domain or context.
  **Definition:** One sentence distinguishing this concept from similar ones.
  **Alternative label:** Synonym · **Related:** [Associated concept](#associated-concept)
  **Usage:** Clue for choosing this meaning. · **Source:** Evidence citation.
```
 
Use **See** to redirect a synonym without creating another ID.
 
## During ordinary work
 
Consult the glossary. Prefer the user's explicit meaning, then task context, then common project usage. If still ambiguous, state your reading and why, then proceed unless the choice materially affects the result or risk. In that case, ask first. Keep the reading until corrected or context changes.
 
When you notice repeated confusion, a correction, a missing meaning or stale evidence, proactively propose the smallest useful change under the same review rule. Continue unrelated work while awaiting approval.
