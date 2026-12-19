# Letra for Hermes Agent

Your own writing voice in Hermes Agent. Ask for a post, a newsletter, a thread or a reply, and the draft comes back sounding like you instead of like the model behind your agent. Change it, and Letra learns from the edit.

This folder is a portable Agent Plugins v1 package for [Hermes Agent](https://hermes-agent.nousresearch.com): `plugin.json`, `mcp.json` and the skill in `skills/letra/`. The server is Letra's remote MCP server at `https://letra.link/mcp`, hosted by Letra. This repository holds its description, not its source.

## Install

```bash
hermes plugins install letra --enable
```

The first time Hermes uses a Letra tool, your browser opens letra.link: sign in and allow it. Then ask Hermes: "How complete is my Letra ID?"

You need a Letra ID, your writing voice: [claim your name at letra.link](https://letra.link/signup). It's free.

## What the plugin does on your machine

- Every tool call goes to Letra's hosted server at `letra.link` and acts on the Letra ID you sign in to. The tools come from that server, so they can change without a new version of this package.
- Sign-in runs `mcp-remote@0.1.49` through `npx` (Node.js and npm required). It opens your browser and a local callback port the first time, and keeps the sign-in under `~/.mcp-auth`. There is no key in the package or in Hermes's config.
- The package marks the server `untrusted`, so Hermes asks before every call to it, read-only tools included, and refuses them where nobody can answer (cron, unattended runs). Writing and rewriting use your plan's monthly Letra writes.
- Letra returns text to the chat and publishes nothing anywhere. Rules found in your edits wait until you keep or drop them.
- No code, binaries, telemetry or self-updater in the package.

On a machine without a browser, skip the plugin and add the server to Hermes's `config.yaml` with a personal key from the AI apps page of your Letra ID, kept in `~/.hermes/.env` as `LETRA_API_KEY`:

```yaml
mcp_servers:
  letra:
    url: "https://letra.link/mcp"
    headers:
      Authorization: "Bearer ${LETRA_API_KEY}"
    trust: untrusted
```

## Tools

Every input and answer is in the [MCP docs](https://letralayer.com/docs/mcp). The skill in `skills/letra/` is a copy of [`skills/letra/SKILL.md`](../skills/letra/SKILL.md) in the repository root: the root file is the source.

## Help

- Help center: [letralayer.com/help](https://letralayer.com/help)
- Setup for every app: [letralayer.com/integrations](https://letralayer.com/integrations)
- Support: support@letralayer.com
- [Privacy Policy](https://letralayer.com/privacy) and [Terms](https://letralayer.com/terms)

Letra is made by Piik Labs AB in Göteborg, Sweden.
