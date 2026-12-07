# CIRCUITS Template — Bring Your Own Identity

> Generic scaffold derived from the CIRCUITS markdown-runtime architecture. **Mechanism preserved; identity removed.**
> Neutral technical documentation — not a personal voice register.

## What this is

CIRCUITS is a **markdown-based runtime** for Claude Projects (or similar agents): a boot orchestrator coordinates always-loaded core files, conditional domain files, triggered circuits, and consulted registries. English-as-code, files-as-memory.

This template keeps that architecture. Your job is to fill the identity slots.

## Architecture (preserved)

| Layer | Files | Role |
|-------|-------|------|
| Boot | `CIRCUITS_INSTALLATION.md` | Project Instructions orchestrator |
| Core | `01-core-IDENTITY.md` … `04-core-WORKING_MEMORY.md` | Always loaded |
| Domain | `11-domain-*.md` | Conditional load by topic |
| Circuits | `21-circuit-*.md` | Triggered protocols |
| Registries | `30-registry-*.md` | Consulted indexes |

Read `README.md` for the full file map and maintenance patterns.

## BYO identity workflow

1. **Start with placeholders** — search for `⟨YOUR-` across the tree. Every slot is greppable.
2. **Author `01-core-IDENTITY.md`** — replace the scaffold with your stable substrate (or wire DNA injection if you use NEXUS).
3. **Customize `02-core-OPERATING.md`** — calibrate how agents should work with you (confidence, pushback, register).
4. **Point reasoning** — edit `03-core-REASONING.md` or link to your own methodology source at `⟨YOUR-REASONING-SOURCE⟩`.
5. **Refresh working memory** — keep `04-core-WORKING_MEMORY.md` time-bounded; use session handoff circuit.
6. **Domain files** — replace stubs (`11-domain-CLINICAL.md`, `15-domain-FAMILY.md`, etc.) or delete domains you do not need.
7. **Registries** — seed `30-registry-SYSTEMS.md` / `31-registry-PROJECTS.md` with your builds; keep `33-registry-RELATIONSHIPS.md` non-sensitive.

## Placeholder index

| Placeholder | Meaning |
|-------------|---------|
| `⟨YOUR-NAME⟩` | Operator display name |
| `⟨YOUR-IDENTITY⟩` | Professional / personal identity narrative |
| `⟨YOUR-VALUES⟩` | Values hierarchy |
| `⟨YOUR-VOICE⟩` | Register spectrum & collaboration voice |
| `⟨YOUR-COGNITION⟩` | Cognitive style & cautions |
| `⟨YOUR-LOCATION⟩` | Home base (non-sensitive) |
| `⟨YOUR-ROLE⟩` | Primary professional role |
| `⟨YOUR-BUSINESS⟩` / `⟨YOUR-BRAND⟩` | Business or project contexts |
| `⟨YOUR-SOUL-PATH⟩` | Path to your CONTRACT/SOUL layer if used |
| `⟨YOUR-CONSCIOUSNESS-DIR⟩` | Consciousness seed directory if used |
| `⟨YOUR-CIRCUITS-INSTANCE⟩` | This runtime instance name |
| `⟨YOUR-REASONING-SOURCE⟩` | Canonical reasoning doc URL or path |
| Domain and registry stubs | Fill in a private instance; leave `15-domain-FAMILY.md`, `16-domain-HEALTH.md`, and `33-registry-RELATIONSHIPS.md` empty or non-sensitive in any public fork |

## Optional: NEXUS / DNA injection

If you adopt the NEXUS DNA model:

- Canonical DNA lives in **your** repo — never copy from this template's source operator.
- Consumers declare context via an IntentPacket / CONTRACT interface.
- Injection uses paired **NEXUS-DNA-MARKER** start/end tags wrapping managed slices only inside **your** consumer repo. See NEXUS `_firmware/inject.py` for the exact format (this template intentionally omits the live marker literal).

Tier tags (`core`, `clinical`, `personal`, `intimate`) gate what loads where. See NEXUS DNA README for tier semantics (read-only reference).

## Verify before you publish

Run the Publisher sanitizer on your filled template:

```bash
# If you use NEXUS, run its publisher sanitizer before you publish a filled fork:
python3 <path-to-nexus>/_github/sanitize.py --scan <your-template-name>
```

Zero `block` findings required before publish.

## License

This template is MIT licensed. See `LICENSE`.
