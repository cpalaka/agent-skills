---
name: build
description: Build a project from its brief, one milestone at a time. Use when a brief with numbered milestones or tickets exists and the owner, or a coordinator's kickoff, asks to build or resume one.
---

# Build from the brief

You are starting a build session. The brief is the spec and the task list. Nothing else is. You
report to whoever started the session. If a coordinator sent the kickoff, read
[Started by a coordinator](#started-by-a-coordinator) first. Its instructions take precedence
over the owner-started loop, including where to commit and who writes the brief.

## The brief

A file in `docs/` (the grill's output, or a plan the owner wrote), or one in a design repo the
owner names. It holds the problem, the solution, the decisions, what is out of scope, and
**numbered milestones, each with a done check and a `Status:` line**. Read it before touching
code, along with `GLOSSARY.md` and the repo's `AGENTS.md`: whole when it is short; past about
20 KB, its preamble (how to work, the decisions, the facts), your milestone in full, and the
`Status:` notes of the milestones yours builds on. A kickoff that lists what to read first
replaces this list.

A brief in another repo is read-only apart from its `Status:` lines, which are committed there
by explicit path. What the steps below write into the brief (a verdict, a measured number, a
fix to the brief) goes where that brief says; where it does not say, in a file in this repo
that the hand-over names.

Kept repos may hold tickets instead: one file each in `docs/tickets/NN-slug.md`, with a
`Status:` line. Treat a ticket exactly like a milestone.

## Where to start

A kickoff that names a milestone starts there. Otherwise read each milestone's `Status:` line in
the brief (with tickets, each ticket's own). The `Status:` line is the only record of progress.
A repo that still keeps one in a "where the work stands" section of `AGENTS.md` gets it moved
first: copy each milestone's state into its `Status:` line, then delete the section.

Start at the first unfinished milestone. Match older wording by meaning (e.g. "not started"
means `ready`). Check the branch and `git log` for missing details. With no record, start at
milestone 1. Resume at the first unfinished step. Never rebuild work already done. A green
build awaiting the owner's verdict resumes at step 6. An accepted one resumes at step 7.

## Status lines

Replace the current line in place. Use `ready`, `building`, `blocked`, `awaiting verdict`,
`accepted` (merge pending) or `done`. A correction returns to `building`. Keep one next
action or blocker on an active line. Include branch and `base..tip` once known, and the last
tested commit if different. Keep the original cut for stacked work.

```markdown
Status: building | m2-import | c0a124d..81db739 | next test empty inputs | [evidence](#m2-results)
Status: done | 25ba345 | pass | [evidence](#m2-results)
```

On completion give the actual landing commit, verdict if applicable and a link to the
evidence heading. A line inside the landing commit cannot name it: give the tag
`landed/<branch>`, set on the branch's tip before the squash. Include kickoff, report and
merge times where required. Flag any exceptions or remaining follow-ups on the line. Omit
unknown or inapplicable fields. Keep the full verdict, measurements, tested revisions and
findings under the milestone or linked from it. Preserve that evidence when shortening a line.

## The loop

For each milestone, in order:

1. **First look.** Where the owner's play decides the milestone (step 6), build the least that
   shows its picture before anything else: on screen and playable, with no done check, probe
   or measured number behind it. The brief may name it. Look at it yourself by the project's
   visual channel, commit it and record the first look pending. Stop and give the owner
   five lines or fewer on how to open it and the one thing to judge. Their yes starts step 2.
   Anything else is the requirement for another first look. The owner corrects on sight, and
   a wrong picture costs least here.
2. Build the rest in a tight loop: after each change, the cheapest check that can go red for
   it. A milestone can outlast one context, and after a compaction only the repo and the brief
   are whole: commit at each line of the done check that is built, the milestone and the line
   in the subject, and put a draft, a measured number or a finding in a file when you make it.
   A commit here is a save point; the gate is step 3.
3. The gate: run its done check and the project's verify command once, now that the build is
   whole, each as the kickoff or the brief writes it. A second backend, a second platform or a
   wider set of cases runs where it is named there. Both green, or it is not done.

   On a red, rerun the failing case alone until you can name the cause: your change, a stale
   baseline, or another program using the machine. The whole check runs again only then. A cause
   still unnamed after three such reruns, or one whose fix is outside your paths, is a question
   for whoever started you. After a fix, run again what was red, then the verify command. A done
   check's owner play is step 6; everything else in it is green here.
4. Commit, with the milestone in the subject. Throwaway repos commit on `main`; kept repos
   work on a branch per ticket.
5. Update the milestone's `Status:` line in the brief or ticket. A green build is `awaiting
   verdict` if play is due. Otherwise use `accepted` if a merge remains or `done` if landed.
6. Where feel matters, stop and hand it to the owner at F5, naming the numbers they can change
   and where those live. Their verdict decides whether the
   milestone is done, and it goes into the brief under that milestone. A rejected milestone goes
   back to step 1 with the verdict as its requirement. On a pass, update the line as in step 5.
   Where the project keeps an outbox to a design repo (`docs/to-design.md`), append the
   accepted milestone's entry in the form the file's head gives, in the verdict commit.
7. In a kept repo, land the milestone as one commit after acceptance: tag the branch's tip
   `landed/<branch>`, squash-merge it locally, and put the verdict where required and the
   `Status:` line, now `done`, in that same commit. A brief in another repo is committed there,
   once, after the landing.
8. Go on to the next milestone. The `Status:` lines carry the state, so a fresh session
   resumes as well as this one.

**When the brief is wrong or silent, fix the brief in place.** Never guess silently and never
trim the thing a milestone exists to test. A superseded decision is rewritten where it stands,
not appended below.

## Started by a coordinator

The coordinator stands where the owner stands in the loop, and it keeps the brief's records. Its
kickoff names your milestone, what to read first, the paths you may change and the file your
findings go in. Build that one milestone. Use only the assigned worktree for edits, commands
and commits. Check its root, branch and HEAD against the kickoff before editing. If the host
left a fresh worktree detached at the expected commit, create the assigned branch there. Report
any other mismatch. Leave the coordinator's checkout and the brief alone.

On a handoff, reconcile the kickoff with the branch's commits, working tree and findings.
Resume at the first unfinished step. Collect any pending check's result before repeating it.
If only the owner's verdict is pending, report the existing build for play without rebuilding.

- Step 1: build the first look, judge it yourself against the brief, commit it and go on.
- Steps 2 to 4 as written, on the assigned branch. Write measurements and findings as you
  make them. Respect the assigned part of each shared path. Stop and report a needed change
  outside your assignment before making it. Stage by explicit path.
- At each report, list the actual changes from the assigned base to your tip
  (`git diff --name-status --no-renames <base> <tip> --`) and any outstanding work
  (`git status --porcelain=v1 -uall --no-renames`). Include new files, deletions and
  both ends of moves. Identify your changes within shared files and flag any deviation.
- Before the gate and the report, account for any corrections received. Respect the kickoff's
  exclusive checks. Say when the last such job has ended, including any follow-up run.
- Steps 5 and 7 are the coordinator's: the `Status:` line, the verdict's record and the merge.
- Step 6 ends the turn. Report the branch and commit, then each done check line with its
  output and what was skipped or is still running. Identify the tested tree and any changes
  since the checks. Give the play command, addresses and what to judge, then any gaps in the
  brief. Name the findings file, any running services and the next unfinished step, if any.
  The coordinator decides what comes next.
- A brief that is wrong or silent goes into the report; the coordinator fixes the brief.
- A question you cannot settle: commit what you have and end your turn with the question as your
  report. Delivery can wait until the end of a turn.
- Treat a correction from the coordinator as the requirement for another pass through steps
  2 to 4 and 6 on this branch. Step 5 remains the coordinator's. Stop after the report.

## Unattended runs

When the owner says to run several milestones unattended, the run is one unit on one branch (a
kept repo names the branch for the run, not for a ticket).

- For each milestone in order, do steps 2 to 5. Commit the `Status:` line with
  the milestone. Skip steps 1, 6 and 7: the owner is not there to look.
- Step 5 records a milestone with no owner play as `accepted` pending the run's merge,
  and one with an owner play as `awaiting verdict`.
- At the end, hand over one list: each play that is waiting, by milestone, with the numbers worth
  changing. That list is the session's closing line.
- A rejected milestone is fixed on the same branch, with the verdict as its requirement. Then
  re-run the done check of every later milestone, and the verify command, because they were built
  on top of it; one that goes red is reopened.
- Squash-merge the branch once every waiting verdict is accepted, with the milestones it covers
  in the subject. A run with no play waiting is squash-merged at its end. Record each
  milestone as `done` with that landing commit.

## Ending a session

In a session the owner started, make every `Status:` line in the brief true: what landed, what
is open, where the next milestone resumes. Write no dated note; a measured number or a verdict
goes in the brief under its milestone. End with one line the owner can paste to start the next
session.

## Not here

No tracker, no reviewer seats of your own (a coordinator may have your finished code reviewed and
send you the faults), no gates beyond the verify command and the owner's look and play, no closing
records. A small change the owner asks for directly, once a milestone is accepted, is not a
milestone: build it, run the verify command, commit. When milestones are independent and you want them built in parallel, ask the owner for a
coordinator session (the `coordinate` Skill, where it is installed) rather than coordinating
subagents yourself.
