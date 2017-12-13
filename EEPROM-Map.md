The ESP8266 emulates an EEPROM in the SPI flash to save configuration data.

It is laid out in the following way:

| Byte Index | Bytes \# | Var Name | Description | Since Version (EEPVER) |
| --- | --- | --- | --- | --- |
0 | 32 | clientssid | WiFi SSID (name) | 0.2 (0)
32 | 64 | clientpass | WiFi Password | 0.2 (0)
96 | 32 | cmdns | mDNS Hostname | 0.2 (0)
128 | 32 | apssid | Access Point name | 0.2 (0)


...under construction 
