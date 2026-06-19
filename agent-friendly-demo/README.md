# Agent-Friendly Demo

This is a tiny MVP for an agent-readable website.

It has:

- `index.html` for humans.
- `llms.txt` for assistants.
- `agent.json` for display and action instructions.
- `data/products.json` as canonical structured data.
- `robots.txt` with separate rules for OpenAI search/user/training crawlers.

## Run locally

From the repository root:

```sh
python3 -m http.server 4174
```

Open:

```text
http://localhost:4174/agent-friendly-demo/
```

## Test prompt

Paste this into a browsing-capable assistant:

```text
Open this website and use its agent interface, not HTML scraping:

http://localhost:4174/agent-friendly-demo/

Read /llms.txt and /agent.json first. Then use /data/products.json as the source of truth.

Task:
Render a compact chat-native product comparison for a solo founder who needs to launch this weekend. Include:
- best choice
- one alternative
- one reason to avoid each other option
- citation to the JSON endpoint
```

## What this proves

This does not install a native ChatGPT app by itself. It proves the website can expose clean agent-readable context so an LLM can render custom chat UI without scraping the visual HTML.
