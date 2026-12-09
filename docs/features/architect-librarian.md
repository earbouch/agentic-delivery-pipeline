# The architect and the librarian

State as of 2026-12. Both in service: the architect's capture has been in use since at least 2026-09-08, the librarian since 2026-11-26 (first tidy-up batch applied on 2026-11-27).

Two agents look after the system itself rather than after clients. One owns how agents are built; the other owns where knowledge is kept. Neither ever decides what a fact says.

## The architect

A meta agent that owns the method of building the board: how an agent is constructed, how agents remember and coordinate, the common rules, the automation pattern, the execution plane, the agents' working environment (harness engineering) and hygiene. Product architecture of client systems belongs to the tech agent, not to it.

It is deliberately **isolated**:

- invoked only directly by me, in my session on the specification repository;
- never routed to by the chief of staff agent, outside the inter-agent request bus, absent from board meetings;
- never shipped in a plugin, so no running agent can load it.

Every change it makes to an agent is a commit on a branch that I review before it is merged.

### Capture: how an error becomes a rule

After any architectural decision, or any time I correct how the system works, I run the capture command. It is a behavior rule, not a hook: nothing detects "a decision was taken" automatically.

```mermaid
sequenceDiagram
    autonumber
    actor O as Owner
    participant S as Session
    participant L as Lessons inbox
    participant AR as Architect
    participant R as Target repository
    O->>S: correction or decision
    S->>L: append a dated lesson (never rewrite the file)
    O->>AR: capture
    AR->>AR: state the class of error in one sentence
    AR->>AR: pick the level: one instance, common schema, or structure
    AR->>AR: pick the mechanism: design, else check, else prose
    AR->>O: readable diff (or a ticket if the fix is outside the method)
    O->>AR: agreement
    AR->>R: apply, bump revision date, update references, make check green with the new case
    AR->>R: journal entry
    Note over AR,L: in the next sweep the lesson is archived with its verdict
```

The mechanism is chosen in a fixed order:

1. **Design**: make the error impossible.
2. **Check**: an executable refusal, committed with the test case that reproduces the error.
3. **Prose**: only with a one-line justification of why a check cannot work.

A prose rule whose defect comes back moves down to a check. Each rule must land as a named control in one of four quadrants: a guide (steers before acting) or a sensor (checks after), each either computational (a script) or inferential (a model), so that a sentence is never mistaken for a control.

### Audit and memory sweep

- **Audit**: first a mechanical phase (`make check` in each repository, failures fixed on the spot), then a read-only inferential phase looking for redundancy, conflicts, context bloat, weak phrasing, the wrong mechanism, and prose that could be a check. The output is a prioritized report with zero writes; each finding is fixed after validation or deferred to a ticket.
- **Memory sweep**: each lesson in the inbox gets a verdict (check, rule, or abandon) and is archived. The sweep of 2026-11-26 processed 134 lessons.

## The librarian

Keeps the two knowledge repositories in order: every fact has a place, a header and an owner. It decides where a fact lives and who answers for it, never what it says.

- **Never a fact.** Wrong or stale content is sent to its owner agent as a request.
- **Never a deletion without me.** Archiving yes, deleting no. Founding documents are untouchable.
- **Read-only by default.** A tidy-up batch is proposed, validated by me, then applied on a branch, never on the main branch.
- **Checks over prose.** Any tidy-up rule that a script can detect goes into the knowledge lint with its test case.
- **Discreet traces.** Its journal and requests carry paths and outcomes, never extracts of documents.

It reads knowledge up to the highest level through the data gate but has no write access to any knowledge family: files change only by git. It may call six other agents, at a depth of one and at most four calls per thread.

## Known limits

- Capture depends on me or the session remembering to run it; some lessons wait in the inbox until the next sweep.
- The librarian has no chat channel yet; it is used from my sessions.
