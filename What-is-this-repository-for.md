This is temporary fork of https://cgit.freedesktop.org/spice/spice-gtk/ intended for development and integration of CD-sharing feature. 

The master branch of CD sharing integration is **'cd-linux**', it can be built for Linux environment and by intention shall be merged upstream completely after reviews. **This is the branch for preliminary code review**.

We suggest to open issues in this repo for the comments/requests during code review.

Auxilliary branch 'cd-win' contains several fixes to make mingw build simpler (mingw packages are not aligned with existing Spice-GTK master branch). Except of that, all the commits in this branch are merged from 'cd-linux'.

If by mistake some real commits pushed to this branch they should be 'cherry-picked' to 'cd-linux'.

New files added to the project:

**usb-backend-common.c, .h** - 'general' backend USB device which could be libusb-backed or emulated for CD sharing

**cd-usb-bulk-msd.c, .h** - USB mass storage device

**cd-scsi.c, .h** - simple SCSI engine for CD device

**cd-device.h, cd-device-linux.c, cd-device-win.c** - system-dependent operations related to distinguishing between local CD device and image file, checking whether local CD device is available, CD ejection/loading

**usb-device-redir-widget.c** - new widget supporting USB redirection and shared CD

Added significant content to following existing files:

**usb-device-manager.c, .h** - changed to remove any knowledge about libusb, extended to provide additional interfaces to new widget (imports of spice-client-gtk library)

Made some changes in following existing files:

**channel-usbredir.c** - changed to remove any knowledge about libusb and usbredir

**spice-option.c** - new command-line option for CD sharing

**usbutil.c** - changed to remove any knowledge about libusb

**win-usb-dev.c** - changed to trigger update of list of devices (Windows only)

**configure.ac** - add configuration options to suppress CD sharing and new widget

Changes in other files should be insignificant
