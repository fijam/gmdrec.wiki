gmdrec works just fine on GNU/Linux but requires some additional one-time setup.

![fedora](https://i.imgur.com/yK819Qa.png)

### Install the libusb library

Preferably from your package manager, on Debian derivatives: `apt-get install libusb-1.0`, on Red Hat derivatives: `dnf install libusb` etc.

### Blacklist hid_mcp2221

The Microchip MCP2221 IC recently got its own native Linux driver. However, we do not want it, we want the generic HID driver instead so this one needs to be blacklisted.

Add `blacklist hid_mcp2221` to `/etc/modprobe.d/blacklist.conf`

### Add udev rule to allow non-root access to the HID Device

By default, only root can access the HID device, for reasons unknown. If you want to run the app as a regular user (and you should), add the following line `SUBSYSTEMS=="usb", ATTRS{idVendor}=="04d8", ATTRS{idProduct}=="00dd", MODE="0666"` to `/etc/udev/rules.d/99-mcp2221.rules`

### Clone the repository

`git clone https://github.com/fijam/gmdrec.git && cd gmdrec` should do it

### Install app dependencies

I recommend installing `python3-hidapi` and `python3-requests` from your distribution's package manager if they are up-to-date. 

Consider if you really want the graphical interface. You can run gmdrec directly in console as shown in the screenshot above. If you do want a GUI, you will likely need to build wxPython as the version shipped by your distribution is probably too old. This needs a good amount of dependencies and takes a while. If you don't need a GUI, remove Gooey from requirements.txt

If you want a virtual env set it up here. If not, do `pip3 install -r requirements.txt`

### Install deadbeef music player

As it is, not every distribution packages deadbeef. It is packaged for Gentoo and Alpine, it's [in AUR for Archlinux](https://aur.archlinux.org/packages/deadbeef/) and [RPM Fusion](https://rpmfusion.org/) for Fedora. Debian did not bother to package it in ten years since the request was made, but it is available in [deb-multimedia repo](https://deb-multimedia.org/). Deadbeef also [provides its own .deb package.](https://deadbeef.sourceforge.io/download.html) It is also [on the Snap store](https://snapcraft.io/deadbeef-vs) if you use Ubuntu. 

### Install beefweb

Download the release from https://github.com/hyperblast/beefweb/releases and extract the *contents* of the archive into `$HOME/.local/lib/deadbeef/`

Launch deadbeef and see if the plugin is there in Settings.


You should be all set up now . Launch `./mdrec.py` (you may need to chmod it) and you are good to go.


