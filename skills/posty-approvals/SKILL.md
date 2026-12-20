---
name: posty-approvals
description: "Move a Posty post through review: submit for approval, approve, request changes, comment, and understand approval modes and who can see a post at each status. Use when the user asks to send a post for review, approve or reject content, leave feedback for a client or teammate, or asks why a post is stuck or invisible in Posty."
---

# Approvals and review in Posty

Every post has an effective approval mode: its own `approvalMode`, or the
workspace default when that is null. The mode decides which statuses a post
passes through and which members can see it on the way.

## Calling Posty

The steps below use API operation names. For the operations in this table,
call the MCP tool on the left with a top-level `workspaceId` and a `request`
object. Set `request.action` to the operation name and put its `path`,
`query`, `body` and `idempotencyKey` inside `request` when applicable.
Choose one action per call, even when the action and tool names match.

| MCP tool               | Allowed `request.action` values used here                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `find_posts`           | `list_posts`                                                                                                              |
| `update_post`          | `set_post_approval_mode`                                                                                                  |
| `get_reviews`          | `list_post_review_requests`, `list_pending_review_requests`, `get_review_batch`, `list_post_comments`, `get_post_history` |
| `manage_review`        | `create_post_comment`, `delete_post_comment`, `cancel_post_review_request`                                                |
| `manage_client_shares` | `create_client_share`, `revoke_client_share`                                                                              |

Other operations keep their own tool names and top-level arguments. REST
calls follow the API reference without the MCP wrapper.

## Statuses and who sees them

Workspace members have a visibility of `team` or `client`.

| Status                    | Meaning                          | Visible to client members    |
| ------------------------- | -------------------------------- | ---------------------------- |
| `draft`                   | Work in progress                 | Only when the mode is `none` |
| `pending_approval`        | Waiting for team review          | Only when the mode is `none` |
| `pending_client_approval` | Team approved, waiting on client | Yes                          |
| `approved`                | All approvals collected          | Yes                          |
| `scheduled`               | Approved with a date, locked     | Yes                          |
| `delivered`               | Published                        | Yes                          |
| `partially_delivered`     | Some channels failed             | Yes                          |
| `delivery_failed`         | All channels failed              | Yes                          |

Under any review mode, a client who says a post does not exist is usually
looking for one still in `draft` or `pending_approval`. Do not work around
this; it is the product's contract with the client. Client members also never
see team-only comments and cannot read post history.

## Approval modes

- **none**: no review. `submit` moves the post straight to `scheduled`. A
  post without `scheduledAt` is stamped with the current time and publishes
  immediately.
- **optional**: `submit` goes to `pending_approval`; `submit` with
  `skipApproval: true` goes straight to `scheduled` like `none`.
  `skipApproval` is rejected under `required` and `multi_level`.
- **required**: one team approval. `draft` to `pending_approval` to
  `approved`.
- **multi_level**: the team approves, then a client approves. `draft` to
  `pending_approval` to `pending_client_approval` to `approved`. Team members
  cannot approve the client stage, so a workspace with no client member
  leaves the post at `pending_client_approval` until someone requests
  changes. Warn the user when you see this.

When the final approval lands on a post that has a `scheduledAt`, workspaces
with auto scheduling on (the default) move it straight to `scheduled`
instead of `approved`.

Change a draft's mode with `set_post_approval_mode`,
`body: { approvalMode }`. Pass `null` to inherit the workspace default. It
needs the `posts:update_approval_mode` permission, and the mode must be
included in the workspace plan.

## Actions

All of these go through `act_on_post` with `path: { id }`. The response is
`{ id, status }`.

| Intent                | Body                                                                   | Needs                                                              |
| --------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Send for review       | `{ "action": "submit" }`                                               | `posts:submit_for_approval`, post is `draft`                       |
| Skip optional review  | `{ "action": "submit", "skipApproval": true }`                         | Mode `optional`                                                    |
| Approve               | `{ "action": "approve" }`                                              | `team:posts:approve` or `client:posts:approve` for the stage       |
| Request changes       | `{ "action": "request_changes", "body": "...", "visibility": "team" }` | The approve permission for the stage                               |
| Publish approved post | `{ "action": "publish", "at": "scheduled" }` or `"at": "now"`          | `posts:publish`, status `approved` or `scheduled`                  |
| Retry failed channels | `{ "action": "retry" }`                                                | `posts:publish`, status `delivery_failed` or `partially_delivered` |

`publish` defaults to `"at": "now"`. Approving your own post is allowed.

Request changes:

- The comment `body` is required. `visibility: "team"` hides the note from
  client members and `"all"` puts it in the client thread. Without it, a team
  member's note is `team` and a client's is `all`.
- A team reviewer sends the post back to `draft` and clears its approvals.
- A client on `pending_client_approval` leaves the post at that status, but
  every existing approval is cleared, the team's included.

## Who is it waiting on

- `list_pending_review_requests`: review asks still waiting, across the
  workspace. Use it for "what is waiting on me".
- `list_post_review_requests` with `path: { id }`: who was asked on one post
  and how each ask ended.
- `cancel_post_review_request`: withdraws one reviewer's ask; the post stays
  in review.
- `get_review_batch`: reads a grouped approval request that a client received
  as a link. It works over an OAuth connection only; API keys are refused.

Submitting puts the post in front of everyone who can approve it, in Posty's
Today view; it does not email anyone. The API cannot name a specific
reviewer or send reminders, so do not promise to "send it to Jane".

When the workspace locks posts during review, editing a post in review fails
with a 409. Request changes first so the post returns to `draft`.

To show posts to a client who has no Posty account, `create_client_share`
makes a public review link for client-visible posts. Its URL is returned only
once, and Posty sends no email, so give it to the user. `revoke_client_share`
turns it off.

## Comments

- List: `list_post_comments` with `path: { postId }`.
- Add: `create_post_comment` with `body: { body, isChangeRequest }`.
  `isChangeRequest: true` only flags the comment; it does not move the post.
  Use the `request_changes` action when the post should return to `draft`.
- Delete: `delete_post_comment` with `path: { postId, id }`.

A team member's comment on a post the client can see is widened to `all` so
the thread stays coherent for the client. Mention a member with `@<userId>`;
ids of non-members are ignored, and at most 10 mentions count per comment.

## History

`get_post_history` returns `revisions`, `approvals` and `events` for one
post. Use it to answer "who approved this and when" or "why did this go back
to draft".

## Typical requests

- "Send the Tuesday LinkedIn post for approval": find the post with
  `list_posts` (`query.status: "draft"`), confirm it with the user, then
  `submit`.
- "Approve everything waiting on me": `list_pending_review_requests`, show
  the list, and approve only the posts the user names.
- "Tell the client the headline is wrong": `request_changes` with
  `visibility: "all"` so the client sees the note.
