# stratotechnology.com

Marketing site for **Strato Technology**: DevOps-as-a-Service, platform engineering,
AWS / Kubernetes architecture and AI / agentic readiness consulting.

Plain static HTML, CSS and a little vanilla JS. No build step, no framework, no dependencies.

```
index.html              single-page site (all sections)
vercel.json             redirects, clean URLs and headers for Vercel
404.html                not-found page
assets/css/styles.css   all styles (design tokens at the top)
assets/js/main.js       nav, mobile menu, scroll reveals (progressive enhancement)
assets/img/             logo.svg, og.png (social share), apple-touch-icon.png
robots.txt, sitemap.xml
```

## Run locally

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploy

Hosted on **Vercel**, connected to this GitHub repo:

- Every push to `master` deploys to production.
- Every pull request gets its own preview URL.

There is no build step. Vercel serves the repo root as-is, and `vercel.json` holds clean URLs,
redirects from the old site's URLs (`/services`, `/contact`, `/blog/...`), `www` → apex (301)
and cache/security headers. `404.html` is picked up automatically as the not-found page.

## Editing content

- Copy lives directly in `index.html`, one commented `<section>` per block.
- Brand colours and spacing are CSS variables in `:root` at the top of `styles.css`.
- The contact email appears once, in the `#contact` section.
