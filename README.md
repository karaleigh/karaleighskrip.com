# karaleighskrip.com

Personal site for Kara Skrip, Fractional Chief of Staff for female founder-CEOs. Plain HTML and CSS with no build step, ready for GitHub Pages.

## What's here

```
index.html             Homepage
work-experience.html   Full work history
assets/                Photos, the watercolor texture and client logos (white, transparent PNGs)
.nojekyll              Tells GitHub Pages to serve the files as-is
```

## Preview locally

Open `index.html` in a browser, or run a tiny local server from this folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `kara-skrip-site`) and push this folder to it:
   ```
   git init
   git add .
   git commit -m "Refreshed personal site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/kara-skrip-site.git
   git push -u origin main
   ```
2. In the repo, go to **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
3. After a minute or two the site is live at `https://<your-username>.github.io/kara-skrip-site/`.

## Use your own domain (karaleighskrip.com)

1. In **Settings → Pages → Custom domain**, enter `www.karaleighskrip.com` and save. GitHub adds a `CNAME` file to the repo.
2. At your domain registrar, point the domain at GitHub Pages: a `CNAME` record for `www` → `<your-username>.github.io`, and `A` records for the bare domain to GitHub's Pages IP addresses (listed in GitHub's "Managing a custom domain" docs).
3. Once DNS has updated, tick **Enforce HTTPS**.

Do this only when you're ready to switch away from Webflow, since it moves the live domain.

## Design notes

- Fonts (Google Fonts): Bricolage Grotesque for headlines, DM Sans for body text, Caveat Brush for the handwritten accents, Josefin Sans for the spaced small-caps labels.
- Colors: ink `#1E2A36`, deep teal `#1F5673`, necklace-teal highlight `#7CC4B8`, marigold buttons `#F2B84B`, light blue cards `#E3ECF3`, page background `#FBF8F7`.
- On screens 760px wide or narrower, the nav collapses into a ☰ menu (a small script at the bottom of each page), the logos go to two columns, and the tag rows get smaller.
- Kara writes without Oxford commas.
