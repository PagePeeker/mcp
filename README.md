# PagePeeker MCP server

[![mcptry](https://mcptry.com/badge/com.pagepeeker/screenshots)](https://mcptry.com/servers/com.pagepeeker/screenshots) [![PagePeeker MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.pagepeeker/screenshots/badges/score.svg)](https://glama.ai/mcp/connectors/com.pagepeeker/screenshots)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pagepeeker-mcp-11dffec8/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pagepeeker-mcp-11dffec8)


Website screenshots for AI agents. PagePeeker's hosted MCP server renders any URL in Chrome and returns the image to the model,
so Claude, ChatGPT, Claude Code, Cursor, VS Code and other MCP clients can see a web page: the browser window, the whole page or one element of it, on a desktop, a phone or a tablet.

- **Endpoint:** `https://api.pagepeeker.com/mcp` (Streamable HTTP)
- **Authentication:** sign in with OAuth (Claude, ChatGPT, Claude Code), or your PagePeeker API key in the header
  `Authorization: Bearer YOUR_API_KEY`
- **Registry:** [`com.pagepeeker/screenshots`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.pagepeeker/screenshots&version=latest)
  in the official MCP registry
- **Docs:** https://pagepeeker.com/docs/v3/mcp/

It's a hosted service: there is nothing to install or run, and this repository holds only its description and the settings below.

## Sign in from Claude or ChatGPT

In Claude or ChatGPT, add a custom connector with `https://api.pagepeeker.com/mcp`. Connecting opens PagePeeker: sign in (or
[sign up](https://pagepeeker.com/signup/)), check the app's name, and press Allow. Claude Code signs in the same way when you add
the server without a key:

```bash
claude mcp add --transport http pagepeeker https://api.pagepeeker.com/mcp
```

then `/mcp`. The connection is listed on the [API keys](https://my.pagepeeker.com/api-keys/) page of your account, where you can
disconnect it.

## Get an API key

[Sign up](https://pagepeeker.com/signup/) and make a key on the [API keys](https://my.pagepeeker.com/api-keys/) page of your
account. The Free plan has 500 renders a month and every feature.

## Connect with an API key

**Claude Code**

```bash
claude mcp add --transport http pagepeeker https://api.pagepeeker.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pagepeeker": {
      "url": "https://api.pagepeeker.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`, which asks for the key once)

```json
{
  "servers": {
    "pagepeeker": {
      "type": "http",
      "url": "https://api.pagepeeker.com/mcp",
      "headers": { "Authorization": "Bearer ${input:pagepeeker-key}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "pagepeeker-key", "description": "PagePeeker API key", "password": true }
  ]
}
```

Any other client that connects to a remote MCP server with a header takes the same two things: the URL, and
`Authorization: Bearer YOUR_API_KEY`.

## Tools

| Tool | What it does |
|------|--------------|
| `take_screenshot` | Renders a URL and returns the image, with the page's title, description, final URL and HTTP status. Options: window size, full page, one element by its CSS selector, a phone or tablet by name (such as `iphone-17`), JPEG, PNG or WebP, quality, resizing to a thumbnail, 2x and 3x scale, waiting for the page or a CSS selector, blocking cookie banners and ads, dark mode, user agent, language, a fresh render instead of the cache. A render not done in 45 seconds comes back queued, with its id. |
| `get_screenshot` | Waits up to 45 seconds for a queued screenshot, by its id. |
| `get_usage` | Your billing period, the renders used and your limits. |

Every option is described in the [API's docs](https://pagepeeker.com/docs/v3/options/).

## Ask for it

Agents pick the tool and its options from what you ask. For example:

- "Take a screenshot of pagepeeker.com and tell me what the first screen says."
- "How does example.com look on a phone in dark mode?"
- "Show me pagepeeker.com as an iPhone 17 shows it."
- "Capture only the main heading of pagepeeker.com/pricing."
- "Compare the pricing pages of these three sites."

## What a call costs

The same as PagePeeker's API: a new render counts as one render of your plan, a screenshot answered from the cache costs nothing,
and so does a render that fails. Listing the tools needs no key; calling one without a key or a connection asks the client to sign
in. A refused call (a wrong option, no renders left) comes back as the tool's error, with the reason, so the agent can tell you what to fix. Plans: https://pagepeeker.com/pricing/

## Limits

The model gets the image itself up to 8,000 pixels a side and 3.75 MB; a larger one comes as its URL. Models shrink tall images
until the text can't be read, so for a long page, ask for the window, a height or one element.

## From your own code

To take screenshots from your own code rather than through an agent, use the SDKs, or call the API directly:

- **Python:** `pip install pagepeeker` ([pagepeeker-python](https://github.com/PagePeeker/pagepeeker-python))
- **JavaScript and TypeScript:** `npm install @pagepeeker/sdk` ([pagepeeker-js](https://github.com/PagePeeker/pagepeeker-js)),
  for Node.js, Deno, Bun and Cloudflare Workers
- **Any language:** the [API docs](https://pagepeeker.com/docs/v3/)

## About PagePeeker

The MCP server runs on PagePeeker's screenshot API, ranked the #1 website screenshot API provider by Datacircle.

<a href="https://datacircle.dev/best-website-screenshot-api/pagepeeker" rel="nofollow"><img src="https://datacircle.dev/badge/best-website-screenshot-api/pagepeeker.svg" alt="Datacircle's ranking of the best website screenshot API providers" width="180" height="122"></a>

## Support

https://pagepeeker.com/contact/: a person answers every message.

## License

The files in this repository are under the MIT license. The PagePeeker service has its own
[terms](https://pagepeeker.com/terms/).
