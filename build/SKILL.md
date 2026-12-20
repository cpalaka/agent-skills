---
name: build
description: Build a project from its brief, one milestone at a time. Use when a brief with numbered milestones or tickets exists and the owner, or a coordinator's kickoff, asks to build or resume one.
---

# Build from the brief

You are starting a build session. The brief is the spec and the task list. Nothing else is. You
report to whoever started the session: the owner, or a coordinator session whose kickoff says so.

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

Start at the first milestone not recorded as done. If it is recorded as partly built, resume at
the first unfinished part its line names, and never rebuild a part recorded as done. A milestone
recorded as built and awaiting the owner's verdict resumes at step 6 and is not rebuilt. With no
record in either place, start at milestone 1. Read `git log` as well: a milestone's commits name
the lines of its done check that are already built; step 3 proves them.

## The loop

For each milestone, in order:

1. **First look.** Where the owner's play decides the milestone (step 6), build the least that
   shows its picture before anything else: on screen and playable, with no done check, probe
   or measured number behind it. The brief may name it. Look at it yourself by the project's
   visual channel, commit it, then stop and hand it to the owner in five lines or fewer: how
   to open it and the one thing to judge. Their yes starts step 2; anything else is the
   requirement for another first look. The owner corrects on sight, and a wrong picture costs
   least here.
2. Build the rest in a tight loop: after each change, the cheapest check that can go red for
   it. A milestone can outlast one context, and after a compaction only the repo and the brief
   are whole: commit at each line of the done check that is built, the milestone and the line
   in the subject, and put a draft, a measured number or a finding in a file when you make it.
   A commit here is a save point; the gate is step 3.
3. The gate: run its done check and the project's verify command once, now that the build is
   whole. Both green, or it is not done. After a fix, run again what was red, then the verify
   command. A done
   check's owner play is step 6; everything else in it is green here.
4. Commit, with the milestone in the subject. Throwaway repos commit on `main`; kept repos
   work on a branch per ticket.
5. Update the milestone's `Status:` line in the brief (or the ticket's), naming any part left
   unbuilt and where to resume.
6. Where feel matters, stop and hand it to the owner at F5, naming the numbers they can change
   and where those live. Their verdict decides whether the
   milestone is done, and it goes into the brief under that milestone. A rejected milestone goes
   back to step 1 with the verdict as its requirement; an accepted one gets its step 5 record
   updated to done. Where the project keeps an outbox to a design repo (`docs/to-design.md`),
   an accepted milestone also appends its entry there, in the form the file's head gives, in
   the same commit as the verdict.
7. Kept repos: squash-merge the branch locally once the milestone is done. Where step 6 applies, that is after the owner's verdict, never
   before, with the verdict and the `Status:` line committed on the branch first.
8. Go on to the next milestone. The `Status:` lines carry the state, so a fresh session
   resumes as well as this one.

**When the brief is wrong or silent, fix the brief in place.** Never guess silently and never
trim the thing a milestone exists to test. A superseded decision is rewritten where it stands,
not appended below.

## Started by a coordinator

The coordinator stands where the owner stands in the loop, and it keeps the brief's records. Its
kickoff names your milestone, what to read first, the paths you may change and the file your
findings go in. Build that one milestone.

- Step 1: build the first look, judge it yourself against the brief, commit it and go on.
- Steps 2 to 4 as written, with each measured number and each finding in the findings file when
  you make it.
- Steps 5 and 7 are the coordinator's: the `Status:` line, the verdict's record and the merge.
- Step 6 is your report, and it ends your turn. In order: the branch and the commit; each line of
  the done check with its output; what was not run; how the owner plays it (the command, the
  addresses, what to judge at each); what the brief got wrong. End there: the reader is a session,
  and it decides what comes next.
- A brief that is wrong or silent goes into the report; the coordinator fixes the brief.
- A question you cannot settle: commit what you have and end your turn with the question as your
  report. The coordinator reads a message when your turn ends, and you read its answer the same
  way.
- A correction after the owner's verdict arrives as a message to this session. It is the
  requirement for another pass through steps 2 to 6.

## Unattended runs

When the owner says to run several milestones unattended, the run is one unit on one branch (a
kept repo names the branch for the run, not for a ticket).

- For each milestone in order, do steps 2 to 5. Commit the `Status:` line with
  the milestone. Skip steps 1, 6 and 7: the owner is not there to look.
- Step 5 records a milestone with no owner play as done, and one with an owner play as **built,
  awaiting verdict**.
- At the end, hand over one list: each play that is waiting, by milestone, with the numbers worth
  changing. That list is the session's closing line.
- A rejected milestone is fixed on the same branch, with the verdict as its requirement. Then
  re-run the done check of every later milestone, and the verify command, because they were built
  on top of it; one that goes red is reopened.
- Squash-merge the branch once every waiting verdict is accepted, with the milestones it covers
  in the subject. A run with no play waiting is squash-merged at its end.

## Ending a session

In a session the owner started, make every `Status:` line in the brief true: what landed, what
is open, where the next milestone resumes. Write no dated note; a measured number or a verdict
goes in the brief under its milestone. End with one line the owner can paste to start the next
session.

## Not here

No tracker, no reviewer seats, no gates beyond the verify command and the owner's look and play, no closing
records. A small change the owner asks for directly, once a milestone is accepted, is not a
milestone: build it, run the verify command, commit. When milestones are independent and you want them built in parallel, ask the owner for a
coordinator session (the `coordinate` Skill, where it is installed) rather than coordinating
subagents yourself.
