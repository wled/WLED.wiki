# Welcome to the WLED wiki!

If not noted otherwise, all information applies to the latest release (v0.8.6).

### Quick start guide:

- If you do not plan to change the software, you can use the supplied [binary files](https://github.com/Aircoookie/WLED/releases) instead-
Just flash a [basic HTTP OTA updater](https://github.com/Aircoookie/ESP8266MinimalHTTPUpdater) sketch and upload the bin!

1. Connect a  WS2812B/SK6812/WS2811/WS2813/WS2815 RGB(W) led strip to `GPIO2` (NodeMCU/Wemos pin `D4`). Optionally connect a normally open pushbutton to `GPIO0` (NodeMCU/Wemos pin `D3`) and ground.

2. Follow a guide to setup your Arduino IDE (I am using version 1.8.9) with the ESP8266 libraries.
For current compiles I recommend the latest Arduino core version 2.5.2.

3. You will need to install the NeoPixelBus library by Makuna (2.5.1), FastLED, ESPAsyncWebServer, ESPAsyncTCP (AsyncTCP for ESP32), and IRRemoteESP8266 (not for ESP32). All other dependencies are included with WLED for convenience. Now compile and flash the software!

5. Connect to automatically started WiFi access point `WLED-AP` using the default password `wled1234`. Go to the IP `4.3.2.1`. (`192.168.4.1` for versions prior to 0.8.5) You should also be able to use the embedded DNS server and connect to `wled.me` if in access point mode.

6. Click on the cog icon to edit settings like connecting the module to your home WiFi.

7. Check your router device list for the IP of the WLED device inside your local network. For easier discovery, use the WLED app!

8. Have fun with the software!

### Compile settings:
ESP8266:
- Arduino Core v2.5.2
- Board: NodeMCU 1.0 (ESP-12E module) (or select your ESP board)
- CPU frequency: 80 MHz
- Flash size : 4MB (1MB SPIFFS)
- LwIP variant (if applicable): v2 Higher Bandwidth (try 1.4 if you experience stability issues or versions earlier than 0.8.6)
- Upload speed: Any, 921600 recommended

ESP8266-07 (External Antenna):
- Variants have 512kB or 1MB flash
- Be sure to use DOUT mode when flashing
- Flash Size 512kB/1MB (NO SPIFFS)

ESP32:
- Arduino Core v1.0.2 (there seem to be issues with 1.0.3 currently)

### Software update procedure:

Method 1: Reflash the new update source via USB.

Method 2: The software has an integrated OTA software update capability.
First you have to enable it by typing in the correct OTA passphrase (default: "wledota") in the settings menu.
Remove the tick in the checkbox "OTA locked". Then save settings and reboot the ESP.
Now you can go to "<moduleip>/update" to update binary firmware.
After you are done, it is recommended to lock the OTA function again.
To do so, tick the checkbox again (you can change the passphrase by typing in a new one now). Reboot.
If you try to access the update page now, you should see the message "OTA lock active".

Method 3: ArduinoOTA is also supported.