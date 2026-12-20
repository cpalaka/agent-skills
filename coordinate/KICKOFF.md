# The kickoff

The message that starts a build session. `start_session` takes it in two fields.

## `background`

State only: what a stranger needs that the brief does not hold.

- The repos, and the brief's path.
- What is done and merged, with the main branch's commit.
- What another lane is doing now, and what of its work stays untouched.

## `prompt`

```markdown
Build milestone <id>, "<title>", of `<brief path>`, with the `build` Skill. A coordinator started
you: your report goes to it, and the owner plays once, at the end. <id> only.

Read first (<total> KB of a 60 KB budget):
- `<file>`, <section or line range> (<n> KB)
Open anything else by range when a step needs it. If the milestone cannot be built inside the
budget, end your turn and say what you would split.

Before any edit: <set up the worktree, as the repo's AGENTS.md says>. <The milestone's needs, as a
command and its expected result>. Your port: <n>.

You may change: <the milestone's `Touches:` paths>. <A standing contract, and whose it is.>

Tight loop: `<the cheap check, as a command>`. <A value tuned by reading: where it is read live.>
Gate, once, at the end: `<the verify command and the done check's commands, narrowed to what
this milestone changes>`.

Findings go in `<a path in the repo>` on your branch, as you make them. That file takes the place
of any notes folder named below this kickoff.

Report as the `build` Skill says for a coordinator, with these readings: <the numbers the done
check asks for>. Leave running what the owner needs for the play, and say what you left.
```

## Filling it in

- **Measure the reading list.** `wc -c` each file or section and write the size beside it, with the
  total. 60 KB is a starting default, about a fifth of what unbounded build sessions read before
  their first commit; a repo that has learned a better figure keeps it in its `AGENTS.md`. A list
  over budget is cut, or the milestone is split with the owner.
- **Name sections and line ranges.** Where a milestone needs the lay of a code area, a map file in
  the repo (what each file holds, with line ranges) serves this kickoff and every later one. A
  reading subagent writes it once.
- **Name the two checks.** The tight-loop command and the gate, each as a command. A done check
  line with no command gets one here, or goes back to the brief.
- **Findings stay in the repo.** A host may append a notes folder outside the repo to your kickoff
  (the desktop app did, 2026-12-18); the kickoff names the repo file as the one to use.
- **Leave the rest to `build`.** Its section for a session a coordinator started already covers
  the first look, the report's order, questions and what waits for the verdict.
