# 1. Getting the Hardware

**noble** runs on the popular and low-cost ESP32 System-on-a-Chip (SoC) developed by [Espressif](https://www.espressif.com/).  

The ESP32 SoC is available in multiple "flavors", each one supporting different features.  At this time **noble** is supported **only** on the ESP32-C6 and the ESP32-S3 models.  

While **noble** can also run on the ESP32-C3-MINI, this device has limited free memory left to accommodate new firmware features, hence it is not recommended.

**noble** has been tested on the following Development Kits (DevKits):

**ESP32-C6 DevKit**

* [Espressif ESP32-C6-DevKitC-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitc-1/user_guide.html)
* [Waveshare ESP32-C6-DEV-KIT-N8](https://docs.waveshare.com/ESP32-C6-DEV-KIT-N8?variant=ESP32-C6-DEV-KIT-N8)

**ESP32-S3 DevKit**

* [Espressif ESP32-S3-DevKitC-1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html)
* [Waveshare ESP32-S3-DEV-KIT-N8R8](https://docs.waveshare.com/ESP32-S3-DEV-KIT-N8R8)

These DevKits can be purchased on-line from Amazon, AliExpress, or from a dedicated electronic parts supplier such as [DigiKey](https://www.digikey.com/) or [Mouser](https://www.mouser.com/).

The NX or NXRX suffix in the DevKit's name indicates the size (in megabytes) of the flash memory (N) and the optional PSRAM (R). For example, the Waveshare ESP32-S3-DEV-KIT-N16R8 has 16 MB of flash memory and 8 MB of PSRAM.

Notice that the U suffix in the DevKit's name indicates that the device requires an external antenna for WiFi and Bluetooth communication. 

<img src="../assets/Getting-Started/ESP32-S3-DEV-KIT-N16R8-U.png" alt="ESP32-S3-DEV-KIT-N16R8-U" width="400">

While in most cases the DevKit's built-in antenna works well, the higher gain of an external antenna can be useful to operate the **noble** device in environments that have a weak WiFi signal.

> [!TIP]
> The same DevKit is usually available with or without the pin headers.  The version with pre-soldered pin headers is ideal to plug the DevKit into a "Solderless Breadboard", to prevent the pins from getting damaged of shorted. And as a bonus, the flat surface at the bottom of the breadboard can be used to affix the **noble** device to the body of the indoor trainer using adhesive "hook and loop" (Velcro) tape.

> [!IMPORTANT]
> Please pay attention to the following:
> * **noble** will **NOT** work on the ESP32-S2 SoC, as this model lacks support for Bluetooth.
> * **noble** requires a DevKit with at least 8 MB of flash memory.
> * Whenever possible get a DevKit that uses a USB-C connector instead of a micro-USB connector.

The DevKit operates off USB power, so you will need the right USB cable to connect the DevKit to either a USB port that provides power, or to a USB charger block.  

The initial flashing of the firmware requires a USB **data** cable, so avoid the basic **charging-only** USB cables.  A data cable is also required to view the log messages **noble** prints on the terminal, which can be very useful to debug any problems you may encounter.

If you want to use mechanical buttons to perform the gear shifting, you will need a set of normally open mini push buttons, such as the one shown below:

<img src="../assets/Getting-Started/gear-shift-mini-push-button.png" alt="Gear shifting mini push button" width="400">

You need at least two push buttons, one to up-shift and the other one to down-shift.  If you plan to use a 2x12 virtual drivetrain, you can get a second pair of push buttons so that one set can be used to shift the front gear (chainring) and the other pair to shift the rear gear (cog).

It is recommended to affix the buttons to the hood of the mechanical shifters on the bike, so make sure to buy buttons with a cable length long enough for the size of your handlebars.

<br>

# 2. Downloading the Firmware

You only need to download and manually install the firmware once, whenever you set up a brand new **noble** device.  Once the firmware is up and running, future firmware updates are performed using the **noble companion** app, and handled by the **noble** device itself. This process is referred to as an Over-the-Air (OTA) update.

The firmware image file uses the following format: 

noble-_version_-_target_.zip 

where _version_ indicates the firmware version number, and _target_ indicates the ESP32 target device: esp32c6 or esp32s3.

The latest firmware image file can be downloaded from [here](https://github.com/choripan-systems/noble-public/tree/main/firmware).

Once you expand the zip archive you get the file noble-_version_-_target_.bin, containing the actual binary image.

<br>

# 3. Flashing the Firmware

The process of writing the firmware image into the DevKit's flash memory is referred to as "flashing".

The easiest way to flash the firmware is by using the [ESP Web Tool](https://esptool.spacehuhn.com/) developed by Spacehuhn.  

> [!NOTE]
> At the time of this writing the ESP Web Tool is supported on the Microsoft Edge, Google Chrome, and Opera browsers, but **not** on Safari or Firefox, as those browsers do not support the required Web Serial API.

In the following example we flash firmware version 26.12.23 onto an ESP32-C6 DevKit using the Chrome browser running on a Windows 11 laptop.

## 3.1 Plug in the DevKit

When you plug in the DevKit into a USB port using the proper data cable, the computer will recognize it as a generic "serial port device".  In Windows you can see this device using the Device Manager app, as shown below:

<img src="../assets/Getting-Started/win11-device-manager.png" alt="Windows 11 Device Manager" width="400">

If you do not see your DevKit's device in this list, and the red LED on the DevKit is lit up indicating that the board is getting power, then it is likely that the USB cable used is a **power-only** cable instead of a **data** cable.

## 3.2 Open the ESP Web Tools page

Using Chrome open the [ESP Web Tool](https://esptool.spacehuhn.com/) app. The page should look as shown below:

<img src="../assets/Getting-Started/esp-web-tool-1.png" alt="ESP Web Tool main page" width="600">

When you press the ![Static Badge](../assets/Getting-Started/connect-green-static-badge.svg) button a list of available serial devices should pop up. Select the DevKit's serial device (COM10 in this example) and press the ![Static Badge](../assets/Getting-Started/connect-brown-static-badge.svg) button to connect the ESP Web Tool app to the DevKit:

<img src="../assets/Getting-Started/esp-web-tool-2.png" alt="Connect to the DevKit's serial port device" width="600">

## 3.3 Select the firmware image file

Navigate to the folder where you extracted the firmware, select the corresponding .bin file, and press the ![Static Badge](../assets/Getting-Started/program-green-static-badge.svg) button to start the flashing.

<img src="../assets/Getting-Started/esp-web-tool-3.png" alt="Connect to the DevKit's serial port device" width="600">

In the Output window at the bottom of the page you can see scrolling log messages showing the progress.  The flashing process should take just over a minute to complete.  If everything worked OK, you should see the following messages in the Output window:

<img src="../assets/Getting-Started/esp-web-tool-5.png" alt="ESP Web Tool main page" width="600">

To reset the DevKit so that it reboots running the **noble** firmware, simply press the RST mini push button on the DevKit.

---

Last Edited: 2026-12-27 22:00:13 UTC <!-- last-edited -->
