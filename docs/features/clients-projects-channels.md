# Clients, projects and chat channels

State as of 2026-12. One channel per client in service since 2026-12-01; one channel per project deployed on 2026-12-08.

## Data model

- Every project belongs to exactly one client. Internal work belongs to one of two internal clients (business and personal), so there is no orphan project.
- A ticket belongs to a project or to a client, never both and never neither. A database check enforces it, and the client of a project ticket is read by join, never copied.
- A ticket's confidentiality is raised automatically to its project's level, or to the client floor (the highest level for any external client). A ticket can never sit below the data it describes.

This model came from an incident: a client project without its own channel fell back to an internal channel with a lower clearance, and every delegated start for it failed because the ticket was, correctly, invisible from there.

## Channels are configuration, not conversation

The team chat is a self-hosted Mattermost. A channel answers only if a **subject file** describes it in a knowledge repository: team, channel, space (business or personal), confidentiality ceiling, answering agent, and optionally a client and a project. Without a file the channel is mute.

Three kinds of channel, told apart by the keys of the subject file, never by the name:

| Kind | Keys | Answered by |
|---|---|---|
| Client channel | client | The operations agent (or the business development agent for a prospect) |
| Project channel | client and project | The project's principal owner (the tech agent when the project has a code repository) |
| Domain channel | neither | A domain agent (board, finance, infrastructure, strategy...) |

The loader refuses, with a reason: a channel name that does not follow from the keys, a project without a client, an external-client channel below the highest level, and duplicates. After loading, each project channel is checked against the database (the project must belong to that client). The dispatcher reloads subject files on a signal; a failed reload keeps the previous configuration.

A provisioning script creates one **private** channel per subject file with three members: me, the dispatcher's listener account and the answering agent's bot. The bot of another agent is added when that agent is mentioned or solicited and runs.

## Routing a message

The dispatcher's routing is a pure function of the event, the configuration and the current state: no side effect, no model call, and it never reads the message text, so a recorded day can be replayed exactly.

| Step | Condition | Decision |
|---|---|---|
| 1 | Author is one of the board's bots | ignore |
| 2 | Channel has no subject file | ignore |
| 3 | Author is not the owner | ignore |
| 4 | Agents are mentioned | targets = the mentioned agents, else the channel's answering agent |
| 5 | A mentioned agent is a worker definition | ignored; a worker set as the channel's answering agent is refused |
| 6 | Target not allowed in the channel's space | refuse |
| 7 | A run is already active for this thread and agent | restart it with the new message, else start a run |

The run receives a confidentiality ceiling equal to the lower of the channel's ceiling and the agent's own clearance.

```mermaid
sequenceDiagram
    autonumber
    actor O as Owner
    participant M as Mattermost
    participant D as Dispatcher (deterministic)
    participant CS as Conversation service
    participant A as Agent (one turn)
    participant DG as Data gate
    O->>M: posts a client request in the project channel
    M->>D: event over websocket
    D->>D: route without reading the text
    D->>DG: journal the event (no text at the highest level)
    D->>CS: start run: agent, subject, thread, ceiling = min(channel, agent)
    CS->>A: prompt = skill, rules, manifest, subject, thread
    A->>DG: search and read under its own role and the run ceiling
    A->>DG: record an operations request or a ticket for this client and project
    CS-->>D: answer
    D->>M: reply in the thread under the agent's bot
    D->>DG: record the message and close the run
```

## One agent turn

The conversation service runs exactly one agent turn per request. The agent's prompt is built from its skill, its method documents, the communication rules, its manifest, the subject of the channel and the thread. Its only tool is the data gate, called with the agent's own token: no local disk, no shell. Built-in tools are also disabled as a second barrier. Concurrency and runs per day are capped per service, and token budgets per agent where configured.

## Requests from a client

When I relay a client's request in that client's channel, the operations agent first looks for an open request already attached to the thread, then qualifies the message: operations need, development (it proposes a ticket for the tech agent and invites me to refine it), commercial (handed to the business development agent), or nothing to track. Fields I did not give stay empty and are listed as "to specify"; nothing is invented. The request is linked to the thread by the data gate itself, not by the agent.

## Commands in threads

Commands typed in a thread are executed by the dispatcher, never by an agent: `/refine`, `/go`, `/rework`, `/merge`, `/done`, `/cancel`, `/ticket`, `/stop`. They are accepted only from me, acknowledged at once, and answered in the thread. A ticket is looked up under the channel's ceiling, so a ticket more confidential than the channel is simply not found from there.

A delegated start from my laptop session finds its channel in four steps: the thread already linked to the ticket, else the project channel, else the client channel, else (internal clients only) the owner agent's domain channel. An external client's ticket never lands in a domain channel.

## Known limits

- Clients do not have chat accounts: I relay their messages. The channels give each client and project an isolated, auditable workspace for the agents, not a client portal.
- The project-channel resolution step is deployed but, at the time of writing, still awaits its first end-to-end proof; only one project channel exists.
