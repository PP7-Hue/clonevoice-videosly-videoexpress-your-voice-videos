# VideoExpress browser flow (silent clips for narration)

Labels come from the VideoExpress knowledge base captured in the live app (v3.5, 2026-11-14) and the public Realistic Consistent Character Videos UI map (confirmed live 2026-11-06). If the UI changes, find the control by its visible text and keep going.

**Off limits:** never open the account dropdown's staff items (user management), transactions, purchases or billing. Read the account dropdown with the page tree only if you must reach **Edit profile**.

## Top bar and sidebar
Top bar: **New** · **Open** · **Save** · **My Videos** · **Public Gallery** · **Workflows** · **Export Video**.
Right sidebar: **Media Library** · **Create with AI** · **Import Media Text to Speech** · and more.

## Make one clip per narration segment
Create with AI → **Create Video From Prompt**.

| Control | Default | Set it to |
|---|---|---|
| **Landscape 16:9** / **Vertical 9:16** | Vertical | The video's format; re-check before every Create Image and Create Video |
| **Image Prompt** | keeps last value | Clear it, confirm it is empty, type the new start-image prompt, starting with the segment tag `S03 - ` |
| **Image Type** (Human, 2D, 3D, Photorealistic (Cinematic), Other) | Human | The look the user wants (Photorealistic (Cinematic) for real-world footage) |
| **Automatically enhance my image prompt** | on | Off when you need control over the picture |
| **Create Image** | | Click, wait for the carousel, pick the best image |
| **Video and Audio Prompt** | keeps last value | Clear it, then type a prompt that starts with the segment tag, e.g. `S03 - ` (Videosly shows the start of a prompt as the clip's label; which prompt it uses is to confirm, so tag both) |
| **Lipsync HD Video** | off | Off |
| **Narration Video (Choose my Audio)** | off | Off |
| **Advanced Mode** | off | **On** (this also unticks the hidden video-prompt enhancer) |
| **Automatically enhance my video prompt** | unticked when Advanced Mode is on | Off |
| **Video Only (No Sound)** | off | **On**: the clip has no sound, so the cloned narration is the only voice |
| **Manual Video Length, sec** + slider (3 to 10) | off, 5 | On; the segment's length (5 to 8 s) |
| Share in the public gallery | may be on | **Off** |
| **Create Video** | | Click; the clip renders in **Media Library → My AI Videos** |

Video prompt for a narrated clip: one present-tense paragraph, shot size and camera first, then the one action, what stays still, no dialogue, no on-screen text. Example shape: `S03 - Medium close-up, slow push-in. A barista slides a finished latte across a wooden counter; steam rises; background customers stay soft and still.`

## Parallel limit
All-Access runs up to **5** generations at once (Basic: 1). Submit five, wait for one to finish in **My AI Videos**, then submit the next.

## Check each clip
Play it from **My AI Videos** (card menu **Play**). Regenerate a clip that shows a wrong subject, warped hands or text. No export is needed: Videosly reads the clips straight from the connected VideoExpress account.

## Optional: CloneVoice inside VideoExpress
Not needed for this workflow, but useful to test the clone: **Import Media Text to Speech** → **CloneVoice.ai (Text to Speech Integration)** → **Category:** Cloned → **Voice:** → **Demo**. Needs the CloneVoice API key saved in the VideoExpress profile; without it Language and Voice stay empty and no message is shown.
