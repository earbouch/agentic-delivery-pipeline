# Lessons

State as of 2026-12. Each entry is a real incident, anonymized: the mistake, the rule it produced, and how that rule is enforced today. The enforcement line matters more than the rule: a rule that only lives in prose tends to fail again.

## 2026-09-08: a cursor hid memory

**Mistake.** The memory consolidation filtered the journal with a "last consolidated" date. Twelve entries dated before that cursor but never processed stayed invisible.

**Rule.** No cursor. A per-entry "consolidated" flag is the only source of truth; the pending list returns every unprocessed entry whatever its date, and marking happens in the same move as the commit.

**Enforced by** design: dedicated data gate tools for pending entries and for marking them.

## September to November 2026: a "sensor" that was only a sentence

**Mistake.** A typography rule was listed as a computational sensor in the control grid for about two months, while no script applied it.

**Rule.** Fix in a fixed order: design, then check, then prose. A grid that classifies controls without ordering them lets prose pass for a control. A defect that slips past the review twice moves to a computational check.

**Enforced by** a lint in `make check` and in CI.

## 2026-10-05: two sessions, one file

**Mistake.** One session rewrote a shared plan file entirely while another session's section was in it; it happened twice the same day. On 2026-12-07, two sessions sharing one clone switched branches under each other and the documentation diverged for three hours.

**Rule.** A file shared between sessions is append-only, sectioned per session and re-read before each write; one file per session is better. A session never switches branches in the main clone; it works in its own worktree.

**Enforced by** prose for now. The memory sweep classified it as a future check (a hook refusing full rewrites of shared files); that hook is not built.

## 2026-10-15: "read-only" is not read-only on a defended host

**Mistake.** An audit, announced as read-only, of a server I administer sent a few probe requests to it. The server's own intrusion defenses banned my address, including SSH.

**Rule.** An external probe on a defended host is an action, not a read. It needs the same explicit authorization as a change.

**Enforced by** prose, in the common rules every agent loads.

## 2026-11-05: a loop that counted instead of comparing

**Mistake.** A builder and critic loop stopped at its second round because a new finding appeared, introduced by the previous fix. Progress had been judged on the number of findings.

**Rule.** A bounded loop has three non-model guards: a hard budget of turns and time, a no-progress detector based on the identity of the open findings (not their count), and an approval gate typed by the kind of operation. The ceiling is held by code, not by the agent.

**Enforced by** the deterministic gate of the workshop.

## 2026-11-17 to 2026-12-07: a verdict is data, not a decision

**Mistake.** A small System 1 model announced as advisory scored 40 of 100 historical cases; another answered yes/no safety questions at chance level. Separately, a critic returned "pass" on a change whose database test suites had been skipped in its sandbox; the CI of the merge request then showed eight failures.

**Rule.** A model's judgment is an input consumed by a deterministic gate, never the authorization. Any System 1 model is evaluated on historical cases before use. A judge executes nothing and reads only results recorded by the control script; gates fail closed. For schema changes, the proof waits for the merge request CI.

**Enforced by** code: reserved statuses in the data gate, twelve checks before a merge made by command, chat actions accepted only as commands typed by me, never as a "yes" read by a model.

## 2026-10-07 and 2026-11-26: verbosity belongs in the artifact

**Mistake.** Each pipeline step repeated the whole ticket in the conversation, and refine questions arrived three to eight at a time.

**Rule.** Detail lives in the persistent artifact (ticket, knowledge file, journal). The conversation gets one status line per object and questions one at a time. In autonomous mode a session speaks only when a human action is ready or on a critical incident.

**Enforced by** prose, with the required justification: deciding that something is ready for a human is not mechanisable.

## 2026-12-07: the same collision twice

**Mistake.** Two parallel stories took the same database migration number. Both branches had green CI; the second merge broke the main branch and blocked every merge request of that repository. The same incident had happened four days earlier, and the prose rule written then had prevented nothing.

**Rule.** "A prose rule that fails a second time becomes a check": a CI job compares migration numbers with the main branch before merge. Until it exists, migration tickets are merged one at a time.

**Enforced by** a planned CI check, ticketed.

## Before 2026-11-17 and again on 2026-12-07: repositories outside my control are a publication surface

**Mistake.** Internal material was once prepared for a third party's public repository and removed before exposure. Later, a plan folder about to be pushed to a client-controlled forge had copied a ticket verbatim, including internal details; a security advisor agent caught it before the push.

**Rule.** A repository outside my control gets generic contributions only: no internal paths, client context or ticket references, neutral branch names, full diff audit before push.

**Enforced by** prose and a reviewing agent (the security advisor at blueprint time). The grep step before the first commit on an external forge is still to be written as a check. This repository was itself scanned against a list of forbidden terms over its whole history before publication.
