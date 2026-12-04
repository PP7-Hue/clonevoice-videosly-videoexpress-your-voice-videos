# CloneVoice browser flow

Sources: clonevoice.ai public pages (home, Help Center, tutorials, "How to use CloneVoice" guide) read on 2026-12-04, and the VideoExpress knowledge base (app captured 2026-11-14). **CloneVoice's clone screen is behind a login and was not seen.** Every in-app step below is marked **(to confirm in app)**: find the control by its visible text; if it is not there, stop and describe what you see.

## Facts (public)
- App and login: `https://app.clonevoice.ai/login`.
- Plans are one-time payments. Basic stores up to **5** cloned voices, All-Access up to **100**; delete one to make room. A saved clone is reused without uploading the sample again.
- Consent: clone only your own voice or one you have written permission for; do not imitate identifiable people without authorization.
- Recording advice from CloneVoice: a clean sample in a quiet room, no background music; test the clone on one short sentence before a project.
- Own cloned or designed voices have an **Export Selected** action; Public Library voices do not need it. Whether export is what makes a clone visible to VideoExpress or Videosly is not documented (to confirm in app).
- Voices are grouped as **Cloned**, **Designed**, **Public library** and **System** (as listed in VideoExpress's CloneVoice panel).
- A clone is tied to a language; in Voice Changer it only shows when that language is selected.

## Before you start (user)
- Signed in at app.clonevoice.ai.
- The MP3: 30 s to 2 min of the user's own speech, one speaker, no music or echo (sample length and format limits: to confirm in app).

## Steps
1. Open `https://app.clonevoice.ai/`. If a login page shows, stop: the user signs in.
2. Open the voice-cloning tool (menu label to confirm in app; CloneVoice tutorials call the stage "Clone it").
3. Choose upload (not record) and upload the user's MP3 (control to confirm in app). If the browser cannot attach a local file, stop: the user uploads it and says "done".
4. Name the voice `<User name> - clone <YYYY-MM-DD>`.
5. Language: the language the user speaks in the MP3.
6. Consent or Terms checkbox, if shown: **the user ticks it.** Do not tick it.
7. Similarity option, if shown (VideoExpress shows **Boost Similarity v4.0 (Beta)** for CloneVoice voices; Paul recommends Boost Similarity for accented clones): leave on (to confirm in app).
8. Start the clone and wait (processing time not documented).
9. Test: generate one short sentence with the new voice in **Create Audio** → **Select Voice** → category **Cloned** (category label to confirm in app). Ask the user if it sounds like them only if it clearly does not.
10. Note the voice's id if the app shows one (URL or voice details, to confirm in app). Videosly takes it as `clonevoice:<id>`.
11. If the app has **Export Selected** for own voices and the clone does not appear in Videosly (step "Check" below), select the clone and click **Export Selected** (to confirm in app).

## Connect the apps (one time, the user does it)
- **CloneVoice → VideoExpress:** copy the CloneVoice API key (where it lives in CloneVoice: to confirm in app; a 2025 tutorial shows it copied from the CloneVoice account area), then in VideoExpress: account menu (your name, top right) → **Edit profile** → **Profile** → **CloneVoice.ai API key:** → scroll down → **Save**.
- **CloneVoice → Videosly:** the Videosly help center says the editor's **Script** section lists "all the voices in your CloneVoice account" under **CloneVoice**. How the account is connected (an **Integrations** entry with the CloneVoice key, as for VideoExpress) is to confirm in app.
- The agent never reads, types or repeats a key.

## Check
- In Videosly, try the voice in `videosly_generate_video` (`look.voice: "clonevoice:<id>"`). An unknown id is refused before anything is made, with the closest ids that exist.
- Or open the video in the Videosly editor → **Script** → **CloneVoice** and look for the clone's name.
