Install FastoCloud service from packages
==================

Clone environment scripts:
-------------
`git clone https://github.com/fastogt/fastocloud_env.git`<br>
`cd fastocloud_env`<br>

Start script to build environment:
-------------
* For media (Community/PRO/ML) service `./fast_build_fastocloud_env_for_dev.sh`

Request a license key:
-------------
[FastoGT license server](https://github.com/fastogt/fastocloud_docs/wiki/Request-license-key)

Download and install package:
-------------
https://fastocloud.com/downloads.html

Config example(Community **/etc/fastocloud.conf**) service:
-------------
```
[settings]
log_path=~/fastocloud.log
log_level=INFO
host=127.0.0.1:6317
alias=you.crocott.com

hls_host=http://0.0.0.0:8000
vods_host=http://0.0.0.0:7000
cods_host=http://0.0.0.0:6000

hls_dir=~/streamer/hls
vods_dir=~/streamer/vods
cods_dir=~/streamer/cods
timeshifts_dir=~/streamer/timeshifts
feedback_dir=~/streamer/feedback
proxy_dir=~/streamer/proxy
data_dir=~/streamer/data

cods_ttl=600
pyfastostream_path=/usr/local/bin/pyfastostream
files_ttl=604800
```

Enable and start media(Community/PRO/ML) service:
-------------
`systemctl enable fastocloud|fastocloud_pro|fastocloud_pro_ml`<br>
`systemctl start fastocloud|fastocloud_pro|fastocloud_pro_ml`

### After that you need to setup [FastoCloud API](https://fastocloud.com/downloads.html) for managing this service.
