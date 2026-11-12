# AImane

Personal website for Mohamed Aimane Skhairi, Senior Product Engineer.

## Local preview

The site is plain HTML, CSS, and JavaScript with no build step or dependencies. Serve the repository root with any local HTTP server:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Content updates

Edit `src/data.js` to update the proof points, capabilities, principles, engagements, contact details, and social profiles. The `projects` array is intentionally empty in this release; the Selected Work section displays its in-progress note.

## Cloudflare Pages deployment

The production entry point is `index.html` in the repository root. Configure Cloudflare Pages with:

- Production branch: `main`
- Build command: none
- Build output directory: `.` (the repository root)
- Root directory: `/`

This is a zero-build static site. It has no dependency installation, package manager, or generated output directory. Configure `medaimane.com` as the Pages custom domain. Cloudflare Pages serves `404.html` for unknown paths and applies response headers from `_headers`.

## Assets

The hero artwork is a CSS illustration in `index.html`. `og-image.svg` and `favicon.svg` are editable source assets; the PNG icons and `og-image.png` are their static exports. Social previews use the PNG image.

`404.html` is the custom not-found page and is intentionally excluded from the sitemap.
