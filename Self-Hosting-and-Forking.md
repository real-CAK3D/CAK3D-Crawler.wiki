The whole app is one HTML file, [`src/silk-crawler.html`](https://github.com/real-CAK3D/CAK3D-Crawler/blob/main/src/silk-crawler.html). The rest of the repo builds it into an installable web app and an Android app.

## Run it locally

Needs [Node.js 22](https://nodejs.org).

```bash
git clone https://github.com/real-CAK3D/CAK3D-Crawler.git
cd CAK3D-Crawler
npm ci
npm run icons     # draws the app icons into web/icons and assets/
npm run build     # builds the web app into www/
npm run serve     # http://localhost:8080
```

Edit `src/silk-crawler.html`, run `npm run build` again, and refresh.

## Publish your own copy (GitHub Pages)

1. **Fork** the repo.
2. In your fork: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Push to `main`. The *Web app* workflow builds and deploys to `https://<your-name>.github.io/CAK3D-Crawler/`.

To give your visitors a default AI without exposing a key, see [[Use Your Own AI]] → *Hosting a copy for other people*.

Any static host works too (Netlify, Cloudflare Pages, your own server): upload the contents of `www/` after `npm run build`.

## Android releases

The *Android release* workflow builds the APK with [Capacitor](https://capacitorjs.com) whenever you push a version tag:

```bash
git tag v1.0.1
git push origin v1.0.1
```

It creates a GitHub release with the APK and a zip of the web app. You can also run it by hand from the Actions tab (the files are attached to the run).

### Signing key (forks)

Android updates only install over an existing app when both are signed with the same key. Create one once and store it in your fork's secrets:

```bash
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 10000 -nodes -subj "/CN=My Crawler"
openssl pkcs12 -export -inkey key.pem -in cert.pem -name crawler -out release.p12 -passout pass:CHOOSE_A_PASSWORD
base64 -w0 release.p12 | gh secret set ANDROID_KEYSTORE_B64
printf '%s' 'CHOOSE_A_PASSWORD' | gh secret set ANDROID_KEYSTORE_PASSWORD
```

Keep `release.p12` and the password somewhere safe and **never commit them**. Without these secrets, the workflow builds a debug-signed APK instead.

To make it your own app, change `appId` and `appName` in `capacitor.config.json` and the names in `web/manifest.webmanifest`.

### Building the APK on your own computer

Needs JDK 21 and the Android SDK (Android Studio installs both).

```bash
npm run icons && npm run build
npx cap add android
npx @capacitor/assets generate --android
npx cap sync android
npx cap open android        # build and run from Android Studio
```

## Using the claude.ai version

The same file also runs as a Claude artifact. There it uses the viewer's Claude account for summaries and answers, saves the library to their account, and can't load web pages by link (claude.ai pages can't reach other sites).

## Repository layout

| Path | What it is |
| --- | --- |
| `src/silk-crawler.html` | The app: markup, styles and script in one file |
| `scripts/build-web.mjs` | Builds `www/`: full HTML page, bundled Anthropic SDK, `config.js`, manifest, service worker, icons |
| `scripts/make-icons.mjs` | Draws the icon and splash screen as PNGs, no image tools needed |
| `scripts/android-config.mjs` | Sets the Android version and release signing in CI |
| `web/` | Web app manifest and offline service worker |
| `proxy/` | Optional Cloudflare Worker that holds an AI key for a public deployment |
| `.github/workflows/web.yml` | Deploys the web app on every push to `main` |
| `.github/workflows/android.yml` | Builds the APK and publishes a release on `v*` tags |
