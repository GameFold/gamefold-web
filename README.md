# gamefold-web

Marketing and legal site for [GameFold](https://gamefold.app) — the Letterboxd for video games.

Static site served via GitHub Pages at `gamefold.app`.

## Pages

- `/` — Landing
- `/privacy.html` — Privacy Policy (Ecuador's LOPDP, with the GDPR for users in the EU and COPPA)
- `/terms.html` — Terms of Service
- `/es/privacy.html`, `/es/terms.html` — Spanish versions of the two above, linked both ways
- `/delete-account.html` — Public account deletion instructions (required by Google Play)
- `/es/delete-account.html` — Spanish version of the deletion page, linked both ways
- `/support.html` — Support & FAQ
- `/export-format.html`, `/es/export-format.html` — What the files of the app's Export your data carry, column by column ([GameFold#1142](https://github.com/GameFold/GameFold/issues/1142)). The app links here; it is the public copy of `docs/DATA_EXPORT.md` in the app repo, and the three change together.
- `/auth/confirm/` — Sign-up email confirmation (EN/ES). The app's confirmation email links here with a one-time `token_hash`; the page verifies it with Supabase when the user taps the button. Not indexed. See [GameFold#164](https://github.com/GameFold/GameFold/issues/164) and the "Auth emails" section of `docs/SECURITY.md` in the app repo.
- `/404.html` — Not-found page. It is also the page for links shared from the app, `/profile/<id>`, `/review/<id>` and `/list/<id>` ([GameFold#1128](https://github.com/GameFold/GameFold/issues/1128)): GitHub Pages serves it for those paths, and its script shows what the link is with a button to Google Play (EN/ES). It reads no data about the profile, review or list, so nothing private can show.

The legal pages mirror the in-app text in `src/constants/legalContent.ts` (GameFold repo), in English and Spanish. Change both languages, in the app and here, together. The deletion page has no in-app copy, but its two languages change together too (GameFold#829).

## Android App Links

`/.well-known/assetlinks.json` lets Android open the GameFold app (`com.gamefold.app`) for links to `https://gamefold.app/auth/confirm/…` ([GameFold#183](https://github.com/GameFold/GameFold/issues/183)) and to shared profiles, reviews and lists ([GameFold#1128](https://github.com/GameFold/GameFold/issues/1128)) instead of the browser. It lists the SHA-256 fingerprint of every certificate that signs the app:

- Play app signing (Play Console → App integrity → App signing): the builds installed from Play.
- The EAS upload key: builds installed straight from EAS.

A new signing key needs its fingerprint added here, or that build opens the browser. Android checks the file when the app is installed or updated; it must be served over HTTPS, with no redirect, as `application/json` (GitHub Pages does this; `.nojekyll` keeps the `.well-known` folder published). Check on a phone with `adb shell pm get-app-links com.gamefold.app`.

## Local preview

No build step. Open `index.html` in a browser, or serve locally:

```bash
npx http-server .
# or
python -m http.server
```

## Deployment

Pushes to `main` are served automatically by GitHub Pages. The `CNAME` file binds the site to `gamefold.app`. See repository Settings → Pages for configuration.

## Contact

- General: hello@gamefold.app
- Privacy: privacy@gamefold.app
- Support: support@gamefold.app

