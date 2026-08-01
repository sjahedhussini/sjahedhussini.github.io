# hussini.me

Personal site — a single self-contained `index.html` (HTML + CSS + a little JS, no build step).
Hosted on GitHub Pages at [hussini.me](https://hussini.me).

## Structure

```
.
├── index.html   # the entire site
├── resume.pdf   # linked by the Résumé button (add this)
├── CNAME        # custom domain: hussini.me
└── README.md
```

## Edit

Everything to personalize is in `index.html`, marked with `EDIT ME` comments
or the placeholder text `YOUR-USERNAME`:

- name, GitHub username, LinkedIn handle, email
- publications (titles, venues, years, links)
- university name in the Experience section

## Deploy

Push to the `main` branch of the `<username>.github.io` repo. GitHub Pages
serves it automatically. DNS: apex `A` records to GitHub's IPs + a `www`
CNAME to `<username>.github.io`. Existing MX records are left untouched, so
Google Workspace email keeps working.

## Preview locally

Just open `index.html` in a browser, or:

```
python3 -m http.server 8000   # then visit http://localhost:8000
```
