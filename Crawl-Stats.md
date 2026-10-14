**Live stats** at the top of Settings (or the **S** key, or **Crawl stats** in the spider's menu) opens a panel along the bottom of the screen that shows, live, how the spider is deciding what it finds.

## What are you crawling for?

Pick a purpose in the panel's **Crawling for** menu, or in Settings → Research. It changes the questions the spider asks about each keyword, which keywords it goes for first, and what the **Found for you** card collects.

| Purpose | It asks | It goes for first | Found for you |
| --- | --- | --- | --- |
| **Keyword finder** (default) | a real keyword? | (crawls in reading order) | Top keywords |
| **Research** | backed by passages? cited source? | well-mentioned keywords from cited sources | Best evidence: the passages that tie the most keywords together, with citations |
| **Study** | explained in the text? | terms the text defines | To study: each term with the sentence that explains it, and buttons to study them as flashcards or make a [[Study Guide]] |
| **My interests** | one of your interests? | keywords you've shown interest in, and their neighbors | Matches your interests |
| **Info grabber** | has a fact? | keywords with numbers, dates and measurements nearby | Grabbed info: each fact with its citation, and **Copy everything grabbed** |

Every purpose also asks **fits its topic?** and **clear-cut topic?**. With a **Focus**, every purpose also asks **relevant to focus?**, and the spider only hunts keywords near your focus.

Each question gets an answer (yes, no or maybe) and a confidence in that answer. A certain *no* is as sure as a certain *yes*. Only answers the rules can't settle pull the score down. The lowest confidence decides how sure the spider is overall, a score called **p** between 0 and 1. The decision stream shows the question that decided it, with its answer.

Then each keyword is routed:

| p | Route | What happens |
| --- | --- | --- |
| 0.95 or more | **rules** | Filed into its topic straight away, no AI needed |
| below 0.95 | **AI** | Waits for the AI. Choose **Let … sort N unsure keywords** and one AI call sorts them all |
| a close call between two topics, or very low p | **you** | Shown under **Your call** with **Keep in …** and **Move to …** buttons |

If you haven't set up an AI ([[Use Your Own AI]]), the AI's keywords come to you too. The AI only thinks where the rules can't decide.

## The panel

- **Counters:** keywords read, decisions, and how many went to rules, AI and you.
- **Decision stream:** the newest decisions: time, keyword (in its topic color), the question that decided it, p, and the route. A ✓ means it's settled.
- **Routed this crawl:** the total, with a bar for each route.
- **Confidence · last 40:** p for the last 40 decisions, with the 0.95 line dashed.
- **Keywords read:** one dot per keyword in reading order, colored by route once caught.
- **Text coverage:** one dot per sentence, lit once a caught keyword appears in it, with the share covered.
- **Who had to think:** how many keywords the rules filed (and how many checks they ran), how many AI calls and keywords the AI sorted, and how many you decided or have waiting.
- **Your call:** close calls waiting for you.
- **The crawl:** speed, threads, sacs, bridges, spiderlings, flies eaten, flies in the web, and what the spider is doing.

Moving a keyword to another topic recolors it everywhere: on the page, in the web view and in exports.

The panel remembers whether it was open.
