The ESP8266 emulates an EEPROM in the SPI flash to save configuration data.

It is currently 3072 bytes in size and laid out in the following way:
(**this documentation is incomplete at this point, will finish ASAP**)

| Byte Index | Bytes \# | Var Name | Description | Version (EEP) |
| --- | --- | --- | --- | --- |
0 | 32 | clientssid | WiFi SSID (name) | 0.2 (0)
32 | 64 | clientpass | WiFi Password | 0.2 (0)
96 | 32 | cmdns | mDNS Hostname | 0.2 (0)
128 | 32 | apssid | Access Point Name | 0.2 (0)
160 | 64 | appass | AP Password | 0.2 (0)
224 | 1 | nightlightDelayMins | Nightlight Time | 0.3 (0)
225 | 1 | nightlightFade | Gradually dims down? | 0.3 (0)
226 | 1 | notifyDirectDefault | UDP Notification Send? | 0.3 (0)
227 | 1 | apchannel | AP WiFi Channel (1-13) | 0.2 (0)
228 | 1 | aphide | AP Hidden SSID? | 0.2 (0)
229 | 1 | ledcount | Number of LEDs | 0.2 (0)
230 | 1 | notifyButton | UDP Notify if Button press? | 0.3 (0)
231 | 1 | notifyNightlight | Not used | \-
232 | 1 | buttonEnabled | Use Button? | 0.3 (0)
233 | 1 | \- | First Boot Flag* | 0.2 (0)
234 | 4 | staticip[i] | Static Client IP | 0.2 (0)
238 | 4 | staticgateway[i] | Static Gateway IP | 0.2 (0)
242 | 4 | staticsubnet[i] | Static Subnet Mask | 0.2 (0)
246 | 3 | col_s[i] | Default RGB Color | 0.2 (0)
249 | 1 | bri_s | Default Brightness | 0.2 (0)
250 | 1 | receiveNotificationsDefault | UDP Notification Receive? | 0.3 (0)
251 | 1 | fadeTransition | Fade Transition between colors? | 0.3 (0)
252 | 1 | \- | Not used | \-
253 | 2 | transitionDelay | Duration of Transition in ms | 0.3 (0)
255 | 1 | bri_n | Brightness Multiplier in % | 0.3 (0)
256 | 32 | otapass | OTA Passphrase | 0.3 (0)
288 | 1 | bri_nl | Nightlight Target Brightness | 0.3 (0)
289 | 1 | otaLock | OTA Lock enabled? | 0.3 (0)
290 | 2 | udpPort | Port for UDP Notifier | 0.3 (0)
292 | 32 | serverDescription | Module Name | 0.3 (0)
324 | 1 | effectDefault | Default Effect Index | 0.3 (0)
325 | 1 | effectSpeedDefault | Default Effect Speed | 0.3 (0)
326 | 1 | effectIntensity | Not used | -
327 | 1 | ntpEnabled | Get network time? | 0.3 (0)
328 | 2 | timezone | Not used | -
330 | 1 | useGammaCorrectionBri | Brightness Gamma Correction? | 0.3 (0)
331 | 1 | useGammaCorrectionRGB | Color Gamma Correction? | 0.3 (0)
332 | 1 | overlayDefault | Default Boot Overlay | 0.3 (0)
333 | 1 | alexaEnabled | Emulate Alexa device? | 0.3 (0)
334 | 32 | alexaInvocationName | Device name for Alexa | 0.3 (0)
366 | 1 | alexaNotify | UDP Notify if Alexa? | 0.3 (0)
367 | 1 | arlsSign | Add or subtract offset? | 0.3 (0)
368 | 1 | arlsOffset | Shift the direct UDP input | 0.3 (0)
369 | 1 | turnOnAtBoot | Light up after startup? | 0.3 (0)
370 | 1 | useHSBDefault | Use HSB slider instead of RGB in UI? | 0.3 (0)
371 | 1 | white_s | Default White Value | 0.4 (0)
372 | 1 | useRGBW | Display White slider? | 0.4 (0)

*When loading data from EEPROM, the system will first check if byte 233 (First Boot Flag) has the value 233.
This means data was saved to memory previously. Otherwise, it will clear the EEPROM and save factory defaults to it.
