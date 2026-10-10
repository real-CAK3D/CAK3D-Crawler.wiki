### Can it crawl any web page?

In the **web and Android versions**, yes: Source → *A web page*. Wikipedia loads directly. Other sites are read through the free [r.jina.ai](https://jina.ai/reader) reader service, which works for most public pages but not for pages behind a login or paywall. For those, copy the text and paste it into *My own text*.

Inside **claude.ai**, pages can't reach other websites, so paste the text instead.

### Summaries and answers just show passages

No AI is connected. In the web or Android version, add one in Settings → Research → *AI for summaries and answers* ([[Use Your Own AI]]). Inside claude.ai, allow the page to use Claude when it asks.

### “Couldn't reach the AI”

- Check the **server address** ends in `/v1` for OpenAI-compatible servers, and the **model** name is exactly what the provider uses.
- **Ollama / LM Studio:** the server must allow requests from the app (`OLLAMA_ORIGINS=*` for Ollama, CORS on in LM Studio).
- An `https://` site can't call an `http://` server on another machine. Use the Android app, a local copy, or put the server behind https.

### “The AI service rejected the key”

The key is wrong, expired, or has no credit. Make a new one with your provider, paste it, and Save.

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

No. Crawling, topics and the graph all run on your device. Text only leaves it when you load a page by link or send passages to the AI you chose.

### My PDF loads but there's no text

It's probably made of scanned pages (pictures of text). The crawler needs a PDF whose text you can select. Run it through OCR first (many PDF apps and Google Drive can do this), then open the new copy.

### Keywords look like common words (*de*, *la*, *und*)

The language guess was wrong. In **Source**, set **Language** to the text's language and load it again.

### Read aloud doesn't make a sound

Check your device's volume and that it has a text-to-speech voice installed for that language. You can choose a voice in Settings → Research.

### Web search found nothing

Web search needs the web or Android version and an internet connection. If DuckDuckGo results are missing, the reader service may be busy; the Wikipedia results still work, and you can try again shortly.
