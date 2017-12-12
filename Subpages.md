This is the sitemap of the module server.
Access with moduleip/path (Example: **192.168.8.4/settings**)

 Path | Description | OTA rights required | Since version
| --- | --- | --- | --- |
/ | Default UI, index page | No | 0.2
/settings | Settings page | No | 0.2
/update | Upload new firmware | Yes | 0.3
/ajax-in | HTTP Request API (only 0.2) | No | 0.2
/win | HTTP Request API (since 0.3) | No | 0.3
/reset | Reboot module | No | 0.3
/version | Returns build version | No | 0.3
/uptime | Returns runtime in ms | No | 0.4
/freeheap | Returns free memory | No | 0.4
/cleareeprom | Resets to factory defaults | Yes | 0.3
/edit | SPIFFS page (if USEFS) | Yes | 0.2
/list | Lists SPIFFS contents (if USEFS) | Yes | 0.2
/down | Kills software. Hard reset required. | Yes | 0.3
/set-settings | (POST request) confirmation page | No | 0.2
/favicon.ico | Page icon | No | 0.2
