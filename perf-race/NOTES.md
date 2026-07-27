# perf-race — before/after performance race (data-driven)

A side-by-side "race" of two page loads. Each side has a stopwatch overlay
that ticks up and **freezes at its own load time**; a skeleton resolves into
the rendered page at that moment, a LOADED ✓ badge pops, and a comparison
metric strip (LCP / TTI / JS bundle) plus an "N× faster" headline summarize it.

Everything is driven by composition **variables**, so you feed real numbers
and get a branded video — no code edits.

## Render

```bash
# defaults (4.2s vs 1.1s → 3.8×)
npx hyperframes render --output output.mp4

# your real numbers
npx hyperframes render --output output.mp4 --variables '{
  "url":"shop.acme.io",
  "beforeMs":2800, "afterMs":1200,
  "lcpBefore":2.6, "lcpAfter":1.1,
  "ttiBefore":3.4, "ttiAfter":1.5,
  "bundleBefore":540, "bundleAfter":210
}'

# many at once (one MP4 per row) — great for CI / per-PR videos
npx hyperframes render --batch rows.json
```

## Variables (declared on the <html> root)

| id            | meaning                        | default |
| ------------- | ------------------------------ | ------- |
| `url`         | URL shown in both browser bars | myapp.com |
| `beforeMs`    | "before" load time (ms)        | 4200    |
| `afterMs`     | "after" load time (ms)         | 1100    |
| `lcpBefore` / `lcpAfter`     | Largest Contentful Paint (s) | 3.9 / 0.9 |
| `ttiBefore` / `ttiAfter`     | Time to Interactive (s)      | 5.1 / 1.4 |
| `bundleBefore` / `bundleAfter` | JS bundle (KB)             | 820 / 190 |

The stopwatch freeze time, progress-bar duration, skeleton reveal, bar widths,
and the `N×` headline are all computed from these in the composition `<script>`.

## Swapping in REAL screen recordings

The mock browser panels are self-contained so the demo is reproducible. To use
actual screen recordings instead, replace each `.browser` block with a video:

```html
<video class="panel-video clip" src="/assets/before.mp4" muted
       data-start="0" data-duration="6" data-track-index="2"
       style="position:absolute; inset:0; object-fit:cover; border-radius:18px;"></video>
```

Keep the stopwatch + metric overlays exactly as-is — they sit on top. Set each
`beforeMs` / `afterMs` to the load moment in the footage so the timers freeze in
sync with the recording.

GSAP is vendored locally (`assets/vendor/gsap.min.js`) — see ../my-video/NOTES.md.
