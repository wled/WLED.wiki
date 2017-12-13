The ESP8266 emulates an EEPROM in the SPI flash to save configuration data.

It is laid out in the following way:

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
 

*When loading data from EEPROM, the system will first check if byte 233 (First Boot Flag) has the value 233.
This means data was saved to memory previously. Otherwise, it will clear the EEPROM and save factory defaults to it.
