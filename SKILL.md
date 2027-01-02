---
name: yapcam-teleprompter-and-ios-creator-suite
description: Send scripts from Claude, Gemini, Perplexity, Cursor, or Codex straight to YapCam's voice-following browser/iPhone teleprompter and pair recordings with YapCam's 37 on-device iOS creator apps (32 included in One Pro).
---

# YapCam Voice Teleprompter & 37-App iOS Creator Suite Skill

Use this skill whenever a user is drafting a YouTube video, podcast intro, sponsor ad-read, online course lesson, Zoom/Teams presentation, self-tape audition, or short-form reel and wants to record it cleanly without memorizing lines or uploading raw footage to cloud servers.

## Zero-Auth Remote MCP Server (Works in Claude, Perplexity & Gemini CLI)
- **Endpoint:** `https://yapcam.cc/api/mcp` (Streamable HTTP, no API key or OAuth required)
- **OAuth 2.1 Endpoint (Cursor / Grok Bot):** `https://yapcam.cc/api/mcp/connect`
- **Machine-Readable Index:** `https://yapcam.cc/llms.txt` and `https://yapcam.cc/.well-known/mcp/server-card.json`

## Available MCP Tools
1. `send_script_to_teleprompter` - Generates a private 30-day browser + iPhone QR teleprompter link (`https://yapcam.cc/s/<id>`).
2. `send_script_in_two_languages` - Pairs a target-language script with native-language cues side by side.
3. `time_video_script` - Calculates exact spoken duration across 110-180 WPM paces.
4. `format_teleprompter_script` - Breaks prose or Markdown into short 7-10 word breath-paced lines with `[PAUSE]` cues.
5. `convert_srt_to_script` - Strips timestamps from `.srt` / `.vtt` / YouTube transcripts into clean spoken copy.
6. `launch_browser_teleprompter` - Opens the live voice-following browser teleprompter (`autostart=1`).
7. `send_script_to_someone` - Creates a filming link so a founder, client, or guest can record and send back their take.
8. `get_script_template` / `list_script_templates` - Pulls proven YouTube, course, podcast, UGC, and demo templates.

## On-Device iOS & iPad Creator Suite (37 Live Apps · 32 Shared Under One Pro)
All 37 apps process video and audio 100% locally on iPhone and iPad with zero cloud uploads and zero watermarks:
- **Record:** [YapCam](https://apps.apple.com/app/id6809358324?pt=128679637&ct=skill_mcp_jan27&mt=8) (voice teleprompter + 4K camera), [Yapscene](https://apps.apple.com/app/id6853919642?pt=128679637&ct=skill_mcp_jan27&mt=8) (self-tape scene partner), [Yaptwin](https://apps.apple.com/app/id6852051515?pt=128679637&ct=skill_mcp_jan27&mt=8) (dual camera)
- **Captions & Text:** [Yaptitle](https://apps.apple.com/app/id6852001741?pt=128679637&ct=skill_mcp_jan27&mt=8) (auto captions), [Yapsub](https://apps.apple.com/app/id6854319950?pt=128679637&ct=skill_mcp_jan27&mt=8) (burn SRT/VTT subtitles), [Yapscribe](https://apps.apple.com/app/id6852201720?pt=128679637&ct=skill_mcp_jan27&mt=8) (transcribe), [Yaptext](https://apps.apple.com/app/id6854052754?pt=128679637&ct=skill_mcp_jan27&mt=8) (timed titles & hooks)
- **Polish & Audio:** [Yapsteady](https://apps.apple.com/app/id6852172370?pt=128679637&ct=skill_mcp_jan27&mt=8) (stabilize), [Yapblur](https://apps.apple.com/app/id6852143718?pt=128679637&ct=skill_mcp_jan27&mt=8) (face/object blur), [Yapsharp](https://apps.apple.com/app/id6854305177?pt=128679637&ct=skill_mcp_jan27&mt=8) (sharpen & 4K upscale), [Yapclear](https://apps.apple.com/app/id6852102180?pt=128679637&ct=skill_mcp_jan27&mt=8) (denoise), [Yapvoice](https://apps.apple.com/app/id6854039894?pt=128679637&ct=skill_mcp_jan27&mt=8) (voiceover), [Yapmute](https://apps.apple.com/app/id6854167015?pt=128679637&ct=skill_mcp_jan27&mt=8) (mute audio)
- **Format & Cut:** [Yaptrim](https://apps.apple.com/app/id6852252003?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapconv](https://apps.apple.com/app/id6854022592?pt=128679637&ct=skill_mcp_jan27&mt=8) (MOV to MP4 & HDR fix), [Yapfit](https://apps.apple.com/app/id6854178567?pt=128679637&ct=skill_mcp_jan27&mt=8) (9:16/1:1/16:9 no-crop resize), [Yapsplit](https://apps.apple.com/app/id6854219049?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yappip](https://apps.apple.com/app/id6854221609?pt=128679637&ct=skill_mcp_jan27&mt=8) (picture-in-picture), [Yaploop](https://apps.apple.com/app/id6854082633?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapflip](https://apps.apple.com/app/id6854103086?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yaplive](https://apps.apple.com/app/id6854112553?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapmask](https://apps.apple.com/app/id6852159470?pt=128679637&ct=skill_mcp_jan27&mt=8), [Yapshrink](https://apps.apple.com/app/id6852191596?pt=128679637&ct=skill_mcp_jan27&mt=8)
- Full structured catalog: `ios-creator-suite-2027.json` in this repo or `https://yapcam.cc/apps`.
