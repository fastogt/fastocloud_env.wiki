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
https://fastocloud.com/#/downloads

Enable and start media(Community/PRO/ML) service:
-------------
`systemctl enable fastocloud|fastocloud_pro|fastocloud_pro_ml`<br>
`systemctl start fastocloud|fastocloud_pro|fastocloud_pro_ml`

### After that you need to setup [FastoCloud API](https://gitlab.com/fastogt/gofastocloud_backend) for managing this service.
