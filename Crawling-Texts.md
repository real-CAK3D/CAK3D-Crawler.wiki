## Sources

Open **Pages → Open text, a file or a link** and choose what to crawl.

| Source | How | Notes |
| --- | --- | --- |
| The guide | The guide: how Arachnotes works | A page about Arachnotes itself, with moving examples and **Try it** buttons. Its keywords link to Wikipedia. See [[Getting Started]]. |
| Your text | My own text | Paste text, or open a file (below). Up to about 600,000 characters per source (a long novel). |
| Files | My own text → *Or open a file* | PDF, EPUB, Word, PowerPoint, Excel, OpenDocument, RTF, saved web pages, subtitles, notebooks, CSV, JSON, XML, LaTeX, code and plain text. See [Files it opens](#files-it-opens). |
| Photos of pages | My own text → *Or open a file* | `.png`, `.jpg` or `.webp`. The text is read on your device with OCR (below). |
| A web page | A web page | Wikipedia loads directly. Other sites are read through the free [r.jina.ai](https://jina.ai/reader) reader service. The spider can also follow its links (below). |
| Search the web | Search the web | Type a search, tick the results you want, and each one is crawled as a source. Results come from Wikipedia and DuckDuckGo. |

Web pages and web search work in the web and Android versions. Inside claude.ai the page can't reach other websites; paste the text instead.

The browser version at [arachnotes.vercel.app](https://arachnotes.vercel.app/) crawls 2 of your own uploads per browser. When you crawl several sources at once, each one counts. The Android app has no limit. See [[FAQ and Troubleshooting]].

### Files it opens

| File | What you get |
| --- | --- |
| **PDF** (`.pdf`) | The text, with **page numbers** kept for citations. Scanned pages are read with OCR (below). |
| **EPUB** (`.epub`) | The book chapter by chapter. |
| **Word** (`.docx`), **OpenDocument text** (`.odt`) | The document's text. |
| **PowerPoint** (`.pptx`), **OpenDocument slides** (`.odp`) | The slides' text, in order. |
| **Excel** (`.xlsx`), **OpenDocument spreadsheet** (`.ods`) | Each row as a sentence. |
| **CSV** and **TSV** (`.csv`, `.tsv`) | Each row as a sentence. |
| **RTF** (`.rtf`) | The text, without the formatting. |
| **A saved web page** (`.html`, `.htm`, `.xhtml`) | The page's main text, without menus, scripts and footers. |
| **Subtitles** (`.srt`, `.vtt`, `.sbv`, `.sub`) | What's said, without the times. |
| **Jupyter notebook** (`.ipynb`) | The notebook's text cells. (For its code, use the [[Code Reader]].) |
| **JSON** (`.json`, `.jsonl`, `.geojson`) | The text values in it. |
| **XML**, **RSS**, **Atom**, **OPML** | The text in it. |
| **LaTeX** (`.tex`, `.latex`) | The text, with the title and author filled in. Commands, math and comments are left out. |
| **Code files** (`.js`, `.py`, `.java` and so on) | The code read as text. For a map of the code, use **Pages → Read code** ([[Code Reader]]). |
| **Plain text** and **Markdown** (`.txt`, `.md` and others) | The text as it is. |
| **Photos of pages** (`.png`, `.jpg`, `.webp`) | The text, read on your device with OCR (below). Open more photos to add more pages. |

Title, author and year are filled in from the file when it has them. Up to about 600,000 characters of a file are crawled.

Some files can't be read, and the app tells you what to do instead:

- **Older Office files** (`.doc`, `.ppt`, `.xls`): save them as `.docx`, `.pptx`, `.xlsx` or PDF and open that.
- **Apple Pages, Keynote and Numbers:** export as PDF or Word and open that.
- **HEIC photos:** take or share the photo as a JPEG and open that.

The **Compare** tab in the [[Web View]] opens the same files, except photos.

### Scanned PDFs and photos of pages

Some PDFs are just pictures of pages, with no text you can select. The crawler notices and reads those pages with **OCR** (text recognition, using Tesseract) right on your device. Photos of pages (`.png`, `.jpg`, `.webp`) are read the same way. Your images are never uploaded.

- Pages read from scans **keep their page numbers**, so citations still say *p. 12*.
- A PDF can mix both kinds of page: pages with real text are read directly, scanned ones with OCR. When it's done, the dialog tells you how many pages were read from scans.
- The first time you read a scan in a language, the app downloads that language's recognition data. After that it's saved.
- Set **Language** before opening the file if the scan isn't in English, so OCR reads it in the right language.
- OCR takes a few seconds per page and works best on clear, straight, well-lit pages.

### Crawl a whole site

With **A web page**, open **Crawl further: follow its links**:

- **Pages to add** (0 to 30): how many linked pages to crawl on top of the first one. 0 crawls just the page.
- **Levels deep** (1 to 3): level 1 is the pages this page links to, level 2 adds the pages those link to, and so on, until the page limit is reached.
- **Stay on the same website:** only follow links to the same site.

The spider ranks links by how relevant they look (words that matter on the page, no menus or sign-in links) and crawls the best ones first. For Wikipedia it picks the linked articles mentioned most often in the page. Each page becomes its own source.

While pages load, **Stop and crawl what's loaded** stops fetching and crawls the pages you already have.

When it's done, the [[Web View]] has a **Site map** tab showing how the pages connect.

### More pages on the same subject

**Pages → Search the web for more pages** (or **More pages** in the spider's menu) searches the web for more on what you're crawling. It uses your focus, or the title and its strongest keywords, and you can change the search words. Tick the results you want. With **Add these pages to what's crawled now** on, they join the current crawl as extra sources, so their keywords, topics and citations mix with what you already have. Turn it off to start a new crawl with just those pages.

### Several sources in one crawl

Fill in a source and press **Add as another source**, then add more: any mix of pasted text, files, scans, web pages and search results. **Load and crawl** crawls them all together.

- Every citation says which source a passage came from.
- The [[Web View]] shows **Where sources agree**: keywords that come up in more than one source. Keyword chips show how many sources mention them.
- The sources are listed in the **Sources** tab of **Ask → Find in the text**, with ready-made references.

### Languages

The crawler detects the language automatically, or you can choose it under **Language**: English, Spanish, French, German, Italian, Portuguese or Dutch. It uses that language's common-word list so keywords are real words, not *de*, *la* or *und*. Accented letters work everywhere: keywords, search, focus and citations.

**Keywords to pick out** (15 to 120) controls how many keywords the crawler looks for. More keywords means a bigger web and finer topics.

Your last crawl is remembered on this device, so it's still there the next time you open the app.

## Find and contents

Open **Ask → Find in the text** (or press `/`).

- **Search:** every matching sentence, with where it is (source, chapter, page) and a highlight on the page itself. Accents don't matter: `arana` finds `araña`. Each result can be shown in the text, cited or noted.
- **Contents:** every chapter and heading, with page numbers for PDFs. **Go to page** jumps straight to a page. (Shortcut: `C`.)
- **Sources:** each source with its reference in your citation style, and **Copy bibliography**. Zotero (RIS) and BibTeX export are in the web view's save options (see [[Research and Citations]]).

## Research focus

Type a topic in **Focus** (for example `silk` or `Ahab revenge`). The spider then only crawls keywords that appear near those words. Everything else fades.

With **prey** turned on (Settings → Research), the best matches show up as small flies. The spider hunts them first and wraps them in silk.

**Stop after** (Settings → Research) ends the crawl once it has collected that many keywords. Combined with a focus, it gathers just what you need.

### It learns what you're interested in

Keywords you open, pick for a sac, write notes on, search for or ask about count as your interests. Next time, in any text, the spider crawls those first and says so in the log (*LIKE*). Turn it off, or make it forget, in **Settings → Research**.

## Steering the spider

- **Click any text** to send the spider there.
- **Click the spider** to see what it's doing. From its menu you can give it a break, feed it a fly, or open the [[Study Guide]], the [[Crawl Stats]] or **More pages**.
- **Double-click a paragraph** to select it, then choose **Study guide for this selection**.
- **Click a keyword** for its card: crawl it now, open it in the [[Web View]], pick it for a sac, or add a note.
- **Select a few words** and choose **Add as a keyword** to add your own. They go in the *My highlights* topic and get crawled next.
- **Spider → Follow the spider** keeps the page scrolling with the spider. Scrolling yourself turns it off.

Long texts: when the next keyword is far away, the spider zips down a silk line instead of walking.

## Keyboard shortcuts

| Key | Does |
| --- | --- |
| Space | Pause or resume the crawl |
| F | Follow the spider, or stop following it |
| R | Restart the crawl |
| W | Open or close the web view |
| A | Ask the text a question |
| / | Search inside the text |
| C | Contents: chapters, pages and sources |
| G | Make a study guide (select a paragraph or more first for a guide to just that part) |
| L | Open the library |
| K | Open the [[Code Reader]] |
| S | Show or hide the live stats (Esc also closes them) |
| T | Switch between light, dark and your device's theme |
| H | Hide or show the toolbar |
| ? | Open Help |
| Esc | Close whatever is open, and stop reading aloud |

The same list is in **? → Shortcuts** in the app. The web, the nest and the flashcards have their own keys; see [[Web View]] and [[Accessibility]].

Next: [[Egg Sacs]]
