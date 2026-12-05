# Thoughtful Coding

Practical guidelines for coding agents: think first, simplify, keep changes focused, and verify the goal.

This plugin packages the `thoughtful-coding-guidelines` skill. It covers assumption handling, solution simplicity, focused edits, and clear completion criteria. Apply it alongside project-specific instructions and use judgment for trivial tasks.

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
