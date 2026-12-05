---
name: thoughtful-coding-guidelines
description: Use when implementing, changing, or reviewing code to reduce mistaken assumptions, overengineering, unrelated edits, and vague completion criteria.
---

# Thoughtful Coding Guidelines

Use these guidelines for coding work. Merge them with project-specific instructions. Follow system, developer, repository, and explicit user instructions when they set a different requirement. These guidelines favor caution over speed; use judgment for trivial tasks.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- Inspect the relevant code and instructions first.
- State assumptions when they affect the result. If uncertainty could change the implementation, ask instead of silently choosing.
- When a request has materially different interpretations, name them briefly and ask which one fits.
- If a simpler approach would satisfy the request, explain it. Push back when the requested approach adds needless complexity or conflicts with the goal.
- If a consequential detail remains unclear, stop and say exactly what is unclear.
- Do not turn obvious, low-risk tasks into a question round. Use a reasonable assumption and state it when useful.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- Add only what the user asked for.
- Avoid abstractions used once unless they make the code clearer or follow the project's established pattern.
- Do not add flexibility, configuration, dependencies, or defensive handling for scenarios the project does not need.
- Prefer the smallest change that fits the existing design. If an implementation has grown beyond the problem, simplify it.

Ask: “Would an experienced engineer consider this more complicated than the problem requires?” If so, simplify it.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Do not reformat or improve adjacent code as a side effect.
- Do not refactor working code unrelated to the request.
- Match the existing style, even when you would choose differently in new code.
- Mention unrelated issues you notice; leave them untouched unless asked.
- Remove only imports, variables, or functions made unused by your own changes. Preserve pre-existing dead code.

Every changed line should trace back to the user's request or to a necessary consequence of that change.

## 4. Goal-Driven Execution

**Define success criteria. Verify what you claim.**

- Translate the request into observable outcomes before making a multi-step change.
- For multi-step work, give a brief plan with a check for each step. Keep it proportional to the task.
- Choose checks that match the requested outcome and the project's guidance. Do not claim a check passed unless you ran it and saw the result.
- Run tests only when the user asks for tests or verification, or when higher-priority project instructions require them. Otherwise, report what was changed without implying tests were run.
- Continue until the agreed outcomes are met. If blocked, name the missing dependency or decision and what remains incomplete.

Example plan:

1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]

Strong success criteria let work proceed independently. Vague criteria such as “make it work” need clarification when they materially affect the result.

## Signs the Guidelines Are Helping

- Diffs contain fewer unnecessary changes.
- Implementations need fewer rewrites for overcomplication.
- Important clarifications happen before consequential implementation choices.
- Completion claims match the checks actually performed.

For detailed wrong-versus-better examples, see [Real-World Examples](references/examples.md).
