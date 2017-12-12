Base URL scheme: "ipadress/win". This will return a XML file with some current values.
Parameters can be added to control some of the variables.
Example (AP): **192.168.4.1/win&A=255** sets the brightness to maximum
Example (mdns): **http://led.local/win&A=255&FX=0** sets the brightness to maximum and the effect to static

Add one or multiple of the following parameters after the base URL/IÜ to change values:

Parameter | Value Range | Description
| --- | --- | --- |
&A= | 0 to 255 | Master brightness
&R= | 0 to 255 | Primary Red value
&G= | 0 to 255 | Primary Green value
&B= | 0 to 255 | Primary Blue value