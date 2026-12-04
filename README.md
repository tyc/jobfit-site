# JobFit site (privacy policy + home page)

Static pages hosted at **https://jobfit.powerbank.energy/** — the **privacy policy** on a domain
we control, required by the Google OAuth consent screen in Production (see `docs/OAUTH.md` in the
main JobFit repo).

- `index.html` — home page (also the OAuth application home page).
- `privacy.html` — the privacy policy.
- `CNAME` — `jobfit.powerbank.energy` (GitHub Pages custom domain).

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

Then repo **Settings → Pages → Deploy from a branch → `main` / root**.

## Custom domain `jobfit.powerbank.energy`

- **Repo:** `CNAME` contains `jobfit.powerbank.energy`; **Settings → Pages → Custom domain** set to
  the same. GitHub issues a **Let's Encrypt** cert (via the ACME challenge), then tick
  **Enforce HTTPS**.
- **DNS (Namecheap → Advanced DNS):** `CNAME` record, Host `jobfit`, Target `tyc.github.io.`
- Once set, `https://tyc.github.io/jobfit-site/…` **301-redirects** to the custom domain.

## Verify for Google (Search Console)

`powerbank.energy` is verified as a **Domain property** (DNS **TXT** record at the apex — already
present). A Domain property covers all subdomains, so `jobfit.powerbank.energy` is covered; no meta
tag is needed.

> `github.io` is on the Public Suffix List, so a URL-prefix property there is unreliable for
> Google's OAuth ownership check — that's why the site lives on a domain we own.

## Then, in Google Cloud (OAuth consent screen → Production)

- **Application home page**: `https://jobfit.powerbank.energy/`
- **Privacy policy link**: `https://jobfit.powerbank.energy/privacy.html`
- **Authorized domains**: `powerbank.energy`

## Support email

`support@powerbank.energy` — a domain redirect to the owner's inbox (set up at the registrar).
Already set in `index.html`, `guide.html`, `pricing.html`, `privacy.html`, `docs/PRIVACY.md` and
`docs/privacy.html`. Keep them in sync, and use the same address for the Chrome Web Store
listing's support field and the Polar support email.
