# rudrasunuwar.com.np

Personal portfolio for Rudra Bahadur Sunuwar. Plain HTML, CSS and JS, no build step. Open `index.html` in a browser to preview.

Layout and style were inspired by a minimal portfolio shot on Dribbble (light grey, rounded cards, centred hero). It is not a copy.

## Still to do

Content comes from the CV in `assets/`. These are still missing:

- [ ] Photo: replace `assets/avatar.svg` with a square photo and update the `src` in `index.html`
- [ ] Project links: each project card needs a GitHub repo or demo link (see the TODO in `index.html`)
- [ ] Project screenshots, if you have them (optional; the cards work without them)
- [ ] Project years: the CV doesn't give them, so the cards say Academic or Personal instead

## Deploying to rudrasunuwar.com.np

`CNAME` is set for GitHub Pages. To use it:

1. Repo Settings → Pages → Source: **GitHub Actions**. The workflow in `.github/workflows/deploy.yml` deploys on every push to `main`.
2. At your DNS provider for the `.com.np` domain, add A records for `@` pointing to
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and a CNAME record for `www` pointing to `rudra2056.github.io`.
3. Back in Pages settings, tick "Enforce HTTPS" once the certificate is issued.

If you host somewhere else (Netlify, Vercel, cPanel), delete `CNAME` and upload the files as they are.
