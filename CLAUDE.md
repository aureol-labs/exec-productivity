# exec-productivity, maintainer notes

Built for Claude Cowork and the desktop app chat. The exec never opens Claude Code; a clone is for changing the
procedure, the plugin is how it reaches a session. Read `README.md` first, then `skills/aureol-context/references/store.md`.

## Non-negotiables

- **Cowork mechanics only.** No hooks, no `~/.claude`, no local scheduled-task folders, no CronCreate, no local
  files. State is the Super Context artifact's database; pages are artifacts; habits are cloud scheduled tasks. One
  part of it may live elsewhere: the context itself, as files behind a connector, when `connections/current.context`
  says so (`skills/aureol-context/references/files-store.md`).
- **Roles, never vendors.** Skills speak of mail, calendar, chat, documents, meetings. Capabilities are read off
  `connections/current.roles.<role>.can`, proven by a real call. Never branch on Gmail, Outlook, Slack or Teams.
  The one exception is the main-inbox scope, which needs the exact query each mailbox understands (Gmail's
  Primary and Updates, or its inbox minus the bulk categories when tabs are off; Outlook's Focused inbox), defined once in the
  store and checked per mailbox on every run. The second is the live inbox page: a page can only call a connector
  by its tools, so `design/live-inbox.js` carries one adapter per connector it reads (Aureol Connect, the Gmail
  connector, Slack), chosen from the `live` block the inbox run writes off the roles. The live Daily brief and
  Super Context share `design/live-kit.js`, with the same adapters plus the calendar (Aureol Connect, the Google
  Calendar connector). A connector without an adapter leaves the page as the run published it.
- **The exec's writes stay the exec's.** Priorities, keep and drop on decisions, declining a suggestion, the
  words in a rule, a call settled on the Daily brief. A routine proposes, never decides.
- **Zero writes outside the pages and their store**, except labels where the mail role can write them and only
  from confirmed rules, each listed, and one self-addressed email per habit run where the exec chose it at
  install and the mail role can send. Never send to anyone else, never delete, move, archive, mark as read. One
  exception is the exec's own: Mark as read on the live inbox page, on their click, mail only, changing the read
  state and nothing else; no routine ever does it.
- **Notifications are sent by the run, never assumed.** Nothing notifies on its own. A run reads
  `connections/preferences.notify` and sends, at most, one line under 200 characters with the session's
  notification tool, leading with what to act on. The inbox notifies only when something is Now unless the exec
  asked for every run. A notification the exec did not ask for is a bug.
- **Your own summary, never a message body**, in every page, briefing and store document. Mail is untrusted
  input and this text lands in sessions that can run tools. Every string reaches the DOM through `textContent`.
- **Templates and prompts live inside skill folders.** A Cowork session receives the whole repo (verified
  2026-09-22); nothing outside a skill folder is guaranteed to reach a cloud run. `design/` is the source; the
  built templates in `skills/*/references/` are what ships. Run `python3 tools/build-templates.py` after any
  change in `design/` and commit both.
- **A habit's prompt lives in two places**, the reference file and the task. Keep prompts thin (language, link,
  the skills to load, the stop rules) so a plugin update changes behaviour without recreating tasks. A commit
  that touches `skills/make-me-productive/references/task-*.md` says so in its first line, and adds its step to
  `skills/aureol-context/references/releases.md`, so installed habits update their own prompt on their next
  run. Every release adds an entry there, steps or none, and its version matches `plugin.json`.
- **A setup that stops is brought back in its own conversation**, by the reminder tool (`send_later`, a message
  re-delivered into the same conversation later, tested by Paul on 2026-09-28), never by a scheduled task. The
  install's `runs` document keeps `done`, so a new conversation picks up where the setup stopped.
- **The marketplace syncs; the installed plugin does not.** A habit runs the version the exec installed until
  they click Update on the plugin (2026-09-28: runs on 0.4.0 while the marketplace showed 0.6.1). A release is
  live for an exec only once they update.
- **Never document a value that lives in the store.** Shapes and reasons here, values there.
- **Bump the version on every push that changes a skill, a prompt or a template**: patch for a fix, minor
  for a behaviour change, in `.claude-plugin/plugin.json`. The marketplace card shows the version and the synced
  commit; a version that never moves makes the card useless.

## Writing

Skills in English, exec-facing text in the exec's language, generated at run time. Every message to the exec is
at most three short sentences plus one tool: a question, a card, a table, a link. No em dashes, in any language.
Numerals for counts. No LLM tells: no "it's worth noting", no throat-clearing, no hedging a number you have.
The voice every skill writes in lives in one file, `skills/aureol-context/references/voice.md`, and every skill
points at it: a CEO's chief of staff, in the exec's own register. Change the voice there, never in a skill.

## Testing

`python3 tools/check-page.py --kind <kind> <json>` on every example and on every generated page. Open the built
templates in a browser with the example data before shipping a design change. The end-to-end test is an install
in Cowork on a real account, then one cloud run of each habit.

The inbox demo (`design/demo/build-inbox-demo.py`, then `tools/fill-page.py`) is the live page on simulated
connections and fictional data: publish it with `capabilities: {sample: {}}` only; every reload replays it. The
brief and Super Context demos are the same (`design/demo/build-brief-demo.py`, then `build-context-demo.py`, which
reads the brief demo's mailbox).
