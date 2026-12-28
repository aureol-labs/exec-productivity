# The files store

Some execs keep their Super Context as files, behind a connector, instead of documents in the Super Context
artifact's database. `connections/current.context` says so; without that block, or with any other `store`, nothing in
this file applies and `store.md` is the whole contract.

```json
{ "context": { "store": "files", "tool": "Company Context", "page": "https://context.example.com", "since": "2026-10-05" } }
```

`tool` is the connector's name, `page` the address where the exec reads and edits the files, `since` the day they
moved. The exec's session writes the block on their word, the day of the move; no run ever writes or drops it, and a
probe that rewrites `connections/current` keeps it.

## What lives where

| In the files | Still in the artifact's database |
|---|---|
| priorities, topics, people, entities, decisions, `context/summary` | `connections`, `rules`, `asks`, `suggestions`, `runs`, and each page's own store |

Read `priorities`, `topics`, `people`, `entities`, `decisions` or `context/summary` in any skill as the files below.
The documents of those names in the database are the state on the day of the move: never read them, never write them,
even when the connector does not answer. Two copies that both move is the one failure nobody can repair.

`{{CONTEXT_URL}}` and `connections/current.pages.context` still name the artifact, for its database. A link the exec
can click (a page's `links.context`, a run's last lines) is `context.page`.

## The connector

Four tools, found by name in the session (search for them when they are not listed): `context_read`,
`context_search`, `context_write`, `context_archive`. The probe is one `context_read` with no path. Their
descriptions hold the shape of each file and its limits, and win over this page where the two differ.

| In `store.md` | File | Where each field goes |
|---|---|---|
| `context/summary` | `index.md` | read first, built by the store, never written |
| `priorities` | `priorities.md` | one section per priority, in order; its title is `short` |
| `topics/<id>` | `projects/<slug>.md` | `serves`: `Serves:`, the priority's short name. `aka`: `Also known as:`. `state` and `read`: `## Status`, two sentences. `next`: `## Next`, dated. What is waited for or unsettled: `## Open`. `so_far`: `## Log`, dated, the last ten |
| `people/<id>` | `people/<slug>.md` | `role`: `Role:`. `who` and `with`: `Organization:` and `Projects:`, by slug. `state`, `cares_about`: `## Now` |
| `entities/<id>` | `organizations/<slug>.md` | `relationship`: `Relationship:`. The rest as for a person |
| `decisions` | `decisions.md` | `proposed` under `## Proposed`, `kept` under `## Kept`: `- <the day it was taken>: <what>, against <what>` |

`last_from_you`, `gesture`, `briefing`, `on_page` and `closed_reason` have no place in the files: work them out from the
read when a page needs one, and store them nowhere. A `ref` in `preferences.key_people` is the file's slug.

## Writing

1. **Rewrite, never add.** A write replaces the whole file with where things stand today, in English whatever
   `preferences.language` says. What no longer matters is left out; the store keeps what leaves.
2. **Only what the read changed.** Write a file when the run read something new about it, or when its `review_by`
   has passed and the run read something that shows it still holds. `read_from` names that source and its date. A
   file nothing was read about stays as it is, review date passed or not: a new date without a source is a lie.
3. **A project is a thread of work with several steps ahead and someone else in it.** One thing to do is a task and
   has no file. The morning pass alone creates one, once the work is agreed or under way; the inbox never does.
4. **A person or an organization has a file only while a live project needs it**, and never from a transcript alone.
   No remark on someone, their health or their pay, in any file.
5. **Over is over.** A project settled, signed, cancelled or past: write the last fact in its log, then
   `context_archive` with the reason. What goes quiet archives itself; do not do it for the store.
6. **The exec's own files.** `priorities.md` and the Kept decisions are theirs, and a run never passes the flag that says they
   asked. A call settled on the Daily brief goes under Proposed like any other, dated the day they settled it, and
   the `decided` document gets `logged: "proposed"`. In a conversation where the exec asks for the change, pass the flag.
7. **Versions.** Every write to a file that exists carries the version read. A refusal says what to change: read the file
   again, fix it, write once more; refused twice, leave it and say so in the run's `note`.

## Each skill

- **aureol-context, morning pass.** Read `index.md`, then every live file (`projects/`, `people/`,
  `organizations/`), `priorities.md` and `decisions.md`. Judge as the skill says, write by the rules above, up to 20
  files in a call. Then stop: section 4's page is not rendered or published, because the exec reads the files where they
  are. Its web lookups serve `Role:` and `Relationship:` only.
- **aureol-context, render mode.** Nothing to do.
- **aureol-brief.** Priorities in their order, roles and project names from the files; a job or a decision keeps the
  name its project has there. It writes nothing in the files.
- **aureol-inbox, section 4.** On the projects this run's lines touched: the new fact in the log with its date, the
  status when it changed, in one rewrite per file. A decision found with what it was decided against goes under
  Proposed. Nothing else, and no page. The page's `lens` is built from `index.md` and `priorities.md`.
- **aureol-review.** Projects, people and organizations are read from the files. `suggestions` are written as before,
  but no page shows them: the run's message carries each one whole, and its notification ends without a link. The exec
  declines one by saying so in that conversation.
- **exec-productivity-help.** "The page is wrong about X", "Change my priorities" and "Reopen a closed topic" are a
  rewrite of the file, on the exec's word; writing an archived file brings it back. "What do you know" is `index.md`
  and the link in `context.page`.

A task's prompt that says to republish the Super Context page speaks of the other store: with files, that step is
done once they are written.

## When the connector does not answer

The run goes on without the files: the brief and the inbox rank from what they read that day, and carry one line in
`notices`. Nothing is written anywhere in their place. The `runs` document lists `context` under `failed`, and the
next morning pass reads from the last one that did not, so nothing is lost.
