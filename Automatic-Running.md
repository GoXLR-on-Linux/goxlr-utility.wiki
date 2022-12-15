Eventually this will be handled automatically by the various installers and packagers to allow autostarting of the utility, until then, this guide exists to let you set it up yourself.

Note: This will only work if you've installed via .deb, .rpm or from AUR. If you've manually built the utility, you'll need to edit the `ExecStart` parameter to point to the correct place.

Create the file `~/.config/systemd/user/goxlr-daemon.service` and place the following inside it:
```systemd
[Unit]
Description=GoXLR Utility Daemon
Requires=graphical-session.target
PartOf=graphical-session.target
After=pulseaudio.service
After=pipewire.service

[Service]
Type=simple
Restart=on-failure
ExecStart=/usr/bin/goxlr-daemon
KillSignal=SIGINT
Slice=session.slice

[Install]
WantedBy=default.target
```

Then run the following to enable the service:  
`systemctl --user daemon-reload`  
`systemctl --user enable goxlr-daemon`

This will make the utility automatically load when you log into your machine.

To start the Utility right now (without needing to log off and on again), ensure it's not running anywhere else and run:  
`systemctl --user start goxlr-daemon`

To verify it's running, either open a browser to http://localhost:14564, or run `systemctl --user status goxlr-daemon` which should list the `Active` state as `active (running)`.