# Architecture Context

## Product Architecture Principle

X Notes separates intelligence from execution.

- **Intelligence and document authoring — ChatGPT:** understands the uploaded research paper, extracts concepts and dependencies, plans the learning sequence, performs first-principles reconstruction, writes explanations, chooses interactions, and produces the structured document payload.
- **Infrastructure — X Notes:** exposes methodology and schemas, provides MCP tools, optionally assists with PDF extraction, validates the payload, renders approved components, assembles the document, stores and hosts it, manages access/versioning, and returns a shareable URL.

Do not duplicate ChatGPT's core reasoning and authoring responsibilities in a separate backend AI engine.

## Proposed System Flow

1. User uploads a research paper PDF and optionally supplies learning preferences.
2. ChatGPT invokes X Notes MCP tools and receives the required instructions, schemas, and component catalogue.
3. ChatGPT understands the paper; optional backend PDF-processing tools may assist with extraction and source anchoring.
4. ChatGPT creates a concept-wise learning plan and dependency graph.
5. ChatGPT reconstructs each major concept from an initial setup through limitations, reasoning, improvements, iteration, and convergence to the paper's mechanism.
6. ChatGPT integrates the concepts into the paper's overall architecture or contribution.
7. ChatGPT generates explanations and declarative interactive component specifications.
8. Generation budgets and output constraints are checked.
9. The payload is validated and previewed.
10. The publishing service stores and hosts the validated document and assets.
11. Version metadata and access policy are recorded.
12. MCP returns the document URL and metadata to ChatGPT for delivery to the user.

## First-Principles Reconstruction Model

Apply this sequence to each major concept:

1. **Initial Setup:** establish the simplest useful baseline, assumptions, and prerequisites.
2. **Problem Identification:** expose limitations, failures, bottlenecks, or missing capabilities.
3. **Reasoning:** explain what needs to change and why.
4. **Improvement:** introduce a modification that addresses the identified problem.
5. **Iterative Development:** repeat the process if important limitations remain.
6. **Convergence:** connect the reconstructed mechanism to the formulation in the research paper.
7. **Design Decision Rationale:** briefly explain important choices and trade-offs.

After concept-level reconstruction, integrate the concepts according to their dependencies and explain how they form the paper's complete system or contribution.

This is a pedagogical reconstruction, not a claim about the historical order in which researchers invented the ideas.

## System Boundaries

The logical responsibilities are defined, but the implementation stack and repository layout are not finalized. Do not assume or introduce a frontend framework, backend framework, programming language, database, ORM, queue, hosting provider, file-storage provider, or UI library without asking the user and receiving approval.

Technology choices must be recorded in the progress tracker only after the user confirms them.

## Data and Storage Model

Recommended separation:

- **Metadata persistence:** user/owner association, document metadata, document IDs, access policy, version records, publishing status, and task records.
- **Document and asset storage:** structured document payloads, generated assets, and published versions.
- **Renderer:** reads a validated document payload and renders it using the confirmed X Notes layout and approved component registry.
- **URL:** a stable document route resolves a document ID and the selected published version.

The storage technology, database, and rendering framework remain undecided until the user approves them.

Do not store large generated document payloads or media directly in relational metadata tables unless there is a documented reason.

## MCP Responsibilities

MCP should expose only the capabilities ChatGPT needs, for example:
- Retrieve methodology and generation instructions.
- Retrieve document output and component schemas.
- Retrieve component registry and design constraints.
- Submit or publish a validated document payload.
- Retrieve publishing status and document URL.
- Manage document versions when explicitly supported.

A file existing on the server does not automatically put it in model context. Decide whether instructions are delivered through MCP resources, prompts, tool descriptions, or explicit retrieval tools.

## Renderer and Component Model

- The document renderer owns the consistent page shell, navigation, typography, spacing, and responsive behavior.
- The component renderer maps declarative component specifications to approved, implemented UI components.
- Predefined components are preferred.
- Custom interactions must be described through a constrained schema and rendered from approved primitives.
- Do not execute arbitrary HTML/JavaScript generated by the model.
- Each interactive component must have an educational purpose connected to the concept's reconstruction.

## Generation Budget Defaults

Starting defaults from the product specification:
- 6–8 major learning sections
- 4–6 interactive components
- 400–600 words per concept

These are configurable defaults to validate during the MVP. Budgets should be represented in the generation constraints and output schema, then checked by the validator. If limits are reached, trim repeated wording and optional examples before essential reasoning, equations, or source connections.

## Validation Responsibilities

Validate:
- Document payload against the output schema.
- Required reconstruction stages for each major concept.
- Concept integration and source anchors.
- Word/section/component budgets.
- Component names, props, state, and supported actions.
- Unsafe or unsupported execution requests.
- Required metadata and publishing permissions.
- Renderer compatibility and responsive layout.

Content verification against the paper should be performed by ChatGPT during generation and review; deterministic backend validation can check structure and source-anchor presence but cannot independently prove semantic truth.

## Publishing and Versioning

- Generate a unique document ID.
- Store validated payload and assets.
- Publish a stable shareable URL.
- Support public/private access only when access controls are implemented and tested.
- Preserve prior published versions when regenerating.
- Record version number, creation time, source-paper metadata, and generation status.
- Return URL and useful metadata to ChatGPT through the MCP response.

## Invariants

1. ChatGPT is the primary reasoning and document-generation engine.
2. X Notes infrastructure supports and constrains generation; it does not silently replace ChatGPT's pedagogical reasoning.
3. Every major concept uses the first-principles reconstruction lifecycle.
4. Reconstructed concepts are integrated into the paper's overall contribution.
5. Generated component execution is constrained to approved renderer primitives.
6. Every generated document follows one consistent X Notes layout and design system.
7. Essential reasoning cannot be omitted solely to satisfy a length budget.
8. Source references must be grounded in the uploaded paper.
9. Authentication and ownership are enforced at every mutation boundary.
10. Large document payloads and assets are stored separately from relational metadata.
11. Publishing occurs only after required validation succeeds.
12. Version history must not silently overwrite prior published content.
