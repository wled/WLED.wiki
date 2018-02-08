As of the full release of WLED 0.5, the settings are split in 5 sub-pages.
This page is meant to clarify the purpose of each setting.

## WiFi Settings

Setting name | Value Range | Description | Since version
|---|---|---|---|
Network Name | String 0..32 | The name (SSID) of your home WiFi | 0.2
Network password | String 0..64 | The password of your home WiFi | 0.2
Static IP | 4x 0..256 | An optional static IPv4 address | 0.3
Static gateway | 4x 0..255 | In a static config, your gateway's IPv4 address | 0.3
Static subnet | 4x 0..255 | In a static config, this normally is 255.255.255.0 | 0.3
mDNS address | String 0..32 | Name of your device for the Bonjour/Zeroconf protocol | 0.2
Try connecting... | 0..255 | How many seconds to try at boot to connect to home WiFi | 0.4
Client IP | - | The current IP of the ESP in the home network | 0.2
AP SSID | String 0..32 | The name of the ESPs internal WiFi hotspot (Access Point) | 0.2
Hide AP name | Y/N | The ESPs Access Point won't appear in WiFi lists of other devices | 0.2
AP password | String 0..64 | The password of the ESPs WiFi Access Point | 0.2
AP WiFi channel | 1..13 | The 2.4G WiFi band of the AP. For advanced users. | 0.3
AP IP | - | The Access Point IPv4 address of the ESP (always 192.168.4.1) | 0.2



