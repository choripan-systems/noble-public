# 1. Introduction

**noble** is a simple device that can give a "new life" to your indoor bike trainer, by adding features that solve several real-world problems.

Below are some of **noble**'s main features:

* Adds Direct Connect (DIRCON) support over WiFi.
* Can bridge over DIRCON up to 3 external Bluetooth sensors, such as heart rate monitor, crank cadence, power meter.
* Adds Fitness Machine Service (FTMS) and Zwift Protocol Service (ZPS) support to older trainers that don't have native support for it.
* Adds Virtual Shifting support, using a configurable drivetrain and wired or wireless gear shift controllers, to trainers that don't have native support for it.
* It is configured by a simple companion app that runs on Windows, macOS, and Linux.
* It runs on low-cost off-the-shelf hardware.
* It can update its firmware over the Internet.
* It is a standalone device that runs off USB power.

The following sections describe each feature in more detail.

<br>

# 2. Direct Connect

Most virtual cycling apps connect to the smart bike trainer via Bluetooth Low Energy (BLE) and use the BLE standard Fitness Machine Service (FTMS) and the Cycling Power Service (CPS) to interact with the trainer.

BLE is ubiquitous, supported by all devices where those virtual cycling apps can run.  However, being a low-power wireless technology operating in the crowded 2.4 GHz band, BLE is subject to occasional connection drops due to a weak signal or to interference with other nearby devices operating in the same frequency band. This is not good when you are in the middle of a virtual cycling race!

To address these issues, Wahoo Fitness ® developed the Direct Connect (DIRCON) protocol, which allows the virtual cycling app and the smart trainer to communicate over WiFi or wired Ethernet, instead of BLE.  Even though WiFi uses the same 2.4 GHz band as BLE, WiFi's 30-100 mW radio signal power is stronger than BLE's 1-6 mW, offering a more stable and faster connection.

For an in-depth review of DIRCON, you can read [this](https://www.dcrainmaker.com/2021/01/wahoo-starts-shipping-kickr-2020-direct-connect-cable-hands-on-details.html) blog post by DC Rainmaker, or watch [this](https://youtu.be/XtIM5675dLo?si=B5nM_biNNlvfmuu2) video from Shane Miller.

As of the time of this writing, DIRCON is supported by the following virtual cycling apps:

- FulGaz
- MyWhoosh
- RealVelo
- Rouvy
- Wahoo SYSTM
- Zwift

and is available in the following indoor bike trainers:

| Brand | Model | Wired | WiFi |
|-------|-------|----|----|
|Elite|Justo| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Failed](https://img.shields.io/badge/-%E2%9C%98-red) |
|Elite|Justo 2| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Elite|Avanti| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|JetBlack|Victory| ![Failed](https://img.shields.io/badge/-%E2%9C%98-red) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Tacx|Neo 3M| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Wahoo|KICKR V5| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Failed](https://img.shields.io/badge/-%E2%9C%98-red) |
|Wahoo|KICKR V6| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Wahoo|KICKR BIKE V2| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Wahoo|KICKR MOVE| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Wahoo|KICKR BIKE SHIFT| ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |
|Wahoo|KICKR CORE V2| ![Failed](https://img.shields.io/badge/-%E2%9C%98-red) | ![Success](https://img.shields.io/badge/-%E2%9C%94-brightgreen) |


DIRCON uses Multicast DNS (mDNS) to advertise itself on the local network using the "_wahoo-fitness-tnp._tcp.local" service.  The screenshot below shows the mDiscover app (an mDNS Browser app for Windows) having discovered two DIRCON devices on the local network: a Wahoo KICKR V5 and a **noble** device.  Notice how the **noble** device advertises the Heart Rate Service (UUID 0x180d) in addition to the Fitness Machine Service (UUID 0x1826) and the Cycling Power Service (UUID 0x1818). This **noble** feature is described in the next section.

<br>

![mDiscover mDNS browser app](./assets/SS-01.png)

<br>

# 3. Bluetooth Sensor Bridging

Some modern indoor trainers can bridge Bluetooth sensors. This is a useful feature because it reduces the number of simultaneous Bluetooth connections the virtual cycling app needs to handle.  This issue is particularly important when the virtual cycling app runs on an [AppleTV 4K](https://www.apple.com/apple-tv-4k/) device, which supports only 2 simultaneous Bluetooth connections, one used to connect to the trainer and the other one typically used to connect to a heart rate monitor.

**noble** can bridge up to 3 external Bluetooth sensors, **in addition** to the indoor trainer.  This allows you to fully utilize your gear, by pairing **noble** with a heart rate monitor, a crank cadence sensor, and a pedal power meter, all at once.  

While all trainers report power, not all of them report cadence, such as on the older KICKR SNAP and KICKR V1 trainers.  And even when the trainer reports cadence, its value may not be accurate under some riding conditions.  That is the case with the KICKR V5, which reports inaccurate cadence values when the gear ratio is below 1:1, as when you are on the smaller 34T chainring and the largest 36t cassette.  Being able to bridge an accurate crank arm cadence sensor solves those problems.

When cadence sensor bridging is enabled, **noble** will scan for and connect to a device that advertises the Bluetooth "Cycling Speed and Cadence Service" (CSCS).  It will use the data in the CSCS notifications either to insert or to replace the cadence data sent in the FTMS "Indoor Bike Data" and in the CPS "Cycling Power Measurement notifications".

When power sensor bridging is enabled, **noble** will scan for and connect to a device that advertises the Bluetooth "Cycling Power Service" (CPS). Once the scan is complete, **noble** queries the CPS devices it found (including the one in the trainer itlsef) and selects the "best" one to use to report the power data.  In most cases the best one is the external pedal or crank power meter device, as they tend to be more accurate and to support power balance.

When heart rate sensor bridging is enabled, **noble** will scan for and connect to a device that advertises the Bluetooth "Heart Rate Service" (HRS).

In all cases, the Bluetooth services from the bridged devices are made available over DIRCON, thus reducing the number of simultaneous Bluetooth connections the virtual cycling app needs to handle.

The screenshot below shows the Device Configuration window of the **noble Companion** app, where you can see the 4 Bluetooth devices **noble** is paired with: Wahoo KICKR used for trainer resistance, Favero Assioma power meter pedals used for power and cadence, Garmin HRM Dual used for heart rate, and CYCPLUS BC2 controller used for gear shifting:

<br>

![**noble** Companion app's Device Config window](./assets/SS-02.png)

<br>

# 4. Fitness Machine Service

Early smart indoor trainers were managed using the ANT+ "Fitness Equipment Controller" (FE-C) protocol.  The problem with ANT+ is that it is not supported by the typical devices (PC, Mac, AppleTV, etc) used to run the virtual cycling apps, requiring the user to purchase an [ANT+ USB adapter](https://www.wahoofitness.com/devices/indoor-cycling/parts-components/usb-ant-kit-buy) and to install a driver, in order to use it.

Before the Bluetooth SIG released the FTMS specification, some trainers (such as Tacx) allowed the use of FE-C over Bluetooth instead of ANT+ to control the trainer, and used CPS to report power and cadence.  Similarly, some early Wahoo trainers (such as the KICKR SNAP and KICKR V1) used a private extension to the CPS to control the trainer, instead of FE-C over BLE.

**noble** can add support for FTMS to any old trainer that has no native support for it, but that has support for either FE-C over BLE or the Wahoo extension to the CPS. This feature is useful, as it allows these legacy trainers to be used with virtual cycling apps which require FTMS, such as MyWhoosh.

<br>

# 5. Zwift Protocol Service

Zwift developed the Zwift Protocol Service (ZPS) as an alternative to FTMS, mainly to support the virtual shifting and steering features of the Zwift Game app, using its CLICK and Play controllers.  Then Zwift licensed the protocol to other bike trainer manufacturers, which incorporated this feature in their "Zwift-Ready" models.  

The table below shows the list of "Zwift-Ready" trainers as of the time of this writing:


| Brand | Model | Notes |
|---|---|---|
| Elite | Avanti | Firmware update on older units |
| Elite | Direto | Firmware update |
| Elite | Direto X | Firmware update |
| Elite | Direto XR | Firmware update on older units |
| Elite | Direto XR-T | Firmware update |
| Elite | Justo | Firmware update |
| Elite | Justo 2 | Firmware update on older units |
| Elite | Rivo | |
| Elite | Suito | Firmware update |
| Elite | Suito-T | Firmware update |
| JetBlack | Victory | |
| JetBlack | Volt V2 | Firmware update; not Volt V1 |
| Magene | T500 | Sold only in China |
| Magene | T600 | Sold only in China |
| Tacx (Garmin) | NEO 2 | Firmware update |
| Tacx (Garmin) | NEO 2SE | Firmware update |
| Tacx (Garmin) | NEO 2T | Firmware update on older units |
| Tacx (Garmin) | NEO 3M | Firmware update on older units |
| Tacx (Garmin) | Nēra | |
| Van Rysel | D100 | UK/EU only; no cadence sensor |
| Van Rysel | D500 | Newer version only |
| Van Rysel | HT RCR | UK/EU only |
| Wahoo | KICKR v6 | v4 and v5 are not supported |
| Wahoo | KICKR Move | |
| Wahoo | KICKR CORE | |
| Wahoo | KICKR CORE Zwift One | |
| Wahoo | KICKR CORE 2 | |
| Zwift | Hub Classic | Discontinued |
| Zwift | Hub One | Discontinued |


When **noble** is paired with a Zwift-Ready trainer, it simply bridges verbatim the ZPS messages exchanged between the app and the trainer.  

But when **noble** is paired with a trainer that does not support ZPS, but supports FTMS, then the user has the option to have **noble** emulate the ZPS, using FTMS as its back-end. The emulation is good enough to make the app think it is connected to a real Zwift-Ready trainer, while **noble** dynamically maps the ZPS messages into the equivalent FTMS messages, including the virtual shifting feature, discussed in more detail in the next section.

<br>

# 6. Virtual Shifting

Virtual shifting was originally intoduced in high-end smart bikes, such as the Wattbike Atom (2017), the Tacx Neo Bike (2019), and the Wahoo KICKR Bike (2019).  But the feature was popularized in late 2023 when Zwift introduced its "Hub One" indoor trainer, with the CLICK controller and the single-sprocket "Zwift Cog".  

More recently Zwift licensed its technology to other indoor trainer vendors, which incorporated it in their "Zwift Ready" models, such as the Wahoo KICKR CORE V2, Tacx Neo 2T, Elite Justo, etc.

Virtual shifting offers several distinct benefits over traditional mechanical shifting for indoor cycling. The primary advantages include:

* **Quieter Operation:** Indoor training amplifies drivetrain noise due to acoustics in enclosed rooms. Because virtual shifting locks the chain onto a single sprocket in a straight line, it reduces the metallic clanking, chain rubbing, and derailleur noise associated with mechanical shifting.

* **No Chain Drops or Missed Gears:** Changing gears under heavy climbing loads indoors often leads to skipped teeth, grinding, or dropped chains. Virtual shifting happens instantly and flawlessly via software, meaning you can change gears while pushing maximum sprint wattage without any mechanical strain.

* **Universal Bike Compatibility:** A traditional direct-drive trainer requires a cassette that matches your specific bike's drivetrain (e.g., an 11-speed Shimano cassette won't work flawlessly with a 12-speed SRAM bike). Virtual shifting utilizes a single-sprocket setup, allowing a 7-speed commuter bike, a 10-speed mountain bike, and a 12-speed road bike to share the exact same trainer without changing parts.

* **Customizable Gearing Layouts:** Mechanical bikes are physically limited by the chainrings and cassette sizes installed on them. With virtual shifting, you can use software settings to instantly swap between a standard road layout, a compact climbing setup, or a 1x gravel configuration, and even customize the exact number of teeth on your virtual gears to match the profile of a specific virtual course.

* **Reduced Component Wear and Maintenance:** Shifting gears under load causes friction that accelerates chain and cassette wear. By keeping the chain static on a single cog, you drastically extend the lifespan of your bike’s drivetrain components and significantly reduce the time spent adjusting finicky indexing barrels and derailleur cables.

**noble** adds virtual shifting support to older indoor trainers that do not have native support for it.  And you can even use it with virtual cycling apps (such as FulGaz) which do not support virtual shifting themselves!

**noble** supports several 2x12 and 1x12 drivetrains from Shimano and SRAM, plus the default 24-speed "Mixed Terrain" drivetrain used by the Zwift Game app.  

The drivetrain type can be changed during the ride, and virtual shifting as a whole can also be enabled/disabled during the ride.

It is important to note that **noble**'s virtual shifting feature is totally transparent to the virtual cycling app, and does not affect its normal operation in any way.

The gear shifting can be done in multiple ways:

* Using the [CYCPLUS BC2](https://www.cycplus.com/products/bc2-shifter) or the [ThinkRider VS200](https://thinkrider.com/products/vs-200-virtual-shifting-controller) controllers.
* Using a pair of hardwired mini push-buttons. 
* Using a web browser connected to the **noble** device.
* Using the **noble** Companion app.

The screenshot below shows the Safari browser on an iPhone, connected to **noble**'s web server.  Tapping on any of the buttons allows the user to up-shift or to down-shift either the chainring or the sprocket:

<br>

![Gear shifting using Safari browser on iPhone](./assets/SS-04.png)

<br>

# 7. Companion App

The **noble Companion** app is used to setup and manage a **noble** device.  The app currently runs on Windows, macOS, and Linux, and connects to the **noble** device via Bluetooth.

Below is a list of some of the things you can do with it:

* Set the WiFi credentials to allow **noble** to connect to your home network.
* Enable optional features, such as BLE sensor bridging and virtual shifting.
* Perform virtual gear shifting during the ride.
* Dynamically adjust the Power Boost threshold and level during the activity.
* Perform an Over-the-Air (OTA) firmware update.

The screenshot below shows the **noble** Companion app running on Windows 11, with the app's main window showing 3 **noble** deices discovered over Bluetooth, and with the app connected to the **noble**-7C36 device:

<br>

![**noble** Companion app](./assets/noBLE-Companion-App-on-Win11.png)

<br>

A detailed description of the **noble** Companion app can be found [here](https://github.com/choripan-systems/Documentation/blob/main/nobleComp/App-Install-On-Windows.md).

<br>

# 8. **noble** at Work

When a **noble** device is powered up, it goes through the following steps:

* Reads the app's configuration from its flash memory.
* Connects to the WiFi network.
* Gets the current date and time from a network server.
* Scans for nearby Bluetooth devices: trainer, heart rate monitor, power meter, cadence sensor, gear shift controller.
* Connects to the applicable discovered devices.
* Uses mDNS to advertise itself on the WiFi network as a DIRCON device.

In an advanced indoor trainer setup, when **noble** connects to the indoor trainer, a heart rate monitor, a power meter, and a gear shift controller, the entire initialization process takes about 45 seconds.

The screenshots below show several popular virtual cycling apps using **noble** for trainer control, power, cadence, and heart rate. All data exchanged between the app and the devices is sent using DIRCON over WiFi.  No Bluetooth Low Energy (BLE) is required.  Hence the name "**noble**" ...

<br>

![FulGaz on AppleTV](./assets/FulGaz+noBLE.png)

<br>

![MyWhoosh on macOS](./assets/MyWhoosh+noBLE.png)

<br>

![RealVelo on Windows 11](./assets/RealVelo+noBLE.png)

<br>

![Rouvy on Windows 11](./assets/Rouvy+noBLE.png)

<br>

![Zwift on Windows 11](./assets/Zwift+noBLE.png)

<br>


---

<!-- LastEdited -->
Last Edited: 2026-11-05 22:26:30 UTC
<!-- /LastEdited -->

_Last Edited: 2026-12-24 20:54:30 UTC_ <!-- last-edited -->
