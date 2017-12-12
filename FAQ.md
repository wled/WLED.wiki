## LED issues

### My LEDs don't turn on at all.

Please make sure you have connected the strip to GPIO2 and it is sufficiently powered.

### My LEDs act funny and flicker randomly.

#### Reason 1
The ESP8266 is a 3.3V microcontroller while the WS2812B LED uses 5V.
I have personally got away with this in most cases, but you should technically add a level shifter.

#### Reason 2
You have an incorrect software version.
- For WS2812B (RGB) use the RGB binary.
(if you use the source make sure the first line in WS2812FX.h is commented out)
- For SK2812 (RGBW) use the RGBW binary.
(or make sure the first line in WS2812FX.h is NOT a comment)

### Not all my LEDs turn on.

#### Reason 1
WLED only supports up to 255 individual LEDs right now.

#### Reason 2
There is currently a strange bug which may cause LED 3 and 4 to be always off.
It may be worked around by power-cycling a few times.