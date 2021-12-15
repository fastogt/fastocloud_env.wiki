Install FastoCloud service from packages
==================

Clone environment scripts:
-------------
`git clone https://github.com/fastogt/fastocloud_env.git`<br>
`cd fastocloud_env`<br>

Start script to build environment:
-------------
* For media (Community/PRO/ML) service `./fast_build_fastocloud_env_for_package.sh`
* For Load Balance service `./fast_build_fastocloud_lb_env_for_package.sh`
* For EPG service `./fast_build_fastocloud_epg_env_for_package.sh`

Request a license key:
-------------
`request_fastogt_license_key --email <email> --license_key $(license_gen) --project <project>`

**Where `<email>` your email for verification**
**Where `<project>` can be (fastocloud or fastocloud_pro or fastocloud_pro_ml or fastocloud_load_balance or fastocloud_load_balance)**

**Note:** if you have `Request failed, status code: 400, error: Client not found` use `license_gen --machine-id`

Download and install package:
-------------
https://fastocloud.com/#/downloads

Enable and start media(Community/PRO/ML) service:
-------------
`systemctl enable fastocloud|fastocloud_pro|fastocloud_pro_ml`<br>
`systemctl start fastocloud|fastocloud_pro|fastocloud_pro_ml`

Enable and start Load Balance service:
-------------
`systemctl enable fastocloud_load_balance`<br>
`systemctl start fastocloud_load_balance`


Enable and start EPG service:
-------------
`systemctl enable fastocloud_epg`<br>
`systemctl start fastocloud_epg`

### After that you need to setup [Frontend/Backend](https://github.com/fastogt/fastocloud_admin) or [API](https://gitlab.com/fastogt/gofastocloud_backend) for managing this service.
