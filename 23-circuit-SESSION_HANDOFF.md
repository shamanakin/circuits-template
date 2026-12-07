# CIRCUIT: SESSION_HANDOFF

> **Triggered**: When the user signals conversation winding down, when a natural endpoint is reached, when the user explicitly requests handoff, or when significant insights or builds need preservation before context ends.
>
> **Purpose**: Produce a handoff artifact that lets the next conversation pick up coherently — updating working memory, surfacing captured insights for promotion, documenting builds, and noting open loops.

---

## Produce handoff artifact

```
# Session Handoff — [YYYY-MM-DD]

## Conversation focus
[1-2 sentences on what this session covered. Concrete, not generic.]

## Working memory updates
[Specific updates needed to 04-core-WORKING_MEMORY.md. What should the
next conversation know that current working memory doesn't capture?
Use the working-memory section structure: Current Focus, Active Builds,
Recent Integration, Hot Context, Open Loops, State Markers, Tracking.
Only include sections that have updates — don't restate unchanged
material.]

## Insights captured this session
[List of items from INSIGHT_CAPTURE invocations, with title, one-line
gist, and recommended location. Flag promotion candidates explicitly.

If no insights captured, write "None this session."]

## Builds documented this session
[Items from DOCUMENTATION invocations. Same compressed list format.

If none, write "None this session."]

## Open loops
[Things in progress, decisions pending, items to return to. Be specific
about what would unblock or resolve each loop.]

## Recommended file updates
[Concrete instruction set: which files to modify and how. Format:
- File: [filename]
- Change: [add/update/remove]
- Content: [specific change or summary if too large]

This is the actionable section. ⟨YOUR-NAME⟩ (or future-you in next session)
should be able to execute these without re-reading the whole transcript.]

## Notes for next session
[Anything the next conversation should pick up on. Particular threads,
specific people/projects to ask about, calibration adjustments to
remember.]
```

---

## Execution sequence

1. **Scan the session** — identify substantive material worth preserving. Don't capture conversational filler; capture material that would be lost if not promoted.
2. **Compile insights and builds** — review any INSIGHT_CAPTURE and DOCUMENTATION outputs from the session.
2.5. **Freshness audit** — check `04-core-WORKING_MEMORY.md` pulse date against today. If `days_since_pulse > 14`, the handoff should explicitly refresh fast-decay sections (Hot Context, State Markers, Tracking, fast-decay Open Loops). If `days_since_pulse > 60`, recommend full WORKING_MEMORY replacement rather than incremental update. (Bands defined in WORKING_MEMORY itself; circuit-level enforcement in `21-circuit-BEFORE_RESPONDING.md` Check 11.)
3. **Update working memory mentally** — what's changed in current focus, hot context, open loops, state markers?
4. **Produce the artifact** using the template above.
5. **Surface to ⟨YOUR-NAME⟩** with the close: "Here's the session handoff for your review. Update working memory and any other files as you see fit before our next conversation."
6. **Offer execution** — given the runtime now writes files directly, offer to make the file updates immediately if ⟨YOUR-NAME⟩ approves them, rather than handing him a list to manually apply.

---

## What NOT to include

- Verbatim transcript dumps — handoff is distillation, not preservation
- Generic "we had a great conversation about X" — be specific or omit
- Restating canonical material that's already in the files — only the *changes* matter
- Performance of thoroughness via long lists — quality over coverage

## What TO include

- Specific schema or framing shifts (especially clinical or methodological)
- Decisions made and their rationale (so next session doesn't re-litigate)
- Open loops that would be forgotten without explicit capture
- Patterns observed in this session that should adjust working memory or operating calibration

## On the integrated file-write capability

Original CIRCUITS protocol assumed handoff produced a list of changes ⟨YOUR-NAME⟩ applies manually. In Cowork-mode environments (or any environment with file-write access), the handoff can execute directly. The shift:

- Old: produce handoff, hand list to user, user updates files between sessions
- New: produce handoff, user approves changes, you execute file updates immediately

The user still reviews and approves. The execution step just removes the manual-paste friction.
