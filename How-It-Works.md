## Reading scans (OCR)

PDFs are read page by page. When a page has a text layer, its text is used directly. When it doesn't (a scanned page), the page is drawn as an image and read with **Tesseract**, an open-source OCR engine that runs inside the app, on your device. Photos of pages go straight to Tesseract.

- OCR uses the **Language** chosen in Pages → Open text, a file or a link (English when it's set to detect automatically). Each language's recognition data is downloaded the first time it's needed, then kept.
- OCR output keeps the line breaks of the page, so the crawler joins lines back into paragraphs and mends words hyphenated across lines.
- Each scanned page is tagged with its page number, the same as a normal PDF page, so citations still point to the right page.
- Images never leave your device.

## Picking keywords

For your own text (and pages loaded by link):

1. The text is split into paragraphs, headings and sentences. Short lines without ending punctuation count as headings (chapter titles).
2. Every sentence is broken into words, skipping common words (*the*, *said*, *would*…) and words shorter than 3 letters.
3. Simple plurals are folded into the singular when both appear (*spiders* → *spider*).
4. Two-word phrases (*white whale*, *Captain Ahab*) are counted when both words are meaningful and they appear together at least twice.
5. Words and phrases are scored by how often they appear (phrases weigh more), and a word is dropped when it almost only appears inside a stronger phrase.
6. The top *N* become keywords (*Keywords to pick out* in Pages → Open text, a file or a link). Words that are usually capitalized mid-sentence keep their capital, so names stay names.

On the page, the first mention of each keyword becomes the crawl target; later mentions get a faint underline.

## Grouping topics

Keywords that appear in the same sentences are linked, weighted so that very common words don't connect to everything. Each keyword keeps its 4 strongest links, and *label propagation* lets keywords adopt the group label most of their neighbors share until the groups settle. Up to 6 groups become topics, named after their two most frequent keywords. Small leftovers join the topic they're most connected to, or *Other*.

## Focus, relevance and prey

A keyword is relevant to your focus if it contains a focus word or shares sentences with one. Its score is the number of such sentences. The top scorers become prey.

## Ranking passages for answers

For a question, each sentence scores 2 points per question word it contains, plus a little for every keyword in it, minus a little for very long sentences. The top 8 become the numbered sources. For a sac summary, sentences are ranked by how many of the sac's keywords they mention.

## Bridges between sacs

Every keyword knows its **neighbors**: the keywords it shares sentences with (the same links used for topics, the web and the nest). Two sacs are related when they hold the same keyword, or when a keyword in one sac is a neighbor of a keyword in the other. Each such pair is scored (a shared keyword counts most, then the strongest neighbor links), and the best pairs make the bridge.

The passages under **Connected sacs** are sentences where both keywords of a pair appear together, so you see the two topics meeting in the text.

## Crawling a site

The first page is level 0. Its links are ranked by relevance, and the best ones become level 1; their links become level 2, and so on, up to **Levels deep** (1 to 3). Pages are fetched until **Pages to add** (up to 30) is reached. With **Stay on the same website**, links to other sites are skipped. The site map draws each level as a ring around the first page, with a line from each page to the page that linked to it.

## Study sessions (spaced repetition)

Flashcard study uses a version of **SM-2**, the scheduling method behind many flashcard apps. Each card remembers how many times in a row you've known it, the gap until its next review, and an *ease* (starting at 2.5).

| Grade | What happens |
| --- | --- |
| Again | The streak resets and the card comes back in 10 minutes |
| Hard | Shorter gap (1 day, then 3 days, then the last gap × ease × 0.75); ease drops a little |
| Good | Normal gap (1 day, then 6 days, then the last gap × ease) |
| Easy | Longer gap (4 days, then 8 days, then the last gap × ease × 1.3); ease goes up a little |

Ease never drops below 1.3. A session shows cards that are due first (most overdue first), then new cards. Progress is saved on your device with the text.

## The spider

- Eight legs, each with two segments. The knees are solved with **inverse kinematics** from hip and foot positions.
- Legs step in an **alternating gait**: four legs plant while the other four step. A foot that lands on a keyword grabs it (the yellow flash).
- Movement steers toward the next target with a limited turning speed. The jumping spider hops instead, the wolf spider and huntsman are faster, the cellar spider is slow on very long legs, and the trapdoor spider waits, then pounces.
- Threads are curved silk lines (slight sag, optional breeze) between anchor points glued to the words, so they stay on the words when the page reflows.

## Store items and locks

Every paid item, preset and bundle is listed in one place in the app, the store catalog. An option is locked when you don't own it, a preset that uses it, or a bundle that includes it (or *Everything*). Locked options show 🔒, owned ones ✦. If a saved setting points to a locked option, it falls back to the free choice (for example the classic look, the cobweb weaver, or *Just rests* when it's bored).

In the Android app, purchases go through Google Play and are checked with your Google account, so they come back after a reinstall or on another device. While the app is in development, everything is unlocked.

## Support ID and fixes

The first time the app runs, it makes a random support ID like `AN-7K3Q-9XWD-2M4P`. It isn't linked to your name or Google account, and backups and crawl files never copy it. When the app starts, it sends only this ID to the support server to ask whether a fix is waiting for it: a message, a settings reset, a changed setting, or a store item granted or taken back. That way a problem can be fixed for one install without an app update. **Report an issue** (the **?** at the top right of Settings) sends your message, the ID and the app version, plus your email and settings only if you add them. Reports are deleted after 12 months.

## Where things are saved

| What | Where |
| --- | --- |
| Settings, last text, AI settings | Browser storage on this device |
| Flashcard study progress | Browser storage on this device |
| Library (web and Android) | Browser storage on this device |
| Library (claude.ai) | Your private storage in claude.ai |
| Shared crawls (claude.ai) | Shared storage in claude.ai, visible to the people you give the code to |
| Purchases (Android) | Your Google account, through Google Play |
| Support ID | Browser storage on this device |
| Issue reports you send | The developer's Supabase database, deleted after 12 months |

Your texts are never sent anywhere unless you load a web page by link (Wikipedia or the reader service), use an AI (only the provider you choose), or share a crawl. Other than that, the app only goes online to buy store items, check for a fix for your support ID when it starts, check for updates, and send a report when you ask it to. The first scan in a language downloads that language's OCR data, but your images stay on your device. See the [privacy policy](https://real-cak3d.github.io/CAK3D-Crawler/privacy.html).
