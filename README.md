# Harman Puri: personal website

A single-page personal branding site: point of view, selected writing, achievements, career journey, speaking, testimonials and contact.

Plain HTML and CSS with no build step, so it can be hosted on GitHub Pages, Netlify or Vercel as is.

## Editing content

- All copy lives in `index.html`.
- Anything still marked `class="ph"` is placeholder copy and shows a dashed underline. Replace it with real details, then delete the `.ph` rule in `assets/styles.css`.
- Add a headshot as `assets/headshot.jpg` and swap the `portrait-fallback` div for `<img src="assets/headshot.jpg" alt="Harman Puri">`.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
