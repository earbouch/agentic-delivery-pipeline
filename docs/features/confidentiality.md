# Confidentiality levels and partitioning

State as of 2026-12. In service: the four levels, row-level security on every classified table and the channel ceilings are enforced by the database on every call to the data gate.

## Four levels

| Level | Meaning |
|---|---|
| C0 | Public |
| C1 | Internal |
| C2 | Personal or financial |
| C3 | Client confidential |

One central file defines the levels, and for each one the model provider and model to use. It is read by the data gate, the dispatcher and the conversation service, so there is a single source.

Defaults are set per table at write time (internal work C1, personal and financial C2 or above, anything about a client C3). Database triggers keep floors: a row attached to a project is never below its project, a ticket never below its client, a finance row never below C2. Triggers raise, they never refuse, and a row raised above the writer's clearance is then rejected by the security policy.

In the knowledge repositories, the folder sets the floor (client folders at C3) and a file's own header may only raise it; a lower label is ignored by the indexer and counted.

## Enforced by Postgres, not by prompts

- The data gate connects with its own role and, for each call, switches to the calling agent's role. Those roles are generated from the agent manifests at deployment.
- Every table with a classification column has a row-level security policy comparing the row's level with the session's ceiling. An unknown level matches nothing. Views run with the caller's rights so they cannot bypass the policy.
- Agents cannot change their own ceiling or role from inside a query: the function that would do it is revoked from them.
- Rights are applied twice: by the data gate (which families of data an agent may read or write) and by Postgres (which rows its role may see).
- An object above the caller's ceiling is answered exactly like a missing one, so its existence does not leak.

## Ceilings: agent, channel, run

- Each agent manifest declares its maximum level, its data families, its tools, which other agents it may call and its budgets.
- A run in a chat channel carries the channel's ceiling as a header. The effective ceiling is the lower of the two; the header can only lower, never raise.
- A conversation run can read thread-scoped rows of its own thread only.

```mermaid
sequenceDiagram
    autonumber
    participant D as Dispatcher
    participant CS as Conversation service
    participant A as Agent with clearance C3
    participant DG as Data gate
    participant PG as Postgres
    D->>CS: run in a C1 channel, ceiling = min(C1, C3) = C1
    CS->>A: one turn
    A->>DG: get ticket (a C3 client ticket)
    DG->>DG: authenticate token, effective ceiling = C1
    DG->>PG: set ceiling C1, switch to the agent's role
    PG-->>DG: row filtered by the security policy
    DG-->>A: not found, or not visible with your classification
    A-->>CS: answers without the ticket
```

## Partitions beyond levels

- **Business and personal finance** are two separate data families. The finance agent reads only the business one, the personal treasurer only the personal one, and no other agent has either. Neither may call another agent.
- **The finance agent answers with figures only in the finance channel**, even in a channel whose ceiling would allow it.
- **Spaces.** An agent runs only in channels of its own space (business or personal); a bot added to a channel of the wrong space is removed.

## The sovereignty trade-off

Data sovereignty in the EU is one of my written non-negotiables. The design reflects it, but the current state is a compromise I chose:

- Today **every level is processed by the same US-hosted model**, in my sessions as in autonomous runs. This is an explicit, written risk acceptance, not an oversight.
- The mechanism to change that exists: the model is chosen from the run's level, never from the agent, so moving the highest level to a European or local model is a configuration change. Only one provider is implemented so far; a level configured for another provider would make its runs fail rather than fall back silently.
- What already runs locally: kev, the System 1 model used at refine time, and meeting transcription on the GPU box.
- Before a security audit reads the code of a client repository, the session shows a sovereignty warning and needs an explicit yes for that run only.

## Known limits

- Some floors are doctrine rather than database: no financial figure in a journal entry, an inter-agent request or an alert below C2 is a rule the agents follow, not a constraint Postgres enforces.
- The restriction of a run to its own thread is a guardrail; the level is the only real isolation boundary.
