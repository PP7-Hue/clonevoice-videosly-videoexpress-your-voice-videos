# Troubleshooting

## Symptom → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| No `videosly_*` tools in the chat | Videosly MCP not connected, or the connection expired after a security update | Re-authenticate the Videosly integration in Claude or ChatGPT (Videosly help center). MCP needs Videosly All-Access |
| `videosly_find_media { source: "videoexpress" }` → VALIDATION_ERROR | VideoExpress not connected in Videosly | User: VideoExpress **Profile** → copy API key → Videosly **Integrations** → add VideoExpress → paste. It cannot be connected from a chat |
| `videosly_upload_media` refused | `mcp:media` scope off, file over 50 MB, or wrong type | Reconnect the MCP with media access on; compress or trim; use MP4, WebM or MOV |
| Upload step says nothing was sent | PUT not made, wrong headers, or the 30-minute URL expired | Send the bytes with exactly the returned `headers`; ask for a new `uploadUrl` |
| `look.voice: "clonevoice:..."` refused | Wrong id, or CloneVoice not connected to Videosly | Read the closest ids in the error; check the clone in the Videosly editor **Script** → **CloneVoice**; otherwise generate with a built-in voice and let the user pick the clone in the editor |
| Clone missing in VideoExpress or Videosly | Key not saved, or clone not exported, or language filter | Save the CloneVoice key in the other app's profile; try **Export Selected** in CloneVoice (to confirm); pick the clone's language |
| Captions slightly differ from the script | With CloneVoice voices, captions come from the generated audio | Expected. Fix a word with `set_highlights`, or use a built-in voice |
| Picture freezes at the end of a scene | Narration longer than the clip | Shorten the segment (≈ 2.9 words a second), add `loop: true`, or make a longer clip |
| Clip sound under the narration | Clip made with sound, or `volume` set | Make clips with **Video Only (No Sound)**; leave `volume` out |
| Wrong clip in a scene | Clips matched by guesswork | Start every VideoExpress prompt with `S01 - `, `S02 - `… and match by `label` |
| `durationSec` looks huge (e.g. 5041.667) | VideoExpress durations appear to be in milliseconds | Ignore it; use the length you set in VideoExpress |
| CONCURRENCY_LIMIT on generate | 5 Videosly videos already in progress | Wait for one to finish |
| RENDER_LIMIT or a render stuck "queued" | One render at a time per user | Wait; do not retry in a loop |
| VideoExpress shows 5 rendering and refuses more | Parallel limit | Wait for one to land in **My AI Videos** |
| CloneVoice login, Terms or consent screen | Needs the user | Stop, the user does it and says "done" |
| Videosly help center says it "doesn't use your own clips" | Help page older than the MCP's media support | The MCP accepts `{ media }` pictures; if refused, report the error text |
