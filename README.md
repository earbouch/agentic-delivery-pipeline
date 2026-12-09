# Agentic delivery pipeline

**The model writes, code decides, a human commands.** How I run software delivery with a team of AI agents, in production, for paying clients, since November 2025.

Documentation only: it describes a private system that I designed, built, operate and keep improving. Code, data and client work stay private; this repository shows how it works, why, what it refuses to do, and the numbers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/pipeline-dark.svg">
  <img alt="The journey of a ticket in three lanes. You: a prompt and a context, then /go, then /merge. Code decides: the ticket is frozen in the database, the dispatcher checks it and starts a job or refuses with a typed reason, inside the isolated workshop job the repository's checks run and a gate of plain code decides, then twelve checks before the merge. Agents write: one agent drafts the Definition of Ready and another challenges it, a builder writes code and tests, a read-only critic reviews. The gate sends the work back for another round, three at most, delivers a merge request that the job never merges, or escalates to you." src="docs/images/pipeline-light.svg">
</picture>

## The problem

Coding agents can write most of a change. Left alone, they do not know when they are wrong, when to stop, or what is confidential. So the question was never "can an agent write code". It was: what does delivery look like when most workers are agents? Who decides, who checks whom, what can an agent never do alone, and how does a mistake become a rule?

This repository is my answer. I have delivered through it since November 2025 and have kept rebuilding it since; the isolated workshop that runs code jobs is its newest layer. I work as the product and tech lead of a team of agents: I frame each piece of work, agents draft the specification, write the code, review it and test it, and I keep the decisions that matter: what is ready to start, what gets merged, what is done. The agents' own accounts cannot merge or close a ticket: code refuses it, not convention.

## How it works, in three minutes

1. **Refine.** I write a prompt and a context. An agent drafts the Definition of Ready: deliverable, done criteria each verifiable in one action, end-to-end scenarios, confidentiality class, network access. On structuring tickets a second agent challenges the draft. When I agree, the definition is frozen in the database.
2. **Start.** I type `/go` in the ticket's chat thread. The **dispatcher**, deterministic code with no model inside, checks the ticket and triggers a job, or refuses with a typed reason.
3. **Execute.** The job runs in the **workshop**: a fresh, isolated container with an allow-listed network and no merge rights. A builder agent writes the change and its tests, the repository's own checks run, a read-only critic reviews, a security inspector joins on risky diffs. A gate, plain code, decides: deliver, another round (three at most), or stop and escalate to me.
4. **Deliver.** The job pushes a branch and opens a merge request, whatever the verdict. It never merges.
5. **Merge.** I type `/merge`. The dispatcher runs twelve ordered checks (passing verdict, reviewed commit unchanged, CI green...) and merges only if all pass, then closes the ticket on my behalf.

Every authorization along the way (start, deliver, merge, close) is a deterministic check or a human command. A model's verdict is an input to a gate, never a permission. The full sequence, the refusals and the twelve checks: [ticket pipeline](docs/features/ticket-pipeline.md).

## Does it work? Wins and failures

The figures come from the system's own database; the counts, periods and sample sizes behind each percentage are in [numbers](docs/numbers.md), and every failure is told in full in [lessons](docs/lessons.md).

| Wins | Failures |
|---|---|
| 60 % of code jobs passed the gate since the isolated workshop went live. | 40 % did not: 19 % escalated to me, 21 % technical errors. |
| 73 % of feature tickets closed in December needed a single passing job. | A critic said "pass" on a change whose database tests had been skipped in its sandbox; CI caught it. |
| 68 % of the tickets closed in 2026 were for external clients. | Two parallel stories took the same migration number, twice in four days; the main branch broke both times. |
| 100 % of the tickets closed since the status audit began were closed by me, 0 % by an agent's own credentials. | A System 1 model scored 40 % on historical cases, another answered safety questions at chance level; both are advisory only. |
| 87 % of keyword searches rank the right source first. | 67 % when typed as whole questions; agents search with keywords. |

What these numbers do not say: they measure flow and control, not code quality in production or client satisfaction; a ticket is not a unit of effort; token cost is not published.

## What an agent never does alone

- **Close or cancel a ticket.** The data gate refuses these two statuses to any caller that is not me; the dispatcher may set them only for a command I typed, and the audit says so.
- **Merge into a main branch.** The workshop account cannot; a separate account held by the dispatcher merges, after the twelve checks, on my command.
- **Push to main, force push, delete a branch, install a package.** Refused by the builder's guard hook; a canary job checks on every new workshop image that the hooks are active.
- **Read above its clearance.** Every query runs under the agent's own Postgres role with row-level security; a chat channel can only lower that ceiling.
- **Treat a verdict as an authorization.** A verdict is data read by a deterministic gate.

The honest boundary: my interactive session is itself an AI agent acting under my identity, behind permission prompts. When I authorize it to run autonomously, it can merge after review and close tickets, and the database cannot tell it from me. That is deliberate delegation. How the guards are built and tested: [worker isolation](docs/features/worker-isolation.md); how clearance is enforced: [confidentiality levels](docs/features/confidentiality.md).

## Under the hood

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/system-dark.svg">
  <img alt="Components grouped by machine. Your laptop: you, and interactive sessions under your identity behind permission prompts. Forge: the team chat where you type commands, the dispatcher (deterministic, no model), GitLab with CI and merge requests, the data gate as the only door to the data, and Postgres with rows filtered by clearance. Worker machine: the workshop job in an isolated VM (builder, critic, inspector, one ticket per fresh container), kev, the System 1 model (a portable version of Jev for macOS), advisory only, and the conversation service that runs one agent turn per request with the data gate as its only tool. GPU box: ML jobs, transcription and a second workshop runner." src="docs/images/system-light.svg">
</picture>

Three layers are kept apart: **method** (agents, rules, protocols) in git, **knowledge** (facts, one owner each) in markdown repositories, **data** (tickets, journal, runs) in Postgres behind the **data gate**, the only door to the database. A running agent never reads the system's own specification. The maps: [repositories](docs/repositories.md) and [machines](docs/machines.md).

Three services carry most of the traffic, and the pages keep naming them:

- **The dispatcher** listens to the team chat. It routes a message to the agent of its channel, executes the slash commands I type (`/go`, `/merge`...) and reads back the job reports. It is deterministic code with no model inside; its one call to a model is an advisory question at refine time to **kev**, the System 1 model, a portable version of Jev for macOS, whose answer never decides anything.
- **The conversation service** is where an agent actually thinks. When the dispatcher hands it a message, it runs exactly one agent turn: a prompt built from the agent's skill, its rules and the thread, one tool, and the answer goes back to the dispatcher, which posts it in the thread ([clients, projects and channels](docs/features/clients-projects-channels.md)).
- **The data gate** is that one tool, and the only process holding the database credentials. My sessions, the agents and the dispatcher all reach the data through it. For each call it switches to the calling agent's own Postgres role, so rows above that agent's clearance do not exist for it, and it refuses the ticket statuses reserved to me ([confidentiality levels](docs/features/confidentiality.md)).

## What's next

Next on the bench, in the order I expect to take it:

1. Route the five-stage successor pipeline (blueprint, approval, execution in slices, conformity check, test sheet) through the dispatcher. This new framework is a fork of the excellent [control-surface](https://github.com/PittsCraft/control-surface); it is built in parts and not reachable yet ([ticket pipeline](docs/features/ticket-pipeline.md)).
2. A CI check comparing migration numbers with the main branch before merge. Until it exists, migration tickets are merged one at a time ([lessons](docs/lessons.md)).
3. A European or local model for the highest confidentiality level. The switch per level exists in configuration; only one provider is implemented ([confidentiality levels](docs/features/confidentiality.md)).
4. A hook refusing full rewrites of files shared between sessions, after the same collision happened twice ([lessons](docs/lessons.md)).
5. Prove the second workshop runner on the GPU box beyond its first jobs ([machines](docs/machines.md)).
6. A chat channel for the librarian agent, and a search index for the personal knowledge repository ([architect and librarian](docs/features/architect-librarian.md), [documentation and search](docs/features/documentation-search.md)).

## Go deeper

| Page | What you will find |
|---|---|
| [Ticket pipeline](docs/features/ticket-pipeline.md) | Refine, execution, quality gate, merge on command |
| [Worker isolation](docs/features/worker-isolation.md) | Tools, hooks, network allow-list, canary |
| [Confidentiality levels](docs/features/confidentiality.md) | Levels, row-level security, sovereignty trade-off |
| [Clients, projects and channels](docs/features/clients-projects-channels.md) | Data model, channels, routing |
| [Documentation and search](docs/features/documentation-search.md) | Lifecycle, search, memory |
| [Architect and librarian](docs/features/architect-librarian.md) | The agents that maintain the system itself |
| [Repositories](docs/repositories.md) | Who reads and writes each repository, why the split |
| [Machines](docs/machines.md) | What runs where, how each machine is deployed |
| [Lessons](docs/lessons.md) | Dated mistakes and the rules they produced |
| [Numbers](docs/numbers.md) | Dated figures with sample sizes |

## About

Written by Emmanuel Arbouch, about a system in daily use. The pages move when the system does. The diagrams are drawn with [Excalidraw](https://excalidraw.com): their sources are the `.excalidraw` files of `docs/images/`. [MIT License](LICENSE).
