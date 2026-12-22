# The kickoff

Claude desktop takes these two fields in `start_session`. For a single prompt, put the
background before the task. Use the receiving host's spelling of the `build` Skill.

## `background`

State only: what a stranger needs that the brief does not hold.

- The repos, and the brief's path.
- What is done and merged, with the main branch's commit.
- For a handoff, the existing worktree, branch, base, current tip, last tested commit and
  outstanding checks, services and decisions.
- What another lane is doing now, and what of its work stays untouched.

## `prompt`

```markdown
Build milestone <id>, "<title>", of `<brief path>`, with the `build` Skill. A coordinator started
you: your report goes to it, and the owner plays once, at the end. <id> only.

Read first (<total> KB of a 60 KB budget):
- `<file>`, <section or line range> (<n> KB)
Open anything else by range when a step needs it. If the milestone cannot be built inside the
budget, end your turn and say what you would split.

Work in <the new worktree assigned by the host, or its absolute path> on <branch>.
Check the worktree root, branch and HEAD against <expected commit> before editing. For a new
detached worktree at that commit, create <branch> there. Report a mismatch before proceeding.
<Setup from AGENTS.md and prerequisite command with expected result.> <Port and browser session
if used.> <For a handoff, the exact step to resume and the checks still due.>

Change only <expanded `Touches:` paths including findings>. <Standing contracts and owners.>
<For each shared path, your change, the other writer's change and the integration order.>
Report actual paths from <base>, including uncommitted work and both ends of moves.

Tight loop: `<the cheap check, as a command>`. <A value tuned by reading: where it is read live.>
Gate, once, at the end, about <total> minutes: `<the verify command and the done check's
commands, narrowed to what this milestone changes, each with its exact flags and minutes>`.
Run them as written. <Which checks need exclusive use and how to claim and release it.>
<Mine, after your report: the readings the brief marks so, by name.>

Findings go in `<a path in the repo>` on your branch, as you make them. That file takes the place
of any notes folder named below this kickoff.

Report as the `build` Skill says for a coordinator, with these readings: <the numbers the done
check asks for>. Leave running what the owner needs for the play, and say what you left.
I own the brief, verdict record and merge. Stop after the report.
```

## Filling it in

- **Pin the checkout.** Use skill and brief paths the builder can read from its checkout.
  Give the resolved source commit for a fresh start. On resumption give
  the existing branch tip and keep the original base separately. Omit unused fields.
- **Assign shared changes before launch.** Include the same agreement in each affected kickoff.
  For example, "A owns the installation section of README.md. B owns usage. A lands first."
  Without a clear assignment in the brief, wait for the overlap to land.
- **Measure the reading list.** `wc -c` each file or section and write the size beside it, with the
  total. 60 KB is a starting default, about a fifth of what unbounded build sessions read before
  their first commit; a repo that has learned a better figure keeps it in its `AGENTS.md`. A list
  over budget is cut, or the milestone is split with the owner.
- **Name sections and line ranges.** Where a milestone needs the lay of a code area, a map file in
  the repo (what each file holds, with line ranges) serves this kickoff and every later one. A
  reading subagent writes it once.
- **Name the two checks.** The tight-loop command and the gate, each as a command. A done check
  line with no command gets one here, or goes back to the brief. Where one part of a battery needs
  a second backend, name that part's own command: a flag on the whole battery runs all of it twice.
- **Findings stay in the repo.** A host may append a notes folder outside the repo to your kickoff
  (the desktop app did, 2026-12-18); the kickoff names the repo file as the one to use.
- **Leave the rest to `build`.** Its section for a session a coordinator started already covers
  the first look, the report's order, questions and what waits for the verdict.
