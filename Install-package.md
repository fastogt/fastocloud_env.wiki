Install FastoCloud service from packages
==================

This page covers installing the FastoCloud media services from prebuilt packages on a clean Linux server. For an automated end-to-end deployment use [Setup via MCP](Setup-via-MCP) instead.

Services:
* **fastocloud_pro** — main PRO transcoding service (priority).
* **fastocloud_pro_ml** — PRO with ML extensions (priority).
* **fastocloud** — open-source COM build, community-maintained, not on the priority track.

Prerequisites
-------------
* Clean Linux server (Debian/Ubuntu or RHEL/Fedora).
* Run all commands as **root** (or with `sudo`).
* Python **3.10+**.
* The environment build script will set the system hostname (`/etc/hostname` + `hostnamectl`). Pass `--hostname yours.example.com` to control it.

Step 1 — install the build environment
-------------
The environment installer sets up GStreamer + dependencies needed by the services. The "package" variant uses **distro packages for GStreamer** instead of building it from source — much faster.

```bash
git clone https://github.com/fastogt/fastocloud_env.git
cd fastocloud_env
sudo ./fast_build_fastocloud_env_for_package.sh --hostname yours.example.com
```

This script will:
* install OS packages (`git`, build tools, GStreamer dev libs, nginx),
* install `pyfastogt` from gitlab,
* run `build_fastocloud_env_from_repo.py` to fetch and build FastoGT libraries,
* create a `fastocloud` system user (group `video`).

For a custom build (GStreamer from source, optional GPU/WPE/CEF/Rust plugins), see [Build service from sources](Build-service-from-sources).

Step 2 — request a license key
-------------
See [Request license key](Request-license-key). The standard flow is automated via gomoni.

Step 3 — download and install the service package
-------------
Packages: https://fastocloud.com/downloads.html

Pick the package that matches your distro and service:

```bash
# Debian/Ubuntu
sudo dpkg -i fastocloud_pro_<version>_amd64.deb
sudo apt-get install -f   # fix any missing deps

# RHEL/Fedora
sudo rpm -i fastocloud_pro-<version>.x86_64.rpm
```

Repeat for `fastocloud_pro_ml` if you need ML.

Step 4 — configure
-------------
Configs use **YAML**. Edit `/etc/fastocloud_pro.conf` (or `/etc/fastocloud_pro_ml.conf`):

```yaml
log_path: ~/fastocloud_pro.log
log_level: DEBUG
host: 127.0.0.1:6317
alias: you.crocott.com

hls_host: http://0.0.0.0:8000
vods_host: http://0.0.0.0:7000
cods_host: http://0.0.0.0:6000

hls_dir: ~/streamer/hls
vods_dir: ~/streamer/vods
cods_dir: ~/streamer/cods
timeshifts_dir: ~/streamer/timeshifts
feedback_dir: ~/streamer/feedback
proxy_dir: ~/streamer/proxy
data_dir: ~/streamer/data

cods_ttl: 600
pyfastostream_path: /usr/local/bin/pyfastostream
files_ttl: 604800
report_node_stats: 10

hls_nodes:
  - host: http://0.0.0.0:8055
vods_nodes:
  - host: http://0.0.0.0:7055
cods_nodes:
  - host: http://0.0.0.0:6055
```

To enable HTTPS for `hls_host`, use `https://[::]:8000` and add a `https:` block:

```yaml
https:
  key:  /etc/letsencrypt/live/you.crocott.com/privkey.pem
  cert: /etc/letsencrypt/live/you.crocott.com/fullchain.pem
```

For the community **fastocloud** (COM) service the config file is `/etc/fastocloud.conf` and uses the legacy ini-style format. The COM build is community-maintained — refer to its repo for current options.

Step 5 — enable and start
-------------
Pick the service you installed:

```bash
# PRO
sudo systemctl enable fastocloud_pro
sudo systemctl start  fastocloud_pro

# PRO ML
sudo systemctl enable fastocloud_pro_ml
sudo systemctl start  fastocloud_pro_ml

# COM (community)
sudo systemctl enable fastocloud
sudo systemctl start  fastocloud
```

Check status:

```bash
sudo systemctl status fastocloud_pro
sudo journalctl -u fastocloud_pro -f
```

Hardware acceleration (optional)
-------------
For Intel Arc, recent iGPUs (iGen11+), or any libva-backed encoder, set the VAAPI driver in the systemd unit. Run `sudo systemctl edit fastocloud_pro` and add:

```ini
[Service]
Environment="LIBVA_DRIVER_NAME=iHD"
```

Then `sudo systemctl daemon-reload && sudo systemctl restart fastocloud_pro`. The drop-in survives package upgrades.

Quick sanity check from the host:

```bash
LIBVA_DRIVER_NAME=iHD vainfo | grep -E "VAEntrypointEnc|AV1"
```

Per-stream env vars (e.g. routing one stream to `iHD` and another to `i965` on a mixed-GPU box) are also supported via the admin UI's "Environment variables" section in the stream edit form. Daemon applies them in the child process for that stream only.

For AV1 livestreaming over HLS:
* Pick **`VA.AV1`** as the video codec in the admin UI.
* Pick **`CMAF (fMP4)`** as the HLS sink type — classic MPEG-TS HLS can't carry AV1.
* Modern Safari (17+), Chrome/Edge/Firefox via MSE, ExoPlayer 2.18+ all decode this.

Manage the service
-------------
* **API:** https://fastogt.stoplight.io/docs/fastocloud-api/
* **Admin UI / wsfastocloud:** https://gitlab.com/fastocloud/wsfastocloud
* **MCP (recommended):** [Setup via MCP](Setup-via-MCP) — gives you `api.media_*` and `infra.*` tools out of the box.

P.S.
-------------
Self-setup is unsupported — we provide no warranty that the service will work correctly on a self-installed system. Paid setup over SSH or AnyDesk is available on request.
