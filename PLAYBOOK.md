# Make a narrated video from one MP3 and an idea

The finished deliverable is one editable Videosly project. CloneVoice supplies the narrator through its connection to Videosly. VideoExpress supplies a silent clip for each segment through its own connection to Videosly. Videosly times the clips to the narration, adds captions and handles subsequent edits.

**Verification status.** The VideoExpress generation controls were recorded in a signed-in editor. A full run on 2026-12-04 confirmed the CloneVoice form, the VideoExpress dialog and Videosly generation with connected clips in the cloned voice ([what was tested](docs/tested-run.md)). **(to confirm in app)** marks UI paths or write outcomes that still need a signed-in walkthrough. Check the live tool schema before a write and the visible control before a browser action.

## 1. Start with the user's two inputs

Use the supplied MP3 and idea. If the user says it is their own voice, proceed. Otherwise establish ownership or written permission before uploading. Ask for either input only if missing. Honor any supplied duration, aspect ratio, script, language, caption or music choice. Defaults are about 30 seconds, 9:16, readable captions and no music. Landscape 16:9 is supported by the observed clip editor. VideoExpress offers only 9:16 and 16:9, so square is not available in this workflow.

Check that the current chat can control a browser and call the Videosly tools. Run `videosly_get_guide {}` and `videosly_get_usage {}`. Check MCP access and the requested duration against the current allowance. Confirm that create and edit tools are available. If access has expired, the user reauthorizes privately. A browser-only session cannot run this recipe as written.

## 2. Clone the voice and identify it in Videosly

Use browser automation at app.clonevoice.ai. Reuse a completed clone of this speaker if My Voices has one. Otherwise open Clone Voice, fill in name, language and gender, have the user attach the MP3 and tick the terms box, click Clone Voice once and wait for Completed. Then read the numeric `id` from the clone's result block: Videosly takes `clonevoice:<id>`, and the `uuid` fails. If the attachment cannot be passed to the uploader, the user attaches it there and returns control. Record the clone's name, language and an explicitly displayed nonsecret voice ID if available. [CloneVoice procedure](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/clonevoice-browser-flow.md)

The user handles passwords, verification codes, API keys, consent boxes, Terms and connection grants. Hand over before opening a screen likely to expose a secret. Resume on a nonsensitive view after the user returns control. Leave user management, transactions, billing, purchases and upgrades with the human.

Use the actual CloneVoice ID with `look.voice: "clonevoice:<voice id>"`. If there is no ID yet, try `videosly_find_options` for the exact clone. Built-in narrators appeared in the observed voice search. A similar name is insufficient.

**(to confirm in app)** If MCP cannot identify the clone, automate only the lookup or connection at app.videosly.ai. The public help describes **Script → CloneVoice** in an existing video's editor. For a fresh run, check whether a visible chooser provides the ID before project creation. If only a name is exposed, use the picker on this job's own editable project. For a new project, prefer a documented MCP draft without synthesized speech that supports continued assembly on the same ID. If the editor requires generation first, explain at script approval that a private working narrator and later revoicing may use extra voice generation. Obtain explicit agreement for this option before creating the draft. If no viable route is agreed, stop before generation. [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md)

## 3. Write the script in shots and get approval

Break the idea into short spoken segments. Give each a visual action and a target length between 3 and 10 seconds. Start with the guide's rough estimate of 2.9 words per second, leaving room for natural pauses. Decide where each shot starts and ends. Four targets of 7, 8, 8 and 7 seconds work for a 30-second plan. Show the exact narration in order with those times and wait for approval. If the user revises a line, show the updated wording before generation. [Writing shot prompts](docs/video-prompting.md) · [Four-shot worked example](examples/cold-glass.md)

## 4. Make the silent clips in VideoExpress

Use browser automation at app.videoexpress.ai. In **Create with AI → Create Video From Prompt**, make one clip for each approved segment. Start the image and motion prompts with the same unique project, segment and take tag. Set the correct ratio and turn public gallery sharing off before creating either an image or a video.

Generate and select the start image. Turn **Advanced Mode** and **Video Only (No Sound)** on. Leave lip sync and narration off. Enable **Manual Video Length, sec**, set the target, recheck it, then submit. Preview the result in **My AI Videos**. Record the chosen take and any displayed ID. Make a replacement only for a failed shot and give it a new take tag. [VideoExpress controls and checks](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videoexpress-browser-flow.md)

## 5. Bring the clips together in one Videosly project

1. Call `videosly_find_media {"source":"videoexpress"}`. The connection exposes finished clips as `ve:<id>`. Match every accepted take by its unique tag and preview. Keep an ordered segment-to-ID map. Check sync or the integration if a clip is missing. If Videosly reports the connection is absent, automate the nonsecret part at app.videosly.ai, hand over for authorization, then repeat this MCP lookup. **(to confirm in app)** [Connection handoff](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md)
2. Choose a caption preset using `videosly_find_options`. If music is requested, look up a suitable track and set it low enough for narration. For no music use the connector's `none` option.
3. Submit one `videosly_generate_video` request with a unique `idempotencyKey`, the ratio, and `composition.segments` in approved order. For each segment use its approved `narration`, a `passage` number and `images: [{"media":"ve:<matched id>"}]`. Set `look.voice` to the resolved clone and include the selected captions and music. Retain the returned `videoId`. The four segments are the four shots of one project. [MCP fields and examples](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-mcp-flow.md)
4. **(to confirm in app)** If only the picker can apply the clone, use the chosen draft route **in place of** the direct clone-ID call in item 3. For an unvoiced draft, follow the live schema. For an explicitly approved provisional read, confirm the project will be private, find the temporary voice by MCP and generate the composition once. When the draft is ready, use the Videosly picker to apply the named clone across the intended narration. Return to MCP on the same `videoId` and verify that the regenerated audio uses the clone before delivery. If revoicing fails, leave the draft pending.
5. Poll `videosly_get_video` after the supplied `pollAfterSec`. On failure, read the reason and check for missing pictures. If a request timed out, reconcile its status before retrying. Use the same key for an identical generation retry.

## 6. Review, edit and deliver

Open the ready project with `videosly_open_video`. Match the scenes to the clip map and check the requested aspect ratio and actual duration. Listen for the intended clone across every segment, clear narration, clean cuts and caption timing. Check that the opening and last words are audible. Captions produced from the clone's audio can differ from the approved text. [Videosly caption behavior](https://videosly.ai/knowledge-base/troubleshooting/)

Apply fixes through `videosly_edit_video` on the same project. Use actual scene IDs and the current operation definitions. If a specific edit has no MCP operation, use the Videosly browser for just that change, save, then reopen the same project through MCP. Keep corrected wording subject to narration approval. If the agent cannot hear playback, disclose the listening check still needed.

Return the real player or returned link, the project ID, applied clone and actual duration if available. Identify any outstanding checks or blockers. An MP4 render started by itself after each test video became ready. If none is running on an MP4 request, call `videosly_render_video` once and monitor `mp4Status` with `videosly_get_video`. Return the issued download link after completion. The workflow ends at delivery. [Troubleshooting](docs/troubleshooting.md)
