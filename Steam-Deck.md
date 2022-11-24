Before we start:

**These instructions involve making changes to SteamOS, including updating the kernel. We take no responsibility for any problems or issues that occur from following this guide. Please ensure you know how to do a hard restore of the Steam Deck before proceeding. This guide may break games, it may break Steam Deck functionality, proceed at your own risk**

It should also be noted, that due to the nature of the 'Read Only' image for SteamOS, these changes may be reverted randomly during updates, and you may be required to re-run the process.

SteamOS currently runs a relatively old kernel (5.13) which isn't supported by the GoXLR under linux. This guide will instruct you on how to update the kernel, and install the project to get the GoXLR working.

Firstly, we need to move SteamOS to the 'main' branch, this is ahead of the stable, preview and beta branches:
```bash
sudo steamos-select-branch main
sudo steamos-update
sudo reboot
```

Once this is done, we need to enable read-write support on the internal storage, and install the updated kernel.

_Note_: The kernel install throws a lot of 'Errors' while installing, these don't seem to have a negative effect on the process.
```bash
sudo steamos-readonly disable
sudo pacman -S linux-neptune-60
sudo update-grub
sudo reboot
```

Once here, you should be able to confirm the 6.0 series kernel either via `uname -a` or Settings -> System -> Kernel Version (at time of writing `6.0.9-valve1-1-neptune-60`). You should also now be able to see the GoXLR under the Audio Widget in desktop mode (or via `pavucontrol`).

Next, we need to install the udev permissions to allow the daemon to interact with the GoXLR:
```bash
sudo curl -o /etc/udev/rules.d/50-goxlr.rules https://raw.githubusercontent.com/GoXLR-on-Linux/goxlr-utility/main/50-goxlr.rules
sudo udevadm control --reload-rules
```

You'll need to unplug, then re-plug the GoXLR after this step to apply the new udev rules.

Finally, we'll install the GoXLR Utility binaries to `~/GoXLR`:
```bash
mkdir ~/GoXLR
cd ~/GoXLR
wget https://github.com/GoXLR-on-Linux/goxlr-utility/releases/download/v0.7.1/goxlr-utility-0.7.1-bin.x86_64.tar.gz
tar -zxvf goxlr-utility-0.7.1-bin.x86_64.tar.gz
```

Now you should be able to simply run `./goxlr-daemon` to launch the daemon and configure your GoXLR, and access the webui at http://localhost:14564 (or use the CLI as normal).

### GameMode
Running the GoXLR in game mode is a little trickier, I personally added `Konsole`, `pavucontrol` and Chrome as non-steam games, I use `konsole` to run the daemon, `pavucontrol` to route game audio to the Game channel, and obviously Chrome to configure levels and GoXLR routing via the WebUI. You're mileage may vary, and there are probably cleaner ways to handle this, but I've not gone down that hole just yet :)