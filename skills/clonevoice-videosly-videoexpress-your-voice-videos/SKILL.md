---
name: clonevoice-videosly-videoexpress-your-voice-videos
description: Turn an MP3 of the user's voice and a video idea into a captioned Videosly project. Use for a video in my own voice or a faceless explainer that combines CloneVoice voice cloning, silent VideoExpress footage and Videosly editing.
---

# Make a video in the user's own voice

Take the MP3 and the idea. Default to about 30 seconds, vertical 9:16, captions on and no music unless directed otherwise. Return one editable Videosly project. Render an MP4 when requested.

1. Check that the chat has browser automation and the Videosly MCP. Read `videosly_get_guide` and `videosly_get_usage`. Ask only for a missing input or clarification of voice ownership or written permission. The user handles passwords, sign-in, keys, permissions, consent and Terms, billing, transactions and user-management screens privately.
2. Use the browser at app.clonevoice.ai to clone the supplied MP3. Preserve the unique clone name and any explicitly displayed nonsecret voice ID. Signed-in clone controls are **(to confirm in app)**. [CloneVoice procedure](references/clonevoice-browser-flow.md)
3. Resolve the connected clone in Videosly. Prefer MCP and `look.voice: "clonevoice:<voice id>"`. Where lookup or integration setup is unavailable, use browser automation at app.videosly.ai for that one step and return to MCP. The named-voice picker, its scope and same-project draft route are **(to confirm in app)**. If the picker requires a project, prefer a supported unvoiced draft. If temporary narration is necessary, explain the private working voice and potential revoicing usage and get explicit agreement at script approval. Without an agreed path, stop before generating. [Videosly browser fallback](references/videosly-browser-fallback.md)
4. Show the exact narration in playback order, split into shots of 3–10 seconds. Get the user's OK. Use browser automation at app.videoexpress.ai to make one private, silent clip per segment. Tag both prompts uniquely and preview each accepted take. [VideoExpress procedure](references/videoexpress-browser-flow.md)
5. Call `videosly_find_media {"source":"videoexpress"}` and match each accepted take to its returned `ve:<id>`. Use `videosly_find_options` for captions and any music. Assemble all segments in one `videosly_generate_video` call with those media IDs and the resolved clone, or continue on the same draft if using the documented fallback. Write outcomes are **(to confirm in app)**. [Videosly MCP procedure](references/videosly-mcp-flow.md)
6. Poll `videosly_get_video`, open with `videosly_open_video` and check voice, footage, captions and timing. Make changes through `videosly_edit_video` on this project. Use the Videosly browser fallback only for a specific unsupported operation, then verify the same project by MCP. Keep the approved script and accepted clips on a retry. Deliver the actual player or returned link, project ID, clone and any unchecked items. Render only on request. Leave publishing, scheduling and deletion outside this workflow.

**(to confirm in app)** marks a signed-in control, handoff or write outcome that still needs a live walkthrough. Read the current tool schema or visible control before acting. A temporary voice is never a finished deliverable. The agent handles assembly.
