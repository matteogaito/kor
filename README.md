# KOR

KOR is a small coding-agent skill for keeping important software behavior easy for humans to find, inspect, and debug.

The core idea is simple:

> A human who knows the behavior they want to inspect should be able to find the real code quickly.

KOR asks coding agents to maintain small semantic `CODE_INDEX.md` files alongside independently understandable parts of a codebase. These indexes map **behavior and responsibility** to the actual files, functions, classes, configuration, and policy that implement them.

## Why KOR?

Large codebases are often navigable by directory, but not by behavior.

Finding “where retry policy lives”, “what controls web-search limits”, or “which symbol owns authentication” can require repository-wide search or asking an LLM to rediscover the architecture.

KOR makes those answers explicit and keeps them close to the code.

## Example

```md
## Web research

Controls bounded web research used during enrichment.

- Entry point: `src/enrichment/web_search.py::run_web_search`
- Budget policy: `src/enrichment/web_search.py::SearchBudget`
- Result normalization: `src/enrichment/web_search.py::normalize_results`
```

This is intentionally different from a file inventory:

```md
## Files

- web_search.py
- enrichment.py
- config.py
```

KOR indexes **meaning**, not directories.

## What it encourages

- semantic code indexes organized by behavior;
- one `CODE_INDEX.md` per meaningful software boundary;
- links to real implementation symbols, not just filenames;
- explicit control points for important behavior;
- index updates in the same change set as the code;
- removal of stale entries when behavior moves or disappears.

Typical things worth indexing include authentication, persistence, retries, scheduling, queues, LLM invocation, external APIs, caching, destructive operations, configuration resolution, feature flags, and business rules.

## What it is not

KOR is not an architecture-documentation framework and does not require exhaustive documentation.

It does **not** ask agents to document every directory, helper, or implementation detail. The index should remain small enough to work as a map.

## Installation

KOR is a single Agent Skill. The repository intentionally keeps `SKILL.md` at its root.

For tools that discover skills from a local skills directory, clone or symlink this repository as a skill named `kor`.

Example:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/matteogaito/kor.git ~/.agents/skills/kor
```

Or, if you already have the repository locally:

```bash
ln -s /path/to/kor ~/.agents/skills/kor
```

Your agent should then discover the frontmatter in `SKILL.md`.

## Repository structure

```text
kor/
├── README.md
└── SKILL.md
```

That minimal layout is deliberate. Larger skill collections such as Superpowers use a `skills/<name>/SKILL.md` hierarchy because one repository contains many skills and supporting resources. KOR currently contains one skill, so an additional nesting level would add no useful information.

If KOR later grows supporting material, a natural evolution would be:

```text
kor/
├── README.md
├── SKILL.md
├── references/
├── examples/
└── scripts/
```

Only add those directories when the skill actually needs them.

## Origin

KOR started as a personal engineering rule for coding agents: important behavior should remain discoverable by a human without requiring the agent that wrote it to explain the codebase again.

The name is a small nod to the Kor cartographers and explorers of *Magic: The Gathering*.

## License

No license has been selected yet.
