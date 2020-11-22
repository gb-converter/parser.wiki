### Parser scheduled job setup instruction on linux system:

root - Os system superuser

gb - regular os uer


Create shell script to execute parser program with proper venv:

gb@server:/home/gb# vim parser.sh

***
`#!/bin/bash`

`source $HOME/venv/bin/activate`
`python $HOME/parser/main.py`

***


Set executable bit on sh file:

gb@server:/home/gb# chmod +x parser.sh


Create systemd service unit which will execute parser.sh script

root@server:~# systemctl edit --full --force parser.timer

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



Create systemd timer unit which will call parser.service daily and on boot

root@server:~# systemctl edit --full --force parser.service

***

`[Unit]`

`Description=Run parser on boot and daily`


`[Timer]`

`OnBootSec=15min`

`OnUnitActivateSec=1d`


`[Install]`

`WantedBy=timers.target`

***



Inform systemd about changes:

root@server:~# systemctl daemon-reload

Activate timer unit:

root@server:~# systemctl start parser.timer


To check that service unit actually works, execute:

root@server:~# systemctl start parser.service

and check file data json in /home/gb/