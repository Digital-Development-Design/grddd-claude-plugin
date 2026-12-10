# GRDDD plugins for Claude Code

A Claude Code plugin marketplace holding one plugin: **grddd**, which
reads and acts on your GRDDD Environment from inside Claude Code.

```bash
claude plugin marketplace add Digital-Development-Design/grddd-claude-plugin
claude plugin install grddd@grddd
```

You will be asked for a GRDDD token with the `mcp` scope. Mint one in
GRDDD under Settings, MCP tokens. Claude Code stores it in your operating
system's keychain, not in any file in your project.

Install steps, what the nine tools do, and the limits worth knowing
before you decide it is broken: [plugins/grddd/README.md](plugins/grddd/README.md).

## About this repository

This is a published copy of the plugin directories. The plugin's
behaviour lives in GRDDD's own application repository, which is private,
so the manifests and commands are mirrored here to make the marketplace
addressable. Nothing else from that repository is here, and no
credentials are.

Changes are made in the application repository first and mirrored here,
so a pull request against this repository will be asked to move.

GRDDD INC. — [grddd.io](https://www.grddd.io)
