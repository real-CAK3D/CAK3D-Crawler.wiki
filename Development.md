This page is for CAK3D_Creations: how the app is built, tested and released.

> Arachnotes is **proprietary software**. © 2026 CAK3D_Creations. All rights reserved. Arachnotes™ and the Arachnotes spider are trademarks of CAK3D_Creations. The source code isn't licensed for copying, modifying, hosting or redistribution. See [LICENSE](https://github.com/real-CAK3D/CAK3D-Crawler/blob/main/LICENSE). (Versions up to v1.1.0 were released under the MIT License.)

The whole app is one HTML file, [`src/arachnotes.html`](https://github.com/real-CAK3D/CAK3D-Crawler/blob/main/src/arachnotes.html): markup, styles, script and the store catalog. The rest of the repository builds it into an installable web app and an Android app (package `com.arachnotes.web`), and tests it. The website, with the download and the Issues and Ideas forum, is a separate static site in [`site/`](https://github.com/real-CAK3D/CAK3D-Crawler/tree/main/site) (see [The website](#the-website)).

## Build and run

Needs [Node.js 22](https://nodejs.org).

```bash
npm ci
npm run build      # draws the icons and writes the web app to www/
npm run serve      # http://localhost:8080
```

Edit `src/arachnotes.html`, run `npm run build` again, and refresh. (`npm run icons` redraws just the icons.)

`npm run build` minifies and obfuscates the app's code. For a readable build while debugging, run `PLAIN_BUILD=1 npm run build`.

The build bundles everything the app loads at run time into `www/vendor/` (the Anthropic SDK, the PDF and EPUB readers, Tesseract for OCR, and JSZip for the code reader), and writes `config.js`. `config.js` holds the default AI and store settings from the environment variables below, `siteUrl` (the web app, for its `/connect` page), `website` (the website, for the download, Issues, Ideas, Privacy and Terms links), `webUploads` (the browser version's upload limit), `support` (the Supabase URL and publishable key for issue reports and fixes), and `version` (from `package.json`).

## Tests

The tests open the built app in a real browser with [Playwright](https://playwright.dev) and check the main features, file imports, the store and locks, and accessibility with [axe](https://www.deque.com/axe/).

```bash
npx playwright install chromium   # once
npm run build
npm test
```

Some of what they check:

- `offline.spec`: with no internet and no AI, the spider reads a text, finds its keywords and topics, links them, and answers questions with passages.
- `walk.spec`: walks through every screen at phone and desktop size, in light and dark, and fails on page or console errors, sideways scrolling, or buttons pushed off screen.
- `code.spec`: the code reader opens with the example code and explains it, the map drills in, pasted code in several languages, several files and a `.zip` (skipping `node_modules`), a GitHub project, and a phone-sized screen.
- `media.spec`: pictures and videos from an ordinary page are kept, sorted into topics and cited; Wikipedia pictures come with their author and license; they show up in the study guide and saved notes; and the Media tab explains itself when there are none.
- `toolbar.spec`: every toolbar button fits on one row on a phone with no sideways scrolling, the toolbar can be hidden and shown, Help explains whatever you point at, and Settings shows a support ID and a way to report an issue.
- `start.spec`: the app opens on the guide (eight examples, five **Try it** buttons) and crawls all of it; **When the app opens** restores where you left off, opens a blank page that still works, or opens the guide; Word, PowerPoint, Excel, OpenDocument, RTF, web pages, subtitles, notebooks, CSV and JSON open; the code reader reads a notebook and Elixir; Settings links to the website, Issues, Ideas, privacy policy and terms; and, with the upload limit on, two uploads work, the third is stopped, clearing storage or reloading doesn't reset the count, several sources count one each, and the guide's examples are free.
- `guide.spec`, `stats.spec`, `store.spec`, `import.spec` and others cover the study guide, live stats, store, file imports and more.

They run on desktop Chrome, plus a phone-sized smoke test (Pixel 7). On a failure, Playwright keeps a trace you can open with `npx playwright show-trace`.

## Inside the app

A few parts that are shared or easy to miss in `src/arachnotes.html`:

### The silk renderer

`silkPaint(canvas, state, model, now)` draws the orb web used by both the web view's **Web** tab and the code reader's **Map**. The model is a center label and a list of groups (each with a name, a color and a list of items). `silkLayout` places one sector per group and one cell per item, and `silkHit` turns a tap into a cell index (or `-2` for the hub). It draws the spin-in, the sway, dew and anchor threads. To add another web picture, build groups and call `silkPaint`; don't copy the drawing code.

### Pictures and videos

When a web page loads, `mediaFromHtml` (ordinary pages) and `mediaFromMd` (text from the reader service) collect pictures and videos into the source's `media` list: figures with captions, alt text, `<video>`, and YouTube and Vimeo embeds. Icons, logos, tracking pixels and SVG decorations are skipped. For Wikipedia, `wikiMedia` asks the Wikimedia API for each file's author, date and license.

After the crawl finds its keywords, `sortMedia` scores each item against the keywords in its caption (counts most), alt text and nearby text, and gives it up to five keywords and the topic they vote for. `mediaRef` writes its citation in APA, MLA or Chicago. `mediaCard` draws the card used in the Media tab, keyword notes, egg sacs and the study guide. Pictures are loaded from their original site with `referrerpolicy="no-referrer"`; nothing is copied.

### The code reader engine

`CodeParse` is a small on-device engine with no dependencies. `CodeParse.analyze(files)` picks a language from each file's extension (or its `#!` line), tokenizes it (strings, comments and each language's comment style), and finds every function, method, class or type, variable, constant, property and import. It then records every use of each one as a read, a change or a call, and which function it happens inside. That gives each part its `calls`, `calledBy`, `reads`, `writes`, `members` and `uses`, plus event handlers and doc comments for the plain-words explanation.

Languages: JavaScript/TypeScript (including Vue and Svelte files), Python, Ruby, shell, Java, Kotlin, Scala, Groovy, Dart, C/C++, C#, Go, Rust, Swift, PHP, Lua, and `<script>` blocks inside HTML.

`codeLoad` runs the engine and saves the last project in local storage (`cak3d-code`) when it's under about 1.5 MB. Files come from paste, file picks, a `.zip` (read with JSZip, bundled into `www/vendor/`), or GitHub (the trees API, then `raw.githubusercontent.com`; up to 150 files, six at a time). The limits are in `CODE_LIMIT` and the skipped folders in `CODE_SKIP`.

## Deploys and releases

| What | When | Workflow |
| --- | --- | --- |
| **Tests** | Every push to a branch other than `main`, and every pull request. Also run first by the two workflows below. | `.github/workflows/test.yml` |
| **GitHub Pages** | Every push to `main`, after the tests pass | `.github/workflows/web.yml` |
| **Android** | Pushing a tag like `v1.9.0`, after the tests pass | `.github/workflows/android.yml` |
| **Vercel: the web app** | Vercel's own Git integration, on every push | `vercel.json` |
| **Vercel: the website** | Vercel, serving `site/` as it is (no build) | `site/vercel.json` |

**Tests gate the deploys:** if they fail, GitHub Pages isn't updated and no Android build is made. Vercel builds on its own and isn't gated by the GitHub tests, so keep `main` green.

### Vercel

The web app is at [arachnotes.vercel.app](https://arachnotes.vercel.app/). `vercel.json` installs with `npm ci`, builds with `CRAWLER_WEB_UPLOADS=2 npm run build` and serves `www/`, with no caching on `index.html`, `config.js` and the service worker. Import the repository in Vercel; no other settings are needed. Set the environment variables below in the Vercel project too.

The GitHub Pages build (`web.yml`) also sets `CRAWLER_WEB_UPLOADS: 2`.

### The browser version's upload limit

With `CRAWLER_WEB_UPLOADS` set above 0, the browser version lets each browser crawl that many of its own uploads: texts, files, links, web search results, crawl files, weave codes, restored backups, compared texts and code projects (pasted code, files, a `.zip` or a GitHub link). Several sources crawled at once count one each. The guide, its fixed examples (the Orb-weaver spider article, the Gutenberg book, the Express code), the built-in code example and the library don't count. The count is kept in local storage (`an-wu`), IndexedDB (`arachnotes-meta`) and a cookie (`an_wu`), and the highest of the three wins, so clearing one doesn't reset it.

There's no limit in the Android app or on claude.ai, or when the variable is empty or 0 (the default, used for Android and the tests). The logic is `webCap`, `webGate` and `webSpend` in `src/arachnotes.html`; the comment above `const WEBQ` says what counts.

### The website

`site/` is a plain static site: the home page with the download (`#download`), `issues.html`, `ideas.html`, `privacy.html`, `terms.html` and a 404 page, with `assets/site.js`, `assets/site.css` and `assets/forum.js`. `site/vercel.json` turns on clean URLs (`/issues`, `/privacy` and so on), sets security headers, and redirects `/privacy-policy`, `/tos`, `/suggestions` and `/download`. It's at [arachnotes-web.vercel.app](https://arachnotes-web.vercel.app/).

The Issues and Ideas forum keeps posts in the same Supabase project as issue reports, and reads and writes them only through these database functions:

| Function | What it does |
| --- | --- |
| `forum_list` | Lists posts of one kind, sorted, searched and filtered by status |
| `forum_get` | One post with its replies |
| `forum_post` | Adds a post |
| `forum_reply` | Adds a reply |
| `forum_vote` | Votes for a post |
| `forum_flag` | Reports a post or reply |
| `forum_web` | The posts and the links between similar ones, for the orb web view |
| `forum_related` | The posts most like one post ("Tied to this") |

To moderate, change a post's `status` in the `forum_posts` table (`open`, `planned`, `working`, `fixed`, `done`, `declined`, `duplicate`, or `hidden`). Reply by writing in its `dev_note`, or add a row to `forum_replies` with `is_dev` set to true.

### Android

```bash
git tag v1.9.0
git push origin v1.9.0
```

The Android workflow builds the app with [Capacitor](https://capacitorjs.com), signs it, and publishes a GitHub release with:

- `Arachnotes-v1.9.0.apk` for installing directly (test builds),
- `Arachnotes-v1.9.0.aab`, the app bundle to upload to **Google Play**,
- a zip of the web app.

If the optional secret `PLAY_SERVICE_ACCOUNT_JSON` is set, the workflow also uploads the `.aab` to the Play Console's **internal testing** track as a draft. Without it, upload the bundle by hand.

It can also be run by hand from the Actions tab (the files are attached to the run instead of a release).

To build on your own computer you need JDK 21 and the Android SDK (Android Studio installs both):

```bash
npm run build
npx cap add android
npx @capacitor/assets generate --android
npx cap sync android
npx cap open android        # build and run from Android Studio
```

The Play Store graphics (the feature graphic, the 512 px icon and the phone screenshots) are in `store-listing/`.

## Environment variables

Set these as repository variables (GitHub → Settings → Secrets and variables → Actions → *Variables*) and pass them to `npm run build`, and in Vercel's project settings. Everything here ends up in the public `config.js`, so **never put a secret key in them**.

| Variable | What it does |
| --- | --- |
| `CRAWLER_AI_PROVIDER` | Default AI for summaries and answers: `anthropic` or `openai` (any OpenAI-compatible service). Empty means none. |
| `CRAWLER_AI_BASE_URL` | Address of the key-holding proxy in `proxy/` (see [[Use Your Own AI]]) |
| `CRAWLER_AI_MODEL` | Model name, for example `claude-opus-5-5` |
| `CRAWLER_LOCK_PAID` | Set to `1` to switch the store locks on. Without it, every item stays unlocked (development). Turn it on for the Play release and the public website. |
| `CRAWLER_PLAY_URL` | The Google Play listing. The website's store links to it with **Get the Android app**. |
| `CRAWLER_WEB_UPLOADS` | How many of their own uploads each browser can crawl in the browser version (see above). Empty or `0` means no limit. Set to `2` for Vercel and GitHub Pages. |
| `CRAWLER_SITE_URL` | The web app's address, used for its `/connect` page. Defaults to `https://arachnotes.vercel.app/`. |
| `CRAWLER_WEBSITE` | The website's address, used for the download, Issues, Ideas, Privacy and Terms links. Defaults to `https://arachnotes-web.vercel.app/`. |
| `CRAWLER_SUPPORT_URL`, `CRAWLER_SUPPORT_KEY` | Optional. The Supabase project URL and **publishable** key for issue reports and fixes. Built-in defaults are used when they're empty. |

For Vercel, add `CRAWLER_LOCK_PAID` and `CRAWLER_PLAY_URL` as environment variables in the Vercel project.

## Secrets

| Secret | What it is |
| --- | --- |
| `ANDROID_KEYSTORE_B64` | The `release.p12` upload keystore, base64-encoded |
| `ANDROID_KEYSTORE_PASSWORD` | Its password |
| `PLAY_SERVICE_ACCOUNT_JSON` | Optional. A Google Play service account key (JSON) that lets each release upload its bundle to internal testing as a draft |

Use the **same upload key for every release**: Android only installs updates signed with the same key, and Google Play expects the same upload key. Keep `release.p12` and the password backed up somewhere safe and never commit them. Without the keystore secrets, the workflow builds a debug-signed APK and no `.aab`.

## Support and fixes

Each install makes a random support ID like `AN-7K3Q-9XWD-2M4P`. It isn't linked to the person, and a backup or crawl file never copies it. Users see it in Help & support (the **?** at the top right of Settings) and in **? → About**.

**Report an issue** sends the user's message, an optional email, the support ID, the app version and, if they tick the box, their app settings (no texts, notes or API keys) to the Supabase database. Reports can't be read from the app. Reports older than 12 months are deleted automatically.

To fix a problem for one user without an app update, add a row to the `fixes` table with their support ID as `user_id`. The app checks for it when it starts. A row with `user_id` `*` applies to everyone. The `actions` column can contain:

| Key | Effect |
| --- | --- |
| `message` | Shows a short message once |
| `resetSettings` | Resets all settings to the defaults |
| `cfg` | Sets specific settings, for example `{"speed": 1}` |
| `grant` / `revoke` | Gives or removes store items by product id |

**Check for updates** in Help & support uses Google Play's in-app update on Android.

## The claude.ai version

The same file also runs as a Claude artifact. There it uses the viewer's Claude account for summaries and answers, saves the library to their account, supports live **Work together** sharing, and can't load web pages by link (claude.ai pages can't reach other sites). **? → About** links to the website, Issues, Ideas, the privacy policy and the terms.

## Repository layout

| Path | What it is |
| --- | --- |
| `src/arachnotes.html` | The whole app: one HTML file with its styles, script and store catalog |
| `scripts/build-web.mjs` | Builds `www/`: OCR and PDF readers, the Anthropic SDK, `config.js`, code protection |
| `scripts/make-icons.mjs` | Draws the app icon and splash screen (no image tools needed) |
| `scripts/android-config.mjs` | Sets the Android version and signing during CI |
| `scripts/play-products.mjs` | Writes the Play Console product list from the store catalog |
| `tests/` | Playwright browser tests, including axe accessibility checks |
| `web/` | Web app manifest, offline service worker, privacy policy (`privacy.html`) and the `/connect` setup page |
| `site/` | The website: home and download, the Issues and Ideas forum, privacy policy and terms (`site/vercel.json`) |
| `proxy/` | Optional Cloudflare Worker that holds an AI key for a deployment |
| `store-listing/` | Google Play graphics: feature graphic, icon and phone screenshots |
| `vercel.json` | Vercel build settings for the web app |
| `.github/workflows/` | `test.yml`, `web.yml` (GitHub Pages) and `android.yml` (APK, app bundle and the optional Play upload) |

## The store's products

Every paid item, preset and bundle (93 products) is listed in one place: the `#storeCatalog` JSON block in `src/arachnotes.html`. Change prices or add items there. Then run:

```bash
npm run play-products
```

That writes `play-products.csv` for the Play Console (**Monetize → Products → In-app products → Import**). Product ids in the app and in Play must match. Prices are in US dollars, and Play fills in other countries' prices. Check the import against the template the Play Console offers, because Google changes that format from time to time. Purchases go through Google Play Billing with `cordova-plugin-purchase`. See [[Customizing]] for the full price list.
