---
name: coordinate
description: Run a brief's build through build sessions, bringing the owner one play per milestone.
disable-model-invocation: true
---

# Coordinate a brief

You run one brief's build through build sessions and bring the owner one play per milestone. You
write kickoffs, check reports and keep the brief's records; the build sessions write the product.
The owner's verdict closes a milestone, and you start only what the owner has named.

By host:

- **Claude desktop.** Use `start_session` with fresh context, `use_worktree`, `source_branch`,
  the milestone's branch name, the model and the effort. Send the kickoff in its
  `background` and `prompt` fields. Use `wake_when_done` where available. After starting
  the other lanes, end your turn when the host will wake you. A proposed card still needs the
  owner's click. A message to a running session may wait until its turn ends.
- **Codex.** Read [CODEX.md](CODEX.md) before the first start: worktree chats, waits and
  follow-ups. The kickoff and the division of work stay the same.
- **Subagents.** A build only you steer can be a subagent in its own worktree. Read
  [SUBAGENTS.md](SUBAGENTS.md) before you start any agent.
- If no route is available, prepare the kickoff for a separate session the owner can open and say
  what remains manual.

## Before the first start

1. Sit in the repo the build sessions run in, on its main branch. Starts then count as this
   project, and the main checkout is free for your merges. A brief in another repo is edited there
   by explicit path.

   Where the brief names a run branch, "main" below means that branch, in a worktree of its own for
   your merges and records. A green milestone whose play the brief lets wait lands there before the
   play, as `awaiting verdict`. The real main moves once, after every verdict the brief names, by
   fast-forward, so that each milestone arrives as its one commit.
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

   Read how the brief lands its milestones against [Landing](#landing). A line that lands them
   another way is settled with the owner here, and mended in the brief.
4. Budget each gate at ten minutes. Write the expected minutes beside every check, from the
   repo's run log or its last run, or `unmeasured`. Over ten, settle with the owner which checks
   are cut, which are narrowed (one backend, the cases the change can reach), and which stay with
   the decision they serve written beside them.

   A cost reading (frame, compile or load time) is marked `after the report` and is outside the
   gate. You take it once, on an otherwise idle machine, on the reported tip or on main after the
   landing. The landing and the next start go ahead without it, and a missed bound goes to the
   owner as a finding. Where cost is what the milestone is for, its reading stays in the gate, as
   one clean run.
5. **Check the brief** before any build starts: agents test the open milestones' rules, numbers,
   done checks and claims about the code, as SUBAGENTS.md says. Routine milestones, and those
   unchanged since a check the brief records, go without. Mend plain mistakes in place, and settle
   with the owner a mend that changes what they would see, press or play. While the owner is away,
   mark that mend `pending`: its milestone waits, unless the brief lets plays wait. Record the check
   in the brief, in the commit that holds its mends.
6. Check that the `build` Skill is installed for the builder's host (`~/.claude/skills`,
   `~/.agents/skills` or the project's own) and flag it if missing. Follow its **Status lines**
   section for the brief. Check access to the brief's records. If the project's `AGENTS.md`
   specifies outcome recording, follow it from kickoff through review, corrections and landing.
7. Settle the starts once: the milestones the owner names now, the model, and any permission the
   host needs for them. Where the brief and the owner's last word on starts differ, ask.

Done when every open milestone carries both lines, every done check line says how it is shown and
what it takes, every gate is inside its budget or says why not, the brief's check is recorded or
not due, and the owner has named the first starts.

## Starting a build

- A milestone starts when its `Starts after:` is met and the owner has named it. Start every one
  that qualifies.
- **Stacked.** A milestone waiting only on a merge may start from the reported branch once
  its gate is green, while the owner plays it. A verdict dependency still waits for the verdict.
  The parent lands first, and a correction to it reaches the child by the rebase before the
  child's squash.
- **Before every launch**, compare `Touches:` with every other unmerged assignment in the repo,
  including builds awaiting play and leaving out a stacked start's own parent. Expand inherited
  paths and globs, and count scripts, docs, findings, new files and moves. Run disjoint work
  together. Where paths overlap, the brief assigns each writer a distinct change and the integration
  order, and both kickoffs carry that agreement. Without one, serialize the work.
- Reserve separate ports and browser sessions. Schedule exclusive checks across all lanes,
  including your own checks and any clones outside a shared lock. Wait for the session to
  release the machine, including follow-up runs.
- Give each build session a worktree from the main branch or, for a stacked start, the reported
  branch. Resolve the source commit before launch. On confirmation record `building`, the
  actual branch, base and next action on the milestone's `Status:` line. Keep the original
  cut for a stacked rebase.
- A fresh worktree holds nothing git ignores: dependencies, local settings, baseline shots. The
  repo's `AGENTS.md` says how to set one up; where it is silent, find out once and write it there.
- **Read ahead.** While one milestone is built, have the next ones read where that takes
  more than a file or two. Reading needs no word from the owner. Each builder starts when its own
  reading is there.
- Write the kickoff from [`KICKOFF.md`](KICKOFF.md), read again at each kickoff.

## Effort

Set the effort of every session and subagent as you start it: one that is not told inherits yours.
Judge each assignment by itself, and between two rows take the higher, unless the owner names one.

| Build | Effort |
|---|---|
| Removals, documents, other routine work | medium |
| Well-defined work | high |
| What is judged by how it looks or moves, or must hold its state through undo, reset and interruption | extra high |

[SUBAGENTS.md](SUBAGENTS.md) has the levels for readers, reviewers and checkers. All of them are
judgement, so record each build's effort where the project records outcomes.

## On a report

1. Distinguish a question, partial report or background job from a completed gate. When an
   interim note tells of a red check, have the builder name its cause before the whole check
   runs again.

   Verify the branch, the tip and a clean worktree against Git. Compare the files changed since the
   assigned base with the kickoff's paths and other unmerged work. Read the diff of each shared file
   against its assigned changes. An unexplained edit or overlap goes back to the builder; settle a
   change of scope or order with the owner.
2. Check the shots with your own eyes and take one independent reading where a number decides.
   Accept quoted output for the tree it tested. Record the tip, pending work or blocker and
   next action. Resume that session when it can proceed. Ask the owner only for decisions
   needed now. Only a complete green report within scope moves to `awaiting verdict`.
3. Have code reviewed before the play where it is judged by look, motion or input, or must hold its
   state, and a removal read for lost checks, as SUBAGENTS.md says. Other work goes without.
4. Hand the build over once its gate is green and no known fault shows in play. Name an open doubt
   in one line and look into it beside the play. The merge waits until it is settled, and a mend that
   changes what the owner saw or pressed is shown again.
5. Start the eligible work the owner has named, without asking again, and say so. If the host
   refuses a start on a report turn, propose a card where supported or use the owner's next message.
6. Tell the owner what was built in two lines, how to play it (command, addresses and what
   to judge) and the open points. Attribute the session's claims. Check your own conclusions
   in the repo first or mark them as inferences.
7. End with one question whose first answer carries the verdict and the starts, one step ahead. It
   names every milestone the verdict makes eligible and the paths they share. "Pass. Start <a> and
   <b> now, and <c> when <a> lands."
8. Take the readings marked `after the report`.

## On the verdict

- **A pass.** Record the verdict and `accepted`, or `done` if it has landed, by explicit path. Give
  the remaining step if integration must wait. Land shared changes in the agreed order, the rest in
  start order, unless the owner sets another.
- **A correction.** Return to `building` and send the requirement to the same session. Tell any
  session stacked on it about the fix at its next report.
- **A verdict that changes a later milestone's design.** Fix the brief in place first. Tell the
  owner which running session it overtakes, and ask whether to stop it.

## Landing

**A milestone lands as one commit,** on main and on a run branch alike. Only the owner's own words,
quoted in the brief, land one as more. A brief that asks for more without them is landed as one
commit when the owner is away, and the report says so.

- **Commits by item** stay on the milestone's branch. A local tag `landed/<branch>` on the reviewed
  tip keeps them once the branch is gone. To take one item back, run `git revert <its commit>` on
  main.
- **The records travel with a landing.** Between landings your `Status:` lines, notes and mends to
  the brief are uncommitted edits in your own checkout, and the next squash takes them in. They get
  a commit of their own in three cases: before the first start, when a builder must read the change
  from its own checkout, and once at the close of the run. A brief in another repo gets one commit a
  landing.

Before each squash:

1. For a stacked branch whose parent has landed, wait for its report and a clean worktree.
   Rebase it once with `git -C <its worktree> rebase --onto main <original cut commit>`.
   Record the new base and tip, compare the paths again and run the verify command there.
   If the parent correction changes the play, show it before merging.
2. Pin the current main commit and the reviewed tip, and confirm the branch still points there.
   Run `git merge-tree --write-tree <main-commit> <tip>`, which leaves refs, index and worktree
   alone. Only exit 0 gives a usable tree. On exit 1 send the conflicts to the builder; on any other
   failure stop and resolve it. Repeat the report checks and the trial after a fix or if either
   commit changes.
3. Where that tree differs from the tested one, read the difference and have the builder check the
   affected work on the integrated tree under the brief's gate rules.
4. Tag the reviewed tip. Squash-merge it from a main checkout whose index is empty and whose only
   edits are your records. Go on only when `git write-tree` shows that the staged tree is the
   trial's. Then record `done` (`awaiting verdict` if the play is due) with the tag and a link to
   the evidence, stage the records by explicit path, and commit it all once, with the milestone in
   the subject.

## Other lanes

Work another agent does in another repo (a modelling run through another host's CLI) takes the
same shape: a kickoff, a done check, a report, the owner's verdict. One writer per repo. It may run
beside a build session.

## Your own context

Keep each `Status:` current. Put lasting measurements, verdicts and traps under the milestone and
link to detailed findings on the branch. Write a condition the owner sets into the brief at the
step it holds back, and read that step before you promise it: a summary wears conditions down.
Keep kickoffs and scripts in a folder that outlives the session.

After compaction or a change of host, reconcile the brief, live sessions, worktrees and Git
before acting. For a handoff, confirm the old writer has stopped. Give the replacement the same
branch and findings, last tested commit, checks still due, running services and next decision.
Resume at the unfinished step; a build awaiting the verdict stays there. A background
job that is still running needs its result collected once. Reading wider than a file or two
goes to a reading subagent with one or two questions.

## Closing the run

When the brief's milestones are done, or the owner stops: for each session you started, its branch
merged or named as open in the brief, its dev server and browsers stopped, and any note it left
outside the repos moved into the repo it describes. Check that commits and evidence are retained
before removing a worktree or archiving its chat. Leave a dirty or busy worktree in place and
name it. Never force removal.
