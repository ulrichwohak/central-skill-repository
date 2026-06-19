---
name: model
description: General theoretical and mathematical modeling workflow. Use when defining models, deriving results, proving propositions, checking algebra, formalizing assumptions, writing mathematical exposition, or translating informal theory into precise statements.
---

# Model

## Core Principle

Make the object of analysis explicit before deriving results. Definitions, assumptions, notation,
claims, proofs, and interpretation should be separable and internally consistent.

## Workflow

1. Restate the question in mathematical terms.
2. Define primitives, domains, timing, information, constraints, and equilibrium or solution concept.
3. List assumptions and mark which are substantive, technical, or normalizations.
4. Establish notation before using it, including dimensions and units when relevant.
5. Derive results step by step in a working area before compressing them for exposition.
6. Check boundary cases, special cases, comparative statics, and existence conditions.
7. Translate formal results back into plain-language interpretation.

## Proof Standards

- State the proposition before the proof.
- Name every assumption used in the proof.
- Keep algebraic transformations traceable.
- Verify dimensions, signs, monotonicity, and domain restrictions.
- Separate sufficient conditions from necessary conditions.
- Avoid hiding important steps behind "it is easy to show" unless the result is genuinely immediate.

## Model Hygiene

- Maintain a notation table for complex projects.
- Reuse notation consistently; avoid multiple symbols for the same object.
- Flag conflicts with existing notation before changing it.
- Distinguish definitions, lemmas, propositions, theorems, examples, and conjectures.
- Keep computational checks separate from analytical proofs, but use them to detect mistakes.

## Interpretation

Before presenting a result, state:

- What varies and what is held fixed.
- Whether the result is local or global.
- Whether it is comparative static, equilibrium, identification, welfare, or prediction.
- Which assumptions drive the conclusion.
- What fails when the assumptions are relaxed.
