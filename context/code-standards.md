# Code Standards

## General

- Keep modules small, cohesive, and single-purpose.
- Fix root causes rather than layering workarounds.
- Respect system boundaries in `architecture-context.md`.
- Keep product requirements, schemas, rendering, and infrastructure responsibilities separate.
- Do not introduce dependencies or providers without recording the decision.

## Language-Agnostic Contracts

- Use the language and framework approved by the user once the technology stack is selected.
- Define explicit types or equivalent contracts for document payloads, component specifications, MCP arguments, and API boundaries.
- Treat model output, uploaded files, MCP arguments, and external data as untrusted.
- Validate all external input at system boundaries.
- Keep implementation types and JSON schemas aligned.
- Use clear, exhaustive representations for document blocks and interactive component types.
- Version schemas when a breaking payload change is required.

## AI-Generated Document Payloads

- ChatGPT must produce structured data conforming to `document-output-schema.json`.
- Do not rely on parsing arbitrary prose or executable code to build a document.
- Validate document structure before rendering or publishing.
- Preserve source anchors and distinguish paper-supported facts from explanatory inference.
- Keep each concept's reconstruction stages explicit and machine-readable.
- Record generation budget metadata and validation results.
- Never silently drop required content when a schema or budget check fails.

## MCP and API Routes

- Keep MCP tools narrow, documented, and purpose-specific.
- Validate tool arguments and enforce authorization before mutations.
- Return predictable structured responses, including clear error states.
- Keep request handlers thin.
- Long-running processing belongs in durable background jobs where appropriate.
- Do not assume MCP resources or server files automatically become model context; implement explicit retrieval or delivery.

## Rendering and Component Safety

- Render only registered component types or approved schema-defined primitives.
- Do not use `eval`, `Function`, arbitrary script injection, or unrestricted model-generated JavaScript.
- Sanitize any user-authored rich text and validate links.
- Components must define supported props, state, events, and fallback behavior.
- Keep component styling inside the X Notes design system.
- Ensure keyboard accessibility, responsive behavior, and meaningful empty/error states.

## Styling

- Once the UI design is approved, use centralized design tokens for visual properties.
- Do not invent or finalize colors, typography, spacing, borders, radii, or a visual theme before the user approves the design direction.
- Maintain a shared document shell across all generated research documents after the layout is confirmed.
- Interactive components may vary in behavior but must remain visually consistent with the approved design.
- Keep the reading experience clear, with visual emphasis reserved for important reasoning steps and interactions.

## Data and Storage

- Store document metadata, ownership, access policy, version records, and task status in the relational database.
- Store large document payloads and generated assets in object/blob storage.
- Store stable references to blobs in relational records.
- Use immutable published versions or an equivalent safe versioning model.
- Enforce owner/access checks on reads and mutations according to the implemented access policy.

## Testing

- Unit-test schema validators, budget checks, component registry resolution, and source-anchor validation.
- Test representative document payloads for the Attention Is All You Need MVP.
- Test the full path from MCP submission to published URL.
- Test malformed payloads, unsupported components, oversized documents, and publishing failures.
- Test mobile and desktop document rendering.
- Verify that all interactive controls work and are keyboard accessible.
