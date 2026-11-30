# gamefold-web

Marketing and legal site for [GameFold](https://gamefold.app) — the Letterboxd for video games.

Static site served via GitHub Pages at `gamefold.app`.

## Pages

- `/` — Landing
- `/privacy.html` — Privacy Policy (GDPR / LOPDGDD / COPPA aligned)
- `/terms.html` — Terms of Service
- `/delete-account.html` — Public account deletion instructions (required by Google Play)
- `/support.html` — Support & FAQ
- `/404.html` — Not-found page

## Android App Links

`/.well-known/assetlinks.json` lets Android open the GameFold app (`com.gamefold.app`) for links to `https://gamefold.app/auth/confirm/…` instead of the browser ([GameFold#183](https://github.com/GameFold/GameFold/issues/183)). It lists the SHA-256 fingerprint of every certificate that signs the app:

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
