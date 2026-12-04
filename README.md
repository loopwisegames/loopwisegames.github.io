# Loopwise Games website (GitHub Pages)

Hosts the privacy policy, `app-ads.txt` (needed so AdMob pays for your ads) and a landing page.

## One-time setup (founder)
1. Create a GitHub account if you don't have one, then a **public** repository named exactly
   `<your-username>.github.io` (a *user site*, so files are served from the domain root —
   AdMob requires `app-ads.txt` at the root).
2. Run `./scripts/build-site.sh` — it copies the privacy policy, icon and store art into `site/`.
3. Upload everything inside `site/` (not the folder itself) to that repository.
   Settings ▸ Pages ▸ Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. After you create the app in AdMob: AdMob ▸ Apps ▸ **app-ads.txt** ▸ copy the line and
   replace the placeholder line in `site/app-ads.txt`, then upload again.
5. In Play Console ▸ Store settings ▸ **Website**, enter `https://<your-username>.github.io`
   exactly (AdMob checks the same hostname). Privacy policy URL:
   `https://<your-username>.github.io/privacy.html`.

6. Beta sign-up: replace `BETA_SIGNUP_LINK` in `site/index.html` with your tester Google Group
   or Play closed-test opt-in link. After launch, change the button to the Play Store link.

Optional: a custom domain (~$10/yr) pointed at the same site looks more professional.
