---
name: posty-upload-media
description: "Upload an image or video into a Posty workspace and attach it to post content, using Posty's three step media flow (create, PUT to the upload URL, complete). Use when the user wants to add a picture, photo, video, reel or thumbnail to a Posty post, or asks why attached media is 'not ready'."
---

# Upload media to Posty

Media is a workspace library. A file is uploaded once, then attached to any
number of post content items by id. Attachment only works when the media
record is `ready` (otherwise `media_not_ready`, 409), so finish all three
steps before creating or updating a post that references it.

## Calling Posty

The steps below use API operation names. For the operations in this table,
call the MCP tool on the left with a top-level `workspaceId` and a `request`
object. Set `request.action` to the operation name and put its `path`,
`query`, `body` and `idempotencyKey` inside `request` when applicable.
Choose one action per call, even when the action and tool names match.

| MCP tool              | Allowed `request.action` values used here      |
| --------------------- | ---------------------------------------------- |
| `update_post_content` | `replace_post_content_media`                   |
| `find_media`          | `list_media`, `get_media`, `get_storage_usage` |
| `upload_media`        | `create_media_upload`, `complete_media_upload` |
| `update_media`        | `set_media_alt_text`                           |
| `delete_media`        | `delete_media`                                 |

Other operations keep their own tool names and top-level arguments. REST
calls follow the API reference without the MCP wrapper.

## The three steps

1. **Create the record** with `create_media_upload`. Declare the real size
   and type.

   ```json
   {
     "workspaceId": "ws_...",
     "request": {
       "action": "create_media_upload",
       "idempotencyKey": "upload-hero-2026-09-21",
       "body": {
         "title": "hero.jpg",
         "contentType": "image/jpeg",
         "sizeBytes": 482113
       }
     }
   }
   ```

   Allowed `contentType` values: `image/jpeg`, `image/png`, `image/webp`,
   `image/gif`, `video/mp4`, `video/quicktime`. `sizeBytes` is 1 to
   5,000,000,000; the workspace storage quota is the only other cap, and
   `get_storage_usage` shows what remains. The response contains `id`,
   `uploadUrl`, `uploadHeaders`, `key` and `expiresAt`.

2. **PUT the bytes to `uploadUrl`** with every entry of `uploadHeaders` as a
   request header, unchanged. This is a presigned storage URL, not a Posty
   API call, so send no Authorization header. The headers are part of the
   signature: today they are `Content-Type` (the declared type) and
   `If-None-Match: *`, and leaving one out or changing it is a 403 from
   storage. The URL is valid for 15 minutes and accepts one successful PUT.

   ```sh
   curl -X PUT -H "Content-Type: image/jpeg" -H "If-None-Match: *" \
     --data-binary @hero.jpg "<uploadUrl>"
   ```

   If the URL expires or the PUT fails, start again from step 1. The old
   record stays `pending`, counts against storage until it is cleaned up,
   and can be deleted with `delete_media`.

3. **Complete the upload** with `complete_media_upload`, `path: { id }`.
   Pass `width` and `height` for images and `width`, `height` and `duration`
   (seconds) for video when you know them. Posty verifies the object in
   storage, checks its actual size against the quota and returns the media
   record. Check its `status`: expect `ready`, and treat `failed` as a
   failed upload.
   - `media_not_uploaded` (409): the PUT did not land. The record is now
     `failed`; start again from step 1.
   - `storage_limit_exceeded` (409): the workspace is out of storage. Tell
     the user; do not retry.
   - If identical bytes are already in the library root, the new record is
     discarded and the existing one is returned with a different id. Use the
     id from this response, not the one from step 1, which no longer exists.

## Attaching

- On create: `create_post` with `content[].mediaIds: ["med_..."]`.
- On an existing post: `replace_post_content_media` with
  `path: { id, channelId }` and `body: { mediaIds: [...] }`. The list
  replaces what was there for that channel, so include media you want to
  keep.

Order in `mediaIds` is the carousel order.

Set alt text with `set_media_alt_text` (up to 1000 characters). Posty
publishes it on Bluesky, X, Pinterest, Discord and WordPress.

## What the platforms accept

Check these before uploading so you do not spend storage on a file that will
fail at publish.

| Provider  | Images                                                       | Video                                                           |
| --------- | ------------------------------------------------------------ | --------------------------------------------------------------- |
| instagram | JPEG or PNG, 8 MB, aspect 4:5 to 1.91:1, carousel 2 to 10    | Reel up to 300 MB, 3 s to 15 min; Story up to 100 MB, 3 to 60 s |
| threads   | JPEG or PNG, 8 MB, carousel 2 to 20                          | MP4 or MOV up to 1 GB, 5 min                                    |
| bluesky   | Up to 4, 2 MB each                                           | One MP4 up to 100 MB, 3 min                                     |
| facebook  | JPEG, PNG or GIF, 10 MB, up to 10                            | One video; reels 3 to 90 s                                      |
| linkedin  | One JPEG, GIF or PNG                                         | One MP4 up to 200 MB, 3 s to 30 min                             |
| x         | JPEG, PNG, WebP or GIF, up to 4 at 5 MB, or one GIF at 15 MB | One MP4 or MOV up to 512 MB, 20 min                             |
| pinterest | JPEG or PNG, 20 MB, one to five                              | Not supported                                                   |
| tiktok    | JPEG or WebP, 20 MB, up to 35 (photo post)                   | MP4 or MOV up to 4 GB, 3 s to 10 min                            |
| youtube   | Thumbnail only: JPEG or PNG under 2 MB                       | Exactly one video, up to 12 h                                   |
| discord   | Up to 10 attachments, 25 MB per message                      | Same limits as images                                           |
| wordpress | Any image; the site's upload limit applies                   | Any video; the site's upload limit applies                      |

Mixing images and video in one content item fails on Bluesky, Facebook,
TikTok and X. Instagram and Threads carousels may mix them.

## Reading the library

`list_media` lists records with `query.status` and `query.contentType`
filters and cursor pagination (`limit`, `starting_after`). `get_media`
returns a record with a download `url` valid for one hour. Use these to reuse
an existing asset instead of uploading a duplicate.
