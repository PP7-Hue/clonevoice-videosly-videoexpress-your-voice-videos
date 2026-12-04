# Assemble and edit with Videosly MCP

Read-only calls were exercised on December 4, 2026. They returned the guide, account limits, caption and voice options, and connected VideoExpress clips with `ve:` IDs. A full run on the same day then confirmed `videosly_generate_video` with connected `ve:` clips and a `clonevoice:` voice, polling with `videosly_get_video` and automatic MP4 rendering. Edit operations and the browser handoffs are still **(to confirm in app)**. Use the current tool schema for required fields and allowed operations. Tool arguments below are examples.

## Check the connector

Call `videosly_get_guide {}` once in the conversation and `videosly_get_usage {}`. Check `features.has_mcp`, `limits.video.max_duration_sec` and the concurrency limits. Confirm the generate and edit tools are present. If they are missing, have the user connect or reauthorize the Videosly MCP privately, then repeat the reads. Abort before using generation credits if the requested format or duration cannot be delivered. No workflow preset is needed for a project with a supplied clip in every segment.

## Resolve the voice

1. Carry forward the unique clone name, language and any explicitly identified, nonsecret voice ID from CloneVoice. The generation schema accepts `look.voice` as `"clonevoice:<voice id>"`. Add the prefix once.
2. Without an ID, use `videosly_find_options` with `{"kind":"voices","query":"<exact clone name>"}` and the language if known. Check that a match is explicitly the connected CloneVoice clone. In testing the voice search returned only built-in narrators: **a CloneVoice clone is not listed there, yet it works by ID**. So take the numeric `id` from the clone's result block in CloneVoice **My Voices** and pass `look.voice: "clonevoice:<id>"`. Do not use the `uuid` from the same block: the call is accepted and the video then fails with "CloneVoice: The voice id field is required." An empty search does not establish that the integration is disconnected.
3. If lookup cannot identify the clone, use the [Videosly browser fallback](videosly-browser-fallback.md). Its pre-generation and existing-project branches have different exit conditions. Never guess an ID, accept a suggested near match or let an omitted voice default silently. Use a provisional voice only under the fallback's explicit approval conditions. Establish a viable voice route before making clips where possible.

## Match the connected clips

Call `videosly_find_media {"source":"videoexpress","limit":20}`. A returned `ve:<id>` is already usable as scene media. There is no download, upload or second import call in this workflow.

- For each approved segment, match the accepted take using its tag, preview and the VideoExpress ID if available. Use the exact ID **returned by MCP**. A tag such as `GLASS-K4 S03 T1` distinguishes this job and take from another `S03`.
- Keep a small map of segment, approved narration, target seconds, accepted take and returned `ve:` ID. Put rows in script order regardless of result order. Page or narrow the lookup using the live schema if the relevant clip is outside the first result set.
- If clips are missing, check that they finished in VideoExpress, refresh the lookup after allowing for sync, then use the [connection fallback](videosly-browser-fallback.md) only if indicated. A permission error, zero results and a disconnected integration require different checks. Never fill missing slots with a similar clip or stock picture.
- `durationSec` is in **milliseconds** despite its name: a 7-second clip returned `7041.667`. It can be `null` while VideoExpress renders the clip and for a short while after: look again before using the clip. `label` is the start of the clip's Video and Audio Prompt, which is where the tag shows. `start` and `end` in `images[]` are in seconds.

## Prepare the composition

Show the segmented narration and wait for the user's OK before generation. Keep spoken words in `narration`. The guide's estimate of 2.9 words per second is a planning aid. Pauses and the user's voice determine the actual length. Reapprove changed wording.

Use `videosly_find_options {"kind":"captions","query":"clean"}` and use the returned preset ID. For music, use `kind: "music"` and a returned track. Default to no music with the documented `none` choice. Use the user's requested caption and music choices when supplied.

## Create one editable project

Before creating a cloned-voice project, apply the prevention checks in the [stall guard](stall-recovery.md), and use its watch, retry, replacement and delivery rules for this project. Use `videosly_generate_video` once for the approved composition. Set `aspectRatio` to the requested, supported ratio and fill the title, description and hashtags per the guide. Supply `composition.language` and one `segments` entry per shot in playback order. Each entry has a `passage` number, the approved `narration` and `images: [{"media":"ve:<actual id>"}]`. A shared passage groups related segments for a continuous read. Each segment still has its own clip. `look` holds the resolved clone, captions and music. Confirmed in testing: `{"media":"ve:<id>","start":0,"end":7,"volume":0}` per segment with `look: {"voice":"clonevoice:<id>","music":{"track":"none"}}`. The cloned voice sets each scene's length: it read about 2.2 words a second (149 words came to 69 seconds), so a 15-second shot wants about 30 words. When the read is longer than the clip, the scene runs longer than the footage, so check playback for a held last frame.

This two-shot request illustrates the direct clone-ID route. Replace the sample metadata and every placeholder. Supply one segment per approved shot.

```json
{
  "title": "Rain on the window",
  "description": "See how two small drops on a window meet and run down the pane. A close view of the glass follows their path as they form a single larger drop and begin to move.",
  "hashtags": ["raindrops", "windows"],
  "aspectRatio": "9:16",
  "composition": {
    "language": "en",
    "segments": [
      {"passage": 1, "narration": "<first approved line>", "images": [{"media": "ve:<first matched id>"}]},
      {"passage": 1, "narration": "<next approved line>", "images": [{"media": "ve:<next matched id>"}]}
    ]
  },
  "look": {
    "voice": "clonevoice:<resolved voice id>",
    "captions": {"preset": "<returned preset id>", "position": 80},
    "music": {"track": "none"}
  },
  "idempotencyKey": "<unique project run>-v1"
}
```

To merge the shots into one video, send one ordered composition. Use media `start`/`end` in measured seconds if trimming is needed. A short shot can hold on its last frame or use `loop: true` if the action loops naturally. For a visibly short non-looping shot, choose a better take or extend its source in VideoExpress and match the new connected ID. Keep clip audio muted.

Save the returned `videoId` immediately. With a timeout, check whether the job already exists before resubmission. If an identical generate request needs a retry, reuse its idempotency key. Never reuse it for a different payload. For a picker-only clone, follow the [same-project draft and explicit approval conditions](videosly-browser-fallback.md#if-the-picker-needs-a-project-and-this-is-a-new-video). With an approved provisional voice, the same composition call creates the private working project. After it is ready, use the picker and return to this ID.

## Review and edit the same project

Call `videosly_get_video {"videoId":"<returned id>"}`. While you wait, follow the [stall guard](stall-recovery.md). Wait the returned `pollAfterSec` between checks. Continue on `status: "ready"`. On failure, inspect the reported reason and any `missingPictures` before editing or retrying. For `videosly_open_video`, pass the same `videoId`. Use the returned player and scene IDs. An editor URL is **(to confirm in app)**. Share only a URL the tool or app actually returned.

Compare the applied look and audible narration with the selected clone, the clip order with the segment map, and captions with what is heard. Check the actual runtime and the cut into each shot. Distinguish a voice selection verified in project state from playback you could actually hear. If a critical check is unavailable, say exactly which one is pending.

For changes, use `videosly_edit_video` with the same `videoId` and an `operations` array. Read the current schema. Use `videosly_get_scene` with the actual scene ID before rewriting narration. Examples from the definitions:

| Change | MCP operation and inputs |
|---|---|
| Replace a wrong clip | `replace_picture` with the returned `sceneId`, `picture: 1` and the matched `media` ID |
| Change caption style or emphasis | `set_captions` with the preset and position, or `set_highlights` with exact words and the scene ID. Highlights style words. They do not fix transcription. |
| Change music or a transition | `set_music` with the track and volume, or `set_transition` with a supported type and scene ID |
| Apply the intended voice to an existing project | `change_voice` if the current operation accepts the resolved CloneVoice ID **(to confirm in app)**. If it cannot apply the clone, use only the voice-picker fallback. |

Read back every change before retrying an uncertain write. Verify all affected scenes, especially after a voice change regenerates audio or captions. Use the [browser fallback](videosly-browser-fallback.md) for a specific edit only when MCP cannot perform it.

## Deliver or render

Give the user the editable project via the returned player or link, the project ID, the selected clone, duration and any remaining checks. **(to confirm in app)** If an MP4 was requested, call `videosly_render_video` on the verified project, then `videosly_get_video` at the supplied interval. On `mp4Status: "completed"` return the issued `downloadUrl`. If queued, wait. If failed, report the reason. No scheduling, posting, deletion or purchase is part of creating this project.
