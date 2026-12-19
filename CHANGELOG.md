# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.35.0] - 2026-12-19

### Added

- `linear tasks --json` gives each issue its creator (`creator { name avatarUrl }`)
  and the delegate's profile picture (`delegate.avatarUrl`); `linear tasks <ID> --json`
  carries `creator` too, so a client can draw who filed an issue and the agent
  working it without a `linear users` read.

## [0.34.0] - 2026-11-03

### Fixed

- A milestone whose target date has passed takes no new issues. `create`'s
  default milestone was the project's earliest one still under 100%, so with an
  overdue milestone left open every new issue landed in it; the default now skips
  milestones whose date has passed. `create --milestone`, `update --milestone`
  and `goals --milestone` refuse a passed milestone, list the ones still open, and
  name `linear milestones set-target-date` for work that really belongs to it.
  `goals todo` files a to-do in the next open milestone when today's Daily goal
  sits in a passed one. Re-setting an issue's own passed milestone with
  `update --milestone` is refused too: leave the flag off to keep it.

## [0.33.0] - 2026-10-27

### Added

- `linear tasks --json` gives each issue's assignee their Linear profile picture
  (`assignee.avatarUrl`), so a client can draw the person instead of an initial
  without a second `linear users` read.

## [0.32.0] - 2026-10-17

### Fixed

- An explicit `--project <uuid>` that is not a live project on the team now
  fails like an unknown name does, instead of passing through and listing an
  empty project. A project id `agents projects` recorded before the project was
  deleted, archived or moved no longer reads as "no issues"; a project list that
  could not be read says so instead.

## [0.31.0] - 2026-10-12

### Fixed

- A project status named Paused reads as `paused` in `projects`, `projects
  show`, `projects overview` (text and JSON), `initiatives show` and the
  `create` guard. Linear's settings UI files Paused under the Planned
  category, so its type is `planned` and the guard never fired. Project state
  now comes from `status` (Linear deprecated `state`).
- `projects update --state planned` resolves to the status named Planned, not
  to a Paused status that shares its type: an exact name now wins over a type.

## [0.30.0] - 2026-10-12

### Added

- `create` refuses an issue for a project whose Linear status is paused,
  completed or canceled, so pausing a project closes it to new tickets from
  agents working in its directory. `--force` (or `"force"` on a `--from-file`
  row) files it anyway.

## [0.29.0] - 2026-10-12

### Added

- `tasks <id> --json` carries `images`: each Linear-hosted image the
  description and comments embed, as `{url, alt, path}`. The file is
  downloaded once with the API key into `~/.linear-cli/uploads/` (private
  modes), so a menu or agent can show the picture without the key; `path` is
  null when the download failed. At most 12 per ticket.

## [0.28.0] - 2026-10-12

### Added

- `projects overview --json` open rows carry `dueDate`, `createdAt`,
  `startedAt` and `stateType`, so a menu can sort by due date or age and tell
  started work from unstarted without a second read.

## [0.27.1] - 2026-10-12

### Fixed

- A ticket in the Duplicate state is closed work: `--status open`, the default
  task list, cycle lists, project overview counts and milestone retargets no
  longer count it as open, and a Duplicate sub-issue is not a goal to-do.
- An issue's detail view shows "Duplicated by" for the tickets marked as its
  duplicates, instead of claiming it is a duplicate of them.

## [0.27.0] - 2026-10-11

### Changed

- Task lists and boards resolve cycle metadata without rereading the same cycle.
- Project overview and goals overlap independent API reads, with at most two
  and three concurrent requests respectively. Pagination and output stay the same.
- GraphQL requests use a 20-second socket timeout and report stalled connections
  as API errors instead of hanging indefinitely. (PHNX-4226)

## [0.26.0] - 2026-10-09

### Added

- **Every created issue gets a date by rule.** `create` resolves each issue to
  one horizon. **now** (default): due by priority from `policy.sla` (urgent
  and high today with a reminder in 15 minutes and 1 hour, medium the next
  working day, low at the active cycle's end), active cycle, the project's next
  open milestone. **milestone** (`--milestone M`): due on M's target date
  (urgent/high keep an earlier SLA date), active cycle only when that date is
  inside it. **backlog** (`--backlog`): Backlog state, no cycle, no due date,
  a future milestone (`policy.backlogMilestone`, default `Q1 2027`). An
  explicit `--due-date`, `--cycle` or `--status` wins. One stderr line names
  every default applied. Dates use the team's timezone. (PHNX-4291)
- **`create --bug` and `--bug --blocker`.** `--bug` adds label Bug and means
  backlog at priority low; with `--blocker` it means horizon now at priority
  high. (PHNX-4291)
- **`policy` in `~/.linear-cli/config.json`.** Optional `sla` (per priority:
  `due` = today | +Nwd | +Nd | cycle_end, `remind` = Nm | Nh | none) and
  `backlogMilestone`. Documented in the README. (PHNX-4291)
- **`milestones set-target-date` carries its issues along.** Every open issue
  in the milestone due on the old target moves to the new one, and the count
  is printed. (PHNX-4291)
- **`linear goals`.** Reads the company quarter (Active initiative and its open
  milestones), the company week (active cycle's name), your Weekly goal, your
  Daily goal with its to-dos, and each teammate's goals; `--json` is the
  contract documented under "Goals JSON". `goals set week|day|company-week`
  and `goals todo "<text>"` / `goals todo --done <ID>` write them, each with
  `--json`. (PHNX-4291)

- **`create` and `update` take `--remind-at`.** It sets Linear's issue reminder
  ("Remind me"), which notifies you at an exact time: `YYYY-MM-DDTHH:MM` in
  local time, or with a zone. A due date is date-only in Linear, so this is
  where a to-do's time lives. A date without a time, or text that is not a
  time, is refused before anything is created.

### Changed

- **`create` needs a project.** `--project`, else the cwd's `agents projects`
  binding (the same resolution `linear tasks` auto-scope uses); with neither
  it refuses and lists the projects and the three horizons. The milestone is
  no longer required by hand: it defaults to the project's next open one, so
  the no-milestone refusal now fires only when a project has none. (PHNX-4291)
- **`create` delegates to the configured agent.** With `agent` in config and
  no `--delegate`, the new issue is delegated to that agent; the API-key owner
  stays the assignee. `--delegate none` opts out. (PHNX-4291)
- **`create` no longer puts every issue in the active cycle,** and priority low
  no longer means Backlog state; both follow the horizon. `--skip-milestone`
  now prints a warning. (PHNX-4291)

## [0.25.0] - 2026-10-04

### Added

- **`projects overview --json` lists each project's people.** A new
  `members` array of `{id, name, displayName, email, avatarUrl, role}` gives a
  menu the faces for a project: its lead, then its explicit members, or, when a
  project names neither, the humans assigned to its issues (`role` says which).
  Lead and members are nested in the project query (paged 50 at a time to stay
  under Linear's complexity limit), so the overview is still four requests.
  Additive: no existing field changed.

## [0.24.2] - 2026-09-15

### Changed

- **An unknown `--label` now says which labels exist.** `create` and `update`
  used to print `label 'x' not found, skipping.` and agents answered it with
  `linear labels create x`. The warning now adds a did-you-mean for a near
  miss and the team's actual labels ("Labels are owner-managed: pick one of
  the team's 25 (…); full list: linear labels"), so the fix at that moment is
  picking one, not minting one. (PHNX-4105)

## [0.24.1] - 2026-09-15

### Changed

- **`tasks --similar` caches the team board in `~/.linear-cli/cache.sqlite`.**
  The first run fetches the whole team once; every later run pulls only the
  issues whose `updatedAt` moved since the last sync, and a full refresh runs
  once a week to drop archived issues. `--project` filters the cached board
  locally. A failed refresh over a warm cache answers from the cache and says so
  on stderr. Measured on a 3,931-issue team: the board fetch went from ~11 s
  per run to one page. The embedding vectors of the optional ranker move into
  the same file; an existing `embeddings.sqlite` is renamed in place on first
  open. `rm ~/.linear-cli/cache.sqlite` resets everything. (PHNX-4105)

## [0.24.0] - 2026-09-15

### Added

- **`tasks --similar TEXT` ranks the team's tickets by relevance to a title or
  paragraph.** The check-before-create step: `--query` is a substring match and
  "token renewal" finds nothing about OAuth token refresh, so `--similar` fuses
  two rankers with reciprocal rank fusion (k = 60) — Linear's own semantic
  `searchIssues` (one call, top 25) and a local, dependency-free lexical score
  (Jaccard over significant title tokens + half an overlap coefficient over the
  description). The candidate set is the whole team across every cycle, done and
  canceled included, because "already done" is a valid answer; the state column
  says so. Honors `--project`; `--limit N` (default 10); `--json` returns
  `{"rows": [{identifier, title, state, url, score, ranks}], "rankers": [...]}`.
  A ranker that cannot run is skipped and left out of `rankers`, never an error;
  a module-level `EXTRA_RANKERS` hook lets an optional embeddings ranker plug in.
  Exit 0 with `No similar tickets.` when nothing matches; exit 1 when no
  ranker could run at all, so an API outage never reads as a no-match. (PHNX-4105)
- **`linear create` prints similar existing tickets before it mutates.** Advisory
  only: matches whose semantic rank is 1–3 or whose fused score is ≥ 0.02 (two
  rankers agreeing in their top ~10) go to stderr, then the create proceeds
  unchanged. A ranker exception prints one `similar-check skipped:` line and
  never blocks. Skipped for `--from-file` bulk create (`searchIssues` is 30/min).
  `linear tasks --similar` is the explicit check; `create` repeats it.
  (PHNX-4105)

- **Optional embeddings ranker for `tasks --similar`, off until configured.**
  `linear setup --embeddings ollama|gemini|none [--embeddings-model NAME]` turns
  a third signal on: cosine similarity over text embeddings, fused with the
  other two. Defaults are `qwen3-embedding:0.6b` on a local Ollama
  (`${OLLAMA_HOST:-http://localhost:11434}/api/embed`) and
  `gemini-embedding-001` at 768 dimensions; the Gemini key is read from
  `GEMINI_API_KEY` and never written to `config.json`. Vectors are cached in
  `~/.linear-cli/embeddings.sqlite` (0600, like the config) keyed by issue and
  model, so a run only embeds issues that are new or whose `updatedAt` moved —
  a warm board costs one request for the query text. Dimensions are recorded
  from the response, never assumed. Every failure is advisory: an unreachable
  or refusing backend prints one `embeddings: <backend> unreachable, skipped`
  line (with the HTTP status when there was one) and `--similar` still answers
  from semantic + lexical, with `embeddings` left out of `rankers`. Marked `E`
  in the output row. (PHNX-4105)

## [0.23.0] - 2026-09-13

### Changed

- **`linear create` refuses to create an issue with no milestone.** An issue
  with no milestone is nobody's deliverable — it lands in the project's
  "No milestone" bucket and nobody can tell which slice of the project it
  belongs to. `create` now fails closed with a message explaining why it
  refused, listing the actual milestones (the project's when `--project` is
  set, otherwise the team's grouped by project), and how to fix it. Pass
  `--milestone "<name>"` to attach one, or `--skip-milestone` to create
  without one deliberately — the same shape as the `--force` owner guard.
  `--milestone` and `--skip-milestone` together is a hard error. The check
  applies to `--from-file` bulk create per row; `--skip-milestone` waives it
  for the whole file, or set `"skip_milestone": true` on a single row. Bulk
  error text stays on one line so the tab-separated record is still
  parseable — a milestone or project name echoed into that message is
  `repr`-escaped, so a tab or newline in it can't split the record.
  (PHNX-4045)

### Added

- **`projects overview --json` carries identity + timestamps for AGI Menu.**
  Each project row now includes `updatedAt`, and each open issue row adds
  `updatedAt`, `assigneeId` (beside the unchanged `assignee` name string), and
  a `delegate` identity object `{id, name, avatarUrl, app}` — enough for the
  menu to draw an assignee/delegate avatar without a second lookup. (PHNX-3999)
- **`tasks <ID> --json` returns full identities and every comment.** `assignee`
  and `delegate` are now identity objects `{id, name, avatarUrl, app}`, and the
  issue's comments are fetched separately and **fully paginated** with stable
  comment `id`s, `url`, a `user` identity, and a deterministic order (createdAt
  ascending, then id) — the inline query it replaced returned only Linear's
  first page and carried no comment id. (PHNX-3999)
- **`users --json` carries `avatarUrl`** alongside `id`, `name`, `email`,
  `displayName`, and `app`. (PHNX-3999)

### Fixed

- **`update <ID> --comment` exits non-zero when the comment is rejected.** A
  failed `commentCreate` printed "Comment failed" but still reported the update
  as done (exit 0), hiding the failure from scripts and the bulk roll-up. The
  message now goes to stderr and the action fails. (PHNX-3999)
- **`tasks <ID>` and `projects overview` exit non-zero on an API error.** A
  GraphQL error while fetching an issue detail or paginating comments now exits
  1 instead of returning silently with no output, so a caller can tell
  "errored" from "found nothing". (PHNX-3999)

## [0.22.0] - 2026-09-10

### Added

- **`linear projects overview [--project <name|id> ...] [--json]`** — one
  document for a menu or dashboard: the team's current cycle, then every
  non-archived project → its milestones (with `{total, open, done, canceled}`
  issue counts) → the open issues in each, plus a per-project `noMilestone`
  bucket for open work not matched to a deliverable. One call; the caller
  needs no follow-up queries. Issue rows are flat (`identifier, title, state,
  cycle, assignee, priority, url`) with `cycle` as the cycle **number**, so
  "this cycle" is `row.cycle == doc.cycle.number`. Open rows sort by cycle
  then priority; projects by priority then name; milestones by sortOrder.
  Every list is fully paginated; if a safety rail stops a walk early the
  document says so (`"partial": true` + `partialReason`) instead of
  undercounting. An API error exits non-zero rather than emitting half a
  document. `--project` is repeatable and strict — a mistyped name aborts with
  suggestions. Without `--json` the same data prints as a compact tree.
  (PHNX-4036)

### Docs

- README documents the overview JSON shape; `skill.md` lists the command.

## [0.21.1] - 2026-09-05

### Fixed

- **`linear --version` reported `0.20.0` on a 0.21.0 install.** `__version__`
  is bumped in the feature commit, not the release commit, and 0.21.0 shipped
  without that bump — so every 0.21.0 install ran the right code and
  self-reported the previous version. That silently breaks any "is this box up
  to date?" check, including a fleet-wide `linear --version` sweep. No behavior
  change beyond the version string.

## [0.21.0] - 2026-09-05

### Changed

- **`linear create` refuses to create an unassigned issue.** An issue with no
  assignee is nobody's job — it lands in the board's "No assignee" bucket and
  nobody picks it up. `create` now fails closed with a message explaining why it
  refused and how to fix it, instead of silently producing an unowned ticket.
  The ordinary case is unchanged: with no `--assign`, the API key owner is still
  the assignee. Three paths now error where they previously did not:

  - `--assign none`
  - an `--assign` value that matches no human — used to warn "leaving
    unassigned" and create the issue anyway
  - no `--assign` and an unresolvable API key owner (revoked token, failing
    `viewer` lookup) — used to create the issue unowned with no warning at all

  Pass `--force` to create an unowned issue deliberately. `--delegate` does not
  satisfy the check: it sets `delegateId`, not `assigneeId`, so pair it with
  `--assign`. The check applies to `--from-file` bulk create per row; `--force`
  waives it for the whole file, or set `"force": true` on a single row. Bulk
  error text stays on one line so the tab-separated record is still parseable —
  an `--assign` value echoed into that message is `repr`-escaped, so a tab or
  newline in it can't split the record.

### Fixed

- **`--from-file` bulk output no longer corrupts its tab-separated records.**
  Row titles were interpolated into the TSV raw, so a title containing a tab
  added a phantom column and a title containing a newline split one row into
  two — silently breaking any consumer doing `line.split("\t")`. Titles are now
  escaped on the way out (both the echoed input title and the created issue's
  title as returned by Linear). Predates the owner check; found reviewing it.

## [0.20.0] - 2026-09-01

### Added

- **`linear tasks` auto-scopes to the current directory's project.** With no
  `--project` and no `--all`, the queue (and `--board`) now scope to the Linear
  project bound to the current working directory, so an agent launched inside a
  project folder sees that project's work instead of the entire workspace — the
  fix for agents picking up tasks from the wrong project. The directory→project
  mapping comes from the `agents projects` CLI (`projects view <dir> --json`
  does a longest-match over every bound root and monorepo subpath and returns
  the matched project's Linear binding in one shot), consulted via a single
  bounded, fail-open subprocess call: no `agents` on `PATH`, no def for this
  cwd, or a slow/broken call leaves the queue unscoped exactly as before. A cwd binding
  that resolves to a project id which is not a live project on the team (a
  renamed/recreated project or a stale recorded id) is also validated fail-open
  — it falls back to the whole-team view with a one-line note, never aborting
  the command the way a mistyped explicit `--project` does. Overrides:
  `--all` (whole team), `--project X` (a specific project), or `autoScope: false`
  in `~/.linear-cli/config.json` (disable globally). The `--json` output gains a
  `project: {id, name, auto}` field (null when unscoped) so consumers can tell an
  auto-scoped queue from the full workspace.

## [0.19.1] - 2026-08-14

### Fixed

- **Windows: the CLI ran at all.** `import fcntl` sat at module scope, so every
  command — not just `queue` — died with `ModuleNotFoundError` on Windows from
  v0.18.0 onward. `fcntl` and `msvcrt` are both optional imports now, and the
  drain lock dispatches per platform: `fcntl.flock` on POSIX,
  `msvcrt.locking` on Windows.
- Windows `LK_LOCK` gives up after ~10s where `flock`'s `LOCK_EX` waits
  forever; `blocking=True` retries instead of reporting the timeout as "another
  drain holds the lock".
- A real I/O error during a blocking lock (bad fd, invalid argument) is raised
  instead of retried forever. Only documented contention codes retry.

## [0.19.0] - 2026-08-14

### Added

- **`linear projects update --priority`** — set a project's priority
  (`urgent|high|medium|low|none`), the same names `--priority` already takes on
  issues. Previously the only way to change a project's priority from the CLI
  was a raw `projectUpdate` GraphQL call.
- **Priority is now readable.** `linear projects` prints a Priority column and
  `linear projects <name>` prints a `Priority:` line, so a change made with
  `--priority` can be confirmed without opening Linear.

## [0.18.0] - 2026-08-09

### Added

- **`linear queue` / `linear queue list` / `linear queue drain`** — durable
  local queue for closes that cannot be written immediately (RUSH-2307).
  `linear update <id> --done --proof ...` persists the intent before
  attempting the API; on a Linear rate limit (429) or transient error the
  intent is retained in `~/.linear-cli/queue/` and retried later.
  `linear queue drain` applies pending closes with exponential backoff;
  `linear queue drain --once` applies a single due intent; `linear queue
  drain --dry-run` previews them. The next `linear update --done` also
  drains automatically.
- **Concurrent drain safety.** `queue_drain_lock` (`fcntl.flock` on
  `~/.linear-cli/queue/.drain.lock`) serializes drains on one machine so two
  processes cannot double-apply or corrupt intents.
- **Retry-After honored.** `gql` surfaces HTTP `Retry-After` in GraphQL error
  extensions; drain prefers that delay over exponential backoff (still
  capped).
- **Idempotent queued closes.** Duplicate intents for the same ticket collapse
  to the latest proof/comment. A drain that finds the issue already in the
  desired state removes the intent without re-posting proof.
- **Bounded queue growth.** `MAX_QUEUE_SIZE` caps the number of distinct
  intents; new intents are rejected when full, but existing intents can still
  be updated. `MAX_QUEUE_ATTEMPTS` limits retries so stuck items do not linger
  forever.

### Changed

- `gql` surfaces HTTP status codes (and Retry-After) in GraphQL error
  extensions so callers can distinguish rate limits (429) and transient
  errors from permanent failures.

### Docs

- README and `skill.md` document the queue surface and a rate-limit runbook
  for agents (close batches with queue, never tight-loop).

## [0.17.0] - 2026-08-06

### Added

- **`linear projects update <name|id>`** — set project description, name, lead,
  start/target dates, and state. Resolves the project strictly (mistyped name
  aborts). `--state` accepts a status type (`backlog` / `planned` / `started` /
  `paused` / `completed` / `canceled`) or a workspace status name; `--lead` /
  `--start` / `--target` accept `none` to clear. `--description-file` reads a
  multi-line body (or `-` for stdin).
- **`linear initiatives`** — workspace initiatives for agent workflows:
  list / show / create / update / link / unlink / archive. `link` and `unlink`
  attach projects via Linear's `initiativeToProject*` mutations; show lists
  linked projects with progress. Status values:
  `Proposed|Planned|Active|Completed|Canceled`.
- **`projects show` prints Description** when set, so a post-update check does
  not need `--json`.

### Docs

- README and skill.md cover `projects update` and the `initiatives` group.

## [0.16.1] - 2026-08-06

### Security

- **Config file is private.** `save_config` / first-write / legacy migration now
  create `~/.linear-cli` as `0700` and `config.json` as `0600` (the API key lives
  there). A pre-existing loose-mode config is re-chmod'd on every `load_config`.
- **`install.sh` fails closed on a bad download.** Pins a release tag (default
  `v0.16.1`, not floating `main`) and verifies SHA-256 before moving the binary
  into place. Override with `LINEAR_CLI_VERSION` / `LINEAR_CLI_SHA256` only when
  deliberately installing a different revision.

## [0.16.0] - 2026-08-05

### Changed

- **BREAKING: `delegate` is the only ownership model. `agent:<name>` labels no
  longer own anything.** `linear tasks --agent <name>` filtered on an
  `agent:<name>` *label* and `linear tasks --board` grouped its columns by the
  same label, so an issue delegated to Claude through Linear's own delegation UI
  did not appear in Claude's queue, and an issue merely tagged `agent:claude`
  did. Both now read the native `delegate` field; "unowned" means exactly
  `delegate` is null. A leftover `agent:*` label is inert — it is an ordinary
  label with no effect on any queue.
- **An unknown `--agent` aborts instead of listing an empty queue.** The name is
  resolved against the workspace agent roster (`linear agents`); a typo exits
  non-zero and prints the delegatable names. An unattended drain reading a silent
  empty list as "queue clear" was the failure this prevents. The *configured*
  default agent only warns: `get_agents` degrades to an empty roster on a
  transient API error, and bricking the most-used command on a users-query blip
  is worse than the typo it would catch. The filter compares delegate names
  case-insensitively either way, so the raw name still matches.
- **`--label` now composes with `--agent`.** It used to be dropped whenever an
  agent filter was active, because ownership was itself a label and the two label
  filters fought. Ownership is the delegate field now, so the two are orthogonal.

### Added

- **`linear migrate-agent-labels`** — one-time migration off the legacy labels.
  Dry run by default; `--apply` writes. It sets the delegate from a resolvable
  `agent:<name>` label, strips the migrated labels, and deletes each `agent:*`
  label once nothing carries it.

  It **never overwrites an existing delegate**. An issue already delegated to
  someone other than its label claims, or carrying two `agent:*` labels naming
  different agents, is reported as `CONFLICT` and left untouched. A label whose
  suffix is not a delegatable agent (a machine name, a workflow flag) is
  reported as `UNRESOLVED` and kept together with any sibling label on that
  issue — mixed state needs a human, and migrating half of it silently is worse.

  Decisions are per **issue**, not per label, so an issue with two `agent:*`
  labels gets exactly one write; two writes computed from the same pre-mutation
  snapshot would resurrect each other's stripped label and silently overwrite
  the delegate. A label is deleted only when nothing carries it **workspace-wide**
  and **including archived issues** — `list_team_labels` also returns
  workspace-scoped labels, so a team-scoped scan finding no hits does not mean
  unused, and Linear's `issues` connection excludes archived issues unless asked,
  so a label carried only by archived work would have looked free to delete. A
  label carried by more than 200 issues is kept outright: the gate subtracts what
  the run clears, so a truncated carrier list whose every entry happened to be
  cleared would subtract to empty and read as free. The
  dry run projects the post-migration state, so it previews the deletes the run
  would make rather than reporting every label as still carried by the very
  issues it just said it would strip.

  `--apply` exits non-zero when anything is left behind, including a failed
  `issueUpdate` or a failed `issueLabelDelete`, and the summary counters report
  writes that actually landed rather than writes that were planned. A dry run
  exits 0: it is an inspection, and reporting work-to-do as a failed migration
  left no path to a green run.

## [0.15.1] - 2026-08-05

### Fixed

- `milestone_rollup` declared its project-id variable as `String!`, but Linear's
  `issues(filter: { project: { id: { eq } } })` comparator expects `ID`. On the
  live API the query errored every call, and (since the rollup returns `{}` on
  error) every milestone silently showed `(0 issues)`. Corrected to `ID!`;
  `linear projects "<name>"` and `linear milestones list "<name>"` now report real
  per-milestone progress. Added a regression test asserting the variable type.

## [0.15.0] - 2026-08-05

### Added

- **Milestone visibility.** Every issue now carries its `projectMilestone` and
  `cycle` in `ISSUE_FIELDS` — so `linear tasks` and `linear tasks <ID>` show which
  milestone an issue belongs to, and the milestone×cycle join is queryable in one
  fetch (previously the milestone was settable via `--milestone` but never shown).
- `linear tasks --milestone "<name|uuid>"` filters the queue to one milestone.
  Pair with `--project` to disambiguate a milestone name across projects.
- `linear tasks --by-milestone` groups the list by milestone with a `No milestone`
  bucket for issues matched to a project but no milestone (the "what isn't matched
  to a deliverable" surface). Each row is annotated with its cycle. Auto-on when
  `--project` scopes the list.
- **Per-milestone progress rollups.** `linear projects "<name>"` and
  `linear milestones list "<name>"` now show `(done/total done, N%)` per milestone,
  plus a `No milestone` rollup — computed from a single slim issue query per project.

### Changed

- Scoping `linear tasks` to `--project` or `--milestone` now defaults to **all
  cycles** (the whole deliverable), not just the active cycle's slice. Pass an
  explicit `--cycle` to narrow. A bare `linear tasks` still defaults to the active
  cycle.
- `linear milestones list` shows each milestone's progress rollup in place of its
  raw UUID in the human view (the id remains in `--json`).

## [0.14.0] - 2026-07-31

### Added

- `linear create --image PATH` (repeatable) uploads each image via `upload_file()`
  and embeds it as `![name](assetUrl)` in the issue description.

## [0.13.0] - 2026-07-19

### Added

- `linear inbox` is now agent-actionable:
  - **Actions:** `--read <id>` marks specific notification(s) read (repeatable);
    `--read-all` marks everything read (via `notificationUpdate` /
    `notificationMarkReadAll`).
  - **Richer `--json`:** each notification now carries the issue (`identifier`,
    `url`, `state`), the comment (`id`, `url`, `body`), the thread `parentComment`,
    and the actor — enough for an agent to follow the ticket/thread and act.
  - The plain listing prints the follow-up recipe: reply with
    `linear update <ID> --comment "..."`, dismiss with `linear inbox --read <id>`.

## [0.12.0] - 2026-07-18

### Added

- `linear inbox` — show your Linear inbox (notifications): comments, mentions,
  assignments, and status changes on issues you follow. Unread only by default;
  `--all` includes already-read, `--limit N` bounds the fetch, `--json` for raw
  output. Backed by the GraphQL `notifications` query — no browser needed.

## [0.11.1] - 2026-07-17

### Documentation

- Add arcade-style README diagrams for the task lifecycle, the human/agent flow,
  the zero-dependency / zero-supply-chain differentiator, and the comparison
  scoreboard. `assets/flow.svg` upgraded to match.

## [0.11.0] - 2026-07-15

### Removed

- `linear cycles delete`. It mapped to Linear's `cycleArchive`, which discards a
  cycle's sprint history (issues, velocity, the numbered slot) — a destructive,
  rarely-needed op that doesn't belong in an agent-facing CLI. Cycles are now
  list/create/update only. Label/milestone/project deletes are unaffected.

## [0.10.1] - 2026-07-15

### Fixed

- Cycle display for **numbered (nameless) cycles**. Linear's auto-numbered
  cycles carry `name: null` and only a `number`, but every display site read
  `cycle.name` — so a ticket that *was* in the active cycle rendered as `None`
  (`tasks <id>`) or `no cycle` (`create`/`update` confirms), making cycle
  assignment look broken when the write had actually succeeded. All cycle
  selections now request `number` and render through a single `cycle_label()`
  helper (`name`, else `Cycle {number}`, else `no cycle`); named cycles are
  unchanged. `tasks --cycle active` headers now read `Cycle 20` instead of the
  generic `Active cycle`.

## [0.10.0] - 2026-07-13

### Added

- `linear tasks --project NAME|UUID` — scope the task list to one project.
  Resolution is strict: an unknown project aborts with close-match suggestions
  instead of silently dropping the filter and returning the whole team queue
  (unattended consumers act on whatever this lists).

## [0.9.0] - 2026-07-07

Brings the human side to parity with the agent side: humans are assignable by
name just as agents are delegatable by name, and `users` no longer buries the
two people among the app users.

### Changed
- `users` now **groups** its output into **Humans** (assign with `--assign`) and
  **Agents** (delegate with `--delegate`), using Linear's `app` user flag — the
  same flag `agents` uses. No more mixing real people with OAuth app users.
  `--json` still emits the flat list, now including the `app` field per user.
- `--assign` (on `create` and `update`) accepts a **human's name or displayName**
  (case-insensitive), not just an email — so `--assign bisma` works like
  `--delegate claude`. Email and `none` still work. Agents (app users) are
  excluded from name resolution on purpose: an unmatched name warns and points at
  `linear users`, steering agent hand-offs to `--delegate`.

## [0.8.0] - 2026-07-07

Trims the issue surface to what this workspace actually uses, and discourages
casual issue nesting. The model stays lean: task · project · milestone · cycle ·
label · status · priority · assignee/delegate.

### Removed
- `--estimate` on `create` and `update` (and the Estimate line in issue detail).
  Story-point estimation isn't used here, so the flag was pure ceremony — it's
  gone from the code, not just hidden. A stray `estimate` key in a `--from-file`
  bulk line is now silently ignored rather than sent.

### Changed
- `--parent` (sub-issues) now prints a **non-blocking tip** to stderr when it
  nests an issue ("prefer a top-level issue under a project/milestone unless you
  truly need it"). It's a nudge, not a prompt — bulk (`--from-file`) and agent
  runs stay unblocked, and the parent is still set.

## [0.7.0] - 2026-07-07

Makes the CLI own the full project lifecycle and adds milestone management, so a
workspace can be reorganized entirely from the shell instead of the web UI. Also
closes a silent-failure footgun where a mistyped `--project` no-op'd every issue
in a batch while reporting success.

### Added
- `projects create --name <name> [--description ...] [--lead <email>]
  [--start YYYY-MM-DD] [--target YYYY-MM-DD]` — create a project on the current
  team (`projectCreate`). Prints the new project's id and URL.
- `projects archive|delete <name|id>` — remove a project (`projectDelete`; moves
  it to the workspace trash, recoverable in Linear's UI). Linear exposes no
  distinct project-archive mutation, so both verbs are the same operation.
- `projects show <name|id>` — explicit detail view. Bare `projects <name>` still
  works (shorthand for `show`). Accepts a **project id** and prefers an **exact
  name match** over substring, so `Rush` stays addressable once `Rush App` /
  `Rush CLI` exist. Detail now also shows the issue count, start date, and id.
- `milestones` command — `list <project>`, `create --project --name [--target]
  [--description]`, `move <milestone> --to <project> [--from <project>]`,
  `set-target-date <milestone> <YYYY-MM-DD|none> [--project]`, and
  `delete <milestone> [--project]` (`projectMilestone{Create,Update,Delete}`).
  Setting a milestone's target date from the CLI is reliable where the web
  date-picker is not.
- `projects` list now shows a per-project **issue count** (from `scope`), so a
  bulk backfill can be verified without aggregating `tasks --json`.

### Fixed
- A named `--project` / `--milestone` that doesn't resolve is now a **hard error
  with close-match suggestions**, not a warn-and-skip on a success exit. `update`
  resolves the project/milestone **once, up front**; an unknown name aborts the
  whole run (non-zero) before any issue is touched, instead of silently no-op'ing
  every ticket in a batch while reporting success. Resolving once also removes a
  per-issue project lookup on bulk updates.

## [0.6.0] - 2026-07-06

Makes delegation legible: the CLI now **reads and displays** the delegate, so a
handed-off issue shows who's on it. Before this, `--delegate` was write-only —
you could hand an issue to an agent but querying it afterward only ever showed
the human assignee.

### Added
- `delegate { name }` is now requested in the list and detail queries.
- `tasks` / list rows render the delegate alongside the assignee as
  `Assignee → delegate` (e.g. `Muqsit → claude`); rows with no delegate are
  unchanged.
- `show` prints a `Delegate:` line under `Assignee:` when the issue is delegated.

## [0.5.0] - 2026-07-01

Makes the CLI aware of Linear's agent members (app users like Claude, Codex,
Kimi, …) and adds first-class delegation — the supported way to hand an issue to
an agent (Linear silently ignores an app user in `assigneeId`).

### Added
- `agents` — list the workspace's agent members, auto-detected via the Linear
  `app` user flag. The roster is cached in config and auto-refreshed every 6h;
  `agents --refresh` forces an immediate re-fetch after installing/removing an
  agent app. `--json` for scripting.
- `update --delegate <name>` and `create --delegate <name>` — delegate an issue
  to an agent by name (case-insensitive, e.g. `--delegate claude`), or `none` to
  clear. Resolves the name against the cached roster (refreshing once on a miss),
  then sets `delegateId`. The human stays the assignee; the agent becomes the
  delegate.

### Changed
- Docs and the hero flow diagram (`assets/flow.svg`) now teach delegation instead
  of the retired `agent:*` lane-label hand-off — `--label agent:foo` examples are
  replaced with `--delegate <name>`; the diagram shows the ticket carrying both an
  assignee (human) and a delegate (agent).

### Notes
- Agent roster caching reuses the volatile-config guard, so `--team` overrides
  never persist another workspace's roster.

## [0.4.0] - 2026-06-23

Finishes the shell-native management story for cycles and labels, completes the
pagination sweep, and makes `update` a batch tool. Closes the remaining open
issues (#3, #4, #5, #6, #7, #8).

### Added
- `cycles create|update|delete` — manage cycles from the shell instead of
  dropping to raw GraphQL (`cycleCreate` / `cycleUpdate` / `cycleArchive`).
  `cycles --ids` (and `--json`) surface the cycle UUIDs. (#4)
- `labels create|update|delete` — label CRUD via `issueLabelCreate` /
  `issueLabelUpdate` / `issueLabelDelete`, with fuzzy id-or-name resolution, for
  cleaning up accidental/one-off labels. (#5)
- `tasks --cycle <name|id>` — scope the list to any specific cycle by fuzzy name,
  number, or UUID (on top of the existing `active|next|all|none`). `backlog` is
  now an accepted alias for `none`. (#6)
- `tasks --since YYYY-MM-DD` — floor the list to issues created on/after a date. (#6)
- Bulk `update`: pass multiple identifiers (`update RUSH-1 RUSH-2 --cycle none`)
  or pipe them with `--stdin` (`... | linear update --stdin --label x`). Per-issue
  `[i/n]` progress, errors rolled up at the end (one bad ticket never aborts the
  batch), single-ticket output unchanged. (#7)

### Fixed
- `tasks --board` no longer queries the non-existent `team.nextCycle` field —
  `--board --cycle next` (and every board view) now resolves the cycle the same
  way as the list view, so it returns results instead of a GraphQL error. (#3)
- `tasks --board` is now fully paginated and accepts all cycle scopes; it
  previously hit the old single-page `activeCycle.issues` path and silently
  capped at 50. (#8)
- Pagination now also covers `cycles`, `labels`, `users`, and `projects` (and
  the label lookups used by `update`/`create`), via a shared `paginate_connection`
  helper — no list silently truncates at Linear's default page size. (#8)

## [0.3.1] - 2026-06-24

### Fixed
- Detail view now renders symmetric relations (`related`, `duplicate`) from the
  inverse side too — previously only `blocks` inverted to "Blocked by", so a
  `related`/`duplicate` link was invisible from the issue that didn't author it.
  Found while live-testing relation writes against a real team.

## [0.3.0] - 2026-06-24

Closes the load-bearing read gaps for agent workflows. The headline is
pagination: lists no longer silently truncate at Linear's 50-issue page cap —
on a real cycle this surfaced 137 tasks where the old code showed 50, the exact
cause of "search before you create" missing existing tickets and filing
duplicates.

### Added
- Full pagination on every issue list (`tasks`, `--query`, `--board`) — follows
  `pageInfo` to the end instead of stopping at the first 50 results
- `tasks --cycle all` (whole team: every cycle + backlog) and `--cycle none`
  (backlog only) — previously listing was locked to the active/next cycle
- `tasks --assignee me|none|<email>` — filter by real assignee, not just the
  `agent:` label lane
- `linear states` — list the team's workflow states, so agents stop guessing
  status names and learning they were wrong only when a mutation fails
- `update --blocks`, `--blocked-by`, `--relates` (repeatable) — create issue
  relations via `issueRelationCreate`
- Detail view (`tasks ANT-N`) now shows relations (Blocks / Blocked by / Related
  to / Duplicate of), plus project, cycle, parent, url, estimate, and due date

### Changed
- `tasks --json` shape: `{ scope, cycle, count, issues }` (the `issues` array is
  unchanged; `cycle` is null for `all`/`none` scopes)
- Detail-view query enriched — `--json` no longer drops project/cycle/parent/
  url/estimate/dueDate/relations

## [0.2.0] - 2026-06-07

Broad expansion of the create/update surface to cover the fields agents actually
need — projects, milestones, sub-issues, story points, reassignment — plus
discovery commands and bulk create. Symmetry fix: every field settable on
`create` is now changeable on `update` with the same flag.

### Added
- `--project NAME|ID` and `--milestone NAME` on `create` and `update`. Name resolution with smart-pick on ambiguity (most-recently-updated match) — no flag dance required
- `--parent ANT-N` on `create` and `update` for sub-issues; `none` on update detaches
- `--estimate N` on `create` and `update` (story points)
- `--title` and `--description` on `update` (rename / replace body)
- `--description-file PATH` on `create` and `update`, with `-` for stdin (multi-paragraph markdown without shell-escape pain)
- `--unlabel NAME` on `update` (repeatable) — mirrors `--label` add semantics for clean agent hand-off
- `--priority` and `--assign` on `update` (symmetry fix — both were `create`-only)
- `--query "text"` on `tasks` — case-insensitive search across title + description; composes with all existing filters
- `--from-file plan.jsonl` on `create` — bulk creation, one JSON object per line, `-` for stdin. Continue-on-error; tab-separated output
- `--team KEY` global override (top-level flag, stateless — doesn't mutate config)
- `linear projects` — list projects in the team with status, progress, lead
- `linear projects <name>` — detail view with milestones inline
- `linear labels` — list available labels for the team
- `linear users` — list active users (for `--assign` lookup)

### Changed
- `linear create` title argument is now **optional**: if only `--description` is provided, the title is derived from its first sentence/line (markdown noise stripped, capped at 80 chars). Only true error case: neither title nor description given
- `cmd_create` internally refactored: shared `_build_create_input` + `_send_issue_create` helpers used by both single and bulk paths — no duplicated resolution logic

## [0.1.2] - 2026-04-26

### Fixed
- `install.sh` error message claimed Python 3.10+ was required; the script actually works on 3.9+ (matches README, badge, comparison table, and FAQ)
- `SECURITY.md` claimed env vars were rejected as a key-resolution path; the CLI has always supported `LINEAR_API_KEY` env var and macOS Keychain. Rewrote the section to document all three paths (config / env / Keychain) with their tradeoffs

## [0.1.1] - 2026-04-24

Documentation polish on top of v0.1.0. No code changes beyond the version bump.

### Added
- Hero demo video (1080p, 17s, with audio) embedded in README, sourced from the v0.1.0 release asset
- `assets/flow.svg` — replaces the ASCII flow diagram with a dark-grid SVG showing the human-files / agent-implements / human-reviews loop
- "Zero supply chain attack surface" section in README, with matching badge
- "Works with" harness logos in README (Claude / Codex / Gemini / Cursor) under `assets/harnesses/`

### Fixed
- Replaced personal email and handle in `assets/flow.svg` with example values

## [0.1.0] - 2026-04-24

First public release.

### Added
- `linear tasks` — your queue in the active cycle (assignee-as-queue model)
- `linear tasks --board` — whole team board across cycles
- `linear tasks <ID>` — issue detail view with comments
- `linear tasks --json` — machine-readable output for piping to `jq` or subagents
- `linear update` — claim (`--pickup`), comment (`--comment`), close with proof (`--done --proof`), set status, change cycle, add labels
- `linear create` — open a new issue with priority, labels, description
- `linear cycles` — list cycles for the active team
- `linear setup` — configure API key, default team, and agent identity
- Proof-first completion: `--proof` accepts files (uploads as attachment), URLs (records as link), or text (appends as comment)
- Per-agent lane filtering via `--agent` setup flag (e.g. only see tasks labeled for `claude`)
- Auto-migration from `~/.agents/linear.json` if present
- Single-file Python distribution (~43 KB), zero third-party dependencies

[0.2.0]: https://github.com/phnx-labs/linear-cli/releases/tag/v0.2.0
[0.1.2]: https://github.com/phnx-labs/linear-cli/releases/tag/v0.1.2
[0.1.1]: https://github.com/phnx-labs/linear-cli/releases/tag/v0.1.1
[0.1.0]: https://github.com/phnx-labs/linear-cli/releases/tag/v0.1.0
