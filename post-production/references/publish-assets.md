# Publish-ready assets

## Covers
- Check each platform's current cover or thumbnail spec first (size, ratio, file size, safe areas); do not assume 16:9 at 1280x720 everywhere. Vertical 3:4 and landscape 4:3 are used by some short-video platforms; collections or playlists may need a square (1:1) cover.
- Cover text should be drawn by an image model in the same style as the film's title cards, then composited. Check every glyph by eye.
- Pick the base frame from the textless master: extract one frame every 7 seconds into a contact sheet, choose frames with empty space for a column of large vertical text, then extract the chosen frame at full size. Two people side by side will not fit a vertical 3:4 crop; crop to one person.
- Keep text away from the bottom-right corner on YouTube-style players, where the duration badge covers it (keep text above about 88 percent of the height).
- If the base frame is an upscaled 720p, faces look soft at full size.
- A collection cover should be a newly generated poster, not a frame grabbed from the film.
- Composite with a darkened gradient on the side where the text sits; look at the result and make sure no text touches a face.
- Make one cover set per published part if a video is published in parts, with the part number written on it.
- Do not use ffmpeg `drawtext` for cover contact sheets on builds without a font configuration; it fails with a fontconfig error.

## Copy (title, description, topics)
- The description is for viewers: two or three sentences that make someone want to open it, about the people and the events. Do not put production notes (which AI tools, song credits, "made entirely with AI") into the description. Keep notes for yourself in a separate working file, not in the paste-ready text.
- Every sentence must match something that happens in the video, and must not reveal later twists.
- Hashtags: choose them per video. Keep one or two fixed brand tags and take the others from what actually appears in this video (people, places, events, genre) and from the platform's current public trending list. Reusing the same set on every video wastes the limited slots; many platforms cap the number of topics (one short-video platform allows 5 per post; extras become plain text).
- Declare AI-generated content on every platform that asks (YouTube: altered or synthetic content question; short-video platforms: an AI-generated content declaration). See the `english-localization` skill (if you also installed it) for disclosure notes.
- YouTube chapters in the description are unnecessary for a story video of about 8 minutes.
- Do not write the episode number into the video as a card if the covers and titles already carry it.

## Upload folder layout
Put everything to be uploaded in one folder per episode, named so it is obvious what it is:
- final video (with subtitles) at publishing resolution
- cover images, one per ratio per platform
- a plain text file of title, description and topics per platform (paste-ready)
- a collection folder for series-level assets (cover, description)

Never delete a video after publishing; edit title or cover instead, and ask before changing visibility.
