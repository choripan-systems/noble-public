This document gives a quick overview of **noble**, describing where it fits within your indoor cycling setup, and its main features.

**noble** operates as a proxy device, sitting between the virtual cycling app and the indoor bike trainer, and any optional sensors.  **noble** connects to the trainer and optional sensors using Bluetooth Low Energy (BLE) and in turn the virtual cycling app connects to **noble** using Direct Connect (DIRCON) over WiFi:

<br>

<p align="center">
  <img src="../assets/noble-diagram.png" alt="noble" width="500">
</p>

<br>

In the process of bridging the messages between DIRCON and BLE **noble** is able to tweak the data on-the-fly as needed.  

For example, when **noble** is paired with an old bike trainer that does not report cadence (such as the Wahoo KICKR SNAP), and with a crank cadence sensor, **noble** can use the data from the cadence sensor notifications to **insert** the missing cadence value into the notifications sent by the trainer.  

Similarly, when **noble** is paired with a pedal power meter that is more accurate than the trainer's built-in power meter, **noble** can **replace** the power value in the notifications sent by the trainer, with the data received in the notifications from the pedal power meter.

Below is a list of **noble**'s main features:

* Adds Direct Connect (DIRCON) support over WiFi.
* Can bridge up to 3 external Bluetooth sensors: heart rate monitor, crank cadence, power meter.
* Adds Fitness Machine Service (FTMS) and Zwift Protocol Service (ZPS) support to older trainers that don't have native support for it.
* Adds Virtual Shifting support, using a configurable drivetrain and wired or wireless gear shift controllers, to trainers that don't have native support for it.
* It is configured by a simple companion app that runs on Windows, macOS, and Linux.
* It runs on low-cost off-the-shelf hardware.
* It can update its firmware over the Internet.
* It runs off USB power.

Once it is configured, **noble** operates as a standalone device, requiring no user intervention.  When powered up, it goes through the following steps:

* Reads the configuration from its flash memory.
* Advertises itself over Bluetooth so that the **noble Companion** app can discover and connect to it. 
* Connects to the WiFi network using the saved credentials.
* Gets the current date and time from a network server.
* Scans for nearby Bluetooth devices: trainer, heart rate monitor, power meter, cadence sensor, gear shift controller.
* Connects to the applicable discovered BLE devices.
* Creates the missing FTMS and ZPS, if necessary.
* Starts a WebSock server for the user to connect to it using a mobile browser.
* Uses mDNS to advertise itself on the WiFi network, so that it can be discovered by the virtual cycling app.

In an advanced indoor trainer setup, when **noble** connects to the smart trainer, plus a heart rate monitor, a power meter, and a gear shift controller, the entire initialization process takes about 30 seconds.

The screenshot below shows the popular Zwift cycling app using the **noble** device "noBLE-7C36" for trainer resistance, power, cadence, and heart rate. All data exchanged between the Zwift app and the devices is sent using DIRCON over WiFi.  No Bluetooth Low Energy (BLE) is required.  Hence the name "**noble**" :wink:

<br>

![Zwift on Windows 11](../assets/Zwift+noBLE.png)

<br>

---

Last Edited: 2026-12-30 16:22:16 UTC <!-- last-edited -->
