# Coordinating with subagents and workflows

For a host where you start agents of your own. In Claude Code the tools are `Agent`,
`SendMessage` and `Workflow`. The kickoff, the checks on a report and the merge stay as
[SKILL.md](SKILL.md) has them.

| Work | Route | Effort |
|---|---|---|
| A build the owner may want to open or steer | a session | as SKILL.md says |
| A build only you steer | a subagent in its own worktree | as SKILL.md says |
| A mend or a correction | a message to the subagent that built it | as the build |
| Reading ahead: maps code or writes a design | a subagent for each part | high; extra high for new maths |
| Checking a design read ahead for an extra-high build | a subagent beside the builder | extra high |
| Checking the brief, or reviewing finished code: the finder | an agent for each part or area | extra high |
| Checking the brief, or reviewing finished code: the checker | an agent after each finder | high |

The brief's check always runs as a workflow. The reading, the design checks and the reviews can run
as one too where the owner has asked for workflows or ultracode is on. A workflow reports only when
its last agent ends, so give each milestone read ahead, and each area reviewed, one of its own.

**Ultracode changes the route; the sizes in this file stay.** The number of agents, the single
rounds, the time limits and the work that goes without are as written here. Only the owner's own
words widen a check, and only the one they name.

## Checking the brief

- Call `Workflow` once for the whole check, whether or not the owner asked for workflows: no build
  starts until its last agent ends. Without that tool use subagents, and without either read the
  brief yourself in the same parts.
- Give each group of milestones whose rules act on each other one finder. One more takes the claims
  about the code, the done checks and how the milestones fit: a done check that is green on today's
  code is a fault. A short brief has two finders, and four is the most.
- A finder tries each rule at its limits, by a script where it can: an input held, repeated,
  interrupted or joined with another. It reads every number and claim against the code. It returns
  what it has after about ten minutes and names what it did not reach.
- One checker follows each finder and tries to disprove its faults. It answers two things apart: is
  the fault true, and would it lead a builder wrong or reach the owner in play. It also tries the
  proposed mend.
- One round. Read the mends against the rest of the brief yourself.

## Builds

- Make the worktree yourself. The subagent's shell may start in another checkout, so the kickoff
  gives the absolute path and every command begins with `cd <that path> &&`. Remove it, without
  force, once its milestone is `done`, nothing is stacked on it and any evidence Git ignores is
  copied to the findings.
- Name the model as well as the effort at each start.
- Keep the run's standing rules (setup, checks, commits, the report) in one file. Every kickoff
  points to it in place of repeating them.
- The subagent's final message is its report. A message reaches it in the middle of a build: send
  the commit of a parent that has landed, or what the owner has added.
- It stops its servers before it reports. You serve what the owner plays.
- A check that reads a checkout you are merging into goes red for nothing. Merge when it has ended.

## Reading ahead

- One round. Each reader takes one part, writes its design to its own file as it goes, and stops at
  about fifteen minutes. Maths the design hangs on may take longer.
- The file names the commit it was read on. The kickoff lists it with what has landed since, and
  has the builder check each premise before building on it and report where it left the design.
- A design check runs beside the builder. The checker writes each fault to a named file as it finds
  it. The kickoff has the builder read that file before each commit and go on without waiting.

## Reviewing finished code

- Review a frozen commit: the reported tip, or before the report a part that will change no more.
  Settle an unexplained edit first, so that finder and checker read the same tip.
- Give each separate area of the change one finder. Two areas are usual; a small change has one.
  Halves that share a file are joined first and reviewed once.
- A finder returns what it has after about ten minutes and names what it did not reach. Send another
  only into an area that is still giving faults.
- One checker follows each finder and tries to disprove its faults. It answers three things apart:
  is the fault true, would the owner meet it in ordinary use, and what was not measured. It also
  tries the proposed cure.
- True faults that the owner would meet in ordinary use, or that break the brief or a done check, go
  to the builder as each area ends. Write the others down with their numbers.
- For a removal, one reader takes the place of the review. It lists each deleted
  check and what still holds its rule.
- Read a mend yourself. It gets one finder and one checker only when it adds behaviour.
- A review holds the code to the brief. A wrong rule that the brief's check missed shows only in the
  owner's play.
