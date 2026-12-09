# Worker isolation

State as of 2026-12. In service: guard hooks and the gate since the first job on 2026-11-21; the per-job network layer, the token pipe and the canary since 2026-11-26 (the canary has been extended since).

## What a worker agent is

A worker is an execution role with no domain, no memory and no routing: it starts with a fresh context, does one thing, and returns a structured result. There are 14 of them (specification designer and challenger, blueprint designer and challenger, security advisor, planner and plan critic, code builder, code critic, security inspector, security auditor, test analyst, meeting summarizer, project reviewer). Each is one definition file with a frontmatter listing its tools, model, turn budget and, for 12 of them, a guard hook (the two refine workers run only in my session, with read tools). The same file is used by an interactive session and by the headless workshop job; there is no second registry to keep in sync.

The producer and its critic never share context, and the critic has no write tool. Independence comes from that, not from using different models.

## Restricted tools and guard hooks

| Worker | Tools | Guard |
|---|---|---|
| Code builder | read, edit, write, search, shell; no data access | Writes only inside the ticket's worktree; refuses push to main, force push, merge, branch deletion, hard reset, recursive delete, sudo, package installs, piping a download into a shell, and files written through shell redirections |
| Code critic, security inspector | read, search, shell, structured output | Shell limited to an allow-list of read-only and test commands, checked segment by segment |
| Blueprint designer, planner | read, search, write, edit | Writes only in the ticket's plan folder; one read-only git command at most |
| Blueprint challenger, plan critic, security advisor, test analyst | read, search | Read-only |
| Project reviewer | none | Every tool refused |
| Meeting summarizer | four named read tools of the data gate | Nothing else |
| Security auditor (whole-repository audits, outside the workshop) | read, search, shell | No write, no execution of the audited code, no network |

Each guard is a small script with its own test script, and every guard fails closed: unreadable input means refusal.

A guard blocks; it never authorizes anything.

## The hook re-injection problem, and the canary

When I first ran workers headless, I measured that guard hooks declared in a worker's frontmatter do **not** apply in that mode. So the workshop driver reads each worker's hooks itself and passes them explicitly to the agent process; a worker without a guard is refused before it starts.

Measuring once is not enough, so every new workshop image runs a **canary job**. It asks each worker agent the job runs (builder, critic, security inspector) to do one forbidden thing (the builder writes outside its worktree, the critics touch a file) and passes only if the guard's own refusal comes back and nothing was written. An agent that merely declines proves nothing. The same canary checks the network and identity of the job.

```mermaid
sequenceDiagram
    autonumber
    participant R as Runner (VM on the worker machine)
    participant L as Launcher (root, short-lived)
    participant P as Local proxy (per job)
    participant O as Outer proxy (allow-list)
    participant D as Driver (unprivileged)
    participant B as Builder agent
    participant K as Critic agent
    R->>L: start fresh container on the internal jobs network
    L->>P: write the ticket's host list, start local proxy
    L->>L: firewall: the job user may reach only the local proxy
    L->>D: drop root and all capabilities, hand tokens through a pipe
    D->>B: run with its guard hooks passed explicitly
    B->>P: request a package index
    P->>O: allowed for this ticket
    B->>P: request any other host
    P-->>B: refused
    D->>D: run sensors, record reviewed commit
    D->>K: verified copy, read-only guard, JSON schema
    K-->>D: verdict
    D->>D: deterministic gate decides
```

## Network: two layers of allow-list

- **Outer layer, on the machine.** Jobs run in unprivileged containers inside a Linux VM, under a dedicated service account, on an internal network with no gateway. The only exit is a proxy whose allow-list is the union of all hosts any ticket may need (the model API, the forges, the package indexes).
- **Inner layer, per job.** A short-lived root launcher reads the ticket's own network list (frozen at refine), starts a local proxy limited to those hosts, sets firewall rules so that the job user can reach only that local proxy (no direct DNS, no IPv6), then drops root and every capability before the driver starts.

The catalog of network accesses is one file in the runtime repository, read by both the data gate and the dispatcher: the model provider is always allowed, the ticket's own forge is allowed by repository, and package indexes or external forges are chosen per ticket at refine. A ticket asking for an access that is not in the catalog is refused at `/go`.

On the machine side, the install script's test mode proves the result from throwaway containers: allowed hosts reachable through the proxy, an unlisted domain refused, nothing reachable directly.

## Secrets

- The builder has no access to the data gate and no forge token; the only credential its session holds is the model access token it needs to run.
- The driver runs as an unprivileged user with an allow-listed environment; tokens reach it through a pipe, never through the environment or the disk.
- The forge token is removed from the clone's remote and never appears in the environment of the sensors or of the agent sessions.
- The machine's own secrets stay outside the VM.

## Two rules behind the design

- **Context and rights go in opposite directions.** An agent with a wide context (reading many documents, untrusted input) gets read-only rights and, as a rule, no egress beyond the model provider. An agent with write rights gets a narrow context. The two are never combined in one sandbox; only my supervised interactive session holds both.
- **A headless run never combines wide data, untrusted content and free egress.** Egress is restricted to the hosts of the ticket's allow-list.

## Known limits

- On the GPU box, the second workshop runner (first job on 2026-12-09) runs jobs in native containers rather than in a VM, with the same two-layer proxy.
- Known residual risks are recorded, with the decision taken on each, in the private runner documentation; they are not detailed here.
