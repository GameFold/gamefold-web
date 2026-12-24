# gamefold-web

Marketing and legal site for [GameFold](https://gamefold.app) — the Letterboxd for video games.

Static site served via GitHub Pages at `gamefold.app`.

## Pages

- `/` — Landing
- `/privacy.html` — Privacy Policy (Ecuador's LOPDP, with the GDPR for users in the EU)
- `/terms.html` — Terms of Service
- `/es/privacy.html`, `/es/terms.html` — Spanish versions of the two above, linked both ways
- `/delete-account.html` — Public account deletion instructions (required by Google Play)
- `/es/delete-account.html` — Spanish version of the deletion page, linked both ways
- `/support.html` — Support & FAQ
- `/export-format.html`, `/es/export-format.html` — What the files of the app's Export your data carry, column by column ([GameFold#1142](https://github.com/GameFold/GameFold/issues/1142)). The app links here; it is the public copy of `docs/DATA_EXPORT.md` in the app repo, and the three change together.
- `/auth/confirm/` — Sign-up email confirmation (EN/ES). The app's confirmation email links here with a one-time `token_hash`; the page verifies it with Supabase when the user taps the button. Not indexed. See [GameFold#164](https://github.com/GameFold/GameFold/issues/164) and the "Auth emails" section of `docs/SECURITY.md` in the app repo.
- `/auth/reset-password/` — Password recovery (EN/ES). The app's recovery email links here with a one-time `token_hash`; with GameFold installed, the app opens instead ([GameFold#1246](https://github.com/GameFold/GameFold/issues/1246)). Without it, this page says to open the link on the phone that has the app and leads to Google Play. On Android, when the browser kept a link with a token, its main button is "Open in GameFold": an `intent://` link with the app's package fixed, never `gamefold://`, which any app can declare ([GameFold#1474](https://github.com/GameFold/GameFold/issues/1474)). It never verifies the token and sets no password, and it drops the token from the address bar. Not indexed.
- `/404.html` — Not-found page. It is also the page for links shared from the app, `/profile/<id>`, `/review/<id>` and `/list/<id>` ([GameFold#1128](https://github.com/GameFold/GameFold/issues/1128)): GitHub Pages serves it for those paths, and its script shows what the link is with a button to Google Play (EN/ES). It reads no data about the profile, review or list, so nothing private can show.

The legal pages mirror the in-app text in `src/constants/legalContent.ts` (GameFold repo), in English and Spanish. Change both languages, in the app and here, together. The deletion page has no in-app copy, but its two languages change together too (GameFold#829).

## Android App Links

`/.well-known/assetlinks.json` lets Android open the GameFold app (`com.gamefold.app`) for links to `https://gamefold.app/auth/confirm/…` ([GameFold#183](https://github.com/GameFold/GameFold/issues/183)), to `https://gamefold.app/auth/reset-password/…` ([GameFold#1246](https://github.com/GameFold/GameFold/issues/1246)) and to shared profiles, reviews and lists ([GameFold#1128](https://github.com/GameFold/GameFold/issues/1128)) instead of the browser. It lists the SHA-256 fingerprint of every certificate that signs the app:

- Play app signing (Play Console → App integrity → App signing): the builds installed from Play.
- The EAS upload key: builds installed straight from EAS.

A new signing key needs its fingerprint added here, or that build opens the browser. Android checks the file when the app is installed or updated; it must be served over HTTPS, with no redirect, as `application/json` (GitHub Pages does this; `.nojekyll` keeps the `.well-known` folder published). Check on a phone with `adb shell pm get-app-links com.gamefold.app`.

## iOS Universal Links and saved passwords

`/.well-known/apple-app-site-association` (no extension) is the iPhone's version of `assetlinks.json` ([GameFold#1046](https://github.com/GameFold/GameFold/issues/1046)). It names the iOS app as `BX6U65964N.app.gamefold`: the Apple team id, then the bundle id `app.gamefold`. Both are public; they ship in every build. It does two things:

- `applinks`: the same links Android opens in the app open it on an iPhone. Each pattern is the app's Android `pathPrefix` (`intentFilters` in the app repo's `app.config.js`) followed by `*`, so the two platforms stay on the same paths. Add a path in both places, or one platform opens the web page.
- `webcredentials`: iOS can save the password of a GameFold account, and suggest a strong one on sign-up, under `gamefold.app`.

Apple asks for HTTPS with a valid certificate and no redirect. GitHub Pages serves a file with no extension as `application/octet-stream`; Apple's docs don't ask for a content type. iPhones don't read the file from here: Apple's CDN fetches it within a day of a change and phones check it about once a week. See what Apple has with `curl https://app-site-association.cdn-apple.com/a/v1/gamefold.app`.

## Email logo

`/assets/email/logo.png` is the logo the app's auth emails load (sign-up confirmation, password recovery and the account-deletion code; [GameFold#1310](https://github.com/GameFold/GameFold/issues/1310)). It is the F of the app icon alone on a transparent background, 120×120 (three times the 40 px the emails show it at) and about 6 KB.

- **Don't point the emails at `/assets/icon.png`.** That one is 1024×1024 (363 KB) and opaque: Gmail's dark mode puts it on a white square.
- Made from `assets/images/adaptive-icon.png` in the app repo: cropped to the F with a 12 % margin, resized to 120 px and saved as a 256-colour PNG that keeps the soft edges' transparency.
- Changing it changes every email already sent, as well as new ones. Check it in Gmail for Android, light and dark, as `docs/SECURITY.md` ("How the emails look") in the app repo describes.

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

