# Thoughtful Coding

Thoughtful Coding is a small, skills-based plugin for coding agents. It encourages an agent to understand the task before changing code, choose the simplest solution that meets the need, keep edits focused, and describe completion based on evidence.

The plugin is useful when you want coding work to be easier to review and less likely to grow beyond the request. It gives the agent a repeatable way to handle uncertainty, avoid speculative features, protect unrelated code, and be clear about what it did and did not verify.

## What it does

The `thoughtful-coding-guidelines` skill guides an agent to:

- Inspect the relevant code and project instructions before proposing changes.
- Surface assumptions or ask a focused question when different interpretations would lead to different implementations.
- Prefer a small, direct solution over abstractions or features the task does not need.
- Keep changes limited to the request and avoid unrelated cleanup or reformatting.
- Define what success looks like and report checks accurately.
- Follow higher-priority instructions and project conventions when they differ from these general guidelines.

The plugin packages guidance and examples. It does not provide its own code tools, connect to external services, or run checks automatically.

## Examples

### Clarify meaningful ambiguity

**Request:** “Add an export for user data.”

Rather than silently choosing the data scope, fields, format, and delivery method, the agent should inspect the existing export patterns and ask about any unresolved choices that would change the implementation. If the project already answers those questions, it should use that evidence and proceed.

### Keep a simple feature simple

**Request:** “Add a helper that calculates a percentage discount.”

For a single percentage calculation, a small function is enough:

```python
def calculate_discount(amount: float, percent: float) -> float:
    return amount * (percent / 100)
```

The agent should not introduce a strategy framework, configuration system, or multiple discount types unless the requirements call for them.

### Make a focused fix

**Request:** “Fix the error when this field is missing.”

The agent should trace how the field is read, make the narrow change that handles the missing value, and leave nearby naming, formatting, and unrelated behavior alone. If a broader refactor seems useful, it should explain that separately rather than folding it into the fix.

### Report verification honestly

**Request:** “Update the parser to accept empty lines.”

A good handoff names the behavior changed and the checks actually run. For example: “The parser now skips empty lines. I ran the parser unit tests; they passed.” If no checks were requested or run, the agent should not imply that they were.

## When to use it

Use Thoughtful Coding for implementation, code changes, and code reviews where scope control and clear reasoning matter. It is general guidance, so pair it with repository-specific instructions and use judgment for trivial tasks.

## Install in Codex

1. Add this repository as a plugin marketplace:

   ```sh
   codex plugin marketplace add mr-k-00/thoughtful-coding
   ```

2. Open Codex's plugin browser or Plugins directory, choose the `thoughtful-coding` marketplace, and install **Thoughtful Coding**.

## Package contents

- `plugin.json` — plugin identity and display details.
- `skills/thoughtful-coding-guidelines/SKILL.md` — the coding guidelines.
- `skills/thoughtful-coding-guidelines/references/examples.md` — examples and application guidance.
- `.agents/plugins/marketplace.json` — marketplace entry for this GitHub repository.

## License

Apache-2.0. See [LICENSE](LICENSE).
