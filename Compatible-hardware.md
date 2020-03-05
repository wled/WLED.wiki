This page lists some third-party hardware and/or tools which are working with WLED!

### Still under construction, feel free to add to the list!

## ESP8266/ESP32 boards

Name | Description
|---|---|
[Wemos D1 mini](https://docs.wemos.cc/en/latest/d1/d1_mini.html) | An affordable ESP8266 development board. Aircoookie's recommendation for running WLED.
[NodeMCU](https://github.com/nodemcu/nodemcu-devkit-v1.0) | Another popular ESP8266 development board. A bit bigger than the D1 and has pins presoldered. There are multiple versions with slight differences, not all are tested.
[D1 mini-style ESP32](https://acrobotic.com/products/acr-00024) | A nice compact ESP32 development board.
NodeMCU-32s | The most common ESP32 development board. Works well, depending on the board you might have to press the "Boot" button while USB flashing
ESP-01 | One of the first and cheapest ESP8266 boards available. Not recommended for WLED (needs external USB/serial chip, voltage converter, only has 1mb of flash, so soon no wireless updates possible)

## Useful boards and addons

Name | Description
|---|---|
[QuinLED Dig-Uno](https://quinled.info/2018/09/15/quinled-dig-uno/) | The ultimate DIY board for digital LED driving! Integrates level shifter and safety features. Works with Wemos D1 mini and D1-style ESP32 boards.
[WLED Wemos shield](https://github.com/srg74/WLED-wemos-shield) | Maybe not ultimate :) but DIY board 100% compatible with WLED project! Level shifter, fuse for LED strip, resettable fuse for development board, exposed I2C interface for display or sensors, relay for energy saving, temperature sensor. Works with Wemos D1 mini and D1-style ESP32 boards.
[WLED waterproof controller with external antenna](https://github.com/srg74/Controller-for-WLED-firmware) | DIY board designed for use outside permanently and for longer range Wi-Fi connection. No SMD components means easier to solder for DIYers. 100% compatible with WLED project. Level shifter, fuse for LED strip, resettable fuse for Wi-Fi module, exposed I2C interface for display or sensors, relay for energy saving, temperature sensor. Build around ESP-07S module.
[Wemos D1 mini Shield](https://www.tindie.com/products/jasoncoon/wemos-d1-mini-esp8266-level-shifter-mini-shield/) | A Level Shifter Shield (74HCT125) - by Evil Genius Labs LLC.