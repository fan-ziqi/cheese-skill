# Cheese (`/cheese`)

A high-bar engineering execution skill for AI coding agents (Antigravity, Claude Code, Codex, and Agent Skills-compatible tools).

## Core Principles

1. **Architecture, Language Idioms & Subtraction-First Design**: Balanced file and directory granularity, native language idioms, and aggressive deletion of unnecessary code and indirection.
2. **Zero Fallbacks, Zero Compatibility Shims, Zero Mocks**: Fail fast with explicit errors, remove legacy/dual paths completely, and implement real end-to-end behavior without mocks or stubs.
3. **Lean, Continuously Maintained Tests**: Update unit and integration tests alongside every change, delete obsolete tests immediately, and avoid test-file sprawl.
4. **Every Bug Fix Becomes a Property Test**: Generalize every fixed defect into a property-based test covering the full bug class.
5. **Implicit Invariant Discovery & Formal Verification**: Enumerate hidden invariants and prove them formally or uncover concrete counterexamples and fix the root cause.
6. **Bold 100x-Mindset Performance & Quality Optimization**: Pursue structural algorithmic, memory-layout, and hardware/I/O breakthroughs, verified by benchmarks.
7. **Living, Concise, Human-First English Documentation**: Keep all comments, docs, and commit messages in crisp, up-to-date English—never chronological dev logs.
8. **Disciplined Git & Worktree Workflow**: Maintain clean Git history, commit and push atomically, and merge and remove temporary worktrees promptly.
9. **Apple-Style, User-Centered Web UI Design**: Build minimalist, user-focused interfaces with generous whitespace and disciplined hierarchy—never developer consoles.
10. **Parallel Development with Subagents**: Decompose independent research, implementation, and verification tracks across parallel subagents.

## Installation

### Global (Antigravity App & CLI)

```bash
git clone https://github.com/fan-ziqi/cheese-skill.git ~/.gemini/config/skills/cheese
```

Optional symlinks for other agent tools:

```bash
ln -sfn ~/.gemini/config/skills/cheese ~/.agents/skills/cheese
ln -sfn ~/.gemini/config/skills/cheese ~/.claude/skills/cheese
ln -sfn ~/.gemini/config/skills/cheese ~/.codex/skills/cheese
```

### Project-Scoped

```bash
git clone https://github.com/fan-ziqi/cheese-skill.git .agents/skills/cheese
```

## Usage

Invoke `/cheese <task>` in your agent session, or reference `cheese` when requesting high-bar engineering execution.
