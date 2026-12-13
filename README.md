# Navan IT Group, showcase

Public marketing site for Navan IT Group's products, served with **GitHub Pages**.
It holds **only** static marketing files. No product source code, no secrets.
Product code stays in its own private repos (`daily-life-helper`, `pii`, `carai`, ...).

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

## Deploy (first time)

```bash
# from this folder
git init -b main
git add .
git commit -m "Navan showcase: Rekabi B2B intro"
gh repo create hamedjahanyan/showcase --public --source . --remote origin --push
# then: Repo > Settings > Pages > Source = "GitHub Actions"
# every push to main redeploys automatically
```

Site URL: `https://hamedjahanyan.github.io/showcase/`

If you would rather have a clean root URL, rename the repo to
`hamedjahanyan.github.io` (then the site is `https://hamedjahanyan.github.io/`).

## Custom domain (optional)

Add a `CNAME` file with your domain (e.g. `studio.example.com`) and point a DNS
`CNAME` record at `hamedjahanyan.github.io`. Update `canonical`, `og:url`, `robots.txt`
and `sitemap.xml` to the new origin.

## Before publishing, change these

- **Contact address**: currently `hello@rekabi-app.ir` (a real, verified inbox).
  Swap to a Navan IT Group mailbox when one exists. Find/replace in `index.html`
  and `rekabi/index.html`.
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

## Copy rules

No em-dashes anywhere in copy. Use periods, semicolons, colons or parentheses.
