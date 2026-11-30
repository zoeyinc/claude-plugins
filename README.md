# Zoey plugins for Claude

This repository is Zoey's Claude plugin marketplace. It currently holds one plugin, **zoey-b2b**, which helps Zoey merchants turn order emails into Zoey drafts, orders and quotes.

In claude.ai or the desktop app, add it under **Customize › Plugins › Add › Add marketplace** with this repository's URL, then install **Zoey B2B** (`zoey-b2b`). Turn on **Sync automatically** to receive updates as Zoey publishes them.

See [plugins/zoey-b2b/README.md](plugins/zoey-b2b/README.md) for what the plugin does, what it needs and what data it uses.

## Releasing a change
1. Edit the files under `plugins/zoey-b2b/`.
2. Raise `version` in `plugins/zoey-b2b/.claude-plugin/plugin.json` and add a line to `CHANGELOG.md`.
3. Run `claude plugin validate ./plugins/zoey-b2b` and `claude plugin validate .`.
4. Merge to `main`. Marketplace users get it on their next update check; the directory listing scans and publishes it.

In Claude Code: `/plugin marketplace add zoeyinc/claude-plugins`, then `/plugin install zoey-b2b@zoey`
