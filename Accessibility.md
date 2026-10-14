Arachnotes works with a keyboard alone and with screen readers (NVDA, JAWS, VoiceOver, TalkBack). Every view is checked automatically with [axe](https://www.deque.com/axe/) whenever the app changes.

## Getting around

- **Skip to the text:** the first thing you reach with Tab. It jumps past the top bar straight to the page.
- **Toolbar menus:** **Spider**, **Ask** and **Pages** open a short menu. Every item in them also has a key (below), except the Pages items for opening a text and searching for more pages.
- **Full pages:** Help, Ask, Library, Open text, Study guide, Egg sac, Settings, the store and the [[Code Reader]] each open as a full page with a **← Back** button at the top left.
- **Tab strips** (the web view tabs, both rows of Settings tabs, the Help tabs, the code reader views, the flashcard modes): **arrow keys** move between tabs, **Home** and **End** go to the first and last.
- **Esc** closes whatever is open, including the live stats panel.
- **Enter** in a text field (in Settings, the Library and elsewhere) saves or sends what that field is for. It doesn't close the page.
- The app-wide shortcuts (`W` web view, `A` ask, `/` search, `G` study guide, `L` library, `K` code reader, `S` live stats and more) are listed in [[Crawling Texts]] and in **? → Shortcuts** in the app.
- **Help (?)** → *What's what* describes every part of the screen in plain text, and *Legend* lists the topic colors by name.

## Announcements

Screen readers hear what changes without moving focus, for example:

- status messages, like *Crawl complete: 24 keywords collected*,
- *Answer ready, citing 6 sources* when an answer comes in,
- each keyword as you move around the web or the nest,
- when a flashcard is due next after you grade it.

## The web

The **Web** tab in the [[Web View]] is a picture of a spider web, but you can use it fully from the keyboard. Tab to it, then:

| Key | Does |
| --- | --- |
| Arrow keys | Move from keyword to keyword |
| Enter | Open the keyword: its notes, and a new web with it at the hub |
| Backspace | Go back a step |

Each keyword is announced with its topic. The trail above the web is a row of buttons, so you can also Tab to any step and go back to it.

## The nest

The **Nest** tab is also a picture, and also works fully from the keyboard. Tab to it, then:

| Key | Does |
| --- | --- |
| Arrow keys | Move to the nearest keyword in that direction. The first press picks the most frequent keyword. |
| Enter | Jump to the selected keyword's notes: its connections and the sentences where it appears |
| + / − | Zoom in or out |
| 0 | Fit the whole nest |
| L | Switch to the list view |

Each keyword is announced with its topic, how often it appears, whether it's been crawled, and what it's connected to.

### List view

**List view** (under the nest, or `L` on the nest) shows the same keywords as plain lists grouped by topic, with how many sentences each appears in and what it connects to. Choose a keyword to open its notes. Press **Graph view** to go back.

## Charts and media

The **Graph** tab's bars show their numbers as text, so screen readers read each topic and keyword with its count. The topic and keyword bars are buttons. In the **Media** tab, each picture has its alt text or caption as its description, and its citation as text.

## The code reader

The code map works like the web: arrow keys move between parts, **Enter** opens one, **Backspace** goes back. The side panel lists the same parts as buttons, and the **Explained** view has every part in plain text. See [[Code Reader]].

## The timeline

The timeline chart has a text version for screen readers: each row (topics, sacs, your focus) with how many mentions it has and which part of the text has the most.

## Flashcards

The card itself is a button: **Space** shows the answer, and in a study session keys **1** to **4** grade it (Again, Hard, Good, Easy). In *Browse all*, **← →** move between cards. See [[Web View]].

## Seeing and motion

- **High contrast** page theme (Settings → Theme). It's free, and the *Study mode* preset uses it.
- Light, dark, or follow your device in **Settings → Theme** (or press `T`).
- Animations, weather and the spider's movement respect your device's **reduce motion** setting.
- **Read aloud** reads answers, summaries and passages with your device's voices ([[Research and Citations]]).

Something hard to use? [Open an issue](https://github.com/real-CAK3D/CAK3D-Crawler/issues) and say which screen reader or browser you use.
