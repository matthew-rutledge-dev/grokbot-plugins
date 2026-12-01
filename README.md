# grokbot-plugins

An unofficial, self-hosted [Grok Build](https://docs.grok.com/build/features/skills-plugins-marketplaces) plugin marketplace for three Grok Bot plugins by [Matthew Rutledge](https://github.com/matthew-rutledge-dev).

This catalog is not the official [xAI plugin marketplace](https://github.com/xai-org/plugin-marketplace). Each plugin also has an open submission there, still pending review:

- [`grokbot-discord-fleet`](https://github.com/xai-org/plugin-marketplace/pull/1088)
- [`grokbuild-grokbots`](https://github.com/xai-org/plugin-marketplace/pull/1742)
- [`grokbot-vehicle-fleet`](https://github.com/xai-org/plugin-marketplace/pull/1787)

Until those are merged, you can add this marketplace and install the plugins from it. The pinned commits in [`.grok-plugin/marketplace.json`](.grok-plugin/marketplace.json) match the SHAs under review in those pull requests.

## Install

Requires the [Grok Build CLI](https://docs.grok.com/build/agents-window/help/getting-started/install) (`grok`). Add this marketplace, then install the plugins you want:

```bash
grok plugin marketplace add matthew-rutledge-dev/grokbot-plugins

grok plugin install grokbot-discord-fleet --trust
grok plugin install grokbuild-grokbots --trust
grok plugin install grokbot-vehicle-fleet --trust
```

You can also pass the full repository URL to `marketplace add`:

```bash
grok plugin marketplace add https://github.com/matthew-rutledge-dev/grokbot-plugins.git
```

`--trust` is required. Plugins can run skills, hooks, and MCP servers on your machine, so only install from sources you trust. After install, follow each plugin's README for configuration and any post-install steps. Each installer uses their own tokens and endpoints; this marketplace does not provide shared credentials or infrastructure.

List sources and plugins with `grok plugin marketplace list`. Refresh this catalog later with `grok plugin marketplace update matthew-rutledge-dev-plugins`.

## Plugins

### [grokbot-discord-fleet](https://github.com/matthew-rutledge-dev/grokbot-discord-fleet)

One Discord fleet MCP server plus skills for Grok Build. Check bot health, guilds, channels and an optional self-hosted bridge, read channel history, and run confirm-gated Discord post and moderation actions with your own Discord bot token. Optional read-only mode hides the write tools. Does not include the wake bridge.

### [grokbuild-grokbots](https://github.com/matthew-rutledge-dev/grokbuild-grokbots)

One grokbots MCP server plus setup skills that let Grok Build (or Cursor) wake a Grok Bot or send it a prompt through that bot's own webhook-triggered routine. Keeps a roster of bots, gates every send behind confirm=true, and has an optional read-only mode. Each installer uses their own routine URL and key.

### [grokbot-vehicle-fleet](https://github.com/matthew-rutledge-dev/grokbot-vehicle-fleet)

One vehicle-fleet MCP server plus skills for Grok Build. Read vehicle status (battery, charge, climate, doors, tires, location) and energy-site status through the official Fleet API, using your own developer app, OAuth tokens and command proxy. Read-only by default; optional confirm-gated vehicle and energy-site commands. Community plugin, not affiliated with Tesla.

## License

MIT. Copyright (c) 2026 Matthew Rutledge. See [LICENSE](LICENSE). The GitHub account is [matthew-rutledge-dev](https://github.com/matthew-rutledge-dev).
