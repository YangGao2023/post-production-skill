---
name: post-production
description: What to do after footage is shot or generated - the order of steps for assembling an episode, color, voice and sound mixing, burned-in subtitles, title and caption cards, export, and publish-ready assets, with ffmpeg-level methods. Use when you have clips and need a finished, uploadable video.
---

# Post-production: from clips to a publish-ready file

This skill gives the order of work and rules of thumb. It assumes you have a set of shots (filmed or AI-generated) and a script. Items marked "own practice" are working conventions that were not tested against outside data; everything else is standard editing practice or a measured number.

## 1. Order of work

Rough cut -> fix cut points and reaction lengths -> LOCK PICTURE -> color -> SOUND (dialogue, ambience, effects, music, mix) -> SUBTITLES -> export -> publish assets.

- Lock picture before building sound. Changing cuts afterwards breaks every sound sync.
- Do not use music to cover a pacing problem. If the rhythm is wrong, go back to the cut.
- Keep every reviewed version numbered (v1, v2, ...). Never overwrite a version someone has already seen; move old versions to an archive folder, and delete only what is clearly useless after checking nothing references it.
- Before assembling, confirm each clip in the edit list is the latest version of that shot, and write down the known defects noted at shooting time so they get treated during assembly.
- After assembling, watch the whole thing once from the start as a viewer would, before showing anyone.
- Shoot or generate once. Reshoots cost money; fix with editing first and report what editing cannot fix (section 2.3).

## 2. Assembly and cutting

### 2.1 One edit list, not copied scripts
Describe the whole episode in a single table (segment name, source clip, in/out seconds, speed, music, grade) and regenerate the output from it. Changing a version means changing the table, not duplicating a script. When feedback targets one scene, re-render only that segment.

- Normalize every clip to the same size and frame rate before joining, or the whole timeline gets dragged down to the smallest clip's resolution.
- Joining without re-encoding works only when inputs share codec, size, frame rate and audio format: `ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4`. Otherwise re-encode with the concat filter.
- After every join, look at each seam. A contact sheet of the whole cut: `ffmpeg -i in.mp4 -vf "fps=1/7,scale=384:216,tile=8x10" sheet.png`
- Find shot boundaries inside a long clip: `ffmpeg -i in.mp4 -vf "select='gt(scene,0.22)',showinfo" -f null -` and read the pts_time values. Dark shots can be missed; when a boundary is missing, trim only whole-shot heads or tails and never cut into the middle of a shot.
- Use whole shots. Fragments under about 1 second signal a problem. Using the same source range twice should be refused or justified.

### 2.2 Pacing rules of thumb
- Narrative scenes average about 2-3 seconds per shot, with close-ups around 40 percent of shots (own practice). A generated clip's length is not the length of a cut; if only 1-2 seconds are usable, use only that.
- Fast action: 0.3-1.5 seconds per cut. Dialogue and lyrical scenes: 4-6 seconds per cut. In a hand analysis of a few AI short dramas, average shot length was about 3.5 seconds overall, about 2.3 seconds in action stretches and 4.5-5 seconds in emotional scenes (observed on a handful of videos, not a benchmark). More patterns in references/shot-recipes.md.
- Speed changes: wide or empty shots about 1.5x, a build-up into an impact about 1.25x, dialogue shots 1.0 (speed-ups make lips mismatch). A falling or hanging shot can go to about 1.8x if it looks wrong at normal speed. Change audio speed with `atempo` (pitch unchanged, 0.5-2.0 per instance; chain for more).
- Cross-cutting: when two things happen at once, cut away at the turning point and cut back, instead of showing them one after the other.
- J and L cuts: let dialogue run over the picture cut. For lines that cross the cut, the picture should not show the speaker's mouth head-on.
- Match brightness across cut points inside one scene; adjust shot by shot before judging color.
- Do not crop and zoom to hide something in frame. Cropping to the upper body and scaling 1.6x made the picture soft and flickery. Cut the frames or the shot out; if you cannot, report the flaw.
- Prefer cutting to reshooting. A flaw at the tail of a shot can often be trimmed away (example: 0.23 seconds). Plain, unremarkable fights are better removed than kept.
- Editing can rescue performance. If a reaction is half a beat late, insert a close-up of the stimulus after it appears and cut back to the person already reacting. If an emotion turns too slowly, keep the two ends and put short cutaways in the middle. So shoot every scene with one or two spare close-ups.
- Memory or flashback: desaturate and add a low hum bed so the audience knows it is the past.
- If the generator spoke an inner thought aloud, duck those seconds to about 5 percent and replace the line with a proper voice-over later.
- A black beat is for big jumps in time or emotion. Use hard cuts within a scene; a 0.25 second cross-dissolve helps only to hide a visible stutter in a same-scene seam.
- Dialogue tails: after the last spoken word leave at least 0.3 seconds before cutting to a different angle (0.15 if the next shot continues the same take).
- A shot that begins with a 1-second positioning wide used only to place actors: trim that second.
- Minimum lengths (own practice): 0.6 seconds for any segment, 1.0 for establishing shots, 1.5 for quiet single-person shots.

### 2.3 What editing cannot fix (send back to shooting)
Face swapped or inconsistent, wrong number of people, crossed axis, a character teleporting between shots, text burned into the picture by the generator, wrong light, frontal lip-sync errors, action that never happened, a total collapse, a missing shot. Do not fake these with effects. List exactly what is missing, why, and between which two shots it goes.

What editing can fix: slow tail frames (trim), slow pace (speed up no-dialogue shots 1.25-1.5x), late reaction (insert), slow emotion (cutaway), spoken inner thought (duck), extra words said while the speaker is off-screen or turned away (mute), a seam jump (insert a 1-2 second shot or swap in a shot one size different).

### 2.4 Impact frames and still holds
For an impact, use one frame per item (for example white, image, image, black); every inserted image should have a recorded source. Keep cards and freeze-frames at least about 8 seconds apart (own practice) and put action between them if they crowd.

## 3. Color
- Default to a light grade: slight softening, slightly reduced saturation, neutral white balance, faint vignette. Heavy warm S-curves tend to look fake on AI footage.
- No film grain on modern digital looks.
- Do not add light in post. Light should come from the shoot or generation; if the light is wrong, send the shot back. Post adds only the effects, subtitles and titles you deliberately designed.
- Measure drift within a scene by sampling mean luma and color of each shot's first and last frames and fix the outliers.
- Small ffmpeg examples: `-vf "eq=saturation=0.92:gamma=1.0"` for saturation and gamma; `-vf "vignette=PI/6"` for a vignette; `-vf "colortemperature=temperature=5600"` for white balance (newer ffmpeg builds only).

## 4. Voice and dialogue
- If your video model accepts an audio reference, generate the dialogue voice before generating the picture. Make 3 candidates per line, transcribe them to check the engine says what the script says, and measure speech rate. Reject lines faster than about 4.6 Chinese characters per second (about 3.5 is typical; own practice, adapt per language).
- Write the situation first (where, what just happened, what the speaker wants), then render the line. Flat voices come from missing situation.
- Two characters in one film must not share a voice.
- Young female voices: ask for a natural mid register, without a squeezed or sweet-nasal pitch. For the elderly, check the character's physical condition first and do not default to frail.
- Inner voice-over is dubbed in post. Lay it where the character is still on screen with a closed mouth, and finish it before the character leaves frame. Echo and delay filters multiply gain, so after processing measure the voice-over segment against a neighbouring dialogue line with `volumedetect` and keep the difference within 3 dB.
- Text on phones and chat screens: do not show it as subtitles on top of the person. Read it aloud in the voice of whoever sent it and cut to a screen shot that is itself a filmed or animated shot, not a still image slowly zooming. Hold each screen about 3-6 seconds. Reading time for on-screen text: characters / 9 + 0.5 seconds.
- A video model that takes your dialogue audio as input often re-synthesizes it (one public test reported about 5 percent higher pitch; treat as likely, verify). If voice identity must stay consistent across scenes, lay your original dry track back under the lips and mute the generated voice. Try it on one shot first.
- Profanity: platforms and viewers differ. For a general audience, bleep strong swear words and soften the subtitle (for example with a mild substitute); mild ones can stay.

## 5. Sound: ambience, effects, music, mix
1. Ambience: fade in and out at both ends; bring the next scene's ambience in 1-3 seconds before its picture (own practice).
2. Effects: keep a small library of fixed sounds (message send, caption hit, writing sound, memory hum). Prefer real recordings for signature sounds; synthetic ones are usually noticed. Rotate 3 variations of the same sound.
3. Music: fights need hard music (war drums, distorted low brass, staccato low strings; state explicitly no soft melody, no vocals). Ordinary scenes mostly need none; for suspense keep only ambience and pauses. Write the music brief in seconds with hit points and re-time it when a segment's length changes so accents land on the impact. Never loop one track for a whole episode. Cut each music bed to the exact length of its segment with its own fades.
4. Silence is a tool: leave 0.4-0.9 seconds of silence before a major reveal, and change musical style by act (suspense pulse, driving drums, closing strings or piano).
5. Mix: dialogue > key effects > ambience > music. Aim for about -26 dB mean volume on music beds (-28 for suspense, -24 for loud scenes) with a limiter (`alimiter`) on the master. Measure: `ffmpeg -i in.wav -af volumedetect -f null -`. For delivery, normalize loudness, for example `-af loudnorm=I=-16:TP=-1.5:LRA=11` (a common online-video target; verify per platform).
6. Songs with lyrics: before using a section, list each line's start second, meaning and the scene it suits; use only sections that fit, and take different sections in different places so one chorus does not repeat. Burn subtitles first, then mix the song underneath, re-rendering only the audio.
7. Noisy phone-shot or screen-recorded sources: measure the noise floor (`-af astats`) and also listen to 5 seconds where nobody speaks, because averages hide noise. Reduce with `highpass=f=80` plus `afftdn` or `arnndn`, or a source-separation tool that keeps only voice. Compare before and after so the voice is not thinned.

## 6. Cards, titles and freeze-frames
Only these overlays belong in a narrative film: subtitles, move or power cards, character introduction freezes and black title cards. Draw them with an image model or a design tool; the program should only cut and overlay.

- Power or move card: freeze at the moment of the move, dim the picture, let the title appear stroke by stroke, add a small source line, hold 2-5 seconds (about 3.8 as a default; hard-to-read script styles need longer). Show a move's card only the first time it is used.
- Character introduction freeze: once per character, at the first clear front close-up. Background dimmed and desaturated, character in full color, name set vertically at the edge, a slight push-in of about 10 percent, a signature sound. Add a romanized name, plus a source line for monsters and minor characters.
- Black title cards (title, jump in time) carry an English subtitle by default so an international viewer understands "the night before". Upper-case, tracked-out white text, no outline, about 3 seconds.
- List all cards for the episode before starting: character intros not yet made, every move card, every prop or place introduced, every time-jump card. Do not wait to be asked.
- Check every drawn glyph by eye; image models write characters wrongly. When reusing a title card, measure text bounds from the last frame of the writing animation, not from another frame, or the subtitle will crowd the last stroke.
- Realistic live-action drama should not get programmatic info cards, capsules, bilingual sub-captions or UI pop-ups; keep those for explainer or game-show formats.

## 7. Subtitles
- One line per language. Never wrap the same language onto two lines; split by phrase using word-level timing instead. Chinese 15 characters or fewer per line, English 44 characters or fewer in landscape, each cue 1.0-3.5 seconds (hard cap 4.5).
- Bilingual style: first language on top, second below; white with a thin black outline and a soft shadow; a sans font such as Noto Sans or Source Han Sans; about 50 pt and 40 pt at 1080p; bottom margin about 80 px at 1080p.
- Burned-in subtitles: render each cue as a transparent PNG and overlay it. Some ffmpeg builds crash or lack fonts with `drawtext`, so the PNG method is robust. With an SRT: `-vf "subtitles=subs.srt:force_style='FontName=Noto Sans,FontSize=24,Outline=2'"` works when fonts are configured.
- Time cues from the actual dub, not the script. Run word-level transcription on the finished mix; if dialogue is buried under music, separate vocals first or transcribe the dry track (transcribing a mixed track missed about half of the buried lines). Check drift at the end of a long episode (it reached 0.25 seconds in one case) and add the offset back.
- Single-language builds: make an English-only version for overseas platforms and a Chinese-only version for Chinese platforms from the same textless master by changing only the subtitle table. After burning, copy the final published audio back with `-map 0:v -map 1:a -c copy`.
- Lyrics may appear as subtitles with a leading note symbol, and should not overlap the previous dialogue cue.
- Text burned in by the video generator is not a subtitle problem; report it.
- Foreign-language on-screen UI (phone notifications, notebook pages) cannot be read by the other-language viewer; list those moments for the director.

## 8. Export
- If episodes will later be joined into one film, make each episode a continuous file with no recap at the start and no end card or end song, and merge episodes that are too short.
- If a platform pays for mid-roll ads only from 8 minutes (see the `multi-platform-release` skill, if you also installed it), keep the final run between 8:00 and 9:00.
- Keep the textless master and the subtitle table; every language build comes from them.
- 720p footage stretched to 1080p still has 720p detail. Say so honestly. A real AI upscale gives sharper hair, skin and cloth but may not look very different to viewers; judge one shot before paying for a whole film. Upscale the source shots and re-assemble from the same edit list; do not upscale the finished cut. Prices vary by tool; check current ones.
- A small preview version (under about 20 MB) is fine for chat; never ship the only copy at reduced resolution.
- When you report a new version, say what changed in plain terms (which second, what), not whether it is better.

## 9. Publish-ready assets
See references/publish-assets.md for covers, copy, topics and the upload folder layout. For per-platform specs see the `cover-specs` skill (if you also installed it).

## 10. Review questions a pass must answer
An automated or AI review that only says "no defects" is not a review. Make it answer each question with timestamps, and fail the cut if any answer is "yes" or "not sure":
- How many different narrator or host voices are in the film? Is there a voice that should not be there?
- Does any presenter shot use a framing that was ruled out (for example a tight face close-up when half-body was specified)?
- For every speaking shot: do the mouth shapes match the words? List each shot as match or no match.
- Does each character keep the same voice across language versions?
- Does any voice sound robotic or flat?
