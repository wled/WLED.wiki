The UDP notifier function of WLED makes it easy to sync multiple lights to the same color.
When enabled, the module where the value was changed, will send an UDP broadcast to a port (default 21324).
Other modules that listen on this port will set themselves to the same color.

The UDP packet is currently 16 bytes long. It is laid out in the following:

Byte Index | Var Name | Description | Notifier Version
| --- | --- | --- | --- |
0 | \- | Packet Purpose Byte* | 0
1 | callMode | Packet Reason** | 0
2 | bri | Master Brightness | 0
3 | col[0] | Primary Red Value | 0
4 | col[1] | Primary Green Value | 0
5 | col[2] | Primary Blue Value | 0
6 | nightlightActive | Nightlight running? | 0
7 | nightlightDelayMins | Nightlight Time | 0
8 | effectCurrent | Effect Index | 0
9 | effectSpeed | Effect Speed | 0
10 | white | Primary White Value | 1
11 | \- | Version Byte*** | 1
12 | col_sec[0] | Secondary Red Value | 2
13 | col_sec[1] | Secondary Green Value | 2
14 | col_sec[2] | Secondary Blue Value | 2
15 | white_sec | Secondary White Value | 2

