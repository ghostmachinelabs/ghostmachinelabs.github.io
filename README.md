# Ghost Machine Labs — developer website

Static site for the Google Play developer account (`ghostmachinelabs@gmail.com`).

- `index.html` — landing page (quirky, discloses AI-assisted development)
- `privacy.html` — privacy policy covering all Ghost Machine Labs apps

## Deploying to GitHub Pages (free, no build step)

1. Create a GitHub account (or org) named `ghostmachinelabs` — keeps branding
   separate from the personal Tre4200 account. An org owned by Tre4200 works too.
2. Create a **public** repo named exactly `ghostmachinelabs.github.io`.
3. Push these files to the repo root (`main` branch).
4. Repo → Settings → Pages → confirm "Deploy from a branch", `main`, `/ (root)`.
5. Within a few minutes the site is live at:
   - `https://ghostmachinelabs.github.io` ← give this to Google Play as the website URL
   - `https://ghostmachinelabs.github.io/privacy.html` ← use as the privacy
     policy URL in each app's Play Console listing (App content → Privacy policy)

## Keeping the policy accurate

The policy currently states: no ads, no analytics, no accounts, offline-first,
and opt-in anonymous question ratings (question ID, exam, domain, question
type, vote → Google Apps Script). **If a future app adds ads, analytics,
accounts, or any new data collection, update `privacy.html` and its effective
date BEFORE shipping**, and make the Play Console Data Safety form match.
