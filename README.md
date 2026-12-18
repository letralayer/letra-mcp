# Letra MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-letralayer-letra-mcp-2263220f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-letralayer-letra-mcp-2263220f)

Your own writing voice in the AI apps you write with. Ask for a post, a newsletter, a thread or a reply, and the draft comes back sounding like you instead of like the model behind your app. Change it, and Letra learns from the edit.

Letra Layer is the writing layer for AI. This is its remote MCP server.

- Server URL: `https://letra.link/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 with PKCE (dynamic client registration or a client ID metadata document). Apps without sign-in send a personal key as a Bearer header.
- Website: [letralayer.com](https://letralayer.com)

The server is hosted by Letra. This repository holds its description, not its source.

## What you can ask

- "Write a LinkedIn post about our studio closing for the holidays from 20 December to 6 January."
- "Make this sound like me: some thoughts I jotted down about pricing."
- "Turn this into a LinkedIn post and a newsletter paragraph."
- "Check this draft for robotic patterns before I send it."
- "Set up my Letra ID from a few things I wrote."
- "What does Letra know about how I write?"

## Before you start

You need a Letra ID, your writing voice: [claim your name at letra.link](https://letra.link/signup). It's free. Give it a few things you wrote, or your website, from the chat or on letra.link, and Letra builds your voice from them.

## Connect

### Claude

[Add Letra from Claude's directory](https://claude.ai/directory/letra), press Connect, sign in to letra.link and allow it.

### Claude Code

```bash
claude mcp add --transport http letra https://letra.link/mcp
```

Type `/mcp` and sign in to letra.link to allow it.

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json` in your workspace, or to your user MCP configuration:

```json
{
  "servers": {
    "letra": {
      "type": "http",
      "url": "https://letra.link/mcp"
    }
  }
}
```

### Cursor

Add this to your `mcp.json`. Cursor opens letra.link to sign you in.

```json
{
  "mcpServers": {
    "letra": {
      "url": "https://letra.link/mcp"
    }
  }
}
```

### Any other app or agent

Any app that speaks MCP over Streamable HTTP connects with `https://letra.link/mcp`. Apps with OAuth sign in on their own. For one that can't, make a personal key on the AI apps page of your Letra ID, keep it in `LETRA_API_KEY` and send it as `Authorization: Bearer`. Never write the key into a file you share.

```json
{
  "mcpServers": {
    "letra": {
      "type": "http",
      "url": "https://letra.link/mcp",
      "headers": { "Authorization": "Bearer ${LETRA_API_KEY}" }
    }
  }
}
```

Setup for each app, ChatGPT and Grok included, is at [letralayer.com/integrations](https://letralayer.com/integrations).

## Tools

| Tool | What it does |
| --- | --- |
| `write_as_me` | Writes something new in your voice from your brief |
| `rewrite_as_me` | Makes text you wrote sound like you |
| `adapt_for_channels` | Writes one text again for each place you write |
| `score` | Checks a draft against your voice and answers its Letra Score, 0 to 100 |
| `check_writing` | Checks any text for robotic patterns, no Letra ID needed |
| `voice_strength` | Says how complete your Letra ID is and what to add next |
| `add_samples` | Adds writing you did, how you write and words you never use |
| `import_website` | Reads your own website into your Letra ID |
| `build_voice` | Builds your voice from what your Letra ID holds |
| `learn` | Records your edit to a draft |
| `list_rules` | Lists the rules Letra found, waiting for you |
| `review_rules` | Keeps or drops rules, as you decide |
| `voice_summary` | Describes how you write in a few sentences |
| `list_channels` | Lists the places you write with a voice of their own |
| `get_usage` | Shows this month's Letra writes |

Prompts: Set up my Letra ID, Write as me, Check this.

Every input and answer is in the [MCP docs](https://letralayer.com/docs/mcp).

## What your AI app can do with your Letra ID

Your app gets the writing. Your voice stays in Letra: it is never handed over for another model to write from. Letra returns text to the chat and publishes nothing anywhere. Rules found in your edits wait until you keep or drop them. Disconnect an app any time from the AI apps page on letra.link.

## Agent skill

[`skills/letra/SKILL.md`](skills/letra/SKILL.md) teaches an agent to connect this server and use its tools well. Install it with:

```bash
npx skills add letralayer/letra-mcp --skill letra
```

## Gemini CLI

This repository is also a [Gemini CLI](https://geminicli.com) extension: `gemini-extension.json` adds the server and loads the skill as context.

```bash
gemini extensions install https://github.com/letralayer/letra-mcp
```

Start Gemini CLI and run `/mcp auth letra`: your browser opens letra.link, sign in and allow it. Every tool call goes to Letra's hosted server and acts on the Letra ID you sign in to. Gemini CLI keeps the sign-in under `~/.gemini`. There is no key, code or telemetry in the extension.

## Help

- Help center: [letralayer.com/help](https://letralayer.com/help)
- Developer docs: [letralayer.com/docs/mcp](https://letralayer.com/docs/mcp)
- Support: support@letralayer.com
- [Privacy Policy](https://letralayer.com/privacy) and [Terms](https://letralayer.com/terms)

Letra is made by Piik Labs AB in Göteborg, Sweden.
