# Your Voice, Your Video

Give the agent **one MP3 of your voice and one idea**. CloneVoice makes the narrator. VideoExpress makes the silent shots. Videosly brings both into one editable, captioned video. You can ask for a different shot, caption style or music track in the same project, then request an MP4.

**Version 0.3.1, tested end to end on 2026-12-04.** One full run went from a cloned voice in CloneVoice, through two private silent clips made in VideoExpress, to a narrated, captioned Videosly project in that voice. What the run confirmed, and what it did not, is in [docs/tested-run.md](docs/tested-run.md). Steps still marked **(to confirm in app)** were not part of that run.

## Quick start

1. Use a chat that has browser automation and the Videosly MCP. You need access to voice cloning in CloneVoice, clip generation in VideoExpress and MCP in Videosly. Videosly documents MCP as an All-Access feature. [Videosly setup help](https://videosly.ai/knowledge-base/getting-started/)
2. Paste the [short prompt](PROMPT_COMPACT.md), attach the MP3 and describe the video. For example, “This is my voice. Explain why water gathers on the outside of a cold glass, in landscape.” [ChatGPT setup](CHATGPT_SETUP.md)
3. Approve the segmented narration. The agent uses your existing app connections or brings you to the step that needs your private sign-in, key or consent. The default is about 30 seconds, vertical, with captions and no music.
4. Review the editable Videosly project. Ask for an MP4 when you want a file.

## How the apps connect

| App | Agent's route | What reaches the project |
|---|---|---|
| CloneVoice | Browser at app.clonevoice.ai | The MP3 becomes a named clone. Videosly uses the connected voice as `clonevoice:<voice id>`. Use the numeric `id` shown on the clone's card in My Voices, not the `uuid`. Attaching the file and the terms box are the user's steps. |
| VideoExpress | Browser at app.videoexpress.ai | One private, silent clip per segment. Videosly MCP finds the connected clips with `videosly_find_media {"source":"videoexpress"}` and returns their `ve:` IDs. |
| Videosly | `videosly_*` tools | One ordered composition with the clips, voice and captions. If MCP lacks a specific action, the agent uses app.videosly.ai for that action, then resumes by MCP. Generation with connected clips and the cloned voice was confirmed in a full run. The fallback screens are **(to confirm in app)**. |

If the clone cannot be identified or applied, the agent tells you which step is blocked. Your reference recording only needs to go into CloneVoice. You handle credentials, consent, permissions and billing privately.

## Files

| File | Use |
|---|---|
| [Playbook](PLAYBOOK.md) | Full recipe from intake through playback and optional export |
| [System prompt](SYSTEM_PROMPT.md) · [Compact prompt](PROMPT_COMPACT.md) | Instructions for a configured assistant or a single chat |
| [ChatGPT setup](CHATGPT_SETUP.md) · [Claude instructions](CLAUDE.md) · [Agent instructions](AGENTS.md) | Set up or run the workflow in your client |
| [Agent skill](skills/clonevoice-videosly-videoexpress-your-voice-videos/SKILL.md) | Installable workflow with app-specific references |
| [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md) | Exact handoffs for connection, voice selection and unsupported edits |
| [Shot prompting](docs/video-prompting.md) · [Worked example](examples/README.md) | Four shots for a 30-second landscape explainer |
| [Troubleshooting](docs/troubleshooting.md) · [Community page copy](docs/community-entry.md) · [Changelog](CHANGELOG.md) | Recovery steps, shareable instructions and revision history |
