# Repositories

State as of 2026-12. Every repository below exists and is in use, except the archived transcriber; names are role names, not the real ones.

## Why several repositories

The system separates three kinds of content, and the split of repositories follows that separation:

- **Method**: how agents reason and work (agent definitions, rules, protocols, guards). Versioned in git, true for any client.
- **Knowledge**: facts about the world, dated or attached to an entity (a client, a project, a decision and its reason). Markdown in git, one owner per fact.
- **Data**: facts that accumulate (tickets, journal, runs, meetings, metrics). Postgres, reached only through the data gate.

Two more rules shaped the boundaries:

- **Access boundary, not tidiness.** A running agent loads the method repository. It must not be able to read the specification of the system (machine details, rebuild procedure). So the specification lives in its own repository that no running agent and no workshop job reads.
- **Code and deployment apart.** The code of a service lives in the runtime repository; the recipe that installs it on a machine lives in that machine's infrastructure repository.

The board (the whole system of agents and their services) started as one repository in April 2026 and was split in November 2026, keeping the full history in the original repository and citing the source commit in each new one.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/repositories-dark.svg">
  <img alt="Map of the repositories. The architecture repository, never read by a running agent, has its decisions implemented in the agents, runtime and workshop repositories. The agents repository is loaded by the runtime and by the workshop. The runtime is indexed from the knowledge repositories and deployed by the infra repositories, one per machine, which use tagged versions of core-tools. The workshop opens merge requests on the client project repositories and on the runtime." src="images/repositories-light.svg">
</picture>

## The map

| Role name | Holds | Written by | Read by |
|---|---|---|---|
| architecture | Specification of data and infrastructure, design of the agent system, the method to build agents, plans and lessons | Only my interactive session with the architect agent | Me and the architect; never a running agent, never a workshop job |
| agents | The agent plugin: persona skills, 14 worker definitions, their guard hooks, common rules, protocols, persona manifests, lint checks | Changes decided through the architect, implemented on a branch, merged on my agreement | My laptop sessions, the conversation service, every workshop job |
| agents-personal | Same format, two personal personas (sport coach, personal finance) | Same as agents | My sessions and the conversation service |
| runtime | One monorepo with three services delivered separately: the data gate (only access to Postgres, migrations, knowledge index and search), the dispatcher (chat listener and router, deterministic code), the conversation service (one agent turn per request); plus shared schemas and the contract between components | Code tickets executed by the workshop, merged on my command | The forge and the worker machine, which build and run it from local clones |
| workshop | The container image of a code job, its driver (builder, critic, inspector loop), the deterministic gate, the guard canary, the CI definition | Code tickets, like runtime | The GitLab runner that executes jobs; its image also runs the CI of agents and runtime |
| core-tools | Reusable machine tools, one folder per tool and one variant per OS: backup, metrics, unattended security updates, inventory, object-storage mirror | Me | Every machine, always at a tagged version, never the main branch |
| knowledge | Business knowledge in markdown: founding documents, clients and projects, decisions, channel subject files | Each fact by the persona that owns its domain; organization by the librarian; one automated job may push meeting minutes into meeting folders only | Agents through the data gate (search and read, filtered by clearance); my sessions; the indexer |
| knowledge-personal | Personal knowledge (health, sport, rhythm of life), same contract | Owners as above | The personal personas, in my sessions; it is not indexed for search yet |
| recorder | A menu-bar app that records meetings on my laptop, with a consent reminder and a confidentiality choice at stop | Me, on the laptop (outside the workshop) | Me; it hands recordings to the transcription step on the GPU box |
| transcriber | Archived in November 2026 after a redesign; read-only | Nobody | Nobody |
| infra (16 repositories) | One repository per machine or network device: install scripts, maintenance script, service definitions, firewall rules, a shared hardening baseline, a bootstrap for new Linux machines | Me | Me, on each host; their CI only lints, it never deploys |
| client project repositories (22) | The products themselves | The workshop (branch and merge request) and me | The workshop, CI, the clients |

## Notes on each boundary

**architecture.** Decisions are commits on this repository; implementation happens in the other repositories. It also edits the common rules that live in the agents plugin, so that the rules stay where agents read them while their ownership stays with the architect.

**agents.** A new agent or skill is never created directly in this repository: it goes through the architect's construction protocol. The guard hooks are a critical zone; a pipeline session may never modify them. A single `make check` gate (lints for typography, references, frontmatter, catalogs) runs before any push.

**runtime.** The dispatcher contains no model: routing and commands are deterministic code; its only model call is an advisory request to kev, the System 1 model, at refine time, which never decides. The data gate is the only process holding Postgres credentials for agents. The statuses reserved to me and the routing of commands are listed as critical zones in the repository's own instructions.

**workshop.** Kept apart from runtime because it is a different deliverable (a container image and a job driver) with a different threat model: it executes untrusted, model-written code.

**knowledge.** Only markdown. Office documents stay on disk and are referenced by path, never copied. Every file carries a stable identifier and a confidentiality class; the folder sets the minimum class and a file may only raise it. The mapping of projects to code repositories is a single-writer file, edited only by the tech persona's repository protocol.

**client project repositories.** 22 are registered: 16 on the self-hosted forge and 6 on external forges (GitHub or hosted GitLab) inside client organizations. A project without a registered repository cannot receive a code ticket. Registering a repository classifies it as controlled or external; an external repository triggers stricter hygiene (neutral branch names, no internal content, full diff audit before push). A template lays the same CI and environment skeleton on each new project, with two separate runners so that the runner that checks code never holds the staging deployment key.

## Known limits

- Some descriptive tables in the specification lag behind the repositories they describe; the repositories are the reference.
- The CI of the agents and runtime repositories is switched on by a project variable; the lint gate always runs locally before a push.
