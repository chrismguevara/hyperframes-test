# split-demo — a video embedded within a video

Demonstrates two ways Hyperframes nests video inside video, using the second
(literal MP4-in-MP4) approach:

1. **Nested compositions** — `data-composition-src="compositions/x.html"` embeds
   one composition live inside another (how the warm-grain example loads its
   intro/graphics/captions). No intermediate file.
2. **Embedded video files** — a plain `<video src="clip.mp4" class="clip">` with
   `data-start` / `data-duration` / `data-media-start`. The renderer seeks and
   decodes it frame-accurately at any nesting depth. **This project uses #2.**

## How it was built

```bash
# 1. Two standalone source compositions, rendered to their own MP4s:
npx hyperframes render --composition compositions/video-a.html --output assets/video-a.mp4
npx hyperframes render --composition compositions/video-b.html --output assets/video-b.mp4

# 2. index.html embeds BOTH mp4s side by side (two <video> elements,
#    left half + right half) plus overlay title/tags, then:
npx hyperframes render --output output.mp4
```

## Key points for embedding video files

- Use a real `<video>` element with `class="clip"` and `data-start` /
  `data-duration`. Add `data-media-start="N"` to trim into the source clip.
- Position/size with normal CSS (`position:absolute`, `width`, `object-fit`).
  Here each panel is 960x1080, sitting at `left:0` and `left:960`.
- Each timed element needs its **own** `data-track-index`. Two clips on the
  same track with overlapping time = a lint error (`overlapping_clips_same_track`).
  Higher track index renders on top, so overlays sit above the videos.
- Videos render `muted`; for audio use a separate `<audio>` element (or
  `data-has-audio="true"` on a clip with sound).

GSAP is vendored locally (`assets/vendor/gsap.min.js`) because this sandbox
blocks the public CDN — see ../my-video/NOTES.md.
