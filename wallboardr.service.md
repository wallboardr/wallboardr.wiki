This is the file that I used to add wallboardr to `systemd` in Arch Linux:

```ini
[Unit]
Description=Wallboardr Node.js App
Wants=network.target
After=network.target

[Service]
WorkingDirectory=/var/apps/wallboardr
ExecStart=/usr/bin/node /var/apps/wallboardr/index.js
Restart=always
User=wallboardr
Group=wallboardr

[Install]
WantedBy=multi-user.target
```

Adding the users

```bash
useradd -r -d /var/apps/wallboardr -g wallboardr -s /bin/false wallboardr
```