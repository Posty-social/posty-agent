---
name: posty-content-plan
description: "Plan and create a batch of Posty posts across days or weeks: spacing per channel, timezone handling, idempotent creation, and reviewing what is already on the calendar. Use when the user asks to schedule a week or month of content, fill a content calendar, repurpose one piece across channels over time, or check for gaps and collisions in their Posty schedule."
---

# Plan a batch of posts in Posty

A content plan is many posts, each created with `create_post`. The risk is
drift across the batch: duplicated posts after a retry, times in the wrong
zone, two posts landing on one channel in the same hour, or publishing before
the user has reviewed the set. Work in this order.

## Calling Posty

The steps below use API operation names. For the operations in this table,
call the MCP tool on the left with a top-level `workspaceId` and a `request`
object. Set `request.action` to the operation name and put its `path`,
`query`, `body` and `idempotencyKey` inside `request` when applicable.
Choose one action per call, even when the action and tool names match.

| MCP tool      | Allowed `request.action` values used here                 |
| ------------- | --------------------------------------------------------- |
| `find_posts`  | `list_posts`, `list_calendar_posts`, `list_backlog_posts` |
| `update_post` | `update_post`                                             |
| `delete_post` | `delete_post`                                             |

Other operations keep their own tool names and top-level arguments. REST
calls follow the API reference without the MCP wrapper.

## 1. Read the calendar first

Call `list_calendar_posts` with the plan's window before proposing anything:

```json
{
  "workspaceId": "ws_...",
  "query": {
    "from": "2026-09-21T00:00:00+10:00",
    "to": "2026-09-27T23:59:59+10:00"
  }
}
```

It returns every visible post scheduled in the window with its `channelIds`,
up to 1000 without pagination. `list_backlog_posts` returns unscheduled posts
that are not yet delivered, which a plan can reuse instead of duplicating.
Present the existing schedule grouped by day and channel so the new plan
fills gaps instead of colliding.

## 2. Agree the plan before creating

Show a table: date and time in the user's timezone, channel, one line
summary, media yes or no. Confirm the timezone explicitly; a user in Sydney
who says "9am" means `+10:00` or `+11:00` depending on the date. Never send
a bare `Z` time for a local intent.

When the user has no preference: one post per channel per day, no two posts
on the same channel within two hours, and never the exact same body on two
channels on the same day.

## 3. Create with idempotency keys

Every `create_post` call gets a deterministic `idempotencyKey` built from the
plan, for example `plan-2026w39-linkedin-tue`. If a call times out or the
session restarts, repeating the same key returns the original post instead
of creating a duplicate. A successful response is replayed for 24 hours.
Reusing a key with a different body is a 409, so never recycle keys across
different posts.

Create posts one at a time and record each returned `id`. If a creation
fails with `post_limit_exceeded` (402), stop: the workspace has used its
monthly post quota and the rest of the plan cannot be created this month.

## 4. Leave the batch reviewable

Create everything as `draft` with a `scheduledAt`. A date on a draft only
records intent; nothing publishes. Do not submit or publish in the same pass.
When the user is happy, arm the batch by calling `act_on_post` with
`{ "action": "submit" }` on each post:

- Approval mode `none`: each post becomes `scheduled` and publishes at its
  date.
- Any review mode: each post goes to review. See `posty-approvals`.

Report the final list with post ids and statuses so the user can find them
on the calendar.

## Repurposing one idea across channels over time

Prefer separate posts on separate days over one post with every channel
attached. One multi channel post publishes everywhere at the same instant and
is approved as a unit, which is rarely what a rolling plan wants. Use the
channel limits in `posty-schedule-post` when rewriting the body for each
platform, and reuse uploaded media by id rather than uploading it again.

## Moving and cancelling

- Shift one post: `update_post` with `body: { scheduledAt }` and a future
  time. This works on a `scheduled` post and keeps its status and approvals.
- Shift many posts: `bulk_schedule_posts` moves up to 50 in one all or
  nothing change and keeps approvals. Each item needs `postId`, the new
  `scheduledAt` and the post's current `updatedAt` as `expectedUpdatedAt`,
  read from `get_post` or `list_posts`. A stale value fails the whole batch
  with 409; read again and retry.
- Edit a scheduled post's content: first `update_post` with
  `body: { status: "draft" }`. This unlocks it and resets approvals.
- Pull a scheduled post back to the backlog: `update_post` with
  `body: { status: "draft", scheduledAt: null }`. This also resets approvals.
  Clearing only the date leaves the status `scheduled`, which is excluded
  from the backlog. `delete_post` removes the post entirely.
- Only `scheduled` posts publish. A post still in review when its date passes
  keeps the overdue date and does not go out; an elapsed date is refused
  rather than published late. When a user asks why something did not go out,
  look for overdue posts in review and agree a new future time.
