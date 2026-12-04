# Clone the reference voice

Use browser automation at [CloneVoice](https://app.clonevoice.ai/). The user supplies one MP3 and an idea. A clean recording with one speaker and little background noise makes the voice easier to recognize. The controls below were recorded in the signed-in app on 2026-12-04.

**Check first.** Open **My Voices** (`/voice`). If a completed clone of this speaker is already there, reuse it and skip to step 5. A second clone of the same sample only uses up quota.

1. Establish that the speaker is the user or that they have written permission from the speaker. Use an explicit statement already in the request. If ownership or authorization is unclear, ask before uploading.
2. Open **Clone Voice** (`/voice/create`). The form has **Voice Name**, **Language**, an optional sample script to read aloud, a file upload, **Gender** (Male or Female), a terms-of-service checkbox and the **Clone Voice** button. The uploader accepts MP3, WAV, WEBM, OGG and M4A, up to 10:00 minutes. Recording by microphone is capped at 1:00.
3. Enter a distinct, nonpersonal **Voice Name** such as `Morning glass narrator`, set **Language** to the recording's language and pick the **Gender**.
4. Attach only the supplied MP3. Many browser tools cannot fill a file input: if yours cannot, leave the form filled in and ask the user to attach the file. The terms-of-service checkbox is always the user's to tick. Hand over before it, and before any sign-in or permission screen. Once they are done, click **Clone Voice** once. After an interruption, look in **My Voices** for the named clone before submitting again. A quota or storage limit is the user's decision.
5. In **My Voices**, find the card with the exact name and wait for the status **Completed**. The card shows name, language, gender and status, with play, favourite, default, download and delete buttons. Play the preview if the user wants to hear it. Leave delete alone.
6. Read the voice's result block on the card (**Copy voice result JSON**). It holds two identifiers: a `uuid` and a numeric `id`. **Videosly needs the numeric `id`**: `look.voice: "clonevoice:<id>"`, for example `clonevoice:424609`. The `uuid` is accepted when the video is submitted and then fails during generation with "CloneVoice: The voice id field is required." An API key, a name or a number from a URL never identifies the voice.

Continue at [Videosly voice resolution](videosly-mcp-flow.md#resolve-the-voice). The connection that matters is CloneVoice → Videosly. A voice export or a CloneVoice key in VideoExpress is unnecessary for making silent shots. If connection setup is needed, follow the [Videosly browser fallback](videosly-browser-fallback.md). The user privately handles any key.
