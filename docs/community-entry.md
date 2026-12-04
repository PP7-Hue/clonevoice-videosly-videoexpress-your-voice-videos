# Your Voice, Your Video

- **Built with** CloneVoice.ai, VideoExpress.ai and Videosly.ai
- **Workflow slug** `your-voice-video-three-apps`
- **Version** 0.3.0 · tested end to end 2026-12-04
- **Tags** Voice cloning, faceless video, captions, browser automation, MCP

Give your AI one recording of your voice and one idea. CloneVoice makes the narrator, VideoExpress makes the shots and Videosly brings them together. You get an editable video in your voice and can change a shot or the captions before exporting it.

## What you need

- An MP3 with a single clear speaker. Use your own voice or one you have written permission to clone.
- Access to voice creation in CloneVoice, clip generation in VideoExpress and the Videosly MCP. Videosly includes its MCP with All-Access. [Videosly setup help](https://videosly.ai/knowledge-base/getting-started/)
- One chat with browser control and the Videosly MCP enabled. If a connection needs a key, you enter it privately in the app.

## Run the workflow

1. Paste the prompt below, attach your MP3 and describe your idea. You can say “landscape,” name a caption style or request music. Defaults are about 30 seconds, vertical, captions on and no music.
2. The agent clones your voice using the CloneVoice browser app and writes a short script. Approve the narration. You also handle any sign-in, permission or consent screen.
3. The agent makes the silent shots in VideoExpress. Its clips appear in the Videosly connector. Your voice arrives through the separate CloneVoice connection. Videosly assembles both into one project.
4. Review the project and ask for any edits. Say “render an MP4” when you want a file.

**Status.** Tested end to end on 2026-12-04: cloned voice, two private silent VideoExpress clips and one narrated, captioned Videosly project in that voice. The Videosly voice picker fallback is **(to confirm in app)**. If the connector cannot list your clone, the agent handles the specific lookup or selection in the Videosly browser and returns to MCP. A temporary working narrator requires your explicit agreement. Only the verified clone qualifies for final delivery.

## Copy this prompt

```text
Use my attached MP3 and idea to make one editable, captioned Videosly video in my cloned voice. Use preferences I already gave you. Otherwise aim for 30 seconds, 9:16, captions on and no music. Ask only for a missing input or, if unclear, whether the voice is mine or I have written permission to clone it.

1. Check browser automation and the Videosly MCP in this chat. Read videosly_get_guide and videosly_get_usage. I handle sign-in, passwords, codes, keys, authorization, consent, Terms, billing and user screens privately. Pause browser observation during handoff and resume on a nonsensitive screen.
2. Use browser automation at app.clonevoice.ai to clone my MP3, or reuse my finished clone if My Voices already has one. I attach the file and tick the terms box myself. If the browser cannot attach it, leave the uploader open for me. Keep the clone's exact name and any explicitly shown nonsecret voice ID.
3. Resolve my clone through the CloneVoice–Videosly connection. Take the numeric `id` from the clone's result block in CloneVoice My Voices and use `clonevoice:<id>` (the `uuid` fails; the clone is not listed by videosly_find_options but works by ID). If that fails, automate the lookup at app.videosly.ai (to confirm in app). In this job's existing project the documented picker is under Script → CloneVoice. If only a name is visible and the picker needs a project, prefer an editable draft without narration if MCP supports it. If generation requires a temporary narrator, explain the private working voice and any extra voice generation when showing me the script. Use it only with my explicit OK. If I decline and there is no usable ID or draft, stop. The final voice must be my clone.
4. Show me the exact narration in shot order and wait for my OK. At app.videoexpress.ai make one private, silent clip per approved line. Tag both prompts with a unique project, shot and take. Disable public gallery sharing before both Create Image and Create Video. Set the aspect ratio, Advanced Mode on, Video Only (No Sound) on, lip sync and narration off, and the 3–10 second target. Preview each accepted take.
5. Call videosly_find_media {"source":"videoexpress"}. Match each take to its returned ve:<id> by tag and preview. Choose captions and any music with videosly_find_options. For a known clone ID, use videosly_generate_video for one ordered composition with those media IDs, the approved lines, look.voice set to "clonevoice:<voice id>" and a unique idempotencyKey. For the picker-only route, create only the agreed private draft using MCP, get its videoId, apply the named clone there by browser and continue using that same videoId. Voice handoffs by browser are (to confirm in app).
6. For a missing integration or any single unsupported operation, automate only that step at app.videosly.ai. Give me control before credentials or consent, then repeat the MCP lookup or read back the same project. Use videosly_get_video at pollAfterSec, videosly_open_video for review and videosly_edit_video for fixes. Confirm the voice, clip order, captions and actual duration. Return the player or actual link and disclose any unchecked playback. Render an MP4 only if I ask. Leave posting, scheduling and deletion outside this job.
```

## Example

“This MP3 is my voice. Explain why water collects on the outside of a cold glass. Make it 30 seconds, in landscape.” The four shots show the first droplets, water vapor in the air, condensation on the glass and the droplets returning after the glass is wiped.
