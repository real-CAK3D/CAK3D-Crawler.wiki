Press **Web** in the toolbar (or `W`) to see everything the spider collected.

The tabs along the top are **Web**, **Nest**, **Graph**, **Media**, **Timeline**, **Compare**, **Flashcards**, and **Site map** when you've crawled a site. Arrow keys move between tabs.

The chips under them filter by topic and show crawled/total counts. **Include keywords not crawled yet** shows the whole text's keywords.

## Web

The keywords drawn as a real orb web. The text's main topic sits at the hub. Each topic gets its own sector of the web, and each keyword sits in a cell between the spokes and the spiral, with the most-used ones nearest the middle.

- **Tap a keyword** to see its notes (the panel on the right) and spin a new web around it: that keyword moves to the hub, with the keywords it connects to around it.
- **The trail** at the top shows the keywords you've opened. Tap one to go back to it. Tapping the hub also goes back a step.
- The web spins itself in when it opens, sways a little, and has dew on its threads and anchor threads out to the edges.

**Keyboard:** click the web or Tab to it. **Arrow keys** move between keywords, **Enter** opens one, **Backspace** goes back a step. Screen readers announce each keyword and its topic.

## Nest

Keywords as dots, clustered by topic. Lines connect keywords that appear in the same sentences. (This was called *Graph* before v1.12.)

- **Tap a keyword** to zoom in on it and see its connections and the sentences where it appears (the notes panel on the right). **Tap the background** to zoom out.
- **Drag a keyword** anywhere. It stays where you put it, and its place is saved with the crawl in the Library. **Reset layout** lets all of them go.
- **Drag the background** to pan, **scroll** or use **+ / −** to zoom, **Fit** to reset. Dragging works on touch screens too.
- **All labels** shows every word; otherwise the busiest ones are labeled until you zoom in.
- **Hide notes** gives the nest the full width.
- **List view** shows the same keywords as a list grouped by topic, with how often each appears and what it's connected to. Press it again (**Graph view**) to go back.

### With the keyboard

Click the nest or Tab to it, then:

| Key | Does |
| --- | --- |
| Arrow keys | Move to the nearest keyword in that direction |
| Enter | Jump to the selected keyword's notes |
| + / − | Zoom in or out |
| 0 | Fit the nest |
| L | Switch to the list view |

Screen readers announce each keyword as you move to it. See [[Accessibility]].

## Graph

Bar charts of what the spider found:

- **Topics, by how often they come up:** each topic with its number of mentions and keywords.
- **Most-mentioned keywords:** the top 20.
- **Keywords through the text:** how many keyword mentions fall in the beginning, middle and end.

**Tap a keyword's bar** to open it in the Web tab. **Tap a topic's bar** to show only that topic.

## Media

The pictures and videos from web pages you've crawled, grouped by topic. See [Pictures and videos](#pictures-and-videos) below.

Each one shows:

- the picture, or the video's preview (tap it to open the original),
- its caption or description,
- **keyword chips** for the keywords it shows (tap one to open it in the Web tab),
- a **citation** in your citation style (APA, MLA or Chicago, set in Settings → Research),
- **Copy citation** and **Show in text** (jumps to the spot on the page where it was).

## Timeline

Where each topic, each sac, your focus, and the selected keyword show up from the start of the text to the end. Darker means more mentions. Chapter or section headings are marked along the top. Click a row to jump to that part of the page.

Screen readers get a text version: each row with how many mentions it has and which part of the text has the most.

## Compare

Paste a second text, or open a file: any file **Pages → Open text** takes except photos (see [Files it opens](Crawling-Texts#files-it-opens)). In the browser version, comparing uses one of your uploads. The crawler pulls its keywords the same way and shows:

- what share of keywords the two texts have in common,
- keywords only in the first text, in both, and only in the second.

## Site map

Appears after you crawl a web page and let the spider follow its links (Pages → Open text, a file or a link → *A web page* → *Crawl further*; see [[Crawling Texts]]).

- **The map:** the first page sits in the middle, and each level of links forms a ring around it, with silk between each page and the page that linked to it.
- **The list:** the same pages as a nested list, so you can see which page led to which.

Click a page in either one to jump to that source in the text.

## Flashcards

One card per crawled keyword: the keyword and its topic on the front, a sentence from the text on the back. There are two modes.

### Study session

Spaced repetition: cards you know well come back less often, cards you miss come back soon.

1. Read the front and think of the answer.
2. Press **Show answer** (or **Space**).
3. Grade yourself: **Again**, **Hard**, **Good** or **Easy** (keys **1** to **4**). Each button shows when you'll see the card next, like *10 min*, *1 day* or *6 days*.

The top line shows how many cards are **due**, **new** and **learned**. When you're done for now you'll see **All caught up** and when the next card is due. Come back then. Your progress is saved on this device with the text.

### Browse all

Every card in order, without scheduling.

- Click the card or press **Space** to flip; **← →** move between cards.
- **I knew it** and **Study again** track what you know. **Shuffle** mixes them up.

Export them for Anki with **Flashcards .csv**.

## Pictures and videos

When you crawl a web page, the app keeps its pictures and videos:

- pictures in figures, with their captions and alt text,
- videos on the page, and YouTube and Vimeo videos embedded in it,
- on Wikipedia, each file's author, date and license, from Wikimedia.

It leaves out icons, logos, tracking pixels and small decorations.

Each picture or video is sorted into the keywords its caption, alt text and nearby text mention, and into their topic. Then it's cited like any other source ([[Research and Citations]]).

You'll find them in the **Media** tab, in a keyword's notes, in [[Egg Sacs]], in the [[Study Guide]] (a *Pictures and videos* section), and in saved notes (*Outline .md* includes each picture with its citation).

Pictures load from the site they came from, so they need an internet connection. Offline, a card says the picture can't load, but the caption and citation are still there.

## Notes panel and export

Without a selection, the notes panel lists your egg sacs, your questions, passages about your focus, and every topic with its keywords.

**Export** (under **Topics & export** at the top of the web view): *Outline .md* (topics, keywords, quotes, sacs with summaries and sources, questions with answers and sources, pictures and videos with their citations), *Keywords .csv*, *Flashcards .csv*, *Share as web page*, *Zotero (RIS)*, *BibTeX*, or *Copy notes*. See [[Research and Citations]].

Next: [[Research and Citations]]

## A keyword's page

Tap a keyword (in the Web, the Nest or any list) to see:

- **Its topic**, and the keywords it's most connected to.
- **Where it appears**: up to six sentences, each with **Show the paragraph** (the whole paragraph, with the sentence highlighted), **Show in text**, **Listen**, **Copy citation** and a note.
- **From the web** (when you're online): a short summary from Wikipedia, or a definition from Wiktionary for single words, with a link to the source. **Add to my notes** saves it to your notes on the keyword, and **Not the right one?** lets you pick another article. If a keyword is a phrase with no article of its own, it looks up the phrase's main word and says so.
- **Pictures and videos** about it, including the Wikipedia article's picture, with its author and license.

With no keyword selected, each topic in the side panel lists **Read next**: three related Wikipedia articles, each with **crawl it**.
