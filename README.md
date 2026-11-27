# JobFit site (privacy policy + home page)

Static pages to host the **privacy policy on a domain you can verify** — required by the Google
OAuth consent screen for Production (see `docs/OAUTH.md` in the main JobFit repo).

- `index.html` — home page (also the Search Console property homepage).
- `privacy.html` — the privacy policy.

## Deploy on GitHub Pages (free)

Free GitHub Pages needs a **public** repo, so use a small separate one (keep the extension repo
private):

```bash
# create an empty public repo named e.g. jobfit-site on GitHub, then:
cd site
git init
git add .
git commit -m "JobFit site"
git branch -M main
git remote add origin git@github.com:tyc/jobfit-site.git
git push -u origin main
```

Then repo **Settings → Pages → Deploy from a branch → `main` / root**. The site is at:

```
https://tyc.github.io/jobfit-site/
https://tyc.github.io/jobfit-site/privacy.html
```

## Verify for Google (Search Console)

1. <https://search.google.com/search-console> → **Add property → URL prefix** →
   `https://tyc.github.io/jobfit-site/`.
2. Choose the **HTML tag** method, copy the `<meta name="google-site-verification" …>` tag.
3. Paste it into the `<head>` of `index.html` (there's a commented placeholder), commit, push.
4. Back in Search Console, click **Verify**.

## Then, in Google Cloud (OAuth consent screen → Production)

- **Application home page**: `https://tyc.github.io/jobfit-site/`
- **Privacy policy link**: `https://tyc.github.io/jobfit-site/privacy.html`
- **Authorized domains**: `tyc.github.io`

## Support email

`tehn.yit.chin@gmail.com` — already set in `index.html`, `privacy.html`, `docs/PRIVACY.md` and
`docs/privacy.html`. Keep them in sync, and use the same address for the Chrome Web Store
listing's support field.
