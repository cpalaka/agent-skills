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
4. Check for `build/SKILL.md` under the builder's host skill directory (`~/.claude/skills` or
   `~/.agents/skills`) or its project skills. If missing, flag the missing Skill before launch.
   Check access to the brief's records. Ask once for any missing choices about starts, model
   and effort, together with any permission the host needs to launch and contact the sessions.

Done when every open milestone carries both lines, every done check line says how it is shown, and
the owner has named the first starts.

## Starting a build

- A milestone starts when its `Starts after:` is met and the owner has named it.
- **Stacked.** A milestone waiting only on a merge may start from the reported branch once
  its gate is green, while the owner plays it. A verdict dependency still waits for the verdict.
- **Side by side.** Expand inherited `Touches:` and include scripts, docs and findings.
  Run disjoint builds together. Where the brief explicitly allows shared paths, name who owns
  each change and which branch integrates second. Otherwise serialize the overlap.
- Reserve separate ports and browser sessions. Schedule exclusive checks across all lanes,
  including your own checks and any clones outside a shared lock. Wait for the session to
  release the machine, including follow-up runs.
- Give each build session a worktree from the main branch or, for a stacked start, the reported
  branch. Resolve the source commit before launch. Record the actual base and branch with the
  milestone's `Status:` once the start is confirmed. Keep the original cut for a stacked rebase.
- A fresh worktree holds nothing git ignores: dependencies, local settings, baseline shots. The
  repo's `AGENTS.md` says how to set one up; where it is silent, find out once and write it there.
- Write the kickoff from [`KICKOFF.md`](KICKOFF.md), read again at each kickoff.
- Start the other named, eligible lanes. Follow the host's instructions above for receiving reports.

## On a report

1. Distinguish a question, partial report or background job from a completed gate. Check the
   reported branch and commit against Git, the diff against `Touches:`, the shots with your own
   eyes and one independent reading where a number decides. Accept quoted output for the tree
   it tested. Resolve missing evidence and scope changes before asking for a verdict.
   If work remains, record what is pending and resume that session when it can proceed.
   Ask the owner only for decisions needed now. Defer the play and verdict until the gate passes.
2. Start only eligible work the owner named for this report. If the host refuses a start on a
   report turn, propose a card where supported or use the owner's next message.
3. Tell the owner what was built, in two lines; how to play it (the command, the addresses, what
   to judge at each); and the open points. A session's claim is passed on as the session's. A
   conclusion you draw from a report is checked in the repo first, or given as an inference.
4. End with one question whose first answer carries the verdict and the starts, one step ahead:
   "Pass; start <next>; start <the one after> when <next> reports."

## On the verdict

- **A pass.** Record the verdict and update `Status:` by explicit path. If the merge must wait,
  say what remains. Before merging, confirm the reviewed tip and keep unrelated edits and
  staged files out of the squash. If main moved, compare the proposed tree with the tested
  tree. Have the builder resolve conflicts and check affected work on the integrated tree
  under the brief's gate rules.
  Squash-merge from the main checkout in start order unless the owner sets another order.
  Record the actual merge commit and any trap in the brief. Commit the records by explicit
  path. Then start what the owner named.
- **A stacked branch after that merge** still carries the commits of the branch under it. Once
  its session has reported and its worktree is clean, rebase it once before its own merge with
  `git -C <its worktree> rebase --onto main <original cut commit>`. Run the verify command there
  and record the new tip. If the parent correction changes the play, show it before merging.
- **A correction.** It goes as a message to the session that built the milestone, which holds the
  context. A session stacked on it hears of the fix at its next report and rebases the same way.
- **A verdict that changes a later milestone's design.** Fix the brief in place first. Tell the
  owner which running session it overtakes, and ask whether to stop it.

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
