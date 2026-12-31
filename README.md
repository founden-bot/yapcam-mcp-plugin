# YapCam Teleprompter MCP Plugin for Cursor & Grok Bot

[YapCam](https://yapcam.cc/assistants) is a voice-following teleprompter for web, iPhone, and iPad. This plugin connects Cursor, Grok Bot, and any OAuth 2.1 MCP client directly to YapCam's remote Streamable HTTP MCP server (`https://yapcam.cc/api/mcp/connect`).

## One-Click OAuth 2.1 Setup

- **Remote MCP Server:** `https://yapcam.cc/api/mcp/connect`
- **Protected Resource Discovery (RFC 9728):** `https://yapcam.cc/.well-known/oauth-protected-resource/api/mcp/connect`
- **Authorization Server Metadata (RFC 8414):** `https://yapcam.cc/.well-known/oauth-authorization-server`
- **Authentication:** OAuth 2.1 with Dynamic Client Registration (RFC 7591), PKCE S256, rotating refresh tokens, and RFC 7009 token revocation.

When you add this plugin in Cursor or Grok Bot, click **Connect** to sign in or create a free YapCam account and approve access. All 13 MCP tools are free to use with no payment required.

## Included Tools (13)

1. `send_script_to_teleprompter`: Creates a private 30-day teleprompter link (`https://yapcam.cc/s/<id>`) and iPhone QR code for your finished video script, speech, or pitch.
2. `send_script_in_two_languages`: Loads two language versions of a video script into one link so you can record both takes back to back with voice-following scroll in each language.
3. `send_script_to_someone`: Generates private filming links for founders, teammates, clients, or guests to record on camera and send takes back.
4. `launch_browser_teleprompter`: Opens a zero-upload browser teleprompter link in `read`, `practice` (timed rehearsal), or `record` (webcam) mode.
5. `get_video_starter`: Returns an editable YouTube, LinkedIn, course, or sales video opener in English, German, Japanese, or Spanish.
6. `time_script`: Counts words, estimates spoken duration at a target WPM pace, and calculates exact words to cut or add for a target runtime.
7. `estimate_script_duration`: Benchmarks a script across 115, 135, 150, and 170 WPM and flags long sentences over 22 words.
8. `video_script_wpm_timer`: Computes pause-adjusted runtime with breath and hook beat markers.
9. `format_teleprompter_script`: Strips Markdown/notes and splits rough drafts into short, eye-contact-friendly teleprompter lines.
10. `convert_srt_to_script`: Converts SRT, WebVTT, or YouTube transcripts into clean spoken paragraphs.
11. `calculate_prompter_distance_font`: Computes optimal font size, column width, eye-sweep angle, and scroll speed for iPhone, iPad, or Mac at 1 to 10 feet.
12. `check_account_status`: Checks your signed-in YapCam account status and weekly allowances.
13. `get_upgrade_link`: Returns a direct link if you want to start a 7-day no-card Web Pro trial or upgrade for unlimited desktop recording, floating teleprompter windows over Zoom/Meet/Loom/OBS, or multi-seat team passes.

## Reviewer Test Prompts

1. **Format, time, and open a script:**
   > "Estimate how long this script takes at 150 WPM, format it into short breath-paced teleprompter lines, and open it in YapCam: Welcome back everyone. Today I am sharing three simple habits for natural eye contact on camera without memorizing a word."
2. **Convert a transcript:**
   > "Convert this SRT snippet into a clean teleprompter script and check if it fits in 30 seconds."
3. **Check account status:**
   > "Check my YapCam account status."

## Links

- Setup & Docs: https://yapcam.cc/assistants
- Web Teleprompter: https://yapcam.cc/teleprompter
- Privacy Policy: https://yapcam.cc/legal/privacy
- Terms of Service: https://yapcam.cc/legal/terms
- Support: https://yapcam.cc/support (`hello@yapcam.cc`)
