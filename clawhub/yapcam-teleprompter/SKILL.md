---
name: yapcam-teleprompter
description: Send YouTube, podcast, webinar, or course scripts straight to YapCam's voice-following teleprompter (browser, OBS Studio dock, iPhone, iPad, Mac), time spoken duration, format cue lines, and convert SRT/VTT transcripts via zero-auth remote MCP.
version: 1.2.0
homepage: https://yapcam.cc/assistants?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro
metadata:
  openclaw:
    requires:
      bins:
        - curl
    emoji: "🎬"
tags:
  - mcp
  - teleprompter
  - video
  - youtube
  - podcast
  - obs
  - scripts
  - captions
  - creators
---

# YapCam Voice-Following Teleprompter

Send any spoken script from an AI assistant straight into [YapCam](https://yapcam.cc/teleprompter?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro) so the creator reads naturally into the camera lens while the text scrolls with their voice, pauses when they pause, and catches up if they ad-lib.

- **Zero-Auth Remote MCP Server (Streamable HTTP, 11 tools, no API key required):** `https://yapcam.cc/api/mcp`
- **OAuth 2.1 Remote MCP Server (Cursor / Grok Bot, 13 tools):** `https://yapcam.cc/api/mcp/connect`
- **Free Browser Teleprompter (zero install, zero upload):** https://yapcam.cc/teleprompter?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro
- **Free OBS Studio Custom Browser Dock:** https://yapcam.cc/obs-dock?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro
- **Floating Teleprompter over Zoom, Meet, Teams & Loom:** https://yapcam.cc/floating-teleprompter?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro
- **Web Pro & Team Passes (7-day no-card free trial; code `START2027` 25% off through Jan 31, 2027):** https://yapcam.cc/pricing?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro#web-pro
- **Open-Source Reference Repository (MIT):** https://github.com/founden-bot/yapcam-mcp-plugin

## Safety and Privacy Rules

- No API key, account, or secret is required for the 11 public tools at `https://yapcam.cc/api/mcp`.
- Only send script text the user explicitly asks to time, format, convert, or open in the teleprompter. Never send secrets, credentials, or private personal data.
- `send_script_to_teleprompter` returns a private, unlisted 30-day link (`https://yapcam.cc/s/<id>`). `launch_browser_teleprompter` encodes the script client-side in the URL hash (`#s=...`) so the script text never leaves the user's browser.
- This skill uses only `curl` (or native Streamable HTTP MCP) against `https://yapcam.cc/api/mcp` and never downloads or executes remote code.

## Verified Live MCP Tools (11 Zero-Auth Tools)

1. `send_script_to_teleprompter(script, title?, language?)`: Creates a private 30-day teleprompter link (`https://yapcam.cc/s/<id>`) that opens in the browser on desktop and in the YapCam app on iPhone/iPad, plus spoken duration and word count.
2. `launch_browser_teleprompter(script, words_per_minute?, mode?, target_minutes?, language?, mirror?)`: Returns a zero-upload browser teleprompter URL (`read`, `practice`, or `record` webcam mode, optional glass `mirror`).
3. `send_script_to_someone(script, people, from?, title?, note?, film_by?, language?)`: Generates private filming links so a client, founder, teammate, or guest can record their lines on camera and send back the take.
4. `send_script_in_two_languages(versions, title?)`: Loads two language versions of a video script into one teleprompter link for back-to-back bilingual takes.
5. `time_script(script, words_per_minute?, target_seconds?)`: Counts words, computes spoken runtime at the chosen WPM (default ~150 WPM, based on YapCam's 391-audiobook 157 WPM median study), and tells how many words to trim or add to hit a target runtime.
6. `estimate_script_duration(script, words_per_minute?, target_seconds?)`: Benchmarks a script across slow (115 WPM), natural (135 WPM), conversational (150 WPM), and brisk (170 WPM) paces and flags long sentences.
7. `video_script_wpm_timer(script, words_per_minute?, pause_seconds?, target_seconds?)`: Computes pause-adjusted runtime with hook and breath beats for YouTube, podcast ad reads, and course lessons.
8. `format_teleprompter_script(script, max_words_per_line?, strip_markdown?, strip_stage_directions?, add_pause_cues?)`: Strips Markdown and stage notes and wraps drafts into short breath-paced teleprompter lines.
9. `convert_srt_to_script(transcript, strip_stage_cues?, target_paragraph_words?)`: Cleans `.srt`, `.vtt`, or YouTube auto-caption transcripts into readable spoken paragraphs.
10. `get_video_starter(format?, language?)`: Returns an editable YouTube intro, LinkedIn team update, course welcome, or sales follow-up opener in English, German, Japanese, or Spanish.
11. `calculate_prompter_distance_font(distance_ft, device?, words_per_minute?)`: Computes readable font size (px), narrow column width, and eye-sweep angle for iPhone, iPad, or Mac at 1 to 10 feet.

## 1. Time and Format a Video Script via JSON-RPC

```bash
curl -s -X POST https://yapcam.cc/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "time_script",
      "arguments": {
        "script": "Welcome back. Today I will show you how to record clean talking-head lessons in one take without memorizing a single line.",
        "words_per_minute": 150,
        "target_seconds": 30
      }
    }
  }'
```

## 2. Open a Finished Script Directly in YapCam's Voice Teleprompter

```bash
curl -s -X POST https://yapcam.cc/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "send_script_to_teleprompter",
      "arguments": {
        "title": "January 2027 YouTube Intro",
        "language": "en-US",
        "script": "Welcome back to the channel.\n\nIn the next three minutes, I will walk through the exact setup we use to film weekly videos in one take."
      }
    }
  }'
```

## Recommended Creator Workflows

- **YouTube & Weekly Video Batching:** Draft 4 scripts -> call `format_teleprompter_script` -> open in [yapcam.cc/weekly-video](https://yapcam.cc/weekly-video?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro) with mid-take **Say again** mistake auto-cut and script-matched `.SRT`/`.VTT` captions.
- **OBS Studio Streamers & Course Creators:** Load [yapcam.cc/obs-dock](https://yapcam.cc/obs-dock?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro) as an OBS Custom Browser Dock for local voice-following inside OBS.
- **Bullet-Point Webinars & Client Calls:** Use [yapcam.cc/bullet-point-teleprompter](https://yapcam.cc/bullet-point-teleprompter?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro) for unscripted calls with per-topic timers and a floating window.
- **Web Pro & Educator/Team Passes:** Free to start (`15 min/week` Follow voice, 3 webcam recordings or floating windows/week). Unlimited Web Pro starts with a **7-day free trial with no card required** ($0 today), plus `START2027` / `TEAM2027` 25% off through Jan 31, 2027 at [yapcam.cc/pricing](https://yapcam.cc/pricing?utm_source=clawhub&utm_medium=skill&utm_campaign=jan2027_web_pro#web-pro).
