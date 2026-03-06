# CanablePilot

## Reference

https://github.com/ttlappalainen/NMEA2000
https://github.com/minoseigenheer/NMEA2000_STM32
https://github.com/ronzeiller/NMEA0183-AIS
https://github.com/minoseigenheer/STM32_CAN_gateway/tree/main/STM32CubeIDE%20NMEA2000%20battery%20example
https://www.cruisersforum.com/forums/f134/autopilot-control-196347-13.html
https://github.com/SignalK/signalk-autopilot/blob/master/src/raymarinen2k.ts

### PGNs involved

126208, 126720

## Plan

* ST-Link debugger connection to Canable board, need to solder the header
* Back up the current firmware
* --
* Send commands via PCAN to the STNG adapter to switch Standby-Auto-Standby 
