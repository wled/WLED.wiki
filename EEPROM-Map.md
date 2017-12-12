The ESP8266 emulates an EEPROM in the SPI flash to save configuration data.

It is laid out in the following way:

| Byte Index | Bytes Count | Description | Since Version (EEPVER) |
| --- | --- | --- | --- |
0 | 32 | WiFi SSID (name) | 0.2 (0)
32 | 64 | WiFi Password | 0.2 (0)

...under construction 
