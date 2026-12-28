# Releases

What an installed assistant does when the plugin moves on. Skills, templates and this file reach every run on
their own. A scheduled task keeps the prompt it was created with, and a page keeps its last publish until its
next run, so a release that changes either says here what each habit does about it.

Every habit reads this file before anything else in its run. The newest entry is the plugin's version. When it
is newer than the `version` on this task's last `runs` document, or that document has none, the steps of every
newer entry that name this task are owed, oldest first. A run follows each owed step's new behaviour at once. A
step that edits a task (its prompt, its name, its schedule) needs a task tool, which a scheduled run in the
cloud does not have: the run writes it in its `note` and carries on, and `exec-productivity-help` does it in the
exec's next session. The run writes the newest version in its `runs` document. Never tell the exec about a step;
the pages show what changed.

Tasks are named as the store names them: `morning`, `inbox`, `review`. Placeholders in a reference prompt are
filled from the store: `{{LANGUAGE}}`, `{{FIRST_NAME}}` and `{{TIMEZONE}}` from `connections/preferences`,
`{{CONTEXT_URL}}` from `connections/current.pages.context`, `{{RUN_TIME}}` from the habit's times in
`connections/preferences`.

## 0.18.0

- Super Context can live as files behind the exec's own connector, for an exec whose `connections/current` holds
  a `context` block (`files-store.md`). Nobody else sees a change, and no habit has a step to run.

## 0.17.6

- `inbox`: the page's `live` block carries `me`: `{first_name, booking}` from `connections/preferences`
  (`first_name`, `booking_link`). A reply drafted on the page signs with the first name and, when it proposes a
  meeting or answers a request for one, gives the exec's booking link as written. `booking_link` is new in
  preferences, `null` until the exec gives one through `exec-productivity-help`.

## 0.17.5

- On the inbox page, « Reply with Claude » knows who the exec is: the draft prompt names them and their linked
  addresses, marks their own messages, and keeps who each message went to. In a thread with several people it
  answers each one who wrote since the exec's last message, by first name, in one reply, and (on Aureol Connect)
  the draft goes to all of them. It used to take a co-recipient for the exec. The Gmail connector's thread carries
  no recipients, so its reply still goes to the last sender.

## 0.17.4

- On the Daily brief page, picking an option settles the call and nothing more: no message is drafted on its own.
  A call is often the exec's alone, with nobody waiting for the answer. "Write to X" (or "Draft a message" when
  the brief names nobody) drafts it on the exec's click, as it already did when a settled call was opened again.

## 0.17.3

- Install recommends Sonnet 5.5 on Claude Pro and Opus 5.5 on Max, instead of Opus 5.5 for everyone: Sonnet spares
  Pro's usage limit. The habits are created on the model the exec picked, kept in `connections/preferences.model`.
  Installed habits keep their model; nothing to do.

## 0.17.2

- On the inbox page, each mailbox tag has its own colour, from the inks of the label palette, drawn as outline and
  type so it never reads as a label. The colour follows the account's alias, the next free one on a clash. The page
  learns every linked account from its label list, so a mailbox with no recent mail does not shift the others.

## 0.17.1

- On the inbox page, "show all" on the other unread stays open once clicked: Mark as read, Undo or a new mail
  redrew the page and folded the list back to three lines.
- On the inbox page, a mail line says which mailbox it sits in when the page reads more than one (Aureol Connect
  with several accounts): a small tag beside the time, the last word of the account's alias (`personal-perso` is
  PERSO), the whole alias when two accounts would share it. Queue lines, the rest, the labels and the lines handled
  since the sort. One mailbox, no tag.

## 0.17.0

- `morning`, `inbox`, `review`: the main inbox now includes Gmail's Updates tab (the store, `mail_scope`): receipts,
  renewals, trials ending, security alerts and bounces are read, counted and ranked like the rest of the main
  inbox. Promotions, Social and Forums stay out. The probe still decides the form on Primary alone. Nothing to ask
  the exec.
- On the inbox page, a queue line whose thread the page's reads do not return is checked on its own labels: read,
  archived, or still waiting; never assumed archived.

## 0.16.2

- No task step. Mark as read on the inbox page waits 3 s with Undo instead of 5.

## 0.16.1

- `inbox`: a bounce is mail like any other (aureol-inbox rule 4): a line while unread, wherever the mailbox filed it,
  keyed by its thread; once read it leaves. No queue line carries `read: true`, and check-page refuses one. On the
  page, bounces are read on their own, so a bounce line folds as read instead of archived.

## 0.16.0

- `morning`: Super Context is live. The context pass writes `generated`, `live` and, on each topic with threads,
  `live.threads` and `live.waiting` when the exec waits on someone (aureol-context section 4), and publishes with
  `sample` and the mail tools beside `db`. On the page a topic opens on where it stands, a topic waiting on someone
  offers a follow-up drafted in its thread, and a topic whose thread moved since the run says who wrote. A priority
  whose outcome looks done closes in one click.
- `morning`: the brief run writes `attendees` on each block of the strip; a meeting opens on a summary of the
  exec's recent exchanges with the people in it.

## 0.15.0

- `morning`: the brief run writes `live.event_id` on every block of the strip (and `event_id` on each meeting of a
  double booking), and `draft: true` with `to` on a job that is a message to write; it declares `calendar_list_events`
  (Aureol Connect) or `list_events` (Google Calendar) and `slack_search_public_and_private` (aureol-brief section 3).
  On the page the day stays current: a clock on the strip, what has gone by dimmed, meetings added, moved or
  cancelled since the run redrawn, a line the exec answered since the run greyed, and a job that is a message
  drafted by Claude.

## 0.14.0

- `morning`: the Daily brief is live. The brief run writes `generated`, `live` and, on each call, `context`, `to` and
  `live` (aureol-brief section 3), and publishes with `sample` and the `mcp` servers beside `db`. On the page a call
  opens on its options as the sources state them; the exec settles it and Claude drafts the message that acts it.
- `morning`: before judging, read `decided` from the brief page's store and log each settled call as a kept decision
  (aureol-context section 2); the brief never proposes it again.

## 0.13.5

- No task step. A line of the rest or of a label opens its panel only, no longer the mailbox as well; Open in the
  panel leads to the message.

## 0.13.4

- `inbox`: the queue is unread only (aureol-inbox rule 4): a thread the exec has read leaves it, whoever is waiting.
  A bounce stays the exception. On the page, a line whose mail is read folds as read, read before the sort or after.

## 0.13.3

- `inbox`: the next run publishes the Priority inbox even when nothing arrived since the last run, so a page on Aureol
  Connect gets `live.mail.read` and the `gmail_mark_read` tool: Mark as read now works there too.

## 0.13.2

- No task step. A thread's summary names a question to settle only when the thread asks the exec to choose or approve;
  a request for information is summed up, never turned into a decision. One entry per person. Summaries are redone once.

## 0.13.1

- No task step. Raising a line reads « Prioriser » / "Prioritise": « Plus prioritaire » could be read as « no longer a priority ».

## 0.13.0

- `inbox`: before ranking, read `priority` from the inbox page's store and respect it (aureol-inbox rule 5): a
  thread marked down stays out of the queue until a newer message; a thread marked up joins it while unread.
- The inbox page has no Drop any more: a line leaves when it is read. On a queue line, Lower priority sends it to
  the rest; on a line of the rest or of a label, Prioritise (in its actions, or the arrow on hover) brings it
  into the queue. Dismissals written before still hold.

## 0.12.8

- No task step. On the inbox page, a line handled since the sort (answered, read, archived, dropped) leaves its tier for one
  quiet fold under the queue, "N handled since the sort"; the next sort clears it.

## 0.12.7

- No task step. The inbox demo on Outlook speaks of categories, not labels.

## 0.12.6

- No task step. The inbox demo has a quiet switch at the bottom: Slack or Teams, Gmail or Outlook. Real pages are unchanged.

## 0.12.5

- No task step. On the inbox page, Sum up the thread and Reply with Claude are the strong buttons.

## 0.12.4

- No task step. The inbox page sums up a thread on the quick model; sorting and drafting stay on default.

## 0.12.3

- No task step. The Claude button that copies a briefing reads "Think it through with Claude" (« Réfléchir avec
  Claude »), on every page; Prepare and Decide keep theirs.

## 0.12.2

- No task step. Mark as read waits 5 seconds in place with Undo before anything reaches the mailbox; the toast is gone.

## 0.12.1

- No task step. Mark as read has a tooltip on its check, and a short toast once done.

## 0.12.0

- `inbox`: the next run publishes the Priority inbox even when nothing arrived since the last run, so the page gets
  `live.mail.read` and the `unlabel_thread` tool where the mail connection is the Gmail connector.
- On the inbox page, a line of the rest or of a label opens under itself the same actions as a queue line: sum up,
  reply, mark as read, open. Mark as read is the exec's own click, mail only, on the Gmail connector; a check on
  hover does it too.

## 0.11.6

- No task step. On the inbox page, a line's actions sit on their own line as light buttons; its sources stay links.

## 0.11.5

- No task step. Under a thread's summary, Reply with Claude comes first, then the link to the thread.

## 0.11.4

- No task step. On the French inbox page, a thread is an « échange »: « Résumer l’échange ».

## 0.11.3

- No task step. The inbox page has a demo mode, for showing it without any connection: `design/demo/`.

## 0.11.2

- No task step. The live inbox's banner carries a refresh arrow: it reads the inboxes again and sorts what is new.

## 0.11.1

- No task step. When the live inbox's sort fails, its banner says why and offers to try again.

## 0.11.0

- `inbox`: the next run publishes the Priority inbox even when nothing arrived since the last run, so the page
  moves to the live template: the `live` block, `generated`, `seen`, and `kind` and `live` on every line, as the
  inbox skill's section 5 says, published with the capabilities it lists. No task prompt changes.
- The page itself now reads mail and chat when the exec opens it in Claude, sorts what arrived since the run,
  files under the exec's rules, and summarises a thread or drafts a reply on request. It asks the exec once to
  use their connections and Claude. Where the mail connection is one it cannot read, it is the page the run
  published. The pre-0.11.0 inbox is kept in `archive/inbox-static-0.10.0/`.

## 0.10.0

- No task step: the skills and the store carry it. Install proposes three fixed labels, Read later, Receipts
  ("Factures" in French) and To archive, and four work labels. Receipts files invoices, payment receipts, order
  and delivery confirmations; anything carrying an amount, an order reference or an attachment never goes to
  To archive. Installs already done keep their rules, in the exec's words; `exec-productivity-help` adds
  Receipts on the exec's word.

## 0.9.1

- No task step: the skills and the store carry it. Each mailbox's main inbox is checked on every run: Gmail's
  Primary while it returns mail, else the inbox without Promotions, Social, Updates and Forums (Gmail with tabs
  turned off has an empty Primary); Outlook's Focused inbox, else the inbox without Other. The form per mailbox
  is kept in `connections/current.roles.mail.main`.

## 0.9.0

- No task step. Install reads the exec's rhythm (first meeting, mail peaks, end of day) and sets the three
  habits' times from it, defaults when there is not enough to read; installs already done keep their times.
  Install also proposes up to five key people, whom the inbox never cuts when the page is full, and asks one
  question, a task to take off the exec's hands, recorded as an ask the review ranks first. Without
  `key_people` the inbox behaves as before.

## 0.8.0

- No task step. A new skill, `exec-productivity-update`, does the update: the plugin's own card (Manage, then
  Update), then the habits and pages brought up to date; help hands over to it. The Daily brief's footer says
  when a newer version is published, where the morning run can read the published manifest.
- No task step: the pages pick it up on their next publish. The Claude button says what it does: Prepare with
  Claude on a meeting, Decide with Claude on a call, Continue with Claude elsewhere. Every briefing hands over
  what the pages found as a starting point, never the frame; a meeting's asks Claude to look with fresh eyes
  and ends asking where to go deeper.

## 0.7.0

- **morning**: update this task's prompt to `task-morning.md`, filled as above, keeping what the exec added to
  it (help's rule): step 3's labels are no longer undone by a "label nothing" further down, and the brief goes by
  email where `notify.brief` lists `email`.
- No step for **inbox** or **review**. The install now picks up a setup that stopped, reminds the exec in the
  same conversation, and asks one question more, the brief by email: none of it touches a running setup.
- **review**: no step, the skill carries it. Before proposing, the review takes stock of what the exec already
  has (every scheduled task, their skills and plugins) and never proposes what is in place; it writes the stock
  to `connections/in_place` when it can list the tasks, and holds a routine or a skill as `found` while no stock
  exists.

## 0.6.2

- No task step: the skills and the checker carry it. A notice only for a channel not read, two at most; a `sub`
  of twenty words at most; twelve inbox lines at most; a bounce is a line.

## 0.6.1

- **morning**, **inbox**: update this task's prompt to its reference file, `task-morning.md` or `task-inbox.md`,
  filled as above. Installs from before 0.2.4 lack the clock check.
- **review**: a task still named `Aureol weekly`, on Fridays, becomes `Aureol review`, weekdays at
  `connections/preferences.review` (17:30 by default), with the 0.6.0 prompt.

## 0.6.0

- **review**: update this task's own prompt to `skills/make-me-productive/references/task-review.md`, filled
  as above, with the session's task tool. This run already follows that prompt, whatever prompt it started
  with: each use case with its prompt, what to attach and the connections.
