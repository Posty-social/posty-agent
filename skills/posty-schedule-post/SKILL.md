---
name: posty-schedule-post
description: "Save a draft, edit, schedule or publish a social media post through Posty's MCP tools or REST API. Use when the user asks to manage a post in a Posty workspace or publish through its connected social channels. Caption brainstorming without a request to save or publish needs no Posty tools."
---

# Schedule a post with Posty

A Posty post is one record with one content variant per channel. Creating it
never publishes anything. Submission, approval, publishing or a status update
can arm delivery, depending on the post's approval mode and workspace
settings. Keep the post in draft while building it, and confirm the user's
intent before any action that can arm delivery.

## Calling Posty

The steps below use API operation names. For the operations in this table,
call the MCP tool on the left with a top-level `workspaceId` and a `request`
object. Set `request.action` to the operation name and put its `path`,
`query`, `body` and `idempotencyKey` inside `request` when applicable.
Choose one action per call, even when the action and tool names match.

| MCP tool              | Allowed `request.action` values used here           |
| --------------------- | --------------------------------------------------- |
| `find_channels`       | `list_channels`                                     |
| `update_post`         | `update_post`, `cancel_post_delivery`               |
| `update_post_content` | `update_post_content`, `replace_post_content_media` |
| `delete_post`         | `delete_post_content`                               |

Other operations keep their own tool names and top-level arguments. REST
calls follow the API reference without the MCP wrapper.

## Workflow

1. **Find the workspace.** Call `list_workspaces`. It returns the user's
   memberships and their current permissions. If more than one workspace
   matches, ask which one; do not guess by name.
2. **Find the channels.** Call `find_channels` with
   `{"workspaceId":"ws_...","request":{"action":"list_channels","query":{"status":"active"}}}`.
   Only `active` channels can receive content. Show the user `provider` and
   `name` and confirm the target set before writing anything.
3. **Draft the content per channel** within each platform's limits (table
   below): trim for Bluesky, Threads and X, add a title for YouTube and
   Pinterest, and pick a TikTok privacy level.
4. **Upload media first if needed.** Follow `posty-upload-media`. Only media
   with `status: "ready"` can be attached. Instagram, Pinterest, TikTok and
   YouTube refuse a post without media.
5. **Create the post** with `create_post`:

   ```json
   {
     "workspaceId": "ws_...",
     "idempotencyKey": "launch-linkedin-2026-09-21",
     "body": {
       "scheduledAt": "2026-09-21T09:00:00+10:00",
       "content": [
         {
           "channelId": "ch_linkedin",
           "body": "Long form text...",
           "mediaIds": ["med_1"]
         },
         {
           "channelId": "ch_bluesky",
           "body": "Short version, under 300 graphemes."
         }
       ]
     }
   }
   ```

   `scheduledAt` is optional. Without it the post sits in the backlog. With
   it, it must be in the future. Always send an `idempotencyKey` so a retried
   call cannot create a second post.

   Resolve local times with the requested IANA timezone, such as
   `Australia/Sydney`, on the publication date. Sydney uses `+10:00` or
   `+11:00` depending on daylight saving. Posty returns UTC; show it to the
   user in their timezone.

   Saving a future time on a `draft` only records intent. If the user asks
   to keep a draft, leave its status unchanged and say delivery is not armed.

   A content item may include `firstComment`, a comment or reply posted
   after publication. Facebook, Instagram, X, YouTube and WordPress support
   it. A non-empty first comment needs the workspace's first comment plan
   feature. The input limit is 10,000 Unicode code points after trimming;
   each platform's smaller limit is checked before scheduling or publishing.

6. **Read it back** with `get_post` and show the user the body per channel,
   the schedule and the `status`.
7. **Arm delivery** only when the user has confirmed:
   - Approval mode `none` (see `approvalMode` on the post): call
     `act_on_post` with `body: { "action": "submit" }`. The post goes
     straight to `scheduled`. Without a `scheduledAt` it is stamped with the
     current time and publishes immediately, so set the schedule first.
   - Any other approval mode: call `act_on_post` with
     `{ "action": "submit" }` and let reviewers approve. See
     `posty-approvals`. When the final approval lands on a post with a date,
     workspaces with auto scheduling on (the default) move it to `scheduled`
     themselves. Otherwise the post stops at `approved`: call `act_on_post`
     with `{ "action": "publish", "at": "scheduled" }` to keep the planned
     time, or `"at": "now"` to publish immediately.

Publishing runs the same readiness checks as the app. A failed check returns
a validation error naming the channel and rule; fix the content with
`update_post_content` and try again.

## Editing before publish

- Body or metadata for one channel: `update_post_content` with
  `path: { id, channelId }` and `body: { body, metadata }`.
- Add another connected channel to an editable post with the same tool, that
  channel's ID and `body: { body: "Caption", createIfMissing: true }`.
  Without that flag, missing channel content returns 404.
- First comment for one channel: `update_post_content` with
  `body: { firstComment }`. Omit `firstComment` to keep it; `null`, empty or
  whitespace-only text clears it.
- Replace attached media for one channel: `replace_post_content_media` with
  `path: { id, channelId }` and `body: { mediaIds: [...] }`. This replaces
  the whole list.
- Remove a channel from the post: `delete_post_content`.
- Reschedule: `update_post` with `body: { scheduledAt }` and a future time.
  This works on a `scheduled` post without unlocking it or clearing
  approvals.
- Return a scheduled post to the backlog: `update_post` with
  `body: { status: "draft", scheduledAt: null }`. This clears approvals.
  Clearing only `scheduledAt` leaves it scheduled and outside the backlog.
- Before editing a scheduled post's content, set its status to `draft` with
  `update_post`. Unlocking clears approvals. A direct transition from
  `scheduled` to `approved` is not supported.

## After publishing

- `act_on_post` with `{ "action": "retry" }` requeues failed channels.
- `cancel_post_delivery` with `body: { postContentId }` (a `content[].id`
  from `get_post`) stops retrying one channel, or dismisses one waiting for
  its account to be reconnected. It never deletes a published platform post.
- If a content item has `deliveryHoldReason`, it is held, not failed: the
  plan lacks social publishing, or a feature such as Instagram audio is no
  longer allowed. Restore the plan or feature, or remove the setting in a
  draft, then reschedule. The hold is released only by a reschedule, a
  publish or a status change, never by the plan change alone.

## Platform limits enforced at publish

| Provider  | Body limit                                | Media rules                                                                    |
| --------- | ----------------------------------------- | ------------------------------------------------------------------------------ |
| bluesky   | 300 graphemes, 3000 bytes                 | Up to 4 images (2 MB each) or one MP4 up to 100 MB and 3 minutes               |
| threads   | 500 characters                            | JPEG or PNG up to 8 MB, video up to 1 GB and 5 minutes, carousel 2 to 20       |
| instagram | 2200 characters, 30 hashtags, 20 mentions | Media required. Feed images up to 8 MB, aspect 4:5 to 1.91:1, carousel 2 to 10 |
| facebook  | 63,206 characters                         | Up to 10 images, or one video; reels 3 to 90 seconds                           |
| linkedin  | 3000 characters                           | One image, or one MP4 up to 200 MB and 3 seconds to 30 minutes                 |
| discord   | 2000 characters                           | Up to 10 attachments, 25 MB per message                                        |
| tiktok    | 2200 (video) or 4000 (photo)              | One video (3 s to 10 min) or 1 to 35 photos. Privacy level is mandatory        |
| x         | 280 weighted (a link counts 23, CJK 2)    | Up to 4 images or one video, no mixing. A poll takes no media                  |
| youtube   | Title 100 chars, description 5000 bytes   | Exactly one video. Title is required                                           |
| pinterest | Title 100, description 800                | One to five JPEG or PNG images up to 20 MB. No video pins                      |
| wordpress | Title 200 (required), body 100k           | Images and videos, uploaded to the site's media library                        |

X posting is metered per month by the workspace plan, with a smaller
allowance for posts with links, and a first comment counts as a post. A plan
without X, or a used allowance, fails scheduling with a 409 whose message
says which. Tell the user rather than retrying.

## Per-channel `metadata` keys

`metadata` is an object on each content item. Bluesky, Discord, LinkedIn and
Threads take none.

- **instagram** `postType`: `image`, `carousel`, `reel` or `story`. Omit to
  auto detect from the media. `collaborators` accepts up to three unique
  public usernames, not on Stories. `mediaTags` contains `{ mediaId, tags }`
  entries, up to 20 tags each, where each tag has `username` and image
  coordinates `x`, `y` from 0 to 1. Reel tags omit coordinates. A Reel cover
  is either `coverMode: "frame"` with `coverOffsetMs`, or
  `coverMode: "upload"` with `coverMediaId` naming an attached JPEG (which is
  not published as a slide). `audio` contains `audioId`, `audioVolume` and
  `videoVolume` (integer percentages from 1 to 100). Audio is Reel-only and
  requires Facebook-authorized Instagram. Collaborators, tags and audio
  depend on workspace rollout and granted permissions that an API key cannot
  enable. Obtain audio IDs through the website's picker; never invent an ID
  or substitute a track when publishing rejects it.
- **facebook** `postType`: `post` or `reel`.
- **x** `postType`: `post` or `poll`. A poll needs `pollOption1` and
  `pollOption2` (up to `pollOption4`, 25 characters each) and takes
  `pollDurationMinutes` as a string: `"60"`, `"360"`, `"1440"` (default),
  `"4320"` or `"10080"`. `replySettings`: `everyone` (default), `following`,
  `mentionedUsers` or `verified`. Booleans `madeWithAi` and
  `paidPartnership`.
- **youtube** `title` (required), `privacyStatus`: `private` (default),
  `unlisted` or `public`, `postType`: `video` or `short`, `tags` (string
  array), `categoryId`, `madeForKids` (boolean), `thumbnailMediaId`.
- **tiktok** `privacyLevel` (required, no default): `SELF_ONLY`,
  `FOLLOWER_OF_CREATOR`, `MUTUAL_FOLLOW_FRIENDS` or `PUBLIC_TO_EVERYONE`.
  `postType`: `video` or `photo`; omit to detect from the media. Optional
  booleans `allowComment`, `allowDuet`, `allowStitch`, `discloseContent`,
  `brandedContent`, `yourBrand`, `autoAddMusic`. `brandedContent` cannot be
  combined with `SELF_ONLY`.
- **pinterest** `title`, `altText`, `link`, `boardId`. Without `boardId` the
  account's default board is used.
- **wordpress** `title` (required), `status`: `publish` (default), `draft`,
  `pending` or `private`, `postType` (a REST base such as `posts` or `pages`,
  default `posts`), `categoryId` (a category id as a string), `tags` (names;
  missing tags are created), `featuredMediaId` (defaults to the first image).

## Do not

- Do not call `publish` or `submit` until the user has seen the final text
  and schedule. Publishing to a social account is not reversible from Posty.
- Do not invent a caption for a channel the user left blank. Ask.
- Do not remove tags, collaborators or audio to get past a hold or a
  validation error without the user's agreement.
- Do not write delivery outcome fields (`firstCommentExternalId`,
  `firstCommentPostedAt`, `firstCommentError`); they are read-only results.
- Do not retry `post_limit_exceeded` (402) or `storage_limit_exceeded`
  (409). The plan is full; tell the user.
