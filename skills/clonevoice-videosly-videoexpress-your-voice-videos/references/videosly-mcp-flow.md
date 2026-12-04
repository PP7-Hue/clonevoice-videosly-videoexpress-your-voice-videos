# Videosly MCP flow

Tool names and parameters were read from the live Videosly MCP connector on 2026-12-04 (read-only calls: `videosly_get_guide`, `videosly_list_skills`, `videosly_get_skill`, `videosly_find_options`, `videosly_find_media`, `videosly_get_usage`). Write tools (`upload_media`, `generate_video`, `edit_video`, `render_video`) are described from their tool definitions and were **not run**. In your client the tools may carry a prefix (for example `mcp__<connector id>__videosly_get_guide`).

## 0. Scopes and limits
- `mcp:read` for lookups, `mcp:write` to make or edit a video, `mcp:media` to upload files. The user grants `mcp:media` when connecting; it is off unless they turn it on.
- `videosly_get_usage` → check `features.has_mcp`, `limits.video.max_duration_sec` (300 on All-Access), `limits.video.api_concurrent` (5), `limits.render.concurrent` (1), `limits.media.expiry_days` (90).
- Upload limit: 50 MB per file. Pictures JPEG/PNG/WebP/GIF; video MP4/WebM/MOV.

## 1. Read once per conversation
1. `videosly_get_guide {}`: the composition format. Rules that matter here: show the narration to the user before generating; narration runs about 2.9 words a second; a segment's pictures appear on its first word; `{ media }` pictures are not drawn and use no picture of the plan.
2. Optional: `videosly_list_skills {}` then `videosly_get_skill { name: "product-showcase" }` if the video sells something. A footage-only video needs no skill.

## 2. Get the clips into Videosly

**A. Clips made in the user's VideoExpress account (preferred, no download or upload):**
```
videosly_find_media { source: "videoexpress", limit: 20 }
```
Returns `media: [{ id: "ve:45874232", type: "video", label, durationSec, preview }]`, newest first (to confirm). Match each clip to its segment by `label`, which is the start of the clip's prompt, so start both VideoExpress prompts (image and video) with a tag such as `S01 -` (which prompt becomes the label: to confirm). Needs VideoExpress connected in the Videosly app (Integrations); otherwise a VALIDATION_ERROR says so.
Caution: on 2026-12-04 every `ve:` clip reported `durationSec: 5041.667` for clips that look 5 s long, so read it as milliseconds or ignore it (to confirm).

**B. Local mp4 files (needs a shell for the PUT):**
```
videosly_upload_media { filename: "S01.mp4", mimeType: "video/mp4", size: <bytes> }
  → { step: "send", uploadId, uploadUrl, headers, expiresAt }
curl -X PUT --data-binary @S01.mp4 -H "Content-Type: video/mp4" "<uploadUrl>"   # exactly the returned headers; URL valid 30 min, one file
videosly_upload_media { uploadId: "<uploadId>" }
  → { step: "uploaded", media: { id: "lib:812", type: "video", ... } }
```
Repeat per clip. A public https file instead: `videosly_upload_media { url, name }` in one call.
Already uploaded in the app: `videosly_find_media { source: "library", type: "video", query: "<name words>" }`.

## 3. Write the narration (then stop for the user's OK)
- One segment per clip, in playback order. Words per segment ≈ clip seconds × 2.9 (5 s → ~14 words, 8 s → ~23).
- Same `passage` number for segments that should be one continuous voice take.
- `highlights`: at most one word or short phrase per sentence, copied exactly.
- Spoken words only: no headings, emojis, links or hashtags.

## 4. Pick the voice
- CloneVoice voices: `look.voice` is `"clonevoice:<CloneVoice voice id>"` (from the `videosly_generate_video` definition).
- **Open problem:** `videosly_find_options { kind: "voices", query: "clonevoice" }` returned only Videosly's own narrators on 2026-12-04, so the MCP has no documented way to list CloneVoice voice ids. Options, in order:
  1. Read the voice id from the voice in CloneVoice (to confirm in app where it is shown).
  2. Pass `clonevoice:<voice name>` and read the VALIDATION_ERROR, which lists the closest ids that exist (to confirm that it lists CloneVoice voices).
  3. Generate with a built-in voice, then the user picks the clone in the Videosly editor: **Script** section → **CloneVoice** list on the right (Videosly help center).
- Built-in fallback: `videosly_find_options { kind: "voices", language: "en", query: "warm calm male" }` → e.g. `eng-owen-male`.

## 5. Pick captions and music
```
videosly_find_options { kind: "captions", query: "bold clean" }   # ids such as "basin", "cleanSlate", "knockout", "whirl"; "none" turns them off
videosly_find_options { kind: "music", query: "upbeat launch" }   # "none" for no music
videosly_find_options { kind: "saved-presets" }                   # only if the user names a saved preset
```

## 6. Assemble the project
```
videosly_generate_video {
  title: "<under 60 characters>",
  description: "<150-300 characters, first sentence stands alone>",
  hashtags: ["...", "..."],
  aspectRatio: "9:16",
  composition: {
    language: "en",
    segments: [
      { passage: 1, narration: "<~14-23 words>", images: [{ media: "ve:45874232" }] },
      { passage: 1, narration: "<...>",          images: [{ media: "ve:45874221" }], highlights: ["<word>"] },
      { passage: 2, narration: "<...>",          images: [{ media: "lib:812", loop: true }] }
    ]
  },
  look: {
    voice: "clonevoice:<voice id>",
    captions: { preset: "<caption id>", position: 80 },
    music: { track: "<music id>", volume: 0.12 }
  },
  idempotencyKey: "<job slug>-v1"
}
→ { videoId, status: "generating", look: { <part>: { value, from } } }
```
Notes: `images` holds up to 6 entries per segment; a clip plays from its start for as long as its segment is spoken; `start` and `end` (seconds) pick a part; `loop: true` repeats a short clip, otherwise it holds its last frame; `volume` (0 to 1) lets the clip's own sound through (left out, the clip is silent). No `skill` is needed for an all-footage video. Each call uses one video of the plan.

## 7. Wait, then open
```
videosly_get_video { videoId }      # repeat after pollAfterSec until status "ready"; read missingPictures / error
videosly_open_video { videoId }     # plays it in the chat and lists scene ids
```
Tell the user the `look` the video got and where each part came from (`request`, `skill preset`, `default`). Whether `open_video` also returns an app.videosly.ai editor link is not documented (to confirm).

## 8. Edits (on request only)
```
videosly_edit_video { videoId, operations: [
  { op: "set_captions", preset: "<id>", position: 75 },          # free
  { op: "set_highlights", sceneId, words: ["..."] },             # free
  { op: "set_music", track: "<id>", volume: 0.1 },               # free
  { op: "set_transition", sceneId, type: "push-cut" },           # free
  { op: "replace_picture", sceneId, picture: 1, media: "ve:..." },# free with media
  { op: "change_voice", voice: "clonevoice:<id>" }               # 1 voiceover per scene; clonevoice prefix here to confirm
] }
```
`videosly_get_scene { videoId, sceneId }` before rewriting a voiceover. `videosly_undo` steps the last edit back.

## 9. The mp4
`videosly_render_video { videoId }` → poll `videosly_get_video` until `mp4Status: "completed"`, then `downloadUrl`. Counts as a render; one render at a time.
Never call `videosly_post_video`, `videosly_delete_video` or `videosly_delete_posts` unless the user asks for that in the chat.
