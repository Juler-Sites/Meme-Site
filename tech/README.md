# Julian Robbins Tech Services

Standalone static site for home-based computer, network, and AMX/AV work. It does not depend on memegames.net CSS, nav, or images. Copy this folder anywhere and it still renders.

Pages:

- `index.html` — services, AMX/AV, Western Hills local rate, remote PC prices, contact
- `mail-in.html` — mail-in terms
- `styles.css`, `favicon.svg`, `contact-config.js`

Contact uses the same Google Apps Script forwarder as `/help/`, with a mailto fallback to `julerobb1@gmail.com`.

## What you get if you do nothing extra

Merging this folder into `release/production` deploys with the rest of memegames.net (Firebase hosting). The site will be live at:

**https://memegames.net/tech/**

That is a path on the existing site, not a separate hostname.

## Deploy as its own site

Pick one. The folder is already a complete root.

### GitHub Pages (separate repo)

1. Create a new public repo (for example `jr-tech-services`).
2. Copy the contents of this `tech/` directory to the repo root — not the parent Meme-Site files.
3. GitHub → Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`.
4. Site URL will be `https://<user>.github.io/<repo>/`.
5. Optional custom domain: add a `CNAME` file in the repo root with the hostname (for example `tech.memegames.net`), then point that hostname's DNS CNAME at `<user>.github.io`.

### GitHub Pages from this repo only

GitHub Pages can only publish `root`, `/docs`, or the `gh-pages` branch — not an arbitrary folder named `tech/`. To publish just this site from Meme-Site without putting it at the domain root:

- Copy `tech/` to a `gh-pages` branch root, or
- Add a workflow that publishes `tech/` with `peaceiris/actions-gh-pages` (or the official Pages action) and set the publish directory to `tech`.

Do not point the existing memegames.net GitHub Pages/Firebase root at `tech/` or the streamer homepage will disappear.

### Subdomain on Firebase (same project as memegames.net)

The production workflow deploys hosting target `memesite` from the whole repo. A second target keeps this site on its own hostname.

1. In the Juler-Hosting Firebase config (not in this repo), add a hosting site such as `jr-tech` and a target, for example:

```json
{
  "hosting": [
    {
      "target": "memesite",
      "public": "meme-site"
    },
    {
      "target": "jr-tech",
      "public": "meme-site/tech"
    }
  ]
}
```

2. Attach a custom domain (`tech.memegames.net` or another domain you control) to that second hosting site in the Firebase console.
3. Extend `.github/workflows/main.yml` so production also runs:

```bash
firebase deploy --only hosting:jr-tech --non-interactive
```

Until that second target exists, use the path URL `https://memegames.net/tech/` or GitHub Pages.

### Local preview

```bash
python3 -m http.server 8080 --directory tech
```

Open http://127.0.0.1:8080/

Serving the Meme-Site repo root instead puts it at http://127.0.0.1:8080/tech/

## Copy notes

- Wording is **Harman AMX Academy trained**. Do not claim Harman dealer status.
- No phone number and no street address on this site.
- Remote PC prices match `/help/` ($25 / $40 / $60). AMX is quoted. Western Hills local is $15–$30 flat, quoted up front, no charge if unfixed.
