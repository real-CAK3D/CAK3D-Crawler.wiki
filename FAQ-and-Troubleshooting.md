### Can it crawl any web page?

In the **web and Android versions**, yes: Source → *A web page*. Wikipedia loads directly. Other sites are read through the free [r.jina.ai](https://jina.ai/reader) reader service, which works for most public pages but not for pages behind a login or paywall. For those, copy the text and paste it into *My own text*.

Inside **claude.ai**, pages can't reach other websites, so paste the text instead.

### Summaries and answers just show passages

No AI is connected. In the web or Android version, add one in Settings → Research → *AI for summaries and answers* ([[Use Your Own AI]]). Inside claude.ai, allow the page to use Claude when it asks.

### “Couldn't reach the AI”

- Check the **server address** ends in `/v1` for OpenAI-compatible servers, and the **model** name is exactly what the provider uses.
- **Ollama / LM Studio:** the server must allow requests from the app (`OLLAMA_ORIGINS=*` for Ollama, CORS on in LM Studio).
- An `https://` site can't call an `http://` server on another machine. Use the Android app, or put the server behind https.

### “The AI service rejected the key”

The key is wrong, expired, or has no credit. Make a new one with your provider, paste it, and Save.

### How much of a site can it crawl?

Source → *A web page* → **Crawl further: follow its links** goes up to **30 extra pages** and **3 levels deep**. That's on purpose: it keeps crawls quick, keeps the web readable, and is polite to the sites (and the free reader service) it reads from. Tick **Stay on the same website** to keep it from wandering off to other sites, and press **Stop and crawl what's loaded** if you have enough. Pages behind a login or paywall can't be read. See [[Crawling Texts]].

### Why do some options have ✦ or 🔒?

They're part of a paid pack: extra spider kinds, looks, colors, seasons and weather, page themes and spiderling styles. **✦** means you have it, **🔒** means it's still locked. Press **✦ Unlock more** in Settings to see the packs. Everything you need for research is free, and so is the High contrast theme. Right now, while the app is in development, every pack is unlocked. See [[Customizing]].

### Can I buy packs on the website?

No. Packs are sold through Google Play in the Android app. On the website, paid options show 🔒 and the store points you to the Android app.

### Are my purchases shared across devices?

Yes, on Android: purchases belong to your Google account, so they unlock on every Android device signed in with it, and come back after a reinstall. If they don't show up, open **✦ Unlock more** and press **Restore purchases**. They don't carry over to the website.

### Android says it can't install the app

- Allow your browser to **install unknown apps** when Android asks.
- If an older copy was signed with a different key, uninstall it first, then install the new APK.

### Where are my exports on Android?

Exports open the share sheet. Choose **Files** or **Drive** to save them, or send them straight to another app.

### The web points don't line up with the words

They're anchored to the words and re-measured every second. If something looks off after a big layout change (rotating the phone, zooming), it fixes itself within a second. If it stays wrong, [open an issue](https://github.com/real-CAK3D/CAK3D-Crawler/issues) with a screenshot.

### The spider left

You chose an exit in Settings → Moves. It comes back when there's more to crawl: change the focus, click the page, add a keyword, or load a new text.

### Is my text uploaded anywhere?

No. Crawling, topics and the graph all run on your device. Text only leaves it when you load a page by link, send passages to the AI you chose, or share a crawl with **Work together**. See the [privacy policy](https://real-cak3d.github.io/CAK3D-Crawler/privacy.html).

### Does OCR upload my images?

No. Scanned PDF pages and photos of pages are read on your device. The only download is the language's recognition data, the first time you read a scan in that language.

### My scan loads but the text is wrong or empty

- Check **Language** in Source matches the scan, then open the file again. OCR reads in that language (English when it's set to detect automatically).
- OCR needs a clear picture: sharp, straight, well lit, with the text big enough to read. Retake blurry or tilted photos.
- The first scan needs an internet connection to download the language data.
- Handwriting usually doesn't work.

### How do I study with spaced repetition?

Open the [[Web View]] → **Flashcards** → **Study session**. Press **Space** to show the answer, then grade yourself with **1** to **4** (Again, Hard, Good, Easy). Cards you know come back after longer and longer gaps; cards you miss come back in 10 minutes. When you see **All caught up**, come back when the next card is due. Progress is saved on this device. More in [[How It Works]].

### Keywords look like common words (*de*, *la*, *und*)

The language guess was wrong. In **Source**, set **Language** to the text's language and load it again.

### Read aloud doesn't make a sound

Check your device's volume and that it has a text-to-speech voice installed for that language. You can choose a voice in Settings → Research.

### Web search found nothing

Web search needs the web or Android version and an internet connection. If DuckDuckGo results are missing, the reader service may be busy; the Wikipedia results still work, and you can try again shortly.
