# benbeaver.net

Personal homepage and Brand & Web Palette Lab for **Benjamin Anthony Beaver II**.

## Files

- `index.html` — Personal homepage (`benbeaver.net`) with About, Projects, Notes, Contact, and a sticky 7-theme palette switcher.
- `palette-lab.html` — Interactive 60-30-10 Brand & Web Color Palette Tester with WCAG AA (4.5:1+) token previews, UI component checks, click-to-copy swatches, and `:root` CSS export.

## Architecture

- **Static HTML**: No build step or backend server required.
- **Styling**: [Tailwind CSS Play CDN](https://cdn.tailwindcss.com) for layout/spacing/typography, paired with inline CSS custom properties (`[data-theme="..."]`) for color tokens.
- **Theme Persistence**: Selected theme is saved in `localStorage` under `benbeaver-theme` so it carries across `index.html` and `palette-lab.html`.

## Hosting & DNS Setup

- **Origin**: Google Cloud Storage bucket `gs://www.benbeaver.net` (GCP project: `project-abcc9f13-931c-43b5-a5d`).
- **CDN / HTTPS / Redirects**: Cloudflare (Free plan)
  - `CNAME` `www` → `c.storage.googleapis.com` (**Proxied**)
  - `A` `@` (`benbeaver.net`) → `192.0.2.1` (**Proxied**, placeholder IP for apex redirect)
  - **SSL/TLS**: `Flexible` + **Always Use HTTPS** enabled
  - **Redirect Rule**: `benbeaver.net` → `https://www.benbeaver.net` (301)

## Deploying Updates

Upload updated HTML files to Cloud Storage with `no-cache` headers so changes appear immediately:

```bash
cd /Users/sentinel/coding/benbeaver-net
gcloud storage cp index.html palette-lab.html gs://www.benbeaver.net/ --cache-control="no-cache, max-age=0"
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full systems and sites diagram.
