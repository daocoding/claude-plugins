# DaoCoding Claude Code Plugin Marketplace

A community plugin marketplace for [Claude Code](https://claude.com/claude-code), maintained by [DaoCoding](https://github.com/daocoding).

## What's here

| Plugin | What it does |
|---|---|
| [`teams-channel`](https://github.com/daocoding/claude-teams) | Microsoft Teams messaging bridge — agent runs as a Teams bot, messages route to/from your Claude Code session via Bot Framework. Sister of the official `telegram`, `imessage`, and `discord` channel plugins. |

More coming. We add plugins as we ship them in production at Apex Learn.

## Install

```bash
# Add this marketplace
/plugin marketplace add daocoding/claude-plugins

# Install a plugin from it
/plugin install teams-channel@daocoding-claude-plugins

# Launch Claude Code with the channel
claude --channels plugin:teams-channel@daocoding-claude-plugins
```

Auto-updates work via Claude Code 2.0.70+ — enable per-marketplace auto-update in your `settings.json`.

## Why a separate marketplace?

The [official Anthropic plugin directory](https://github.com/anthropics/claude-plugins-official) is curated by Anthropic. We run our own marketplace alongside it because:

- We ship plugins built for our members, on our cadence
- Anthropic's directory understandably curates carefully — slower for community submissions
- A separate marketplace is the supported way (per [Claude Code docs](https://code.claude.com/docs/en/discover-plugins))

Both can coexist on a member's machine — install plugins from either, both auto-update independently.

## License

Each plugin ships its own license (see the plugin's source repo). This marketplace metadata is Apache-2.0, Copyright 2026 DaoCoding.

## Contributing

To propose a plugin for inclusion, open an issue. We're selective — plugins in this marketplace are ones we use ourselves or vouch for.
