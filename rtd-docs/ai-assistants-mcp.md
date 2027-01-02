# Claude, Perplexity, Gemini, Cursor & OpenClaw MCP Integration

YapCam exposes a public, zero-authentication **Streamable HTTP Model Context Protocol (MCP)** server so creators can draft a video, podcast, or course script in Claude, Perplexity, Gemini, Cursor, Grok, or ChatGPT and send it straight to a voice-following teleprompter in one step.

## Endpoints & Discovery Files

- **Remote MCP URL (zero auth)**: `https://yapcam.cc/api/mcp`
- **OAuth 2.1 MCP URL**: `https://yapcam.cc/api/mcp/connect`
- **Assistant Hub & Setup Instructions**: [yapcam.cc/assistants](https://yapcam.cc/assistants)
- **A2A Agent Card**: `https://yapcam.cc/.well-known/agent-card.json`
- **MCP Server Card**: `https://yapcam.cc/.well-known/mcp/server-card.json`
- **Machine-Readable Site Summary**: `https://yapcam.cc/llms.txt`

## Connect in Claude Desktop, Cursor, Windsurf, or Gemini CLI

Add the remote MCP server block to your MCP client configuration:

```json
{
  "mcpServers": {
    "yapcam": {
      "url": "https://yapcam.cc/api/mcp"
    }
  }
}
```

For Claude web and mobile users, YapCam is also listed in [Claude Connectors](https://claude.ai/directory/connectors/yapcam). For OpenClaw agents, install the verified skill from [ClawHub (@yapcam/yapcam-teleprompter)](https://clawhub.ai/yapcam/skills/yapcam-teleprompter).

## 11 Live Zero-Auth MCP Tools

1. `send_script_to_teleprompter` - Creates a private 30-day teleprompter link and QR code for browser, iPhone, or iPad.
2. `send_script_to_someone` - Sends a private filming link to a founder, client, guest, or instructor with status tracking.
3. `send_script_in_two_languages` - Prepares a bilingual two-take script workflow for recording two language editions in one sitting.
4. `time_script` - Computes exact spoken runtime across slow, conversational, and energetic YouTube paces.
5. `estimate_script_duration` - Returns runtime estimates by words-per-minute target.
6. `format_teleprompter_script` - Breaks dense paragraphs into breath-paced camera lines.
7. `convert_srt_to_script` - Converts `.SRT` or `.VTT` subtitle files into clean readable scripts.
8. `video_script_wpm_timer` - Calculates target word counts for 30s Shorts, 60s Reels, and 10-minute YouTube scripts.
9. `get_video_starter` - Returns structured starter scripts for YouTube intros, tutorials, course modules, and updates.
10. `launch_browser_teleprompter` - Generates a direct browser teleprompter launch URL preloaded with your script.
11. `calculate_prompter_distance_font` - Recommends font size and column width from camera-to-speaker distance.
