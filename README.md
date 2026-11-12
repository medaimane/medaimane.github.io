# Aimane Skhairi

Personal website for Mohamed Aimane Skhairi, Senior Software Engineer focused on mobile product engineering.

## Local preview

This is a static site with no build step or dependency installation. Serve the repository root with any local HTTP server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Content updates

Edit `src/data.js` to update the proof points, capabilities, principles, engagements, contact details, social profiles, or selected projects. Client work lives in `projects` and open-source work in `openSource`; each entry needs `category`, `title`, `description`, `technologies`, plus optional `detail` (the evidence line, e.g. hours and rating) and `url` (renders a "View project" link). When both arrays are non-empty the "case studies are being prepared" note hides automatically. The contact CTA opens a direct email link (`site.email`), with the LinkedIn profile offered as a secondary option in the same section.

## Cloudflare Pages deployment

The production entry point is `index.html` in the repository root. Deploy this repository with Cloudflare Pages using these settings:

- Production branch: `main`
- Build command: none
- Build output directory: `.` (the repository root)
- Root directory: `/`

This is a zero-build static site. It has no dependency installation, package manager, or generated output directory. The repository was renamed from `medaimane.github.io` to `medaimane.com`; canonical URLs, social metadata, structured data, the robots sitemap reference, and sitemap use `https://medaimane.com`.

Cloudflare Pages serves `404.html` for unknown paths and applies the response headers in `_headers`. Configure `medaimane.com` as a custom domain on the Pages project and point its DNS to that project.

## Visual assets

The hero uses an original CSS illustration rather than a stock or generated portrait. Replace it with an approved portrait by editing the `.hero-art` element in `index.html`; preserve the mobile text-first order and add meaningful alt text. `og-image.svg` and `favicon.svg` are editable, source-native brand assets.

`og-image.png` (1200×630), `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png` and `favicon-32.png` are raster exports of those two SVGs. Social platforms do not render SVG in link previews, so `og:image` must point at the PNG. To regenerate an export, open the source SVG in a browser at the target size and capture it at 1× — no build tooling is required.

## Typography

Headings use **Fraunces** (SIL Open Font License), self-hosted as a variable woff2 at `fonts/fraunces-latin-var.woff2` — latin subset, ~70 KB, preloaded in the document head. Body copy stays on the system sans stack, so only the display face costs a request. `--serif` in `styles.css` controls headings; `--display` still drives the wordmark and the text inside the hero illustration.

Because the OG card is set in Fraunces, opening `og-image.svg` on its own falls back to Georgia. Regenerate `og-image.png` through the site (or any page with the webfont loaded) so the card matches.

`404.html` is the custom not-found page and is intentionally excluded from the sitemap.

