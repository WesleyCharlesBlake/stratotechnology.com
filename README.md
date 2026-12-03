# stratotechnology.com

Marketing site for **Strato Technology**: DevOps-as-a-Service, platform engineering,
AWS / Kubernetes architecture and AI / agentic readiness consulting.

Plain static HTML, CSS and a little vanilla JS. No build step, no framework, no dependencies.

```
index.html              single-page site (all sections)
404.html                error page (set as the CloudFront / S3 error document)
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

The live site is served from S3 behind CloudFront. Sync the files and invalidate the cache
(replace the bucket and distribution ID with the real ones):

```bash
aws s3 sync . s3://<bucket> --delete \
  --exclude ".git/*" --exclude ".claude/*" --exclude "README.md" --exclude "LICENSE" --exclude ".gitignore" --exclude "*.DS_Store"
aws cloudfront create-invalidation --distribution-id <DISTRIBUTION_ID> --paths "/*"
```

## Editing content

- Copy lives directly in `index.html`, one commented `<section>` per block.
- Brand colours and spacing are CSS variables in `:root` at the top of `styles.css`.
- The contact email appears once, in the `#contact` section.
