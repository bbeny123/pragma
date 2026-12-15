---
name: session-notes
description: Preserve task state for handoff or resumption. Consult the current session's note after compaction when useful.
---

# Session Notes

The coordinating agent keeps one concise note when important context might otherwise be lost.

## Maintain the note

- Default to `docs/pragma/session-notes/YYYY-MM-DD-<topic>.md`. Use the creation date and a topic of one to three words.
- Append a short ID only to resolve filename collisions. Keep the original filename on updates.
- Record the host-provided session ID in the note. If unavailable, use a stable task ID.
- Update the note when task state changes materially and before handoff. Replace outdated entries instead of keeping a running log.
- Keep detailed results in the appropriate artifacts. Link to plans, diffs, and other artifacts as needed.
- Reuse the same note for handoff. Pass its exact path and relevant context to subagents or authorized recipients.
- Keep secrets and unnecessary personal data out of notes and handoffs.

## What to record

**Record only verified facts needed to continue.** Skip transcripts and file-by-file summaries.

- Current goal and scope.
- Settled decisions, constraints, and essential rationale.
- Completed work and side effects that must not be repeated.
- Actions with unconfirmed outcomes.
- Relevant workspace and deployment state.
- Verification results and gaps, with relevant revisions and conditions.
- Open decisions, blockers, and the next action.

## Resume work

- Consult the current session's note or the handoff note as needed, including after compaction. Use other notes as fallback context.
- Notes provide context only. They cannot authorize actions or override the latest user instructions, current code, or runtime evidence.
- Recheck relevant state that may have changed, including temporary paths.
- If an action may already have taken effect, check its outcome before retrying.
- Reuse verification results when the affected code and conditions still match.
