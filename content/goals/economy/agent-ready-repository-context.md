---
type: advice
summary: "Give the agent the facts it would otherwise infer: a short AGENTS.md for what every task needs, and detail it can load when a task calls for it."
status: established
lane: goals
goal: economy
order: 1
tags:
  - AGENTS.md
  - Economy
  - Repository
---

# Well-organised repository context

Give the agent the facts it would otherwise infer: a short `AGENTS.md` for what every task needs, and detail it can load when a task calls for it.

Without them, the agent works facts out from code and history: which command runs the tests, why money is stored as integer pence, which other repository consumes an API. That exploration costs time and [tokens](../../reference/glossary.md#token), and some of its guesses are wrong, so you pay again to correct them.

Organise what you give it:

- **What every task needs** goes in `AGENTS.md`: the commands to run, rules that aren't obvious from the code, and pointers to detail. See [write repository instructions in AGENTS.md](../alignment/repository-instructions.md) and the [AGENTS.md example](../../reference/agents-md-example.md).
- **Detail that only some tasks need** goes in files the agent opens when a task calls for them, linked from `AGENTS.md` with when to read each one: [progressive disclosure](../../concepts/progressive-disclosure.md).
- **Decisions and contracts** stay near the code they concern, in ADRs or where a contract is defined: [repository context for coding agents](../alignment/repository-context-for-agents.md).
- **Where each kind of file goes** is mapped in [Set up a repository for agents](../alignment/agent-facing-repository-structure.md), the guide that collects these pages.

On the next task, notice whether the agent asks about, or guesses, something you have written down. If it does, that fact is missing or hard to find: [start with that one missing fact](../alignment/repository-context-for-agents.md#start-with-one-missing-fact).

## State contracts in the code

In a dynamically typed codebase, an agent that cannot see what a function accepts and returns reads its implementation, callers and tests to find out. **Type the contracts other code depends on:** public functions, shared data models and module boundaries. The annotations state those facts where the agent already reads, and a type checker turns them into a [deterministic check](discoverable-deterministic-checks.md) that fails when a change breaks one.

Start with those boundaries, not the whole codebase. Get the checker passing on part of the code, annotate the modules most code imports, then extend it. Run the checker inside your existing verify command and say so in `AGENTS.md`:

```markdown
- Before handoff, run `just verify`; it includes `mypy src/`.
```

Run the same command in a GitHub Actions workflow, so it gates every pull request, whoever wrote it. The principle is not specific to Python: with `checkJs`, TypeScript checks JSDoc types in plain `.js` files.

Do not let the agent weaken the check to pass it: an unneeded `Any`, cast or `# type: ignore` hides the contract from both the agent and the checker. Types do not replace behavioural tests, and Python does not enforce annotations when the code runs, so still validate untrusted input at run time. This wiki has not measured whether typed code reduces an agent's token use or time.

## Sources

- [mypy: Using mypy with an existing codebase](https://mypy.readthedocs.io/en/stable/existing_code.html) — starting on a subset of the code, annotating commonly imported modules, and running mypy the same way locally and in CI.
- [TypeScript: Type checking JavaScript files](https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html) — checking `.js` files with `checkJs` and JSDoc types.
