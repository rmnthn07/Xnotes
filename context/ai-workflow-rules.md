# Development Workflow

## Approach

Build X Notes incrementally using a spec-driven workflow. The context files define what to build, the boundaries between ChatGPT and X Notes infrastructure, the learning methodology, and the current implementation state.

Work in small, end-to-end verifiable increments. Prefer a working vertical slice over speculative platform breadth.

## Core Workflow Principles

1. Read all context files in the order specified by `AGENTS.md`.
2. Confirm the current goal and actual progress in `progress-tracker.md`.
3. Work on one feature unit or subsystem at a time.
4. Preserve the product's first-principles reconstruction methodology.
5. Keep ChatGPT generation responsibilities separate from backend and renderer responsibilities.
6. Validate assumptions and schemas at system boundaries.
7. Update context documentation when a decision changes the specification.

## When To Split Work

Split an implementation step if it combines:

- MCP tool changes and unrelated frontend work
- PDF ingestion and document publishing
- AI prompt/instruction changes and renderer implementation
- Component schema changes and unrelated design-system changes
- Authentication/access control and document-generation logic
- Multiple independent API routes or background workflows

If a change cannot be tested end to end within a small scope, split it.

## Handling Missing Requirements

- Do not invent product behavior that is not defined in the context files.
- Record unresolved product or technical decisions in `progress-tracker.md`.
- Distinguish confirmed requirements from recommendations and assumptions.
- Do not treat a proposed technology as finalized unless `architecture-context.md` records the decision.
- Do not assume that files on the MCP server automatically enter ChatGPT's context. Define how instructions and schemas are exposed through MCP resources, prompts, or tools.

## AI Generation Rules

- ChatGPT is the primary generation engine.
- Generate a structured document payload according to `document-output-schema.json`.
- Apply first-principles reconstruction to each major concept, not only to the paper as a whole.
- Keep each design-decision rationale concise.
- Connect independently reconstructed concepts during the system-synthesis stage.
- Preserve source anchors to paper sections, equations, figures, and tables where available.
- Never fabricate citations, equations, experimental results, or historical author reasoning.
- If the paper does not provide enough evidence for a claim, label the explanation as inference or omit it.

## Component Safety

- Prefer predefined components from the component registry.
- Allow custom interactions only through approved declarative component specifications.
- Validate component type, props, state model, and supported actions.
- Never execute arbitrary code or scripts supplied in a generated document.
- Keep visual styling controlled by the X Notes design system.

## Generation Budget Rules

Initial planning defaults from the product specification:
- 6–8 major learning sections
- 4–6 interactive components
- 400–600 words per concept

Treat these as configurable starting defaults, not immutable limits. The final budget must be applied consistently by the planner, output schema, validator, and document layout. Essential reasoning must not be cut merely to satisfy a word count; remove repetition and optional examples first.

## Before Moving To The Next Unit

1. The current unit works end to end within its defined scope.
2. Relevant schemas and input validation are covered by tests.
3. No invariant in `architecture-context.md` was violated.
4. Security and access boundaries are preserved.
5. `progress-tracker.md` reflects actual completed work.
