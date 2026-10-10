The crawling, topics, graph, sacs and citations all run on your device with no AI at all. An AI is only used to **write** cited summaries and answers. You can plug in whichever one you like.

Open **Settings → Research → AI for summaries and answers** (web and Android versions).

| Provider | Model | Server address | API key |
| --- | --- | --- | --- |
| **Claude (Anthropic API)** | blank = `claude-opus-5-5` | blank, or your proxy | from [console.anthropic.com](https://console.anthropic.com) |
| **OpenAI** | e.g. `gpt-4o-mini` | `https://api.openai.com/v1` | from platform.openai.com |
| **OpenRouter** (hundreds of models) | e.g. `anthropic/claude-opus-5.5` | `https://openrouter.ai/api/v1` | from openrouter.ai |
| **Groq** | a Groq model name | `https://api.groq.com/openai/v1` | from console.groq.com |
| **Ollama** (free, runs on your computer) | e.g. `llama3.1` | `http://localhost:11434/v1` | none |
| **LM Studio** (free, runs on your computer) | the loaded model's name | `http://localhost:1234/v1` | none |
| **Anything else** that speaks the OpenAI chat completions format (vLLM, Together, LocalAI…) | its model name | its `/v1` address | if it needs one |

The **Quick fill** buttons fill in the common ones. Press **Test it** to check the connection, then **Save**.

### Privacy and cost

- Settings and keys are saved **only on that device** (browser storage).
- Requests go **straight from your device** to the server you chose. Nothing passes through this project.
- Usage is billed to **your** key by **your** provider.
- What gets sent: the question or sac keywords, plus up to about 24 short passages from your text.

## Running a model on your own computer

**Ollama**

1. Install from [ollama.com](https://ollama.com) and run `ollama pull llama3.1`.
2. Allow the app to talk to it by setting the environment variable `OLLAMA_ORIGINS=*`, then restart Ollama.
   - Windows: `setx OLLAMA_ORIGINS "*"`, then quit and reopen Ollama.
   - macOS: `launchctl setenv OLLAMA_ORIGINS "*"`, then restart Ollama.
   - Linux (systemd): add `Environment="OLLAMA_ORIGINS=*"` to the service and restart it.
3. In the app: Quick fill → **Ollama (local)** → Test it → Save.

**LM Studio:** load a model, open the Developer tab, start the server with **CORS** enabled, then Quick fill → **LM Studio (local)** and type the model's name.

> Using a computer's local AI **from your phone**: replace `localhost` with the computer's address on your Wi-Fi (for example `http://192.168.1.20:11434/v1`), and have Ollama listen on all addresses (`OLLAMA_HOST=0.0.0.0`). Note that browsers block `http://` servers from `https://` pages; the Android app doesn't have that limit.

## For the CAK3D team: a default AI for the official deployment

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

## For the CAK3D team: where the AI code lives

In `src/cak3d-crawler.html`:

- `claudeSampler()` calls Claude through the official Anthropic SDK (bundled as `window.AnthropicSDK` by `scripts/build-web.mjs`).
- `openAiSampler()` streams from any OpenAI-compatible `/chat/completions` endpoint.
- Both return the same shape (`{ text, truncated }`, with `onText` streaming and an `AbortSignal`), so adding another provider means writing one more function like them and adding it to `useOwnAi()`.
- The prompts that ask for cited answers are in `summarizeSac()` and the Ask form handler.
