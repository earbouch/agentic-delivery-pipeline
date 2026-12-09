# Numbers

The README's wins and failures are drawn from this page. All figures were read on 2026-12-09 from the system's own database (read-only queries under my account) or counted in its repositories. Each comes with its period and its sample size. Client work appears only in aggregate.

## Delivery

| Figure | Value | Period, sample |
|---|---|---|
| Tickets recorded | 1,799 | Since 2025-11-21 (history imported from the previous tracker), all types |
| Tickets closed as done | 930 | Same period |
| Tickets closed as done in 2026 | 910 | 2026-01-01 to 2026-12-09 |
| of which for external clients | 617, for 4 clients | Same period; the other 293 are internal |
| Tickets closed as done since 2026-09-01 | 458 | 2026-09-01 to 2026-12-09 |
| Tickets closed as done since 2026-11-01 | 304 | 2026-11-01 to 2026-12-09 |
| Stories (groups of tickets with a shared goal) | 35 | All time |

"Tickets" covers every kind of work (code, documentation, operations, actions) and every way of doing it; the workshop section covers only code jobs since the workshop went live on 2026-11-21.

## The workshop (code jobs)

| Figure | Value | Period, sample |
|---|---|---|
| Code jobs run | 144, on 103 distinct tickets | 2026-11-21 to 2026-12-09 |
| Job outcome: passed the gate | 86 of 144 | Same |
| Job outcome: escalated to me by the gate | 27 of 144 | Same |
| Job outcome: technical error | 30 of 144 | Same; 1 job has no recorded outcome |
| Start requests from my laptop session | 127: 101 started, 26 refused with a typed reason | 2026-11-26 to 2026-12-09 |
| First-pass rate, feature tickets closed in December | 54 of 74 (73 %), 95 % Wilson interval 62 % to 82 % | 2026-12-01 to 2026-12-09 |
| First-pass rate, feature tickets closed in November | 8 of 12 (67 %), 95 % Wilson interval 39 % to 86 % | 2026-11-21 (first job) to 2026-11-30 |

"Feature" is the ticket type for a new capability (other types: bug, documentation, maintenance). "First pass" means a ticket delivered through the workshop and closed after a single job that passed the gate (several rounds inside that job are allowed; a re-run caused only by a technical error is ignored), with no manual return to work and no reopening. A looser count gives 65 of 74 in December: 11 more tickets had a single job that did not pass (6 escalated, 5 ended in a technical error) and were completed outside the workshop. The November sample is small; the interval says so.

Why 86 passing jobs out of 144 but 54 of 74 first-pass tickets: jobs are counted per run, including re-runs after technical errors and escalations; the first-pass rate is counted per ticket closed. It only covers tickets that were closed, so tickets still open are not in it.

## Human control

| Figure | Value | Period, sample |
|---|---|---|
| Tickets moved to done or cancelled | 318 | 2026-11-19 (start of the status audit) to 2026-12-09 |
| of which by me | 318 | Same; 0 with an agent's own credentials |
| of which by the dispatcher on behalf of a chat command I typed | 30: 13 merge, 15 done, 2 cancel | Same period (first on 2026-11-22, last on 2026-12-04) |

The remaining 288 were set from my interactive sessions: an AI session acting under my identity behind permission prompts, including autonomous sessions I authorized.

## Agents and runs

| Figure | Value | Source |
|---|---|---|
| Personas | 10 (8 business, 2 personal) | Agent plugins |
| Worker definitions | 14 | Agent plugin |
| Meta agent | 1 (the architect) | Specification repository |
| Agent turns run by the conversation service | 232, by 9 distinct agents | 2026-11-19 to 2026-12-09 |
| Scheduled runs (meeting pipeline, review follow-ups, sweeps) | 2,662 | Since 2026-09-16 |
| Journal entries | 533 | Since 2025-11-29 |

## Data and knowledge

| Figure | Value | Source |
|---|---|---|
| Confidentiality levels | 4 | Central configuration file |
| Database migrations | 43 | Runtime repository, main branch of 2026-12-08 |
| Migrations that touch row-level security | 20 | Same |
| Chat channels with a subject file | 21 | Knowledge repositories |
| Indexed knowledge documents | 357, cut into 1,828 chunks | Knowledge index, 2026-12-09 |
| Knowledge search: right source ranked first | 26 of 30 test questions as keyword queries (20 of 30 as whole questions) | Evaluation of 2026-11-19 |

## What these numbers do not say

- They do not measure code quality in production or client satisfaction; they measure flow and control.
- A ticket is not a unit of effort: tickets range from a one-line fix to a multi-hour change.
- Token cost is not published.
