# Bootup of Python Script on BBB
`sudo nano /etc/systemd/system/iot-core-serial.service`

```
[Unit]
Description=iot-core-serial.service
After=network.target eduroam.service
Wants=eduroam.service

[Service]
User=root
WorkingDirectory=[WORKING_DIRECTORY]
ExecStart=/usr/bin/python3 [FILE LOCATION]
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```


`sudo systemctl daemon-reload`


`sudo systemctl restart iot-core-serial.service`


`sudo systemctl status iot-core-serial.service`


`sudo journalctl -u iot-core-serial.service`



