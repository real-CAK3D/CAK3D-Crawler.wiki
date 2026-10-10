## Every answer shows its sources

Anything the app tells you about a text comes with numbered sources:

- **[1], [2]…** in a summary or answer are buttons. Click one to jump to that passage in the text.
- The **Sources** list under it shows each passage and **where it is**: which source (when you crawl several), the chapter or section, and the **page** for PDFs (otherwise the paragraph).
- Each source has **Show in text**, **Listen**, **Copy citation**, **Add note**, and a **link to the original**:
  - **Web pages:** opens the page scrolled to that exact passage (a text fragment link; works in Chrome, Edge and Safari).
  - **PDFs at a web address:** opens the PDF at that page.
  - **The sample:** links to the Wikipedia articles for the keywords in that passage.
  - **Text you pasted:** add *Where it's from* in Source, and it appears with every source (as a link if it's a URL).

The AI is told to answer **only from the numbered passages** and to cite them after every sentence. If the passages don't answer the question, it says so.

## Citation styles

Choose **APA (7th)**, **MLA (9th)** or **Chicago (author-date)** in **Settings → Research**.

- **Copy citation** on any passage copies the quote with an in-text citation, then the full reference, for example:
  > “Many crops depend on honey bees for pollination.” (Lovelace, n.d., p. 2)
  >
  > Lovelace, A. (n.d.). Bees and Pollination.
- **Find → Sources** shows each source's reference with **Copy reference**, and **Copy bibliography** copies them all.
- Every export ends with a bibliography in your style.

References use what the app knows: the title, plus the author and year you enter in Source (filled in automatically from PDF and EPUB files when they include them), the site name and address for web pages, and the date you opened them. If you typed a full citation into *Where it's from*, it's used exactly as written.

## Your notes

Write your own notes on any **keyword** (its card, or the web view) or any **passage** (*Add note* next to it, anywhere passages are listed).

- Notes show under the keyword or passage, a ✎ marks keyword chips that have one, and the web view lists them all under **Your notes**.
- They're saved with the crawl on your device and in the library, and included in every export and the shared web page.

## Read aloud

**Read aloud** reads an answer, a sac's summary or key passages, or a keyword's sentences; **Listen** reads a single passage. Press it again (or `Esc`) to stop. Citation numbers are skipped.

Pick a voice and a speed in **Settings → Research**. It uses your device's built-in voices, matched to the text's language. The Android app uses Android's own text-to-speech.

## Ask the text

Press **Ask** (or `A`) and type a question.

1. The question's key words become your focus, so the spider hunts the relevant keywords.
2. The app ranks the sentences that best match and lists them as sources (chapter and source titles are skipped).
3. With an AI connected, it writes a short answer that cites them. Without one, you get the passages.

Under the answer: **Read aloud** and **Copy answer with sources**. Earlier questions are kept with the crawl and included in exports.

## Summaries

Open an egg sac and choose **Summarize**. The AI reads the sac's keyword tree and up to 24 of the passages that mention its keywords most, then writes 3 to 5 sentences and 3 key points, all cited.

## Which AI?

- **Inside claude.ai:** your Claude account (it asks permission the first time).
- **Web and Android:** whatever you set in Settings → Research → *AI for summaries and answers*. See [[Use Your Own AI]].
- **No AI:** everything still works; summaries and answers show the matching passages.

## Library

**Library** (or `L`) saves the current crawl: all its sources and where they're from, crawled keywords, sacs with their summaries, highlights, notes, questions, and a comparison text if you loaded one. **Open** brings it all back; the spider carries on from where it was.

- Inside claude.ai, the library is private to your account and follows you between devices.
- In the web and Android versions, it's saved on that device.

## Exporting and sharing

| Export | Contains |
| --- | --- |
| **Share as web page** | One self-contained `.html` file anyone can open: the keyword web as a clickable picture, topics and keywords with quotes, egg sacs with summaries and linked sources, your questions and answers, your notes, and the bibliography. Works offline, in light and dark. |
| Outline .md | Topics with keywords and cited quotes, notes, sacs with summaries and sources, questions with answers and sources, passage notes, bibliography |
| Keywords .csv | keyword, topic, sentences, crawled, related keywords, example sentence |
| Flashcards .csv | front (keyword and topic), back (sentence); imports into Anki |
| Sac .md | one sac's tree, summary and sources |

On Android, exports open the share sheet so you can save to Files or Drive or send them to another app.
