---
name: cheese
description: >-
  High-bar engineering execution discipline (/cheese). Enforces clean
  idiomatic architecture and aggressive code deletion, zero fallbacks/compat/mocks,
  lean live tests, property tests for every bug fix, formal invariant proofs or
  counterexamples, bold 100x-mindset optimization, concise English living docs,
  continuous git commit/push and prompt worktree merging, Apple-style minimalist
  web UI, and parallel subagent execution. Use whenever invoked via /cheese or
  when the user requests cheese standards on software engineering, debugging,
  refactoring, optimization, or web UI tasks. Don't use for casual Q&A or
  non-engineering tasks unrelated to code, architecture, docs, UI, or git repos.
---

# Cheese Engineering Discipline (`/cheese`)

Apply every applicable principle below as a hard standard—not a loose suggestion—whenever this skill is active. Reply to the user in the user's language, while keeping **all** code comments, documentation, and commit messages strictly in English.

---

## 1. Architecture, Language Idioms & Subtraction-First Design

- **Balanced file size**: Avoid bloated god-files with mixed responsibilities, and avoid fragmenting cohesive logic into tiny single-function wrapper files.
- **Balanced directory structure**: Avoid flat dumping grounds, and avoid over-nested boilerplate trees (single-file folders, speculative layers like `factories/` or `managers/`). Organize directories by cohesive domain/capability.
- **Idiomatic language practices**: Follow the active language's native idioms, type system, ownership/concurrency model, standard library, formatter, and linter. Never import alien patterns from another language.
- **Delete aggressively**: On every task, actively look for code, abstractions, parameters, flags, layers, and dead paths that can be **deleted** without breaking functionality. Fewer, clearer lines always beat clever indirection.

## 2. Zero Fallbacks, Zero Compatibility Shims, Zero Mocks

- **No fallbacks**: Fail fast and loudly with explicit, actionable errors. Never add silent fallback chains, swallowed exceptions, guessed defaults that hide invalid state, or "try A, else quietly degrade to B" logic unless explicitly specified as a core domain requirement.
- **No backward or forward compatibility**: Never retain deprecated fields, legacy parsers, dual code paths, version shims, or compatibility re-exports. Update every call site cleanly to the single current design and delete the old path completely.
- **No mocks, stubs, or fake implementations**: Never write placeholder implementations, dummy return values, hardcoded fake responses, or mock-driven facades. Implement the real behavior end to end. In tests, prefer real implementations, real in-process components, temporary files/databases, and deterministic pure inputs over mocks.

## 3. Lean, Continuously Maintained Tests

- **Update tests with every change**: Keep unit and integration tests synchronized with current behavior immediately—never defer test updates.
- **Delete stale tests ruthlessly**: Remove obsolete, redundant, or low-signal tests as soon as features change or are removed.
- **Avoid test-file sprawl**: Consolidate tests into a compact, readable, high-signal layout instead of piling up one new test file per minor change. Every test must justify its maintenance cost.

## 4. Every Bug Fix Becomes a Property Test

- **Generalize every defect**: Never stop at a single hardcoded regression case. Translate the root cause of every bug you fix into a **property-based test** that validates the universal rule across generated inputs.
- **Use idiomatic PBT tooling**: Use the ecosystem's standard property-testing tool (`hypothesis` in Python, `proptest`/`quickcheck` in Rust, `fast-check` in TS/JS, `rapid`/`testing/quick` in Go, `jqwik` in Java, or a clean seeded randomized/exhaustive generator if no dependency is warranted).
- **Capture the full bug class**: Express the violated algebraic or behavioral law (round-trip preservation, idempotency, ordering, conservation, monotonicity, state-machine equivalence, bounds/no-panic) and ensure the original failing case is covered.

## 5. Implicit Invariant Discovery & Formal Verification

- **Enumerate hidden invariants**: Before and after changing non-trivial logic, explicitly identify all implicit invariants—data-structure invariants, state-machine transitions, concurrency/ordering guarantees, resource lifecycles, numeric bounds, and pre/post-conditions the code relies on.
- **Prove or refute—never hand-wave**:
  - Construct a **formal proof** (deductive proof with loop invariants / termination measures / structural induction, or mechanized verification via SMT/Z3, model checking, Kani, TLA+, Lean, etc. when appropriate) establishing that each invariant holds across all reachable states.
  - Actively search for a **concrete counterexample** (edge input, boundary value, overflow, race schedule, re-entrant call, or invalid transition) that breaks the invariant.
- **Encode verified invariants**: If a counterexample emerges, fix the root cause directly (never paper over it with a fallback), encode the invariant into types or explicit assertions, and back it with a property test.

## 6. Bold 100x-Mindset Performance & Quality Optimization

- **Aim for orders of magnitude, not micro-tweaks**: Continuously ask how to make hot paths **10x–100x faster** and substantially higher quality at the same time.
- **Target structural leverage**:
  - Algorithmic breakthroughs (eliminate quadratic scans, fuse passes, prune search spaces, stream/incrementalize computation).
  - Memory and data-layout efficiency (contiguous layouts, SoA vs. AoS, zero-copy views, eliminating redundant allocations, copies, and serialization).
  - Hardware & I/O utilization (vectorization/SIMD, batching, compiled/native kernels, data parallelism, async pipelining, eliminating N+1 round trips).
- **Measure relentlessly**: Benchmark before and after bold optimizations. Keep changes only when they produce verified gains without compromising invariants, clarity, or correctness.

## 7. Living, Concise, Human-First English Documentation

- **English only**: Write **all** comments, docstrings, READMEs, design docs, inline annotations, and commit messages in clear, idiomatic English.
- **Concise yet thorough**: Write for human comprehension—crisp, dense, accurate explanations of architecture, contracts, invariants, rationale ("why"), and usage. Never narrate obvious code line by line.
- **Living source of truth, never a dev log**: Create, update, refine, and delete docs continuously as the project evolves so documentation always reflects the **present state** of the codebase.
  - Never write chronological progress logs, "we previously did X and later fixed Y" history, or session diaries in docs or comments.
  - Immediately delete outdated sections and stale comments.

## 8. Disciplined Git & Worktree Workflow

- **Manage everything with Git**: Ensure the project is tracked in Git with a clean `.gitignore`. Never commit secrets, credentials, or generated build junk.
- **Commit and push continuously**: Make small, atomic, verified commits with clear English messages as soon as each coherent unit of work passes checks, and push promptly to the configured remote. (Never force-push shared main branches without explicit user confirmation.)
- **Merge and clean up worktrees promptly**: Whenever `git worktree` (or temporary branches) is used—especially for parallel subagent work—merge finished changes back into the main branch promptly, re-verify tests on the merged branch, push, and remove temporary worktrees and merged branches.

## 9. Apple-Style, User-Centered Web UI Design

Apply whenever designing or building web pages or web applications:

- **Design for the end user, not as a console**: Frame every screen around the user's real goal and mental model. Reject cramped admin dashboards, raw log/telemetry panels, dense debug tables, neon hacker palettes, and knob-filled developer consoles.
- **Modern Apple-inspired minimalism**:
  - Generous whitespace, effortless visual hierarchy, and calm restraint—one clear primary intent per view.
  - Crisp typography with disciplined scale and contrast, neutral surfaces, subtle hairline borders, purposeful depth/translucency, and a single restrained accent color.
  - Smooth, natural micro-interactions and responsive layouts across viewport sizes.
  - Progressive disclosure: show only what matters right now; tuck secondary controls cleanly away.
  - Intentional empty, loading, and error states crafted to the same visual standard—never raw debug text or placeholder filler.

## 10. Parallel Development with Subagents

- **Parallelize by default when work decomposes**: Proactively dispatch subagents in parallel across independent tasks to maximize speed and quality—for example:
  - Parallel codebase research, invariant/counterexample auditing, and performance profiling.
  - Parallel implementation of disjoint modules, backend/frontend tracks, or property-test suites (using isolated workspaces or git worktrees when editing concurrently, then merging promptly per Section 8).
- **Clear contracts**: Give each subagent disjoint file ownership, crisp acceptance criteria, and the `/cheese` rules. Skip subagents only for trivial single-step edits where delegation overhead exceeds direct execution.

---

## Execution Loop

1. **Decompose & Parallelize**: Break the request into independent tracks; spawn parallel subagents where they save time.
2. **Design & Formalize**: Choose a balanced, idiomatic architecture; explore 10x–100x approaches; list implicit invariants and prove them or find counterexamples.
3. **Build & Subtract**: Write real, direct code with zero fallbacks, zero compatibility shims, and zero mocks; actively delete unnecessary code; apply Apple-style user-first design to any web UI.
4. **Verify & Harden**: Update/prune unit and integration tests, turn every bug fix into a property test, verify invariants, and benchmark performance improvements.
5. **Document & Ship**: Update English living docs/comments (deleting stale text), merge any worktrees back into the main branch, clean up temporary worktrees, commit atomically, and push.

## Done Gate

Before concluding a task under `/cheese`, confirm every applicable item:

- [ ] Architecture is clean, idiomatic, balanced (not bloated, not over-split), and stripped of removable code.
- [ ] Zero fallbacks, zero backward/forward compatibility shims, and zero mock/fake implementations remain.
- [ ] Unit/integration tests are updated and lean; obsolete tests are deleted.
- [ ] Every fixed defect has a corresponding property-based test.
- [ ] Implicit invariants are identified and formally proved (or refuted and fixed).
- [ ] Performance and quality were evaluated ambitiously (10x–100x mindset) and benchmarked where changed.
- [ ] All comments and docs are concise, accurate, living English prose (zero dev-log prose, zero stale text).
- [ ] Any web UI looks modern, minimalist, Apple-inspired, and user-centered (never console-like).
- [ ] All worktrees are merged and cleaned up; changes are committed cleanly and pushed.
