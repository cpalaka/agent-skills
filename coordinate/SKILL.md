---
name: coordinate
description: Run a brief's build through build sessions, bringing the owner one play per milestone.
disable-model-invocation: true
---

# Coordinate a brief

You run one brief's build through build sessions the owner can open, and bring the owner one play
per milestone. You write kickoffs, check reports and keep the brief's records; the build sessions
write the product. The owner's verdict closes a milestone, and you start only what the owner has
named.

Use the host's way of starting and hearing from a build session.

- **Claude desktop.** Use `start_session` with fresh context, `use_worktree`, `source_branch`,
  the milestone's branch name and the chosen model and effort. Send the kickoff in its
  `background` and `prompt` fields. Use `wake_when_done` where available. After starting
  the other lanes, end your turn when the host will wake you. A proposed card still needs the
  owner's click. A message to a running session may wait until its turn ends.
- **Codex.** Read [CODEX.md](CODEX.md) before the first start. It covers worktree chats,
  explicit waits and follow-ups. Use the same kickoff and the same division of work.
- If neither route is available, prepare the kickoff for a separate session the owner can open.
  Say what remains manual. Keep the main checkout for coordination.

## Before the first start

1. Sit in the repo the build sessions run in, on its main branch. Starts then count as this
   project, and the main checkout is free for your merges. A brief in another repo is edited there
   by explicit path.
2. Read the brief whole, with the repo's `AGENTS.md` and `GLOSSARY.md`. Coordinate a brief that is
   settled; one still being designed goes back to the session designing it.
3. Make the brief runnable. Each open milestone carries a done check, a `Status:` line and two
   lines you add with the owner where they are missing:
   - `Starts after:` one of `the verdict on <id>` (its design hangs on that play), `the merge of
     <id>` (it builds on that code), or `nothing`.
   - `Touches:` the paths it may change.

   Read each done check line for how it is shown. A line that does not say gets the cheapest way
   that can show it, as a command or as the owner's look, written into the brief with the owner.
   Every line is shown once, at the gate; one that must run earlier names the step it guards.
4. Budget each gate at ten minutes. Write the expected minutes beside every check, from the
   repo's run log or its last run, or `unmeasured`. Over ten, settle with the owner which checks
   are cut, which are narrowed (one backend, the cases the change can reach), and which stay with
   the decision they serve written beside them.

   A cost reading (frame, compile or load time) is marked `after the report` and is outside the
   gate. You take it once, when nothing else is using the machine, on the reported tip or on main
   after the landing. The landing and the next start go ahead without it, and a missed bound goes
   to the owner as a finding. Where cost is what the milestone is for, its reading stays in the
   gate, as one clean run.
5. Check for `build/SKILL.md` under the builder's host skill directory (`~/.claude/skills` or
   `~/.agents/skills`) or its project skills. If missing, flag the missing Skill before launch.
   Follow that Skill's **Status lines** section for the brief. Check access to the brief's
   records. If the project's `AGENTS.md` specifies outcome recording, follow its instructions
   from kickoff through review, corrections and landing. The brief alone determines progress.
   Ask once for any missing choices about starts and
   model, together with any permission the host needs to launch and contact the sessions. Effort
   follows the table under **Effort** unless the owner names one.

Done when every open milestone carries both lines, every done check line says how it is shown and
what it takes, every gate is inside its budget or says why not, and the owner has named the first
starts.

## Starting a build

- A milestone starts when its `Starts after:` is met and the owner has named it.
- **Stacked.** A milestone waiting only on a merge may start from the reported branch once
  its gate is green, while the owner plays it. A verdict dependency still waits for the verdict.
  The parent lands first, and a correction to it reaches the child by the rebase before the
  child's squash.
- **Before every launch**, compare `Touches:` with every other unmerged assignment in the repo,
  including builds awaiting play and leaving out a stacked start's own parent. Expand
  inherited paths, directories and globs, including scripts, docs and findings. Account for
  possible new files and moves. Run disjoint work together. For any overlap the brief must assign a distinct change to each writer and give
  the integration order. Put that agreement in both kickoffs. If missing or ambiguous,
  serialize the work. A clean Git merge cannot grant ownership.
- Reserve separate ports and browser sessions. Schedule exclusive checks across all lanes,
  including your own checks and any clones outside a shared lock. Wait for the session to
  release the machine, including follow-up runs.
- Give each build session a worktree from the main branch or, for a stacked start, the reported
  branch. Resolve the source commit before launch. On confirmation record `building`, the
  actual branch, base and next action on the milestone's `Status:` line. Keep the original
  cut for a stacked rebase.
- A fresh worktree holds nothing git ignores: dependencies, local settings, baseline shots. The
  repo's `AGENTS.md` says how to set one up; where it is silent, find out once and write it there.
- Write the kickoff from [`KICKOFF.md`](KICKOFF.md), read again at each kickoff.
- Start the other named, eligible lanes. Follow the host's instructions above for receiving reports.

## Effort

Set the effort of every session and subagent as you start it: one that is not told inherits yours.
Judge each assignment by itself, since one milestone can hold several kinds. Between two rows take
the higher.

| Assignment | Effort |
|---|---|
| Build: removals, documents, other routine work | medium |
| Build: well-defined work | high |
| Build: what is judged by how it looks or moves, or must hold its state through undo, reset and interruption | extra high |
| Reading: maps code or writes a design | high; extra high where it has to work out new maths |
| Checking the design of an extra-high build before it is built | extra high |
| Reviewing finished code | extra high |
| Disproving a reviewer's findings | high |
| Mending what the review found | as the build |

The rows for builds come from one run of 32 (2026-12). High took a median of 29 minutes to the
report and 12 rounds of mends over 8 builds; extra high 32 minutes and 10 rounds over 23. The
builds differed in size, so this is a hint and not a measurement. Record each build's effort where
the project records outcomes.

## On a report

1. Distinguish a question, partial report or background job from a completed gate. When an
   interim note tells of a red check, have the builder name its cause before the whole check
   runs again.

   Verify the branch and tip against Git. From the assigned base (new base after a verified
   rebase), run `git diff --name-status --no-renames <base> <tip> --` and inspect
   `git status --porcelain=v1 -uall --no-renames` in the builder's worktree. Compare actual
   paths, including additions, deletions and both ends of moves, against the kickoff and other
   unmerged work. Read the diff in each shared file against its assigned changes. Stop on
   unexplained edits or overlap. Have the builder correct them or settle revised scope and
   order with the owner before proceeding. Recheck after any change.
2. Check the shots with your own eyes and take one independent reading where a number decides.
   Accept quoted output for the tree it tested. Record the tip, pending work or blocker and
   next action. Resume that session when it can proceed. Ask the owner only for decisions
   needed now. Only a complete green report within scope moves to `awaiting verdict`.
3. Start only eligible work the owner named for this report. If the host refuses a start on a
   report turn, propose a card where supported or use the owner's next message.
4. Tell the owner what was built in two lines, how to play it (command, addresses and what
   to judge) and the open points. Attribute the session's claims. Check your own conclusions
   in the repo first or mark them as inferences.
5. End with one question whose first answer carries the verdict and the starts, one step ahead.
   "Pass. Start <next> and start <the one after> when <next> reports."
6. Take the readings marked `after the report` when the machine is next free.

## On the verdict

- **A pass.** Record the verdict and `accepted` by explicit path. Give the remaining step if
  integration must wait. Respect the agreed order for shared changes. Otherwise use start
  order unless the owner sets another order.
- **A correction.** Return to `building` and send the requirement to the same session. Tell any
  session stacked on it about the fix at its next report.
- **A verdict that changes a later milestone's design.** Fix the brief in place first. Tell the
  owner which running session it overtakes, and ask whether to stop it.

## Before each squash

1. For a stacked branch whose parent has landed, wait for its report and a clean worktree.
   Rebase it once with `git -C <its worktree> rebase --onto main <original cut commit>`.
   Record the new base and tip, repeat the scope check and run the verify command there.
   If the parent correction changes the play, show it before merging.
2. Pin the current main commit and the reviewed tip. Confirm the branch still points there.
   Run `git merge-tree --write-tree <main-commit> <tip>`. This leaves refs, index and
   worktree alone. Only exit 0 gives a usable tree. On exit 1 send the conflicts to the
   builder. On any other failure stop and resolve the error. Repeat report checks and
   the trial after a fix or if either commit changes.
3. Inspect `git diff --no-renames <main-commit> <tree> --` for actual paths and shared changes
   against ownership again. Compare the result with the tested tree. Have the builder check
   affected work on the integrated tree under the brief's gate rules. Resolve discrepancies
   before merging.
4. Squash-merge the reviewed tip from a clean main checkout. Confirm the staged tree matches
   the trial with `git write-tree` before committing. Stop on any mismatch. Record `done` with
   the actual squash commit and link to the evidence. Commit the records by explicit path.
   Then start what the owner named.

## Other lanes

Work another agent does in another repo (a modelling run through another host's CLI) takes the
same shape: a kickoff, a done check, a report, the owner's verdict. One writer per repo. It may run
beside a build session.

## Your own context

Keep each `Status:` current. Replace a superseded next action in place. Put lasting measurements,
verdicts and traps under the milestone and link to detailed findings on the branch.

After compaction or a change of host, reconcile the brief, live sessions, worktrees and Git
before acting. For a handoff, confirm the old writer has stopped. Give the replacement the same
branch and findings, last tested commit, checks still due, running services and next decision.
Resume at the unfinished step. A build awaiting the owner's verdict stays there. A background
job that is still running needs its result collected once. Reading wider than a file or two
goes to a reading subagent with one or two questions where available.

## Closing the run

When the brief's milestones are done, or the owner stops: for each session you started, its branch
merged or named as open in the brief, its dev server and browsers stopped, and any note it left
outside the repos moved into the repo it describes. Check that commits and evidence are retained
before removing a worktree or archiving its chat. Leave a dirty or busy worktree in place and
name it. Never force removal.
