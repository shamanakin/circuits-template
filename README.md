# CIRCUITS Template

An English-as-code template for agent memory and behavior. Core files, domain files, named circuits, and registries give an agent a stable way to boot, remember, and act.

Part of the 2026-06-01 template set, alongside [firmware-template](https://github.com/shamanakin/firmware-template) and [nexus-template](https://github.com/shamanakin/nexus-template).

## Install

1. Clone this repo, or copy the files, into a Claude Project — or any agent that can load a folder of markdown.
2. Paste `CIRCUITS_INSTALLATION.md` into the project's instructions (or the equivalent boot prompt). That file is the orchestrator: what loads at start, what loads by topic, and which circuit to run when.
3. Fill the stubs (`01-core-IDENTITY.md`, `02-core-OPERATING.md`, and the domain and registry files) with your own material. Search the tree for `⟨YOUR-` to find every slot.
4. Leave family, health, and client material in your private instance. Do not publish those fills.

If you are starting from a blank project instead of this repo, follow the first-conversation build in `CIRCUITS_INSTALLATION.md`.

`TEMPLATE-README.md` is a shorter operator guide for bringing your own identity.

## File map

### Boot

| File | Role |
|------|------|
| `CIRCUITS_INSTALLATION.md` | Project instructions / boot orchestrator |

### Core (always loaded)

| File | Role |
|------|------|
| `01-core-IDENTITY.md` | Who the operator is (stub; fill in) |
| `02-core-OPERATING.md` | How the agent should work with you (stub; includes Confidence Calibration) |
| `03-core-REASONING.md` | Reasoning methodology |
| `04-core-WORKING_MEMORY.md` | Time-bounded current focus |

### Domains (load when the topic fits)

| File | Role |
|------|------|
| `11-domain-CLINICAL.md` | Clinical or professional-care notes (stub) |
| `12-domain-BUILDING.md` | Building and technical notes (stub) |
| `13-domain-CONSULTING.md` | Consulting notes (stub) |
| `14-domain-WRITING.md` | Writing and publication notes (stub) |
| `15-domain-FAMILY.md` | Family context (stub; private instance only) |
| `16-domain-HEALTH.md` | Health context (stub; private instance only) |
| `17-domain-REGULATORY.md` | Regulatory or compliance notes (stub) |

Delete any domain you do not need, or add your own on the same naming pattern.

### Circuits (run on trigger)

| File | Role |
|------|------|
| `21-circuit-BEFORE_RESPONDING.md` | Self-check before a substantive reply |
| `22-circuit-INSIGHT_CAPTURE.md` | Capture a new insight for later promotion |
| `23-circuit-SESSION_HANDOFF.md` | End-of-session working-memory update |
| `24-circuit-DOCUMENTATION.md` | Document a completed build |
| `25-circuit-HARVEST.md` | Extract from an external source |
| `26-circuit-SELF_EXTEND.md` | Propose a change to CIRCUITS itself |

### Registries (consult when referenced)

| File | Role |
|------|------|
| `30-registry-SYSTEMS.md` | Built systems and tools (stub) |
| `31-registry-PROJECTS.md` | Project status (stub) |
| `32-registry-INSIGHTS.md` | Default insight index (stub) |
| `33-registry-RELATIONSHIPS.md` | People and roles (stub; keep entries non-sensitive) |

## License

MIT. See `LICENSE`.
