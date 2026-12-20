# Move 37
AI-first programming language. No human writes or reads source code, so there is no source code. Agents author and evolve the canonical program graph directly; a small Lean-proved kernel verifies every change and preserves proofs across edits, so humans only review outcomes and guarantees.

Move 37 tries to answer a question: how verified software and its proofs survive change over time. 

It combines canonical content-addressed trees (hash-identified, alpha-invariant definitions), opaque-by-default abstractions with explicit unfolding (so implementation edits do not break downstream proofs and the blast radius of change stays minimal), and a minimal formally verified type-theoretic kernel targeting WebAssembly, keeping ergonomics and tooling outside the trusted kernel.

> [!NOTE]
> Research preview. Not maintained and not accepting contributions.
