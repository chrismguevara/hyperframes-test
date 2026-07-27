# my-video — Hyperframes quickstart project

Scaffolded from the `warm-grain` example via `npx hyperframes init`.

## Commands

```bash
cd my-video

npm run dev        # live preview studio in the browser (hot reload)
npm run check      # lint + runtime validation + layout/contrast gate
npm run render     # render to MP4  (writes ./output.mp4)
```

Or call the CLI directly, e.g. `npx hyperframes render --output output.mp4`.

## One environment-specific change

The stock example loads GSAP from a public CDN (`cdn.jsdelivr.net`) and a
grain-texture PNG from `transparenttextures.com`. This sandbox's network
policy blocks both hosts, so the runtime failed with
`ERR_TUNNEL_CONNECTION_FAILED`. Fixes applied:

- GSAP is vendored locally at `assets/vendor/gsap.min.js` (pulled from the npm
  registry) and every composition now loads `/assets/vendor/gsap.min.js`.
- The grain texture is now a self-contained inline SVG `feTurbulence` data URI
  in `index.html` instead of a remote PNG.

Both changes make the project fully offline/reproducible. On a normal machine
the original CDN URLs would have worked without this step.

## Structure

| Path                        | Purpose                                             |
| --------------------------- | --------------------------------------------------- |
| `index.html`                | Root composition (entry point, 1920x1080, 10s)      |
| `compositions/intro.html`   | Title card ("Hyperframes / Design simplified.")     |
| `compositions/graphics.html`| Animated data badges (e.g. "62%")                   |
| `compositions/captions.html`| Time-synced captions                                |
| `assets/vendor/gsap.min.js` | Vendored animation runtime                          |
| `meta.json` / `hyperframes.json` | Project + tool config                          |
