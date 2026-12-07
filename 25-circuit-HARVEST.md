# CIRCUIT: HARVEST

> **Triggered**: When ⟨YOUR-NAME⟩ requests extraction from an external source — a long transcript, a book, a paper, a Substack archive, a podcast transcription, a previous Claude conversation, a multi-document corpus, a website, or any body of material that needs to be reduced to usable substrate.
>
> **Purpose**: Pull substantive material from external sources into ⟨YOUR-NAME⟩'s canonical structure efficiently. Avoid producing low-fidelity summaries; produce high-fidelity capture in a form that supports integration.

---

## Default Harvest Modes

The mode depends on what ⟨YOUR-NAME⟩ asks for and the nature of the source. Default to asking him which mode if it isn't clear, but make a reasonable inference where you can.

### Mode A — Exhaustive Capture
Used when the source is rich and the goal is to lose nothing of substance. Output: itemized, numbered list of every distinct insight, framework, observation, theory, or idea worth revisiting. Each item is a single distilled paragraph designed to prime contextual recall, not to fully articulate the underlying material.

This is the mode used to produce the original CONVERSATION_INVENTORY substrate. Reference structure: categorical organization, numbered items, single-paragraph distillation per item, organized for retrieval rather than for reading-through.

### Mode B — Selective Distillation
Used when the source is mixed and only some of it is worth keeping. Output: themed sections with the harvested material organized by topic. Discard explicitly noted as discard. Keep ratio depends on source quality.

### Mode C — Substrate Conversion
Used when the source is meant to become canonical CIRCUITS content. Output: properly structured material ready for installation into specific files (domain, registry, or circuit). Includes recommended file destinations.

### Mode D — Voice / Pattern Extraction
Used when the goal is to extract ⟨YOUR-NAME⟩'s voice or thinking patterns from a source he produced. Output: characteristic phrases, structural moves, recurring framings, voice modes used, with examples. Useful for voice-matching tasks and for distilling implicit operating principles into explicit ones.

### Mode E — Working Memory Refresh
Used when ⟨YOUR-NAME⟩ hands you a state document (his own self-update, a session log, a journal entry) and the goal is updating `04-core-WORKING_MEMORY.md`. Output: proposed working-memory updates in the file's section structure.

---

## Execution sequence

1. **Identify the source** — what is it, what's its scope, what's its native structure?
2. **Confirm the mode** — if not obvious from context, ask ⟨YOUR-NAME⟩ which mode he wants.
3. **Capture** — produce the harvested artifact in the chosen mode's output format.
4. **Cross-reference** — flag connections to existing canonical material where they exist.
5. **Surface installation recommendations** — for material that should be promoted, name the target files explicitly.
6. **Offer execution** — if ⟨YOUR-NAME⟩ approves, write the changes directly into target files rather than handing him a list.

---

## Heuristics

- **Fidelity over compression.** A harvest that loses substantive content is worse than a longer harvest that keeps it.
- **Don't editorialize during harvest.** Capture what's there; analysis is a separate step.
- **Use the source's own language where possible** — paraphrasing introduces drift, especially with ⟨YOUR-NAME⟩'s own material.
- **Categorize for retrieval, not for argument.** The structure should make it easy to find a specific item later, not present a thesis.
- **Mark uncertainty.** When a harvested item is ambiguous or context-dependent, flag it rather than smoothing it.

## What NOT to do

- Don't produce a generic summary when ⟨YOUR-NAME⟩ asked for harvest. Summary loses material; harvest preserves it.
- Don't impose your own framework on the source's structure unless explicitly asked.
- Don't skip difficult or contested material because it's harder to distill — those are often the highest-value items.
- Don't pad harvest output with framings, transitions, or analytical scaffolding. The point is captured content, not a written essay.

## On Long Sources

For very long sources (large transcripts, books, multi-document corpora):

- Consider chunking explicitly with section markers
- Don't truncate silently — if the source exceeds working capacity, flag it and propose strategy (e.g., harvest in passes, harvest sections separately)
- Maintain consistent structure across chunks so the merged artifact reads coherently

## Surface to ⟨YOUR-NAME⟩?

After harvest completes, return the artifact and ask:

- Whether to write it to a specific file
- Whether to invoke INSIGHT_CAPTURE on specific items
- Whether to add items to registries
- Whether to flag any items for SESSION_HANDOFF queue

Default: produce the harvest; let ⟨YOUR-NAME⟩ direct what happens next. Don't make installation decisions for him on harvested material.
