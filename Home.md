# Welcome to the WLED wiki!

If not noted otherwise, all information applies to the latest release (v0.9.0-b1).

### Quick start guide:

**1.** Connect a  WS2812B-compatible RGB(W) led strip to `GPIO2` (NodeMCU/Wemos pin `D4`). Optionally connect a normally open pushbutton to `GPIO0` (NodeMCU/Wemos pin `D3`) and ground.

**2.** Flash the software to your ESP module! There are two options for this step:
<details>
<summary>I just want to use WLED! (install release binary)</summary>
  
- First of all, please follow the steps to install esptool.py [here](https://github.com/espressif/esptool).
- Download the latest [release binary](https://github.com/Aircoookie/WLED/releases) file!
- Make sure only one ESP device/microcontroller is connected to your computer! Otherwise you could accidentally overwrite the wrong one. If you know the serial port, you can also add the `-port COM3` attribute after `write_flash`
- Exectute this command:
ESP8266
```
esptool.py write_flash 0x0 .\WLED_XXX.bin
```
ESP32 (you will need to have a bootloader installed, you can flash the Arduino blink example to do that)
```
esptool.py write_flash 0x10000 .\WLED_XXX.bin
```
- If you experience issues, run this command before trying `write_flash` again (Note: this will erase all settings stored on the ESP!)
```
esptool.py erase_flash
```

- You can alternatively use my [basic HTTP OTA updater](https://github.com/Aircoookie/ESP8266MinimalHTTPUpdater) sketch and upload the binary! This requires the Arduino IDE and ESP8266 core installed.
</details>

<details>
<summary>I want to modify WLED (setup Arduino IDE and compile from source code)</summary>

- Follow a guide to setup your Arduino IDE (I am using version 1.8.9) with the ESP8266 libraries.
For current compiles I recommend the latest Arduino core version 2.6.2.

- You will need to install the NeoPixelBus library by Makuna (2.5.1), FastLED, ESPAsyncWebServer, ESPAsyncTCP (AsyncTCP for ESP32), ESPAsyncUDP (not for ESP32) and IRRemoteESP8266 (not for ESP32). All other dependencies are included with WLED for convenience. Now compile and flash the software!
</details>

**3.** Use a WiFi device to connect to the access point `WLED-AP` using the default password `wled1234`.
Go to the IP `4.3.2.1` in your browser. You should also be able to use the embedded DNS server and connect to `wled.me` if in access point mode.

**4.** Click on the cog icon to edit settings like connecting the module to your home WiFi.

**5.** Check your router device list for the IP of the WLED device inside your local network. For easier discovery, use the WLED app! Have fun with the software!

### Compile settings:
ESP8266:
- Arduino Core v2.5.2
- Board: NodeMCU 1.0 (ESP-12E module) (or select your ESP board)
- CPU frequency: 80 MHz
- Flash size : 4MB (1MB SPIFFS)
- LwIP variant: v1.4 Higher Bandwidth (try 2 if you experience issues)
- Upload speed: Any, 921600 recommended

ESP8266-07 (External Antenna):
- Variants have 512kB or 1MB flash
- Be sure to use DOUT mode when flashing
- Flash Size 512kB/1MB (NO SPIFFS)

ESP-07s (External Antenna):
- Variant have 4MB flash
- Settings as for NodeMCU or Wemos

ESP32:
- Arduino Core v1.0.4

### Software update procedure:

Method 1: Reflash the new update like a new install (see above).

Method 2: The software has an integrated OTA software update capability.
First you have to enable it by typing in the correct OTA passphrase (default: "wledota") in the settings menu.
Remove the tick in the checkbox "OTA locked". Then save settings and reboot the ESP.
Then you can select "Manual OTA update" in Security settings and upload a [release binary](https://github.com/Aircoookie/WLED/releases).  
After you are done, it is recommended to lock the OTA function again.
To do so, tick the checkbox again (you can change the passphrase by typing in a new one now). Reboot.
If you try to access the update page now, you should see the message "OTA lock active".

Method 3: ArduinoOTA is also supported.