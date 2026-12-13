# Maintaining the showcase site

Internal notes for whoever edits this repo. The public-facing introduction is
[`README.md`](README.md).

This repo holds **only** static marketing files, served with **GitHub Pages**.
No product source code, no secrets. Product code stays in its own private repos
(`daily-life-helper`, `pii`, `carai`, ...).

## Why a separate public repo

GitHub Pages from a private repo needs GitHub Pro/Team, and a private repo's README
is not visible to outsiders. A dedicated public repo gives a public B2B storefront
for free while the code stays private.

## Structure

```
.
├─ index.html                 Navan IT Group home (product index)
├─ rekabi/index.html          Rekabi B2B intro (the first deep page)
├─ assets/
│  ├─ css/tokens.css          design tokens (warm paper + teal + terracotta)
│  ├─ css/site.css            shared layout / components
│  └─ img/                    logos + product imagery
├─ 404.html · robots.txt · sitemap.xml
└─ .github/workflows/pages.yml  build + deploy to Pages
```

## Deploy

Push to `main`; the workflow deploys automatically. First-time setup only:

```bash
git init -b main
git add .
git commit -m "init"
gh repo create hamedjahanyan/showcase --public --source . --remote origin --push
# Pages must be enabled once with an admin token (the Actions token cannot create it):
gh api --method POST repos/hamedjahanyan/showcase/pages -f build_type=workflow
```

Site URL: `https://hamedjahanyan.github.io/showcase/`

If the first workflow run fails with "Resource not accessible by integration", it
means Pages was not enabled yet. Enable it with the command above, then re-run the
job. Subsequent pushes are clean.

## Custom domain (optional)

Add a `CNAME` file with your domain and point a DNS `CNAME` record at
`hamedjahanyan.github.io`. Update `canonical`, `og:url`, `robots.txt` and
`sitemap.xml` to the new origin.

## Before publishing, change these

- **Contact address**: currently `hamed.jahanyan@gmail.com`. Find/replace in
  `index.html` and `rekabi/index.html` if it changes.
- **Canonical / sitemap / robots URLs**: currently assume
  `https://hamedjahanyan.github.io/showcase/`. Update after the repo name or domain
  is final.

## Adding the next product page

1. Copy `rekabi/index.html` to `<product>/index.html`.
2. Keep the header/footer. Swap the hero, capability, use-case and proof sections.
3. Add a card for it in the root `index.html` product grid.
4. Add `<product>/` to `sitemap.xml`.

## Asset provenance

- `assets/img/rekabi-icon.svg`: the Rekabi "Spark" app mark (teal hanger + terracotta sparkle).
- `assets/img/garment-sweatshirt.png`, `garment-pants.png`: real clean cutouts from the Rekabi pipeline.
- `assets/img/composer-before-after.png`: the composer proof (letterboxed bands vs composed flat-lay).

## Local preview

Browse locally without any build:

```bash
python -m http.server 8123 --bind 127.0.0.1   # then open http://127.0.0.1:8123/
```

To screenshot with Playwright on this machine, drive the system Edge (no browser
download needed): `npx playwright screenshot --channel=msedge --full-page <url> <out.png>`.

## Copy rules

No em-dashes anywhere in copy. Use periods, semicolons, colons or parentheses.
