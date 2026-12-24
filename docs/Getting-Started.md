# 1. Required Hardware

**noble** runs on the popular and low-cost ESP32 System-on-a-Chip (SoC) developed by [Espressif](https://www.espressif.com/).  

The ESP32 SoC is available in multiple "flavors", each one supporting different features.  At this time **noble** is supported only on the ESP32-C6 and the ESP32-S3.  

While **noble** has also been tested on the entry-level ESP32-C3-MINI, this device has limited free memory left to accommodate new firmware features, hence it is not recommended.

**noble** has been tested on the following Development Kits (DevKits), which can be purchased on-line from Amazon or from a dedicated electronic parts supplier such as [DigiKey](https://www.digikey.com/) or [Mouser](https://www.mouser.com/):

**ESP32-C6**

* [Espressif ESP32-C6-DevKitC-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html)
* [Waveshare ESP32-C6-DEV-KIT-N8](https://docs.waveshare.com/ESP32-C6-DEV-KIT-N8?variant=ESP32-C6-DEV-KIT-N8)

**ESP32-S3**

* [Espressif ESP32-S3-DevKitC-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html)
* [Waveshare ESP32-S3-DEV-KIT-N8R8](https://docs.waveshare.com/ESP32-S3-DEV-KIT-N8R8)

The NX or NXRX suffix in the DevKit's name indicate the size (in megabytes) of the flash memory (N) and the optional PSRAM (R). For example, the Waveshare ESP32-S3-DEV-KIT-N8R8 has 8 MB of flash memory and 8 MB of PSRAM.

> [!IMPORTANT]
> Please pay attention to the following:
> * **noble** will **NOT** work on the ESP32-S2 SoC, as this model lacks support for Bluetooth.
> * **noble** requires a DevKit with at least 8 MB of flash memory.


---

_Last Edited: 2026-12-24 21:58:09 UTC_ <!-- last-edited -->
