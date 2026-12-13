# Website

The public website lives in `mobile/website/`. It is plain HTML, CSS and one small script, in the
Civic Seva 2.0 design, served at the bare domain `civicseva.tech`. It links to the web app at
`app.civicseva.tech` and the admin console at `admin.civicseva.tech`.

## Pages

| File | Address | What it is |
|---|---|---|
| `index.html` | `/` | The homepage: a phone mockup of the app, a feature grid, civic-sense habits, roles, FAQ and a live stats block |
| `contact.html` | `/contact` | A contact form that posts to the backend's `POST /api/v1/public/contact` |
| `privacy.html` | `/privacy` | The privacy policy Google Play links to |
| `terms.html` | `/terms` | Terms of service |
| `delete-account.html` | `/delete-account` | How to delete an account and what happens to the data, for Google Play |
| `child-safety.html` | `/child-safety` | Child safety standards, how to report, and what happens next, which Google Play requires for the app's category |
| `404.html` | any unknown address | A branded not-found page |
| `robots.txt`, `sitemap.xml` | | For search engines; a new page also goes into `sitemap.xml` |

Every page's footer links to Privacy, Terms, Delete account and Child safety.

## The Terms page

The Terms page says plainly that **Civic Seva is not a government service** and that people
should call 112 in an emergency instead of filing a report. It also covers fair use, the licence
for content people post, and the governing law.

## Assets

- `assets/site.css` and `assets/site.js`: the styles and the small script.
- `assets/logo.svg`: the logo (a pin with a check, a city skyline and a saffron sparkle). The app
  icon, adaptive icon and splash screen are rendered from it.
- `assets/og-image.png`: a 1200x630 share image. Every page carries Open Graph and Twitter card
  tags pointing at it, so shared links show a preview.
- `assets/fonts/`: Inter, self-hosted as Latin-subset WOFF files with its licence.

Nothing loads from another site, so the server's Content Security Policy stays at `'self'`.

## Live stats

The homepage's "Live from the platform" block reads `/api/v1/public/leaderboard`. When that call
fails, the block stays hidden; the site never shows a made-up number.

## Placeholders filled at build time

The HTML holds placeholders that `mobile/Dockerfile.web` replaces when the image is built:

| Placeholder | Filled from |
|---|---|
| `__SITE_DOMAIN__` | The `SITE_DOMAIN` build argument (the bare domain) |
| `__API_URL__` | The API address |
| `__SUPPORT_EMAIL__` | The support address shown on Privacy and Delete account |
| `__PLAY_STORE_URL__` | The `PLAY_STORE_URL` build argument |

The build fails if any placeholder is left, or if `PLAY_STORE_URL` is not a Google Play HTTPS
address.

### Google Play link

The Play badge and the FAQ link to `PLAY_STORE_URL`. Its default is the opt-in page of the app's
Google Play **testing** track, so testers can join before launch. On launch day, setting it to the
public store listing is the only change needed.

## Serving

The `civic-web` image (nginx) serves two sites from one container: the mobile web app on port 8080
and this website on port 8081. The server's reverse proxy sends the bare domain to the website and
the `app.` subdomain to the web app. See [Build and Release](Build-and-Release).

## Preview locally

```bash
python3 -m http.server -d mobile/website
```

Placeholders show as-is in a local preview; that is expected.

---

Details in the repo:
[mobile/website/](https://github.com/manthan161203/civic-frontend/tree/development/mobile/website),
[mobile/Dockerfile.web](https://github.com/manthan161203/civic-frontend/blob/development/mobile/Dockerfile.web),
[mobile/web.nginx.conf](https://github.com/manthan161203/civic-frontend/blob/development/mobile/web.nginx.conf),
[mobile/README.md](https://github.com/manthan161203/civic-frontend/blob/development/mobile/README.md)
