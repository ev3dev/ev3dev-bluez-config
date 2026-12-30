ev3dev-bluez-config
===================

This Debian package replaces the default settings of BlueZ (Bluetooth) in ev3dev.
It changes these settings in `/etc/bluetooth/main.conf`:

* The device class is set to "computer".
* The device ID is the USB ID of the LEGO MINDSTORMS EV3.
* Only ConnMan turns Bluetooth on (`AutoEnable=false`). If BlueZ does it, too, ConnMan
  can lose the networks of paired devices.
* The EV3 answers faster when a paired device connects (`FastConnectable = true`).

Bluetooth audio and SIM card access are turned off in
[debian/10-ev3dev.conf](debian/10-ev3dev.conf), which also says how to turn audio on.

The changes to the settings are in [debian/transform](debian/transform). They are made
to Debian's file when the package is built, so build the package again for each new
Debian release.
