# rudrasunuwar.com.np

Personal portfolio for Rudra Bahadur Sunuwar. Plain HTML, CSS and JS, no build step. Open `index.html` in a browser to preview.

Layout and style were inspired by a minimal portfolio shot on Dribbble (light grey, rounded cards, centred hero). It is not a copy.

## What to fill in

Every placeholder is in square brackets and marked with a `TODO` comment in `index.html`.

- [ ] Email address (top bar text, Copy button `data-email`, and the "Email me" `mailto:` link)
- [ ] CV: add `assets/cv.pdf`
- [ ] LinkedIn and Instagram URLs (GitHub is already linked). Remove any you don't use.
- [ ] Photo: replace `assets/avatar.svg` with a square photo and update the `src`
- [ ] Headline in the hero
- [ ] Tools strip: six tools you actually use, or delete the section
- [ ] "What I do" line and the four areas
- [ ] Projects: name, one-line description, year, link, and a screenshot in `assets/`
- [ ] WhatsApp number in `https://wa.me/<number>` (international format, no + or spaces), or delete the button
- [ ] Meta description in `<head>`

## Deploying to rudrasunuwar.com.np

`CNAME` is set for GitHub Pages. To use it:

1. Repo Settings → Pages → deploy from your default branch, root folder.
2. At your DNS provider for the `.com.np` domain, add A records for `@` pointing to
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and a CNAME record for `www` pointing to `rudra2056.github.io`.
3. Back in Pages settings, tick "Enforce HTTPS" once the certificate is issued.

If you host somewhere else (Netlify, Vercel, cPanel), delete `CNAME` and upload the files as they are.
