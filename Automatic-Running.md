As of 0.9.0, the Utility has a built in auto-start mechanism. It can be found in System -> Settings in the UI.

If you've use the systemd method previously documented on this page, you should perform the following commands to remove it before enabling the 'official' method:

`systemctl --user stop goxlr-utility`  
`systemctl --user disable goxlr-utility`  
`rm ~/.config/systemd/user/goxlr-daemon.service`