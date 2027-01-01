---
name: kor
description: Use when implementing features, fixing bugs, changing behavior, preparing releases or deploying. Automatically maintain the project changelog, semantic CODE_INDEX.md files and architecture wiki with evidence-based Mermaid diagrams.
---

# KOR

## Purpose

This skill defines a personal engineering rule for projects worked on by coding agents:

> Important software behavior must be easy for a human to locate, inspect, and debug in the real implementation.

The goal is not to generate broad documentation. The goal is **human discoverability of behavior in code**, supported by small architectural maps.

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

## Architecture wiki

Alongside boundary-local `CODE_INDEX.md` files, maintain a lightweight repository-level `wiki/` directory in the **project being analyzed** (not in the KOR skill repository, and never under `.kor/`):

```text
wiki/
├── index.md
└── architecture/
    ├── logical.mmd
    └── physical.mmd
```

- `wiki/index.md`: a concise entry point linking to the meaningful boundary-local `CODE_INDEX.md` files and both Mermaid diagrams. Summarize major responsibilities and where to look; do not duplicate the full indexes.
- `wiki/architecture/logical.mmd`: a Mermaid `flowchart` of architectural responsibilities and how they interact. Group real modules by responsibility rather than mirroring directories. Each component must be traceable to actual source locations or index entries.
- `wiki/architecture/physical.mmd`: a Mermaid `flowchart` of actual packages, modules, services and **verified** dependencies. Preserve architectural rough edges instead of idealizing them. Distinguish import dependencies from calls or runtime communication where that difference matters.

The logical and physical diagrams describe the **same codebase at different levels**. Prefer 10–15 top-level nodes or fewer per diagram, using subgraphs and abstraction instead of exhaustive inventories. Add additional diagrams only when they provide clear navigational value. Use stable node identifiers and understandable labels. Ensure the `.mmd` files are valid standalone Mermaid source and readable in plain-text editors.

### Evidence and trust

The agent must inspect real source, imports, call sites, configuration and entry points before drawing connections. Never manufacture components, symbols, edges, or runtime flows. Logical groupings may be inferred from implementation, but if a relationship cannot be established, omit it rather than depicting a guess as fact. Keep names and paths synchronized with the semantic indexes.

These diagrams describe **observed architecture**, not a redesign or a proposed target state. Never change application code solely to make a diagram prettier.

### When to create or update

When first establishing KOR for a project, create the wiki if the repository has enough meaningful structure to map. When changing significant behavior, update only the affected indexes and wiki material: refresh `wiki/index.md` if entry points or boundaries change, and refresh the relevant diagram if components or relationships change. Remove obsolete nodes and links. Do not regenerate unrelated documentation or require a diagram edit for every trivial code change.

KOR is an **agent skill**, not a CLI or generator: the coding agent uses its existing repository-inspection and file-editing tools to create and maintain these files. Do not introduce a standalone program, parser, intermediate JSON model, or build dependency for this feature.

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

## Automatic changelog updates

Apply this check on every implementation task, including follow-up fixes,
and before a commit, build for release, or deployment. Update the changelog
without waiting for a reminder or version bump.

1. Find the changelog or release-note fragments used by the affected product.
   Follow its language, format and release process. If there is no convention,
   create a root `CHANGELOG.md` with `# Changelog` and `## Unreleased` when
   the first entry is needed.
2. Record features, bug fixes, removals and changes observable by users,
   developers or operators, including defaults, compatibility, migrations,
   automation and cleanup policies. Describe the effect and any action needed
   in a short bullet. Omit secrets and internal logs. Skip formatting, tests,
   documentation and internal refactors alone when behavior is unchanged.
3. Add the entry to the pending section or fragment. Merge related edits into
   the same entry across retries and subtasks. Remove a pending entry if the
   change is reverted. Preserve unrelated work and published history.
4. Before finishing, compare the actual change set (including staged and new
   files) with the pending notes. Fill gaps and check for duplicates. If the
   UI embeds the changelog, do this before building it. At release, move only
   the shipped notes to the confirmed version or build using the project's
   convention. Never guess a build number, date or successful deployment.
5. If the changelog cannot be updated, report the specific blocker and the
   missing note. Do not claim it was updated.

---

## Agent workflow

Whenever implementing or changing significant behavior:

1. Identify the software boundary being modified.
2. Find that boundary's `CODE_INDEX.md`.
3. Implement the behavior in clear, inspectable code.
4. Add or update the semantic index entry.
5. Check whether `wiki/index.md` or either architecture diagram needs to change; update only impacted material.
6. Ensure all index entries, wiki links, nodes, and edges reflect the current real implementation.
7. Apply the automatic changelog check and update the applicable notes.
8. Include the changelog and affected documentation in the same change set as the code.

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
- verbose architecture documents or exhaustive diagrams;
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
- the final diff has been checked against the changelog and each relevant change has one accurate entry,
- code, index and applicable release notes are changed together,
- the wiki entry point and affected architecture diagrams are updated when responsibilities or verified dependencies change.
