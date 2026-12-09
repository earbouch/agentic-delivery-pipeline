# Ticket pipeline

State as of 2026-12. In service since November 2026 for code tickets: first job triggered from chat on 2026-11-21, first merge by chat command on 2026-11-22.

## Statuses and who moves them

`To refine` → `To start` → `Ongoing` → `In review` → `Done` or `Cancelled`.

Agents move a ticket up to `In review`. `Done` and `Cancelled` are reserved for me: the data gate rejects them from any caller that is not a human session, and the dispatcher may write them only on behalf of a command I typed, which the audit trail records as such. Since the audit started on 2026-11-19, 318 tickets reached one of these two statuses, all 318 by me: 30 by the dispatcher on behalf of a chat command I typed, 288 from my interactive session, an AI session acting under my identity behind permission prompts (sometimes in an autonomous mode I authorized). None used an agent's own credentials.

## The sequence

First the refine and the start, in the chat thread:

```mermaid
sequenceDiagram
    autonumber
    actor O as Owner
    participant D as Chat thread + dispatcher
    participant A as Channel agent
    participant DG as Data gate
    O->>D: /refine
    D->>DG: create or read the ticket, link the thread
    D-->>O: advice of kev, the System 1 model (priority, machine, class)
    D->>A: start a refine run
    A->>O: one question at a time
    A->>DG: deliverable, done criteria, scenarios, owner, network access
    O->>A: explicit agreement
    A->>DG: status To start, definition frozen
    O->>D: /go
    D->>DG: read the ticket under the channel ceiling, run the checks, status Ongoing
```

Then the job, the merge request and the merge on command:

```mermaid
sequenceDiagram
    autonumber
    actor O as Owner
    participant D as Chat thread + dispatcher
    participant G as GitLab
    participant J as Workshop job
    participant DG as Data gate
    D->>G: trigger the job with the frozen ticket and its network list
    G->>J: fresh container
    loop at most 3 rounds
        J->>J: builder writes code and tests
        J->>J: make check, read-only critic, security inspector if triggered
        J->>J: deterministic gate: deliver, rework or escalate
    end
    J->>G: push the branch, open the merge request (never merge)
    D->>G: read the job report
    D-->>O: report in the thread, status In review
    O->>D: /merge
    D->>G: 12 ordered checks, then merge with a dedicated account
    D->>DG: status Done on behalf of the owner
    D-->>O: merge report
```

## Refine: the Definition of Ready

I write only the prompt and the context. The agent proposes the rest, and I validate it:

- the deliverable and a list of done criteria, each verifiable in one action;
- a table of end-to-end scenarios (`id | scenario | validation criterion | runnable by an agent?`). This table is the frozen target of the code path: the builder writes one test per scenario, the critic checks the coverage, the review lists only these;
- owner, project or client, ticket type, a priority score;
- for code: the target repository, the execution machine, and the network access the job will need (package indexes, external forge). A ticket whose network list misses what its own test command downloads fails in seconds, which is why the list is decided here.

In a chat thread one agent drafts and asks one question per message. In my laptop session, a designer agent drafts and, on structuring tickets, a challenger agent contests it before I see it. When the ticket enters `To start`, a database trigger copies its definition into a frozen column; the job receives that frozen copy, not the live one.

## Start

`/go` accepts only a ticket in `To start` and refuses, in a fixed order: no execution machine, a manual ticket, a machine without workshop, a ticket more confidential than the workshop allows, workshop offline, no repository, network access unknown or without the forge entry. A refusal is a typed reason in the thread, not a conversation.

My laptop session can ask for the same job (a "delegated start"). It only writes a request in the database; the dispatcher replays it as a `/go` of mine through the same code, with the same refusals, under a daily cap. The permission prompt in my session is the human gesture: this call is never pre-approved.

## Execution in the workshop

One job per ticket, in a fresh container (see [worker isolation](worker-isolation.md)):

1. Clone the repository with a token that is then removed from the remote, create the ticket's worktree and branch.
2. **Builder** (a coding agent) implements the change and its tests and commits.
3. **Sensors**: the repository's own `make check`, run by the driver, not by an agent.
4. The driver records the reviewed commit and gives the **critic** a verified copy of it. The critic is read-only and answers with a structured verdict (`pass`, `rework`, `escalate`, plus findings with a severity). When the diff touches authentication, network, secrets, subprocesses or permissions, a **security inspector** reviews as well; the most severe verdict wins.
5. The **gate**, plain code, decides: unreadable verdict means escalate; `pass` with no blocking or must-fix finding and green sensors means deliver; otherwise another round, three at most; a reviewer's `escalate` stops the loop at once. A round that does not fix the previous findings (compared by identity, not by count) stops the loop and escalates to me.
6. The job pushes the reviewed commit and opens a merge request. It never merges. Its report (decision, rounds, timings, token usage) is read back by the dispatcher.

## Merge on human command

`/merge` is deterministic code, no model, and stops at the first failing check:

1. the last job left a report;
2. its decision is `pass`;
3. on an external forge, the expected author of the merge request is configured;
4. on an external forge, a merge token is configured;
5. the forge is readable;
6. the merge request is open;
7. it was opened by the workshop account, from the assigned branch, into the expected base;
8. its last commit is exactly the reviewed commit;
9. on repositories that require CI, it contains the current head of the base branch (the CI of a branch head is not the CI of the merge result);
10. the forge says it is mergeable;
11. on those repositories, at least one pipeline exists;
12. CI is green.

Then a dedicated merge account merges the reviewed commit, deletes the branch, and the ticket goes to `Done` on my behalf. `/rework <motive>` starts a new job on the same branch instead; `/cancel` stops everything.

## Why it is built this way

- **The model writes, code decides.** Every authorization (start, deliver, merge, close) is a deterministic check or a human command. A verdict is an input to a gate, never a permission.
- **Bounded loops.** Three rounds, a time budget per session and per job, and a no-progress rule based on which findings remain, because a loop judged on the number of findings stopped once on a defect introduced by its own previous fix.
- **Proof before diff.** A review starts from the output of the test contract on the delivered branch, then the end-to-end scenarios; the diff is supporting material.

## Known limits

- **Not every merge used `/merge`.** During autonomous sessions that I had authorized, my laptop session merged some reviewed merge requests directly on the forge and closed their tickets under my identity. The twelve checks only apply to merges made by command.
- **Delivery whatever the decision.** The job opens the merge request even after `rework` or `escalate`; only `/merge` enforces `pass`.
- **What the job cannot prove.** Suites that need a database, a pinned runtime version or hosts outside the allow-list cannot run inside the job; I replay them in my session and attach the result.
- **Medium tickets can exceed the 90-minute job.** The working rule is one object per job.
- **The next pipeline.** A five-stage version (blueprint, approval by `/go`, execution in slices with a conformity check, test sheet, plus a blocked state) is built in parts, but the dispatcher does not route to it yet. The autopilot that could close the child tickets of a story (a group of tickets with a shared goal) on a deterministic criterion has been suspended since 2026-11-26.
