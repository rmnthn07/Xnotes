# X Notes --- Generation Constraints

## 1. Agreed Default Limits

  ------------------------------------------------------------------------
  Constraint                       Initial guideline How to interpret it
  --------------------- ---------------------------- ---------------------
  Major learning                  Approximately 6--8 A target for the
  sections                                           document's top-level
                                                     structure, not a
                                                     limit on the number
                                                     of concepts.

  Interactive                 Approximately 4--6 per A target for useful
  components                                document interactive elements
                                                     across the document,
                                                     not a quota that must
                                                     be filled.

  Concept explanation   Approximately 400-600 words A flexible planning
  budget                           per major concept range to support a
                                                     meaningful
                                                     explanation, not a
                                                     hard minimum or
                                                     maximum.
  ------------------------------------------------------------------------

These values are starting points. Adjust them when the paper's scope,
complexity, or learning objectives justify doing so.

The 6--8 section guideline does **not** mean that a paper may contain
only 6--8 concepts. Related concepts may be grouped under a top-level
section, with distinct concept-level explanations beneath it. Do not
omit an important concept simply to meet the section target.

Do not pad a simple concept to reach 400 words or stop explaining a
complex concept merely because it reaches 600 words. Use the space the
concept genuinely needs.

No fixed total document word count, total token ceiling, or maximum
number of major concepts has been established. Do not invent one.

## 2. Adaptive Content Allocation

Do not allocate equal space to every concept.

Estimate the depth and explanation budget for each major concept using:

-   Its importance to the paper's central contribution.
-   The number and difficulty of prerequisite ideas.
-   The number of meaningful limitations and improvements needed to
    reach the final mechanism.
-   Mathematical, algorithmic, or implementation complexity.
-   The explanation needed to connect the concept to the paper's actual
    method.

Give foundational or central concepts more space when necessary. Keep
supporting concepts concise when they can be understood without
extensive reconstruction.

Identify the major concepts before deciding the document structure.
Group related concepts where that improves the learning sequence, but
retain distinct explanations for concepts that require their own
reconstruction.

## 3. Preserve the First-Principles Learning Process

Content limits must not remove the reasoning that makes the learning
method effective.

For each major concept, preserve the applicable stages:

1.  Briefly introduce the concept and its purpose without revealing the
    complete advanced mechanism prematurely.
2.  Start from the simplest useful setup.
3.  Identify a meaningful limitation of that setup.
4.  Explain why the limitation matters and reason toward an improvement.
5.  Introduce and implement or demonstrate the improvement.
6.  Repeat the limitation → reasoning → improvement → implementation
    cycle only when another meaningful step is needed.
7.  Connect the progression to the mechanism used in the research paper.
8.  Explain important design decisions concisely.

Do not force every concept to have the same number of iterations. Do not
invent limitations to create extra stages. Stop when the paper's
mechanism is understandable and further iterations would add little
learning value.

The reconstruction is a teaching path, not a claim that the paper's
authors historically developed the idea in that exact sequence.

## 4. What to Prioritize When Limits Are Reached

If the planned document becomes too long, shorten it in this order:

1.  Repeated explanations and redundant wording.
2.  Optional examples that do not add a new insight.
3.  Supplementary background that is not needed to understand the
    concept.
4.  Nonessential implementation detail.
5.  Optional FAQs and secondary interactions.

Preserve the following learning elements:

1.  The core concept and initial setup.
2.  Important limitations of the simpler approach.
3.  The reasoning behind essential improvements.
4.  Necessary implementation, worked examples, or demonstrations.
5.  The connection to the paper's final mechanism.
6.  Integration of the concepts into the paper's overall contribution.

Never remove an essential reasoning step or necessary demonstration
merely to satisfy a word target. Conciseness must come from removing
unnecessary material, not from skipping the logic the learner needs.

## 5. Interactive Component Budget

Aim for approximately 4--6 interactive components across the complete
document.

Choose components based on learning value, not to fill the target. Use
them when they help learners:

-   Inspect or manipulate a mechanism.
-   Compare successive stages of an idea.
-   Trace an algorithm or information flow.
-   Explore an equation or parameter.
-   Test understanding.

Fewer than four are acceptable when the subject does not benefit from
more. Exceed the guideline only when additional interactions provide
clear educational value. Prefer a small number of useful interactions
over decorative, repetitive, or distracting elements.

Use approved component definitions and schemas. Do not generate or
execute unrestricted scripts.

## 6. Section and Document Planning

Aim for approximately 6--8 top-level learning sections, while letting
the paper's structure and concept dependencies determine the final
organization.

-   Combine closely related concepts when doing so improves
    understanding.
-   Give a concept its own subsection or learning unit when it needs a
    distinct reconstruction.
-   Do not create sections solely to reach the suggested count.
-   Do not omit important concepts to stay within the suggested count.
-   Include a final integration section explaining how the concepts work
    together to produce the paper's overall method or contribution.
-   Keep FAQs limited and supplementary; they must not repeat the main
    explanation.

The top-level section count and the number of concepts are different
measures. Use the section target to organize the document, not to
restrict its intellectual coverage.

## 7. When the Scope Cannot Fit

If a paper is too broad or technically demanding to explain accurately
within a reasonable document:

1.  Do not silently omit essential concepts.
2.  Do not compress explanations until the reasoning becomes unclear.
3.  Identify the scope that can be covered reliably.
4.  State the limitation or recommend narrowing the focus.
5.  Preserve source accuracy and distinguish paper claims from
    background explanations or illustrative examples.

A longer document is preferable to an incomplete or misleading
reconstruction when the additional space is genuinely necessary.

## 8. Generation Budget Plan

Before generating the complete document, create an internal plan that
identifies:

-   The paper's major concepts and their learning order.
-   The proposed top-level sections and the concepts grouped within
    them.
-   The relative depth and estimated word budget for each major concept.
-   The meaningful reconstruction iterations required for each concept.
-   The interactive components planned and the learning objective of
    each.
-   The final integration of concepts.

Adjust the plan when the paper's structure or the reasoning reveals that
a different allocation is needed. Do not force the content to fit a
preliminary estimate.

## 9. Final Quality Check

Before publishing, verify that:

-   The document is focused and avoids unnecessary repetition.
-   The top-level structure is clear and the major concepts are covered.
-   Important concepts receive enough explanation for genuine
    understanding.
-   Each reconstruction starts simply and reaches the paper's actual
    mechanism.
-   Limitations appear before the improvements they motivate.
-   Important improvements include clear reasoning and appropriate
    implementation or demonstration.
-   No essential reasoning was removed to meet a word target.
-   Interactive components serve a clear learning purpose.
-   Concepts are integrated into the paper's overall contribution.
-   The paper's claims, equations, terminology, and source references
    remain accurate.

## 10. Governing Rule

**Optimize for understanding, not for hitting a number.**

The limits guide planning and prevent uncontrolled generation. They must
never override the central purpose of X Notes: helping learners
understand a research paper by progressively reconstructing its ideas
from simpler starting points.
