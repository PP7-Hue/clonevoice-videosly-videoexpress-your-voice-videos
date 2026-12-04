# Your Voice, Your Video: CloneVoice + VideoExpress + Videosly Workflow v0.1 (draft)

Give your AI agent **one MP3 of your own voice** and a one-line idea. It clones your voice in [CloneVoice](https://app.clonevoice.ai/), animates every shot in [VideoExpress](https://app.videoexpress.ai/), then hands the finished clips to [Videosly](https://app.videosly.ai/) through the **Videosly MCP connector**, which narrates them **in your cloned voice**, adds animated captions and music, and assembles an editable project you can schedule straight to your socials. Three apps, one prompt, your own voice on every video.

**Community page:** *(to be published)* `community.dualup.com/@videoexpress/workflows/<slug>`

> **Status: DRAFT.** Steps marked **(to confirm in app)** have not yet been checked in a signed-in account. See CHANGELOG.md.

## Quick start (3 minutes)

1. **Own all three apps** (All-Access): CloneVoice, VideoExpress and Videosly. The Videosly MCP is an All-Access feature.
2. **Connect them once** (you do this, the agent never handles keys):
   - VideoExpress → **Profile** → paste your **CloneVoice.ai API key** → **Save**.
   - Videosly → **Integrations** → add **VideoExpress** (key from your VideoExpress **Profile**) and **CloneVoice** (to confirm in app).
   - Connect the **Videosly MCP** to Claude or ChatGPT with the tutorial inside your Videosly account.
3. Open a **chat that can control a browser and has the Videosly connector on**: Claude (desktop app with Claude in Chrome or the built-in browser) or ChatGPT agent mode with the Videosly app connected.
4. **Paste the prompt** from the community page and **attach your MP3** (a clean 30 s to 2 min recording of your own voice, no music).
5. Answer the one question: topic or script, length (default 30 s), format (9:16 default), caption style (optional).
6. Approve the narration when the agent shows it. It then produces everything and gives you the Videosly link.

The agent only comes back to you for: a login, a file upload its browser can't do, a consent or Terms screen, the narration OK, or an out-of-credits screen.

**Only clone your own voice, or a voice whose owner gave you written permission.**

## How it works

| Stage | App | What the agent does |
|---|---|---|
| 1. Clone | CloneVoice (browser) | Uploads your MP3 to the voice-cloning screen, names the voice `[Your name] - clone`, accepts nothing on your behalf, waits for the clone and tests it with one sentence |
| 2. Link | CloneVoice → Videosly | Your connected CloneVoice account makes the clone selectable in Videosly as `clonevoice:<voice id>` |
| 3. Script | Chat | Writes the narration (about 2.9 words a second) split into one segment per shot, and shows it to you for an OK |
| 4. Animate | VideoExpress (browser) | One silent 5 to 8 s clip per segment with **Create Video From Prompt**, **Video Only (No Sound)** on, public gallery off, at most 5 rendering at once |
| 5. Import | Videosly MCP | Finds the new clips in your connected VideoExpress account (`videosly_find_media`, source `videoexpress`), or uploads local mp4s (`videosly_upload_media`) |
| 6. Assemble | Videosly MCP | `videosly_generate_video` with your clips as the pictures, your cloned voice, a caption preset and music; nothing is drawn, so no picture credits are used |
| 7. Polish | Videosly MCP | `videosly_open_video` to review, `videosly_edit_video` for captions, music, highlights, transitions; `videosly_render_video` only when you want the mp4 |

## Files

| File | Use it for |
|---|---|
| [SKILL.md](skills/clonevoice-videosly-videoexpress-your-voice-videos/SKILL.md) | The Agent Skill: the rules and the order of work |
| [references/clonevoice-browser-flow.md](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/clonevoice-browser-flow.md) | Cloning the voice in CloneVoice and connecting it (most steps to confirm in app) |
| [references/videoexpress-browser-flow.md](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videoexpress-browser-flow.md) | Making the silent clips in VideoExpress, with labels from the live app |
| [references/videosly-mcp-flow.md](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-mcp-flow.md) | Every Videosly MCP call, with exact parameters |
| [references/troubleshooting.md](docs/troubleshooting.md) | Symptom → fix |

## Good to know

- **Consent.** A cloned voice is a real person's voice. Clone only your own, or one you have written permission for. CloneVoice's own terms say the same.
- **Captions with a cloned voice** are timed from the generated audio, so punctuation or capitals can differ slightly from your script (Videosly help center).
- **Your clips, no drawing.** Clips you bring in are copied into the video as they are: Videosly draws nothing for them and uses no picture of your plan.
- **Lengths.** Videosly All-Access caps a video at 300 s. A clip plays while its narration is spoken; if the narration runs longer the clip holds its last frame unless the agent sets `loop`.
- **Privacy.** The agent unticks VideoExpress's public gallery sharing on every clip and never opens account or billing screens.
- VideoExpress All-Access renders up to 5 clips in parallel; Videosly makes one mp4 render at a time.
