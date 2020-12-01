### Parser scheduled job setup instruction on linux system:

**root** - Os system superuser

**gb** - regular os uer

  
**Create shell script to execute parser program with proper venv:**

_gb@server:/home/gb# vim parser.sh_

***
`#!/bin/bash`

`source $HOME/venv/bin/activate`

`python $HOME/parser/main.py --path /path/to/website_pr_root`

***

  
**Set executable bit on sh file:**

_gb@server:/home/gb# chmod +x parser.sh_

  
**Create systemd service unit which will execute parser.sh script:**

_root@server:~# systemctl edit --full --force parser.service_

***

`[Unit]`

`Description=Currency rates parser`

  
`[Service]`

`Type=oneshot`

`ExecStart=+/home/gb/parser.sh`

`User=gb`

`Group=gb`

`WorkingDirectory=/home/gb/`

  
`[Install]`

`WantedBy=multi-user.target`


***


  
**Create systemd timer unit which will call parser.service daily and on boot:**

_root@server:~# systemctl edit --full --force parser.timer_


***

`[Unit]`

`Description=Run parser on boot and daily`

  
`[Timer]`

`OnBootSec=15min`

`OnUnitActivateSec=1d`

  
`[Install]`

`WantedBy=timers.target`

***


  
**Inform systemd about changes:**

_root@server:~# systemctl daemon-reload_

**Activate timer unit:**

_root@server:~# systemctl start parser.timer_

  
**To check that service unit actually works, execute:**

_root@server:~# systemctl start parser.service_

and check file data json in /home/gb/