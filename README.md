# Feature Flag Cleanup Skill

> *"A proper cleanup leaves no trace of the old regime."*

An AI-powered skill for cleaning up feature flags from codebases. Designed for use with [GitHub Copilot CLI](https://githubnext.com/projects/copilot-cli/) as a user-level skill.

## What It Does

When a feature flag is ready to be retired, this skill automates the full cleanup:

1. **Discovers** all usages of the flag across the codebase
2. **Transforms** conditional code into unconditional code (keeps the correct branch)
3. **Cleans up** cascade artifacts (dead imports, unused variables) via static analysis
4. **Updates** config/registry entries, tests, and documentation
5. **Verifies** with static analysis and tests

### Two Actions

| Action | Meaning | Code Result |
|--------|---------|-------------|
| **Graduate** | Feature is permanently ON | Keep enabled/true branch, remove disabled/false branch |
| **Drop** | Feature is being removed | Keep disabled/false branch, remove enabled/true branch |

## Installation

### As a GitHub Copilot User Skill

```bash
# Copy to your Copilot skills directory
cp -r . ~/.copilot/skills/feature-flag-cleanup/
```

### As a reference for other AI tools (Claude, Cursor, etc.)

Use `SKILL.md` as project instructions or system prompt. The skill is AI-tool-agnostic — it provides structured instructions any LLM can follow.

## Usage

Simply prompt your AI assistant:

```
Clean up feature flag `flag_mod_xpm_travel` — it's graduated.
Repository at /path/to/your-app
```

```
Drop feature flag `flag_dev_experiment_42` — the experiment failed.
Repository at /path/to/your-app
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill — workflow, phases, safety guardrails, error handling |
| `cleanup-patterns.md` | Transformation patterns reference — 10 code patterns with before/after examples |

## Supported Languages

- Dart / Flutter
- Kotlin (Android)
- Swift (iOS)

## Key Design Decisions

- **AI reasoning required** — patterns are too varied for regex/AST tools
- **No user confirmation checkpoint** — discovery is reliable (constants file pattern)
- **Analyzer-driven cascade** — leverages `dart analyze` / compiler rather than manual reasoning
- **Pre-existing test failure aware** — establishes baseline before cleanup to distinguish new vs old failures
- **Conservative on uncertainty** — skips ambiguous transformations with TODO comments rather than guessing
- **Scope boundary** — only transforms code; branching/committing/PR is the user's responsibility

## License

MIT
