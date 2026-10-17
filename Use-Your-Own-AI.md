The crawling, topics, graph, sacs and citations all run on your device with no AI at all, and work offline. Without an AI, **Ask** returns the matching passages. An AI is only used to **write** cited summaries, answers and study guides. Use the free one that runs on this device, connect one with your own API key, or use a free model on your own computer.

Open **Settings → Research → Your AI**.

> Subscriptions like ChatGPT Plus, Claude Pro or Gemini Advanced can't be connected to other apps; their makers don't allow it. Every service below gives you an **API key** from your account on their website instead. Most charge per use, and several have a free tier.

## Free, on this device (no key)

1. Under **Your AI**, choose **On this device**.
2. Pick a model: **Small and quick** (SmolLM2, about 370 MB) or **Smarter** (Qwen 2.5, about 520 MB).
3. Tap **Download**. Wi-Fi is best. You can keep using the app while it downloads.
4. **Save**, then **Test it**.

After that it works with no internet, and nothing you read or ask leaves the device. It's much smaller than the AIs you connect with a key, so its answers are shorter and simpler, and it's slower on older phones. **Delete the download** frees the space again. If your browser has its own built-in AI (Chrome's Gemini Nano on a computer), it's used instead and nothing downloads.

## With an API key

1. Pick the service under **Your AI**.
2. Tap the **Get a key** link, sign in there, create a key and copy it.
3. Paste it into **API key**.
4. Tap **Load models**. It lists the models your key can use. Pick one.
5. **Save**, then **Test it**.

| Service | Where to get a key | Notes |
| --- | --- | --- |
| **Claude** (Anthropic) | console.anthropic.com | Uses Claude Opus 5.5 unless you pick another |
| **OpenAI** | platform.openai.com | GPT models |
| **Gemini** (Google) | aistudio.google.com | Has a free tier |
| **OpenRouter** | openrouter.ai | One key for Claude, GPT, Gemini, Llama and hundreds more |
| **Groq** | console.groq.com | Very fast; has a free tier |
| **Mistral** | console.mistral.ai | |
| **DeepSeek** | platform.deepseek.com | |
| **Grok** (xAI) | console.x.ai | |
| **Together AI** | api.together.xyz | Many open models |
| **Another OpenAI-compatible server** | – | Type its `/v1` address, and a key if it needs one |

## Free and private: a model on your own computer

**Ollama on this device** works when the app runs on the same computer as Ollama: the website on your PC, for example.

**Ollama on my computer** lets you use your computer's model from your **phone or tablet** over your home Wi-Fi:

1. On your computer, install [Ollama](https://ollama.com/download) and download a model, for example `ollama pull qwen3`.
2. On the same computer, open **[arachnotes.vercel.app/connect](https://arachnotes.vercel.app/connect)** and run the setup for your system:
   - **Windows:** download and open the setup file. Allow it to make changes. If your Wi-Fi is set to Public, it offers to mark it Private.
   - **Mac / Linux:** paste the one-line command it shows into Terminal.

   The setup makes Ollama answer devices on your home network and lets it through the firewall on private networks only. It restarts Ollama and shows your computer's address, like `192.168.1.20`. Run it again with `undo` to reverse everything.
3. In the app on your phone: **Your AI → Ollama on my computer**. Type the address, or tap **Find my computer**. It works out which network you're on and looks for Ollama there.
4. **Load models**, pick one, **Save**, **Test it**.

Recent Ollama apps also have an **Expose Ollama to the network** switch in their settings. On Windows you still need the firewall step, which the setup does.

**LM Studio on my computer:** in LM Studio's **Developer** tab, load a model, start the server, and turn on **Serve on Local Network** and **Enable CORS**. Then choose **LM Studio on my computer** in the app.

Things to know:

- Your phone and computer must be on the same Wi-Fi, and the computer must be on with Ollama running.
- A local model answers more slowly than an online AI, especially on a computer without a graphics card.
- This works in the **Android app**. The **website** can only reach Ollama on the same computer (`localhost`), because browsers don't let secure web pages talk to other devices on your network.

## Privacy and cost

- Your choice and key are saved **only on that device**.
- Requests go **straight from your device** to the AI you chose, or to your own computer. Nothing passes through CAK3D_Creations.
- Usage is billed to **your** account by **your** provider. Local models are free.
- What gets sent: your question or the sac's keywords, plus the key passages from your text (up to about 24 for answers, and a few per chapter for study guides).

## For CAK3D_Creations: a default AI for the official deployment

The official website and Android app can give everyone a default AI **without** exposing a key. Users can still pick their own in Settings → Research. (This is for the owner's deployments; see [[Development]].)

1. **Deploy the proxy** in [`proxy/`](https://github.com/real-CAK3D/CAK3D-Crawler/tree/main/proxy) to Cloudflare Workers. It holds your key as a secret and only accepts requests from the sites you list:
   ```bash
   cd proxy
   # edit wrangler.toml: UPSTREAM, KIND, ALLOWED_ORIGIN
   npx wrangler secret put API_KEY
   npx wrangler deploy
   ```
2. **Set repository variables** (GitHub → Settings → Secrets and variables → Actions → *Variables*):

   | Variable | Example |
   | --- | --- |
   | `CRAWLER_AI_PROVIDER` | `anthropic` or `openai` |
   | `CRAWLER_AI_BASE_URL` | `https://crawler-ai-proxy.you.workers.dev` (Claude) or `https://crawler-ai-proxy.you.workers.dev` for an OpenAI-compatible upstream |
   | `CRAWLER_AI_MODEL` | `claude-opus-5-5`, or your OpenAI-compatible model |

   For Vercel, set the same variables in the Vercel project.

3. Push to `main` (or re-run the *Web app* workflow). The build writes these into `config.js`, and every visitor gets that AI by default. Anyone can still pick their own AI in Settings.

> Everything in `config.js` is public. **Never put an API key in a repository variable or in the page.** Keep keys in the proxy's secret, keep `ALLOWED_ORIGIN` tight, and set a spending limit with your provider.

## For CAK3D_Creations: where the AI code lives

In `src/arachnotes.html`:

- `claudeSampler()` calls Claude through the official Anthropic SDK (bundled as `window.AnthropicSDK` by `scripts/build-web.mjs`).
- `openAiSampler()` streams from any OpenAI-compatible `/chat/completions` endpoint.
- Both return the same shape (`{ text, truncated }`, with `onText` streaming and an `AbortSignal`), so adding another provider means writing one more function like them and adding it to `useOwnAi()`.
- The prompts that ask for cited answers are in `summarizeSac()` and the Ask form handler.
