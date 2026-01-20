# netvia.ca (static rebuild)

Static HTML/CSS rebuild of **netvia.ca** for **NSA NetMedia Inc.** (Home / About / Solutions / Tools / Contact).

## Project Layout

- `index.html`: Home page
- `about.html`: About page
- `solutions.html`: Solutions page
- `tools.html`: Tools page
- `contact.html`: Contact page (static form)
- `styles.css`: Shared styles and theme
- `*-source.html` + `*.json`: Wix/source extraction artifacts (optional, not used by the site)

## Run Locally

- Open `index.html` in a browser
- Optional local server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Contact Form

The form is static only (no backend). Hook it to a service if you want submissions.

## Styling

Single stylesheet in `styles.css` with a dark theme, purple gradients, and IBM Plex fonts.

## Deploy

Upload the HTML/CSS files to any static host (Netlify, Vercel, Cloudflare Pages, etc.).
