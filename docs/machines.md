# Machines

State as of 2026-12. Everything runs on hardware I own and administer, plus small rented servers at the edge. No host name, address or port appears here on purpose.

## Three roles, plus the laptop

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/machines-dark.svg">
  <img alt="Physical map. You work on the laptop, which deploys to the forge and the worker machine with scripts, and copies archives of tagged tools by hand to the GPU box. The office network holds the forge (GitLab and CI, team chat, Postgres, data gate, dispatcher, metrics) and the worker machine (conversation service, kev the System 1 model, workshop runner in an isolated VM). The forge starts runs on the worker machine and scrapes its metrics, and exchanges only runner traffic and metrics with the GPU box, which sits on an isolated subnet. The forge and the GPU box send nightly backups to the NAS. A rented VPN relay, off by default, tunnels to the forge when the laptop is mobile." src="images/machines-light.svg">
</picture>

| Role | Runs | Deployed and updated by |
|---|---|---|
| Forge | Self-hosted GitLab and its CI runners, Mattermost, the board's Postgres, the data gate, the dispatcher, Prometheus, Alertmanager and Grafana, the knowledge indexer | Idempotent install scripts run by hand, a weekly maintenance script, nightly backup timers |
| Worker machine | The conversation service, kev (the System 1 model), the workshop runner inside an isolated VM | Install scripts with `--check`, `--apply`, `--set-token`, `--test` modes, run by hand; services kept alive by the OS service manager |
| GPU box | ML training and tracking, object storage, GPU CI runners, a second workshop runner, meeting transcription | Archives copied from the laptop (the subnet reaches the forge only for runner traffic), then the same `--check` / `--apply` / `--test` scripts |
| Laptop | My interactive agent sessions, the meeting recorder, the source of every deployment | By hand |

## Forge

**What runs there.** GitLab runs as a container with its own runners: a build runner that alone can push images to the internal registry (protected branches only, rootless builds), and a deterministic CI runner with no AI, whose jobs sit on an internal network with a URL-filtering proxy as only exit (package indexes and the forge itself). Mattermost runs with every outbound feature disabled (telemetry, marketplace, push, mail) and registrations closed. Postgres has its own container and network and shares nothing with GitLab. The data gate and the dispatcher run as hardened containers: read-only root filesystem, all capabilities dropped, no privilege escalation, unprivileged user, agent definitions and knowledge mounted read-only (except one dedicated clone where the dispatcher writes meeting minutes).

**How it is deployed.** Each service has an idempotent install script that I run as root on the host. The data gate script builds its image from the local runtime clone, applies database migrations, regenerates one Postgres role per agent from the agent manifests, recreates the container, waits for health and reapplies its firewall chain. The dispatcher script also creates the chat bot accounts and one private channel per subject file, then builds and restarts the container. Adding a channel is a short human gesture: pull the knowledge clone, run the channel script, send a reload signal to the dispatcher, check its health endpoint. CI verifies these repositories (shell lint, compose validation) and never deploys.

**Firewall.** Each service gets its own firewall chain, rebuilt at each install and replayed by a dedicated unit at every container-engine start (rules had once not survived a reboot).

**Updates.** A weekly maintenance script upgrades the OS and pulls container images at the version already pinned, and refuses to run if a GitLab image is not pinned to an exact tag. GitLab version upgrades never go through it: they follow a written runbook that I run by hand.

**Backups and monitoring.** Nightly: database dump (each dump re-read), chat database export, GitLab backup, then a dated hard-linked snapshot to the NAS, 30 kept, with a non-destructive restore test script for Postgres. Prometheus scrapes every machine; alerts (silent machine, full disk, late backup, pending reboot or updates, clock drift, GPU heat or errors, storage quota) go to a private chat channel.

## Worker machine

**What runs there.** A small Mac, treated as reinstallable.

- The **conversation service** runs one agent turn per request from the dispatcher, with the Claude Agent SDK, and the data gate as its only tool. Three runs at a time, a daily cap.
- **kev, the System 1 model**: a portable version of Jev that runs on macOS, a small open model served offline on the Mac's GPU. It gives fast advisory answers to closed questions at refine time (priority, execution machine, confidentiality class). It was evaluated on historical cases before use and is not trusted for yes/no safety questions.
- The **workshop runner** executes code jobs inside a Linux VM under a dedicated service account. Nothing from the Mac is mounted into the VM. Jobs run in fresh, unprivileged containers on an internal network whose only exit is an allow-list proxy. One job at a time, 90 minutes maximum.

**How it is deployed.** Each service has an install script with four modes: `--check` (show what would change), `--apply` (idempotent, rebuilds only what changed and records the deployed commit), `--set-token` (a secret piped on standard input, never displayed or written to the command line), `--test` (proves the result). For the workshop, `--test` starts throwaway containers on the jobs network and checks that allowed hosts are reachable through the proxy, a non-listed domain is refused, and no address is reachable directly. Every script documents its rollback in its header.

**Network.** The conversation service and kev accept connections only from the forge (and, for kev, the laptop and VPN), enforced by packet-filter rules reloaded at boot and every five minutes.

**Trade-off.** The disk is encrypted, so secrets are encrypted at rest, and after a reboot nothing runs until I unlock it remotely. An alert tells me when that is needed.

## GPU box

**What runs there.** A Linux server with a large GPU on an isolated subnet behind its own router, which drops new connections from that subnet toward private networks except a few listed flows. It hosts ML experiment tracking (one instance per project, bound to loopback), object storage, GPU CI runners (one job at a time, each runner with its own jobs network, egress proxy and resource slice) and, since December 2026, a second workshop runner with four slots.

**How it is deployed.** The subnet reaches the forge only for runner traffic, so the shared tools are copied from the laptop as an archive of a tagged version and extracted into a root-owned directory. Runner stacks follow the same path: archive of the infrastructure repository, then `--check`, `--apply`, `--set-token` and `--test` run by the single admin account. Agents never use the admin account; administration is delivered as scripts that I run.

**Backups.** Nightly snapshots to the NAS, and a nightly mirror of the object storage to a remote bucket that stops if the object count dropped by more than ten percent.

## Laptop and edge

- **Laptop.** Where I work and where every deployment starts. Secrets travel from it to the servers through pipes, never displayed. A small script switches forge access between the office network and the VPN.
- **VPN relay.** A rented virtual server, off by default, relaying a private WireGuard network between the forge, the laptop and a secondary site.
- **NAS.** Destination of every backup. The backup share is encrypted.

## Manual versus automated

| Manual (I run it) | Automated |
|---|---|
| Every install and `--apply` on every host | Nightly backups and the object-storage mirror |
| Channel creation and dispatcher reload | Daily re-index of the knowledge repositories |
| Weekly maintenance script | Daily unattended security updates, no automatic reboot |
| GitLab upgrades (runbook) | Firewall chains replayed at each container-engine start |
| Unlocking the worker machine after a reboot | Metrics scraping and alert routing to chat |
| Copying tools to the isolated subnet | Workshop image build on protected branches, then a guard canary |

## Known limits

- Known residual security risks are recorded, with the decision taken on each, in each machine's private documentation; they are not detailed in a public repository.
- No offsite copy of the backups except for the object storage; a secondary-site NAS is planned.
- The worker machine has no backup by design; it is rebuilt from its scripts.
- The second workshop runner on the GPU box ran its first job on 2026-12-09; most jobs so far ran on the worker machine.
