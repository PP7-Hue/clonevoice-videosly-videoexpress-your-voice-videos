---
name: your-voice-video-three-apps
description: Turn one MP3 of the user's own voice and a one-line idea into a finished, captioned short video narrated in their cloned voice, using three connected apps - CloneVoice (browser automation, clones the voice), VideoExpress (browser automation, animates silent clips) and Videosly (MCP connector, imports the clips, narrates them with the cloned voice, adds captions and music, and assembles an editable project). Use when the user wants a video "in my own voice", a cloned-voice narrated video, a faceless channel video with their voice, or asks to combine CloneVoice, VideoExpress and Videosly.
---

# Your Voice, Your Video (CloneVoice + VideoExpress + Videosly)

Status: draft v0.1. Anything marked **(to confirm in app)** in the references has not been seen in a signed-in account: find the control by its visible text, and if it is not there, stop and tell the user what you see.

## Non-negotiables
1. **Consent first.** Clone only the user's own voice, or a voice they confirm they have written permission to clone. Never clone a celebrity, politician or anyone identifiable without that permission. Never tick a consent or Terms box for the user: they click it.
2. **Videosly MCP for everything it can do.** Import, voice, captions, music, assembly, edits and render all go through `videosly_*` tools. Use the browser only for CloneVoice and VideoExpress, which have no MCP.
3. **No keys in chat.** API keys between the apps are pasted by the user in each app's own Profile or Integrations screen. Never read, type, copy or repeat a key.
4. **One question, one gate.** Ask once for: the MP3 (attached), topic or script, length (default 30 s), format (9:16 default, 16:9 or 1:1), caption style (optional). Then the only approval stop is the narration (the Videosly guide asks for it): show the segmented script and wait for OK.
5. **Silent clips.** Every VideoExpress clip: **Create Video From Prompt**, the chosen aspect ratio, **Advanced Mode** on, **Video Only (No Sound)** on, **Manual Video Length** set to the segment's length, **Lipsync HD** off, **Narration** off, public gallery off. The narration comes from Videosly in the cloned voice.
6. **Clip length = narration length.** About 2.9 spoken words a second: a 5 s clip carries about 14 words, an 8 s clip about 23. One segment per clip.
7. **At most 5 VideoExpress renders at once.** Submit in waves.
8. **No staff or billing screens.** Never open account lists, user management, transactions, purchases or billing in any of the three apps.
9. **Render last.** `videosly_render_video` only when the user wants the mp4 or to post. Never call `videosly_post_video` or any delete tool unless the user asks in this chat.

## Order of work
1. Intake (one message). Check plan: `videosly_get_usage` (look for `has_mcp`, `max_duration_sec`).
2. Clone the voice in CloneVoice: `references/clonevoice-browser-flow.md`.
3. Write the narration as segments, show it, wait for OK: `references/videosly-mcp-flow.md` §3.
4. Make one silent clip per segment in VideoExpress: `references/videoexpress-browser-flow.md`.
5. Import the clips into Videosly: `videosly_find_media { source: "videoexpress" }` (preferred) or `videosly_upload_media` for local files.
6. Find the cloned voice id and a caption preset, then `videosly_generate_video` with `{ media }` pictures, `look.voice: "clonevoice:<id>"`, `look.captions.preset`.
7. Poll `videosly_get_video` at its `pollAfterSec`; when ready, `videosly_open_video` and report the look the video got.
8. Edits on request with `videosly_edit_video`; mp4 with `videosly_render_video`.

## Only stop for
A login page, a file upload the browser cannot do (the user uploads it and says "done"), a consent or Terms screen, the narration approval, a missing app connection (VideoExpress or CloneVoice not connected in Videosly), or an out-of-credits or plan-limit message.

## Final message
The Videosly video link or player, the voice and caption preset used, the clip list (VideoExpress id → segment), what was left for the user (for example a voice still to pick in the editor), and the mp4 link if rendered.

## References
- `references/clonevoice-browser-flow.md`
- `references/videoexpress-browser-flow.md`
- `references/videosly-mcp-flow.md`
- `../../docs/troubleshooting.md`
