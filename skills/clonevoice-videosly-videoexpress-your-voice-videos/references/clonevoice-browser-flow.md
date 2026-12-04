# Clone the reference voice

Use browser automation at [CloneVoice](https://app.clonevoice.ai/). The user supplies one MP3 and an idea. A clean recording with one speaker and little background noise makes the voice easier to recognize. The accepted file types, size and sample length are **(to confirm in app)**. Read the limits displayed by the uploader.

1. Establish that the speaker is the user or that they have written permission from the speaker. Use an explicit statement already in the request. If ownership or authorization is unclear, ask before uploading.
2. **(to confirm in app)** In the signed-in app, locate the action for creating a cloned voice from a recording. Choose file upload and attach only the supplied MP3. If the browser cannot access the attachment, leave the uploader open, give the user control to attach the file, then resume there. Keep the sample inside CloneVoice.
3. **(to confirm in app)** If the form offers a name, use a distinct, nonpersonal project label such as `Morning glass narrator`. If it asks for a language, use the recording's language. Check the file shown. Hand control to the user before any sign-in, permission attestation, consent or Terms action. Resume after they finish and the sensitive screen is closed.
4. **(to confirm in app)** Submit the clone once and wait for its status in the user's voice library. After an interruption, check for the named clone before submitting again. If the app reports a quota or storage limit, leave the decision with the user.
5. **(to confirm in app)** Confirm the exact clone name and language. Use a ready preview if available. Record a nonsecret voice ID only if the app explicitly identifies it as the ID for this clone. An API key, a name and an arbitrary number in a URL cannot identify the voice for MCP.

Continue at [Videosly voice resolution](videosly-mcp-flow.md#resolve-the-voice). The connection that matters is CloneVoice → Videosly. A voice export or a CloneVoice key in VideoExpress is unnecessary for making silent shots. If connection setup is needed, follow the [Videosly browser fallback](videosly-browser-fallback.md). The user privately handles any key.
