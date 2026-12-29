# Huayu Yuandian Legal Data

[中文](./README.md)

Source repository：[yuandian-ailaw/yuandian_dsh_plugin](https://github.com/yuandian-ailaw/yuandian_dsh_plugin) · [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

`huayu-yuandian-legal-data` connects the aggregated [Yuandian Open Platform](https://open.chineselaw.com/) MCP endpoint to DeepSeek Harness. It also bundles four official skills for PRC legislation, court cases, company data, and securities compliance.

Current version: `0.1.13`. It supports DeepSeek Harness `>=0.2.2-rc.1 <0.2.3-0 || 0.2.3-alpha.3 || 0.2.3-alpha.4 || >=0.3.0-rc.2 <0.3.1-0 || 0.3.0-alpha.1 || >=0.4.0-rc.1 <0.4.1-0 || 0.4.0-alpha.3` and requires Node.js `>=24.9.0`.

The original project code is MIT-licensed. The bundled skills and brand logo are separately licensed and are not covered by MIT. See [LICENSES.md](./LICENSES.md) before redistributing or modifying package contents.

## Capabilities and boundaries

- Connects to `https://open.chineselaw.com/mcp` by default.
- Supports OAuth Authorization Code with PKCE S256 and API keys stored by the Harness credential service.
- Requires HTTPS for every non-loopback MCP endpoint.
- Registers tools as `mcp__yuandian__<original-name>`.
- Handles bounded tool pagination, list-change notifications, generation recovery, bounded reconnects, timeouts, and cancellation.
- Bridges MCP tools only; resources and prompts are not currently exposed.
- Does not replay a tool call that failed during reauthorization.

## Install from npm

The development and validation baseline is DSH `0.2.2-rc.1`. The range admits subsequent candidates and the stable release in the same `0.2.2` series; range matching does not imply runtime validation. For DSH `0.2.1`, use plugin `0.1.7`. Within 0.2.3, only `0.2.3-alpha.3` and `0.2.3-alpha.4` are additionally admitted; that host requires Node.js `^24.22.3 || >=26.13.1`. Other 0.2.3 versions require reassessment. Isolated tests passed against RC.5 and Alpha.3; Alpha.3 host startup, settings page and authentication dialog were also checked. Installation, settings, authentication dialog and removal were verified on 0.3.0-rc.2 and 0.3.0-alpha.1. Live service authorization was not tested.

```sh
dsh plugin --profile web add huayu-yuandian-legal-data@0.1.13
```

Without a global Harness installation:

```sh
npx @deepseek-ai/dsh@0.2.2-rc.1 plugin --profile web add huayu-yuandian-legal-data@0.1.13
```

## Install from source

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm build
dsh plugin --profile web add /absolute/path/to/this-repository
```

Install a maintainer-provided tarball with:

```sh
dsh plugin --profile web add /absolute/path/to/huayu-yuandian-legal-data-0.1.13.tgz
```

## Authentication

The settings page lets a user start OAuth authorization or save an API key. Secrets are never echoed back into the UI and are not written to plugin configuration or logs.

The default bundle configuration is:

```yaml
endpoint: https://open.chineselaw.com/mcp
serverName: yuandian
auth:
  mode: auto
  callbackPort: 1455
  openBrowser: true
  timeoutMs: 300000
httpTimeoutMs: 60000
toolCallTimeoutMs: 60000
failOnStartupError: false
reconnect:
  enabled: true
  initialDelayMs: 500
  maxDelayMs: 30000
  maxAttempts: 10
```

If the initial MCP connection fails, the plugin stays active by default. In auto mode you can retry OAuth or update the API key without restarting DSH. Set `failOnStartupError: true` to require a successful startup.

The OAuth callback listener binds only to `127.0.0.1`, validates the exact path and state, and adds restrictive browser security headers. Removing local authorization does not revoke a remote token when the provider does not advertise a revocation endpoint.

## Data, billing, and privacy

- Tool calls send search parameters to the configured Yuandian Open Platform endpoint. Do not include unrelated secrets or sensitive personal data in a query.
- Accounts, subscriptions, quotas, billing, and server-side data processing remain subject to the platform's own terms.
- The plugin adds no independent telemetry. DeepSeek Harness and the surrounding runtime may have their own logging and telemetry policies.
- Legal data should be checked for source, currency, and scope before reliance; tool output is not an unreviewed legal opinion.

## Development

```sh
pnpm check
pnpm test:coverage
pnpm build
pnpm verify:artifact
pnpm pack --dry-run
```

Tests use in-memory credentials, fake OAuth services, and local fake MCP servers. Do not use real accounts in automated tests.

See [CONTRIBUTING.md](./CONTRIBUTING.md), [SECURITY.md](./SECURITY.md), and [CHANGELOG.md](./CHANGELOG.md) for project policies.

DSH 0.2.1 gives stored credentials precedence over ambient sources. Removing a stored value can expose an environment fallback. The plugin checks the effective state after removal and reports remaining credentials instead of claiming cancellation or switching to OAuth.
