# Cloud reviewers

Qoder Cloud Agents sessions, one per model. A session cannot override its agent's model, so each seat is its own agent.

## Resources

| Seat | Agent | Model | Agent ID |
|---|---|---|---|
| kimi | `brs-reviewer-kimi` | Kimi-K3.1-Pro (`kmodel_latest`, effort high) | `agent_00xx7c03lsyrkhb7wy8r` |
| glm | `brs-reviewer-glm` | GLM-5.4 (`gmodel_latest`, effort high) | `agent_00xx7c2mc40lc9ki13du` |
| deepseek | `brs-reviewer-deepseek` | DeepSeek-V4-Pro (`dmodel`, effort high) | `agent_00xx7c3n13fupr48qh0o` |
| qwen | `brs-reviewer-qwen` | Qwen4-Max (`qmodel_latest`, effort high) | `agent_00xx7c4m75ssg64ly0ul` |

Environment `brs-review-environment`: `env_00xx7an2q0ikhqn0l6xq`

Roster: normal = kimi. Huge = kimi + glm + deepseek + qwen.

If an ID no longer resolves, call `mcp__qca__list_agents` and match the `brs-reviewer-*` names; call `mcp__qca__list_environments` for the environment. Never invent an ID.

## Token

`create_session` needs `authorization_token` inline for a repository mount, and no vault reference exists for it. Ask the user to paste a **fine-grained GitHub token, Contents: Read only, scoped to the repositories under review**, once per session, and use it only in the `create_session` call. Never write it to a file, memory, a commit or a log line. If the user declines, run local reviewers only and say so.

## Before dispatch

Commit and push the branch the reviewers will read:

- on your own feature branch → commit and push that branch;
- on main or a shared branch → create `review/<date>-<slug>`, commit, push, then return to where you were with the working tree intact.

Never push main. Ask before pushing.

## Create the session

`mcp__qca__create_session`:

```json
{
  "agent": "agent_00xx7c03lsyrkhb7wy8r",
  "environment_id": "env_00xx7an2q0ikhqn0l6xq",
  "title": "review <slug> <seat>",
  "resources": [
    {
      "type": "github_repository",
      "url": "https://github.com/<owner>/<repo>.git",
      "authorization_token": "<token the user pasted>",
      "mount_path": "/workspace/repo",
      "checkout": { "type": "branch", "name": "<branch>" }
    }
  ],
  "metadata": { "purpose": "build-review-ship review", "seat": "kimi" }
}
```

Creating a session does not send the message.

## Send the brief

`mcp__qca__send_session_events` with one `user.message` event. The text is in `reviewer-briefs.md`.

## Poll

1. `mcp__qca__get_session` and read `item.status`.
2. `mcp__qca__list_session_event_summaries` with `order: "asc"`, `limit: 100`.
3. At `idle` or `terminated`, read the final output with `mcp__qca__list_session_events`, `types: ["agent.message"]`, `order: "desc"`, `limit: 1`.
4. If the session asks for a tool confirmation, show the requested tool and action, then answer with a `user.tool_confirmation` event (`result: "allow"` or `"deny"`).

Give up after about 15 minutes: continue with local reviewers and say the cloud seat did not return.

## After the review

`mcp__qca__archive_session` on each finished session so the session list stays readable.
