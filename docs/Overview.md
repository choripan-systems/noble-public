**noble** operates as a proxy device, sitting between the virtual cycling app and the indoor bike trainer, and any optional sensors.  **noble** connects to the trainer and optional sensors using Bluetooth Low Energy (BLE) and in turn the virtual cycling app connects to **noble** using Direct Connect (DIRCON) over WiFi:

<br>

<p align="center">
  <img src="../assets/noble-diagram.png" alt="noble" width="500">
</p>

<br>

In the process of translating the message **noble** is able to tweak the data on-the-fly as needed, before the message gets forwarded.  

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
* It is a standalone device that runs off USB power.

---

Last Edited: 2026-12-29 04:06:26 UTC <!-- last-edited -->
