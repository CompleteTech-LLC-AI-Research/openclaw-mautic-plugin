<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="openclaw-mautic-plugin by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech AI Research** · [All repositories](https://github.com/CompleteTech-LLC-AI-Research) · [Docs](docs/) · [Contributing](https://github.com/CompleteTech-LLC-AI-Research/.github/blob/main/CONTRIBUTING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# Mautic Control for OpenClaw

<!-- showcase:badges:start -->
![Language JavaScript](https://img.shields.io/badge/language-JavaScript-1E3A8A)
![Type Plugin](https://img.shields.io/badge/type-Plugin-005ADD)
![License MIT](https://img.shields.io/badge/license-MIT-64748B)
[![CI](https://github.com/CompleteTech-LLC-AI-Research/openclaw-mautic-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/CompleteTech-LLC-AI-Research/openclaw-mautic-plugin/actions/workflows/ci.yml)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=231d55ef5f353f14a0ad329ef85d63c07d6523bcaecd28be0135ccd2d0395506 -->
**OpenClaw plugin for controlled Mautic CRM operations: typed API tools, webhooks and guarded maintenance**
<!-- showcase:tagline:end -->

</div>

---

## About

Controlled Mautic CRM operations from OpenClaw: typed API tools, webhook discovery, conservative console maintenance, and guarded workspace staging.

Status: pre-1.0 (package version `0.1.14`), published on ClawHub. It is for operators who let an OpenClaw agent work in a Mautic 7.x instance and want that access narrow and policy-gated.

[![CI](https://github.com/CompleteTech-LLC-AI-Research/openclaw-mautic-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/CompleteTech-LLC-AI-Research/openclaw-mautic-plugin/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)](LICENSE)

![Mautic Control overview](docs/openclaw-mautic-control.png)

| Package | Runtime | Mautic Target | OpenClaw |
| --- | --- | --- | --- |
| `@completetech/openclaw-mautic-plugin` | `mautic-control` | Mautic 7.x, tested with `7.1.1` | `>=2026.5.22` |

## Install

```bash
openclaw plugins install clawhub:@completetech/openclaw-mautic-plugin
```

After installation, configure the non-secret connection settings in OpenClaw and provide Mautic credentials through environment variables or your platform secret store.

## Quick Start

1. Set `baseUrl` to your authorized Mautic instance. Provide API credentials through your approved secret store.
2. Enable `mautic_status` for the intended OpenClaw agent, then call it to check reachability and the effective policy.
3. Add API tools only when the agent needs them. Keep console automation and workspace writes disabled for the initial connection check.

## Usage

Use the status tool before your first CRM request. Webhook discovery lists supported event names. The [tool reference](#tools) explains which tools require credentials and which capabilities need explicit opt-in.


## Notes

### What You Can Do

| Workflow | Tools | Default Safety |
| --- | --- | --- |
| Check Mautic reachability and policy | `mautic_status` | Read-only status check |
| Work with Mautic API resources | `mautic_request`, `mautic_entity` | Credentials required, API paths only |
| Discover webhook trigger names | `mautic_webhook_triggers` | Credentials required (calls `/api/hooks/triggers`) |
| Run maintenance commands | `mautic_console` | Optional bridge, allowlisted commands only |
| Stage import/export files | `mautic_workspace_file` | Off by default, bounded to one workspace root |

### Good Fits

- Inspect Mautic health before generating CRM workflow documents.
- Read or update contacts, companies, segments, campaigns, emails, forms, webhooks, and related API entities through policy-gated calls.
- Confirm available webhook events before designing automations.
- Run narrow Mautic maintenance or automation jobs from a private console bridge when an operator enables them.
- Stage CSV, JSON, or Markdown files in a dedicated workspace directory.

### Conservative by Default

The plugin starts narrow. API access requires credentials, maintenance commands are off, automation jobs are off, and workspace read/write are off until explicitly enabled.

| Capability | Default | Enable Only When |
| --- | --- | --- |
| Mautic API | Available after credentials | The agent is allowed to operate this Mautic instance |
| Console bridge | Status-only | A trusted operator needs allowlisted console commands |
| Automation jobs | Off | Campaign, segment, or webhook jobs are intentional |
| Workspace read/write | Off | A dedicated staging directory is configured |
| Filesystem boundary | Always on | Every path must remain under `allowedWorkspaceRoot` |

### Production Setup

| Step | Setting | Guidance |
| --- | --- | --- |
| Connect Mautic | `baseUrl` | Use the internal URL OpenClaw should call. Use HTTPS for hosted or routed deployments. |
| Add API credentials | `MAUTIC_API_USERNAME`, `MAUTIC_API_PASSWORD` | Store secrets outside plugin UI and source control. |
| Choose API routing | `defaultApiVersion` | Use `legacy` for `/api` or `v2` for `/api/v2` where available. |
| Keep console private | `consoleUrl`, `MAUTIC_CONSOLE_TOKEN` | Deploy the bridge only on a private network and only if console commands are needed. |
| Guard file staging | `workspaceRoot`, `allowedWorkspaceRoot` | Use a dedicated staging directory, not a home directory or secrets path. |
| Limit agent exposure | OpenClaw profiles | Prefer explicit tool allowlists for agents that process untrusted input. |

### Secure Transport

Authenticated tools send Mautic API credentials with each request. Use `https://` for production, hosted, routed, or cross-host deployments.

Plain `http://` is acceptable only for a trusted loopback address or private container network such as `http://mautic_web`. The plugin reports a transport warning for non-HTTPS `baseUrl` values, and authenticated API tools refuse to send credentials to routable plain-HTTP hosts.

### Tools

| Tool | What It Does | Requires |
| --- | --- | --- |
| `mautic_status` | Checks dashboard reachability, API auth, resolved config, transport policy, command policy, and workspace policy. Missing credentials, unsafe transport, or network errors are reported in `api.error` with `ok: false` instead of failing the tool. | API credentials for auth check |
| `mautic_request` | Sends authenticated requests to canonical Mautic paths under `/api` or `/api/v2`. Dot segments (`..`, `.`), percent-encoded traversal or separators, backslashes, empty segments, query strings, fragments, and absolute URLs are rejected; pass query parameters through `query`. | API credentials |
| `mautic_entity` | Lists, reads, creates, updates, and deletes supported Mautic resources. Entity ids must be positive integers. | API credentials |
| `mautic_webhook_triggers` | Lists valid Mautic webhook trigger events. | API credentials |
| `mautic_console` | Runs allowlisted Mautic console commands through the private bridge. | Console bridge and token |
| `mautic_workspace_file` | Lists, reads, writes, or deletes files under a guarded workspace root. | Workspace toggles |

### Required Secrets

Never store these values in the plugin UI, README, or source control.

| Secret | Purpose |
| --- | --- |
| `MAUTIC_API_USERNAME` | Mautic API username. Use least-privilege credentials. |
| `MAUTIC_API_PASSWORD` | Mautic API password. |
| `MAUTIC_CONSOLE_TOKEN` | Shared token for the optional console bridge. Required only for `mautic_console`. |

OAuth2 is preferred for external production integrations where available. The local verification stack uses Basic auth only for loopback automation.

### Plugin Settings

These settings are non-secret and can be configured in OpenClaw.

| Setting | Default | Production Guidance |
| --- | --- | --- |
| `baseUrl` | `http://mautic_web` | Internal Mautic URL reachable by OpenClaw. |
| `consoleUrl` | `http://mautic_console:8099/console` | Internal bridge URL. Leave unused if console commands are not needed. |
| `workspaceRoot` | `/workspace/mautic` | Dedicated staging directory for file operations. |
| `allowedWorkspaceRoot` | `/workspace/mautic` | Hard boundary for file access. Do not use a home directory or secrets path. |
| `defaultApiVersion` | `legacy` | Use `legacy` or `v2` based on your Mautic routes. |
| `requestTimeoutSeconds` | `60` | HTTP timeout. Range: 5 to 600 seconds. |
| `allowMaintenanceCommands` | `false` | Enables cache/plugin maintenance commands. |
| `allowAutomationJobCommands` | `false` | Enables campaign, segment, and webhook job commands. |
| `allowWorkspaceRead` | `false` | Enables list/read under `workspaceRoot`. |
| `allowWorkspaceWrite` | `false` | Enables write/delete under `workspaceRoot`. |

Environment fallbacks are supported for non-secret settings:

```text
MAUTIC_BASE_URL
MAUTIC_CONSOLE_URL
MAUTIC_WORKSPACE_DIR
MAUTIC_ALLOWED_WORKSPACE_ROOT
MAUTIC_DEFAULT_API_VERSION
MAUTIC_REQUEST_TIMEOUT_SECONDS
MAUTIC_ALLOW_MAINTENANCE_COMMANDS
MAUTIC_ALLOW_AUTOMATION_JOB_COMMANDS
MAUTIC_ALLOW_WORKSPACE_READ
MAUTIC_ALLOW_WORKSPACE_WRITE
```

### Console Bridge

The console bridge is optional. It is needed only for `mautic_console`; API, entity, webhook, status, and workspace tools can run without it.

| Requirement | Production Guidance |
| --- | --- |
| Bridge file | Deploy `mautic/console-bridge.php` only when console commands are required. |
| Network | Keep the bridge on a private network reachable by OpenClaw. |
| Authentication | Protect every request with `MAUTIC_CONSOLE_TOKEN`. |
| Public access | Do not expose the bridge directly to the public internet. |
| Command scope | Keep execution limited to the plugin and bridge allowlists. |

### Local Docker Stack

The companion Docker stack uses explicit local settings:

```text
baseUrl=http://mautic_web
consoleUrl=http://mautic_console:8099/console
workspaceRoot=/workspace/mautic
allowedWorkspaceRoot=/workspace/mautic
defaultApiVersion=legacy
requestTimeoutSeconds=60
allowMaintenanceCommands=true
allowAutomationJobCommands=false
allowWorkspaceRead=true
allowWorkspaceWrite=true
```

These are local-stack defaults, not production defaults. Do not expose the local stack's loopback credentials or Basic auth settings publicly.

### Compatibility

This release was verified against Mautic Community `7.1.1`, the latest GitHub release checked on 2026-05-26. Mautic's own release page lists Mautic 7 as the actively supported series.

| Component | Supported Target |
| --- | --- |
| OpenClaw Gateway | `2026.5.22` or newer |
| Mautic | Mautic 7.x, tested with `7.1.1` |
| Mautic API | Legacy `/api` routes and `/api/v2` where available |
| Console bridge | Optional, private network only |
| Workspace file access | Optional, dedicated staging directory only |

Validate against your exact Mautic instance before broad rollout, especially if custom plugins, nonstandard API routing, or reverse proxies are involved.

### Verify

```bash
npm run lint
npm test
npm run package:check
npm run readiness:check
```

Live stack checks:

```bash
npm run live:smoke
node scripts/audit.mjs
node scripts/audit.mjs --live
docker compose exec -T openclaw sh -lc 'openclaw security audit --deep --json'
```

### Publish

The package is published on ClawHub as `@completetech/openclaw-mautic-plugin`.

Releases are published as a ClawPack npm-pack artifact. Trusted publishing uses GitHub Actions OIDC; no long-lived ClawHub token is stored in repository secrets.

For a future release:

```bash
npm run readiness:check
rm -rf clawpack
mkdir -p clawpack
npm exec --yes clawhub -- package pack . --pack-destination clawpack --json
gh workflow run clawhub-publish.yml --ref main
```

Optional publish environment variables are `CLAWHUB_OWNER`, `CLAWHUB_CHANGELOG`, `CLAWHUB_SOURCE_REPO`, `CLAWHUB_SOURCE_REF`, `CLAWHUB_TAGS`, `CLAWHUB_CLAWSCAN_NOTE`, and `CLAWHUB_ALLOW_PRIVATE_SOURCE`.

See `docs/TRUSTED_PUBLISHING.md` for the trusted publisher workflow and verification commands.

### Limits

- Pre-1.0 release: validate in the target environment before broad rollout.
- `mautic_console` cannot run arbitrary shell or Mautic console commands.
- `mautic_workspace_file` is for guarded staging workflows, not full filesystem access.
- ClawHub scan status may be pending immediately after a new release is published.

## License

MIT. See [LICENSE](LICENSE). Security reports: see [SECURITY.md](SECURITY.md).

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
