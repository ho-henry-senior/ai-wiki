---
type: advice
summary: "Types tell an agent what code accepts and returns without it reading the implementation, and a type checker tells it when a change breaks that."
status: developing
lane: guides
goal: economy
tags:
  - Economy
  - Repository
---

# Types help agents

Types tell an agent what code accepts and returns without it reading the implementation, and a type checker tells it when a change breaks that.

Without them, in a dynamically typed codebase, an agent reads a function's implementation, callers and tests to find out. **Type the contracts other code depends on:** public functions, shared data models and module boundaries. The annotations state those facts where the agent already reads, and a type checker turns them into a [deterministic check](discoverable-deterministic-checks.md) that fails when a change breaks one.

Start with those boundaries, not the whole codebase. Get the checker passing on part of the code, annotate the modules most code imports, then extend it. Run the checker inside your existing verify command and say so in `AGENTS.md`:

```markdown
- Before handoff, run `just verify`; it includes `mypy src/`.
```

Gate pull requests on the same check in CI. The same works in other languages: in JavaScript, TypeScript's `checkJs` option checks JSDoc types in plain `.js` files.

Do not let the agent weaken the check to pass it: an unneeded `Any`, cast or `# type: ignore` hides the contract from both the agent and the checker. Types do not replace behavioural tests, and Python does not enforce annotations when the code runs, so still validate untrusted input at run time. This wiki has not measured whether typed code reduces an agent's token use or time.

## Sources

- [mypy: Using mypy with an existing codebase](https://mypy.readthedocs.io/en/stable/existing_code.html) — starting on a subset of the code, annotating commonly imported modules, and running mypy the same way locally and in CI.
- [TypeScript: Type checking JavaScript files](https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html) — checking `.js` files with `checkJs` and JSDoc types.
