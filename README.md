# Audio Visualizer Studio

Turn your music and pictures into a music visualizer video, right in your browser. Nothing is uploaded: your files stay on your computer.

**Use it:** https://railingo-lab.github.io/audio-visualizer-studio/

## What it does
- 20 visualizer styles: bars, mirror bars, smooth line, waveform, circle bars, circle wave, particles, LED dots, rings, blob, flames, starfield, spectrogram, plasma, ridgelines, spiral, vector scope, waves, ripples and bubbles. You can stack any two.
- A bottom edge effect: flames or water waves along the bottom of the video, over any look, with their own height and colours.
- Echo trails that smear motion with zoom and spin, for a classic media-player feel.
- Background picture, animated GIF or looping video, plus a centre picture.
- Centre shapes: circle, rounded square, heart, diamond, spade, triangle and star. The round styles follow the shape's outline.
- Particle shapes (circles, squares, diamonds, hearts, triangles, stars, spades or a mix) that can fly out of the centre, in from the edges, up, down, sideways or float everywhere.
- Beat effects: screen shake, flash and colour changes on hits, plus beat zoom.
- Lyrics: type or paste them and tap along with the song to time each line, or load an `.lrc`, `.srt` or plain text file. Save your timed lyrics as `.lrc`.
- Pick colours from my picture: one button fills Colour 1, Colour 2 and the flash colour from your centre or background art.
- A foreground picture (see-through PNG, like a character) drawn in front of the visualizer, with a beat-reactive rim glow, a beat bounce, and optional particles or bubbles floating in front of it.
- Split bands: each layer can follow the whole song, just the bass, the middle (vocals) or the highs, so the two layers move differently.
- Three-line lyrics: the previous and next lines shown dimmed around the active one.
- Safe zone preview for Shorts and TikTok (never exported), and Save frame to grab a PNG thumbnail without the progress bar.
- Smoke and fog: low fog rolling along the ground, rising smoke or drifting mist, in white, dark smoke or your look colours, in front of or behind the visualizer, swelling on the beat.
- Rain on the window: water drops on the glass that bend the picture behind them, run down and leave trails, with more drops on the beat and optional misty glass.
- An optional logo or watermark in any corner.
- Look changes during the song: switch looks at times you choose, with an adjustable crossfade.
- Ready-made looks with preview pictures, Shuffle, your own saved looks, and look codes you can send to friends.
- Live mode: visualize your microphone or the sound playing on your PC, full screen.
- A Green screen mode for keying the visualizer over other footage in a video editor.
- Hide effects: a "Hide all effects" button and a "Show" switch for each effect (visualizer, echo trails, centre picture, bottom edge, smoke and fog, rain, beat effects, foreground glow and bounce, vignette). Hidden effects keep their settings and are left out of the preview, Save frame and the exported video, so you can make a plain picture-and-audio video. For a fully plain result, also set Darken picture to 0 and clear the Title and Artist text.

## Changes in this version
- Added the Hide effects panel described above. Your choices are remembered in the browser and are not part of look codes.
- Fixed memory use: the smoke and fog colour cache is now capped, animated GIF/WebP frames are released when a picture is replaced or removed, and temporary file links for songs, pictures, background videos and finished exports are released.
- Fast render now closes its video and audio encoders if an export is cancelled or fails.
- Real-time recording stops its video capture when it finishes and no longer gets stuck if playback is refused.
- Dropping a new song during an export, or saving a look while one is running, no longer interferes with it.
- Echo trails no longer show old frames when switched back on.

## Exporting
- Fast render (Chrome or Edge): renders every frame, usually faster than the song plays, with no stutter. You can use other windows while it works.
- Export the whole song or just part of it, with fade in and fade out.
- 480p, 720p, 1080p, 1440p or 4K, in landscape 16:9, vertical 9:16 (Shorts, TikTok) or square, at 30 or 60 fps.
- Older browsers fall back to real-time recording.

## How to use it
1. Load a song (an audio file, or a video file to use its sound), and a picture or video if you want one. You can also drag files onto the screen.
2. Pick a look and adjust the settings.
3. Press **Export video** and choose where to save the MP4.

Works best in Chrome or Edge. You can also download the files and open `index.html` straight from your computer.

## Credits
MP4 files are written with [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) by Vanilagy (MIT License), included as `mp4-muxer.min.js`.
