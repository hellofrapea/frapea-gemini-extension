# Frapea

Edit videos with AI in Frapea, a free video editor in your browser: cut by transcript, remove silences, add captions, music, sound effects and voiceovers.

Works as an **Antigravity plugin** and as a **Gemini CLI extension**. It connects your agent to the remote MCP server at `https://app.frapea.com/mcp`. No account or API key needed.

## Install

Antigravity CLI:

```
agy plugin install https://github.com/hellofrapea/frapea-gemini-extension
```

Gemini CLI:

```
gemini extensions install https://github.com/hellofrapea/frapea-gemini-extension
```

Or add the server to any MCP client yourself:

```json
{ "mcpServers": { "frapea": { "serverUrl": "https://app.frapea.com/mcp" } } }
```

## Use

1. Open https://app.frapea.com in desktop Chrome or Edge.
2. Ask your agent, for example: "Connect to Frapea and make a 30-second vertical short from my interview with captions."
3. The agent asks for the pairing code under "Connect your AI" in Frapea, or gives you a link to open.

## Try

- Connect to Frapea and cut the silences and filler words from my interview
- Make a 30-second vertical short from my video with animated captions
- Add background music and a whoosh sound on each transition

More: https://frapea.com/mcp
