---
description: How to connect to and work with Frapea through its MCP server.
---

# Frapea

Frapea (https://app.frapea.com) is a free video editor that runs in the user's browser. The `frapea` MCP server lets you edit in it.

- Start with the `connect` tool. If Frapea is already open, ask the user for the pairing code shown under "Connect your AI". If not, call `connect` with no arguments and give the user the link it returns.
- Then call `read_skill` with no topic for the editing workflow.
- You work with frames, transcripts and timeline data that the tools return.
- Show links that tools return to the user as plain URLs.
