# SwipePicAway website

Static site for SwipePicAway's App Store URLs:

- `privacy.html` — Privacy Policy URL
- `support.html` — Support URL
- `index.html` — small landing page linking to both

Plain HTML + one stylesheet, no build step. Brand assets (peacock logo, Awesome Serif, Circular Std Black) live in `assets/`.

Preview locally:

```
python3 -m http.server -d .
```

Deploy anywhere that serves static files (GitHub Pages, Cloudflare Pages, Netlify, …).
