# Post Lookup MCP Server

Remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for inspecting **public** social media profiles, posts, Reels, videos, transcripts, comments, boards, and trends across **11 platforms (41 read-only tools)** — without logging into any social network or maintaining local scrapers.

- **Endpoint (Streamable HTTP):** `https://postlookup.com/mcp`
- **Setup Guide & Docs:** [https://postlookup.com/mcp/](https://postlookup.com/mcp/)
- **Free Browser Tools (no account required):** [https://postlookup.com/tools/](https://postlookup.com/tools/)
- **Pricing:** Pay-as-you-go Points (from `$5`, no subscription required for MCP). See [https://postlookup.com/pricing/](https://postlookup.com/pricing/).

---

## Authentication

`https://postlookup.com/mcp` supports two authentication modes:

1. **OAuth 2.1 (ChatGPT, Claude web):** Paste `https://postlookup.com/mcp` as a custom remote MCP connector and authorize your Post Lookup account when prompted. Discovery is exposed at `https://postlookup.com/.well-known/oauth-protected-resource/mcp`.
2. **Bearer API Key (Cursor, Claude Code, Codex, Gemini CLI, Hermes Agent, OpenClaw):** Sign in at [Post Lookup Workspace](https://postlookup.com/get-started) to copy your personal configuration.

```json
{
  "mcpServers": {
    "postlookup": {
      "url": "https://postlookup.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_POSTLOOKUP_API_KEY"
      }
    }
  }
}
```

---

## Available Tools (41 Tools Across 11 Platforms)

Every tool is read-only (`readOnlyHint: true`) and returns structured JSON for publicly accessible content only. Private accounts, locked posts, and expired 24-hour Stories are never accessed.

| Platform | Count | Tool Names |
|---|---:|---|
| **Instagram** | 6 | `instagram-profile-viewer`, `instagram-post-viewer`, `instagram-posts-viewer`, `instagram-reels-viewer`, `instagram-highlights-viewer`, `instagram-comment-viewer` |
| **YouTube** | 6 | `youtube-video-viewer`, `youtube-channel-viewer`, `youtube-channel-videos-viewer`, `youtube-playlist-viewer`, `youtube-comment-viewer`, `youtube-transcript-extractor` |
| **X / Twitter** | 5 | `x-profile-viewer`, `x-post-viewer`, `x-comment-viewer`, `x-keyword-search`, `x-regional-trends` |
| **Pinterest** | 5 | `pinterest-post-viewer`, `pinterest-profile-viewer`, `pinterest-board-viewer`, `pinterest-boards-viewer`, `pinterest-keyword-search` |
| **TikTok** | 4 | `tiktok-profile-viewer`, `tiktok-video-viewer`, `tiktok-comment-viewer`, `tiktok-trending-searches` |
| **Reddit** | 4 | `reddit-post-viewer`, `reddit-profile-viewer`, `reddit-comment-viewer`, `reddit-community-viewer` |
| **LinkedIn** | 4 | `linkedin-profile-viewer`, `linkedin-post-viewer`, `linkedin-company-viewer`, `linkedin-company-posts-viewer` |
| **Threads** | 3 | `threads-profile-viewer`, `threads-post-viewer`, `threads-comment-viewer` |
| **Facebook** | 2 | `facebook-profile-viewer`, `facebook-post-viewer` |
| **Twitch** | 1 | `twitch-profile-viewer` |
| **Snapchat** | 1 | `snapchat-profile-viewer` |

## Example Prompts

- *"Use Post Lookup to inspect this public Instagram Reel URL and summarize its caption, creator handle, and available engagement metrics."*
- *"Fetch the transcript of this YouTube video using `youtube-transcript-extractor` and extract the key timestamps."*
- *"Check the first batch of recent posts for `@natgeo` with `instagram-posts-viewer` and distinguish pinned items from the newest publish date."*

## Scope & Limitations

- **Public data only:** Private profiles, protected posts, and deleted content return an unavailable notice rather than guessed values.
- **Missing metrics:** When a source omits a metric (e.g., hidden Instagram likes or missing Reel play counts), the field is returned as unavailable rather than `0`.
- **Separate billing:** Browser free tools have a separate anonymous allowance; MCP calls use pay-as-you-go Points in [Post Lookup Workspace](https://postlookup.com/billing).

## Support

For questions, bug reports, or API issues, open an issue in this repository or contact [support@postlookup.com](mailto:support@postlookup.com).
