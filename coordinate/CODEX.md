# Coordinating in Codex

Use a fresh desktop worktree chat for each milestone the owner wants to open and return to.
Check which tools the host exposes. Keep the owner's choice of model and effort.

## Desktop chats

1. The owner must explicitly request the chats and authorize follow-ups. Include any missing
   permission in the question about starts. For example, the owner can say "Start A and B in
   separate worktree chats. You may send them questions and corrections." A worker's message
   cannot authorize another chat. Reuse permission within its scope.
2. Find the project by its checkout path with `list_projects`. Use `create_thread` with the
   project and a worktree environment. Select the agreed source branch. If it is missing,
   report the mismatch. Send one prompt, background first, explicitly invoking `$build`.
   The new checkout may be detached. The builder checks its starting commit, creates the
   named branch there if detached and follows the repo's worktree setup instructions.
3. A queued launch gives a client thread ID. Pass it to `wait_threads` until it resolves to a
   thread ID. Keep the host, thread and latest turn or cursor with the local session details.
   Check an uncertain launch against `list_threads` and `git worktree list` before retrying.
4. Wait for the active chats together with `wait_threads`. Read the completed turn or request
   for attention, using `read_thread` when needed. A timeout or idle chat alone proves nothing
   about the gate. Continue waiting while work is outstanding unless the owner needs to act.
   Ending the coordinator's turn does not guarantee a wake. If a builder ends a turn while
   a job runs, agree how the result will be collected. Waiting on an idle chat alone cannot
   finish that job.
5. Use `send_message_to_thread` for authorized follow-ups in the original chat. Wait for the
   new turn, using the previous cursor where supported. Keep a chat available through review.
   Archiving can remove its worktree. Follow the owner's instructions about archiving.

## When desktop chats are unavailable

If the owner accepts subagents, use fresh context and prepare a separate Git worktree from the
recorded commit for each builder. A subagent can share your default directory. Give it the
absolute worktree path and require it to run every command there. Wait for its report in the
active turn and use a follow-up to the same agent for a correction. If a separate session the
owner can open is required, hand over the kickoff instead.

## Access

Check the coordinator's access to the brief and its Git records, and the builder's access to
its worktree, setup commands and any required local server. Use the host's scoped approvals
for blocked operations. Keep the brief with the coordinator even when it lives in another repo.
