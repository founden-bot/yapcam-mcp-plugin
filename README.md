# YapCam Voice Teleprompter MCP Plugin & Agent Skill (Claude, Gemini CLI, Perplexity, Cursor & Grok Bot)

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
## January 2027 Browser Teleprompter & Web Pro (Zero App Store Install)

Record straight in Chrome, Edge, Firefox, or Safari on Windows, Mac, Chromebook, or Linux with zero upload:

- **YouTubers & weekly creators:** [Weekly Talking-Head Batch Studio](https://yapcam.cc/weekly-video?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) (film 4 videos in one sitting with mid-take **Say again** mistake auto-cut and script-matched `.SRT`/`.VTT` captions).
- **Founders, consultants & executive presenters:** [Client Update & Async Intro Studio](https://yapcam.cc/client-video?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) (turn 3 to 5 bullets into eye-line cues with local lower-third name/role video branding).
- **Educators & course teams:** [University & Course Teleprompter](https://yapcam.cc/education?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) (PowerPoint speaker-notes import, floating window over Canvas/Panopto/Zoom, and self-serve 5-seat `$69/yr` or 15-seat `$149/yr` passes).
- **Webinar hosts & sales teams:** [Floating Teleprompter over Zoom/Meet/Teams/Loom](https://yapcam.cc/floating-teleprompter?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) and [Team Passes](https://yapcam.cc/teams?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro).
- **Direct Stripe Web Pro:** Free to start (`15 min/week` Follow voice, `3` recordings/floating windows per week). Unlimited Web Pro starts with a **7-day free trial with no credit card required ($0 today)**, plus **25% off** your first payment through Jan 31, 2027 with `START2027` (`$4.49` first month, `$14.25` first year, `$36.75` lifetime, or `$7.49` once for Web Pro Voice) at [yapcam.cc/pricing#web-pro](https://yapcam.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro#web-pro).

## Live Interactive Script Pacing Tool & Free Voice Teleprompter (2027)

- **Interactive YouTube, Podcast, Loom & Course Script Pacing Tool:** https://founden-bot.github.io/video-script-templates/
- **Free Voice-Following Browser Teleprompter (instant start, zero install):** https://yapcam.cc/teleprompter?autostart=1&utm_source=github&utm_medium=readme&utm_campaign=jan2027_creator
- **Zero-Auth Remote MCP (Claude, Perplexity, Gemini, Cursor, ChatGPT: 11 tools, v1.2.0):** `https://yapcam.cc/api/mcp` ([setup guide](https://yapcam.cc/assistants?utm_source=github&utm_medium=readme&utm_campaign=jan2027_creator))
- **Web Pro & Educator/Team Passes (7-day free trial, no credit card required; `START2027` / `TEAM2027` 25% off):** https://yapcam.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=jan2027_creator


## Connect Claude, Perplexity, Gemini CLI, Cursor & Grok Bot (Zero-Auth Remote MCP)

YapCam exposes an open Streamable HTTP MCP server with 11 creator tools (send scripts to browser/iPhone teleprompter, two-language scripts, WPM script timing, breath-paced line formatting, SRT/VTT conversion, rehearsal cues, and team filming links):

- **Zero-auth endpoint (Claude, Perplexity, Gemini CLI):** `https://yapcam.cc/api/mcp`
- **OAuth 2.1 endpoint (Cursor, Grok Bot, account-linked sessions):** `https://yapcam.cc/api/mcp/connect`
- **Discovery manifests:** [`/llms.txt`](https://yapcam.cc/llms.txt) · [`/.well-known/ai-catalog.json`](https://yapcam.cc/.well-known/ai-catalog.json) · [`/.well-known/mcp/server-card.json`](https://yapcam.cc/.well-known/mcp/server-card.json)

**Claude Code (one command):**
```bash
claude mcp add --transport http yapcam https://yapcam.cc/api/mcp
```

**Gemini CLI (`~/.gemini/settings.json`):**
```json
{
  "mcpServers": {
    "yapcam": {
      "httpUrl": "https://yapcam.cc/api/mcp"
    }
  }
}
```

**Perplexity Pro / Max:** Settings -> Connectors -> Custom connector (Remote) -> URL `https://yapcam.cc/api/mcp` (no token required).

Browser Web Pro (direct Stripe, 7-day no-card trial, code `START2027` for 25% off first payment): [yapcam.cc/pricing](https://yapcam.cc/pricing?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27).

## On-Device iOS & iPad Creator Suite (37 Live Apps, 32 Unlocked by One Pro)

Record with [YapCam](https://apps.apple.com/app/id6809358324?pt=128679637&ct=gh_mcp_jan27&mt=8) on iPhone, iPad, or Apple Silicon Mac (voice-following teleprompter in 33 languages, 4K 60fps, zero cloud uploads), then polish, caption, resize, and convert clips locally with YapCam's companion iOS suite. **One Pro subscription unlocks 32 live companion apps on the same device** (7-day free Yearly trial in 175 territories; redeem code `START2027` for 1 full month free on Yearly through Feb 28, 2027). Full catalog: [yapcam.cc/apps](https://yapcam.cc/apps?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27).

### 13 Newly Live iOS Creator Apps (January 2027)

| App | What it does (100% on-device) | One Pro | Links |
| --- | --- | --- | --- |
| **Yapscene** | Line learner & scene partner | Included | [App Store](https://apps.apple.com/app/id6853919642?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/self-tape?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapconv** | Convert video & fix HDR | Included | [App Store](https://apps.apple.com/app/id6854022592?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/mov-to-mp4?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapvoice** | Record voiceover & narration | Included | [App Store](https://apps.apple.com/app/id6854039894?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/voiceover-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yaptext** | Timed titles, hooks & callouts | Included | [App Store](https://apps.apple.com/app/id6854052754?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/add-text-to-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yaploop** | Repeat, Bounce & Crossfade | Included | [App Store](https://apps.apple.com/app/id6854082633?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/loop-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapflip** | Mirror, Turn 90° & Straighten | Included | [App Store](https://apps.apple.com/app/id6854103086?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/rotate-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yaplive** | Live Wallpaper & MP4 Converter | Included | [App Store](https://apps.apple.com/app/id6854112553?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/live-photo-to-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapmute** | Remove Audio & Silence Clips | Included | [App Store](https://apps.apple.com/app/id6854167015?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/mute-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapfit** | No Crop 9:16, 1:1 & 16:9 Fit | Included | [App Store](https://apps.apple.com/app/id6854178567?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/resize-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapsplit** | Cut Clips Into Equal Parts | Included | [App Store](https://apps.apple.com/app/id6854219049?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/split-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yappip** | Video Over Video & Reactions | Included | [App Store](https://apps.apple.com/app/id6854221609?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/picture-in-picture-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapsharp** | Sharpen, Denoise & 4K Upscale | Included | [App Store](https://apps.apple.com/app/id6854305177?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/enhance-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapsub** | Burn SRT & VTT Into Video | Included | [App Store](https://apps.apple.com/app/id6854319950?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/add-subtitles-to-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |

### Top Live Companion Apps (Record, Stabilize, Caption, Blur & Trim)

| App | What it does (100% on-device) | Links |
| --- | --- | --- |
| **Yapsteady** | Fix shaky video on-device | [App Store](https://apps.apple.com/app/id6852172370?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/stabilize-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yaptwin** | Dual cam: film both at once | [App Store](https://apps.apple.com/app/id6852051515?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/dual-camera?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yaptitle** | Add subtitles to your videos | [App Store](https://apps.apple.com/app/id6852001741?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/captions?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapclear** | Clean audio in any video | [App Store](https://apps.apple.com/app/id6852102180?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapspeed** | Slow Motion & Fast Timelapse | [App Store](https://apps.apple.com/app/id6852228086?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/video-speed?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapmask** | Remove & change BG on-device | [App Store](https://apps.apple.com/app/id6852159470?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/remove-video-background?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapscribe** | Video & Audio to Text Offline | [App Store](https://apps.apple.com/app/id6852201720?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/transcribe-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapshrink** | Shrink video size on-device | [App Store](https://apps.apple.com/app/id6852191596?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/compress-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yaptrim** | Cut Edges & Middle Offline | [App Store](https://apps.apple.com/app/id6852252003?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/trim-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
| **Yapblur** | Auto face track, mosaic, photo | [App Store](https://apps.apple.com/app/id6852143718?pt=128679637&ct=gh_mcp_jan27&mt=8) · [Web Guide](https://yapcam.cc/blur-video?utm_source=github&utm_medium=repo&utm_campaign=gh_mcp_jan27) |
## 37 Offline iOS Video Creator Apps (2027 Suite)

Every app below processes 100% on-device on iPhone and iPad with zero cloud uploads and zero watermarks. Use offer code **`START2027`** on Apple's App Store for your **1st month free on Yearly**. One **YapCam Pro** subscription unlocks YapCam plus all 32 companion apps in the One Pro family (and Pro inside any of the 32 companion apps unlocks all 32 companion apps).

- Full interactive directory with direct 1-tap `START2027` App Store redeem links: **[Offline iPhone Creator Suite (37 Apps)](https://founden-bot.github.io/video-script-templates/ios-creator-suite.html)**
- Core apps: [YapCam Teleprompter](https://apps.apple.com/app/id6809358324) | [Yaptrim (Trim & Cut Middle)](https://apps.apple.com/app/id6852252003) | [Yapblur (Auto Face/Plate Blur)](https://apps.apple.com/app/id6852143718) | [Yaptitle (40-Language Offline Captions)](https://apps.apple.com/app/id6852001741) | [Yaptwin (Dual Camera)](https://apps.apple.com/app/id6852051515) | [Yapsteady (Video Stabilizer)](https://apps.apple.com/app/id6852172370) | [All 37 Apps on yapcam.cc/apps](https://yapcam.cc/apps)

### Unscripted Calls, Webinars & Online Courses (Bullet-Point Mode)

Prefer short talking points instead of reading word-for-word? Launch YapCam's free browser [Bullet-Point Teleprompter](https://yapcam.cc/bullet-point-teleprompter?utm_source=github&utm_medium=readme&utm_campaign=jan2027_bullet_prompter) (6 timed 2027 presets for client calls, Zoom/Meet webinars, courses, YouTube, LinkedIn, and podcasts; zero sign-up; [CC-BY-4.0 outlines pack](https://founden-bot.github.io/video-script-templates/bullet-point-teleprompter-2027.html)).
