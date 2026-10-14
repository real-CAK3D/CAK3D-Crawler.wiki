## Every answer shows its sources

Anything the app tells you about a text comes with numbered sources:

- **[1], [2]…** in a summary or answer are buttons. Click one to jump to that passage in the text.
- The **Sources** list under it shows each passage and **where it is**: which source (when you crawl several), the chapter or section, and the **page** for PDFs (otherwise the paragraph).
- Each source has **Show in text**, **Listen**, **Copy citation**, **Add note**, and a **link to the original**:
  - **Web pages:** opens the page scrolled to that exact passage (a text fragment link; works in Chrome, Edge and Safari).
  - **PDFs at a web address:** opens the PDF at that page.
  - **The sample:** links to the Wikipedia articles for the keywords in that passage.
  - **Text you pasted:** add *Where it's from* when you open it (Pages → Open text, a file or a link), and it appears with every source (as a link if it's a URL).

The AI is told to answer **only from the numbered passages** and to cite them after every sentence. If the passages don't answer the question, it says so.

## Citation styles

Choose **APA (7th)**, **MLA (9th)** or **Chicago (author-date)** in **Settings → Research**.

- **Copy citation** on any passage copies the quote with an in-text citation, then the full reference, for example:
  > “Many crops depend on honey bees for pollination.” (Lovelace, n.d., p. 2)
  >
  > Lovelace, A. (n.d.). Bees and Pollination.
- The **Sources** tab in **Ask → Find in the text** shows each source's reference with **Copy reference**, and **Copy bibliography** copies them all.
- Every export ends with a bibliography in your style.

## Pictures and videos

Pictures and videos from crawled web pages are cited too (see [[Web View]] for how they're collected). Each citation uses what the app knows:

- **who made it:** the credit on the page, or on Wikipedia the file's author from Wikimedia, or else the page's author or site,
- **when:** the file's date, or the page's year, or *n.d.*,
- **what it is:** its caption or alt text, marked as an image or a video,
- **where it's from:** the page's title, and a link to the picture or video,
- **its license**, when the page or Wikimedia gives one.

For example, in APA:

> Jane Doe. (2019). A garden spider in its orb web [Image]. Orb-weaver spider. https://upload.wikimedia.org/…/garden-spider.jpg License: CC BY-SA 4.0.

The citation follows your style (APA, MLA or Chicago). **Copy citation** under each picture copies it.

## Zotero and BibTeX

Send your sources to a reference manager with **Zotero (RIS)** or **BibTeX**. Both buttons are in the [[Web View]]'s save options, under **Topics & export**.

Each source becomes one entry with its title, author, year, link and the date you opened it, plus:

- its top **keywords** from the crawl,
- your **notes** on its passages and keywords.

To import: in Zotero choose **File → Import** and pick the `.ris` file. For BibTeX, add the `.bib` file to your LaTeX project or open it in your reference manager.

Inside claude.ai the app can't save these files, so it copies them instead. In Zotero choose **File → Import from Clipboard**.

References use what the app knows: the title, plus the author and year you enter when you open it (filled in automatically from PDF and EPUB files when they include them), the site name and address for web pages, and the date you opened them. If you typed a full citation into *Where it's from*, it's used exactly as written.

## Your notes

Write your own notes on any **keyword** (its card, or the web view) or any **passage** (*Add note* next to it, anywhere passages are listed).

- Notes show under the keyword or passage, a ✎ marks keyword chips that have one, and the web view lists them all under **Your notes**.
- They're saved with the crawl on your device and in the library, and included in every export and the shared web page.

## Read aloud

**Read aloud** reads an answer, a sac's summary or key passages, or a keyword's sentences; **Listen** reads a single passage. Press it again (or `Esc`) to stop. Citation numbers are skipped.

Pick a voice and a speed in **Settings → Research**. It uses your device's built-in voices, matched to the text's language. The Android app uses Android's own text-to-speech.

## Ask the text

Open **Ask → Ask a question** (or press `A`) and type a question.

1. The question's key words become your focus, so the spider hunts the relevant keywords.
2. The app ranks the sentences that best match and lists them as sources (chapter and source titles are skipped).
3. With an AI connected, it writes a short answer that cites them. Without one, you get the passages.

Under the answer: **Read aloud** and **Copy answer with sources**. Earlier questions are kept with the crawl and included in exports.

## Summaries

Open an egg sac and choose **Summarize**. The AI reads the sac's keyword tree and up to 24 of the passages that mention its keywords most, then writes 3 to 5 sentences and 3 key points, all cited.

## Which AI?

- **Inside claude.ai:** your Claude account (it asks permission the first time).
- **Web and Android:** whatever you set in Settings → Research → *Your AI*. See [[Use Your Own AI]].
- **No AI:** everything still works, even offline; summaries and answers show the matching passages.

## Library

**Pages → Library** (or `L`) saves the current crawl: all its sources and where they're from, crawled keywords, sacs with their summaries, highlights, notes, questions, and a comparison text if you loaded one. **Open** brings it all back; the spider carries on from where it was.

- Inside claude.ai, the library is private to your account and follows you between devices.
- In the web and Android versions, it's saved on that device. To use it on another device, send a weave code or a backup (below).

## Work together

Open **Pages → Library** and look under **Work together**. First fill in **Your name on notes you send**, so others can see who wrote what.

**Inside claude.ai** (live):

1. Press **Share this crawl**. You get a code.
2. Send the code to the people you want to work with. They paste it into **Got a code? Paste it here** and press **Join**.
3. Everyone can now add notes and sacs. They show up for everyone as they happen, with the name of the person who added them.

**Web and Android: weave codes.** A weave code holds the whole crawl, with its notes, sacs and study progress, as text you can send any way you like.

1. In **Library**, press **Make a weave code**, then **Share it** or **Copy it**.
2. On the other device, or for the other person, paste it into **Open a weave code**.
3. If that crawl is already open there, their notes and sacs are merged in, with their name on them. Otherwise it opens as a new crawl. Save it to the library to keep it.

Very long books make long codes, and some messaging apps cut long messages short, so use a crawl file for those.

**Moving to a new device:** **Back up everything** saves your whole library, settings, study progress and learned interests (not your AI keys) to one file. On the new device, **Restore a backup** brings it all back. Purchases come back from Google Play on their own. A backup or crawl file never copies your support ID, so each device keeps its own.

**Web and Android** (by file):

1. Press **Export crawl file** and send the file to the other person.
2. They open it with **Import or merge a crawl file**, add their notes and sacs, and export their own crawl file.
3. You import theirs with **Import or merge a crawl file**. Their notes and sacs are merged into your crawl, with their name on them.

## Exporting and sharing

| Export | Contains |
| --- | --- |
| **Share as web page** | One self-contained `.html` file anyone can open: the keyword web as a clickable picture, topics and keywords with quotes, egg sacs with summaries and linked sources, your questions and answers, your notes, and the bibliography. Works offline, in light and dark. |
| Outline .md | Topics with keywords and cited quotes, notes, sacs with summaries and sources, questions with answers and sources, passage notes, pictures and videos (each picture shown, with its citation), bibliography |
| Keywords .csv | keyword, topic, sentences, crawled, related keywords, example sentence |
| Flashcards .csv | front (keyword and topic), back (sentence); imports into Anki |
| Zotero (RIS) | every source with its keywords and your notes, for Zotero, Mendeley, EndNote and others |
| BibTeX | the same, as `.bib` entries for LaTeX and reference managers |
| Sac .md | one sac's tree, summary and sources |
| Crawl file | the whole crawl, for [working together](#work-together) |

On Android, exports open the share sheet so you can save to Files or Drive or send them to another app.
