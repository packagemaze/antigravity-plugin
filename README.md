# PackageMaze for Antigravity

Connect Google Antigravity — across Antigravity App, Antigravity CLI, Antigravity IDE, and Remote Agents — to [PackageMaze](https://www.packagemaze.com) over Streamable HTTP MCP (`https://api.packagemaze.com/mcp`).

## What it does

- **Repository & CI setup:** Plan and review committed package-client configuration, Feeds, and short-lived OIDC CI access rules.
- **Dependency preflight & reporting:** Check candidate packages and versions against your Organization's Feed policies (Minimum Age, License, Install Scripts, Distribution Format, Yanked Artifact, and Security Advisory policies) before installing, and report lockfile changes.
- **Install troubleshooting:** Diagnose refused installs and explain which Feed rule or policy withheld a Package Version.
- **Feeds, packages & policies:** Inspect Feeds, search packages, check licenses, preview policy changes or Policy Overrides, and track Project dependencies and Agent Activity.

See the live tool catalog at `https://api.packagemaze.com/v1/mcp/tools` and the [agent connection guide](https://www.packagemaze.com/docs/connect-your-agent/).

## Prerequisites

- A [PackageMaze](https://www.packagemaze.com) account with access to at least one Organization.

## Authentication

This plugin connects to `https://api.packagemaze.com/mcp` using OAuth 2.0 with PKCE:

- **Antigravity App, CLI, and IDE:** Authenticates automatically via Client ID Metadata Documents (CIMD) and opens your browser to approve scoped Organization and Feed access.
- **Antigravity Remote Agents:** Authenticates via OAuth 2.0 Dynamic Client Registration when you connect the plugin.

Changes that widen access require explicit human approval through a confirmation link before taking effect.

## Local installation & validation

Validate and test this plugin locally with the Antigravity CLI:

```bash
agy plugin validate --strict .
agy plugin install .
```

## Documentation

- [PackageMaze documentation](https://www.packagemaze.com/docs/)
- [Connect your agent](https://www.packagemaze.com/docs/connect-your-agent/)
- [Cloud agents and sandboxes](https://www.packagemaze.com/docs/cloud-agents-and-sandboxes/)
- [Fix a failing install](https://www.packagemaze.com/docs/fix-a-failing-install/)
- [Live MCP tool catalog](https://api.packagemaze.com/v1/mcp/tools)
- Support: [support@packagemaze.com](mailto:support@packagemaze.com)
