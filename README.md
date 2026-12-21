# Posty for Cursor and Claude

Plan a week of social posts, save channel-specific drafts and check what’s waiting for approval. The plugin connects to [Posty](https://posty.social) through its hosted MCP server and includes four skills for planning, scheduling, media uploads and approvals.

## Connect in Cursor

If you installed the Posty plugin, sign in to Posty when Cursor prompts you. The plugin includes the MCP server and all four skills.

To use the tools directly from a project checkout, open this repository in Cursor and enable the Posty server from the included [MCP configuration](.mcp.json). Choose one setup to avoid duplicate tools. Sign in with an account that can access the intended workspace.

Try a read-only request before scheduling anything.

> Use the public release notes I provide to draft a launch announcement for each connected Posty channel. Show me the drafts here. Don’t save or publish anything.

## Install in Claude Code

Run this in your terminal with a current version of Claude Code.

```sh
claude plugin install posty --marketplace Posty-social/posty-agent
```

Start a new Claude Code session, open `/mcp`, select the Posty server and follow the browser sign-in prompt. Choose the Posty account that has access to your workspace. You can connect social channels in Posty before creating your first draft.

If your Claude Code version doesn’t recognise `--marketplace`, run these commands separately.

```sh
claude plugin marketplace add Posty-social/posty-agent
claude plugin install posty@posty-social
```

## Updating from version 1

Version 2 groups related operations under shared tools. Refresh your client’s Posty tool catalog and update the four skills together. If you saved calls in an automation, move the operation name into `request.action` for grouped tools. For example, call `find_posts` with the following arguments to list drafts.

```json
{
  "workspaceId": "YOUR_WORKSPACE_ID",
  "request": {
    "action": "list_posts",
    "query": { "status": "draft" }
  }
}
```

Standalone tools such as `create_post` still accept their arguments directly. The [tool catalog](https://api.posty.social/mcp/catalog) lists the input format for each tool.

## Try it

Start with a read-only request.

> List my Posty workspaces and their connected channels. Don’t make any changes.

Then try one of these prompts with a workspace and channel you recognise.

- “Show me next week’s calendar in Brisbane time. Which weekdays have no posts?”
- “Save a LinkedIn draft announcing our Friday launch. Leave it unscheduled and show me the saved text.”
- “Find the launch photo in my Posty media library and show me which draft uses it.”
- “Which posts are waiting for client approval? Show me when each was submitted.”

## Included skills

| Skill | What it does |
| --- | --- |
| [Content planning](skills/posty-content-plan/SKILL.md) | Check a calendar for gaps and space posts across channels and time zones. |
| [Drafting and scheduling](skills/posty-schedule-post/SKILL.md) | Prepare channel-specific captions and schedule a post for the intended local time. |
| [Media uploads](skills/posty-upload-media/SKILL.md) | Check platform limits, upload files and attach media to posts. |
| [Approvals](skills/posty-approvals/SKILL.md) | Check who can see a draft, request changes and follow the review history. |

## Permissions and publishing

The plugin uses your Posty permissions and plan. Saving a draft keeps it unpublished. Submitting or approving a post can schedule it or trigger publication, depending on the workspace settings. Check the workspace, channels and delivery time before confirming a publishing action.

Posty receives the arguments for each tool call and returns the result to your client. File uploads require a client that can send the selected file to a temporary upload URL. If your client can’t do that, upload the file in Posty first and ask your agent to use it from the media library.

## Other MCP clients

For access to Posty tools without installing a plugin, add the remote server at `https://api.posty.social/mcp` and sign in with Posty. See the [MCP setup guide](https://posty.social/mcp) for client-specific instructions.

If Posty is missing from `/mcp`, check `claude plugin list` for `posty@posty-social` and restart Claude Code. If a channel is missing, verify the connected account and workspace in Posty.

[Support](https://posty.social/contact) · [Privacy](https://posty.social/privacy) · [Terms](https://posty.social/terms)
