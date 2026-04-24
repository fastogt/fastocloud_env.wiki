Setup FastoCloud via MCP (Agentic DevOps)
==================

The fastest way to deploy and manage a CrocOTT/FastoCloud instance is through the **CrocOTT MCP** servers. You install two local MCP servers into Claude Code, then ask Claude in plain English to provision, install, license, and configure your server over SSH.

Source: https://gitlab.com/fastogt/fastocloud_ott/-/tree/main/mcp

Prerequisites
-------------
* Claude Code (CLI, desktop, web, or IDE extension)
* SSH access to a target Linux server (root or sudo)
* A domain (or subdomain) pointing to the target server, if you want SSL
* Hardware (per server):

    | Tier | RAM | vCPUs | Use case |
    |---|---|---|---|
    | Minimum | 1 GB | 1 | Demo / dev |
    | Recommended | 2 GB | 2 | Production (2–3 packages) |
    | Production | 4 GB+ | 2+ | Multiple packages + transcoding |

Install MCP servers
-------------
**Option 1 — one-liner (pre-built binaries):**

```bash
curl -sf https://gitlab.com/fastogt/fastocloud_ott/mcp/-/raw/main/install.sh | bash
```

This downloads `mcp-api` and `mcp-infra` into `~/.claude/mcp/` and writes `~/.claude/settings.json` so the tools are available globally in every project.

**Option 2 — build from source (Go 1.25+):**

```bash
git clone https://gitlab.com/fastogt/fastocloud_ott/mcp.git
cd mcp
mkdir -p ~/.claude/mcp
cd api   && go mod tidy && go build -o ~/.claude/mcp/mcp-api   . && cd ..
cd infra && go mod tidy && go build -o ~/.claude/mcp/mcp-infra .
```

> `go mod tidy` is required: `go.sum` is intentionally not committed, so dependencies must be resolved on the build machine.

Then add to `~/.claude/settings.json` (or a project-local `.mcp.json`):

```json
{
  "mcpServers": {
    "infra": { "type": "stdio", "command": "/home/you/.claude/mcp/mcp-infra" },
    "api":   { "type": "stdio", "command": "/home/you/.claude/mcp/mcp-api"   }
  }
}
```

Restart Claude Code after editing the config.

What the two servers do
-------------
* **`mcp-infra`** — SSH-based provisioning: installs Docker, MongoDB, nginx, certbot, gobackend, frontend, players, landing, fastocloud / fastocloud_pro / fastocloud_pro_ml, gofastocloud_backend, wsfastocloud; configures SSL; backups/restore; reads logs/configs.
* **`mcp-api`** — HTTP-based management of a running gobackend: providers, brand, packages, streams, VODs, serials, seasons, subscribers, licenses, stats.

Deploy a full CrocOTT panel
-------------
Once MCP is installed, just ask Claude:

> "Deploy CrocOTT on my server 203.0.113.10, domain panel.mycompany.com, brand MyIPTV, admin admin@mycompany.com"

Claude will run the standard pipeline:

```
infra.setup_environment       → Docker, MongoDB, nginx, certbot
infra.install_backend         → gobackend .deb + config
infra.install_nginx           → 6-subdomain reverse proxy
infra.setup_ssl               → Let's Encrypt for all subdomains
infra.install_frontend        → Flutter WASM admin panel
infra.install_landing         → Landing page
infra.install_wsfastocloud    → Content management UI
api.create_provider           → First admin account
api.configure_brand           → Title, logo, mode, theme, payment, view_host
api.create_package            → Local package (Docker container)
api.request_license           → Hardware hash → gomoni → auto-applied
```

The license step is fully automated — see [Request-license-key](Request-license-key) for the underlying flow.

Deploy a standalone media server
-------------
> "Set up a standalone media server on 203.0.113.20, domain media.mycompany.com"

```
infra.setup_environment              → Base packages
infra.install_fastocloud_env         → GStreamer build env
infra.install_gofastocloud_backend   → Go streaming backend
infra.install_fastocloud_pro         → C++ transcoding
infra.install_wsfastocloud           → Web UI
infra.install_nginx_media            → Single-domain nginx
infra.setup_ssl_media                → Certbot for media domain
infra.configure_fastocloud           → Node config
api.media_get_hardware_hash          → License hash
api.media_set_server_license         → Apply license
```

Day-2 operations
-------------
Anything you would normally SSH in to do is exposed as a tool:

* `infra.instance_status`, `infra.service_status` — health checks
* `infra.read_config`, `infra.read_logs` — debugging
* `infra.backup`, `infra.restore` — snapshots
* `infra.update_service` — rolling updates
* `infra.reset_instance` — wipe & re-provision (demo pools)
* `api.list_packages`, `api.list_streams`, `api.list_vods`, `api.get_stats` — content & metrics

Just ask. Example:

> "Show me the last 200 lines of the gobackend log on panel.mycompany.com"
> "Add a stream from https://example.com/live.m3u8 to package 'Premium'"
> "Back up the panel and download the archive locally"

Manual fallback
-------------
Everything MCP does is also available as plain scripts and HTTP calls. See:

* [Install-package](Install-package) — manual package install
* [Build-service-from-sources](Build-service-from-sources) — manual environment build
* [Request-license-key](Request-license-key) — manual license request
