The **Stats** button (or the **S** key) opens a panel along the bottom of the screen that shows, live, how the spider is deciding what it finds.

## How the spider decides

Every keyword the spider catches becomes a few typed questions. Each answer gets a confidence, and the lowest answer decides how sure it is overall, a score called **p** between 0 and 1.

**Discovery crawl** (no focus): the spider has to work out what the keywords and topics are, so it asks:

- **a real keyword?** Is it mentioned about as often as a typical keyword in this text?
- **fits its topic?** How many of the words it appears with belong to the same topic?
- **clear-cut topic?** Does one topic clearly win, or is it a close call between two?
- **sources agree?** With several sources, does it turn up in more than one?

**Focused crawl** (you typed a Focus): it hunts differently, only going for keywords near your focus, and asks:

- **relevant to focus?** Does it match your focus or appear in sentences that do?
- **backed by passages?** Is it mentioned enough to trust?
- plus **fits its topic?**, **clear-cut topic?** and **sources agree?**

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
