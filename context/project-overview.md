# X Notes

## Overview

X Notes is an AI-powered platform that transforms research papers into structured, interactive learning documents through concept-by-concept first-principles reconstruction.

The user supplies a research paper, optionally adds learning preferences, and uses X Notes through an AI chat interface. ChatGPT is the primary intelligence and document-generation engine. Xnotes supplies the methodology, schemas, component definitions, MCP tools, validation, rendering, storage, hosting, and publishing infrastructure.

X Notes is not intended to be a conventional PDF summarizer. Its central purpose is to help learners understand how the mechanisms in a research paper can be reasoned toward from fundamental starting points.

## Core Product Principle

For every major concept in a paper, reconstruct the idea as a learner-driven invention process:

1. **Initial Setup:** establish a simple baseline system and its assumptions.
2. **Problem Identification:** identify why the baseline is insufficient.
3. **Reasoning:** reason about what needs to change and why.
4. **Improvement:** introduce a modification that addresses the problem.
5. **Iteration:** inspect the improved system and repeat if important limitations remain.
6. **Convergence:** connect the final reconstructed mechanism to the paper's actual formulation.
7. **Design Decision Rationale:** briefly explain why important choices were made and, where useful, what alternatives they address.

Apply this method independently to each major concept. Then integrate the reconstructed concepts to explain how the complete architecture or contribution in the paper emerges.

This is a pedagogical reconstruction, not a claim that the original authors historically followed the same sequence.

## Core User Flow

1. User opens ChatGPT with X Notes available.
2. User uploads a research paper PDF.
3. User optionally supplies a prompt specifying learning level, explanation depth, mathematical rigor, or focus areas.
4. ChatGPT accesses X Notes methodology, schemas, component definitions, and publishing tools through MCP.
5. ChatGPT understands and structures the paper, identifying concepts, equations, figures, and dependencies.
6. ChatGPT creates a concept-wise learning plan and reconstruction sequence.
7. ChatGPT reconstructs each major concept through initial setup, limitation, reasoning, improvement, iteration, and convergence.
8. ChatGPT integrates the concepts into the complete paper-level system or contribution.
9. ChatGPT generates explanations and declarative interactive component specifications within defined budgets.
10. X Notes validates the structured payload and renders a preview.
11. X Notes stores and publishes the validated document.
12. MCP returns a unique shareable URL and document metadata to ChatGPT.
13. ChatGPT presents the URL to the user.

## Core Features

### Research Paper Understanding

- Accept research papers in PDF format.
- Understand paper structure, sections, subsections, equations, figures, tables, and captions.
- Identify major concepts, mechanisms, contributions, and dependencies.
- Preserve source anchors to the original paper where available.
- Use backend extraction assistance when needed, while ChatGPT remains responsible for interpretation and learning-plan reasoning.

### Concept-Wise First-Principles Reconstruction

- Break the paper into major concepts.
- Establish prerequisites and an initial baseline for each concept.
- Identify limitations and failure points.
- Reason about necessary changes.
- Introduce improvements progressively.
- Repeat the process until the paper's mechanism is reconstructed.
- Explain important design decisions concisely.
- Distinguish pedagogical reconstruction from historical claims about the authors' actual process.

### Concept Integration

- Connect independently reconstructed concepts using their dependencies.
- Explain how mechanisms interact.
- Reconstruct the paper's overall architecture or contribution.
- Relate the combined system to the original research problem.

### Interactive Learning Documents

- Generate progressive explanations, equations, code examples, and paper references.
- Use predefined interactive components from the X Notes component library.
- Allow ChatGPT to request custom declarative component specifications when needed.
- Use interactions to demonstrate baselines, limitations, improvements, and mechanism behavior.
- Maintain a consistent document layout and visual identity across papers.
- Render only approved, schema-validated component types.

### Generation Budget and Quality Assurance

Initial configurable defaults:
- 6–8 major learning sections.
- 4–6 interactive components.
- 400–600 words per concept.

Budgets exist to reduce cognitive overload and repetitive explanations. They must not remove essential reasoning, equations, limitations, or the connection to the paper. Trim redundant wording and optional examples first.

Validate content structure, methodology stages, source anchors, component schemas, safety, visual compliance, and publishing requirements before publication.

### Publishing and Document Management

- Generate a unique document identifier.
- Publish a shareable document URL.
- Support access policies when implemented and tested.
- Store document payloads and assets.
- Preserve published versions when a document is regenerated.
- Return URL and metadata to ChatGPT.

## Instruction and Schema Files

- `methodology/first-principles-approach.md` — concept reconstruction pedagogy.
- `generation/document-generation.md` — content and document assembly rules.
- `generation/component-generation.md` — predefined and custom component rules.
- `generation/document-output-schema.json` — canonical document payload contract.
- `generation/generation-constraints.md` — section, word, and interaction budgets.
- `design-system/design-guidelines.md` — visual identity and tokens.
- `design-system/layout-specification.md` — shared document layout.
- `design-system/component-guidelines.md` — component appearance and behavior.
- `components/component-registry.json` — available component catalogue.
- `components/component-schema.json` — component configuration contract.

## Initial MVP

The first demonstration paper is *Attention Is All You Need*.

The MVP should demonstrate:
- Paper understanding and concept decomposition.
- A coherent learning dependency sequence.
- First-principles reconstruction of selected major concepts, such as self-attention, positional encoding, residual connections, layer normalization, and feed-forward networks.
- Concept integration into the Transformer architecture.
- A small set of meaningful interactive components.
- Consistent document layout.
- Schema validation, rendering, hosting, and shareable URL delivery through the intended ChatGPT/MCP workflow.

The first demo should prioritize quality of reconstruction over breadth of paper coverage.

## Scope

### In Scope

- Research paper PDF input and optional user customization.
- ChatGPT-led paper understanding and learning planning.
- Concept-by-concept first-principles reconstruction.
- Concept dependency planning and final system synthesis.
- Structured document and component generation.
- Predefined interactive component library.
- Constrained custom component specifications.
- Consistent document design and navigation.
- Generation budgets and validation.
- MCP integration, publishing, hosting, and shareable URLs.
- Basic document metadata and version management.

### Out Of Scope For Initial MVP

- Building or training an independent foundation model.
- Replacing ChatGPT's reasoning with a separate X Notes AI engine.
- Arbitrary execution of AI-generated JavaScript or HTML.
- Full collaborative workspaces.
- Advanced learner analytics and long-term progress tracking.
- Large curated paper library.
- Enterprise administration and billing.
- Mobile-native applications.
- Comprehensive export and offline modes unless required by MVP validation.

## Future Scope

- Interactive concept dependency graphs.
- Active recall checkpoints and self-quizzing.
- Mathematical and algorithmic simulators.
- Comparative paper views and alternative-approach diffs.
- Adjustable beginner, engineer, and research-level explanations.
- Bookmarks and personal reference library.
- Full HTML/PDF/Markdown export.
- Collaborative research workspaces.

## Success Criteria

1. A user can submit a research paper and optional learning preferences through the intended AI chat workflow.
2. ChatGPT identifies the paper's major concepts and their dependencies.
3. Each selected major concept is reconstructed through the defined first-principles lifecycle.
4. The final document connects reconstructed concepts into the paper's overall contribution.
5. Explanations remain concise without omitting essential reasoning.
6. Interactive components meaningfully demonstrate the concepts.
7. The generated payload conforms to the document and component schemas.
8. The document renders consistently across supported screen sizes.
9. The validated document is hosted and a working shareable URL is returned to ChatGPT.
10. The architecture preserves the separation between ChatGPT intelligence and X Notes infrastructure.


## Decisions Not Yet Confirmed

- UI design, visual identity, typography, colors, layout details, and interaction styling.
- Programming languages and application frameworks.
- Database, ORM, object storage, hosting, deployment, and background-job providers.
- Specific PDF-processing libraries and rendering libraries.
- Exact MCP client/distribution approach and its implementation details.

Do not add any of these as finalized technology-stack decisions without first asking the user and obtaining explicit approval.
