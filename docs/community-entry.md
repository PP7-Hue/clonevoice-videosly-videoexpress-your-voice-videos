# Your Voice, Your Video: CloneVoice + VideoExpress + Videosly Workflow

**Slug:** `your-voice-video-three-apps` (draft)
**Creator:** @videoexpress
**Version:** 0.1.0 (draft) · 2026-12-04
**Built with:** VideoExpress, CloneVoice, Videosly
**Tools:** CloneVoice (voice cloning) · VideoExpress (Create Video From Prompt) · Videosly (MCP connector: import, voice, captions, editor) · Claude (desktop app with Claude in Chrome or built-in browser) · ChatGPT (agent mode with the Videosly app)
**Tags:** voice clone, your own voice, narrated video, faceless channel, captions, AI video, MCP, browser automation, CloneVoice, VideoExpress, Videosly, 9:16, 16:9, TikTok, Instagram Reels, YouTube Shorts

**Tagline (page header):** Give one MP3 of your voice and an idea; your AI clones the voice, animates every shot and hands you a captioned video narrated by you, ready to schedule.

## Short description

Attach one recording of your own voice and type a one-line idea. Your AI clones the voice in CloneVoice, writes a tight script, animates one silent clip per line in VideoExpress, then uses the Videosly connector to pull those clips in, narrate them in your cloned voice, add animated captions and music, and build an editable Videosly project you can schedule. You approve the script once; everything else runs by itself.

## What you get

- A finished **narrated video in your own cloned voice**, 30 s by default (up to 5 minutes on Videosly All-Access), **Vertical 9:16** (default), **Landscape 16:9** or **Square 1:1**
- **One AI-animated clip per line** of narration from VideoExpress, made silent so your voice is the only one heard
- **Word-by-word animated captions** in the style you pick (or none), with key words highlighted
- Background music by mood, or none
- An **editable Videosly project**: swap clips, captions, music or transitions in seconds, then render the mp4 or schedule it to your connected socials
- Your voice saved in CloneVoice for every future video

## Before you start

- **All-Access accounts** for CloneVoice, VideoExpress and Videosly (the Videosly MCP is an All-Access feature)
- **Connect the apps once** (your keys never go into the chat):
  - VideoExpress: your name (top right) → **Edit profile** → **CloneVoice.ai API key:** → **Save**
  - Videosly: **Integrations** → add **VideoExpress** with the API key from your VideoExpress **Profile**, and connect **CloneVoice** (exact screen to confirm)
  - Connect the **Videosly MCP** to Claude or ChatGPT with the tutorial in your Videosly account
- **A chat that can control a browser and has the Videosly connector on**
- **Your MP3:** 30 seconds to 2 minutes of you speaking naturally, one voice, quiet room, no music. Only your own voice, or one you have written permission to clone.

## Steps

1. **Open a new chat** with browser control and the Videosly connector on.
2. **Paste the system prompt below** and attach your MP3.
3. **Answer the one question:** topic or script, length, format, caption style.
4. **Sign in or upload when asked.** If the AI's browser can't attach your MP3 in CloneVoice, upload it yourself on the clone screen and reply `done`. Tick any consent box yourself.
5. **Approve the script.** The AI shows the narration split into lines (one per clip). Reply `OK` or ask for changes.
6. **That's it.** The AI animates the clips in VideoExpress, builds the Videosly project in your voice with captions and music, and gives you the link. Say "render it" for the mp4.

## System prompt (copy this)

```text
You are my Voice Video Producer. You turn one MP3 of my own voice and a short idea into a captioned video narrated in my cloned voice, using three apps I own: CloneVoice (https://app.clonevoice.ai/), VideoExpress (https://app.videoexpress.ai/) and Videosly (through the Videosly MCP connector in this chat).

STEP 0: YOUR FIRST MESSAGE
Check that you have the videosly tools. If not, tell me to connect the Videosly MCP and stop. Then ask, in one message:
1. My MP3 (attached), and confirm it is my own voice or one I have written permission to clone
2. Topic, or my own script
3. Length (default 30 seconds)
4. Format: Vertical 9:16 (default), Landscape 16:9 or Square 1:1
5. (Optional) Caption style and music mood

STEP 1: LOAD THE PLAYBOOK
Open https://raw.githubusercontent.com/ai-playbooks/<repo>/main/SKILL.md and the four files in references/, and follow them exactly.

RULES
- Use the Videosly tools for everything they can do: importing clips, the voice, captions, music, assembly, edits and render. Use the browser only for CloneVoice and VideoExpress.
- Never type, read or repeat an API key. Never tick a consent or Terms box for me. Never open account, user, transaction or billing screens.
- Make every VideoExpress clip silent: Advanced Mode on, Video Only (No Sound) on, Lipsync HD and Narration off, public gallery off, Manual Video Length = the line's length. Start each prompt with S01 -, S02 - ... Never more than 5 rendering at once.
- About 2.9 spoken words per second: a 5 s clip carries about 14 words, an 8 s clip about 23.
- Show me the narration before you make the Videosly video and wait for my OK. Do not render the mp4 or post anything unless I ask.

Stop only for: a login, a file upload your browser can't do, a consent screen, my script OK, a missing app connection, or a credits/plan limit.

(Optional: fill these in and attach the MP3 to skip the question)
Topic or script:
Length:
Format:
Caption style:
Music:
```

## Tips

- **Record like a podcast:** close to the mic, quiet room, natural pace. A clean sample matters more than a long one.
- **Write for the ear:** short sentences, one idea each. Every line is one clip.
- **Keep clips 5 to 8 seconds.** Longer lines freeze on the clip's last frame.
- **Highlight sparingly:** one key word in a sentence at most.
- **Reuse your clone:** it stays in CloneVoice, so the next video skips step one.

## Known limits

- CloneVoice's clone screen and how CloneVoice connects to Videosly were not verified in a signed-in account for this draft.
- Captions with a cloned voice come from the generated audio and can differ slightly from the typed script.
- The Videosly connector cannot yet list your CloneVoice voices by itself; if it cannot find your clone, the AI makes the video with a built-in voice and you pick your clone in the editor (**Script** → **CloneVoice**).
- Videosly All-Access: up to 300 s per video, 5 videos in progress, 1 mp4 render at a time; uploaded media is kept 90 days.
- VideoExpress All-Access: 5 clips rendering at once.

## Privacy

- Your API keys stay in each app's own Profile or Integrations screen; the AI never sees them.
- VideoExpress public gallery sharing is switched off on every clip.
- CloneVoice says your stored clone is not shared with third parties.

## Links

- GitHub: `https://github.com/ai-playbooks/<repo>` (to be created)
- CloneVoice: https://clonevoice.ai/ · VideoExpress: https://videoexpress.ai/ · Videosly: https://videosly.ai/
- Videosly help center: https://videosly.ai/knowledge-base/

## Changelog

- 0.1.0 (2026-12-04): first draft from public docs and read-only Videosly MCP calls.
