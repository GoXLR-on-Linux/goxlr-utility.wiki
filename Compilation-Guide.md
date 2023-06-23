This guide will instruct you on how to build the GoXLR Utility from Source.

## Prerequisites
* Install [Rust](https://rustup.rs)
* For Linux:
  * Debian: `sudo apt-get install pkg-config libdbus-1-dev libpulse0`
  * Fedora: `sudo dnf install pkgconf-pkg-config dbus-devel pulseaudio-libs`

### TTS Feature
The following packages will be needed if doing the 'Linux Speedrun' build, or if you require TTS capabilities inside the utility to report button presses.
* Dependencies:
  * Debian: `sudo apt-get install clang libspeechd-dev`
  * Fedora: `sudo dnf install clang speech-dispatcher-devel`


Firstly, you'll need to grab the rust compiler and related tools, head over to https://rustup.rs/ and follow the instructions, and perform a base installation.

Once done, grab the utility from git with `git clone https://github.com/GoXLR-on-Linux/goxlr-utility.git` and go into the created goxlr-utility folder.

Once there, run `cargo build --release`, and let the build process run.

Once complete, the binaries will be in `target/release/`, and you'll be looking for the `goxlr-daemon` and `goxlr-client`.

Please be reminded, as per the MIT and MusicTribe licenses included in these repositories, while distribution of the binaries is permitted, the licenses must be included.

And that's it :)