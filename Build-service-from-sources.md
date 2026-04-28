Build service from sources
==================

This page describes building the full FastoCloud environment **from source** — including GStreamer and all dependencies. Use this for custom builds (GPU encoders, WPE, CEF, Rust GStreamer plugins, ML, etc.). For a faster install using distro packages for GStreamer see [Install package](Install-package).

Prerequisites
-------------
* Clean Linux server (Debian/Ubuntu, RHEL/Fedora, or Arch).
* Run as **root** (or with `sudo`) — installs system packages, creates users, sets hostname.
* Python **3.10+**.
* Reasonable build resources (4+ vCPUs, 8 GB+ RAM, 20 GB+ free disk recommended).
* Note: the build script writes `/etc/hostname` and runs `hostnamectl set-hostname`. Pass `--hostname yours.example.com` to control the value.

Build
-------------
```bash
git clone https://github.com/fastogt/fastocloud_env.git
cd fastocloud_env
sudo ./fast_build_fastocloud_env_for_dev.sh --hostname yours.example.com
```

The wrapper script will:
* install OS build deps (git, gcc, ninja, meson prereqs, etc.),
* install `pyfastogt` (cloned from gitlab),
* run `build_env.py` with whatever flags you pass through,
* create the `fastocloud` system user (group `video`).

You can also call `./build_env.py` directly to pass build flags:

```bash
sudo ./build_env.py --hostname yours.example.com --with-nvidia
```

Build flags
-------------
Defaults are tuned for a typical PRO/ML server. Override with `--with-X` / `--without-X`.

| Flag | Default | Notes |
|---|---|---|
| `--with-system` | on | install OS build deps |
| `--with-tools` | on | install `pyfastostream`, `speedtest-cli` |
| `--with-nginx` | on | install nginx + ship configs |
| `--with-faac` | on | AAC encoder |
| `--with-voaac` | on | VO AAC encoder |
| `--with-meson` | on | meson `1.4.0` |
| `--with-openh264` | on | Cisco openh264 v2.4.1 |
| `--with-x264` | on | x264 (git master) |
| `--with-srt` | on | SRT `1.5.4` |
| `--with-ffmpeg` | on | FFmpeg `n7.1.1` |
| `--with-json-c` | on | |
| `--with-libev` | on | |
| `--with-common` | on | FastoGT common |
| `--with-fastotv-cpp` | on | |
| `--with-libyaml-cpp` | on | |
| `--with-gstreamer` | on | GStreamer `1.26.9` (and base/good/bad/ugly/libav/nice/rtsp at the same version) |
| `--with-libva` | off | enable for Intel QSV/VAAPI |
| `--with-vaapi` | off | gstreamer-vaapi |
| `--with-mfx` | off | Intel Media SDK + gstreamer-mfx |
| `--with-nvidia` | off | NVENC / NVDEC, requires CUDA |
| `--with-wpe` | off | builds libwpe + wpebackend-fdo + wpewebkit (heavy). NOTE: gst-plugins-bad ships `wpesrc` / `wpevideosrc` built-in since 1.16 — you only need `--with-wpe` for the underlying WebKit libs. |
| `--with-opencv` | off | |
| `--with-fastoml` | off | ML pipeline |
| `--with-aws` | off | AWS C++ SDK (S3 + STS) |
| `--with-ndi` | off | NewTek NDI |
| `--with-gst-fastoml` | off | gst-fastoml plugin (needs `--with-fastoml`) |
| `--with-gst-awss3` | off | AWS S3 GStreamer plugin (needs `--with-aws`) |
| `--with-gst-rs-plugins` | **on** | Rust plugins from `gst-plugins-rs`. Installs latest `cargo-c`. Provides: NDI (`ndisrc`/`ndisink`), WebRTC-HTTP (`whipsink`/`whepsrc`), ISO BMFF muxers (`cmafmux`/`isofmp4mux`/`mp4mux` — required for AV1 over HLS), and HLS sinks (`hlssink3`/`hlscmafsink`). Disable with `--without-gst-rs-plugins`. |
| `--with-gst-cef` | off | `cefsrc` GStreamer element |

Bulk groups (override the per-package defaults):

| Flag | Default | What it groups |
|---|---|---|
| `--install-other-packages` | true | system, tools, meson, jsonc, libev, build deps |
| `--install-fastogt-packages` | true | common, fastotv_cpp, libyaml |
| `--install-gstreamer-packages` | true | gstreamer + base/good/bad/ugly/libav/rtsp |

Other:

| Flag | Default | Notes |
|---|---|---|
| `--hostname` | `fastocloud.com` | written to `/etc/hostname` and applied via `hostnamectl` |
| `--platform` | host OS | cross-build target |
| `--architecture` | host arch | |
| `--prefix` | none | install prefix (default uses pyfastogt's standard layout) |
| `--docker` | off | docker-build adjustments |

Examples
-------------
**Standard PRO build (defaults):**
```bash
sudo ./build_env.py --hostname media.mycompany.com
```

**With NVIDIA GPU encoders:**
```bash
sudo ./build_env.py --hostname media.mycompany.com --with-nvidia
```

**ML build:**
```bash
sudo ./build_env.py --hostname ml.mycompany.com \
  --with-fastoml --with-gst-fastoml --with-opencv
```

**AWS S3 (Rust gst-plugins are on by default):**
```bash
sudo ./build_env.py --hostname media.mycompany.com \
  --with-aws --with-gst-awss3
```

**Intel Arc / iGen11+ for AV1 livestreaming:**
```bash
sudo ./build_env.py --hostname media.mycompany.com \
  --with-libva --with-vaapi
```
Then in the systemd unit (or per-stream `env` field in the admin UI):
```
Environment="LIBVA_DRIVER_NAME=iHD"
```
The default-on Rust plugins ship `cmafmux` + `hlscmafsink` which carry AV1 in fragmented-MP4 HLS segments. Classic MPEG-TS HLS cannot.

**Web embedding (CEF / WPE):**
```bash
sudo ./build_env.py --hostname media.mycompany.com --with-gst-cef
# or full WPE WebKit:
sudo ./build_env.py --hostname media.mycompany.com --with-wpe
```

After build
-------------
* Build artifacts land under `build_<platform>_env/` and the configured prefix.
* Service binaries (`fastocloud_pro`, `fastocloud_pro_ml`) come from their own packages — see [Install package](Install-package) for installing the service itself on top of this environment.
* For the `fastocloud` (COM) build, see the community-maintained repo.
* For licensing see [Request license key](Request-license-key).

Tip
-------------
The plugin sanity check runs at the end of `build_env.py` (`check_plugins.py`). If a plugin you expected is missing, look at its specific build flag — most "missing element" issues come from a `--with-X` flag that needs to be enabled.
