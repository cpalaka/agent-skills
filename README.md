# agent-skills

Hand-authored Skills for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), each
one a document you can read in one sitting. Most exist because something failed silently once and
the fix had to be written down. Codex reads them too where its `.agents/skills` root is linked at
the same directories.

A Skill is a `SKILL.md` (plus supporting files) that an agent host loads: implicitly when the
context matches its `description`, or explicitly as `/skill-name` in Claude Code and
`$skill-name` in Codex. Nothing here is a framework.

## Install

Per Skill, through the [`skills` CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add cpalaka/agent-skills -s domain-modeling
```

Repeat `-s` for each Skill you want; it takes several in one invocation.

Or clone once and symlink whichever Skills you want into your host's user skills directory. This
is what the author's own machines do, so a change in the clone is live in every host with no
reinstall step:

```sh
git clone https://github.com/cpalaka/agent-skills.git
cd agent-skills

ln -s "$PWD/domain-modeling" ~/.claude/skills/domain-modeling   # Claude Code
ln -s "$PWD/domain-modeling" ~/.agents/skills/domain-modeling   # Codex
```

### Setting up a clone

Git hooks are opt-in per clone, so run this once after cloning:

```sh
git config core.hooksPath .githooks
```

That arms two things:

- **`leak-guard`** (`pre-commit`, `commit-msg`, `pre-push`): blocks content that does not belong
  in a public repository. Run `.githooks/leak-guard.sh scan` by hand to audit the whole tree.
- **the backstop** (`post-checkout`, `post-merge`): warns when a checkout or merge leaves the
  working tree behind `main`, because a clone of this repo is usually also a live Skill install:
  the entries under `~/.claude/skills` and `~/.agents/skills` are symlinks into it, so landing on
  an older ref silently changes what your agent reads.

`core.hooksPath` is local config and is not tracked. A fresh clone has no hooks until someone
sets it.

## The Skills

### build

One of the two process Skills. Starts a build session from a brief in `docs/` or in a design repo the owner names: numbered milestones, each
with a done check, built in order from the brief's `Status:` lines. Where the owner's
play decides a milestone, it opens with a first look: the least that shows its picture, which the
owner accepts before the rest is built. Each is closed by the done check plus the project's verify
command. Each completed line gets a save point with the milestone in the commit subject.
Kept repos take a branch per ticket and squash locally once the milestone is done, after the
owner's play where feel matters; throwaways commit on `main`. A wrong brief is fixed in place,
never guessed around. It replaces a spec → tickets → implement chain with one file the owner
already writes.

A session started by a coordinator runs the same loop and reports to it: the coordinator keeps the
`Status:` line and the merge, and the owner plays once, at the end.

**When to use:** at the start of any build session, once the brief exists.

[`SKILL.md`](build/SKILL.md)

### coordinate

The other process Skill. One session runs a brief's build through build sessions the owner can
open, or through subagents in worktrees of their own: it writes each kickoff with a measured reading
list, checks each report for what the report cannot show, brings the owner one play per milestone,
and records the verdict. Agents check the brief itself before the first start, and code judged by
look, motion or input before the play. Each milestone says what it starts after (a verdict, a
merge, nothing) and which paths it touches, so a build can start from the branch the owner is still
playing, in its own worktree, and two run side by side only on disjoint paths unless the brief
assigns the overlap. The owner names every start, one step ahead.
Invoke `/coordinate` in Claude desktop or `$coordinate` in Codex with both Skills installed.
For Codex desktop, explicitly request the worktree chats and authorize follow-ups for the
named starts.

**When to use:** a settled brief with several milestones, when you want to give verdicts and
nothing else.

[`SKILL.md`](coordinate/SKILL.md) · [`KICKOFF.md`](coordinate/KICKOFF.md), the template for the
message that starts a build session · [Codex session handling](coordinate/CODEX.md) ·
[subagents, brief checks, reading ahead and reviews](coordinate/SUBAGENTS.md)

### domain-modeling

Keeps a project's domain language and decisions written down: `GLOSSARY.md` as the glossary, with
one-sentence what-it-IS definitions and `_Avoid_` lines for real in-repo collisions, and
`docs/adr/` for decisions that pass the three-gate test (hard to reverse, surprising without
context, a real trade-off). Refreshes scope the change set from git and exit cleanly when nothing
changed. Model-invoked: it fires when a term is coined or contested, or a decision is made.

**When to use:** terminology is being settled, `GLOSSARY.md` is missing or has drifted behind the
code, or a decision needs recording.

[`SKILL.md`](domain-modeling/SKILL.md)

## History

Until October 2026 this repository also shipped a spec-to-tickets-to-implementation pipeline
(`implement-run`, `implement-batch`, `multi-agent-policy`, `tracker-github`, `spec-review`), a
Chunk library of imported dev-process rules, pinned subagent seat definitions, and the
`init-project` engine that stamped projects onto all of it. They were retired in favour of the
`build` Skill and a brief per project. Four lesson Skills went with them (`verification-discipline`,
`sandbox-and-permissions`, `git-flow-squash`, `parallel-work`), condensed into the symptom table of
`claude-code-gotchas` (itself retired in December 2026), and `refresh-context` folded into `domain-modeling`, which replaced the
third-party Skill of that name. The glossary file was `CONTEXT.md` until 2026-10-23, when it
took upstream's name `GLOSSARY.md`. `git log` before that date has every file, and
[`docs/adr/`](docs/adr/) keeps the decisions as they were made.

On 2026-12-18 `claude-code-gotchas`, `godot-architecture-review`, `skill-updater` and the vendored
`unslop` were retired after a use audit: an ablation on four of the catalog's silent traps found no
difference with or without it, and the other three had gone unused. `git log` has every file.

## Docs

- [`GLOSSARY.md`](GLOSSARY.md): the domain glossary. Read it before renaming anything.
- [`AGENTS.md`](AGENTS.md): operating notes for working *in* this
  repo.
- [`docs/adr/`](docs/adr/): the architecture decisions, including the retired ones.

## License

MIT. See [LICENSE](LICENSE).
