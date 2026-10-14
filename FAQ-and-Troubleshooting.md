### How do I turn on sounds or music?

Open **Settings → Web & effects → Effects & sound**. Choose sound effects, crawling sounds, a background sound and music, and set the volume. Sound starts after you tap the screen once.

### Can it read code?

Yes. Open **Pages → Read code** (or press **K**). Paste code, pick files or a `.zip` of a project, or paste a GitHub link. It shows every function, class and variable, what each one calls and what uses it, and explains it all in plain words. It works on your device without the internet. See [[Code Reader]].

### The code reader says GitHub wants me to slow down

GitHub allows 60 project looks an hour without a login. Wait a while and try again, or download the project from GitHub as a `.zip` (Code → Download ZIP) and open that with **Pick files, or a .zip of a project**.

### The code reader didn't read all my files

It reads up to 400 files from a `.zip` and 150 from a GitHub link, and skips folders like `node_modules`, `.git`, `dist` and `build`, minified files, and files that aren't code. Open a smaller folder, or a GitHub link to just the folder you want.

### Does it keep the pictures and videos from web pages?

Yes. When you crawl a web page, its pictures and videos are kept with their captions and credits, sorted into the topics and keywords they show, and cited in your citation style. Find them in the web view's **Media** tab, in a keyword's notes, in egg sacs, in the study guide and in saved notes. See [[Web View]].

### Pictures show "can't load offline"

Pictures and videos load from the site they came from, so they need the internet. Their captions and citations are saved with the crawl and still show offline.

### Where did the graph go?

The old keyword graph is now the **Nest** tab in the web view. The **Graph** tab now has bar charts, and the **Web** tab shows the keywords as a spider web. See [[Web View]].

### Do bundles include items added later?

Yes. A bundle covers whole sections of the store, so anything added to those sections later is included. **Everything** includes every future item.

### Why is the spider walking along the edge of my screen?

When it's bored it may go for a walk around the screen. You see it from the side, feet on the edge. Choose what it does when it's bored in **Settings → Spider → Look → When it's bored**. *Just rests* keeps it still.

### Do testers need a login?

No. There are no accounts. Install the app or open the website and start reading. On Android, store purchases are tied to your Google account through Google Play, not to a login in the app.

### Where's my support ID?

Open Settings and press the **?** at the top right (Help & support). It's there with a **Copy** button. It's also in **? → About**. It looks like `AN-7K3Q-9XWD-2M4P`. It's random and isn't linked to your name or Google account. Send it along when you contact us about a problem, so we can find your report and send a fix to just your app.

### How do I report a problem?

Open Settings, press the **?** at the top right (Help & support), then **Report an issue**. Say what you were doing and what happened. Add your email if you'd like a reply, and leave **Include my app settings** ticked if you're happy to share them (no texts, notes or API keys). Press **Send report**. Your support ID and the app version are sent with it. Reports are deleted after 12 months. You can also [open an issue on GitHub](https://github.com/real-CAK3D/CAK3D-Crawler/issues).

### Does it work offline, or without an AI?

Yes. Reading, keywords, topics, the web, citations and study guides all run on your device. **Ask** returns the passages that best answer your question. An AI only adds written answers and summaries ([[Use Your Own AI]]). You need the internet only to load web pages, search the web, use an online AI, read the first scan in a new language, or buy store items.

### Can it crawl any web page?

In the **web and Android versions**, yes: Pages → Open text, a file or a link → *A web page*. Wikipedia loads directly. Other sites are read through the free [r.jina.ai](https://jina.ai/reader) reader service, which works for most public pages but not for pages behind a login or paywall. For those, copy the text and paste it into *My own text*.

Inside **claude.ai**, pages can't reach other websites, so paste the text instead.

### Summaries and answers just show passages

No AI is connected. In the web or Android version, add one in Settings → Research → *Your AI* ([[Use Your Own AI]]). Inside claude.ai, allow the page to use Claude when it asks.

### “Couldn't reach the AI”

- **API key services:** tap **Load models** and pick a model from the list, so the name is exactly right. Check your internet connection.
- **Ollama or LM Studio on your computer:** check that your phone and computer are on the same Wi-Fi, that the computer is on with Ollama running, and that you ran the setup from the website's **/connect** page. If **Find my computer** can't find it, type the address the setup showed.
- **Windows:** if your Wi-Fi is set to *Public*, other devices can't reach your computer. The setup offers to switch it to *Private*.
- **The website** can only reach Ollama on the same computer. To use your computer's model from your phone, use the Android app.

### What does “topics” in the toolbar count?

How many topics the keywords you're crawling fall into. (It used to show “gripped”, which counted every step the spider's legs took onto a keyword, so it kept climbing even when nothing was being crawled.)

### Can I use my crawls on another phone or computer?

Yes. Crawls are saved on each device, and there's no sign-in. Send a crawl to another device with a **weave code** or a crawl file, or move everything at once with **Back up everything** and **Restore a backup** (see [[Research and Citations]]).

### Can I connect my ChatGPT Plus or Claude Pro subscription?

No. OpenAI, Anthropic and Google don't let other apps use those subscriptions. Create an **API key** on their website instead (see [[Use Your Own AI]]). Gemini and Groq have free tiers, and a model on your own computer through Ollama is free.

### “The AI service rejected the key”

The key is wrong, expired, or has no credit. Make a new one with your provider, paste it, and Save.

### How much of a site can it crawl?

Pages → Open text, a file or a link → *A web page* → **Crawl further: follow its links** goes up to **30 extra pages** and **3 levels deep**. That's on purpose: it keeps crawls quick, keeps the web readable, and is polite to the sites (and the free reader service) it reads from. Tick **Stay on the same website** to keep it from wandering off to other sites, and press **Stop and crawl what's loaded** if you have enough. Pages behind a login or paywall can't be read. See [[Crawling Texts]].

### Why do some options have ✦ or 🔒?

They're store items: extra spider kinds, looks, colors, hats and seasonal looks, weather, bored behaviors, page themes and presets. **✦** means you have it, **🔒** means it's still locked. Press **✦ Store** at the top of Settings to see them. Everything you need for reading, research and study is free, and so is the High contrast theme. Right now, while the app is in development, everything is unlocked. See [[Customizing]].

### Can I buy store items on the website?

No. Store items are sold through Google Play in the Android app. On the website, paid options show 🔒 and the store points you to the Android app.

### Are my purchases shared across devices?

Yes, on Android: purchases belong to your Google account, so they unlock on every Android device signed in with it, and come back after a reinstall. If they don't show up, open **Settings → ✦ Store** and press **Restore purchases**. They don't carry over to the website.

### Android says it can't install the app

- Allow your browser to **install unknown apps** when Android asks.
- If an older copy was signed with a different key, uninstall it first, then install the new APK.

### Where are my exports on Android?

Exports open the share sheet. Choose **Files** or **Drive** to save them, or send them straight to another app.

### The web points don't line up with the words

They're anchored to the words and re-measured every second. If something looks off after a big layout change (rotating the phone, zooming), it fixes itself within a second. If it stays wrong, [open an issue](https://github.com/real-CAK3D/CAK3D-Crawler/issues) with a screenshot.

### I tapped the page and the spider walked over

That's on purpose. It comes to see what you tapped, walks a circle around the spot, then goes back to crawling, resting or being bored.

### The spider left

You chose an exit in Settings → Spider → Moves. It comes back when there's more to crawl: change the focus, click the page, add a keyword, or load a new text.

### Is my text uploaded anywhere?

No. Crawling, topics and the graph all run on your device. Text only leaves it when you load a page by link, send passages to the AI you chose, share a crawl with **Work together**, or send a report with **Report an issue** (only the message you type, not your texts). See the [privacy policy](https://real-cak3d.github.io/CAK3D-Crawler/privacy.html).

### Does OCR upload my images?

No. Scanned PDF pages and photos of pages are read on your device. The only download is the language's recognition data, the first time you read a scan in that language.

### My scan loads but the text is wrong or empty

- Check that **Language** (in Pages → Open text, a file or a link) matches the scan, then open the file again. OCR reads in that language (English when it's set to detect automatically).
- OCR needs a clear picture: sharp, straight, well lit, with the text big enough to read. Retake blurry or tilted photos.
- The first scan needs an internet connection to download the language data.
- Handwriting usually doesn't work.

### How do I study with spaced repetition?

Open the [[Web View]] → **Flashcards** → **Study session**. Press **Space** to show the answer, then grade yourself with **1** to **4** (Again, Hard, Good, Easy). Cards you know come back after longer and longer gaps; cards you miss come back in 10 minutes. When you see **All caught up**, come back when the next card is due. Progress is saved on this device. More in [[How It Works]].

### Keywords look like common words (*de*, *la*, *und*)

The language guess was wrong. In **Pages → Open text, a file or a link**, set **Language** to the text's language and load it again.

### Read aloud doesn't make a sound

Check your device's volume and that it has a text-to-speech voice installed for that language. You can choose a voice in Settings → Research.

### Web search found nothing

Web search needs the web or Android version and an internet connection. If DuckDuckGo results are missing, the reader service may be busy; the Wikipedia results still work, and you can try again shortly.
