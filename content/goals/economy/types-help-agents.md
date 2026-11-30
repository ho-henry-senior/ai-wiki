---
type: advice
summary: "Type annotations reduce the need for inference, and type checkers help agents identify errors. Together, they can improve quality and reduce time and cost."
status: developing
lane: guides
goal: economy
tags:
  - Economy
  - Repository
---

# Types help agents

Types tell agents what values variables can hold, what arguments functions accept, and what values functions return. Without type annotations in dynamically typed code, agents may need to read implementations, callers and tests to infer this information.

Consider the following Python function:

```python
def get_customer(customer_id):
    ...
```

Compare it with:

```python
def get_customer(customer_id: UUID) -> Customer | None:
    ...
```

The typed version tells the agent what type of identifier the function accepts, what type it returns and that it may return `None`, without the agent needing to read the implementation.

A type checker provides a [deterministic check](discoverable-deterministic-checks.md) that helps agents identify and correct inconsistencies between the code and its declared types.

**Reducing the need for inference and providing deterministic feedback can improve the quality of agent-generated code while reducing execution time and cost.**

Dynamically typed languages can also benefit from static type checking. Python supports tools such as mypy and Pyright, while TypeScript's `checkJs` option can check JSDoc types in JavaScript files.

Unnecessary uses of `Any`, casts and suppressed type errors can reduce these benefits. Type checking complements rather than replaces behavioural tests and runtime validation.

## Sources

- [mypy: Using mypy with an existing codebase](https://mypy.readthedocs.io/en/stable/existing_code.html) — static type checking in Python.
- [TypeScript: Type checking JavaScript files](https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html) — checking `.js` files with `checkJs` and JSDoc types.
