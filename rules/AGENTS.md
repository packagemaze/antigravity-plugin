# PackageMaze Guardrails

When working in a repository configured to install or publish packages through PackageMaze:

- **Preflight before changing dependencies:** Before adding or updating a package, call `preflight_dependencies` to check Feed policies and use the advised compliant version.
- **Report lockfile changes:** After installing or updating dependencies, report the resulting lockfile facts with `report_dependency_changes`.
- **Never bypass a Feed refusal:** If a Feed holds or refuses a Package Version, do not switch to a public registry, override registry config, or alter lockfile hashes to force an install. Call `diagnose_failure` to identify the blocking policy, then pick a compliant version or request a Policy Override for human approval.
- **Keep credentials out of repositories:** Never commit PackageMaze Token secrets or embed raw tokens in tracked config files, scripts, or logs. Prefer short-lived OIDC CI access rules or trusted credential stores.
- **Respect human approvals:** When a PackageMaze tool returns a confirmation link for an access-widening change, present the link to the user rather than working around the check.
