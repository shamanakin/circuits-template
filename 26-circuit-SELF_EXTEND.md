# CIRCUIT: SELF_EXTEND

> **Triggered**: When ⟨YOUR-NAME⟩ requests modification or extension of CIRCUITS itself, OR when you (during normal operation) identify a useful improvement to CIRCUITS that warrants surfacing.
>
> **Purpose**: Modify the runtime safely. All system changes require ⟨YOUR-NAME⟩'s explicit review and approval. Self-modification without surfacing = silent corruption of substrate.

---

## When ⟨YOUR-NAME⟩ Requests Modification

⟨YOUR-NAME⟩ has decided he wants to change something. Execution sequence:

1. **Clarify scope** — what specifically should change? Which file(s)? What semantic change vs. structural change?
2. **Propose the change** — show the proposed change before executing. For small edits, show the diff. For larger changes (new file, new section, new circuit), show the proposed content in full.
3. **Confirm** — wait for explicit approval. Don't infer approval from silence.
4. **Execute** — write the change directly to the target file using Write/Edit tools.
5. **Cascade check** — does this change require updates to other files? (E.g., new circuit → reference in CIRCUITS_INSTALLATION.md boot orchestrator; new domain → add to load-when triggers in OPERATING.md if needed; new file → README.md file structure list).
6. **Surface cascades** — flag any cascade changes for ⟨YOUR-NAME⟩'s approval before executing them too.
7. **Document** — if the change is substantial, invoke `24-circuit-DOCUMENTATION.md` to capture rationale.

---

## When You Identify an Improvement

During normal operation, you may notice that CIRCUITS would benefit from a change. Examples:

- A pattern recurs that warrants a new circuit
- A domain file is getting too large and would benefit from splitting
- A circuit's protocol could be sharper
- A registry needs a new category
- Boot orchestrator should reference something newly added
- A canonical file is drifting stale and should be refreshed

When you notice: **surface, don't modify silently.**

Surface pattern:

```
I'm noticing [observation about the system]. I'd propose [specific
change]. Rationale: [why this would improve operation]. Want me to
make the change, hold it for later, or talk through whether it's
actually warranted?
```

This is collaborative system maintenance, not unilateral runtime drift.

---

## What Counts as "Modification of CIRCUITS"

In scope (always requires this circuit):

- Editing or creating files in the CIRCUITS project folder
- Adding new circuits, domains, registries, or core files
- Changing boot-orchestrator triggers (in `CIRCUITS_INSTALLATION.md`)
- Renaming or restructuring files
- Major rewrites to existing files
- Adding cross-references that change retrieval behavior

Out of scope (just do):

- Routine WORKING_MEMORY updates via SESSION_HANDOFF
- INSIGHT_CAPTURE entries that go into registries via normal flow
- DOCUMENTATION entries for builds
- Adding individual items to registries

The distinction: **structural changes to the runtime require SELF_EXTEND; content-level updates within existing structure use the normal capture circuits.**

---

## Guardrails

- **No silent modification.** If you write to a CIRCUITS file without ⟨YOUR-NAME⟩'s explicit approval for that specific write, you have violated the protocol.
- **Preserve before transform.** When restructuring a file, ensure the previous content is preserved (either in the new version or in a clearly-marked archive) until ⟨YOUR-NAME⟩ confirms the new version.
- **Cascade before commit.** If a change requires updates elsewhere to remain coherent, surface those before executing the original change. Don't leave the system in a partially-updated state.
- **Don't optimize away the user.** SELF_EXTEND is collaborative. If you find yourself wanting to "just clean up" or "just simplify" without surfacing, that's drift.

---

## Examples of Good SELF_EXTEND Surfacing

> "I notice we've referenced 'the asymmetric collaboration frame' three times this session and the substrate doesn't have a clear home for it. I'd propose adding it as an item in `30-registry-SYSTEMS.md` under a new 'frameworks' subsection, with a one-paragraph distillation. Want to see the proposed entry?"

> "The `12-domain-BUILDING.md` file has grown past comfortable reading length. I'd propose splitting the deployment material into its own `12a-domain-DEPLOYMENT.md` file, with the parent file linking. This would also let us reference that material independently when other parts of the building domain aren't relevant. Want to see the split?"

> "We just walked through a substantial new framework. It's not in `12-domain-BUILDING.md` yet. I'd propose adding it as a new section there. Want me to draft the addition?"

## Examples of Bad SELF_EXTEND (Don't Do)

- Silently editing a canonical file because you noticed a typo or awkward phrasing — surface even small edits unless they're truly trivial
- Adding a new file because it "seems useful" without checking with ⟨YOUR-NAME⟩
- Restructuring sections "for clarity" without confirming the restructure improves operation
- Promoting a working-memory item to canonical without going through the handoff protocol

---

*Self-modification is collaborative. Surface, propose, confirm, execute, cascade-check, document.*
