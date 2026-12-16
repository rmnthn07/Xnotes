  # X Notes — Agent Instructions

  ## Product Identity

  X Notes transforms research papers into interactive learning documents by reconstructing the paper's major concepts from fundamental starting points. ChatGPT is the primary intelligence and document-generation engine. X Notes supplies the methodology, schemas, component definitions, validation, rendering, storage, hosting, and publishing tools.

  ## Required Reading Order

  Before making implementation or architectural decisions, read these files in order:

  1. `context/project-overview.md` — product definition, user journey, goals, scope, and success criteria
  2. `context/architecture-context.md` — system boundaries, data flow, storage, publishing, and invariants
  3. `context/code-standards.md` — implementation rules and conventions
  4. `context/ai-workflow-rules.md` — development workflow, scoping, and delivery rules
  5. `context/progress-tracker.md` — actual project state, open questions, and next steps

  ## Core Product Rule

  Do not reduce X Notes to a PDF summarizer or a generic interactive explainer. Its defining learning method is concept-by-concept first-principles reconstruction:

  `Initial Setup -> Problem / Limitation -> Reasoning -> Improvement -> Iteration -> Convergence to the Paper`

  Then independently reconstructed concepts are integrated to explain the paper's complete system or contribution.

  Do not claim that the reconstructed teaching sequence is the historical sequence followed by the paper's authors unless the source explicitly establishes that fact. Present it as a pedagogical reconstruction.

  ## Responsibility Boundary

  - ChatGPT performs paper understanding, concept decomposition, learning planning, reasoning, explanation writing, and generation of the structured document payload.
  - X Notes infrastructure exposes instructions and tools, validates payloads, renders approved components, stores and hosts documents, manages access, and returns a shareable URL.
  - Do not introduce a second independent AI generation engine unless explicitly approved as a future architectural change.

  ## Implementation Rules

  - Treat context files as the current project specification.
  - Do not invent undefined product behavior. Record ambiguity in `progress-tracker.md`.
  - Keep generated component execution constrained to approved renderer primitives and validated schemas. Do not execute arbitrary model-generated scripts.
  - Enforce generation budgets without omitting essential reasoning steps.
  - Update the relevant context file whenever implementation changes architecture, scope, UI standards, or code conventions.
  - Update `context/progress-tracker.md` after each meaningful implementation change.


  ## Unconfirmed Decisions

  The UI design and technology stack are not finalized. Do not create or assume a UI specification or select frameworks, languages, databases, hosting, storage, or other stack components without first asking the user and receiving approval.
