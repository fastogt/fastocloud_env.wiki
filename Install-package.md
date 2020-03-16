Install FastoCloud service from packages
==================

Clone enviroment scripts:
-------------
`git clone https://github.com/fastogt/fastocloud_env.git`<br>
`cd fastocloud_env`<br>
`./fast_build_env_for_package.sh`

Download and install package:
-------------
https://sourceforge.net/projects/fastocloud/files

Enable and start service:
-------------
`systemctl enable fastocloud`<br>
`systemctl start fastocloud`<br>
or for old service:<br>
`service fastocloud start`
