---
name: yapcam-teleprompter-and-ios-creator-suite
description: Send scripts from Claude, Gemini, Perplexity, Cursor, OpenClaw, or Codex straight to YapCam's voice-following browser, OBS, Mac, and iPhone/iPad teleprompter via zero-auth remote MCP (11 live tools) and pair recordings with YapCam's 37 on-device iOS creator apps.
---

# YapCam Voice Teleprompter & 37-App iOS Creator Suite Skill

Use this skill whenever a user is drafting a YouTube video, podcast intro, sponsor ad read, online course lesson, Zoom/Teams presentation, self-tape audition, or short-form reel and wants to record cleanly without memorizing lines or uploading raw footage to cloud servers.

## Remote MCP Endpoints
- **Zero-Auth Remote MCP Server (Claude, Perplexity, Gemini CLI, OpenClaw, 11 tools):** `https://yapcam.cc/api/mcp`
- **OAuth 2.1 Remote MCP Server (Cursor, Grok Bot, 13 tools):** `https://yapcam.cc/api/mcp/connect`
- **Machine-Readable Index:** `https://yapcam.cc/llms.txt` and `https://yapcam.cc/.well-known/mcp/server-card.json`

## Verified Live MCP Tools (11 Zero-Auth + 2 OAuth Account Tools)
1. `send_script_to_teleprompter` - Generates a private 30-day browser + iPhone QR teleprompter link (`https://yapcam.cc/s/<id>`).
2. `launch_browser_teleprompter` - Generates a zero-upload browser teleprompter URL (`read`, `practice`, or `record` mode, optional mirror).
3. `send_script_to_someone` - Creates private filming links so a founder, client, or guest can record and send back their take.
4. `send_script_in_two_languages` - Pairs two language versions of a video script side by side for bilingual recording.
5. `time_script` - Counts words, calculates spoken duration at target WPM, and tells how many words to trim or add.
6. `estimate_script_duration` - Benchmarks a script across 115, 135, 150, and 170 WPM paces and flags long sentences.
7. `video_script_wpm_timer` - Computes pause-adjusted runtime with breath and hook beat markers.
8. `format_teleprompter_script` - Strips Markdown/notes and breaks drafts into short breath-paced teleprompter lines.
9. `convert_srt_to_script` - Strips timestamps from `.srt`, `.vtt`, or YouTube auto-caption transcripts into clean spoken copy.
10. `get_video_starter` - Returns an editable YouTube, LinkedIn, course, or sales opener in EN, DE, JA, or ES.
11. `calculate_prompter_distance_font` - Computes optimal font size, column width, and eye-sweep angle for iPhone, iPad, or Mac at 1-10 ft.
12. `check_account_status` (OAuth 2.1) - Checks signed-in YapCam plan and weekly allowances.
13. `get_upgrade_link` (OAuth 2.1) - Returns direct checkout or 7-day no-card Web Pro trial link.

## January 2027 Web Teleprompter & Pro Offers
- **Free Voice-Following Browser Teleprompter:** https://yapcam.cc/teleprompter (no sign-up, zero upload, mid-take Say again retake auto-cut, script-matched `.SRT`/`.VTT` captions)
- **OBS Studio Custom Browser Dock:** https://yapcam.cc/obs-dock
- **Floating Teleprompter (Zoom, Meet, Teams, Loom):** https://yapcam.cc/floating-teleprompter
- **Bullet-Point Teleprompter (Unscripted Calls & Webinars):** https://yapcam.cc/bullet-point-teleprompter
- **Web Pro & Team Passes:** 7-day free trial with no card required ($0 today), plus `START2027` / `TEAM2027` 25% off through Jan 31, 2027 at https://yapcam.cc/pricing#web-pro (and 5-seat / 15-seat team & faculty passes at https://yapcam.cc/teams and https://yapcam.cc/education).
- **Creator Partner Program:** Earn 30% of net payments for 12 months (10% off first Web Pro payment and first 2 months free on iPhone/iPad Yearly for your audience) at https://yapcam.cc/affiliates.

## On-Device iOS & iPad Creator Suite (37 Live Apps, 32 Shared Under One Pro)
All 37 apps process video and audio 100% locally on iPhone and iPad with zero cloud uploads and zero watermarks:
- **Record:** [YapCam](https://apps.apple.com/app/id6809358324?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapscene](https://apps.apple.com/app/id6853919642?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yaptwin](https://apps.apple.com/app/id6852051515?pt=128679637&ct=skill_mcp_jan27&mt=8)
- **Captions & Text:** [Yaptitle](https://apps.apple.com/app/id6852001741?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapsub](https://apps.apple.com/app/id6854319950?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapscribe](https://apps.apple.com/app/id6852201720?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yaptext](https://apps.apple.com/app/id6854052754?pt=128679637&ct=skill_mcp_jan27&mt=8)
- **Polish & Audio:** [Yapsteady](https://apps.apple.com/app/id6852172370?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapblur](https://apps.apple.com/app/id6852143718?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapsharp](https://apps.apple.com/app/id6854305177?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapclear](https://apps.apple.com/app/id6852102180?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapvoice](https://apps.apple.com/app/id6854039894?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapmute](https://apps.apple.com/app/id6854167015?pt=128679637&ct=skill_mcp_jan27&mt=8)
- **Format & Cut:** [Yaptrim](https://apps.apple.com/app/id6852252003?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapconv](https://apps.apple.com/app/id6854022592?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapfit](https://apps.apple.com/app/id6854178567?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapsplit](https://apps.apple.com/app/id6854219049?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yappip](https://apps.apple.com/app/id6854221609?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yaploop](https://apps.apple.com/app/id6854082633?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapflip](https://apps.apple.com/app/id6854103086?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yaplive](https://apps.apple.com/app/id6854112553?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapmask](https://apps.apple.com/app/id6852159470?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapshrink](https://apps.apple.com/app/id6852191596?pt=128679637&ct=skill_mcp_jan27&mt=8)
- Full structured catalog: `ios-creator-suite-2027.json` in this repo or `https://yapcam.cc/apps`.
