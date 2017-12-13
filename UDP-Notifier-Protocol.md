The UDP notifier function of WLED makes it easy to sync multiple lights to the same color.
When enabled, the module where the value was changed will send an UDP broadcast to a port (default 21324).
Other modules that listen on this port will set themselves to the same color.

For interoperability, the protocol was designed so that even modules with different WLED versions can sync.
Therefore, if a WLED 0.4 system receives a WLED 0.3 UDP notification it will apply the primary color but keep its current secondary color.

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

*The notifier protocol is only used if this byte is 0. Otherwise, the WARLS direct drive protocol will be used.
This means that byte 1-3 will control the RGB value of pixel 0, 4-6 the value of pixel 1, and so on.
Therefore you can manually control each pixel quickly via UDP for a live update application like audio-reactive-led-strip.

**The callMode variable specifies the reason for the notification.
Every color update has the potential to trigger a notification.

callMode | Description | Behavior
| --- | --- | --- |
0 | Initial Boot | Do not notify
1 | Direct Change via UI or API | notifyDirect?
2 | Button was pressed | notifyButton?
3 | Update by other notification | Do not notify
4 | Nightlight activated | notifyDirect?
5 | Other (Req. with &NN) | Do not notify
6 | Effect changed | notifyDirect?

***This is the version of the UDP protocol.

UDP Version | Description | WLED Version
| --- | --- | --- |
0 | Basic Support | 0.3
1 | White Value supported | 0.4p
2 | Secondary Color supported | 0.4

