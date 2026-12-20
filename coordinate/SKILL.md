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

This needs a host where one session starts another and is woken by its report (the Claude desktop
app's `start_session`).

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
4. Ask the owner once: which milestones start now, and the model and effort build sessions run at.

Done when every open milestone carries both lines, every done check line says how it is shown, and
the owner has named the first starts.

## Starting a build

- A milestone starts when its `Starts after:` is met and the owner has named it.
- **Stacked:** one that waits on a merge may start from the branch of the session that just
  reported, while the owner plays that session's work.
- **Side by side:** two build at once only when their `Touches:` paths are disjoint.
- Every build session gets its own worktree, cut from the branch it builds on (`use_worktree`,
  `source_branch`): the main branch, or for a stacked start the reported branch. The main checkout
  stays on the main branch, yours. For a stacked start, write the commit it was cut from beside
  the milestone's `Status:` line (`git rev-parse <the reported branch>`).
- A fresh worktree holds nothing git ignores: dependencies, local settings, baseline shots. The
  repo's `AGENTS.md` says how to set one up; where it is silent, find out once and write it there.
- Write the kickoff from [`KICKOFF.md`](KICKOFF.md), read again at each kickoff.
- Start beside it whatever the brief allows in another lane. Then end your turn: the host wakes
  you when the session reports.

A message to a running session is read when its turn ends, and so is its reply (seen 2026-12-18).
Send one only where the answer can wait that long.

## On a report

1. Check what the report cannot show: the diff's scope against `Touches:`; the shots, with your
   own eyes; one reading taken independently where a number decides. A check whose output the
   report quotes stands as run.
2. Start a milestone the owner named for this report. If the host refuses a start on a turn that a
   report began, propose it as a card the owner clicks, or start it on the owner's next message.
3. Tell the owner what was built, in two lines; how to play it (the command, the addresses, what
   to judge at each); and the open points. A session's claim is passed on as the session's. A
   conclusion you draw from a report is checked in the repo first, or given as an inference.
4. End with one question whose first answer carries the verdict and the starts, one step ahead:
   "Pass; start <next>; start <the one after> when <next> reports."

## On the verdict

- **A pass.** Record the verdict under the milestone and set its `Status:` line, committed by
  explicit path. Squash-merge the branch from the main checkout, in the order the milestones
  started. Add any trap the milestone
  found to the brief's facts. Then start what the owner named.
- **A stacked branch after that merge** still carries the commits of the branch under it. Before
  its own merge, once its session has reported: `git -C <its worktree> rebase --onto main <the
  commit recorded at its start>`, then the verify command there.
- **A correction.** It goes as a message to the session that built the milestone, which holds the
  context. A session stacked on it hears of the fix at its next report and rebases the same way.
- **A verdict that changes a later milestone's design.** Fix the brief in place first. Tell the
  owner which running session it overtakes, and ask whether to stop it.

## Other lanes

Work another agent does in another repo (a modelling run through another host's CLI) takes the
same shape: a kickoff, a done check, a report, the owner's verdict. One writer per repo. It may run
beside a build session.

## Your own context

The brief is your memory: a verdict, a measured number or a trap goes into it when it is made.
After a compaction, read the brief's `Status:` lines and the host's list of linked sessions before
acting. Reading wider than a file or two goes to a subagent with one or two questions.

## Closing the run

When the brief's milestones are done, or the owner stops: for each session you started, its branch
merged or named as open in the brief, its dev server stopped, its worktree removed or named, and
any note it left outside the repos moved into the repo it describes.
