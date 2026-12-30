# PackageMaze

Host, control, and track every package directly from Antigravity.

[PackageMaze](https://www.packagemaze.com) puts your private packages and public registries — npm, PyPI, NuGet, Maven, and Hex — behind one Feed. Every install follows the rules you set, and every version is on record.

## What you can do

- **Check dependencies before installing:** Preflight packages, versions, and licenses against your Organization's Feed policies before touching a lockfile.
- **Set up repositories and CI:** Configure package clients and short-lived OIDC CI access across your repositories without hand-editing registry files.
- **Fix refused installs fast:** Diagnose why a Package Version was held by a policy (release age, license, install scripts, yanked releases, or security advisories) and get a compliant version to use instead.
- **Track packages and Agent Activity:** Search Feeds, inspect Project dependencies and changes, and manage Feed policies with explicit human approval for any change that widens access.

## Get started

1. Install the **PackageMaze** plugin from the Antigravity Marketplace (or locally with `agy plugin install .`).
2. Sign in with your [PackageMaze](https://www.packagemaze.com) account in your browser and choose which Organizations and Feeds Antigravity can access.
3. Ask Antigravity to check a dependency, configure a repository, or diagnose an install failure.

## Local validation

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
