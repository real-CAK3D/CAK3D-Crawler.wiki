This page is for the CAK3D team: how the app is built, tested and released.

> CAK3D Crawler is **proprietary software**. Copyright © 2026 CAK3D, all rights reserved. The source code isn't licensed for copying, modifying, hosting or redistribution. See [LICENSE](https://github.com/real-CAK3D/CAK3D-Crawler/blob/main/LICENSE). (Versions up to v1.1.0 were released under the MIT License.)

The whole app is one HTML file, [`src/cak3d-crawler.html`](https://github.com/real-CAK3D/CAK3D-Crawler/blob/main/src/cak3d-crawler.html): markup, styles and script. The rest of the repository builds it into an installable web app and an Android app, and tests it.

## Build and run

Needs [Node.js 22](https://nodejs.org).

```bash
npm ci
npm run build      # draws the icons and writes the web app to www/
npm run serve      # http://localhost:8080
```

Edit `src/cak3d-crawler.html`, run `npm run build` again, and refresh. (`npm run icons` redraws just the icons.)

The build bundles everything the app loads at run time into `www/vendor/` (the Anthropic SDK, the PDF and EPUB readers, and Tesseract for OCR), and writes `config.js` from the environment variables below.

## Tests

The tests open the built app in a real browser with [Playwright](https://playwright.dev) and check the main features, file imports, the store and locks, and accessibility with [axe](https://www.deque.com/axe/).

```bash
npx playwright install chromium   # once
npm run build
npm test
```

They run on desktop Chrome, plus a phone-sized smoke test (Pixel 7). On a failure, Playwright keeps a trace you can open with `npx playwright show-trace`.

## Deploys and releases

| What | When | Workflow |
| --- | --- | --- |
| **Tests** | Every push to a branch other than `main`, and every pull request. Also run first by the two workflows below. | `.github/workflows/test.yml` |
| **GitHub Pages** | Every push to `main`, after the tests pass | `.github/workflows/web.yml` |
| **Android** | Pushing a tag like `v1.2.0`, after the tests pass | `.github/workflows/android.yml` |
| **Vercel** | Vercel's own Git integration, on every push | `vercel.json` |

**Tests gate the deploys:** if they fail, GitHub Pages isn't updated and no Android build is made. Vercel builds on its own and isn't gated by the GitHub tests, so keep `main` green.

### Vercel

`vercel.json` installs with `npm ci`, builds with `npm run build` and serves `www/`, with no caching on `index.html`, `config.js` and the service worker. Import the repository in Vercel; no other settings are needed. Set the environment variables below in the Vercel project too.

### Android

```bash
git tag v1.2.0
git push origin v1.2.0
```

The Android workflow builds the app with [Capacitor](https://capacitorjs.com), signs it, and publishes a GitHub release with:

- `CAK3D-Crawler-v1.2.0.apk` for installing directly (test builds),
- `CAK3D-Crawler-v1.2.0.aab`, the app bundle to upload to **Google Play**,
- a zip of the web app.

It can also be run by hand from the Actions tab (the files are attached to the run instead of a release).

To build on your own computer you need JDK 21 and the Android SDK (Android Studio installs both):

```bash
npm run build
npx cap add android
npx @capacitor/assets generate --android
npx cap sync android
npx cap open android        # build and run from Android Studio
```

## Environment variables

Set these as repository variables (GitHub → Settings → Secrets and variables → Actions → *Variables*) and pass them to `npm run build`, and in Vercel's project settings. Everything here ends up in the public `config.js`, so **never put a key in them**.

| Variable | What it does |
| --- | --- |
| `CRAWLER_AI_PROVIDER` | Default AI for summaries and answers: `anthropic` or `openai` (any OpenAI-compatible service). Empty means none. |
| `CRAWLER_AI_BASE_URL` | Address of the key-holding proxy in `proxy/` (see [[Use Your Own AI]]) |
| `CRAWLER_AI_MODEL` | Model name, for example `claude-opus-5-5` |
| `CRAWLER_LOCK_PAID` | Set to `1` to switch the paid-pack locks on. Without it, every pack stays unlocked (development). Turn it on for the Play release and the public website. |
| `CRAWLER_PLAY_URL` | The Google Play listing. The website's store links to it with **Get the Android app**. |

The workflows pass all five as repository variables (Settings → Secrets and variables → Actions → Variables). For Vercel, add `CRAWLER_LOCK_PAID` and `CRAWLER_PLAY_URL` as environment variables in the Vercel project.

## Signing secrets

The Android upload key lives in two repository secrets:

| Secret | What it is |
| --- | --- |
| `ANDROID_KEYSTORE_B64` | The `release.p12` keystore, base64-encoded |
| `ANDROID_KEYSTORE_PASSWORD` | Its password |

Use the **same key for every release**: Android only installs updates signed with the same key, and Google Play expects the same upload key. Keep `release.p12` and the password backed up somewhere safe and never commit them. Without these secrets, the workflow builds a debug-signed APK and no `.aab`.

## Paid packs

The packs are listed in one place, `PACKS` in `src/cak3d-crawler.html`. Their ids (`pack_spiders`, `pack_looks`, `pack_colors`, `pack_seasons`, `pack_themes`, `pack_babies`, `pack_all`) must match the in-app products in the Play Console. Purchases go through Google Play Billing with `cordova-plugin-purchase`. See [[Customizing]] for what each pack contains.

## The claude.ai version

The same file also runs as a Claude artifact. There it uses the viewer's Claude account for summaries and answers, saves the library to their account, supports live **Work together** sharing, and can't load web pages by link (claude.ai pages can't reach other sites). The privacy policy link only shows in the web and Android builds.

## Repository layout

| Path | What it is |
| --- | --- |
| `src/cak3d-crawler.html` | The whole app: one HTML file with its styles and script |
| `scripts/build-web.mjs` | Builds `www/`: icons, OCR and PDF readers, the Anthropic SDK, `config.js` |
| `scripts/make-icons.mjs` | Draws the app icon and splash screen (no image tools needed) |
| `scripts/android-config.mjs` | Sets the Android version and signing during CI |
| `tests/` | Playwright browser tests, including axe accessibility checks |
| `web/` | Web app manifest, offline service worker and privacy policy (`privacy.html`) |
| `proxy/` | Optional Cloudflare Worker that holds an AI key for a deployment |
| `vercel.json` | Vercel build settings |
| `.github/workflows/` | `test.yml`, `web.yml` (GitHub Pages) and `android.yml` (APK and app bundle) |

## The store's products

Every paid item, preset and bundle is listed in one place: the `#storeCatalog` JSON block in `src/cak3d-crawler.html`. Change prices or add items there. Then run:

```bash
npm run play-products
```

That writes `play-products.csv` for the Play Console (**Monetize → Products → In-app products → Import**). Product ids in the app and in Play always match. Prices are in US dollars, and Play fills in other countries' prices. Check the import against the template the Play Console offers, because Google changes that format from time to time.
