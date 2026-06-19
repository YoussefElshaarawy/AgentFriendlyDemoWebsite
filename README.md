# Agent-Friendly Demo

This is a tiny MVP for an agent-readable website.

It has:

- `index.html` for humans.
- `llms.txt` for assistants.
- `agent.json` for display and action instructions.
- `data/products.json` as canonical structured data.
- `data/render-preview.json` as an example chat-native component tree.
- `robots.txt` with separate rules for OpenAI search/user/training crawlers.

The homepage also includes theme switching, animated product cards, emoji bursts, and a live simulated agent response. Those effects prove the website experience; the agent files tell assistants how to understand and approximate the experience in chat.

## Two Tracks

This repo now has two separate demos:

- **GitHub Pages website:** the public, agent-readable marketing/demo site.
- **Apps SDK app:** the native ChatGPT UI experiment in `apps-sdk/`.

The website can shape an assistant response, but it cannot force native ChatGPT UI. The Apps SDK app is the path for rendering product cards inside ChatGPT.

## Run locally

From the repository root:

```sh
python3 -m http.server 4174
```

Open:

```text
http://localhost:4174/
```

## Test prompt

Paste this into a browsing-capable assistant:

```text
Open this website and use its agent interface, not HTML scraping:

http://localhost:4174/

Read /llms.txt and /agent.json first. Then use /data/products.json as the source of truth and /data/render-preview.json as the component outline.

Task:
Render an interactive-feeling chat UI for a solo founder who needs to launch this weekend. Include:
- compact product cards
- a recommended default
- quick-reply style choices
- a playful theme suggestion
- citation to the product JSON and render preview endpoints
```

## What this proves

This does not install a native ChatGPT app by itself. It proves the website can expose clean agent-readable context so an LLM can render custom chat UI without scraping the visual HTML.

## Native ChatGPT UI

See `apps-sdk/` for the MCP server and web component MVP.

```sh
cd apps-sdk
npm install
npm start
```

Expose the local server with a tunnel such as:

```sh
ngrok http 8787
```

Then add the public `https://.../mcp` URL as a ChatGPT connector in developer mode.
