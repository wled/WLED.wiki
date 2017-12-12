Base URL scheme: "ipadress/win". This will return a XML file with some current values.
Parameters can be added to control some of the variables.
- Example (AP): **192.168.4.1/win&A=255** sets the brightness to maximum
- Example (mdns): **led.local/win&A=255&FX=0** sets the brightness to maximum and the effect to static

In conjunction with a router port forwarding this can be used to automate WLED, for example via IFTTT.

Add one or multiple of the following parameters after the base URL/IP to change values:
(if the parameter is unknown or the value illegal nothing will happen)

Parameter | Value Range | Description | Since Version
| --- | --- | --- | --- |
&A= | 0 to 255 | Master brightness | 0.2
&T= | 0, 1, or 2 | Master On/Off/Toggle | 0.3
&R= | 0 to 255 | Primary Red value | 0.2
&G= | 0 to 255 | Primary Green value | 0.2
&B= | 0 to 255 | Primary Blue value | 0.2
&W= | 0 to 255 | Primary White value | 0.4
&R2= | 0 to 255 | Secondary Red value | 0.4
&G2= | 0 to 255 | Secondary Green value | 0.4
&B2= | 0 to 255 | Secondary Blue value | 0.4
&W2= | 0 to 255 | Secondary White value | 0.4
&FX= | 0 to 57 | LED Effect Index | 0.3
&SX= | 0 to 255 | Effect Speed | 0.3
&MD= | 0 or 1 | Set slider mode to RGB/HSB | 0.3
&NL= | 0 or 1 | Nightlight function | 0.3

