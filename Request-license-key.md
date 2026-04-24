Request a license key
==================

License keys are issued by **gomoni** (`https://gomoni.fastocloud.com`). Requests can be submitted three ways — pick the one that matches how you're deploying:

| Method | When to use |
|---|---|
| **Web UI** at https://license.fastocloud.com/ | Standalone — you don't have a panel yet, or you just want to fill in a form. |
| **From the product UI** (wsfastocloud / CrocOTT panel) | You already installed the panel — request the key directly from inside it. |
| **MCP / API** (`api.request_license`) | Automated deployments (see [Setup via MCP](Setup-via-MCP)). |

Regardless of method, the flow is:

1. The hardware hash of your machine is collected.
2. A request (hash + project + email) is sent to gomoni.
3. The CrocOTT team **reviews and approves** the request.
4. Gomoni **pushes the approved license key directly to your machine** — no manual paste needed.

License keys are exactly **98 characters** long.

Three independently licensed surfaces — each has its own hardware hash and apply endpoint:

| Surface | Hardware hash | Apply key |
|---|---|---|
| Panel (gobackend) | `POST /panel_pro/api/provider/hardware_hash` | `POST /panel_pro/api/provider/settings` (set `license_key`) |
| Package (per-Docker) | `POST /api/server/hardware_hash` | `POST /api/server/license` |
| Media node / standalone fastocloud_pro | `POST /api/media/hardware_hash` | `POST /api/media/license` (Basic Auth) |

Method 1 — Web UI
-------------
Open https://license.fastocloud.com/ and submit the form. You'll need:
* the **hardware hash** of the target machine,
* the **project** identifier,
* an email for delivery / approval notifications.

Get the hardware hash from your installed panel/media service via its API (see Method 3) or from the wsfastocloud/CrocOTT UI (Method 2).

Method 2 — From the product UI
-------------
* **CrocOTT panel** — there's a "Request license" action that submits hash + email to gomoni for you.
* **wsfastocloud** — same: customers can request a key from inside the UI for the media node it's attached to.

This is the easiest path for end-customers: nothing to copy by hand.

Method 3 — MCP / API
-------------
**With MCP installed** ([Setup via MCP](Setup-via-MCP)):

> "Request a license for panel.mycompany.com, email me@mycompany.com"

Calls `api.request_license`, which fetches the hash, posts to gomoni, and returns the project + hash for tracking. For media-only servers use `api.media_get_hardware_hash` + `api.media_set_server_license` (or for packages: `api.get_package_hardware_hash` / `api.set_package_license`).

**Plain curl:**

```bash
# Step 1 — get the panel hardware hash
curl -X POST https://panel.mycompany.com/panel_pro/api/provider/hardware_hash \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"algo": 1}'
# → response contains data.key (hash) and data.project

# Step 2 — request a license from gomoni
curl -X POST https://gomoni.fastocloud.com/server/license \
     -H "Content-Type: application/json" \
     -d '{
           "project":  "<project from step 1>",
           "key":      "<hash from step 1>",
           "duration": 2592000,
           "email":    "you@example.com"
         }'
# duration is in seconds (2592000 = 30 days)
```

After approval, gomoni pushes the 98-char key automatically.

Manual fallback — apply a key by hand
-------------
If push delivery is unavailable, apply the key yourself:

```bash
# Fetch current settings, set license_key, post it back
curl -X GET  https://panel.mycompany.com/panel_pro/api/provider/settings \
     -H "Authorization: Bearer $TOKEN"

curl -X POST https://panel.mycompany.com/panel_pro/api/provider/settings \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{ ... existing settings ..., "license_key": "<98-char key>" }'
```

The settings POST must include the full settings object — fetch, mutate `license_key`, post.

Verify
-------------
* MCP: `api.get_license_info` → `{licensed: true, license_key_prefix: "ABCDEFGH..."}`
* Manual: `GET /panel_pro/api/provider/settings` and check the `license_key` field.

Trial / paid
-------------
Trial requests get short durations. For production / extended licenses, contact the CrocOTT team after submitting through gomoni or the UI.
