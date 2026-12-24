# Approve tool use over the Agent's own stdin and stdout

ADR 0003 leaves an Agent unable to run most commands, because headless Claude Code has nobody to ask. Lodestar will become the one it asks. Every Agent starts with `--permission-prompt-tool stdio`, so Claude Code writes each question to stdout as a `control_request` line and waits for a `control_response` with the same `request_id` on stdin. The pane shows the question as an approval request on the pending tool call it is about, matched by `tool_use_id`, with controls to approve or deny it.

## Considered Options

- An MCP tool served by Lodestar is the documented use of `--permission-prompt-tool`, but needs a server in the app and a way to route each question to its session, for the same result.
- A `PermissionRequest` hook needs a helper program and a local socket. Hooks time out, and their input has no `tool_use_id` to match the pending tool call.
- An allowlist per Project (`--allowedTools`) asks nothing, so whatever was not foreseen stays denied. It can still be added later.

## Consequences

The `stdio` value is not in Claude Code's CLI reference, so a release may change it. A recording of the exchange belongs in the mapper fixtures, and the manual checklist gets a check for each `claude` upgrade. The seam carries approval requests and decisions, not control messages, so moving to the MCP tool would not touch the views.

A session with an open approval request needs a status of its own. Waiting for input would let the user send a message in the middle of a turn.

A question Lodestar cannot read must be denied and shown as an Error item, never ignored, or the Agent waits forever.

The permission mode stays `acceptEdits` from ADR 0003, so an Agent still edits and deletes files inside the Project without asking. Implementation is tracked in #26.
