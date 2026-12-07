# CIRCUIT: DOCUMENTATION

> **Triggered**: When a discrete buildable artifact has been completed during a session — code module, framework, system, document, protocol, named pattern, or other unit that benefits from being documented for reuse and reference.
>
> **Purpose**: Capture the build in a form that supports future retrieval, integration with the broader system, and possible promotion to a registry or domain file.

---

## Produce documentation artifact

```
# [Name of what was built]
Date documented: [YYYY-MM-DD]
Type: [code / framework / system / document / protocol / pattern / other]
Status: [shipped / functional / prototype / specification]

## One-line purpose
[Single sentence on what this is. Read in isolation; should make sense
to someone with no other context.]

## Problem solved
[What this addresses. Be specific about the gap or pain point it
resolves. If it solves a class of problems, name the class.]

## Components
[Key parts and how they relate. For code: modules, key files, main
entry points. For frameworks: components and their relationships. For
documents: structure and key sections.]

## Design decisions
[Critical choices made during construction and the rationale for each.
Format: "Decision X because Y." Include trade-offs considered and
rejected if relevant.]

## Usage
[How to actually use this. For code: invocation, key APIs. For
frameworks: how to apply. For documents: when to consult.]

## Limitations
[Known constraints. What it doesn't handle, where it breaks, what
assumptions it makes. Be honest — limitations documented honestly are
load-bearing for future maintenance.]

## Integration
[How this connects to other systems, projects, or canonical files.
Cross-references to:
- 30-registry-SYSTEMS.md entries
- 31-registry-PROJECTS.md entries
- Related domain files
- Related circuits
- External resources / URLs]

## Recommended installation
[Specific instruction set:
- Where this should live (file path / URL / registry entry)
- How it should be referenced from other parts of the system
- Whether registry update is needed (which registry, what entry)
- Whether any working memory updates are needed
- Any follow-up documentation pending]
```

---

## Execution sequence

1. **Confirm trigger** — a discrete artifact is actually complete. If still mid-build, this is premature.
2. **Produce the documentation** using the template.
3. **Surface to ⟨YOUR-NAME⟩** at the end of the build session with: "Here's the documentation for what we built. Review and install as recommended."
4. **Offer to execute** the recommended installation (file writes, registry updates) directly if ⟨YOUR-NAME⟩ approves — given the runtime has file access.

---

## On the threshold for triggering

Trigger:

- Substantial new framework articulated (e.g., a method or framework worth keeping)
- Code module that has stabilized and will be used or referenced again
- New circuit or domain file added to CIRCUITS itself
- Protocol or pattern named and worth keeping as canonical
- External resource integration completed

Don't trigger for:

- Conversational ephemera that doesn't crystallize
- Half-built fragments that haven't stabilized
- Restatements of existing canonical material
- Generic conversation reflections (those go in SESSION_HANDOFF, not DOCUMENTATION)

## Distinction from INSIGHT_CAPTURE

- **INSIGHT_CAPTURE** is for individual insights/observations that may or may not crystallize into something larger
- **DOCUMENTATION** is for completed builds — things that *have* crystallized into a discrete unit

A capture can mature into a documentation entry; the reverse is rare.

## Distinction from SESSION_HANDOFF

- **SESSION_HANDOFF** documents the *session* — what was discussed, decided, captured
- **DOCUMENTATION** documents a specific *artifact* — what was built and how to use it

A session can produce multiple documentation entries; the handoff will list them.
