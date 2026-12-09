# Documentation and search

State as of 2026-12. In service: the knowledge index is rebuilt every night and searched by agents through the data gate; the lints run before every push of the method repositories.

## Three layers, one place per fact

| Layer | Where | What it holds | How it changes |
|---|---|---|---|
| Method | The agents repository | How agents reason: skills, protocols, rules, manifests, guards | Commits, reviewed |
| Knowledge | Markdown repositories | Facts about the world, dated or attached to an entity | Commits by the fact's owner |
| Data | Postgres behind the data gate | Facts that accumulate: tickets, journal, runs, meetings, metrics | Tool calls, audited |

The routing rule is simple: if it would be true for another client and describes how to do something, it is method; if it must survive the deletion of an agent, it is knowledge; if it accumulates, it is data. The system's own specification sits apart and is never read by a running agent.

## Document lifecycle

Shared reference documents (vision, mission, objectives, non-negotiables, and the method documents themselves) follow one convention:

- exactly one owner agent and one lifecycle command per document, declared in the document header with its last revision date;
- the owner reads, gathers inputs, proposes a diff and waits for my validation, archives the outgoing version, rewrites, and writes a journal entry;
- rules never point to a line or a value, only to a **stable anchor** declared in the target document; a lifecycle command never renames or deletes an anchor without raising it first.

Every knowledge file carries a stable identifier (it never changes, even when the file moves) and a confidentiality class.

## Lints instead of good intentions

- **Docs lint** on the method repositories: no long dash and no emoji, every backticked path resolves on disk, every cited anchor is declared exactly once, every method document carries its owner, lifecycle command and revision date, every folder index lists all its documents.
- **Knowledge lint** on the knowledge repositories: identifier and class present and never below the folder floor, no undocumented root folder, no empty file, every relative link resolves.

Both run in `make check`, the single gate before a push.

## Full-text search

```mermaid
sequenceDiagram
    autonumber
    participant T as Nightly timer
    participant I as Indexer (own role)
    participant A as Agent
    participant DG as Data gate
    participant PG as Postgres
    T->>I: pull main of each knowledge repository
    I->>I: skip secret-like names, re-extract only changed files
    I->>PG: chunks with class = max(folder floor, header)
    A->>DG: knowledge_search("a few keywords")
    DG->>DG: check the agent's data family and ceiling
    DG->>PG: query under the agent's role
    PG-->>DG: best chunk per document, rows above the ceiling filtered
    DG-->>A: paths and snippets
    A->>DG: knowledge_read(path)
    DG-->>A: the document, page by page (above the ceiling: answered as missing)
```

- The indexer compares path, size, date and checksum, re-extracts only what changed, drops deleted files, never opens files whose name looks like a secret, and never logs content. It runs under its own role, limited to the two knowledge tables, without any bypass of the security policy.
- Documents are cut into chunks of about 1,500 characters with overlap. Search is lexical (French full text, accents ignored): documents containing all the words first, then some of them, with a bonus for words in the title and path, one result per document with a snippet.
- I measured it before relying on it: 30 questions with the expected source fixed in advance; typed as keyword queries, the right source ranks first for 26 of 30 (19 of 30 with the previous rule); typed as whole questions, 20 of 30. Agents are told to search with keywords.

There is no vector retrieval: a versioned corpus searched by a rule I can explain was enough once measured.

## Memory in four layers

Each agent declares its memory in a manifest:

1. **Doctrine**: its skill, frozen.
2. **Semantic**: its method documents, rewritten by commit to reflect the current state.
3. **Episodic**: a shared journal table in Postgres, append-only, queried by agent, project or full text, never loaded whole.
4. **State**: derived from the data (inbox, pending items), never stored as a cursor.

A consolidation pass distils journal entries into the semantic documents and marks the entries in the same move. Financial facts are never distilled into a repository.

## Known limits

- The index lags the main branch by up to a day.
- The personal knowledge repository is not indexed yet.
- The business consolidation pass has not run in its current database form; the architect's own consolidation has run (last sweep on 2026-11-26).
