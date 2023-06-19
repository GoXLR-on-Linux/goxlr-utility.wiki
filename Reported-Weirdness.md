This will get tidied up soon, it's just a list of things users have noted and solutions they've found.

* PulseAudio has latency problems with the GoXLR, switch to Pipewire to fix
* Some AMD Motherboards / CPU combinations may cause stuttering, make sure your BIOS firmware is up-to-date
* The Utilities Default profiles have Line Out set to 0%, if you're using line out and don't have audio, check that.
* In some cases, audio stuttering / drops can be solved by switching from Wayland to X
* Thunderbolt docks with built in audio may cause issues with the GoXLR, Solve by using `usb_modeswitch -d` on the built in audio device
* Sometimes device initialisation causes devices to disappear, run `systemctl --user restart pipewire` to see if it fixes
* If your Mic is constantly silent, disable to Noise Gate (Mic Tab -> Gate) and retest
* If your volumes seem low, fire up `pavucontrol` and ensure all channels are at 100% (Pipewire occasionally set them to 40%!)