# Agent-Friendly Product Picker ChatGPT App

This folder is the native ChatGPT UI experiment for the Agent-Friendly Demo.

The GitHub Pages site proves the public website and agent-readable layer. This app is the next layer: an MCP server plus a web component that ChatGPT can render inside the conversation.

## What It Includes

- `server.js`: MCP server with `/mcp` endpoint.
- `public/product-picker.html`: iframe-rendered product picker component.
- `recommend_product` tool: chooses the best package from `../data/products.json`.
- `select_product` tool: updates the UI when a package card is selected.

## Install

```sh
cd apps-sdk
npm install
```

## Run Locally

```sh
npm start
```

The server listens at:

```text
http://localhost:8787/mcp
```

## Test With MCP Inspector

```sh
npx @modelcontextprotocol/inspector@latest --server-url http://localhost:8787/mcp --transport http
```

## Connect To ChatGPT

ChatGPT needs a public HTTPS URL for the MCP endpoint during development.

```sh
ngrok http 8787
```

Then add this connector URL in ChatGPT developer mode:

```text
https://YOUR-NGROK-SUBDOMAIN.ngrok.app/mcp
```

In ChatGPT:

1. Enable developer mode in Settings -> Apps & Connectors -> Advanced settings.
2. Create a connector with the HTTPS `/mcp` URL.
3. Add the connector to a new chat.
4. Ask: `Which website package should I buy if I need to launch this weekend?`

## Why This Is Different From GitHub Pages

The static site can guide an assistant with `llms.txt`, `agent.json`, and JSON endpoints.

This app can register tools and a component resource through MCP so ChatGPT can render the product picker UI inside the chat.
