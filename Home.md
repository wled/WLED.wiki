# Welcome to the WLED wiki!

If not noted otherwise, all information applies to the latest release (v0.8.3).

### Quick start guide:

- If you do not plan to change the software, you can use the supplied binary files instead-
Just flash a [basic HTTP OTA updater](https://github.com/Aircoookie/ESP8266MinimalHTTPUpdater) sketch and upload the bin!

1. Connect a  WS2812B RGB led strip to GPIO2. Optionally connect a NO-pushbutton to GPIO0 (internal pull-up) and ground.

2. Follow a guide to setup your Arduino IDE (I am using version 1.8.7) with the ESP8266 libraries.
For current compiles I recommend Arduino core version 2.3.0. There is a bug right now that causes Alexa voice control to probably not work with 2.4.0 (workaround: https://github.com/Aircoookie/Espalexa/issues/6#issuecomment-366533897).

3. In file "wled00.ino", you should change the access point and OTA update passphrases for added security (you can change them later, this is just the "factory default"). Flash the sketch.
You will need to install the NeoPixelBus library by Makuna, for 0.8.0+ also FastLED, and for 0.8.2+ IRRemoteESP8266 (not for ESP32). All other dependencies are included with WLED for convenience.

5. Connect to automatically started WiFi access point "WLED-AP" using default passwort "wled1234". Go to the IP "192.168.4.1". You should also be able to use the embedded DNS server and connect to "wled.me".

6. Click on the cog icon to edit settings like connecting the module to your home WiFi.

7. Have fun with the software!

### Compile settings:
- Board: NodeMCU 1.0 (ESP-12E module) (or select your ESP board)
- CPU frequency: 80 MHz
- Flash size : 4MB (1MB SPIFFS)
- IwIP variant (if applicable): 1.4 Higher Bandwidth
- Upload speed: 921600 or 115200

### Software update procedure:

Method 1: Reflash the new update source via USB.

Method 2: The software has an integrated OTA software update capability.
First you have to enable it by typing in the correct OTA passphrase (default: "wledota") in the settings menu.
Remove the tick in the checkbox "OTA locked". Then save settings and reboot the ESP.
Now you can go to "<moduleip>/update" to update binary firmware.
After you are done, it is recommended to lock the OTA function again.
To do so, tick the checkbox again (you can change the passphrase by typing in a new one now). Reboot.
If you try to access the update page now, you should see the message "OTA lock active".

OTA will probably fail if the binary image is larger than about 500kB. You are more likely to encounter this issue with ESP8266 core version 2.4.x/2.5.0 because the size is larger. I still recommend 2.3.0.