# Harman Puri: personal website

A multi-page personal site: Home, Journey, TEDx talk, Books, Education, Speaking, Podcast and Personal.

Plain HTML and CSS with no build step, so it can be hosted on GitHub Pages, Netlify or Vercel as is.

## Editing content

- Each page is its own HTML file at the root; all pages share `assets/styles.css`.
- Anything still marked `class="ph"` is placeholder copy and shows a dashed underline. Replace it with real details, then delete the `.ph` rule in `assets/styles.css`.
- The TEDx photo is loaded from astventures.in. To host it here instead, add it as `assets/tedx.jpg` and update the `img` paths.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
