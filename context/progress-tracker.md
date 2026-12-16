# Progress Tracker

Update this file whenever the active phase, implementation state, or a material architecture decision changes.

## Current Phase

- Product specification and context setup

## Current Goal

- Establish the X Notes project context and validate the MVP architecture before implementation.


## Completed

- Defined X Notes as an interactive research-paper learning experience.
- Established ChatGPT as the primary intelligence and document-generation engine.
- Defined X Notes infrastructure as the MCP, instruction/schema, validation, rendering, storage, hosting, and publishing layer.
- Defined concept-wise first-principles reconstruction:
  Initial Setup -> Problem Identification -> Reasoning -> Improvement -> Iteration -> Convergence -> Design Decision Rationale.
- Defined concept integration and final system synthesis.
- Identified the need for document generation budgets and consistent document layout.
- Created initial context files based on the supplied X Notes specification.

## In Progress

- Research and formalization of the first-principles teaching methodology.
- Research and selection of interactive learning patterns.
- Definition of the document output schema and component registry.
- MVP technical stack and hosting decisions.

## Next Up

1. Inspect and finalize the first-principles methodology using the intended CampusX source material.
2. Define the canonical document layout and navigation.
3. Define document-output-schema.json.
4. Define component-schema.json and component-registry.json.
5. Define generation-constraints.md with testable budget rules.
6. Prototype one concept reconstruction from *Attention Is All You Need*.
7. Implement the smallest end-to-end publishing flow.
8. Add the first MCP integration and test URL delivery.

## Open Questions

- Which exact MCP client/distribution route will be supported first, and what are its current file-upload constraints?
- How will the uploaded PDF be made available to ChatGPT and the X Notes backend?
- Which framework and hosting provider will serve generated documents?
- Will the initial document payload be JSON rendered by a fixed frontend, or a constrained HTML artifact?
- What exact public/private access controls are required for the MVP?
- What are the final document length, section, and component budgets after testing?
- Which interactive component types are essential for the first paper?
- How will source anchors map to PDF pages, sections, equations, and figures?
- What is the fallback if the paper contains scanned pages, complex equations, or figures that cannot be extracted reliably?

## Architecture Decisions

- ChatGPT is the primary reasoning and document-generation engine.
- X Notes provides supporting instructions, schemas, MCP tools, validation, rendering, storage, hosting, and publishing.
- Each major concept is reconstructed independently from a baseline through problem-driven improvements.
- Reconstructed concepts are integrated into the paper's overall architecture or contribution.
- Generated interactions use declarative, validated specifications and approved renderer primitives; arbitrary model-generated scripts are not executed.
- A common document layout and design system apply to all generated research documents.
- Initial generation budget defaults: 6–8 major sections, 4–6 interactive components, and 400–600 words per concept. These remain subject to MVP validation.
- Framework, database, storage, and hosting providers are not finalized in this context.

## Session Notes

- First MVP paper: *Attention Is All You Need*.
- Important distinction: X Notes performs a pedagogical reconstruction of how a learner could arrive at the paper's mechanisms. Do not present that as the historical invention sequence of the paper's authors.
- Keep design-decision rationales concise so the document stays focused and within its content budget.
- Update this tracker with actual implementation state; do not mark planned work as completed.
