## Coming in v1.16

- **Keywords with context:** each keyword shows its topic, its sentences and the paragraph around each one.
- **From the web:** a Wikipedia summary or Wiktionary definition for each keyword, its picture in the Media tab, summaries on flashcards and in the study guide, and related reading for each topic. There's a setting to choose when lookups happen, or turn them off.
- **Cleaner keywords:** no phrases that start or end with a common verb.
- **Android Back button, opt-in error reports and battery saving** (from v1.15.1).

## Coming in v1.15

- **Share to Arachnotes:** Arachnotes appears in Android's Share and *Open with* menus for links, text, PDFs, books, Office files, photos and code, and the spider starts crawling it straight away. The installed web app accepts shared links and text.
- **A free AI with no key:** Settings → Research → Your AI → *On this device*. A small open model downloads once and then runs on the device, offline, with nothing sent anywhere. Browsers with a built-in AI use that instead.
- **A first-run walkthrough** that highlights each part of the screen, with Next, Back and Skip, and can be replayed from Help.

## Done in v1.14

- **The guide:** the app opens on an in-depth page about Arachnotes and crawls it. It has eight moving examples and **Try it** buttons that crawl the Wikipedia article "Orb-weaver spider", Jean-Henri Fabre's *The Life of the Spider* on Project Gutenberg, a web search for "spider silk", the Express web framework from GitHub in the code reader, and the built-in code example.
- **When the app opens** (Settings → Research): where you left off (with the crawl's progress), the guide, or a blank page with buttons to open text, search, the guide or the library.
- **Many more file types:** Word, PowerPoint, Excel, OpenDocument, RTF, saved web pages, subtitles, Jupyter notebooks, CSV/TSV, JSON/JSONL, XML/RSS, LaTeX and code files, on top of PDF, EPUB, text and photos. Older Office files, Apple Pages/Keynote/Numbers and HEIC photos get a message saying what to do. The Compare tab takes the same files.
- **The code reader** reads Jupyter notebooks and close relatives (Elixir, PowerShell, Solidity, Zig and others) with the nearest language's rules.
- **A website** at [arachnotes-web.vercel.app](https://arachnotes-web.vercel.app/): the download, a public Issues and Ideas forum where similar posts are tied together on an orb web, the privacy policy and the terms of service. Settings → Help & support and ? → About link to them.
- **The browser version** moved to [arachnotes.vercel.app](https://arachnotes.vercel.app/) and allows 2 uploads per browser. The Android app has no limit.
- **Tests** for all of the above (`start.spec`).

## Done in v1.10 to v1.13

- **A real spider web** in the web view: the main topic at the hub, a sector per topic, a keyword in each cell. Tap a keyword to spin a new web around it.
- **Nest** (the old graph), more spread out: tap to zoom in, drag keywords anywhere and they stay put. A new **Graph** tab with bar charts.
- **Pictures and videos** from crawled pages, sorted into keywords and topics and cited, in a new **Media** tab, keyword notes, egg sacs, the study guide and saved notes.
- **The code reader:** maps and explains code in JavaScript, Python, Java, C#, Go and many more languages, from pasted code, files, a `.zip` or a GitHub link.
- **Settings as a full page** with two rows of tabs; Help & support moved to the **?** at its top right.
- **Every window as a full page** with a Back button, and silk touches: pages drop in on a thread, taps ripple, messages hang down on a thread.
- **Tap a bug to squash it,** and **tap the page** to have the spider come and look.
- **Shortcuts:** **K** opens the code reader, and **Esc** also closes the live stats.
- **Fixes:**
  - one error in a frame can no longer freeze the animation,
  - several cases where the spider got stuck (feeding a fly while busy, helpers catching the last keywords, an interrupted bounce, hunts and pounces ending mid-hop),
  - dragging and panning the Nest on touch screens,
  - background sounds no longer pile up while the app is hidden,
  - the toolbar count no longer shows more crawled than found,
  - pressing Enter in a Settings or Library field no longer closes the page without saving.
- **Tests** that walk through every screen at phone and desktop size, in light and dark, plus tests for the code reader and for pictures and videos.

## Done in v1.9

- **A new name:** CAK3D Crawler is now **Arachnotes**, by CAK3D_Creations (Android package `com.arachnotes.web`)
- **A one-row toolbar** that fits a phone: Spider, Web, Ask, Pages, Settings, Help and Hide
- **Help** with What's what, a Legend, Shortcuts, About, and **Point at anything**
- **Help & support** in Settings: a support ID, Report an issue, Check for updates, and fixes sent to one install without an app update
- **Store:** eight hats and a hat pack, new bored behaviors, four page themes and three presets (93 products)
- **Tests** that check the app works with no internet and no AI, and that the toolbar fits a phone
- **Play release prep:** minified builds, store graphics, and automatic uploads to internal testing

## Done in v1.2

- **Scanned PDFs and photos of pages**, read on your device with OCR, keeping page numbers
- **Crawl a whole site:** up to three levels deep, with a page limit and a site map
- **Zotero (RIS) and BibTeX** export of sources and notes
- **Study sessions:** spaced repetition for the flashcards
- **Work together:** share a crawl so others can add notes and sacs
- **Automated tests** that open the app in a browser on every push, with accessibility checks
- **Accessibility:** a fully keyboard and screen-reader friendly graph, a list view, and a text version of the timeline
- **Bridges between sacs**, new spider kinds, looks and colors, and flies to hunt
- **Paid packs** through Google Play, and a privacy policy

## Done in v1.1

PDF and EPUB books with page numbers, several sources in one crawl, web search and link following, seven languages, APA/MLA/Chicago citations, notes, search and contents, read aloud, shareable web pages, extra spiders, seasons and weather, and a spider that learns your interests.

## To do

Decided on, not started yet.

- **Research projects:** group crawls into a project (like "History essay") with one combined web showing where sources agree, disagree or connect, plus proper citations looked up from DOIs and ISBNs.
- **Exam practice:** practice tests made from the text (multiple choice, fill in the blank, short answer), tracking of weak topics, a daily "5 cards" reminder, a home-screen widget and streaks.
- **Listen mode:** a crawl turned into a short audio walkthrough of its topics, with the text highlighted as it's read.
- **A spider that grows with you (later):** small cosmetic rewards from crawling and studying (a fancier web, new tricks), never putting study features behind a paywall.
- **Gemini Nano on Android:** use the phone's built-in Google model through ML Kit on phones that have it, so the on-device AI needs no download there either.
- **Arachnotes on a PC:** an "Install on PC" button for the web app (it installs from Chrome or Edge and works offline), and a link code in the phone app's Settings that unlocks what you bought on Google Play, checked with Google by the server. Maybe a Microsoft Store listing later. Google Play can't take payments on a PC, so purchases stay on the phone.

## Next

- **Google Play release:** the store listing, the in-app products, and closed testing.
- **Making the repository private** at launch.

Have an idea or found a problem? Post it on the website's [Ideas](https://arachnotes-web.vercel.app/ideas) or [Issues](https://arachnotes-web.vercel.app/issues) forum.

## Parked ideas

Not planned yet, just written down so they don't get lost.

- **Prompt triage mode:** crawl a list of prompts and route each by confidence (idea from a TikTok, not planned yet).
