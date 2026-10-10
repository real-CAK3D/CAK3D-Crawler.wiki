## Sources

Open **Source** and choose what to crawl.

| Source | How | Notes |
| --- | --- | --- |
| Sample | Sample: Spider article | A short article about spiders. Its keywords link to Wikipedia. |
| Your text | My own text | Paste text, or open a file (below). Up to about 600,000 characters per source (a long novel). |
| Books and documents | My own text → *Or open a file* | **PDF**, **EPUB**, `.txt` and `.md`. PDFs keep their **page numbers** for citations; EPUBs keep their chapters. Title, author and year are filled in from the file when it has them. |
| A web page | A web page | Wikipedia loads directly. Other sites are read through the free [r.jina.ai](https://jina.ai/reader) reader service. |
| Search the web | Search the web | Type a search, tick the results you want, and each one is crawled as a source. Results come from Wikipedia and DuckDuckGo. |

Web pages and web search work in the web and Android versions. Inside claude.ai the page can't reach other websites; paste the text instead.

> A PDF made of scanned pages has no text to read. Use one whose text you can select, or run it through OCR first.

### Follow links like a real crawler

With **A web page**, slide **Also crawl the pages it links to** (0 to 8). The spider reads the page, ranks its links by how relevant they look (same site first, words that matter on the page, no menus or sign-in links), and crawls those pages too. For Wikipedia it picks the linked articles mentioned most often in the page.

### Several sources in one crawl

Fill in a source and press **Add as another source**, then add more: any mix of pasted text, files, web pages and search results. **Load and crawl** crawls them all together.

- Every citation says which source a passage came from.
- The [[Web View]] shows **Where sources agree**: keywords that come up in more than one source. Keyword chips show how many sources mention them.
- The sources are listed in **Find → Sources** with ready-made references.

### Languages

The crawler detects the language automatically, or you can choose it under **Language**: English, Spanish, French, German, Italian, Portuguese or Dutch. It uses that language's common-word list so keywords are real words, not *de*, *la* or *und*. Accented letters work everywhere: keywords, search, focus and citations.

**Keywords to pick out** (15 to 120) controls how many keywords the crawler looks for. More keywords means a bigger web and finer topics.

Your last crawl is remembered on this device, so it's still there the next time you open the app.

## Find and contents

Press **Find** (or `/`).

- **Search:** every matching sentence, with where it is (source, chapter, page) and a highlight on the page itself. Accents don't matter: `arana` finds `araña`. Each result can be shown in the text, cited or noted.
- **Contents:** every chapter and heading, with page numbers for PDFs. **Go to page** jumps straight to a page. (Shortcut: `C`.)
- **Sources:** each source with its reference in your citation style, and **Copy bibliography**.

## Research focus

Type a topic in **Focus** (for example `silk` or `Ahab revenge`). The spider then only crawls keywords that appear near those words. Everything else fades.

With **prey** turned on (Settings → Research), the best matches show up as small flies. The spider hunts them first and wraps them in silk.

**Stop after** (Settings → Research) ends the crawl once it has collected that many keywords. Combined with a focus, it gathers just what you need.

### It learns what you're interested in

Keywords you open, pick for a sac, write notes on, search for or ask about count as your interests. Next time, in any text, the spider crawls those first and says so in the log (*LIKE*). Turn it off, or make it forget, in **Settings → Research**.

## Steering the spider

- **Click any text** to send the spider there.
- **Click a keyword** for its card: crawl it now, open it in the [[Web View]], pick it for a sac, or add a note.
- **Select a few words** and choose **Add as a keyword** to add your own. They go in the *My highlights* topic and get crawled next.
- **Follow** keeps the page scrolling with the spider. Scrolling yourself turns it off.

Long texts: when the next keyword is far away, the spider zips down a silk line instead of walking.

## Keyboard shortcuts

| Key | Does |
| --- | --- |
| Space | Pause or resume |
| W | Open or close the web view |
| A | Ask the text a question |
| / | Search inside the text |
| C | Contents: chapters, pages and sources |
| F | Follow on or off |
| L | Open the library |
| T | Light, dark or automatic theme |
| R | Restart the crawl |
| ? | Tips and shortcuts |
| Esc | Close whatever is open, and stop reading aloud |

Next: [[Egg Sacs]]
