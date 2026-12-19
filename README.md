# implementality.com

Static site for Implementality LLC, served by GitHub Pages from `main` (no build step;
`.nojekyll` turns Jekyll off). `CNAME` sets the custom domain.

- `index.html`: company page
- `protection-planner/privacy.html`: Protection Planner privacy policy (the URL given to Google Play)
- `style.css`: shared styles (light and dark)

DNS is at Namecheap: four A records for `@` (185.199.108–111.153), `www` CNAME to
`implementality.github.io`, and the existing email-forwarding MX and SPF records, which must stay.
Edit a page, commit, push: it's live a minute later.
