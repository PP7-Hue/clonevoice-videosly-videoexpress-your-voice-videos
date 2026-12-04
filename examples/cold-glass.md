# Why a cold glass gets wet

**User brief** — “The attached MP3 is my voice. Make a 30-second, 16:9 faceless explainer about why the outside of a cold glass gets wet.”

This is a worked production plan, with four shots, captions and no music. Runtime is a target until measured in the finished project. The IDs below are placeholders. No account assets were used.

## Voice and script approval

Clone the user's MP3 by browser at app.clonevoice.ai **(to confirm in app)**. For this example, give the clone the nonpersonal label `Cold glass narrator` if naming is available. Resolve that exact clone in Videosly through its CloneVoice connection. This example follows the branch in which a nonsecret voice ID is available. If only the name is visible, use the [Videosly browser fallback](../skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md).

Show these lines and wait for approval before making the shots.

| Shot | Target time (s) | Spoken narration |
|---|---|---|
| S01 | 0–7 | You fill a dry glass with ice water. A moment later, drops appear on the outside. Where did they come from? |
| S02 | 7–15 | Even when a kitchen looks perfectly clear, the air around you holds water as an invisible gas called water vapor. |
| S03 | 15–23 | When that air touches the cold glass, it cools. Some of its water vapor turns into liquid droplets on the glass. |
| S04 | 23–30 | Wipe the outside dry and watch. As long as the glass stays cold, fresh drops can form. |

## VideoExpress prompts

Use **Landscape 16:9**, private generation and **Video Only (No Sound)**. Select the start image before entering the motion prompt. The tag `GLASS-K4` identifies this example run. Choose a fresh tag for an actual run. No faces, captions baked into the footage, or spoken dialogue.

### S01 · 7 seconds

**Image Prompt**

`GLASS-K4 S01 T1 - Wide tabletop view in landscape. A clear straight-sided glass of ice water on a dark blue counter, side light from the left. The outside looks dry. Keep the lower quarter uncluttered.`

**Video and Audio Prompt**

`GLASS-K4 S01 T1 - Lock the camera. Tiny beads appear on the outside of the glass above the waterline and catch the light. End with one bead in focus.`

### S02 · 8 seconds

**Image Prompt**

`GLASS-K4 S02 T1 - Side view of the same glass on the blue counter. Leave room beside it for a simple scientific illustration. Show a few widely spaced blue dots suspended in that empty space.`

**Video and Audio Prompt**

`GLASS-K4 S02 T1 - Ease closer to the space beside the glass. Show the blue dots drifting independently as a diagram of invisible vapor. Keep the glass still and the air clear.`

### S03 · 8 seconds

**Image Prompt**

`GLASS-K4 S03 T1 - Macro side view of the same glass wall. On the air side of the glass show the same sparse blue diagram dots. Keep the ice visible through the wall.`

**Video and Audio Prompt**

`GLASS-K4 S03 T1 - Hold the macro angle. Move a few dots toward the outside surface, then dissolve the diagram into a real bead of water on that surface. Keep the glass intact.`

### S04 · 7 seconds

**Image Prompt**

`GLASS-K4 S04 T1 - Return to the opening angle. The cold glass is beaded with water. A folded cloth is just touching the side. Only the cloth and fingertips enter the frame.`

**Video and Audio Prompt**

`GLASS-K4 S04 T1 - The cloth wipes one band of glass dry and leaves the frame. Hold on the cleared band as new small droplets appear in a brief time-lapse.`

## Clip map and assembly

Call `videosly_find_media {"source":"videoexpress"}` after the four clips finish. Match each accepted take by tag and preview. Keep the returned IDs in the order below even if the listing puts the closing shot first.

| Segment | Accepted take in this plan | Expected picture | Replace with actual returned ID |
|---|---|---|---|
| S01 | GLASS-K4 S01 T1 | Droplets appear | `ve:<S01 matched id>` |
| S02 | GLASS-K4 S02 T1 | Diagram of vapor in the air | `ve:<S02 matched id>` |
| S03 | GLASS-K4 S03 T1 | Vapor becomes a bead | `ve:<S03 matched id>` |
| S04 | GLASS-K4 S04 T1 | Droplets return after wiping | `ve:<S04 matched id>` |

**(to confirm in app)** Replace the placeholders, including the caption preset returned by `videosly_find_options`. Send this as one `videosly_generate_video` request. Keep the original key for an identical retry.

```json
{
  "title": "Why a cold glass gets wet",
  "description": "A dry glass of ice water starts to bead up on the outside. Follow the water from the kitchen air to the cold surface, then see what happens after a cloth wipes it dry.",
  "hashtags": [
    "condensation",
    "everydayscience"
  ],
  "aspectRatio": "16:9",
  "composition": {
    "language": "en",
    "segments": [
      {
        "passage": 1,
        "narration": "You fill a dry glass with ice water. A moment later, drops appear on the outside. Where did they come from?",
        "images": [{"media": "ve:<S01 matched id>"}]
      },
      {
        "passage": 1,
        "narration": "Even when a kitchen looks perfectly clear, the air around you holds water as an invisible gas called water vapor.",
        "images": [{"media": "ve:<S02 matched id>"}]
      },
      {
        "passage": 1,
        "narration": "When that air touches the cold glass, it cools. Some of its water vapor turns into liquid droplets on the glass.",
        "images": [{"media": "ve:<S03 matched id>"}]
      },
      {
        "passage": 1,
        "narration": "Wipe the outside dry and watch. As long as the glass stays cold, fresh drops can form.",
        "images": [{"media": "ve:<S04 matched id>"}]
      }
    ]
  },
  "look": {
    "voice": "clonevoice:<verified voice id>",
    "captions": {
      "preset": "<returned clean caption preset id>",
      "position": 80
    },
    "music": {
      "track": "none",
      "volume": 0
    }
  },
  "idempotencyKey": "<unique run key>"
}
```

## Review the result

**(to confirm in app)** Retain the returned `videoId`, poll `videosly_get_video` at `pollAfterSec` until ready, and open it with `videosly_open_video`. Listen to the clone through all four shots. Check that “invisible gas” lands on the animated dots, “liquid droplets” lands on the real bead, and the final word finishes over the wiped band. Read the captions for “water vapor.” Record the actual runtime alongside the 30-second target.

If a take is wrong, use `videosly_edit_video` to replace that scene's picture with the correct `ve:` ID. Reopen and check the cut. Return the player or actual project link. An MP4 requires a separate render request from the user.
