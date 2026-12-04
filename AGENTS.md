# Running the three-app workflow

For a production request, follow [PLAYBOOK.md](PLAYBOOK.md). Its [app references](skills/clonevoice-videosly-videoexpress-your-voice-videos/SKILL.md) give the control names, tool arguments and fallback branches. A request to review or edit these files is a documentation task.

Use browser automation at app.clonevoice.ai for the MP3 and at app.videoexpress.ai for private silent shots. Only Videosly has a direct MCP. Use it to find the connected shots, assemble them with the connected clone, and edit, review and optionally render the project.

If MCP cannot perform a particular step, follow the [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md) at app.videosly.ai for that step and resume MCP on the same project. Signed-in fallback steps are **(to confirm in app)**. Keep the exact clone and approved narration. Leave login, credentials, keys, consent, Terms, authorization, billing and user screens to the human.
