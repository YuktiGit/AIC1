# c1-connector-builder (Hermes plugin)

Connects Hermes Agent to the C1 (ConductorOne) MCP server and adds a guided
skill for building, testing and handing off custom connectors.

## Contents

```
plugin.json                                  # manifest; marks the c1 server untrusted, 900s timeout
mcp.json                                     # C1 MCP server (streamable-http)
skills/c1-connector-builder/SKILL.md         # end-to-end authoring workflow and rules
skills/c1-connector-builder/references/intake-form.md
```

## Before publishing

1. Set your tenant URL in `mcp.json`: replace `your-tenant` with your tenant
   name. For the EU instance use `https://<tenant>-mcp.c1eu.ai/v1`.
   Find the exact URL in C1 under your profile > AI & API > AI connections.
2. A Super Admin must enable AI > C1 Gateway > Settings in C1.

## Install

```bash
hermes plugins install <owner>/<repo> --enable
hermes mcp login c1          # browser OAuth as yourself
```

Then in a Hermes session run `/reload mcp` and check that the `c1` tools
(including the connector authoring tools) are listed.

Local testing without a repo:

```bash
hermes plugins validate ./c1-connector-builder
cp -R ./c1-connector-builder ~/.hermes/plugins/
hermes plugins enable c1-connector-builder
```

## Different tenant or auth

Add a same-name server in `~/.hermes/config.yaml`. It replaces the plugin's URL
but keeps the untrusted gate:

```yaml
mcp_servers:
  c1:
    url: "https://<tenant>-mcp.conductor.one/v1"
    auth: oauth
```

## Usage

Ask Hermes: "Use the c1-connector-builder skill to build a connector for <app>."

## Security

- No credentials are stored in this repo. Connector credentials are entered in
  C1's secure form, never in chat.
- Every C1 MCP tool call requires your approval (`trust: untrusted`).
- Approval and activation of a connector must be done by a Super Admin in C1.
