## Picking keywords

For your own text (and pages loaded by link):

1. The text is split into paragraphs, headings and sentences. Short lines without ending punctuation count as headings (chapter titles).
2. Every sentence is broken into words, skipping common words (*the*, *said*, *would*…) and words shorter than 3 letters.
3. Simple plurals are folded into the singular when both appear (*spiders* → *spider*).
4. Two-word phrases (*white whale*, *Captain Ahab*) are counted when both words are meaningful and they appear together at least twice.
5. Words and phrases are scored by how often they appear (phrases weigh more), and a word is dropped when it almost only appears inside a stronger phrase.
6. The top *N* become keywords (*Keywords to pick out* in Source). Words that are usually capitalized mid-sentence keep their capital, so names stay names.

On the page, the first mention of each keyword becomes the crawl target; later mentions get a faint underline.

## Grouping topics

Keywords that appear in the same sentences are linked, weighted so that very common words don't connect to everything. Each keyword keeps its 4 strongest links, and *label propagation* lets keywords adopt the group label most of their neighbors share until the groups settle. Up to 6 groups become topics, named after their two most frequent keywords. Small leftovers join the topic they're most connected to, or *Other*.

## Focus, relevance and prey

A keyword is relevant to your focus if it contains a focus word or shares sentences with one. Its score is the number of such sentences. The top scorers become prey.

## Ranking passages for answers

For a question, each sentence scores 2 points per question word it contains, plus a little for every keyword in it, minus a little for very long sentences. The top 8 become the numbered sources. For a sac summary, sentences are ranked by how many of the sac's keywords they mention.

## The spider

- Eight legs, each with two segments. The knees are solved with **inverse kinematics** from hip and foot positions.
- Legs step in an **alternating gait**: four legs plant while the other four step. A foot that lands on a keyword grabs it (the yellow flash).
- Movement steers toward the next target with a limited turning speed. The jumping spider hops instead, and the wolf spider is faster.
- Threads are curved silk lines (slight sag, optional breeze) between anchor points glued to the words, so they stay on the words when the page reflows.

## Where things are saved

| What | Where |
| --- | --- |
| Settings, last text, AI settings | Browser storage on this device |
| Library (web and Android) | Browser storage on this device |
| Library (claude.ai) | Your private storage in claude.ai |

Nothing is sent anywhere unless you load a web page by link (Wikipedia or the reader service) or use an AI (only the provider you choose).
