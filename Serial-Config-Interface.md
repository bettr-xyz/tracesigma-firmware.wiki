The USB connection doubles up as a virtual serial interface for viewing of logs, downloading data, scripted or interactive configuration of the device.

When attached to a device with common operating system, assuming drivers exist, a virtual serial interface is available to the host:

* Win10 : COMx
* Ubuntu: /dev/ttyUSBx
* OSX: ?
## Tentative Command Tree
* Access mode commands

* version (gets version of command tree)
* logging
* enable / disable
* incident
* get
* clear
* config


## Config mode commands

* clock
* get
* set [ddmmyyyy] [hhMMss]
* wifi
* status
* get
* set [ssid] [pass]
* tempid
* get
* reload
* gps
* enable / disable
* config
* save
* y (no prompt)
* load
* y (no prompt)
* reset
* y (no prompt)
* reboot
* exit