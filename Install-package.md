Install FastoCloud service from packages
==================

Clone environment scripts:
-------------
`git clone https://github.com/fastogt/fastocloud_env.git`<br>
`cd fastocloud_env`<br>
* For media service `./fast_build_fastocloud_env_for_package.sh`
* For Load Balance service `./fast_build_fastocloud_lb_env_for_package.sh`
* For EPG service `./fast_build_fastocloud_epg_env_for_package.sh`

Download and install package:
-------------
https://fastocloud.com/#/downloads

Enable and start media service:
-------------
`systemctl enable fastocloud`<br>
`systemctl start fastocloud`<br>
or for old service:<br>
`service fastocloud start`
