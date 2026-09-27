---
name: kor
description: Keep important software behavior easy for humans to locate, inspect, and debug by maintaining small semantic CODE_INDEX.md files that point to the real implementation and its control points.
---

# KOR

## Purpose

This skill defines a personal engineering rule for projects worked on by coding agents:

> Important software behavior must be easy for a human to locate, inspect, and debug in the real implementation.

The goal is not to generate broad documentation. The goal is **human discoverability of behavior in code**.

A developer should be able to answer:

- Where is this behavior implemented?
- Which function or symbol controls it?
- Which file should I open to debug it?
- What configuration or policy affects it?

without searching the whole repository or asking an LLM to rediscover the architecture every time.

---

## Core rule: semantic code indexes

Maintain a small semantic code index for every independently understandable software unit.

The index is organized by **behavior/responsibility**, not by directory listing.

Good:

```md
## Web research

Controls bounded web research used during enrichment.

- Entry point: `src/enrichment/web_search.py::run_web_search`
- Budget policy: `src/enrichment/web_search.py::SearchBudget`
- Result normalization: `src/enrichment/web_search.py::normalize_results`
```

Bad:

```md
## Files

- web_search.py
- enrichment.py
- config.py
```

The index must point to the **real implementation**, preferably to concrete symbols/functions/classes rather than only to filenames.

---

## Scope indexes by software boundary

Do not create one giant repository-wide index when the repository contains multiple independently analyzable parts.

Each meaningful software boundary gets its own `CODE_INDEX.md`.

Example:

```text
project/
├── backend/
│   ├── CODE_INDEX.md
│   └── ...
├── frontend/
│   ├── CODE_INDEX.md
│   └── ...
└── ...
```

If working on the backend, a human should be able to open `backend/CODE_INDEX.md` and understand where backend behaviors live without loading frontend context.

Typical boundaries include:

- backend
- frontend
- mobile client
- worker/service
- CLI
- infrastructure component
- independently deployable service

Do not split indexes merely because there are many folders. Split them when a unit can reasonably be understood, debugged, or changed independently.

---

## What belongs in CODE_INDEX.md

Index behavior that is significant enough that a human may later need to locate it for debugging, tuning, or modification.

Examples:

- external API calls
- LLM prompts and model invocation
- retry/backoff policy
- web search behavior
- token or result budgets
- authentication
- authorization
- persistence
- queue processing
- scheduling
- synchronization
- caching
- parsing/normalization
- business rules
- feature flags
- important configuration resolution
- filesystem layout decisions
- destructive operations
- integration adapters
- failure handling

Do not index trivial helpers unless they are the actual control point for important behavior.

---

## Preferred entry format

Keep entries compact and practical.

```md
## <Behavior name>

<One or two sentences describing what this behavior controls.>

- Entry point: `path/to/file.py::symbol`
- Policy/config: `path/to/file.py::symbol`
- Related: `path/to/other.py::symbol`
```

Only include fields that are useful.

The index is a **map**, not a manual.

---

## Single control points

When practical, important behavior should have an explicit, inspectable control point.

For example, if web search has:

- maximum results
- response size
- timeout
- search instructions
- allowed providers

prefer keeping these decisions discoverable through one clearly named module/function/configuration object instead of scattering them across unrelated files.

This does not mean forcing all logic into one function. It means making the behavior easy to trace from the index.

---

## Agent workflow

Whenever implementing or changing significant behavior:

1. Identify the software boundary being modified.
2. Find that boundary's `CODE_INDEX.md`.
3. Implement the behavior in clear, inspectable code.
4. Add or update the semantic index entry.
5. Ensure the entry points to the current real implementation.
6. Include the index change in the same commit/change set as the code.

If a behavior moves, the index must move with it.

If a behavior is removed, remove its stale index entry.

---

## Creating a new index

If an independently understandable software unit has important behavior but no `CODE_INDEX.md`, create one when making a substantive change to that unit.

Do not create empty indexes preemptively for folders with no meaningful behavior.

---

## Keep the index trustworthy

A stale index is worse than no index.

Therefore:

- never invent symbols that do not exist;
- never point to planned code as if it were implemented;
- keep paths and symbol names exact;
- update entries when refactoring;
- delete obsolete entries;
- do not duplicate the same responsibility across several index sections unless necessary.

---

## What KOR is not

KOR does **not** require:

- exhaustive code documentation;
- one index for every directory;
- verbose architecture documents;
- comments explaining obvious code;
- duplication of READMEs;
- generated file inventories;
- documenting every private helper.

The standard is simple:

> A human who knows the behavior they want to inspect should be able to find the real code quickly.

---

## Definition of done

A significant behavior change is not complete until:

- the implementation is inspectable;
- its semantic index entry exists or is updated;
- the index points to the actual implementation;
- the index lives at the appropriate software boundary;
- code and index are changed together.

