# I Joined a Roblox Server With Only One Player...

A production-ready plan for a 9:16 Roblox psychological-horror short. The package includes the clean voiceover script (`narration_script.txt`), timeline-ready MP3 (`voiceover.mp3`) and WAV (`voiceover_edit.wav`), untouched WAV source (`voiceover_raw.wav`), synchronized subtitle draft (`subtitles.srt`), and a one-row-per-second edit map (`timeline.csv`). No gameplay footage was supplied or generated, so this is **not a rendered MP4**. The visual prompts and assembly notes below are for capturing or generating original Roblox-style scenes.

## Delivery spec

- **Runtime:** 57.84 seconds, including the final two-second black/silent tail.
- **Frame:** 1080 × 1920, vertical 9:16, 30 fps, progressive.
- **Look:** Roblox-native blocky silhouettes and proportions, rendered with restrained cinematic lighting; keep it unmistakably Roblox, not photoreal human horror.
- **Title:** *I Joined a Roblox Server With Only One Player...*
- **Ending:** a sudden figure reveal, hard cut to black, and no audio after the impact tail is cut.
- **Files:** `voiceover.mp3` is a standard 128 kb/s mono MP3 at 24 kHz, ready to import; `voiceover_edit.wav` is the timeline-ready PCM master and `voiceover_raw.wav` is the unaltered source take. The edit-ready versions include intentional silence for suspense holds and the final black tail; total runtime is 57.84 seconds.

## Original script / full narration

> At 3:07 AM, I joined an abandoned horror server. No music. Nobody moving. Just one other player. He stood at the end of the hallway. Completely still. I checked the list. Gone. I turned around. Empty. Then chat: Stop looking at me. I hadn't typed anything. I ran for the exit. Another message: Why are you still playing? I clicked leave. Nothing. Again. Nothing. The lights went out behind me. One. Two. Three. I heard breathing. My character wasn't moving. Then I checked the player list again... and realized something. There had never been another player.

The final sentence is intentionally the twist and should be delivered low and close, almost whispered. Do not add an explanatory sign-off or CTA after it.

## Voice direction / generation brief

- Selected voice: masculine, deep and slightly breathy, conversational American English. Use the same registered voice for pickups so character identity stays consistent.
- Begin curious and matter-of-fact; let unease enter at “Completely still.” Pull back and whisper “Stop looking at me.” Build a shaky edge into “Why are you still playing?” Deliver “Nothing. Again. Nothing.” in short, clipped phrases.
- Count “One. Two. Three.” quietly, each number separated. Leave the prepared silent beat after the count and the longer pause immediately before “There had never been another player.”
- On the final line, start almost under the breath, then let “never” and “another player” land with controlled terror rather than a theatrical shout. Keep consonants clean for captions.
- Preserve breath and natural mouth noise; don't gate the voice aggressively. No stage directions are present in the spoken copy.
- Voiceover file format: mono, 24 kHz PCM WAV. In the NLE, place at 0:00 without stretching; retain the inserted holds. If applying any loudness processing, use gentle compression and a true-peak ceiling near -1 dBTP.

## Sound design and mix plan

All decibel levels below are starting points relative to the voice track, not fixed meter readings. Prioritize intelligibility on phone speakers; check the mix on headphones and a small speaker.

| Layer | Treatment / cue |
|---|---|
| Voice | Anchor track, centered, peaks around -6 to -3 dBFS before final limiting. Keep every word intelligible. Light compression only; no heavy reverb. |
| Dark drone | Original low-frequency ambient bed from 00:00, slow rise, no melody or beat. Keep roughly 18–24 dB below narration. Use a narrow sub layer carefully; phone-safe mid-low texture is more important than inaudible sub-bass. |
| Server / room tone | Quiet computer fan / room electrical hum under the opening. Add distant wind through the corridor from 00:04. Low electrical buzz may swell subtly near the first chat and flicker sequence. |
| Footsteps | Sparse, damp Roblox footfalls synced to avatar steps. Start after the hook, then reduce them as the distant avatar appears. Stop on the turn to the empty hall. |
| Door / exit | One restrained hinge creak and latch rattle when the player reaches the exit; avoid cartoonish UI clicks. |
| Heartbeat | Low, slow pulse enters around 00:34, grows slightly through the failed-exit beat, then drops out before the final twist hold. Avoid competing with the narration. |
| Breathing / whispers | Quiet breath texture during the breathing reveal. Add a very low, nonverbal reversed whisper texture behind the first chat message only; do not create extra intelligible words. |
| Chat messages | A tiny digital tick or static click at each message reveal. Keep message text readable and do not mask the voice speaking it. |
| Jump scare | At the figure reveal, one short bass impact plus a distorted metallic/horror stinger (about 250–450 ms). Hard-gate all sound to digital silence immediately after the hit. No prolonged scream. |

Use smooth 100–300 ms fades for drone/ambience changes. The jump scare is the deliberate exception: hard cut to silence and black. Never stack heartbeat, footsteps, buzzing, whisper, and impact all at full level at once.

## Timestamped scene plan

Detailed second-by-second rows are in `timeline.csv`; these scene blocks define the intended beats and transitions. The subtitle file is a timing draft: nudge cue edges against the actual waveform after import if the chosen NLE interprets the WAV start or frame rate differently.

| Time | Gameplay / narration | Audio, camera, subtitle & transition |
|---|---|---|
| 00:00–00:04 | Cold open already inside the corridor. On the first frame, flash the server/player count (“3:07 AM · 1 OTHER PLAYER”) and snap to the far silhouette. VO: “At 3:07 AM, I joined an abandoned horror server.” | Start with a single low impact/air-suck, then room tone and drone. Fast 4% push-in; micro-jolt on frame one. Burned-in hook text in addition to subtitles. Hard cut into the slow walk at 00:04. |
| 00:04–00:09 | First-person walk through a dim, empty blocky corridor; server list briefly shows one other player. VO: “No music. Nobody moving. Just one other player.” | Quiet wind, hum, sparse footfalls. Slow forward creep; no flashy transitions. Keep the player-count UI in a safe top corner. |
| 00:09–00:14 | Reveal a motionless Roblox avatar at the hallway end. Tighten framing; glance to the player list: the other name disappears. VO: “He stood at the end of the hallway. Completely still. I checked the list. Gone.” | Drone rises gently; footsteps stop. Slow zoom to avatar, then short UI insert with a subtle glitch tick as the name vanishes. Cut on “Gone.” |
| 00:14–00:19 | Whip-turn / look back: the corridor is empty. Hold just long enough to scan the darkness. VO: “I turned around. Empty.” | Brief footstep scuff, wind, then thin out the ambience. A small camera shake on the turn; hold steady afterward. A 2-frame glitch is enough. |
| 00:19–00:24 | Chat types itself: “STOP LOOKING AT ME.” No visible player. VO: “Then chat: Stop looking at me.” | Quiet digital tick and low whisper texture. Slow push into the text; emphasize **STOP** in subtitle styling. Glitch only on the text arrival, then clean cut. |
| 00:24–00:29 | Player backs away and rushes toward the exit. VO: “I hadn't typed anything. I ran for the exit.” | Footsteps become quicker, heartbeat begins very low. Slight handheld sway; don't shake enough to obscure the UI. Door creak starts just before 00:29. |
| 00:29–00:34 | Second chat message fills the screen: “WHY ARE YOU STILL PLAYING?” Cursor clicks Leave; the button appears dead. VO: “Another message: Why are you still playing? I clicked leave. Nothing.” | Second UI tick is harsher, with a small bass thud. Heartbeat rises, drone stays beneath the voice. Push-in on the unresponsive Leave button; cut on “Nothing.” |
| 00:34–00:39 | Click again. Freeze, then the corridor lights begin failing behind the avatar, one by one. VO: “Again. Nothing. The lights went out behind me.” | UI click gets no response; heartbeat continues. Buzz flickers in sync with each light. Camera slowly pivots to keep the darkening corridor behind the player visible. |
| 00:39–00:44 | Darkness advances: three distinct light failures. VO: “One. Two. Three. I heard breathing.” | Three separate electrical snaps, one per light. Keep the prepared silence after the count; let the room tone almost vanish before the breath texture enters. Slow push toward the player's shoulder. |
| 00:44–00:48 | First-person hands / avatar remain still; a faint breath fog or shoulder movement implies someone close. VO: “My character wasn't moving. Then I checked the player list again... and realized something.” | Single close breath, then reduce all beds. Hold camera almost still; subtle 2% zoom only. The list UI opens, initially appearing empty. No jump sting yet. |
| 00:48–00:53 | The player list is empty. Hold on it, then reveal a distorted reflection / shadow behind the avatar in the glossy surface. The twist pause sits before the final sentence. | Near-silence through the prepared 3-second hold. Start a low sub swell only after the list is clearly empty. Do not show the figure fully yet. |
| 00:53–00:55.84 | The shadow/avatar is now directly behind the player. Final VO: “There had never been another player.” The figure snaps forward on the last words. | Sudden 4–6 frame push / shake; bass impact and short stinger on the reveal. Hard mute immediately after the hit. |
| 00:55.84–00:57.84 | Hard cut to pure black. No text, logo, or end card. | Digital silence. End at exactly 00:57.84. |

### Subtitle styling

Use the supplied SRT as the dialogue layer, then style in the editor: bold white sans serif, 58–68 px at 1080×1920, lower-center around 72–78% frame height, two lines max, with a 3–4 px dark stroke and soft shadow. Keep text inside platform-safe margins (at least 90 px left/right and 180 px top/bottom). Use a restrained red accent for **STOP**, **GONE**, **LEAVE**, and **NEVER** only; avoid full-word bouncing karaoke. Preserve punctuation and don't cover the in-game chat/player-list evidence. The hook/player-count overlay is separate from the dialogue captions.

## Original Roblox-style visual generation / capture prompts

Generate each missing shot as a short **moving clip** or capture it from an original Roblox Studio scene, not as a still-image sequence. Maintain the same blocky avatar, corridor layout, fog, and UI across shots. Vertical framing should be composed for a first-person camera and keep evidence legible on a phone.

1. **Opening corridor / hook:** “Original Roblox-style first-person horror gameplay, blocky avatar perspective inside a narrow abandoned institutional hallway at 3:07 AM, charcoal concrete, weak fluorescent tubes, subtle volumetric haze, distant end of corridor, a tiny player-list UI suggesting one other player, cinematic low-key lighting, dark desaturated blue-green grade, believable Roblox materials and proportions, vertical 9:16 game capture, smooth slow forward camera motion, no logos, no extra text, no photoreal people.”
2. **Distant avatar:** “Same Roblox corridor, same camera and lighting. A single blocky Roblox avatar stands perfectly motionless at the far end, face unreadable and mostly in shadow, centered in the vanishing point. Slow 3% push-in, faint haze, no sudden movement, vertical 9:16, no added text.”
3. **Empty turn:** “Same Roblox game environment from first person, rapid but controlled 180-degree camera turn into an empty corridor, no character visible, briefly unsettled motion blur then a locked-off hold, dark cinematic Roblox gameplay, vertical 9:16.”
4. **Chat UI beats:** “Original Roblox-like horror gameplay background of the same dark hallway with a clean, legible game chat panel in the upper-middle safe area. Leave enough negative space for editor-added exact chat message; do not generate gibberish or misspelled text. Subtle monitor flicker, first-person camera barely moving, vertical 9:16.” Add the exact chat messages in the NLE, not with image-generation text.
5. **Exit failure / failing lights:** “Same Roblox first-person corridor, blocky hands near a simple in-game leave menu, cursor click does not change the menu, fluorescent lights behind the player extinguish sequentially down the hall, restrained electrical flicker, tense slow camera pivot, vertical 9:16, no generated UI wording.” Build the button text and light timing in the editor/Roblox Studio for legibility.
6. **Final shadow reveal:** “Same Roblox-style scene and avatar. In a dark reflective panel behind the first-person player, a tall, angular blocky shadow-avatar is suddenly revealed directly behind them, unnaturally close, no gore, no facial detail, one-frame forward lunge at the end, high-contrast rim light, vertical 9:16, preserve exact corridor continuity.” Capture/generate this as a short moving clip; do not turn it into a static poster.

If using a video generator, ask for separate clips with handles (2 seconds before and after each intended cut), fixed 9:16 framing, no auto-subtitles, and no invented readable UI. Use your own Roblox Studio build or properly licensed gameplay, and keep all scene continuity consistent. Do not imply generated footage is an actual Roblox server recording.

## Practical assembly / export workflow

1. Capture original gameplay in Roblox Studio or record your own private test place at 1080×1920/30 fps if possible. Record clean visual passes for hallway walk, distant avatar, empty turn, chat beats, exit failure, and the final shadow reveal. Disable unrelated HUD and unrelated gameplay; make the server/player-list and chat UI yourself so names and wording remain accurate.
2. Create a 1080×1920, 30 fps sequence in Premiere Pro, DaVinci Resolve, Final Cut Pro, or another editor. Import `voiceover_edit.wav`, `subtitles.srt`, gameplay clips, and separately licensed/original sound effects. Set sequence duration to 57.84 seconds.
3. Place voiceover at 00:00. Use the scene table and `timeline.csv`; retain the inserted 2-second post-count pause and 3-second pre-final-reveal pause. Trim picture to the exact hard cut at 00:55.84, then hold black and digital silence to 00:57.84.
4. Assemble picture first, then align player-list disappearance, both chat message reveals, the Leave button failure, light failures, figure reveal, and sting to the cues. Use restrained contrast/saturation adjustment and a subtle vignette; keep dark details visible on a phone. Avoid crushing the avatar into an unreadable black shape.
5. Import SRT and adjust cue edges against the waveform. Style subtitles per the spec above. Keep custom chat text separate from dialogue captions. Verify the first two seconds work with sound off and the mystery is visually clear by second five.
6. Mix: voice foremost; duck the drone 2–4 dB under dialogue if needed. Keep one main effect at a time, check mono compatibility and phone playback, and hard-cut audio at the jump-scare hit. Do not leave a music tail after the final impact.
7. Export H.264 MP4, 1080×1920, 30 fps, progressive, Rec.709, AAC 48 kHz stereo (or mono-compatible stereo), target video bitrate 12–20 Mb/s, peak limiter at -1 dBTP. Confirm runtime is 57.84 seconds, captions are readable in a vertical phone preview, and the MP4 contains no black gaps before the intentional final cut.

## Retention / quality checklist

- First frame is the corridor plus “3:07 AM · 1 OTHER PLAYER”; no logo intro.
- A new clue lands about every 5–8 seconds: one player, distant figure, vanished list entry, impossible chat, failed exit, lights, empty list, shadow.
- Let the two messages be readable long enough to understand; tension comes from withholding the face, not from illegible glitch effects.
- Final twist is spoken exactly as supplied: “Then I checked the player list again... and realized something. There had never been another player.” The shadow is the visual payoff; cut to black immediately after the impact.
- Export and review the complete short before publishing; no MP4 has been rendered in this workspace because no gameplay/video source clips were provided.
