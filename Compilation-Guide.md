Quick Guide to get you going with the GoXLR utility on the platform of your choice.

Firstly, you'll need to grab the rust compiler and related tools, head over to https://rustup.rs/ and follow the instructions, and perform a base installation.

Once done, grab the utility from git with `git clone https://github.com/GoXLR-on-Linux/goxlr-utility.git` and go into the created goxlr-utility folder.

Once there, run `cargo build --release`, and let the build process run.

Once complete, the binaries will be in `target/release/`, and you'll be looking for the `goxlr-daemon` and `goxlr-client`.

Please be reminded, as per the MIT and MusicTribe licenses included in these repositories, which distribution of the binaries is permitted, the licenses must be included.

And that's it :)